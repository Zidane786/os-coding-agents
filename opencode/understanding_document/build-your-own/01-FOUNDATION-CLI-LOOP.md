# Step 1: Foundation -- The CLI Loop

This step builds the most fundamental piece of an agentic coding CLI: the loop that reads user input, sends it to an LLM, and displays the response. Everything else in the system is built on top of this loop.

---

## What You Will Build

```
+--------+     +------------+     +----------+
|  User  | --> | Your CLI   | --> | LLM API  |
| (stdin)|     | (TypeScript|     | (Claude, |
|        | <-- |  process)  | <-- |  GPT...) |
+--------+     +------------+     +----------+
     ^                                  |
     |     display response             |
     +----------------------------------+

     ... then wait for next input and repeat
```

By the end of this step, you will have a working CLI that:
1. Reads a line of text from the user
2. Sends it to an LLM with a system prompt
3. Displays the LLM's response
4. Loops back to step 1

---

## Minimal Implementation

### Install dependencies

```bash
# Using Bun (OpenCode's runtime)
bun init
bun add ai @ai-sdk/anthropic zod readline

# Or using npm/Node
npm init -y
npm install ai @ai-sdk/anthropic zod readline
```

### The basic loop

```typescript
// index.ts
import { streamText } from "ai"
import { anthropic } from "@ai-sdk/anthropic"
import * as readline from "readline"

// -- 1. System prompt --
const SYSTEM_PROMPT = `You are a coding assistant. You help the user with programming tasks.
You are running in a CLI environment. The working directory is ${process.cwd()}.
Today's date is ${new Date().toDateString()}.`

// -- 2. Conversation history --
type Message = { role: "user" | "assistant"; content: string }
const messages: Message[] = []

// -- 3. The LLM call --
async function chat(userMessage: string): Promise<string> {
  messages.push({ role: "user", content: userMessage })

  const result = streamText({
    model: anthropic("claude-sonnet-4-20250514"),
    system: SYSTEM_PROMPT,
    messages,
  })

  let fullResponse = ""
  for await (const chunk of result.textStream) {
    process.stdout.write(chunk)
    fullResponse += chunk
  }
  process.stdout.write("\n")

  messages.push({ role: "assistant", content: fullResponse })
  return fullResponse
}

// -- 4. The input loop --
const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
})

function prompt() {
  rl.question("> ", async (input) => {
    if (input.trim() === "") return prompt()
    if (input.trim() === "/quit") {
      rl.close()
      return
    }
    await chat(input)
    prompt()
  })
}

console.log("Coding assistant ready. Type /quit to exit.\n")
prompt()
```

Run it:

```bash
ANTHROPIC_API_KEY=sk-... bun run index.ts
```

That is a working agentic coding CLI in about 40 lines. It does not have tools yet (Step 2), but it establishes the core loop.

---

## How OpenCode Structures This

OpenCode is far more complex than the minimal example above, but the same core pattern exists. Here is how the pieces map:

### Entry point: `packages/opencode/src/index.ts`

OpenCode uses **yargs** for CLI argument parsing. The entry point sets up commands like `run`, `serve`, `auth`, etc. The `run` command is the one that sends a message and displays the response (similar to our simple loop but non-interactive -- it runs once and exits).

```typescript
// Simplified from packages/opencode/src/index.ts
const cli = yargs(hideBin(process.argv))
  .scriptName("opencode")
  .command(RunCommand)    // "opencode run <message>"
  .command(ServeCommand)  // "opencode" (starts TUI server)
  // ... other commands
```

The interactive TUI loop lives in the app package (`packages/app/`), but the non-interactive `run` command in `packages/opencode/src/cli/cmd/run.ts` is closer to what we are building.

### System prompt: `packages/opencode/src/session/system.ts`

OpenCode constructs the system prompt from multiple sources:

```typescript
// Simplified from packages/opencode/src/session/system.ts
export namespace SystemPrompt {
  // Different base prompts per provider family
  export function provider(model: Provider.Model) {
    if (model.api.id.includes("claude")) return [PROMPT_ANTHROPIC]
    if (model.api.id.includes("gpt-"))   return [PROMPT_BEAST]
    if (model.api.id.includes("gemini")) return [PROMPT_GEMINI]
    return [PROMPT_ANTHROPIC_WITHOUT_TODO]
  }

