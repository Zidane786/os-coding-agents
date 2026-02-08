# Shell Execution: The `execute` Tool

The `execute` tool allows the agent to run arbitrary shell commands in a sandboxed environment.
It is the bridge between the agent's code-understanding capabilities and actual system
interaction -- running tests, installing packages, building projects, and executing scripts.

**Source**: `libs/deepagents/deepagents/middleware/filesystem.py` (lines 822-897)

---

## Availability: `SandboxBackendProtocol` Requirement

Unlike the filesystem tools (`ls`, `read_file`, `write_file`, `edit_file`, `glob`, `grep`),
which work with any `BackendProtocol` implementation, the `execute` tool is only available
when the backend implements `SandboxBackendProtocol`.

### How Availability Is Determined

The `execute` tool is always *created* as part of the `FilesystemMiddleware` tool list
(line 471: `self._create_execute_tool()`), but it is **dynamically filtered out** at
model-call time if the backend does not support execution:

```
wrap_model_call() is called before each LLM invocation
       |
       v
Check: does the tool list include "execute"?
       |
       v
If yes: resolve backend, call _supports_execution(backend)
       |
       v
If backend does NOT support execution:
  - Filter "execute" out of the tools list
  - Do NOT include EXECUTION_SYSTEM_PROMPT in the system message
       |
       v
If backend DOES support execution:
  - Keep "execute" in the tools list
  - Append EXECUTION_SYSTEM_PROMPT to the system message
```

**Source**: `middleware/filesystem.py:913-937` (the `wrap_model_call` hook)

### The `_supports_execution()` Check

```python
# middleware/filesystem.py:294-311
def _supports_execution(backend: BackendProtocol) -> bool:
    # For CompositeBackend, check the default backend
    if isinstance(backend, CompositeBackend):
        return isinstance(backend.default, SandboxBackendProtocol)
    # For other backends, use isinstance check
    return isinstance(backend, SandboxBackendProtocol)
```

For `CompositeBackend` (which routes different paths to different backends), only the
**default** backend is checked. This means execution support depends on the primary backend,
not any route-specific backends.

### Runtime Fallback

Even if the tool is not filtered out (e.g., when using a custom middleware stack), the tool
handler itself performs a runtime check:

```python
# middleware/filesystem.py:834-839
if not _supports_execution(resolved_backend):
    return (
        "Error: Execution not available. This agent's backend "
        "does not support command execution (SandboxBackendProtocol). "
        "To use the execute tool, provide a backend that implements "
        "SandboxBackendProtocol."
    )
```

This double-check ensures graceful failure even in edge cases.

---

## Tool Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `command` | `str` | Shell command to execute in the sandbox environment. |
| `runtime` | `ToolRuntime` | Injected automatically by the framework. |

Note: There is no explicit `timeout` parameter exposed to the agent. The timeout is
controlled at the backend level (the `LocalShellBackend` uses a default of 300 seconds).

---

## Implementation: `LocalShellBackend`

The primary local implementation uses Python's `subprocess.run()`:

```python
subprocess.run(command, shell=True, capture_output=True)
```

Key characteristics:

- **`shell=True`**: Commands are passed to the system shell (`/bin/sh` on Unix, `cmd.exe`
  on Windows), enabling pipes, redirects, `&&` chaining, and other shell features
- **`capture_output=True`**: Both stdout and stderr are captured and combined in the output
- **Combined output**: stdout and stderr are merged into a single `output` string for the
  agent to process

### `ExecuteResponse` Return Type

The backend returns an `ExecuteResponse` with:

| Field | Type | Description |
|-------|------|-------------|
| `output` | `str` | Combined stdout/stderr from the command |
| `exit_code` | `int \| None` | Process exit code (`0` = success, non-zero = failure) |
| `truncated` | `bool` | Whether the output was truncated due to size limits |

---

## Output Formatting

The tool formats the `ExecuteResponse` for LLM consumption:

```python
# middleware/filesystem.py:847-856
parts = [result.output]

if result.exit_code is not None:
    status = "succeeded" if result.exit_code == 0 else "failed"
    parts.append(f"\n[Command {status} with exit code {result.exit_code}]")

if result.truncated:
    parts.append("\n[Output was truncated due to size limits]")

return "".join(parts)
```

### Example Output (Success)

```
Hello, world!

[Command succeeded with exit code 0]
```

### Example Output (Failure)

```
Traceback (most recent call last):
  File "script.py", line 5, in <module>
    raise ValueError("bad input")
ValueError: bad input

[Command failed with exit code 1]
```

