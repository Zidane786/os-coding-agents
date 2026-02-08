# Sandbox Providers

The sandbox system provides isolated execution environments for agents, enabling
safe shell command execution and file operations in containers or virtual machines
rather than on the user's local machine.

**Source files:**
- `libs/deepagents/deepagents/backends/protocol.py` (SandboxBackendProtocol)
- `libs/deepagents/deepagents/backends/sandbox.py` (BaseSandbox, SandboxProvider)
- `libs/cli/deepagents_cli/integrations/sandbox_factory.py` (CLI integration)

## Overview

Sandbox providers wrap third-party cloud infrastructure services (Daytona, Modal,
Runloop) to provide standardized remote execution environments. Each provider
manages sandbox lifecycle (create, connect, delete) and returns a backend object
that implements `SandboxBackendProtocol`, allowing the agent to execute commands,
read/write files, and perform all standard operations in the isolated environment.

## SandboxBackendProtocol

The `SandboxBackendProtocol` class at **protocol.py:431-469** extends `BackendProtocol`
with shell execution capabilities:

```python
class SandboxBackendProtocol(BackendProtocol):
    @property
    def id(self) -> str:
        """Unique identifier for the sandbox backend instance."""
        raise NotImplementedError

    def execute(self, command: str) -> ExecuteResponse:
        """Execute a command in the process."""
        raise NotImplementedError

    async def aexecute(self, command: str) -> ExecuteResponse:
        """Async version of execute."""
        return await asyncio.to_thread(self.execute, command)
```

### Inherited from BackendProtocol

`SandboxBackendProtocol` inherits all file operation methods from `BackendProtocol`
(protocol.py:161-411):

| Method | Description |
|--------|-------------|
| `ls_info(path)` | List directory contents with metadata |
| `read(file_path, offset, limit)` | Read file with line numbers |
| `write(file_path, content)` | Create a new file |
| `edit(file_path, old_string, new_string)` | Replace text in a file |
| `grep_raw(pattern, path, glob)` | Search for literal text in files |
| `glob_info(pattern, path)` | Find files matching glob pattern |
| `upload_files(files)` | Upload multiple files |
| `download_files(paths)` | Download multiple files |

Each method has a corresponding async variant (prefixed with `a`).

### ExecuteResponse

The result of command execution is returned as an `ExecuteResponse` dataclass at
**protocol.py:414-428**:

```python
@dataclass
class ExecuteResponse:
    output: str            # Combined stdout and stderr
    exit_code: int | None  # 0 = success, non-zero = failure
    truncated: bool        # Whether output was truncated
```

## BaseSandbox Base Class

The `BaseSandbox` class at **sandbox.py:574-803** provides a concrete base
implementation that translates all `BackendProtocol` file operations into shell
commands executed via `execute()`. Concrete sandbox implementations only need to
implement `execute()`.

### How BaseSandbox Implements File Operations

Each file operation is translated into a Python or shell command that runs inside
the sandbox:

| Operation | Implementation |
|-----------|---------------|
| `ls_info` | Runs `python3 -c "import os; os.scandir(...)` |
| `read` | Runs `python3 -c "..."` that reads file with line numbers |
| `write` | Runs `python3` via heredoc with base64-encoded JSON payload |
| `edit` | Runs `python3` via heredoc with base64-encoded JSON payload |
| `grep_raw` | Runs `grep -rHnF` with shell-escaped arguments |
| `glob_info` | Runs `python3 -c "import glob; ..."` with base64-encoded args |

**Security measures in BaseSandbox:**
- File paths and content are base64-encoded to prevent shell injection.
- Heredocs (`<<'__DEEPAGENTS_EOF__'`) are used for large payloads to avoid
  `ARG_MAX` limits on command-line arguments.
- JSON payloads bundle multiple parameters securely.

### Abstract Methods

Concrete implementations must provide:

