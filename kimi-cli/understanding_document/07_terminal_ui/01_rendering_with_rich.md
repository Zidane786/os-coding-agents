# Rendering with Rich

> **What is this?** How the Rich library powers the terminal UI --- rendering markdown, syntax-highlighted code, colored diffs, spinners, and live-updating displays.

---

## What Is Rich?

Rich (see [Glossary](../GLOSSARY.md)) is a Python library that turns plain terminal output into beautifully formatted displays. Instead of `print("Loading...")`, you get spinners, progress bars, colored text, tables, and even rendered markdown.

**Source files:** `src/kimi_cli/ui/shell/console.py`, `src/kimi_cli/ui/shell/visualize.py`, `src/kimi_cli/utils/rich/`

## Key Rich Components Used

### Console

The `Console` object is the entry point to Rich. It's configured once and used everywhere:

```python
# In src/kimi_cli/ui/shell/console.py
from rich.console import Console
console = Console()  # configured with theme, width, etc.
```

### Live Display

Rich's `Live` context manager enables real-time updating of terminal output. Instead of printing new lines, it refreshes the same area:

```python
from rich.live import Live

with Live(refresh_per_second=10, transient=True) as live:
    live.update(renderable)  # Updates the display in-place
```

This is how streaming LLM responses work --- each new token updates the same display area at 10fps, then the final output is printed permanently when the turn ends (`transient=True` means the live display clears when the context exits).

### Markdown Rendering

Rich can render Markdown directly in the terminal:

```python
from rich.markdown import Markdown
md = Markdown("# Hello\nThis is **bold** and `code`.")
console.print(md)
```

This is used to render LLM text responses with proper formatting --- headers, bold, italic, code blocks, lists, and links.

### Syntax Highlighting

Code blocks in the LLM's response are highlighted using Rich's `Syntax` class:

```python
from rich.syntax import Syntax
syntax = Syntax(code, "python", theme="monokai", line_numbers=True)
console.print(syntax)
```

### Spinners

While the LLM is thinking or a tool is executing, spinners show activity:

```python
from rich.spinner import Spinner
spinner = Spinner("dots", text="Thinking...")
```

Three spinner types are used:
- **Dots spinner** --- While waiting for LLM response
- **Tool spinner** --- While a tool is executing
- **Compaction spinner** --- During context compaction

### Panels and Boxes

Approval dialogs and tool results are wrapped in styled panels:

```python
from rich.panel import Panel
panel = Panel(content, title="Shell wants to run a command", border_style="yellow")
```

## The Rendering Pipeline

```
Wire events arrive
        │
        ▼
Visualizer receives event
        │
        ├── TextPart → Append to current _ContentBlock
        │                 → Re-render as Markdown
        │
        ├── ToolCallPart → Show in _ToolCallBlock
        │                    → Spinner + streaming arguments
        │
        ├── ToolResult → Update _ToolCallBlock
        │                  → Show success/error status
        │
        ├── ApprovalRequest → _ApprovalRequestPanel
        │                      → Colored diff + button bar
        │
        └── StatusUpdate → Update status bar
                            → Context usage percentage
        │
        ▼
Live.update(composed_display)
```

## Composable Blocks

The visualizer (`src/kimi_cli/ui/shell/visualize.py`) maintains a list of "blocks" that compose vertically:

```python
class _ContentBlock:
    """Accumulates text and renders as Markdown."""
    text: str = ""

    def render(self):
        return Markdown(self.text)

class _ToolCallBlock:
    """Shows a tool call with spinner and arguments."""
    tool_name: str
    arguments: str
    status: str  # "running", "success", "error"

    def render(self):
        if self.status == "running":
            return Spinner("dots") + Text(f" {self.tool_name}({self.arguments})")
        elif self.status == "success":
            return Text(f"✓ {self.tool_name}", style="green")
        else:
            return Text(f"✗ {self.tool_name}", style="red")
```

The `Live` display composes all current blocks into a single renderable each frame.

## Why This Matters for Building Your Own

Rich is the recommended terminal rendering library for Python agentic CLIs:

1. **Markdown rendering** --- LLM responses are often markdown-formatted
2. **Live display** --- Essential for streaming token-by-token
3. **Syntax highlighting** --- Makes code blocks readable
4. **Spinners** --- Visual feedback during long operations
5. **Panels and tables** --- Clean layout for diffs and status

Start with `console.print(Markdown(text))` for responses and `Live` for streaming. Add spinners and panels as your UI grows.

---

**Next:** [02_interactive_input.md](./02_interactive_input.md) --- How prompt-toolkit powers the input experience
