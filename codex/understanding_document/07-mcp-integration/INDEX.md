# 07 — MCP Integration

**What's in this folder:** How Codex uses Model Context Protocol (MCP) to extend its capabilities with external tool servers — databases, APIs, custom tools, and more.

**Read this if:** You want to understand how to make your agent extensible with pluggable tool servers, or if you were asking about "ACP" (which is actually MCP).

---

## Files

| File | What You'll Learn |
|------|------------------|
| [model-context-protocol.md](./model-context-protocol.md) | What MCP is, how Codex acts as both an MCP client (uses external tools) and MCP server (exposes itself as a tool), configuration, transport protocols, and how to add your own MCP tools |

---

## Key Takeaways

- **MCP** (Model Context Protocol) is a standard for connecting AI agents to external tools
- Codex is both an **MCP client** (connects to external tool servers) and **MCP server** (other agents can use Codex)
- Tools from MCP servers appear alongside built-in tools — the LLM doesn't know the difference
- Configuration is in `~/.codex/config.toml` under `[mcp_servers]`
- Two transports: **stdio** (spawn a process) and **HTTP** (connect to a URL)

---

**Previous:** [06 — Terminal UI →](../06-terminal-ui/INDEX.md) | **Next:** [08 — Configuration →](../08-configuration/INDEX.md)
