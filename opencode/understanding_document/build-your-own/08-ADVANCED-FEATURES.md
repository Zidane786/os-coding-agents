# Step 8: Advanced Features for a Production-Ready Agent

Steps 1-7 give you a working coding agent: an LLM loop with tools, a permission system, session persistence, and a terminal UI. This step covers the features that separate a prototype from a production system: multi-provider support, context window management, subagents, MCP integration, LSP diagnostics, plugins, skills, and file snapshots.

Each section is self-contained. Implement them in any order based on your priorities.

---

## Multi-Provider Support

A production agent should not be locked to a single LLM provider. Users have different accounts, different cost constraints, and different model preferences. OpenCode supports 20+ providers through an abstract provider interface.

### Provider and Model Data Model

```typescript
// packages/opencode/src/provider/provider.ts
export const Info = z.object({
  id: z.string(),                    // "anthropic", "openai", "openrouter", etc.
  name: z.string(),                  // Display name
  source: z.enum(["env", "config", "custom", "api"]), // How it was discovered
  env: z.string().array(),           // Environment variables for API keys
  key: z.string().optional(),        // Resolved API key
  options: z.record(z.string(), z.any()), // Provider-specific options
  models: z.record(z.string(), Model),    // Available models
})

export const Model = z.object({
  id: z.string(),                    // "claude-sonnet-4-5-20250514"
  providerID: z.string(),
  name: z.string(),                  // "Claude Sonnet 4.5"
  api: z.object({
    id: z.string(),                  // ID sent to the API
    url: z.string(),                 // API endpoint
    npm: z.string(),                 // AI SDK package (e.g. "@ai-sdk/anthropic")
  }),
  capabilities: z.object({
    temperature: z.boolean(),
    reasoning: z.boolean(),          // Extended thinking support
    attachment: z.boolean(),         // File attachment support
    toolcall: z.boolean(),
    input: z.object({ text, audio, image, video, pdf }),
    output: z.object({ text, audio, image, video, pdf }),
    interleaved: z.union([z.boolean(), z.object({...})]),
  }),
  cost: z.object({
    input: z.number(),               // $ per million input tokens
    output: z.number(),
    cache: z.object({ read, write }),
    experimentalOver200K: z.object({...}).optional(),
  }),
  limit: z.object({
    context: z.number(),             // Total context window
    input: z.number().optional(),    // Max input tokens
    output: z.number(),              // Max output tokens
  }),
  status: z.enum(["alpha", "beta", "deprecated", "active"]),
  options: z.record(z.string(), z.any()),
  headers: z.record(z.string(), z.string()),
  variants: z.record(z.string(), z.record(z.string(), z.any())).optional(),
})
```

### Provider Discovery

OpenCode discovers providers through multiple channels, merged in order:

1. **Models database** -- A bundled JSON file from models.dev containing all known providers and models with their capabilities, costs, and limits.
2. **Environment variables** -- Each provider defines which env vars it needs (e.g., `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`). If the var is set, the provider is activated.
3. **Stored API keys** -- Keys stored via `opencode auth <provider>` in the credential store.
4. **Plugin auth** -- Plugins can provide authentication (e.g., the Copilot plugin handles GitHub Copilot OAuth).
5. **Custom loaders** -- Provider-specific initialization logic (e.g., Amazon Bedrock needs region configuration and credential chains).
6. **Config file** -- The user's `opencode.json` can add providers, override options, add custom models, and blacklist/whitelist models.

### Bundled vs. Unbundled Providers

OpenCode bundles the most common AI SDK provider packages directly:

```typescript
const BUNDLED_PROVIDERS: Record<string, (options: any) => SDK> = {
  "@ai-sdk/anthropic": createAnthropic,
  "@ai-sdk/openai": createOpenAI,
  "@ai-sdk/google": createGoogleGenerativeAI,
  "@ai-sdk/amazon-bedrock": createAmazonBedrock,
  "@ai-sdk/azure": createAzure,
  // ... 15+ more
}
```

