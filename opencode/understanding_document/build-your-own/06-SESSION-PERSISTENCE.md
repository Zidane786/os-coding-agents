# Step 6: Save and Resume Conversations -- Session Persistence

A coding agent session can last hours. The user steps away, the terminal crashes, the laptop restarts. Without persistence, all context is lost and the user must re-explain everything. Session persistence lets users resume exactly where they left off, review what happened, fork a conversation to try a different approach, and share sessions with teammates.

This document covers the data model, storage strategy, and key operations for persisting agent conversations, using OpenCode's `Session` and `MessageV2` namespaces as the reference implementation.

---

## Why Persistence Matters

1. **Resume work.** Close the terminal, reopen it tomorrow, pick up where you left off.
2. **Review history.** Scroll back through what the agent did, what files it changed, what commands it ran.
3. **Fork conversations.** Try a different approach without losing the original thread.
4. **Share sessions.** Export or share a session URL so others can see what happened.
5. **Audit trail.** Track cost, token usage, and file changes per session and per message.
6. **Compaction.** When context gets too long, summarize old messages. The summarized version must be persisted so it survives restarts.

---

## Session Data Model

OpenCode's persistence layer has three main entities: Sessions, Messages, and Parts.

### Session

A session represents a single conversation thread. It contains metadata but not the messages themselves.

```typescript
// packages/opencode/src/session/index.ts
export const Info = z.object({
  id: Identifier.schema("session"),       // ULID-based ID
  slug: z.string(),                        // human-readable slug
  projectID: z.string(),                   // links to a project (git repo)
  directory: z.string(),                   // working directory
  parentID: Identifier.schema("session").optional(), // for child sessions (subagents)
  title: z.string(),                       // descriptive title (auto-generated)
  version: z.string(),                     // OpenCode version that created it
  summary: z.object({
    additions: z.number(),                 // total lines added
    deletions: z.number(),                 // total lines removed
    files: z.number(),                     // number of files changed
    diffs: Snapshot.FileDiff.array().optional(),
  }).optional(),
  share: z.object({
    url: z.string(),                       // public share URL
  }).optional(),
  permission: PermissionNext.Ruleset.optional(), // session-level permission overrides
  revert: z.object({                       // undo state
    messageID: z.string(),
    partID: z.string().optional(),
    snapshot: z.string().optional(),
    diff: z.string().optional(),
  }).optional(),
  time: z.object({
    created: z.number(),                   // epoch ms
    updated: z.number(),                   // epoch ms, updated on every message
    compacting: z.number().optional(),     // when compaction started
    archived: z.number().optional(),       // when session was archived
  }),
})
```

### Message

Messages are either user messages or assistant messages. They live in a flat list ordered by ID.

**User Message:**

```typescript
// packages/opencode/src/session/message-v2.ts
export const User = Base.extend({
  role: z.literal("user"),
  time: z.object({ created: z.number() }),
  agent: z.string(),                       // which agent handled this turn
  model: z.object({                        // which model was used
    providerID: z.string(),
    modelID: z.string(),
  }),
  system: z.string().optional(),           // system prompt snapshot
  tools: z.record(z.string(), z.boolean()).optional(), // which tools were available
  variant: z.string().optional(),          // model variant (e.g. "thinking")
  summary: z.object({                      // per-turn change summary
    title: z.string().optional(),
    body: z.string().optional(),
    diffs: Snapshot.FileDiff.array(),
  }).optional(),
})
```

**Assistant Message:**

```typescript
export const Assistant = Base.extend({
  role: z.literal("assistant"),
  time: z.object({
    created: z.number(),
    completed: z.number().optional(),
  }),
  error: z.discriminatedUnion("name", [   // if the turn failed
    AuthError.Schema,
    NamedError.Unknown.Schema,
    OutputLengthError.Schema,
    AbortedError.Schema,
    APIError.Schema,
  ]).optional(),
  parentID: z.string(),                    // links to the user message that triggered this
  modelID: z.string(),
  providerID: z.string(),
  agent: z.string(),
  path: z.object({                         // working directory context
    cwd: z.string(),
    root: z.string(),
  }),
  summary: z.boolean().optional(),         // true if this is a compaction summary
  cost: z.number(),                        // total cost in dollars
  tokens: z.object({                       // detailed token breakdown
    input: z.number(),
    output: z.number(),
    reasoning: z.number(),
    cache: z.object({
      read: z.number(),
      write: z.number(),
    }),
  }),
  finish: z.string().optional(),           // finish reason (e.g. "stop", "tool-calls")
})
```

