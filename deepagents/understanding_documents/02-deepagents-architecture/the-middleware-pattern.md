# The Middleware Pattern

## What is Middleware?

In Deep Agents, **middleware** is a series of composable layers that wrap the agent loop.
Each middleware can:

1. **Inject tools** -- add `StructuredTool` instances (e.g., `ls`, `read_file`, `task`)
2. **Inject system prompt sections** -- append instructions to the system message
3. **Wrap model calls** -- intercept and modify requests/responses to the LLM
4. **Wrap tool calls** -- intercept and modify tool executions
5. **Run setup logic** -- execute one-time initialization before the agent starts

Middleware is assembled into an ordered stack. Each layer processes in sequence, with the
innermost handler being the actual LLM call or tool execution.

**Code reference:** `libs/deepagents/deepagents/graph.py:226-255`

---

## Middleware Stack Assembly

The middleware stack is built in `create_deep_agent()` at `graph.py:226-255`. The order
matters -- each middleware wraps those that come after it.

### Full Execution Order (1-10)

```
                     ┌─────────────────────────────────────────────────┐
                     │         create_deep_agent() middleware stack     │
                     └─────────────────────────────────────────────────┘

  Position   Middleware                          What It Does
  --------   ---------------------------------  ----------------------------------------
  1          TodoListMiddleware()                Task tracking via write_todos tool.
                                                 Always present.

  2          MemoryMiddleware(backend, sources)  Loads AGENTS.md files from backend,
             [OPTIONAL: if memory != None]       injects <agent_memory> XML block into
                                                 system prompt.

  3          SkillsMiddleware(backend, sources)  Discovers skills from SKILL.md files,
             [OPTIONAL: if skills != None]       injects skill names/descriptions/paths
                                                 into system prompt.

  4          FilesystemMiddleware(backend)       File tools: ls, read_file, write_file,
                                                 edit_file, glob, grep, execute.
                                                 Injects FILESYSTEM_SYSTEM_PROMPT and
                                                 EXECUTION_SYSTEM_PROMPT.

  5          SubAgentMiddleware(backend,         task tool for spawning subagents.
                subagents)                       Injects TASK_SYSTEM_PROMPT with
                                                 subagent descriptions.

  6          SummarizationMiddleware(model,      Context window management. Offloads
                backend, trigger, keep)          old messages to backend, generates
                                                 summary when threshold exceeded.

  7          AnthropicPromptCachingMiddleware    Optimizes Anthropic API costs by
             (unsupported_model_behavior=        enabling prompt caching. Silently
              "ignore")                          ignores non-Anthropic models.

  8          PatchToolCallsMiddleware()          Repairs dangling tool calls in message
                                                 history (tool_call without matching
                                                 ToolMessage) by injecting cancellation
                                                 messages.

  9          User-provided middleware            Any additional middleware passed via
             [OPTIONAL: if middleware != ()]      the middleware= parameter.

  10         HumanInTheLoopMiddleware            Pauses execution for human approval
             (interrupt_on)                      before specified tool calls.
             [OPTIONAL: if interrupt_on          Requires a checkpointer.
              != None]
```

### Code That Builds the Stack

```python
# libs/deepagents/deepagents/graph.py:226-255

deepagent_middleware: list[AgentMiddleware] = [
    TodoListMiddleware(),                    # 1. Task tracking
]
if memory is not None:
    deepagent_middleware.append(              # 2. Memory (optional)
        MemoryMiddleware(backend=backend, sources=memory)
    )
if skills is not None:
    deepagent_middleware.append(              # 3. Skills (optional)
        SkillsMiddleware(backend=backend, sources=skills)
    )
deepagent_middleware.extend([
    FilesystemMiddleware(backend=backend),    # 4. File operations
    SubAgentMiddleware(                       # 5. Subagent spawning
        backend=backend, subagents=all_subagents,
    ),
    SummarizationMiddleware(                 # 6. Context summarization
        model=model, backend=backend,
        trigger=..., keep=...,
    ),
    AnthropicPromptCachingMiddleware(        # 7. Prompt caching
        unsupported_model_behavior="ignore"
    ),
    PatchToolCallsMiddleware(),              # 8. Tool call patching
])
if middleware:
    deepagent_middleware.extend(middleware)   # 9. User middleware
if interrupt_on is not None:
    deepagent_middleware.append(              # 10. Human-in-the-loop
        HumanInTheLoopMiddleware(interrupt_on=interrupt_on)
    )
```

