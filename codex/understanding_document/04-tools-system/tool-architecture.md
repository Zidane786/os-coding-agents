# Tool Architecture

## What Is a "Tool"?

A tool is a capability you give to the LLM. Instead of just generating text, the LLM can say "I want to call this function with these arguments." Your code then executes that function and returns the result to the LLM.

**Without tools:** The LLM can only chat.
**With tools:** The LLM can read files, write code, run commands, search the web — anything you define.

---

## How Tools Are Defined

Each tool has three parts:

### 1. Name
A unique identifier the LLM uses to call the tool.
```
"shell", "read_file", "apply_patch", "web_search"
```

### 2. Description
Natural language explaining what the tool does. The LLM reads this to decide when to use it.
```
"Execute a shell command and return stdout/stderr"
```

### 3. Parameter Schema
A JSON Schema defining what arguments the tool accepts.
```json
{
  "type": "object",
  "properties": {
    "command": {"type": "string", "description": "The shell command to run"},
    "timeout": {"type": "integer", "description": "Timeout in seconds"}
  },
  "required": ["command"]
}
```

These three parts are sent to the LLM as part of the prompt. The LLM uses them to decide which tool to call and what arguments to pass.

---

## All Available Tools

### Core Tools (Always Available)

| Tool Name | What It Does | Code Location |
|-----------|-------------|---------------|
| `shell` / `local_shell` | Executes a shell command (legacy mode) | `core/src/tools/handlers/` |
| `exec_command` | Executes a command with PTY support (modern mode) | `core/src/unified_exec/` |
| `write_stdin` | Sends input to a running interactive command | `core/src/unified_exec/` |
| `apply_patch` | Applies a unified diff to modify files | `codex-rs/apply-patch/` |

### File Tools (Feature-Gated)

| Tool Name | What It Does | Code Location |
|-----------|-------------|---------------|
| `read_file` | Reads file contents with line range support | `core/src/tools/handlers/read_file.rs` |
| `grep_files` | Searches file contents with regex | `core/src/tools/handlers/` |
| `list_dir` | Lists directory contents | `core/src/tools/handlers/` |
| `view_image` | Sends an image to the vision model | `core/src/tools/handlers/` |

### Web Tools

| Tool Name | What It Does | Code Location |
|-----------|-------------|---------------|
| `web_search` | Searches the web for information | `core/src/tools/handlers/` |

### Agent Collaboration Tools (Feature: `collab`)

| Tool Name | What It Does | Code Location |
|-----------|-------------|---------------|
| `spawn_agent` | Creates a sub-agent for parallel work | `core/src/agent/control.rs` |
| `send_input` | Sends input to a running sub-agent | `core/src/agent/control.rs` |
| `wait` | Waits for a sub-agent to complete | `core/src/agent/control.rs` |
| `close_agent` | Shuts down a sub-agent | `core/src/agent/control.rs` |

### Planning Tools

| Tool Name | What It Does | Code Location |
|-----------|-------------|---------------|
| `update_plan` | Updates the agent's task plan | `core/src/tools/handlers/` |
| `request_user_input` | Asks the user for input during execution | `core/src/tools/handlers/` |
| `get_memory` | Accesses memory/context traces | `core/src/tools/handlers/` |

### MCP Tools (Dynamic)

| Tool Name | What It Does | Code Location |
|-----------|-------------|---------------|
| `list_mcp_resources` | Lists available MCP server resources | `core/src/tools/handlers/` |
| `read_mcp_resource` | Reads content from an MCP resource | `core/src/tools/handlers/` |
| *(dynamic)* | Any tool exposed by connected MCP servers | `codex-rs/rmcp-client/` |

---

## The Registry Pattern

**File:** `codex-rs/core/src/tools/registry.rs`

Tools follow a **registry pattern**:

```
┌─────────────────────────────────────────┐
│           Tool Registry                  │
│                                          │
│  "shell"       → ShellHandler            │
│  "read_file"   → ReadFileHandler         │
│  "apply_patch" → ApplyPatchHandler       │
│  "web_search"  → WebSearchHandler        │
│  "my_mcp_tool" → McpToolHandler          │
│  ...                                     │
└─────────────────────────────────────────┘
```

At the start of each turn, `build_specs()` constructs this registry:

1. Add built-in tools (shell, apply_patch, etc.)
2. Check feature flags — skip disabled tools
3. Query MCP servers for their tools — add dynamically
4. Check model capabilities — configure tool behavior (parallel calls, format)
5. Return the complete registry

### ToolHandler Trait

Every tool implements this interface:

```rust
trait ToolHandler: Send + Sync {
    /// Execute the tool with given arguments, return the result
    async fn run(&self, args: Value) -> ToolResult;

    /// Does this tool modify the environment? (files, processes, etc.)
    fn is_mutating(&self) -> bool;
}
```

**`is_mutating()`** is critical for safety:
- **Mutating tools** (shell, apply_patch): Serialized — only one runs at a time
- **Non-mutating tools** (read_file, grep_files): Can run in parallel

---

## How Tool Calls Flow Through the System

```
LLM output: {"tool": "apply_patch", "args": {"patch": "..."}}
                │
                ▼
        ┌───────────────┐
        │  ToolRouter    │  Looks up handler by name
        │  (router.rs)   │  Checks if mutating (acquires lock if so)
        └───────┬───────┘
                │
                ▼
        ┌───────────────┐
        │  Orchestrator  │  Approval → Sandbox → Execute → Return
        │  (orchestr.rs) │  (detailed in next document)
        └───────┬───────┘
                │
                ▼
        ┌───────────────┐
        │  Handler       │  Actually runs the tool logic
        │  (handlers/)   │  Returns output text
        └───────┬───────┘
                │
                ▼
        Tool result added to conversation
        → sent back to LLM in next sampling request
```

---

## For Building Your Own

### Minimal Python Tool Registry

```python
import json
import subprocess

# Tool definitions (sent to LLM)
TOOL_SPECS = [
    {
        "type": "function",
        "function": {
            "name": "shell",
            "description": "Execute a shell command",
            "parameters": {
                "type": "object",
                "properties": {
                    "command": {"type": "string", "description": "Command to run"}
                },
                "required": ["command"]
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "read_file",
            "description": "Read a file's contents",
            "parameters": {
                "type": "object",
                "properties": {
                    "path": {"type": "string", "description": "File path"}
                },
                "required": ["path"]
            }
        }
    },
]

# Tool handlers (executed locally)
def handle_shell(args):
    result = subprocess.run(args["command"], shell=True, capture_output=True, text=True, timeout=30)
    return f"Exit code: {result.returncode}\nStdout: {result.stdout}\nStderr: {result.stderr}"

def handle_read_file(args):
    with open(args["path"]) as f:
        return f.read()

TOOL_HANDLERS = {
    "shell": handle_shell,
    "read_file": handle_read_file,
}

def execute_tool(name, arguments_json):
    args = json.loads(arguments_json)
    handler = TOOL_HANDLERS.get(name)
    if not handler:
        return f"Unknown tool: {name}"
    try:
        return handler(args)
    except Exception as e:
        return f"Error: {e}"
```

---

**Previous:** [Multi-Model Support →](../03-llm-client/multi-model-support.md) | **Next:** [Tool Registry & Orchestrator →](./tool-registry-and-orchestrator.md)
