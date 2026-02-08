# How the Agent Works

## The Core Idea

An "agent" is just a loop:

```
while task_not_done:
    1. Send everything I know to the LLM (conversation + available tools)
    2. LLM responds with either:
       a. Text → show to user, task might be done
       b. Tool call → execute it, add result to conversation, go to step 1
```

That's it. The entire Codex CLI is built around this simple pattern. Everything else (UI, sandboxing, approvals, streaming) is layered on top.

---

## The Complete Flow (Detailed)

Here's what happens from the moment you press Enter to when you see a response:

### Phase 1: User Input Arrives

```
You type: "fix the bug in auth.rs"
                    │
                    ▼
           ┌───────────────┐
           │ TUI captures   │  The terminal UI grabs your text
           │ the input      │  and sends it to the core
           └───────┬───────┘
                    │
                    ▼
           ┌───────────────┐
           │ submission_    │  The main entry point for ALL operations.
           │ loop()        │  It receives your input as an "Op" (operation)
           │               │  and routes it to the right handler.
           └───────┬───────┘
                    │
                    ▼
           ┌───────────────┐
           │ handlers::    │  Records your message in conversation history,
           │ user_input_   │  emits a "turn started" event, and calls
           │ or_turn()    │  run_turn() to begin the agent loop.
           └───────┬───────┘
```

### Phase 2: The Turn Loop

A "turn" is one complete cycle of the agent working on your request. Within a turn, the agent may call the LLM multiple times.

```
           ┌───────────────┐
           │  run_turn()   │  The outer loop for one complete turn.
           │               │
           │  It does:     │
           │  1. Load skills (if any mentioned)
           │  2. Query MCP servers for available tools
           │  3. Build the tool list
           │  4. Enter the sampling loop
           └───────┬───────┘
                    │
                    ▼
        ┌─── LOOP START ───┐
        │                   │
        ▼                   │
┌───────────────┐           │
│ run_sampling_ │           │  Each iteration = one LLM API call.
│ request()     │           │  The agent might need multiple calls
│               │           │  to complete a task (read file, then
│  It does:     │           │  edit file, then run test, etc.)
│  1. Build prompt (history + tools)
│  2. Call LLM API          │
│  3. Stream response       │
│  4. Process output items  │
│  5. Execute any tool calls│
│  6. Decide: need another  │
│     round? (needs_follow_up)
└───────┬───────┘           │
        │                   │
        ▼                   │
  needs_follow_up?          │
  ├── YES ──────────────────┘  (add tool results to history, loop again)
  │
  └── NO ──▶ Turn complete, show final response to user
```

### Phase 3: A Single Sampling Request (Inside the Loop)

This is the most detailed level — what happens in one LLM API call:

```
┌─────────────────────────────────────────────────┐
│  try_run_sampling_request()                      │
│                                                  │
│  Step 1: BUILD THE PROMPT                        │
│  ┌──────────────────────────────────────────┐   │
│  │ Collect:                                  │   │
│  │ - System instructions                     │   │
│  │ - Full conversation history               │   │
│  │ - User's latest message                   │   │
│  │ - Available tools (shell, read, patch...) │   │
│  │ - Any pending tool results                │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
│  Step 2: CALL THE LLM                            │
│  ┌──────────────────────────────────────────┐   │
│  │ Send prompt to OpenAI Responses API       │   │
│  │ (via WebSocket or HTTPS)                  │   │
│  │ Stream response events back               │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
│  Step 3: PROCESS RESPONSE EVENTS                 │
│  ┌──────────────────────────────────────────┐   │
│  │ For each event in the stream:             │   │
│  │                                           │   │
│  │ ResponseCreated                           │   │
│  │   → Note: response started               │   │
│  │                                           │   │
│  │ OutputTextDelta                           │   │
│  │   → Stream text to TUI (typing effect)    │   │
│  │                                           │   │
│  │ OutputItemDone(tool_call)                 │   │
│  │   → Extract tool name + arguments         │   │
│  │   → Route to tool orchestrator            │   │
│  │   → Execute (with approval if needed)     │   │
│  │   → Collect result                        │   │
│  │                                           │   │
│  │ OutputItemDone(message)                   │   │
│  │   → Agent's text response complete        │   │
│  │                                           │   │
│  │ ResponseCompleted                         │   │
│  │   → Check: does model need follow-up?     │   │
│  │   → Update token usage                    │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
│  Step 4: RETURN DECISION                         │
│  ┌──────────────────────────────────────────┐   │
│  │ needs_follow_up = true                    │   │
│  │   → There are tool results to send back   │   │
│  │   → Loop continues                        │   │
│  │                                           │   │
│  │ needs_follow_up = false                   │   │
│  │   → Model is done                         │   │
│  │   → Break the loop, turn complete         │   │
│  └──────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

### Phase 4: Tool Execution (When the LLM Makes a Tool Call)

```
LLM says: call apply_patch({file: "auth.rs", patch: "..."})
                    │
                    ▼
           ┌───────────────┐
           │ ToolRouter::  │  Looks up the tool by name in the registry.
           │ dispatch()    │  Finds the right handler.
           └───────┬───────┘
                    │
                    ▼
           ┌───────────────┐
           │ ToolOrchest-  │  The orchestrator manages the full pipeline:
           │ rator::run()  │
           │               │
           │  1. APPROVAL  │  Does this tool need user permission?
           │     ├─ Check cache (was this approved before?)
           │     ├─ If cached: skip approval
           │     └─ If not: show approval UI, wait for user
           │               │
           │  2. SANDBOX   │  What restrictions apply?
           │     ├─ Select sandbox type (Seatbelt/Landlock/none)
           │     └─ Configure allowed paths/permissions
           │               │
           │  3. EXECUTE   │  Actually run the tool
           │     ├─ Shell: spawn process, capture output
           │     ├─ Read file: read from disk
           │     ├─ Apply patch: parse diff, modify file
           │     └─ MCP tool: call external MCP server
           │               │
           │  4. ESCALATE  │  If sandbox blocked it:
           │     ├─ Ask user to approve with fewer restrictions
           │     └─ Retry without sandbox if approved
           └───────┬───────┘
                    │
                    ▼
           Tool result added to conversation history
           → Loop back to run_sampling_request()
