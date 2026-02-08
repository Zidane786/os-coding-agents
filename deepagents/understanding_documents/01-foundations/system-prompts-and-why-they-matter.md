# System Prompts and Why They Matter

> Prerequisite: [LLM Providers and Models](llm-providers-and-models.md)
>
> Next: [LangGraph and LangChain Basics](langgraph-and-langchain-basics.md)

---

## What Is a System Prompt?

A **system prompt** is a set of instructions prepended to every LLM call that
shapes how the model behaves. It is separate from the user's messages and is
treated with special priority by the model.

Think of it as the agent's "training manual" -- it tells the LLM who it is,
what tools it has, how to use them, what to do in edge cases, and how to
communicate with the user.

```
+-------------------------------------------------------+
|                  WHAT THE LLM SEES                     |
|                                                        |
|  1. System Prompt (instructions)                       |
|     "You have access to filesystem tools..."           |
|     "When editing files, preserve indentation..."      |
|                                                        |
|  2. Tool Definitions (JSON schemas)                    |
|     read_file: {file_path, offset, limit}              |
|     edit_file: {file_path, old_string, new_string}     |
|                                                        |
|  3. Conversation History (messages)                    |
|     User: "fix the bug in auth.py"                     |
|     Assistant: [tool_call: read_file("/auth.py")]      |
|     Tool: "     1  def authenticate..."                |
|     ...                                                |
+-------------------------------------------------------+
```

---

## Why System Prompts Are Critical for Agents

For a regular chatbot, the system prompt might just say "You are a helpful
assistant." For an agent, the system prompt is *far* more important because it
must teach the LLM:

1. **HOW to use each tool** -- What arguments to provide, what format the
   results come back in, edge cases to watch for.

2. **WHEN to use each tool** -- Which tool is appropriate for which task. For
   example: use `grep` for searching, not the `execute` tool with the shell
   `grep` command.

3. **What NOT to do** -- Explicit constraints like "never include line number
   prefixes in edit_file arguments" or "avoid using cat/head/tail, use
   read_file instead."

4. **How to handle errors** -- What to do when a tool returns an error, when a
   file is not found, when a search returns no results.

5. **How to communicate** -- When to ask the user for clarification vs. when to
   proceed autonomously.

Without a well-crafted system prompt, an agent with perfect tools will still
fail because it will use those tools incorrectly.

---

## Deep Agents' Base System Prompt

The base prompt in Deep Agents is deliberately minimal. From
`libs/deepagents/deepagents/graph.py`, line 35:

```python
BASE_AGENT_PROMPT = "In order to complete the objective that the user asks \
of you, you have access to a number of standard tools."
```

This is intentionally bare. The heavy lifting is done by middleware injections
that add detailed instructions for each capability. The final system prompt
the LLM sees is the result of composing all of these together.

---

## How Tool Descriptions ARE Part of the Prompt

When tool schemas are sent to an LLM, the descriptions within those schemas
are effectively part of the prompt. The LLM reads them to understand each tool.

This means tool descriptions are a form of **prompt engineering**. Every word
in a tool description influences how the LLM uses that tool.

Deep Agents invests heavily in tool descriptions. Here are the full
descriptions for key tools (from
`libs/deepagents/deepagents/middleware/filesystem.py`):

### `EDIT_FILE_TOOL_DESCRIPTION`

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

Notice how specific this is. It:
- Requires reading before editing (prevents blind edits)
- Warns about indentation (a common LLM mistake)
- Warns about line number prefixes (since `read_file` returns numbered output)
- Sets a preference for editing over creating

### `EXECUTE_TOOL_DESCRIPTION`

```
Executes a shell command in an isolated sandbox environment.

Usage:
Executes a given command in the sandbox environment with proper handling
and security measures.
Before executing the command, please follow these steps:
1. Directory Verification:
   - If the command will create new directories or files, first use the ls
     tool to verify the parent directory exists
2. Command Execution:
   - Always quote file paths that contain spaces with double quotes
   - After ensuring proper quoting, execute the command

Usage notes:
  - VERY IMPORTANT: You MUST avoid using search commands like find and
    grep. Instead use the grep, glob tools to search. You MUST avoid
    read tools like cat, head, tail, and use read_file to read files.
  - When issuing multiple commands, use ';' or '&&' to separate them.
    DO NOT use newlines
  - Try to maintain your current working directory by using absolute paths
```

