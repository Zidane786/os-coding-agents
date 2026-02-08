# LangGraph and LangChain Basics

> Prerequisite: [System Prompts and Why They Matter](system-prompts-and-why-they-matter.md)
>
> This is the final document in the Foundations section.

---

## Overview

Deep Agents is built on two frameworks from the LangChain ecosystem:

- **LangChain**: A framework for LLM applications. Provides model wrappers,
  tool definitions, message types, and the basic building blocks.
- **LangGraph**: A state machine runtime built on top of LangChain. Provides
  the agent loop, state management, checkpointing, streaming, and middleware.

Think of it this way:

```
LangChain = the building blocks (bricks, beams, windows)
LangGraph = the architecture (how they fit together into a house)
```

You need to understand both to understand Deep Agents, but you can think of
LangChain as "the library" and LangGraph as "the runtime."

---

## LangChain: The Building Blocks

### Model Wrappers

LangChain provides a unified interface for all LLM providers. Every model
implements `BaseChatModel`:

```python
from langchain_anthropic import ChatAnthropic
from langchain_openai import ChatOpenAI

# Both expose the same interface:
model = ChatAnthropic(model_name="claude-sonnet-4-5-20250929")
model = ChatOpenAI(model="gpt-4o")

# Same methods work on both:
response = model.invoke([HumanMessage("Hello")])
async for chunk in model.astream([HumanMessage("Hello")]):
    print(chunk)
```

The `init_chat_model()` convenience function creates the right class from a
string:

```python
from langchain.chat_models import init_chat_model

model = init_chat_model("anthropic:claude-sonnet-4-5-20250929")
# Automatically creates ChatAnthropic
```

### Message Types

LangChain defines the message types used in conversations:

```python
from langchain_core.messages import (
    SystemMessage,    # Instructions for the LLM (system prompt)
    HumanMessage,     # User input
    AIMessage,        # LLM response (may include tool_calls)
    ToolMessage,      # Result of a tool execution
)
```

These map directly to the agent loop:

```
SystemMessage    -> Step 2 (build the prompt)
HumanMessage     -> Step 1 (user input)
AIMessage        -> Step 3 (LLM response)
ToolMessage      -> Step 5/7 (tool result fed back)
```

A conversation is a list of these messages:

```python
messages = [
    SystemMessage("You have access to tools..."),
    HumanMessage("Read auth.py"),
    AIMessage(tool_calls=[{"name": "read_file", "args": {"file_path": "/auth.py"}}]),
    ToolMessage(tool_call_id="call_1", content="def authenticate():..."),
    AIMessage("The file contains an authentication function that..."),
]
```

### Tool Definitions with `StructuredTool.from_function()`

LangChain's `StructuredTool.from_function()` creates tools from Python
functions. The function's type annotations and docstrings become the tool
schema the LLM sees:

```python
from langchain_core.tools import StructuredTool
from typing import Annotated

def my_search(
    query: Annotated[str, "The search query"],
    max_results: Annotated[int, "Maximum results to return"] = 10,
) -> str:
    """Search the web for information."""
    # ... implementation ...
    return results

tool = StructuredTool.from_function(
    name="search",
    description="Search the web for information.",
    func=my_search,
)
```

Deep Agents uses this pattern for all its tools, with both `func` (sync) and
`coroutine` (async) handlers:

```python
tool = StructuredTool.from_function(
    name="read_file",
    description=READ_FILE_TOOL_DESCRIPTION,
    func=sync_read_file,
    coroutine=async_read_file,
)
```

---

## LangGraph: The Runtime

### What is a State Graph?

LangGraph represents agent logic as a **state graph** -- a directed graph where:
- **Nodes** are functions that process state (e.g., "call the LLM", "execute tools")
- **Edges** connect nodes and can be conditional (e.g., "if tool calls present, go to tool node; else go to end")
- **State** is a typed dictionary that flows through the graph and accumulates results

```
         +-------------+
         |   __start__ |
         +------+------+
                |
                v
         +-------------+     tool_calls     +-------------+
         |    agent     |------------------>|    tools     |
         | (calls LLM)  |<-----------------| (executes)   |
         +------+------+                    +-------------+
                |
                | no tool_calls
                v
         +-------------+
         |   __end__   |
         +-------------+
```

### `CompiledStateGraph`

