# 04 - The Agent Loop

## Overview

The agent loop is the beating heart of OpenCode. When a user sends a message, it triggers a cycle that repeats until the LLM finishes its work: the LLM generates a response, that response may include tool calls, those tools execute, their results feed back into the LLM, and the LLM continues. This document explains every stage of that cycle, from the initial user message to the final assistant response.

---

## Core Data Model

Before diving into the loop itself, you need to understand the data structures it operates on.

### Sessions

A **Session** is the top-level container. It holds a conversation between the user and the assistant. Sessions can be nested -- when a subagent (like `explore` or `general`) runs, it creates a child session linked by `parentID`.

### Messages

Each session contains **Messages**. There are two roles:

- **User messages** (`MessageV2.User`) -- carry the user's input, plus metadata about which agent and model to use.
- **Assistant messages** (`MessageV2.Assistant`) -- carry the LLM's response, including cost, token counts, and a finish reason.

### Parts

Each message is composed of **Parts**. This is where the actual content lives:

| Part Type     | Purpose                                           |
|---------------|---------------------------------------------------|
| `text`        | Plain text from the user or assistant              |
| `reasoning`   | Chain-of-thought reasoning from the LLM            |
| `tool`        | A tool call (pending, running, completed, or error) |
| `file`        | An attached file (image, document, etc.)           |
| `step-start`  | Marks the beginning of an LLM generation step      |
| `step-finish` | Marks the end of a step, with token/cost info      |
| `patch`       | A file diff snapshot produced during this step      |
| `compaction`  | A context compaction marker                        |
| `subtask`     | A queued subagent task                             |

This three-level hierarchy (Session > Message > Part) is central to everything.

---

## Agents

Agents define the personality and permissions of the LLM. Each agent has a name, a system prompt, a permission ruleset, and a mode.

```
Source: packages/opencode/src/agent/agent.ts
```

```typescript
// The built-in agents:
const result: Record<string, Info> = {
  build: {
    name: "build",
    description: "The default agent. Executes tools based on configured permissions.",
    mode: "primary",
    // ...
  },
  plan: {
    name: "plan",
    description: "Plan mode. Disallows all edit tools.",
    mode: "primary",
    // ...
  },
  general: {
    name: "general",
    description: "General-purpose agent for researching complex questions...",
    mode: "subagent",
    // ...
  },
  explore: {
    name: "explore",
    description: "Fast agent specialized for exploring codebases...",
    mode: "subagent",
    prompt: PROMPT_EXPLORE,
    // ...
  },
  compaction: {
    name: "compaction",
    mode: "primary",
    hidden: true,
    prompt: PROMPT_COMPACTION,
    // ...
  },
  title: {
    name: "title",
    mode: "primary",
    hidden: true,
    prompt: PROMPT_TITLE,
    // ...
  },
}
```

Key properties of an agent:

- **`mode`**: `"primary"` agents (like `build`) are top-level; `"subagent"` agents (like `explore`, `general`) run inside the `task` tool as child sessions.
- **`hidden`**: Hidden agents (`compaction`, `title`, `summary`) are internal -- users never select them directly.
- **`permission`**: A ruleset that controls which tools the agent can use and what patterns require approval.
- **`prompt`**: An optional custom system prompt. If set, it replaces the default provider prompt.
- **`steps`**: An optional limit on the number of loop iterations.

---

## The Full Lifecycle

Here is the complete flow from user input to final response:

```
+------------------+
| User sends       |
| message via UI   |
+--------+---------+
         |
         v
+------------------+
| SessionPrompt    |
| .prompt()        |
+--------+---------+
         |
         v
+------------------+     Creates user message with
| createUserMessage|---> parts (text, files, agents)
+--------+---------+     and stores them
         |
         v
+------------------+
| SessionPrompt    |     The outer loop
| .loop()          |<-----------------------+
+--------+---------+                        |
         |                                  |
         v                                  |
+------------------+                        |
| Find last user & |                        |
| assistant msgs   |                        |
+--------+---------+                        |
         |                                  |
         v                                  |
+-------------------+                       |
| Is assistant      |  Yes                  |
| finished and no   |----> Break out        |
| pending user msg? |                       |
+--------+----------+                       |
         | No                               |
         v                                  |
+-------------------+                       |
| SessionProcessor  |                       |
| .create()         |                       |
+--------+----------+                       |
         |                                  |
         v                                  |
+-------------------+                       |
| processor.process |                       |
| (inner loop)      |                       |
+--------+----------+                       |
         |                                  |
         v                                  |
+-------------------+                       |
| Returns "continue"|----> Go back ---------+
| or "stop"         |
| or "compact"      |----> Trigger compaction
+-------------------+      then go back ----+
```

