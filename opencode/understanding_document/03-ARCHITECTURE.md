# Architecture

This document covers the internal architecture of the OpenCode core package (`packages/opencode/`). It explains how the system boots, how data flows from a user's message to an LLM response, how components communicate, and how state is managed.

---

## High-Level Architecture

```
+-----------------------------------------------------------------------+
|                           CLI (yargs)                                  |
|  opencode        opencode serve    opencode run    opencode web  ...  |
+------+--------------------+----------------+----------------+---------+
       |                    |                |                |
       v                    v                v                v
+------+--------------------+----------------+----------------+---------+
|                        bootstrap()                                     |
|  Instance.provide({ directory, init: InstanceBootstrap, fn })          |
+------+----------------------------------------------------------------+
       |
       v
+------+----------------------------------------------------------------+
|                     InstanceBootstrap()                                 |
|  Plugin.init() -> Share.init() -> Format.init() -> LSP.init()         |
|  FileWatcher.init() -> File.init() -> Vcs.init() -> Snapshot.init()   |
+------+----------------------------------------------------------------+
       |
       v
+------+----------------------------------------------------------------+
|                      Hono HTTP Server                                  |
|                                                                        |
|  Routes:                                                               |
|    /session/*     Session CRUD, message sending                        |
|    /provider/*    Provider and model listing                           |
|    /config/*      Config read/write                                    |
|    /event         SSE event stream                                     |
|    /mcp/*         MCP server management                                |
|    /file/*        File operations                                      |
|    /command       Command listing                                      |
|    /agent         Agent listing                                        |
|    /skill         Skill listing                                        |
|    /lsp           LSP status                                           |
|    /permission/*  Permission queries                                   |
|    /pty/*         Pseudo-terminal management                           |
|    /tui/*         TUI-specific routes                                  |
|    /global/*      Cross-instance routes                                |
|    /vcs           Version control info                                 |
|    /path          Directory paths                                      |
|    /doc           OpenAPI spec                                         |
+------+----------------------------------------------------------------+
       |                    ^
       | publishes events   | subscribes via SSE
       v                    |
+------+--+          +------+-------+
|   Bus    |          |   Clients    |
| (pub/sub)|          | TUI/Web/SDK  |
+----------+          +--------------+
```

---

## The Entry Point

**File**: `packages/opencode/src/index.ts`

The entry point is a yargs CLI application. Here is what happens when you run `opencode`:

```
process.argv
    |
    v
yargs(hideBin(process.argv))
    |
    +-- .middleware()     Log initialization, set AGENT=1, OPENCODE=1 env vars
    |
    +-- .command(...)     Register all subcommands:
    |     ServeCommand    "serve"     -- headless server
    |     RunCommand      "run"       -- non-interactive single prompt
    |     WebCommand      "web"       -- server + open browser
    |     AuthCommand     "auth"      -- configure provider credentials
    |     McpCommand      "mcp"       -- manage MCP servers
    |     DebugCommand    "debug"     -- debug utilities
    |     AgentCommand    "agent"     -- agent management
    |     ModelsCommand   "models"    -- list available models
    |     StatsCommand    "stats"     -- usage statistics
    |     ExportCommand   "export"    -- export sessions
    |     ImportCommand   "import"    -- import sessions
    |     GithubCommand   "github"    -- GitHub integration
    |     PrCommand       "pr"        -- pull request operations
    |     SessionCommand  "session"   -- session management
    |     AcpCommand      "acp"       -- Agent Client Protocol
    |     AttachCommand   "attach"    -- attach to running server
    |     TuiThreadCommand "thread"   -- TUI with specific session
    |     GenerateCommand  "generate" -- generate agent config
    |
    +-- .parse()          Execute the matched command
```

When no subcommand is given, the default command starts the TUI (defined in the TUI thread worker).

---

## Bootstrap Sequence

Every command that needs server functionality calls `bootstrap()`, which sets up the full OpenCode environment.

**File**: `packages/opencode/src/cli/bootstrap.ts`

```typescript
export async function bootstrap<T>(directory: string, cb: () => Promise<T>) {
  return Instance.provide({
    directory,
    init: InstanceBootstrap,
    fn: async () => {
      try {
        const result = await cb()
        return result
      } finally {
        await Instance.dispose()
      }
    },
  })
}
```

