# Level 5: Edit Visualization

> Prerequisite: [Level 4 -- Build a TUI](04-level-4-build-a-tui.md)
>
> Next: Level 6 -- Context Management (coming soon)

---

## Goal

When the agent edits a file, show a beautiful color-coded diff so the user
can see exactly what changed. This adds transparency and trust -- users can
verify edits before they are applied and understand what the agent did.

---

## The Concept

Every time `edit_file` runs, we know the `old_string` and `new_string`. From
these, we can generate a unified diff that shows exactly what lines were
removed and what lines were added. We then render this diff with colors:

```
+3 -1

  5  def authenticate(user):
  6      if user.token:
| 7          return True        (red -- deleted)
| 7          if user.token is not None:    (green -- added)
| 8              return True               (green -- added)
  9      return False
```

- **Red** (with `-` or red gutter bar): lines removed
- **Green** (with `+` or green gutter bar): lines added
- **Dim/gray**: unchanged context lines
- **Statistics header**: `+3 -1` showing counts of additions and deletions

---

## Python Implementation

### Generating Unified Diffs

Python's `difflib` module generates unified diffs from two strings:

```python
import difflib

def generate_diff(old_string: str, new_string: str,
                  filename: str = "file") -> str:
    """Generate a unified diff between two strings."""
    old_lines = old_string.splitlines(keepends=True)
    new_lines = new_string.splitlines(keepends=True)
    diff = difflib.unified_diff(
        old_lines, new_lines,
        fromfile=f"a/{filename}",
        tofile=f"b/{filename}",
        lineterm="",
    )
    return "\n".join(diff)
```

### Color-Coded Display with Rich

Use the `rich` library for colored terminal output:

```python
from rich.console import Console
from rich.text import Text

console = Console()

def display_diff(diff: str, max_lines: int = 100) -> None:
    """Display a colored diff in the terminal."""
    if not diff:
        console.print("[dim]No changes detected[/dim]")
        return

    lines = diff.splitlines()

    # Count additions and deletions for the stats header
    additions = sum(1 for l in lines
                    if l.startswith("+") and not l.startswith("+++"))
    deletions = sum(1 for l in lines
                    if l.startswith("-") and not l.startswith("---"))

    # Print stats header
    stats = []
    if additions:
        stats.append(f"[green]+{additions}[/green]")
    if deletions:
        stats.append(f"[red]-{deletions}[/red]")
    if stats:
        console.print(" ".join(stats))
        console.print()

    # Print each diff line with color
    line_count = 0
    for line in lines:
        if line_count >= max_lines:
            remaining = len(lines) - line_count
            console.print(f"\n[dim]... ({remaining} more lines)[/dim]")
            break

        # Skip file headers
        if line.startswith(("---", "+++")):
            continue

        # Skip hunk headers (@@)
        if line.startswith("@@"):
            continue

        if line.startswith("-"):
            console.print(f"[red bold]|[/red bold] [red]{line[1:]}[/red]")
            line_count += 1
        elif line.startswith("+"):
            console.print(f"[green bold]|[/green bold] [green]{line[1:]}[/green]")
            line_count += 1
        elif line.startswith(" "):
            console.print(f"[dim]|[/dim] [dim]{line[1:]}[/dim]")
            line_count += 1
```

### Adding Gutter Bars

The gutter bar (colored vertical line on the left) is a visual indicator
that makes diffs scannable at a glance. Deep Agents uses this approach
in its `EnhancedDiff` widget (source: `libs/cli/deepagents_cli/widgets/diff.py`):

```python
# From Deep Agents: format_diff_textual()
if line.startswith("-"):
    gutter = f"[red bold]{gutter_bar}[/red bold]"
    line_num = f"[dim]{old_num:>{width}}[/dim]"
    content = f"[on #2d1515]{escaped_content}[/on #2d1515]"
    formatted.append(f"{gutter}{line_num} {content}")
```

The `[on #2d1515]` adds a subtle red background tint to deleted lines,
and `[on #152d15]` adds a green tint to added lines. This creates a
visual effect similar to GitHub's diff view.

### Integrating with edit_file

