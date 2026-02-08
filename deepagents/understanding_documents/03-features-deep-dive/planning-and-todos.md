# Planning and Todos: `write_todos` and `read_todos`

Deep Agents include a built-in todo list system for task planning and progress tracking.
The agent can create structured task lists, mark items as complete, and read back its
current plan. This is provided by LangChain's `TodoListMiddleware`, which is the **first
middleware in the Deep Agent stack** -- reflecting its foundational role in agent behavior.

**Source**: `libs/deepagents/deepagents/graph.py` (lines 226-228),
LangChain's `langchain.agents.middleware.TodoListMiddleware`

---

## Why Planning Is First in the Stack

The middleware stack in `create_deep_agent()` is ordered deliberately:

```python
# graph.py:226-250
deepagent_middleware = [
    TodoListMiddleware(),                    # 1. Planning (FIRST)
    # MemoryMiddleware (if configured)       # 2. Memory loading
    # SkillsMiddleware (if configured)       # 3. Skills loading
    FilesystemMiddleware(backend=backend),    # 4. File operations
    SubAgentMiddleware(...),                  # 5. Sub-agent spawning
    SummarizationMiddleware(...),             # 6. Context summarization
    AnthropicPromptCachingMiddleware(...),    # 7. Prompt caching
    PatchToolCallsMiddleware(),              # 8. Tool call patching
    # User middleware                        # 9. Custom middleware
    # HumanInTheLoopMiddleware (if configured)  # 10. Human approval
]
```

`TodoListMiddleware` is first because:

1. **Planning precedes action.** The agent should have the ability to plan before it has
   access to filesystem tools, execution, or sub-agents.
2. **System prompt ordering.** Each middleware can inject instructions into the system prompt.
   Planning instructions appear first, establishing the agent's task management framework
   before tool-specific instructions.
3. **Tool ordering.** The `write_todos` and `read_todos` tools appear first in the agent's
   tool list, making them prominent and encouraging the agent to plan before diving into
   implementation.

---

## The Tools

### `write_todos`

Creates or updates the agent's task list. The agent provides a structured list of todo items,
each with a status and description.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `todos` | `list[dict]` | A list of todo items, each containing at minimum a task description and status. |

**Example call by the agent:**

```json
{
  "todos": [
    {"status": "completed", "task": "Read the existing codebase structure"},
    {"status": "in_progress", "task": "Implement the new authentication module"},
    {"status": "todo", "task": "Write unit tests for authentication"},
    {"status": "todo", "task": "Update API documentation"}
  ]
}
```

**Key behaviors:**
- Each call **replaces** the entire todo list (not an append operation)
- The agent typically calls `write_todos` at the start of a complex task to lay out a plan
- The agent updates the list as it progresses, changing statuses from `todo` to `in_progress`
  to `completed`
- The todo list is stored in the LangGraph state under the `todos` key

### `read_todos`

Reads the current todo list from the agent's state.

**Parameters:** None

**Returns:** The current list of todo items with their statuses.

The agent calls `read_todos` to:
- Review its current plan before deciding the next step
- Check what remains after completing a subtask
- Reorient after a context switch or summarization

---

## Todos in LangGraph State

The todo list is stored in the LangGraph agent state under the `todos` key. This means:

1. **Persistence**: If a checkpointer is configured, todos survive across agent invocations
2. **Visibility**: The todo list is part of the agent state and can be inspected by the
   application layer
3. **Middleware access**: Other middleware in the stack can read the todos from state

### State Isolation in Sub-agents

Importantly, the `todos` key is in the `_EXCLUDED_STATE_KEYS` set in the sub-agent
middleware:

```python
# subagents.py:127
_EXCLUDED_STATE_KEYS = {"messages", "todos", "structured_response", "skills_metadata", "memory_contents"}
```

This means:
- Sub-agents do NOT inherit the parent's todo list
- Sub-agents create their own independent todo lists
- Sub-agent todos are NOT returned to the parent
- Each sub-agent plans independently for its own isolated task

This is the correct behavior: a sub-agent tasked with "research topic X" should plan that
specific research task, not inherit or modify the parent's broader project plan.

---

## How the Agent Uses Todos

### Pattern 1: Plan Before Acting

For complex, multi-step tasks, the agent typically starts by creating a plan:

```
User: "Refactor the authentication module to use JWT tokens"

Agent thinks: This is a multi-step task. Let me plan first.

Agent calls write_todos({
    "todos": [
        {"status": "todo", "task": "Read current auth module to understand the existing implementation"},
        {"status": "todo", "task": "Identify all files that import from the auth module"},
        {"status": "todo", "task": "Implement JWT token generation and validation"},
        {"status": "todo", "task": "Update existing auth endpoints to use JWT"},
        {"status": "todo", "task": "Update tests to cover JWT functionality"},
        {"status": "todo", "task": "Run tests to verify everything works"}
    ]
})
```

