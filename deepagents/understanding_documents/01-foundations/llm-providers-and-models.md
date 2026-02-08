# LLM Providers and Models

> Prerequisite: [Tool Calling and Function Calling](tool-calling-and-function-calling.md)
>
> Next: [System Prompts and Why They Matter](system-prompts-and-why-they-matter.md)

---

## The Provider Abstraction

A key design goal of Deep Agents (inherited from LangChain) is that the same
agent code should work with different LLM providers. You should be able to swap
Claude for GPT-4 for Gemini without rewriting your agent logic.

This is achieved through **provider abstraction**: a common interface
(`BaseChatModel`) that all providers implement, with provider-specific details
hidden behind the abstraction.

```
Your Agent Code
      |
      v
+-------------------+
| BaseChatModel     |  <-- Common interface
| .invoke()         |
| .astream()        |
| .bind_tools()     |
+-------------------+
      |
      +--> ChatAnthropic (Claude)
      +--> ChatOpenAI (GPT-4, GPT-4o)
      +--> ChatGoogleGenerativeAI (Gemini)
      +--> ChatVertexAI (Google Cloud)
      +--> ChatBedrock (AWS)
      +--> ... and many more
```

---

## How Deep Agents Selects a Model

### The `init_chat_model()` Shortcut

LangChain provides `init_chat_model()`, a convenience function that creates the
right model class from a string identifier. The format is `provider:model_name`:

```python
from langchain.chat_models import init_chat_model

# Anthropic
model = init_chat_model("anthropic:claude-sonnet-4-5-20250929")

# OpenAI
model = init_chat_model("openai:gpt-4o")

# Google
model = init_chat_model("google_genai:gemini-2.0-flash")
```

This is how Deep Agents handles the `model` parameter in `create_deep_agent()`.
From `libs/deepagents/deepagents/graph.py`:

```python
def create_deep_agent(model=None, ...):
    if model is None:
        model = get_default_model()     # Uses the default
    elif isinstance(model, str):
        model = init_chat_model(model)  # "provider:model" string
    # else: model is already a BaseChatModel instance
```

This means users can invoke Deep Agents in three ways:

```python
# 1. Use the default (Claude Sonnet 4.5)
agent = create_deep_agent()

# 2. Specify a model string
agent = create_deep_agent(model="openai:gpt-4o")

# 3. Pass a pre-configured model instance
from langchain_anthropic import ChatAnthropic
model = ChatAnthropic(model_name="claude-sonnet-4-5-20250929", max_tokens=20000)
agent = create_deep_agent(model=model)
```

### The Default: `get_default_model()`

Deep Agents has a specific default model configured in
`libs/deepagents/deepagents/graph.py`, lines 38-47:

```python
def get_default_model() -> ChatAnthropic:
    """Get the default model for deep agents.

    Returns:
        `ChatAnthropic` instance configured with Claude Sonnet 4.5.
    """
    return ChatAnthropic(
        model_name="claude-sonnet-4-5-20250929",
        max_tokens=20000,
    )
```

Key details:
- **Model**: Claude Sonnet 4.5 (`claude-sonnet-4-5-20250929`)
- **Max output tokens**: 20,000 (generous for long code generation and detailed
  analysis)
- **Provider class**: `ChatAnthropic` from `langchain_anthropic`

---

## Model Capabilities That Matter for Agents

Not all LLMs are equally suitable for agentic workloads. Here are the
capabilities that matter most:

### 1. Tool Calling Support

This is the most critical capability. The model must natively support
structured tool calling (outputting JSON tool calls as part of its response).

Most modern models support this:
- Anthropic: Claude 3+
- OpenAI: GPT-4+
- Google: Gemini 1.5+

Without tool calling support, the agent loop cannot function. Deep Agents
explicitly warns about this in the docstring:

```python
def create_deep_agent(...):
    """Create a deep agent.

    !!! warning "Deep agents require a LLM that supports tool calling!"
    ...
    """
```

### 2. Context Window Size

The **context window** is the maximum number of tokens the model can process
in a single request (input + output combined). This determines how much
conversation history, file content, and tool results the agent can work with.

| Model                   | Context Window  |
|-------------------------|-----------------|
| Claude Sonnet 4.5       | 200,000 tokens  |
| GPT-4o                  | 128,000 tokens  |
| Gemini 2.0 Flash        | 1,000,000 tokens|

A larger context window means the agent can:
- Read larger files without pagination
- Maintain longer conversation histories
- Handle more complex multi-step tasks

