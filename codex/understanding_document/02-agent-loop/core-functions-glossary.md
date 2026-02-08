# Core Functions Glossary

Every important function in the agent loop, explained in plain English. No jargon left behind.

All of these live in `codex-rs/core/src/codex.rs` unless otherwise noted.

---

## The Main Loop Functions

### `submission_loop()`
**Location:** `codex.rs` ~line 2644

**What it is:** The central command dispatcher. Think of it as the "receptionist" of the entire system. It sits in an infinite loop, waiting for operations ("Ops") to arrive, and routes each one to the correct handler.

**What it does:**
1. Waits for an operation to arrive (user input, approval response, config change, etc.)
2. Matches the operation type
3. Calls the appropriate handler
4. Goes back to waiting

**Operations it handles:**
- `Op::UserInput` — User typed a message → start a new turn
- `Op::UserTurn` — Continue an existing turn
- `Op::ExecApproval` — User approved/denied a tool execution
- `Op::ApplyPatchApproval` — User approved/denied a file change
- `Op::Interrupt` — User pressed Ctrl+C
- `Op::OverrideTurnContext` — Config changed mid-session
- `Op::ConfigureSession` — Session settings updated

**Analogy:** A traffic controller at an intersection. Cars (operations) arrive, and it directs each one to the right lane (handler).

---

### `run_turn()`
**Location:** `codex.rs` ~line 3644

**What it is:** The outer loop for one complete "turn" (one cycle of the agent working on a task). A turn starts when the user sends a message and ends when the agent is done responding.

**What it does:**
1. Discovers available skills (if user mentioned any)
2. Queries MCP servers for their available tools
3. Builds the complete tool list (built-in + MCP + skills)
4. Enters the sampling loop:
   - Calls `run_sampling_request()` repeatedly
   - After each call, checks if the model needs another round (`needs_follow_up`)
   - If yes: adds pending tool results to history, loops again
   - If no: breaks the loop, turn is complete
5. Emits a "turn complete" event

**Analogy:** A project manager overseeing a task. They keep checking "are we done yet?" after each step, and only mark the task complete when all sub-steps are finished.

---

### `run_sampling_request()`
**Location:** `codex.rs` ~line 4500ish

**What it is:** A wrapper around `try_run_sampling_request()` that handles retries and error recovery. "Sampling" means "asking the LLM to generate a response" (in ML, generating text is called "sampling" from a probability distribution).

**What it does:**
1. Calls `try_run_sampling_request()`
2. If it fails due to token limit: triggers auto-compaction (shrinks conversation history), retries
3. If it fails for other reasons: reports the error
4. Returns whether a follow-up is needed

**Analogy:** A careful caller who, if the phone line drops, redials after fixing the issue.

---

### `try_run_sampling_request()`
**Location:** `codex.rs` ~line 4562

**What it is:** The actual "call the LLM and process the response" function. This is where the rubber meets the road — where your conversation history gets sent to OpenAI's API and the response streams back.

**What it does:**
1. **Builds the prompt:** Collects conversation history, available tools, and system instructions into a single `Prompt` object
2. **Calls the LLM:** Sends the prompt to the API via `ModelClient::stream()`
3. **Processes the stream:** Reads response events one by one:
   - `ResponseCreated` — The API acknowledged the request
   - `OutputTextDelta` — A chunk of text arrived (streams to UI)
   - `OutputItemDone` — A complete output item finished (could be text or tool call)
   - `ResponseCompleted` — The full response is done
4. **Handles tool calls:** If the model called a tool, routes it through the orchestrator
5. **Returns:** Whether the model needs to run again (follow-up)

**Analogy:** A phone conversation where you ask a question, listen to the answer word by word, and if the other person says "hold on, let me check something," you wait for them to come back and continue.

---

### `handle_output_items()`
**Location:** `codex.rs`

**What it is:** The function that processes the LLM's completed output items. An "output item" is either a piece of text or a tool call that the model wants to execute.

**What it does:**
1. Receives a list of completed output items from the streamed response
2. For each item:
   - If it's a **text message**: records it in history, emits it to the UI
   - If it's a **tool call**: extracts the tool name and arguments, sends it to the tool orchestrator for execution
3. Collects all tool results
4. Returns whether there are pending tool results (which means the model needs another round)

