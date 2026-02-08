# Token Counting

> **What is this?** How Kimi CLI tracks token usage, why it matters for context management, and how it prevents context overflow.

---

## What Are Tokens?

Tokens are the units LLMs process. Roughly:
- 1 token ≈ 4 characters of English text
- 1 token ≈ 0.75 words
- `"Hello, world!"` = ~3 tokens
- A 100-line Python file ≈ 500-1000 tokens

Every LLM has a **context window** (see [Glossary](../GLOSSARY.md)) --- the maximum number of tokens it can process in a single request. This includes:
- System prompt
- All conversation history (user messages, assistant messages, tool results)
- Tool definitions (JSON schemas)
- The new response being generated

If you exceed the context window, the API returns an error.

## The TokenUsage Model

Kosong defines token usage tracking in `packages/kosong/src/kosong/chat_provider/__init__.py`:

```python
class TokenUsage(BaseModel):
    input: int      # Tokens in the request (prompt + history + tools)
    output: int     # Tokens in the response (text + tool calls)
    total: int      # input + output
```

Most LLM APIs return this information with each response.

## How Tokens Are Tracked

### After Each Step

When `kosong.step()` returns, the `StepResult` includes a `TokenUsage`:

```python
# In src/kimi_cli/soul/kimisoul.py → _step()
result = await _kosong_step_with_retry()

if result.usage is not None:
    # Update the context's token count with the input tokens
    # This tells us how many tokens the current history consumes
    await self._context.update_token_count(result.usage.input)
```

The **input** token count is stored because it tells us the current size of our context. If `result.usage.input` is 50,000 and the model's limit is 64,000, we know we're using about 78% of our context window.

### In the Context

The `Context` class persists the token count to the JSONL file:

```python
# In src/kimi_cli/soul/context.py
async def update_token_count(self, token_count: int):
    self._token_count = token_count
    async with aiofiles.open(self._file_backend, "a") as f:
        await f.write(json.dumps({"role": "_usage", "token_count": token_count}) + "\n")
```

The `_usage` lines in `context.jsonl` look like:
```json
{"role": "_usage", "token_count": 12847}
```

These are metadata lines (not real messages) that track the running token count.

### Status Updates via Wire

Token usage is sent to the UI via status updates:

```python
status_update = StatusUpdate(
    token_usage=result.usage,      # Raw usage numbers
    message_id=result.id,
    context_usage=self.status.context_usage,  # Percentage (0.0 to 1.0)
)
wire_send(status_update)
```

The UI can display this as "Context: 78% used" or similar.

## Why Token Counting Matters

### 1. Context Overflow Prevention

If the context gets too large, the LLM API will reject the request. The agent loop checks before each step:

```python
# In _agent_loop()
reserved = self._loop_control.reserved_context_size
if self._context.token_count + reserved >= self._runtime.llm.max_context_size:
    await self.compact_context()  # Summarize older messages
```

The `reserved_context_size` ensures there's room for the next response.

### 2. Cost Tracking

LLM APIs charge per token. Knowing the exact usage per step helps users understand costs:
- Input tokens (usually cheaper)
- Output tokens (usually more expensive)
- Total per turn and per session

### 3. Session Resumption

When resuming a session, the stored token count tells the system how much context space is already used, without re-counting every message.

## Context Usage Calculation

```python
# In src/kimi_cli/soul/kimisoul.py
@property
def _context_usage(self) -> float:
    if self._runtime.llm is not None:
        return self._context.token_count / self._runtime.llm.max_context_size
    return 0.0
```

This is a simple ratio: current tokens / max tokens. When it approaches 1.0, compaction triggers.

## Why This Matters for Building Your Own

Token management is one of the most common sources of bugs in agentic systems:

1. **Always track usage** --- Most LLM APIs return token counts for free
2. **Implement compaction** --- Without it, long conversations will crash
3. **Reserve headroom** --- Leave space for the response + tool results
4. **Show usage to users** --- Helps them understand when/why compaction happens

See [09_session_and_context/03_context_compaction.md](../09_session_and_context/03_context_compaction.md) for how compaction works.

---

**Next:** [../04_tool_system/01_how_tools_are_defined.md](../04_tool_system/01_how_tools_are_defined.md) --- How tools go from Python classes to LLM-callable functions
