# Shell Execution

## What It Does

The shell tool lets the agent run commands on your computer — `cargo test`, `git status`, `npm install`, `ls -la`, etc. This is the most powerful (and most dangerous) tool the agent has.

---

## Two Modes: Legacy Shell vs Unified Exec

Codex has evolved its shell execution over time. There are two modes:

### Legacy Shell (`shell` / `local_shell`)
- Wraps the command in a shell invocation (`bash -c "command"`)
- Non-interactive: no stdin support
- Simpler but limited

### Unified Exec (`exec_command` + `write_stdin`)
**File:** `codex-rs/core/src/unified_exec/`

- Modern approach, uses a PTY (pseudo-terminal)
- Interactive: supports sending input via `write_stdin`
- Better for commands that need user interaction (e.g., `python` REPL)
- Default on macOS and Linux (feature flag: `unified_exec`)

---

## How Shell Execution Works

### Step 1: Command Parsing

The LLM sends a command like:
```json
{"command": "cargo test --lib"}
```

The system parses this into:
- **Program:** `cargo`
- **Arguments:** `["test", "--lib"]`
- **Working directory:** Current project directory
- **Environment:** Inherited + sandbox vars

### Step 2: Sandbox Wrapping

Before the command runs, it gets wrapped in sandbox restrictions:

**On macOS (Seatbelt):**
```bash
# What actually runs:
/usr/bin/sandbox-exec -p '(version 1)(allow default)(deny file-write*)...' \
  bash -c 'cargo test --lib'
```

**On Linux (Landlock):**
```bash
# The process gets Landlock restrictions applied via system calls
# before exec() is called
```

### Step 3: Process Spawning

**File:** `codex-rs/core/src/exec.rs`

```
ExecParams {
    command: ["cargo", "test", "--lib"],
    cwd: "/path/to/project",
    expiration: Timeout(30_seconds) or CancellationToken,
    env: {"CODEX_SANDBOX": "seatbelt", ...},
    sandbox_permissions: WorkspaceWrite,
}
        │
        ▼
spawn_child_async()
        │
        ├── Create stdout/stderr pipes
        ├── Apply sandbox restrictions
        ├── Set environment variables
        ├── Set working directory
        └── Spawn child process via Tokio
```

### Step 4: Output Capture

Output is captured in real-time as the command runs:

```
Child process running...
        │
        ├── Read stdout (8 KiB chunks) → Stream to UI
        ├── Read stderr (8 KiB chunks) → Stream to UI
        └── Wait for exit
        │
        ▼
ExecToolCallOutput {
    stdout: "running 5 tests\ntest auth::test_login ... ok\n...",
    stderr: "",
    exit_code: 0,
    duration: 1.5s,
}
```

**Output limits:**
- Maximum output size: **1 MiB** (1,048,576 bytes)
- Maximum delta events: **10,000** per command
- Read chunk size: **8 KiB** per read
- If output exceeds the limit: truncated with a note

### Step 5: Result Formatting

The output is formatted for the LLM in one of two formats:

**Structured (JSON):**
```json
{
  "output": "running 5 tests\ntest auth::test_login ... ok",
  "exit_code": 0,
  "duration_seconds": 1.5
}
```

**Freeform (text):**
```
$ cargo test --lib
running 5 tests
test auth::test_login ... ok
test auth::test_logout ... ok
...

Exit code: 0 | Duration: 1.5s
```

---

## PTY (Pseudo-Terminal) Support

**File:** `codex-rs/utils/pty/`

A PTY makes the command think it's running in a real terminal. This matters because:
- Some programs change behavior without a TTY (e.g., no color, different output format)
- Interactive programs need a TTY to work at all
- Line buffering vs block buffering changes with TTY

**How it works:**
1. Create a PTY pair (master + slave)
2. Attach the slave to the child process's stdin/stdout/stderr
3. Read/write via the master end
4. The command thinks it's in a real terminal

---

## Timeout Handling

Commands have a timeout to prevent infinite loops:

```
Default: 120 seconds (configurable)
        │
        ▼
Command starts → Timer starts
        │
        ├── Command finishes before timeout → Return result
        │
        └── Timer expires
            │
            ▼
        Send SIGTERM to process
        Wait 5 seconds
        If still alive → Send SIGKILL
        Return partial output + "timed out" error
```

---

## Environment Variables Set in Sandbox

When a command runs inside a sandbox, these env vars are set:

| Variable | Value | Purpose |
|----------|-------|---------|
| `CODEX_SANDBOX` | `"seatbelt"` or `"landlock"` | Tells the command it's sandboxed |
| `CODEX_SANDBOX_NETWORK_DISABLED` | `"1"` | Network is blocked |
| `TMPDIR` | Sandbox-specific tmp dir | Redirects temp files to allowed location |

---

## For Building Your Own

### Python Shell Execution

```python
import subprocess
import threading

def execute_shell(command, cwd=None, timeout=120):
    """Execute a shell command with timeout and output capture."""
    try:
        process = subprocess.Popen(
            command,
            shell=True,
            cwd=cwd,
            stdout=subprocess.PIPE,
            stderr=subprocess.PIPE,
            text=True,
        )

        stdout, stderr = process.communicate(timeout=timeout)

        # Truncate if too large
        max_output = 100_000  # 100KB
        if len(stdout) > max_output:
            stdout = stdout[:max_output] + f"\n\n[... truncated, {len(stdout)} total chars ...]"

        return {
            "stdout": stdout,
            "stderr": stderr,
            "exit_code": process.returncode,
        }

    except subprocess.TimeoutExpired:
        process.kill()
        return {
            "stdout": "",
            "stderr": "Command timed out",
            "exit_code": -1,
        }
    except Exception as e:
        return {
            "stdout": "",
            "stderr": str(e),
            "exit_code": -1,
        }
```

### Key Design Decisions
1. **Always set a timeout** — Infinite loops will hang your agent
2. **Capture both stdout and stderr** — Errors are often in stderr
3. **Truncate output** — LLMs have limited context, and `npm install` can produce megabytes
4. **Return exit code** — The LLM needs to know if the command succeeded
5. **Run in project directory** — Set `cwd` to the user's project root

---

**Previous:** [Tool Registry & Orchestrator →](./tool-registry-and-orchestrator.md) | **Next:** [File Read & Write →](./file-read-write.md)
