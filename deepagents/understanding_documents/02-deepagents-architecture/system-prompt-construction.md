# System Prompt Construction

## Overview

The system prompt in Deep Agents is not a single static string. It is dynamically
assembled from a base prompt plus contributions from each middleware. The final prompt
seen by the LLM is a `SystemMessage` with multiple content blocks, each added by a
different middleware during the `wrap_model_call()` chain.

---

## Base Prompt

**File:** `libs/deepagents/deepagents/graph.py:35`

```python
BASE_AGENT_PROMPT = "In order to complete the objective that the user asks of you, you have access to a number of standard tools."
```

This is always the starting point. If the user provides a custom `system_prompt`, it is
concatenated before the base prompt:

```python
# graph.py:257-269
if system_prompt is None:
    final_system_prompt = BASE_AGENT_PROMPT
elif isinstance(system_prompt, SystemMessage):
    new_content = [
        *system_prompt.content_blocks,
        {"type": "text", "text": f"\n\n{BASE_AGENT_PROMPT}"},
    ]
    final_system_prompt = SystemMessage(content=new_content)
else:
    final_system_prompt = system_prompt + "\n\n" + BASE_AGENT_PROMPT
```

---

## The `append_to_system_message()` Utility

**File:** `libs/deepagents/deepagents/middleware/_utils.py`

Every middleware that injects prompt content uses this shared utility:

```python
def append_to_system_message(system_message: SystemMessage | None, text: str) -> SystemMessage:
    new_content = list(system_message.content_blocks) if system_message else []
    if new_content:
        text = f"\n\n{text}"
    new_content.append({"type": "text", "text": text})
    return SystemMessage(content=new_content)
```

This creates a new `SystemMessage` with an additional `{"type": "text", "text": "..."}`
content block. The `\n\n` prefix ensures visual separation between sections.

### Multimodal Content Blocks

The `SystemMessage` uses `content_blocks` (a list of dicts) rather than a plain string.
This supports multimodal content:

```python
SystemMessage(content=[
    {"type": "text", "text": "You are a coding assistant."},
    {"type": "image_url", "image_url": {"url": "data:image/png;base64,..."}},
    {"type": "text", "text": "\n\nIn order to complete the objective..."},
])
```

When a user passes `system_prompt` as a `SystemMessage` with image content blocks,
those are preserved. Each middleware appends text blocks after the existing content.

---

## Middleware Injections (In Stack Order)

Each middleware adds its section during `wrap_model_call()`. The order matches the
middleware stack order.

### 1. MemoryMiddleware -- `<agent_memory>` XML Block

**File:** `libs/deepagents/deepagents/middleware/memory.py:93-152`

Injects AGENTS.md file contents wrapped in XML tags, plus memory management guidelines.

```xml
<agent_memory>
/path/to/AGENTS.md
# Project Overview
This is my project. It uses Python 3.12 and pytest for testing.

## Build Commands
- `pytest` to run tests
- `ruff check` for linting
</agent_memory>

<memory_guidelines>
    The above <agent_memory> was loaded in from files in your filesystem.
    As you learn from your interactions with the user, you can save new
    knowledge by calling the `edit_file` tool.

    **Learning from feedback:**
    - One of your MAIN PRIORITIES is to learn from your interactions with
      the user. These learnings can be implicit or explicit.
    - When you need to remember something, updating memory must be your
      FIRST, IMMEDIATE action...
    ...

    **When to update memories:**
    - When the user explicitly asks you to remember something
    - When the user describes your role or how you should behave
    - When the user gives feedback on your work
    ...

    **When to NOT update memories:**
    - When the information is temporary or transient
    - When the information is a one-time task request
    - Never store API keys, access tokens, passwords, or any other credentials
    ...
</memory_guidelines>
```

If no memory files are found, the block reads `(No memory loaded)`.

### 2. SkillsMiddleware -- Skills System Section

**File:** `libs/deepagents/deepagents/middleware/skills.py:434-473`

Injects a skills directory listing with progressive disclosure instructions.

```markdown
## Skills System

You have access to a skills library that provides specialized capabilities
and domain knowledge.

**User Skills**: `/skills/user/`
**Project Skills**: `/skills/project/` (higher priority)

**Available Skills:**

- **web-research**: Structured approach to conducting thorough web research
  -> Read `/skills/user/web-research/SKILL.md` for full instructions
- **code-review**: Automated code review with best practices
  -> Allowed tools: read_file, grep, glob
  -> Read `/skills/project/code-review/SKILL.md` for full instructions

**How to Use Skills (Progressive Disclosure):**

Skills follow a **progressive disclosure** pattern - you see their name and
description above, but only read full instructions when needed:

1. **Recognize when a skill applies**: Check if the user's task matches
   a skill's description
2. **Read the skill's full instructions**: Use the path shown in the
   skill list above
3. **Follow the skill's instructions**: SKILL.md contains step-by-step
   workflows, best practices, and examples
4. **Access supporting files**: Skills may include helper scripts, configs,
   or reference docs - use absolute paths
...
```

