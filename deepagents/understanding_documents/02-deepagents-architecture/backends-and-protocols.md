# Backends and Protocols

## Overview

Backends are the storage and execution layer of Deep Agents. Every file operation
(read, write, edit, grep, glob, ls) and every shell command (`execute`) goes through a
backend. The backend abstraction allows the same agent code to run against in-memory
state, local disk, persistent stores, or remote sandboxes.

**Code location:** `libs/deepagents/deepagents/backends/`

---

## Protocol Hierarchy

```
BackendProtocol (abstract)
├── StateBackend         -- in-memory, stored in LangGraph state
├── FilesystemBackend    -- direct disk I/O via pathlib
│   └── LocalShellBackend (+ SandboxBackendProtocol)
│                        -- disk I/O + subprocess execution
├── StoreBackend         -- LangGraph BaseStore for persistent storage
├── CompositeBackend     -- path-based routing to multiple backends
│
SandboxBackendProtocol (extends BackendProtocol)
├── LocalShellBackend    -- unrestricted local shell
└── BaseSandbox          -- base for isolated sandbox providers
    ├── DaytonaSandbox   -- (in libs/cli)
    ├── ModalSandbox     -- (in libs/cli)
    └── RunloopSandbox   -- (in libs/cli)
```

---

## BackendProtocol

**File:** `libs/deepagents/deepagents/backends/protocol.py:161-411`

The abstract base class that all backends must implement. Defines the uniform interface
for file operations.

### Complete Method Listing

| Method                        | Signature                                                      | Description                          |
|-------------------------------|----------------------------------------------------------------|--------------------------------------|
| `ls_info(path)`               | `(str) -> list[FileInfo]`                                      | List directory contents (non-recursive) |
| `als_info(path)`              | `async (str) -> list[FileInfo]`                                | Async version of `ls_info`           |
| `read(file_path, offset, limit)` | `(str, int=0, int=2000) -> str`                             | Read file content with line numbers  |
| `aread(...)`                  | Async version                                                  | Async version of `read`              |
| `write(file_path, content)`   | `(str, str) -> WriteResult`                                    | Create new file (errors if exists)   |
| `awrite(...)`                 | Async version                                                  | Async version of `write`             |
| `edit(file_path, old, new, replace_all)` | `(str, str, str, bool=False) -> EditResult`          | Replace string in existing file      |
| `aedit(...)`                  | Async version                                                  | Async version of `edit`              |
| `grep_raw(pattern, path, glob)` | `(str, str?, str?) -> list[GrepMatch] \| str`               | Literal text search across files     |
| `agrep_raw(...)`              | Async version                                                  | Async version of `grep_raw`          |
| `glob_info(pattern, path)`    | `(str, str="/") -> list[FileInfo]`                             | Find files matching a glob pattern   |
| `aglob_info(...)`             | Async version                                                  | Async version of `glob_info`         |
| `upload_files(files)`         | `(list[tuple[str, bytes]]) -> list[FileUploadResponse]`        | Upload multiple files (batch)        |
| `aupload_files(...)`          | Async version                                                  | Async version of `upload_files`      |
| `download_files(paths)`       | `(list[str]) -> list[FileDownloadResponse]`                    | Download multiple files (batch)      |
| `adownload_files(...)`        | Async version                                                  | Async version of `download_files`    |

### Key Data Types

```python
# libs/deepagents/deepagents/backends/protocol.py

class FileInfo(TypedDict):
    path: str                       # Required: absolute file path
    is_dir: NotRequired[bool]       # True if directory
    size: NotRequired[int]          # File size in bytes
    modified_at: NotRequired[str]   # ISO 8601 timestamp

class GrepMatch(TypedDict):
    path: str   # Absolute file path
    line: int   # Line number (1-indexed)
    text: str   # Full line content
```

---

## SandboxBackendProtocol

**File:** `libs/deepagents/deepagents/backends/protocol.py:431-469`

Extends `BackendProtocol` with shell command execution capability. Designed for backends
running in isolated environments (containers, VMs, remote hosts).

### Additional Methods

| Method                | Signature                       | Description                        |
|-----------------------|---------------------------------|------------------------------------|
| `id` (property)       | `-> str`                        | Unique identifier for the sandbox  |
| `execute(command)`    | `(str) -> ExecuteResponse`      | Execute a shell command            |
| `aexecute(command)`   | `async (str) -> ExecuteResponse`| Async version of `execute`         |

### ExecuteResponse

```python
@dataclass
class ExecuteResponse:
    output: str              # Combined stdout and stderr
    exit_code: int | None    # 0 = success, non-zero = failure
    truncated: bool = False  # Whether output was truncated
```

---

## WriteResult and EditResult

These dataclasses are the return types for write and edit operations. They carry both
the result and optional state updates for checkpoint-based backends.

