# Level 7: Sub-Agents

> Prerequisite: [Level 6: Context Management](06-level-6-context-management.md)
>
> Next: [Level 8: Session Persistence](08-level-8-session-persistence.md)

---

## Goal

Spawn isolated agent instances for sub-tasks so that complex work does not
pollute the main agent's context. By the end of this level, your agent can
delegate research, refactoring, or any scoped task to a child agent and
receive only the final result.

---

## Why Sub-Agents?

Consider a user who says: "Refactor the authentication module and also update
the API documentation." These are two distinct tasks. If the main agent
handles both sequentially, its context fills up with details from the first
task that are irrelevant to the second. Worse, the model might get confused
by the interleaved context.

Sub-agents solve this by providing **context isolation**:

```
Main Agent
  |
  |-- "Refactor auth module"  -->  Sub-Agent A (own messages, own context)
  |                                   reads files, makes edits, runs tests
  |                                   returns: "Refactored 3 files, all tests pass"
  |
  |-- "Update API docs"       -->  Sub-Agent B (own messages, own context)
  |                                   reads current docs, updates them
  |                                   returns: "Updated docs for 5 endpoints"
  |
  |-- Reports combined results to user
```

The main agent sees only the final result from each sub-agent, not the dozens
of intermediate tool calls and file reads. This keeps the main context clean
and focused.

---

## Architecture

The sub-agent pattern has three components:

### 1. Sub-Agent Specification

Each sub-agent is defined by a specification that describes its purpose,
instructions, and available tools:

```python
sub_agent_spec = {
    "name": "research",
    "description": "Performs deep research on a topic by reading multiple files",
    "system_prompt": (
        "You are a research assistant. Read the relevant files, "
        "analyze the code, and provide a comprehensive summary. "
        "Be thorough but concise in your final response."
    ),
    "tools": [read_file, glob, grep],  # subset of main agent's tools
}
```

### 2. The `task` Tool

The main agent delegates work through a `task` tool. When the LLM calls
this tool, the system spawns a new agent instance:

```python
def task(description: str, sub_agent: str = "general") -> str:
    """Delegate a task to a sub-agent.

    Args:
        description: What the sub-agent should accomplish.
        sub_agent: Which sub-agent to use (matches a spec name).

    Returns:
        The sub-agent's final text response.
    """
    spec = find_sub_agent_spec(sub_agent)

    # Create a fresh agent instance
    child_agent = create_agent(
        model=spec.get("model", parent_model),
        system_prompt=spec["system_prompt"],
        tools=spec.get("tools", parent_tools),
    )

    # Run to completion with its own message history
    result = child_agent.invoke({
        "messages": [HumanMessage(description)]
    })

    # Return only the final text to the parent
    final_message = result["messages"][-1]
    return final_message.content
```

### 3. Context Isolation

The sub-agent gets:
- A **fresh message history** (only the task description as a HumanMessage)
- Its own **system prompt** (from the spec)
- A copy of **shared state** like the backend (for file access) and todos
- Its own **middleware stack** (summarization, filesystem, etc.)

The sub-agent does NOT get:
- The parent's message history
- The parent's todo list state
- Any awareness of being a "sub-agent" (it just sees a task)

---

## Parallel Execution

A key advantage: when the LLM makes multiple `task` tool calls in a single
response, they can execute in parallel. If the main agent decides both
the auth refactor and the docs update should happen, it can call both
simultaneously:

```
LLM Response:
  tool_calls: [
    {name: "task", args: {description: "Refactor auth module", sub_agent: "general"}},
    {name: "task", args: {description: "Update API docs", sub_agent: "general"}}
  ]

--> Both sub-agents run concurrently
--> Results return together
```

### Python (asyncio)

```python
import asyncio

async def execute_parallel_tasks(task_calls):
    """Run multiple sub-agent tasks concurrently."""
    async def run_one(call):
        spec = find_sub_agent_spec(call["sub_agent"])
        agent = create_agent(model=model, tools=spec["tools"], ...)
        result = await agent.ainvoke({
            "messages": [HumanMessage(call["description"])]
        })
        return result["messages"][-1].content

    results = await asyncio.gather(*[run_one(c) for c in task_calls])
    return results
```

### JavaScript

```javascript
// Parallel execution with Promise.all
async function executeParallelTasks(taskCalls) {
  const promises = taskCalls.map(async (call) => {
    const spec = findSubAgentSpec(call.subAgent);
    const agent = createAgent({ model, tools: spec.tools });
    const result = await agent.invoke({
      messages: [{ role: "user", content: call.description }],
    });
    return result.messages.at(-1).content;
  });
  return Promise.all(promises);
}
```

**Packages:** Vercel AI SDK (`ai` npm package) provides `generateText` with
tool support that can be used for sub-agent creation.

### Go

```go
// Parallel execution with goroutines and channels
func executeParallelTasks(tasks []TaskCall) []string {
    results := make([]string, len(tasks))
    var wg sync.WaitGroup

    for i, task := range tasks {
        wg.Add(1)
        go func(idx int, t TaskCall) {
            defer wg.Done()
            spec := findSubAgentSpec(t.SubAgent)
            agent := createAgent(model, spec.Tools)
            result := agent.Invoke([]Message{
                {Role: "user", Content: t.Description},
            })
            results[idx] = result.Messages[len(result.Messages)-1].Content
        }(i, task)
    }

    wg.Wait()
    return results
}
```

