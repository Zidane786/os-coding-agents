# Code Map: Feature to File Location

> This document maps every significant feature, component, and constant in the
> Deep Agents codebase to its exact file path and line number range. Use this as
> a quick-reference index when you need to find where something is implemented.
>
> All paths are relative to the monorepo root unless otherwise noted. Line numbers
> are approximate and may shift as the codebase evolves -- use them as starting
> points for navigation, not exact anchors.

---

## Core

The entry point for creating and configuring a Deep Agent.

| Component                  | Location                                           |
|----------------------------|----------------------------------------------------|
| `create_deep_agent()`      | `libs/deepagents/deepagents/graph.py:50-283`       |
| `BASE_AGENT_PROMPT`        | `libs/deepagents/deepagents/graph.py:35`           |
| `get_default_model()`      | `libs/deepagents/deepagents/graph.py:38-47`        |

### `create_deep_agent()` -- `libs/deepagents/deepagents/graph.py:50-283`

The main factory function. Accepts model, tools, system_prompt, middleware,
subagents, skills, memory, backend, and other configuration. Builds the complete
middleware stack, constructs the general-purpose subagent with its own middleware,
processes user-provided subagents, assembles the system prompt, calls
`create_agent()`, and returns the result with a recursion limit of 1000.

### `BASE_AGENT_PROMPT` -- `libs/deepagents/deepagents/graph.py:35`

The minimal system prompt string: *"In order to complete the objective that the
user asks of you, you have access to a number of standard tools."*

### `get_default_model()` -- `libs/deepagents/deepagents/graph.py:38-47`

Returns a `ChatAnthropic` instance configured with `claude-sonnet-4-5-20250929`
and `max_tokens=20000`.

---

## Middleware

Each middleware adds tools and/or modifies agent behavior via the
`AgentMiddleware` interface.

| Component                       | Location                                                         |
|---------------------------------|------------------------------------------------------------------|
| `FilesystemMiddleware`          | `libs/deepagents/deepagents/middleware/filesystem.py:386-1264`   |
| `SubAgentMiddleware`            | `libs/deepagents/deepagents/middleware/subagents.py:482-692`     |
| `SummarizationMiddleware`       | `libs/deepagents/deepagents/middleware/summarization.py:130-810` |
| `MemoryMiddleware`              | `libs/deepagents/deepagents/middleware/memory.py:155-409`        |
| `SkillsMiddleware`              | `libs/deepagents/deepagents/middleware/skills.py:476-696`        |
| `PatchToolCallsMiddleware`      | `libs/deepagents/deepagents/middleware/patch_tool_calls.py`      |
| `append_to_system_message()`    | `libs/deepagents/deepagents/middleware/_utils.py`                |

### `FilesystemMiddleware` -- `libs/deepagents/deepagents/middleware/filesystem.py:386-1264`

Provides all file operation tools: `ls`, `read_file`, `write_file`, `edit_file`,
`glob`, `grep`, and conditionally `execute`. Manages `FilesystemState` for
tracking file contents. Injects `FILESYSTEM_SYSTEM_PROMPT` and
`EXECUTION_SYSTEM_PROMPT` into the system message.

### `SubAgentMiddleware` -- `libs/deepagents/deepagents/middleware/subagents.py:482-692`

Provides the `task` tool for spawning sub-agents. Compiles sub-agent
specifications into runnable agents, manages invocation, and extracts the final
message as the tool result. Injects `TASK_SYSTEM_PROMPT` into the system message.

### `SummarizationMiddleware` -- `libs/deepagents/deepagents/middleware/summarization.py:130-810`

Monitors context window usage and triggers summarization when thresholds are
exceeded. Offloads conversation history to markdown files, generates summaries
via the LLM, and truncates large tool arguments in old messages.

### `MemoryMiddleware` -- `libs/deepagents/deepagents/middleware/memory.py:155-409`

Loads AGENTS.md files from configured source paths and injects their contents
into the system prompt along with memory update guidelines.

### `SkillsMiddleware` -- `libs/deepagents/deepagents/middleware/skills.py:476-696`

Loads SKILL.md files from configured source paths, parses their YAML frontmatter,
and injects skill names and descriptions into the system prompt for progressive
disclosure.

### `PatchToolCallsMiddleware` -- `libs/deepagents/deepagents/middleware/patch_tool_calls.py`

Handles error recovery for malformed tool calls. Intercepts invalid tool call
errors and feeds helpful messages back to the model.

### `append_to_system_message()` -- `libs/deepagents/deepagents/middleware/_utils.py`

Utility function that appends text to the existing system message without
overwriting it, enabling multiple middleware layers to contribute instructions.