If no skills are found:
```
(No skills available yet. You can create skills in /skills/user/ or /skills/project/)
```

### 3. FilesystemMiddleware -- Filesystem and Execution Prompts

**File:** `libs/deepagents/deepagents/middleware/filesystem.py:274-291`

Always injects the filesystem tools section:

```markdown
## Filesystem Tools `ls`, `read_file`, `write_file`, `edit_file`, `glob`, `grep`

You have access to a filesystem which you can interact with using these tools.
All file paths must start with a /.

- ls: list files in a directory (requires absolute path)
- read_file: read a file from the filesystem
- write_file: write to a file in the filesystem
- edit_file: edit a file in the filesystem
- glob: find files matching a pattern (e.g., "**/*.py")
- grep: search for text within files
```

If the backend supports execution (`SandboxBackendProtocol`), also injects:

```markdown
## Execute Tool `execute`

You have access to an `execute` tool for running shell commands in a sandboxed
environment. Use this tool to run commands, scripts, tests, builds, and other
shell operations.

- execute: run a shell command in the sandbox (returns output and exit code)
```

**Conditional behavior:** If the backend does NOT support execution, the
`execute` tool is filtered out of the available tools list (not just the prompt).

### 4. SubAgentMiddleware -- Task Tool Instructions

**File:** `libs/deepagents/deepagents/middleware/subagents.py:239-265`

Injects detailed instructions for using the `task` tool:

```markdown
## `task` (subagent spawner)

You have access to a `task` tool to launch short-lived subagents that handle
isolated tasks. These agents are ephemeral -- they live only for the duration
of the task and return a single result.

When to use the task tool:
- When a task is complex and multi-step, and can be fully delegated in isolation
- When a task is independent of other tasks and can run in parallel
- When a task requires focused reasoning or heavy token/context usage...

Subagent lifecycle:
1. **Spawn** -> Provide clear role, instructions, and expected output
2. **Run** -> The subagent completes the task autonomously
3. **Return** -> The subagent provides a single structured result
4. **Reconcile** -> Incorporate or synthesize the result into the main thread

When NOT to use the task tool:
- If you need to see the intermediate reasoning or steps
- If the task is trivial (a few tool calls or simple lookup)
- If delegating does not reduce token usage, complexity, or context switching
...

## Important Task Tool Usage Notes to Remember
- Whenever possible, parallelize the work that you do...
- Remember to use the `task` tool to silo independent tasks...

Available subagent types:
- general-purpose: General-purpose agent for researching complex questions,
  searching for files and content, and executing multi-step tasks...
```

---

## Per-Tool Descriptions

Each tool has its own description string that is sent to the LLM as part of the tool
schema. These are defined in `libs/deepagents/deepagents/middleware/filesystem.py`:

| Tool         | Description Summary                                                    |
|--------------|------------------------------------------------------------------------|
| `ls`         | Lists all files in a directory. Use before read_file or edit_file.     |
| `read_file`  | Reads a file. Use pagination with offset/limit for large files. Read before editing. |
| `write_file` | Writes to a new file. Prefer editing existing files over creating new ones. |
| `edit_file`  | Performs exact string replacements. Must read file first. Preserve indentation. |
| `glob`       | Find files matching a glob pattern (`**/*.py`, `*.txt`, etc.).         |
| `grep`       | Search for literal text pattern across files. Not regex. Supports output_mode. |
| `execute`    | Executes a shell command in sandbox. Verify dirs first. Quote paths with spaces. Avoid grep/find/cat -- use tools instead. |
| `task`       | Launch subagent for complex multi-step tasks. Provide detailed description. |
| `write_todos`| Manage a todo list for task tracking.                                  |

---

## Assembly Order Visualization

```
SystemMessage content_blocks:
┌─────────────────────────────────────────────────────────────────┐
│ Block 0: User system_prompt (if provided)                       │
│   "You are a coding assistant specializing in Python."          │
├─────────────────────────────────────────────────────────────────┤
│ Block 1: BASE_AGENT_PROMPT                                      │
│   "In order to complete the objective that the user asks of     │
│    you, you have access to a number of standard tools."         │
├─────────────────────────────────────────────────────────────────┤
│ Block 2: MemoryMiddleware (if configured)                       │
│   "<agent_memory>...</agent_memory>                             │
│    <memory_guidelines>...</memory_guidelines>"                  │
├─────────────────────────────────────────────────────────────────┤
│ Block 3: SkillsMiddleware (if configured)                       │
│   "## Skills System\n\nYou have access to a skills library..."  │
├─────────────────────────────────────────────────────────────────┤
│ Block 4: FilesystemMiddleware                                   │
│   "## Filesystem Tools `ls`, `read_file`, ...                   │
│    ## Execute Tool `execute` (if backend supports it)"          │
├─────────────────────────────────────────────────────────────────┤
│ Block 5: SubAgentMiddleware                                     │
│   "## `task` (subagent spawner)\n\nYou have access to a        │
│    `task` tool to launch short-lived subagents..."              │
└─────────────────────────────────────────────────────────────────┘
```