Modify your `edit_file` function to generate and display a diff before
making the change:

```python
def edit_file(file_path: str, old_string: str, new_string: str,
              replace_all: bool = False) -> str:
    path = Path(file_path)
    if not path.exists():
        return f"Error: File not found: {file_path}"

    content = path.read_text(encoding="utf-8")
    count = content.count(old_string)

    if count == 0:
        return f"Error: old_string not found in {file_path}."
    if count > 1 and not replace_all:
        return f"Error: old_string appears {count} times."

    # Generate and display the diff
    diff = generate_diff(old_string, new_string, filename=path.name)
    display_diff(diff)

    # Apply the edit
    new_content = content.replace(old_string, new_string)
    path.write_text(new_content, encoding="utf-8")
    return f"Successfully replaced {count} occurrence(s) in {file_path}"
```

---

## Adding an Approval Flow

For safety, you may want the user to approve edits before they are applied:

```python
def edit_file_with_approval(file_path: str, old_string: str,
                            new_string: str, replace_all: bool = False) -> str:
    path = Path(file_path)
    if not path.exists():
        return f"Error: File not found: {file_path}"

    content = path.read_text(encoding="utf-8")
    count = content.count(old_string)

    if count == 0:
        return f"Error: old_string not found in {file_path}."
    if count > 1 and not replace_all:
        return f"Error: old_string appears {count} times."

    # Show the diff
    diff = generate_diff(old_string, new_string, filename=path.name)
    console.print(f"\n[bold]Proposed edit to {file_path}:[/bold]")
    display_diff(diff)

    # Ask for approval
    console.print()
    response = input("Apply this edit? [y/N] ").strip().lower()
    if response != "y":
        return "Edit rejected by user."

    # Apply
    new_content = content.replace(old_string, new_string)
    path.write_text(new_content, encoding="utf-8")
    return f"Successfully replaced {count} occurrence(s) in {file_path}"
```

This is the "human-in-the-loop" pattern. Deep Agents supports this via
its `HumanInTheLoopMiddleware` which can gate any tool call on user
approval.

---

## JavaScript Implementation

Use the `diff` package for diff generation and `chalk` for coloring:

```bash
npm install diff chalk
```

```javascript
import { createTwoFilesPatch } from "diff";
import chalk from "chalk";

function generateDiff(oldStr, newStr, filename = "file") {
  return createTwoFilesPatch(
    `a/${filename}`, `b/${filename}`,
    oldStr, newStr, "", "", { context: 3 }
  );
}

function displayDiff(diff) {
  const lines = diff.split("\n");
  let additions = 0, deletions = 0;

  for (const line of lines) {
    if (line.startsWith("+") && !line.startsWith("+++")) additions++;
    if (line.startsWith("-") && !line.startsWith("---")) deletions++;
  }

  // Stats header
  const stats = [];
  if (additions) stats.push(chalk.green(`+${additions}`));
  if (deletions) stats.push(chalk.red(`-${deletions}`));
  if (stats.length) console.log(stats.join(" ") + "\n");

  // Colored lines
  for (const line of lines) {
    if (line.startsWith("---") || line.startsWith("+++")) continue;
    if (line.startsWith("@@")) continue;

    if (line.startsWith("-")) {
      console.log(chalk.red.bold("|") + " " + chalk.red(line.slice(1)));
    } else if (line.startsWith("+")) {
      console.log(chalk.green.bold("|") + " " + chalk.green(line.slice(1)));
    } else if (line.startsWith(" ")) {
      console.log(chalk.dim("|") + " " + chalk.dim(line.slice(1)));
    }
  }
}
```

---

## Go Implementation

Use the `go-diff` package and `lipgloss` for styling:

```bash
go get github.com/sergi/go-diff/diffmatchpatch
go get github.com/charmbracelet/lipgloss
```