---

## Backends

Backend implementations providing file operations and optionally shell execution.

| Component                  | Location                                                    |
|----------------------------|-------------------------------------------------------------|
| `BackendProtocol`          | `libs/deepagents/deepagents/backends/protocol.py`           |
| `SandboxBackendProtocol`   | `libs/deepagents/deepagents/backends/protocol.py`           |
| `StateBackend`             | `libs/deepagents/deepagents/backends/state.py`              |
| `FilesystemBackend`        | `libs/deepagents/deepagents/backends/filesystem.py`         |
| `StoreBackend`             | `libs/deepagents/deepagents/backends/store.py`              |
| `CompositeBackend`         | `libs/deepagents/deepagents/backends/composite.py`          |
| `LocalShellBackend`        | `libs/deepagents/deepagents/backends/local_shell.py`        |
| `BaseSandbox`              | `libs/deepagents/deepagents/backends/sandbox.py`            |

### `BackendProtocol` -- `libs/deepagents/deepagents/backends/protocol.py`

Defines the interface for file operations: `ls()`, `read()`, `write()`,
`edit()`, `glob()`, `grep()` and their async variants. All backend
implementations must satisfy this protocol.

### `SandboxBackendProtocol` -- `libs/deepagents/deepagents/backends/protocol.py`

Extends `BackendProtocol` with `execute()` and `aexecute()` methods for running
shell commands. Backends implementing this protocol enable the `execute` tool.

### `StateBackend` -- `libs/deepagents/deepagents/backends/state.py`

In-memory backend storing files as `FileData` dicts in LangGraph state.
Checkpointed automatically with agent state. Default backend for
`create_deep_agent()`.

### `FilesystemBackend` -- `libs/deepagents/deepagents/backends/filesystem.py`

Backend that reads and writes to the actual local filesystem. Uses `pathlib` for
file operations and `wcmatch` for glob patterns. Supports `root_dir` for
restricting access to a specific directory.

### `StoreBackend` -- `libs/deepagents/deepagents/backends/store.py`

Backend that persists files to a LangGraph `BaseStore`, enabling cross-thread
file persistence independent of checkpoints.

### `CompositeBackend` -- `libs/deepagents/deepagents/backends/composite.py`

Routes file operations to different backends based on path prefix. Enables
mixed storage strategies (e.g., `/memories/` in state, everything else on disk).

### `LocalShellBackend` -- `libs/deepagents/deepagents/backends/local_shell.py`

Combines `FilesystemBackend` file operations with shell execution via
`subprocess`. Implements `SandboxBackendProtocol`.

### `BaseSandbox` -- `libs/deepagents/deepagents/backends/sandbox.py`

Abstract base class for remote sandbox backends. Provides the interface for
integrations like Daytona, Modal, and Runloop.

---

## Utilities

Shared utility functions used across the codebase.

| Component                             | Location                                                       |
|---------------------------------------|----------------------------------------------------------------|
| `perform_string_replacement()`        | `libs/deepagents/deepagents/backends/utils.py:180-206`         |
| `format_content_with_line_numbers()`  | `libs/deepagents/deepagents/backends/utils.py:37-80`           |
| `truncate_if_too_long()`             | `libs/deepagents/deepagents/backends/utils.py:209-219`         |
| `_file_data_reducer()`               | `libs/deepagents/deepagents/middleware/filesystem.py:73-106`   |
| `FileData`                            | `libs/deepagents/deepagents/middleware/filesystem.py:60-70`    |
| `_validate_path()`                    | `libs/deepagents/deepagents/middleware/filesystem.py:109-163`  |
| `sanitize_tool_call_id()`            | `libs/deepagents/deepagents/backends/utils.py:28-34`           |
| `create_file_data()`                 | `libs/deepagents/deepagents/backends/utils.py:109-127`         |
| `update_file_data()`                 | `libs/deepagents/deepagents/backends/utils.py:129-146`         |
| `format_read_response()`             | `libs/deepagents/deepagents/backends/utils.py:149-177`         |
| `format_grep_matches()`              | `libs/deepagents/deepagents/backends/utils.py`                 |

### `perform_string_replacement()` -- `libs/deepagents/deepagents/backends/utils.py:180-206`

Core edit function. Counts occurrences of `old_string`, validates uniqueness
(unless `replace_all=True`), and returns either `(new_content, count)` on success
or an error message string on failure.

### `format_content_with_line_numbers()` -- `libs/deepagents/deepagents/backends/utils.py:37-80`

Formats file content with `cat -n` style line numbers. Handles long lines by
splitting them into chunks with continuation markers (e.g., `5.1`, `5.2`).

