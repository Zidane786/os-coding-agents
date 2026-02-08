# 05 - The Tool System

## Overview

Tools are how the LLM interacts with the outside world. When the LLM decides it needs to read a file, run a command, or search the codebase, it emits a tool call. OpenCode's tool system defines how those tools are created, registered, resolved, executed, and how their output flows back to the LLM. This document covers the full lifecycle of a tool, from definition to result.

---

## Tool Definition

Every tool in OpenCode is created using `Tool.define()`. This function takes a tool ID and an initializer, and returns a `Tool.Info` object.

```
Source: packages/opencode/src/tool/tool.ts
```

```typescript
export function define<Parameters extends z.ZodType, Result extends Metadata>(
  id: string,
  init: Info<Parameters, Result>["init"] | Awaited<ReturnType<Info<Parameters, Result>["init"]>>,
): Info<Parameters, Result> {
  return {
    id,
    init: async (initCtx) => {
      const toolInfo = init instanceof Function ? await init(initCtx) : init
      const execute = toolInfo.execute
      toolInfo.execute = async (args, ctx) => {
        try {
          toolInfo.parameters.parse(args)
        } catch (error) {
          if (error instanceof z.ZodError && toolInfo.formatValidationError) {
            throw new Error(toolInfo.formatValidationError(error), { cause: error })
          }
          throw new Error(
            `The ${id} tool was called with invalid arguments: ${error}.\n` +
            `Please rewrite the input so it satisfies the expected schema.`,
            { cause: error },
          )
        }
        const result = await execute(args, ctx)
        // Automatic truncation (unless the tool already handled it)
        if (result.metadata.truncated !== undefined) {
          return result
        }
        const truncated = await Truncate.output(result.output, {}, initCtx?.agent)
        return {
          ...result,
          output: truncated.content,
          metadata: {
            ...result.metadata,
            truncated: truncated.truncated,
            ...(truncated.truncated && { outputPath: truncated.outputPath }),
          },
        }
      }
      return toolInfo
    },
  }
}
```

`Tool.define()` wraps the raw execute function with two behaviors:

1. **Input validation**: Before executing, it parses the arguments through the Zod schema. If validation fails, a helpful error message is returned to the LLM telling it to fix the input.
2. **Automatic output truncation**: After executing, if the output is too large, it is truncated and the full content is saved to a temporary file. More on this below.

### Anatomy of a Tool

A tool has four parts:

| Component | Type | Purpose |
|-----------|------|---------|
| `id` | `string` | Unique identifier (e.g., `"edit"`, `"bash"`, `"grep"`) |
| `description` | `string` | Loaded from a `.txt` file, tells the LLM when and how to use the tool |
| `parameters` | `z.ZodType` | A Zod schema defining the tool's input |
| `execute` | `function` | The actual implementation |

Here is a concrete example -- the Edit tool's definition:

```typescript
// packages/opencode/src/tool/edit.ts
export const EditTool = Tool.define("edit", {
  description: DESCRIPTION,     // loaded from edit.txt
  parameters: z.object({
    filePath: z.string().describe("The absolute path to the file to modify"),
    oldString: z.string().describe("The text to replace"),
    newString: z.string().describe("The text to replace it with (must be different from oldString)"),
    replaceAll: z.boolean().optional().describe("Replace all occurrences of oldString (default false)"),
  }),
  async execute(params, ctx) {
    // ... implementation
    return {
      title: `${path.relative(Instance.worktree, filePath)}`,
      metadata: { diagnostics, diff, filediff },
      output: "Edit applied successfully.",
    }
  },
})
```

### Tool Descriptions

Tool descriptions are stored in separate `.txt` files (e.g., `edit.txt`, `bash.txt`, `task.txt`). This keeps the LLM-facing documentation separate from the code and makes it easy to iterate on prompt engineering without touching TypeScript.

Some tools have dynamic descriptions. For example, the `task` tool generates its description at init time based on which agents are available:

```typescript
// packages/opencode/src/tool/task.ts
export const TaskTool = Tool.define("task", async (ctx) => {
  const agents = await Agent.list().then((x) => x.filter((a) => a.mode !== "primary"))
  const description = DESCRIPTION.replace(
    "{agents}",
    accessibleAgents
      .map((a) => `- ${a.name}: ${a.description ?? "..."}`)
      .join("\n"),
  )
  return { description, parameters, execute: /* ... */ }
})
```

---

## Tool Context

Every tool receives a `ctx` object when it executes. This context provides access to the session, abort signal, and communication channels.

