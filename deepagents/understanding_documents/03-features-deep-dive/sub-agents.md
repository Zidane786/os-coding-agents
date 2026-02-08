# Sub-agents: The `task` Tool

Deep Agents can spawn ephemeral child agents via the `task` tool. These sub-agents run in
isolated context windows, execute multi-step tasks autonomously, and return only their final
result to the parent. This architecture enables context isolation, parallel execution, and
domain-specific specialization.

**Source**: `libs/deepagents/deepagents/middleware/subagents.py`

---

## Core Concept

The `task` tool is the agent's ability to delegate work. Instead of performing every step
in its own context window (which accumulates tokens and can overflow), the agent spawns a
sub-agent that:

1. Receives a detailed task description
2. Works autonomously with its own tools and context
3. Returns a single concise result
4. Is then destroyed -- no persistent state

```
Main Agent
    |
    |-- task("Research topic A", subagent_type="general-purpose")
    |       |
    |       v
    |   Sub-Agent A (isolated context)
    |       |-- ls, read_file, grep, ...
    |       |-- (multi-step research)
    |       |-- Returns: "Summary of findings..."
    |       v
    |   [Sub-Agent A destroyed]
    |
    |-- task("Research topic B", subagent_type="general-purpose")  [parallel]
    |       |
    |       v
    |   Sub-Agent B (isolated context)
    |       |-- (multi-step research)
    |       |-- Returns: "Summary of findings..."
    |       v
    |   [Sub-Agent B destroyed]
    |
    v
Main Agent synthesizes results from A and B
```

---

## Data Structures

### `SubAgent` TypedDict

**Source**: `subagents.py:22-78`

A specification for creating a sub-agent from scratch:

```python
class SubAgent(TypedDict):
    name: str                    # Required: unique identifier
    description: str             # Required: what this agent does
    system_prompt: str           # Required: instructions for the agent
    tools: NotRequired[...]      # Optional: tools (inherits from main agent if omitted)
    model: NotRequired[...]      # Optional: override main agent's model
    middleware: NotRequired[...]  # Optional: additional middleware
    interrupt_on: NotRequired[...] # Optional: human-in-the-loop config
    skills: NotRequired[...]     # Optional: skill source paths
```

The `description` field is critical: the main agent uses it to decide which sub-agent type
to invoke for a given task.

### `CompiledSubAgent` TypedDict

**Source**: `subagents.py:81-111`

A pre-built agent that can be used directly:

```python
class CompiledSubAgent(TypedDict):
    name: str           # Unique identifier
    description: str    # What this agent does
    runnable: Runnable  # A pre-built LangChain/LangGraph runnable
```

The `runnable` must have a state schema containing a `messages` key so the sub-agent can
communicate its result back to the parent.

---

## The General-Purpose Sub-agent

**Source**: `subagents.py:268-275`, `graph.py:154-178`

By default, every Deep Agent includes a general-purpose sub-agent that has access to the
**same tools as the main agent**. This is automatically created in `create_deep_agent()`:

```python
GENERAL_PURPOSE_SUBAGENT: SubAgent = {
    "name": "general-purpose",
    "description": "General-purpose agent for researching complex questions, "
                   "searching for files and content, and executing multi-step tasks. "
                   "When you are searching for a keyword or file and are not confident "
                   "that you will find the right match in the first few tries use this "
                   "agent to perform the search for you. This agent has access to all "
                   "tools as the main agent.",
    "system_prompt": "In order to complete the objective that the user asks of you, "
                     "you have access to a number of standard tools.",
}
```

The description explicitly guides the main agent to use this sub-agent for search tasks
where multiple attempts may be needed, avoiding context pollution in the main thread.

---

## Default Middleware Stack for Sub-agents

**Source**: `graph.py:155-168`

Each sub-agent created via `create_deep_agent()` receives a default middleware stack:

```python
gp_middleware = [
    TodoListMiddleware(),                           # 1. Planning/todos
    FilesystemMiddleware(backend=backend),           # 2. File operations
    SummarizationMiddleware(model=model, ...),       # 3. Context summarization
    AnthropicPromptCachingMiddleware(...),            # 4. Prompt caching
    PatchToolCallsMiddleware(),                      # 5. Tool call patching
]
```

If `skills` are configured, `SkillsMiddleware` is also appended. If `interrupt_on` is
configured, `HumanInTheLoopMiddleware` is appended.

This means sub-agents are fully capable agents with planning, file access, summarization,
and execution support -- they are not stripped-down workers.

---

## State Isolation

### Excluded State Keys

**Source**: `subagents.py:115-127`

When the parent agent spawns a sub-agent, certain state keys are explicitly excluded:

```python
_EXCLUDED_STATE_KEYS = {
    "messages",              # Handled explicitly (sub-agent gets fresh messages)
    "todos",                 # No defined reducer for cross-agent todo merging
    "structured_response",   # Not meaningful across agent boundaries
    "skills_metadata",       # Sub-agent loads its own skills
    "memory_contents",       # Sub-agent loads its own memory
}
```

The sub-agent state is constructed by:

1. Copying all parent state keys **except** the excluded ones
2. Setting `messages` to a single `HumanMessage` containing the task description

```python
# subagents.py:422-428
def _validate_and_prepare_state(subagent_type, description, runtime):
    subagent = subagent_graphs[subagent_type]
    subagent_state = {
        k: v for k, v in runtime.state.items()
        if k not in _EXCLUDED_STATE_KEYS
    }
    subagent_state["messages"] = [HumanMessage(content=description)]
    return subagent, subagent_state
```