The `parentID` field on assistant messages creates a user-message -> assistant-message pairing. This is important for forking: you can fork a session at any user message and all assistant messages linked to subsequent user messages are included.

### Parts

Parts are the atomic content units within a message. A single assistant message can contain many parts: text, reasoning, tool calls, snapshots, and more.

```typescript
export const Part = z.discriminatedUnion("type", [
  TextPart,           // streamed text output
  SubtaskPart,        // a spawned subagent task
  ReasoningPart,      // chain-of-thought reasoning (for models that support it)
  FilePart,           // attached files (images, code files, directories)
  ToolPart,           // a tool call with its state machine
  StepStartPart,      // marks the beginning of an LLM step (with snapshot hash)
  StepFinishPart,     // marks the end of an LLM step (with cost/token data)
  SnapshotPart,       // a filesystem snapshot reference
  PatchPart,          // changed files since last snapshot
  AgentPart,          // agent switching indicator
  RetryPart,          // records a retry attempt after an API error
  CompactionPart,     // marks a compaction boundary
])
```

Every part has a base shape:

```typescript
const PartBase = z.object({
  id: z.string(),           // part-level ULID
  sessionID: z.string(),
  messageID: z.string(),    // which message this part belongs to
})
```

### Tool Part State Machine

Tool parts have a state machine that tracks the lifecycle of a tool call:

```
pending  -->  running  -->  completed
                       -->  error
```

Each state carries different data:

```typescript
ToolStatePending   = { status: "pending", input: {}, raw: "" }
ToolStateRunning   = { status: "running", input: {}, title?, time: { start } }
ToolStateCompleted = { status: "completed", input: {}, output, title, metadata,
                       time: { start, end, compacted? }, attachments? }
ToolStateError     = { status: "error", input: {}, error, time: { start, end } }
```

The `compacted` timestamp on completed tools indicates that the output was cleared during pruning (see Compaction below). When converting to model messages, compacted tool outputs are replaced with `"[Old tool result content cleared]"`.

---

## Message IDs: ULIDs for Ordering

OpenCode uses **ULIDs** (Universally Unique Lexicographically Sortable Identifiers) for message and part IDs. A ULID looks like `01H5RJQE8YPNZ3TKFM2EGXB6V` -- it encodes a millisecond timestamp plus random bits.

Why ULIDs instead of UUIDs or auto-incrementing integers?

1. **Lexicographic sorting = chronological sorting.** You can sort messages by ID string comparison and get correct time ordering.
2. **No coordination needed.** No auto-increment counter, no database sequence. Multiple processes can generate IDs independently.
3. **Ascending and descending variants.** OpenCode uses `Identifier.ascending()` for messages (oldest first in sorted order) and `Identifier.descending()` for sessions (newest first when listing).

```typescript
// ID format examples:
Identifier.ascending("message")   // "message_01J8..."  (newer = larger)
Identifier.descending("session")  // "session_7E7Y..."  (newer = smaller, for reverse-chronological listing)
```

---

## Storage Strategy

OpenCode uses a **file-based storage module** backed by the local filesystem. Each entity is stored as a JSON file in a hierarchical key structure.

### Storage Keys

Storage operations use an array of strings as a key path. The key maps to a file path under the data directory:

```
Storage.write(["session", projectID, sessionID], data)
  --> ~/.local/share/opencode/storage/session/{projectID}/{sessionID}.json

Storage.write(["message", sessionID, messageID], data)
  --> ~/.local/share/opencode/storage/message/{sessionID}/{messageID}.json

Storage.write(["part", messageID, partID], data)
  --> ~/.local/share/opencode/storage/part/{messageID}/{partID}.json
```

### Core Operations

```typescript
Storage.write(key, data)     // Write JSON to file at key path
Storage.read<T>(key)         // Read and parse JSON from key path
Storage.update<T>(key, fn)   // Read, apply mutation function, write back
Storage.remove(key)          // Delete the file at key path
Storage.list(key)            // List all child keys (directory listing)
```

The `update()` function provides read-modify-write semantics:

```typescript
export async function update(id: string, editor: (session: Info) => void) {
  const result = await Storage.update<Info>(
    ["session", project.id, id],
    (draft) => {
      editor(draft)
      draft.time.updated = Date.now()
    },
  )
  Bus.publish(Event.Updated, { info: result })
  return result
}
```

### Why File-Based Storage?

OpenCode chose file-based storage (JSON files on disk) rather than SQLite or another database for several reasons:

- **Zero dependencies.** No database server, no native bindings, no migration tooling.
- **Inspectable.** Users can browse `~/.local/share/opencode/storage/` and read the JSON directly.
- **Git-friendly.** The hierarchical structure maps naturally to directories.
- **Portable.** Copying the data directory moves all data.

The tradeoff is that complex queries (e.g., "find all sessions that modified file X") require scanning, and concurrent writes need locking. For a single-user CLI tool, these tradeoffs are acceptable.

---

## Key Operations

### Create a Session

```typescript
export async function createNext(input: {
  id?: string
  title?: string
  parentID?: string
  directory: string
  permission?: PermissionNext.Ruleset
}) {
  const result: Info = {
    id: Identifier.descending("session", input.id),
    slug: Slug.create(),          // e.g. "crimson-falcon"
    version: Installation.VERSION,
    projectID: Instance.project.id,
    directory: input.directory,
    parentID: input.parentID,     // set for child sessions (subagents)
    title: input.title ?? createDefaultTitle(!!input.parentID),
    time: { created: Date.now(), updated: Date.now() },
  }
  await Storage.write(["session", Instance.project.id, result.id], result)
  Bus.publish(Event.Created, { info: result })
  return result
}
```

Session IDs use `Identifier.descending()` so that when you list sessions, the newest appears first (smallest ID string = most recent).

### List Messages for a Session

```typescript
export const messages = fn(
  z.object({
    sessionID: Identifier.schema("session"),
    limit: z.number().optional(),
  }),
  async (input) => {
    const result = [] as MessageV2.WithParts[]
    for await (const msg of MessageV2.stream(input.sessionID)) {
      if (input.limit && result.length >= input.limit) break
      result.push(msg)
    }
    result.reverse()
    return result
  },
)
```

`MessageV2.stream()` lists all message files for a session and yields each one along with its parts. The stream yields messages in reverse order (newest first), then the result is reversed to get chronological order.

### Get a Message with its Parts

```typescript
export const get = fn(
  z.object({
    sessionID: Identifier.schema("session"),
    messageID: Identifier.schema("message"),
  }),
  async (input): Promise<WithParts> => {
    return {
      info: await Storage.read<MessageV2.Info>(
        ["message", input.sessionID, input.messageID]
      ),
      parts: await parts(input.messageID),
    }
  },
)
```

The `WithParts` type bundles a message with all its parts. This is the primary data structure used throughout the UI and session processing.

### Fork a Session

Forking creates a new session with a copy of all messages up to a specified point:

```typescript
export const fork = fn(
  z.object({
    sessionID: Identifier.schema("session"),
    messageID: Identifier.schema("message").optional(), // fork point
  }),
  async (input) => {
    const original = await get(input.sessionID)
    const title = getForkedTitle(original.title)  // "My Session (fork #1)"
    const session = await createNext({ directory: Instance.directory, title })
    const msgs = await messages({ sessionID: input.sessionID })
    const idMap = new Map<string, string>()

    for (const msg of msgs) {
      if (input.messageID && msg.info.id >= input.messageID) break  // stop at fork point
      const newID = Identifier.ascending("message")
      idMap.set(msg.info.id, newID)

      const cloned = await updateMessage({
        ...msg.info,
        sessionID: session.id,
        id: newID,
        ...(parentID && { parentID }),  // remap parent references
      })

      for (const part of msg.parts) {
        await updatePart({
          ...part,
          id: Identifier.ascending("part"),
          messageID: cloned.id,
          sessionID: session.id,
        })
      }
    }
    return session
  },
)
```

The fork operation:
1. Creates a new session with a title like "Original Title (fork #1)".
2. Copies messages up to the fork point.
3. Generates new IDs for everything (messages, parts).
4. Remaps `parentID` references so assistant messages still point to their user messages.

---

## Session Summary

OpenCode tracks a running summary of what changed in each session:

```typescript
summary: {
  additions: z.number(),   // total lines added across all files
  deletions: z.number(),   // total lines removed
  files: z.number(),       // number of distinct files modified
  diffs: Snapshot.FileDiff.array().optional(),
}
```

The summary is computed by `SessionSummary.summarizeSession()`, which:

1. Collects all `PatchPart`s (which list changed files).
2. Finds the earliest `StepStartPart` snapshot and the latest `StepFinishPart` snapshot.
3. Runs a git diff between those two snapshots to compute additions, deletions, and per-file diffs.
4. Updates the session record.

Per-message summaries are also computed, so the UI can show what changed in each turn.

---

## Auto-Titling

New sessions start with a default title like "New session - 2025-01-15T10:30:00.000Z". After the first exchange, OpenCode uses a hidden `title` agent to generate a descriptive title.

```typescript
// In session/summary.ts (summarizeMessage function):
const agent = await Agent.get("title")
const stream = await LLM.stream({
  agent,
  model: agent.model
    ? await Provider.getModel(agent.model.providerID, agent.model.modelID)
    : await Provider.getSmallModel(userMsg.model.providerID)
      ?? await Provider.getModel(userMsg.model.providerID, userMsg.model.modelID),
  small: true,
  messages: [{
    role: "user",
    content: `The following is the text to summarize:\n<text>\n${textPart?.text}\n</text>`,
  }],
  ...
})
const result = await stream.text
userMsg.summary.title = result
await Session.updateMessage(userMsg)
```

The title agent uses a small, fast model (e.g., Haiku, GPT-4o-mini) and a dedicated prompt that instructs it to produce a short, descriptive title. The title is stored on the user message's `summary.title` field.

---

## Event-Driven Updates

All mutations publish events on the bus, so the UI can react in real time:

| Event | When |
|-------|------|
| `session.created` | A new session is created |
| `session.updated` | Session metadata changes (title, summary, share) |
| `session.deleted` | A session is removed |
| `session.diff` | File diffs are computed |
| `session.error` | An error occurs |
| `message.updated` | A message is created or modified |
| `message.removed` | A message is deleted |
| `message.part.updated` | A part is created, modified, or streamed |
| `message.part.removed` | A part is deleted |

The `message.part.updated` event includes an optional `delta` field for streaming text. This lets the UI append characters as they arrive rather than re-rendering the entire text.

---

## Building Your Own: Design Checklist

1. **Choose your storage backend.** File-based JSON is simplest. SQLite gives you queries. A KV store (like LevelDB) is a middle ground. For a CLI tool, avoid anything that requires a separate server process.

2. **Use sortable IDs.** ULIDs or similar time-based IDs eliminate the need for sequence counters and give you free chronological ordering.

3. **Separate messages from parts.** A single assistant turn can produce dozens of tool calls, text chunks, and reasoning blocks. Storing them as individual records lets you update them independently during streaming.

4. **Implement a state machine for tool calls.** pending -> running -> completed/error gives you clear lifecycle tracking. The UI can show spinners for running tools and results for completed ones.

5. **Track costs and tokens per message.** Users want to know how much a session cost. Store token counts and compute costs using the model's pricing.

6. **Support forking.** Copy messages with remapped IDs. This is one of the most powerful features for iterative development -- try a different approach without losing the original.

7. **Publish events for all mutations.** The UI needs real-time updates. An event bus decouples storage from rendering.

8. **Auto-title with a small model.** Do not make users name their sessions manually. Use a fast, cheap model to generate a title after the first exchange.

---

## Reference Files

| File | Purpose |
|------|---------|
| `packages/opencode/src/session/index.ts` | Session CRUD: create, get, list, fork, messages, update, remove |
| `packages/opencode/src/session/message-v2.ts` | Message and Part schemas, toModelMessages(), stream() |
| `packages/opencode/src/session/summary.ts` | Session and message summary computation, auto-titling |
| `packages/opencode/src/session/compaction.ts` | Context window compaction and pruning |
| `packages/opencode/src/session/processor.ts` | Stream processing: turns LLM output into persisted parts |
| `packages/opencode/src/storage/storage.ts` | Low-level file-based storage: read, write, update, list, remove |
| `packages/opencode/src/id/id.ts` | ULID-based identifier generation |