```

---

## Concrete Example: "Fix the bug in auth.rs"

Here's a real-world trace of what the agent loop does:

```
Turn 1, Sampling Request 1:
  User: "fix the bug in auth.rs"
  LLM thinks: "I need to read the file first"
  LLM calls: read_file("auth.rs")
  → Tool executes, returns file contents
  → Result added to history

Turn 1, Sampling Request 2:
  History now includes file contents
  LLM thinks: "I see the bug — null check missing on line 42"
  LLM calls: apply_patch({file: "auth.rs", patch: "..."})
  → Approval UI shows diff to user
  → User approves
  → Patch applied
  → Result: "File updated successfully"
  → Result added to history

Turn 1, Sampling Request 3:
  History now includes successful patch
  LLM thinks: "Let me verify by running the tests"
  LLM calls: shell("cargo test auth")
  → Command executed in sandbox
  → Output: "test auth::test_login ... ok"
  → Result added to history

Turn 1, Sampling Request 4:
  History now includes passing tests
  LLM responds: "Fixed! The bug was a missing null check on line 42.
                  I added a guard clause and all tests pass."
  needs_follow_up = false
  → Turn complete
```

**Key insight:** One user message ("fix the bug") triggered 4 LLM calls and 3 tool executions within a single turn.

---

## Where This Code Lives

| Component | File | Line (approx) |
|-----------|------|---------------|
| Submission loop | `codex-rs/core/src/codex.rs` | ~2644 |
| User input handler | `codex-rs/core/src/codex.rs` | handlers module |
| Turn loop | `codex-rs/core/src/codex.rs` | ~3644 |
| Sampling request | `codex-rs/core/src/codex.rs` | ~4562 |
| Tool router | `codex-rs/core/src/tools/router.rs` | — |
| Tool orchestrator | `codex-rs/core/src/tools/orchestrator.rs` | — |
| Tool handlers | `codex-rs/core/src/tools/handlers/` | various files |

---

## Python Equivalent

Here's how the core agent loop from this document translates to Python:

```python
import openai

client = openai.OpenAI()
messages = [{"role": "system", "content": "You are a coding assistant."}]
TOOLS = [...]  # tool definitions

def run_turn(user_message):
    """Equivalent of Codex's run_turn() — one complete agent turn."""
    messages.append({"role": "user", "content": user_message})

    while True:  # This is the sampling loop (run_sampling_request equivalent)
        # Step 1: Call the LLM (try_run_sampling_request equivalent)
        response = client.chat.completions.create(
            model="gpt-4o", messages=messages, tools=TOOLS
        )

        assistant_msg = response.choices[0].message
        messages.append(assistant_msg.model_dump())

        # Step 2: Check if there are tool calls (handle_output_items equivalent)
        if not assistant_msg.tool_calls:
            # No tool calls = turn complete (needs_follow_up = false)
            print(assistant_msg.content)
            break

        # Step 3: Execute each tool call (ToolOrchestrator::run equivalent)
        for tool_call in assistant_msg.tool_calls:
            result = execute_tool(tool_call.function.name,
                                  tool_call.function.arguments)
            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": result,
            })
        # Loop back (needs_follow_up = true)
```

---

**Previous:** [Build System →](../01-architecture/build-system.md) | **Next:** [Core Functions Glossary →](./core-functions-glossary.md)