### Only the Final Message Is Returned

When the sub-agent completes, only the **text content of the final `AIMessage`** is
extracted and returned as a `ToolMessage` to the parent:

```python
# subagents.py:413-420
message_text = result["messages"][-1].text.rstrip() if result["messages"][-1].text else ""
return Command(
    update={
        **state_update,
        "messages": [ToolMessage(message_text, tool_call_id=tool_call_id)],
    }
)
```

Key details:
- Trailing whitespace is stripped (`.rstrip()`) to prevent API errors with Anthropic
- The entire intermediate conversation (tool calls, intermediate reasoning) is discarded
- State updates from the sub-agent (excluding `_EXCLUDED_STATE_KEYS`) are merged back
- The parent sees only a concise `ToolMessage` with the final answer

This is the core value proposition: a sub-agent might make 20 tool calls consuming thousands
of tokens, but the parent only receives a short summary.

---

## Parallel Execution

Multiple sub-agents can run concurrently. The LLM invokes this by issuing multiple `task`
tool calls in a single message:

```
Main Agent message with tool_calls:
  1. task(description="Research topic A", subagent_type="general-purpose")
  2. task(description="Research topic B", subagent_type="general-purpose")
  3. task(description="Research topic C", subagent_type="general-purpose")
```

LangGraph's tool execution node processes these in parallel (when using async), so all three
sub-agents run simultaneously.

The `TASK_TOOL_DESCRIPTION` explicitly encourages this pattern:

> "Launch multiple agents concurrently whenever possible, to maximize performance; to do that,
> use a single message with multiple tool uses"

---

## `TASK_TOOL_DESCRIPTION` Summary

**Source**: `subagents.py:129-237`

The tool description is extensive (~100 lines) and provides the main agent with:

1. **Available agent types**: Dynamically populated with name and description of each
   sub-agent
2. **Usage notes**: 7 numbered guidelines covering parallel execution, result visibility,
   statelessness, trust, task specificity, proactive usage, and general-purpose agent usage
3. **Examples with commentary**: 6 detailed examples showing:
   - Parallel research on multiple topics (use sub-agents)
   - Large codebase analysis (use sub-agent for context isolation)
   - Multiple meeting agendas (use sub-agents for siloing)
   - Simple ordering tasks (do NOT use sub-agents -- too trivial)
   - Content creation + review (use custom reviewer agent after writing)
   - Research with custom analyst agent

The description uses a `{available_agents}` placeholder that is filled at initialization:

```python
description = TASK_TOOL_DESCRIPTION.format(available_agents=subagent_description_str)
```

---

## `TASK_SYSTEM_PROMPT` Summary

**Source**: `subagents.py:239-265`

The system prompt injected via `wrap_model_call()` covers:

**When to use the task tool:**
- Complex, multi-step tasks that can be fully delegated
- Independent tasks that can run in parallel
- Tasks requiring heavy token/context usage
- When sandboxing improves reliability
- When only the output matters, not intermediate steps

**Subagent lifecycle:**
1. Spawn -- provide clear role, instructions, and expected output
2. Run -- sub-agent completes the task autonomously
3. Return -- sub-agent provides a single structured result
4. Reconcile -- incorporate the result into the main thread

**When NOT to use:**
- If you need to see intermediate reasoning
- If the task is trivial (a few tool calls)
- If delegating does not reduce complexity
- If splitting would add latency without benefit

---

## When to Use vs. Not Use Sub-agents

| Use Sub-agents | Do NOT Use Sub-agents |
|---|---|
| Multi-step research that accumulates context | Simple file read + edit |
| Searching large codebases (many grep/glob calls) | Single tool call tasks |
| Parallel independent tasks | Tasks that need to share intermediate state |
| Tasks where only the final result matters | Tasks where you need to see the reasoning |
| Heavy analysis that would bloat the main context | Quick lookups or confirmations |

### The Context Isolation Principle

The primary value of sub-agents is **context isolation**. A sub-agent might:
- Call `ls` on 5 directories (5 tool results in context)
- Call `grep` 3 times with different patterns (3 tool results)
- Call `read_file` on 4 files (4 large tool results)
- Make 2 edits (2 tool results)

Total: 14 tool call/result pairs consuming significant context. But the parent agent only
sees the final summary -- perhaps 200 tokens. This prevents the main context from being
overwhelmed by intermediate work.

---

## Creating Custom Sub-agents

Developers can define specialized sub-agents:

```python
from deepagents import create_deep_agent

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-5-20250929",
    subagents=[
        {
            "name": "test-runner",
            "description": "Runs tests and reports results",
            "system_prompt": "You are a test execution specialist...",
            "tools": [execute_tool, read_file_tool],
            "model": "anthropic:claude-sonnet-4-5-20250929",
        },
        {
            "name": "code-reviewer",
            "description": "Reviews code changes for quality and bugs",
            "system_prompt": "You are an expert code reviewer...",
            "model": "openai:gpt-4o",  # Can use different models
        },
    ],
)
```

Each custom sub-agent receives the default middleware stack (TodoList, Filesystem,
Summarization, PromptCaching, PatchToolCalls) prepended to any custom middleware they
specify.

---

## Cross-References

- [Planning and Todos](./planning-and-todos.md) -- sub-agents have their own todo lists
- [File Operations](./file-operations.md) -- sub-agents get full filesystem access
- [Shell Execution](./shell-execution.md) -- sub-agents can execute commands if the backend
  supports it
- [File Editing Mechanism](./file-editing-mechanism.md) -- sub-agents can edit files
  independently
