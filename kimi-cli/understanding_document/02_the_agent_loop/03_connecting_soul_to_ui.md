# Connecting the Soul to the UI

> **What is this?** How `kosong.step()` bridges the agent logic to the LLM, and how `run_soul()` runs the agent and UI concurrently so streaming responses appear in real-time.

---

## Part 1: `kosong.step()` --- The LLM Bridge

The `kosong.step()` function (in `packages/kosong/src/kosong/__init__.py`) is the bridge between the agent loop and the LLM. It does three things:
1. Calls the LLM with the full context
2. Streams the response in real-time (via callbacks)
3. Dispatches tool calls to the toolset

### Function Signature

```python
async def step(
    chat_provider: ChatProvider,          # The LLM to call (OpenAI, Anthropic, etc.)
    system_prompt: str,                   # The system prompt
    toolset: Toolset,                     # Available tools with JSON schemas
    history: Sequence[Message],           # Full conversation history
    *,
    on_message_part: Callback | None,     # Called for each streamed token/part
    on_tool_result: Callable | None,      # Called when a tool finishes
) -> StepResult:
```

### What Happens Inside

```python
async def step(...) -> StepResult:
    tool_calls: list[ToolCall] = []
    tool_result_futures: dict[str, ToolResultFuture] = {}

    # When a complete tool call is detected in the stream:
    async def on_tool_call(tool_call: ToolCall):
        tool_calls.append(tool_call)
        result = toolset.handle(tool_call)  # dispatch to the right tool

        if isinstance(result, ToolResult):
            # Synchronous result (immediate)
            future = ToolResultFuture()
            future.set_result(result)
            tool_result_futures[tool_call.id] = future
        else:
            # Asynchronous result (tool still running)
            tool_result_futures[tool_call.id] = result

    # Call the LLM and stream the response
    result = await generate(
        chat_provider,
        system_prompt,
        toolset.tools,       # Tool JSON schemas
        history,
        on_message_part=on_message_part,  # Stream each token to UI
        on_tool_call=on_tool_call,        # Dispatch tool calls
    )

    return StepResult(
        result.id,
        result.message,       # The complete assistant message
        result.usage,          # Token usage statistics
        tool_calls,            # All tool calls made
        tool_result_futures,   # Futures for tool results (may still be running)
    )
```

### Key Design: Tool Calls Start Immediately

Tool calls are dispatched as soon as they're detected in the stream, not after the full response is received. This means:
- If the LLM makes multiple tool calls, they start executing **in parallel**
- The first tool might finish before the LLM has even finished outputting the second tool call
- This parallelism significantly speeds up multi-tool responses

### The StepResult

```python
@dataclass(frozen=True, slots=True)
class StepResult:
    id: str | None              # Message ID from the LLM
    message: Message            # The complete assistant message
    usage: TokenUsage | None    # Input/output token counts
    tool_calls: list[ToolCall]  # All tool calls in this response
    _tool_result_futures: dict  # Awaitable results

    async def tool_results(self) -> list[ToolResult]:
        """Wait for all tool results and return them in order."""
        results = []
        for tool_call in self.tool_calls:
            future = self._tool_result_futures[tool_call.id]
            result = await future
            results.append(result)
        return results
```

## Part 2: `run_soul()` --- Concurrent Execution

The Soul (agent logic) and the UI (display) must run at the same time. The agent streams tokens, and the UI renders them as they arrive. This is orchestrated by a function that runs both concurrently.

### The Pattern

```
┌─────────────┐     Wire      ┌─────────────┐
│    Soul      │──────────────►│     UI       │
│  (produces   │   events      │  (consumes   │
│   events)    │               │   events)    │
└─────────────┘               └─────────────┘
       │                              │
       │     Both run as asyncio      │
       │     tasks concurrently       │
       └──────────────────────────────┘
```

### How It Works Conceptually

```python
# Simplified from the actual implementation
async def run_soul(soul, ui, wire, user_input):
    # Subscribe to the Wire to receive events
    async with wire.ui_side.subscribe() as subscription:
        # Run both concurrently:
        # 1. The Soul processes the turn (produces events)
        # 2. The UI renders events as they arrive (consumes events)
        soul_task = asyncio.create_task(soul.run(user_input))
        ui_task = asyncio.create_task(ui.handle_turn(subscription))

        # Wait for both to complete
        # The soul finishes when the agent loop exits
        # The UI finishes when it receives TurnEnd (or the soul task completes)
        done, pending = await asyncio.wait(
            [soul_task, ui_task],
            return_when=asyncio.FIRST_EXCEPTION,
        )

        # Handle errors, cleanup, etc.
        for task in pending:
            task.cancel()
```

### Why Concurrency Matters

Without concurrency, you'd have to:
1. Wait for the entire LLM response to finish
2. Then display it all at once

With concurrency:
1. Each token appears in the terminal as soon as the LLM generates it
2. Tool approval dialogs appear while the Soul waits
3. Tool results display as soon as tools complete

### The Event Flow

```
Soul                        Wire                      UI
 │                           │                         │
 ├─ TurnBegin ──────────────►│─────────────────────────► Show "thinking..."
 │                           │                         │
 ├─ StepBegin(n=1) ────────►│─────────────────────────► Update step counter
 │                           │                         │
 ├─ TextPart("I'll") ──────►│─────────────────────────► Render "I'll"
 ├─ TextPart(" read") ─────►│─────────────────────────► Append " read"
 ├─ TextPart(" the") ──────►│─────────────────────────► Append " the"
 │                           │                         │
 ├─ ToolCallPart(ReadFile) ►│─────────────────────────► Show tool call
 │                           │                         │
 ├─ ToolResult(content) ───►│─────────────────────────► Show result
 │                           │                         │
 ├─ StepBegin(n=2) ────────►│─────────────────────────► New step
 │                           │                         │
 ├─ ApprovalRequest ───────►│─────────────────────────► Show diff dialog
 │                           │                         │
 │     ◄────────────────────│◄──── ApprovalResponse ──── User approves
 │                           │                         │
 ├─ ToolResult(ok) ────────►│─────────────────────────► Show "edited"
 │                           │                         │
 ├─ TurnEnd ───────────────►│─────────────────────────► Show prompt
```

### Handling Interrupts

When the user presses Ctrl+C during a turn:
1. The soul task is cancelled (`asyncio.CancelledError`)
2. `asyncio.shield()` in `_step()` protects the context from corruption
3. The UI task receives the cancellation and stops rendering
4. The prompt reappears for the next input

## Part 3: The Wire as Intermediary

The Wire (see [08_communication_layer/](../08_communication_layer/01_the_wire_pattern.md)) acts as the intermediary. The Soul doesn't know about the UI, and the UI doesn't know about the Soul. They only know about the Wire.

This decoupling enables:
- **Terminal UI:** Subscribe to the Wire, render with Rich
- **Web UI:** Subscribe to the Wire, send via WebSocket
- **IDE integration:** Subscribe to the Wire, send via ACP/JSON-RPC
- **Testing:** Subscribe to the Wire, assert on events

All without changing a single line in the Soul.

## Why This Matters for Building Your Own

The concurrent Soul/UI pattern is essential for a good user experience:

1. **Don't block the UI** --- stream tokens as they arrive
2. **Use an event system** --- decouple agent logic from display logic
3. **asyncio is your friend** --- `create_task()` + `wait()` handles concurrency naturally

You can start simple (print tokens as they arrive) and evolve toward a full Wire pattern as your UI grows more complex.

---

**Next:** [../03_llm_communication/01_function_calling_explained.md](../03_llm_communication/01_function_calling_explained.md) --- How LLMs decide what tools to use
