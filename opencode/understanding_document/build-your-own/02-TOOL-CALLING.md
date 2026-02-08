# Step 2: Tool Calling

This step transforms your chatbot into an agent. By defining tools that the LLM can invoke, you give it the ability to read files, write files, run shell commands, and interact with the codebase. The LLM decides when and how to use these tools based on the user's request.

---

## What Tool Calling Is

Tool calling (also called function calling) is a feature of modern LLM APIs where:

1. You send the LLM a list of **tool definitions** (name, description, parameter schema)
2. The LLM can respond with a **tool call** instead of (or in addition to) text
3. Your code **executes** the tool with the arguments the LLM provided
4. You send the **tool result** back to the LLM
5. The LLM continues reasoning with the result

This creates a loop: the LLM thinks, calls a tool, gets results, thinks more, calls another tool, and so on until it has enough information to produce a final text response.

```
User: "What's in the README?"

LLM thinks: I should read the README file.
LLM responds: [tool_call: read({ file_path: "README.md" })]

Your code: executes read("README.md"), returns file contents

LLM thinks: The README contains a project description. Let me summarize it.
LLM responds: "The README describes a web application that..."
```

---

## The Agentic Loop

The key insight is that after executing a tool, you send the result back to the LLM and let it decide what to do next. The loop continues until the LLM produces a response with **no tool calls** (meaning it is done).

```
while true:
    response = LLM.call(messages)

    if response has tool calls:
        for each tool call:
            result = execute_tool(tool_call.name, tool_call.args)
            append tool_result to messages
        continue  // loop again

    if response has text (and no tool calls):
        display text to user
        break  // done
```

This is the same pattern from Step 1's `SessionPrompt.loop()`, now with tool handling added.

---

## Defining Your First Tools

Start with three essential tools: **read** (read a file), **write** (write a file), and **bash** (run a shell command). These three alone are enough for the LLM to accomplish most coding tasks.

### Tool definition pattern

Each tool needs:
- **name**: A short identifier (e.g., "read")
- **description**: What the tool does (this is what the LLM reads to decide when to use it)
- **parameters**: A JSON schema or Zod schema defining the expected arguments
- **execute function**: The code that runs when the tool is called

### Minimal implementation with Vercel AI SDK

```typescript
import { streamText, tool } from "ai"
import { anthropic } from "@ai-sdk/anthropic"
import { z } from "zod"
import * as fs from "fs/promises"
import * as path from "path"
import { execSync } from "child_process"

// -- Tool definitions --

const tools = {
  read: tool({
    description: "Read the contents of a file. Returns the file content with line numbers.",
    parameters: z.object({
      file_path: z.string().describe("The absolute path to the file to read"),
    }),
    async execute({ file_path }) {
      const resolvedPath = path.isAbsolute(file_path)
        ? file_path
        : path.resolve(process.cwd(), file_path)

      const content = await fs.readFile(resolvedPath, "utf-8")
      const lines = content.split("\n")
      const numbered = lines
        .map((line, i) => `${String(i + 1).padStart(4)}| ${line}`)
        .join("\n")

      return { title: file_path, output: numbered, metadata: {} }
    },
  }),

  write: tool({
    description: "Write content to a file. Creates the file if it doesn't exist.",
    parameters: z.object({
      file_path: z.string().describe("The absolute path to the file to write"),
      content: z.string().describe("The content to write to the file"),
    }),
    async execute({ file_path, content }) {
      const resolvedPath = path.isAbsolute(file_path)
        ? file_path
        : path.resolve(process.cwd(), file_path)

      await fs.mkdir(path.dirname(resolvedPath), { recursive: true })
      await fs.writeFile(resolvedPath, content)

      return {
        title: file_path,
        output: `File written successfully (${content.length} bytes)`,
        metadata: {},
      }
    },
  }),

  bash: tool({
    description: "Run a shell command and return its output.",
    parameters: z.object({
      command: z.string().describe("The shell command to execute"),
    }),
    async execute({ command }) {
      try {
        const output = execSync(command, {
          cwd: process.cwd(),
          encoding: "utf-8",
          timeout: 30_000,
        })
        return { title: command, output, metadata: {} }
      } catch (error: any) {
        return {
          title: command,
          output: error.stdout + "\n" + error.stderr,
          metadata: { exit: error.status },
        }
      }
    },
  }),
}

// -- The agentic loop --

const SYSTEM_PROMPT = `You are a coding assistant with access to tools.
Working directory: ${process.cwd()}
You can read files, write files, and run shell commands.
Always read a file before editing it.`

type Message = { role: "user" | "assistant" | "tool"; content: any }
const messages: Message[] = []

async function chat(userMessage: string) {
  messages.push({ role: "user", content: userMessage })

  // The key: maxSteps tells the SDK to automatically handle the
  // tool call loop -- call LLM, execute tools, send results back,
  // repeat until the LLM produces a final text response.
  const result = streamText({
    model: anthropic("claude-sonnet-4-20250514"),
    system: SYSTEM_PROMPT,
    messages,
    tools,
    maxSteps: 25, // Maximum number of LLM round-trips
  })

  let fullResponse = ""
  for await (const chunk of result.fullStream) {
    switch (chunk.type) {
      case "text-delta":
        process.stdout.write(chunk.textDelta)
        fullResponse += chunk.textDelta
        break
      case "tool-call":
        console.log(`\n[Tool: ${chunk.toolName}(${JSON.stringify(chunk.args)})]`)
        break
      case "tool-result":
        console.log(`[Result: ${chunk.result.output.slice(0, 200)}...]`)
        break
    }
  }
  console.log()

  // The SDK automatically appends tool calls and results to the message history
  messages.push({ role: "assistant", content: fullResponse })
}
```