**Analogy:** A secretary who opens the boss's outgoing mail. Text messages go to the recipient directly. Action items get forwarded to the appropriate department for execution.

---

## Tool Execution Functions

### `ToolRouter::dispatch_tool_call()`
**Location:** `codex-rs/core/src/tools/router.rs`

**What it is:** The first stop for any tool call. It looks up the tool by name and sends it to the right handler.

**What it does:**
1. Receives a tool call (name + arguments)
2. Looks up the handler in the tool registry
3. Checks if this is a "mutating" tool (one that changes files or runs commands)
4. If mutating: acquires a lock to prevent parallel mutations (tools that just read can run in parallel)
5. Forwards to `ToolOrchestrator::run()`

**Analogy:** A phone switchboard operator who connects your call to the right department.

---

### `ToolOrchestrator::run()`
**Location:** `codex-rs/core/src/tools/orchestrator.rs`

**What it is:** The complete pipeline for executing a single tool call. It handles approval, sandboxing, execution, and error recovery — the full safety-aware execution flow.

**What it does (in order):**
1. **Approval phase:**
   - Check: does this tool call need user approval?
   - Check the approval cache: was this exact action approved before in this session?
   - If cached approval exists: skip ahead
   - If approval needed: send an `ExecApprovalRequestEvent` to the UI, pause, wait for user to approve/deny
   - If denied: return a "denied" result to the model

2. **Sandbox selection:**
   - Call `SandboxManager::select_initial()` to choose the right sandbox
   - Options: Seatbelt (macOS), Landlock (Linux), none, or external sandbox
   - Based on: current policy, platform, and tool type

3. **First execution attempt:**
   - Run the tool inside the selected sandbox
   - If it succeeds: return the result
   - If the sandbox blocks it: go to escalation

4. **Escalation (if first attempt failed due to sandbox):**
   - Ask user: "This was blocked by the sandbox. Run without restrictions?"
   - If user approves: retry without sandbox
   - If user denies: return the failure to the model

**Analogy:** A bank teller processing a withdrawal. First verify identity (approval), then check the account limits (sandbox), then process the transaction (execute), and if something goes wrong, escalate to a manager (escalation).

---

### `ToolRegistry::dispatch()`
**Location:** `codex-rs/core/src/tools/registry.rs`

**What it is:** The registry that maps tool names to their handler functions. Think of it as a lookup table.

**What it does:**
1. Receives a tool name (like "shell", "read_file", "apply_patch")
2. Finds the registered handler for that name
3. Calls the handler with the tool arguments
4. Returns the result

**Analogy:** A phone directory — you look up a name and get connected.

---

### `build_specs()`
**Location:** `codex-rs/core/src/tools/spec.rs` ~line 1248

**What it is:** The function that builds the complete list of tools the agent can use. It runs at the start of each turn to assemble the tool registry.

