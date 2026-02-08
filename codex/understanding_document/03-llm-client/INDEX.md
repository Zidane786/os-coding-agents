# 03 — LLM Client

**What's in this folder:** How Codex talks to language models — the API client, streaming, authentication, and support for multiple providers (OpenAI, Ollama, LM Studio, custom).

**Read this if:** You want to understand how to connect your own agent to an LLM API, especially with streaming and multi-provider support.

---

## Files

| File | What You'll Learn |
|------|------------------|
| [llm-connection.md](./llm-connection.md) | How the API client is structured, WebSocket vs HTTPS transport, authentication flow, session-scoped vs turn-scoped clients, and the Responses API |
| [streaming-responses.md](./streaming-responses.md) | How streaming works end-to-end — from Server-Sent Events to the typing animation on screen, reconnection logic, and idle timeouts |
| [multi-model-support.md](./multi-model-support.md) | All supported providers (OpenAI, Ollama, LM Studio, custom), how to configure them, environment variables, and wire protocols |

---

## Key Takeaways

- Codex uses **OpenAI's Responses API** (not the older Chat Completions API)
- Transport is **WebSocket-first** with HTTPS fallback
- The client is split into **session-scoped** (auth, provider) and **turn-scoped** (connection, routing)
- Streaming events include text deltas, tool calls, and completion signals
- Multi-provider support is config-driven via `[model_providers]` in config.toml

---

**Previous:** [02 — Agent Loop →](../02-agent-loop/INDEX.md) | **Next:** [04 — Tools System →](../04-tools-system/INDEX.md)