If a model's `api.npm` package is not in the bundled list, OpenCode installs it at runtime:

```typescript
const bundledFn = BUNDLED_PROVIDERS[model.api.npm]
if (bundledFn) {
  return bundledFn({ name: model.providerID, ...options })
}

// Not bundled -- install dynamically
const installedPath = await BunProc.install(model.api.npm, "latest")
const mod = await import(installedPath)
const fn = mod[Object.keys(mod).find((key) => key.startsWith("create"))!]
return fn({ name: model.providerID, ...options })
```

This means users can use any AI SDK-compatible provider package without waiting for OpenCode to bundle it.

### Default Model Selection

When no model is configured, OpenCode picks the "best" available model using a priority list:

```typescript
const priority = ["gpt-5", "claude-sonnet-4", "big-pickle", "gemini-3-pro"]

export async function defaultModel() {
  const cfg = await Config.get()
  if (cfg.model) return parseModel(cfg.model)  // user's explicit choice

  const provider = await list()
    .then((val) => Object.values(val))
    .then((x) => x.find((p) => ...))
  const [model] = sort(Object.values(provider.models))  // sort by priority
  return { providerID: provider.id, modelID: model.id }
}
```

### Cost Tracking

Every assistant message records token usage and cost:

```typescript
export const getUsage = fn(..., (input) => {
  const tokens = {
    input: adjustedInputTokens,
    output: input.usage.outputTokens ?? 0,
    reasoning: input.usage.reasoningTokens ?? 0,
    cache: {
      write: cacheWriteInputTokens,
      read: cacheReadInputTokens,
    },
  }

  const cost = new Decimal(0)
    .add(new Decimal(tokens.input).mul(costInfo.input).div(1_000_000))
    .add(new Decimal(tokens.output).mul(costInfo.output).div(1_000_000))
    .add(new Decimal(tokens.cache.read).mul(costInfo.cache.read).div(1_000_000))
    .add(new Decimal(tokens.cache.write).mul(costInfo.cache.write).div(1_000_000))
    .add(new Decimal(tokens.reasoning).mul(costInfo.output).div(1_000_000))
    .toNumber()

  return { cost, tokens }
})
```

Cost is calculated using the model's per-million-token pricing. The `Decimal` library avoids floating-point precision issues. Note that reasoning tokens are charged at the output token rate. Cache read/write tokens have their own rates (cache reads are typically cheaper).

---

## Context Window Management

Every LLM has a finite context window. A long coding session can easily exceed it. OpenCode uses two strategies: **compaction** (summarize old messages) and **pruning** (remove old tool call outputs).

### Compaction

When the input tokens exceed the model's usable context limit, OpenCode triggers compaction:

```typescript
// packages/opencode/src/session/compaction.ts
export async function isOverflow(input: {
  tokens: MessageV2.Assistant["tokens"]
  model: Provider.Model
}) {
  const context = input.model.limit.context
  const count = input.tokens.input + input.tokens.cache.read + input.tokens.output
  const output = Math.min(input.model.limit.output, SessionPrompt.OUTPUT_TOKEN_MAX)
  const usable = input.model.limit.input || context - output
  return count > usable
}
```

When overflow is detected, the system:

1. Creates a special user message with a `CompactionPart` marker.
2. Sends all current messages to the **compaction agent** with the prompt: "Provide a detailed summary of what we did so far, focusing on information needed to continue."
3. The compaction agent generates a summary as an assistant message marked with `summary: true`.
4. On the next turn, `MessageV2.filterCompacted()` finds the most recent compaction boundary and only sends messages after it to the LLM. Older messages are effectively replaced by the summary.

### Pruning

Pruning is a lighter-weight operation that removes the output of old tool calls without compacting the entire conversation:

```typescript
export const PRUNE_PROTECT = 40_000   // keep last 40K tokens of tool output
export const PRUNE_MINIMUM = 20_000   // only prune if we'd save at least 20K tokens

export async function prune(input: { sessionID: string }) {
  // Walk backwards through messages
  // Skip the last 2 turns (recent tool calls are still relevant)
  // After accumulating 40K tokens of tool output, start marking older ones as compacted
  for (const part of toPrune) {
    if (part.state.status === "completed") {
      part.state.time.compacted = Date.now()
      await Session.updatePart(part)
    }
  }
}
```

