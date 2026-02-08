# Apply Patch & Diff

## What Is the Patch System?

The patch system is how Codex edits your code. Instead of rewriting entire files, the LLM generates a "unified diff" (the same format you see in `git diff`), and the `apply_patch` tool parses and applies it.

---

## The Unified Diff Format

A unified diff looks like this:

```diff
--- a/src/auth.rs
+++ b/src/auth.rs
@@ -40,7 +40,9 @@
 fn login(user: &str) -> Result<Token> {
-    let token = generate_token(user);
+    let token = generate_token(user)?;
+    if token.is_expired() {
+        return Err(AuthError::ExpiredToken);
+    }
     Ok(token)
 }
```

**Format breakdown:**
- `--- a/src/auth.rs` — The original file path
- `+++ b/src/auth.rs` — The modified file path
- `@@ -40,7 +40,9 @@` — "Hunk header": starting at line 40, old has 7 lines, new has 9 lines
- Lines starting with ` ` (space) — Context lines (unchanged, must match existing file)
- Lines starting with `-` — Lines removed from the original
- Lines starting with `+` — Lines added in the modification

---

## The Apply Patch Engine

**Location:** `codex-rs/apply-patch/`

### Key Files

| File | Purpose |
|------|---------|
| `src/parser.rs` | Parses the unified diff text into structured data |
| `src/lib.rs` | Core logic for applying parsed patches to files |
| `src/invocation.rs` | Tool invocation handling (called by the agent loop) |
| `src/main.rs` | Standalone CLI (`codex apply`) |

### How It Works

#### Step 1: Parse the Diff

**File:** `src/parser.rs`

The parser reads the diff text and extracts:
- Which file to modify (from `---`/`+++` lines)
- Where to make changes (from `@@` hunk headers)
- What to remove (lines starting with `-`)
- What to add (lines starting with `+`)
- Context lines for validation (lines starting with ` `)

```
Input: "--- a/auth.rs\n+++ b/auth.rs\n@@ -40,7 +40,9 @@\n fn login..."
        │
        ▼
Parsed Patch {
    file: "auth.rs",
    hunks: [
        Hunk {
            old_start: 40,
            old_lines: 7,
            new_start: 40,
            new_lines: 9,
            changes: [
                Context(" fn login(user: &str) -> Result<Token> {"),
                Remove("    let token = generate_token(user);"),
                Add("    let token = generate_token(user)?;"),
                Add("    if token.is_expired() {"),
                Add("        return Err(AuthError::ExpiredToken);"),
                Add("    }"),
                Context("     Ok(token)"),
                Context(" }"),
            ]
        }
    ]
}
```

#### Step 2: Validate Context

**File:** `src/lib.rs`

Before applying, the engine validates that context lines match the actual file:

```
File on disk (lines 40-46):
  40: fn login(user: &str) -> Result<Token> {
  41:     let token = generate_token(user);
  42:     Ok(token)
  43: }

Patch context says line 40 should be: "fn login(user: &str) -> Result<Token> {"
Actual line 40 is:                     "fn login(user: &str) -> Result<Token> {"
→ MATCH ✓

Patch context says line 41 should be: "    let token = generate_token(user);"
Actual line 41 is:                     "    let token = generate_token(user);"
→ MATCH ✓

Context validated. Safe to apply.
```

**If context doesn't match:**
- The file was modified after the agent read it
- The agent's context was stale
- The patch is rejected with an error
- The LLM can re-read the file and try again

#### Step 3: Apply Changes

The engine reads the file, applies the changes, and writes the result:

```
Original file:
  40: fn login(user: &str) -> Result<Token> {
  41:     let token = generate_token(user);
  42:     Ok(token)
  43: }

After patch:
  40: fn login(user: &str) -> Result<Token> {
  41:     let token = generate_token(user)?;
  42:     if token.is_expired() {
  43:         return Err(AuthError::ExpiredToken);
  44:     }
  45:     Ok(token)
  46: }
```

### Supported Operations

| Operation | How It's Represented |
|-----------|---------------------|
| **Modify file** | Both `---` and `+++` point to same file |
| **Create new file** | `---` is `/dev/null`, `+++` is the new path |
| **Delete file** | `---` is the path, `+++` is `/dev/null` |
| **Rename/move file** | `---` is old path, `+++` is new path |
| **Multiple hunks** | Multiple `@@` sections in one patch |
| **Multiple files** | Multiple `---`/`+++` blocks |