### Step 1: SessionPrompt.prompt()

This is the entry point. It is defined in `packages/opencode/src/session/prompt.ts`.

```typescript
export const prompt = fn(PromptInput, async (input) => {
  const session = await Session.get(input.sessionID)
  await SessionRevert.cleanup(session)

  const message = await createUserMessage(input)
  await Session.touch(input.sessionID)

  if (input.noReply === true) {
    return message
  }

  return loop(input.sessionID)
})
```

It validates the input, creates a user message, and then enters the loop -- unless `noReply` is true (used when you just want to store a message without triggering the LLM).

### Step 2: createUserMessage()

This function converts the raw input parts into stored message parts. It handles several file types:

- **`file://` URLs**: Reads the file content using the Read tool internally, converting it to text parts.
- **`data:` URLs**: Decodes inline content.
- **Image files**: Stored as base64-encoded file parts.
- **Directories**: Listed using the List tool.
- **Agent references** (`@explore`, `@general`): Converted into synthetic text parts that instruct the LLM to invoke the task tool.
- **MCP resources**: Fetched from MCP servers and embedded.

### Step 3: The Outer Loop -- SessionPrompt.loop()

```typescript
export const loop = fn(Identifier.schema("session"), async (sessionID) => {
  const abort = start(sessionID)
  // ...
  let step = 0
  const session = await Session.get(sessionID)
  while (true) {
    SessionStatus.set(sessionID, { type: "busy" })
    // ... find lastUser, lastAssistant, lastFinished

    // Exit condition: assistant is done and user hasn't sent new messages
    if (
      lastAssistant?.finish &&
      !["tool-calls", "unknown"].includes(lastAssistant.finish) &&
      lastUser.id < lastAssistant.id
    ) {
      break
    }

    step++
    // ... resolve model, agent, tools

    const processor = SessionProcessor.create({
      assistantMessage: /* new assistant message */,
      sessionID,
      model,
      abort,
    })

    const result = await processor.process({ /* stream input */ })
    if (result === "stop") break
    if (result === "compact") {
      await SessionCompaction.create({ /* ... */ })
    }
    continue
  }
})
```

The outer loop iterates "steps." Each step creates a new assistant message and a new `SessionProcessor`. Within each step, the LLM streams its full response (which may include multiple tool calls). If the LLM's finish reason is `"tool-calls"`, the outer loop continues for another step.

Key decisions made in the outer loop:

1. **Subtask handling**: If there is a pending `subtask` part (from a command invocation), it is dispatched to the task tool directly instead of going through the LLM.
2. **Compaction handling**: If context has overflowed or a compaction marker is pending, the loop runs context compaction (summarizing older messages to free up token space).
3. **Step limits**: If the agent has a `steps` limit and the current step exceeds it, a `MAX_STEPS` prompt is injected to tell the LLM to wrap up.
4. **Reminders**: If the user sent messages mid-loop (while the assistant was still working), those messages get wrapped in `<system-reminder>` tags to keep the LLM on track.

### Step 4: The Inner Loop -- SessionProcessor.process()

This is where the LLM actually streams. It lives in `packages/opencode/src/session/processor.ts`.

```typescript
async process(streamInput: LLM.StreamInput) {
  needsCompaction = false
  const shouldBreak =
    (await Config.get()).experimental?.continue_loop_on_deny !== true
  while (true) {
    try {
      const stream = await LLM.stream(streamInput)
      for await (const value of stream.fullStream) {
        input.abort.throwIfAborted()
        switch (value.type) {
          case "start": /* ... */
          case "reasoning-start": /* ... */
          case "reasoning-delta": /* ... */
          case "reasoning-end": /* ... */
          case "tool-input-start": /* ... */
          case "tool-call": /* ... */
          case "tool-result": /* ... */
          case "tool-error": /* ... */
          case "text-start": /* ... */
          case "text-delta": /* ... */
          case "text-end": /* ... */
          case "start-step": /* ... */
          case "finish-step": /* ... */
          case "finish": /* ... */
        }
      }
    } catch (e) {
      // Error handling and retry logic
    }
    // Return "continue", "stop", or "compact"
  }
}
```

