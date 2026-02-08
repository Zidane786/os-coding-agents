# Tool Calling and Function Calling

> Prerequisite: [The Agent Loop](the-agent-loop.md)
>
> Next: [LLM Providers and Models](llm-providers-and-models.md)

---

## What Is Tool Calling?

Tool calling (also called "function calling") is the mechanism by which an LLM
tells your code to execute a specific action. Instead of generating free-form
text, the LLM outputs a **structured JSON object** that specifies:

1. **Which tool** to call (by name)
2. **What arguments** to pass (matching a predefined schema)

This is the bridge between "the LLM can think" and "the LLM can act." Without
tool calling, an LLM is just a text generator. With it, the LLM becomes an
agent.

```
WITHOUT tool calling:
  LLM output: "You should read the file auth.py to find the bug."
  (just text -- nothing actually happens)

WITH tool calling:
  LLM output: {
    "tool_calls": [{
      "name": "read_file",
      "args": {"file_path": "/auth.py", "offset": 0, "limit": 100}
    }]
  }
  (structured request -- your code executes it and returns results)
```

---

## How It Works: End to End

Here is the complete flow from tool definition to execution:

```
SETUP (once, at agent creation):

  1. Define tool schemas
     +---------------------------+
     | name: "read_file"         |
     | description: "Reads a     |
     |   file from filesystem"   |
     | parameters:               |
     |   file_path: string (req) |
     |   offset: int (opt)       |
     |   limit: int (opt)        |
     +---------------------------+

  2. Pass schemas to LLM via API
     (schemas become part of the prompt the LLM sees)


RUNTIME (each agent loop iteration):

  3. LLM sees tools + conversation -> decides to call one
     +------------------------------------------+
     | AIMessage:                                |
     |   tool_calls: [{                          |
     |     id: "call_abc123",                    |
     |     name: "read_file",                    |
     |     args: {"file_path": "/auth.py"}       |
     |   }]                                      |
     +------------------------------------------+

  4. Your code executes the tool
     read_file(file_path="/auth.py")
     -> returns file contents

  5. Result sent back as ToolMessage
     +------------------------------------------+
     | ToolMessage:                              |
     |   tool_call_id: "call_abc123"             |
     |   content: "     1  def authenticate..."  |
     +------------------------------------------+

  6. LLM sees the result and continues
```

---

## Tool Schema Format

Tools are defined using JSON Schema. Each tool has three components:

### 1. Name

A short, unique identifier. This is what the LLM uses to reference the tool.

```
"read_file", "edit_file", "grep", "execute", "task"
```

### 2. Description

A natural language explanation of what the tool does, when to use it, and any
important constraints. **This is critical** -- the LLM reads descriptions to
decide when and how to use each tool.

Example from Deep Agents (`EDIT_FILE_TOOL_DESCRIPTION` in
`libs/deepagents/deepagents/middleware/filesystem.py`):

```
Performs exact string replacements in files.

Usage:
- You must read the file before editing. This tool will error if you
  attempt an edit without reading the file first.
- When editing, preserve the exact indentation (tabs/spaces) from the
  read output. Never include line number prefixes in old_string or
  new_string.
- ALWAYS prefer editing existing files over creating new ones.
- Only use emojis if the user explicitly requests it.
```

### 3. Parameters

A JSON Schema object defining the arguments the tool accepts. Each parameter
has a type, description, and whether it is required or optional.

Example schema for `read_file` (as the LLM sees it):

```json
{
  "name": "read_file",
  "description": "Reads a file from the filesystem. ...",
  "parameters": {
    "type": "object",
    "properties": {
      "file_path": {
        "type": "string",
        "description": "Absolute path to the file to read."
      },
      "offset": {
        "type": "integer",
        "description": "Line number to start reading from (0-indexed).",
        "default": 0
      },
      "limit": {
        "type": "integer",
        "description": "Maximum number of lines to read.",
        "default": 100
      }
    },
    "required": ["file_path"]
  }
}
```

---

## The tool_call -> tool_result Message Flow

Tool calling follows a strict message protocol. Understanding this protocol is
essential for debugging agent behavior.

