# Glossary of Terms

> This glossary defines every key term, concept, and piece of jargon used in the
> Deep Agents project and the broader agentic CLI ecosystem. Terms are listed
> alphabetically. When a term references a specific file or line number in the
> codebase, the path is relative to the monorepo root.

---

## A

### ACP (Agent Client Protocol)

A stdio-based protocol for communication between agentic CLIs and code editors.
Deep Agents uses ACP for integration with the Zed editor, allowing the agent to
operate as an editor extension that receives requests and sends responses over
standard input/output. The ACP implementation is located in `libs/acp/`. The
protocol enables editors to treat the agent as a language-server-like subprocess,
passing messages in a structured format without requiring HTTP or WebSocket
infrastructure.

---

### Agent Loop

The core execution cycle at the heart of every LLM agent. The loop follows a
fixed pattern: (1) send messages to the LLM, (2) check the response for tool
calls, (3) execute any requested tools, (4) feed tool results back as messages,
(5) repeat until the LLM produces a text-only response with no tool calls.

Deep Agents implements this loop via LangGraph's `CompiledStateGraph`, which
models the loop as a state machine with two nodes (model and tool execution) and
a conditional edge that checks whether the model response contains tool calls.
The recursion limit is set to 1000, meaning the agent can perform up to 1000
iterations before being forcibly stopped.

---

### `append_to_system_message()`

A utility function used by middleware to inject additional text into the system
prompt. Instead of replacing the system message, it appends content to the
existing one, allowing multiple middleware layers to each contribute their own
instructions. Located at `libs/deepagents/deepagents/middleware/_utils.py`.

---

## B

### Backend

An abstraction layer that provides file operations (ls, read, write, edit, glob,
grep) and optionally shell execution to the agent. Backends decouple the agent's
file tools from the actual storage mechanism, enabling the same agent to work
with in-memory state, a local filesystem, a remote sandbox, or a combination of
these.

Deep Agents defines two key interfaces: `BackendProtocol` (file operations only)
and `SandboxBackendProtocol` (file operations plus shell execution). Concrete
implementations include `StateBackend` (in-memory), `FilesystemBackend` (local
disk), `StoreBackend` (LangGraph store), `CompositeBackend` (router), and
`LocalShellBackend` (filesystem with shell access).

---

### `BASE_AGENT_PROMPT`

The minimal system prompt used by Deep Agents, defined as a single sentence:
*"In order to complete the objective that the user asks of you, you have access
to a number of standard tools."* This base prompt is intentionally minimal
because the middleware stack injects detailed tool descriptions and behavioral
instructions into the system message. Defined at
`libs/deepagents/deepagents/graph.py:35`.

---

## C

### Checkpointer

A LangGraph component that saves the full agent state (messages, files, todos,
etc.) after each step, enabling conversation resume across sessions.
Implementations include `InMemorySaver` (state lost on process exit) and
`SqliteSaver` (persisted to a SQLite database file). When a checkpointer is
configured, the agent can be stopped and restarted with the same thread ID, and
it will resume exactly where it left off.

---

### `CompiledStateGraph`

The final runnable form of a LangGraph agent after compilation. It is a fully
configured state machine that can be invoked with `invoke()` or streamed with
`stream()`. Created internally by `create_agent()` and returned by
`create_deep_agent()`. The compiled graph encodes all nodes, edges, middleware,
tools, and checkpointing configuration into a single executable object.

---

### `CompositeBackend`

A backend implementation that routes file operations to different backends based
on path prefix. For example, paths starting with `/memories/` can be routed to
a `StateBackend` while all other paths go to a `FilesystemBackend`. This enables
the agent to have both persistent in-memory files (checkpointed with agent state)
and real filesystem access within the same session. Located at
`libs/deepagents/deepagents/backends/composite.py`.

---

### Context Window

The maximum number of tokens an LLM can process in a single request, including
both the input (system prompt, conversation history, tool results) and the
output. Different models have different context window sizes (e.g., Claude Sonnet
4.5 has a 200K token context window). Deep Agents manages context window usage
via `SummarizationMiddleware`, which compresses old messages when the window
fills up to approximately 85% capacity.

---

### `create_deep_agent()`

The main factory function in Deep Agents that assembles the complete agent from
its components. It accepts a model, tools, system prompt, middleware, subagents,
skills, memory sources, backend, and other configuration, then builds the
middleware stack, constructs the general-purpose subagent, and compiles
everything into a `CompiledStateGraph` with a recursion limit of 1000.

The default middleware stack includes: `TodoListMiddleware`,
`FilesystemMiddleware`, `SubAgentMiddleware`, `SummarizationMiddleware`,
`AnthropicPromptCachingMiddleware`, and `PatchToolCallsMiddleware`. Located at
`libs/deepagents/deepagents/graph.py:50-283`.

