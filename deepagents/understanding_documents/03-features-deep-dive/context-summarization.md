# Context Summarization

The context summarization system manages the agent's context window by intelligently
compressing older conversation messages while preserving recent context and offloading
full history to persistent storage.

**Source file:** `libs/deepagents/deepagents/middleware/summarization.py`

## Overview

`SummarizationMiddleware` extends LangChain's `BaseSummarizationMiddleware` (imported from
`langchain.agents.middleware.summarization`) and adds two capabilities on top of
the base class:

1. **Tool argument truncation** -- large `write_file`/`edit_file` arguments in old
   messages are replaced with a short placeholder before summarization is even considered.
2. **History offloading** -- evicted messages are persisted to a markdown file on the
   backend so the agent can refer back to them if needed.

## Trigger Mechanisms

Summarization triggers determine *when* the middleware activates. Three trigger types
are supported through the `ContextSize` union type:

| Type | Format | Example | Meaning |
|------|--------|---------|---------|
| `fraction` | `("fraction", float)` | `("fraction", 0.85)` | 85% of the model's `max_input_tokens` |
| `tokens` | `("tokens", int)` | `("tokens", 170000)` | Fixed token count threshold |
| `messages` | `("messages", int)` | `("messages", 50)` | Fixed message count threshold |

The `keep` parameter uses the same union type to control how many recent messages
are preserved after summarization.

### Default Computation

The function `_compute_summarization_defaults(model)` at **summarization.py:91-127**
determines defaults based on whether the model has a profile with `max_input_tokens`:

```
If model.profile exists and contains max_input_tokens (int):
    trigger  = ("fraction", 0.85)
    keep     = ("fraction", 0.10)
    truncate_args_settings.trigger = ("fraction", 0.85)
    truncate_args_settings.keep    = ("fraction", 0.10)

Otherwise (no profile available):
    trigger  = ("tokens", 170000)
    keep     = ("messages", 6)
    truncate_args_settings.trigger = ("messages", 20)
    truncate_args_settings.keep    = ("messages", 20)
```

This logic is invoked in `graph.py` when constructing the middleware stack, so every
deep agent automatically gets model-appropriate summarization defaults.

## Argument Truncation (TruncateArgsSettings)

Before checking whether summarization should happen, the middleware truncates large
tool call arguments in older messages. This is a lighter-weight optimization that
can prevent unnecessary full summarization.

**Source:** `TruncateArgsSettings` TypedDict at **summarization.py:67-80**

```python
class TruncateArgsSettings(TypedDict, total=False):
    trigger: ContextSize | None       # When to start truncating
    keep: ContextSize                  # How many recent messages to protect
    max_length: int                    # Default: 2000 characters
    truncation_text: str               # Default: "...(argument truncated)"
```

**How it works:**

1. Only `AIMessage` objects with `tool_calls` are candidates.
2. Only `write_file` and `edit_file` tool calls are truncated (at **summarization.py:482**).
3. For each matching tool call, any string argument longer than `max_length` (default 2000)
   is replaced with the first 20 characters plus the `truncation_text`.
4. Messages within the `keep` window are never truncated.

## The Complete Summarization Process

The core logic lives in `before_model()` at **summarization.py:648-726**. Here is the
step-by-step flow:

### Step 1: Truncate Large Tool Arguments

```python
truncated_messages, args_were_truncated = self._truncate_args(messages)
```

The `_truncate_args()` method (summarization.py:453-501):
- Checks if the truncation trigger threshold has been reached.
- Determines a cutoff index based on the `keep` policy.
- For messages before the cutoff, scans `AIMessage.tool_calls` for `write_file`
  and `edit_file` calls with arguments exceeding `max_length`.
- Returns the (possibly modified) message list and a boolean flag.

### Step 2: Check Summarization Threshold

```python
total_tokens = self.token_counter(truncated_messages)
should_summarize = self._should_summarize(truncated_messages, total_tokens)
```

If only truncation happened but the summarization threshold is not met, the
middleware returns the truncated messages without summarizing.

### Step 3: Partition Messages

```python
cutoff_index = self._determine_cutoff_index(truncated_messages)
messages_to_summarize, preserved_messages = self._partition_messages(
    truncated_messages, cutoff_index
)
```

Messages are split into two groups:
- **messages_to_summarize**: older messages that will be evicted
- **preserved_messages**: recent messages that are kept verbatim

### Step 4: Offload to Backend

```python
backend = self._get_backend(state, runtime)
file_path = self._offload_to_backend(backend, messages_to_summarize)
```

The `_offload_to_backend()` method (summarization.py:503-572):
1. Filters out any previous summary messages (to avoid redundant storage during
   chained summarization events).
2. Reads existing content from the history file (if any) via `backend.download_files()`.
3. Appends a new timestamped section: `## Summarized at {ISO timestamp}`.
4. Writes (for new files) or edits (for existing files) via the backend.
5. Returns the file path on success, or `None` on failure.

The history file path follows the pattern: `/conversation_history/{thread_id}.md`

### Step 5: Generate Summary via LLM

```python
summary = self._create_summary(messages_to_summarize)
```

This delegates to the base class method which invokes the configured LLM
with `DEFAULT_SUMMARY_PROMPT` to produce a condensed summary of the evicted messages.

### Step 6: Construct Summary Message

```python
new_messages = self._build_new_messages_with_path(summary, file_path)
```

