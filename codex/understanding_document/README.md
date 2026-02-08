# Understanding Codex CLI — Complete Project Documentation

This directory contains a structured breakdown of OpenAI's Codex CLI, an open-source agentic coding assistant. The documentation is organized as a **learning path** — start from 00 and work your way up. By the end, you'll understand every layer and be ready to build your own.

---

## How to Read This

Each folder is numbered in the order you should read them. Within each folder, files are self-contained but may reference other sections. Start with 00, finish with 09.

---

## Directory Index

### [00 — Overview](./00-overview/)
Start here. What is this project, what problem does it solve, and what are the key concepts?
- [What is Codex CLI?](./00-overview/what-is-codex-cli.md) — Project purpose, tech stack, and high-level summary

### [01 — Architecture](./01-architecture/)
How the codebase is organized, what each piece does, and how they connect.
- [Overall Architecture](./01-architecture/overall-architecture.md) — The big picture: layers, data flow, component relationships
- [Monorepo Structure](./01-architecture/monorepo-structure.md) — All 47 Rust crates explained with their purpose
- [Build System](./01-architecture/build-system.md) — Bazel, Cargo, Just, and how to build/run the project

### [02 — Agent Loop](./02-agent-loop/) **(Most Important)**
The brain of the system. This is where the "agentic" behavior lives.
- [How the Agent Works](./02-agent-loop/how-the-agent-works.md) — The complete turn-based execution cycle explained step by step
- [Core Functions Glossary](./02-agent-loop/core-functions-glossary.md) — Every key function (`submission_loop`, `run_turn`, `run_sampling_request`, etc.) explained in plain English
- [Conversation Management](./02-agent-loop/conversation-management.md) — How message history is stored, truncated, and compacted

### [03 — LLM Client](./03-llm-client/)
How the agent talks to language models.
- [LLM Connection](./03-llm-client/llm-connection.md) — API client architecture, WebSocket vs HTTPS, authentication
- [Streaming Responses](./03-llm-client/streaming-responses.md) — How streaming works end-to-end, from API to screen
- [Multi-Model Support](./03-llm-client/multi-model-support.md) — OpenAI, Ollama, LM Studio, and custom providers

### [04 — Tools System](./04-tools-system/)
What the agent can actually *do* — the tools it calls.
- [Tool Architecture](./04-tools-system/tool-architecture.md) — How tools are defined, registered, and dispatched
- [Tool Registry & Orchestrator](./04-tools-system/tool-registry-and-orchestrator.md) — The pipeline from tool call to execution result
- [Shell Execution](./04-tools-system/shell-execution.md) — How commands run, PTY support, output capture
- [File Read & Write](./04-tools-system/file-read-write.md) — How the agent reads files and proposes changes
- [Apply Patch & Diff](./04-tools-system/apply-patch-and-diff.md) — The diff/patch engine that edits your code

### [05 — Safety Layer](./05-safety-layer/)
How the system prevents the agent from doing dangerous things.
- [Approval System](./05-safety-layer/approval-system.md) — When and how the user is asked to approve actions
- [Sandboxing](./05-safety-layer/sandboxing.md) — OS-level isolation (Seatbelt, Landlock, Windows restricted tokens)
- [Execution Policy](./05-safety-layer/execution-policy.md) — Rules that govern what commands can run

### [06 — Terminal UI](./06-terminal-ui/)
How the CLI looks and feels in your terminal.
- [TUI Architecture](./06-terminal-ui/tui-architecture.md) — Ratatui + Crossterm framework, component tree, event loop
- [Rendering System](./06-terminal-ui/rendering-system.md) — How text, markdown, and UI elements get painted on screen
- [Streaming Display](./06-terminal-ui/streaming-display.md) — The typing animation and how streamed text appears smoothly
- [Diff Display](./06-terminal-ui/diff-display.md) — How file changes are shown with red/green coloring

### [07 — MCP Integration](./07-mcp-integration/)
How external tools plug in via Model Context Protocol.
- [Model Context Protocol](./07-mcp-integration/model-context-protocol.md) — What MCP is, how Codex uses it, and how to add your own tools

### [08 — Configuration](./08-configuration/)
All the knobs you can turn.
- [Config System](./08-configuration/config-system.md) — config.toml structure, profiles, environment variables
- [Feature Flags](./08-configuration/feature-flags.md) — All 26+ feature toggles and what they control
- [Session Management](./08-configuration/session-management.md) — How sessions persist, resume, and fork

### [09 — Build Your Own](./09-build-your-own/) **(Your Goal)**
A practical guide to building your own agentic coding CLI.
- [Learning Path](./09-build-your-own/learning-path.md) — What to build first, second, third — in order
- [Minimum Viable Agent](./09-build-your-own/minimum-viable-agent.md) — The simplest working agent you can build
- [Tech Stack Recommendations](./09-build-your-own/tech-stack-recommendations.md) — Libraries and frameworks for Python, TypeScript, and Go — with comparison table
- [Architecture Decisions](./09-build-your-own/architecture-decisions.md) — Key design choices you'll face and how Codex solved them

---

## Quick Reference: If You Want to Build Your Own

**Read in this order for maximum efficiency:**

1. `00-overview/what-is-codex-cli.md` — Understand the product
2. `02-agent-loop/how-the-agent-works.md` — Understand the core algorithm
3. `02-agent-loop/core-functions-glossary.md` — Understand the jargon
4. `04-tools-system/tool-architecture.md` — Understand what tools are
5. `04-tools-system/apply-patch-and-diff.md` — Understand how file editing works
6. `05-safety-layer/approval-system.md` — Understand safety patterns
7. `09-build-your-own/learning-path.md` — Start building

---

## Tech Stack Summary

| Component | Technology | Why |
|-----------|-----------|-----|
| Core logic | Rust | Performance, safety, cross-platform |
| Terminal UI | Ratatui + Crossterm | Full TUI framework for Rust |
| CLI parsing | Clap | Standard Rust CLI parser |
| Async runtime | Tokio | Async I/O for streaming + concurrency |
| Diff engine | diffy | Unified diff parsing |
| Markdown | pulldown-cmark | CommonMark rendering |
| Distribution | Node.js wrapper | Cross-platform binary distribution |
| Build | Bazel + Cargo | CI and local development |