  // Environment info appended to every prompt
  export async function environment(model: Provider.Model) {
    return [`You are powered by ${model.api.id}.
Here is some useful information about the environment:
<env>
  Working directory: ${Instance.directory}
  Is directory a git repo: ${project.vcs === "git" ? "yes" : "no"}
  Platform: ${process.platform}
  Today's date: ${new Date().toDateString()}
</env>`]
  }
}
```

Key design pattern: **the system prompt is assembled from parts**, not a single string. This allows:
- Provider-specific prompts (Claude gets a different prompt than GPT)
- Dynamic environment info (working directory, date, git status)
- Plugin hooks that can modify the prompt
- Caching optimization (the static part is separated from the dynamic part so LLM providers can cache the static prefix)

### The LLM call: `packages/opencode/src/session/llm.ts`

The actual `streamText()` call lives in `LLM.stream()`. Here is the core of it, stripped of the surrounding infrastructure:

```typescript
// Simplified from packages/opencode/src/session/llm.ts
export namespace LLM {
  export async function stream(input: StreamInput) {
    // 1. Get the language model instance from the provider
    const language = await Provider.getLanguage(input.model)

    // 2. Assemble the system prompt
    const system = [
      ...(input.agent.prompt
        ? [input.agent.prompt]
        : SystemPrompt.provider(input.model)),
      ...input.system,
    ]

    // 3. Resolve which tools are available
    const tools = await resolveTools(input)

    // 4. Call streamText with everything
    return streamText({
      model: wrapLanguageModel({ model: language, middleware: [...] }),
      messages: [
        ...system.map((x) => ({ role: "system", content: x })),
        ...input.messages,
      ],
      tools,
      temperature: params.temperature,
      maxOutputTokens: 32_000,
      abortSignal: input.abort,
    })
  }
}
```

The key parameters to `streamText()`:

| Parameter | Purpose |
|-----------|---------|
| `model` | A `LanguageModelV2` instance from a provider SDK |
| `messages` | The full conversation history (system + user + assistant messages) |
| `tools` | Tool definitions the LLM can invoke (Step 2) |
| `temperature` | Randomness control (0 = deterministic, 1 = creative) |
| `maxOutputTokens` | Upper bound on response length |
| `abortSignal` | Allows canceling the stream mid-response |

### The conversation loop: `packages/opencode/src/session/prompt.ts`

The `SessionPrompt.loop()` function is the heart of the system. It implements the agentic loop:

```typescript
// Simplified from packages/opencode/src/session/prompt.ts
export const loop = async (sessionID) => {
  let step = 0
  while (true) {
    step++
    // 1. Load conversation history
    const msgs = await MessageV2.stream(sessionID)

    // 2. Find the last user and assistant messages
    const lastUser = /* ... find last user message ... */
    const lastAssistant = /* ... find last assistant message ... */

    // 3. If the assistant finished (no pending tool calls), exit
    if (lastAssistant?.finish &&
        !["tool-calls", "unknown"].includes(lastAssistant.finish)) {
      break
    }

    // 4. Create a new assistant message
    const processor = SessionProcessor.create({ ... })

    // 5. Call the LLM and process the stream
    const result = await processor.process({
      user: lastUser,
      messages: MessageV2.toModelMessages(msgs, model),
      tools: resolvedTools,
      model,
      system: [...environmentPrompt, ...instructionPrompt],
      ...
    })

    // 6. Check the result
    if (result === "stop") break     // LLM is done or error occurred
    if (result === "compact") { ... } // Context window overflow
    continue                          // LLM made tool calls, loop again
  }
}
```

This is the agentic loop pattern: keep calling the LLM until it produces a final response with no tool calls. Each iteration:

1. Loads the full message history (including any tool results from the previous iteration)
2. Checks if the LLM is done (finish reason is not "tool-calls")
3. Sends the history to the LLM
4. Processes the response (which may include tool calls)
5. If tools were called, their results are appended to history and we loop again

---

## Message Format

OpenCode uses a structured message format defined in `packages/opencode/src/session/message-v2.ts`. Messages have a base `Info` type plus typed `Part`s:

```
Message (Info)
  role: "user" | "assistant"
  sessionID: string
  time: { created, completed? }

  Parts:
    TextPart     -- { type: "text", text: string }
    ReasoningPart -- { type: "reasoning", text: string }  (thinking tokens)
    ToolPart     -- { type: "tool", tool: string, state: { status, input, output } }
    FilePart     -- { type: "file", url: string, mime: string }
    PatchPart    -- { type: "patch", hash: string, files: string[] }
```

For your minimal implementation, a simple `{ role, content }` array is fine. You will want structured messages when you add tool calling (Step 2) because tool calls and results need to be tracked separately from text.

The Vercel AI SDK uses its own `ModelMessage` type internally, which maps to the provider's native format. OpenCode converts between its internal `MessageV2` format and `ModelMessage` using `MessageV2.toModelMessages()`.

---

## Design Decisions at This Stage

### Single-turn vs. multi-turn

The minimal example above maintains conversation history across turns. This is essential for a coding assistant -- the LLM needs context about what files it has seen and what changes it has made. Without history, every message is independent and the LLM cannot build on previous work.

### Streaming vs. waiting

The example uses streaming (`result.textStream`) to display tokens as they arrive. This is strongly recommended for UX -- users want to see the response forming, not wait 10-30 seconds for a complete response. Streaming is covered in depth in [Step 3](./03-STREAMING.md).

### System prompt design

The system prompt is the most important piece of prompt engineering in the entire system. A good system prompt for a coding agent should include:

1. **Role definition**: "You are a coding assistant"
2. **Environment context**: working directory, OS, date, git status
3. **Tool instructions**: how to use each tool correctly (added in Step 2)
4. **Behavioral guidelines**: when to ask for clarification, how to handle errors
5. **Output format**: how to structure responses (e.g., show diffs, explain changes)

OpenCode maintains different base prompts for different model families because models respond differently to the same instructions. Claude, GPT, and Gemini each have their own prompt in `packages/opencode/src/session/prompt/`.

---

## Exercises

1. **Swap providers**: Change the model from Anthropic to OpenAI. Install `@ai-sdk/openai` and use `openai("gpt-4o")`. The rest of the code stays the same -- this is the power of the unified SDK.

2. **Add environment info**: Extend the system prompt to include the current git branch (`git rev-parse --abbrev-ref HEAD`), the list of files in the current directory, and the OS platform.

3. **Persist history**: Save the conversation to a JSON file after each turn. Load it on startup so conversations survive restarts.

4. **Add a `/clear` command**: When the user types `/clear`, reset the message history.

---

## Next Step

With the basic loop working, the next step is to give the LLM the ability to take actions -- reading files, writing files, and running commands. This is what transforms a chatbot into an agent.

Continue to [Step 2: Tool Calling](./02-TOOL-CALLING.md).
