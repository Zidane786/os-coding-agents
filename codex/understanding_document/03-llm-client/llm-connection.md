# LLM Connection

## How Codex Talks to the LLM

The LLM client is the component that sends your conversation to the language model and receives its response. It's the bridge between your local agent and the cloud (or local) model.

---

## Architecture

**File:** `codex-rs/core/src/client.rs`

The client is split into two layers:

### ModelClient (Session-Scoped)
Lives for the entire session (from when you start Codex to when you quit).

**Holds:**
- Authentication credentials (API key or OAuth token)
- Provider configuration (which API to call)
- Conversation ID (for session continuity on the server side)
- Feature flags that affect API behavior

**Why session-scoped:** Auth and provider don't change during a session. You authenticate once and reuse.

### ModelClientSession (Turn-Scoped)
Created fresh for each turn, but reuses connections within a turn.

**Holds:**
- Active WebSocket connection (lazily established)
- `x-codex-turn-state` header (for sticky routing — ensures all requests in a turn go to the same server)
- Turn-specific metadata

**Why turn-scoped:** Each turn might need different routing or connection state. But within a turn, reusing the connection is more efficient.

---

## Transport: WebSocket vs HTTPS

Codex uses **two transport mechanisms** to communicate with the API:

### WebSocket (Primary)
```
Client ←──WebSocket──→ OpenAI API
        persistent, bidirectional
```

- **How:** Opens a WebSocket connection with header `OpenAI-Beta: responses_websockets=2026-02-04`
- **Why:** Lower latency for streaming. The connection stays open, so there's no HTTP overhead per message.
- **When:** Default for OpenAI provider when `supports_websockets` is true

### HTTPS (Fallback)
```
Client ──HTTP POST──→ OpenAI API
       ←──SSE stream──
```

- **How:** Standard HTTPS POST with Server-Sent Events (SSE) response
- **Why:** Works everywhere, no WebSocket support needed
- **When:** When WebSocket fails, or for providers that don't support WebSocket

### The Fallback Logic
1. Try WebSocket connection
2. If it fails (network, firewall, provider doesn't support it) → fall back to HTTPS
3. HTTPS always works as a baseline

---

## The API: OpenAI Responses API

Codex uses the **Responses API**, which is OpenAI's newer API format (replacing the Chat Completions API for tool-use scenarios).

### What the Request Looks Like

```json
{
  "model": "gpt-4o",
  "input": [
    {"role": "system", "content": "You are a coding assistant..."},
    {"role": "user", "content": "fix the bug in auth.rs"},
    {"role": "assistant", "content": "I'll read the file first."},
    {"type": "function_call", "name": "read_file", "arguments": "{\"path\": \"auth.rs\"}"},
    {"type": "function_call_output", "output": "contents of auth.rs..."}
  ],
  "tools": [
    {"type": "function", "name": "shell", "description": "...", "parameters": {...}},
    {"type": "function", "name": "read_file", "description": "...", "parameters": {...}},
    {"type": "function", "name": "apply_patch", "description": "...", "parameters": {...}}
  ],
  "stream": true
}
```

### What the Response Stream Looks Like

```
event: response.created
data: {"id": "resp_123", "status": "in_progress"}

event: response.output_item.added
data: {"type": "message", "role": "assistant"}

event: response.output_text.delta
data: {"delta": "I can see the bug"}

event: response.output_text.delta
data: {"delta": " — there's a missing null check"}

event: response.output_item.done
data: {"type": "function_call", "name": "apply_patch", "arguments": "..."}

event: response.completed
data: {"usage": {"input_tokens": 5000, "output_tokens": 200}}
```

---

## Authentication

**File:** `codex-rs/login/`

Three authentication methods:

### 1. API Key (Simplest)
```bash
export OPENAI_API_KEY="sk-..."
codex
```
The key is sent as `Authorization: Bearer sk-...` header.

### 2. ChatGPT OAuth Login
```bash
codex login
```
Opens a browser for OAuth flow. Tokens stored in OS keyring.

### 3. Device Code Flow
For environments without a browser. Displays a code to enter on a website.

---

## Key Headers

| Header | Purpose |
|--------|---------|
| `Authorization: Bearer sk-...` | API authentication |
| `OpenAI-Beta: responses_websockets=...` | Enable WebSocket transport |
| `x-codex-turn-state` | Sticky routing (same server for all requests in a turn) |
| `x-codex-turn-metadata` | Turn metadata (model, features, etc.) |
| `x-responsesapi-include-timing-metrics` | Request timing data in response |

---

## Error Handling & Retries

**Configuration:**
```toml
[model_providers.my_provider]
request_max_retries = 3          # Max retries for failed requests
stream_max_retries = 5           # Max retries for broken streams
stream_idle_timeout_ms = 300000  # 5 minutes before timing out an idle stream
```

**Retry logic:**
1. Request fails → wait, retry up to `request_max_retries`
2. Stream drops mid-response → reconnect, retry up to `stream_max_retries`
3. Stream idle for too long → timeout, report error

---

## For Building Your Own

### Python Example (Minimal LLM Client)

```python
import openai

class LLMClient:
    def __init__(self, model="gpt-4o"):
        self.client = openai.OpenAI()  # Uses OPENAI_API_KEY env var
        self.model = model

    def stream(self, messages, tools=None):
        """Send messages to LLM and yield streaming chunks."""
        response = self.client.chat.completions.create(
            model=self.model,
            messages=messages,
            tools=tools,
            stream=True,
        )
        for chunk in response:
            yield chunk

    def complete(self, messages, tools=None):
        """Send messages and get complete response (no streaming)."""
        return self.client.chat.completions.create(
            model=self.model,
            messages=messages,
            tools=tools,
        )
```

**Key decisions for your own client:**
1. **Start without streaming** — Get the logic right first, add streaming later
2. **Use the official SDK** — Don't build HTTP clients from scratch
3. **Add streaming second** — It's important for UX but complicates the code
4. **Retry logic is important** — API calls fail. Handle it.

---

**Previous:** [Conversation Management →](../02-agent-loop/conversation-management.md) | **Next:** [Streaming Responses →](./streaming-responses.md)