### `truncate_if_too_long()` -- `libs/deepagents/deepagents/backends/utils.py:209-219`

Truncates list or string results that exceed the token limit (estimated at 4
characters per token). Appends a truncation guidance message.

### `_file_data_reducer()` -- `libs/deepagents/deepagents/middleware/filesystem.py:73-106`

LangGraph reducer for the `files` state key. Merges file dictionaries where
`None` values act as deletion markers.

### `FileData` -- `libs/deepagents/deepagents/middleware/filesystem.py:60-70`

TypedDict: `content` (list of strings), `created_at` (ISO 8601), `modified_at`
(ISO 8601).

### `_validate_path()` -- `libs/deepagents/deepagents/middleware/filesystem.py:109-163`

Security function that normalizes paths, rejects directory traversal (`..`, `~`),
rejects Windows absolute paths, and enforces allowed prefix constraints.

---

## Tool Descriptions

String constants that define each tool's description (shown to the LLM as part
of the tool schema).

| Constant                          | Location                                                         |
|-----------------------------------|------------------------------------------------------------------|
| `LIST_FILES_TOOL_DESCRIPTION`     | `libs/deepagents/deepagents/middleware/filesystem.py:173-176`    |
| `READ_FILE_TOOL_DESCRIPTION`      | `libs/deepagents/deepagents/middleware/filesystem.py:178-193`    |
| `EDIT_FILE_TOOL_DESCRIPTION`      | `libs/deepagents/deepagents/middleware/filesystem.py:195-201`    |
| `WRITE_FILE_TOOL_DESCRIPTION`     | `libs/deepagents/deepagents/middleware/filesystem.py:204-209`    |
| `GLOB_TOOL_DESCRIPTION`           | `libs/deepagents/deepagents/middleware/filesystem.py:211-219`    |
| `GREP_TOOL_DESCRIPTION`           | `libs/deepagents/deepagents/middleware/filesystem.py:221-230`    |
| `EXECUTE_TOOL_DESCRIPTION`        | `libs/deepagents/deepagents/middleware/filesystem.py:232-272`    |

### Key details

- `LIST_FILES_TOOL_DESCRIPTION`: Instructs the LLM to use `ls` before reading
  or editing files for context.
- `READ_FILE_TOOL_DESCRIPTION`: Documents pagination (offset/limit), line
  number format, long-line splitting, and the empty-content warning.
- `EDIT_FILE_TOOL_DESCRIPTION`: Emphasizes reading before editing, preserving
  indentation, and preferring edits over new files.
- `WRITE_FILE_TOOL_DESCRIPTION`: Notes that `write_file` creates new files and
  that `edit_file` is preferred for existing files.
- `GLOB_TOOL_DESCRIPTION`: Documents `*`, `**`, and `?` patterns.
- `GREP_TOOL_DESCRIPTION`: Documents literal (not regex) search with special
  character support.
- `EXECUTE_TOOL_DESCRIPTION`: Comprehensive instructions for shell command
  execution, including directory verification, quoting, and prohibitions on
  using `find`/`grep`/`cat` (should use agent tools instead).

---

## System Prompts

String constants injected into the system message by middleware.

| Constant                    | Location                                                          |
|-----------------------------|-------------------------------------------------------------------|
| `FILESYSTEM_SYSTEM_PROMPT`  | `libs/deepagents/deepagents/middleware/filesystem.py:274-284`     |
| `EXECUTION_SYSTEM_PROMPT`   | `libs/deepagents/deepagents/middleware/filesystem.py:286-291`     |
| `MEMORY_SYSTEM_PROMPT`      | `libs/deepagents/deepagents/middleware/memory.py:93-152`          |
| `SKILLS_SYSTEM_PROMPT`      | `libs/deepagents/deepagents/middleware/skills.py:434-473`         |
| `TASK_SYSTEM_PROMPT`        | `libs/deepagents/deepagents/middleware/subagents.py:239-265`      |
| `TASK_TOOL_DESCRIPTION`     | `libs/deepagents/deepagents/middleware/subagents.py:129-237`      |

### Key details

- `FILESYSTEM_SYSTEM_PROMPT`: Lists the six filesystem tools and their basic
  descriptions.
- `EXECUTION_SYSTEM_PROMPT`: Describes the `execute` tool for running shell
  commands.
- `MEMORY_SYSTEM_PROMPT`: Contains the `<agent_memory>` template and detailed
  guidelines for when to update memory, when not to, and learning from feedback.
  Includes multiple examples.
