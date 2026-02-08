# Memory System

The memory system provides persistent, cross-session context to agents by loading
AGENTS.md files and injecting their contents into the system prompt. Agents can also
write back to these files, enabling them to learn from user interactions over time.

**Source file:** `libs/deepagents/deepagents/middleware/memory.py`

## Overview

The memory system implements support for the AGENTS.md specification
(https://agents.md/), a standard for providing project-specific context and
instructions to AI agents. Unlike skills (which are on-demand workflows), memory
is always loaded and provides persistent context at every agent invocation.

## AGENTS.md Specification

AGENTS.md files are standard Markdown documents with no required internal structure.
They typically contain:

- Project overview and architecture notes
- Build and test commands
- Code style guidelines
- User preferences and workflows
- Information learned from past interactions

The specification is defined at https://agents.md/ and provides a convention for
AI agents to discover and consume project-level context.

## Memory Sources

Sources are paths to AGENTS.md files that get loaded in order and combined into the
system prompt. The CLI configures two default sources:

1. **User-level memory:** `~/.deepagents/{agent_name}/AGENTS.md` -- personal
   preferences and patterns that persist across all projects.
2. **Project-level memory:** `./.deepagents/AGENTS.md` -- project-specific context
   such as build commands, architecture decisions, and coding conventions.

Sources are specified as a list of file paths when creating the middleware:

```python
middleware = MemoryMiddleware(
    backend=backend,
    sources=[
        "~/.deepagents/AGENTS.md",
        "./.deepagents/AGENTS.md",
    ],
)
```

Multiple sources are concatenated in order, with all content included. Later sources
appear after earlier ones in the combined prompt.

## Source Loading Process

Memory loading happens in the `before_agent()` hook at **memory.py:303-330**:

1. **Skip if already loaded:** If `memory_contents` is already present in state,
   the middleware returns `None` (no-op). This prevents reloading on every agent
   loop iteration.

2. **Resolve backend:** The middleware calls `_get_backend()` (memory.py:190-212),
   which either returns the backend directly or invokes a factory function with
   a constructed `ToolRuntime`.

3. **Load each source:** For each path in `self.sources`, the middleware calls
   `_load_memory_from_backend_sync()` (memory.py:270-301):
   - Calls `backend.download_files([path])` to fetch the file.
   - If the file is not found (`error == "file_not_found"`), it silently returns
     `None` -- memory files are optional.
   - Other errors raise a `ValueError`.
   - On success, decodes the bytes to UTF-8 string.

4. **Store in state:** Returns a `MemoryStateUpdate` containing a dict mapping
   source paths to their content.

## System Prompt Injection

The injection happens via `wrap_model_call()` at **memory.py:377-392**, which calls
`modify_request()` at **memory.py:361-375**:

1. Reads `memory_contents` from the request state.
2. Calls `_format_agent_memory()` (memory.py:214-235) which:
   - Iterates over sources in order.
   - For each source with content, formats it as `{path}\n{content}`.
   - Joins all sections with double newlines.
   - Inserts the combined text into the `MEMORY_SYSTEM_PROMPT` template.
3. Appends the formatted memory to the system message via `append_to_system_message()`.

## The MEMORY_SYSTEM_PROMPT Template

The full template is defined at **memory.py:93-152**. It consists of two XML blocks:

### The agent_memory block

```xml
<agent_memory>
{agent_memory}
</agent_memory>
```

This contains the combined file paths and their contents from all loaded sources.

### The memory_guidelines block

```xml
<memory_guidelines>
    The above <agent_memory> was loaded in from files in your filesystem.
    As you learn from your interactions with the user, you can save new
    knowledge by calling the `edit_file` tool.

    **Learning from feedback:**
    - One of your MAIN PRIORITIES is to learn from your interactions with
      the user. These learnings can be implicit or explicit.
    - When you need to remember something, updating memory must be your
      FIRST, IMMEDIATE action - before responding to the user.
    - When user says something is better/worse, capture WHY and encode
      it as a pattern.
    - Each correction is a chance to improve permanently.
    - A great opportunity to update your memories is when the user
      interrupts a tool call and provides feedback.
    - Look for the underlying principle behind corrections.

    **Asking for information:**
    - If you lack context to perform an action, explicitly ask the user.
    - It is preferred for you to ask for information, don't assume.
    - When the user provides useful information, update memories immediately.

    **When to update memories:**
    - When user explicitly asks to remember something
    - When user describes your role or behavior
    - When user gives feedback on your work
    - When user provides information required for tool use
    - When user provides context useful for future tasks
    - When you discover new patterns or preferences

    **When to NOT update memories:**
    - Temporary or transient information
    - One-time task requests
    - Simple questions that don't reveal lasting preferences
    - Acknowledgments or small talk
    - Stale or irrelevant information
    - NEVER store API keys, access tokens, passwords, or any credentials

    **Examples:**
    (Three examples showing remembering user info, implicit preferences,
     and not remembering transient information)
</memory_guidelines>
```

The guidelines are comprehensive and instruct the agent on:
- Prioritizing memory updates as the first action
- Capturing implicit preferences from user corrections
- Distinguishing between durable knowledge and transient information
- Never storing secrets or credentials

## How the Agent Writes Back

The agent updates memory by calling the `edit_file` tool on the AGENTS.md files.
This works because:

1. The memory system tells the agent where the files are located (the source paths
   are included in the `<agent_memory>` block).
2. The `edit_file` tool is available through `FilesystemMiddleware`.
3. The agent can add, modify, or remove sections of the AGENTS.md file based on
   what it learns.

For example, if a user says "I prefer TypeScript over JavaScript for examples",
the agent would:

1. Recognize this as a lasting preference (per the guidelines).
2. Immediately call `edit_file` on the AGENTS.md to add a note about the preference.
3. Then continue responding to the user.

## Private State Attribute

Memory contents are stored using LangChain's `PrivateStateAttr` annotation:

```python
class MemoryState(AgentState):
    memory_contents: NotRequired[Annotated[dict[str, str], PrivateStateAttr]]
```

**Source:** memory.py:76-84

The `PrivateStateAttr` annotation means:
- The `memory_contents` field is stored in the agent's internal state.
- It is **not propagated** to parent agents when running as a subagent.
- It is not visible in the agent's public output state.
- It persists across agent loop iterations within a single invocation.

This prevents memory contents from leaking into parent agent contexts or being
included in checkpoint state unnecessarily.

## MemoryState and MemoryStateUpdate

The middleware defines two TypedDicts for state management:

```python
class MemoryState(AgentState):
    memory_contents: NotRequired[Annotated[dict[str, str], PrivateStateAttr]]

class MemoryStateUpdate(TypedDict):
    memory_contents: dict[str, str]
```

`MemoryState` extends `AgentState` to add the `memory_contents` field.
`MemoryStateUpdate` is returned from `before_agent()` to populate the state.

## Async Support

The middleware provides async variants:
- `abefore_agent()` at memory.py:332-359 -- uses `await backend.adownload_files()`
- `awrap_model_call()` at memory.py:394-409 -- async handler invocation

Both follow the same logic as their sync counterparts.

## Integration with the CLI

In `libs/cli/deepagents_cli/agent.py`, the CLI sets up memory with:

```python
if enable_memory:
    memory_sources = [str(settings.get_user_agent_md_path(assistant_id))]
    project_agent_md = settings.get_project_agent_md_path()
    if project_agent_md:
        memory_sources.append(str(project_agent_md))

    agent_middleware.append(
        MemoryMiddleware(
            backend=FilesystemBackend(),
            sources=memory_sources,
        )
    )
```

The CLI uses `FilesystemBackend` for memory (even in sandbox mode) because
AGENTS.md files live on the local filesystem, not in the sandbox.

## Integration with Deep Agents

In `graph.py`, memory is an optional feature:

```python
if memory is not None:
    deepagent_middleware.append(MemoryMiddleware(backend=backend, sources=memory))
```

Memory middleware is added to the main agent's middleware stack but **not** to
subagent stacks. This means subagents inherit the system prompt context but do
not independently load or modify memory.

## Memory Loading Flow Diagram

```
  Agent invocation starts
         |
         v
  +------------------+
  | before_agent()   |
  | Check if memory  |
  | already loaded   |
  +------------------+
       /        \
  (loaded)    (not loaded)
      |            |
      v            v
   Return     +------------------+
   None       | For each source: |
              | download_files() |
              +------------------+
                     |
                     v
              +------------------+
              | Store in state   |
              | as MemoryState   |
              | Update           |
              +------------------+
                     |
                     v
  Agent loop iteration
         |
         v
  +------------------+
  | wrap_model_call()|
  | -> modify_request|
  +------------------+
         |
         v
  +------------------+
  | Format memory    |
  | into XML blocks  |
  +------------------+
         |
         v
  +------------------+
  | Append to system |
  | message          |
  +------------------+
         |
         v
  Model receives system
  prompt with <agent_memory>
  and <memory_guidelines>
```

## Key Design Decisions

1. **Optional files:** Memory files that do not exist are silently skipped. This
   allows agents to start with empty memory and build it up over time.

2. **Order matters:** Sources are loaded in list order. The user-level file appears
   first, followed by the project-level file. Both are included in full.

3. **No merging or deduplication:** All source contents are concatenated as-is.
   If the same information appears in both files, it will be included twice.

4. **Backend abstraction:** Memory loading goes through the `BackendProtocol`,
   which means it works with any backend (filesystem, state, remote storage).

5. **Load-once per invocation:** The `before_agent()` hook checks for existing
   `memory_contents` and skips if present. This prevents redundant I/O during
   the agent loop.