The replacement message (summarization.py:313-344) is a `HumanMessage` with this content
template:

    You are in the middle of a conversation that has been summarized.

    The full conversation history has been saved to /conversation_history/{thread_id}.md
    should you need to refer back to it for details.

    A condensed summary follows:

    <summary>
    {summary text}
    </summary>

The message is marked with `additional_kwargs={"lc_source": "summarization"}` so that
subsequent summarization events can identify and filter it out (avoiding re-offloading
summary messages).

### Step 7: Return Updated State

```python
return {
    "messages": [
        RemoveMessage(id=REMOVE_ALL_MESSAGES),
        *new_messages,
        *preserved_messages,
    ]
}
```

`REMOVE_ALL_MESSAGES` is a LangGraph sentinel that clears the entire message history,
followed by the summary message and the preserved recent messages.

## Summarization Flow Diagram

```
                        before_model() called
                              |
                              v
                   +---------------------+
                   | Step 1: Truncate    |
                   | large tool args in  |
                   | old messages        |
                   +---------------------+
                              |
                              v
                   +---------------------+
                   | Step 2: Check if    |
                   | summarization       |
                   | threshold reached   |
                   +---------------------+
                         /         \
                   (no) /           \ (yes)
                       v             v
              +---------------+  +---------------------+
              | Return        |  | Step 3: Partition   |
              | truncated     |  | messages into       |
              | msgs only     |  | old + preserved     |
              | (or None)     |  +---------------------+
              +---------------+           |
                                          v
                               +---------------------+
                               | Step 4: Offload old |
                               | messages to backend |
                               | as markdown file    |
                               +---------------------+
                                          |
                                          v
                               +---------------------+
                               | Step 5: Generate    |
                               | LLM summary of      |
                               | old messages        |
                               +---------------------+
                                          |
                                          v
                               +---------------------+
                               | Step 6: Build       |
                               | HumanMessage with   |
                               | summary + file ref  |
                               +---------------------+
                                          |
                                          v
                               +---------------------+
                               | Step 7: Return      |
                               | [REMOVE_ALL,        |
                               |  summary_msg,       |
                               |  preserved_msgs]    |
                               +---------------------+
```

## Thread ID Resolution

The `_get_thread_id()` method at **summarization.py:246-268** resolves the thread
identifier used for naming the history file:

1. Calls `langgraph.config.get_config()` to access the `RunnableConfig` from
   LangGraph's context variable.
2. Extracts `config["configurable"]["thread_id"]`.
3. If not available (e.g., not in a runnable context), generates a fallback:
   `session_{uuid4_hex[:8]}` (e.g., `session_a1b2c3d4`).

## History File Format

Each summarization event appends to the same file, creating a running log.
The format looks like this:

    ## Summarized at 2025-03-15T10:30:00+00:00

    Human: Can you help me with my Python project?
    AI: Of course! What would you like to work on?
    Human: I need to refactor the authentication module.
    ...

    ## Summarized at 2025-03-15T11:45:00+00:00

    Human: Now let us work on the database layer.
    AI: Sure, I will start by reading the current models.
    ...

The `get_buffer_string()` function from `langchain_core.messages` converts the
message objects into a human-readable text representation for storage.

## Chained Summarization

When a long conversation triggers summarization multiple times, the middleware
handles this gracefully:

1. The summary `HumanMessage` from the first summarization is detected via its
   `lc_source` marker in `_is_summary_message()` (summarization.py:281-296).
2. `_filter_summary_messages()` removes it from the messages being offloaded,
   since those original messages are already stored in the history file.
3. The new summarization creates a fresh summary of both the old summary context
   and the newer messages.

## Async Support

The middleware provides full async variants of all operations:
- `abefore_model()` at summarization.py:729-810
- `_aoffload_to_backend()` at summarization.py:574-645

These use `await backend.adownload_files()`, `await backend.awrite()`,
`await backend.aedit()`, and `await self._acreate_summary()` respectively.

## Constructor Parameters

The `SummarizationMiddleware.__init__()` at **summarization.py:133-213** accepts:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `model` | `str` or `BaseChatModel` | required | LLM for generating summaries |
| `backend` | `BACKEND_TYPES` | required | Backend for persisting history |
| `trigger` | `ContextSize` or `None` | `None` | When to trigger summarization |
| `keep` | `ContextSize` | `("messages", 20)` | How much recent context to preserve |
| `token_counter` | `TokenCounter` | `count_tokens_approximately` | Token counting function |
| `summary_prompt` | `str` | `DEFAULT_SUMMARY_PROMPT` | Prompt for LLM summarization |
| `trim_tokens_to_summarize` | `int` or `None` | `4000` | Max tokens for summary generation |
| `history_path_prefix` | `str` | `"/conversation_history"` | Path prefix for history files |
| `truncate_args_settings` | `TruncateArgsSettings` or `None` | `None` | Argument truncation config |

## Integration with Deep Agents

In `graph.py`, summarization is wired into both the main agent and subagent middleware
stacks. The `_compute_summarization_defaults(model)` function is called to determine
appropriate settings, and the middleware is instantiated with:

```python
SummarizationMiddleware(
    model=model,
    backend=backend,
    trigger=summarization_defaults["trigger"],
    keep=summarization_defaults["keep"],
    trim_tokens_to_summarize=None,
    truncate_args_settings=summarization_defaults["truncate_args_settings"],
)
```

Setting `trim_tokens_to_summarize=None` disables the token limit on the summary
input, allowing the full set of evicted messages to be summarized.
