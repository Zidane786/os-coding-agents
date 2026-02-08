# 10 - Configuration and Bootstrap

This document explains how OpenCode discovers, loads, validates, and merges configuration from multiple sources, and how the application bootstraps an instance for a given project directory. Understanding this system is essential because configuration touches every other subsystem -- agents, tools, MCP servers, permissions, themes, keybindings, and more.

---

## Table of Contents

1. [Entry Point and CLI Structure](#1-entry-point-and-cli-structure)
2. [The Flag System](#2-the-flag-system)
3. [Configuration Schema](#3-configuration-schema)
4. [Configuration Loading Order](#4-configuration-loading-order)
5. [Configuration Merging Strategy](#5-configuration-merging-strategy)
6. [Loading Agents, Commands, Modes, and Plugins](#6-loading-agents-commands-modes-and-plugins)
7. [JSONC Support and Environment Variable Interpolation](#7-jsonc-support-and-environment-variable-interpolation)
8. [The Instance Pattern](#8-the-instance-pattern)
9. [Bootstrap Sequence](#9-bootstrap-sequence)
10. [Enterprise Managed Configuration](#10-enterprise-managed-configuration)
11. [Rebuilding This System](#11-rebuilding-this-system)

---

## 1. Entry Point and CLI Structure

OpenCode's entry point is `packages/opencode/src/index.ts`. It uses **yargs** to define a CLI with many subcommands:

```typescript
// src/index.ts (simplified)
const cli = yargs(hideBin(process.argv))
  .scriptName("opencode")
  .command(RunCommand)        // default: starts TUI
  .command(ServeCommand)      // headless API server
  .command(WebCommand)        // web UI
  .command(AuthCommand)       // authentication management
  .command(McpCommand)        // MCP server management
  .command(AcpCommand)        // ACP server management
  // ... many more commands
```

The middleware initializes logging before any command runs:

```typescript
.middleware(async (opts) => {
  await Log.init({
    print: process.argv.includes("--print-logs"),
    dev: Installation.isLocal(),
    level: opts.logLevel ?? (Installation.isLocal() ? "DEBUG" : "INFO"),
  })
  process.env.AGENT = "1"
  process.env.OPENCODE = "1"
})
```

When no subcommand is specified, the default `RunCommand` starts the TUI. The `ServeCommand` starts a headless API server that other clients can connect to.

---

## 2. The Flag System

Before configuration files are even loaded, OpenCode reads **feature flags** from environment variables. The `Flag` namespace in `packages/opencode/src/flag/flag.ts` provides a centralized registry:

```typescript
// src/flag/flag.ts
export namespace Flag {
  export const OPENCODE_CONFIG = process.env["OPENCODE_CONFIG"]
  export const OPENCODE_CONFIG_CONTENT = process.env["OPENCODE_CONFIG_CONTENT"]
  export const OPENCODE_DISABLE_AUTOUPDATE = truthy("OPENCODE_DISABLE_AUTOUPDATE")
  export const OPENCODE_DISABLE_AUTOCOMPACT = truthy("OPENCODE_DISABLE_AUTOCOMPACT")
  export const OPENCODE_DISABLE_PRUNE = truthy("OPENCODE_DISABLE_PRUNE")
  export const OPENCODE_PERMISSION = process.env["OPENCODE_PERMISSION"]
  export const OPENCODE_SERVER_PASSWORD = process.env["OPENCODE_SERVER_PASSWORD"]
  // ... many more
}
```

The `truthy()` helper normalizes boolean flags:

```typescript
function truthy(key: string) {
  const value = process.env[key]?.toLowerCase()
  return value === "true" || value === "1"
}
```

Some flags are defined with `Object.defineProperty` so they are evaluated at access time rather than module load time. This allows external tooling to set them after the module is imported:

```typescript
Object.defineProperty(Flag, "OPENCODE_DISABLE_PROJECT_CONFIG", {
  get() {
    return truthy("OPENCODE_DISABLE_PROJECT_CONFIG")
  },
  enumerable: true,
  configurable: false,
})
```

**Key flags to know about:**
- `OPENCODE_CONFIG` -- path to a custom config file
- `OPENCODE_CONFIG_CONTENT` -- inline JSON config content (highest non-managed priority)
- `OPENCODE_CONFIG_DIR` -- additional directory to scan for config files
- `OPENCODE_DISABLE_PROJECT_CONFIG` -- skip project-level config (useful for CI)
- `OPENCODE_PERMISSION` -- JSON string to override permission rules

---

## 3. Configuration Schema

Configuration is defined with Zod schemas in the `Config` namespace (`packages/opencode/src/config/config.ts`). The root schema is `Config.Info`:

```typescript
export const Info = z.object({
  $schema: z.string().optional(),
  theme: z.string().optional(),
  keybinds: Keybinds.optional(),
  model: z.string().optional(),          // "provider/model" format
  small_model: z.string().optional(),
  default_agent: z.string().optional(),
  username: z.string().optional(),

  // Agent configuration
  agent: z.object({
    plan: Agent.optional(),
    build: Agent.optional(),
    general: Agent.optional(),
    explore: Agent.optional(),
    title: Agent.optional(),
    summary: Agent.optional(),
    compaction: Agent.optional(),
  }).catchall(Agent).optional(),

  // Provider overrides
  provider: z.record(z.string(), Provider).optional(),

  // MCP servers
  mcp: z.record(z.string(), z.union([Mcp, z.object({ enabled: z.boolean() }).strict()])).optional(),

  // Permissions
  permission: Permission.optional(),

  // Plugins
  plugin: z.string().array().optional(),

  // LSP servers, formatters, instructions, etc.
  lsp: z.union([z.literal(false), z.record(...)]).optional(),
  formatter: z.union([z.literal(false), z.record(...)]).optional(),
  instructions: z.array(z.string()).optional(),
  // ...
}).strict()
```

The `.strict()` means unknown keys cause validation errors. The `.catchall(Agent)` on the `agent` field allows custom-named agents beyond the built-in ones.

**The Agent schema** is particularly interesting because it transforms unknown properties into an `options` bag and migrates legacy `tools` config to `permission`:

```typescript
export const Agent = z.object({
  model: z.string().optional(),
  prompt: z.string().optional(),
  mode: z.enum(["subagent", "primary", "all"]).optional(),
  steps: z.number().int().positive().optional(),
  permission: Permission.optional(),
  // ...
}).catchall(z.any()).transform((agent) => {
  // Extract unknown properties into options
  const options: Record<string, unknown> = { ...agent.options }
  for (const [key, value] of Object.entries(agent)) {
    if (!knownKeys.has(key)) options[key] = value
  }
  // Convert legacy tools config to permissions
  const permission: Permission = {}
  for (const [tool, enabled] of Object.entries(agent.tools ?? {})) {
    permission[tool] = enabled ? "allow" : "deny"
  }
  return { ...agent, options, permission }
})
```

---

## 4. Configuration Loading Order

This is the heart of the configuration system. Configuration is loaded in a strict precedence order, from lowest to highest priority:

```typescript
export const state = Instance.state(async () => {
  let result: Info = {}

  // 1. Remote .well-known/opencode (org defaults)
  for (const [key, value] of Object.entries(auth)) {
    if (value.type === "wellknown") {
      const response = await fetch(`${key}/.well-known/opencode`)
      const wellknown = await response.json()
      result = mergeConfigConcatArrays(result, await load(JSON.stringify(wellknown.config ?? {}), ...))
    }
  }

  // 2. Global config (~/.config/opencode/opencode.json or .jsonc)
  result = mergeConfigConcatArrays(result, await global())

  // 3. Custom config path (OPENCODE_CONFIG env var)
  if (Flag.OPENCODE_CONFIG) {
    result = mergeConfigConcatArrays(result, await loadFile(Flag.OPENCODE_CONFIG))
  }

  // 4. Project config (opencode.json{,c} found via findUp)
  for (const file of ["opencode.jsonc", "opencode.json"]) {
    const found = await Filesystem.findUp(file, Instance.directory, Instance.worktree)
    for (const resolved of found.toReversed()) {
      result = mergeConfigConcatArrays(result, await loadFile(resolved))
    }
  }

  // 5. .opencode directories (agents, commands, plugins, inner config)
  for (const dir of unique(directories)) {
    result = mergeConfigConcatArrays(result, await loadFile(path.join(dir, "opencode.jsonc")))
    result.command = mergeDeep(result.command ?? {}, await loadCommand(dir))
    result.agent = mergeDeep(result.agent, await loadAgent(dir))
    result.plugin.push(...(await loadPlugin(dir)))
  }

  // 6. Inline config (OPENCODE_CONFIG_CONTENT env var)
  if (Flag.OPENCODE_CONFIG_CONTENT) {
    result = mergeConfigConcatArrays(result, JSON.parse(Flag.OPENCODE_CONFIG_CONTENT))
  }

  // 7. Managed config (enterprise-controlled, highest priority)
  if (existsSync(managedConfigDir)) {
    for (const file of ["opencode.jsonc", "opencode.json"]) {
      result = mergeConfigConcatArrays(result, await loadFile(path.join(managedConfigDir, file)))
    }
  }

  return { config: result, directories, deps }
})
```

**What each level means in practice:**

| Priority | Source | Typical Use |
|----------|--------|-------------|
| 1 (lowest) | Remote `.well-known/opencode` | Organization-wide defaults fetched from auth provider URLs |
| 2 | Global `~/.config/opencode/opencode.json` | User's personal preferences across all projects |
| 3 | `OPENCODE_CONFIG` env var | CI/CD custom config path |
| 4 | Project `opencode.json` | Per-project settings checked into the repo |
| 5 | `.opencode/` directories | Agents, commands, plugins, per-directory config |
| 6 | `OPENCODE_CONFIG_CONTENT` env var | Inline JSON for testing or automation |
| 7 (highest) | Managed config directory | Enterprise admin-controlled, cannot be overridden by users |

---

## 5. Configuration Merging Strategy

OpenCode uses a custom merge function that deep-merges objects but **concatenates arrays** for `plugin` and `instructions` fields:

```typescript
function mergeConfigConcatArrays(target: Info, source: Info): Info {
  const merged = mergeDeep(target, source)
  if (target.plugin && source.plugin) {
    merged.plugin = Array.from(new Set([...target.plugin, ...source.plugin]))
  }
  if (target.instructions && source.instructions) {
    merged.instructions = Array.from(new Set([...target.instructions, ...source.instructions]))
  }
  return merged
}
```

This design means:
- For scalar fields like `model` or `theme`, higher-priority sources win.
- For object fields like `agent` or `mcp`, keys are deep-merged (so you can override individual agent settings without replacing the whole agent config).
- For `plugin` and `instructions`, values accumulate from all sources (deduplicated).

**Plugin deduplication** is more nuanced. After all sources are merged, plugins are deduplicated by canonical name, with higher-priority sources winning:

```typescript
export function deduplicatePlugins(plugins: string[]): string[] {
  const seenNames = new Set<string>()
  const uniqueSpecifiers: string[] = []

  // Reverse so higher-priority (later) entries come first
  for (const specifier of plugins.toReversed()) {
    const name = getPluginName(specifier)
    if (!seenNames.has(name)) {
      seenNames.add(name)
      uniqueSpecifiers.push(specifier)
    }
  }

  return uniqueSpecifiers.toReversed()
}
```

---

## 6. Loading Agents, Commands, Modes, and Plugins

Beyond JSON configuration, OpenCode loads structured content from `.opencode/` directories using glob patterns and markdown files.

### Agents (`.opencode/agents/*.md`)

Agent files are markdown with YAML frontmatter, parsed with `gray-matter`:

```typescript
const AGENT_GLOB = new Bun.Glob("{agent,agents}/**/*.md")

async function loadAgent(dir: string) {
  const result: Record<string, Agent> = {}
  for await (const item of AGENT_GLOB.scan({ absolute: true, cwd: dir })) {
    const md = await ConfigMarkdown.parse(item)
    const agentName = trim(rel(item, patterns) ?? path.basename(item))
    const config = {
      name: agentName,
      ...md.data,           // frontmatter becomes agent config
      prompt: md.content,   // markdown body becomes the agent prompt
    }
    const parsed = Agent.safeParse(config)
    if (parsed.success) result[config.name] = parsed.data
  }
  return result
}
```

An agent markdown file looks like:

```markdown
---
model: anthropic/claude-sonnet-4-20250514
mode: subagent
description: "An agent for exploration tasks"
---

You are an exploration agent. Your job is to investigate codebases
and understand their architecture before making changes.
```

### Commands (`.opencode/commands/*.md`)

Commands follow the same pattern -- frontmatter for metadata, body for the template:

```typescript
const COMMAND_GLOB = new Bun.Glob("{command,commands}/**/*.md")

async function loadCommand(dir: string) {
  const result: Record<string, Command> = {}
  for await (const item of COMMAND_GLOB.scan({ absolute: true, cwd: dir })) {
    const md = await ConfigMarkdown.parse(item)
    const name = trim(rel(item, patterns) ?? path.basename(item))
    const config = { name, ...md.data, template: md.content.trim() }
    // validate with Command schema
  }
  return result
}
```

### Plugins (`.opencode/plugins/*.{ts,js}`)

Plugins are simply discovered by path and converted to `file://` URLs:

```typescript
const PLUGIN_GLOB = new Bun.Glob("{plugin,plugins}/*.{ts,js}")

async function loadPlugin(dir: string) {
  const plugins: string[] = []
  for await (const item of PLUGIN_GLOB.scan({ absolute: true, cwd: dir })) {
    plugins.push(pathToFileURL(item).href)
  }
  return plugins
}
```

Plugin directories also get `@opencode-ai/plugin` installed as a dependency via Bun:

```typescript
export async function installDependencies(dir: string) {
  const pkg = path.join(dir, "package.json")
  json.dependencies = { ...json.dependencies, "@opencode-ai/plugin": targetVersion }
  await Bun.write(pkg, JSON.stringify(json, null, 2))
  await BunProc.run(["install"], { cwd: dir })
}
```

---

## 7. JSONC Support and Environment Variable Interpolation

OpenCode uses the `jsonc-parser` library to support JSON with Comments (.jsonc files):

```typescript
const errors: JsoncParseError[] = []
const data = parseJsonc(text, errors, { allowTrailingComma: true })
```

Before parsing, the config loader performs two kinds of interpolation:

**Environment variable interpolation** with `{env:VAR_NAME}`:

```typescript
text = text.replace(/\{env:([^}]+)\}/g, (_, varName) => {
  return process.env[varName] || ""
})
```

**File content interpolation** with `{file:path}`:

```typescript
const fileMatches = text.match(/\{file:[^}]+\}/g)
if (fileMatches) {
  for (const match of fileMatches) {
    let filePath = match.replace(/^\{file:/, "").replace(/\}$/, "")
    const resolvedPath = path.isAbsolute(filePath) ? filePath : path.resolve(configDir, filePath)
    const fileContent = await Bun.file(resolvedPath).text()
    text = text.replace(match, () => JSON.stringify(fileContent).slice(1, -1))
  }
}
```

This lets you write configs like:

```jsonc
{
  // API key from environment
  "provider": {
    "anthropic": {
      "options": {
        "apiKey": "{env:ANTHROPIC_API_KEY}"
      }
    }
  },
  // Instructions from a file
  "instructions": ["{file:./AGENTS.md}"]
}
```

---

## 8. The Instance Pattern

The `Instance` module (`packages/opencode/src/project/instance.ts`) is the scoping mechanism that allows OpenCode to manage multiple projects simultaneously. Every piece of project-scoped state goes through `Instance.state()`.

### How Instance Works

`Instance` uses `Context` (an async-local-storage-based context) to store per-directory state:

```typescript
interface Context {
  directory: string
  worktree: string
  project: Project.Info
}

const context = Context.create<Context>("instance")
const cache = new Map<string, Promise<Context>>()
```

`Instance.provide()` creates or retrieves an instance for a directory:

```typescript
async provide<R>(input: { directory: string; init?: () => Promise<any>; fn: () => R }): Promise<R> {
  let existing = cache.get(input.directory)
  if (!existing) {
    existing = iife(async () => {
      const { project, sandbox } = await Project.fromDirectory(input.directory)
      const ctx = { directory: input.directory, worktree: sandbox, project }
      await context.provide(ctx, async () => { await input.init?.() })
      return ctx
    })
    cache.set(input.directory, existing)
  }
  const ctx = await existing
  return context.provide(ctx, async () => input.fn())
}
```

### Instance.state() -- Scoped Lazy State

`Instance.state()` creates a lazily-initialized piece of state that is scoped to the current project instance:

```typescript
state<S>(init: () => S, dispose?: (state: Awaited<S>) => Promise<void>): () => S {
  return State.create(() => Instance.directory, init, dispose)
}
```

The `Config.state` is itself an `Instance.state()`, which means:
- Configuration is loaded lazily, on first access.
- Each project directory gets its own configuration.
- When `Instance.dispose()` is called, all associated state is cleaned up.

This pattern is used throughout OpenCode: `MCP.state`, `LSP.state`, `FileWatcher.state`, `Plugin.state`, etc. They all follow the same `Instance.state(async () => { ... })` pattern.

---

## 9. Bootstrap Sequence

When a command needs a fully-initialized project instance, it calls `bootstrap()`:

```typescript
// src/cli/bootstrap.ts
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

The `InstanceBootstrap` function initializes all subsystems:

```typescript
// src/project/bootstrap.ts
export async function InstanceBootstrap() {
  Log.Default.info("bootstrapping", { directory: Instance.directory })
  await Plugin.init()       // Load and initialize plugins
  Share.init()              // Session sharing
  ShareNext.init()          // Next-gen sharing
  Format.init()             // Code formatters
  await LSP.init()          // Language servers
  FileWatcher.init()        // File change watcher
  File.init()               // File state tracking
  Vcs.init()                // Version control (git)
  Snapshot.init()           // File snapshots for undo
  Truncate.init()           // Output truncation

  Bus.subscribe(Command.Event.Executed, async (payload) => {
    if (payload.properties.name === Command.Default.INIT) {
      await Project.setInitialized(Instance.project.id)
    }
  })
}
```

**The full startup sequence is:**

1. CLI parses arguments and initializes logging.
2. The command handler calls `bootstrap(directory, callback)`.
3. `Instance.provide()` detects the project (git worktree) for the directory.
4. `InstanceBootstrap()` runs, initializing all subsystems.
5. Each subsystem's `init()` accesses `Config.state` as needed (which triggers config loading on first access).
6. Config loading runs through the full precedence chain described in section 4.
7. The callback runs (e.g., starts the TUI or API server).
8. On exit, `Instance.dispose()` cleans up all `Instance.state()` resources.

---

## 10. Enterprise Managed Configuration

The managed config directory is platform-specific and admin-controlled:

```typescript
function getManagedConfigDir(): string {
  switch (process.platform) {
    case "darwin":
      return "/Library/Application Support/opencode"
    case "win32":
      return path.join(process.env.ProgramData || "C:\\ProgramData", "opencode")
    default:
      return "/etc/opencode"
  }
}
```

This directory is loaded last and overrides everything. It is intentionally kept separate from the regular directory scanning to avoid write operations (like plugin dependency installation) that would fail on system directories requiring elevated permissions.

```typescript
// Load managed config files last (highest priority)
if (existsSync(managedConfigDir)) {
  for (const file of ["opencode.jsonc", "opencode.json"]) {
    result = mergeConfigConcatArrays(result, await loadFile(path.join(managedConfigDir, file)))
  }
}
```

---

## 11. Rebuilding This System

If you are building your own coding agent and want to replicate OpenCode's configuration system, here is what you need:

**Core requirements:**
1. A **schema validation library** (Zod works well) to define and validate your config shape.
2. A **JSONC parser** so users can add comments to config files.
3. A **deep merge function** with array-concatenation behavior for specific fields.
4. A **findUp utility** to locate config files by walking up the directory tree.
5. An **async-local-storage context** for scoping config (and all state) to project directories.

**Design decisions to replicate:**
- Define a strict precedence order and document it. Users will need to debug "why is this setting not taking effect?"
- Use `{env:VAR}` interpolation so secrets never appear in config files.
- Support both `.json` and `.jsonc` -- developers overwhelmingly want to comment their configs.
- Make the config object lazily loaded and cached per directory. This avoids re-reading files on every access.
- Provide a way to programmatically update both global and project config (see `Config.updateGlobal()` which carefully preserves JSONC comments using `modify()` from `jsonc-parser`).

**Files to study:**
- `/packages/opencode/src/config/config.ts` -- The full configuration namespace (1476 lines)
- `/packages/opencode/src/config/markdown.ts` -- Markdown+frontmatter parsing for agents and commands
- `/packages/opencode/src/flag/flag.ts` -- Environment variable feature flags
- `/packages/opencode/src/project/instance.ts` -- The Instance scoping system
- `/packages/opencode/src/project/bootstrap.ts` -- Bootstrap sequence
- `/packages/opencode/src/cli/bootstrap.ts` -- CLI bootstrap wrapper
- `/packages/opencode/src/index.ts` -- CLI entry point
