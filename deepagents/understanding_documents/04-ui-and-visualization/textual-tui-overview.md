# Textual TUI Overview

## What Is Textual?

Textual is a Python framework for building rich terminal user interfaces (TUIs). It renders
styled widgets -- buttons, scrollable containers, markdown, input fields -- directly in the
terminal. There is no web browser, no HTTP server, and no WebSocket involved. The entire
application runs as a **single Python process** using an async event loop.

Deep Agents chose Textual because:

1. **Zero external dependencies at runtime** -- no Electron, no browser tab, no port binding.
2. **Rich rendering** -- full 24-bit color, borders, padding, markdown, and mouse support.
3. **Async-native** -- Textual's event loop integrates cleanly with LangGraph's async
   streaming (`astream()`), avoiding thread-pool hacks.
4. **CSS-like styling** -- layout and appearance are separated from logic via `.tcss` files.

## App Entry Point

The application class is `DeepAgentsApp(App)`, defined in:

```
libs/cli/deepagents_cli/app.py
```

It subclasses `textual.app.App` and is the root of the entire widget tree.

### Key Constructor Parameters

| Parameter        | Purpose                                           |
|------------------|---------------------------------------------------|
| `agent`          | Pre-configured LangGraph `Pregel` graph           |
| `assistant_id`   | Identifier used for memory storage                |
| `backend`        | `CompositeBackend` for file operations             |
| `auto_approve`   | Start with HITL auto-approve enabled              |
| `cwd`            | Working directory shown in the status bar          |
| `thread_id`      | Optional thread ID for session persistence         |
| `initial_prompt` | Prompt auto-submitted when the session starts      |

### Startup Sequence

```
run_textual_app()
    |
    v
DeepAgentsApp.__init__()     -- stores config, no I/O
    |
    v
App.run_async()              -- Textual takes over the terminal
    |
    v
compose()                    -- builds the initial widget tree
    |
    v
on_mount()                   -- wires up adapter, session, token tracker
    |                           focuses input, submits initial_prompt if set
    v
Event loop runs              -- processes user input and agent output
```

## Widget Composition

The `compose()` method builds this tree:

```
DeepAgentsApp
|
+-- VerticalScroll  (#chat)
|   |
|   +-- WelcomeBanner  (#welcome-banner)
|   |
|   +-- Container  (#messages)           <-- all chat messages mount here
|   |
|   +-- Container  (#bottom-app-container)
|   |   |
|   |   +-- ChatInput  (#input-area)     <-- user types here
|   |
|   +-- Static  (#chat-spacer)           <-- fills viewport below input
|
+-- StatusBar  (#status-bar)             <-- bottom bar with mode, tokens, cwd
```

The `#chat` `VerticalScroll` is the primary scrollable region. All dynamically created
messages (user bubbles, assistant responses, tool calls, diffs) are mounted into `#messages`.

The `#chat-spacer` fills the remaining viewport height so the input bar appears near the
bottom on first launch. It is removed when the first message is sent.

## Key Widgets

### ChatInput (`libs/cli/deepagents_cli/widgets/chat_input.py`)

A multi-mode input widget. The user types plain text, `!bash commands`, or `/slash commands`.
It emits `ChatInput.Submitted` messages that the app routes to the appropriate handler.

### AssistantMessage (`libs/cli/deepagents_cli/widgets/messages.py`)

Renders the agent's streaming text response. Uses Textual's `MarkdownStream` internally
for incremental rendering -- each new text chunk is appended via `append_content(text)`,
which writes to the stream without re-rendering the entire document.

### ToolCallMessage (`libs/cli/deepagents_cli/widgets/messages.py`)

Displays a single tool invocation. It transitions through states:
pending -> running (animated spinner) -> success / error / rejected.
Output is collapsible -- a 6-line / 400-char preview is shown by default, expandable
with click or Ctrl+E.

### ApprovalMenu (`libs/cli/deepagents_cli/widgets/approval.py`)

An inline approval widget mounted into the `#messages` container (not a modal dialog).
Presents three options: Approve, Reject, Auto-approve. Navigation via arrow keys, j/k,
number keys, or y/n/a shortcuts. Posts an `ApprovalMenu.Decided` message when the user
chooses.

### EnhancedDiff (`libs/cli/deepagents_cli/widgets/diff.py`)

A styled container for unified diffs. Displays a title bar, color-coded diff lines, and
a statistics footer with addition/deletion counts.

