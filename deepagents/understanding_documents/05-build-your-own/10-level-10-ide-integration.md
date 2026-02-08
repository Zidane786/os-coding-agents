# Level 10: IDE Integration

> Prerequisite: [Level 9: Codebase Indexing](09-level-9-codebase-indexing.md)
>
> Next: [Level 11: Advanced Features](11-level-11-advanced-features.md)

---

## Goal

Connect your agentic CLI to code editors -- VS Code, Zed, Neovim -- so the
agent gains access to file context, selections, diagnostics, and can provide
real-time assistance within the editor. By the end of this level, your agent
runs as a backend that editors can communicate with.

---

## Why IDE Integration?

A CLI agent is powerful on its own, but editors have context that is expensive
to reconstruct:

- **Current file and cursor position**: The editor knows exactly what the
  developer is looking at.
- **Selection**: The developer can highlight a block of code and say "refactor
  this."
- **Diagnostics**: The editor's language server knows about type errors,
  lint warnings, and unused imports.
- **Open files**: The set of files the developer has open hints at what they
  are working on.

By connecting to the editor, the agent gets all of this for free, instead of
having to ask "which file are you looking at?" and "what error are you
seeing?"

---

## Communication Protocols

There are three main ways an editor can talk to your agent process:

### 1. stdio (stdin/stdout)

The simplest and most widely supported approach. The editor launches your
agent as a child process and communicates by writing to its stdin and reading
from its stdout.

```
Editor                          Agent Process
  |                                  |
  |-- write to stdin (request) ----> |
  |                                  | (processes request)
  |<--- read from stdout (response) -|
  |                                  |
```

**Pros:**
- No network configuration, ports, or firewalls
- Works on any OS
- Used by LSP (Language Server Protocol), ACP (Agent Client Protocol), and
  many other editor protocols

**Cons:**
- Only works locally (editor and agent on same machine)
- Must be careful not to mix agent output with protocol messages on stdout

### 2. HTTP/WebSocket

The agent runs as a local HTTP server. The editor connects as a client.

```
Editor (HTTP client)            Agent (HTTP server on localhost:8080)
  |                                  |
  |-- POST /prompt (request) ------> |
  |                                  | (processes, streams response)
  |<--- SSE stream (response) -------|
  |                                  |
```

**Pros:**
- Supports remote agents (agent on a server, editor on local machine)
- Web-based editors (VS Code for Web, Codespaces) can use this
- Streaming via Server-Sent Events or WebSocket

**Cons:**
- More setup (port management, CORS, auth)
- Overkill for local-only use cases

### 3. Named Pipes / Unix Sockets

A middle ground: local IPC without network overhead.

**Pros:** Fast, no port conflicts.
**Cons:** OS-specific, less tooling support.

---

## ACP: Agent Client Protocol

ACP is a stdio-based protocol specifically designed for connecting editors
to AI agents. It is used by Zed and supported by Deep Agents.

### How ACP Works

ACP defines a set of JSON-RPC-style operations over stdio:

```
1. initialize     -- Editor and agent exchange capabilities
2. new_session    -- Start a new conversation
3. prompt         -- Send a user message, receive streaming response
4. set_session_mode -- Switch between "auto" and "ask_before_edits" modes
```

### The Initialize Handshake

When the editor launches the agent, they exchange capabilities:

```json
// Editor -> Agent
{
  "method": "initialize",
  "params": {
    "client": { "name": "Zed", "version": "0.150.0" },
    "capabilities": {
      "prompt": { "streaming": true },
      "sessions": true
    }
  }
}

// Agent -> Editor
{
  "result": {
    "agent": { "name": "deep-agents", "version": "1.0.0" },
    "capabilities": {
      "prompt": {
        "streaming": true,
        "tool_calls": true,
        "edit_operations": true
      }
    }
  }
}
```

### Streaming Responses

ACP supports streaming so the editor can show the agent's work in real time:

```json
// Stream events (Agent -> Editor)
{"type": "text", "content": "I'll fix the null check..."}
{"type": "tool_call_start", "id": "tc_1", "name": "edit_file", "file": "auth.py"}
{"type": "tool_call_update", "id": "tc_1", "diff": "- if user.token:\n+ if user.token is not None:"}
{"type": "tool_call_end", "id": "tc_1", "status": "success"}
{"type": "text", "content": "Fixed. The issue was..."}
```