---

## F

### `FileData`

A TypedDict that stores file content as a list of strings (one per line) along
with `created_at` and `modified_at` ISO 8601 timestamps. This is the internal
representation of files in `StateBackend` and the filesystem middleware state.
Defined at `libs/deepagents/deepagents/middleware/filesystem.py:60-70`.

---

### `FilesystemMiddleware`

The middleware that provides all file operation tools (`ls`, `read_file`,
`write_file`, `edit_file`, `glob`, `grep`) and optionally the `execute` tool
(if the backend implements `SandboxBackendProtocol`). It manages the
`FilesystemState` which tracks files as `FileData` dicts, and injects the
filesystem system prompt into the agent's instructions. Located at
`libs/deepagents/deepagents/middleware/filesystem.py:386-1264`.

---

### Function Calling

The mechanism by which an LLM outputs structured JSON specifying which tool to
call and with what arguments, instead of producing free text. Also called "tool
calling" (the terms are interchangeable). The LLM does not execute the tool
itself; it produces a structured request that the agent runtime executes, then
feeds the result back as a `ToolMessage`. This is the foundation that makes
agentic behavior possible.

---

## G

### `get_default_model()`

A factory function that returns the default model instance for Deep Agents: a
`ChatAnthropic` configured with `claude-sonnet-4-5-20250929` and 20,000 max
output tokens. Located at `libs/deepagents/deepagents/graph.py:38-47`.

---

## H

### HITL (Human-in-the-Loop)

A pattern where the agent pauses execution for user approval before taking
certain actions (e.g., editing files, running shell commands). Deep Agents
implements this via `HumanInTheLoopMiddleware` from LangChain and LangGraph's
interrupt mechanism. When an interrupt is triggered, the agent state is saved
to the checkpointer, and execution resumes only when the user approves or
rejects the pending action. Configured via the `interrupt_on` parameter of
`create_deep_agent()`.

---

## I

### `init_chat_model()`

A LangChain utility function that creates a model instance from a
"provider:model" string format. For example, `init_chat_model("openai:gpt-4o")`
returns a `ChatOpenAI` instance, and
`init_chat_model("anthropic:claude-sonnet-4-5-20250929")` returns a
`ChatAnthropic` instance. This provides a convenient, uniform way to specify
models without importing provider-specific classes. Used in
`create_deep_agent()` when the model parameter is a string.

---

### Interrupt

A LangGraph mechanism to pause agent execution at specific tool calls. When a
tool call matches an interrupt configuration, the agent state is saved to the
checkpointer and the `stream()` or `invoke()` call returns. The agent can later
be resumed by calling it again with the same thread ID and a `Command` that
approves or rejects the interrupted tool call. This is the underlying mechanism
that powers Human-in-the-Loop approval flows.

---

## L

### LangGraph

A state machine runtime built on LangChain for building agents with loops,
branching, checkpointing, and streaming. LangGraph models agents as directed
graphs where nodes are functions (model calls, tool execution) and edges define
control flow. It provides built-in support for middleware, human-in-the-loop
interrupts, and persistent checkpointing. Deep Agents is built entirely on
LangGraph.

---

### `LocalShellBackend`

A backend implementation that combines `FilesystemBackend` file operations with
shell command execution via `subprocess`. It implements `SandboxBackendProtocol`,
making the `execute` tool available to the agent. Located at
`libs/deepagents/deepagents/backends/local_shell.py`.

---

## M

### `MemoryMiddleware`

