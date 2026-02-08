# Feature Flags

## What Are Feature Flags?

Feature flags are boolean toggles that enable or disable specific capabilities. They let the team ship experimental features without affecting everyone — you can opt in to try new things.

**File:** `codex-rs/core/src/features.rs`

---

## All Feature Flags

### Stable (Safe to Use)

| Flag | Default | Description |
|------|---------|-------------|
| `shell_tool` | ON | Enable shell command execution. The core capability — without this, the agent can't run commands. |
| `unified_exec` | ON (non-Windows) | Use the modern PTY-based execution instead of simple shell wrapping. Supports interactive commands and stdin. |
| `exec_policy` | ON | Enable the execution policy engine. Controls which commands are trusted/blocked. |
| `request_rule` | ON | Allow the agent to propose execution policy amendments (suggest adding commands to the trusted list). |
| `steer` | ON | Enable immediate submit on Enter key press. Without this, Enter adds a newline. |
| `collaboration_modes` | ON | Enable plan/default collaboration modes. The agent can switch between planning and executing. |
| `personality` | ON | Enable personality selection. Choose how the agent communicates. |
| `enable_request_compression` | ON | Use zstd compression for API requests. Reduces bandwidth. |
| `skill_mcp_dependency_install` | ON | Auto-install MCP dependencies required by skills. |
| `remote_models` | ON | Enable remote model listing in the model picker. |
| `powershell_utf8` | ON (Windows) | Force UTF-8 encoding on Windows PowerShell. |

### Experimental (Try at Your Own Risk)

| Flag | Default | Description |
|------|---------|-------------|
| `collab` | OFF | Enable sub-agent collaboration. The agent can spawn child agents for parallel work. |
| `apps` | OFF | Enable ChatGPT app integrations. Connect to ChatGPT-hosted tools. |
| `memory_tool` | OFF | Enable thread memory persistence via SQLite. The agent remembers across sessions. |
| `shell_snapshot` | OFF | Enable shell environment snapshotting. Captures and restores shell state between commands. |
| `use_linux_sandbox_bwrap` | OFF | Use bubblewrap (bwrap) instead of Landlock for Linux sandboxing. |
| `experimental_windows_sandbox` | OFF | Enable experimental Windows sandbox support. |
| `elevated_windows_sandbox` | OFF | Enable elevated (admin) Windows sandbox. |
| `sqlite` | OFF | Enable SQLite for rollout metadata persistence. |
| `child_agents_md` | OFF | Enable AGENTS.md guidance for child agents. |
| `responses_websockets` | OFF | Use WebSocket transport for the Responses API. |
| `skill_env_var_dependency_prompt` | OFF | Prompt for required environment variables when loading skills. |

### Deprecated

| Flag | Status | Replaced By |
|------|--------|-------------|
| `web_search_request` | Deprecated | `web_search` config option |
| `web_search_cached` | Deprecated | `web_search` config option |
| `undo` | Disabled | Ghost commits (not actively developed) |

---

## How to Toggle Features

### CLI (Per-Session)
```bash
codex --enable collab "spawn agents to work on this"
codex --disable unified_exec "use legacy shell"
```

### Config (Persistent)
```toml
# In ~/.codex/config.toml
[features]
collab = true
memory_tool = true
unified_exec = false
```

### Codex Features Command (Persistent)
```bash
codex features list              # Show all features and their status
codex features enable collab     # Permanently enable
codex features disable collab    # Permanently disable
```

---

## For Building Your Own

Feature flags are useful even in small projects:

```python
FEATURES = {
    "streaming": True,           # Show text as it arrives
    "approval_required": True,   # Ask before running commands
    "file_search": True,         # @file autocomplete
    "web_search": False,         # Web search tool
    "multi_agent": False,        # Spawn sub-agents
}

def is_enabled(feature):
    return FEATURES.get(feature, False)

# Usage
if is_enabled("approval_required"):
    if not get_user_approval(command):
        return "Denied"
```

---

**Previous:** [Config System →](./config-system.md) | **Next:** [Session Management →](./session-management.md)