Compacted tool outputs are replaced with `"[Old tool result content cleared]"` when converting to model messages. The tool call metadata (what tool was called, what input was given) is preserved -- only the potentially large output is removed.

Certain tools are protected from pruning. The `skill` tool is never pruned because its output contains important context about subagent results.

---

## Subagents

Subagents are child sessions that run independently to handle specific subtasks. They give the LLM the ability to delegate work, run tasks in parallel, and use specialized agents for different purposes.

### Task Tool

The primary way to spawn a subagent is through the Task tool. When the LLM calls the Task tool, it creates a new child session:

- The child session gets its own message history, agent, and model.
- It runs through the same agent loop as the parent (tool calls, permission checks, etc.).
- When it finishes, the result is returned to the parent as the tool output.

### Agent Types for Subagents

| Agent | Mode | Purpose |
|-------|------|---------|
| `explore` | subagent | Fast, read-only codebase search. Only grep, glob, list, read, bash, web tools. |
| `general` | subagent | Full-featured but no todo management. For complex multi-step subtasks. |

The parent LLM decides which subagent to use based on the task description. The `explore` agent is described as "fast agent specialized for exploring codebases" while `general` is described as "general-purpose agent for complex questions and multi-step tasks."

### Child Session Lifecycle

```
Parent session
    |
    v
LLM calls task tool: "Search for all API endpoints"
    |
    v
Create child session (parentID = parent session ID)
    |
    v
Run explore agent in child session
    |  - Has its own message history
    |  - Has its own permission ruleset (read-only for explore)
    |  - Uses parent's model unless overridden
    |
    v
Child completes, result returned to parent
    |
    v
Parent continues with the search results
```

Child sessions are persisted just like parent sessions. The `parentID` field links them, and you can view child sessions in the UI.

---

## MCP (Model Context Protocol) Integration

MCP lets external servers provide tools to your agent. This is how users extend the agent's capabilities without modifying the agent's code.

### Three Transports

OpenCode supports all three MCP transport types:

```typescript
// packages/opencode/src/mcp/index.ts
import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js"
import { SSEClientTransport } from "@modelcontextprotocol/sdk/client/sse.js"
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js"
```

| Transport | How it works | Best for |
|-----------|-------------|----------|
| `stdio` | Spawn a child process, communicate via stdin/stdout | Local tools (file servers, database clients) |
| `sse` | Connect to an HTTP server, receive events via SSE | Remote tools with server-sent events |
| `streamablehttp` | HTTP streaming (the newer MCP standard) | Remote tools with bidirectional streaming |

### Configuration

MCP servers are configured in `opencode.json`:

```json
{
  "mcp": {
    "my-server": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@my-org/mcp-server"]
    },
    "remote-tools": {
      "type": "sse",
      "url": "https://tools.example.com/mcp"
    }
  }
}
```

### Dynamic Tool Discovery

When an MCP server connects, OpenCode calls `client.listTools()` to discover available tools. Each MCP tool is converted to an AI SDK `Tool` object:

```typescript
async function convertMcpTool(mcpTool: MCPToolDef, client: MCPClient): Promise<Tool> {
  const schema: JSONSchema7 = {
    ...(mcpTool.inputSchema as JSONSchema7),
    type: "object",
    additionalProperties: false,
  }

  return dynamicTool({
    description: mcpTool.description ?? "",
    inputSchema: jsonSchema(schema),
    execute: async (args: unknown) => {
      return client.callTool({
        name: mcpTool.name,
        arguments: args as Record<string, unknown>,
      })
    },
  })
}
```

MCP tools are added to the tool set alongside built-in tools. The LLM sees them all the same way. MCP servers can also notify the client when their tool list changes via `ToolListChangedNotification`, and OpenCode re-fetches the tools.

### OAuth Support