---

## Middleware Interface Hooks

Every middleware extends `AgentMiddleware` (from `langchain.agents.middleware.types`).
The available hooks are:

### `before_agent(state, runtime, config)`

Runs **once** before the agent loop begins. Used for one-time setup like loading
memory files or discovering skills.

```python
def before_agent(self, state, runtime, config) -> StateUpdate | None:
    """Load resources and return state updates."""
```

**Used by:** `MemoryMiddleware` (loads AGENTS.md), `SkillsMiddleware` (scans skill dirs),
`PatchToolCallsMiddleware` (repairs dangling tool calls).

### `wrap_model_call(request, handler)` / `awrap_model_call()`

Wraps **each LLM invocation**. Can modify the request (system prompt, tools, messages)
and/or post-process the response.

```python
def wrap_model_call(self, request: ModelRequest, handler) -> ModelResponse:
    # Modify request before LLM call
    modified_request = request.override(system_message=new_msg)
    # Call the next handler in the chain
    return handler(modified_request)
```

**Used by:** `FilesystemMiddleware` (injects filesystem prompt, filters execute tool),
`MemoryMiddleware` (injects `<agent_memory>`), `SkillsMiddleware` (injects skills list),
`SubAgentMiddleware` (injects task instructions).

### `wrap_tool_call(request, handler)` / `awrap_tool_call()`

Wraps **each tool execution**. Can intercept, modify, or replace tool results.

```python
def wrap_tool_call(self, request: ToolCallRequest, handler) -> ToolMessage | Command:
    result = handler(request)
    # Post-process: evict large results to filesystem
    return self._intercept_large_tool_result(result, request.runtime)
```

**Used by:** `FilesystemMiddleware` (evicts large tool results to filesystem when they
exceed the token threshold).

### `modify_request(request)`

Modifies a `ModelRequest` without wrapping. Simpler than `wrap_model_call` when you
only need to alter the request, not the response.

```python
def modify_request(self, request: ModelRequest) -> ModelRequest:
    return request.override(system_message=new_system_message)
```

**Used by:** `MemoryMiddleware`, `SkillsMiddleware`.

### `before_model(state, runtime)` (from base `SummarizationMiddleware`)

Runs before each model invocation to handle context window management. Different from
`wrap_model_call` in that it operates on state directly.

**Used by:** `SummarizationMiddleware` (truncates args, offloads history, generates
summaries).

---

## How Middleware Injects Tools

Each middleware that provides tools creates `StructuredTool` instances in its `__init__`
method and sets them on `self.tools`:

```python
class FilesystemMiddleware(AgentMiddleware):
    def __init__(self, *, backend=None, ...):
        self.tools = [
            self._create_ls_tool(),
            self._create_read_file_tool(),
            self._create_write_file_tool(),
            self._create_edit_file_tool(),
            self._create_glob_tool(),
            self._create_grep_tool(),
            self._create_execute_tool(),
        ]
```

Each tool is created via `StructuredTool.from_function()` with both sync and async
implementations:

```python
def _create_ls_tool(self) -> BaseTool:
    def sync_ls(runtime: ToolRuntime, path: Annotated[str, "..."]) -> str:
        resolved_backend = self._get_backend(runtime)
        infos = resolved_backend.ls_info(validated_path)
        ...

    async def async_ls(runtime: ToolRuntime, path: Annotated[str, "..."]) -> str:
        resolved_backend = self._get_backend(runtime)
        infos = await resolved_backend.als_info(validated_path)
        ...

    return StructuredTool.from_function(
        name="ls",
        description=LIST_FILES_TOOL_DESCRIPTION,
        func=sync_ls,
        coroutine=async_ls,
    )
```

