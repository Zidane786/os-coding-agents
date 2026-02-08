# Wire Message Types

> **What is this?** A reference of every event and request type that flows through the Wire, what it contains, and when it's sent.

---

## Message Categories

Wire messages fall into two categories:

- **Events** --- Fire-and-forget notifications (Soul → UI)
- **Requests** --- Messages that expect a response (Soul → UI → Soul)

**Source:** `src/kimi_cli/wire/types.py`

## Control Flow Events

These events mark the structure of a turn (conversation round):

### TurnBegin
Sent when a new turn starts (user sent a message).
```python
class TurnBegin(BaseModel):
    user_input: str | list[ContentPart]  # The user's message
```

### TurnEnd
Sent when the turn is complete (agent finished responding).
```python
class TurnEnd(BaseModel):
    pass  # No fields --- just a marker
```

### StepBegin
Sent at the start of each step (each LLM call within a turn).
```python
class StepBegin(BaseModel):
    n: int  # Step number (1, 2, 3, ...)
```

### StepInterrupted
Sent when a step is interrupted (error, cancellation).
```python
class StepInterrupted(BaseModel):
    pass  # Just a marker
```

## Content Events

### ContentPart (TextPart, ThinkPart, ImageURLPart, etc.)
Streamed content from the LLM. The most common type is `TextPart`:
```python
class TextPart(BaseModel):
    text: str  # A chunk of text from the LLM response
```

`ThinkPart` carries the model's internal reasoning (for models that support extended thinking).

## Tool Events

### ToolCall
A complete tool call from the LLM:
```python
class ToolCall(BaseModel):
    id: str                    # Unique ID for this tool call
    function: FunctionCall     # name + arguments
```

### ToolCallPart
A partial tool call (streaming). Sent as the tool call is being generated:
```python
class ToolCallPart(BaseModel):
    # Contains partial name or arguments as they stream
```

### ToolResult
The result of executing a tool:
```python
class ToolResult(BaseModel):
    tool_call_id: str              # Which tool call this is for
    return_value: ToolReturnValue  # The result (ToolOk, ToolError, etc.)
```

## Status Events

### StatusUpdate
Current state of the agent:
```python
class StatusUpdate(BaseModel):
    context_usage: float | None  # Percentage of context window used (0.0-1.0)
    token_usage: TokenUsage | None  # Input/output tokens for this step
    message_id: str | None       # LLM message ID
```

### CompactionBegin / CompactionEnd
Mark the start and end of context compaction:
```python
class CompactionBegin(BaseModel):
    pass

class CompactionEnd(BaseModel):
    pass
```

## Subagent Events

### SubagentEvent
Wraps any event from a subagent, tagged with the parent's tool call ID:
```python
class SubagentEvent(BaseModel):
    task_tool_call_id: str  # The Task tool call that spawned this subagent
    event: Event            # The wrapped event from the subagent
```

This allows the UI to show subagent activity nested under the parent task.

## Request Types

### ApprovalRequest
Asks the user to approve an action:
```python
class ApprovalRequest(BaseModel):
    id: str                      # Unique request ID
    tool_call_id: str            # Which tool call needs approval
    sender: str                  # Tool name (e.g., "Shell")
    action: str                  # Action category (e.g., "run command")
    description: str             # Human-readable description
    display: list[DisplayBlock]  # Rich display data (diffs, commands)
```

Response options: `"approve"`, `"approve_for_session"`, `"reject"`

### ApprovalResponse
The resolution of an approval request:
```python
class ApprovalResponse(BaseModel):
    request_id: str        # Which request was resolved
    response: Kind         # "approve" | "approve_for_session" | "reject"
```

### ToolCallRequest
Routes a tool call to an external client (used in Wire JSON-RPC mode):
```python
class ToolCallRequest(BaseModel):
    id: str              # Tool call ID
    name: str            # Tool name
    arguments: str | None  # JSON arguments
```

## Display Block Types

Attached to `ApprovalRequest` and `ToolResult` for rich rendering:

| Block Type | Used By | Shows |
|-----------|---------|-------|
| `DiffDisplayBlock` | StrReplaceFile, WriteFile | Colored diff of changes |
| `ShellDisplayBlock` | Shell | Syntax-highlighted command |
| `TodoDisplayBlock` | TodoWrite | Task checklist |
| `BriefDisplayBlock` | Various | Short text summary |

## Event Ordering in a Typical Turn

```
TurnBegin(user_input="Fix auth.py")
  StepBegin(n=1)
    TextPart("I'll read the file.")
    ToolCallPart(name="ReadFile")       # streaming
    ToolCallPart(arguments="{\"path\"") # partial
    ToolCall(ReadFile, {path: "auth.py"})  # complete
    ToolResult(tool_call_id=..., return_value=ToolOk(content))
    StatusUpdate(context_usage=0.15, token_usage=...)
  StepBegin(n=2)
    TextPart("I see the bug. Let me fix it.")
    ToolCall(StrReplaceFile, {path: "auth.py", edit: ...})
    ApprovalRequest(id=..., display=[DiffDisplayBlock(...)])
    ApprovalResponse(request_id=..., response="approve")
    ToolResult(tool_call_id=..., return_value=ToolOk("File edited"))
    StatusUpdate(context_usage=0.22, token_usage=...)
  StepBegin(n=3)
    TextPart("I've fixed the bug by changing...")
    StatusUpdate(context_usage=0.25, token_usage=...)
TurnEnd()
```

## The WireMessageEnvelope

For serialization (to `wire.jsonl` and JSON-RPC), messages are wrapped in an envelope:

```python
class WireMessageEnvelope(BaseModel):
    type: str                      # e.g., "TextPart", "ToolCall"
    payload: dict[str, JsonType]   # The serialized message

    @classmethod
    def from_wire_message(cls, msg: WireMessage) -> WireMessageEnvelope:
        return cls(type=type(msg).__name__, payload=msg.model_dump(mode="json"))
```

## Why This Matters for Building Your Own

Define your event types early --- they form the contract between your agent and UI. Start with:
- `TurnBegin` / `TurnEnd`
- `TextPart` (streaming text)
- `ToolCall` / `ToolResult`
- `ApprovalRequest` / `ApprovalResponse`

That's enough for a functional system. Add `StatusUpdate`, `SubagentEvent`, etc. as needed.

---

**Next:** [../09_session_and_context/01_session_management.md](../09_session_and_context/01_session_management.md) --- How conversations are saved and resumed