When you build a graph and compile it, you get a `CompiledStateGraph` -- an
optimized, executable version of the graph. This is the object that Deep Agents
returns from `create_deep_agent()`.

```python
from langgraph.graph.state import CompiledStateGraph

agent: CompiledStateGraph = create_deep_agent()

# Synchronous execution (runs entire loop, returns final state)
result = agent.invoke({"messages": [HumanMessage("fix the bug")]})

# Async streaming (yields events as they happen)
async for event in agent.astream({"messages": [HumanMessage("fix the bug")]}):
    # event contains: which node ran, what messages were added, etc.
    process(event)
```

### `invoke()` vs `astream()`

These are the two primary ways to run a LangGraph agent:

**`invoke()`**: Runs the entire agent loop from start to finish and returns
the final state. Simple but blocking -- you don't see anything until the
agent is completely done.

```python
result = agent.invoke({
    "messages": [HumanMessage("What files are in this project?")]
})
# result["messages"] contains the full conversation including the answer
```

**`astream()`**: Yields events as the agent runs. Used by the CLI to show
real-time output (streaming text, tool call progress, etc.).

```python
async for event in agent.astream({
    "messages": [HumanMessage("What files are in this project?")]
}):
    # Events include:
    # - LLM tokens being generated
    # - Tool calls being made
    # - Tool results being returned
    # - Final text response
    handle_event(event)
```

The Deep Agents CLI uses `astream()` to provide a responsive user experience.

### `create_agent()`: LangGraph's Built-in Agent Loop

LangGraph provides `create_agent()`, which creates a complete agent with the
standard loop already wired up:

```python
from langchain.agents import create_agent

graph = create_agent(
    model,                          # LLM to use
    system_prompt="...",            # System prompt
    tools=[tool1, tool2],           # Tools the agent can call
    middleware=[mw1, mw2],          # Middleware stack
)
```

This is what `create_deep_agent()` calls internally. `create_agent()` handles:
- Creating the agent node (LLM call)
- Creating the tool node (tool execution)
- Wiring conditional edges (tools or end)
- Applying middleware
- Setting up state management

Deep Agents adds its own layer on top with `create_deep_agent()`:

```python
def create_deep_agent(model=None, tools=None, middleware=(), ...):
    # 1. Set up default model
    # 2. Build middleware stack
    # 3. Configure sub-agents
    # 4. Construct system prompt

    return create_agent(
        model,
        system_prompt=final_system_prompt,
        tools=tools,
        middleware=deepagent_middleware,
        # ... other config ...
    ).with_config({"recursion_limit": 1000})
```

---

## The Middleware Pattern

Middleware is the most important architectural pattern in Deep Agents. It allows
you to intercept and modify the agent's behavior at multiple points in the loop.

### `AgentMiddleware` Base Class

Every middleware extends `AgentMiddleware` and can implement these hooks:

```python
from langchain.agents.middleware.types import AgentMiddleware

class MyMiddleware(AgentMiddleware):

    # Called before the entire agent execution
    def before_agent(self, state, runtime, config):
        """Set up initial state, load data, etc."""
        pass

    # Called before each LLM call
    def wrap_model_call(self, request, handler):
        """Modify the prompt, filter tools, etc."""
        # Modify the request
        modified_request = request.override(
            system_message=new_system_message,
            tools=filtered_tools,
        )
        # Call the next middleware/handler
        return handler(modified_request)

    # Called around each tool execution
    def wrap_tool_call(self, request, handler):
        """Intercept tool calls, modify results, etc."""
        result = handler(request)
        # Post-process the result
        return result
```

The three hooks serve different purposes:

| Hook               | When It Runs              | Typical Use                        |
|--------------------|---------------------------|------------------------------------|
| `before_agent`     | Once, before the loop     | Load memory, discover skills       |
| `wrap_model_call`  | Before each LLM call      | Inject system prompt, filter tools |
| `wrap_tool_call`   | Around each tool execution| Evict large results, validate      |

### Middleware Stack Order

Middleware is applied in order, forming a stack. Each middleware wraps the next
one:

```
Request flow (model call):

  TodoListMiddleware.wrap_model_call()
    -> MemoryMiddleware.wrap_model_call()
      -> SkillsMiddleware.wrap_model_call()
        -> FilesystemMiddleware.wrap_model_call()
          -> SubAgentMiddleware.wrap_model_call()
            -> SummarizationMiddleware (before_model)
              -> AnthropicPromptCachingMiddleware.wrap_model_call()
                -> PatchToolCallsMiddleware.wrap_model_call()
                  -> [User middleware]
                    -> HumanInTheLoopMiddleware.wrap_model_call()
                      -> ACTUAL LLM CALL
```

Each middleware can modify the request on the way in and the response on the
way out. This is how the system prompt gets built up: each middleware appends
its section.

### Deep Agents' Middleware Stack

Here is the full middleware stack as configured in `create_deep_agent()`:

```python
deepagent_middleware = [
    TodoListMiddleware(),           # Adds write_todos/read_todos tools
    MemoryMiddleware(...),          # Loads AGENTS.md, injects <agent_memory>
    SkillsMiddleware(...),          # Discovers skills, injects catalog
    FilesystemMiddleware(...),      # Adds ls/read/write/edit/glob/grep/execute
    SubAgentMiddleware(...),        # Adds task tool, injects instructions
    SummarizationMiddleware(...),   # Monitors context, summarizes at 85%
    AnthropicPromptCachingMiddleware(...),  # Enables Anthropic prompt caching
    PatchToolCallsMiddleware(),     # Fixes malformed tool calls
    # ... user middleware ...
    HumanInTheLoopMiddleware(...),  # Pauses for human approval (if configured)
]
```

Each middleware is a self-contained unit. You can add, remove, or reorder them.
This composability is one of the core architectural strengths of Deep Agents.

### Middleware State Schemas

Some middleware need their own state. They define this via `state_schema`:

```python
class FilesystemMiddleware(AgentMiddleware):
    state_schema = FilesystemState  # Adds "files" to the state

class SkillsMiddleware(AgentMiddleware):
    state_schema = SkillsState      # Adds "skills_metadata" to the state

class MemoryMiddleware(AgentMiddleware):
    state_schema = MemoryState      # Adds "memory_contents" to the state
```

LangGraph merges all middleware state schemas together, so the agent's state
includes fields from all middleware.

---

## Checkpointing and Persistence

LangGraph supports **checkpointing** -- saving the agent's state at each step
so it can be resumed later. This enables:

- **Multi-turn conversations**: The agent remembers previous turns
- **Crash recovery**: If the agent crashes, it can resume from the last checkpoint
- **Human-in-the-loop**: Pausing execution, getting human approval, then continuing

`create_deep_agent()` accepts a `checkpointer` parameter:

```python
from langgraph.checkpoint.memory import MemorySaver

agent = create_deep_agent(checkpointer=MemorySaver())

# First turn
result = agent.invoke(
    {"messages": [HumanMessage("read auth.py")]},
    config={"configurable": {"thread_id": "my-session"}}
)

# Second turn (same thread_id = same conversation)
result = agent.invoke(
    {"messages": [HumanMessage("now fix the bug")]},
    config={"configurable": {"thread_id": "my-session"}}
)
```

---

## Interrupts and Human-in-the-Loop

LangGraph supports **interrupts** -- pausing execution at specific tool calls
to get human approval. Deep Agents exposes this via `interrupt_on`:

```python
agent = create_deep_agent(
    interrupt_on={
        "edit_file": True,   # Pause before every file edit
        "execute": True,     # Pause before every shell command
    },
    checkpointer=MemorySaver(),
)
```

When the LLM tries to call `edit_file`, the agent pauses and waits for human
approval. The human can approve, modify, or reject the tool call before the
agent continues.

This is implemented by `HumanInTheLoopMiddleware`, which is always the last
middleware in the stack (so it intercepts after all other processing).

---

## Key LangChain/LangGraph Concepts Summary

Here is a quick reference of the concepts you will encounter in the codebase:

| Concept                    | Source      | What It Does                              |
|----------------------------|-------------|-------------------------------------------|
| `BaseChatModel`            | LangChain   | Base class for all LLM providers          |
| `init_chat_model()`        | LangChain   | Creates model from "provider:name" string |
| `StructuredTool.from_function()` | LangChain | Creates tool from Python function    |
| `SystemMessage`            | LangChain   | System prompt message                     |
| `HumanMessage`             | LangChain   | User input message                        |
| `AIMessage`                | LangChain   | LLM response (may contain tool_calls)     |
| `ToolMessage`              | LangChain   | Tool execution result                     |
| `CompiledStateGraph`       | LangGraph   | Compiled agent graph (returned by create) |
| `create_agent()`           | LangGraph   | Creates standard agent with loop          |
| `AgentMiddleware`          | LangGraph   | Base class for middleware                 |
| `ToolRuntime`              | LangGraph   | Runtime context passed to tools           |
| `Checkpointer`             | LangGraph   | State persistence interface               |
| `Command`                  | LangGraph   | State update from tool execution          |

