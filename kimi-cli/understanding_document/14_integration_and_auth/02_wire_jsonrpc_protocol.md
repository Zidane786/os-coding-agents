# Wire JSON-RPC Protocol

> **What is this?** How external clients (IDEs, scripts, custom tools) communicate with the agent using JSON-RPC 2.0 over stdio, enabling programmatic control.

---

## What Is This?

The Wire JSON-RPC protocol lets external programs control the agent programmatically. Activated with `kimi --wire`, it turns the CLI into a JSON-RPC 2.0 server that communicates over stdin/stdout.

**Source:** `src/kimi_cli/wire/server.py` (~544 lines), `src/kimi_cli/wire/jsonrpc.py` (~202 lines)

## The Protocol

### Format
Newline-delimited JSON (NDJSON --- see [Glossary](../GLOSSARY.md)) over stdin/stdout:

```
→ Client sends: {"jsonrpc": "2.0", "method": "prompt", "params": {"text": "Fix bug"}, "id": 1}
← Server sends: {"jsonrpc": "2.0", "method": "event", "params": {"type": "TextPart", ...}}
← Server sends: {"jsonrpc": "2.0", "method": "event", "params": {"type": "ToolCall", ...}}
← Server sends: {"jsonrpc": "2.0", "result": "ok", "id": 1}
```

### Client → Server Methods

| Method | Purpose | Parameters |
|--------|---------|-----------|
| `initialize` | Handshake, register external tools | `{tools: [...], client_info: {...}}` |
| `prompt` | Send a user message | `{text: "...", content_parts: [...]}` |
| `cancel` | Cancel the current turn | `{}` |
| `approval_response` | Respond to an approval request | `{request_id: "...", response: "approve"}` |
| `tool_result` | Return result for external tool call | `{tool_call_id: "...", result: {...}}` |

### Server → Client Notifications

| Method | Purpose | Payload |
|--------|---------|---------|
| `event` | Stream Wire events | `{type: "TextPart", payload: {...}}` |
| `request` | Approval or tool call request | `{type: "ApprovalRequest", payload: {...}}` |

## External Tool Registration

During `initialize`, the client can register tools that the agent can call. The agent sees these as regular tools:

```json
{
    "method": "initialize",
    "params": {
        "tools": [
            {
                "name": "run_tests",
                "description": "Run the project's test suite",
                "parameters": {
                    "type": "object",
                    "properties": {
                        "filter": {"type": "string"}
                    }
                }
            }
        ]
    }
}
```

When the agent calls `run_tests`, the request is routed to the client (via `ToolCallRequest`), the client executes it, and sends the result back.

## Typical Session Flow

```
1. Client spawns: kimi --wire
2. Client sends: initialize (register tools)
3. Server sends: initialize response (agent info)
4. Client sends: prompt (user message)
5. Server streams: events (TextPart, ToolCall, ToolResult, ...)
6. Server sends: request (ApprovalRequest)
7. Client sends: approval_response (approve)
8. Server streams: more events
9. Server sends: prompt response (turn complete)
10. Client sends: prompt (next message) or cancel
```

## Why This Matters for Building Your Own

The JSON-RPC Wire protocol enables:

1. **IDE integration** --- Editors can control the agent programmatically
2. **Scripting** --- Automate agent interactions from scripts
3. **Custom UIs** --- Build any frontend that speaks JSON-RPC
4. **External tools** --- Let the client provide tools the agent can call

Start with terminal only. Add JSON-RPC when you need programmatic access.

---

**Next:** [03_oauth_authentication.md](./03_oauth_authentication.md) --- How authentication works
