# Streaming and Rendering

## Overview

Deep Agents uses a bridge pattern to connect the LangGraph agent's async event stream
to Textual's widget tree. The bridge is the `TextualUIAdapter` class, defined in:

```
libs/cli/deepagents_cli/textual_adapter.py
```

The agent produces events via `agent.astream()`. The adapter consumes those events,
interprets their types, and calls back into the Textual app to mount or update widgets.
This separation keeps the streaming logic decoupled from the widget implementation.

## Architecture Diagram

```
+--------------------+         +---------------------+         +------------------+
|   LangGraph Agent  |         |  TextualUIAdapter   |         | Textual Widgets  |
|                    |         |                     |         |                  |
|  agent.astream()   | ------> | execute_task_textual| ------> | mount_message()  |
|                    |  async  |                     |  calls  | update_status()  |
|  yields chunks:    |  gen    | processes chunks    |  back   | set_spinner()    |
|  - AIMessageChunk  |         | buffers tool calls  |  into   | scroll_to_bottom |
|  - ToolMessage     |         | tracks namespaces   |  app    | request_approval |
|  - updates/interr. |         |                     |         |                  |
+--------------------+         +---------------------+         +------------------+
```

## The TextualUIAdapter

The adapter is initialized in `DeepAgentsApp.on_mount()` with six callback functions:

| Callback               | Signature                          | Purpose                          |
|------------------------|------------------------------------|----------------------------------|
| `mount_message`        | `async (widget) -> None`           | Mount a widget into `#messages`  |
| `update_status`        | `(str) -> None`                    | Set status bar text              |
| `request_approval`     | `async (request, id) -> Future`    | Show approval menu, return decision |
| `on_auto_approve_enabled` | `() -> None`                    | Update app state when auto-approve toggled |
| `scroll_to_bottom`     | `() -> None`                       | Sticky-scroll the chat area      |
| `set_spinner`          | `async (str | None) -> None`       | Show/hide the loading widget     |

The adapter also maintains internal state:

- `_current_tool_messages: dict[str, ToolCallMessage]` -- maps tool call IDs to their
  widget instances so that results can be routed back to the correct widget.
- `_token_tracker` -- reference to the token usage tracker for the status bar.

## Event Flow: execute_task_textual()

This is the core streaming function. It runs inside a Textual worker (background
coroutine) so the main event loop stays responsive.

### Step 1: Prepare Input

```python
stream_input = {"messages": [{"role": "user", "content": message_content}]}
```

The user's message is wrapped in a LangChain-compatible format. File mentions are
parsed and their contents are inlined. Images are included as multimodal content blocks.

### Step 2: Start Streaming

```python
async for chunk in agent.astream(
    stream_input,
    stream_mode=["messages", "updates"],
    subgraphs=True,
    config=config,
    durability="exit",
):
```

The stream yields 3-tuples of `(namespace, stream_mode, data)`.

- `namespace` identifies which (sub)graph produced the chunk. Only the main agent
  namespace (empty tuple `()`) is rendered in the chat. Subagent output is filtered.
- `stream_mode` is either `"messages"` or `"updates"`.

### Step 3: Process "updates" Mode

The `"updates"` stream carries two kinds of events:

1. **Interrupts** -- HITL (Human-in-the-Loop) requests that pause the agent until
   the user approves or rejects a tool call.
2. **Todo updates** -- plan changes from the `write_todos` tool (reserved for future UI).

When an interrupt is detected, the adapter validates it against the `HITLRequest` schema
and stores it in `pending_interrupts` for processing after the stream completes.

### Step 4: Process "messages" Mode

The `"messages"` stream carries `(message, metadata)` tuples. The adapter handles three
message types:

#### AIMessageChunk (Text)

```
message.content_blocks -> [{"type": "text", "text": "..."}]
```

1. The text is accumulated in `pending_text_by_namespace[ns_key]`.
2. If no `AssistantMessage` widget exists for this namespace, one is created and mounted.
3. The text chunk is appended via `current_msg.append_content(text)`, which feeds into
   `MarkdownStream` for incremental rendering.
4. `scroll_to_bottom()` is called to keep the new text visible.

#### AIMessageChunk (Tool Call)

```
message.content_blocks -> [{"type": "tool_call_chunk", "name": "...", "args": "...", "id": "..."}]
```

Tool calls arrive as incremental chunks because the LLM streams the JSON arguments
token by token. The adapter buffers them:

1. Each chunk is keyed by `chunk_index` or `chunk_id` in `tool_call_buffers`.
2. The `name` and `id` fields arrive in early chunks; `args` accumulates as a string.
3. When the accumulated `args` string is valid JSON (`json.loads` succeeds), the tool
   call is considered complete.
