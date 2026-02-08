# Multi-Model Support

## Supported Providers

Codex CLI can connect to multiple LLM providers. This means you're not locked into OpenAI — you can use local models too.

---

## Built-In Providers

### 1. OpenAI (Default)

**File:** `codex-rs/core/src/model_provider_info.rs`

| Setting | Value |
|---------|-------|
| API | OpenAI Responses API |
| Auth | `OPENAI_API_KEY` env var or ChatGPT OAuth |
| Transport | WebSocket (primary), HTTPS (fallback) |
| Models | gpt-4o, o3, o4-mini, etc. |

```bash
# Use OpenAI (default)
export OPENAI_API_KEY="sk-..."
codex "fix the bug"

# Use a specific model
codex -m gpt-4o "fix the bug"
```

### 2. Ollama (Local Open-Source Models)

**File:** `codex-rs/ollama/`

| Setting | Value |
|---------|-------|
| API | OpenAI-compatible API |
| Default Port | 11434 |
| Auth | None (local) |
| Models | llama3, codellama, mistral, etc. |

```bash
# Start Ollama first
ollama serve

# Use with Codex
codex --oss "fix the bug"

# Or specify port
CODEX_OSS_PORT=11434 codex --oss "fix the bug"
```

### 3. LM Studio (Local GUI + API)

**File:** `codex-rs/lmstudio/`

| Setting | Value |
|---------|-------|
| API | OpenAI-compatible API |
| Default Port | 1234 |
| Auth | None (local) |
| Models | Whatever you load in LM Studio |

```bash
# Start LM Studio and load a model, then:
codex --oss --local-provider lmstudio "fix the bug"
```

---

## Custom Providers

You can add any OpenAI-compatible API as a provider in `~/.codex/config.toml`:

```toml
[model_providers.azure]
name = "Azure OpenAI"
base_url = "https://my-resource.openai.azure.com/openai/deployments/gpt-4o"
env_key = "AZURE_OPENAI_API_KEY"        # Env var holding the API key
wire_api = "responses"                    # Protocol: "responses" (required)
supports_websockets = false               # Azure doesn't support WS
query_params = { "api-version" = "2024-02-01" }

[model_providers.together]
name = "Together AI"
base_url = "https://api.together.xyz/v1"
env_key = "TOGETHER_API_KEY"
wire_api = "responses"

[model_providers.local_proxy]
name = "My Local Proxy"
base_url = "http://localhost:8080/v1"
env_key = ""                              # No auth needed
requires_openai_auth = false
```

### Provider Configuration Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Display name shown in UI |
| `base_url` | string | API endpoint URL |
| `env_key` | string | Environment variable containing the API key |
| `wire_api` | string | Must be `"responses"` (the Responses API format) |
| `supports_websockets` | bool | Whether to use WebSocket transport |
| `query_params` | object | Extra URL query parameters |
| `http_headers` | object | Extra HTTP headers (static values) |
| `env_http_headers` | object | Extra HTTP headers (from env vars) |
| `request_max_retries` | int | Max retries for failed requests |
| `stream_max_retries` | int | Max retries for broken streams |
| `stream_idle_timeout_ms` | int | Stream idle timeout in milliseconds |
| `requires_openai_auth` | bool | Whether to use OpenAI auth flow |

---

## How Provider Selection Works

```
CLI flag (-m, --oss, --local-provider)
              │
              ▼
    Config file ([model_providers])
              │
              ▼
    Environment variables (OPENAI_API_KEY, CODEX_OSS_BASE_URL)
              │
              ▼
    Default: OpenAI
```

**Priority:** CLI flags > Config file > Environment variables > Default

---

## For Building Your Own

### Python Multi-Provider Example

```python
from openai import OpenAI

PROVIDERS = {
    "openai": {
        "base_url": "https://api.openai.com/v1",
        "api_key_env": "OPENAI_API_KEY",
        "default_model": "gpt-4o",
    },
    "ollama": {
        "base_url": "http://localhost:11434/v1",
        "api_key_env": None,  # No auth
        "default_model": "llama3",
    },
    "together": {
        "base_url": "https://api.together.xyz/v1",
        "api_key_env": "TOGETHER_API_KEY",
        "default_model": "meta-llama/Llama-3-70b-chat-hf",
    },
}

def get_client(provider_name="openai"):
    config = PROVIDERS[provider_name]
    api_key = os.environ.get(config["api_key_env"], "dummy") if config["api_key_env"] else "dummy"
    return OpenAI(base_url=config["base_url"], api_key=api_key)
```

**Key insight:** Most LLM providers offer an OpenAI-compatible API. You can use the `openai` Python SDK for almost everything — just change `base_url`.

---

**Previous:** [Streaming Responses →](./streaming-responses.md) | **Next:** [Tool Architecture →](../04-tools-system/tool-architecture.md)