```python
@abstractmethod
def execute(self, command: str) -> ExecuteResponse: ...

@property
@abstractmethod
def id(self) -> str: ...

@abstractmethod
def upload_files(self, files: list[tuple[str, bytes]]) -> list[FileUploadResponse]: ...

@abstractmethod
def download_files(self, paths: list[str]) -> list[FileDownloadResponse]: ...
```

## SandboxProvider Abstract Base Class

The `SandboxProvider` class at **sandbox.py:165-412** defines the lifecycle
management interface for sandbox providers:

```python
class SandboxProvider(ABC, Generic[MetadataT]):
    @abstractmethod
    def list(self, *, cursor: str | None = None, **kwargs) -> SandboxListResponse[MetadataT]: ...

    @abstractmethod
    def get_or_create(self, *, sandbox_id: str | None = None, **kwargs) -> SandboxBackendProtocol: ...

    @abstractmethod
    def delete(self, *, sandbox_id: str, **kwargs) -> None: ...
```

### Lifecycle Methods

| Method | Purpose |
|--------|---------|
| `list()` | Paginated listing of available sandboxes with cursor-based pagination |
| `get_or_create()` | Connect to an existing sandbox (by ID) or create a new one |
| `delete()` | Permanently destroy a sandbox (idempotent) |

### Provider Metadata

Providers can define custom metadata types using the `MetadataT` generic parameter:

```python
class CustomMetadata(TypedDict, total=False):
    status: Literal["running", "stopped"]
    created_at: str
    template: str

class CustomProvider(SandboxProvider[CustomMetadata]):
    ...
```

### SandboxInfo and SandboxListResponse

```python
class SandboxInfo(TypedDict, Generic[MetadataT]):
    sandbox_id: str
    metadata: NotRequired[MetadataT]

class SandboxListResponse(TypedDict, Generic[MetadataT]):
    items: list[SandboxInfo[MetadataT]]
    cursor: str | None          # None = no more pages
```

### Async Support

Default async implementations delegate to sync via `asyncio.to_thread()`:

```python
async def alist(self, ...) -> SandboxListResponse[MetadataT]:
    return await asyncio.to_thread(self.list, ...)

async def aget_or_create(self, ...) -> SandboxBackendProtocol:
    return await asyncio.to_thread(self.get_or_create, ...)

async def adelete(self, ...) -> None:
    await asyncio.to_thread(self.delete, ...)
```

Providers can override these for native async implementations.

## Available Providers

The CLI integrates four sandbox providers, registered in the sandbox factory at
**sandbox_factory.py:152-176**:

### Daytona

- **Module:** `libs/partners/daytona/langchain_daytona/sandbox.py`
- **Provider class:** `DaytonaProvider`
- **Default working directory:** `/home/daytona`
- **Description:** Daytona provides development environments as sandboxes.

### Modal

- **Provider class:** `ModalProvider`
- **Default working directory:** `/workspace`
- **Description:** Modal provides serverless cloud compute environments.

### Runloop

- **Provider class:** `RunloopProvider`
- **Default working directory:** `/home/user`
- **Description:** Runloop provides isolated execution environments.

### LangSmith

- **Provider class:** `LangSmithProvider`
- **Default working directory:** `/tmp`
- **Description:** LangSmith sandbox integration for testing and evaluation.

## CLI Integration

### The --sandbox Flag

Users select a sandbox provider via the CLI:

```bash
deepagents --sandbox daytona
deepagents --sandbox modal
deepagents --sandbox runloop
deepagents --sandbox modal --sandbox-id sb_existing123
```

### create_sandbox Context Manager

The `create_sandbox()` function at **sandbox_factory.py:65-122** is the unified
interface for sandbox lifecycle:

```python
@contextmanager
def create_sandbox(
    provider: str,
    *,
    sandbox_id: str | None = None,
    setup_script_path: str | None = None,
) -> Generator[SandboxBackendProtocol, None, None]:
```

