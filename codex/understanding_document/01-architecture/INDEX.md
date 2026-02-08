# 01 — Architecture

**What's in this folder:** How the entire codebase is organized — the layers, the 47 Rust crates, how they connect, and how to build/run the project.

**Read this if:** You want to understand the big picture before diving into any specific system.

---

## Files

| File | What You'll Learn |
|------|------------------|
| [overall-architecture.md](./overall-architecture.md) | The 5-layer architecture diagram, data flow from user input to agent response, the four different interfaces (TUI, headless, app server, MCP server) |
| [monorepo-structure.md](./monorepo-structure.md) | All 47 Rust crates organized by tier (core → supporting → utilities), what each one does, and which ones to focus on |
| [build-system.md](./build-system.md) | Cargo, Bazel, and Just — when to use each, how to build and run, and the Node.js distribution wrapper |

---

## Key Takeaways

- **5 layers:** Utilities → Supporting crates → Core → CLI dispatcher → Interfaces
- **4 interfaces** from the same core: TUI, headless, app server, MCP server
- **Only 4 crates matter** for understanding: `codex-core`, `codex-cli`, `codex-tui`, `codex-apply-patch`
- Build with `cargo build -p codex-cli`, run with `cargo run -p codex-cli`

---

**Previous:** [00 — Overview →](../00-overview/INDEX.md) | **Next:** [02 — Agent Loop →](../02-agent-loop/INDEX.md)
