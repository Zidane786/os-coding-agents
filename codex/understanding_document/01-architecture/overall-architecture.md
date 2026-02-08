# Overall Architecture

## The Big Picture

Codex CLI has a layered architecture. Each layer depends only on the layers below it.

```
┌──────────────────────────────────────────────────────────────┐
│  LAYER 5: INTERFACES (how users interact)                    │
│  ┌──────────┐  ┌──────────┐  ┌─────────────┐  ┌──────────┐ │
│  │   TUI    │  │ Headless │  │ App Server  │  │MCP Server│ │
│  │(codex-tui│  │(codex-   │  │(codex-app-  │  │(codex-   │ │
│  │  ratatui)│  │  exec)   │  │  server)    │  │mcp-server│ │
│  └────┬─────┘  └────┬─────┘  └──────┬──────┘  └────┬─────┘ │
├───────┼──────────────┼───────────────┼──────────────┼────────┤
│  LAYER 4: CLI DISPATCHER                                     │
│  ┌───────────────────────────────────────────────────────┐   │
│  │  codex-cli (Clap-based, routes to the right interface)│   │
│  └───────────────────────┬───────────────────────────────┘   │
├──────────────────────────┼───────────────────────────────────┤
│  LAYER 3: CORE (the brain)                                   │
│  ┌───────────────────────▼───────────────────────────────┐   │
│  │  codex-core                                           │   │
│  │  ┌─────────────┐ ┌───────────┐ ┌──────────────────┐  │   │
│  │  │ Agent Loop  │ │ LLM Client│ │ Tool System      │  │   │
│  │  │ (codex.rs)  │ │(client.rs)│ │(tools/)          │  │   │
│  │  └─────────────┘ └───────────┘ └──────────────────┘  │   │
│  │  ┌─────────────┐ ┌───────────┐ ┌──────────────────┐  │   │
│  │  │ Sandboxing  │ │ Config    │ │ Session/State    │  │   │
│  │  │(seatbelt.rs)│ │(config/)  │ │(state_db.rs)     │  │   │
│  │  └─────────────┘ └───────────┘ └──────────────────┘  │   │
│  └───────────────────────────────────────────────────────┘   │
├──────────────────────────────────────────────────────────────┤
│  LAYER 2: SUPPORTING CRATES                                  │
│  ┌────────────┐ ┌─────────────┐ ┌─────────────┐             │
│  │apply-patch │ │ exec-server │ │ file-search │   ...more   │
│  │(diff engine│ │(shell MCP)  │ │(search tool)│             │
│  └────────────┘ └─────────────┘ └─────────────┘             │
├──────────────────────────────────────────────────────────────┤
│  LAYER 1: UTILITIES                                          │
│  ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐ ┌──────┐          │
│  │ path  │ │ cache │ │ image │ │  pty  │ │string│  ...more  │
│  └───────┘ └───────┘ └───────┘ └───────┘ └──────┘          │
├──────────────────────────────────────────────────────────────┤
│  LAYER 0: EXTERNAL DEPENDENCIES                              │
│  Tokio, Ratatui, Crossterm, Clap, diffy, serde, reqwest...  │
└──────────────────────────────────────────────────────────────┘
```

---

## Data Flow: What Happens on Each User Message

```
User types "fix the bug in main.rs"
         │
         ▼
    ┌─────────┐
    │   TUI   │  Captures input, sends to core
    └────┬────┘
         │
         ▼
    ┌─────────┐
    │  Core   │  Agent loop begins
    │         │
    │  1. Build prompt (history + tools + user message)
    │  2. Send to LLM via client
    │         │
    │         ▼
    │  ┌───────────┐
    │  │LLM Client │──→ OpenAI API (cloud) or Ollama (local)
    │  └───────────┘
    │         │
    │         ▼
    │  3. Receive streaming response
    │  4. Model says: "I need to read main.rs"
    │         │
    │         ▼
    │  ┌───────────┐
    │  │Tool System│  read_file("main.rs")
    │  └───────────┘
    │         │
    │         ▼
    │  5. Tool result goes back into prompt
    │  6. Send to LLM again
    │  7. Model says: "Here's the fix" + apply_patch(...)
    │         │
    │         ▼
    │  ┌───────────┐
    │  │ Approval  │  "Apply this diff? [y/n]"
    │  └───────────┘
    │         │
    │         ▼
    │  ┌───────────┐
    │  │ Sandbox   │  Apply patch within allowed directories
    │  └───────────┘
    │         │
    │         ▼
    │  8. Result: "File updated successfully"
    │  9. Model says: "Done! I fixed the null check on line 42"
    │         │
    └────┬────┘
         │
         ▼
    ┌─────────┐
    │   TUI   │  Displays agent response with diff
    └─────────┘
```

---

## The Four Interfaces

Codex CLI produces multiple binaries from the same core:

### 1. Interactive TUI (`codex`)
- Full-screen terminal interface
- Real-time streaming text
- Diff display, approval overlays, file search
- **When to use:** Day-to-day coding assistance

### 2. Headless CLI (`codex exec`)
- No UI, just stdin/stdout
- Single prompt in, result out
- Good for scripting and CI/CD
- **When to use:** Automation, pipelines

### 3. App Server (`codex-app-server`)
- JSON-RPC 2.0 server
- Communicates via stdio or WebSocket
- Powers IDE extensions (VS Code, Cursor, Windsurf)
- **When to use:** IDE integration

### 4. MCP Server (`codex-mcp-server`)
- Exposes Codex as a tool for other agents
- Other MCP-compatible agents can call Codex
- **When to use:** Multi-agent systems

---

## Key Insight for Building Your Own

You only need **Layer 3 (Core)** to build a working agent. Everything else is interface:

- **Must build:** Agent loop + LLM client + Tool system
- **Should build:** Safety layer (approvals)
- **Nice to have:** TUI, session persistence, MCP
- **Can skip initially:** Sandboxing, multi-model, IDE integration

---

**Previous:** [What is Codex CLI? →](../00-overview/what-is-codex-cli.md) | **Next:** [Monorepo Structure →](./monorepo-structure.md)
