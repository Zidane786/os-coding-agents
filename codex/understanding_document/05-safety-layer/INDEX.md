# 05 — Safety Layer

**What's in this folder:** How the system prevents the agent from doing dangerous things — approval gates, OS-level sandboxing, and execution policies. This is what separates a useful tool from a dangerous one.

**Read this if:** You want to understand how to build a coding agent that doesn't accidentally `rm -rf /` your system, or how to give users confidence that the agent is safe.

---

## Files

| File | What You'll Learn |
|------|------------------|
| [approval-system.md](./approval-system.md) | When and how the user is asked to approve actions, the different approval modes (untrusted, on-request, never), approval caching, and the UI flow |
| [sandboxing.md](./sandboxing.md) | OS-level isolation — macOS Seatbelt, Linux Landlock, Windows restricted tokens. How commands run in restricted environments that limit file access and network |
| [execution-policy.md](./execution-policy.md) | The rules engine that decides which commands are safe, which need approval, and which are forbidden. Trusted command lists and policy files |

---

## Key Takeaways

- **Three layers of defense:** Approval (user confirms) → Policy (rules engine) → Sandbox (OS enforces)
- Approval decisions are **cached per session** to avoid asking the same question twice
- Sandboxing is **platform-specific** — each OS has its own isolation mechanism
- The default mode is safe: read anything, write only to your project, ask before running commands
- You can override everything with `--dangerously-bypass-approvals-and-sandbox` (not recommended)

---

**Previous:** [04 — Tools System →](../04-tools-system/INDEX.md) | **Next:** [06 — Terminal UI →](../06-terminal-ui/INDEX.md)