```typescript
export type Context<M extends Metadata = Metadata> = {
  sessionID: string           // The current session
  messageID: string           // The assistant message this tool call belongs to
  agent: string               // The name of the active agent
  abort: AbortSignal          // Fires when the user cancels
  callID?: string             // Unique ID for this specific tool invocation
  extra?: { [key: string]: any }  // Ad-hoc data (model info, bypass flags, etc.)
  messages: MessageV2.WithParts[] // Full conversation history
  metadata(input: {           // Update the tool's live metadata (shown in UI)
    title?: string
    metadata?: M
  }): void
  ask(input: Omit<PermissionNext.Request, "id" | "sessionID" | "tool">): Promise<void>
                              // Request permission from the user
}
```

### The `ask()` Function

The most important part of the context is `ask()`. Tools use this to request permission before performing sensitive operations:

```typescript
// Inside EditTool.execute():
await ctx.ask({
  permission: "edit",
  patterns: [path.relative(Instance.worktree, filePath)],
  always: ["*"],
  metadata: {
    filepath: filePath,
    diff,
  },
})
```

When `ask()` is called, the permission system evaluates the request against the agent's ruleset and the session's permissions. If the action is allowed, `ask()` resolves immediately. If it requires user approval, it pauses execution and shows a prompt in the UI. If denied, it throws a `PermissionNext.RejectedError`, which the processor catches and records as a tool error.

### The `metadata()` Callback

Tools can update their UI display while running. For example, the bash tool streams its output in real-time:

```typescript
ctx.metadata({
  metadata: {
    output: currentOutput,
    description: "",
  },
})
```

This updates the tool part's metadata, which the UI uses to show live progress.

---

## Tool Output

Every tool must return an object with this shape:

```typescript
{
  title: string                        // Short display title (e.g., "src/app.ts")
  metadata: { [key: string]: any }     // Structured data for the UI
  output: string                       // Text output sent back to the LLM
  attachments?: MessageV2.FilePart[]   // Optional file attachments (images, etc.)
}
```

The `output` string is what the LLM sees. The `metadata` is what the UI uses to render rich displays (diffs, file lists, etc.). They can contain different information.

---

## Output Truncation

LLM context windows are finite. A single `grep` result or command output could be hundreds of thousands of lines. The truncation system prevents this from consuming the entire context.

```
Source: packages/opencode/src/tool/truncation.ts
```

```typescript
export async function output(text: string, options: Options = {}, agent?: Agent.Info): Promise<Result> {
  const maxLines = options.maxLines ?? MAX_LINES    // default: 2000
  const maxBytes = options.maxBytes ?? MAX_BYTES    // default: 50 KB
  const lines = text.split("\n")
  const totalBytes = Buffer.byteLength(text, "utf-8")

  if (lines.length <= maxLines && totalBytes <= maxBytes) {
    return { content: text, truncated: false }
  }

  // Truncate and save full output to temp file
  const id = Identifier.ascending("tool")
  const filepath = path.join(DIR, id)
  await Bun.write(Bun.file(filepath), text)

  const hint = hasTaskTool(agent)
    ? `...truncated. Full output saved to: ${filepath}\n` +
      `Use the Task tool to have explore agent process this file...`
    : `...truncated. Full output saved to: ${filepath}\n` +
      `Use Grep to search the full content or Read with offset/limit...`

  return { content: message, truncated: true, outputPath: filepath }
}
```

Key details:

- **Limits**: 2,000 lines or 50 KB, whichever is hit first.
- **Direction**: By default, the head (first N lines) is kept. Some tools use `"tail"` direction.
- **Full output saved**: The complete output is always written to a temporary file under the data directory.
- **Smart hints**: The truncation message adapts based on the agent's capabilities. If the agent has access to the `task` tool, it suggests delegating to a subagent. Otherwise, it suggests using Grep/Read.
- **Cleanup**: Truncated output files older than 7 days are automatically deleted by a scheduled task.

---

## The Tool Registry

The registry is the central catalog of all available tools. It assembles built-in tools, custom tools, and plugin tools.

```
Source: packages/opencode/src/tool/registry.ts
```