The `maxSteps` parameter is the Vercel AI SDK's built-in support for the agentic loop. When set, the SDK automatically:
1. Detects tool calls in the response
2. Executes the tool's `execute` function
3. Sends the result back to the LLM
4. Repeats until `maxSteps` is reached or the LLM stops calling tools

---

## How OpenCode Defines Tools

OpenCode uses a custom `Tool.define()` pattern that adds initialization, validation, and output truncation on top of the Vercel AI SDK's raw tool definitions.

### The Tool.define() pattern: `packages/opencode/src/tool/tool.ts`

```typescript
// Simplified from packages/opencode/src/tool/tool.ts
export namespace Tool {
  export interface Info<Parameters extends z.ZodType, M extends Metadata> {
    id: string
    init: (ctx?: InitContext) => Promise<{
      description: string
      parameters: Parameters
      execute(
        args: z.infer<Parameters>,
        ctx: Context,
      ): Promise<{
        title: string
        metadata: M
        output: string
      }>
    }>
  }

  export function define<P extends z.ZodType, M extends Metadata>(
    id: string,
    init: Info<P, M>["init"] | Awaited<ReturnType<Info<P, M>["init"]>>,
  ): Info<P, M> {
    return {
      id,
      init: async (initCtx) => {
        const toolInfo = init instanceof Function ? await init(initCtx) : init
        const execute = toolInfo.execute

        // Wrap execute with validation and truncation
        toolInfo.execute = async (args, ctx) => {
          // Validate input against schema
          try {
            toolInfo.parameters.parse(args)
          } catch (error) {
            throw new Error(
              `The ${id} tool was called with invalid arguments: ${error}`
            )
          }

          // Execute the actual tool
          const result = await execute(args, ctx)

          // Truncate output if too large
          const truncated = await Truncate.output(result.output)
          return { ...result, output: truncated.content }
        }

        return toolInfo
      },
    }
  }
}
```

Key design decisions in this pattern:

1. **Lazy initialization via `init()`**: Tools can perform setup work (like loading a WASM parser for bash command parsing) when first used, not at startup. The `init()` function receives an optional context with the current agent info.

2. **Input validation**: Every tool call is validated against its Zod schema before execution. If the LLM provides bad arguments, a clear error message is thrown and sent back to the LLM so it can retry.

3. **Output truncation**: Tool outputs are automatically truncated to prevent context window overflow. OpenCode writes large outputs to a temp file and tells the LLM to read from there instead.

4. **Structured output**: Every tool returns `{ title, output, metadata }`. The `title` is shown in the UI, `output` is sent back to the LLM, and `metadata` contains extra info for the UI (like diff content, exit codes, etc.).

5. **Context object**: Tools receive a `Context` with the session ID, abort signal, message history, and helper functions like `ctx.ask()` for permission checking and `ctx.metadata()` for streaming status updates to the UI.

### The Read tool: `packages/opencode/src/tool/read.ts`

