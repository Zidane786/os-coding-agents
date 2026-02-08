# Tool Call Visualization

## Overview

Every tool invocation by the agent is rendered as a `ToolCallMessage` widget in the
chat area. This widget provides a compact, interactive display that shows what tool
was called, its arguments, execution status, and output. The implementation lives in:

```
libs/cli/deepagents_cli/widgets/messages.py
```

## Widget States and Transitions

A `ToolCallMessage` moves through a strict state machine:

```
                +---> success
                |
pending ---> running ---> error
                |
                +---> rejected
                |
                +---> skipped
```

### Pending

The initial state when the tool call is first displayed. The agent has decided to call
a tool but execution has not started (it may be waiting for HITL approval).

- No status indicator is shown.
- The tool header and arguments are visible.

### Running

Set when the tool call is approved and execution begins. An animated spinner shows
elapsed time.

- The status widget is visible with class `pending` (yellow color).
- A spinner animation runs at 100ms intervals.
- The elapsed time counter updates: `"Running... (3s)"`.

### Success

Set when the tool returns a result successfully.

- The status widget is hidden (output speaks for itself).
- Output is displayed in preview mode (collapsible).
- The border remains at its default color.

### Error

Set when the tool returns an error.

- The status widget shows a red error icon and "Error" text.
- For shell commands, the full command is prepended to the error output.
- Output is always shown fully expanded (not collapsed).
- The border gains the `error` class (red styling).

### Rejected

Set when the user rejects the tool call via the approval menu, or when the agent is
interrupted.

- The status widget shows a yellow error icon and "Rejected" text.
- No output is displayed.

### Skipped

Set when a tool call is skipped because another tool in the same batch was rejected.

- The status widget shows dim "Skipped" text.
- Uses the same styling as rejected.

## Widget Structure

```
ToolCallMessage (Vertical, left border)
|
+-- Static (.tool-header)          "edit_file path/to/file"
|
+-- Static (.tool-args)            "(key1=val1, key2=val2)"  [optional]
|
+-- Static (#status)               spinner / error / rejected  [hidden initially]
|
+-- Static (#output-preview)       truncated output  [hidden initially]
|
+-- Static (#output-full)          full output  [hidden initially]
|
+-- Static (#output-hint)          "... N more -- click to expand"  [hidden initially]
```

All status and output widgets start hidden (`display = False`) and are shown only
when their state is relevant.

## Spinner Animation

The spinner is driven by `set_interval(0.1, self._update_running_animation)`, which
calls the animation method every 100ms:

```python
def _update_running_animation(self) -> None:
    spinner_frames = get_glyphs().spinner_frames
    frame = spinner_frames[self._spinner_position]
    self._spinner_position = (self._spinner_position + 1) % len(spinner_frames)

    elapsed = ""
    if self._start_time is not None:
        elapsed_secs = int(time() - self._start_time)
        elapsed = f" ({elapsed_secs}s)"

    self._status_widget.update(f"[yellow]{frame} Running...{elapsed}[/yellow]")
```

The spinner frames are provided by the glyph configuration, which adapts to the
terminal's character set capability (Unicode or ASCII). The elapsed time is computed
from `self._start_time`, which is set when `set_running()` is called.

The timer is stopped by `_stop_animation()` when the tool transitions to any terminal
state (success, error, rejected, skipped).

## Tool Header Display

The header line is formatted by `format_tool_display()` (from `libs/cli/deepagents_cli/ui.py`),
which produces a compact description of the tool call. For example:

- `edit_file path/to/file.py`
- `grep "pattern" --glob "*.py"`
- `execute ls -la`

The header is rendered in bold amber/yellow (`#f59e0b`).

## Tool Arguments Display

Arguments are shown on a separate line below the header, but only for tools where the
header does not already capture the key information. The set of tools that suppress
argument display is:

```python
_TOOLS_WITH_HEADER_INFO = {
    "ls", "read_file", "write_file", "edit_file", "glob", "grep",
    "execute", "shell", "web_search", "fetch_url", "http_request",
    "task", "write_todos",
}
```

For other tools, up to 3 arguments are shown inline:

```python
args_str = ", ".join(f"{k}={v!r}" for k, v in list(args.items())[:_MAX_INLINE_ARGS])
if len(args) > _MAX_INLINE_ARGS:
    args_str += ", ..."
```

For `write_file` and `edit_file`, large arguments like `content`, `old_string`, and
`new_string` are filtered out to keep the display compact.

## Collapsible Output Preview

When a tool completes successfully, its output is shown in a collapsible format:

### Preview Mode (Default)

- Maximum 6 lines or 400 characters, whichever is smaller.
- A hint line shows the truncation info and expand instructions.
- Example: `... 10 more lines -- click or Ctrl+E to expand`

### Expanded Mode

