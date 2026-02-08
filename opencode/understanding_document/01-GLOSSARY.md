# Glossary

A comprehensive glossary of every technical term, library, and concept used in OpenCode. Entries are organized alphabetically. Each entry includes what it is in plain English and where it appears in the OpenCode codebase.

---

## A

### ACP (Agent Client Protocol)
A protocol that allows external AI agent clients to interact with OpenCode's server. It defines a standardized interface for agent-to-agent communication, enabling OpenCode to act as a backend for other agent systems.
**Where used**: `packages/opencode/src/acp/` -- agent and session modules; exposed via the `AcpCommand` CLI subcommand.

### Agent
In OpenCode, an agent is a named configuration that determines how the LLM behaves. Each agent has a name, a system prompt, a permission ruleset, and optionally a pinned model. Built-in agents include `build` (the default, full-capability agent), `plan` (read-only, no edits), `explore` (fast, search-focused), and `general` (multi-step subagent). Users can define custom agents via config or markdown files in `.opencode/agents/`.
**Where used**: `packages/opencode/src/agent/agent.ts` -- defines `Agent.Info`, lists built-in agents, and resolves agent configuration from config files.

### `ai` (Vercel AI SDK)
The npm package `ai` (version 5.x) is the Vercel AI SDK. It provides a unified interface for calling many different LLM providers. OpenCode uses it for `streamText`, `generateObject`, `streamObject`, tool definitions, and the `LanguageModelV2` type. This is the single most important dependency for LLM interaction.
**Where used**: `packages/opencode/src/session/llm.ts` (streaming), `packages/opencode/src/agent/agent.ts` (object generation), `packages/opencode/src/provider/provider.ts` (SDK creation). The `@ai-sdk/*` packages are individual provider adapters.

---

## B

### Bootstrap
The startup sequence that initializes an OpenCode instance. It loads plugins, initializes sharing, formatters, LSP servers, file watchers, VCS detection, snapshots, and truncation handling. The bootstrap function is `InstanceBootstrap` and it is called within `Instance.provide()`.
**Where used**: `packages/opencode/src/project/bootstrap.ts` -- the `InstanceBootstrap()` function. Called from `packages/opencode/src/cli/bootstrap.ts`.

### Bun
A fast JavaScript/TypeScript runtime and toolkit (alternative to Node.js). OpenCode uses Bun as its runtime, package manager, bundler, and test runner. Bun provides native TypeScript execution, fast file I/O via `Bun.file()` and `Bun.write()`, shell execution via `$` tagged templates, glob scanning via `Bun.Glob`, and hashing via `Bun.hash`.
**Where used**: Everywhere. The entry point runs with `bun run`. Build scripts use `bun run script/build.ts`. The server uses `Bun.serve()`. File operations use `Bun.file()` / `Bun.write()`.

### Bus / Event Bus
A publish-subscribe event system scoped to each OpenCode instance. Components publish typed events (e.g., `session.created`, `message.updated`) and other components subscribe to them. The bus decouples producers from consumers, enabling the server to stream events to clients via SSE without tight coupling.
**Where used**: `packages/opencode/src/bus/index.ts` (instance-scoped bus), `packages/opencode/src/bus/global.ts` (process-wide global bus), `packages/opencode/src/bus/bus-event.ts` (event type definitions).

### BusEvent
A typed event definition created with `BusEvent.define(type, zodSchema)`. Each event has a string type (e.g., `"session.created"`) and a Zod schema for its properties. This ensures type safety across the publish/subscribe boundary.
**Where used**: `packages/opencode/src/bus/bus-event.ts` -- the `define()` function. Events are defined throughout the codebase (Session.Event, MessageV2.Event, Command.Event, etc.).

---

## C

### chokidar
A Node.js file-watching library. OpenCode uses it as a fallback file watcher when `@parcel/watcher` is not available or not suitable.
**Where used**: `packages/opencode/src/file/watcher.ts` -- initializes file watching to detect changes made by the LLM's tools.