4. A `ToolCallMessage` widget is created and mounted.
5. The spinner is hidden to make room for the tool call display.
6. The tool call ID is recorded in `adapter._current_tool_messages` for later matching.

#### ToolMessage (Tool Result)

```
message.type == "tool"
message.tool_call_id == "<id>"
message.content == "<result>"
```

1. The adapter looks up the `ToolCallMessage` widget by `tool_call_id`.
2. It calls `set_success(output)` or `set_error(output)` on the widget.
3. The spinner is re-shown with "Thinking" to indicate the agent is processing the result.
4. If the tool was a file operation with a diff, a `DiffMessage` is mounted.

### Step 5: Flush Remaining Text

After the stream ends, any accumulated text in `pending_text_by_namespace` is flushed.
The `_flush_assistant_text_ns()` function either finalizes the existing
`AssistantMessage` by stopping its stream, or creates a new one with the full content.

### Step 6: Handle HITL

If interrupts were detected during streaming:

- **Auto-approve mode**: All tool calls are approved silently. Each `ToolCallMessage`
  is set to "running" state.
- **Manual mode**: The `request_approval()` callback mounts an `ApprovalMenu` inline
  in the chat. The function awaits a `Future` that resolves when the user decides.
  - Approve: tool calls proceed, widgets set to "running".
  - Reject: tool calls are marked rejected, the agent receives a `RejectDecision`.
  - Auto-approve: enables auto-approve for the session and approves all.

If approved, the loop continues with `Command(resume=hitl_response)` as the next input.
If rejected, the function returns immediately.

## MarkdownStream: Incremental Rendering

Textual's `Markdown` widget supports a streaming mode via `Markdown.get_stream()`.
Instead of calling `markdown.update(full_text)` on every chunk (which would re-parse
and re-render the entire document), `AssistantMessage` uses:

```python
stream = Markdown.get_stream(self._get_markdown())
await stream.write(text_chunk)
```

This appends the new text to the existing parse tree incrementally. When the response
is complete, `await stream.stop()` finalizes the content.

The pattern is:

```
AssistantMessage created (empty)
    |
    v
append_content("Hello ")    --> stream.write("Hello ")
append_content("world!\n")  --> stream.write("world!\n")
append_content("## Header") --> stream.write("## Header")
    |
    v
stop_stream()                --> stream.stop(), content finalized
```

This gives smooth, character-by-character rendering of markdown as the LLM generates text.

## Namespace Tracking

LangGraph supports subgraphs (e.g., the `task` tool spawns a subagent). Each subgraph
has its own namespace. The adapter tracks text and widgets **per namespace** to avoid
interleaving content from parallel subagents:

```python
pending_text_by_namespace: dict[tuple, str] = {}
assistant_message_by_namespace: dict[tuple, Any] = {}
```

Only the main agent namespace `()` is rendered in the chat. Subagent content is filtered
out at the top of the message processing loop:

```python
if not is_main_agent:
    continue
```

## Token Usage Tracking

Token counts are extracted from `AIMessageChunk.usage_metadata` during streaming:

```python
usage = message.usage_metadata
total_toks = usage.get("total_tokens", 0)
```

The tracker is hidden during streaming (to avoid flickering updates) and restored with
the final count when the stream ends.

## Interruption Handling

When the user presses Escape or Ctrl+C during streaming:

1. The Textual worker is cancelled via `worker.cancel()`.
2. `execute_task_textual()` catches `asyncio.CancelledError`.
3. An "Interrupted by user" message is mounted.
4. The accumulated state (partial text + pending tool calls) is saved to the agent's
   checkpoint via `agent.aupdate_state()` so the conversation context is preserved.
5. All pending tool calls are marked as "rejected" in the UI.
6. The token display is restored.

## Spinner States

The loading spinner transitions:

```
"Thinking"    -- initial state when user sends a message
   |
   v
None          -- hidden when assistant text starts arriving
   |
   v
None          -- hidden when a tool call is displayed
   |
   v
"Thinking"    -- re-shown after a tool result while agent processes
   |
   v
None          -- hidden when final response text arrives
```

## Code References

| File | Key Class / Function |
|------|---------------------|
| `libs/cli/deepagents_cli/textual_adapter.py` | `TextualUIAdapter`, `execute_task_textual`, `_flush_assistant_text_ns` |
| `libs/cli/deepagents_cli/app.py` | `DeepAgentsApp._run_agent_task`, `DeepAgentsApp._mount_message` |
| `libs/cli/deepagents_cli/widgets/messages.py` | `AssistantMessage.append_content`, `AssistantMessage.stop_stream` |
| `libs/cli/deepagents_cli/widgets/loading.py` | `LoadingWidget` |
| `libs/cli/deepagents_cli/file_ops.py` | `FileOpTracker` -- tracks file operations for diff display |