Each block is a `{"type": "text", "text": "..."}` dict in the `content` list.

---

## Example: Final Assembled Prompt

For an agent created with:
```python
agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-5-20250929",
    backend=LocalShellBackend(root_dir="/my/project"),
    memory=["/AGENTS.md"],
)
```

The final system prompt (assembled fresh for each model call) would look approximately
like this:

```
In order to complete the objective that the user asks of you, you have access
to a number of standard tools.

<agent_memory>
/AGENTS.md
# My Project
Built with Python 3.12. Use pytest for testing.
</agent_memory>

<memory_guidelines>
    The above <agent_memory> was loaded in from files in your filesystem.
    As you learn from your interactions with the user, you can save new
    knowledge by calling the `edit_file` tool.
    ...
</memory_guidelines>

## Filesystem Tools `ls`, `read_file`, `write_file`, `edit_file`, `glob`, `grep`

You have access to a filesystem which you can interact with using these tools.
All file paths must start with a /.

- ls: list files in a directory (requires absolute path)
- read_file: read a file from the filesystem
- write_file: write to a file in the filesystem
- edit_file: edit a file in the filesystem
- glob: find files matching a pattern (e.g., "**/*.py")
- grep: search for text within files

## Execute Tool `execute`

You have access to an `execute` tool for running shell commands in a sandboxed
environment. Use this tool to run commands, scripts, tests, builds, and other
shell operations.

- execute: run a shell command in the sandbox (returns output and exit code)

## `task` (subagent spawner)

You have access to a `task` tool to launch short-lived subagents that handle
isolated tasks. These agents are ephemeral -- they live only for the duration
of the task and return a single result.

When to use the task tool:
- When a task is complex and multi-step, and can be fully delegated in isolation
- When a task is independent of other tasks and can run in parallel
...

Available subagent types:
- general-purpose: General-purpose agent for researching complex questions,
  searching for files and content, and executing multi-step tasks. When you
  are searching for a keyword or file and are not confident that you will find
  the right match in the first few tries use this agent to perform the search
  for you. This agent has access to all tools as the main agent.
```

---

## Dynamic Behavior

### Execute Tool Filtering

The `FilesystemMiddleware.wrap_model_call()` dynamically checks whether the backend
supports execution at each model call. If the backend does NOT implement
`SandboxBackendProtocol`:

1. The `execute` tool is **removed** from the tools list
2. The `EXECUTION_SYSTEM_PROMPT` is **not included** in the prompt

This means the model never sees the execute tool or its instructions when execution
is not available.

```python
# filesystem.py wrap_model_call():
if has_execute_tool:
    backend = self._get_backend(request.runtime)
    backend_supports_execution = _supports_execution(backend)
    if not backend_supports_execution:
        filtered_tools = [t for t in request.tools if t.name != "execute"]
        request = request.override(tools=filtered_tools)
```

### Skills Are Dynamic

Skills are re-scanned on each agent invocation (in `before_agent()`). If skills change
between invocations (files added/removed from `/skills/`), the system prompt will
reflect the current state of available skills.

### Memory Is Loaded Once

Memory (`AGENTS.md` files) is loaded in `before_agent()` and stored in
`state["memory_contents"]`. On subsequent turns within the same thread, the memory
is **not reloaded** -- it uses the cached value from state. However, since the agent
can `edit_file` the AGENTS.md files, and the memory prompt reads from state (not from
the actual files), the agent's edits to memory take effect on the **next conversation
thread**, not the current one.

---

## Prompt Caching

The `AnthropicPromptCachingMiddleware` (position 7 in the stack) optimizes API costs
for Anthropic models by adding cache control markers to the system prompt. This allows
Anthropic's API to cache the static portions of the prompt between requests.

For non-Anthropic models, this middleware silently does nothing
(`unsupported_model_behavior="ignore"`).

---

## Related Documentation

- [The Middleware Pattern](./the-middleware-pattern.md) -- How each middleware hooks in
- [Agent Loop in Detail](./agent-loop-in-detail.md) -- When prompt assembly happens
- [Project Overview](./project-overview.md) -- High-level architecture
