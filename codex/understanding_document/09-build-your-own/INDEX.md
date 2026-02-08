# 09 — Build Your Own

**What's in this folder:** The practical guide to building your own agentic coding CLI. Now that you understand how Codex works, here's how to build one yourself — what to build first, what stack to use, and what design decisions you'll face.

**Read this if:** You want to build your own CLI agent to showcase your capability.

---

## Files

| File | What You'll Learn |
|------|------------------|
| [learning-path.md](./learning-path.md) | **Start here.** The step-by-step order of what to build — Phase 1 through Phase 5, from "hello world" to production-ready. Each phase builds on the previous one. |
| [minimum-viable-agent.md](./minimum-viable-agent.md) | The simplest working agent you can build — complete Python code for a basic agentic coding CLI in ~200 lines. Copy this and iterate. |
| [tech-stack-recommendations.md](./tech-stack-recommendations.md) | Libraries and frameworks for building in **Python**, **TypeScript**, or **Go** — LLM client, TUI, CLI parsing, diffing, streaming, shell execution, config, testing. Comparison table and recommendation by goal. |
| [architecture-decisions.md](./architecture-decisions.md) | The key design choices you'll face (diff vs rewrite, streaming vs batch, approval system, etc.) — how Codex solved each one and what you should do |

---

## Key Takeaways

- **Start small:** A working agent in 200 lines, then iterate
- **Build in phases:** Core loop → Tools → Safety → UI → Polish
- **The agent loop is everything:** Get the while-loop right first
- **Tools make the agent useful:** Read file + write file + shell = 90% of value
- **Safety is not optional:** At minimum, approve before running commands

---

## Quick Start

If you want to start building right now:

1. Read [minimum-viable-agent.md](./minimum-viable-agent.md) — copy the code, run it
2. Read [learning-path.md](./learning-path.md) — understand what to add next
3. Read [architecture-decisions.md](./architecture-decisions.md) — when you hit a fork in the road

---

**Previous:** [08 — Configuration →](../08-configuration/INDEX.md)
