# 02 — Agent Loop

**What's in this folder:** The most important section. This is the "brain" of the agent — the loop that receives user input, calls the LLM, executes tools, and iterates until the task is done.

**Read this if:** You want to understand how an agentic coding CLI actually works under the hood. This is the foundation for building your own.

---

## Files

| File | What You'll Learn |
|------|------------------|
| [how-the-agent-works.md](./how-the-agent-works.md) | The complete agent loop explained step by step — from user input through LLM call, tool execution, result feeding, and turn completion. Includes diagrams. |
| [core-functions-glossary.md](./core-functions-glossary.md) | Every important function name explained in plain English — `submission_loop`, `run_turn`, `run_sampling_request`, `handle_output_items`, `try_run_sampling_request`, and more. No jargon left unexplained. |
| [conversation-management.md](./conversation-management.md) | How message history is stored (JSONL files), how conversations are truncated when they get too long, how sessions are persisted and resumed, and how context compaction works. |

---

## Key Takeaways

- The agent loop is: **prompt → LLM → tool call? → execute tool → feed result back → repeat**
- Everything happens inside `codex-rs/core/src/codex.rs` (~6000 lines)
- The loop continues until the LLM says "I'm done" (no more tool calls needed)
- Conversation history is managed carefully to stay within token limits
- This is the #1 section to understand before building your own agent

---

**Previous:** [01 — Architecture →](../01-architecture/INDEX.md) | **Next:** [03 — LLM Client →](../03-llm-client/INDEX.md)
