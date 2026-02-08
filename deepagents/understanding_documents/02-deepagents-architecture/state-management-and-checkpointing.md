# State Management and Checkpointing

## Overview

Deep Agents uses LangGraph's state management to track conversation history, file
contents, and other agent metadata. State is a typed dictionary that flows through
the agent loop. After each step, state can be persisted via a checkpointer for
resumability and multi-turn conversations.

---

## LangGraph State Schema

The agent state extends `AgentState` (from LangChain) with additional fields contributed
by each middleware. The base `FilesystemState` is defined in
`libs/deepagents/deepagents/middleware/filesystem.py:166-170`:

```python
class FilesystemState(AgentState):
    files: Annotated[NotRequired[dict[str, FileData]], _file_data_reducer]
```

The full state dict at runtime contains:

```python
{
    # Core (from AgentState)
    "messages": list[AnyMessage],           # Conversation history

    # Filesystem (from FilesystemState)
    "files": dict[str, FileData],           # Virtual filesystem contents

    # TodoList (from TodoListMiddleware)
    "todos": list[dict],                    # Task tracking items

    # Memory (from MemoryState) -- private, not in final output
    "memory_contents": dict[str, str],      # AGENTS.md file contents

    # Skills (from SkillsState) -- private, not in final output
    "skills_metadata": list[SkillMetadata], # Discovered skill metadata

    # Summarization context
    "context": dict,                        # Additional context

    # Structured output (optional)
    "structured_response": Any,             # Response format output
}
```

**Important:** Fields annotated with `PrivateStateAttr` (`memory_contents`,
`skills_metadata`) are excluded from the final agent output. They exist in state
during execution but are not propagated to parent agents or returned to the caller.

---

## FileData Format

`FileData` is a `TypedDict` that represents a single file in the virtual filesystem.

**File:** `libs/deepagents/deepagents/middleware/filesystem.py:60-70`

```python
class FileData(TypedDict):
    content: list[str]      # Lines of the file
    created_at: str         # ISO 8601 timestamp of file creation
    modified_at: str        # ISO 8601 timestamp of last modification
```

### Example

```python
{
    "/hello.py": {
        "content": [
            "#!/usr/bin/env python3",
            "print('Hello, world!')",
        ],
        "created_at": "2025-01-15T10:30:00.000000",
        "modified_at": "2025-01-15T10:30:00.000000",
    },
    "/README.md": {
        "content": [
            "# My Project",
            "",
            "A sample project.",
        ],
        "created_at": "2025-01-15T09:00:00.000000",
        "modified_at": "2025-01-15T11:45:00.000000",
    },
}
```

Key points:
- Each line is a separate string in the `content` list (no trailing newlines per line)
- Timestamps are ISO 8601 format
- File paths are absolute, starting with `/`
- The entire `files` dict is stored in `state["files"]`

---

## The `_file_data_reducer` Explained

**File:** `libs/deepagents/deepagents/middleware/filesystem.py:73-106`

LangGraph uses **annotated reducers** to control how state updates merge. The
`_file_data_reducer` handles the `files` field:

```python
def _file_data_reducer(
    left: dict[str, FileData] | None,
    right: dict[str, FileData | None],
) -> dict[str, FileData]:
```

### Behavior

The reducer merges two file dictionaries. `left` is the existing state, `right` is the
update. The critical feature is that **`None` values in `right` act as deletion markers**.

```
left  = {"/a.txt": FileData(...), "/b.txt": FileData(...)}
right = {"/b.txt": None, "/c.txt": FileData(...)}
                    ^^^^
                    deletion marker

result = {"/a.txt": FileData(...), "/c.txt": FileData(...)}
          ^                         ^
          kept from left            added from right
          /b.txt was deleted
```

### Implementation

```python
def _file_data_reducer(left, right):
    if left is None:
        # First initialization: filter out None values
        return {k: v for k, v in right.items() if v is not None}

    result = {**left}
    for key, value in right.items():
        if value is None:
            result.pop(key, None)   # Delete the file
        else:
            result[key] = value     # Add or update the file
    return result
```

### How Updates Flow

When `StateBackend.write()` creates a file, it returns:

```python
WriteResult(path="/new.txt", files_update={"/new.txt": new_file_data})
```

The `FilesystemMiddleware` tool wrapper converts this to a `Command`:

```python
Command(
    update={
        "files": {"/new.txt": new_file_data},     # Goes through _file_data_reducer
        "messages": [ToolMessage(content="Updated file /new.txt", ...)],
    }
)
```

LangGraph then calls `_file_data_reducer(current_files, {"/new.txt": new_file_data})`
to merge the update into state.

---

## Checkpointers

Checkpointers persist the full agent state after each step, enabling:

1. **Resumability** -- continue a conversation after the process restarts
2. **Multi-turn conversations** -- maintain state across separate `invoke()` calls
3. **Human-in-the-loop** -- pause, inspect, approve, and resume
4. **Branching** -- explore alternative conversation paths

### InMemorySaver

