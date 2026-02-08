# Streaming Responses

## Why Streaming Matters

Without streaming, the user types a prompt and stares at a blank screen for 5-30 seconds until the full response arrives. With streaming, text appears word-by-word as the LLM generates it — like watching someone type.

Streaming is critical for user experience in a coding CLI.

---

## How Streaming Works End-to-End

```
OpenAI API                    Core                         TUI
    │                          │                            │
    │ ──SSE event──→           │                            │
    │ "I can"                  │ ──AgentMessageDelta──→     │
    │                          │                            │ renders "I can"
    │ ──SSE event──→           │                            │
    │ " see the"               │ ──AgentMessageDelta──→     │
    │                          │                            │ renders " see the"
    │ ──SSE event──→           │                            │
    │ " bug"                   │ ──AgentMessageDelta──→     │
    │                          │                            │ renders " bug"
    │                          │                            │
    │ ──item.done──→           │                            │
    │ (tool_call:              │ ──ExecCommandBegin──→      │
    │  apply_patch)            │                            │ shows "applying patch..."
    │                          │                            │
    │                          │ (executes tool)            │
    │                          │                            │
    │                          │ ──ExecCommandEnd──→        │
    │                          │                            │ shows result + diff
```

---

## The Streaming Pipeline in Detail

### 1. API Layer: Server-Sent Events (SSE)

The OpenAI API sends response chunks as SSE events over HTTP or WebSocket:

```
event: response.output_text.delta
data: {"delta": "I can see"}

event: response.output_text.delta
data: {"delta": " the bug in"}

event: response.output_text.delta
data: {"delta": " auth.rs"}
```

Each event contains a small chunk of text (usually a few tokens).

### 2. Core Layer: Event Processing

**File:** `codex-rs/core/src/codex.rs` (in `try_run_sampling_request()`)

As SSE events arrive, the core processes each one:

- **`OutputTextDelta`** → Emits an `AgentMessageDeltaEvent` to the UI. This carries the text chunk.
- **`OutputItemDone(tool_call)`** → A complete tool call was received. Routes to tool orchestrator.
- **`OutputItemDone(message)`** → The complete agent message is done.
- **`ResponseCompleted`** → The entire response is finished. Includes token usage stats.

### 3. TUI Layer: Smooth Rendering

**Files:** `codex-rs/tui/src/streaming/`

The TUI doesn't just dump text to the screen. It has a sophisticated rendering pipeline:

#### MarkdownStreamCollector
- Buffers incoming text chunks
- Waits for complete lines (newline characters) before rendering
- Why? Markdown can't be parsed mid-line. A `**` could be the start of bold or just two asterisks.

#### QueuedLine
- Each completed line gets a timestamp
- Lines are queued for smooth rendering

#### CommitTick (the typing animation)
- **Policy:** Drain one line per frame (~16ms = 60 FPS)
- **Pressure handling:** If lines are backing up (model is faster than display), drain multiple lines per frame
- **Result:** Smooth, consistent "typing" effect regardless of API speed

#### The drain policy:
```
Queue has 1 line, age < 16ms  → Wait (show next frame)
Queue has 1 line, age > 16ms  → Drain 1 line
Queue has 5+ lines            → Drain 2-3 lines per frame (catch up)
Queue has 20+ lines           → Drain all (too far behind)
```

---

## Stream Error Recovery

### Connection Drops
If the WebSocket or HTTP connection drops mid-stream:
1. Detect the drop (no events for `stream_idle_timeout_ms`)
2. Attempt reconnection (up to `stream_max_retries`)
3. If reconnected: continue from where we left off
4. If all retries fail: report error to user

### Idle Timeout
If the API stops sending events but the connection is alive:
- Default timeout: 300,000ms (5 minutes)
- After timeout: close connection, report error
- Configurable per provider

---

## Streaming Tool Outputs

Shell command output also streams:

```
Agent calls: shell("cargo test")
     │
     ▼
ExecCommandBeginEvent → TUI shows "$ cargo test" with spinner
     │
     ▼  (as output arrives)
ExecCommandOutputDeltaEvent → TUI appends output lines
ExecCommandOutputDeltaEvent → TUI appends more lines
     │
     ▼  (command finishes)
ExecCommandEndEvent → TUI shows exit code + duration
```

**Output limits:**
- Max output: 1 MiB per command
- Max delta events: 10,000 per command
- Read chunk size: 8 KiB per read
- Display limit: 5 lines visible (rest collapsed with "N more lines")

---

## For Building Your Own

### Simplest Streaming (Python)

```python
import openai

client = openai.OpenAI()

def stream_response(messages, tools=None):
    """Stream response and handle text + tool calls."""
    stream = client.chat.completions.create(
        model="gpt-4o",
        messages=messages,
        tools=tools,
        stream=True,
    )

    tool_calls = {}
    text_buffer = ""

    for chunk in stream:
        delta = chunk.choices[0].delta

        # Stream text to screen
        if delta.content:
            print(delta.content, end="", flush=True)
            text_buffer += delta.content

        # Accumulate tool calls
        if delta.tool_calls:
            for tc in delta.tool_calls:
                idx = tc.index
                if idx not in tool_calls:
                    tool_calls[idx] = {"name": "", "arguments": ""}
                if tc.function.name:
                    tool_calls[idx]["name"] = tc.function.name
                if tc.function.arguments:
                    tool_calls[idx]["arguments"] += tc.function.arguments

    print()  # newline after streaming
    return text_buffer, list(tool_calls.values())
```

### Progression Path
1. **V1:** No streaming. `openai.chat.completions.create()` → print full response
2. **V2:** Basic streaming. Print text chunks as they arrive
3. **V3:** Smooth streaming. Buffer lines, add typing delay
4. **V4:** TUI streaming. Use `rich` or `textual` for proper rendering

---

**Previous:** [LLM Connection →](./llm-connection.md) | **Next:** [Multi-Model Support →](./multi-model-support.md)
