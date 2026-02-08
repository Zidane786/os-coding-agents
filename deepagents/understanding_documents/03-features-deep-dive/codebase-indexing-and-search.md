# Codebase Indexing and Search: `glob` and `grep`

Deep Agents do **not** use vector embeddings, semantic indexes, or any pre-computed search
structures. There is no "indexing" step. Instead, the agent searches codebases on-demand using
two filesystem-based tools: `glob` for finding files by name patterns and `grep` for searching
file contents by literal text patterns.

This approach is simple, deterministic, and requires zero setup. The agent "indexes" a codebase
the same way a developer does: by listing directories, finding relevant files, and searching
for specific text.

**Source**: `libs/deepagents/deepagents/middleware/filesystem.py` (lines 740-820),
`libs/deepagents/deepagents/backends/utils.py` (lines 286-400+)

---

## No Vector/Embedding Indexing

It is worth emphasizing what is **not** present:

- No embedding model or vector database
- No pre-computed file fingerprints or AST indexes
- No background indexing process or index refresh
- No semantic similarity search
- No code graph or dependency analysis

Every search is a direct filesystem operation executed at call time. This means:

1. **Zero cold-start time** -- the agent can start searching immediately
2. **Always up-to-date** -- searches always reflect the current filesystem state
3. **No resource overhead** -- no memory for indexes, no background processes
4. **Simple to reason about** -- results are deterministic and explainable

The trade-off is that very large codebases (100k+ files) may produce slower results compared
to indexed approaches. In practice, the agent mitigates this by narrowing searches with
specific patterns and directory scopes.

---

## `glob` -- Find Files by Pattern

**Source**: `middleware/filesystem.py:740-773`

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `pattern` | `str` | (required) | Glob pattern to match (e.g., `**/*.py`, `*.txt`, `/subdir/**/*.md`). |
| `path` | `str` | `"/"` | Base directory to search from. |
| `runtime` | `ToolRuntime` | (injected) | Framework-injected runtime context. |

### Implementation by Backend

The glob implementation differs between backends:

**`FilesystemBackend`** (local disk):

Uses Python's `pathlib.Path.rglob()` for recursive pattern matching against the actual
filesystem. The `rglob()` method walks the directory tree and matches each path against
the pattern.

```
pathlib.Path(root_dir / base_path).rglob(pattern)
```

**`StateBackend`** (in-memory):

Uses `wcmatch.glob.globmatch()` from the `wcmatch` library to match patterns against
the keys of the in-memory `files` dictionary:

```python
# backends/utils.py:336
if wcglob.globmatch(relative, effective_pattern, flags=wcglob.BRACE | wcglob.GLOBSTAR):
    matches.append((file_path, file_data["modified_at"]))
```

The `wcmatch` library is used instead of `fnmatch` because it supports:
- `**` for recursive directory matching (`GLOBSTAR` flag)
- `{a,b}` brace expansion (`BRACE` flag)

### Pattern Semantics

Standard glob syntax applies:

| Pattern | Matches |
|---------|---------|
| `*.py` | Python files in the base directory only (not recursive) |
| `**/*.py` | Python files in any subdirectory (recursive) |
| `?est.py` | `test.py`, `best.py`, etc. (single character wildcard) |
| `*.{js,ts}` | JavaScript and TypeScript files (brace expansion) |
| `/src/**/*.rs` | Rust files under `/src/` |

**Important**: Patterns without `**` are non-recursive. `*.py` only matches files in the
base directory, not in subdirectories. Use `**/*.py` for recursive search.

### Result Format

Results are returned as a list of absolute file paths, sorted by modification time (most
recent first). The paths are extracted from `FileInfo` dicts returned by the backend:

```python
infos = resolved_backend.glob_info(pattern, path=path)
paths = [fi.get("path", "") for fi in infos]
result = truncate_if_too_long(paths)
return str(result)
```

### Truncation

Results pass through `truncate_if_too_long()`, which applies the 20,000-token limit
(~80,000 characters). When truncated:

```
/path/to/file1.py
/path/to/file2.py
... [results truncated, try being more specific with your parameters]
```

---

## `grep` -- Search File Contents

**Source**: `middleware/filesystem.py:775-820`

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `pattern` | `str` | (required) | Text pattern to search for (literal string, not regex). |
| `path` | `str \| None` | `None` | Directory to search in. Defaults to current working directory. |
| `glob` | `str \| None` | `None` | Glob pattern to filter which files to search (e.g., `*.py`). |
| `output_mode` | `str` | `"files_with_matches"` | Output format: `files_with_matches`, `content`, or `count`. |
| `runtime` | `ToolRuntime` | (injected) | Framework-injected runtime context. |

### Implementation by Backend

