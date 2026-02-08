# Edit Visualization in the CLI

## Overview

When the agent edits a file, the CLI displays a color-coded unified diff so the user
can see exactly what changed before and after the edit. Two separate contexts use this
visualization:

1. **After an edit completes** -- a `DiffMessage` is mounted in the chat showing the
   result of the `edit_file` tool.
2. **Before an edit is approved** -- the `EditFileApprovalWidget` shows the proposed
   diff inside the approval menu so the user can review changes before granting
   permission.

The core rendering lives in:

```
libs/cli/deepagents_cli/widgets/diff.py
```

## How Diffs Are Generated

The agent's `edit_file` tool receives `old_string` and `new_string` arguments. These
represent the text being replaced and its replacement. The diff is generated using
Python's standard library `difflib.unified_diff()`:

```python
# In libs/cli/deepagents_cli/widgets/tool_renderers.py (EditFileRenderer)

old_lines = old_string.split("\n")
new_lines = new_string.split("\n")

diff = difflib.unified_diff(
    old_lines,
    new_lines,
    fromfile="before",
    tofile="after",
    lineterm="",
    n=3,  # 3 lines of context around each change
)
```

The result is a list of unified diff lines. The first two header lines (`---` and `+++`)
are stripped for cleaner display.

## Color Coding Scheme

The diff renderer in `format_diff_textual()` applies distinct visual treatment to each
line type:

```
+-----------+-------------------+----------------------------+
| Line Type | Gutter            | Background                 |
+-----------+-------------------+----------------------------+
| Deletion  | Red bold bar (|)  | Subtle red (#2d1515)       |
| Addition  | Green bold bar (|)| Subtle green (#152d15)     |
| Context   | Dim vertical bar  | None (transparent)         |
+-----------+-------------------+----------------------------+
```

### Deletion Lines (lines starting with `-`)

```python
gutter = f"[red bold]{glyphs.gutter_bar}[/red bold]"
line_num = f"[dim]{old_num:>{width}}[/dim]"
content = f"[on #2d1515]{escaped_content}[/on #2d1515]"
```

The red gutter bar provides a strong visual signal. The background color `#2d1515` is
a dark red that is visible but not overwhelming.

### Addition Lines (lines starting with `+`)

```python
gutter = f"[green bold]{glyphs.gutter_bar}[/green bold]"
line_num = f"[dim]{new_num:>{width}}[/dim]"
content = f"[on #152d15]{escaped_content}[/on #152d15]"
```

The green gutter bar and dark green background `#152d15` complement the deletion style.

### Context Lines (lines starting with ` `)

```python
formatted.append(
    f"[dim]{glyphs.box_vertical}{old_num:>{width}}[/dim]  {escaped_content}"
)
```

Context lines use a dim vertical bar and no background, making them visually recede.

### Visual Example

```
+3  -2

|  1  def greet(name):
|  2      print(f"Hello, {name}")          <-- red gutter, red bg (deleted)
|  2      print(f"Hello, {name}!")         <-- green gutter, green bg (added)
|  3      return True                      <-- green gutter, green bg (added)
|  4
```

## EnhancedDiff Widget

The `EnhancedDiff` class is a Textual `Vertical` container that wraps the formatted
diff with structural elements:

```
libs/cli/deepagents_cli/widgets/diff.py
```

### Widget Structure

```
EnhancedDiff (Vertical, rounded border, dark background)
|
+-- Static (.diff-title)       "=== path/to/file ==="
|
+-- Static (.diff-content)     formatted diff lines with colors
|
+-- Static (.diff-stats)       "+3 -2"  (green/red counts)
```

### CSS Styling

```css
EnhancedDiff {
    height: auto;
    padding: 1;
    background: $surface-darken-1;
    border: round $primary;
}
```

The widget has a rounded border in the primary color, dark background, and automatic
height to fit its content. In ASCII-only terminals, the border falls back to plain
ASCII characters.

### Statistics Header

The `format_diff_textual()` function computes addition and deletion counts by scanning
the diff lines:

```python
additions = sum(1 for ln in lines if ln.startswith("+") and not ln.startswith("+++"))
deletions = sum(1 for ln in lines if ln.startswith("-") and not ln.startswith("---"))
```

These are rendered as a colored header at the top of the diff:

```
+5 -2
```

The same stats appear again in the `.diff-stats` footer of the `EnhancedDiff` widget
for redundancy when the diff is long.

## Truncation Behavior