**Behavior:**
1. Instantiates the provider via `_get_provider(provider_name)`.
2. Calls `provider.get_or_create(sandbox_id=sandbox_id)` to get the backend.
3. Optionally runs a setup script via `_run_sandbox_setup()`.
4. Yields the `SandboxBackendProtocol` instance.
5. On exit, if the sandbox was newly created (no `sandbox_id` provided), deletes
   it via `provider.delete()`. Existing sandboxes are left running.

### Setup Scripts

The `_run_sandbox_setup()` function at **sandbox_factory.py:20-54** supports
running initialization scripts in the sandbox:

- Reads the script from the local filesystem.
- Expands `${VAR}` syntax using the local environment variables.
- Executes in the sandbox via `backend.execute()`.
- Raises `RuntimeError` if the script fails.

### Provider-Specific Working Directories

Each provider has a default working directory configured in
**sandbox_factory.py:57-62**:

```python
_PROVIDER_TO_WORKING_DIR = {
    "daytona": "/home/daytona",
    "langsmith": "/tmp",
    "modal": "/workspace",
    "runloop": "/home/user",
}
```

The working directory is included in the system prompt so the agent knows where
to operate.

## Agent Configuration with Sandboxes

In `libs/cli/deepagents_cli/agent.py`, sandbox mode changes the agent setup:

```python
if sandbox is None:
    # LOCAL MODE: Use LocalShellBackend or FilesystemBackend
    backend = LocalShellBackend(root_dir=Path.cwd(), ...)
else:
    # REMOTE SANDBOX MODE: Use the sandbox backend directly
    backend = sandbox
```

In sandbox mode:
- The sandbox backend handles all file operations and command execution.
- No `LocalShellBackend` is used.
- The `CompositeBackend` wraps the sandbox with no special routing.
- The system prompt indicates the agent is in a remote Linux sandbox.

## Security Model

The sandbox architecture provides security through several layers:

### Isolation

- All code execution happens in a remote container or VM, not on the user's machine.
- File operations are confined to the sandbox filesystem.
- The agent cannot access the user's local files or processes.

### Shell Injection Prevention

`BaseSandbox` uses multiple techniques to prevent shell injection:
- **Base64 encoding:** File paths and content are base64-encoded before being
  embedded in commands.
- **Heredocs:** Large payloads use heredoc syntax (`<<'__DEEPAGENTS_EOF__'`) to
  pass data via stdin rather than command arguments.
- **Shell quoting:** `shlex.quote()` is used for pattern arguments in grep.
- **JSON bundling:** Multiple parameters are bundled into a single base64-encoded
  JSON payload.

### Automatic Cleanup

When a sandbox is created by the CLI (no pre-existing `sandbox_id`), it is
automatically destroyed when the session ends:

```python
try:
    yield backend
finally:
    if should_cleanup:
        provider_obj.delete(sandbox_id=backend.id)
```

Pre-existing sandboxes (connected via `--sandbox-id`) are left running.

### Human-in-the-Loop

The HITL system (see the Human-in-the-Loop document) applies equally in sandbox
mode. The `execute` tool is configured for interruption by default, requiring
user approval before shell commands run in the sandbox.

## Error Handling

### SandboxError

The `SandboxError` exception at **sandbox.py:34-61** is the base for all sandbox
provider errors:

```python
class SandboxError(Exception):
    @property
    def original_exc(self) -> BaseException | None:
        return self.__cause__
```

Provider implementations should chain original exceptions:

```python
try:
    ...
except Exception as e:
    raise SandboxError("Failed to create sandbox") from e
```

### SandboxNotFoundError

`SandboxNotFoundError` at **sandbox.py:64-65** is raised when a `sandbox_id` is
provided to `get_or_create()` but the sandbox does not exist.

### Partial Success

File upload/download operations support partial success -- individual files can
fail while others succeed. Errors are reported per-file in the response objects
rather than raising exceptions for the entire batch.
