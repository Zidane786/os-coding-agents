# File Editing Mechanism: `edit_file` and String Replacement

This is the most important tool in Deep Agents. The `edit_file` tool uses **exact string
replacement** -- not unified diffs, not line-number-based patching, not regex substitution.
The agent reads a file, identifies the exact text it wants to change, and provides both the
old text and the new text. The core operation is Python's `str.replace()`.

**Source**: `libs/deepagents/deepagents/middleware/filesystem.py` (lines 667-738),
`libs/deepagents/deepagents/backends/utils.py` (lines 180-206)

---

## Why String Replacement Over Diffs?

The choice of exact string replacement over unified diffs or line-number-based editing is
deliberate and grounded in practical experience:

1. **Simpler for LLMs to produce correctly.** Generating a valid unified diff requires exact
   line numbers, correct `@@` hunk headers, and precise `+`/`-` prefix formatting. LLMs
   frequently get line numbers wrong, especially after multiple edits to the same file. String
   replacement requires zero positional bookkeeping -- the LLM just copies the text it wants
   to change.

2. **More reliable in practice.** Diff-based editing fails silently when line numbers drift
   (e.g., after earlier edits shift content). String matching either finds the exact text or
   fails explicitly with a clear error.

3. **Natural for how LLMs process code.** LLMs work with text patterns, not line offsets.
   When an LLM reads a file and decides to change a function, it naturally thinks in terms of
   "replace this exact block with that exact block" rather than "at line 47, remove 3 lines
   and insert 5 lines."

