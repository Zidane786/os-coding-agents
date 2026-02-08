# Line-by-Line Walkthrough of the Agent Loop

> **What is this?** A code-level walkthrough of the four key methods that implement the agent loop: `run()`, `_turn()`, `_agent_loop()`, and `_step()`. All code is from `src/kimi_cli/soul/kimisoul.py`.

---

## Method 1: `run(user_input)` --- Entry Point

```python
async def run(self, user_input: str | list[ContentPart]):
    # Refresh OAuth tokens to avoid expired-token errors mid-turn
    await self._runtime.oauth.ensure_fresh(self._runtime)

    # Notify the Wire (and therefore the UI) that a new turn is starting
    wire_send(TurnBegin(user_input=user_input))

    # Convert raw input to a Message object and extract plain text
    user_message = Message(role="user", content=user_input)
    text_input = user_message.extract_text(" ").strip()

    # Check if it's a slash command (e.g., /help, /compact, /model)
    if command_call := parse_slash_command_call(text_input):
        command = self._find_slash_command(command_call.name)
        if command is None:
            wire_send(TextPart(text=f'Unknown slash command "/{command_call.name}".'))
        else:
            # Execute the slash command directly (not through the LLM)
            ret = command.func(self, command_call.args)
            if isinstance(ret, Awaitable):
                await ret

    # Check if Ralph loop is enabled (automated re-execution mode)
    elif self._loop_control.max_ralph_iterations != 0:
        runner = FlowRunner.ralph_loop(
            user_message,
            self._loop_control.max_ralph_iterations,
        )
        await runner.run(self, "")

    # Normal case: run a single turn
    else:
        await self._turn(user_message)

    # Notify the Wire that the turn is complete
    wire_send(TurnEnd())
```

**Key points:**
- Slash commands bypass the LLM entirely
- The Ralph loop wraps `_turn()` in a repeat-until-done pattern
- `wire_send()` is a module-level function that sends events to the current Wire (stored in a `ContextVar`)

## Method 2: `_turn(user_message)` --- One Conversation Turn

```python
async def _turn(self, user_message: Message) -> TurnOutcome:
    # Ensure we have an LLM configured
    if self._runtime.llm is None:
        raise LLMNotSet()

    # Check that the message doesn't require capabilities the LLM lacks
    # (e.g., image input for a text-only model)
    if missing_caps := check_message(user_message, self._runtime.llm.capabilities):
        raise LLMNotSupported(self._runtime.llm, list(missing_caps))

    # Create a checkpoint (for D-Mail time-travel)
    # On first run, this creates checkpoint 0
    await self._checkpoint()

    # Add the user's message to the conversation history
    await self._context.append_message(user_message)
    logger.debug("Appended user message to context")

    # Enter the agent loop
    return await self._agent_loop()
```

**Key points:**
- Message capability checking prevents sending images to text-only models
- The checkpoint is created *before* the user message is appended, so a D-Mail revert goes back to *before* the user's question

## Method 3: `_agent_loop()` --- The Core Loop

```python
async def _agent_loop(self) -> TurnOutcome:
    """The main agent loop for one run."""
    assert self._runtime.llm is not None

    # Wait for MCP tools to finish loading (they load in the background)
    if isinstance(self._agent.toolset, KimiToolset):
        await self._agent.toolset.wait_for_mcp_tools()

    # This inner function runs concurrently during each step
    # It bridges approval requests from Soul to Wire
    async def _pipe_approval_to_wire():
        while True:
            request = await self._approval.fetch_request()
            wire_request = ApprovalRequest(
                id=request.id,
                action=request.action,
                description=request.description,
                sender=request.sender,
                tool_call_id=request.tool_call_id,
                display=request.display,
            )
            wire_send(wire_request)
            resp = await wire_request.wait()
            self._approval.resolve_request(request.id, resp)
            wire_send(ApprovalResponse(request_id=request.id, response=resp))

    step_no = 0
    while True:
        step_no += 1
        # Safety limit: prevent infinite loops
        if step_no > self._loop_control.max_steps_per_turn:
            raise MaxStepsReached(self._loop_control.max_steps_per_turn)

        wire_send(StepBegin(n=step_no))

        # Start piping approvals concurrently
        approval_task = asyncio.create_task(_pipe_approval_to_wire())

        back_to_the_future: BackToTheFuture | None = None
        step_outcome: StepOutcome | None = None

        try:
            # Check if context needs compaction
            reserved = self._loop_control.reserved_context_size
            if self._context.token_count + reserved >= self._runtime.llm.max_context_size:
                logger.info("Context too long, compacting...")
                await self.compact_context()

            # Create a checkpoint for this step
            logger.debug("Beginning step {step_no}", step_no=step_no)
            await self._checkpoint()
            self._denwa_renji.set_n_checkpoints(self._context.n_checkpoints)

            # Execute one step (one LLM call + tool execution)
            step_outcome = await self._step()

        except BackToTheFuture as e:
            # D-Mail triggered: we need to revert context
            back_to_the_future = e
        except Exception:
            wire_send(StepInterrupted())
            raise
        finally:
            # Always clean up the approval piping task
            approval_task.cancel()
            with suppress(asyncio.CancelledError):
                try:
                    await approval_task
                except Exception:
                    logger.exception("Approval piping task failed")

        # If step completed normally, check if we should exit
        if step_outcome is not None:
            final_message = (
                step_outcome.assistant_message
                if step_outcome.stop_reason == "no_tool_calls"
                else None
            )
            return TurnOutcome(
                stop_reason=step_outcome.stop_reason,
                final_message=final_message,
                step_count=step_no,
            )

        # If D-Mail was triggered, revert and continue
        if back_to_the_future is not None:
            await self._context.revert_to(back_to_the_future.checkpoint_id)
            await self._checkpoint()
            await self._context.append_message(back_to_the_future.messages)
```