The processor consumes a stream of events from the Vercel AI SDK's `streamText()` function. Tool execution is handled automatically by the SDK -- when the LLM emits a tool call, the SDK executes it and feeds the result back. The processor's job is to persist everything as message parts.

### Step 5: LLM.stream()

This function builds the actual LLM request. It lives in `packages/opencode/src/session/llm.ts`.

```typescript
export async function stream(input: StreamInput) {
  const language = await Provider.getLanguage(input.model)

  // Build system prompt
  const system = []
  system.push(
    [
      ...(input.agent.prompt ? [input.agent.prompt] : SystemPrompt.provider(input.model)),
      ...input.system,
      ...(input.user.system ? [input.user.system] : []),
    ]
      .filter((x) => x)
      .join("\n"),
  )

  // Merge options: model defaults < agent overrides < variant overrides
  const options = pipe(
    base,
    mergeDeep(input.model.options),
    mergeDeep(input.agent.options),
    mergeDeep(variant),
  )

  return streamText({
    model: wrapLanguageModel({ model: language, middleware: [/* transforms */] }),
    messages: [
      ...system.map((x) => ({ role: "system", content: x })),
      ...input.messages,
    ],
    tools,
    maxOutputTokens,
    abortSignal: input.abort,
    // ...
  })
}
```

The system prompt is assembled from multiple sources, in priority order:

1. The agent's custom prompt (if set), otherwise the provider's default prompt.
2. Environment/instruction prompts passed in via `input.system`.
3. The user's custom system prompt (if attached to the message).

Provider transforms are applied to adapt messages, schemas, and options for specific providers (e.g., Anthropic vs. OpenAI differences).

---

## Stream Event Lifecycle

Here is the full sequence of events for a single LLM step that includes a tool call:

```
start
  |
  v
start-step                     (snapshot taken)
  |
  v
reasoning-start ----+
reasoning-delta     | (optional, for models that expose reasoning)
reasoning-end  -----+
  |
  v
tool-input-start               (tool part created as "pending")
tool-input-delta               (streaming tool arguments)
tool-input-end
  |
  v
tool-call                      (tool part updated to "running", doom loop checked)
  |
  v
  [tool executes]
  |
  v
tool-result                    (tool part updated to "completed")
  OR
tool-error                     (tool part updated to "error")
  |
  v
text-start
text-delta                     (assistant's text response streams in)
text-end
  |
  v
finish-step                    (usage computed, snapshot diffed, compaction checked)
  |
  v
finish
```

If the LLM decides to call more tools, it repeats the tool sequence within the same step. The Vercel AI SDK handles the multi-turn tool loop internally within a single `streamText()` call.

---

## Doom Loop Detection

A "doom loop" is when the LLM gets stuck calling the same tool with the same input repeatedly. The processor detects this by looking at the last N tool parts on the current assistant message:

```typescript
const DOOM_LOOP_THRESHOLD = 3

// Inside the "tool-call" event handler:
const parts = await MessageV2.parts(input.assistantMessage.id)
const lastThree = parts.slice(-DOOM_LOOP_THRESHOLD)

if (
  lastThree.length === DOOM_LOOP_THRESHOLD &&
  lastThree.every(
    (p) =>
      p.type === "tool" &&
      p.tool === value.toolName &&
      p.state.status !== "pending" &&
      JSON.stringify(p.state.input) === JSON.stringify(value.input),
  )
) {
  // Ask for permission before continuing
  await PermissionNext.ask({
    permission: "doom_loop",
    patterns: [value.toolName],
    sessionID: input.assistantMessage.sessionID,
    metadata: { tool: value.toolName, input: value.input },
    always: [value.toolName],
    ruleset: agent.permission,
  })
}
```

If the same tool is called 3 times in a row with identical input (compared via `JSON.stringify`), the system pauses and asks the user for permission to continue. This prevents infinite loops that waste tokens and time.

---

## Error Handling and Retries

When the LLM stream throws an error, the processor classifies it:

```typescript
catch (e: any) {
  const error = MessageV2.fromError(e, { providerID: input.model.providerID })
  const retry = SessionRetry.retryable(error)
  if (retry !== undefined) {
    attempt++
    const delay = SessionRetry.delay(attempt, error.name === "APIError" ? error : undefined)
    SessionStatus.set(input.sessionID, {
      type: "retry",
      attempt,
      message: retry,
      next: Date.now() + delay,
    })
    await SessionRetry.sleep(delay, input.abort).catch(() => {})
    continue  // Retry the stream
  }
  // Non-retryable error: store it and stop
  input.assistantMessage.error = error
}
```