The sequence is:

```
bootstrap(directory, callback)
    |
    v
Instance.provide({ directory, init, fn })
    |
    +-- Project.fromDirectory(directory)
    |     |
    |     +-- Find .git directory (walk up from cwd)
    |     +-- Determine project ID (git root commit hash)
    |     +-- Resolve worktree (git working tree root)
    |     +-- Load or create project record in Storage
    |     +-- Return { project, sandbox }
    |
    +-- InstanceBootstrap()
    |     |
    |     +-- Plugin.init()         Load and initialize plugins
    |     +-- Share.init()          Initialize session sharing
    |     +-- ShareNext.init()      Initialize next-gen sharing
    |     +-- Format.init()         Initialize code formatters
    |     +-- LSP.init()            Start language servers
    |     +-- FileWatcher.init()    Start file system watchers
    |     +-- File.init()           Initialize file index
    |     +-- Vcs.init()            Initialize VCS integration
    |     +-- Snapshot.init()       Initialize snapshot system
    |     +-- Truncate.init()       Initialize output truncation
    |     +-- Subscribe to Command.Executed events
    |
    +-- fn() (the actual command logic)
    |
    +-- Instance.dispose() (cleanup)
```

### Project Identification

OpenCode identifies projects by their git root commit hash. This means the same repository always maps to the same project, regardless of where on disk it is checked out. For non-git directories, the project ID is `"global"`.

---

## The Instance Pattern

**File**: `packages/opencode/src/project/instance.ts`

The `Instance` object is the central scoping mechanism. It solves a key problem: OpenCode needs per-project singletons (config, LSP servers, file watchers, etc.) but may serve multiple projects simultaneously from a single server process.

### Instance.provide()

Creates or reuses an instance context for a directory:

```typescript
Instance.provide({
  directory: "/path/to/project",
  init: InstanceBootstrap,
  fn: async () => {
    // Inside here, Instance.directory, Instance.project, etc. are available
    // via AsyncLocalStorage (the Context utility)
  },
})
```

Under the hood, it uses a `Context` (based on Node.js `AsyncLocalStorage`) to make instance data available to any code running within the callback, without passing it as arguments.

### Instance.state()

Creates a lazily-initialized, per-instance singleton:

```typescript
const state = Instance.state(() => {
  // This runs once per project directory
  return { cache: new Map(), watcher: createWatcher() }
}, async (state) => {
  // This runs when the instance is disposed
  state.watcher.close()
})

// Usage:
const s = state()  // Returns the singleton for the current instance
```

The `State` system (`packages/opencode/src/project/state.ts`) maintains a `Map<directoryKey, Map<initFunction, { state, dispose }>>`. When `Instance.dispose()` is called, it runs all dispose functions for that directory.

This pattern is used everywhere:
- `Config.state` -- per-instance config
- `Provider.state` -- per-instance provider/model registry
- `Agent.state` -- per-instance agent definitions
- `Bus.state` -- per-instance event subscriptions
- `LSP.state` -- per-instance language servers
- `FileWatcher.state` -- per-instance file watchers

### Instance.containsPath()

Checks whether a file path is inside the project boundary (either the working directory or the git worktree). This is used by the permission system to determine if a path requires "external_directory" permission.

---

## The Event Bus

**Files**: `packages/opencode/src/bus/index.ts`, `bus/global.ts`, `bus/bus-event.ts`

OpenCode uses a two-tier event system:

### Tier 1: Instance Bus (Bus)

The instance-scoped bus lives inside each `Instance.state()`. Components publish and subscribe to typed events within a project scope.

```
Producer                        Bus                         Consumer
   |                             |                             |
   +-- Bus.publish(Event, data) -+-> Bus.subscribe(Event, cb) -+
                                 |                             |
                                 +-> Bus.subscribeAll(cb) -----+
                                 |                             |
                                 +-> GlobalBus.emit() ---------+--> SSE clients
```

**Event definition** (type-safe via Zod):
```typescript
export const Event = {
  Created: BusEvent.define("session.created", z.object({ info: Session.Info })),
  Updated: BusEvent.define("session.updated", z.object({ info: Session.Info })),
  Deleted: BusEvent.define("session.deleted", z.object({ info: Session.Info })),
}
```

