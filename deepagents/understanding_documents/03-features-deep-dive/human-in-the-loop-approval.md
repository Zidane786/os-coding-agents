# Human-in-the-Loop Approval

The human-in-the-loop (HITL) system pauses agent execution before specified tool calls,
allowing users to approve, reject, or edit operations before they execute. This is
critical for safety when agents perform destructive actions like file writes, shell
commands, or external API calls.

**Source files:**
- `libs/deepagents/deepagents/graph.py` (lines 254-255)
- `libs/cli/deepagents_cli/agent.py` (HITL configuration)
- LangChain middleware: `langchain.agents.middleware.HumanInTheLoopMiddleware`

## Overview

The HITL system uses LangChain's `HumanInTheLoopMiddleware` combined with LangGraph's
interrupt mechanism. When the agent calls a tool that is configured for interruption,
execution pauses, the graph state is saved to the checkpointer, and the system awaits
a human decision. The user can then approve, reject, or edit the tool call before
execution resumes.

## HumanInTheLoopMiddleware Configuration

The middleware is imported from LangChain and configured with a mapping of tool names
to interrupt configs:

```python
from langchain.agents.middleware import HumanInTheLoopMiddleware, InterruptOnConfig

HumanInTheLoopMiddleware(interrupt_on={"edit_file": True})
```

The `interrupt_on` parameter is a `dict[str, bool | InterruptOnConfig]` where:

- **Keys** are tool names (e.g., `"edit_file"`, `"execute"`, `"write_file"`).
- **Values** control when and how interruption occurs.

### Interrupt Config Values

| Value | Type | Behavior |
|-------|------|----------|
| `True` | `bool` | Always interrupt before this tool. Default decisions: approve, edit, reject. |
| `False` | `bool` | Never interrupt (tool runs automatically). |
| `InterruptOnConfig` | `dict` | Fine-grained control with custom decisions and descriptions. |

### InterruptOnConfig Structure

The `InterruptOnConfig` TypedDict provides detailed control:

```python
InterruptOnConfig = {
    "allowed_decisions": ["approve", "reject"],  # or ["approve", "edit", "reject"]
    "description": callable_or_string,  # Optional: format tool call for display
}
```

- `allowed_decisions`: List of decision types the user can make.
- `description`: Either a string or a callable that takes `(tool_call, state, runtime)`
  and returns a formatted string for display in the approval UI.

## Middleware Stack Position

The `HumanInTheLoopMiddleware` is always the **last middleware** added to the stack.
This is enforced in `graph.py` at lines 254-255:

```python
if interrupt_on is not None:
    deepagent_middleware.append(HumanInTheLoopMiddleware(interrupt_on=interrupt_on))
```

Being last in the stack means:
1. All other middleware processing (summarization, memory, filesystem, etc.) completes
   first.
2. The interrupt happens just before the tool actually executes.
3. The tool call arguments are fully resolved and ready for review.

This ordering is also applied to the general-purpose subagent middleware stack
(graph.py:171-172):

```python
if interrupt_on is not None:
    gp_middleware.append(HumanInTheLoopMiddleware(interrupt_on=interrupt_on))
```

## LangGraph Interrupt Mechanism

When a tool call matches an interrupt configuration, the LangGraph interrupt mechanism
activates:

1. **Pause:** The graph execution pauses at the tool call node.
2. **State save:** The current graph state (including messages, tool calls, etc.)
   is saved to the checkpointer.
3. **Interrupt value:** An `__interrupt__` key is added to the result containing
   action requests and review configs.
4. **Await resume:** Execution halts until a `Command(resume=...)` is issued.

### Interrupt Result Structure

The interrupt result contains two key pieces of information:

```python
result["__interrupt__"][0].value = {
    "action_requests": [
        {"name": "edit_file", "args": {...}},
        {"name": "execute", "args": {...}},
    ],
    "review_configs": [
        {
            "action_name": "edit_file",
            "allowed_decisions": ["approve", "reject"],
        },
        {
            "action_name": "execute",
            "allowed_decisions": ["approve", "edit", "reject"],
        },
    ],
}
```

- `action_requests`: The pending tool calls awaiting approval.
- `review_configs`: The review configuration for each tool call, including
  which decisions are allowed.

### Non-Interrupted Tools

When the agent makes multiple tool calls in parallel and only some are configured
for interruption, the non-interrupted tools run immediately. Only the interrupted
tools are held for review. For example, with this configuration:

```python
{
    "sample_tool": True,         # Always interrupt
    "get_weather": False,        # Never interrupt
    "get_soccer_scores": {"allowed_decisions": ["approve", "reject"]},
}
```

If the agent calls all three tools simultaneously:
- `get_weather` executes immediately (no interrupt).
- `sample_tool` and `get_soccer_scores` are held for review.

## Resume via Command

After the user makes decisions, execution resumes with a `Command`:

```python
from langgraph.types import Command

result = agent.invoke(
    Command(resume={"decisions": [
        {"type": "approve"},      # Approve first pending tool
        {"type": "reject"},       # Reject second pending tool
    ]}),
    config=config,
)
```

### Decision Types

| Decision | Effect |
|----------|--------|
| `"approve"` | Tool executes with its original arguments. |
| `"reject"` | Tool does not execute. Agent receives rejection feedback. |
| `"edit"` | Tool arguments are modified before execution (when supported). |

The decisions list must match the order of the pending action requests.

## CLI Integration

### Configuring HITL in the CLI

The CLI configures HITL through the `_add_interrupt_on()` function in
`libs/cli/deepagents_cli/agent.py` at lines 353-395:

```python
def _add_interrupt_on() -> dict[str, InterruptOnConfig]:
    return {
        "execute": execute_interrupt_config,
        "write_file": write_file_interrupt_config,
        "edit_file": edit_file_interrupt_config,
        "web_search": web_search_interrupt_config,
        "fetch_url": fetch_url_interrupt_config,
        "task": task_interrupt_config,
    }
```

All six tool types use `allowed_decisions: ["approve", "reject"]` and have custom
description formatters.

### Description Formatters

Each tool type has a dedicated formatter that creates human-readable descriptions:

- `_format_write_file_description`: Shows file path, create/overwrite action, line count.
- `_format_edit_file_description`: Shows file path and replacement scope.
- `_format_execute_description`: Shows command and working directory.
- `_format_web_search_description`: Shows query and max results, warns about API credits.
- `_format_fetch_url_description`: Shows URL and timeout.
- `_format_task_description`: Shows subagent type and task instructions (truncated to 500 chars).

### Auto-Approve Mode

When `auto_approve=True` is set, the CLI passes an empty dict for `interrupt_on`,
which disables all interruptions:

```python
if auto_approve:
    interrupt_on = {}
else:
    interrupt_on = _add_interrupt_on()
```

## Subagent HITL

HITL works across subagent boundaries. The `HumanInTheLoopMiddleware` is added to
both the main agent and the general-purpose subagent middleware stacks. This means:

1. When a subagent makes a tool call that requires approval, the interrupt bubbles
   up through the parent agent.
2. The user sees the pending tool call and can approve or reject it.
3. After resume, execution continues in the subagent context.

Custom subagents can also have their own `interrupt_on` configuration:

```python
create_deep_agent(
    interrupt_on={"sample_tool": True},
    subagents=[
        {
            "name": "task_handler",
            "description": "Handles tasks",
            "system_prompt": "You are a task handler.",
            "interrupt_on": {
                "sample_tool": False,    # Override: don't interrupt in subagent
                "get_weather": True,     # Add: interrupt for weather in subagent
            },
        },
    ],
)
```

## HITL Flow Diagram

```
  Agent calls tool(s)
         |
         v
  +---------------------+
  | HumanInTheLoop      |
  | Middleware checks    |
  | interrupt_on config  |
  +---------------------+
       /          \
  (no match)    (match found)
      |               |
      v               v
  Tool executes    +---------------------+
  immediately      | LangGraph interrupt |
                   | State saved to      |
                   | checkpointer        |
                   +---------------------+
                          |
                          v
                   +---------------------+
                   | Return with         |
                   | __interrupt__ key   |
                   | (action_requests +  |
                   |  review_configs)    |
                   +---------------------+
                          |
                          v
                   +---------------------+
                   | User reviews tool   |
                   | call in CLI/UI      |
                   +---------------------+
                          |
                          v
                   +---------------------+
                   | Command(resume=     |
                   |   decisions=[...])  |
                   +---------------------+
                       /         \
                 (approve)    (reject)
                    |             |
                    v             v
              Tool executes   Agent receives
              normally        rejection feedback
```

## Requirements

HITL requires a checkpointer to persist state across the interrupt:

```python
from langgraph.checkpoint.memory import MemorySaver

checkpointer = MemorySaver()
agent = create_deep_agent(
    tools=[...],
    interrupt_on={"edit_file": True},
    checkpointer=checkpointer,
)
```

Without a checkpointer, the graph state would be lost when execution pauses,
making it impossible to resume. The CLI uses `AsyncSqliteSaver` for persistent
sessions (see the Session Persistence document) or `InMemorySaver` for ephemeral
sessions.

## System Prompt Guidance

The CLI system prompt includes guidance for the agent on handling rejected tool calls
(defined in `libs/cli/deepagents_cli/agent.py`):

    Some tool calls require user approval before execution. When a tool call is
    rejected by the user:
    1. Accept their decision immediately - do NOT retry the same command
    2. Explain that you understand they rejected the action
    3. Suggest an alternative approach or ask for clarification
    4. Never attempt the exact same rejected command again

This ensures the agent respects user decisions and does not enter rejection loops.
