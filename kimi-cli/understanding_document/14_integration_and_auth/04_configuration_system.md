# Configuration System

> **What is this?** How the TOML configuration file works, how agent specs support inheritance, and how everything is wired together during startup.

---

## Configuration File

**Source:** `src/kimi_cli/config.py`

The main configuration is stored in TOML format:

```
~/.config/kimi-code/config.toml    (or platform-appropriate config dir)
```

### Example Configuration

```toml
default_model = "kimi-k2-turbo-preview"
default_thinking = "off"
default_yolo = false

[providers.openai]
api_key_env = "OPENAI_API_KEY"
base_url = "https://api.openai.com/v1"

[providers.anthropic]
api_key_env = "ANTHROPIC_API_KEY"

[models.gpt-4o]
provider = "openai"
model = "gpt-4o"

[models.claude-sonnet]
provider = "anthropic"
model = "claude-sonnet-4-20250514"

[loop_control]
max_steps_per_turn = 50
max_retries_per_step = 3
max_ralph_iterations = 0
reserved_context_size = 8192

[mcp.client]
tool_call_timeout_ms = 30000
```

### Configuration Sections

| Section | Purpose |
|---------|---------|
| Top-level | Default model, thinking mode, YOLO mode |
| `[providers.*]` | LLM provider API keys and base URLs |
| `[models.*]` | Model definitions (map names to providers) |
| `[loop_control]` | Agent loop limits and retry settings |
| `[mcp.client]` | MCP tool timeout settings |

## Agent Specs

**Source:** `src/kimi_cli/agentspec.py`

Agent specifications are YAML files that declare an agent's identity:

```yaml
name: kimi
system_prompt: system.md
system_prompt_args:
  ROLE_ADDITIONAL: ""
tools:
  - "kimi_cli.tools.file:ReadFile"
  - "kimi_cli.tools.file:WriteFile"
  - "kimi_cli.tools.file:StrReplaceFile"
  - "kimi_cli.tools.file:Glob"
  - "kimi_cli.tools.file:Grep"
  - "kimi_cli.tools.shell:Shell"
  - "kimi_cli.tools.web:SearchWeb"
  - "kimi_cli.tools.web:FetchURL"
  - "kimi_cli.tools.multiagent:Task"
  - "kimi_cli.tools.think:Think"
  - "kimi_cli.tools.todo:TodoWrite"
  - "kimi_cli.tools.dmail:SendDMail"
subagents: {}
```

### Agent Spec Inheritance

Child specs can extend parent specs:

```yaml
# agents/specialized/agent.yaml
extend: "default"                    # Inherit from default agent
system_prompt_args:
  ROLE_ADDITIONAL: "Focus on Python debugging."
exclude_tools:
  - "kimi_cli.tools.web:SearchWeb"  # Remove web search
```

How inheritance works:
- **system_prompt_args** --- Merges with parent (child overrides)
- **tools** --- Inherited from parent, plus any additions
- **exclude_tools** --- Removes specific tools from the inherited set
- **subagents** --- Inherited from parent

## The Startup Wiring

Everything comes together in `KimiCLI.create()` (in `src/kimi_cli/app.py`):

```
1. Load TOML config
    │
2. Apply CLI flag overrides (--model, --yolo, etc.)
    │
3. Create OAuthManager
    │
4. Resolve LLM (find provider, create ChatProvider)
    │
5. Create Runtime:
    │  ├── Config, OAuth, LLM, Session
    │  ├── BuiltinSystemPromptArgs (datetime, workdir, directory listing)
    │  ├── DenwaRenji, Approval, LaborMarket
    │  └── Discover skills
    │
6. Load agent spec:
    │  ├── Parse YAML (with inheritance)
    │  ├── Render system prompt (Jinja2 template)
    │  ├── Load subagents (recursive)
    │  └── Load tools (importlib + dependency injection)
    │
7. Create Context from session's context.jsonl
    │  └── Restore history if resuming
    │
8. Create KimiSoul(agent, context)
    │
9. Return KimiCLI instance
```

## CLI Flag Override Precedence

```
Lowest priority ──────────────────── Highest priority
  TOML config → Environment vars → CLI flags
```

For example:
- `config.toml` sets `default_model = "kimi-k2"`
- Environment sets nothing
- CLI uses `--model gpt-4o`
- Result: `gpt-4o` is used

## Metadata System

**Source:** `src/kimi_cli/metadata.py`

A JSON file (`~/.local/share/kimi-code/kimi.json`) tracks:
- All known working directories
- Each directory's sessions path
- The last used session ID per directory

This enables the `--continue` flag to resume the most recent session.

## Why This Matters for Building Your Own

Configuration design choices:

1. **TOML for config** --- Human-readable, well-supported, good for hierarchical settings
2. **YAML for agent specs** --- Natural for declarative agent definitions
3. **Inheritance for agent specs** --- Enables specialized agents without duplication
4. **CLI flags override config** --- Standard practice, enables experimentation
5. **Metadata for state** --- A small JSON file tracks session state across restarts

---

**Next:** [../15_build_your_own/01_minimum_viable_agent.md](../15_build_your_own/01_minimum_viable_agent.md) --- Build a working agent in 70 lines