**Key points:**
- The approval task is created fresh for each step and cancelled after
- `BackToTheFuture` is raised by `_step()` and caught here to revert context
- The loop continues until `_step()` returns a `StepOutcome` (non-None)

## Method 4: `_step()` --- One LLM Call

```python
async def _step(self) -> StepOutcome | None:
    """Run a single step and return a stop outcome, or None to continue."""
    assert self._runtime.llm is not None
    chat_provider = self._runtime.llm.chat_provider

    # Wrap the LLM call in retry logic
    @tenacity.retry(
        retry=retry_if_exception(self._is_retryable_error),
        before_sleep=partial(self._retry_log, "step"),
        wait=wait_exponential_jitter(initial=0.3, max=5, jitter=0.5),
        stop=stop_after_attempt(self._loop_control.max_retries_per_step),
        reraise=True,
    )
    async def _kosong_step_with_retry() -> StepResult:
        # This is the core LLM call
        return await kosong.step(
            chat_provider,           # which LLM to call
            self._agent.system_prompt,  # the system prompt
            self._agent.toolset,     # available tools (with JSON schemas)
            self._context.history,   # full conversation history
            on_message_part=wire_send,  # callback: stream parts to Wire
            on_tool_result=wire_send,   # callback: send tool results to Wire
        )

    result = await _kosong_step_with_retry()

    # Update status with token usage
    status_update = StatusUpdate(token_usage=result.usage, message_id=result.id)
    if result.usage is not None:
        await self._context.update_token_count(result.usage.input)
        status_update.context_usage = self.status.context_usage
    wire_send(status_update)

    # Wait for all tool executions to complete
    results = await result.tool_results()

    # Add assistant message and tool results to context (shielded from cancellation)
    await asyncio.shield(self._grow_context(result, results))

    # If any tool was rejected, stop the loop
    rejected = any(isinstance(result.return_value, ToolRejectedError) for result in results)
    if rejected:
        _ = self._denwa_renji.fetch_pending_dmail()
        return StepOutcome(stop_reason="tool_rejected", assistant_message=result.message)

    # Check for pending D-Mail (time-travel request)
    if dmail := self._denwa_renji.fetch_pending_dmail():
        raise BackToTheFuture(
            dmail.checkpoint_id,
            [Message(role="user", content=[
                system("You just got a D-Mail from your future self. ...")
            ])],
        )

    # If there were tool calls, continue the loop (return None)
    # If no tool calls, the agent is done (return StepOutcome)
    if result.tool_calls:
        return None
    return StepOutcome(stop_reason="no_tool_calls", assistant_message=result.message)
```

**Key points:**
- `kosong.step()` does the heavy lifting: calls the LLM, streams the response, dispatches tools
- `on_message_part=wire_send` enables real-time streaming to the UI
- `asyncio.shield()` protects context growth from cancellation (ensures consistency)
- The `BackToTheFuture` exception is how D-Mail triggers a context revert

## The Data Classes

```python
@dataclass(frozen=True, slots=True)
class StepOutcome:
    stop_reason: Literal["no_tool_calls", "tool_rejected"]
    assistant_message: Message

@dataclass(frozen=True, slots=True)
class TurnOutcome:
    stop_reason: StepStopReason
    final_message: Message | None
    step_count: int
```

## Why This Matters for Building Your Own

The four-level nesting (run → turn → loop → step) might seem like overkill for a minimal implementation, but each level handles a distinct concern:

- **run:** Entry point, slash commands, event framing
- **turn:** Message validation, checkpointing
- **loop:** Iteration control, compaction, D-Mail
- **step:** LLM call, retry logic, tool execution

Start with just a loop and a step. Add the other levels as you need them.

---

**Next:** [03_connecting_soul_to_ui.md](./03_connecting_soul_to_ui.md) --- How the agent and UI run concurrently