---

## Two Patch Formats

Codex supports two formats for the apply_patch tool, depending on model capabilities:

### Freeform Format
The diff is passed as a plain text string. The LLM writes the raw unified diff.
```json
{
  "tool": "apply_patch",
  "arguments": "--- a/auth.rs\n+++ b/auth.rs\n@@ -40,7 +40,9 @@\n..."
}
```

### Function Format
The diff is passed as structured JSON parameters.
```json
{
  "tool": "apply_patch",
  "arguments": {
    "file_path": "auth.rs",
    "patch": "--- a/auth.rs\n+++ b/auth.rs\n@@ -40,7 +40,9 @@\n..."
  }
}
```

The format is chosen based on the model's capabilities (`ApplyPatchFreeform` feature flag).

---

## How Diffs Are Displayed in the UI

**File:** `codex-rs/tui/src/diff_render.rs`

When the agent proposes a patch, the TUI shows it with color coding:

```
src/auth.rs   +3 -1

  - let token = generate_token(user);          (red, dimmed)
  + let token = generate_token(user)?;          (green, dimmed)
  + if token.is_expired() {                     (green, dimmed)
  +     return Err(AuthError::ExpiredToken);    (green, dimmed)
  + }                                           (green, dimmed)
```

The `diffy` library parses the diff, and the TUI renders each line with appropriate colors:
- **Red** for removed lines
- **Green** for added lines
- **Normal** for context lines
- **Header** showing file path and change counts (+N -M)

---

## The Approval Flow for Patches

```
Agent generates patch
        │
        ▼
ApplyPatchApprovalRequestEvent emitted
        │
        ▼
TUI shows approval overlay:
  ┌──────────────────────────────────────┐
  │  Agent wants to modify src/auth.rs   │
  │                                      │
  │  - let token = generate_token(user); │
  │  + let token = generate_token(user)?;│
  │  + if token.is_expired() {           │
  │  +     return Err(AuthError::...);   │
  │  + }                                 │
  │                                      │
  │  [Approve]  [Deny]  [Edit]           │
  └──────────────────────────────────────┘
        │
        ├── Approve → Apply patch to disk
        ├── Deny → Tell LLM "permission denied"
        └── Edit → Open in $EDITOR for manual adjustment
```

---

## The CLI Apply Command

You can also apply patches manually from the command line:

```bash
# Apply the last patch from agent output
codex apply

# Apply a specific patch file
codex apply < my_patch.diff
```

This uses the same engine but bypasses the approval UI.

---

## For Building Your Own

### Option 1: Use Unified Diff (Like Codex)

```python
import subprocess

def apply_patch(diff_text, cwd=None):
    """Apply a unified diff using git apply."""
    result = subprocess.run(
        ["git", "apply", "--verbose", "-"],
        input=diff_text,
        capture_output=True,
        text=True,
        cwd=cwd,
    )
    if result.returncode != 0:
        return f"Patch failed: {result.stderr}"
    return "Patch applied successfully"
```

**Pros:** Battle-tested, handles edge cases
**Cons:** Requires git, LLMs sometimes generate invalid diffs

### Option 2: Search-and-Replace (Simpler)

```python
def edit_file(path, old_text, new_text):
    """Replace exact text in a file."""
    with open(path) as f:
        content = f.read()

    if old_text not in content:
        return f"Error: text not found in {path}"

    # Ensure unique match
    if content.count(old_text) > 1:
        return f"Error: multiple matches found. Provide more context."

    updated = content.replace(old_text, new_text, 1)
    with open(path, 'w') as f:
        f.write(updated)

    return f"Updated {path}"
```

**Pros:** Simpler for the LLM to generate, fewer format errors
**Cons:** Less expressive (can't do multi-hunk changes in one call)

### Recommendation for Your CLI

Start with **search-and-replace**. It's simpler, LLMs generate it more reliably, and it covers 90% of use cases. Graduate to diffs if you need multi-file atomic changes.

---

**Previous:** [File Read & Write →](./file-read-write.md) | **Next:** [Approval System →](../05-safety-layer/approval-system.md)
