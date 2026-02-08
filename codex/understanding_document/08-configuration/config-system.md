# Config System

## Config File Location

```
~/.codex/config.toml
```

The config file uses TOML format (like Cargo.toml, pyproject.toml).

---

## Config File Structure

```toml
# ─── Model & Provider ───────────────────────────
model_provider = "openai"              # Default provider
oss_provider = "ollama"                # OSS provider choice

[model_providers.azure]
name = "Azure OpenAI"
base_url = "https://my.azure.com/..."
env_key = "AZURE_API_KEY"
wire_api = "responses"

# ─── Safety ─────────────────────────────────────
sandbox_mode = "workspace-write"       # ReadOnly | WorkspaceWrite | DangerFullAccess
approval_policy = "on-request"         # untrusted | on-request | on-failure | never
execution_policy_file = "~/.codex/exec-policy.toml"

# ─── Features ───────────────────────────────────
[features]
unified_exec = true
collab = false
memory_tool = false
web_search = true

# ─── MCP Servers ────────────────────────────────
[mcp_servers.my-tool]
command = "/path/to/mcp-server"
enabled = true
tool_timeout_sec = 60

# ─── Appearance ─────────────────────────────────
alt_screen_mode = "auto"               # Always | Never | Auto
personality = "default"                # Agent personality

# ─── Context ────────────────────────────────────
[truncation_policy]
mode = "tokens"                        # "tokens" or "bytes"
limit = 8000

# ─── Notifications ──────────────────────────────
[notify]
command = "notify-send 'Codex' 'Task complete'"

# ─── Profiles ───────────────────────────────────
[[profile]]
name = "work"
model_provider = "azure"
sandbox_mode = "workspace-write"

[[profile]]
name = "local"
oss_provider = "ollama"
sandbox_mode = "full-access"
```

---

## Configuration Sections Explained

### Model & Provider
- `model_provider` — Which LLM provider to use by default
- `oss_provider` — Which local provider for `--oss` mode
- `[model_providers.X]` — Define custom providers

### Safety
- `sandbox_mode` — OS-level execution restrictions
- `approval_policy` — When to ask user for approval
- `execution_policy_file` — Path to custom command whitelist/blacklist

### Features
- `[features]` — Toggle experimental features on/off
- Each feature is a simple `feature_name = true/false`

### MCP Servers
- `[mcp_servers.X]` — Define external tool servers
- Each server gets its own section with command, args, timeouts

### Appearance
- `alt_screen_mode` — Full screen takeover mode
- `personality` — Adjust the agent's communication style

### Context Management
- `[truncation_policy]` — How to handle long conversations
- Controls when and how messages are truncated

### Profiles
- `[[profile]]` — Named configuration sets
- Switch between profiles with `codex -p work` or `codex -p local`

---

## Config Priority Chain

```
CLI flags (highest priority)
    │
    ▼
Config file (~/.codex/config.toml)
    │
    ▼
Environment variables (OPENAI_API_KEY, CODEX_OSS_PORT, etc.)
    │
    ▼
Defaults (lowest priority)
```

Example:
```bash
# Config says sandbox_mode = "workspace-write"
# CLI overrides it:
codex --sandbox full-access "deploy"
# → full-access is used (CLI wins)
```

---

## CLI Config Overrides

```bash
# Override any config key from the command line
codex -c sandbox_mode=full-access
codex -c model_provider=azure
codex -c features.collab=true
```

---

## Environment Variables

| Variable | Purpose |
|----------|---------|
| `OPENAI_API_KEY` | OpenAI API authentication |
| `OPENAI_ORGANIZATION` | OpenAI organization ID |
| `OPENAI_PROJECT` | OpenAI project ID |
| `CODEX_OSS_BASE_URL` | Custom OSS provider URL |
| `CODEX_OSS_PORT` | Custom OSS provider port |
| `CODEX_HOME` | Override config directory (instead of ~/.codex) |

---

**Previous:** [Model Context Protocol →](../07-mcp-integration/model-context-protocol.md) | **Next:** [Feature Flags →](./feature-flags.md)