**`FilesystemBackend`** (local disk):

Shells out to `rg` (ripgrep) with specific flags:

```
rg --json -F <pattern> [--glob <glob>] <path>
```

Key flags:
- `--json`: Output in JSON format for structured parsing
- `-F` (or `--fixed-strings`): Treat the pattern as a literal string, not a regex

This means parentheses, brackets, pipes, dots, and other regex-special characters in code
are matched literally. The agent can search for `def __init__(self):` without worrying about
regex escaping.

The JSON output from ripgrep is parsed to extract structured `GrepMatch` data (file path,
line number, line content), which is then formatted according to the requested `output_mode`.

**`StateBackend`** (in-memory):

Uses Python substring matching (`pattern in line`) to search through the in-memory file
contents:

```python
for file_path, file_data in filtered_files.items():
    for line_num, line in enumerate(file_data["content"], 1):
        if pattern in line:
            matches.append(...)
```

This is consistent with ripgrep's `-F` flag: both perform literal string matching, not
regex matching.

### Output Modes

The `output_mode` parameter controls the format of the results:

**`files_with_matches`** (default):

Returns only the file paths that contain the pattern, one per line:

```
/src/app.py
/src/utils.py
/tests/test_app.py
```

**`content`**:

Returns matching lines with file paths and line numbers:

```
/src/app.py:
  42: def process_data(input_data):
  87: def process_data_v2(input_data):
/src/utils.py:
  15: from app import process_data
```

**`count`**:

Returns the number of matches per file:

```
/src/app.py: 2
/src/utils.py: 1
/tests/test_app.py: 3
```

### Result Processing Pipeline

```
Backend returns raw GrepMatch data
       |
       v
format_grep_matches(raw, output_mode) -- formats according to mode
       |
       v
truncate_if_too_long(formatted) -- applies 20,000 token limit
       |
       v
Return to agent as string
```

**Source for formatting**: `backends/utils.py` -- `format_grep_matches()` function

---

## How the Agent "Indexes" a Codebase

Without a pre-built index, the agent follows a systematic exploration pattern:

```
1. ls("/") -- see top-level structure
       |
       v
2. ls("/src") -- explore promising directories
       |
       v
3. glob("**/*.py") -- find all Python files (or relevant language)
       |
       v
4. grep("ClassName", glob="*.py") -- find specific code references
       |
       v
5. read_file("/src/module.py") -- read the relevant file
       |
       v
6. edit_file("/src/module.py", ...) -- make the change
```

This mirrors how a developer navigates an unfamiliar codebase. The agent builds a mental
model through progressive exploration rather than relying on a pre-computed index.

### Combining `glob` and `grep`

Common search patterns:

| Goal | Strategy |
|------|----------|
| Find a function definition | `grep("def function_name", glob="*.py")` |
| Find all test files | `glob("**/test_*.py")` |
| Find configuration files | `glob("**/*.{json,yaml,yml,toml}")` |
| Find imports of a module | `grep("import module_name", glob="*.py")` |
| Find usages of a class | `grep("ClassName", output_mode="content")` |
| Count occurrences | `grep("pattern", output_mode="count")` |

### Narrowing Search Scope

When initial searches return too many results (triggering truncation), the agent narrows
the scope:

1. Add a `path` parameter to restrict to a specific directory
2. Add a `glob` filter to restrict to specific file types
3. Use `output_mode="count"` first to gauge result volume
4. Include more specific pattern text

---

## Truncation Behavior

Both `glob` and `grep` are listed in `TOOLS_EXCLUDED_FROM_EVICTION`, meaning their results
are truncated in-place rather than evicted to the filesystem. The rationale:

> These tools truncate their own output when it becomes too large. When these tools produce
> truncated output due to many matches, it typically indicates the query needs refinement
> rather than full result preservation.

The truncation is handled by `truncate_if_too_long()` in `backends/utils.py:209-219`:

- **List results** (glob, ls): Proportionally reduces the list and appends the truncation
  guidance message
- **String results** (grep formatted output): Truncates to `TOOL_RESULT_TOKEN_LIMIT * 4`
  characters and appends the guidance message

The `TOOL_RESULT_TOKEN_LIMIT` is 20,000 tokens, which at 4 chars/token gives approximately
80,000 characters of output before truncation kicks in.

---

## Cross-References

- [File Operations](./file-operations.md) -- `ls` and `read_file` for exploring results
- [File Editing Mechanism](./file-editing-mechanism.md) -- editing files found via search
- [Shell Execution](./shell-execution.md) -- running commands (but NOT for search; use
  `glob`/`grep` instead)
- [Sub-agents](./sub-agents.md) -- delegating large search tasks to isolated sub-agents