```typescript
async function all(): Promise<Tool.Info[]> {
  const custom = await state().then((x) => x.custom)
  const config = await Config.get()

  return [
    InvalidTool,
    QuestionTool,
    BashTool,
    ReadTool,
    GlobTool,
    GrepTool,
    EditTool,
    WriteTool,
    TaskTool,
    WebFetchTool,
    TodoWriteTool,
    WebSearchTool,
    CodeSearchTool,
    SkillTool,
    ApplyPatchTool,
    ...(Flag.OPENCODE_EXPERIMENTAL_LSP_TOOL ? [LspTool] : []),
    ...(config.experimental?.batch_tool === true ? [BatchTool] : []),
    ...custom,
  ]
}
```

### Built-in Tools

Here is the full catalog of built-in tools and what they do:

| Tool | Purpose |
|------|---------|
| `bash` | Execute shell commands |
| `read` | Read file contents (with optional offset/limit for large files) |
| `edit` | Replace text in files using fuzzy matching (see document 06) |
| `write` | Create new files or overwrite existing ones |
| `glob` | Find files by pattern (e.g., `**/*.ts`) |
| `grep` | Search file contents with regex |
| `task` | Spawn a subagent (explore, general, or custom) in a child session |
| `webfetch` | Fetch and process web pages |
| `websearch` | Search the web (requires specific providers or flags) |
| `codesearch` | Semantic code search (requires specific providers or flags) |
| `question` | Ask the user a question and wait for their response |
| `todowrite` | Write/update structured TODO items |
| `skill` | Execute predefined skill commands |
| `apply_patch` | Apply unified diffs (used with GPT models instead of edit/write) |
| `lsp` | Language Server Protocol operations (experimental) |
| `batch` | Execute multiple tool calls in parallel (experimental) |
| `plan_exit` / `plan_enter` | Transition between plan and build modes (experimental) |
| `invalid` | Catch-all for malformed tool calls (used by tool call repair) |

### The `invalid` Tool

When the LLM emits a tool call with an unrecognized name, the AI SDK's `experimental_repairToolCall` callback tries to fix it. First, it checks if the name is just a case mismatch (e.g., `Edit` instead of `edit`). If not, it redirects to the `invalid` tool:

```typescript
async experimental_repairToolCall(failed) {
  const lower = failed.toolCall.toolName.toLowerCase()
  if (lower !== failed.toolCall.toolName && tools[lower]) {
    return { ...failed.toolCall, toolName: lower }
  }
  return {
    ...failed.toolCall,
    input: JSON.stringify({
      tool: failed.toolCall.toolName,
      error: failed.error.message,
    }),
    toolName: "invalid",
  }
}
```

The `invalid` tool returns an error message telling the LLM what went wrong, so it can retry with the correct tool name.

### Custom Tools

Users can create custom tools by placing `.ts` or `.js` files in `tool/` or `tools/` directories within any OpenCode config directory:

```typescript
const glob = new Bun.Glob("{tool,tools}/*.{js,ts}")
const matches = await Config.directories().then((dirs) =>
  dirs.flatMap((dir) => [
    ...glob.scanSync({ cwd: dir, absolute: true, followSymlinks: true, dot: true }),
  ]),
)
for (const match of matches) {
  const namespace = path.basename(match, path.extname(match))
  const mod = await import(match)
  for (const [id, def] of Object.entries(mod)) {
    custom.push(fromPlugin(id === "default" ? namespace : `${namespace}_${id}`, def))
  }
}
```

Custom tools are wrapped using `fromPlugin()`, which adapts the `ToolDefinition` interface (from `@opencode-ai/plugin`) to the internal `Tool.Info` interface. The naming convention is: if the export is named `default`, the tool ID is the filename; otherwise it is `filename_exportName`.

### Plugin Tools

Plugins can also provide tools. They use the same `ToolDefinition` interface as custom tools:

```typescript
const plugins = await Plugin.list()
for (const plugin of plugins) {
  for (const [id, def] of Object.entries(plugin.tool ?? {})) {
    custom.push(fromPlugin(id, def))
  }
}
```

### MCP Tools

MCP (Model Context Protocol) tools come from external MCP servers. They are resolved separately and added to the tool set alongside built-in and custom tools:

```typescript
// In resolveTools() within prompt.ts:
for (const [key, item] of Object.entries(await MCP.tools())) {
  // Wrap execute to add permission checks and plugin hooks
  item.execute = async (args, opts) => {
    const ctx = context(args, opts)
    await ctx.ask({
      permission: key,
      metadata: {},
      patterns: ["*"],
      always: ["*"],
    })
    const result = await execute(args, opts)
    // Convert MCP content types to OpenCode format
    // ...
  }
  tools[key] = item
}
```