MCP servers can require OAuth authentication. OpenCode handles the full OAuth flow: opening a browser for authorization, receiving the callback, and storing tokens.

---

## LSP Integration

The Language Server Protocol gives the agent access to compiler-level diagnostics. After editing a file, the agent can check if it introduced syntax errors, type errors, or other issues -- and fix them before the user even sees them.

### How It Works

```
Agent edits file.ts
    |
    v
LSP server (e.g. TypeScript, Pyright) receives didChange notification
    |
    v
LSP server publishes diagnostics
    |
    v
OpenCode collects diagnostics for edited files
    |
    v
Diagnostics fed back to LLM: "Error on line 15: Property 'foo' does not exist on type 'Bar'"
    |
    v
LLM self-corrects
```

### Auto-Discovery

OpenCode auto-discovers LSP servers for common languages:

```typescript
// packages/opencode/src/lsp/index.ts
const state = Instance.state(async () => {
  // Discovers and starts LSP servers based on project files
  // TypeScript: tsserver
  // Python: pyright (or ty with experimental flag)
  // Go, Rust, etc.: respective language servers
})
```

LSP servers are configured in the config or auto-detected based on file types in the project. The LSP client sends `textDocument/didOpen` and `textDocument/didChange` notifications, and subscribes to diagnostic updates.

### Diagnostic Feedback

When the agent edits a file, the system waits briefly for the LSP server to process the change, then checks for new diagnostics. If errors are found, they are included in the tool result or fed back to the LLM in the next turn, prompting it to fix them.

---

## Plugin System

Plugins extend OpenCode without modifying its core code. They can add authentication providers, modify system prompts, add tools, and hook into the chat pipeline.

### Plugin Interface

A plugin is a function that receives context and returns hooks:

```typescript
// From @opencode-ai/plugin
type Plugin = (input: PluginInput) => Promise<Hooks>

type PluginInput = {
  client: OpencodeClient    // SDK client for API calls
  project: Project           // Current project info
  worktree: string           // Git worktree path
  directory: string          // Working directory
  serverUrl: string          // Server URL
  $: BunShell               // Bun shell for running commands
}
```

### Plugin Hooks

Hooks let plugins intercept and modify behavior at specific points:

| Hook | Purpose |
|------|---------|
| `chat.params` | Modify LLM call parameters before sending |
| `chat.headers` | Add headers to LLM API requests |
| `experimental.chat.system.transform` | Modify the system prompt |
| `permission.ask` | Intercept permission requests (auto-allow/deny) |
| `experimental.session.compacting` | Inject context into compaction prompts |

### Built-in Plugins

OpenCode has several internal plugins:

- **Codex Auth Plugin** -- Handles OpenAI Codex authentication.
- **Copilot Auth Plugin** -- Handles GitHub Copilot OAuth flow (device code grant).
- **GitLab Auth Plugin** -- Handles GitLab authentication.
- **Anthropic Auth Plugin** -- Installed from npm, handles Anthropic console OAuth.

### External Plugins

Users add plugins in their config:

```json
{
  "plugin": [
    "my-opencode-plugin@1.0.0",
    "file:///path/to/local/plugin.js"
  ]
}
```

Plugins are installed via `BunProc.install()` (similar to unbundled providers) and loaded dynamically.

---

## Skills and Commands

### Commands

Commands are user-invocable prompts. They are defined as markdown template files with placeholder variables:

```markdown
Review the changes in this pull request and provide feedback.

$1 is the PR number or URL.
$ARGUMENTS contains any additional context.
```

The user invokes a command with `/review 123` and the template is expanded with the arguments.

Built-in commands include:
- `/init` -- Initialize context for a new session (project structure, conventions).
- `/review` -- Review code changes.

Custom commands can be defined in the config or loaded from `.opencode/commands/` markdown files in the project.

### Skills

Skills are pre-defined workflows that combine multiple steps. They are discovered from markdown files in skill directories (`.opencode/skills/`, etc.) and from MCP prompt templates.

---

## File Watching and Snapshots