### clipboardy
A cross-platform clipboard library for reading and writing system clipboard contents.
**Where used**: `packages/opencode/src/cli/cmd/tui/util/clipboard.ts` -- handles copy/paste in the TUI.

### Command
A user-defined slash command (e.g., `/commit`, `/review`). Commands are defined as markdown files with frontmatter in `.opencode/commands/` directories. Each command has a template string that gets injected into the conversation, optionally with a specific agent or model.
**Where used**: `packages/opencode/src/command/index.ts` -- command registry. `packages/opencode/src/config/config.ts` -- loads command markdown files from config directories.

### Compaction
The process of summarizing a long conversation to fit within a model's context window. When a session's message history approaches the token limit, OpenCode uses a specialized `compaction` agent to produce a condensed summary, then replaces the old messages with the summary. This allows conversations to continue indefinitely.
**Where used**: `packages/opencode/src/session/compaction.ts` -- `SessionCompaction` module. Triggered automatically or via keybind.

### Config
OpenCode's configuration system. Configuration is loaded from multiple sources in priority order: remote `.well-known/opencode`, global config (`~/.config/opencode/opencode.json`), custom config (`OPENCODE_CONFIG`), project config (`opencode.json` in the project root), `.opencode/` directory configs, inline config (`OPENCODE_CONFIG_CONTENT`), and managed enterprise config. All configs are merged with later sources overriding earlier ones. The format is JSONC (JSON with comments).
**Where used**: `packages/opencode/src/config/config.ts` -- the entire `Config` namespace. This is one of the largest files in the codebase.

### Context Window
The maximum number of tokens an LLM can process in a single request (input + output). Different models have different context window sizes (e.g., 128K, 200K, 1M tokens). OpenCode tracks this as `model.limit.context` and uses it to decide when compaction or pruning is needed.
**Where used**: `packages/opencode/src/provider/provider.ts` -- `Model.limit.context`. `packages/opencode/src/session/compaction.ts` -- checks context usage.

---

## D

### Diff
A representation of changes between two versions of a file. OpenCode uses diffs to show what the LLM changed, to enable undo/redo, and for session summaries. The `diff` npm package provides the diffing algorithm, and `@pierre/diffs` handles diff rendering.
**Where used**: `packages/opencode/src/patch/index.ts`, `packages/opencode/src/snapshot/` -- snapshot diffing.

### Drizzle
An ORM/query builder for TypeScript. While Drizzle is listed in the broader OpenCode ecosystem (web app, enterprise packages), the core CLI package uses a simpler JSON-file-based storage system rather than Drizzle directly.
**Where used**: Primarily in `packages/app/`, `packages/web/`, and enterprise packages for database operations.

---

## E

### Event Bus
See **Bus / Event Bus**.

---

## F

### fuzzysort
A fast, fuzzy string matching library. OpenCode uses it to provide helpful "did you mean?" suggestions when a user specifies an invalid provider or model name.
**Where used**: `packages/opencode/src/provider/provider.ts` -- `getModel()` uses `fuzzysort.go()` to suggest similar model names.

---

## G

### GlobalBus
A process-wide Node.js `EventEmitter` that bridges events across all OpenCode instances running in the same process. Unlike the instance-scoped `Bus`, `GlobalBus` is not tied to a specific project directory. It is used for cross-instance communication, such as notifying all instances when global config changes.
**Where used**: `packages/opencode/src/bus/global.ts` -- a single `EventEmitter` instance.

### gray-matter
A library for parsing YAML frontmatter from markdown files. OpenCode uses it to parse command and agent definitions written as markdown with YAML metadata headers.
**Where used**: `packages/opencode/src/config/markdown.ts` -- `ConfigMarkdown.parse()` extracts frontmatter from `.md` files.

---

## H

### Hono
A lightweight, fast web framework (similar to Express). OpenCode uses Hono to build its HTTP server, which exposes the REST API and SSE event stream. Routes are defined for sessions, messages, config, providers, MCP, files, and more. Hono middleware handles CORS, authentication, logging, and directory scoping.
**Where used**: `packages/opencode/src/server/server.ts` -- the `Server` namespace creates a Hono `app` with all routes.

