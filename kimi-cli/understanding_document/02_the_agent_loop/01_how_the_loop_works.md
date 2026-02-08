# How the Agent Loop Works

> **What is this?** A high-level explanation of the agent loop --- the core mechanism that makes an AI coding agent actually do things. This is the single most important concept in the entire system.

---

## The Concept

The agent loop is a repeating cycle:

1. **Send** the conversation history (including tool results) to the LLM
2. **Receive** the LLM's response (which may include tool calls)
3. **Execute** any requested tool calls
4. **Append** everything to the conversation history
5. **Decide:** if there are tool calls, go back to step 1. If not, stop.

That's it. Every agentic CLI, regardless of implementation, follows this pattern.

```
         ┌──────────────────────────────┐
         │                              │
         ▼                              │
  ┌─────────────┐    ┌──────────┐      │
  │  Call LLM    │───►│ Got tool │──Yes─┘
  │  with history│    │  calls?  │
  └─────────────┘    └────┬─────┘
                          │ No
                          ▼
                    ┌──────────┐
                    │   Done   │
                    │ (return) │
                    └──────────┘
```

## Key Classes in Kimi CLI

| Class | File | Role |
|-------|------|------|
| `KimiSoul` | `src/kimi_cli/soul/kimisoul.py` | Implements the loop. Contains `run()`, `_turn()`, `_agent_loop()`, `_step()` |
| `Agent` | `src/kimi_cli/soul/agent.py` | Holds the loaded agent: system prompt, toolset, runtime |
| `Runtime` | `src/kimi_cli/soul/agent.py` | Everything the agent needs at runtime: LLM, config, session, approval |
| `Context` | `src/kimi_cli/soul/context.py` | Conversation history with JSONL persistence |
| `KimiToolset` | `src/kimi_cli/soul/toolset.py` | Registry of all available tools |
| `StepResult` | `packages/kosong/src/kosong/__init__.py` | Return value of one LLM call: message + tool calls + usage |

## The Four Levels

The loop is structured in four nested levels:

### Level 1: `run(user_input)` --- Entry Point
This is what the UI calls. It:
- Refreshes OAuth tokens
- Sends a `TurnBegin` event to the Wire
- Checks if the input is a slash command (handles it directly if so)
- Checks if the Ralph loop is enabled (wraps the turn in a repeat loop if so)
- Otherwise, calls `_turn()`
- Sends a `TurnEnd` event when done

### Level 2: `_turn(user_message)` --- One Conversation Turn
A "turn" is one user message and the agent's complete response. It:
- Validates the user message (checks model capabilities)
- Creates a checkpoint in the context (for D-Mail revert)
- Appends the user message to history
- Calls `_agent_loop()`

### Level 3: `_agent_loop()` --- The Core Loop
This is where the magic happens. It loops indefinitely:
1. Checks step count against `max_steps_per_turn` (safety limit)
2. Sends `StepBegin` event
3. Starts an approval-piping task (bridges approval requests to the Wire)
4. Checks if context is too large → triggers compaction if needed
5. Creates a checkpoint
6. Calls `_step()`
7. If `_step()` returns `None` → continue looping (more tool calls to make)
8. If `_step()` returns a `StepOutcome` → exit the loop
9. If `BackToTheFuture` exception → revert context and continue

### Level 4: `_step()` --- One LLM Call
A single step:
1. Calls `kosong.step()` to get one LLM response
2. Updates token usage
3. Awaits all tool results
4. Grows the context (appends assistant message + tool results)
5. Checks for D-Mail (time-travel revert)
6. Returns `None` if tool calls were made (loop continues) or `StepOutcome` if done

## Stop Conditions

The loop stops when:

| Condition | What Happens |
|-----------|-------------|
| **No tool calls** | The LLM responded with text only → loop exits normally |
| **Tool rejected** | User rejected a tool action → loop exits with "tool_rejected" |
| **Max steps reached** | Safety limit hit → `MaxStepsReached` exception raised |
| **Error** | API error, connection error, etc. → exception propagated |
| **User interrupt** | Ctrl+C → `asyncio.CancelledError` → loop stops |

## Retry Logic

The `_step()` method wraps the LLM call in retry logic using the `tenacity` library (see [Glossary](../GLOSSARY.md)):

- **Retryable errors:** Connection errors, timeouts, empty responses, rate limits (429), server errors (500, 502, 503)
- **Strategy:** Exponential backoff with jitter (start at 0.3s, max 5s, 0.5s jitter)
- **Max attempts:** Configured by `max_retries_per_step` (from config)
- **Non-retryable:** Everything else (bad request, auth failure, etc.)

## Approval Piping

During each step, a concurrent task pipes approval requests from the Soul to the Wire:

```python
async def _pipe_approval_to_wire():
    while True:
        request = await self._approval.fetch_request()  # waits for a tool to request approval
        wire_send(ApprovalRequest(...))                  # sends to UI via Wire
        resp = await wire_request.wait()                 # waits for user response
        self._approval.resolve_request(request.id, resp) # resolves the Future
```

This runs concurrently with `_step()`, so the UI can show approval dialogs while tools are being processed.

## Why This Matters for Building Your Own

The agent loop is the first thing you should implement. In its simplest form:

```python
while True:
    response = await llm.call(history)
    history.append(response.message)

    if not response.tool_calls:
        break  # Done!

    for tool_call in response.tool_calls:
        result = await execute_tool(tool_call)
        history.append(tool_result_message(result))
```

Everything in Kimi's implementation (retries, approval, checkpoints, compaction) is built on top of this simple pattern.

---

**Next:** [02_line_by_line_walkthrough.md](./02_line_by_line_walkthrough.md) --- Code-level walkthrough of each method