```python
@dataclass
class WriteResult:
    error: str | None = None           # Error message on failure
    path: str | None = None            # Absolute path of written file
    files_update: dict | None = None   # State update for checkpoint backends
    # files_update = None means external storage (already persisted)
    # files_update = {"/path": FileData} means update LangGraph state

@dataclass
class EditResult:
    error: str | None = None
    path: str | None = None
    files_update: dict | None = None
    occurrences: int | None = None     # Number of replacements made
```

The `files_update` field is crucial for understanding the state/external split:

- **StateBackend** returns `files_update={"/file.txt": FileData(...)}` -- the tool
  wraps this into a `Command(update={"files": files_update})` to update LangGraph state.
- **FilesystemBackend**, **StoreBackend** return `files_update=None` -- data was already
  persisted to disk/store, no state update needed.

---

## Backend Implementations

### StateBackend

**File:** `libs/deepagents/deepagents/backends/state.py`

In-memory storage in LangGraph agent state. Files persist within a conversation thread
but not across threads. State is automatically checkpointed after each agent step.

```python
class StateBackend(BackendProtocol):
    def __init__(self, runtime: ToolRuntime):
        self.runtime = runtime

    def read(self, file_path, offset=0, limit=2000):
        files = self.runtime.state.get("files", {})
        file_data = files.get(file_path)
        ...
```

**Key characteristics:**
- Files stored as `FileData` dicts in `state["files"]`
- Returns `files_update` in `WriteResult`/`EditResult` for state updates
- No execution support (not a `SandboxBackendProtocol`)
- Default backend when none specified: `lambda rt: StateBackend(rt)`

**Use case:** SDK-only usage, testing, ephemeral agent sessions.

### FilesystemBackend

**File:** `libs/deepagents/deepagents/backends/filesystem.py`

Direct disk I/O via `pathlib` and `os` module. Supports path normalization and
`virtual_mode` for security-restricted access.

```python
class FilesystemBackend(BackendProtocol):
    def __init__(self, root_dir=None, virtual_mode=False, max_file_size_mb=10):
        self.cwd = Path(root_dir).resolve() if root_dir else Path.cwd()
        self.virtual_mode = virtual_mode
```

**Key characteristics:**
- `virtual_mode=False` (default): absolute paths work as-is, no security restrictions
- `virtual_mode=True`: paths anchored to `root_dir`, traversal (`..`, `~`) blocked
- Uses `O_NOFOLLOW` to prevent symlink traversal attacks
- Grep uses ripgrep (`rg`) if available, falls back to Python `re` search
- Returns `files_update=None` (external storage)
- No execution support

**Use case:** Local development, file-system-bound agents.

### LocalShellBackend

**File:** `libs/deepagents/deepagents/backends/local_shell.py`

Extends `FilesystemBackend` + implements `SandboxBackendProtocol`. Adds unrestricted
local shell execution via `subprocess.run(shell=True)`.

```python
class LocalShellBackend(FilesystemBackend, SandboxBackendProtocol):
    def __init__(self, root_dir=None, *, virtual_mode=False,
                 timeout=120.0, max_output_bytes=100_000,
                 env=None, inherit_env=False):
        ...

    def execute(self, command: str) -> ExecuteResponse:
        result = subprocess.run(command, shell=True, ...)
```

**Key characteristics:**
- Full filesystem access inherited from `FilesystemBackend`
- Shell commands run as the current user with no isolation
- Configurable timeout (default 120s) and output limit (default 100KB)
- Stderr lines prefixed with `[stderr]`
- Unique ID: `"local-{random_hex}"`

**Use case:** CLI tool, local development environments with HITL approval.

### StoreBackend

**File:** `libs/deepagents/deepagents/backends/store.py`

Uses LangGraph's `BaseStore` for persistent, cross-conversation storage. Files are
organized via namespaces and persist across all threads.

```python
class StoreBackend(BackendProtocol):
    def __init__(self, runtime: ToolRuntime):
        self.runtime = runtime

    def _get_namespace(self) -> tuple[str, ...]:
        # ("filesystem",) or (assistant_id, "filesystem")
```

**Key characteristics:**
- Persistent storage via `store.put(namespace, key, value)`
- Files stored as `FileData` dicts in the store
- Per-assistant isolation via `assistant_id` in config metadata
- Returns `files_update=None` (external storage)
- Paginated search for large collections

**Use case:** Cross-conversation memory, persistent project files.

### CompositeBackend

**File:** `libs/deepagents/deepagents/backends/composite.py`

Routes file operations to different backends based on path prefix. Enables hybrid
storage strategies.

```python
class CompositeBackend(BackendProtocol):
    def __init__(self, default: BackendProtocol, routes: dict[str, BackendProtocol]):
        self.default = default
        self.routes = routes
        # Routes sorted by length (longest first) for correct matching
        self.sorted_routes = sorted(routes.items(), key=lambda x: len(x[0]), reverse=True)
```