---

## I

### Identifier
OpenCode's ID generation system. IDs are prefixed strings (e.g., `ses_` for sessions, `msg_` for messages, `prt_` for parts) followed by a time-encoded hex component and random base62 characters. IDs can be ascending (sort oldest first) or descending (sort newest first) based on the use case. This replaces ULIDs in the current codebase.
**Where used**: `packages/opencode/src/id/id.ts` -- `Identifier.ascending()`, `Identifier.descending()`, `Identifier.create()`.

### Instance
The central scoping mechanism in OpenCode. An Instance represents a running OpenCode context bound to a specific project directory. `Instance.provide()` creates or reuses an instance for a directory, runs initialization, and makes the instance available via `Instance.directory`, `Instance.project`, and `Instance.worktree`. `Instance.state()` creates lazily-initialized, per-instance singletons.
**Where used**: `packages/opencode/src/project/instance.ts` -- the `Instance` object. Used throughout the codebase via `Instance.directory`, `Instance.state()`, etc.

---

## J

### JSON-RPC
A remote procedure call protocol encoded in JSON, used by LSP (Language Server Protocol). OpenCode implements a JSON-RPC client to communicate with LSP servers over stdin/stdout.
**Where used**: `packages/opencode/src/lsp/client.ts` -- uses the `vscode-jsonrpc` package for JSON-RPC communication.

### JSONC
JSON with Comments. OpenCode supports JSONC for its configuration files (`opencode.jsonc`), allowing users to add comments to their config. Parsing is handled by the `jsonc-parser` library.
**Where used**: `packages/opencode/src/config/config.ts` -- `parseJsonc()` from `jsonc-parser`.

---

## L

### LLM (Large Language Model)
The AI model that generates text and tool calls. OpenCode is provider-agnostic, supporting models from Anthropic (Claude), OpenAI (GPT), Google (Gemini), Amazon Bedrock, and many others. The LLM is the "brain" of the coding agent.
**Where used**: `packages/opencode/src/session/llm.ts` -- the `LLM.stream()` function sends messages to the model and receives streaming responses.

### LSP (Language Server Protocol)
A protocol that provides IDE-like features (diagnostics, go-to-definition, hover info) for programming languages. OpenCode runs LSP servers as child processes and queries them for diagnostics after the LLM edits files. This allows the agent to detect and fix compilation errors, type errors, and linting issues.
**Where used**: `packages/opencode/src/lsp/` -- `index.ts` (init, status), `client.ts` (JSON-RPC communication), `server.ts` (built-in server definitions), `language.ts` (language-to-server mapping).

---

## M

### MCP (Model Context Protocol)
An open protocol for connecting AI models to external tools and data sources. OpenCode can launch local MCP servers (via subprocess) or connect to remote ones (via HTTP). MCP servers provide additional tools that the LLM can invoke, extending OpenCode's capabilities without modifying its core code.
**Where used**: `packages/opencode/src/mcp/index.ts` -- MCP client that manages connections to MCP servers. `packages/opencode/src/mcp/auth.ts` -- OAuth for remote MCP servers.

### Message
A single entry in a conversation. Messages have roles: `user` (human input), `assistant` (LLM response), or `system` (instructions). Assistant messages contain "parts" -- text, reasoning, tool calls, and tool results. Messages are stored as JSON files keyed by session ID and message ID.
**Where used**: `packages/opencode/src/session/message-v2.ts` -- `MessageV2` namespace with `User`, `Assistant`, `Part` types.

### Model
A specific LLM from a provider (e.g., `anthropic/claude-sonnet-4-5`). Each model has an ID, capabilities (reasoning, tool calling, image input), cost per token, context window limits, and variant configurations. Models are loaded from `models.dev` (a community-maintained model registry) and can be overridden in config.
**Where used**: `packages/opencode/src/provider/provider.ts` -- `Provider.Model` schema defines the model type.

