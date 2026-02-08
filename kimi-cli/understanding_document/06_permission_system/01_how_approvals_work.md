# How Approvals Work

> **What is this?** The permission system that protects users from unintended actions. How tools request approval, how the UI shows the dialog, how YOLO mode works, and the asyncio.Future mechanism that makes it all async.

---

## Why Approvals Exist

An AI agent that can run shell commands and edit files is powerful --- and dangerous. Without approvals, the agent could:
- Delete important files
- Run destructive commands (`rm -rf /`)
- Overwrite code without the user knowing
- Execute commands with side effects (sending emails, pushing to git)

The approval system ensures the user sees and approves every potentially dangerous action before it happens.

## The Three Modes

| Mode | Behavior | When to Use |
|------|----------|------------|
| **Normal** | Every tool action shows a dialog, waits for user response | Default, safest mode |
| **YOLO** | All actions auto-approved without asking | Fast but risky, enabled via `--yolo` flag |
| **Approve for Session** | Once you approve an action type, all future calls of that type auto-approve | Balance of speed and safety |

## The Approval Class

**Source:** `src/kimi_cli/soul/approval.py`

```python
class ApprovalState:
    def __init__(self, yolo: bool = False):
        self.yolo = yolo
        self.auto_approve_actions: set[str] = set()  # actions approved for session

class Approval:
    def __init__(self, yolo: bool = False, *, state: ApprovalState | None = None):
        self._request_queue = Queue[Request]()          # pending requests
        self._requests: dict[str, tuple[Request, asyncio.Future[bool]]] = {}
        self._state = state or ApprovalState(yolo=yolo)
```

Key design: `ApprovalState` is shared between parent and subagent approvals (via `share()`), so YOLO mode and auto-approved actions carry over. But each agent has its own request queue.

## The Request Flow

### Step 1: Tool Requests Approval

```python
# Inside a tool's __call__() method:
if not await self._approval.request(
    "Shell",           # sender name
    "run command",     # action name (for auto-approve tracking)
    "Run `ls -la`",    # description (shown to user)
    display=[ShellDisplayBlock(command="ls -la")],  # rich display data
):
    return ToolRejectedError()  # user said no
```

### Step 2: Check for Auto-Approve

```python
async def request(self, sender, action, description, display=None) -> bool:
    # YOLO mode: auto-approve everything
    if self._state.yolo:
        return True

    # Action previously approved for session
    if action in self._state.auto_approve_actions:
        return True

    # Need to ask the user
    request = Request(id=uuid4(), tool_call_id=..., sender=sender, ...)
    approved_future = asyncio.Future[bool]()
    self._request_queue.put_nowait(request)
    self._requests[request.id] = (request, approved_future)

    # This blocks until the user responds
    return await approved_future
```

### Step 3: Soul Pipes Request to Wire

The `_agent_loop()` runs a concurrent task that bridges the approval queue to the Wire:

```python
async def _pipe_approval_to_wire():
    while True:
        request = await self._approval.fetch_request()
        wire_request = ApprovalRequest(id=request.id, ...)
        wire_send(wire_request)          # → UI receives this
        resp = await wire_request.wait()  # ← UI sends response back
        self._approval.resolve_request(request.id, resp)
```

### Step 4: UI Shows Dialog

The terminal UI receives the `ApprovalRequest` and displays:

```
╭─ Shell wants to run a command ──────────────────╮
│                                                   │
│  $ ls -la                                        │
│                                                   │
│  [▸ Approve]  [ Always approve ]  [ Reject ]     │
╰──────────────────────────────────────────────────╯
```

The user navigates with arrow keys and confirms with Enter.

### Step 5: Response Resolves the Future

```python
def resolve_request(self, request_id: str, response: Response):
    request, future = self._requests.pop(request_id)
    match response:
        case "approve":
            future.set_result(True)       # tool continues
        case "approve_for_session":
            self._state.auto_approve_actions.add(request.action)
            future.set_result(True)       # tool continues + future same-action auto-approves
        case "reject":
            future.set_result(False)      # tool returns ToolRejectedError
```

## The asyncio.Future Mechanism

The brilliance of this design is the `asyncio.Future`:

1. The **tool** calls `await approval.request(...)` and blocks
2. The **soul** runs the approval piping task concurrently
3. The **UI** renders the dialog and waits for user input
4. When the user responds, the Future resolves
5. The **tool** unblocks and continues (or returns rejected)

All of this happens without threads --- just asyncio tasks cooperating.

```
Tool (blocked)          Soul (concurrent)         UI (concurrent)
     │                        │                         │
     ├─ await future ─────────┤                         │
     │  (suspended)           ├─ fetch_request()        │
     │                        ├─ wire_send(request) ───►│
     │                        ├─ await response    ◄────┤ user clicks "Approve"
     │                        ├─ resolve_request()      │
     │◄── future resolves ────┤                         │
     │  (resumes, True)       │                         │
```

## Approval for Edits: The Diff Display

When `StrReplaceFile` or `WriteFile` requests approval, it includes `DiffDisplayBlock` objects in the `display` parameter. The UI renders these as colored diffs:

```python
# In StrReplaceFile.__call__()
diff_blocks = list(build_diff_blocks(str(p), original_content, content))

if not await self._approval.request(
    self.name,
    action,
    f"Edit file `{p}`",
    display=diff_blocks,  # ← The diff is shown in the approval dialog
):
    return ToolRejectedError()
```

## Shared State for Subagents

When a subagent is created, it shares approval state with the parent:

```python
def share(self) -> Approval:
    """Create a new approval queue that shares state (yolo + auto-approve)."""
    return Approval(state=self._state)
```

This means:
- If the parent is in YOLO mode, subagents are too
- If the user approved "run command" for session, subagents can also run commands
- But each subagent has its own request queue (approvals route correctly)

## What Happens When the User Rejects

1. `ToolRejectedError()` is returned from the tool
2. `_step()` detects any rejected tool and returns `StepOutcome(stop_reason="tool_rejected")`
3. The agent loop exits
4. The LLM's last message is discarded (no `final_message`)
5. The user sees the agent stopped because an action was rejected

## Why This Matters for Building Your Own

An approval system is essential for any agent that modifies files or runs commands:

1. **Start simple** --- Just print what the tool wants to do and ask y/n
2. **Make it async** --- Use `asyncio.Future` so the tool can wait without blocking
3. **Add auto-approve** --- Let users approve categories of actions for the session
4. **Show diffs** --- For file edits, always show the diff before approval
5. **Add YOLO mode** --- Power users want to skip approvals for speed

---

**Next:** [../07_terminal_ui/01_rendering_with_rich.md](../07_terminal_ui/01_rendering_with_rich.md) --- How Rich makes the terminal look beautiful