Diffs can be long. The `format_diff_textual()` function accepts a `max_lines` parameter
(default: 100) that limits how many diff lines are rendered:

```python
if max_lines and line_count >= max_lines:
    formatted.append(f"\n[dim]... ({len(lines) - line_count} more lines)[/dim]")
    break
```

When truncated, a dim indicator shows how many lines were omitted:

```
... (47 more lines)
```

The `EnhancedDiff` widget passes `max_lines` through from its constructor, so callers
can customize the limit. The `DiffMessage` widget uses a default of 100 lines.

## Line Number Calculation

The renderer tracks old and new line numbers separately, extracted from hunk headers:

```python
if m := re.match(r"@@ -(\d+)(?:,\d+)? \+(\d+)", line):
    old_num, new_num = int(m.group(1)), int(m.group(2))
```

The line number column width is calculated from the maximum line number to ensure
alignment:

```python
width = max(3, len(str(max_line + len(lines))))
```

Deletion lines display `old_num` and increment it. Addition lines display `new_num` and
increment it. Context lines display `old_num` and increment both.

## DiffMessage Widget

`DiffMessage` is a simpler widget used for inline display of completed file edits in the
chat area. It is defined in `libs/cli/deepagents_cli/widgets/messages.py`:

```python
class DiffMessage(Static):
    def compose(self):
        if self._file_path:
            yield Static(f"[bold]File: {self._file_path}[/bold]", classes="diff-header")
        rendered = format_diff_textual(self._diff_content, max_lines=100)
        yield Static(rendered)
```

It renders the file path as a bold header, then the formatted diff below it. It uses
the same `format_diff_textual()` function as `EnhancedDiff`.

## EditFileApprovalWidget

When HITL is enabled and the agent calls `edit_file`, the user sees the proposed diff
**before** it executes. This is handled by `EditFileApprovalWidget` in:

```
libs/cli/deepagents_cli/widgets/tool_widgets.py
```

### How It Works

1. The `EditFileRenderer` in `tool_renderers.py` receives the tool arguments.
2. It calls `difflib.unified_diff()` to generate diff lines from `old_string` and
   `new_string`.
3. It returns `(EditFileApprovalWidget, data)` where `data` contains the file path,
   diff lines, and original strings.
4. The `ApprovalMenu` mounts the `EditFileApprovalWidget` inside its tool info area.

### Display Structure

```
EditFileApprovalWidget
|
+-- Static     "File: path/to/file  +3 -2"   (header with stats)
+-- Static     ""                              (spacer)
+-- Static*    colored diff lines              (one per line, up to 50)
+-- Static     "... (N more lines)"            (if truncated)
```

### Color Scheme in Approval

The approval widget uses slightly different (brighter) colors than the post-edit diff
to draw attention during review:

| Type     | Foreground | Background |
|----------|-----------|------------|
| Deletion | `#ff8787` (light red) | `#4a2020` (dark red) |
| Addition | `#8ce99a` (light green) | `#1e4620` (dark green) |
| Context  | `#aaaaaa` (gray) | None |

The truncation limit for approval diffs is 50 lines (`_MAX_DIFF_LINES`), lower than the
100-line default for completed diffs, since the approval widget is shown inside a
scrollable container with limited viewport.

### Fallback: String-Only Display

If diff lines cannot be generated (e.g., both `old_string` and `new_string` are empty
strings), the widget falls back to showing "Removing:" and "Adding:" sections with the
raw strings, capped at 20 lines each (`_MAX_PREVIEW_LINES`).

## Markup Escaping

All diff content passes through `_escape_markup()` before rendering:

```python
def _escape_markup(text: str) -> str:
    return text.replace("[", r"\[").replace("]", r"\]")
```

This prevents code containing Rich markup characters (square brackets) from being
interpreted as styling directives.

## Code References

| File | Key Class / Function |
|------|---------------------|
| `libs/cli/deepagents_cli/widgets/diff.py` | `EnhancedDiff`, `format_diff_textual`, `_escape_markup` |
| `libs/cli/deepagents_cli/widgets/messages.py` | `DiffMessage` |
| `libs/cli/deepagents_cli/widgets/tool_widgets.py` | `EditFileApprovalWidget`, `_MAX_DIFF_LINES`, `_MAX_PREVIEW_LINES` |
| `libs/cli/deepagents_cli/widgets/tool_renderers.py` | `EditFileRenderer._generate_diff` |
| `libs/cli/deepagents_cli/widgets/approval.py` | `ApprovalMenu` (mounts the approval widget) |
