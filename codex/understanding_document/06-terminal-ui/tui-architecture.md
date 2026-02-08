# TUI Architecture

## Framework

The terminal UI is built with:
- **Ratatui** — A Rust framework for building terminal UIs (like ncurses but modern)
- **Crossterm** — Cross-platform terminal control (keyboard events, colors, cursor)

These are NOT web technologies. The UI renders directly in your terminal using ANSI escape codes.

---

## Component Tree

```
App (app.rs — main state machine)
│
├── ChatWidget (chatwidget.rs — scrollable message area)
│   │
│   ├── History Cells (committed messages)
│   │   ├── UserMessageCell      — "fix the bug in auth.rs"
│   │   ├── AgentMessageCell     — "I'll read the file..." (markdown)
│   │   ├── ExecCell             — "$ cargo test" + output
│   │   ├── PlanCell             — Agent's plan display
│   │   ├── SkillCell            — Skill invocation
│   │   └── McpToolCell          — MCP tool call display
│   │
│   └── Active Cell (currently streaming response)
│       └── StreamState → MarkdownStreamCollector → QueuedLines
│
├── BottomPane (bottom_pane/ — input area + overlays)
│   │
│   ├── ChatComposer (chat_composer.rs — text input)
│   │   ├── Multi-line editing
│   │   ├── Enter to submit / Shift+Enter for newline
│   │   ├── @file autocomplete
│   │   └── /command suggestions
│   │
│   └── Overlays (modal views that appear on top)
│       ├── ApprovalOverlay      — "Approve this command?"
│       ├── ListSelectionView    — Model picker, skill picker
│       ├── FileSearchPopup      — @file search results
│       ├── CommandPopup         — /slash command list
│       └── FeedbackView         — Post-session feedback
│
└── Status Bar — Token usage, model name, connection status
```

---

## The Event Loop

**File:** `codex-rs/tui/src/tui.rs`

The TUI runs a single-threaded async event loop:

```
loop {
    // 1. Wait for the next event (with 16ms frame timeout)
    select! {
        event = crossterm_events.next() => {
            // Keyboard press, mouse click, window resize
            app.on_event(event);
        }
        event = protocol_events.next() => {
            // Agent message delta, tool call, turn complete
            app.update(event);
        }
        _ = frame_timer.tick() => {
            // 16ms elapsed — time to redraw
        }
    }

    // 2. Render the current state
    terminal.draw(|frame| {
        app.render(frame);
    });
}
```

**Frame rate:** 16ms interval = ~60 FPS

**Event types:**
- **Keyboard events** — User typing, shortcuts (Ctrl+C, Ctrl+T, etc.)
- **Protocol events** — Messages from the agent core (text deltas, tool calls, approvals)
- **Timer events** — Frame ticks for animations
- **Window resize** — Terminal window changed size

---

## Terminal Modes

### Raw Mode
The terminal is put in "raw mode" at startup:
- Keypresses are sent immediately (no line buffering)
- No echo (characters don't automatically appear)
- Special keys (Ctrl+C, Ctrl+Z) don't trigger signals
- The application handles everything

### Alternate Screen
Like vim, Codex takes over the entire terminal:
- Saves the current terminal content
- Clears the screen
- Renders its own UI
- Restores the original content on exit

**Can be disabled:**
```bash
codex --no-alt-screen  # Inline mode (useful for tmux/screen)
```

### Keyboard Enhancement
Enables modern terminal features:
- Disambiguate escape codes (tell Shift+Enter from Enter)
- Report modified keys
- Required for multi-line input (Shift+Enter = newline)

---

## Input Handling Flow

```
User presses a key
        │
        ▼
Crossterm captures KeyEvent
        │
        ▼
App::on_event()
        │
        ▼
ChatWidget::on_key()
        │
        ├── Is there an active overlay? (approval, file search, etc.)
        │   └── YES → Overlay handles the key first
        │       ├── Esc → Close overlay
        │       ├── Enter → Select/confirm
        │       └── Other → Overlay-specific handling
        │
        ├── Is it a global shortcut?
        │   ├── Ctrl+C → Interrupt agent / Cancel
        │   ├── Ctrl+D → EOF / Exit
        │   ├── Ctrl+T → Toggle transcript overlay
        │   └── Ctrl+X → Open in external editor
        │
        └── Pass to ChatComposer
            ├── Printable char → Insert into text
            ├── Enter → Submit prompt
            ├── Shift+Enter → Insert newline
            ├── Backspace → Delete char
            ├── Up/Down arrow → History navigation
            └── @ → Start file search
```

---

## State Management

**File:** `codex-rs/tui/src/app.rs` (130KB)

The `App` struct is the main state machine. It tracks:

```rust
struct App {
    // Conversation
    transcript: Vec<HistoryCell>,     // Committed messages
    active_cell: Box<dyn HistoryCell>, // Currently streaming message

    // UI state
    bottom_pane: BottomPane,          // Input area + overlays
    scroll_position: usize,           // Viewport scroll
    focus: Focus,                     // What has keyboard focus

    // Session
    session: Session,                 // Core session handle
    config: Config,                   // Current configuration
    token_usage: TokenUsage,          // Token counters

    // Display
    alt_screen: bool,                 // Using alternate screen?
    terminal_width: u16,              // Current terminal width
    terminal_height: u16,             // Current terminal height
}
```

---

## For Building Your Own

### Python TUI Options

| Library | Style | Best For |
|---------|-------|----------|
| **textual** | Rich TUI framework | Full-featured UI (like Codex TUI) |
| **rich** | Print formatting | Simpler output (diffs, markdown, spinners) |
| **prompt_toolkit** | Input handling | Advanced input (autocomplete, history) |
| **click** | CLI framework | Argument parsing, simple interaction |

### Progression Path

1. **V1:** Plain `print()` + `input()` — Just get the agent loop working
2. **V2:** `rich` for pretty output — Colored diffs, markdown, spinners
3. **V3:** `prompt_toolkit` for input — History, autocomplete, multi-line
4. **V4:** `textual` for full TUI — Scrollable chat, overlays, streaming

### Minimal Python UI

```python
from rich.console import Console
from rich.markdown import Markdown
from rich.syntax import Syntax

console = Console()

def display_agent_message(text):
    console.print(Markdown(text))

def display_command(command, output, exit_code):
    console.print(f"[dim]$ {command}[/dim]")
    if output:
        console.print(output[:500])  # Truncate
    color = "green" if exit_code == 0 else "red"
    console.print(f"[{color}]Exit code: {exit_code}[/{color}]")

def display_diff(diff_text):
    console.print(Syntax(diff_text, "diff", theme="monokai"))

def get_input():
    return console.input("[bold cyan]> [/bold cyan]")
```

---

**Previous:** [Execution Policy →](../05-safety-layer/execution-policy.md) | **Next:** [Rendering System →](./rendering-system.md)
