# File Read & Write

## How the Agent Reads Files

### The `read_file` Tool

**File:** `codex-rs/core/src/tools/handlers/read_file.rs`

This tool lets the agent read file contents. It's more sophisticated than just `cat file.txt`.

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `file_path` | string | required | **Must be an absolute path** (security constraint — prevents path traversal) |
| `offset` | int | 1 | Starting line number (1-indexed) |
| `limit` | int | 2000 | Maximum number of lines to return |
| `max_line_length` | int | 500 | Truncate lines longer than this |
| `mode` | string | `"slice"` | Read mode (see below) |

### Read Modes

**Slice mode** (default):
Simple line-range reading. "Give me lines 50-100 of this file."
```
read_file(path="/src/auth.rs", offset=50, limit=50)
→ Returns lines 50 through 100
```

**Indentation mode** (experimental):
Intelligent block extraction based on code structure. "Give me the function at line 42 and its context."
```
read_file(path="/src/auth.rs", mode="indentation", anchor_line=42)
→ Returns the function/block containing line 42, plus context
```

Indentation mode parameters:
- `anchor_line` — The line to center the extraction around
- `max_levels` — How many indentation levels deep to include
- `include_siblings` — Include same-level blocks (e.g., other functions)
- `include_header` — Include file/class headers
- `max_lines` — Hard cap on returned lines

### Why Absolute Paths?

Requiring absolute paths prevents:
- **Path traversal attacks:** The agent can't read `../../etc/passwd`
- **Ambiguity:** No confusion about which `config.json` when multiple exist
- **Security enforcement:** Easier to check if a path is within allowed directories

---

## How the Agent Writes Files

The agent **never writes files directly**. Instead, it proposes changes as diffs and the `apply_patch` tool applies them. This is a deliberate design choice:

1. **User can review changes** before they're applied
2. **Diffs are smaller** than full file contents (saves tokens)
3. **Context validation** — the diff format includes context lines that must match the existing file, catching stale reads

### The Flow

```
Agent decides to modify auth.rs
        │
        ▼
Agent calls apply_patch with a unified diff:
  "--- a/src/auth.rs
   +++ b/src/auth.rs
   @@ -40,5 +40,7 @@
    fn login(user: &str) -> Result<Token> {
   -    let token = generate_token(user);
   +    let token = generate_token(user)?;
   +    if token.is_expired() {
   +        return Err(AuthError::ExpiredToken);
   +    }
        Ok(token)
    }"
        │
        ▼
Approval gate → User sees the diff
        │
        ▼
apply_patch engine parses and applies
        │
        ▼
File modified on disk
```

---

## Key Design Principle: Diff-Based Editing

Most agentic coding tools use one of two approaches:

### Approach 1: Full File Rewrite
- Agent generates the entire file
- Old file is replaced completely
- **Pros:** Simple
- **Cons:** Wastes tokens (sending 500 lines when only 3 changed), risky (could accidentally delete code)

### Approach 2: Diff-Based Editing (Codex's approach)
- Agent generates only the changes (as a unified diff)
- Patch is applied to the existing file
- **Pros:** Token-efficient, reviewable, context-validated
- **Cons:** More complex to implement, LLM must generate valid diffs

Codex chose approach 2 because:
- **Token efficiency:** A 3-line change in a 500-line file only needs ~10 lines of diff, not 500 lines of rewrite
- **Safety:** Context lines in the diff verify the agent is editing the right part of the file
- **Reviewability:** Diffs are the standard way developers review changes

---

## For Building Your Own

### Decision: Diff vs Full Rewrite

**Start with full rewrite** — it's simpler and works well enough:

```python
def write_file(path, content):
    """Simple full-file write."""
    with open(path, 'w') as f:
        f.write(content)
```

**Graduate to diff-based** when you need efficiency:

```python
import difflib

def apply_edit(path, old_text, new_text):
    """Apply a targeted edit to a file."""
    with open(path) as f:
        content = f.read()

    if old_text not in content:
        return "Error: old text not found in file"

    updated = content.replace(old_text, new_text, 1)
    with open(path, 'w') as f:
        f.write(updated)

    # Generate diff for display
    diff = difflib.unified_diff(
        content.splitlines(keepends=True),
        updated.splitlines(keepends=True),
        fromfile=f"a/{path}",
        tofile=f"b/{path}",
    )
    return "".join(diff)
```

### Alternative: Search-and-Replace Tool

Many coding agents use a simpler approach: "search and replace" rather than diffs:

```python
TOOL_SPEC = {
    "name": "edit_file",
    "description": "Replace text in a file",
    "parameters": {
        "type": "object",
        "properties": {
            "path": {"type": "string"},
            "old_text": {"type": "string", "description": "Exact text to find"},
            "new_text": {"type": "string", "description": "Text to replace it with"},
        },
        "required": ["path", "old_text", "new_text"]
    }
}
```

This is what Claude Code (Anthropic's CLI) uses — it's simpler than diffs and LLMs generate it more reliably.

---

**Previous:** [Shell Execution →](./shell-execution.md) | **Next:** [Apply Patch & Diff →](./apply-patch-and-diff.md)