**What it does:**
1. Starts with built-in tools (shell, read_file, apply_patch, etc.)
2. Checks feature flags to enable/disable experimental tools
3. Adds MCP tools from connected servers
4. Adds skill-specific tools (if any skills are active)
5. Configures each tool based on model capabilities (some models support parallel tool calls, some don't)
6. Returns the complete tool list + handler registry

**Analogy:** A chef checking their ingredients before cooking. "I have these knives (tools), these spices (MCP tools), and this special equipment (skills). Let me organize everything before I start."

---

## Conversation Management Functions

### `clone_history()`
**Location:** `codex.rs`

**What it is:** Creates a copy of the full conversation history to send to the LLM. The LLM needs to see the entire conversation (with truncation) to understand context.

**What it does:**
1. Copies all recorded conversation items (user messages, agent messages, tool calls, tool results)
2. Applies any pending items that haven't been committed yet
3. Returns the complete list for prompt construction

---

### `record_conversation_items()`
**Location:** `codex.rs`

**What it is:** Adds new items (messages, tool calls, tool results) to the persistent conversation history.

**What it does:**
1. Takes a list of new conversation items
2. Appends them to the in-memory history
3. Optionally persists to disk (for session resume)

---

### `auto_compact()`
**Location:** `codex.rs`

**What it is:** Emergency history shrinking. When the conversation gets too long for the LLM's context window, this function removes old messages to make room.

**What it does:**
1. Triggered when a sampling request fails due to token limits
2. Creates a "ghost snapshot" — a compressed summary of old conversation turns
3. Removes the oldest detailed messages
4. Keeps the most recent messages intact
5. Retries the failed sampling request with the shorter history

**Analogy:** Clearing old photos from your phone when storage is full. You keep the recent ones and archive (compress) the old ones.

---

## Event & Communication Functions

### `send_event()`
**Location:** `codex.rs`

**What it is:** Sends an event from the core to whoever is listening (TUI, headless CLI, app server). Events are how the core communicates with the interface layer.

**What it does:**
1. Takes an event (text delta, tool call started, approval needed, etc.)
2. Sends it through a channel to the interface
3. The interface updates accordingly (e.g., TUI redraws, headless CLI prints)

**Event types include:**
- `AgentMessageDeltaEvent` — A chunk of agent text arrived
- `ExecCommandBeginEvent` — A shell command started
- `ExecCommandOutputDeltaEvent` — Shell command output streaming
- `ExecCommandEndEvent` — Shell command finished
- `ExecApprovalRequestEvent` — "Can I run this command?"
- `TurnStartedEvent` / `TurnCompleteEvent` — Turn lifecycle

---

### `new_turn_with_sub_id()`
**Location:** `codex.rs`

**What it is:** Creates a new turn context. Each turn gets a unique ID and its own settings (which model to use, what sandbox policy, what approval mode).

**What it does:**
1. Generates a unique turn ID
2. Creates a `TurnContext` with current settings
3. Initializes token tracking for the turn
4. Returns the context object used throughout the turn

---

## Summary: The Call Chain

Here's the complete call chain from user input to response:

```
User presses Enter
  → submission_loop() receives Op::UserInput
    → handlers::user_input_or_turn()
      → run_turn()
        → [loop] run_sampling_request()
          → try_run_sampling_request()
            → Build prompt (clone_history + tools)
            → ModelClient::stream() → OpenAI API
            → Process stream events
            → handle_output_items()
              → For tool calls:
                → ToolRouter::dispatch_tool_call()
                  → ToolOrchestrator::run()
                    → Approval check
                    → Sandbox selection
                    → Tool handler execution
                    → Return result
              → For text: emit to UI via send_event()
            → Return needs_follow_up
          → If needs_follow_up: continue loop
          → If not: break
        → Emit TurnCompleteEvent
      → Turn done
    → Back to waiting for next Op
```

---

## Python Equivalents

Here's how the key Rust functions map to Python patterns:

```python
# submission_loop() equivalent — the central dispatcher
async def submission_loop(input_queue):
    while True:
        op = await input_queue.get()
        if op["type"] == "user_input":
            await run_turn(op["text"])
        elif op["type"] == "approval_response":
            handle_approval(op)
        elif op["type"] == "interrupt":
            cancel_current_turn()

# run_turn() equivalent — one complete turn
async def run_turn(user_message):
    messages.append({"role": "user", "content": user_message})
    tools = build_tool_specs()  # build_specs() equivalent

    while True:  # sampling loop
        needs_follow_up = await run_sampling_request(messages, tools)
        if not needs_follow_up:
            break

# run_sampling_request() equivalent — with retry on context overflow
async def run_sampling_request(messages, tools):
    try:
        return await try_run_sampling_request(messages, tools)
    except ContextTooLongError:
        auto_compact(messages)  # shrink history
        return await try_run_sampling_request(messages, tools)

# try_run_sampling_request() equivalent — actual LLM call
async def try_run_sampling_request(messages, tools):
    response = client.chat.completions.create(
        model=MODEL, messages=messages, tools=tools
    )
    return handle_output_items(response.choices[0].message)

# handle_output_items() equivalent — process LLM output
def handle_output_items(message):
    if message.content:
        display_text(message.content)
    if message.tool_calls:
        for tc in message.tool_calls:
            result = dispatch_tool_call(tc)  # ToolRouter
            messages.append({"role": "tool", "tool_call_id": tc.id, "content": result})
        return True   # needs_follow_up
    return False      # turn complete

# auto_compact() equivalent — shrink conversation
def auto_compact(messages):
    while estimate_tokens(messages) > MAX_TOKENS and len(messages) > 3:
        messages.pop(1)  # Remove oldest (keep system + recent)
```

---

**Previous:** [How the Agent Works →](./how-the-agent-works.md) | **Next:** [Conversation Management →](./conversation-management.md)
