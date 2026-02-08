# The Diff Algorithm

> **What is this?** How diffs are computed between old and new file versions using Python's `difflib`, how they're formatted for display, and how `build_diff_blocks` creates the rich visual output.

---

## What Is a Diff?

A diff shows the differences between two versions of a file. The format most people recognize is "unified diff" --- the same format `git diff` uses:

```diff
@@ -10,4 +10,4 @@
 def authenticate(user):
-    if user:
+    if user is not None:
         return True
```

Lines starting with `-` were removed, lines starting with `+` were added, and lines with a space are unchanged context.

## Python's difflib

Kimi CLI uses Python's built-in `difflib` library (see [Glossary](../GLOSSARY.md)) for computing diffs. The key component is `SequenceMatcher`.

### How SequenceMatcher Works

`SequenceMatcher` takes two sequences (like two lists of lines) and finds the longest common subsequences between them. It identifies which parts are the same and which are different.

```python
import difflib

old_lines = ["def foo():", "    return 1", ""]
new_lines = ["def foo():", "    return 2", ""]

matcher = difflib.SequenceMatcher(None, old_lines, new_lines)
for tag, i1, i2, j1, j2 in matcher.get_opcodes():
    print(f"{tag}: old[{i1}:{i2}] -> new[{j1}:{j2}]")

# Output:
# equal: old[0:1] -> new[0:1]     ("def foo():" is the same)
# replace: old[1:2] -> new[1:2]   ("return 1" → "return 2")
# equal: old[2:3] -> new[2:3]     ("" is the same)
```

The opcodes are:
| Opcode | Meaning |
|--------|---------|
| `equal` | Lines are identical |
| `replace` | Lines changed (old lines replaced by new lines) |
| `insert` | New lines were added |
| `delete` | Old lines were removed |

### Grouped Opcodes

`SequenceMatcher.get_grouped_opcodes(n)` groups changes with `n` lines of surrounding context. This is how you get the `@@ -10,4 +10,4 @@` chunks:

```python
groups = matcher.get_grouped_opcodes(n=3)  # 3 lines of context
```

Each group is a chunk of changes with context --- exactly what you see in a `git diff`.

## The `build_diff_blocks` Function

Located in `src/kimi_cli/utils/diff.py`, this function creates structured diff blocks for rich display:

```python
def build_diff_blocks(filepath: str, old_content: str, new_content: str) -> list[DiffDisplayBlock]:
    old_lines = old_content.splitlines(keepends=True)
    new_lines = new_content.splitlines(keepends=True)

    matcher = difflib.SequenceMatcher(None, old_lines, new_lines)
    groups = matcher.get_grouped_opcodes(n=3)

    blocks = []
    for group in groups:
        # Each group becomes a DiffDisplayBlock with
        # old lines, new lines, and change annotations
        blocks.append(DiffDisplayBlock(
            filepath=filepath,
            # ... diff data for rendering
        ))
    return blocks
```

## DiffDisplayBlock

The `DiffDisplayBlock` (defined in `src/kimi_cli/tools/display.py`) is a structured representation of a diff chunk that the UI can render:

```python
class DiffDisplayBlock(BaseModel):
    filepath: str          # Which file was changed
    # Contains structured diff data that the UI renders
    # as a colored, line-numbered diff view
```

This block is:
1. Passed as a `display` parameter to the approval request
2. Sent via the Wire to the UI
3. Rendered by Rich (terminal) or React (web) as a colored diff

## How the Diff Is Displayed

### Terminal (Rich)

The terminal UI renders diffs with:
- Red background for removed lines (with `-` prefix)
- Green background for added lines (with `+` prefix)
- Gray for context lines
- File path header
- Line numbers on both sides

### Web UI

The React frontend has a dedicated `DiffViewer` component that renders diffs with syntax highlighting (using Shiki) and side-by-side or inline views.

## The Complete Diff Pipeline

```
StrReplaceFile modifies content
        │
        ▼
build_diff_blocks(path, old, new)
        │
        ├── Split into lines
        ├── SequenceMatcher finds changes
        ├── Group opcodes with context
        └── Create DiffDisplayBlock per group
        │
        ▼
Approval request with display=diff_blocks
        │
        ▼
Wire sends to UI
        │
        ▼
UI renders colored diff
        │
        ▼
User reviews and approves/rejects
```

## Why This Matters for Building Your Own

For a minimal file editing implementation:

1. **Use `difflib.unified_diff()`** --- It generates a standard diff string with minimal code
2. **Show the diff before writing** --- Always let the user review changes
3. **Consider a diff library for the UI** --- Rich has built-in diff support if you use it

```python
# Minimal diff generation:
import difflib
diff = difflib.unified_diff(
    old_lines, new_lines,
    fromfile=f"a/{path}", tofile=f"b/{path}",
    lineterm=""
)
print("\n".join(diff))
```

---

**Next:** [03_write_file_with_preview.md](./03_write_file_with_preview.md) --- How the WriteFile tool shows previews
