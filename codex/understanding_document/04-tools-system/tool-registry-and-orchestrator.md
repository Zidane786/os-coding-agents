# Tool Registry & Orchestrator

## The Execution Pipeline

When the LLM says "call tool X with arguments Y", the call goes through a multi-stage pipeline before anything actually executes. This pipeline ensures safety, consistency, and proper error handling.

---

## Stage 1: Routing

**File:** `codex-rs/core/src/tools/router.rs`

**What happens:**
1. The LLM's tool call arrives with a name (e.g., `"apply_patch"`) and arguments (JSON string)
2. The router looks up the handler in the registry by name
3. If the tool is "mutating" (changes files or state), it acquires a serialization lock
4. The call is forwarded to the orchestrator

**Why serialization matters:**
- Two `apply_patch` calls running simultaneously could corrupt a file
- Two `shell` calls might interfere with each other
- Read-only tools (like `read_file`) can safely run in parallel

```
Tool call arrives
      │
      ▼
  Is it mutating?
  ├── NO  → Run immediately (parallel OK)
  └── YES → Acquire lock, wait for other mutations to finish
      │
      ▼
  Forward to orchestrator
```

---

## Stage 2: Approval

**File:** `codex-rs/core/src/tools/orchestrator.rs`, `codex-rs/core/src/tools/sandboxing.rs`

**What happens:**
1. Check: does this tool call need user approval?
   - Shell commands: depends on approval mode (`untrusted`, `on-request`, `never`)
   - File patches: always need approval (unless `--dangerously-bypass-approvals-and-sandbox`)
   - Read operations: usually no approval needed

2. Check the approval cache:
   - The `ApprovalStore` caches previous approval decisions
   - Cache key = serialized tool request properties (command text, working directory, permissions)
   - If the exact same action was approved before in this session → skip approval

3. If approval needed and not cached:
   - Emit an `ExecApprovalRequestEvent` to the UI
   - The event includes: tool name, command text, working directory, reason
   - **Pause execution** — wait for user response
   - User sees an approval overlay in the TUI

4. Process user's decision:
   - `Approved` → Execute once, don't cache
   - `ApprovedForSession` → Execute and cache (skip future approvals for same action)
   - `Denied` → Return "permission denied" to the LLM
   - `Abort` → Cancel the entire turn

```
Need approval?
      │
      ├── NO → Skip to Stage 3
      │
      └── YES
           │
           ▼
      Check cache
           │
           ├── CACHED → Skip to Stage 3
           │
           └── NOT CACHED
                │
                ▼
           Show approval UI
           Wait for user...
                │
                ├── Approved → Stage 3
                ├── ApprovedForSession → Cache + Stage 3
                └── Denied → Return "denied" to LLM
```

---

## Stage 3: Sandbox Selection

**File:** `codex-rs/core/src/sandboxing/`

**What happens:**
1. `SandboxManager::select_initial()` chooses the appropriate sandbox based on:
   - Current sandbox policy (`ReadOnly`, `WorkspaceWrite`, `DangerFullAccess`)
   - Platform (macOS → Seatbelt, Linux → Landlock, Windows → restricted tokens)
   - Tool type (shell commands need sandboxing, file reads don't)

2. The sandbox configuration specifies:
   - Which directories can be read
   - Which directories can be written
   - Whether network access is allowed
   - Which system calls are permitted

```
Policy + Platform
      │
      ├── macOS + WorkspaceWrite → Seatbelt sandbox
      │     (allows writes only to cwd + tmp)
      │
      ├── Linux + WorkspaceWrite → Landlock sandbox
      │     (kernel-level path restrictions)
      │
      ├── DangerFullAccess → No sandbox
      │
      └── ReadOnly → Sandbox with no write permissions
```

---

## Stage 4: Execution

**What happens:**
1. The tool handler runs inside the selected sandbox
2. For shell commands: spawn a child process with sandbox restrictions
3. For file operations: execute directly with path checks
4. For MCP tools: call the external MCP server

**Output handling:**
- Output is captured (stdout + stderr for shell commands)
- Output is truncated if too large (max ~1 MiB)
- Output is formatted for the LLM (structured JSON or freeform text)

---

## Stage 5: Escalation (If Sandbox Blocked)

**What happens if the sandbox prevents execution:**
1. The tool returns a "blocked by sandbox" error
2. If escalation is enabled:
   - Ask the user: "This command was blocked by the sandbox. Run without restrictions?"
   - If approved: retry the tool without sandbox restrictions
   - If denied: return the failure to the LLM
3. If escalation is disabled:
   - Return the failure to the LLM directly
   - The LLM can try a different approach

```
Sandbox blocked?
      │
      ├── NO → Return result to LLM
      │
      └── YES
           │
           ▼
      Escalation enabled?
           │
           ├── NO → Return "blocked" to LLM
           │
           └── YES
                │
                ▼
           Ask user "run without sandbox?"
                │
                ├── Approved → Retry without sandbox
                └── Denied → Return "blocked" to LLM
```

---

## The Complete Pipeline (All Stages)

```
LLM Tool Call
      │
      ▼
┌─ Stage 1: ROUTING ─────────────┐
│  Look up handler by name        │
│  Acquire mutation lock if needed│
└─────────────┬───────────────────┘
              │
              ▼
┌─ Stage 2: APPROVAL ────────────┐
│  Check if approval needed       │
│  Check approval cache           │
│  Show approval UI if needed     │
│  Wait for user decision         │
└─────────────┬───────────────────┘
              │
              ▼
┌─ Stage 3: SANDBOX ─────────────┐
│  Select sandbox type            │
│  Configure permissions          │
└─────────────┬───────────────────┘
              │
              ▼
┌─ Stage 4: EXECUTION ───────────┐
│  Run tool inside sandbox        │
│  Capture output                 │
│  Truncate if needed             │
└─────────────┬───────────────────┘
              │
              ▼
         Success?
         ├── YES → Format result → Return to LLM
         └── NO (sandbox blocked)
              │
              ▼
┌─ Stage 5: ESCALATION ─────────┐
│  Ask user to remove sandbox    │
│  Retry if approved             │
└─────────────┬──────────────────┘
              │
              ▼
         Return result to LLM
```

---

## For Building Your Own

Start with stages 1 and 4 only (routing + execution). Add approval (stage 2) next. Add sandboxing (stages 3, 5) last.

```python
# Minimal orchestrator (stages 1 + 4 only)
def execute_tool_call(name, args_json):
    handler = TOOL_HANDLERS.get(name)
    if not handler:
        return f"Unknown tool: {name}"

    args = json.loads(args_json)
    try:
        result = handler(args)
        return result
    except Exception as e:
        return f"Error executing {name}: {e}"

# With approval (stages 1 + 2 + 4)
def execute_tool_call_safe(name, args_json):
    handler = TOOL_HANDLERS.get(name)
    if not handler:
        return f"Unknown tool: {name}"

    args = json.loads(args_json)

    # Stage 2: Approval for dangerous tools
    if name in ("shell", "apply_patch"):
        print(f"\nAgent wants to execute: {name}({args})")
        approval = input("Approve? [y/n]: ").strip().lower()
        if approval != "y":
            return "Permission denied by user"

    # Stage 4: Execute
    try:
        result = handler(args)
        return result
    except Exception as e:
        return f"Error executing {name}: {e}"
```

---

**Previous:** [Tool Architecture →](./tool-architecture.md) | **Next:** [Shell Execution →](./shell-execution.md)