```
Message sequence:

  1. HumanMessage
     content: "read auth.py"

  2. AIMessage (from LLM)
     content: ""  (empty or reasoning text)
     tool_calls: [
       {
         "id": "toolu_01ABC",
         "name": "read_file",
         "args": {"file_path": "/auth.py"}
       }
     ]

  3. ToolMessage (from tool execution)
     tool_call_id: "toolu_01ABC"    <-- matches the id above
     name: "read_file"
     content: "     1\tdef authenticate(user):..."

  4. AIMessage (from LLM, next iteration)
     content: "The file contains an authentication function..."
     tool_calls: []  (no more tools needed)
```

Key points:
- Each `tool_call` has a unique `id`
- Each `ToolMessage` references that `id` via `tool_call_id`
- This pairing lets the LLM match results to requests (important when multiple
  tools are called in parallel)
- The LLM can call **multiple tools in a single response** (parallel tool calling)

### Parallel Tool Calling

An LLM can request multiple tool calls in a single message:

```
AIMessage:
  tool_calls: [
    {"id": "call_1", "name": "read_file", "args": {"file_path": "/auth.py"}},
    {"id": "call_2", "name": "read_file", "args": {"file_path": "/config.py"}},
    {"id": "call_3", "name": "grep",      "args": {"pattern": "TODO"}}
  ]
```

All three are executed, and three `ToolMessage` objects are returned:

```
ToolMessage(tool_call_id="call_1", content="... auth.py contents ...")
ToolMessage(tool_call_id="call_2", content="... config.py contents ...")
ToolMessage(tool_call_id="call_3", content="/auth.py\n/utils.py")
```

The LLM sees all three results and continues. This is powerful for efficiency
-- reading multiple files at once instead of one at a time.

---

## Why Descriptions Matter

The LLM reads tool descriptions to decide:
1. **Whether** to use a tool at all
2. **Which** tool to use for a given subtask
3. **How** to format the arguments

Good descriptions are the difference between an agent that works well and one
that flounders. Deep Agents invests heavily in tool descriptions. Here are
excerpts from real descriptions in the codebase:

### `GREP_TOOL_DESCRIPTION` (search)

```
Search for a text pattern across files.

Searches for literal text (not regex) and returns matching files or
content based on output_mode. Special characters like parentheses,
brackets, pipes, etc. are treated as literal characters, not regex
operators.

Examples:
- Search all files: grep(pattern="TODO")
- Search Python files only: grep(pattern="import", glob="*.py")
- Show matching lines: grep(pattern="error", output_mode="content")
- Search for code with special chars: grep(pattern="def __init__(self):")
```

### `EXECUTE_TOOL_DESCRIPTION` (shell commands)

```
Executes a shell command in an isolated sandbox environment.
...
VERY IMPORTANT: You MUST avoid using search commands like find and grep.
Instead use the grep, glob tools to search. You MUST avoid read tools
like cat, head, tail, and use read_file to read files.
```

Notice the explicit instructions telling the LLM what NOT to do. Without these,
the LLM might use `cat` instead of `read_file` or `grep` (the shell command)
instead of `grep` (the tool). Tool descriptions are part of the prompt
engineering that makes agents reliable.

---

## How Deep Agents Defines Tools

Deep Agents uses LangChain's `StructuredTool.from_function()` to define tools.
This function takes a Python function (with type annotations) and wraps it into
a tool the LLM can call.

Here is a simplified version of how `read_file` is defined
(from `libs/deepagents/deepagents/middleware/filesystem.py`):

```python
from langchain_core.tools import StructuredTool
from typing import Annotated

def sync_read_file(
    file_path: Annotated[str, "Absolute path to the file to read."],
    runtime: ToolRuntime,
    offset: Annotated[int, "Line number to start reading from."] = 0,
    limit: Annotated[int, "Maximum number of lines to read."] = 100,
) -> str:
    """Synchronous wrapper for read_file tool."""
    backend = self._get_backend(runtime)
    validated_path = _validate_path(file_path)
    return backend.read(validated_path, offset=offset, limit=limit)

async def async_read_file(
    file_path: Annotated[str, "Absolute path to the file to read."],
    runtime: ToolRuntime,
    offset: Annotated[int, "Line number to start reading from."] = 0,
    limit: Annotated[int, "Maximum number of lines to read."] = 100,
) -> str:
    """Asynchronous wrapper for read_file tool."""
    backend = self._get_backend(runtime)
    validated_path = _validate_path(file_path)
    return await backend.aread(validated_path, offset=offset, limit=limit)

read_file_tool = StructuredTool.from_function(
    name="read_file",
    description=READ_FILE_TOOL_DESCRIPTION,
    func=sync_read_file,
    coroutine=async_read_file,
)
```