- Full output is displayed with formatting.
- A hint line shows: `click or Ctrl+E to collapse`

### Toggling

Output is toggled by:

1. **Clicking** anywhere on the `ToolCallMessage` widget (`on_click` handler).
2. **Pressing Ctrl+E**, which toggles the most recent tool output
   (`DeepAgentsApp.action_toggle_tool_output()`).

```python
def toggle_output(self) -> None:
    if not self._output:
        return
    self._expanded = not self._expanded
    self._update_output_display()
```

## Tool-Specific Formatters

The `_format_output()` method dispatches to specialized formatters based on the tool
name. Each formatter produces a `FormattedOutput` dataclass with `content` (Rich markup
string) and optional `truncation` info.

### Formatter Registry

| Tool Name     | Formatter Method          | Special Behavior                        |
|---------------|---------------------------|-----------------------------------------|
| `write_todos` | `_format_todos_output`    | Renders checklist with status icons     |
| `ls`          | `_format_ls_output`       | Color-codes files by extension          |
| `read_file`   | `_format_file_output`     | Plain text with line truncation         |
| `write_file`  | `_format_file_output`     | Plain text with line truncation         |
| `edit_file`   | `_format_file_output`     | Plain text with line truncation         |
| `grep`        | `_format_search_output`   | Parses file paths from results          |
| `glob`        | `_format_search_output`   | Shows relative paths                    |
| `shell`       | `_format_shell_output`    | Dims the `$ command` line               |
| `bash`        | `_format_shell_output`    | Dims the `$ command` line               |
| `execute`     | `_format_shell_output`    | Dims the `$ command` line               |
| `web_search`  | `_format_web_output`      | Formats search results with titles/URLs |
| `fetch_url`   | `_format_web_output`      | Formats markdown or JSON content        |
| `http_request`| `_format_web_output`      | Formats response body                   |
| `task`        | `_format_task_output`     | Plain text subagent output              |
| (default)     | escaped raw text          | Markup-safe fallback                    |

### Example: Todo Formatter

```
    2 active | 1 pending | 1 done

    * active  Implement authentication module
    * active  Write unit tests for auth
    o todo    Update documentation
    v done    Set up project structure
```

The formatter parses the tool output (a Python list of dicts), counts statuses, and
renders each item with appropriate glyphs and colors.

### Example: ls Formatter

```
    app.py
    config/
    README.md
    pyproject.toml
```

Files are color-coded: Python files in blue, config files in amber, directories in
green, documentation in default color.

### Example: Shell Formatter

```
    $ git status
    On branch main
    nothing to commit, working tree clean
```

The command line (starting with `$`) is rendered in dim style to distinguish it from
the output.

## Output Prefix

All output is prefixed with a glyph marker for visual separation:

```python
def _prefix_output(self, content: str) -> str:
    output_prefix = get_glyphs().output_prefix
    prefixed = f"{output_prefix} {lines[0]}"
    if len(lines) > 1:
        prefixed += "\n" + "\n".join(f"  {line}" for line in lines[1:])
    return prefixed
```

This adds a small marker character before the first line and indents continuation lines.

## CSS Styling

The widget uses a left border as its primary visual element:

```css
ToolCallMessage {
    border-left: wide #3b3b3b;
}

ToolCallMessage:hover {
    border-left: wide #525252;
}
```

Status colors are applied via CSS classes:

| Class      | Color     | Hex       |
|------------|-----------|-----------|
| `.pending` | Yellow    | `#f59e0b` |
| `.success` | Green     | `#10b981` |
| `.error`   | Red       | `#ef4444` |
| `.rejected`| Yellow    | `#f59e0b` |

## Lifecycle in the Streaming Pipeline

1. **Tool call chunk arrives** in `execute_task_textual()`.
2. Adapter buffers chunks until JSON args are complete.
3. `ToolCallMessage` is created and mounted (state: `pending`).
4. If HITL is active, `ApprovalMenu` is shown.
5. On approval, `set_running()` is called (state: `running`, spinner starts).
6. On auto-approve, `set_running()` is called immediately.
7. When `ToolMessage` arrives from the agent, `set_success()` or `set_error()` is called.
8. The spinner stops, output is displayed.
9. If the user interrupts, `set_rejected()` is called on all pending tool calls.

## Code References

| File | Key Class / Function |
|------|---------------------|
| `libs/cli/deepagents_cli/widgets/messages.py` | `ToolCallMessage`, `FormattedOutput` |
| `libs/cli/deepagents_cli/ui.py` | `format_tool_display`, `format_tool_message_content` |
| `libs/cli/deepagents_cli/config.py` | `get_glyphs` (spinner frames, icons) |
| `libs/cli/deepagents_cli/textual_adapter.py` | Tool call buffering and state transitions |
| `libs/cli/deepagents_cli/app.py` | `action_toggle_tool_output` |
