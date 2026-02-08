# Architecture Decisions

> **What is this?** The key architecture choices you'll face when building your own agentic CLI, what Kimi CLI chose, and what alternatives exist.

---

## Decision Table

| Decision | Kimi CLI's Choice | Simpler Alternative | Notes |
|----------|------------------|--------------------|----|
| **LLM abstraction** | Custom `kosong` library with `ChatProvider` protocol | Use `litellm` (multi-provider) or a single SDK directly | Kosong gives full control; litellm gives breadth with less work |
| **Tool framework** | Custom `CallableTool2` + Pydantic schemas | Pydantic models + manual dispatch dict | The Pydantic→JSON Schema pattern is universal; the dispatch method varies |
| **Terminal rendering** | Rich + prompt-toolkit | Rich + prompt-toolkit | This is the standard Python choice; no real alternative is better |
| **File editing** | String replacement (`StrReplaceFile`) | String replacement | This is the proven pattern across all agentic CLIs |
| **Agent-UI communication** | Wire (pub-sub event bus) | Direct function calls | Start direct, add Wire when you need multiple UIs |
| **Session storage** | JSONL (append-only) | JSONL | Simple, appendable, human-readable. SQLite is overkill |
| **Context management** | LLM-based summarization | Sliding window (drop oldest messages) | Summarization is better but costs tokens; sliding window is free |
| **Configuration** | TOML config + YAML agent specs | TOML or JSON config | YAML is natural for agent specs; TOML for user config |
| **Tool loading** | Dynamic via importlib + dependency injection | Static registration in a dict | Dynamic is more flexible but harder to debug |
| **Web UI** | FastAPI + React | None (start terminal-only) | Add later if needed |
| **State management** | Zustand (web UI) | Zustand or React context | Zustand is simpler than Redux |
| **Package management** | uv workspace | pip or poetry | uv is fast but newer |

## Detailed Analysis

### LLM Abstraction

**Kimi's approach:** A custom `ChatProvider` protocol that each provider implements. Clean separation, full control, but requires implementing each provider.

**Alternative --- litellm:** A popular library that provides a unified interface to 100+ LLMs. One line change switches providers. Less control, but much less work.

**Recommendation:** Use your LLM SDK directly (e.g., `openai` Python package) to start. Switch to litellm if you need multiple providers. Only build custom abstraction if you need deep control over streaming behavior.

### Tool Definition

**Kimi's approach:** `CallableTool2[Params]` base class with Pydantic model for params. Auto-generates JSON schemas.

**Alternative:** Define tools as plain functions with a decorator:
```python
@tool(name="read_file", description="Read a file")
async def read_file(path: str) -> str:
    ...
```

**Recommendation:** The Pydantic-to-schema pattern is excellent and worth adopting regardless of framework. It's the same approach Claude, ChatGPT, and most frameworks use.

### Wire vs Direct Calls

**Kimi's approach:** Soul publishes events to Wire, UI subscribes independently. Full decoupling.

**Alternative:** Agent functions call UI functions directly:
```python
async def _step(self):
    result = await llm.call(...)
    self.ui.print(result.text)  # Direct call
```

**Recommendation:** Start with direct calls. The Wire adds complexity. Add it when you need either (a) multiple UI frontends or (b) a file-based event log for debugging/replay.

### Context Management

**Kimi's approach:** LLM-based summarization. Older messages are sent to the LLM with a compaction prompt, and the summary replaces them.

**Alternative --- Sliding window:** Simply drop the oldest messages when context is too large. Keep the last N messages.

**Alternative --- Importance scoring:** Use embeddings to score message importance and keep the most relevant ones.

**Recommendation:** Start with a sliding window (simplest). Upgrade to LLM-based summarization when you find the agent losing important context from dropped messages.

### Dynamic vs Static Tool Loading

**Kimi's approach:** Tools referenced by string (`"kimi_cli.tools.file:ReadFile"`), loaded via importlib with dependency injection.

**Alternative:** Register tools directly:
```python
toolset = {"read_file": ReadFileTool(), "shell": ShellTool(approval=approval)}
```

**Recommendation:** Start with static registration. Move to dynamic loading when you have 10+ tools or want user-configurable tool sets.

## Questions to Ask Yourself

Before each decision, ask:

1. **Do I need this now, or am I building for hypothetical future needs?**
   - Start simple. Add complexity only when you feel the pain.

2. **How many users will this have?**
   - Solo tool: keep it simple
   - Team tool: add configuration and flexibility
   - Public tool: add all the polish

3. **Which LLM providers do I need?**
   - One provider: use its SDK directly
   - 2-3 providers: consider litellm
   - Full control needed: build abstraction

4. **Terminal only, or web too?**
   - Terminal only: no Wire needed
   - Both: invest in the Wire pattern early

## Why This Matters

Every architectural decision involves a trade-off between simplicity and flexibility. The best approach is to start simple and add complexity only when you need it. Kimi CLI has all the complexity because it's a production tool with multiple UIs, providers, and deployment targets. Your first version doesn't need that.

---

**Next:** [04_common_pitfalls.md](./04_common_pitfalls.md) --- Mistakes to avoid
