# Shell Command Execution

> **What is this?** How the Shell tool runs commands safely --- subprocess management, streaming stdout/stderr, timeout handling, and the approval flow.

---

## The Shell Tool

**Source:** `src/kimi_cli/tools/shell/__init__.py` (~129 lines)

The Shell tool is the agent's way of interacting with the system beyond file operations. It can run any command: `git status`, `npm install`, `python test.py`, etc.

## Parameters

```python
class Params(BaseModel):
    command: str = Field(description="The bash command to execute.")
    timeout: int = Field(
        description="The timeout in seconds for the command.",
        default=60,      # 1 minute default
        ge=1,            # minimum 1 second
        le=300,          # maximum 5 minutes (MAX_TIMEOUT)
    )
```

## Execution Flow

```
LLM calls Shell(command="git status", timeout=60)
    │
    ▼
1. Validate: command not empty
    │
    ▼
2. Request approval (shows syntax-highlighted command)
    │  display=[ShellDisplayBlock(language="bash", command="git status")]
    │
    ▼
3. Spawn subprocess
    │  process = await kaos.exec(shell_path, "-c", command, env=clean_env)
    │
    ▼
4. Read stdout and stderr concurrently
    │  await asyncio.gather(
    │      _read_stream(process.stdout, stdout_cb),
    │      _read_stream(process.stderr, stderr_cb),
    │  )
    │
    ▼
5. Wait for process to exit (or timeout)
    │  await asyncio.wait_for(..., timeout=params.timeout)
    │
    ▼
6. Return result based on exit code
    │  exit 0 → ToolOk("Command executed successfully.")
    │  exit N → ToolError(f"Failed with exit code: {N}")
    │  timeout → ToolError(f"Killed by timeout ({timeout}s)")
```

## Streaming Output

stdout and stderr are read line by line as the command runs:

```python
async def _read_stream(stream: AsyncReadable, cb: Callable[[bytes], None]):
    while True:
        line = await stream.readline()
        if line:
            cb(line)
        else:
            break
```

Each line is decoded as UTF-8 and accumulated in a `ToolResultBuilder`. This means the agent sees the output as it's generated, not just after the command finishes.

## Shell Selection

The tool detects the user's shell and adapts:

```python
def _shell_args(self, command: str) -> tuple[str, ...]:
    if self._is_powershell:
        return (str(self._shell_path), "-command", command)
    return (str(self._shell_path), "-c", command)
```

On Unix: uses the user's shell (bash, zsh, etc.) with `-c` flag.
On Windows: uses PowerShell with `-command` flag. Even the tool description changes (loaded from `bash.md` vs `powershell.md`).

## Clean Environment

```python
from kimi_cli.utils.subprocess_env import get_clean_env
process = await kaos.exec(..., env=get_clean_env())
```

The subprocess runs with a cleaned environment to prevent accidental interference from the parent process's environment variables.

## Timeout Handling

```python
try:
    await asyncio.wait_for(
        asyncio.gather(
            _read_stream(process.stdout, stdout_cb),
            _read_stream(process.stderr, stderr_cb),
        ),
        timeout,
    )
    return await process.wait()
except TimeoutError:
    await process.kill()
    raise
```

If the command exceeds its timeout:
1. `asyncio.wait_for` raises `TimeoutError`
2. The process is killed
3. The error is returned to the LLM

## Safety Considerations

The Shell tool relies on approval for safety:
- **Every command** requires user approval (unless in YOLO mode)
- The command is shown **syntax-highlighted** in the approval dialog
- There's a **hard timeout** (max 5 minutes)
- No **sandboxing** --- commands run with the user's permissions

The system prompt also instructs the LLM to avoid destructive commands.

## Why This Matters for Building Your Own

Shell execution is essential but dangerous:

1. **Always require approval** --- Never auto-execute shell commands in normal mode
2. **Set timeouts** --- Prevent runaway processes
3. **Stream output** --- Long-running commands need real-time feedback
4. **Handle both stdout and stderr** --- Concurrent reading with asyncio
5. **Kill on timeout** --- Don't leave zombie processes

---

**Next:** [02_file_search_with_glob.md](./02_file_search_with_glob.md) --- How the Glob tool searches for files