Middleware that loads agent memory from AGENTS.md files (following the
agents.md specification at https://agents.md/). Memory files are loaded from
configured source paths and injected into the system prompt wrapped in
`<agent_memory>` tags, along with guidelines for when and how to update memory.
Unlike skills (which are loaded on demand), memory is always present in the
system prompt. Located at
`libs/deepagents/deepagents/middleware/memory.py:155-409`.

---

### Middleware

Composable layers that wrap the agent loop, each adding tools and/or modifying
behavior. Every middleware implements the `AgentMiddleware` interface with three
optional hooks: `before_agent()` (runs once at agent start to inject tools and
state), `wrap_model_call()` (wraps each LLM call to modify requests/responses),
and `wrap_tool_call()` (wraps each tool execution to modify inputs/outputs).

Deep Agents' middleware stack is ordered: `TodoListMiddleware` ->
`MemoryMiddleware` (optional) -> `SkillsMiddleware` (optional) ->
`FilesystemMiddleware` -> `SubAgentMiddleware` -> `SummarizationMiddleware` ->
`AnthropicPromptCachingMiddleware` -> `PatchToolCallsMiddleware` -> user
middleware -> `HumanInTheLoopMiddleware` (optional).

---

## P

### `PatchToolCallsMiddleware`

Middleware that handles error recovery for malformed tool calls from the LLM.
When the model produces a tool call with invalid arguments or targets a
non-existent tool, this middleware intercepts the error and feeds a helpful error
message back to the model so it can retry. Located at
`libs/deepagents/deepagents/middleware/patch_tool_calls.py`.

---

### `perform_string_replacement()`

The core function implementing Deep Agents' edit mechanism. Given content, an
old string, a new string, and a `replace_all` flag, it: (1) counts occurrences
of the old string, (2) returns an error if the string is not found, (3) returns
an error if there are multiple occurrences and `replace_all` is False, (4)
performs the replacement and returns the new content with the occurrence count.
This uniqueness validation is what prevents ambiguous edits. Located at
`libs/deepagents/deepagents/backends/utils.py:180-206`.

---

### Prompt Caching

An Anthropic-specific feature that caches system prompts across API calls,
reducing latency and cost when the same system prompt is used repeatedly (which
is the case in agent loops where the system prompt is identical across all
iterations). Deep Agents enables this via `AnthropicPromptCachingMiddleware`
from the `langchain-anthropic` package, configured with
`unsupported_model_behavior="ignore"` so it silently does nothing for non-
Anthropic models.

---

## R

### Reducer

A function that merges state updates in LangGraph. When a node produces a state
update, the reducer determines how that update is combined with the existing
state. Deep Agents uses `_file_data_reducer` for the `files` state key, which
merges file dictionaries with support for deletion (`None` values remove keys).
Without a reducer, state updates would overwrite the entire field; with one,
they can be merged intelligently.

---

### Recursion Limit

The maximum number of agent loop iterations permitted before the agent is
forcibly stopped. Deep Agents sets this to 1000 via
`.with_config({"recursion_limit": 1000})` at the end of `create_deep_agent()`.
This prevents infinite loops where the model keeps calling tools without ever
producing a final text response. In practice, most tasks complete in 5-50
iterations; the high limit is to accommodate genuinely complex multi-step tasks.

---

### ripgrep (`rg`)

An external command-line tool for fast file content search, written in Rust.
Deep Agents calls ripgrep via subprocess as the underlying implementation of its
`grep` tool. It is invoked with `--json` (structured JSON output) and `-F`
(literal string matching, not regex) flags. Ripgrep is significantly faster than
Python-native file search, especially on large codebases, because it uses
memory-mapped I/O, respects `.gitignore`, and searches in parallel.

---

## S

### `SandboxBackendProtocol`

An extended backend interface that adds `execute()` and `aexecute()` methods for
shell command execution on top of the base `BackendProtocol` file operations.
Backends that implement this protocol enable the `execute` tool, which lets the
agent run shell commands. Implementations include `LocalShellBackend` (local
subprocess) and various sandbox integrations (Daytona, Modal, Runloop). Located
at `libs/deepagents/deepagents/backends/protocol.py`.

---

### `SkillsMiddleware`

Middleware that loads agent skills from SKILL.md files and injects their names
and descriptions into the system prompt. Skills follow a progressive disclosure
pattern: the agent sees skill names and descriptions at all times, but only
reads the full SKILL.md instructions (via `read_file`) when a skill is needed.
Each SKILL.md file has YAML frontmatter with `name` and `description` fields.
Located at `libs/deepagents/deepagents/middleware/skills.py:476-696`.

---

### `StateBackend`

An in-memory backend implementation where files are stored as `FileData` dicts
in the LangGraph state. Files are automatically checkpointed alongside other
agent state (messages, todos, etc.), so they survive agent restarts when a
checkpointer is configured. This is the default backend used by
`create_deep_agent()` when no backend is specified. Located at
`libs/deepagents/deepagents/backends/state.py`.

---

### `StoreBackend`

A backend implementation that persists files to a LangGraph `BaseStore` (a
key-value store that can be backed by various databases). Unlike `StateBackend`
(where files live in the graph state and are checkpointed per-thread),
`StoreBackend` files are shared across threads and persist independently of
checkpoints. Located at `libs/deepagents/deepagents/backends/store.py`.

---

### `StructuredTool`

A LangChain class for defining tools with typed parameter schemas. Created via
`StructuredTool.from_function()`, which takes a Python function and
automatically generates the tool's parameter schema from type annotations and
docstrings. Deep Agents uses this to define all built-in tools (`ls`,
`read_file`, `write_file`, `edit_file`, `glob`, `grep`, `execute`, `task`).

---

### Sub-Agent

An isolated agent spawned for a specific sub-task via the `task` tool. Each
sub-agent gets its own context window and middleware stack, runs autonomously to
completion, and returns only its final message to the parent agent. This
architecture prevents the parent's context window from being polluted with
intermediate reasoning from complex sub-tasks. The general-purpose sub-agent has
access to all the same tools as the parent agent.

---

### `SubAgentMiddleware`

The middleware that provides the `task` tool for spawning sub-agents. It manages
sub-agent specifications, compiles them into runnable agents on demand, and
handles the invocation lifecycle (spawn, run, extract final message, return as
`ToolMessage`). Located at
`libs/deepagents/deepagents/middleware/subagents.py:482-692`.

---

### Summarization

The process of compressing old messages when the context window fills up. Deep
Agents' `SummarizationMiddleware` monitors context usage and triggers
summarization when it reaches approximately 85% of the model's context window.
When triggered, old messages are: (1) offloaded to a markdown file in the
backend (preserving the full history), (2) passed to the LLM to generate a
concise summary, and (3) replaced in the conversation with the summary.

---

### `SummarizationMiddleware`

The middleware responsible for context window management. It wraps each model
call to check context usage, triggers summarization when thresholds are exceeded,
and supports argument truncation for old tool calls with large results. Also
handles offloading full conversation history to markdown files in the backend
for later reference. Located at
`libs/deepagents/deepagents/middleware/summarization.py:130-810`.

---

### `SystemMessage`

The instruction message prepended to every LLM call that sets the agent's
behavior, capabilities, and constraints. In Deep Agents, the system message is
assembled from the `BASE_AGENT_PROMPT` plus injections from each middleware
(filesystem instructions, memory content, skill listings, sub-agent descriptions,
etc.). Each middleware uses `append_to_system_message()` to add its section
without overwriting what other middleware has already contributed.

---

## T

### `TextualUIAdapter`

A bridge component that converts LangGraph streaming output events into Textual
TUI widgets for display. It processes streaming tokens (for real-time text
display), tool call events (for showing tool execution), and tool result events
(for rendering outputs). Located at
`libs/cli/deepagents_cli/textual_adapter.py`.

---

### Thread ID

A string identifier for a conversation session. Used by the checkpointer to
associate saved state with a specific conversation, and by the CLI to name
history files. When resuming a conversation, the same thread ID is passed to
the agent so the checkpointer can restore the previous state.

---

### `TodoListMiddleware`

A built-in LangChain middleware that provides the agent with a `write_todos`
tool for maintaining a task list during execution. The todo list is part of the
agent state and persists across turns, helping the agent track progress on
multi-step tasks. This is the first middleware in Deep Agents' stack.

---

### `ToolMessage`

A LangChain message type that contains the result of a tool execution. Each
`ToolMessage` is paired with a `tool_call_id` that links it back to the specific
tool call request it responds to. The LLM receives `ToolMessage` objects as part
of the conversation history so it knows the outcome of each tool it called.

---

### `ToolNode`

A LangChain component that receives tool call requests from the model, routes
each one to the matching tool function, executes it, and wraps the result in a
`ToolMessage`. In the LangGraph state machine, the `ToolNode` is one of the two
primary nodes (the other being the model node). The conditional edge after the
model node checks for tool calls and routes to the `ToolNode` if any exist.

---

### `ToolRuntime`

An injected context object that gives tool functions access to the agent's
runtime environment: the current agent state, the backend instance, the
configuration, the LangGraph store, and the `tool_call_id` of the current
invocation. Tool functions declare a `ToolRuntime` parameter in their signature
to receive this context.

---

### TUI (Terminal User Interface)

A rich, interactive user interface rendered directly in the terminal without
requiring a web browser or graphical window. TUIs support features like mouse
events, scrollable regions, styled text, focus management, and complex layouts.
Deep Agents uses the Textual framework for its TUI, providing a chat interface
with markdown rendering, diff visualization, tool call display, approval
dialogs, and session management.

---

## V

### Virtual Mode

A backend security mode that restricts file operations to paths within the
configured `root_dir` and blocks directory traversal attempts (e.g., `../`
sequences, `~` expansion, Windows absolute paths like `C:\`). Implemented via
`_validate_path()` in the filesystem middleware, which normalizes paths and
rejects any that attempt to escape the allowed directory. This prevents the
agent from accessing files outside its designated workspace.

---

## W

### `_file_data_reducer()`

The LangGraph reducer function for the `files` state key in `FilesystemState`.
It merges file dictionaries from state updates, where `None` values act as
deletion markers (removing the key from the state). This enables file deletion
through state updates without requiring a separate mechanism. Located at
`libs/deepagents/deepagents/middleware/filesystem.py:73-106`.
