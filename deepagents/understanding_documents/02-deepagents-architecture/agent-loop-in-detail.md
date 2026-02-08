# Agent Loop in Detail

## Overview

This document traces the complete execution path from `create_deep_agent()` through
`agent.invoke()` to the final output. Understanding this flow is essential for
debugging, extending, and optimizing Deep Agents.

**Primary source file:** `libs/deepagents/deepagents/graph.py`

---

## Phase 1: Agent Construction

### Step 1.1 -- Model Initialization

**Code:** `graph.py:144-147`

```python
if model is None:
    model = get_default_model()      # ChatAnthropic(model_name="claude-sonnet-4-5-20250929", max_tokens=20000)
elif isinstance(model, str):
    model = init_chat_model(model)   # "openai:gpt-4o" -> ChatOpenAI(model="gpt-4o")
```

Three paths:
1. `None` -> default `ChatAnthropic` with Claude Sonnet 4.5, 20k max tokens
2. `str` -> `init_chat_model()` parses `"provider:model-name"` format
3. `BaseChatModel` instance -> used directly

### Step 1.2 -- Backend Resolution

**Code:** `graph.py:152`

```python
backend = backend if backend is not None else (lambda rt: StateBackend(rt))
```

If no backend provided, defaults to a `StateBackend` factory. This factory will be
called lazily by each middleware when it needs the backend.

### Step 1.3 -- Subagent Stack Construction

**Code:** `graph.py:154-223`

The general-purpose subagent is always created. Its middleware stack:
```
TodoListMiddleware -> FilesystemMiddleware -> SummarizationMiddleware
-> AnthropicPromptCachingMiddleware -> PatchToolCallsMiddleware
-> [SkillsMiddleware if skills provided]
-> [HumanInTheLoopMiddleware if interrupt_on provided]
```

User-provided subagents are processed with defaults filled in:
- Model defaults to the main agent's model
- Tools default to the main agent's tools
- Each subagent gets its own base middleware stack

### Step 1.4 -- Main Middleware Stack Assembly

**Code:** `graph.py:226-255`

The middleware stack is built in order (see [The Middleware Pattern](./the-middleware-pattern.md)):

```
1.  TodoListMiddleware()
2.  MemoryMiddleware(backend, sources)        [if memory provided]
3.  SkillsMiddleware(backend, sources)        [if skills provided]
4.  FilesystemMiddleware(backend)
5.  SubAgentMiddleware(backend, subagents)
6.  SummarizationMiddleware(model, backend, trigger, keep)
7.  AnthropicPromptCachingMiddleware(unsupported_model_behavior="ignore")
8.  PatchToolCallsMiddleware()
9.  User-provided middleware                  [if middleware provided]
10. HumanInTheLoopMiddleware(interrupt_on)    [if interrupt_on provided]
```

### Step 1.5 -- System Prompt Construction

**Code:** `graph.py:257-269`

```python
BASE_AGENT_PROMPT = "In order to complete the objective that the user asks of you, you have access to a number of standard tools."

if system_prompt is None:
    final_system_prompt = BASE_AGENT_PROMPT
elif isinstance(system_prompt, SystemMessage):
    # Append BASE_AGENT_PROMPT to content_blocks
    new_content = [*system_prompt.content_blocks, {"type": "text", "text": f"\n\n{BASE_AGENT_PROMPT}"}]
    final_system_prompt = SystemMessage(content=new_content)
else:
    # String: simple concatenation
    final_system_prompt = system_prompt + "\n\n" + BASE_AGENT_PROMPT
```

### Step 1.6 -- LangGraph Compilation

**Code:** `graph.py:271-283`

```python
return create_agent(
    model,
    system_prompt=final_system_prompt,
    tools=tools,
    middleware=deepagent_middleware,
    response_format=response_format,
    context_schema=context_schema,
    checkpointer=checkpointer,
    store=store,
    debug=debug,
    name=name,
    cache=cache,
).with_config({"recursion_limit": 1000})
```

`create_agent()` (from `langchain.agents`) builds a LangGraph `CompiledStateGraph`
with the middleware, tools, and model. The recursion limit of 1000 allows for very
long agent loops (each model call + tool execution = one recursion step).

---

## Phase 2: Agent Invocation

When `agent.invoke(input, config)` is called, LangGraph executes the compiled graph.

### Step 2.1 -- Input Processing

```python
result = agent.invoke(
    {"messages": [{"role": "user", "content": "Find all Python files"}]},
    config={"configurable": {"thread_id": "session-1"}},
)
```

LangGraph:
1. Loads any existing checkpoint for `thread_id`
2. Merges new messages with existing state
3. Prepares the graph execution

### Step 2.2 -- Middleware `before_agent()`

Each middleware's `before_agent()` runs once before the agent loop starts:

