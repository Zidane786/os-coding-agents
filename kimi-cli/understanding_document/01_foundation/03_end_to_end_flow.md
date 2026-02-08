# End-to-End Flow: From Startup to Response

> **What is this?** A complete walkthrough of everything that happens when you launch the CLI, type a message, and receive a response. This gives you the "big picture" before diving into individual components.

---

## Phase 1: Startup

When you run `kimi` in your terminal:

### 1. CLI Parsing (`src/kimi_cli/cli/__init__.py`)
Typer (see [Glossary](../GLOSSARY.md)) parses command-line arguments:
- `--model`: which LLM to use
- `--yolo`: enable auto-approve mode
- `--continue` / `-c`: resume last session
- `--print` / `-p`: non-interactive mode (single prompt, then exit)

### 2. Configuration Loading (`src/kimi_cli/config.py`)
The TOML configuration file is loaded, merged with CLI flags, and a `Config` object is created. This includes:
- LLM provider settings (API keys, model names)
- Loop control (max steps, retries, context size)
- MCP server configurations

### 3. Session Creation (`src/kimi_cli/session.py`)
Either a new session is created or an existing one is resumed:
- **New session:** A UUID is generated, a session directory is created under `.kimi/sessions/{id}/`, and empty `context.jsonl` and `wire.jsonl` files are initialized.
- **Resumed session:** The existing `context.jsonl` is read line-by-line to rebuild conversation history in memory.

### 4. Runtime Initialization (`src/kimi_cli/soul/agent.py` --- `Runtime.create()`)
The runtime gathers everything the agent needs:
- Detects the working directory and lists its contents
- Loads `AGENTS.md` if present (project-specific instructions)
- Discovers available skills from skill directories
- Creates the `DenwaRenji` (D-Mail handler) and `Approval` instances
- Initializes the `Environment` (detects shell, OS, etc.)

### 5. Agent Loading (`src/kimi_cli/soul/agent.py` --- `load_agent()`)
The agent specification YAML is loaded and processed:
1. **System prompt:** The markdown template is loaded and rendered with Jinja2, substituting variables like `${KIMI_WORK_DIR}`, `${KIMI_NOW}`, `${KIMI_AGENTS_MD}`
2. **Subagents:** Any fixed subagents declared in the spec are loaded recursively
3. **Tools:** Tool classes are imported via `importlib` from strings like `"kimi_cli.tools.file:ReadFile"`, with dependencies injected automatically
4. **MCP tools:** If MCP servers are configured, connections are initiated (often in the background)

### 6. Wire Initialization
The Wire (see [08_communication_layer/](../08_communication_layer/01_the_wire_pattern.md)) is set up with:
- A `BroadcastQueue` for events
- A `WireFile` for logging all events to `wire.jsonl`
- Soul-side and UI-side handles

### 7. UI Startup
The terminal UI initializes:
- Rich `Console` for formatted output
- prompt-toolkit `PromptSession` for interactive input
- Slash command autocompletion
- Key bindings (Ctrl+C for interrupt, Ctrl+E for pager, etc.)

---

## Phase 2: The REPL (Interactive Loop)

Once started, the CLI enters its main Read-Eval-Print Loop:

```
┌─────────────────────────────────────────┐
│  Display prompt: ">"                     │
│  Wait for user input                     │
│          │                               │
│          ▼                               │
│  Parse input:                            │
│  - Slash command? → Execute directly     │
│  - Regular text?  → Send to agent        │
│          │                               │
│          ▼                               │
│  Run agent turn (see Phase 3)            │
│          │                               │
│          ▼                               │
│  Display response                        │
│  Loop back to prompt                     │
└─────────────────────────────────────────┘
```

### User Input Processing
The `prompt-toolkit` prompt supports:
- **Multi-line input:** Shift+Enter for new lines
- **File mentions:** `@filename` is converted to file content
- **Slash commands:** `/help`, `/compact`, `/clear`, `/model`, skill commands
- **Fuzzy autocomplete:** Suggestions for commands and file names

---

## Phase 3: A Single Agent Turn

When a user message reaches the agent, here's the complete flow:

### Step-by-Step Sequence

