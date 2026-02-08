# 09 -- Session Management

This document explains how OpenCode manages conversations between the user and the AI. It covers the session data model, message and part types, the conversation loop, context window management (compaction and pruning), session forking, automatic title generation, cost tracking, and the event system. By the end you will understand how a user message becomes an LLM response and how the system keeps conversations going indefinitely without exceeding context limits.

---

## Table of Contents

1. [What is a Session?](#1-what-is-a-session)
2. [Data Model: Session.Info](#2-data-model-sessioninfo)
3. [Data Model: Messages](#3-data-model-messages)
4. [Data Model: Parts](#4-data-model-parts)
5. [Storage Layout](#5-storage-layout)
6. [The Conversation Loop](#6-the-conversation-loop)
7. [Creating User Messages](#7-creating-user-messages)
8. [The Session Processor](#8-the-session-processor)
9. [Context Window Management](#9-context-window-management)
10. [Session Forking](#10-session-forking)
11. [Automatic Title Generation](#11-automatic-title-generation)
12. [Cost and Token Tracking](#12-cost-and-token-tracking)
13. [Session Events](#13-session-events)
14. [Session Lifecycle](#14-session-lifecycle)
15. [Architecture Diagram](#15-architecture-diagram)
16. [If You Were Building This Yourself](#16-if-you-were-building-this-yourself)

---

## 1. What is a Session?

A session is a complete conversation between the user and the AI assistant. It contains:

- Metadata (title, timestamps, project association)
- An ordered sequence of messages (user and assistant, alternating)
- Each message has parts (text, tool calls, reasoning, files, etc.)
- Permission state (per-session overrides)
- Summary data (lines added/deleted, files changed)

Sessions are the top-level unit of state. Every interaction happens within a session. Sessions can have child sessions (created by the task/subtask tool for parallel work). Sessions can be forked (duplicated up to a point, then diverge).

---

## 2. Data Model: Session.Info

Defined in `packages/opencode/src/session/index.ts`:

```typescript
export const Info = z.object({
  id: Identifier.schema("session"),       // ULID - sorted by creation time
  slug: z.string(),                        // Human-readable short name
  projectID: z.string(),                   // Which project this belongs to
  directory: z.string(),                   // Working directory for this session
  parentID: Identifier.schema("session").optional(),  // For child sessions
  summary: z.object({                      // Git-style diff summary
    additions: z.number(),
    deletions: z.number(),
    files: z.number(),
    diffs: Snapshot.FileDiff.array().optional(),
  }).optional(),
  share: z.object({                        // If shared externally
    url: z.string(),
  }).optional(),
  title: z.string(),                       // Auto-generated or user-set
  version: z.string(),                     // OpenCode version that created it
  time: z.object({
    created: z.number(),                   // Epoch ms
    updated: z.number(),                   // Epoch ms (last activity)
    compacting: z.number().optional(),     // When compaction started
    archived: z.number().optional(),       // When archived
  }),
  permission: PermissionNext.Ruleset.optional(),  // Per-session permission overrides
  revert: z.object({                       // Revert state
    messageID: z.string(),
    partID: z.string().optional(),
    snapshot: z.string().optional(),
    diff: z.string().optional(),
  }).optional(),
})
```

Key design decisions:

- **ULID IDs**: Sessions use ULIDs (Universally Unique Lexicographically Sortable Identifiers). They sort chronologically and are globally unique. OpenCode uses "descending" ULIDs for sessions so that the most recent session appears first in a sorted list.

- **Project scoping**: Sessions belong to a project (identified by `projectID`). The same OpenCode installation can manage sessions for different projects.

- **Parent-child relationship**: Child sessions (created by subtask agents) reference their parent via `parentID`. When a parent session is deleted, its children are deleted too.

- **Version tracking**: The `version` field records which version of OpenCode created the session. This helps with backward compatibility.

---

## 3. Data Model: Messages

Messages use the `MessageV2` namespace (`packages/opencode/src/session/message-v2.ts`). There are two types:

### User Message

```typescript
export const User = Base.extend({
  role: z.literal("user"),
  time: z.object({ created: z.number() }),
  agent: z.string(),                  // Which agent should respond
  model: z.object({                   // Which model to use
    providerID: z.string(),
    modelID: z.string(),
  }),
  system: z.string().optional(),      // Custom system prompt override
  tools: z.record(z.string(), z.boolean()).optional(),  // Tool overrides
  variant: z.string().optional(),     // Model variant (e.g., "high" thinking)
})
```

A user message carries not just the text content but also routing information: which agent should handle it, which model to use, and what variant.

### Assistant Message

```typescript
export const Assistant = Base.extend({
  role: z.literal("assistant"),
  time: z.object({
    created: z.number(),
    completed: z.number().optional(),
  }),
  error: z.discriminatedUnion("name", [
    AuthError.Schema,
    NamedError.Unknown.Schema,
    OutputLengthError.Schema,
    AbortedError.Schema,
    APIError.Schema,
  ]).optional(),
  parentID: z.string(),              // The user message this responds to
  modelID: z.string(),               // Which model generated this
  providerID: z.string(),            // Which provider was used
  agent: z.string(),                 // Which agent produced this
  path: z.object({                   // Working directory context
    cwd: z.string(),
    root: z.string(),
  }),
  summary: z.boolean().optional(),   // True if this is a compaction summary
  cost: z.number(),                  // Total cost in dollars
  tokens: z.object({
    input: z.number(),
    output: z.number(),
    reasoning: z.number(),
    cache: z.object({
      read: z.number(),
      write: z.number(),
    }),
  }),
  finish: z.string().optional(),     // "stop", "tool-calls", "length", etc.
})
```

Each assistant message links back to its parent user message via `parentID`. This creates a tree structure (one user message can lead to retries or multiple assistant messages).

The `finish` field comes from the AI SDK and indicates why the model stopped generating:
- `"stop"` -- The model finished naturally
- `"tool-calls"` -- The model wants to call tools (more work to do)
- `"length"` -- Hit the output token limit
- `"unknown"` -- Ambiguous (treated like tool-calls for loop purposes)

---

## 4. Data Model: Parts

Messages are broken into **parts**. Each part is a typed unit of content:

```
  +------------------+  +------------------+  +------------------+
  |   TextPart       |  |  ReasoningPart   |  |   ToolPart       |
  |                  |  |                  |  |                  |
  |  type: "text"    |  |  type: "reasoning"|  |  type: "tool"    |
  |  text: "..."     |  |  text: "..."     |  |  tool: "bash"    |
  |  synthetic: bool |  |  time: {...}     |  |  state: {...}    |
  +------------------+  +------------------+  +------------------+

  +------------------+  +------------------+  +------------------+
  |   FilePart       |  |  SubtaskPart     |  | CompactionPart   |
  |                  |  |                  |  |                  |
  |  type: "file"    |  |  type: "subtask" |  |  type: "compaction"|
  |  mime: "..."     |  |  agent: "explore"|  |  auto: boolean   |
  |  url: "..."      |  |  prompt: "..."   |  |                  |
  +------------------+  +------------------+  +------------------+

  +------------------+  +------------------+  +------------------+
  |  StepStartPart   |  | StepFinishPart   |  |   PatchPart      |
  |                  |  |                  |  |                  |
  |  type:"step-start"|  |  type:"step-finish"|  |  type: "patch"   |
  |  snapshot: "..."  |  |  cost: 0.003    |  |  hash: "..."     |
  |                  |  |  tokens: {...}   |  |  files: [...]    |
  +------------------+  +------------------+  +------------------+
```

### ToolPart and its State Machine

The most complex part type is `ToolPart`, which tracks a tool call through its lifecycle:

```typescript
export const ToolPart = PartBase.extend({
  type: z.literal("tool"),
  callID: z.string(),
  tool: z.string(),
  state: ToolState,  // discriminated union by "status"
})
```

Tool state has four phases:

```
  pending  -->  running  -->  completed
                  |
                  +--->  error
```

```typescript
ToolStatePending  = { status: "pending",   input: {}, raw: "" }
ToolStateRunning  = { status: "running",   input: {...}, time: { start } }
ToolStateCompleted = { status: "completed", input: {...}, output: "...",
                       title: "...", metadata: {...}, time: { start, end } }
ToolStateError    = { status: "error",     input: {...}, error: "...",
                       time: { start, end } }
```

The `pending` state exists because the AI SDK streams tool call arguments incrementally. The tool starts in `pending` when we first see the tool name, moves to `running` when arguments are fully received and execution begins, then ends in `completed` or `error`.

### Synthetic Parts

Parts can be marked `synthetic: true`. These are parts injected by the system, not by the user or the LLM. Examples:
- "Called the Read tool with the following input: ..." (when a user attaches a file)
- Continuation prompts after compaction
- Plan mode instructions

Synthetic parts are included in the conversation history but the TUI may render them differently (or hide them).

---

## 5. Storage Layout

Messages and parts are stored using the `Storage` module (which uses SQLite under the hood). The key hierarchy is:

```
  sessions:
    ["session", projectID, sessionID]  -->  Session.Info

  messages:
    ["message", sessionID, messageID]  -->  MessageV2.Info (User | Assistant)

  parts:
    ["part", messageID, partID]        -->  MessageV2.Part

  session diffs:
    ["session_diff", sessionID]        -->  Snapshot.FileDiff[]

  permissions:
    ["permission", projectID]          -->  PermissionNext.Ruleset

  sharing:
    ["share", sessionID]               -->  Session.ShareInfo
```

Messages within a session are listed via `Storage.list(["message", sessionID])`. Parts within a message are listed via `Storage.list(["part", messageID])`. Both return items in insertion order.

The `MessageV2.stream()` function iterates over messages in reverse chronological order (most recent first):

```typescript
export const stream = fn(Identifier.schema("session"), async function* (sessionID) {
  const list = await Array.fromAsync(await Storage.list(["message", sessionID]))
  for (let i = list.length - 1; i >= 0; i--) {
    yield await get({ sessionID, messageID: list[i][2] })
  }
})
```

---

## 6. The Conversation Loop

The main conversation loop lives in `SessionPrompt.loop()` (`packages/opencode/src/session/prompt.ts`). This is the heart of the session system.

```
  User sends message
       |
       v
  SessionPrompt.prompt()
       |
       |  1. Create user message
       |  2. Call SessionPrompt.loop()
       v
  +------------------------------------------+
  |  loop(sessionID)                         |
  |                                           |
  |  while (true):                            |
  |    1. Load messages (filter compacted)    |
  |    2. Find last user/assistant messages   |
  |    3. Check exit conditions:              |
  |       - Last assistant finished?          |
  |       - No more work to do?              |
  |    4. Check for pending tasks:            |
  |       - Subtask? Execute it              |
  |       - Compaction? Run it               |
  |       - Context overflow? Create compact  |
  |    5. Normal processing:                  |
  |       a. Get agent and model              |
  |       b. Create assistant message         |
  |       c. Create SessionProcessor          |
  |       d. Build tool set                   |
  |       e. Build system prompt              |
  |       f. Call processor.process()         |
  |    6. Handle result:                      |
  |       - "stop"    --> break               |
  |       - "continue" --> next iteration     |
  |       - "compact"  --> trigger compaction  |
  |                                           |
  |  After loop:                              |
  |    Run pruning                            |
  |    Return last assistant message          |
  +------------------------------------------+
```

### Exit Conditions

The loop exits when:
1. The last assistant message has a `finish` reason that is NOT `"tool-calls"` or `"unknown"` AND the assistant message came after the last user message
2. The processor returns `"stop"` (error, user rejection, or abort)
3. The abort signal fires (user pressed Ctrl+C)

### The Step Counter

The loop tracks a `step` counter. On step 1, it triggers title generation and session summary. Agents can have a `steps` limit -- if set, the loop injects a "max steps reached" prompt to the LLM on the last step, telling it to wrap up.

### Concurrency

Only one conversation loop can run per session at a time. The `start()` function checks for an existing loop:

```typescript
function start(sessionID: string) {
  const s = state()
  if (s[sessionID]) return  // Already running
  const controller = new AbortController()
  s[sessionID] = {
    abort: controller,
    callbacks: [],
  }
  return controller.signal
}
```

If a second `loop()` call arrives while one is already running, it queues itself:

```typescript
if (!abort) {
  return new Promise<MessageV2.WithParts>((resolve, reject) => {
    const callbacks = state()[sessionID].callbacks
    callbacks.push({ resolve, reject })
  })
}
```

When the active loop finishes, it resolves all queued promises with the result.

---

## 7. Creating User Messages

The `createUserMessage()` function converts user input into stored messages:

```typescript
async function createUserMessage(input: PromptInput) {
  const agent = await Agent.get(input.agent ?? await Agent.defaultAgent())
  const model = input.model ?? agent.model ?? await lastModel(input.sessionID)

  const info: MessageV2.Info = {
    id: input.messageID ?? Identifier.ascending("message"),
    role: "user",
    sessionID: input.sessionID,
    time: { created: Date.now() },
    agent: agent.name,
    model,
    system: input.system,
    variant,
  }

  // Process each input part
  const parts = await Promise.all(
    input.parts.map(async (part) => {
      if (part.type === "file") {
        // Read file contents, convert to text parts
        // Handle text files, images, directories, MCP resources
      }
      if (part.type === "agent") {
        // Add synthetic text: "Use the task tool with subagent: explore"
      }
      return [{ ...part, messageID: info.id, sessionID }]
    })
  )

  await Session.updateMessage(info)
  for (const part of parts.flat()) {
    await Session.updatePart(part)
  }
}
```

File handling is particularly interesting. When a user attaches a file:

1. Text files are read using the `ReadTool` and their contents are injected as synthetic text parts
2. Directories are listed using the `ListTool`
3. Images/PDFs are base64-encoded and stored as `FilePart`s
4. MCP resources are fetched from the MCP server

The result is that attached files appear in the conversation history as if the user had called the read/list tools manually. This gives the LLM proper context.

---

## 8. The Session Processor

The `SessionProcessor` (`packages/opencode/src/session/processor.ts`) handles the actual LLM streaming and tool execution for a single assistant turn.

```typescript
export function create(input: {
  assistantMessage: MessageV2.Assistant
  sessionID: string
  model: Provider.Model
  abort: AbortSignal
}) {
  return {
    get message() { return input.assistantMessage },
    async process(streamInput) {
      // Stream LLM response
      const stream = await LLM.stream(streamInput)

      for await (const value of stream.fullStream) {
        switch (value.type) {
          case "text-start":     // Begin text output
          case "text-delta":     // Streaming text chunk
          case "text-end":       // Text complete

          case "reasoning-start":  // Begin thinking
          case "reasoning-delta":  // Thinking chunk
          case "reasoning-end":    // Thinking complete

          case "tool-input-start": // Tool call detected
          case "tool-call":        // Tool arguments received
          case "tool-result":      // Tool execution complete
          case "tool-error":       // Tool execution failed

          case "start-step":       // New LLM step starting
          case "finish-step":      // LLM step complete (track tokens/cost)

          case "error":            // LLM error
        }
      }

      return "continue" | "stop" | "compact"
    },
  }
}
```

### Retry Logic

When the LLM API returns a retryable error (rate limit, temporary outage, connection reset), the processor retries with exponential backoff:

```typescript
catch (e) {
  const error = MessageV2.fromError(e, { providerID })
  const retry = SessionRetry.retryable(error)
  if (retry !== undefined) {
    attempt++
    const delay = SessionRetry.delay(attempt, error)
    SessionStatus.set(sessionID, {
      type: "retry", attempt, message: retry, next: Date.now() + delay
    })
    await SessionRetry.sleep(delay, input.abort)
    continue  // Retry the LLM call
  }
  // Non-retryable error: stop
  input.assistantMessage.error = error
}
```

### Snapshot Tracking

At the start of each LLM step, the processor takes a filesystem snapshot. At the end, it computes a diff (patch). This enables the revert feature -- the user can undo changes made by the agent.

```typescript
case "start-step":
  snapshot = await Snapshot.track()

case "finish-step":
  if (snapshot) {
    const patch = await Snapshot.patch(snapshot)
    if (patch.files.length) {
      await Session.updatePart({
        type: "patch",
        hash: patch.hash,
        files: patch.files,
      })
    }
  }
```

---

## 9. Context Window Management

Long conversations eventually exceed the LLM's context window. OpenCode handles this with two mechanisms: **compaction** (summarization) and **pruning** (removing old tool outputs).

### Compaction (Summarization)

When the token count approaches the context limit, OpenCode triggers a compaction:

```typescript
// In SessionCompaction:
export async function isOverflow(input: {
  tokens: MessageV2.Assistant["tokens"]
  model: Provider.Model
}) {
  const config = await Config.get()
  if (config.compaction?.auto === false) return false
  const context = input.model.limit.context
  if (context === 0) return false
  const count = input.tokens.input + input.tokens.cache.read + input.tokens.output
  const output = Math.min(input.model.limit.output, OUTPUT_TOKEN_MAX)
  const usable = input.model.limit.input || context - output
  return count > usable
}
```

The check: if (input tokens + cached tokens + output tokens) exceeds the usable context window, trigger compaction.

Compaction works by:
1. Creating a special "compaction" user message
2. Running the compaction agent (which has no tools -- it can only produce text)
3. The compaction agent receives the full conversation history plus a prompt asking it to summarize
4. Its summary becomes a new "base" for the conversation
5. All messages before the summary are filtered out of future LLM calls

The compaction prompt:

```
"Provide a detailed prompt for continuing our conversation above.
Focus on information that would be helpful for continuing the
conversation, including what we did, what we're doing, which files
we're working on, and what we're going to do next considering new
session will not have access to our conversation."
```

After compaction, the `filterCompacted()` function ensures only post-compaction messages are sent to the LLM:

```typescript
export async function filterCompacted(stream) {
  const result = []
  const completed = new Set<string>()
  for await (const msg of stream) {
    result.push(msg)
    // If we hit a compaction message that has been completed, stop
    if (
      msg.info.role === "user" &&
      completed.has(msg.info.id) &&
      msg.parts.some(part => part.type === "compaction")
    ) break
    if (msg.info.role === "assistant" && msg.info.summary && msg.info.finish)
      completed.add(msg.info.parentID)
  }
  result.reverse()
  return result
}
```

### Pruning (Removing Old Tool Outputs)

Even between compactions, tool call outputs can be large (e.g., reading a 500-line file). The pruning mechanism removes old tool outputs to save context space:

```typescript
export const PRUNE_PROTECT = 40_000   // Protect the last 40K tokens
export const PRUNE_MINIMUM = 20_000   // Only prune if we'd save 20K+ tokens

export async function prune(input: { sessionID: string }) {
  let total = 0
  let pruned = 0
  const toPrune = []

  // Walk backward through messages
  for (let msgIndex = msgs.length - 1; msgIndex >= 0; msgIndex--) {
    const msg = msgs[msgIndex]
    // Skip the most recent 2 turns
    if (turns < 2) continue
    // Stop at compaction boundary
    if (msg.info.role === "assistant" && msg.info.summary) break

    for (const part of msg.parts) {
      if (part.type === "tool" && part.state.status === "completed") {
        if (PRUNE_PROTECTED_TOOLS.includes(part.tool)) continue
        if (part.state.time.compacted) break  // Already pruned

        const estimate = Token.estimate(part.state.output)
        total += estimate
        if (total > PRUNE_PROTECT) {
          pruned += estimate
          toPrune.push(part)
        }
      }
    }
  }

  if (pruned > PRUNE_MINIMUM) {
    for (const part of toPrune) {
      part.state.time.compacted = Date.now()
      await Session.updatePart(part)
    }
  }
}
```

Pruned tool outputs are replaced with `"[Old tool result content cleared]"` when converting to model messages. The original output is still stored -- only the version sent to the LLM is truncated.

```
  Context Window Layout:
  +--------------------------------------------------+
  |  System prompt                                    |
  +--------------------------------------------------+
  |  [Compaction summary if any]                      |
  +--------------------------------------------------+
  |  Old messages (tool outputs pruned)               |
  |  +-----------------------+                        |
  |  | tool output: [cleared]|  <-- pruned            |
  |  +-----------------------+                        |
  +--------------------------------------------------+
  |  Recent messages (last ~40K tokens protected)     |
  |  +-----------------------+                        |
  |  | tool output: (full)   |  <-- kept              |
  |  +-----------------------+                        |
  +--------------------------------------------------+
  |  Current user message                             |
  +--------------------------------------------------+
```

---

## 10. Session Forking

Users can fork a session to explore an alternative approach:

```typescript
export const fork = fn(
  z.object({
    sessionID: Identifier.schema("session"),
    messageID: Identifier.schema("message").optional(),
  }),
  async (input) => {
    const original = await get(input.sessionID)
    const title = getForkedTitle(original.title)
    const session = await createNext({ directory: Instance.directory, title })

    const msgs = await messages({ sessionID: input.sessionID })
    const idMap = new Map<string, string>()

    for (const msg of msgs) {
      // Stop copying at the specified message
      if (input.messageID && msg.info.id >= input.messageID) break

      const newID = Identifier.ascending("message")
      idMap.set(msg.info.id, newID)

      // Clone message with new ID
      const cloned = await updateMessage({
        ...msg.info, sessionID: session.id, id: newID,
        ...(parentID && { parentID }),
      })

      // Clone all parts
      for (const part of msg.parts) {
        await updatePart({
          ...part, id: Identifier.ascending("part"),
          messageID: cloned.id, sessionID: session.id,
        })
      }
    }
    return session
  },
)
```

Forking creates a new session with copies of all messages up to (but not including) a specified message. Message IDs are remapped so the fork has its own independent ID space. The title is automatically generated as "Original Title (fork #1)".

---

## 11. Automatic Title Generation

After the first real user message, OpenCode automatically generates a session title:

```typescript
async function ensureTitle(input) {
  // Only for parent sessions (not children)
  if (input.session.parentID) return
  // Only if title is still the default
  if (!Session.isDefaultTitle(input.session.title)) return
  // Only on the first real user message
  if (!isFirst) return

  const agent = await Agent.get("title")
  const model = await Provider.getSmallModel(input.providerID)
    ?? await Provider.getModel(input.providerID, input.modelID)

  const result = await LLM.stream({
    agent,
    system: [],
    small: true,
    tools: {},
    model,
    messages: [
      { role: "user", content: "Generate a title for this conversation:\n" },
      ...MessageV2.toModelMessages(contextMessages, model),
    ],
  })

  const text = await result.text
  if (text) {
    await Session.update(input.session.id, (draft) => {
      const cleaned = text
        .replace(/<think>[\s\S]*?<\/think>\s*/g, "")  // Strip thinking tags
        .split("\n")
        .map(line => line.trim())
        .find(line => line.length > 0)

      if (!cleaned) return
      draft.title = cleaned.length > 100
        ? cleaned.substring(0, 97) + "..."
        : cleaned
    }, { touch: false })
  }
}
```

Key details:
- Uses the "title" agent, which has its own prompt and no tools
- Prefers a small model (Haiku, Flash, Nano) to keep costs low
- Strips `<think>` tags from reasoning models
- Truncates to 100 characters
- The `{ touch: false }` option prevents updating the session's `time.updated`
- Default titles follow the pattern `"New session - 2025-06-15T10:30:00.000Z"`

---

## 12. Cost and Token Tracking

Every assistant message tracks its token usage and cost:

```typescript
export const getUsage = fn(
  z.object({
    model: z.custom<Provider.Model>(),
    usage: z.custom<LanguageModelUsage>(),
    metadata: z.custom<ProviderMetadata>().optional(),
  }),
  (input) => {
    // Handle provider-specific cache token reporting
    const cacheReadInputTokens = input.usage.cachedInputTokens ?? 0
    const cacheWriteInputTokens = (
      input.metadata?.["anthropic"]?.["cacheCreationInputTokens"] ??
      input.metadata?.["bedrock"]?.["usage"]?.["cacheWriteInputTokens"] ??
      0
    )

    // Anthropic/Bedrock exclude cached tokens from inputTokens
    // Other providers include them -- adjust accordingly
    const excludesCachedTokens = !!(
      input.metadata?.["anthropic"] || input.metadata?.["bedrock"]
    )
    const adjustedInputTokens = excludesCachedTokens
      ? input.usage.inputTokens
      : input.usage.inputTokens - cacheReadInputTokens - cacheWriteInputTokens

    const tokens = {
      input: adjustedInputTokens,
      output: input.usage.outputTokens ?? 0,
      reasoning: input.usage.reasoningTokens ?? 0,
      cache: {
        write: cacheWriteInputTokens,
        read: cacheReadInputTokens,
      },
    }

    // Cost calculation using Decimal.js for precision
    const cost = new Decimal(0)
      .add(new Decimal(tokens.input).mul(model.cost.input).div(1_000_000))
      .add(new Decimal(tokens.output).mul(model.cost.output).div(1_000_000))
      .add(new Decimal(tokens.cache.read).mul(model.cost.cache.read).div(1_000_000))
      .add(new Decimal(tokens.cache.write).mul(model.cost.cache.write).div(1_000_000))
      .add(new Decimal(tokens.reasoning).mul(model.cost.output).div(1_000_000))
      .toNumber()

    return { cost, tokens }
  },
)
```

Notable details:
- **Provider-specific metadata**: Different providers report cache tokens differently. Anthropic puts cache write tokens in provider metadata, not in the standard usage object.
- **Decimal.js**: Cost is calculated using arbitrary-precision decimals to avoid floating-point errors.
- **Reasoning tokens**: Charged at the output token rate.
- **Over-200K pricing**: Some models have different pricing tiers when input exceeds 200K tokens. The code checks for this and uses the appropriate cost table.

Costs accumulate on the assistant message's `cost` field and are aggregated per-step via `StepFinishPart`.

---

## 13. Session Events

The session system communicates state changes via the Bus (event system):

```typescript
export const Event = {
  Created: BusEvent.define("session.created", z.object({ info: Info })),
  Updated: BusEvent.define("session.updated", z.object({ info: Info })),
  Deleted: BusEvent.define("session.deleted", z.object({ info: Info })),
  Diff:    BusEvent.define("session.diff", z.object({
    sessionID: z.string(),
    diff: Snapshot.FileDiff.array(),
  })),
  Error:   BusEvent.define("session.error", z.object({
    sessionID: z.string().optional(),
    error: MessageV2.Assistant.shape.error,
  })),
}
```

Message events:

```typescript
export const Event = {
  Updated:     BusEvent.define("message.updated", z.object({ info: Info })),
  Removed:     BusEvent.define("message.removed", z.object({ sessionID, messageID })),
  PartUpdated: BusEvent.define("message.part.updated", z.object({ part, delta })),
  PartRemoved: BusEvent.define("message.part.removed", z.object({ sessionID, messageID, partID })),
}
```

The `PartUpdated` event includes an optional `delta` field for streaming. The TUI subscribes to this event to render text as it arrives, character by character, rather than waiting for the complete text.

---

## 14. Session Lifecycle

```
  Create
    |
    v
  Active (receiving messages)
    |
    +-- User sends message --> Loop processes it
    |                           |
    |                           +-- Tool calls execute
    |                           |
    |                           +-- Context overflow? --> Compaction
    |                           |
    |                           +-- Response complete --> Pruning
    |
    +-- Fork --> New session (copy of messages up to a point)
    |
    +-- Share --> External URL generated
    |
    +-- Revert --> Undo changes to a specific message
    |
    +-- Archive --> Session.time.archived set
    |
    v
  Delete
    |
    +-- Delete child sessions
    +-- Unshare
    +-- Delete all messages and parts
    +-- Delete session record
```

---

## 15. Architecture Diagram

```
  User Input (TUI / API)
       |
       v
  +-----------------------------------------------------+
  |  SessionPrompt.prompt()                              |
  |                                                       |
  |  1. Create user message + parts                      |
  |  2. Store in SQLite via Storage                      |
  |  3. Publish message events                           |
  |  4. Enter loop()                                     |
  +-----------------------------------------------------+
       |
       v
  +-----------------------------------------------------+
  |  SessionPrompt.loop()                                |
  |                                                       |
  |  while (true):                                       |
  |    Load messages (filterCompacted)                   |
  |                                                       |
  |    Pending subtask?                                  |
  |      +--> Execute TaskTool                           |
  |                                                       |
  |    Pending compaction?                               |
  |      +--> SessionCompaction.process()                |
  |                                                       |
  |    Context overflow?                                 |
  |      +--> SessionCompaction.create()                 |
  |                                                       |
  |    Normal processing:                                |
  |      +--> SessionProcessor.create()                  |
  |      +--> resolveTools() (with permissions)          |
  |      +--> processor.process()                        |
  |             |                                         |
  |             +--> LLM.stream()                        |
  |             |     |                                   |
  |             |     +--> text-delta   --> updatePart    |
  |             |     +--> tool-call    --> execute tool  |
  |             |     +--> tool-result  --> updatePart    |
  |             |     +--> finish-step  --> track cost    |
  |             |                                         |
  |             +--> return "continue"|"stop"|"compact"  |
  |                                                       |
  |  After loop:                                         |
  |    prune() (remove old tool outputs)                 |
  |    Return last assistant message                     |
  +-----------------------------------------------------+
       |
       v
  +-----------------------------------------------------+
  |  Storage (SQLite)                                    |
  |                                                       |
  |  session/{projectID}/{sessionID}  -->  Session.Info  |
  |  message/{sessionID}/{messageID}  -->  Message       |
  |  part/{messageID}/{partID}        -->  Part          |
  +-----------------------------------------------------+
       |
       v
  +-----------------------------------------------------+
  |  Bus Events                                          |
  |                                                       |
  |  session.created / updated / deleted                 |
  |  message.updated / removed                           |
  |  message.part.updated (with streaming delta)         |
  +-----------------------------------------------------+
       |
       v
  TUI renders in real-time
```

---

## 16. If You Were Building This Yourself

Here are the essential components and design decisions:

1. **Session as the top-level unit**: A session owns all messages. Messages own all parts. This hierarchical structure makes deletion clean (delete session -> delete all messages -> delete all parts) and scoping clear.

2. **Alternating message pattern**: User messages and assistant messages alternate. The user message carries routing information (which agent, which model). The assistant message carries execution results (tokens, cost, errors).

3. **Parts, not monolithic content**: Breaking messages into typed parts enables streaming (update one part while another is still pending), mixed content (text + tool calls + reasoning in one message), and selective operations (prune tool outputs without touching text).

4. **The conversation loop**: Use a `while(true)` loop that checks exit conditions, handles pending tasks, and calls the LLM. The loop pattern handles multi-step tool use naturally -- the LLM calls tools, gets results, and continues.

5. **Compaction**: When context overflows, summarize the conversation and start fresh. The summary becomes the new "beginning" of the conversation. Use `filterCompacted()` to exclude pre-summary messages from future LLM calls.

6. **Pruning**: Between compactions, remove old tool outputs to save space. Protect recent messages (last ~40K tokens). Only prune if it saves a meaningful amount (>20K tokens). Mark pruned outputs with a timestamp so you can tell they were pruned.

7. **Concurrency control**: Only one loop per session. Queue additional requests and resolve them when the active loop finishes.

8. **Event-driven UI**: Publish events for every state change. The UI subscribes and renders in real-time. Include `delta` fields in streaming events so the UI can append text rather than re-rendering the full content.

9. **Cost tracking**: Use precise arithmetic (Decimal.js). Handle provider-specific token reporting quirks. Accumulate costs per-step and per-message.

10. **Forking**: Copy messages into a new session with remapped IDs. This is simple but powerful -- it enables branching conversations.

11. **Automatic titles**: Generate titles with a small/cheap model after the first real user message. Strip reasoning tags. Truncate. Do not update the session timestamp (the title is housekeeping, not user activity).

The key files to study:
- `packages/opencode/src/session/index.ts` -- Session CRUD, forking, messages, parts
- `packages/opencode/src/session/prompt.ts` -- The conversation loop, user message creation, tool resolution
- `packages/opencode/src/session/processor.ts` -- LLM streaming, tool execution, snapshot tracking
- `packages/opencode/src/session/compaction.ts` -- Context overflow detection, summarization, pruning
- `packages/opencode/src/session/message-v2.ts` -- Message/part data model, conversion to model messages