**Example:**
```python
composite = CompositeBackend(
    default=StateBackend(runtime),
    routes={
        "/memories/": StoreBackend(runtime),
        "/cache/": StoreBackend(runtime),
    }
)

composite.write("/temp.txt", "ephemeral")          # -> StateBackend
composite.write("/memories/note.md", "persistent")  # -> StoreBackend
```

**Key characteristics:**
- Longest prefix match for routing
- Root `/` listing aggregates all backends
- grep/glob at root searches all backends and merges results
- Delegates `execute()` to `default` backend (if it implements `SandboxBackendProtocol`)
- Path prefixes stripped before delegation, restored in results

### BaseSandbox

**File:** `libs/deepagents/deepagents/backends/sandbox.py`

Abstract base class for isolated sandbox providers (Daytona, Modal, Runloop). Implements
all `BackendProtocol` file operations by delegating to `execute()`.

```python
class BaseSandbox(SandboxBackendProtocol, ABC):
    @abstractmethod
    def execute(self, command: str) -> ExecuteResponse: ...

    def read(self, file_path, offset=0, limit=2000):
        cmd = _READ_COMMAND_TEMPLATE.format(...)
        result = self.execute(cmd)
        ...
```

**Key characteristics:**
- Only `execute()`, `id`, `upload_files()`, `download_files()` need implementation
- All other methods (read, write, edit, grep, glob, ls) use Python scripts via `execute()`
- Uses base64 encoding and heredocs for safe data transport
- `SandboxProvider` ABC defines lifecycle: `list()`, `get_or_create()`, `delete()`

---

## The Factory Pattern

Backends can be passed to middleware and `create_deep_agent()` either as instances or as
factory callables:

```python
# Direct instance -- used for FilesystemBackend, LocalShellBackend, etc.
backend = LocalShellBackend(root_dir="/my/project")

# Factory -- used for StateBackend (needs runtime for state access)
backend = lambda rt: StateBackend(rt)
```

The type alias is:
```python
# libs/deepagents/deepagents/backends/protocol.py:472-473
BackendFactory: TypeAlias = Callable[[ToolRuntime], BackendProtocol]
BACKEND_TYPES = BackendProtocol | BackendFactory
```

The factory pattern is necessary because `StateBackend` needs the `ToolRuntime` to
access `runtime.state["files"]`, which is only available at tool call time. The factory
is called lazily by middleware when it first needs the backend:

```python
# In FilesystemMiddleware._get_backend():
def _get_backend(self, runtime: ToolRuntime) -> BackendProtocol:
    if callable(self.backend):
        return self.backend(runtime)   # Call factory with runtime
    return self.backend                # Return instance directly
```

The default backend in `create_deep_agent()` is a StateBackend factory:
```python
# graph.py:152
backend = backend if backend is not None else (lambda rt: StateBackend(rt))
```

---

## File Upload/Download API

For batch operations (useful for programmatic file transfer), all backends support:

```python
# Upload
responses: list[FileUploadResponse] = backend.upload_files([
    ("/app/config.json", b'{"key": "value"}'),
    ("/app/data.txt", b"content"),
])

# Download
responses: list[FileDownloadResponse] = backend.download_files([
    "/app/config.json",
    "/app/data.txt",
])
```

Response types:
```python
@dataclass
class FileUploadResponse:
    path: str
    error: FileOperationError | None = None  # None = success

@dataclass
class FileDownloadResponse:
    path: str
    content: bytes | None = None    # File content on success
    error: FileOperationError | None = None

FileOperationError = Literal[
    "file_not_found",
    "permission_denied",
    "is_directory",
    "invalid_path",
]
```

---

## Backend Selection Guide

| Backend             | Storage      | Execution | Persistence | Use Case                          |
|---------------------|-------------|-----------|-------------|-----------------------------------|
| `StateBackend`      | In-memory   | No        | Per-thread  | SDK default, testing, ephemeral   |
| `FilesystemBackend` | Disk        | No        | Permanent   | Read-only agents, file analysis   |
| `LocalShellBackend` | Disk        | Yes       | Permanent   | CLI, local development            |
| `StoreBackend`      | BaseStore   | No        | Cross-thread| Persistent memory, project files  |
| `CompositeBackend`  | Mixed       | Depends   | Mixed       | Hybrid: ephemeral + persistent    |
| `BaseSandbox`       | Remote      | Yes       | Remote      | Isolated execution (Docker, VM)   |

---

## Related Documentation

- [State Management and Checkpointing](./state-management-and-checkpointing.md) -- FileData and state
- [The Middleware Pattern](./the-middleware-pattern.md) -- How backends integrate with middleware
- [Agent Loop in Detail](./agent-loop-in-detail.md) -- How tools call backends at runtime
