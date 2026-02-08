# IDE Integration via ACP (Agent Client Protocol)

## What Is ACP?

ACP (Agent Client Protocol) is a **stdio-based** communication protocol that allows
code editors to embed AI agents as first-class participants. Unlike HTTP-based APIs,
ACP uses standard input/output streams -- the editor launches the agent as a child
process and communicates via JSON messages over stdin/stdout.

The Deep Agents ACP implementation lives in:

```
libs/acp/deepagents_acp/
```

### Why stdio Instead of HTTP?

1. **No port conflicts** -- stdio does not bind a network port, so multiple editor
   windows or projects can each spawn their own agent without coordination.
2. **Process lifecycle** -- the editor owns the agent process. When the editor closes,
   the agent terminates cleanly. No orphaned servers.
3. **Security** -- no network exposure. The agent is only accessible to the parent
   process (the editor).
4. **Simplicity** -- no TLS certificates, no CORS, no WebSocket upgrades. Just
   newline-delimited JSON on two file descriptors.

## ACPDeepAgent: The Wrapper

`ACPDeepAgent` is the main class that bridges the ACP protocol to the core Deep Agents
graph. It subclasses the ACP library's `Agent` base class and implements the required
protocol methods.

```python
# libs/acp/deepagents_acp/agent.py

class ACPDeepAgent(ACPAgent):
    _conn: Client               # ACP connection to the editor
    _deepagent: CompiledStateGraph  # The LangGraph agent
    _root_dir: str              # Working directory for file operations
    _checkpointer: Checkpointer # State persistence
    _mode: str                  # Current approval mode
```

### Initialization

```python
acp_agent = ACPDeepAgent(
    root_dir=root_dir,
    mode="ask_before_edits",
    checkpointer=MemorySaver(),
)
await run_acp_agent(acp_agent)  # Starts stdio event loop
```

`run_acp_agent()` is provided by the ACP library and handles the stdio read/write loop.
It calls into `ACPDeepAgent`'s protocol methods when messages arrive from the editor.

## Protocol Operations Flow

The ACP protocol follows a strict sequence of operations:

```
Editor                          ACPDeepAgent
  |                                 |
  |--- initialize ----------------->|
  |<-- InitializeResponse ----------|   (capabilities exchange)
  |                                 |
  |--- new_session ----------------->|
  |<-- NewSessionResponse ----------|   (session ID, available modes)
  |                                 |
  |--- set_session_mode ------------>|   (optional, changes approval mode)
  |<-- SetSessionModeResponse ------|
  |                                 |
  |--- prompt ---------------------->|
  |<-- session_update (streaming) ---|   (text, tool calls, plan updates)
  |<-- session_update (streaming) ---|
  |<-- request_permission ---------->|   (HITL approval request)
  |--- permission_response --------->|
  |<-- session_update (streaming) ---|
  |<-- PromptResponse --------------|   (end of turn)
  |                                 |
  |--- cancel ---------------------->|   (optional, interrupts execution)
  |                                 |
  |--- prompt ---------------------->|   (next user message)
  |     ...                         |
```

### 1. initialize

The editor sends its protocol version and capabilities. The agent responds with its
own capabilities:

```python
async def initialize(self, protocol_version, client_capabilities, client_info):
    return InitializeResponse(
        protocol_version=protocol_version,
        agent_capabilities=AgentCapabilities(
            prompt_capabilities=PromptCapabilities(image=True)
        ),
    )
```

The agent advertises that it supports image content in prompts.

### 2. new_session

Creates a new conversation session. The agent returns available modes and the current
default:

```python
available_modes = [
    SessionMode(id="ask_before_edits", name="Ask before edits", ...),
    SessionMode(id="auto", name="Accept edits", ...),
]
return NewSessionResponse(
    session_id=uuid4().hex,
    modes=SessionModeState(
        available_modes=available_modes,
        current_mode_id=self._mode,
    ),
)
```

The two modes differ in which tools require approval:

| Mode               | Tools Requiring Approval              |
|--------------------|---------------------------------------|
| `ask_before_edits` | `edit_file`, `write_file`, `write_todos` |
| `auto`             | `write_todos` only                    |

### 3. set_session_mode

When the user switches modes in the editor UI, this method is called. The agent
recreates its internal graph with the new interrupt configuration:

```python
async def set_session_mode(self, mode_id, session_id):
    self._deepagent = self._create_deepagent(mode_id)
    self._mode = mode_id
    return SetSessionModeResponse()
```

### 4. prompt (Streaming)

This is the main interaction method. The editor sends user content (text, images,
resources) and the agent streams back responses.

## Content Block Conversion

The ACP protocol uses its own content block types. These must be converted to
LangChain's multimodal message format before being passed to the agent.

The conversion utilities live in:

```
libs/acp/deepagents_acp/utils.py
```

### Supported Content Types

| ACP Block Type                  | Conversion Function                           | LangChain Format              |
|---------------------------------|-----------------------------------------------|-------------------------------|
| `TextContentBlock`              | `convert_text_block_to_content_blocks`        | `{"type": "text", "text": "..."}` |
| `ImageContentBlock`             | `convert_image_block_to_content_blocks`       | `{"type": "image_url", "image_url": {"url": "data:..."}}` |
| `AudioContentBlock`             | `convert_audio_block_to_content_blocks`       | Not supported (raises exception) |
| `ResourceContentBlock`          | `convert_resource_block_to_content_blocks`    | `{"type": "text", "text": "[Resource: ...]"}` |
| `EmbeddedResourceContentBlock`  | `convert_embedded_resource_block_to_content_blocks` | Text or blob depending on content |

### Image Conversion

Images arrive as base64-encoded data with a MIME type. They are converted to data URIs:

```python
def convert_image_block_to_content_blocks(block: ImageContentBlock):
    if block.data:
        data_uri = f"data:{block.mime_type};base64,{block.data}"
        return [{"type": "image_url", "image_url": {"url": data_uri}}]
    return [{"type": "text", "text": "[Image: no data available]"}]
```

### Resource Conversion

Resource blocks reference files in the editor's workspace. The `root_dir` prefix is
stripped to produce relative paths:

```python
if path.startswith(root_dir):
    path = path[len(root_dir):].lstrip("/")
```

## Streaming Response to the Editor

During `prompt()`, the agent streams its response using `_deepagent.astream()` with
`stream_mode="messages"`. The adapter processes each chunk and sends updates back to
the editor via `self._conn.session_update()`.

### Text Updates

When the agent produces text, it is sent as an agent message update:

```python
update = update_agent_message(text_block(text))
await self._conn.session_update(session_id=session_id, update=update, source="DeepAgent")
```

### Tool Call Updates

Tool calls are accumulated from streaming chunks (same buffering pattern as the TUI).
Once complete, a `ToolCallStart` update is sent:

```python
update = self._create_tool_call_update(tool_id, tool_name, tool_args)
await self._conn.session_update(session_id=session_id, update=update, source="DeepAgent")
```

The `_create_tool_call_update()` method uses a kind mapping:

| Tool Name   | Kind     | Title Example         |
|-------------|----------|-----------------------|
| `read_file` | `read`   | `Read \`path\``       |
| `edit_file` | `edit`   | `Edit \`path\``       |
| `write_file`| `edit`   | `Write \`path\``      |
| `ls`        | `search` | `ls`                  |
| `glob`      | `search` | `glob`                |
| `grep`      | `search` | `grep`                |
| (other)     | `other`  | tool name             |

For `edit_file`, a diff is computed and sent as `tool_diff_content`, allowing the editor
to display a native diff view:

```python
diff_content = tool_diff_content(path=path, new_text=new_string, old_text=old_string)
return start_edit_tool_call(
    tool_call_id=tool_id, title=title, path=path, content=diff_content,
    extra_options=[diff_content],
)
```

### Tool Result Updates

