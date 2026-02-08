# Streaming and Chunk Merging

> **What is this?** How LLM responses arrive as a stream of small chunks (tokens), and how Kosong merges them into complete messages using the MergeableMixin pattern.

---

## Why Streaming?

LLMs generate text token by token. Without streaming, you'd wait for the entire response before showing anything --- potentially 10-30 seconds of silence. With streaming, each token appears as soon as it's generated, giving users immediate feedback.

## How Streaming Works at the API Level

When you call an LLM API with streaming enabled, instead of one response, you get a series of "server-sent events" (SSE):

```
data: {"choices": [{"delta": {"content": "I'll"}}]}
data: {"choices": [{"delta": {"content": " read"}}]}
data: {"choices": [{"delta": {"content": " the"}}]}
data: {"choices": [{"delta": {"content": " file"}}]}
data: {"choices": [{"delta": {"tool_calls": [{"function": {"name": "Read"}}]}}]}
data: {"choices": [{"delta": {"tool_calls": [{"function": {"arguments": "{\"pa"}}]}}]}
data: {"choices": [{"delta": {"tool_calls": [{"function": {"arguments": "th\":"}}]}}]}
data: {"choices": [{"delta": {"tool_calls": [{"function": {"arguments": " \"foo"}}]}}]}
data: {"choices": [{"delta": {"tool_calls": [{"function": {"arguments": ".py\"}"}}]}}]}
data: [DONE]
```

Each chunk contains a small piece of the response. Text content comes token by token. Tool call arguments come as partial JSON strings that need to be concatenated.

## The `generate()` Function

Located in `packages/kosong/src/kosong/_generate.py`, this function handles the stream:

```python
async def generate(
    chat_provider, system_prompt, tools, history,
    *, on_message_part=None, on_tool_call=None,
) -> GenerateResult:
    # Call the provider's generate method (returns an async iterator)
    stream = chat_provider.generate(system_prompt, tools, history)

    # Process each chunk as it arrives
    message = Message(role="assistant", content=[])
    async for part in stream:
        # Merge this chunk into the growing message
        merge_part(message, part)

        # Fire callback for real-time UI updates
        if on_message_part:
            on_message_part(part)

        # If a tool call is now complete, fire its callback
        if on_tool_call and is_complete_tool_call(part):
            await on_tool_call(part)

    return GenerateResult(id=..., message=message, usage=...)
```

## The MergeableMixin Pattern

The challenge is: how do you build a complete message from tiny streaming chunks? Kosong uses a "mergeable" pattern where each content part type knows how to merge with itself.

### How It Works

Each content type (TextPart, ToolCallPart, etc.) implements merging logic:

```
Stream:  TextPart("I'll") → TextPart(" read") → TextPart(" the file")
Merged:  TextPart("I'll read the file")

Stream:  ToolCallPart(args="{\"pa") → ToolCallPart(args="th\":") → ToolCallPart(args=" \"foo.py\"}")
Merged:  ToolCallPart(args="{\"path\": \"foo.py\"}")
```

For text parts, merging means concatenating strings. For tool call parts, merging means concatenating partial JSON argument strings.

### Streaming JSON Parsing

Tool call arguments arrive as partial JSON. The `streamingjson` library (see [Glossary](../GLOSSARY.md)) can parse this incrementally, so the UI can show partial arguments before the complete JSON is available:

```
Chunk 1: {"pa          → partial parse: {path: ...}
Chunk 2: {"path": "fo  → partial parse: {path: "fo..."}
Chunk 3: {"path": "foo.py"} → complete parse: {path: "foo.py"}
```

This is why you can see tool arguments filling in character by character in the terminal.

## Streamed Message Part Types

The parts that arrive during streaming:

| Part Type | What It Contains | When It Arrives |
|-----------|-----------------|-----------------|
| `TextPart` | A piece of text content | As tokens are generated |
| `ThinkPart` | A piece of model thinking | During extended thinking |
| `ToolCallPart` | Partial tool call (name or args) | As tool call is being generated |
| `ToolCall` | Complete tool call (name + full args) | When tool call is fully generated |

## The Callback Chain

```
LLM API stream
    │
    ▼
ChatProvider.generate()  ← Provider-specific parsing
    │
    ▼
kosong.generate()        ← Merging chunks into Message
    │
    ├── on_message_part(part)  ← Fires for every chunk
    │       │
    │       ▼
    │   wire_send(part)    ← Sends to Wire
    │       │
    │       ▼
    │   UI renders part    ← User sees token appear
    │
    └── on_tool_call(call)  ← Fires for complete tool calls
            │
            ▼
        toolset.handle()    ← Tool starts executing
```

## Token-by-Token Rendering

When `wire_send(TextPart("I'll"))` is called, the terminal UI:
1. Receives the event via Wire subscription
2. Appends the text to the current content block
3. Re-renders the Rich Markdown display
4. The user sees the word appear instantly

This creates the "typing" effect that makes AI responses feel responsive.

## Why This Matters for Building Your Own

Streaming is essential for UX but adds complexity:

1. **Start with non-streaming** --- Get the agent loop working first with complete responses
2. **Add streaming** --- Use your LLM SDK's streaming mode and print tokens as they arrive
3. **Handle tool calls during streaming** --- Tool calls may arrive mid-stream; start executing them immediately for parallelism
4. **Consider partial JSON parsing** --- The `streamingjson` library lets you show tool arguments as they arrive

---

**Next:** [04_token_counting.md](./04_token_counting.md) --- How tokens are tracked and why it matters