This description is especially detailed because shell execution is powerful
and dangerous. It:
- Tells the LLM to verify directories before creating files
- Instructs on path quoting (spaces in paths)
- **Explicitly forbids** using shell search/read commands (`find`, `grep`,
  `cat`, `head`, `tail`) in favor of the agent's built-in tools
- Specifies command chaining syntax (`&&` and `;`, not newlines)

### `READ_FILE_TOOL_DESCRIPTION`

```
Reads a file from the filesystem.

Usage:
- By default, it reads up to 100 lines starting from the beginning
- IMPORTANT for large files: Use pagination with offset and limit
  parameters to avoid context overflow
  - First scan: read_file(path, limit=100) to see file structure
  - Read more: read_file(path, offset=100, limit=200) for next 200 lines
- Results are returned using cat -n format, with line numbers starting at 1
- Lines longer than 5,000 characters will be split into continuation
  markers (e.g., 5.1, 5.2)
- You can call multiple tools in a single response. Speculatively read
  multiple files as a batch.
- You should ALWAYS make sure a file has been read before editing it.
```

### `GREP_TOOL_DESCRIPTION`

```
Search for a text pattern across files.

Searches for literal text (not regex) and returns matching files or
content based on output_mode. Special characters like parentheses,
brackets, pipes, etc. are treated as literal characters.

Examples:
- Search all files: grep(pattern="TODO")
- Search Python files only: grep(pattern="import", glob="*.py")
- Show matching lines: grep(pattern="error", output_mode="content")
- Search for code: grep(pattern="def __init__(self):")
```

---

## How Deep Agents Constructs the Full System Prompt

The final system prompt is not just `BASE_AGENT_PROMPT`. It is constructed
through a layered process where each middleware injects its own section.

Here is the construction order:

```
Final System Prompt =
    [User's custom system_prompt, if provided]
    +
    BASE_AGENT_PROMPT
    +
    (Middleware injections, in middleware stack order):
        1. TodoListMiddleware      -> Todo list instructions
        2. MemoryMiddleware        -> <agent_memory>...</agent_memory>
        3. SkillsMiddleware        -> Skills system documentation
        4. FilesystemMiddleware    -> Filesystem + Execution instructions
        5. SubAgentMiddleware      -> Task tool instructions
        6. SummarizationMiddleware -> (no prompt injection)
        7. AnthropicPromptCaching  -> (no prompt injection, just caching)
        8. PatchToolCallsMiddleware-> (no prompt injection)
```

### Middleware Prompt Injections

Each middleware uses `append_to_system_message()` to add its section. Here
are the key injections:

#### `FILESYSTEM_SYSTEM_PROMPT` (from `FilesystemMiddleware`)

```
## Filesystem Tools `ls`, `read_file`, `write_file`, `edit_file`,
                     `glob`, `grep`

You have access to a filesystem which you can interact with using these
tools. All file paths must start with a /.

- ls: list files in a directory (requires absolute path)
- read_file: read a file from the filesystem
- write_file: write to a file in the filesystem
- edit_file: edit a file in the filesystem
- glob: find files matching a pattern (e.g., "**/*.py")
- grep: search for text within files
```

#### `EXECUTION_SYSTEM_PROMPT` (from `FilesystemMiddleware`, conditional)

```
## Execute Tool `execute`

You have access to an `execute` tool for running shell commands in a
sandboxed environment. Use this tool to run commands, scripts, tests,
builds, and other shell operations.
```

This is only added when the backend implements `SandboxBackendProtocol`.

#### `MEMORY_SYSTEM_PROMPT` (from `MemoryMiddleware`)

