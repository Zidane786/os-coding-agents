# Context Compaction

> **What is this?** How the system handles conversations that grow too large for the LLM's context window by using LLM-based summarization to compress older messages.

---

## The Problem

Every LLM has a maximum context window (see [Glossary](../GLOSSARY.md)) --- typically 128K or 200K tokens. A long coding session can easily exceed this:
- System prompt: ~2,000 tokens
- Tool definitions: ~5,000 tokens
- Each file read: ~500-2,000 tokens
- Each tool result: ~100-1,000 tokens
- After 20+ steps: context is full

When context is full, the LLM API rejects the request.

## When Compaction Triggers

Checked at the start of every step in `_agent_loop()`:

```python
reserved = self._loop_control.reserved_context_size
if self._context.token_count + reserved >= self._runtime.llm.max_context_size:
    await self.compact_context()
```

The `reserved_context_size` ensures there's room for the next LLM response plus tool results. Without this buffer, the LLM might generate a response that doesn't fit.

## The Compaction Algorithm

**Source:** `src/kimi_cli/soul/compaction.py` --- `SimpleCompaction`

### Step 1: Split Messages

```python
def prepare(self, messages):
    # Keep the last 2 user/assistant exchanges verbatim
    # Everything before that gets summarized

    # Find where to split: walk backwards, count 2 user/assistant messages
    preserve_start_index = ...

    to_compact = history[:preserve_start_index]   # Old messages → summarize
    to_preserve = history[preserve_start_index:]   # Recent messages → keep as-is
```

Why keep 2 recent exchanges? The LLM needs immediate context to understand what it was doing. Summarizing everything would lose the current train of thought.

### Step 2: Format for Summarization

The older messages are formatted into a single prompt:

```python
compact_message = Message(role="user", content=[])
for i, msg in enumerate(to_compact):
    compact_message.content.append(
        TextPart(text=f"## Message {i + 1}\nRole: {msg.role}\nContent:\n")
    )
    compact_message.content.extend(
        part for part in msg.content if not isinstance(part, ThinkPart)
    )
compact_message.content.append(TextPart(text="\n" + prompts.COMPACT))
```

Thinking parts are excluded from compaction input (they're internal reasoning that doesn't need to be preserved).

### Step 3: LLM Summarization

```python
result = await kosong.step(
    chat_provider=llm.chat_provider,
    system_prompt="You are a helpful assistant that compacts conversation context.",
    toolset=EmptyToolset(),  # No tools needed for summarization
    history=[compact_message],
)
```

The LLM is called with a special compaction prompt that asks it to summarize the older messages.

### Step 4: Rebuild Context

```python
compacted_messages = [
    Message(role="user", content=[
        system("Previous context has been compacted. Here is the compaction output:"),
        *result.message.content,  # The summary
    ]),
    *to_preserve,  # The recent messages (kept verbatim)
]
```

The new context is: `[summary of old messages] + [recent 2 exchanges]`.

### Step 5: Replace Context

```python
await self._context.clear()       # Rotate old file, clear in-memory
await self._checkpoint()           # New checkpoint
await self._context.append_message(compacted_messages)  # Write new context
```

## The Compaction Prompt

Located in `src/kimi_cli/prompts/compact.md`, the prompt instructs the LLM to preserve:

1. **Current task state** --- What the user asked for and what's been done
2. **Errors and solutions** --- What went wrong and how it was fixed
3. **Code evolution** --- Final versions of code (not every intermediate step)
4. **System context** --- Working directory, file paths, environment details
5. **Design decisions** --- Important choices made during the conversation
6. **TODO items** --- Unfinished work

The output is structured markdown sections.

## Compaction Wire Events

The UI shows compaction status:

```python
wire_send(CompactionBegin())   # UI shows "Compacting context..."
compacted_messages = await _compact_with_retry()
wire_send(CompactionEnd())     # UI shows "Context compacted"
```

## Retry Logic

Compaction uses the same retry logic as regular steps:

```python
@tenacity.retry(
    retry=retry_if_exception(self._is_retryable_error),
    wait=wait_exponential_jitter(initial=0.3, max=5, jitter=0.5),
    stop=stop_after_attempt(self._loop_control.max_retries_per_step),
    reraise=True,
)
async def _compact_with_retry():
    return await self._compaction.compact(self._context.history, self._runtime.llm)
```

## Why This Matters for Building Your Own

Context management is one of the most important challenges in building an agentic CLI:

1. **Track token usage** --- Know when you're approaching the limit
2. **Start with a simple strategy** --- Keep recent messages, summarize old ones
3. **Preserve recent context** --- The last 2-4 exchanges are critical for coherence
4. **Use the LLM for summarization** --- It knows what's important better than any heuristic
5. **An alternative starting point** --- A simpler approach is a "sliding window" (just drop the oldest messages), but this loses important context

---

**Next:** [../10_system_prompt/01_prompt_engineering_for_agents.md](../10_system_prompt/01_prompt_engineering_for_agents.md) --- How the system prompt is designed
