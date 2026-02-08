# File Operations: `ls`, `read_file`, and `write_file`

Deep Agents interact with the filesystem through three fundamental tools: `ls` for listing
directory contents, `read_file` for reading file content with pagination, and `write_file`
for creating new files. These tools are provided by the `FilesystemMiddleware` and delegate
all I/O to a pluggable backend via the `BackendProtocol` interface.

**Source**: `libs/deepagents/deepagents/middleware/filesystem.py` (lines 487-665)

---

## Tool Architecture Overview

All filesystem tools share a common architecture:

```
Agent calls tool
       |
       v
StructuredTool.from_function(name, description, func, coroutine)
       |
       v
Tool receives ToolRuntime
       |
       v
self._get_backend(runtime) -- resolves BackendProtocol instance
       |
       v
_validate_path(path) -- security validation
       |
       v
Backend method call (e.g., ls_info, read, write)
       |
       v
Result formatting and truncation
```

Each tool is created via LangChain's `StructuredTool.from_function()` with both a synchronous
(`func`) and asynchronous (`coroutine`) handler. This dual-handler pattern ensures the tools
work in both sync and async agent execution contexts.

### Backend Dispatch

The `FilesystemMiddleware` stores a backend that is either a `BackendProtocol` instance or a
callable factory (e.g., `lambda rt: StateBackend(rt)`). At call time, `_get_backend(runtime)`
resolves the actual backend:

```python
# middleware/filesystem.py:474-485
def _get_backend(self, runtime: ToolRuntime) -> BackendProtocol:
    if callable(self.backend):
        return self.backend(runtime)
    return self.backend
```

This factory pattern enables the `StateBackend` to access the current LangGraph state through
the `ToolRuntime`, while persistent backends like `FilesystemBackend` can be passed directly
as instances.

### Path Validation and Security

Every tool validates paths through `_validate_path()` before any I/O operation:

```python
# middleware/filesystem.py:109-163
def _validate_path(path: str, *, allowed_prefixes: Sequence[str] | None = None) -> str:
```

**Security checks performed**:

1. **Directory traversal prevention**: Rejects paths containing `..` or starting with `~`
2. **Windows path rejection**: Rejects paths matching `^[a-zA-Z]:` (e.g., `C:\Users\...`)
3. **Normalization**: Uses `os.path.normpath()`, converts backslashes to forward slashes
4. **Leading slash**: Ensures all paths start with `/`
5. **Prefix restriction**: Optional `allowed_prefixes` parameter for sandbox constraints

On validation failure, a `ValueError` is raised and caught by the tool handler, which returns
a user-friendly `"Error: {message}"` string to the agent.

---

## `ls` -- List Directory Contents

**Source**: `middleware/filesystem.py:487-526`

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `path` | `str` | Absolute path to the directory to list. Must start with `/`. |
| `runtime` | `ToolRuntime` | Injected automatically by the framework. |

### Implementation

```python
resolved_backend = self._get_backend(runtime)
validated_path = _validate_path(path)
infos = resolved_backend.ls_info(validated_path)  # returns list[FileInfo]
paths = [fi.get("path", "") for fi in infos]
result = truncate_if_too_long(paths)
return str(result)
```

The backend's `ls_info()` method returns a list of `FileInfo` typed dicts containing at minimum
a `"path"` key. For the `FilesystemBackend`, this uses `pathlib.Path.iterdir()` under the hood.
For the `StateBackend`, it filters the in-memory `files` dictionary by path prefix.

### Truncation

Results are truncated via `truncate_if_too_long()` (defined in `backends/utils.py:209-219`),
which applies a rough token limit of 20,000 tokens (approximately 80,000 characters at
4 chars/token). When truncated, a guidance message is appended:
`"... [results truncated, try being more specific with your parameters]"`.

### Error Handling

- Invalid path (traversal, Windows absolute) returns `"Error: {validation message}"`
- Empty directory returns an empty list representation

---

## `read_file` -- Read File Contents

**Source**: `middleware/filesystem.py:528-596`

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `file_path` | `str` | (required) | Absolute path to the file to read. |
| `offset` | `int` | `0` | Line number to start reading from (0-indexed). |
| `limit` | `int` | `100` | Maximum number of lines to read. |
| `runtime` | `ToolRuntime` | (injected) | Framework-injected runtime context. |

### Line Number Formatting (cat -n Style)

The backend's `read()` method returns content formatted with line numbers using the
`format_content_with_line_numbers()` utility in `backends/utils.py:37-80`:

```
     1	import os
     2	import sys
     3
     4	def main():
     5	    print("Hello, world!")
```

The line number column is right-justified to a width of 6 characters, followed by a tab
character, then the line content. Line numbers start at 1 (adjusted from the 0-indexed offset).