```
<agent_memory>
{contents of AGENTS.md files}
</agent_memory>

<memory_guidelines>
    The above <agent_memory> was loaded from files in your filesystem.
    As you learn from your interactions with the user, you can save new
    knowledge by calling the `edit_file` tool.

    **Learning from feedback:**
    - One of your MAIN PRIORITIES is to learn from interactions...
    - When you need to remember something, updating memory must be your
      FIRST, IMMEDIATE action...

    **When to update memories:**
    - When the user explicitly asks you to remember something
    - When the user gives feedback on your work
    - When you discover new patterns or preferences
    ...
</memory_guidelines>
```

The memory system loads AGENTS.md files from the configured paths and
wraps their content in `<agent_memory>` XML tags. The `<memory_guidelines>`
section teaches the LLM how to learn from interactions and when to update
its memory files.

#### `SKILLS_SYSTEM_PROMPT` (from `SkillsMiddleware`)

```
## Skills System

You have access to a skills library that provides specialized
capabilities and domain knowledge.

**Available Skills:**
- web-research: Structured approach to conducting thorough web research
  -> Read `/skills/user/web-research/SKILL.md` for full instructions

**How to Use Skills (Progressive Disclosure):**
1. Recognize when a skill applies
2. Read the skill's full instructions
3. Follow the skill's instructions
4. Access supporting files
```

Skills use **progressive disclosure**: the LLM only sees the name and
description in the system prompt. Full instructions are loaded on demand
when the LLM reads the SKILL.md file.

#### `TASK_SYSTEM_PROMPT` (from `SubAgentMiddleware`)

```
## `task` (subagent spawner)

You have access to a `task` tool to launch short-lived subagents that
handle isolated tasks. These agents are ephemeral -- they live only for
the duration of the task and return a single result.

When to use the task tool:
- When a task is complex and multi-step
- When a task is independent and can run in parallel
- When a task requires heavy token/context usage
...

Available subagent types:
- general-purpose: General-purpose agent for researching complex
  questions, searching for files and content...
```

---

## The System Prompt as Architecture

An important insight: in agentic systems, the system prompt is not just
"instructions" -- it is **architecture**. It defines:

- What the agent can do (which tools, which sub-agents)
- How the agent should behave (when to use tools vs. respond directly)
- What the agent remembers (memory from AGENTS.md)
- What specialized knowledge the agent has (skills)
- How the agent handles its own limitations (summarization, pagination)

This is why Deep Agents uses middleware to construct the system prompt. Each
middleware owns a domain (filesystem, memory, skills, sub-agents) and injects
the relevant instructions. Adding a new capability means adding a new
middleware, which automatically adds the right instructions.

---

## Practical Impact of System Prompt Design

The quality of the system prompt directly determines:

| Aspect                    | Good System Prompt               | Bad System Prompt               |
|---------------------------|----------------------------------|---------------------------------|
| Tool selection            | Uses the right tool for each task| Uses `execute("cat file.txt")` instead of `read_file` |
| Error recovery            | Retries with different approach  | Repeats the same failing call   |
| Efficiency                | Reads multiple files in parallel | Reads files one by one          |
| Edit accuracy             | Preserves indentation            | Includes line number prefixes   |
| Memory                    | Learns from feedback             | Forgets corrections immediately |
| Sub-agent delegation      | Delegates complex research       | Does everything in main thread  |

---

## Summary

1. The system prompt is the agent's "training manual" -- it shapes all behavior
2. Tool descriptions are part of the prompt and are critical prompt engineering
3. Deep Agents' base prompt (`BASE_AGENT_PROMPT`) is minimal by design
4. The full prompt is constructed by layering middleware injections
5. Middleware injection order: TodoList, Memory, Skills, Filesystem, SubAgents, Summarization, Caching, PatchToolCalls
6. Key injections include: filesystem instructions, memory (AGENTS.md contents), skills catalog, sub-agent documentation
7. The system prompt is effectively the agent's architecture, not just instructions

---

> Next: [LangGraph and LangChain Basics](langgraph-and-langchain-basics.md) -- The framework that powers everything.