**Publishing**:
```typescript
Bus.publish(Session.Event.Created, { info: sessionData })
```

**Subscribing**:
```typescript
Bus.subscribe(Session.Event.Created, (event) => {
  console.log("New session:", event.properties.info.id)
})
```

### Tier 2: Global Bus (GlobalBus)

A process-wide Node.js `EventEmitter` that receives all events from all instances. The SSE endpoint subscribes to the instance Bus via `Bus.subscribeAll()` and the server also listens on the GlobalBus for cross-instance events (like config changes).

When an event is published:
1. All instance-scoped subscribers are notified.
2. The event is forwarded to the GlobalBus.
3. SSE connections stream the event to connected clients.

---

## Data Flow: User Message to LLM Response

Here is the complete flow when a user sends a message:

```
User types message in TUI
    |
    v
TUI sends HTTP POST /session/:id/message
    |
    v
Server route handler (SessionRoutes)
    |
    v
Instance.provide() -- scopes to the correct project
    |
    v
Session.get(sessionID) -- loads session from Storage
    |
    v
SessionPrompt.chat() -- the main orchestration function
    |
    +-- Create user message (MessageV2.User)
    |     Store in Storage["message", sessionID, messageID]
    |     Publish MessageV2.Event.Updated
    |
    +-- Resolve model (from session config or default)
    |     Provider.getModel(providerID, modelID)
    |
    +-- Resolve agent (from session state or default)
    |     Agent.get(agentName)
    |
    +-- Build system prompt
    |     SystemPrompt.build() -- assembles from:
    |       - Agent prompt
    |       - Tool descriptions
    |       - Project context (file structure, git info)
    |       - User instructions (from config, .opencode/instructions)
    |       - Plugin modifications
    |
    +-- Build message history
    |     Session.messages() -- loads all messages for the session
    |     Convert to AI SDK ModelMessage format
    |
    +-- Build tool set
    |     Resolve tools based on agent permissions
    |     Filter tools by permission rules
    |     Include MCP tools
    |
    +-- Create SessionProcessor
    |     |
    |     +-- AGENT LOOP (while true):
    |     |     |
    |     |     +-- LLM.stream(StreamInput)
    |     |     |     |
    |     |     |     +-- Provider.getLanguage(model) -- get AI SDK model
    |     |     |     +-- streamText({                -- call AI SDK
    |     |     |     |     model,
    |     |     |     |     messages,
    |     |     |     |     system,
    |     |     |     |     tools,
    |     |     |     |     maxTokens,
    |     |     |     |     temperature,
    |     |     |     |     abortSignal,
    |     |     |     |   })
    |     |     |     +-- return fullStream            -- async iterator
    |     |     |
    |     |     +-- Process stream events:
    |     |     |     |
    |     |     |     +-- "reasoning-start/delta/end"
    |     |     |     |     Create ReasoningPart, publish updates
    |     |     |     |
    |     |     |     +-- "text-delta"
    |     |     |     |     Append to TextPart, publish updates
    |     |     |     |
    |     |     |     +-- "tool-call-streaming-start"
    |     |     |     |     Create ToolPart, publish updates
    |     |     |     |
    |     |     |     +-- "tool-call-delta"
    |     |     |     |     Update partial args, publish updates
    |     |     |     |
    |     |     |     +-- "tool-call"
    |     |     |     |     Execute the tool:
    |     |     |     |       1. Check permissions
    |     |     |     |       2. If permission=ask, send Question, wait
    |     |     |     |       3. Execute tool logic (read file, edit, bash, etc.)
    |     |     |     |       4. Take snapshot (before/after)
    |     |     |     |       5. Store tool result as ToolPart
    |     |     |     |       6. Publish updates
    |     |     |     |
    |     |     |     +-- "finish"
    |     |     |           Record usage (tokens, cost)
    |     |     |
    |     |     +-- If tool calls were made:
    |     |     |     Continue loop (LLM needs to see tool results)
    |     |     |
    |     |     +-- If no tool calls (text-only response):
    |     |     |     Break loop
    |     |     |
    |     |     +-- Check for compaction need
    |     |           If context is too full, trigger compaction
    |     |
    |     +-- Post-processing:
    |           - Generate title (via small model, async)
    |           - Generate summary (via small model, async)
    |           - Run LSP diagnostics on edited files
    |           - Update session metadata
    |
    +-- Return response to client
```

