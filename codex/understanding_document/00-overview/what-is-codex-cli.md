# What is Codex CLI?

## One-Sentence Summary

Codex CLI is an open-source, terminal-based coding agent built by OpenAI that reads your code, proposes changes, runs commands, and iterates — all locally on your machine with safety guardrails.

---

## The Problem It Solves

You're a developer. You have a codebase. You want an AI assistant that can:

1. **Read** your files and understand context
2. **Write** code changes (with diffs you can review)
3. **Run** shell commands (build, test, lint)
4. **Iterate** — if a test fails, it reads the error, fixes the code, re-runs
5. **Stay safe** — it asks before doing anything dangerous

Codex CLI does all of this inside your terminal.

---

## What It Is NOT

- **Not a web app** — It runs in your terminal (like vim, htop)
- **Not Python** — It's written in Rust with a thin JavaScript wrapper for distribution
- **Not just a chatbot** — It doesn't just answer questions. It takes actions (reads files, writes code, runs commands)
- **Not cloud-hosted** — The agent logic runs locally. Only the LLM API calls go to the cloud (or stay local if using Ollama/LM Studio)

---

## Key Concepts

### "Agentic"
The word "agentic" means the AI doesn't just respond — it **acts**. It has a loop:
1. Receive a task from the user
2. Think about what to do
3. Use a tool (read file, run command, edit code)
4. Look at the result
5. Decide if more work is needed
6. Repeat until done

This is different from a simple chatbot which just generates text. An agent generates text AND executes actions.

### "Turn"
A single cycle of: user speaks → agent thinks + acts → agent responds. One user message can trigger many tool calls within a single turn.

### "Tool"
A capability the agent can use. Examples: read a file, write to a file, execute a shell command, search the web. The LLM decides which tools to call based on the conversation.

### "Sandbox"
An isolated environment that limits what the agent can do. For example, it might be allowed to read any file but only write to your project directory. This prevents accidental damage.

### "Approval"
A confirmation step where the agent shows you what it wants to do (e.g., "I want to run `rm -rf build/`") and you approve or deny it.

---

## Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Language | **Rust** | Core logic, performance, memory safety |
| Terminal UI | **Ratatui** + **Crossterm** | Full-screen terminal interface |
| CLI Framework | **Clap** | Command-line argument parsing |
| Async Runtime | **Tokio** | Non-blocking I/O, streaming, concurrency |
| LLM API | **OpenAI Responses API** | Talk to GPT models |
| Diff Engine | **diffy** | Parse and display unified diffs |
| Markdown | **pulldown-cmark** | Render markdown in terminal |
| Distribution | **Node.js wrapper** | Cross-platform binary launcher |
| Build System | **Bazel** + **Cargo** | CI builds and local development |

---

## How Users Interact With It

```bash
# Start interactive mode (full TUI)
codex

# Start with a prompt
codex "add error handling to the login function"

# Non-interactive (headless) mode
codex exec "fix the failing test in auth.rs"

# Full auto mode (no approval prompts)
codex --full-auto "refactor the database module"

# Resume a previous session
codex resume
```

---

## What Happens When You Run It

1. **CLI parses arguments** (Clap)
2. **Config loads** from `~/.codex/config.toml`
3. **Authentication** checked (API key or OAuth)
4. **Terminal UI starts** (Ratatui takes over the screen)
5. **You type a prompt** in the input area
6. **Agent loop begins:**
   - Your prompt + conversation history + tool definitions → sent to LLM
   - LLM responds with text and/or tool calls
   - Tool calls get executed (with approval if needed)
   - Results fed back to LLM
   - Repeat until LLM says "I'm done"
7. **You see the result** in the chat area
8. **You type another prompt** or exit

---

## Scale of the Project

- **47 Rust crates** in a monorepo
- **~200,000+ lines of Rust code**
- **Production-grade** — used by real developers daily
- **Cross-platform** — macOS, Linux, Windows
- **Multiple interfaces** — TUI, headless CLI, IDE extensions, MCP server

---

**Next:** [Overall Architecture →](../01-architecture/overall-architecture.md)