```
PatchToolCallsMiddleware.before_agent()
  -> Scans messages for AIMessages with tool_calls missing corresponding ToolMessages
  -> Injects cancellation ToolMessages for any dangling calls
  -> Returns Overwrite(patched_messages)

MemoryMiddleware.before_agent() [if present]
  -> Checks if "memory_contents" already in state (skip if yes)
  -> Resolves backend from factory
  -> Downloads AGENTS.md files from each source path
  -> Returns MemoryStateUpdate(memory_contents={path: content, ...})

SkillsMiddleware.before_agent() [if present]
  -> Checks if "skills_metadata" already in state (skip if yes)
  -> Resolves backend from factory
  -> Scans each source directory for skill dirs containing SKILL.md
  -> Downloads and parses YAML frontmatter from each SKILL.md
  -> Returns SkillsStateUpdate(skills_metadata=[SkillMetadata, ...])
```

### Step 2.3 -- The Main Loop

The agent now enters its main loop, which repeats until the model produces a response
with no tool calls:

```
┌─────────────────────────────────────────────────────────────┐
│                    MAIN AGENT LOOP                           │
│                                                              │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Step A: Summarization before_model()                   │ │
│  │  - Check if messages exceed trigger threshold           │ │
│  │  - Truncate large tool args in old messages             │ │
│  │  - If threshold exceeded:                               │ │
│  │    1. Offload old messages to backend                   │ │
│  │    2. Generate summary                                  │ │
│  │    3. Replace old messages with summary + kept messages  │ │
│  └─────────────────────────────────────────────────────────┘ │
│                          |                                   │
│                          v                                   │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Step B: wrap_model_call() chain                        │ │
│  │                                                         │ │
│  │  Each middleware modifies the ModelRequest:              │ │
│  │  - MemoryMiddleware: appends <agent_memory> block       │ │
│  │  - SkillsMiddleware: appends skills list                │ │
│  │  - FilesystemMiddleware: appends filesystem/exec prompt │ │
│  │    and filters execute tool if not supported            │ │
│  │  - SubAgentMiddleware: appends task usage instructions  │ │
│  │  - AnthropicPromptCachingMiddleware: adds cache markers │ │
│  │                                                         │ │
│  │  Then the LLM is called with the modified request.      │ │
│  └─────────────────────────────────────────────────────────┘ │
│                          |                                   │
│                          v                                   │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Step C: Check response                                 │ │
│  │                                                         │ │
│  │  If AIMessage has NO tool_calls:                        │ │
│  │    -> EXIT LOOP (return final response)                 │ │
│  │                                                         │ │
│  │  If AIMessage HAS tool_calls:                           │ │
│  │    -> Continue to Step D                                │ │
│  └─────────────────────────────────────────────────────────┘ │
│                          |                                   │
│                          v                                   │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Step D: Tool Execution                                 │ │
│  │                                                         │ │
│  │  For each tool_call in the AIMessage:                   │ │
│  │                                                         │ │
│  │  1. wrap_tool_call() chain                              │ │
│  │     - FilesystemMiddleware checks if result is too large│ │
│  │       (> 20k tokens). If so, evicts to filesystem.      │ │
│  │                                                         │ │
│  │  2. Tool function executes                              │ │
│  │     - ls: backend.ls_info(path)                         │ │
│  │     - read_file: backend.read(path, offset, limit)      │ │
│  │     - write_file: backend.write(path, content)          │ │
│  │     - edit_file: backend.edit(path, old, new)           │ │
│  │     - glob: backend.glob_info(pattern, path)            │ │
│  │     - grep: backend.grep_raw(pattern, path, glob)       │ │
│  │     - execute: backend.execute(command)                  │ │
│  │     - task: subagent.invoke(state)                      │ │
│  │     - write_todos: updates todo state                   │ │
│  │                                                         │ │
│  │  3. Tool returns ToolMessage or Command                 │ │
│  │     - ToolMessage: appended to messages                 │ │
│  │     - Command: state update applied (files, messages)    │ │
│  └─────────────────────────────────────────────────────────┘ │
│                          |                                   │
│                          v                                   │
│               Loop back to Step A                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Phase 3: Subagent Invocation

When the agent calls the `task` tool, a subagent is spawned:

### Step 3.1 -- Task Tool Entry

```python
# libs/deepagents/deepagents/middleware/subagents.py:430-446
def task(description, subagent_type, runtime):
    # Validate subagent_type exists
    subagent = subagent_graphs[subagent_type]

    # Build subagent state from parent state
    subagent_state = {k: v for k, v in runtime.state.items()
                      if k not in _EXCLUDED_STATE_KEYS}
    subagent_state["messages"] = [HumanMessage(content=description)]

    # Invoke the subagent
    result = subagent.invoke(subagent_state)