- `SKILLS_SYSTEM_PROMPT`: Explains the progressive disclosure pattern for
  skills, listing available skills and instructions for reading and executing
  them.
- `TASK_SYSTEM_PROMPT`: Explains when to use the `task` tool, the subagent
  lifecycle (spawn, run, return, reconcile), and when NOT to use it.
- `TASK_TOOL_DESCRIPTION`: The full `task` tool description with available agent
  types (populated dynamically), usage notes, and multiple examples showing
  correct and incorrect usage patterns.

---

## Sub-agents

Components related to sub-agent spawning and management.

| Component                     | Location                                                         |
|-------------------------------|------------------------------------------------------------------|
| `SubAgent` TypedDict          | `libs/deepagents/deepagents/middleware/subagents.py:22-78`       |
| `CompiledSubAgent` TypedDict  | `libs/deepagents/deepagents/middleware/subagents.py:81-111`      |
| `GENERAL_PURPOSE_SUBAGENT`    | `libs/deepagents/deepagents/middleware/subagents.py:271-275`     |
| `DEFAULT_SUBAGENT_PROMPT`     | `libs/deepagents/deepagents/middleware/subagents.py:113`         |
| `DEFAULT_GENERAL_PURPOSE_DESCRIPTION` | `libs/deepagents/deepagents/middleware/subagents.py:268` |
| `_build_task_tool()`          | `libs/deepagents/deepagents/middleware/subagents.py:374-471`     |
| `_EXCLUDED_STATE_KEYS`        | `libs/deepagents/deepagents/middleware/subagents.py:127`         |

### Key details

- `SubAgent`: TypedDict with required keys (`name`, `description`,
  `system_prompt`) and optional keys (`tools`, `model`, `middleware`,
  `interrupt_on`, `skills`).
- `CompiledSubAgent`: TypedDict for pre-compiled agents with a `runnable` key
  instead of configuration keys.
- `GENERAL_PURPOSE_SUBAGENT`: Base specification for the default sub-agent that
  has all the same tools as the main agent. Caller adds `model`, `tools`, and
  `middleware`.
- `_build_task_tool()`: Builds the `task` `StructuredTool` with dynamic
  parameter schema based on registered sub-agent names.

---

## CLI

The terminal user interface and CLI entry point.

| Component                  | Location                                                          |
|----------------------------|-------------------------------------------------------------------|
| App entry point            | `libs/cli/deepagents_cli/app.py`                                  |
| Main CLI entry             | `libs/cli/deepagents_cli/main.py`                                 |
| Package entry              | `libs/cli/deepagents_cli/__main__.py`                             |
| Agent setup                | `libs/cli/deepagents_cli/agent.py`                                |
| TextualUIAdapter           | `libs/cli/deepagents_cli/textual_adapter.py`                      |
| Sessions                   | `libs/cli/deepagents_cli/sessions.py`                             |
| Config                     | `libs/cli/deepagents_cli/config.py`                               |
| Custom tools               | `libs/cli/deepagents_cli/tools.py`                                |
| File operations            | `libs/cli/deepagents_cli/file_ops.py`                             |
| Input handling             | `libs/cli/deepagents_cli/input.py`                                |
| UI utilities               | `libs/cli/deepagents_cli/ui.py`                                   |
| Sub-agent definitions      | `libs/cli/deepagents_cli/subagents.py`                            |
| Clipboard                  | `libs/cli/deepagents_cli/clipboard.py`                            |
| Image utilities            | `libs/cli/deepagents_cli/image_utils.py`                          |
| Local context              | `libs/cli/deepagents_cli/local_context.py`                        |
| Project utilities          | `libs/cli/deepagents_cli/project_utils.py`                        |

### Widgets -- `libs/cli/deepagents_cli/widgets/`

| Widget                     | Location                                                          |
|----------------------------|-------------------------------------------------------------------|
| Widget package             | `libs/cli/deepagents_cli/widgets/__init__.py`                     |
| Diff widget                | `libs/cli/deepagents_cli/widgets/diff.py`                         |
| Approval widget            | `libs/cli/deepagents_cli/widgets/approval.py`                     |
| Autocomplete widget        | `libs/cli/deepagents_cli/widgets/autocomplete.py`                 |
| Chat input widget          | `libs/cli/deepagents_cli/widgets/chat_input.py`                   |
| History widget             | `libs/cli/deepagents_cli/widgets/history.py`                      |
| Loading widget             | `libs/cli/deepagents_cli/widgets/loading.py`                      |
| Messages widget            | `libs/cli/deepagents_cli/widgets/messages.py`                     |
| Status widget              | `libs/cli/deepagents_cli/widgets/status.py`                       |
| Tool renderers             | `libs/cli/deepagents_cli/widgets/tool_renderers.py`               |
| Tool widgets               | `libs/cli/deepagents_cli/widgets/tool_widgets.py`                 |
| Welcome widget             | `libs/cli/deepagents_cli/widgets/welcome.py`                      |

