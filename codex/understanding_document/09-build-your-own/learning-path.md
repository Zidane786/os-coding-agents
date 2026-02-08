# Learning Path — What to Build, In Order

## The Five Phases

Build in this order. Each phase produces a working tool. Don't skip ahead — each phase teaches concepts needed for the next.

---

## Phase 1: The Core Loop (Day 1)

**Goal:** A working agent that can chat and call tools.

**What to build:**
1. LLM client (connect to OpenAI API)
2. Tool definitions (just `shell` and `read_file`)
3. Tool handlers (actually execute commands and read files)
4. The agent loop (send prompt → get response → if tool call, execute → repeat)
5. Simple stdin/stdout interface

**What you'll learn:**
- How tool/function calling works
- How to parse LLM responses for tool calls
- The fundamental agent loop pattern

**Codex equivalent:** `codex-rs/core/src/codex.rs` (the `run_turn` loop)

**Lines of code:** ~100-150

**Checkpoint:** You can type "what files are in this directory?" and the agent runs `ls` and tells you.

```
You: what files are in this directory?
Agent: [calls shell("ls")]
Agent: I can see the following files: src/, tests/, Cargo.toml, README.md
You: read the README
Agent: [calls read_file("README.md")]
Agent: Here's the README content: ...
```

---

## Phase 2: File Editing (Day 2-3)

**Goal:** The agent can modify files, not just read them.

**What to build:**
1. A file edit tool (search-and-replace OR unified diff)
2. Display diffs to the user (show what changed)
3. Basic approval ("Agent wants to edit auth.rs. Allow? [y/n]")

**What you'll learn:**
- How to give an LLM the ability to modify code
- How to show changes to users before applying
- The basics of the approval pattern

**Codex equivalent:** `codex-rs/apply-patch/` + `core/src/tools/handlers/`

**Lines of code:** ~50-100 more (total: ~200-250)

**Checkpoint:** You can type "add error handling to the login function" and the agent reads the file, proposes changes, you approve, and the file is modified.

---

## Phase 3: Safety & Polish (Day 4-5)

**Goal:** The agent is safe to use and pleasant to interact with.

**What to build:**
1. Approval system with caching ("always approve" option)
2. Trusted command list (ls, cat, grep don't need approval)
3. Output truncation (prevent 10MB npm install output from breaking things)
4. Basic error handling (timeouts, API errors, file not found)
5. Better output formatting (colors, markdown rendering)

**What you'll learn:**
- Safety patterns for agentic systems
- Context management (keeping conversations within token limits)
- User experience details that matter

**Codex equivalent:** `core/src/tools/orchestrator.rs` + `core/src/truncate.rs`

**Lines of code:** ~150-200 more (total: ~400-450)

**Checkpoint:** The agent runs `cargo test`, if it fails, it reads the error, fixes the code, and re-runs — all with appropriate approval prompts.

---

## Phase 4: Terminal UI (Day 6-10)

**Goal:** A polished TUI that looks professional.

**What to build:**
1. Full-screen TUI (using `textual` or `rich`)
2. Scrollable message history
3. Streaming text display (typing effect)
4. Colored diff display
5. Command output display with syntax highlighting
6. Input area with history (up arrow for previous prompts)

**What you'll learn:**
- Terminal UI development
- Async event loops
- Streaming display techniques

**Codex equivalent:** `codex-rs/tui/`

**Lines of code:** ~500-800 more (total: ~1000-1200)

**Checkpoint:** It looks like a real product. Smooth text streaming, colored diffs, clean layout.

---

## Phase 5: Advanced Features (Day 11+)

**Goal:** Feature parity with Codex for impressive demos.

**Pick and choose based on what impresses you:**

### Session Persistence
- Save conversations to disk
- Resume previous sessions
- Fork sessions

### Multi-Model Support
- Support OpenAI, Anthropic, Ollama
- Config file for provider selection
- Model picker in the UI

### Context Management
- Token counting
- Conversation compaction
- Smart truncation (keep head + tail)

### Configuration System
- Config file (TOML or YAML)
- CLI argument parsing
- Profiles

### MCP Support
- Connect to external MCP servers
- Dynamic tool discovery

### Sandboxing
- macOS Seatbelt
- Docker-based isolation

---

## The Priority Matrix

| Feature | Impact on Demo | Implementation Effort | Build In Phase |
|---------|---------------|----------------------|----------------|
| Agent loop | Critical | Low | 1 |
| Shell execution | Critical | Low | 1 |
| File reading | Critical | Low | 1 |
| File editing | Critical | Medium | 2 |
| Diff display | High | Low | 2 |
| Basic approval | High | Low | 2 |
| Output truncation | High | Low | 3 |
| Streaming display | High | Medium | 4 |
| Colored output | High | Low | 3-4 |
| Error handling | Medium | Low | 3 |
| Approval caching | Medium | Low | 3 |
| Session persistence | Medium | Medium | 5 |
| Multi-model | Medium | Medium | 5 |
| Full TUI | Medium | High | 4 |
| Config system | Low | Medium | 5 |
| MCP support | Low | High | 5 |
| Sandboxing | Low | High | 5 |

---

## Time Estimates by Phase

| Phase | Calendar Time | Focus |
|-------|--------------|-------|
| Phase 1 | 1 day | Get it working |
| Phase 2 | 2 days | Make it useful |
| Phase 3 | 2 days | Make it safe |
| Phase 4 | 5 days | Make it beautiful |
| Phase 5 | 5+ days | Make it impressive |

**Total for a great demo: ~2 weeks**
**Total for MVP: ~3 days**

---

**Previous:** [Session Management →](../08-configuration/session-management.md) | **Next:** [Minimum Viable Agent →](./minimum-viable-agent.md)