```
run(user_input)
│
├── 1. Refresh OAuth tokens
├── 2. Send TurnBegin event to Wire
├── 3. Parse: is it a slash command?
│   ├── Yes → execute command directly, send TurnEnd
│   └── No  → continue to _turn()
│
└── _turn(user_message)
    │
    ├── 4. Create checkpoint in context (for D-Mail revert)
    ├── 5. Append user message to context history
    │
    └── _agent_loop()    ◄── THE CORE LOOP
        │
        ├── 6. Check: context too large?
        │   └── Yes → compact_context() (LLM summarization)
        │
        ├── 7. Create checkpoint
        │
        └── _step()      ◄── ONE LLM CALL + TOOL EXECUTION
            │
            ├── 8. Call kosong.step():
            │   ├── a. Build request: system prompt + tools + history
            │   ├── b. Stream response from LLM API
            │   ├── c. As tokens arrive:
            │   │   ├── Text → send ContentPart to Wire → UI renders
            │   │   └── Tool call → send ToolCallPart to Wire → dispatch
            │   ├── d. Tool results collected
            │   └── e. Return StepResult
            │
            ├── 9. Update token count in context
            │
            ├── 10. Await all tool results
            │   ├── Each tool may request approval → Wire → UI → user
            │   └── Results collected (or ToolRejectedError)
            │
            ├── 11. Grow context:
            │   ├── Append assistant message to history
            │   └── Append tool result messages to history
            │
            ├── 12. Check for D-Mail:
            │   └── If pending → raise BackToTheFuture → revert context
            │
            └── 13. Decision:
                ├── Tool calls present → return None (continue loop at step 6)
                ├── Tool rejected → return StepOutcome(stop_reason="tool_rejected")
                └── No tool calls → return StepOutcome(stop_reason="no_tool_calls")
                                     ▲ This exits the loop
```

### Example: "Read and fix the bug in auth.py"

1. User types: `Read and fix the bug in auth.py`
2. **Step 1:** LLM responds with tool call: `ReadFile(path="auth.py")` → file content returned → loop continues
3. **Step 2:** LLM analyzes the code, responds with: `StrReplaceFile(path="auth.py", edit={old: "...", new: "..."})` → approval requested → user approves → file edited → loop continues
4. **Step 3:** LLM responds with text: "I've fixed the bug by..." → no tool calls → loop exits
5. Final text is displayed in the terminal

---

## Phase 4: Concurrent Soul + UI

The Soul (agent) and UI run concurrently via asyncio. The function `run_soul()` orchestrates this:

```python
# Simplified from src/kimi_cli/app.py
async def run_soul():
    # These run concurrently:
    # 1. Soul processes the agent turn
    # 2. UI subscribes to Wire events and renders them in real-time

    async with wire.ui_side.subscribe() as subscription:
        # Soul sends events → Wire → UI receives and renders
        soul_task = asyncio.create_task(soul.run(user_input))
        ui_task = asyncio.create_task(ui.render(subscription))

        await asyncio.gather(soul_task, ui_task)
```

This concurrency is critical because:
- The LLM streams tokens one-by-one (they should appear immediately in the terminal)
- Tool approvals need the UI to show a dialog while the Soul waits
- Multiple tool calls can execute in parallel

---

## Complete Feature Set

Here's everything the agent can do, organized by category:

| Category | Feature | Tool/Module |
|----------|---------|-------------|
| **File Ops** | Read files | `ReadFile` |
| | Edit files (string replacement) | `StrReplaceFile` |
| | Write new files | `WriteFile` |
| | Read images/media | `ReadMedia` |
| **Search** | Find files by pattern | `Glob` |
| | Search file contents | `Grep` |
| | Search the web | `SearchWeb` |
| | Fetch web page content | `FetchURL` |
| **Execution** | Run shell commands | `Shell` |
| **Reasoning** | Extended thinking scratchpad | `Think` |
| **Organization** | Task tracking | `TodoWrite` |
| **Multi-Agent** | Spawn subagents | `Task` |
| | Create dynamic agents | `CreateAgent` |
| **Time Travel** | Revert to earlier state | `SendDMail` |
| **Session** | Save/resume conversations | Context + Session |
| **Context** | Summarize when too large | Compaction |
| **Permissions** | Approve/reject actions | Approval system |
| **Skills** | Custom slash commands | Skill + FlowRunner |

## Why This Matters for Building Your Own

This end-to-end flow reveals the critical path through any agentic CLI:

1. **Startup** is about gathering context (working directory, config, tools)
2. **The REPL** is just input → process → display → repeat
3. **The agent loop** is the heart --- LLM call → tool execution → repeat until done
4. **Concurrency** between agent and UI enables real-time streaming

If you build your own, start with steps 2 and 3. Everything else is progressive enhancement.

---

**Next:** [../02_the_agent_loop/01_how_the_loop_works.md](../02_the_agent_loop/01_how_the_loop_works.md) --- Deep dive into the agent loop
