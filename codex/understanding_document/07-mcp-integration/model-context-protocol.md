# Model Context Protocol (MCP)

## What Is MCP?

MCP (Model Context Protocol) is an open standard that lets AI agents connect to external tool servers. Think of it like USB for AI tools — a standard plug that lets you connect any tool to any agent.

**Note:** There is no "ACP" in this project. If you heard "ACP," it's likely MCP.

---

## Why MCP Exists

Without MCP, if you want your agent to query a database, you'd have to:
1. Write a custom tool handler in Rust
2. Rebuild the entire binary
3. Hardcode the connection details

With MCP, you:
1. Run a separate MCP server that wraps the database
2. Point Codex at it in config.toml
3. The agent can now query the database

**The tool appears alongside built-in tools.** The LLM doesn't know whether a tool is built-in or from MCP.

---

## Codex as MCP Client (Using External Tools)

**File:** `codex-rs/rmcp-client/`

Codex can connect to MCP servers to gain new tools:

### Configuration

In `~/.codex/config.toml`:

```toml
# Stdio transport — Codex spawns the server as a child process
[mcp_servers.my-database]
command = "/path/to/database-mcp-server"
args = ["--db", "postgres://localhost/mydb"]
env = { "DB_PASSWORD" = "secret" }
enabled = true
startup_timeout_sec = 30
tool_timeout_sec = 60

# HTTP transport — Codex connects to an already-running server
[mcp_servers.my-api]
url = "http://localhost:3000/mcp"
enabled = true

# Tool filtering
[mcp_servers.my-tools]
command = "/path/to/tools-server"
enabled_tools = ["search", "create"]    # Only use these tools
disabled_tools = ["delete"]              # Never use this tool
```

### Configuration Fields

| Field | Type | Description |
|-------|------|-------------|
| `command` | string | Path to MCP server binary (stdio transport) |
| `args` | string[] | Command-line arguments for the server |
| `env` | object | Environment variables to set |
| `url` | string | URL of the server (HTTP transport) |
| `enabled` | bool | Whether this server is active |
| `required` | bool | If true, Codex fails to start if this server can't connect |
| `startup_timeout_sec` | int | How long to wait for server initialization (default: 30) |
| `tool_timeout_sec` | int | How long a tool call can take (default: 60) |
| `enabled_tools` | string[] | Whitelist — only use these tools |
| `disabled_tools` | string[] | Blacklist — never use these tools |
| `scopes` | string[] | OAuth scopes for authenticated servers |
| `cwd` | string | Working directory for the server process |

### Transport Protocols

**Stdio:** Codex spawns the MCP server as a child process and communicates via stdin/stdout.
```
Codex ──stdin──→ MCP Server
Codex ←─stdout── MCP Server
```

**HTTP (Streamable):** Codex connects to a running server via HTTP.
```
Codex ──HTTP POST──→ MCP Server (http://localhost:3000/mcp)
Codex ←──Response──── MCP Server
```

### How Tools Are Discovered

At the start of each turn:
1. Codex queries each configured MCP server: "What tools do you have?"
2. Each server responds with tool specs (name, description, parameter schema)
3. These tools are merged with built-in tools
4. The combined list is sent to the LLM

```
MCP Server responds:
{
  "tools": [
    {
      "name": "query_database",
      "description": "Run a SQL query against the database",
      "inputSchema": {
        "type": "object",
        "properties": {
          "sql": {"type": "string", "description": "The SQL query"}
        },
        "required": ["sql"]
      }
    }
  ]
}
```

### How Tool Calls Are Executed

When the LLM calls an MCP tool:
1. Codex identifies it as an MCP tool (not built-in)
2. Routes the call to the appropriate MCP server
3. MCP server executes the tool and returns the result
4. Result is added to conversation history

```
LLM: call query_database(sql="SELECT * FROM users LIMIT 5")
  │
  ▼
Codex routes to "my-database" MCP server
  │
  ▼
MCP server executes SQL query
  │
  ▼
Returns: "id | name | email\n1 | Alice | alice@..."
  │
  ▼
Result added to conversation → LLM sees the data
```

---

## Codex as MCP Server (Being Used by Other Agents)

**File:** `codex-rs/mcp-server/`

Codex can also expose itself as an MCP server. This means other MCP-compatible agents can use Codex as a tool.

```bash
# Run Codex as an MCP server
codex mcp-server
```

Other agents can then connect and use Codex for coding tasks.

---

## Shell Tool MCP Server

**File:** `codex-rs/exec-server/`

A specialized MCP server that provides shell execution with sandboxing:

```bash
# Run the shell tool MCP server
codex-exec-mcp-server
```

This server:
- Accepts shell commands via MCP protocol
- Runs them in a sandbox
- Intercepts `execve()` system calls for security
- Returns output via MCP

---

## Built-In MCP Tools

These tools let the agent interact with MCP servers dynamically:

| Tool | Description |
|------|-------------|
| `list_mcp_resources` | Ask an MCP server what resources it has available |
| `read_mcp_resource` | Read the content of a specific MCP resource |

---

## For Building Your Own

### Do You Need MCP?

**For a first version: No.** Hardcode your tools. MCP is for extensibility — add it when you want users to plug in their own tools.

**For a showcase project: Maybe.** Supporting MCP shows you understand agent extensibility patterns.

### Simple MCP Client (Python)

```python
import subprocess
import json

class McpClient:
    def __init__(self, command):
        """Start an MCP server as a child process."""
        self.process = subprocess.Popen(
            command,
            stdin=subprocess.PIPE,
            stdout=subprocess.PIPE,
            text=True,
        )
        # Initialize
        self._send({"jsonrpc": "2.0", "method": "initialize", "id": 1})
        self._recv()  # Read response

    def list_tools(self):
        """Get available tools from the server."""
        self._send({"jsonrpc": "2.0", "method": "tools/list", "id": 2})
        response = self._recv()
        return response.get("result", {}).get("tools", [])

    def call_tool(self, name, arguments):
        """Call a tool on the server."""
        self._send({
            "jsonrpc": "2.0",
            "method": "tools/call",
            "params": {"name": name, "arguments": arguments},
            "id": 3,
        })
        response = self._recv()
        return response.get("result", {})

    def _send(self, message):
        data = json.dumps(message)
        self.process.stdin.write(f"Content-Length: {len(data)}\r\n\r\n{data}")
        self.process.stdin.flush()

    def _recv(self):
        # Read Content-Length header
        header = self.process.stdout.readline()
        length = int(header.split(":")[1].strip())
        self.process.stdout.readline()  # Empty line
        data = self.process.stdout.read(length)
        return json.loads(data)
```

---

**Previous:** [Diff Display →](../06-terminal-ui/diff-display.md) | **Next:** [Config System →](../08-configuration/config-system.md)