4. **Proven at scale.** Claude Code (Anthropic's official CLI agent) and Cursor both use this
   exact string replacement approach. It has been validated across millions of real-world
   editing sessions.

5. **Self-correcting error handling.** When a string is not found, the error message includes
   the searched string, letting the LLM re-read the file and try again. When multiple matches
   exist, the error tells the LLM exactly how many and suggests providing more context. These
   errors naturally guide the LLM toward success on retry.

---

## The Complete Editing Flow

The typical editing workflow follows a strict read-then-edit pattern:

```
Step 1: Agent calls read_file(path) to see the file content
        |
        v
Step 2: Agent identifies the exact text to change from the read output
        (strips line number prefixes, preserves exact whitespace)
        |
        v
Step 3: Agent calls edit_file(path, old_string, new_string)
        |
        v
Step 4: Backend locates old_string in file content
        |
        v
Step 5: perform_string_replacement() validates and replaces
        |
        v
Step 6: Updated content written back; state updated via Command
```

**Critical**: The tool description enforces "You must read the file before editing. This tool
will error if you attempt an edit without reading the file first." This ensures the agent
always works with the actual file content, not a stale or hallucinated version.

---

## Tool Parameters

**Source**: `middleware/filesystem.py:671-677`

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `file_path` | `str` | (required) | Absolute path to the file to edit. |
| `old_string` | `str` | (required) | The exact text to find and replace. Must be unique unless `replace_all=True`. |
| `new_string` | `str` | (required) | The replacement text. Must differ from `old_string`. |
| `replace_all` | `bool` | `False` | If `True`, replace all occurrences. If `False`, `old_string` must appear exactly once. |
| `runtime` | `ToolRuntime` | (injected) | Framework-injected runtime context. |

---

## Core Logic: `perform_string_replacement()`

**Source**: `backends/utils.py:180-206`

This is the heart of the editing system. The function is deliberately simple:

```python
def perform_string_replacement(
    content: str,
    old_string: str,
    new_string: str,
    replace_all: bool,
) -> tuple[str, int] | str:
    occurrences = content.count(old_string)

    if occurrences == 0:
        return f"Error: String not found in file: '{old_string}'"

    if occurrences > 1 and not replace_all:
        return (
            f"Error: String '{old_string}' appears {occurrences} times in file. "
            f"Use replace_all=True to replace all instances, or provide a more "
            f"specific string with surrounding context."
        )

    new_content = content.replace(old_string, new_string)
    return new_content, occurrences
```

### Case-by-Case Breakdown

**Case 1: Zero matches (`occurrences == 0`)**

```
Agent calls: edit_file("/app.py", "def old_func():", "def new_func():")
Content does not contain "def old_func():"
Result: "Error: String not found in file: 'def old_func():'"
```

The agent typically responds by re-reading the file to see what the actual content looks like,
then retrying with the correct string. Common causes:
- Whitespace mismatch (tabs vs spaces, trailing whitespace)
- The agent hallucinated content that does not exist
- A previous edit already changed the content

**Case 2: Multiple matches, `replace_all=False` (`occurrences > 1`)**

```
Agent calls: edit_file("/app.py", "return None", "return result")
Content contains "return None" 3 times
Result: "Error: String 'return None' appears 3 times in file. Use replace_all=True
        to replace all instances, or provide a more specific string with
        surrounding context."
```

The agent responds in one of two ways:
- **Provide more context**: Include surrounding lines to make the match unique, e.g.,
  `"def process():\n    return None"` instead of just `"return None"`
- **Use `replace_all=True`**: If all occurrences should be changed

**Case 3: Exactly one match (`occurrences == 1`), or `replace_all=True`**

```
Agent calls: edit_file("/app.py", "def old_func():", "def new_func():")
Content contains "def old_func():" exactly once
Result: ("def new_func():...<rest of file>", 1)  # tuple of (new_content, count)
```

The replacement is performed using Python's `str.replace()`. When `replace_all=True`, all
occurrences are replaced and the count reflects the total number of replacements.

### Why `str.replace()` and Not `re.sub()`?

The search pattern is always a **literal string**, never a regex. This is intentional:
- No risk of special characters in code (`(`, `)`, `[`, `]`, `.`, `*`, etc.) being
  interpreted as regex operators
- No need for escaping -- the agent pastes exactly what it read from the file
- Simpler mental model for the LLM

---

## State Update via `Command`

**Source**: `middleware/filesystem.py:688-700`

After a successful replacement, the tool returns a LangGraph `Command` object (for state
backends) or a plain string (for filesystem backends):

```python
if res.files_update is not None:
    return Command(
        update={
            "files": res.files_update,
            "messages": [
                ToolMessage(
                    content=f"Successfully replaced {res.occurrences} instance(s) "
                            f"of the string in '{res.path}'",
                    tool_call_id=runtime.tool_call_id,
                )
            ],
        }
    )
return f"Successfully replaced {res.occurrences} instance(s) of the string in '{res.path}'"
```

The `Command` updates two state keys:

1. **`files`**: Updated via the `_file_data_reducer`, which merges the new `FileData` dict
   (containing the modified content, preserved `created_at`, and updated `modified_at`)
2. **`messages`**: Appends a `ToolMessage` with a confirmation string that the LLM sees as
   the tool result

### EditResult

The backend returns an `EditResult` typed dict:

| Field | Type | Description |
|-------|------|-------------|
| `error` | `str \| None` | Error message if the edit failed |
| `path` | `str` | The normalized file path |
| `files_update` | `dict \| None` | State update dict for state backends |
| `occurrences` | `int` | Number of replacements made |

---

## Error Recovery Patterns

The error messages are carefully designed to guide the LLM toward successful retries:

### Pattern 1: String Not Found

```
LLM reads file, sees:    "def process_data(input):"
LLM calls edit_file with: "def process_data(inp):"   <-- typo
Error: "String not found in file: 'def process_data(inp):'"
LLM re-reads file, sees actual content, retries with correct string
```

### Pattern 2: Ambiguous Match

```
LLM calls edit_file with: "    return None"
Error: "String '    return None' appears 4 times in file..."
LLM includes more context: "def validate(x):\n    if not x:\n        return None"
Success: exactly 1 match
```

### Pattern 3: Stale Content After Multiple Edits

```
LLM edited lines 10-15 in a previous call
LLM now tries to edit lines 20-25 using content from the original read
The content at lines 20-25 has NOT changed, so the edit succeeds
(Unlike line-number-based editing, content shifting does not cause problems)
```

This last pattern is a key advantage: because matching is content-based rather than
position-based, earlier edits to the same file do not invalidate later edits to
different sections.

---

## The `replace_all` Parameter

When `replace_all=True`:

- `content.replace(old_string, new_string)` replaces **every** occurrence
- The `occurrences` count in the result reflects the total replacements
- The success message says `"Successfully replaced N instance(s)..."`

This is useful for:
- Renaming a variable throughout a file
- Changing an import path used in multiple places
- Updating a repeated string constant

When `replace_all=False` (the default):
- The string must appear **exactly once** in the file
- Multiple matches produce an error, not a partial replacement
- This is the safe default that prevents unintended changes

---

## Tool Description Guidance to the Agent

The `EDIT_FILE_TOOL_DESCRIPTION` provides these instructions:

```
- You must read the file before editing. This tool will error if you attempt an
  edit without reading the file first.
- When editing, preserve the exact indentation (tabs/spaces) from the read output.
  Never include line number prefixes in old_string or new_string.
- ALWAYS prefer editing existing files over creating new ones.
- Only use emojis if the user explicitly requests it.
```

The instruction about line number prefixes is critical: since `read_file` returns content
in `cat -n` format (`     1\timport os`), the agent must strip the line number prefix
when constructing `old_string`. The agent should provide `import os`, not `     1\timport os`.

---

## Relationship to `write_file`

The `edit_file` and `write_file` tools serve complementary purposes:

| Aspect | `edit_file` | `write_file` |
|--------|-------------|--------------|
| Purpose | Modify existing files | Create new files |
| Requires prior read | Yes | No |
| Granularity | Specific text regions | Entire file content |
| Risk of data loss | Low (targeted change) | High (overwrites everything) |
| When to use | Changing code, fixing bugs, refactoring | New files, generated content |

The agent is guided to prefer `edit_file` over `write_file` for modifications because
targeted string replacement preserves all unchanged content exactly as-is, while
`write_file` requires the agent to reproduce the entire file content (risking omissions
or hallucinations).

---

## Cross-References

- [File Operations](./file-operations.md) -- `ls`, `read_file`, and `write_file` tools
- [Codebase Indexing and Search](./codebase-indexing-and-search.md) -- finding code before
  editing it
- [Shell Execution](./shell-execution.md) -- running tests after edits
