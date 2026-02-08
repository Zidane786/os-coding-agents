# 08 — Configuration

**What's in this folder:** All the knobs you can turn — config files, feature flags, profiles, environment variables, and session management. Understanding configuration reveals every feature the system supports.

**Read this if:** You want to see the full feature surface of Codex CLI, or plan what configuration options your own CLI should support.

---

## Files

| File | What You'll Learn |
|------|------------------|
| [config-system.md](./config-system.md) | The config.toml structure, all configuration sections, profiles, environment variables, and the config priority chain (CLI > config > env > defaults) |
| [feature-flags.md](./feature-flags.md) | All 26+ feature toggles — what each one controls, default values, how to enable/disable, and which features are stable vs experimental |
| [session-management.md](./session-management.md) | How sessions persist to disk, how resume and fork work, the state database (SQLite), and history file format |

---

## Key Takeaways

- Configuration lives at `~/.codex/config.toml` (TOML format)
- **Profiles** let you have different configs for different contexts (work, personal, etc.)
- **Feature flags** control experimental features — you can toggle them via CLI or config
- **Session persistence** uses JSONL files for history and SQLite for metadata
- Config priority: CLI flags > config file > environment variables > defaults

---

**Previous:** [07 — MCP Integration →](../07-mcp-integration/INDEX.md) | **Next:** [09 — Build Your Own →](../09-build-your-own/INDEX.md)