**Tools by middleware:**

| Middleware            | Tools                                                         |
|-----------------------|---------------------------------------------------------------|
| `TodoListMiddleware`  | `write_todos`                                                 |
| `FilesystemMiddleware`| `ls`, `read_file`, `write_file`, `edit_file`, `glob`, `grep`, `execute` |
| `SubAgentMiddleware`  | `task`                                                        |

---

## How Middleware Injects System Prompts

All middleware that modify the system prompt use a shared utility function:

**File:** `libs/deepagents/deepagents/middleware/_utils.py`

```python
def append_to_system_message(system_message: SystemMessage | None, text: str) -> SystemMessage:
    new_content = list(system_message.content_blocks) if system_message else []
    if new_content:
        text = f"\n\n{text}"
    new_content.append({"type": "text", "text": text})
    return SystemMessage(content=new_content)
```

This appends a new text content block to the existing `SystemMessage`, preserving any
multimodal content blocks that may already exist. Each middleware calls this in its
`wrap_model_call` or `modify_request` hook.

**Injection pattern:**

```python
# In wrap_model_call:
new_system_message = append_to_system_message(request.system_message, my_prompt)
request = request.override(system_message=new_system_message)
return handler(request)
```

---

## Middleware Wrapping Visualization

```
User Message
    │
    v
┌────────────────────────────────────────────┐
│  before_agent() runs for each middleware    │
│  (MemoryMiddleware loads AGENTS.md,        │
│   SkillsMiddleware discovers skills,       │
│   PatchToolCallsMiddleware fixes history)  │
└────────────────────────────────────────────┘
    │
    v
┌────────────────────────────────────────────┐
│  wrap_model_call() chain (onion model)     │
│                                            │
│  TodoList → Memory → Skills → Filesystem   │
│  → SubAgent → Summarization → Anthropic    │
│  → PatchToolCalls → User → HITL            │
│           │                                │
│           v                                │
│     ┌──────────┐                           │
│     │  LLM     │  <-- actual model call    │
│     └──────────┘                           │
└────────────────────────────────────────────┘
    │
    │ (if tool calls in response)
    v
┌────────────────────────────────────────────┐
│  wrap_tool_call() chain                    │
│                                            │
│  Filesystem (eviction check)               │
│           │                                │
│           v                                │
│     ┌──────────┐                           │
│     │  Tool    │  <-- actual tool exec     │
│     └──────────┘                           │
└────────────────────────────────────────────┘
    │
    v
  Loop back to wrap_model_call() or return final AIMessage
```

---

## Subagent Middleware Stack

Subagents (including the built-in general-purpose subagent) receive their own middleware
stack, built at `graph.py:155-168`:

```
1. TodoListMiddleware()
2. FilesystemMiddleware(backend)
3. SummarizationMiddleware(model, backend, trigger, keep)
4. AnthropicPromptCachingMiddleware(unsupported_model_behavior="ignore")
5. PatchToolCallsMiddleware()
6. SkillsMiddleware(backend, sources)  [optional, if skills provided]
7. HumanInTheLoopMiddleware(interrupt_on)  [optional]
```

Note that subagents do **not** get `MemoryMiddleware` or `SubAgentMiddleware` -- they
cannot recursively spawn sub-subagents, and they load skills independently.

---

## Related Documentation

- [Project Overview](./project-overview.md)
- [Agent Loop in Detail](./agent-loop-in-detail.md) -- Full trace through the execution flow
- [System Prompt Construction](./system-prompt-construction.md) -- What each middleware injects
- [Backends and Protocols](./backends-and-protocols.md) -- How backends power the middleware
