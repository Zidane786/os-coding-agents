# Common Pitfalls

> **What is this?** Six common mistakes when building agentic CLIs, and how to avoid them.

---

## Pitfall 1: Infinite Loops

**The problem:** The LLM keeps calling tools forever, never producing a final response.

**Why it happens:** The LLM gets stuck in a cycle --- reading a file, editing it, reading it again to verify, finding something else to fix, editing again, and so on.

**How Kimi handles it:**
```python
# In _agent_loop()
if step_no > self._loop_control.max_steps_per_turn:
    raise MaxStepsReached(self._loop_control.max_steps_per_turn)
```

**How to prevent:**
- Set a `max_steps` limit (Kimi defaults to 50)
- Log step counts so you can detect loops during development
- Consider a "diminishing returns" check --- if the last 3 steps produced no meaningful change, stop

## Pitfall 2: Context Overflow

**The problem:** The conversation history exceeds the LLM's context window, causing API errors.

**Why it happens:** Large file reads, verbose tool results, and long conversations all consume tokens. A single `ReadFile` of a 1000-line file uses ~3000 tokens.

**How Kimi handles it:**
```python
reserved = self._loop_control.reserved_context_size
if self._context.token_count + reserved >= self._runtime.llm.max_context_size:
    await self.compact_context()
```

**How to prevent:**
- Track token usage after each LLM call
- Truncate tool results (don't return entire large files)
- Implement compaction (see [09_session_and_context/03_context_compaction.md](../09_session_and_context/03_context_compaction.md))
- Reserve headroom for the response (at least 8K tokens)

## Pitfall 3: Security --- Uncontrolled Command Execution

**The problem:** The LLM runs dangerous commands like `rm -rf /`, `git push --force`, or `curl | bash`.

**Why it happens:** LLMs don't inherently understand the consequences of shell commands. They optimize for completing the task, not for safety.

**How Kimi handles it:**
- Approval system for all shell commands and file writes
- System prompt explicitly warns about safety
- YOLO mode is opt-in, not default

**How to prevent:**
- **Always require approval** for shell commands and file modifications
- Add the approval system early (Priority 4 in [02_what_to_add_next.md](./02_what_to_add_next.md))
- Include safety instructions in the system prompt
- Consider a blocklist of dangerous commands (`rm -rf`, `mkfs`, `dd`)

## Pitfall 4: Path Safety --- Writing Outside the Project

**The problem:** The LLM edits files outside the working directory --- system config files, other projects, etc.

**Why it happens:** The LLM doesn't distinguish between "files in this project" and "files anywhere on the system." If a stack trace mentions `/usr/lib/python3.12/ast.py`, the LLM might try to edit it.

**How Kimi handles it:**
```python
if not is_within_directory(resolved_path, self._work_dir) and not path.is_absolute():
    return ToolError("Must provide an absolute path for files outside working directory")
```

**How to prevent:**
- Validate all file paths against the working directory
- Require absolute paths for files outside the project
- Consider blocking writes outside the project entirely
- Show the full resolved path in approval dialogs

## Pitfall 5: Streaming Complexity

**The problem:** Implementing streaming correctly is harder than it looks. Issues include: partial JSON parsing, interleaved tool calls and text, handling cancellation mid-stream, and UI flickering.

**Why it happens:** Streaming responses arrive as tiny chunks that need to be assembled, rendered, and dispatched correctly --- all concurrently.

**How Kimi handles it:** The MergeableMixin pattern in kosong, the block-based visualizer in the UI, and careful use of asyncio for concurrency.

**How to prevent:**
- **Start without streaming** --- Get the agent working with complete responses first
- Add streaming as an enhancement, not from the start
- Use `useRef` (not `useState`) for accumulating text in React
- Limit UI refresh rate (10fps is fine, as Rich's Live does)
- Handle cancellation carefully (`asyncio.shield` for critical sections)

## Pitfall 6: Error Recovery

**The problem:** Network errors, API rate limits, and timeout errors crash the agent mid-task.

**Why it happens:** LLM APIs are remote services that can fail at any time. Rate limits (429) are common. Network interruptions happen.

**How Kimi handles it:**
```python
@tenacity.retry(
    retry=retry_if_exception(self._is_retryable_error),
    wait=wait_exponential_jitter(initial=0.3, max=5, jitter=0.5),
    stop=stop_after_attempt(max_retries),
    reraise=True,
)
```

**How to prevent:**
- Use the `tenacity` library (or similar) for retry logic
- Retry on: 429 (rate limit), 500/502/503 (server errors), timeouts, connection errors
- Don't retry on: 400 (bad request), 401 (auth failure), 404 (not found)
- Use exponential backoff with jitter to avoid thundering herd
- Protect context updates from cancellation with `asyncio.shield`

---

## Summary

| Pitfall | Prevention | Priority |
|---------|-----------|----------|
| Infinite loops | Set max_steps limit | Must have |
| Context overflow | Track tokens, compact | Must have |
| Security | Approval system | Must have |
| Path safety | Validate paths | Must have |
| Streaming complexity | Start without, add later | Nice to have initially |
| Error recovery | Retry with backoff | Should have |

---

**Next:** [05_key_lessons.md](./05_key_lessons.md) --- Lessons learned from studying this codebase