### Skills -- `libs/cli/deepagents_cli/skills/`

| Component                  | Location                                                          |
|----------------------------|-------------------------------------------------------------------|
| Skills package             | `libs/cli/deepagents_cli/skills/__init__.py`                      |
| Skill commands             | `libs/cli/deepagents_cli/skills/commands.py`                      |
| Skill loading              | `libs/cli/deepagents_cli/skills/load.py`                          |

### Sandbox Integrations -- `libs/cli/deepagents_cli/integrations/`

| Integration                | Location                                                          |
|----------------------------|-------------------------------------------------------------------|
| Integrations package       | `libs/cli/deepagents_cli/integrations/__init__.py`                |
| Sandbox factory            | `libs/cli/deepagents_cli/integrations/sandbox_factory.py`         |
| Daytona integration        | `libs/cli/deepagents_cli/integrations/daytona.py`                 |
| Modal integration          | `libs/cli/deepagents_cli/integrations/modal.py`                   |
| Runloop integration        | `libs/cli/deepagents_cli/integrations/runloop.py`                 |
| LangSmith integration      | `libs/cli/deepagents_cli/integrations/langsmith.py`               |

---

## ACP (Editor Integration)

Agent Client Protocol implementation for IDE integration.

| Component                  | Location                                                          |
|----------------------------|-------------------------------------------------------------------|
| ACP package                | `libs/acp/deepagents_acp/__init__.py`                             |
| ACP entry point            | `libs/acp/deepagents_acp/__main__.py`                             |
| ACP agent                  | `libs/acp/deepagents_acp/agent.py`                                |
| ACP utilities              | `libs/acp/deepagents_acp/utils.py`                                |
| ACP tests                  | `libs/acp/tests/`                                                 |

---

## Evaluation (Harbor)

Evaluation harness for benchmarking the agent.

| Component                  | Location                                                          |
|----------------------------|-------------------------------------------------------------------|
| Harbor package             | `libs/harbor/deepagents_harbor/__init__.py`                       |
| Harbor backend             | `libs/harbor/deepagents_harbor/backend.py`                        |
| Deep Agents wrapper        | `libs/harbor/deepagents_harbor/deepagents_wrapper.py`             |
| Tracing                    | `libs/harbor/deepagents_harbor/tracing.py`                        |
| Analysis scripts           | `libs/harbor/scripts/analyze.py`                                  |
| LangSmith scripts          | `libs/harbor/scripts/harbor_langsmith.py`                         |

---

## Package Structure Overview

```
libs/
  deepagents/                    # Core SDK
    deepagents/
      __init__.py
      _version.py
      graph.py                   # create_deep_agent(), BASE_AGENT_PROMPT
      backends/
        __init__.py
        protocol.py              # BackendProtocol, SandboxBackendProtocol
        state.py                 # StateBackend
        filesystem.py            # FilesystemBackend
        store.py                 # StoreBackend
        composite.py             # CompositeBackend
        local_shell.py           # LocalShellBackend
        sandbox.py               # BaseSandbox
        utils.py                 # perform_string_replacement, format helpers
      middleware/
        __init__.py
        _utils.py                # append_to_system_message
        filesystem.py            # FilesystemMiddleware, FileData, tool descriptions
        subagents.py             # SubAgentMiddleware, SubAgent, task tool
        summarization.py         # SummarizationMiddleware
        memory.py                # MemoryMiddleware
        skills.py                # SkillsMiddleware
        patch_tool_calls.py      # PatchToolCallsMiddleware

  cli/                           # Terminal UI
    deepagents_cli/
      app.py                     # Textual App
      main.py                    # CLI entry
      agent.py                   # Agent configuration
      textual_adapter.py         # TextualUIAdapter
      sessions.py                # Session management
      config.py                  # CLI configuration
      widgets/                   # TUI widgets (diff, approval, chat, etc.)
      skills/                    # Skill commands and loading
      integrations/              # Sandbox integrations (Daytona, Modal, etc.)

  acp/                           # Editor integration
    deepagents_acp/
      agent.py                   # ACPDeepAgent
      utils.py                   # ACP utilities

  harbor/                        # Evaluation
    deepagents_harbor/
      backend.py                 # Evaluation backend
      deepagents_wrapper.py      # Agent wrapper for benchmarks
```
