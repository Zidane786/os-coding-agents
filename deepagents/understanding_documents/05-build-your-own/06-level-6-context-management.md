# Level 6: Context Management

> Prerequisite: [Level 5](05-level-5-human-in-the-loop.md)
>
> Next: [Level 7: Sub-Agents](07-level-7-sub-agents.md)

---

## Goal

Handle long conversations that exceed the LLM's context window. By the end
of this level your agent can run for hundreds of turns without crashing or
losing coherence.

---

## The Problem

LLMs have fixed context windows. Claude has 200K input tokens, GPT-4o has
128K, and smaller models may only have 8K-32K. Every message in the
conversation -- user messages, assistant messages, tool calls, tool results --
consumes tokens. A long coding session where the agent reads dozens of files,
makes many edits, and runs tests will quickly fill up even the largest context
window.

When the context overflows, one of three things happens:
1. The API returns an error (most common)
2. The oldest messages are silently dropped by the provider
3. The model's quality degrades as it cannot attend to all the information

None of these are acceptable. You need an active strategy.

---

## Step 1: Token Counting

Before you can manage context, you need to measure it. Token counting tells
you how close you are to the limit.

### Python

```python
# For OpenAI models -- exact token counts
import tiktoken

def count_tokens_openai(messages: list[dict], model: str = "gpt-4o") -> int:
    encoding = tiktoken.encoding_for_model(model)
    total = 0
    for msg in messages:
        # Every message has overhead tokens for role, separators, etc.
        total += 4  # approximate per-message overhead
        total += len(encoding.encode(msg["content"]))
    return total

# For any model -- approximate but fast
from langchain_core.messages.utils import count_tokens_approximately

token_count = count_tokens_approximately(messages)
```

**Packages:** `tiktoken`, `langchain-core`

### JavaScript

```javascript
// Using tiktoken (JS port)
import { encoding_for_model } from "tiktoken";

function countTokens(messages, model = "gpt-4o") {
  const enc = encoding_for_model(model);
  let total = 0;
  for (const msg of messages) {
    total += 4; // per-message overhead
    total += enc.encode(msg.content).length;
  }
  enc.free(); // important: free WASM memory
  return total;
}
```

**Packages:** `tiktoken` (npm), `gpt-tokenizer` (lighter alternative)

### Go

```go
import "github.com/pkoukk/tiktoken-go"

func countTokens(messages []Message, model string) (int, error) {
    tkm, err := tiktoken.EncodingForModel(model)
    if err != nil {
        return 0, err
    }
    total := 0
    for _, msg := range messages {
        total += 4 // per-message overhead
        total += len(tkm.Encode(msg.Content, nil, nil))
    }
    return total, nil
}
```

**Package:** `github.com/pkoukk/tiktoken-go`

---

## Step 2: Deciding When to Summarize

You need a threshold that triggers summarization before the context window is
actually full. There are three common approaches:

| Strategy | Example | Pros | Cons |
|----------|---------|------|------|
| Fraction of max tokens | 85% of 200K = 170K | Adapts to model | Requires knowing model limits |
| Fixed token count | 170,000 tokens | Simple | Breaks if you switch models |
| Message count | 50 messages | Very simple | Token count varies wildly per message |

Deep Agents uses **fraction-based** triggering by default: 85% of the model's
`max_input_tokens`. This is computed automatically from the model's profile:

```python
# From libs/deepagents/deepagents/middleware/summarization.py
trigger = ("fraction", 0.85)  # Summarize at 85% capacity
keep    = ("fraction", 0.10)  # Keep most recent 10% of messages
```

If the model does not expose a profile (e.g., a custom or self-hosted model),
Deep Agents falls back to fixed thresholds:

```python
trigger = ("tokens", 170000)
keep    = ("messages", 6)
```

---

## Step 3: The Summarization Process

When the threshold is exceeded, here is the step-by-step process:

### 3a. Truncate Large Tool Arguments in Old Messages

Before even considering full summarization, trim bloated messages. File write
and edit tool calls often contain entire file contents in their arguments,
consuming thousands of tokens for information the model no longer needs.

```python
def truncate_old_tool_args(messages, keep_recent=6, max_arg_length=2000):
    """Replace long tool arguments in old messages with truncated versions."""
    cutoff = len(messages) - keep_recent
    for i in range(cutoff):
        msg = messages[i]
        if hasattr(msg, "tool_calls"):
            for call in msg.tool_calls:
                for key, value in call["args"].items():
                    if isinstance(value, str) and len(value) > max_arg_length:
                        call["args"][key] = value[:20] + "...(truncated)"
    return messages
```

This alone can recover significant token space without losing any context
about *what* the agent did (the tool name and file path are preserved).

### 3b. Save Old Messages to a File