### Example Output (Truncated)

```
<first N characters of output>

[Command succeeded with exit code 0]
[Output was truncated due to size limits]
```

The exit code and truncation indicators are appended as bracketed annotations so the LLM
can clearly distinguish them from the command's actual output.

---

## Large Result Eviction

When the `execute` tool produces output that exceeds the `tool_token_limit_before_evict`
threshold (default: 20,000 tokens), the `FilesystemMiddleware` eviction logic (in
`wrap_tool_call`) writes the full output to the filesystem and replaces the tool result
with a preview and file reference.

Unlike `ls`, `glob`, `grep`, and `read_file` (which are excluded from eviction), the
`execute` tool IS subject to eviction. This is important because commands like `cat`,
`find`, or verbose test output can easily exceed the threshold.

The evicted result includes:
- A file path where the full output was saved
- A head/tail preview (first 5 lines and last 5 lines)
- Instructions to use `read_file` with offset/limit to access the full output

---

## Security Considerations

### Shell Injection

Commands are executed with `shell=True`, which means the agent has full shell access.
Security is managed at the environment level:

1. **Sandboxed backends**: Docker containers, remote VMs, or other isolated environments
   that limit the blast radius of any command
2. **Human-in-the-loop**: The `interrupt_on` mechanism can be configured to require human
   approval before executing commands: `interrupt_on={"execute": True}`
3. **No path validation on commands**: Unlike filesystem tools, the `execute` tool does not
   validate file paths within commands. The command string is passed directly to the shell.

### Tool Description Guidance

The `EXECUTE_TOOL_DESCRIPTION` includes extensive safety guidance for the agent:

```
- VERY IMPORTANT: You MUST avoid using search commands like find and grep.
  Instead use the grep, glob tools to search.
- You MUST avoid read tools like cat, head, tail, and use read_file to read files.
```

This steers the agent toward using the structured filesystem tools (which have proper
truncation, formatting, and state tracking) instead of raw shell equivalents.

Additional guidance covers:
- Directory verification before creating files/directories
- Proper quoting of paths with spaces
- Using `&&` for dependent commands and `;` for independent ones
- Preferring absolute paths over `cd`

---

## System Prompt Injection

When the `execute` tool is available, the `EXECUTION_SYSTEM_PROMPT` is appended to the
agent's system message:

```
## Execute Tool `execute`

You have access to an `execute` tool for running shell commands in a sandboxed environment.
Use this tool to run commands, scripts, tests, builds, and other shell operations.

- execute: run a shell command in the sandbox (returns output and exit code)
```

This is appended **only** when `_supports_execution()` returns `True`. When execution is
not supported, this prompt section is omitted entirely, so the agent is not aware of an
`execute` capability it cannot use.

---

## Error Handling

| Scenario | Behavior |
|----------|----------|
| Backend does not support execution | Tool filtered from tool list; if called anyway, returns descriptive error |
| Backend raises `NotImplementedError` | Returns `"Error: Execution not available. {error}"` |
| Command exits with non-zero code | Output returned normally with `[Command failed with exit code N]` |
| Command produces very large output | Output truncated by backend; `[Output was truncated due to size limits]` appended |
| Command times out | Handled at the backend level (e.g., `subprocess.run` timeout parameter) |

---

## When `execute` Is Filtered Out

If the backend does not implement `SandboxBackendProtocol`, the following happens
transparently:

1. The `execute` tool is removed from the tools list before the LLM sees it
2. The `EXECUTION_SYSTEM_PROMPT` is not included in the system message
3. The LLM never knows the tool exists and will not attempt to call it
4. All other filesystem tools continue to work normally

This filtering happens in `wrap_model_call()` at `middleware/filesystem.py:913-926`:

```python
if has_execute_tool:
    backend = self._get_backend(request.runtime)
    backend_supports_execution = _supports_execution(backend)
    if not backend_supports_execution:
        filtered_tools = [
            tool for tool in request.tools
            if (tool.name if hasattr(tool, "name") else tool.get("name")) != "execute"
        ]
        request = request.override(tools=filtered_tools)
        has_execute_tool = False
```

---

## Cross-References

- [File Operations](./file-operations.md) -- the filesystem tools that `execute` complements
- [File Editing Mechanism](./file-editing-mechanism.md) -- editing files after running tests
- [Sub-agents](./sub-agents.md) -- sub-agents can also have execution capabilities