---

## Why Deep Agents Uses LangGraph

Deep Agents could have implemented the agent loop from scratch. Here is why it
uses LangGraph instead:

1. **Built-in agent loop**: `create_agent()` provides the entire loop -- LLM
   call, tool execution, conditional routing -- out of the box.

2. **Middleware system**: The ability to intercept and modify behavior at
   multiple points (before agent, before model call, around tool calls)
   enables the modular architecture Deep Agents depends on.

3. **Checkpointing**: Persistent state for multi-turn conversations and crash
   recovery, without building a custom serialization layer.

4. **Streaming**: Built-in `astream()` for real-time output in the CLI.

5. **Interrupts**: Human-in-the-loop support for pausing at specific tool
   calls.

6. **State management**: Typed state schemas with reducers for managing complex
   state (files, skills, memory) across the agent loop.

7. **Sub-agents**: The ability to create and invoke nested agent graphs (used
   by the `task` tool for sub-agent spawning).

All of these would be substantial engineering efforts to build from scratch.
LangGraph provides them as a foundation, letting Deep Agents focus on its
unique features (middleware stack, backend abstractions, TUI, etc.).

---

## Putting It All Together

Here is how all the concepts from the Foundations section combine in
`create_deep_agent()`:

```python
def create_deep_agent(model=None, tools=None, ...):
    # LLM Provider (Foundations: llm-providers-and-models.md)
    if model is None:
        model = get_default_model()  # ChatAnthropic, Claude Sonnet 4.5
    elif isinstance(model, str):
        model = init_chat_model(model)  # "provider:model" string

    # Middleware (Foundations: langgraph-and-langchain-basics.md)
    middleware = [
        TodoListMiddleware(),
        MemoryMiddleware(backend=backend, sources=memory),
        SkillsMiddleware(backend=backend, sources=skills),
        FilesystemMiddleware(backend=backend),
        SubAgentMiddleware(backend=backend, subagents=all_subagents),
        SummarizationMiddleware(model=model, backend=backend, ...),
        AnthropicPromptCachingMiddleware(...),
        PatchToolCallsMiddleware(),
    ]

    # System Prompt (Foundations: system-prompts-and-why-they-matter.md)
    final_system_prompt = user_prompt + BASE_AGENT_PROMPT
    # (middleware will inject their sections via wrap_model_call)

    # Agent Loop (Foundations: the-agent-loop.md)
    return create_agent(
        model,
        system_prompt=final_system_prompt,
        tools=tools,           # Tool Calling (Foundations: tool-calling.md)
        middleware=middleware,
    ).with_config({"recursion_limit": 1000})
```

Every concept from this section is present in this one function:
- **Agent loop**: `create_agent()` + recursion limit
- **Tool calling**: `tools` parameter with `StructuredTool` instances
- **LLM provider**: `model` parameter with provider abstraction
- **System prompt**: `BASE_AGENT_PROMPT` + middleware injections
- **LangGraph**: `CompiledStateGraph` returned, with `invoke()`/`astream()`

---

## Summary

1. **LangChain** provides building blocks: model wrappers, tools, message types
2. **LangGraph** provides the runtime: state graphs, agent loop, middleware, checkpointing, streaming
3. The agent loop is a state graph with agent and tool nodes connected by conditional edges
4. `create_agent()` builds the standard loop; `create_deep_agent()` wraps it with Deep Agents' stack
5. Middleware is the core pattern: `before_agent`, `wrap_model_call`, `wrap_tool_call` hooks
6. The middleware stack order determines how the system prompt is constructed and how tool calls are processed
7. LangGraph provides checkpointing, streaming, interrupts, and state management that Deep Agents builds on

---

This concludes the Foundations section. You now have a solid understanding of
every concept needed to read the Deep Agents codebase. The next sections
(Architecture, Features, Build Your Own) will dive deeper into the specific
implementation details.
