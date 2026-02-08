# Diff Display

## How File Changes Are Shown

When the agent modifies a file, the TUI shows a colored diff so you can see exactly what changed.

---

## The Display Format

**File:** `codex-rs/tui/src/diff_render.rs`

```
src/auth.rs   +3 -1

  - let token = generate_token(user);          (red, dimmed)
  + let token = generate_token(user)?;          (green, dimmed)
  + if token.is_expired() {                     (green, dimmed)
  +     return Err(AuthError::ExpiredToken);    (green, dimmed)
  + }                                           (green, dimmed)
    fn validate(token: &Token) -> bool {        (normal — context line)
```

**Elements:**
- **File header:** filename + change counts (`+3 -1` means 3 lines added, 1 removed)
- **Removed lines** (`-`): Red text, dimmed
- **Added lines** (`+`): Green text, dimmed
- **Context lines** (` `): Normal text, shows surrounding code for orientation

---

## How It's Generated

### Step 1: Agent Produces Patch
The agent calls `apply_patch` with a unified diff.

### Step 2: Parse with diffy
The `diffy` Rust library parses the unified diff into structured data:

```rust
let patch = diffy::Patch::from_str(diff_text);
// Returns: Vec<Hunk> with added/removed/context lines
```

### Step 3: Render with FileChange
```rust
struct FileChange {
    path: PathBuf,
    additions: usize,     // +N count
    deletions: usize,     // -N count
    hunks: Vec<Hunk>,     // The actual changes
}
```

### Step 4: Build Display Lines
Each line gets styled according to its type:
```rust
match line_type {
    Added   => Style::new().fg(Color::Green).add_modifier(Modifier::DIM),
    Removed => Style::new().fg(Color::Red).add_modifier(Modifier::DIM),
    Context => Style::default(),
}
```

### Step 5: Compose with DiffSummary
Multiple file changes are aggregated:

```rust
struct DiffSummary {
    files: HashMap<PathBuf, FileChange>,
}
```

The summary renders as:
```
src/auth.rs     +3 -1
src/config.rs   +10 -0
tests/auth.rs   +15 -3
```

---

## In the Approval Overlay

When the agent proposes a file change that needs approval, the diff is shown in an overlay:

```
┌─ Apply changes to src/auth.rs? ─────────────────┐
│                                                    │
│  src/auth.rs   +3 -1                              │
│                                                    │
│  - let token = generate_token(user);              │
│  + let token = generate_token(user)?;             │
│  + if token.is_expired() {                        │
│  +     return Err(AuthError::ExpiredToken);       │
│  + }                                              │
│                                                    │
│  ─────────────────────────────────────────────── │
│  [a] Always approve  [y] Yes  [n] No  [x] Abort  │
└──────────────────────────────────────────────────┘
```

---

## In Agent Messages

After a patch is applied, the diff appears inline in the agent's message:

```
Agent: I fixed the null check issue.

  src/auth.rs   +3 -1
    - let token = generate_token(user);
    + let token = generate_token(user)?;
    + if token.is_expired() {
    +     return Err(AuthError::ExpiredToken);
    + }

All tests pass now.
```

---

## For Building Your Own

### Python Diff Display with Rich

```python
from rich.console import Console
from rich.text import Text

console = Console()

def display_diff(diff_text):
    """Display a unified diff with colors."""
    for line in diff_text.splitlines():
        if line.startswith("+++") or line.startswith("---"):
            console.print(f"[bold]{line}[/bold]")
        elif line.startswith("@@"):
            console.print(f"[cyan]{line}[/cyan]")
        elif line.startswith("+"):
            console.print(f"[green]{line}[/green]")
        elif line.startswith("-"):
            console.print(f"[red]{line}[/red]")
        else:
            console.print(f"[dim]{line}[/dim]")

def display_file_changes(changes):
    """Show a summary of file changes."""
    for file_path, (additions, deletions) in changes.items():
        console.print(f"  [bold]{file_path}[/bold]  [green]+{additions}[/green] [red]-{deletions}[/red]")
```

### Generate Diffs in Python

```python
import difflib

def generate_diff(old_content, new_content, filename):
    """Generate a unified diff between two file versions."""
    old_lines = old_content.splitlines(keepends=True)
    new_lines = new_content.splitlines(keepends=True)

    diff = difflib.unified_diff(
        old_lines, new_lines,
        fromfile=f"a/{filename}",
        tofile=f"b/{filename}",
    )
    return "".join(diff)
```

---

**Previous:** [Streaming Display →](./streaming-display.md) | **Next:** [Model Context Protocol →](../07-mcp-integration/model-context-protocol.md)
