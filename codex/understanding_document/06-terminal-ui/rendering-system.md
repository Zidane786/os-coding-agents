# Rendering System

## How Things Get Painted on Screen

Ratatui uses an **immediate-mode rendering** approach: every frame, the entire UI is redrawn from scratch. The framework handles diffing the output to minimize actual terminal writes.

---

## The Rendering Cycle

```
Every 16ms (60 FPS):
        │
        ▼
terminal.draw(|frame| {
    // 1. Calculate layout (how much space each component gets)
    let chunks = Layout::default()
        .direction(Direction::Vertical)
        .constraints([
            Constraint::Min(5),      // Chat area (flexible, takes remaining space)
            Constraint::Length(3),    // Status bar (fixed height)
            Constraint::Length(h),    // Input area (dynamic height)
        ])
        .split(frame.size());

    // 2. Render each component into its area
    chat_widget.render(chunks[0], frame.buffer_mut());
    status_bar.render(chunks[1], frame.buffer_mut());
    bottom_pane.render(chunks[2], frame.buffer_mut());

    // 3. If overlay is active, render it on top
    if let Some(overlay) = &approval_overlay {
        overlay.render(centered_area, frame.buffer_mut());
    }
});
```

**Key concept:** Components don't draw to the screen directly. They draw to a `Buffer` (a 2D grid of styled characters). Ratatui then diffs this buffer against the previous frame and only sends the changed characters to the terminal.

---

## The Renderable Trait

**File:** `codex-rs/tui/src/render/renderable.rs`

Every UI element implements this trait:

```rust
trait Renderable: Send + Sync {
    /// Paint this element into the given area of the buffer
    fn render(&self, area: Rect, buf: &mut Buffer);

    /// How tall does this element want to be at the given width?
    fn desired_height(&self, width: u16) -> u16;
}
```

**Implementations:**
- `ColumnRenderable` — Stacks items vertically (like a flexbox column)
- `InsetRenderable` — Adds padding/margins around content
- `FlexRenderable` — Flexible layout with grow/shrink

This composable system lets complex UIs be built from simple pieces.

---

## Markdown Rendering

**File:** `codex-rs/tui/src/markdown_render.rs`

Agent responses are markdown. The TUI renders them with formatting:

```markdown
## Bug Fix

I found the issue in `auth.rs`:

```rust
let token = generate_token(user)?;
```

The **null check** was missing on line 42.
```

Renders as (in terminal):

```
  Bug Fix                           (bold, cyan)
                                    (blank line)
  I found the issue in auth.rs:     (normal, `auth.rs` highlighted)
                                    (blank line)
  let token = generate_token(user)?; (syntax highlighted, background)
                                    (blank line)
  The null check was missing...     (normal, "null check" bold)
```

**Supported elements:**
- Headings (h1-h6, with different colors/sizes)
- Bold, italic, strikethrough, inline code
- Code blocks (with bash syntax highlighting via tree-sitter)
- Lists (ordered and unordered)
- Blockquotes
- Links

**Parser:** `pulldown-cmark` (CommonMark standard)

---

## Syntax Highlighting

**File:** `codex-rs/tui/src/render/highlight.rs`

Code blocks get syntax highlighting:

```
let x = 42;  →  "let" (keyword, purple)
                "x"   (variable, white)
                "="   (operator, white)
                "42"  (number, yellow)
                ";"   (punctuation, white)
```

Currently supports **bash** syntax highlighting using tree-sitter. Other languages are rendered with a monospace background but without token-level coloring.

---

## History Cells (Message Rendering)

**File:** `codex-rs/tui/src/history_cell.rs`

Each message in the chat is a "history cell" that knows how to render itself:

### UserMessageCell
```
┌─ You ──────────────────────────────┐
│ fix the bug in auth.rs             │
└────────────────────────────────────┘
```

### AgentMessageCell
```
┌─ Agent ────────────────────────────┐
│ I found the issue. The null check  │
│ was missing on line 42...          │
│                                    │
│ src/auth.rs   +3 -1               │
│   - let token = generate_token()   │  (red)
│   + let token = generate_token()?  │  (green)
└────────────────────────────────────┘
```

### ExecCell
```
┌─ Command ──────────────────────────┐
│ $ cargo test --lib                 │  (syntax highlighted)
│   running 5 tests                  │
│   test auth::test_login ... ok     │
│   [... 3 more lines]              │
│   Exit code: 0 (1.5s)             │  (green)
└────────────────────────────────────┘
```

---

## Text Wrapping

**File:** `codex-rs/tui/src/wrapping.rs`

Terminal width varies. Long lines must wrap properly:

```
Terminal width: 40 chars

Input: "I found a critical bug in the authentication module that causes token expiry"

Wrapped:
  "I found a critical bug in the"
  "authentication module that"
  "causes token expiry"
```

**Rules:**
- Wrap at word boundaries (never break mid-word)
- Respect Unicode character widths (CJK characters are 2 cells wide)
- Preserve indentation on continuation lines
- Handle ANSI escape codes (colors) without counting them as width

---

## For Building Your Own

With Python and `rich`:

```python
from rich.console import Console
from rich.panel import Panel
from rich.markdown import Markdown
from rich.syntax import Syntax

console = Console()

# User message
console.print(Panel("fix the bug in auth.rs", title="You", border_style="blue"))

# Agent message with markdown
md = Markdown("I found the issue. The **null check** was missing on line 42.")
console.print(Panel(md, title="Agent", border_style="green"))

# Command execution
console.print("[dim]$ cargo test --lib[/dim]")
console.print("running 5 tests")
console.print("[green]test auth::test_login ... ok[/green]")
console.print("[dim]Exit code: 0 (1.5s)[/dim]")

# Diff
diff_text = """--- a/auth.rs
+++ b/auth.rs
@@ -40,3 +40,5 @@
-    let token = generate_token(user);
+    let token = generate_token(user)?;
+    if token.is_expired() {
+        return Err(AuthError::ExpiredToken);
+    }"""
console.print(Syntax(diff_text, "diff"))
```

---

**Previous:** [TUI Architecture →](./tui-architecture.md) | **Next:** [Streaming Display →](./streaming-display.md)