### Snapshots

OpenCode tracks file system state using a dedicated git repository (separate from the project's own git repo):

```typescript
// packages/opencode/src/snapshot/index.ts
export async function track() {
  const git = gitdir()  // ~/.local/share/opencode/snapshot/<project-hash>
  await $`git --git-dir ${git} --work-tree ${Instance.worktree} add .`
  const hash = await $`git --git-dir ${git} --work-tree ${Instance.worktree} write-tree`
  return hash.trim()
}
```

Before each LLM step, a snapshot is created (a `git write-tree` hash). After the step, another snapshot is created. The diff between them shows exactly what the agent changed.

This enables:

- **Undo/Revert** -- Restore files to their state before a specific step.
- **Diff display** -- Show the user exactly what changed.
- **Session summary** -- Count additions, deletions, and changed files.

### Snapshot Cleanup

Old snapshots are garbage-collected periodically:

```typescript
Scheduler.register({
  id: "snapshot.cleanup",
  interval: hour,
  run: cleanup,
  scope: "instance",
})

export async function cleanup() {
  await $`git --git-dir ${git} --work-tree ${worktree} gc --prune=7.days`
}
```

### Patching

After a tool call that modifies files, OpenCode computes which files changed:

```typescript
export async function patch(hash: string): Promise<Patch> {
  await $`git --git-dir ${git} add .`
  const result = await $`git --git-dir ${git} diff --name-only ${hash} -- .`
  return {
    hash,
    files: result.text().split("\n").filter(Boolean).map(f => path.resolve(worktree, f)),
  }
}
```

The list of changed files is stored in a `PatchPart`, which is used for permission checks (did the agent modify files outside the project?) and for the session summary.

---

## Building Your Own: Priority Guide

Not all of these features are equally important. Here is a suggested priority order:

### Must Have (Day 1)

1. **Multi-provider support** -- At minimum, support Anthropic and OpenAI. Use the AI SDK's provider abstraction so adding more is trivial.
2. **Context window management** -- Without this, long sessions crash. Implement pruning first (simpler), then compaction.
3. **Cost tracking** -- Users need to know what they are spending.

### Should Have (Week 1)

4. **Subagents** -- The ability to spawn read-only explore tasks is a huge productivity boost.
5. **LSP integration** -- Self-correcting edits dramatically reduce back-and-forth.
6. **File snapshots** -- Undo/revert is a safety net users rely on.

### Nice to Have (Month 1)

7. **MCP integration** -- Extensibility for power users.
8. **Plugin system** -- Let others extend your tool without forking it.
9. **Skills and commands** -- Reusable workflows.

---

## Reference Files

| File | Purpose |
|------|---------|
| `packages/opencode/src/provider/provider.ts` | Provider discovery, model loading, SDK initialization, cost tracking |
| `packages/opencode/src/provider/models.ts` | Models database schema (from models.dev) |
| `packages/opencode/src/session/compaction.ts` | Compaction agent, pruning, overflow detection |
| `packages/opencode/src/session/processor.ts` | Stream processing, doom loop detection, step snapshots |
| `packages/opencode/src/agent/agent.ts` | Agent definitions including subagent configurations |
| `packages/opencode/src/mcp/index.ts` | MCP client: transports, tool discovery, OAuth |
| `packages/opencode/src/lsp/index.ts` | LSP auto-discovery, diagnostic collection |
| `packages/opencode/src/lsp/client.ts` | LSP client implementation |
| `packages/opencode/src/plugin/index.ts` | Plugin loading, hook execution, built-in plugins |
| `packages/opencode/src/plugin/copilot.ts` | GitHub Copilot auth plugin |
| `packages/opencode/src/plugin/codex.ts` | OpenAI Codex auth plugin |
| `packages/opencode/src/snapshot/index.ts` | Git-based file snapshots: track, patch, diff, cleanup |
| `packages/opencode/src/skill/skill.ts` | Skill discovery and loading |
| `packages/opencode/src/command/index.ts` | Command system: templates, hints, built-in commands |