### Long Line Splitting

Lines exceeding 5,000 characters (`MAX_LINE_LENGTH = 5000`) are split into chunks with
continuation markers:

```
     5	<first 5000 characters of line 5>
   5.1	<next 5000 characters>
   5.2	<remaining characters>
```

These continuation lines count toward the `limit` parameter. This is critical for files
containing very long lines (e.g., minified JavaScript, large JSON payloads).

### Token Limit Truncation

After line-level pagination, the result is checked against a token threshold:

```python
# middleware/filesystem.py:552-558
if token_limit and len(result) >= NUM_CHARS_PER_TOKEN * token_limit:
    truncation_msg = READ_FILE_TRUNCATION_MSG.format(file_path=validated_path)
    max_content_length = NUM_CHARS_PER_TOKEN * token_limit - len(truncation_msg)
    result = result[:max_content_length]
    result += truncation_msg
```

- `NUM_CHARS_PER_TOKEN = 4` (conservative approximation)
- `tool_token_limit_before_evict = 20000` tokens = ~80,000 characters
- The truncation message suggests using `execute(command='jq . {file_path}')` for JSON or
  similar formatting tools for other formats

### Pagination Usage

The tool description explicitly guides the agent to use pagination:

```
- First scan: read_file(path, limit=100) to see file structure
- Read more sections: read_file(path, offset=100, limit=200) for next 200 lines
- Only omit limit (read full file) when necessary for editing
```

### Error Handling

- File not found: Returns error message from backend
- Empty file: Returns `"System reminder: File exists but has empty contents"`
- Offset exceeds file length: Returns `"Error: Line offset {offset} exceeds file length ({len} lines)"`
- Path validation failure: Returns `"Error: {validation message}"`

---

## `write_file` -- Create New Files

**Source**: `middleware/filesystem.py:598-665`

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `file_path` | `str` | Absolute path where the file should be created. |
| `content` | `str` | The text content to write to the file. |
| `runtime` | `ToolRuntime` | Injected automatically by the framework. |

### Return Value and State Updates

The return type is `Command | str`, and the behavior depends on the backend:

**For backends with state updates** (e.g., `StateBackend`):

```python
# middleware/filesystem.py:617-628
if res.files_update is not None:
    return Command(
        update={
            "files": res.files_update,
            "messages": [
                ToolMessage(
                    content=f"Updated file {res.path}",
                    tool_call_id=runtime.tool_call_id,
                )
            ],
        }
    )
```

The `Command` object is a LangGraph primitive that updates the graph state. The `files` key
is updated via the `_file_data_reducer`, and a `ToolMessage` is appended to the conversation
so the LLM sees confirmation.

**For filesystem backends** (which write directly to disk):

```python
return f"Updated file {res.path}"
```

A simple string confirmation is returned since no state update is needed.

### WriteResult

The backend returns a `WriteResult` typed dict:

- `error`: Optional error message (returned directly to the agent if present)
- `path`: The normalized file path
- `files_update`: Optional dict of `{path: FileData}` for state backends

### Tool Description Guidance

The tool description tells the agent:

> "Prefer to edit existing files (with the edit_file tool) over creating new ones when possible."

This steers the agent toward using `edit_file` for modifications rather than rewriting entire
files.

---

## Large Result Eviction

The `FilesystemMiddleware` includes a mechanism to evict large tool results to the filesystem
when they exceed the `tool_token_limit_before_evict` threshold (default: 20,000 tokens).

**Source**: `middleware/filesystem.py:314-354`

When a tool result exceeds the threshold, it is:

1. Written to the filesystem backend at a path derived from the tool call ID
2. Replaced in the conversation with a truncated preview (head + tail) and a reference to
   the saved file path
3. The agent is instructed to use `read_file` with offset/limit to access the full result

**Tools excluded from eviction** (`TOOLS_EXCLUDED_FROM_EVICTION`):

- `ls`, `glob`, `grep` -- these have built-in truncation; oversized results indicate the
  query needs refinement
- `read_file` -- evicting would cause infinite loops (agent reads evicted file, which is
  also too large)
- `edit_file`, `write_file` -- return minimal confirmation messages, never exceed limits

The eviction logic runs in the `wrap_tool_call()` / `awrap_tool_call()` middleware hooks,
which intercept tool results before they enter the conversation history.

---

## Cross-References

- [File Editing Mechanism](./file-editing-mechanism.md) -- the `edit_file` tool for modifying
  existing files
- [Codebase Indexing and Search](./codebase-indexing-and-search.md) -- the `glob` and `grep`
  search tools
- [Shell Execution](./shell-execution.md) -- the `execute` tool for running commands