The **agent loop** is the core of the system. The LLM generates text and/or tool calls. If it made tool calls, those are executed, results are appended to the conversation, and the LLM is called again. This continues until the LLM produces a text-only response (no tool calls), indicating it is done. The loop has a configurable step limit (`agent.steps`) to prevent infinite loops.

---

## Storage

**File**: `packages/opencode/src/storage/storage.ts`

OpenCode stores all persistent data as JSON files on disk. There is no SQLite database in the core CLI.

### Directory Structure

```
~/.local/share/opencode/storage/     (XDG data directory)
  migration                           Migration version counter
  project/
    <projectID>.json                  Project metadata
  session/
    <projectID>/
      <sessionID>.json                Session metadata
  message/
    <sessionID>/
      <messageID>.json                Message data
  part/
    <messageID>/
      <partID>.json                   Message part data (text, tool calls, etc.)
  session_diff/
    <sessionID>.json                  File diffs for session summary
  share/
    <sessionID>.json                  Share metadata
```

### Operations

```typescript
Storage.write(["session", projectID, sessionID], data)   // Write JSON file
Storage.read<T>(["session", projectID, sessionID])        // Read JSON file
Storage.update<T>(key, (draft) => { draft.title = "x" })  // Read-modify-write
Storage.list(["session", projectID])                       // List all files in dir
Storage.remove(["session", projectID, sessionID])          // Delete file
```

The key array maps directly to a file path: `["session", "abc123", "ses_xxx"]` becomes `storage/session/abc123/ses_xxx.json`.

### Locking

Storage uses read/write locks (via `packages/opencode/src/util/lock.ts`) to prevent race conditions on concurrent reads and writes to the same file.

### Migrations

The `MIGRATIONS` array contains data migration functions that run sequentially on startup. A `migration` file tracks which migrations have been applied.

---

## Config Loading

**File**: `packages/opencode/src/config/config.ts`

Config loading is one of the most complex parts of the system. Configuration is assembled from multiple sources in strict priority order:

```
Priority (lowest to highest):
  1. Remote .well-known/opencode    (organization defaults)
  2. Global config                  (~/.config/opencode/opencode.json)
  3. Custom config                  (OPENCODE_CONFIG env var)
  4. Project config                 (opencode.json in project root)
  5. .opencode directories          (.opencode/opencode.json, agents/, commands/, plugins/)
  6. Inline config                  (OPENCODE_CONFIG_CONTENT env var)
  7. Managed config                 (/etc/opencode/ or platform equivalent, enterprise only)
```

Each layer is merged on top of the previous one using deep merge. Arrays (like plugins and instructions) are concatenated rather than replaced.

### Config Features

- **JSONC support**: Config files can be `.jsonc` with comments.
- **Environment variable interpolation**: `{env:VAR_NAME}` in config values is replaced with the environment variable value.
- **File references**: `{file:path/to/file}` in config values is replaced with the file's contents.
- **Agent definitions**: Markdown files in `.opencode/agents/` with YAML frontmatter.
- **Command definitions**: Markdown files in `.opencode/commands/` with YAML frontmatter.
- **Plugin loading**: TypeScript/JavaScript files in `.opencode/plugins/` or npm packages in the config.

---

## Provider Resolution

**File**: `packages/opencode/src/provider/provider.ts`

The provider system determines which LLM providers and models are available. Resolution happens in `Provider.state()`:

```
1. Load model database from models.dev (community model registry)
2. For each provider in the database:
     - Check environment variables (e.g., ANTHROPIC_API_KEY)
     - Check stored auth (via Auth module)
     - Check config overrides
     - Run custom loader (e.g., Amazon Bedrock needs AWS credentials)
     - Merge all sources
3. Filter by enabled_providers / disabled_providers config
4. Filter out deprecated models
5. Build SDK instances for each provider
```

When the LLM needs to be called, `Provider.getLanguage(model)` returns a `LanguageModelV2` object (from the Vercel AI SDK) that can be passed directly to `streamText()`.

---

## Tool System

**Directory**: `packages/opencode/src/tool/`

Tools are the actions the LLM can take. Each tool is defined with:
- A name and description (shown to the LLM)
- A Zod schema for parameters
- An execute function
- A permission type (for the permission system)