### StatusBar (`libs/cli/deepagents_cli/widgets/status.py`)

Bottom bar showing current working directory, input mode indicator, auto-approve toggle
state, and live token count.

### WelcomeBanner (`libs/cli/deepagents_cli/widgets/welcome.py`)

One-time banner shown at session start with the thread ID and basic help hints.

## No WebSocket, No HTTP

Deep Agents CLI is entirely in-process. The data flow is:

```
User keystroke
    |
    v
Textual event loop (asyncio)
    |
    v
ChatInput.Submitted message
    |
    v
App._handle_user_message()
    |
    v
execute_task_textual()          -- calls agent.astream() directly
    |
    v
TextualUIAdapter callbacks      -- mount_message, scroll, set_spinner
    |
    v
Widget tree updates in-place    -- Textual re-renders affected regions
    |
    v
Terminal output via escape codes
```

There is no serialization layer between the agent and the UI. The `TextualUIAdapter`
receives Python objects (widget instances) and mounts them directly into the Textual
DOM. This eliminates the latency and complexity of a client-server architecture.

## Input and Output Flow

### Input Path

1. The user types into `ChatInput` (a `TextArea` wrapper).
2. On Enter, `ChatInput` posts a `Submitted` message with the raw text and a mode flag
   (`"text"`, `"bash"`, or `"command"`).
3. `DeepAgentsApp.on_chat_input_submitted()` dispatches:
   - `"bash"` -> `_handle_bash_command()` runs via `subprocess.run()` in a thread.
   - `"command"` -> `_handle_command()` processes `/clear`, `/help`, `/tokens`, etc.
   - `"text"` -> `_handle_user_message()` sends to the LangGraph agent.

### Output Path

1. `_handle_user_message()` calls `execute_task_textual()` inside a Textual worker
   (background coroutine that does not block the event loop).
2. `execute_task_textual()` iterates over `agent.astream()` chunks.
3. For each chunk, the `TextualUIAdapter` calls back into the app to:
   - Mount `AssistantMessage` widgets and stream text into them.
   - Mount `ToolCallMessage` widgets and update their state.
   - Mount `DiffMessage` widgets for file edits.
   - Show/hide the loading spinner.
   - Scroll the chat to keep new content visible (sticky scroll).
4. When the stream ends or is interrupted, `_cleanup_agent_task()` re-enables the
   input field and restores the token display.

## Key Bindings

| Key          | Action                                    |
|--------------|-------------------------------------------|
| Escape       | Interrupt agent, reject approval, dismiss modal |
| Ctrl+C       | Interrupt agent or double-press to quit   |
| Ctrl+D       | Quit immediately                          |
| Ctrl+T / Shift+Tab | Toggle auto-approve mode            |
| Ctrl+E       | Toggle expand/collapse on latest tool output |
| y / 1        | Quick-approve in approval menu            |
| n / 2        | Quick-reject in approval menu             |
| a / 3        | Quick-auto-approve in approval menu       |

## Sticky Scroll Behavior

The chat area uses a "sticky scroll" pattern. When the user is near the bottom of the
scroll region (within 100 pixels), new content automatically scrolls into view. If the
user has scrolled up to read earlier content, the view stays in place -- the application
does not drag them back down.

This is implemented in `_scroll_chat_to_bottom()`:

```python
distance_from_bottom = chat.max_scroll_y - chat.scroll_y
if distance_from_bottom < 100:
    chat.scroll_end(animate=False)
```

## Code References

| File | Key Class / Function |
|------|---------------------|
| `libs/cli/deepagents_cli/app.py` | `DeepAgentsApp`, `run_textual_app` |
| `libs/cli/deepagents_cli/app.tcss` | CSS styling for all widgets |
| `libs/cli/deepagents_cli/textual_adapter.py` | `TextualUIAdapter`, `execute_task_textual` |
| `libs/cli/deepagents_cli/widgets/messages.py` | `AssistantMessage`, `ToolCallMessage`, `UserMessage` |
| `libs/cli/deepagents_cli/widgets/approval.py` | `ApprovalMenu` |
| `libs/cli/deepagents_cli/widgets/diff.py` | `EnhancedDiff`, `format_diff_textual` |
| `libs/cli/deepagents_cli/widgets/chat_input.py` | `ChatInput` |
| `libs/cli/deepagents_cli/widgets/status.py` | `StatusBar` |
| `libs/cli/deepagents_cli/widgets/welcome.py` | `WelcomeBanner` |