Go's goroutines make parallel sub-agent execution natural and lightweight.

---

## Implementation: Defining Sub-Agent Specs

A practical agent typically has two kinds of sub-agents:

### General-Purpose Sub-Agent

Inherits all tools from the parent and handles any delegated task:

```python
GENERAL_PURPOSE_SUBAGENT = {
    "name": "general",
    "description": (
        "A general-purpose agent that can handle any task. "
        "Use this when no specialized sub-agent fits."
    ),
    "system_prompt": (
        "Complete the task the user describes. You have access to "
        "file reading, writing, editing, search, and shell execution tools. "
        "Be thorough and report your findings clearly."
    ),
    # tools: inherited from parent (not specified)
}
```

### Specialized Sub-Agents

Scoped to a specific domain with tailored prompts and tool subsets:

```python
TEST_RUNNER_SUBAGENT = {
    "name": "test-runner",
    "description": "Runs tests and analyzes failures",
    "system_prompt": (
        "You are a test specialist. Run the specified tests, analyze any "
        "failures, and report: which tests failed, why they failed, and "
        "suggested fixes. Do not modify code -- only report."
    ),
    "tools": [read_file, execute, glob],  # no edit tools
}

CODE_REVIEWER_SUBAGENT = {
    "name": "code-reviewer",
    "description": "Reviews code changes for quality and correctness",
    "system_prompt": (
        "Review the specified code changes. Check for: bugs, security "
        "issues, performance problems, and style violations. Provide "
        "specific, actionable feedback."
    ),
    "tools": [read_file, glob, grep],  # read-only tools
}
```

---

## Full Implementation Sketch

Here is how the pieces fit together:

```python
from langchain.agents import create_agent
from langchain_core.messages import HumanMessage
from langchain_core.tools import StructuredTool

# Define available sub-agents
SUB_AGENTS = {
    "general": GENERAL_PURPOSE_SUBAGENT,
    "test-runner": TEST_RUNNER_SUBAGENT,
    "code-reviewer": CODE_REVIEWER_SUBAGENT,
}

def create_task_tool(parent_model, parent_tools, backend):
    """Create the task tool that spawns sub-agents."""

    async def task(description: str, sub_agent: str = "general") -> str:
        """Delegate a task to a sub-agent for isolated execution."""
        spec = SUB_AGENTS.get(sub_agent, SUB_AGENTS["general"])

        tools = spec.get("tools", parent_tools)
        model = spec.get("model", parent_model)

        child = create_agent(
            model=model,
            system_prompt=spec["system_prompt"],
            tools=tools,
        )

        result = await child.ainvoke({
            "messages": [HumanMessage(description)]
        })

        return result["messages"][-1].content

    return StructuredTool.from_function(
        task,
        name="task",
        description=(
            "Delegate a task to a sub-agent. The sub-agent runs independently "
            "with its own context and returns only the final result. "
            "Available sub-agents: " + ", ".join(SUB_AGENTS.keys())
        ),
    )

# Usage in your main agent
task_tool = create_task_tool(model, tools, backend)
agent = create_agent(
    model=model,
    tools=[*other_tools, task_tool],
    system_prompt="You can delegate tasks using the task tool...",
)
```

---

## How Deep Agents Does It

Deep Agents implements sub-agents through `SubAgentMiddleware`:

**Source:** `libs/deepagents/deepagents/middleware/subagents.py`

Key design decisions:

- **`SubAgent` TypedDict**: Each sub-agent is specified as a typed dictionary
  with `name`, `description`, `system_prompt`, and optional `tools`, `model`,
  `middleware`, `interrupt_on`, and `skills` fields.
- **`GENERAL_PURPOSE_SUBAGENT`**: A built-in general-purpose sub-agent that
  inherits all parent tools and middleware.
- **Automatic middleware**: Sub-agents created via `create_deep_agent`
  automatically receive the default middleware stack (TodoList, Filesystem,
  Summarization, etc.) before any custom middleware.
- **System prompt injection**: The middleware injects sub-agent descriptions
  into the main agent's system prompt so the LLM knows which sub-agents are
  available and when to use them.
- **Model override**: Sub-agents can use a different model than the parent
  (e.g., a cheaper model for simple tasks) via the `"provider:model"` format.

---

## Common Pitfalls

1. **Over-delegating**: Not every task needs a sub-agent. Simple questions
   or single-file edits are faster handled directly by the main agent.
2. **Missing tools**: If a sub-agent needs to edit files but only has
   read-only tools, it will fail. Ensure specs match the task requirements.
3. **No result aggregation**: The parent only sees the final text. If the
   sub-agent's response is vague ("Done!"), the parent has no useful
   information. Instruct sub-agents to be specific in their final response.
4. **Resource limits**: Each sub-agent is a full agent loop. Parallel
   sub-agents multiply your API costs and latency. Set recursion limits
   on sub-agents to prevent runaway execution.

---

## What You Learned

- Sub-agents provide context isolation for complex, multi-part tasks
- The `task` tool is the delegation mechanism: it spawns a child agent
  and returns only the final result to the parent
- Sub-agents get fresh message histories and their own middleware stacks
- Parallel tool calls enable concurrent sub-agent execution
- Define both general-purpose and specialized sub-agents for flexibility

---

> Next: [Level 8: Session Persistence](08-level-8-session-persistence.md) -- Save and resume conversations across restarts.
