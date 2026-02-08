# ACP: IDE Integration

> **What is this?** How the Agent Client Protocol (ACP) enables code editors like Zed and JetBrains to communicate with Kimi CLI as an embedded AI assistant.

---

## What Is ACP?

ACP (Agent Client Protocol --- see [Glossary](../GLOSSARY.md)) is an open standard for connecting code editors to AI coding agents. Instead of each editor building its own AI integration, they speak ACP to any supporting agent.

**Source:** `src/kimi_cli/acp/`

## How It Works

```
┌──────────────┐     stdin/stdout      ┌──────────────┐
│  Code Editor  │ ◄──── ACP ─────────► │  Kimi CLI    │
│  (Zed, IDEA)  │   (JSON messages)    │  (subprocess) │
└──────────────┘                       └──────────────┘
```

1. The editor launches Kimi CLI as a subprocess
2. Communication happens over stdin/stdout using ACP messages
3. The editor sends user prompts and receives streaming responses
4. Tool approvals can be handled by the editor's UI

## ACP Implementation

```
src/kimi_cli/acp/
├── server.py      # ACP protocol server (handles messages)
├── session.py     # Per-session state management
├── tools.py       # Converts Kimi tools to ACP format
├── convert.py     # Message format conversion
├── kaos.py        # File operations adapted for ACP
├── mcp.py         # MCP integration for ACP
└── types.py       # ACP-specific type definitions
```

## Key Concepts

### The Agent as a Subprocess
The editor spawns the CLI process and communicates via pipes. This is simpler than HTTP/WebSocket and works offline.

### Tool Conversion
Kimi's internal tool definitions are converted to ACP's tool format so the editor knows what capabilities the agent has.

### Approval Routing
When a tool needs approval, the request is sent via ACP to the editor, which shows its own approval UI. The response flows back to the agent.

## Why This Matters for Building Your Own

IDE integration is a differentiator for agentic CLIs:

1. **ACP is the emerging standard** --- Supporting it makes your agent compatible with multiple editors
2. **Subprocess model is simple** --- No need for a separate server
3. **stdio is universal** --- Works on every platform
4. **Start with terminal** --- Add ACP when you want editor integration

---

**Next:** [02_wire_jsonrpc_protocol.md](./02_wire_jsonrpc_protocol.md) --- The JSON-RPC protocol for external clients