---

## N

### NamedError
A custom error class used throughout OpenCode. Each error type has a name, a Zod-validated data schema, and serialization to/from plain objects. This provides structured, typed error handling across the client-server boundary.
**Where used**: `packages/util/src/error.ts` -- `NamedError.create()`. Used extensively in `Config`, `Provider`, `Storage`, etc.

---

## O

### opentui
A terminal UI rendering framework. `@opentui/core` provides the layout engine and rendering pipeline, while `@opentui/solid` provides SolidJS bindings. OpenCode's TUI (terminal user interface) is built as a SolidJS application rendered to the terminal via opentui.
**Where used**: The TUI code in `packages/opencode/src/cli/cmd/tui/` uses `@opentui/solid` for components and rendering.

---

## P

### @parcel/watcher
A fast, native file-watching library. OpenCode uses it as the primary file watcher for detecting changes made by the LLM's tools or by the user in their editor. It is more efficient than polling-based watchers.
**Where used**: `packages/opencode/src/file/watcher.ts` -- `FileWatcher.init()` sets up file watching.

### partial-json
A library for parsing incomplete/streaming JSON. When the LLM streams a tool call, the JSON arguments arrive incrementally. `partial-json` allows OpenCode to parse and display partial tool call arguments before the full JSON is received.
**Where used**: Streaming tool call handling in the session processor.

### Patch
A file modification expressed as a diff/patch. OpenCode supports applying patches to files, which is one way the LLM can edit code. The `apply_patch` tool allows the LLM to express changes as unified diffs.
**Where used**: `packages/opencode/src/patch/index.ts`, `packages/opencode/src/tool/apply_patch.ts`.

### Permission
A rule that determines whether the LLM is allowed to perform a specific action. Permissions have three levels: `allow` (proceed without asking), `ask` (prompt the user for approval), and `deny` (block the action). Permissions can be scoped by tool type and by file glob pattern. For example, you can allow reading all files but require approval for editing `.env` files.
**Where used**: `packages/opencode/src/permission/` -- `index.ts` and `next.ts` (the newer permission system). Permissions are configured per-agent in `packages/opencode/src/agent/agent.ts`.

### Plugin
An extension module that adds functionality to OpenCode. Plugins can provide authentication handlers, tool transformations, system prompt modifications, and more. They are loaded from `.opencode/plugins/` directories or specified in config as npm packages. The plugin system uses a hook-based architecture where plugins register handlers for specific events.
**Where used**: `packages/opencode/src/plugin/index.ts` -- plugin loading and triggering. `packages/plugin/` -- the plugin SDK.

### Provider
An LLM service that hosts models (e.g., Anthropic, OpenAI, Google, Amazon Bedrock, OpenRouter). Each provider has an ID, authentication method (API key, OAuth, environment variables), and a set of available models. OpenCode uses the Vercel AI SDK to unify all providers behind a common interface.
**Where used**: `packages/opencode/src/provider/provider.ts` -- the `Provider` namespace. Manages 20+ bundled providers.

### Pruning
The process of removing old tool output content from messages to reduce token usage. Unlike compaction (which summarizes the entire conversation), pruning selectively trims verbose tool results from earlier in the conversation while keeping the message structure intact.
**Where used**: `packages/opencode/src/session/compaction.ts` -- pruning logic runs alongside compaction.

---

## R

### Remeda
A TypeScript-first functional utility library (alternative to Lodash). OpenCode uses it for data transformations: `pipe`, `sortBy`, `values`, `mapValues`, `mergeDeep`, `pickBy`, `omit`, `unique`, `clone`, etc.
**Where used**: Throughout the codebase. Heavily used in `packages/opencode/src/provider/provider.ts` and `packages/opencode/src/agent/agent.ts`.