Before discarding old messages, persist them so the agent can look them up
later if needed:

```python
def offload_messages_to_file(backend, thread_id, messages_to_evict):
    """Save evicted messages as markdown for later retrieval."""
    from datetime import datetime, UTC

    content = f"## Summarized at {datetime.now(UTC).isoformat()}\n\n"
    for msg in messages_to_evict:
        role = msg.__class__.__name__.replace("Message", "")
        content += f"### {role}\n{msg.content}\n\n"

    file_path = f"/conversation_history/{thread_id}.md"
    backend.write_file(file_path, content)
    return file_path
```

### 3c. Generate a Summary with the LLM

Use the LLM itself to create a concise summary of the evicted messages:

```python
def summarize_messages(model, messages_to_evict):
    """Ask the LLM to summarize old conversation messages."""
    buffer = get_buffer_string(messages_to_evict)
    summary_prompt = (
        "Summarize this conversation excerpt concisely. "
        "Include: key decisions, files modified, current task state, "
        "and any important context the agent will need going forward.\n\n"
        f"{buffer}"
    )
    response = model.invoke([HumanMessage(summary_prompt)])
    return response.content
```

### 3d. Replace Old Messages with Summary

Construct a new message list: the summary (with a pointer to the full history
file) followed by the recent messages that were kept:

```python
def build_summarized_messages(summary_text, history_file_path, recent_messages):
    """Build new message list with summary replacing old messages."""
    summary_message = HumanMessage(
        content=(
            "You are in the middle of a conversation that has been summarized.\n\n"
            f"The full history has been saved to {history_file_path} "
            "should you need to refer back to it for details.\n\n"
            f"<summary>\n{summary_text}\n</summary>"
        )
    )
    return [summary_message] + recent_messages
```

---

## Putting It All Together

Here is the complete context management flow in pseudocode:

```python
def manage_context(messages, model, backend, thread_id):
    """Full context management pipeline."""
    # Step 1: Count tokens
    token_count = count_tokens(messages)
    max_tokens = model.max_input_tokens  # e.g., 200000

    # Step 2: Truncate large tool args (lightweight optimization)
    if token_count > max_tokens * 0.85:
        messages = truncate_old_tool_args(messages, keep_recent=6)
        token_count = count_tokens(messages)

    # Step 3: Full summarization if still over threshold
    if token_count > max_tokens * 0.85:
        keep_count = max(6, int(len(messages) * 0.10))
        messages_to_evict = messages[:-keep_count]
        recent_messages = messages[-keep_count:]

        # Save full history
        history_path = offload_messages_to_file(
            backend, thread_id, messages_to_evict
        )

        # Generate summary
        summary = summarize_messages(model, messages_to_evict)

        # Replace old messages with summary
        messages = build_summarized_messages(
            summary, history_path, recent_messages
        )

    return messages
```

---

## How Deep Agents Does It

Deep Agents implements this as `SummarizationMiddleware`, which extends
LangChain's `BaseSummarizationMiddleware`:

**Source:** `libs/deepagents/deepagents/middleware/summarization.py`

Key design decisions:
- **Middleware pattern**: context management runs automatically before every
  LLM call via the `before_model()` hook -- no manual intervention needed.
- **Configurable triggers**: supports fraction, token count, or message count
  thresholds via the `ContextSize` union type.
- **Two-phase optimization**: argument truncation runs first (cheap), full
  summarization only triggers if truncation was not enough.
- **History preservation**: evicted messages are appended to
  `/conversation_history/{thread_id}.md` on the backend, so the agent can
  `read_file` to retrieve old context if needed.
- **Idempotent**: previous summary messages are filtered out before offloading
  to avoid redundant storage.

---

## Common Pitfalls

1. **Summarizing too aggressively**: If you keep too few recent messages, the
   agent loses the immediate context it needs. Start with keeping 10% and
   adjust based on your use case.
2. **Not saving full history**: If you discard messages without saving them,
   the agent has no way to recover details it might need later.
3. **Counting tokens incorrectly**: Different models tokenize differently.
   An approximate count is fine for threshold detection -- you do not need
   exact precision.
4. **Forgetting tool message pairs**: When partitioning messages, ensure you
   do not split an AIMessage with tool_calls from its corresponding
   ToolMessages. These must stay together or the conversation becomes invalid.

---

## What You Learned

- LLMs have fixed context windows that long coding sessions will overflow
- Token counting libraries let you measure how close you are to the limit
- A threshold-based trigger (85% of capacity) gives you room to act
- The two-phase approach (truncate args first, then summarize) is efficient
- Always save full history to a file before discarding messages
- The LLM itself can generate concise summaries of evicted context

---

> Next: [Level 7: Sub-Agents](07-level-7-sub-agents.md) -- Spawn isolated agents for complex sub-tasks.
