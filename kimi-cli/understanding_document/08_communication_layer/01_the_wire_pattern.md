# The Wire Pattern

> **What is this?** How the Wire decouples the Soul (agent logic) from the UI (display), enabling the same agent to drive terminal, web, and IDE interfaces through a publish-subscribe event system.

---

## The Problem

Without the Wire, the agent code would need to know about the UI:

```python
# BAD: Agent directly calls UI
async def _step(self):
    result = await llm.call(...)
    terminal.print_markdown(result.text)    # Coupled to terminal!
    terminal.show_spinner("Running tool...")  # What about web UI?
```

## The Solution: Publish-Subscribe

The Wire is an event bus between the Soul (producer) and any number of UIs (consumers):

```
┌──────────┐       Wire        ┌──────────────┐
│   Soul    │ ──── events ────►│ Terminal UI   │
│ (producer)│                  └──────────────┘
│           │                  ┌──────────────┐
│           │ ──── events ────►│ Web UI       │
│           │                  └──────────────┘
│           │                  ┌──────────────┐
│           │ ──── events ────►│ Wire.jsonl   │
└──────────┘                  └──────────────┘
```

The Soul publishes events without knowing who's listening. Each UI subscribes and handles events its own way.

**Source files:** `src/kimi_cli/wire/protocol.py`, `src/kimi_cli/wire/types.py`

## Key Components

### WireSoulSide

The Soul's handle to the Wire. It sends events:

```python
# The Soul calls this everywhere:
wire_send(TextPart(text="I'll read the file"))
wire_send(ToolCall(name="ReadFile", arguments="..."))
wire_send(ApprovalRequest(id="...", ...))
```

`wire_send()` is a convenience function that gets the current Wire from a `ContextVar` and sends through its soul side.

### WireUISide

The UI's handle to the Wire. It subscribes to events:

```python
async with wire.ui_side.subscribe() as subscription:
    async for event in subscription:
        if isinstance(event, TextPart):
            render_text(event.text)
        elif isinstance(event, ApprovalRequest):
            show_approval_dialog(event)
        # ...
```

### BroadcastQueue

The core data structure. An asyncio queue that supports multiple independent subscribers (SPMC pattern --- see [Glossary](../GLOSSARY.md)):

```python
# One producer, multiple consumers
queue = BroadcastQueue()

# Each subscriber gets ALL events independently
sub1 = queue.subscribe()  # Terminal UI
sub2 = queue.subscribe()  # Wire.jsonl logger
sub3 = queue.subscribe()  # Web UI (via WebSocket)

# Producer sends
queue.put(event)  # All three subscribers receive it
```

## The SPMC (Single Producer, Multiple Consumer) Pattern

```
Soul (single producer)
    │
    ├──► BroadcastQueue
    │         │
    │         ├──► Subscriber 1 (Terminal UI)
    │         ├──► Subscriber 2 (Wire.jsonl file logger)
    │         └──► Subscriber 3 (JSON-RPC client)
    │
    │    Each subscriber has its own cursor into the queue.
    │    They read at their own pace independently.
```

## Wire File Logging

Every Wire event is also logged to `wire.jsonl` for:
- **Session replay** --- Reconstructing what happened in a session
- **Web UI history** --- When a web client connects, it replays `wire.jsonl`
- **Debugging** --- Understanding what the agent did

```python
# In src/kimi_cli/wire/file.py
class WireFile:
    def __init__(self, path: Path):
        self._path = path

    async def write_record(self, event: WireMessage):
        envelope = WireMessageEnvelope.from_wire_message(event)
        async with aiofiles.open(self._path, "a") as f:
            await f.write(envelope.model_dump_json() + "\n")
```

## Request-Response Over Wire

Some Wire messages are "requests" that expect a response (unlike events, which are fire-and-forget):

| Message | Type | Flow |
|---------|------|------|
| `ApprovalRequest` | Request | Soul → UI → response resolves a Future |
| `ToolCallRequest` | Request | Soul → External client → result resolves a Future |
| `TextPart` | Event | Soul → UI (no response) |
| `TurnBegin` | Event | Soul → UI (no response) |

Requests use `asyncio.Future` internally --- the Soul sends the request and `await`s the response. The UI receives the request, gets the user's decision, and resolves the Future.

## Why This Matters for Building Your Own

The Wire pattern is the architectural insight that makes the system flexible:

1. **Start without a Wire** --- Just call UI functions directly
2. **Add a Wire when you need multiple UIs** --- Terminal + web, or terminal + file logging
3. **Use asyncio queues** --- `asyncio.Queue` is the simplest pub-sub for one subscriber
4. **Upgrade to BroadcastQueue** --- When you need multiple subscribers

The key benefit: your agent code never needs to change when you add a new UI frontend.

---

**Next:** [02_wire_message_types.md](./02_wire_message_types.md) --- All the event types that flow through the Wire