```go
package main

import (
    "fmt"
    "strings"

    dmp "github.com/sergi/go-diff/diffmatchpatch"
    "github.com/charmbracelet/lipgloss"
)

var (
    addStyle = lipgloss.NewStyle().Foreground(lipgloss.Color("2"))   // green
    delStyle = lipgloss.NewStyle().Foreground(lipgloss.Color("1"))   // red
    dimStyle = lipgloss.NewStyle().Foreground(lipgloss.Color("240")) // gray
)

func displayDiff(oldStr, newStr string) {
    differ := dmp.New()
    diffs := differ.DiffMain(oldStr, newStr, true)

    additions, deletions := 0, 0
    for _, d := range diffs {
        lines := strings.Count(d.Text, "\n")
        switch d.Type {
        case dmp.DiffInsert:
            additions += lines + 1
        case dmp.DiffDelete:
            deletions += lines + 1
        }
    }

    // Stats
    stats := ""
    if additions > 0 {
        stats += addStyle.Render(fmt.Sprintf("+%d", additions))
    }
    if deletions > 0 {
        if stats != "" { stats += " " }
        stats += delStyle.Render(fmt.Sprintf("-%d", deletions))
    }
    fmt.Println(stats + "\n")

    // Render diffs
    for _, d := range diffs {
        switch d.Type {
        case dmp.DiffInsert:
            for _, line := range strings.Split(d.Text, "\n") {
                fmt.Println(addStyle.Render("| " + line))
            }
        case dmp.DiffDelete:
            for _, line := range strings.Split(d.Text, "\n") {
                fmt.Println(delStyle.Render("| " + line))
            }
        case dmp.DiffEqual:
            for _, line := range strings.Split(d.Text, "\n") {
                fmt.Println(dimStyle.Render("| " + line))
            }
        }
    }
}
```

---

## Deep Agents Approach: The EnhancedDiff Widget

Deep Agents implements diff visualization as a Textual widget called
`EnhancedDiff` in `libs/cli/deepagents_cli/widgets/diff.py`. Key features:

1. **Styled border**: Uses `border: round $primary` CSS for a clean frame.
2. **Title bar**: Shows the filename with decorative horizontal lines.
3. **Line numbers**: Right-justified line numbers for both old and new files.
4. **Background tints**: Subtle red (`#2d1515`) and green (`#152d15`) backgrounds.
5. **Gutter bars**: Bold colored vertical bars (red for deletions, green for additions).
6. **Truncation**: Configurable `max_lines` (default 100) with a "N more lines" message.
7. **Statistics footer**: Shows `+N` / `-N` counts.

The widget is composed of three sub-widgets: a title `Static`, the diff
content `Static` (with Rich markup), and a stats `Static`.

---

## Truncation for Large Diffs

When editing large sections, the diff can be hundreds of lines long. Truncate
to keep the display manageable:

```python
def display_diff(diff: str, max_lines: int = 100) -> None:
    lines = diff.splitlines()
    # ... (display logic as above)
    if line_count >= max_lines:
        remaining = len(lines) - line_count
        console.print(f"\n[dim]... ({remaining} more lines)[/dim]")
        break
```

Deep Agents defaults to showing 100 diff lines. This is enough to see
the shape of a change without overwhelming the terminal for bulk edits.

---

## What You Learned

1. **Unified diff generation**: `difflib.unified_diff()` (Python), `diff` package (JS), `go-diff` (Go).
2. **Color-coded terminal output**: Red for deletions, green for additions, dim for context.
3. **Gutter bars**: Visual indicators that make diffs scannable.
4. **Statistics headers**: Quick summary of how many lines were added/removed.
5. **Approval flow**: Show diff, ask user to confirm, then apply.
6. **Truncation**: Cap large diffs to keep the display usable.

---

## Package Reference

| Language   | Package                              | Purpose              |
|------------|--------------------------------------|----------------------|
| Python     | `difflib` (stdlib)                   | Diff generation      |
| Python     | `rich`                               | Terminal coloring     |
| JavaScript | `diff` (npm)                         | Diff generation      |
| JavaScript | `chalk` (npm)                        | Terminal coloring     |
| Go         | `github.com/sergi/go-diff`           | Diff generation      |
| Go         | `github.com/charmbracelet/lipgloss`  | Terminal styling     |

---

> Next: Level 6 -- Context Management (coming soon)
