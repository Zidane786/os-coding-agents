# WriteFile Tool with Preview

> **What is this?** How the WriteFile tool works --- reading the original file, computing a diff, showing a preview for approval, and then writing the new content.

---

## WriteFile vs StrReplaceFile

| Aspect | StrReplaceFile | WriteFile |
|--------|---------------|-----------|
| **Use case** | Modify specific parts of a file | Create new files or rewrite entire files |
| **Input** | Old/new string pairs | Complete file content |
| **When to use** | Editing existing code | Creating new files, small files, or complete rewrites |

## The WriteFile Flow

**Source:** `src/kimi_cli/tools/file/write.py`

```
LLM calls WriteFile(path="new_module.py", content="import os\n...")
    │
    ▼
1. Validate path (same safety checks as StrReplaceFile)
    │
    ▼
2. Read existing content (if file exists)
    │  original = await p.read_text()  # or "" if new file
    │
    ▼
3. Compute diff between original and new content
    │  diff_blocks = build_diff_blocks(path, original, new_content)
    │
    ▼
4. Request approval (showing the diff)
    │  For new files: shows all lines as additions (green)
    │  For existing files: shows what changed
    │
    ▼
5. Write the new content
    │  await p.write_text(content)
    │
    ▼
6. Return success with diff display
```

## New File vs Existing File

### New File (doesn't exist yet)
- Original content is empty (`""`)
- Diff shows all lines as additions (entirely green)
- The user sees exactly what will be created

### Existing File (overwrite)
- Original content is read from disk
- Diff shows actual changes between old and new
- The user can see what's being replaced

## The Approval Dialog

When the diff is computed, it's sent as a `DiffDisplayBlock` to the approval request:

```python
if not await self._approval.request(
    self.name,
    action,                  # "write_file" or "write_file_outside"
    f"Write to `{path}`",
    display=diff_blocks,     # The computed diff
):
    return ToolRejectedError()
```

The UI renders this as a colored diff. The user can:
- **Approve** (Enter) --- File is written
- **Reject** (Escape) --- File is not written, LLM is told it was rejected
- **Approve for session** (A) --- All future writes of this type auto-approve

## When Does the LLM Use WriteFile vs StrReplaceFile?

The system prompt instructs the LLM on when to use each:
- **StrReplaceFile** for modifying existing files (targeted changes)
- **WriteFile** for creating new files or when the entire content needs to change

The LLM makes this decision based on the tool descriptions and the task at hand.

## Why This Matters for Building Your Own

The key insight is: **always preview before writing**. Even though WriteFile writes entire files, showing a diff makes the operation transparent and reversible (the user can reject). This pattern applies to any destructive tool.

---

**Next:** [../06_permission_system/01_how_approvals_work.md](../06_permission_system/01_how_approvals_work.md) --- The safety system that protects against dangerous actions