```python
from langgraph.checkpoint.memory import InMemorySaver

agent = create_deep_agent(checkpointer=InMemorySaver())
```

- Stores checkpoints in a Python dictionary
- Lost when the process exits
- Fastest option for testing and single-session use
- Good for: unit tests, short-lived agents, development

### SqliteSaver

```python
from langgraph.checkpoint.sqlite.aio import AsyncSqliteSaver

async with AsyncSqliteSaver.from_conn_string("agent_state.db") as saver:
    agent = create_deep_agent(checkpointer=saver)
```

- Stores checkpoints in a SQLite database file
- Survives process restarts
- Used by the CLI for persistent sessions
- Good for: CLI tools, local development, single-user applications

### Thread IDs

Every checkpointed conversation requires a `thread_id` in the config:

```python
config = {"configurable": {"thread_id": "session-123"}}

# First turn
result = agent.invoke(
    {"messages": [{"role": "user", "content": "Hello"}]},
    config=config,
)

# Second turn -- resumes from the checkpoint
result = agent.invoke(
    {"messages": [{"role": "user", "content": "What did I say?"}]},
    config=config,
)
```

---

## How Resume Works

When `agent.invoke()` is called with an existing `thread_id`:

```
1. Load checkpoint
   └── Checkpointer retrieves the last saved state for thread_id
       State contains: messages, files, todos, memory_contents, etc.

2. Deserialize messages
   └── Messages are restored from their serialized form
       Tool calls, tool results, and AI messages are all preserved

3. Apply new input
   └── The new user message is appended to the existing messages list

4. Run middleware before_agent
   └── Each middleware's before_agent() runs
       MemoryMiddleware: skips if memory_contents already in state
       SkillsMiddleware: skips if skills_metadata already in state
       PatchToolCallsMiddleware: repairs any dangling tool calls

5. Continue agent loop
   └── The agent loop resumes with the full conversation history
       LLM sees all previous messages plus the new input

6. Checkpoint after each step
   └── After each model call and tool execution, state is saved
```

### Checkpoint Contents

A checkpoint contains the complete serialized state:

```python
{
    "messages": [
        HumanMessage("Hello"),
        AIMessage("Hi! How can I help?", tool_calls=[...]),
        ToolMessage("Files listed: /a.txt, /b.txt", tool_call_id="..."),
        AIMessage("I found 2 files in the root directory."),
        HumanMessage("What did I say?"),           # <-- new input
    ],
    "files": {
        "/a.txt": {"content": ["..."], "created_at": "...", "modified_at": "..."},
        "/b.txt": {"content": ["..."], "created_at": "...", "modified_at": "..."},
    },
    "todos": [...],
    # memory_contents and skills_metadata are private (not checkpointed)
}
```

---

## State Updates via Commands

The LangGraph `Command` object is the mechanism for tools to update state atomically.
This is necessary because state cannot be mutated directly during tool execution.

```python
from langgraph.types import Command

# A tool returning a state update:
def my_tool(runtime: ToolRuntime) -> Command:
    return Command(
        update={
            "files": {"/new.txt": file_data},        # Triggers _file_data_reducer
            "messages": [ToolMessage(content="Done")], # Appended to messages
        }
    )
```

When a tool returns a `Command`, LangGraph:
1. Extracts the `update` dict
2. Applies each key through its annotated reducer (e.g., `_file_data_reducer` for `files`)
3. Checkpoints the resulting state

Tools can also return plain strings or `ToolMessage` objects if no state update is needed.

---

## State in Subagents

When a subagent is invoked via the `task` tool, it receives a **copy** of the parent
state with certain keys excluded:

```python
# libs/deepagents/deepagents/middleware/subagents.py:127
_EXCLUDED_STATE_KEYS = {
    "messages",           # Subagent gets a fresh HumanMessage
    "todos",              # Subagent maintains its own todo list
    "structured_response",
    "skills_metadata",    # Subagent discovers skills independently
    "memory_contents",    # Subagent loads memory independently
}
```

The subagent:
- Receives `state["files"]` (can read/write shared files)
- Gets a fresh `messages` list with only the task description
- Returns only its final message and any file updates to the parent

---

## Summarization and State

The `SummarizationMiddleware` manages the size of `state["messages"]` to prevent
context window overflow:

1. **Before each model call**, checks if messages exceed the trigger threshold
2. If exceeded, **partitions** messages into "to summarize" and "to keep"
3. **Offloads** old messages to backend (e.g., `/conversation_history/{thread_id}.md`)
4. **Generates** a summary using the configured model
5. **Replaces** old messages with a summary `HumanMessage` + kept messages
6. The state update uses `RemoveMessage(id=REMOVE_ALL_MESSAGES)` followed by the new
   message list

This ensures the agent always operates within its context window while preserving
access to full history via the filesystem.

---

## Related Documentation

- [Backends and Protocols](./backends-and-protocols.md) -- How backends implement storage
- [Agent Loop in Detail](./agent-loop-in-detail.md) -- How state flows through the loop
- [The Middleware Pattern](./the-middleware-pattern.md) -- How middleware contributes state schemas