### Python Implementation Sketch

```python
import sys
import json

class ACPServer:
    """Minimal ACP server over stdio."""

    def __init__(self, agent):
        self.agent = agent
        self.sessions = {}

    def run(self):
        """Main loop: read from stdin, write to stdout."""
        for line in sys.stdin:
            request = json.loads(line.strip())
            method = request.get("method")

            if method == "initialize":
                self._handle_initialize(request)
            elif method == "new_session":
                self._handle_new_session(request)
            elif method == "prompt":
                self._handle_prompt(request)

    def _handle_initialize(self, request):
        response = {
            "id": request["id"],
            "result": {
                "agent": {"name": "my-agent", "version": "1.0.0"},
                "capabilities": {
                    "prompt": {"streaming": True}
                }
            }
        }
        self._send(response)

    def _handle_new_session(self, request):
        session_id = str(uuid4())
        self.sessions[session_id] = {"messages": []}
        self._send({"id": request["id"], "result": {"session_id": session_id}})

    def _handle_prompt(self, request):
        session_id = request["params"]["session_id"]
        user_message = request["params"]["content"]
        session = self.sessions[session_id]

        # Run agent and stream results
        session["messages"].append(HumanMessage(user_message))
        for event in self.agent.stream({"messages": session["messages"]}):
            self._send({"type": "stream", "data": format_event(event)})

        self._send({"id": request["id"], "result": {"status": "complete"}})

    def _send(self, data):
        sys.stdout.write(json.dumps(data) + "\n")
        sys.stdout.flush()

# Entry point
if __name__ == "__main__":
    agent = create_my_agent()
    server = ACPServer(agent)
    server.run()
```

---

## VS Code Integration

### Extension Architecture

A VS Code extension acts as the bridge between the editor and your agent:

```
VS Code
  |
  +-- Your Extension (TypeScript)
  |     |
  |     +-- Spawns agent process (stdio)
  |     +-- Sends file context, selections
  |     +-- Renders responses in sidebar/panel
  |
  +-- Agent Process (Python/Node/Go)
        |
        +-- Receives prompts with context
        +-- Executes tools, returns results
```

### Minimal Extension Scaffold

```typescript
// extension.ts
import * as vscode from "vscode";
import { spawn, ChildProcess } from "child_process";

let agentProcess: ChildProcess | null = null;

export function activate(context: vscode.ExtensionContext) {
  // Start the agent process
  agentProcess = spawn("python", ["-m", "my_agent", "--stdio"], {
    stdio: ["pipe", "pipe", "pipe"],
  });

  // Register the command
  const cmd = vscode.commands.registerCommand("myAgent.ask", async () => {
    const editor = vscode.window.activeTextEditor;
    if (!editor) return;

    // Gather editor context
    const context = {
      file: editor.document.uri.fsPath,
      selection: editor.document.getText(editor.selection),
      language: editor.document.languageId,
      diagnostics: vscode.languages.getDiagnostics(editor.document.uri),
    };

    // Get user input
    const prompt = await vscode.window.showInputBox({
      prompt: "What should the agent do?",
    });

    // Send to agent
    const request = JSON.stringify({
      method: "prompt",
      params: { content: prompt, context },
    });
    agentProcess!.stdin!.write(request + "\n");

    // Read response (simplified -- real implementation uses line buffering)
    agentProcess!.stdout!.on("data", (data) => {
      const response = JSON.parse(data.toString());
      vscode.window.showInformationMessage(response.content);
    });
  });

  context.subscriptions.push(cmd);
}
```

**Packages:** `@anthropic-ai/sdk` (for direct Anthropic API), `vscode`
(extension API)

---

## Zed Integration

Zed has native ACP support, making integration straightforward:

1. Implement the ACP server (stdio-based, as shown above)
2. Register your agent in Zed's settings:

```json
{
  "agent": {
    "providers": {
      "my-agent": {
        "command": "python",
        "args": ["-m", "my_agent", "--stdio"]
      }
    }
  }
}
```

Deep Agents has built-in ACP support in `libs/acp/`:

**Source:** `libs/acp/deepagents_acp/agent.py`