Deep Agents' summarization middleware monitors context usage and triggers at
85% of the window, offloading old messages to disk (see
[System Prompts and Why They Matter](system-prompts-and-why-they-matter.md) for more).

### 3. Streaming Support

**Streaming** means the model sends its response incrementally (token by token)
rather than waiting until the entire response is generated. This is critical
for a CLI because:

- Users see output appearing in real time (no waiting for long responses)
- Tool calls can begin executing as soon as they are fully received
- The TUI can show a live typing indicator

Deep Agents uses `astream()` for streaming via LangGraph.

### 4. Max Output Tokens

The maximum number of tokens the model can generate in a single response.
Deep Agents sets this to **20,000** for Claude Sonnet 4.5, which is generous
enough for:
- Long code generation (writing entire files)
- Detailed analysis with multiple tool calls
- Complex reasoning chains

If the limit is too low, the model's response may be cut off mid-tool-call or
mid-explanation.

### 5. Model Profiles

LangChain models can have a **profile** -- a dictionary of metadata including
`max_input_tokens`. Deep Agents uses this profile to compute dynamic
summarization defaults:

```python
# From libs/deepagents/deepagents/middleware/summarization.py
def _compute_summarization_defaults(model):
    has_profile = (
        model.profile is not None
        and "max_input_tokens" in model.profile
    )

    if has_profile:
        return {
            "trigger": ("fraction", 0.85),   # 85% of context window
            "keep": ("fraction", 0.10),       # Keep 10% after summarization
        }
    return {
        "trigger": ("tokens", 170000),        # Fixed fallback
        "keep": ("messages", 6),              # Keep last 6 messages
    }
```

When a model has a profile, Deep Agents uses fraction-based thresholds (85% of
whatever the context window is). When a model lacks a profile (e.g., a custom
or local model), it falls back to fixed token counts.

---

## Provider-Specific Features

While the abstraction tries to hide provider differences, some features are
provider-specific:

### Anthropic Prompt Caching

Anthropic offers **prompt caching** -- a feature where frequently-repeated
parts of the prompt (like the system prompt and tool definitions) are cached
server-side, reducing latency and cost on subsequent requests.

Deep Agents uses `AnthropicPromptCachingMiddleware` to enable this:

```python
from langchain_anthropic.middleware import AnthropicPromptCachingMiddleware

# In the middleware stack:
AnthropicPromptCachingMiddleware(unsupported_model_behavior="ignore")
```

The `unsupported_model_behavior="ignore"` parameter means this middleware is a
no-op when using non-Anthropic models, so it is safe to include in the default
stack.

### Provider Authentication

Each provider requires its own API key:

| Provider   | Environment Variable            |
|------------|---------------------------------|
| Anthropic  | `ANTHROPIC_API_KEY`             |
| OpenAI     | `OPENAI_API_KEY`                |
| Google     | `GOOGLE_API_KEY`                |

LangChain handles this automatically -- the provider-specific classes read from
the appropriate environment variable.

---

## Switching Models in Practice

Because of the provider abstraction, switching models is trivial:

```python
# Default: Claude Sonnet 4.5
agent = create_deep_agent()

# Switch to OpenAI
agent = create_deep_agent(model="openai:gpt-4o")

# Switch to Google
agent = create_deep_agent(model="google_genai:gemini-2.0-flash")

# Use a local model via Ollama
agent = create_deep_agent(model="ollama:llama3.1")
```

However, be aware that:
1. Not all models are equally capable at tool calling
2. Some models may not support parallel tool calls
3. Context window sizes vary dramatically
4. Summarization thresholds adjust automatically via model profiles
5. `AnthropicPromptCachingMiddleware` only benefits Anthropic models

The default (Claude Sonnet 4.5) was chosen because it excels at tool calling,
has a large context window (200k tokens), supports streaming, and offers prompt
caching -- all critical capabilities for an agentic coding CLI.

---

## Summary

1. Deep Agents supports any LLM provider via LangChain's `BaseChatModel` abstraction
2. Models are specified as `"provider:model_name"` strings or pre-built instances
3. The default is Claude Sonnet 4.5 with 20k max output tokens, configured in `get_default_model()`
4. Critical model capabilities: tool calling, context window size, streaming, max output tokens
5. Summarization thresholds adapt automatically based on model profiles
6. Provider-specific features (like Anthropic prompt caching) are handled gracefully via middleware

---

> Next: [System Prompts and Why They Matter](system-prompts-and-why-they-matter.md) -- The instructions that shape agent behavior.