### Ripgrep
A fast command-line search tool (similar to `grep` but faster). OpenCode shells out to `rg` (ripgrep) for code search operations. The `grep` tool available to the LLM uses ripgrep under the hood.
**Where used**: `packages/opencode/src/file/ripgrep.ts` -- wraps the `rg` binary. `packages/opencode/src/tool/grep.ts` -- the grep tool for the LLM.

---

## S

### Session
A conversation between the user and the AI agent. A session has an ID, title, associated project, messages, and metadata (cost, token usage, timestamps). Sessions can have parent-child relationships (sub-sessions spawned by the task tool) and can be forked. Sessions are stored as JSON files.
**Where used**: `packages/opencode/src/session/index.ts` -- the `Session` namespace with CRUD operations, message management, sharing.

### Skill
A pre-built capability that the LLM can invoke as a tool. Skills are similar to commands but are designed to be discovered and executed by the LLM autonomously. Skills can be loaded from local directories or remote URLs.
**Where used**: `packages/opencode/src/skill/skill.ts` -- skill loading and execution. `packages/opencode/src/tool/skill.ts` -- the skill tool definition.

### Snapshot
A saved state of files at a point in time. OpenCode takes snapshots before and after the LLM makes changes, enabling undo/redo of file modifications. Snapshots track which files were added, modified, or deleted.
**Where used**: `packages/opencode/src/snapshot/` -- snapshot creation, comparison, and restoration.

### SolidJS
A reactive JavaScript UI framework (alternative to React). OpenCode uses SolidJS to build its terminal UI (TUI). SolidJS's fine-grained reactivity works well with opentui's terminal rendering, providing efficient updates when data changes.
**Where used**: TUI components in `packages/opencode/src/cli/cmd/tui/`. Also used in `packages/ui/` (shared UI components) and `packages/app/` (web UI).

### SSE (Server-Sent Events)
A web standard for streaming events from server to client over HTTP. OpenCode's server exposes a `/event` SSE endpoint that streams all bus events to connected clients. The TUI and web app subscribe to this stream to receive real-time updates (new messages, tool progress, status changes).
**Where used**: `packages/opencode/src/server/server.ts` -- the `/event` route uses Hono's `streamSSE()`.

### Streaming
The process of receiving LLM output token-by-token as it is generated, rather than waiting for the complete response. OpenCode streams text, reasoning, and tool calls from the LLM and publishes them as events so the UI can display them incrementally.
**Where used**: `packages/opencode/src/session/llm.ts` -- `LLM.stream()` uses AI SDK's `streamText()`. `packages/opencode/src/session/processor.ts` -- processes the stream events.

### Storage
OpenCode's persistence layer. Data is stored as JSON files in the XDG data directory (`~/.local/share/opencode/storage/` on Linux). The storage system uses a key-path approach (e.g., `["session", projectID, sessionID]` maps to a file path). It includes read/write locking and migration support.
**Where used**: `packages/opencode/src/storage/storage.ts` -- `Storage.read()`, `Storage.write()`, `Storage.update()`, `Storage.list()`, `Storage.remove()`.

### System Prompt
The initial instructions sent to the LLM at the start of each turn. The system prompt tells the model who it is, what tools it has, what the project looks like, and how to behave. OpenCode assembles the system prompt dynamically from agent config, project context, tool descriptions, and user-defined instructions.
**Where used**: `packages/opencode/src/session/system.ts` -- `SystemPrompt` module that assembles the prompt.

---

## T

### Tauri
A framework for building native desktop applications using web technologies. OpenCode's desktop app (`packages/desktop/`) uses Tauri to wrap the web UI in a native window with system-level access.
**Where used**: `packages/desktop/` -- the Tauri desktop application.

### Token
The basic unit of text that LLMs process. Words, punctuation, and whitespace are broken into tokens. Token counts determine cost (input/output tokens are priced differently) and context window usage. OpenCode tracks input tokens, output tokens, reasoning tokens, cache read tokens, and cache write tokens.
**Where used**: `packages/opencode/src/session/index.ts` -- `Session.getUsage()` calculates token counts and costs.

