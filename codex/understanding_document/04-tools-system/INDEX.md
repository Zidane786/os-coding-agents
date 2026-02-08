# 04 — Tools System

**What's in this folder:** Everything about what the agent can actually *do*. Tools are the agent's hands — without them, it can only talk. With them, it can read files, edit code, run commands, and more.

**Read this if:** You want to understand how to give your agent capabilities, how tools are defined for the LLM, and how tool calls are executed safely.

---

## Files

| File | What You'll Learn |
|------|------------------|
| [tool-architecture.md](./tool-architecture.md) | The big picture of the tool system — what a "tool" is, how tools are defined for the LLM, how the registry and handler pattern works, and the full list of all available tools |
| [tool-registry-and-orchestrator.md](./tool-registry-and-orchestrator.md) | The execution pipeline in detail — how a tool call goes from LLM output through routing, approval, sandboxing, execution, and result collection |
| [shell-execution.md](./shell-execution.md) | How shell commands run — process spawning, PTY support, output capture, timeouts, and the difference between legacy shell and unified exec |
| [file-read-write.md](./file-read-write.md) | How the agent reads files (line ranges, indentation-aware blocks) and how file modifications work at a high level |
| [apply-patch-and-diff.md](./apply-patch-and-diff.md) | The diff/patch engine — how the agent proposes code changes, how unified diffs are parsed and applied, and how the approval UI shows diffs |

---

## Key Takeaways

- A "tool" is a function the LLM can call, defined by a name, description, and JSON schema for parameters
- The tool system follows a **registry pattern** — tools register handlers, and calls are dispatched by name
- Execution goes through an **orchestrator pipeline**: route → approve → sandbox → execute → return
- The most important tools are: `shell` (run commands), `read_file` (read code), `apply_patch` (edit code)
- Shell execution supports both simple commands and interactive PTY-based sessions

---

**Previous:** [03 — LLM Client →](../03-llm-client/INDEX.md) | **Next:** [05 — Safety Layer →](../05-safety-layer/INDEX.md)