### Pattern 2: Progress Tracking

As the agent completes steps, it updates the todo list:

```
Agent calls write_todos({
    "todos": [
        {"status": "completed", "task": "Read current auth module"},
        {"status": "completed", "task": "Identify all files that import from auth"},
        {"status": "in_progress", "task": "Implement JWT token generation and validation"},
        {"status": "todo", "task": "Update existing auth endpoints to use JWT"},
        {"status": "todo", "task": "Update tests to cover JWT functionality"},
        {"status": "todo", "task": "Run tests to verify everything works"}
    ]
})
```

### Pattern 3: Plan Refinement

After discovering new information, the agent may revise its plan:

```
Agent: After reading the code, I found that the auth module also handles
       session management. Let me update my plan.

Agent calls write_todos({
    "todos": [
        {"status": "completed", "task": "Read current auth module"},
        {"status": "completed", "task": "Identify all files that import from auth"},
        {"status": "in_progress", "task": "Separate session management from auth"},
        {"status": "todo", "task": "Implement JWT token generation and validation"},
        {"status": "todo", "task": "Migrate session handling to new session module"},
        {"status": "todo", "task": "Update auth endpoints to use JWT"},
        {"status": "todo", "task": "Update tests"},
        {"status": "todo", "task": "Run full test suite"}
    ]
})
```

### Pattern 4: Simple Tasks (No Todos Needed)

For simple, single-step tasks, the agent typically skips planning:

```
User: "What does the function `process_data` do?"

Agent: [directly reads the file and answers -- no todo list created]
```

The agent is expected to use judgment about when planning adds value versus when it is
unnecessary overhead.

---

## Integration with Human-in-the-Loop

When `interrupt_on` includes `"write_todos"`, the human can review and approve the agent's
plan before it starts executing:

```python
agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-5-20250929",
    interrupt_on={"write_todos": True},
)
```

This creates a powerful planning-approval workflow:

```
1. Agent creates a plan with write_todos
2. Execution pauses (interrupt)
3. Human reviews the plan
4. Human approves or modifies the plan
5. Agent proceeds with the (possibly modified) plan
```

This pattern is particularly useful in the ACP (Agent Communication Protocol) integration,
where the `write_todos` tool is configured with `{"allowed_decisions": ["approve", "reject"]}`
so the user can approve or reject the agent's proposed plan.

**Source**: `libs/acp/deepagents_acp/agent.py:76-79`

---

## Sub-agents Also Plan

Each sub-agent receives its own `TodoListMiddleware` as the first middleware in its stack:

```python
# graph.py:155-156
gp_middleware = [
    TodoListMiddleware(),           # Sub-agents can also plan
    FilesystemMiddleware(...),
    ...
]
```

This means sub-agents can and do create their own plans for complex subtasks. A sub-agent
tasked with "research the environmental impact of solar energy" might create its own todo
list:

```
1. Search for recent studies on solar panel manufacturing impact
2. Search for lifecycle analysis data
3. Compare with other renewable sources
4. Synthesize findings into a summary
```

These sub-agent todos are independent and do not affect the parent agent's plan.

---

## Relationship to Other Middleware

| Middleware | Relationship to Todos |
|---|---|
| `FilesystemMiddleware` | Agent plans file operations, then executes them |
| `SubAgentMiddleware` | Agent plans which sub-agents to spawn and for what tasks |
| `SummarizationMiddleware` | When context is summarized, todos provide persistent task state that survives summarization |
| `SkillsMiddleware` | Skills can reference `write_todos` in their instructions (e.g., "use write_todos to plan") |
| `MemoryMiddleware` | Memory (AGENTS.md) files may instruct the agent to always plan first |

The todo list is especially valuable in conjunction with `SummarizationMiddleware`. When the
agent's context window fills up and older messages are summarized, the todo list provides a
persistent, structured record of what has been done and what remains. The agent can call
`read_todos` to reorient itself after summarization.

---

## Cross-References

- [Sub-agents](./sub-agents.md) -- sub-agents have independent todo lists
- [File Operations](./file-operations.md) -- todo items often involve file operations
- [Shell Execution](./shell-execution.md) -- todo items like "run tests" use execute
- [File Editing Mechanism](./file-editing-mechanism.md) -- todo items like "fix the bug in
  module X" lead to edit_file calls
