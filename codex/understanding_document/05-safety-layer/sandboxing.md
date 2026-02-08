# Sandboxing

## What Is Sandboxing?

Sandboxing is OS-level isolation that restricts what a process can do, even if the code inside it tries to do something dangerous. It's your last line of defense — even if the LLM generates malicious commands and the user accidentally approves them, the sandbox can prevent damage.

---

## Sandbox Policies

**File:** `codex-rs/core/src/config/`

| Policy | Can Read | Can Write | Network | Use Case |
|--------|----------|-----------|---------|----------|
| `ReadOnly` | Anywhere | Nowhere | Blocked | Safe exploration |
| `WorkspaceWrite` | Anywhere | Project dir + /tmp | Blocked | **Default.** Normal coding |
| `DangerFullAccess` | Anywhere | Anywhere | Allowed | No restrictions (dangerous) |
| `ExternalSandbox` | Configurable | Configurable | Configurable | Custom sandbox |

```bash
# Set sandbox policy
codex --sandbox read-only "explore the codebase"
codex --sandbox workspace-write "fix the bug"   # default
codex --sandbox full-access "deploy to production"  # dangerous
```

---

## Platform-Specific Implementations

### macOS: Seatbelt

**File:** `codex-rs/core/src/seatbelt.rs`

macOS has a built-in sandboxing system called "Seatbelt" (also known as `sandbox-exec`). It uses policy files written in SBPL (Seatbelt Profile Language).

**How it works:**
1. Codex generates an SBPL policy based on the sandbox policy
2. The command is wrapped with `sandbox-exec`:
   ```bash
   /usr/bin/sandbox-exec -p '(version 1)
     (allow default)
     (deny file-write* (subpath "/"))
     (allow file-write* (subpath "/Users/you/project"))
     (allow file-write* (subpath "/tmp"))
     (deny network*)
   ' bash -c 'your-command-here'
   ```
3. The OS kernel enforces these restrictions
4. If the command tries to write outside allowed paths → blocked by kernel

**What gets restricted:**
- File writes to directories outside the project
- Network access (unless policy allows it)
- Process execution (configurable)

### Linux: Landlock

**File:** `codex-rs/core/src/landlock.rs` + `codex-rs/linux-sandbox/`

Landlock is a Linux Security Module (available since kernel 5.13) that provides unprivileged sandboxing.

**How it works:**
1. Before `exec()`, Codex applies Landlock rules via system calls
2. Rules restrict filesystem access paths
3. Optionally combines with seccomp (system call filtering)

**Alternative: Bubblewrap (bwrap)**
For older kernels without Landlock, Codex can use bubblewrap:
```bash
bwrap --ro-bind / / --bind /project /project --dev /dev \
  --unshare-net your-command-here
```
This uses Linux namespaces for isolation.

### Windows: Restricted Tokens

**File:** `codex-rs/windows-sandbox-rs/`

Windows uses restricted process tokens to limit what a process can access.

**How it works:**
1. Create a restricted token with limited privileges
2. Spawn the process with this token
3. The OS enforces access control based on the token

---

## Sandbox Environment Variables

When a command runs inside a sandbox, these environment variables are set:

| Variable | Value | Purpose |
|----------|-------|---------|
| `CODEX_SANDBOX` | `"seatbelt"` or `"landlock"` | Lets the command know it's sandboxed |
| `CODEX_SANDBOX_NETWORK_DISABLED` | `"1"` | Network is unavailable |
| `TMPDIR` | Sandbox-specific path | Temp files go to an allowed location |

Programs can check these variables to adjust behavior (e.g., skip network tests).

---

## Sandbox Escalation

If a command is blocked by the sandbox, the user can choose to retry without restrictions:

```
$ npm install express
→ BLOCKED: Network access denied by sandbox

Agent says: "The sandbox blocked network access. Can I retry without restrictions?"

┌──────────────────────────────────────────┐
│  Sandbox blocked: network access denied   │
│                                           │
│  Command: npm install express             │
│                                           │
│  [y] Retry without sandbox                │
│  [n] Keep sandbox, report failure         │
└──────────────────────────────────────────┘
```

This is the **escalation** mechanism in the orchestrator pipeline.

---

## For Building Your Own

### Start Without Sandboxing

For a learning project, sandboxing is the least important safety layer. Approvals alone provide reasonable safety. Sandboxing is a production hardening feature.

### If You Want Basic Sandboxing (Python)

```python
import subprocess
import tempfile
import os

def run_sandboxed(command, cwd, allowed_write_dirs=None):
    """Run a command with basic sandboxing on macOS."""
    if allowed_write_dirs is None:
        allowed_write_dirs = [cwd, tempfile.gettempdir()]

    if sys.platform == "darwin":
        # macOS: use sandbox-exec
        allow_writes = "\n".join(
            f'(allow file-write* (subpath "{d}"))'
            for d in allowed_write_dirs
        )
        policy = f"""(version 1)
(allow default)
(deny file-write* (subpath "/"))
{allow_writes}
(deny network*)"""

        full_command = f'/usr/bin/sandbox-exec -p \'{policy}\' bash -c \'{command}\''
        return subprocess.run(full_command, shell=True, capture_output=True, text=True, cwd=cwd)
    else:
        # Other platforms: run without sandbox (or use Docker)
        return subprocess.run(command, shell=True, capture_output=True, text=True, cwd=cwd)
```

### Docker as a Simple Sandbox

The easiest cross-platform sandbox is Docker:

```python
def run_in_docker(command, project_dir):
    """Run a command in a Docker container."""
    return subprocess.run([
        "docker", "run", "--rm",
        "-v", f"{project_dir}:/workspace",
        "-w", "/workspace",
        "--network", "none",  # No network
        "ubuntu:22.04",
        "bash", "-c", command,
    ], capture_output=True, text=True)
```

**Pros:** Simple, cross-platform, strong isolation
**Cons:** Slow startup, requires Docker installed, filesystem performance overhead

---

**Previous:** [Approval System →](./approval-system.md) | **Next:** [Execution Policy →](./execution-policy.md)