### Tool Calling
The mechanism by which an LLM requests to execute an action (read a file, edit code, run a shell command, search the web, etc.). The LLM outputs a structured tool call with a name and JSON arguments; OpenCode executes the tool and returns the result. This is the fundamental mechanism that makes the LLM an "agent" rather than just a chatbot.
**Where used**: `packages/opencode/src/tool/` -- all tool definitions. `packages/opencode/src/session/processor.ts` -- processes tool calls from the LLM stream.

### Tree-sitter
A parser generator and incremental parsing library. OpenCode uses `web-tree-sitter` with `tree-sitter-bash` grammars for parsing code structures.
**Where used**: `packages/opencode/src/tool/` -- code analysis tools. Dependencies `web-tree-sitter` and `tree-sitter-bash` in `package.json`.

### Turborepo
A build system for JavaScript/TypeScript monorepos. OpenCode uses Turborepo to orchestrate builds, tests, and other tasks across its multiple packages. It provides caching, parallelization, and dependency-aware task execution.
**Where used**: Root `turbo.json` -- defines the build pipeline. `package.json` workspaces define the monorepo structure.

### TypeScript
A typed superset of JavaScript. The entire OpenCode codebase is written in TypeScript, providing compile-time type checking and better developer experience. OpenCode uses TypeScript's native preview compiler (`@typescript/native-preview`) and Bun's built-in TypeScript support.
**Where used**: Every `.ts` file in the project.

---

## U

### ULID
Universally Unique Lexicographically Sortable Identifier. While the `ulid` package is a dependency, OpenCode primarily uses its own custom `Identifier` system (see Identifier entry) which provides similar properties: time-sortable, unique, prefixed IDs.
**Where used**: `packages/opencode/src/id/id.ts` -- custom ID generation. The `ulid` package is a listed dependency.

---

## V

### Vercel AI SDK
See **`ai` (Vercel AI SDK)**.

### VCS (Version Control System)
OpenCode detects and integrates with the project's version control system (currently Git). VCS information is used for project identification (root commit hash as project ID), worktree detection, branch info, and snapshot management.
**Where used**: `packages/opencode/src/project/vcs.ts` -- VCS operations. `packages/opencode/src/project/project.ts` -- project identification via git.

---

## W

### Worktree
The root directory of a git repository's working tree. In a standard git repo, this is the directory containing `.git`. In git worktrees (multiple working directories sharing one repository), OpenCode correctly resolves the common git directory. The worktree defines the boundary for "inside the project" vs. "external directory" permission checks.
**Where used**: `packages/opencode/src/project/instance.ts` -- `Instance.worktree`. `packages/opencode/src/project/project.ts` -- resolved from git commands.

---

## X

### xdg-basedir
A library that provides XDG Base Directory paths (standard directories for config, data, cache on Linux/macOS). OpenCode uses XDG conventions for storing its config (`~/.config/opencode/`), data (`~/.local/share/opencode/`), and state.
**Where used**: `packages/opencode/src/global/index.ts` -- resolves `Global.Path.config`, `Global.Path.data`, `Global.Path.state`, `Global.Path.home`.

---

## Y

### yargs
A command-line argument parser for Node.js. OpenCode uses yargs to define its CLI commands (`serve`, `run`, `auth`, `mcp`, `debug`, etc.), parse flags and options, generate help text, and handle shell completions.
**Where used**: `packages/opencode/src/index.ts` -- the main entry point defines all CLI commands using yargs.

---

## Z

### Zod
A TypeScript-first schema validation library. OpenCode uses Zod extensively to define and validate data shapes: config schemas, API request/response types, event payloads, model definitions, session/message structures, and more. Zod schemas serve as both runtime validators and TypeScript type generators.
**Where used**: Everywhere. Key examples: `Config.Info` schema in `config/config.ts`, `Provider.Model` in `provider/provider.ts`, `Session.Info` in `session/index.ts`, `BusEvent.define()` in `bus/bus-event.ts`.