Key aspects of this pattern:

1. **`Annotated[type, "description"]`** -- The string in `Annotated` becomes the
   parameter description in the JSON schema that the LLM sees.

2. **Both sync and async** -- Deep Agents provides both `func` (synchronous) and
   `coroutine` (asynchronous) handlers. The async version is used when the agent
   loop runs via `astream()` (the common case in the CLI).

3. **`ToolRuntime`** -- A special parameter injected by LangChain that gives the
   tool access to the current agent state, backend, and configuration. It is not
   visible to the LLM.

4. **Separate name and description** -- The `name` is the tool identifier; the
   `description` is the long-form explanation the LLM reads.

---

## Deep Agents' Tool Suite

Deep Agents provides these built-in tools via middleware:

| Tool         | Provided By              | Purpose                                    |
|--------------|--------------------------|--------------------------------------------|
| `write_todos`| `TodoListMiddleware`     | Manage a structured todo list              |
| `read_todos` | `TodoListMiddleware`     | Read the current todo list                 |
| `ls`         | `FilesystemMiddleware`   | List files in a directory                  |
| `read_file`  | `FilesystemMiddleware`   | Read file contents with line numbers       |
| `write_file` | `FilesystemMiddleware`   | Create a new file                          |
| `edit_file`  | `FilesystemMiddleware`   | Exact string replacement in existing files |
| `glob`       | `FilesystemMiddleware`   | Find files by pattern (e.g., `**/*.py`)    |
| `grep`       | `FilesystemMiddleware`   | Search file contents for literal text      |
| `execute`    | `FilesystemMiddleware`   | Run shell commands (if sandbox backend)    |
| `task`       | `SubAgentMiddleware`     | Spawn ephemeral sub-agents                 |

Each tool is defined using the `StructuredTool.from_function()` pattern shown
above. The `FilesystemMiddleware` creates all filesystem-related tools in its
`__init__()` method, and the `SubAgentMiddleware` creates the `task` tool.

---

## The Difference Between `edit_file` and Diff-Based Editing

A notable design choice in Deep Agents: the `edit_file` tool uses **exact
string replacement**, not diff/patch format. The LLM provides:
- `old_string`: The exact text to find in the file
- `new_string`: The exact text to replace it with

This is implemented by `perform_string_replacement()` in
`libs/deepagents/deepagents/backends/utils.py`:

```python
def perform_string_replacement(content, old_string, new_string, replace_all):
    occurrences = content.count(old_string)

    if occurrences == 0:
        return "Error: String not found in file"

    if occurrences > 1 and not replace_all:
        return "Error: String appears N times. Use replace_all=True or
                provide more context."

    new_content = content.replace(old_string, new_string)
    return new_content, occurrences
```

Why exact string replacement instead of diffs?
1. **LLMs are better at it** -- Generating exact strings is more natural for
   LLMs than generating line numbers or diff hunks.
2. **Verification** -- If the old string is not found, the edit fails
   explicitly rather than applying to the wrong location.
3. **Uniqueness enforcement** -- If the string appears multiple times, the LLM
   must provide more context to disambiguate, reducing errors.

---

## Summary

1. Tool calling lets LLMs output structured JSON requests instead of free text
2. Tools are defined with a name, description (critical for LLM behavior), and parameter schema
3. The flow is: LLM emits `tool_call` -> your code executes it -> `ToolMessage` with results -> LLM continues
4. Deep Agents uses `StructuredTool.from_function()` with both sync and async handlers
5. Tool descriptions are prompt engineering -- they teach the LLM when and how to use each tool
6. `edit_file` uses exact string replacement (not diffs), enforced by `perform_string_replacement()`

---

> Next: [LLM Providers and Models](llm-providers-and-models.md) -- How Deep Agents supports different LLMs.