```typescript
// Simplified from packages/opencode/src/tool/read.ts
export const ReadTool = Tool.define("read", {
  description: DESCRIPTION,  // Loaded from read.txt
  parameters: z.object({
    filePath: z.string().describe("The path to the file to read"),
    offset: z.coerce.number().optional()
      .describe("Line number to start from (0-based)"),
    limit: z.coerce.number().optional()
      .describe("Number of lines to read (defaults to 2000)"),
  }),
  async execute(params, ctx) {
    // Resolve relative paths
    let filepath = params.filePath
    if (!path.isAbsolute(filepath)) {
      filepath = path.resolve(Instance.directory, filepath)
    }

    // Permission check
    await ctx.ask({
      permission: "read",
      patterns: [filepath],
      always: ["*"],
      metadata: {},
    })

    // Check file exists, suggest alternatives if not
    const file = Bun.file(filepath)
    if (!(await file.exists())) {
      throw new Error(`File not found: ${filepath}`)
    }

    // Read with pagination
    const limit = params.limit ?? 2000
    const offset = params.offset || 0
    const lines = await file.text().then((t) => t.split("\n"))
    const content = lines
      .slice(offset, offset + limit)
      .map((line, i) => `${(i + offset + 1).toString().padStart(5, "0")}| ${line}`)

    // Track that this file was read (for edit safety -- Step 4)
    FileTime.read(ctx.sessionID, filepath)

    return {
      title: path.relative(Instance.worktree, filepath),
      output: content.join("\n"),
      metadata: { truncated: lines.length > offset + limit },
    }
  },
})
```

Notable features beyond the minimal version:
- **Line numbers in output**: Helps the LLM reference specific lines when editing
- **Pagination**: Large files are read in chunks to avoid overwhelming the context window
- **File suggestions**: If the file is not found, it checks the directory for similar names
- **Binary detection**: Refuses to read binary files (checks for null bytes and non-printable character ratio)
- **Image/PDF handling**: Returns images as base64 attachments for multimodal models
- **FileTime tracking**: Records when the file was last read, used by the edit tool to prevent stale edits (Step 4)

### The Bash tool: `packages/opencode/src/tool/bash.ts`

The bash tool is more complex than you might expect because it needs to handle:

```typescript
// Simplified from packages/opencode/src/tool/bash.ts
export const BashTool = Tool.define("bash", async () => {
  return {
    description: DESCRIPTION,
    parameters: z.object({
      command: z.string().describe("The command to execute"),
      timeout: z.number().optional()
        .describe("Timeout in milliseconds"),
      description: z.string()
        .describe("What this command does in 5-10 words"),
    }),
    async execute(params, ctx) {
      // Permission check (parses the command to determine patterns)
      await ctx.ask({
        permission: "bash",
        patterns: [params.command],
        always: [...],
        metadata: {},
      })

      // Spawn the process
      const proc = spawn(params.command, {
        shell: true,
        cwd: Instance.directory,
        stdio: ["ignore", "pipe", "pipe"],
      })

      let output = ""

      // Stream output to UI in real time
      proc.stdout.on("data", (chunk) => {
        output += chunk.toString()
        ctx.metadata({ metadata: { output, description: params.description } })
      })
      proc.stderr.on("data", (chunk) => {
        output += chunk.toString()
        ctx.metadata({ metadata: { output, description: params.description } })
      })

      // Handle timeout and abort
      const timer = setTimeout(() => proc.kill(), params.timeout ?? 120_000)
      ctx.abort.addEventListener("abort", () => proc.kill())

      await new Promise((resolve) => proc.once("exit", resolve))
      clearTimeout(timer)

      return {
        title: params.description,
        output,
        metadata: { exit: proc.exitCode, output, description: params.description },
      }
    },
  }
})
```

Notable features:
- **Real-time output streaming**: Uses `ctx.metadata()` to send intermediate output to the UI while the command is running, so the user can see progress
- **Command parsing**: Uses tree-sitter to parse the bash command and extract the executable name for permission checking
- **Timeout handling**: Commands that run too long are killed, and the partial output is returned
- **Abort support**: If the user cancels the operation, the process is killed via the abort signal
- **Description field**: The LLM is asked to describe what the command does, which is shown in the UI

### The Tool Registry: `packages/opencode/src/tool/registry.ts`

Tools are registered centrally and resolved based on the current model and agent:

```typescript
// Simplified from packages/opencode/src/tool/registry.ts
export namespace ToolRegistry {
  async function all(): Promise<Tool.Info[]> {
    const custom = await loadCustomTools()  // From config directories
    return [
      InvalidTool,   // Catches mis-spelled tool names
      BashTool,
      ReadTool,
      GlobTool,
      GrepTool,
      EditTool,
      WriteTool,
      TaskTool,      // Sub-agent spawning
      WebFetchTool,
      TodoWriteTool,
      WebSearchTool,
      SkillTool,
      ...custom,
    ]
  }

  export async function tools(model, agent?) {
    const allTools = await all()
    return Promise.all(
      allTools
        .filter((t) => {
          // Some tools are model-specific (e.g., apply_patch for GPT-5)
          // Some tools require feature flags
          return true
        })
        .map(async (t) => ({
          id: t.id,
          ...(await t.init({ agent })),
        }))
    )
  }
}
```

The registry supports:
- **Custom tools**: Users can place `.ts` or `.js` files in a `tools/` directory in their config, and they are automatically loaded
- **Plugin tools**: Plugins can register tools via the plugin system
- **Model-specific filtering**: Some tools are only available for certain models (e.g., `apply_patch` for GPT-5, `edit`/`write` for everything else)
- **Agent-specific initialization**: Tools receive the current agent info during `init()`, allowing them to adapt their behavior

---

## How Tools Connect to streamText()

In OpenCode, the resolved tools are passed to `streamText()` in `packages/opencode/src/session/llm.ts`:

```typescript
// From packages/opencode/src/session/prompt.ts (resolveTools)
const tools: Record<string, AITool> = {}

for (const item of await ToolRegistry.tools(model, agent)) {
  tools[item.id] = tool({
    description: item.description,
    inputSchema: jsonSchema(z.toJSONSchema(item.parameters)),
    async execute(args, options) {
      return await item.execute(args, context(args, options))
    },
  })
}

// These tools are then passed to LLM.stream() -> streamText()
```

The `tool()` function from the AI SDK wraps each tool definition with the schema format that `streamText()` expects. The `jsonSchema()` helper converts a Zod-derived JSON schema into the AI SDK's schema format.

---

## The Invalid Tool Pattern

OpenCode includes a clever `InvalidTool` that catches when the LLM tries to call a tool name that does not exist (usually a misspelling):

```typescript
// From packages/opencode/src/tool/invalid.ts (conceptual)
export const InvalidTool = Tool.define("invalid", {
  description: "This tool is called when an invalid tool name is used",
  parameters: z.object({
    tool: z.string(),
    error: z.string(),
  }),
  async execute(args) {
    throw new Error(`Tool "${args.tool}" does not exist. ${args.error}`)
  },
})
```

In `LLM.stream()`, there is also `experimental_repairToolCall` which attempts to fix common mistakes:

```typescript
async experimental_repairToolCall(failed) {
  // Try lowercase version (LLMs sometimes capitalize tool names)
  const lower = failed.toolCall.toolName.toLowerCase()
  if (lower !== failed.toolCall.toolName && tools[lower]) {
    return { ...failed.toolCall, toolName: lower }
  }
  // Otherwise route to the invalid tool
  return {
    ...failed.toolCall,
    toolName: "invalid",
    input: JSON.stringify({
      tool: failed.toolCall.toolName,
      error: failed.error.message,
    }),
  }
}
```

This is a production pattern worth implementing: instead of crashing on bad tool names, give the LLM an error message so it can self-correct.

---

## Tool Description Quality Matters

The tool description is the primary way the LLM decides when and how to use a tool. OpenCode loads descriptions from separate `.txt` files (e.g., `read.txt`, `bash.txt`, `edit.txt`) so they can be long and detailed without cluttering the code.

A good tool description should include:
1. What the tool does
2. When to use it (and when not to)
3. Parameter constraints (e.g., "file_path must be absolute")
4. Output format (so the LLM knows what to expect)
5. Common patterns (e.g., "always read a file before editing it")

The description is part of the system prompt -- it consumes tokens. There is a trade-off between detail (better tool use) and brevity (more room for conversation context).

---

## Exercises

1. **Add a glob tool**: Create a tool that finds files matching a glob pattern. Use `fs.glob()` or a library like `glob`.

2. **Add a grep tool**: Create a tool that searches file contents using ripgrep or a regex scan.

3. **Implement manual tool execution**: Instead of using `maxSteps`, write the agentic loop yourself. After `streamText()` returns, check if the finish reason is `"tool-calls"`, execute the tools, append results to messages, and call `streamText()` again.

4. **Add tool output to conversation display**: Print tool names, arguments, and results to the terminal as they execute, so the user can follow what the agent is doing.

---

## Next Step

With tools working, the next step is to handle streaming properly -- displaying tokens as they arrive, handling concurrent tool calls, and managing the different types of stream events.

Continue to [Step 3: Streaming](./03-STREAMING.md).