```

### Step 3.2 -- Subagent Execution

The subagent is a fully independent `CompiledStateGraph` with its own:
- Middleware stack (TodoList, Filesystem, Summarization, Prompt Caching, etc.)
- Message history (starts fresh with just the task description)
- Tools (inherited from parent or custom)

The subagent runs its own agent loop until it produces a final AIMessage.

### Step 3.3 -- Result Propagation

```python
# The final message is extracted and returned as a Command
message_text = result["messages"][-1].text.rstrip()
return Command(
    update={
        **state_update,  # File changes propagate back
        "messages": [ToolMessage(message_text, tool_call_id=tool_call_id)],
    }
)
```

The parent agent receives:
- The subagent's final message as a `ToolMessage`
- Any file updates the subagent made (via `state["files"]`)
- Does NOT receive: subagent's intermediate messages, todos, or skills metadata

---

## Phase 4: Output

### Step 4.1 -- Final AIMessage

When the model produces an `AIMessage` with no `tool_calls`, the loop exits. The
final state contains:

```python
{
    "messages": [
        HumanMessage("Find all Python files"),
        AIMessage("...", tool_calls=[{"name": "glob", "args": {"pattern": "**/*.py"}}]),
        ToolMessage("/app/main.py\n/app/utils.py"),
        AIMessage("I found 2 Python files:\n- /app/main.py\n- /app/utils.py"),
    ],
    "files": {...},
    "todos": [...],
}
```

### Step 4.2 -- Checkpointing

If a checkpointer is configured, the final state is saved:
- State is serialized (messages, files, todos)
- Saved under the `thread_id` key
- Available for future `invoke()` calls

### Step 4.3 -- Return Value

```python
result = agent.invoke(input, config)

# Access the final response:
result["messages"][-1].content  # The assistant's final text

# Access file state:
result["files"]                 # All files in the virtual filesystem

# Access todos:
result.get("todos", [])         # Task tracking items
```

---

## Recursion Limit

**Code:** `graph.py:283`

```python
.with_config({"recursion_limit": 1000})
```

The recursion limit of 1000 means the agent can perform up to 1000 iterations of the
model-call-then-tool-call loop. Each iteration typically consists of:
1. One model call (LLM inference)
2. One or more tool executions

If the limit is reached, LangGraph raises a `RecursionError`. This prevents infinite
loops where the agent keeps calling tools without terminating.

---

## Error Handling

### Tool Errors

When a tool raises an exception or returns an error, it is captured as a `ToolMessage`
with the error content. The model then sees the error and can retry or adjust its
approach.

### Dangling Tool Calls

If a previous invocation was interrupted (e.g., process killed during tool execution),
the `PatchToolCallsMiddleware` detects AIMessages with tool calls that lack
corresponding `ToolMessage` responses. It injects cancellation messages:

```python
ToolMessage(
    content="Tool call {name} with id {id} was cancelled - another message came in "
            "before it could be completed.",
    name=tool_call["name"],
    tool_call_id=tool_call["id"],
)
```

### Context Window Overflow

The `SummarizationMiddleware` prevents context overflow by:
1. Monitoring message token count before each model call
2. Triggering summarization when the threshold is exceeded (default: 85% of context)
3. Offloading old messages to backend and replacing with a summary
4. Truncating large tool call arguments (e.g., `write_file` content in old messages)

---

## Execution Trace Example

Here is a complete trace for the prompt "Create a hello.py file":

```
1. invoke({"messages": [HumanMessage("Create a hello.py file")]})

2. before_agent():
   - PatchToolCallsMiddleware: no dangling calls, skip
   - MemoryMiddleware: load /AGENTS.md (if configured)
   - SkillsMiddleware: scan /skills/ (if configured)

3. LOOP ITERATION 1:
   a. SummarizationMiddleware.before_model(): 1 message, below threshold
   b. wrap_model_call():
      - System prompt assembled:
        BASE_AGENT_PROMPT + filesystem prompt + execution prompt + task prompt
      - Model called with tools: [write_todos, ls, read_file, write_file,
        edit_file, glob, grep, execute, task]
   c. Model returns: AIMessage(tool_calls=[{name: "write_file",
      args: {file_path: "/hello.py", content: "print('Hello!')"}}])
   d. Tool execution:
      - wrap_tool_call(): FilesystemMiddleware checks size (small, skip eviction)
      - write_file("/hello.py", "print('Hello!')") -> backend.write(...)
      - StateBackend returns WriteResult(path="/hello.py", files_update={...})
      - Tool wraps into Command(update={"files": {...}, "messages": [ToolMessage]})
   e. State updated: files["/hello.py"] = FileData(...)

4. LOOP ITERATION 2:
   a. SummarizationMiddleware.before_model(): 3 messages, below threshold
   b. wrap_model_call(): system prompt assembled (same as above)
   c. Model returns: AIMessage("I've created hello.py with a simple print statement.")
   d. No tool_calls -> EXIT LOOP

5. Checkpoint saved (if checkpointer configured)

6. Return: {"messages": [..., AIMessage("I've created hello.py...")],
            "files": {"/hello.py": FileData(...)}}
```

---

## Related Documentation

- [The Middleware Pattern](./the-middleware-pattern.md) -- Middleware stack details
- [System Prompt Construction](./system-prompt-construction.md) -- What the model sees
- [State Management and Checkpointing](./state-management-and-checkpointing.md) -- State details
- [Backends and Protocols](./backends-and-protocols.md) -- How tools interact with backends
