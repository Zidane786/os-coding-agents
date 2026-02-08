# Streaming Display

## The Problem

The LLM sends text in small chunks (a few tokens at a time), at irregular intervals. Dumping each chunk to the screen immediately creates a jittery, unpleasant experience. Too slow, and the UI feels laggy. Too fast, and text jumps around.

Codex solves this with a **queue-drain** system that smooths out the display.

---

## The Pipeline

```
API sends chunks:  "I" "can" " see" " the" " bug\n" "It's" " on" " line" " 42\n"
        │
        ▼
MarkdownStreamCollector
  Buffers until newline:
    Buffer: "I can see the bug"  → complete line → EMIT
    Buffer: "It's on line 42"    → complete line → EMIT
        │
        ▼
QueuedLine (timestamped)
  Queue: [
    {line: "I can see the bug", queued_at: T+0ms},
    {line: "It's on line 42",   queued_at: T+50ms},
  ]
        │
        ▼
CommitTick (drain policy)
  Frame 1 (T+16ms): Drain 1 line → "I can see the bug" appears
  Frame 2 (T+32ms): Drain 1 line → "It's on line 42" appears
        │
        ▼
Screen shows text line-by-line, one per frame
```

---

## Why Buffer Until Newline?

Markdown can't be parsed mid-line:
- `**bold**` — The first `**` could be two asterisks or the start of bold
- `` `code` `` — Backtick could be the start of inline code or a literal backtick
- `- item` — A dash at line start is a list item

By waiting for the complete line (newline character), the parser always gets a parseable unit.

---

## The Drain Policy

**File:** `codex-rs/tui/src/streaming/commit_tick.rs`

The drain policy decides how many lines to show per frame:

### Normal Speed
- Queue has 1-3 lines
- Drain **1 line per frame** (every 16ms)
- Creates a smooth "typing" effect

### Catching Up
- Queue has 5+ lines (API is faster than display)
- Drain **2-3 lines per frame**
- Prevents the queue from growing unbounded

### Burst Drain
- Queue has 20+ lines (very far behind)
- Drain **all lines** at once
- Catches up immediately

### Adaptive Logic
```
oldest_age = queue[0].queued_at - now

if oldest_age < 16ms:
    drain 0 (wait for next frame)
elif oldest_age < 100ms:
    drain 1 (normal speed)
elif oldest_age < 500ms:
    drain 2-3 (catching up)
else:
    drain all (too far behind)
```

---

## Active Cell vs History Cells

### Active Cell
The message currently being streamed. It's mutable and changes every frame:
- New text is appended
- Markdown is re-parsed
- Height changes as content grows
- Has a cursor/spinner animation

### History Cells
Completed messages in the transcript. They're immutable:
- Fully rendered once when committed
- Cached for efficient re-rendering
- Don't change between frames

**Transition:** When the agent finishes responding, the active cell is "committed" — it becomes a history cell and a new empty active cell is created.

---

## Transcript Overlay (Ctrl+T)

Pressing Ctrl+T shows a scrollable overlay of the full conversation transcript. This is useful when the active cell is long and you want to see earlier content.

**Implementation:**
- A cached copy of the transcript is maintained
- Updated only when the active cell changes (tracked by `active_cell_revision`)
- Rendered on top of the normal chat view
- Dismisses on Ctrl+T again or Esc

---

## For Building Your Own

### Simple Streaming (Python)

```python
import sys
import time

def stream_text(text_chunks):
    """Display text chunks with a typing effect."""
    line_buffer = ""

    for chunk in text_chunks:
        line_buffer += chunk

        # Check for complete lines
        while "\n" in line_buffer:
            line, line_buffer = line_buffer.split("\n", 1)
            # Print complete line with slight delay
            print(line)
            time.sleep(0.02)  # 20ms per line

    # Print any remaining text
    if line_buffer:
        print(line_buffer)
```

### With Rich (Better)

```python
from rich.console import Console
from rich.live import Live
from rich.markdown import Markdown

console = Console()

def stream_markdown(chunks):
    """Stream markdown with live updating."""
    full_text = ""

    with Live(console=console, refresh_per_second=30) as live:
        for chunk in chunks:
            full_text += chunk
            live.update(Markdown(full_text))
```

---

**Previous:** [Rendering System →](./rendering-system.md) | **Next:** [Diff Display →](./diff-display.md)