The `ACPDeepAgent` class wraps `create_deep_agent()` and exposes it via
the ACP protocol, handling initialization, session management, mode switching
(auto vs. ask-before-edits), and streaming.

---

## Neovim Integration

Neovim plugins can communicate with your agent via stdio using Lua:

```lua
-- lua/my-agent/init.lua
local M = {}

local job_id = nil

function M.setup()
  -- Start the agent process
  job_id = vim.fn.jobstart({"python", "-m", "my_agent", "--stdio"}, {
    on_stdout = function(_, data, _)
      -- Handle agent responses
      for _, line in ipairs(data) do
        if line ~= "" then
          local response = vim.fn.json_decode(line)
          M.handle_response(response)
        end
      end
    end,
    on_stderr = function(_, data, _)
      -- Log errors
      for _, line in ipairs(data) do
        if line ~= "" then vim.notify(line, vim.log.levels.ERROR) end
      end
    end,
    stdin = "pipe",
  })
end

function M.prompt(text)
  -- Send a prompt to the agent
  local editor_context = {
    file = vim.api.nvim_buf_get_name(0),
    line = vim.api.nvim_win_get_cursor(0)[1],
    selection = M.get_visual_selection(),
    filetype = vim.bo.filetype,
  }

  local request = vim.fn.json_encode({
    method = "prompt",
    params = { content = text, context = editor_context },
  })

  vim.fn.chansend(job_id, request .. "\n")
end

function M.get_visual_selection()
  local start_pos = vim.fn.getpos("'<")
  local end_pos = vim.fn.getpos("'>")
  local lines = vim.api.nvim_buf_get_lines(0, start_pos[2] - 1, end_pos[2], false)
  return table.concat(lines, "\n")
end

function M.handle_response(response)
  -- Display in a floating window or virtual text
  if response.type == "text" then
    vim.notify(response.content, vim.log.levels.INFO)
  end
end

return M
```

Usage in Neovim:
```vim
:lua require("my-agent").setup()
:lua require("my-agent").prompt("explain this function")
```

---

## Key Design Decisions

### Editor Sends Context, Agent Returns Actions

The communication should be structured:

**Editor to Agent:**
```json
{
  "method": "prompt",
  "params": {
    "content": "Fix the type error on line 42",
    "context": {
      "file": "/src/auth.py",
      "selection": "def login(user: str):",
      "diagnostics": [
        {"line": 42, "message": "Argument type 'str' is not assignable to 'User'"}
      ],
      "open_files": ["/src/auth.py", "/src/models.py"]
    }
  }
}
```

**Agent to Editor:**
```json
{
  "type": "edit",
  "file": "/src/auth.py",
  "changes": [
    {"line": 42, "old": "def login(user: str):", "new": "def login(user: User):"}
  ],
  "explanation": "Changed parameter type from str to User to match expected type."
}
```

### Streaming for Real-Time Feedback

Users expect to see the agent working in real time. Stream events as they
happen: text being generated, tool calls being made, edits being applied.
This is critical for the user experience -- a 30-second silent wait feels
broken, but 30 seconds of visible progress feels productive.

---

## Common Pitfalls

1. **Mixing stdout streams**: If your agent prints debug info to stdout, it
   corrupts the protocol messages. Use stderr for logging, stdout only for
   protocol messages.
2. **Blocking on stdin**: The agent must handle stdio asynchronously.
   A blocking read on stdin freezes the agent if the editor pauses.
3. **Large payloads**: File contents in context can be huge. Set size limits
   and truncate appropriately.
4. **Platform differences**: stdio line endings differ across OSes. Always
   use `\n` and handle `\r\n` gracefully.

---

## What You Learned

- IDE integration gives the agent free context (files, selections, diagnostics)
- stdio is the simplest and most portable communication protocol
- ACP (Agent Client Protocol) is a stdio-based standard for agent-editor
  communication, supported by Zed and Deep Agents
- VS Code extensions spawn the agent as a subprocess and bridge the APIs
- Neovim uses `vim.fn.jobstart()` for subprocess communication
- Always stream responses for real-time user feedback

---

> Next: [Level 11: Advanced Features](11-level-11-advanced-features.md) -- Production-quality finishing touches.