MCP tools always require permission (they call `ctx.ask()` before executing) because they run external code that OpenCode does not control.

---

## Tool Resolution Pipeline

Not every tool is available to every agent in every situation. Here is the resolution pipeline:

```
ToolRegistry.all()
      |
      v
ToolRegistry.tools(model, agent)        Filter by model capabilities
      |                                  (e.g., apply_patch for GPT models)
      v
resolveTools() in prompt.ts              Wrap in AI SDK format,
      |                                  add permission/plugin hooks
      v
+ MCP.tools()                           Add MCP tools
      |
      v
LLM.resolveTools()                      Remove tools disabled by
      |                                  agent permissions
      v
Final tool set passed to streamText()
```

### Model-Specific Filtering

Some tools are swapped based on the model. For example, certain GPT models use `apply_patch` instead of `edit` and `write`:

```typescript
const usePatch =
  model.modelID.includes("gpt-") &&
  !model.modelID.includes("oss") &&
  !model.modelID.includes("gpt-4")
if (t.id === "apply_patch") return usePatch
if (t.id === "edit" || t.id === "write") return !usePatch
```

### Permission-Based Filtering

The `LLM.resolveTools()` function removes tools that the agent's permission ruleset explicitly denies:

```typescript
async function resolveTools(input: Pick<StreamInput, "tools" | "agent" | "user">) {
  const disabled = PermissionNext.disabled(Object.keys(input.tools), input.agent.permission)
  for (const tool of Object.keys(input.tools)) {
    if (input.user.tools?.[tool] === false || disabled.has(tool)) {
      delete input.tools[tool]
    }
  }
  return input.tools
}
```

For example, the `explore` agent has `"*": "deny"` in its permissions, with explicit allows only for read-only tools like `grep`, `glob`, `read`, and `bash`. So `edit`, `write`, `task`, and other mutating tools are removed from its tool set entirely -- the LLM never even sees them.

---

## Plugin Hooks

Every tool execution fires plugin hooks before and after:

```typescript
await Plugin.trigger("tool.execute.before", {
  tool: item.id,
  sessionID: ctx.sessionID,
  callID: ctx.callID,
}, { args })

const result = await item.execute(args, ctx)

await Plugin.trigger("tool.execute.after", {
  tool: item.id,
  sessionID: ctx.sessionID,
  callID: ctx.callID,
}, result)
```

This allows plugins to:
- Log or audit tool usage
- Modify tool arguments before execution
- Post-process tool results
- Implement custom authorization logic

---

## Tool State Machine

Each tool call goes through a state machine tracked in its `MessageV2.ToolPart`:

```
           +----------+
           | pending  |     Created when tool-input-start arrives
           +----+-----+
                |
                v
           +----------+
           | running  |     Updated when tool-call arrives (execution starts)
           +----+-----+
                |
          +-----+-----+
          |           |
          v           v
   +----------+  +----------+
   | completed|  |  error   |
   +----------+  +----------+
```

Each state carries different data:

- **pending**: `{ status: "pending", input: {}, raw: "" }`
- **running**: `{ status: "running", input: { ... }, time: { start } }`
- **completed**: `{ status: "completed", input, output, metadata, title, time: { start, end }, attachments? }`
- **error**: `{ status: "error", input, error: "...", time: { start, end } }`

The UI uses this state machine to show appropriate visuals: a spinner for running, a checkmark for completed, a red X for error.

---

## Summary of Key Source Files

| File | Purpose |
|------|---------|
| `packages/opencode/src/tool/tool.ts` | `Tool.define()`, `Tool.Context` type, validation and truncation wrapper |
| `packages/opencode/src/tool/registry.ts` | `ToolRegistry` -- assembles built-in, custom, and plugin tools |
| `packages/opencode/src/tool/truncation.ts` | `Truncate.output()` -- truncates large outputs, saves full content |
| `packages/opencode/src/tool/edit.ts` | Edit tool implementation and fuzzy matching replacers |
| `packages/opencode/src/tool/bash.ts` | Shell command execution |
| `packages/opencode/src/tool/task.ts` | Subagent spawning |
| `packages/opencode/src/tool/read.ts` | File reading with offset/limit support |
| `packages/opencode/src/tool/invalid.ts` | Catch-all for malformed tool calls |
| `packages/opencode/src/session/prompt.ts` | `resolveTools()` -- wraps tools for AI SDK, adds MCP tools |
| `packages/opencode/src/session/llm.ts` | `LLM.resolveTools()` -- permission-based filtering |