Retryable errors (like rate limits or temporary server errors) trigger exponential backoff. The UI shows the retry status. Non-retryable errors (like authentication failures) are stored on the assistant message and the loop stops.

---

## Context Compaction

When the conversation grows too long for the model's context window, automatic compaction kicks in:

```typescript
// At the end of each finish-step:
if (await SessionCompaction.isOverflow({ tokens: usage.tokens, model: input.model })) {
  needsCompaction = true
}
```

When compaction is needed, the outer loop creates a compaction task that uses the hidden `compaction` agent to summarize older messages. The summarized version replaces the original messages in subsequent LLM calls, freeing up token space while preserving important context.

---

## Tool Resolution

Before each processor step, tools are resolved based on the agent, model, and session permissions:

```typescript
// In prompt.ts, resolveTools():
for (const item of await ToolRegistry.tools({ modelID, providerID }, agent)) {
  tools[item.id] = tool({
    id: item.id,
    description: item.description,
    inputSchema: jsonSchema(schema),
    async execute(args, options) {
      const ctx = context(args, options)
      await Plugin.trigger("tool.execute.before", { /* ... */ }, { args })
      const result = await item.execute(args, ctx)
      await Plugin.trigger("tool.execute.after", { /* ... */ }, result)
      return result
    },
  })
}

// MCP tools are also added:
for (const [key, item] of Object.entries(await MCP.tools())) {
  tools[key] = item
}
```

This means each step can have a different set of tools available, and plugin hooks fire before and after every tool execution.

---

## Snapshots and Patches

At the start of each LLM step, a git snapshot is taken of the working tree:

```typescript
case "start-step":
  snapshot = await Snapshot.track()
```

At the end of the step, the snapshot is compared to the current state to produce a patch showing what files changed:

```typescript
case "finish-step":
  if (snapshot) {
    const patch = await Snapshot.patch(snapshot)
    if (patch.files.length) {
      await Session.updatePart({
        type: "patch",
        hash: patch.hash,
        files: patch.files,
        // ...
      })
    }
  }
```

This is how OpenCode tracks file changes per-step and enables the "revert" feature.

---

## Abort and Cancellation

The entire loop is governed by an `AbortController`. When the user cancels:

```typescript
export function cancel(sessionID: string) {
  const match = state()[sessionID]
  if (!match) {
    SessionStatus.set(sessionID, { type: "idle" })
    return
  }
  match.abort.abort()
  delete state()[sessionID]
  SessionStatus.set(sessionID, { type: "idle" })
}
```

The abort signal propagates through every layer:
- The outer loop checks `abort.aborted` at each iteration.
- The inner processor checks `input.abort.throwIfAborted()` on every stream event.
- The `streamText()` call receives `abortSignal: input.abort`.
- Individual tool executions receive the abort signal in their context.

After cancellation, any tool parts still in "pending" or "running" state are cleaned up and marked as errors:

```typescript
const p = await MessageV2.parts(input.assistantMessage.id)
for (const part of p) {
  if (part.type === "tool" && part.state.status !== "completed" && part.state.status !== "error") {
    await Session.updatePart({
      ...part,
      state: {
        ...part.state,
        status: "error",
        error: "Tool execution aborted",
      },
    })
  }
}
```

---

## Title Generation

On the first step of a new session, the loop asynchronously generates a title using the hidden `title` agent:

```typescript
if (step === 1)
  ensureTitle({
    session,
    modelID: lastUser.model.modelID,
    providerID: lastUser.model.providerID,
    history: msgs,
  })
```

This runs in the background using a small/cheap model (if available) and does not block the main loop. The generated title is cleaned of any reasoning tags and truncated to 100 characters.

---

## Summary of Key Source Files

| File | Purpose |
|------|---------|
| `packages/opencode/src/session/prompt.ts` | Entry point, outer loop, tool resolution, user message creation |
| `packages/opencode/src/session/processor.ts` | Inner loop, stream event handling, doom loop detection |
| `packages/opencode/src/session/llm.ts` | LLM stream setup, system prompt assembly, provider transforms |
| `packages/opencode/src/agent/agent.ts` | Agent definitions, permissions, configuration |
| `packages/opencode/src/session/message-v2.ts` | Message and part type definitions |
| `packages/opencode/src/session/compaction.ts` | Context overflow detection and compaction |
| `packages/opencode/src/session/retry.ts` | Error classification and retry logic |
| `packages/opencode/src/snapshot/index.ts` | Git-based file change tracking |