When a tool completes, a `ToolCallUpdate` is sent with `status="completed"`:

```python
update = update_tool_call(
    tool_call_id=tool_call_id,
    status="completed",
    content=[tool_content(text_block(str(content)))],
)
```

## Plan Synchronization

The agent uses a `write_todos` tool to create and update execution plans. These plans
are synchronized to the editor via `AgentPlanUpdate` messages:

```python
update = AgentPlanUpdate(
    session_update="plan",
    entries=[
        PlanEntry(content="...", status="pending", priority="medium"),
        PlanEntry(content="...", status="in_progress", priority="medium"),
        PlanEntry(content="...", status="completed", priority="medium"),
    ],
)
await self._conn.session_update(session_id=session_id, update=update, source="DeepAgent")
```

### Auto-Approval of Plan Updates

When an existing plan is in progress (not all tasks completed), subsequent `write_todos`
calls are auto-approved. This allows the agent to update task statuses without requiring
user confirmation for every status change:

```python
if session_id in self._session_plans:
    existing_plan = self._session_plans[session_id]
    if not self._all_tasks_completed(existing_plan):
        user_decisions.append({"type": "approve"})
        continue
```

### Plan Rejection Flow

If the user rejects a plan, it is cleared from the editor and the agent receives
feedback asking it to revise:

```python
await self._clear_plan(session_id)
user_decisions.append({
    "type": "reject",
    "feedback": "The user rejected the plan. Please ask them for feedback..."
})
```

## HITL (Permission Requests)

When the agent calls a tool that requires approval (based on the current mode), the
ACP adapter sends a permission request to the editor:

```python
options = [
    PermissionOption(option_id="approve", name="Approve", kind="allow_once"),
    PermissionOption(option_id="reject", name="Reject", kind="reject_once"),
]
response = await self._conn.request_permission(
    session_id=session_id,
    tool_call=ToolCallUpdate(tool_call_id=tool_call_id, title=title),
    options=options,
)
```

The editor presents these options to the user (in its own UI) and sends back the
selected option. The agent then resumes or stops based on the decision.

## Cancellation

The editor can send a `cancel` request at any time during execution:

```python
async def cancel(self, session_id):
    self._cancelled = True
```

The streaming loop checks `self._cancelled` at multiple points and returns a
`PromptResponse(stop_reason="cancelled")` when detected.

## Zed Editor Integration

Deep Agents currently supports the **Zed** code editor. Zed implements the ACP client
side and launches the Deep Agents process via:

```bash
python -m deepagents_acp --root-dir /path/to/project
```

The `__main__.py` entry point parses the `--root-dir` argument and starts the ACP
agent loop:

```python
def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--root-dir", type=str, default=None)
    args = parser.parse_args()
    root_dir = args.root_dir if args.root_dir else os.getcwd()
    asyncio.run(run_agent(root_dir))
```

In the editor, the agent appears as an assistant panel. The user types prompts, sees
streaming responses, reviews tool calls with diffs, and approves or rejects operations
-- all within the editor's native UI.

## Backend Configuration

The ACP agent uses a `CompositeBackend` that routes file operations:

```python
def create_backend(tr):
    ephemeral_backend = StateBackend(tr)
    return CompositeBackend(
        default=FilesystemBackend(root_dir=self._root_dir, virtual_mode=True),
        routes={
            "/memories/": ephemeral_backend,
            "/conversation_history/": ephemeral_backend,
        },
    )
```

- File operations go to the `FilesystemBackend` with `virtual_mode=True` (reads are
  real, writes require approval).
- Memory and conversation history go to an ephemeral `StateBackend`.

## Code References

| File | Key Class / Function |
|------|---------------------|
| `libs/acp/deepagents_acp/agent.py` | `ACPDeepAgent`, `run_agent` |
| `libs/acp/deepagents_acp/utils.py` | Content block conversion functions |
| `libs/acp/deepagents_acp/__main__.py` | CLI entry point |
| `libs/acp/deepagents_acp/__init__.py` | Package initialization |
