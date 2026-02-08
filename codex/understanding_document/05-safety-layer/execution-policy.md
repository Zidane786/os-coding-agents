# Execution Policy

## What Is an Execution Policy?

An execution policy is a set of rules that decide, for any given command, whether it should:
- **Run freely** (no approval needed)
- **Require approval** (ask the user first)
- **Be forbidden** (never run, even with approval)

It's a whitelist/blacklist system for shell commands.

---

## How It Works

**File:** `codex-rs/execpolicy/` + `codex-rs/core/src/exec_policy.rs`

When the agent wants to run a shell command, the execution policy evaluates it:

```
Command: "cargo test"
         │
         ▼
    Parse command
    Program: "cargo"
    Args: ["test"]
         │
         ▼
    Check policy rules (in order):
    1. Is "cargo" in the trusted list? → YES → Allow
         │
         ▼
    Result: Allow (no approval needed)

---

Command: "rm -rf /"
         │
         ▼
    Parse command
    Program: "rm"
    Args: ["-rf", "/"]
         │
         ▼
    Check policy rules:
    1. Is "rm" in the trusted list? → NO
    2. Is "rm -rf /" in the dangerous list? → YES → Forbid
         │
         ▼
    Result: Forbidden
```

---

## Trusted Commands

Certain commands are considered safe because they only read data or perform non-destructive operations:

**Examples of trusted commands:**
```
ls, cat, head, tail, wc          # File viewing
grep, rg, find, fd               # Searching
git status, git log, git diff    # Git reading
pwd, whoami, uname               # System info
echo, printf                     # Output
cargo check, cargo test          # Build/test (reads + temp writes)
npm test, pytest                 # Testing
```

These run without approval in `untrusted` mode.

**Examples of untrusted commands:**
```
rm, mv, cp                       # File manipulation
git push, git commit              # Git mutation
npm install, pip install          # Package installation
curl, wget                       # Network access
docker, kubectl                  # Container/orchestration
sudo                             # Privilege escalation
```

These require approval in `untrusted` mode.

---

## Custom Policy Files

You can define your own execution policy in a TOML file:

```toml
# ~/.codex/exec-policy.toml

# Commands that can always run without approval
[[allow]]
program = "cargo"
args = ["test", "build", "check", "clippy"]

[[allow]]
program = "npm"
args = ["test", "run"]

# Commands that always need approval
[[ask]]
program = "git"
args = ["push", "commit"]

# Commands that are forbidden
[[deny]]
program = "rm"
args = ["-rf"]

[[deny]]
program = "sudo"
```

**Configuration:**
```toml
# In ~/.codex/config.toml
execution_policy_file = "~/.codex/exec-policy.toml"
```

---

## Policy Amendment Proposals

When a command is blocked, the agent can propose a policy amendment:

```
Agent wants to run: pip install requests
→ Blocked by execution policy

Agent proposes:
  "Add 'pip install' to the allow list for this session?"

User can:
  [y] Approve this amendment (adds to session policy)
  [n] Deny (keep current policy)
```

This is the `proposed_execpolicy_amendment` field in the `ExecApprovalRequestEvent`.

---

## The Three Defense Layers Combined

```
Command arrives from LLM
         │
         ▼
    ┌─ LAYER 1: EXECUTION POLICY ─┐
    │  Is this command allowed?     │
    │  ├── Trusted → Pass through   │
    │  ├── Needs approval → Layer 2 │
    │  └── Forbidden → Block        │
    └──────────┬───────────────────┘
               │
               ▼
    ┌─ LAYER 2: APPROVAL SYSTEM ──┐
    │  Ask the user                │
    │  ├── Approved → Pass through │
    │  └── Denied → Block          │
    └──────────┬───────────────────┘
               │
               ▼
    ┌─ LAYER 3: OS SANDBOX ───────┐
    │  Run with restrictions       │
    │  ├── Within bounds → Execute │
    │  └── Out of bounds → Block   │
    └──────────┬───────────────────┘
               │
               ▼
          Command runs
```

Each layer catches different threats:
- **Policy:** Prevents obviously dangerous commands
- **Approval:** Catches everything the policy missed
- **Sandbox:** Prevents damage even if approval was wrong

---

## For Building Your Own

### Minimal Policy (Python)

```python
TRUSTED_COMMANDS = {
    "ls", "cat", "head", "tail", "grep", "find", "wc",
    "pwd", "whoami", "uname", "echo", "git",
    "cargo", "npm", "python", "pytest", "node",
}

DANGEROUS_PATTERNS = [
    "rm -rf",
    "sudo",
    "curl | bash",
    "wget | bash",
    "> /dev/",
    "mkfs",
    "dd if=",
]

def check_policy(command):
    """Check if a command is safe to run."""
    # Extract program name
    program = command.strip().split()[0] if command.strip() else ""

    # Check forbidden patterns
    for pattern in DANGEROUS_PATTERNS:
        if pattern in command:
            return "forbidden"

    # Check trusted list
    if program in TRUSTED_COMMANDS:
        return "allowed"

    # Everything else needs approval
    return "needs_approval"
```

### Progression Path

1. **V1:** No policy — approve everything (simplest)
2. **V2:** Trusted command list — auto-approve safe commands
3. **V3:** Dangerous pattern blocklist — block obviously dangerous commands
4. **V4:** Configurable policy file — let users customize

---

**Previous:** [Sandboxing →](./sandboxing.md) | **Next:** [TUI Architecture →](../06-terminal-ui/tui-architecture.md)