Built-in tools:

| Tool | File | Description |
|------|------|-------------|
| read | `read.ts` | Read file contents |
| edit | `edit.ts` | Edit a file with search/replace |
| write | `write.ts` | Write/create a file |
| multiedit | `multiedit.ts` | Edit multiple locations in a file |
| apply_patch | `apply_patch.ts` | Apply unified diff patches |
| bash | `bash.ts` | Execute shell commands |
| glob | `glob.ts` | Find files by pattern |
| grep | `grep.ts` | Search file contents (via ripgrep) |
| ls | `ls.ts` | List directory contents |
| task | `task.ts` | Spawn a sub-agent (child session) |
| webfetch | `webfetch.ts` | Fetch and read web pages |
| websearch | `websearch.ts` | Web search |
| codesearch | `codesearch.ts` | Semantic code search |
| lsp | `lsp.ts` | Query LSP diagnostics |
| skill | `skill.ts` | Execute a skill |
| question | `question.ts` | Ask the user a question |
| plan | `plan.ts` | Enter/exit plan mode |
| todo | `todo.ts` | TODO list management |
| batch | `batch.ts` | Execute multiple tools in parallel |

Tools are registered in `packages/opencode/src/tool/registry.ts` and filtered per-agent based on that agent's permission ruleset.

---

## Permission System

**Files**: `packages/opencode/src/permission/index.ts`, `permission/next.ts`

The permission system controls what the LLM is allowed to do. Every tool call goes through permission checking before execution.

Permission rules have three levels:
- **allow** -- Execute immediately, no user approval needed.
- **ask** -- Pause and ask the user for approval before executing.
- **deny** -- Block the action entirely.

Permissions are scoped by:
- **Tool type** (e.g., `edit`, `bash`, `read`)
- **File glob pattern** (e.g., `*.env` requires ask, `*.ts` is allowed)
- **Agent** (each agent has its own permission ruleset)

Example: The `build` agent allows most operations but asks before editing `.env` files. The `plan` agent denies all edit operations but allows reading.

---

## Session Processor

**File**: `packages/opencode/src/session/processor.ts`

The `SessionProcessor` manages a single turn of the agent loop. It:

1. Creates or reuses an assistant message.
2. Enters the agent loop (call LLM, process response, execute tools, repeat).
3. Handles streaming events (reasoning, text, tool calls).
4. Manages tool call execution with permission checking.
5. Detects "doom loops" (LLM repeatedly making the same failing tool call).
6. Triggers compaction when context is nearly full.
7. Handles cancellation via `AbortSignal`.

The processor publishes fine-grained events for every change (new text chunk, tool call start, tool result, etc.) so that clients can render progress in real time.

---

## Key Design Patterns

### Namespace Pattern

OpenCode uses TypeScript namespaces extensively to organize code. Each major module (Session, Provider, Agent, Config, Bus, etc.) is a namespace with exported types, functions, and constants. This keeps related code together while allowing named imports.

```typescript
export namespace Session {
  export const Info = z.object({ ... })
  export type Info = z.output<typeof Info>
  export const Event = { Created: BusEvent.define(...), ... }
  export async function create(...) { ... }
  export async function get(...) { ... }
}
```

### Zod-First Data Modeling

Every data type is defined as a Zod schema first, then the TypeScript type is derived from it:

```typescript
export const Info = z.object({
  id: z.string(),
  title: z.string(),
  // ...
}).meta({ ref: "Session" })

export type Info = z.output<typeof Info>
```

This gives both compile-time types and runtime validation from a single source of truth.

### Lazy Initialization

Many expensive operations (config loading, provider resolution, model database fetching) use lazy initialization. The `Instance.state()` pattern ensures that initialization happens at most once per instance, and only when the value is first accessed.

### fn() Wrapper

The `fn()` utility wraps functions with Zod input validation:

```typescript
export const get = fn(Identifier.schema("session"), async (id) => {
  return Storage.read<Info>(["session", Instance.project.id, id])
})
```

This ensures inputs are validated at runtime, providing clear error messages for invalid data.

### Event-Driven Communication

Components communicate through the event bus rather than direct function calls. This decouples the session manager from the UI, the storage layer from the sharing system, etc. When something happens (session created, message updated, tool executed), an event is published and any interested party can react.
