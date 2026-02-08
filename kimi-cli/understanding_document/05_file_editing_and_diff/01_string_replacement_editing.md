# String Replacement Editing

> **What is this?** How the `StrReplaceFile` tool edits files using a "find old string, replace with new string" approach, why this works better than line-number-based editing, and the complete execution flow.

---

## Why String Replacement?

When an LLM needs to edit a file, there are several possible approaches:

| Approach | Pros | Cons |
|----------|------|------|
| **Rewrite entire file** | Simple, guaranteed correct | Wasteful for small changes, expensive (many tokens) |
| **Line number edits** | Precise | Line numbers shift after edits, LLM gets them wrong |
| **Patch/diff format** | Compact, standard | LLMs struggle with diff syntax, off-by-one errors |
| **String replacement** | Intuitive, robust | Requires unique match strings |

String replacement wins because:
1. The LLM specifies the exact text to find (no line number errors)
2. The match string is unique context that anchors the edit
3. It works regardless of how many edits have happened before
4. It's how humans think about edits: "change X to Y"

## The StrReplaceFile Tool

**Source:** `src/kimi_cli/tools/file/replace.py`

### Parameters

```python
class Edit(BaseModel):
    old: str = Field(description="The old string to replace. Can be multi-line.")
    new: str = Field(description="The new string to replace with. Can be multi-line.")
    replace_all: bool = Field(description="Whether to replace all occurrences.", default=False)

class Params(BaseModel):
    path: str = Field(description="The path to the file to edit.")
    edit: Edit | list[Edit] = Field(description="The edit(s) to apply.")
```

The `edit` field accepts either a single edit or a list of edits, enabling multiple changes in one call.

## Complete Execution Flow

```
LLM calls StrReplaceFile(path="auth.py", edit={old: "if user:", new: "if user is not None:"})
    │
    ▼
1. Validate path
    ├── Is the path empty? → error
    ├── Resolve and canonicalize the path
    ├── Is it outside the working directory without being absolute? → error
    ├── Does the file exist? → error if not
    └── Is it a regular file? → error if not
    │
    ▼
2. Read original content
    │  content = await p.read_text()
    │
    ▼
3. Apply all edits sequentially
    │  for edit in edits:
    │      if edit.replace_all:
    │          content = content.replace(edit.old, edit.new)
    │      else:
    │          content = content.replace(edit.old, edit.new, 1)  # only first occurrence
    │
    ▼
4. Check if any changes were made
    │  if content == original_content:
    │      return error("No replacements were made")
    │
    ▼
5. Compute diff for display
    │  diff_blocks = build_diff_blocks(path, original_content, content)
    │
    ▼
6. Request approval (showing the diff)
    │  if not await self._approval.request(..., display=diff_blocks):
    │      return ToolRejectedError()
    │
    ▼
7. Write the modified content
    │  await p.write_text(content)
    │
    ▼
8. Return success
    │  return ToolReturnValue(message="File edited. Applied N edit(s).")
```

## Example: Multi-Edit

The LLM can apply multiple edits in a single call:

```json
{
  "path": "src/config.py",
  "edit": [
    {"old": "DEBUG = True", "new": "DEBUG = False"},
    {"old": "PORT = 8080", "new": "PORT = 3000"},
    {"old": "import os", "new": "import os\nimport sys"}
  ]
}
```

Edits are applied sequentially, so later edits see the results of earlier ones.

## Error Cases

| Error | When | Message |
|-------|------|---------|
| Empty path | `path` is `""` | "File path cannot be empty." |
| Not absolute outside workdir | Relative path pointing outside | "Must provide an absolute path..." |
| File not found | Path doesn't exist | "does not exist." |
| Not a file | Path is a directory | "is not a file." |
| No match | Old string not found in file | "No replacements were made." |
| Rejected | User denies approval | `ToolRejectedError` |

## Path Safety

```python
async def _validate_path(self, path: KaosPath) -> ToolError | None:
    resolved = path.canonical()
    if not is_within_directory(resolved, self._work_dir) and not path.is_absolute():
        return ToolError(message="Must provide an absolute path...")
```

Files inside the working directory can use relative paths. Files outside require absolute paths. This prevents the LLM from accidentally editing system files.

## Why This Matters for Building Your Own

The string replacement approach is the recommended way to implement file editing:

1. **It's LLM-friendly** --- LLMs generate old/new string pairs naturally
2. **It's robust** --- No line number drift, no off-by-one errors
3. **It's safe** --- Always show a diff preview before applying
4. **It handles multi-edit** --- Multiple replacements in one call reduce round trips

The main edge case to handle: the old string appears multiple times. By default, only the first occurrence is replaced (use `replace_all` for all occurrences).

---

**Next:** [02_the_diff_algorithm.md](./02_the_diff_algorithm.md) --- How diffs are computed and displayed
