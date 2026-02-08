# Kosong: The LLM Abstraction Layer

> **What is this?** How the Kosong library (`packages/kosong/`) provides a unified interface for calling different LLM providers (OpenAI, Anthropic, Google, Kimi), so the agent code doesn't need to know which model it's talking to.

---

## The Problem

Every LLM provider has a different API:
- **OpenAI:** `POST /v1/chat/completions` with `messages`, `tools`, `stream`
- **Anthropic:** `POST /v1/messages` with `messages`, `tools`, different streaming format
- **Google Gemini:** `POST /v1beta/models/...:generateContent` with yet another format

Without an abstraction layer, your agent code would be full of `if provider == "openai"` branches.

## The Solution: ChatProvider Protocol

Kosong defines a `ChatProvider` protocol (in `packages/kosong/src/kosong/chat_provider/__init__.py`) that all providers must implement:

```python
class ChatProvider(Protocol):
    @property
    def model_name(self) -> str:
        """The name of the model."""
        ...

    async def generate(
        self,
        system_prompt: str,
        tools: list[Tool],
        history: Sequence[Message],
    ) -> AsyncIterator[StreamedMessagePart]:
        """Generate a streaming response."""
        ...
```

Every provider (OpenAI, Anthropic, Google, Kimi) implements this same interface. The agent code only uses `ChatProvider` --- it never knows which provider is underneath.

## Available Providers

| Provider | File | Notes |
|----------|------|-------|
| **Kimi** | `kosong/chat_provider/kimi.py` | Kimi Moonshot API |
| **OpenAI (common)** | `kosong/chat_provider/openai_common.py` | Base for OpenAI-compatible APIs |
| **Anthropic** | `kosong/contrib/chat_provider/anthropic.py` | Claude models |
| **Google Gemini** | `kosong/contrib/chat_provider/google_genai.py` | Gemini models |
| **OpenAI Legacy** | `kosong/contrib/chat_provider/openai_legacy.py` | Older OpenAI API |
| **OpenAI Responses** | `kosong/contrib/chat_provider/openai_responses.py` | OpenAI responses API |
| **Echo** | `kosong/chat_provider/echo/` | Scripted testing provider |
| **Mock** | `kosong/chat_provider/mock.py` | Mock for unit tests |

## The Two Key Functions

### `kosong.generate()` --- Low-Level Streaming

```python
async def generate(
    chat_provider: ChatProvider,
    system_prompt: str,
    tools: list[Tool],
    history: Sequence[Message],
    *,
    on_message_part: Callback | None = None,
    on_tool_call: Callback | None = None,
) -> GenerateResult:
```

This function:
1. Calls `chat_provider.generate()` to get a stream
2. Iterates over streamed chunks
3. Merges chunks into a complete `Message` using the `MergeableMixin` pattern
4. Fires callbacks for each part (`on_message_part`) and each complete tool call (`on_tool_call`)
5. Returns the complete message and token usage

### `kosong.step()` --- High-Level Agent Step

```python
async def step(
    chat_provider: ChatProvider,
    system_prompt: str,
    toolset: Toolset,
    history: Sequence[Message],
    *,
    on_message_part: Callback | None = None,
    on_tool_result: Callable | None = None,
) -> StepResult:
```

This builds on `generate()` by adding tool dispatch:
1. Calls `generate()` with a callback that dispatches tool calls to the `Toolset`
2. Each tool call is handled immediately (tools start executing in parallel)
3. Returns a `StepResult` containing the message, tool calls, and awaitable tool results

## Architecture Diagram

```
┌────────────────────────────────────────────────┐
│                kosong.step()                     │
│  Adds tool dispatch on top of generate()        │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │            kosong.generate()              │   │
│  │  Calls provider, streams, merges chunks   │   │
│  │                                           │   │
│  │  ┌────────────────────────────────────┐  │   │
│  │  │       ChatProvider.generate()       │  │   │
│  │  │  Provider-specific API call         │  │   │
│  │  │                                     │  │   │
│  │  │  ┌─────────┐ ┌─────────┐ ┌──────┐ │  │   │
│  │  │  │  Kimi   │ │Anthropic│ │OpenAI│ │  │   │
│  │  │  └─────────┘ └─────────┘ └──────┘ │  │   │
│  │  └────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────┘   │
└────────────────────────────────────────────────┘
```

## The Message Model

Kosong defines a unified `Message` type (in `packages/kosong/src/kosong/message.py`) used across all providers:

```python
class Message(BaseModel):
    role: Literal["user", "assistant", "tool"]
    content: list[ContentPart]  # Text, images, tool calls, etc.
```

Content parts include:
- `TextPart` --- plain text
- `ThinkPart` --- model thinking/reasoning (for models that support it)
- `ImageURLPart` --- image data
- `ToolCallPart` --- a partial tool call (streaming)
- `ToolCall` --- a complete tool call

## The Toolset Protocol

```python
class Toolset(Protocol):
    @property
    def tools(self) -> list[Tool]:
        """Get all tool definitions (for sending to the LLM)."""
        ...

    def handle(self, tool_call: ToolCall) -> HandleResult:
        """Dispatch a tool call and return the result (or a future)."""
        ...
```

The `tools` property returns JSON schema definitions. The `handle()` method executes tool calls.

## Why This Matters for Building Your Own

You have two choices for LLM integration:

1. **Use a provider SDK directly** (simpler) --- Call the OpenAI Python SDK, parse tool calls yourself
2. **Build an abstraction layer** (more work, more flexible) --- Define a `ChatProvider` interface, implement it per provider

If you only support one provider, option 1 is fine. If you want multi-provider support, Kosong shows how to do it cleanly.

Key patterns to copy:
- **Protocol-based interface** --- providers implement a protocol, not inherit from a base class
- **Streaming by default** --- every provider returns an async iterator
- **Unified message format** --- one `Message` type regardless of provider
- **Separate generate and step** --- keep LLM calling separate from tool dispatch

---

**Next:** [03_streaming_and_chunk_merging.md](./03_streaming_and_chunk_merging.md) --- How streaming responses are assembled from chunks
