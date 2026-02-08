# 13 - ACP Protocol Integration

This document explains how OpenCode integrates with the **Agent Client Protocol (ACP)**. While MCP connects OpenCode to external tool providers, ACP works in the opposite direction: it lets external clients (like VS Code extensions) connect to OpenCode and use it as an AI agent backend. ACP is the protocol that enables editor integrations.

---

## Table of Contents

1. [What ACP Does for OpenCode](#1-what-acp-does-for-opencode)
2. [Architecture: ACP vs OpenCode Internals](#2-architecture-acp-vs-opencode-internals)
3. [The ACP Agent Class](#3-the-acp-agent-class)
4. [Session Management](#4-session-management)
5. [The Event Subscription Loop](#5-the-event-subscription-loop)
6. [Permission Handling](#6-permission-handling)
7. [Content Conversion -- Messages and Parts](#7-content-conversion----messages-and-parts)
8. [Mode and Model Management](#8-mode-and-model-management)
9. [Tool Kind Mapping](#9-tool-kind-mapping)
10. [Usage Tracking](#10-usage-tracking)
11. [Rebuilding This System](#11-rebuilding-this-system)

---

## 1. What ACP Does for OpenCode

ACP allows external applications to use OpenCode as a backend agent. The primary use case is the **VS Code extension** (`sdks/vscode/`), which provides a chat panel in the editor that talks to OpenCode via ACP.

The flow is:

```
+------------------+         ACP Protocol         +------------------+
|  VS Code ext     | <=========================> |  OpenCode        |
|  (ACP Client)    |    JSON-RPC over stdio      |  (ACP Agent)     |
|                  |                              |                  |
|  - Chat panel    |    initialize                |  - Session mgmt  |
|  - File diffs    |    newSession                |  - LLM calls     |
|  - Permissions   |    prompt                    |  - Tool execution|
|  - Tool display  |    cancel                    |  - Permissions   |
+------------------+    sessionUpdate events      +------------------+
```

Without ACP, OpenCode's agent capabilities are only accessible via the TUI or the HTTP API. ACP provides a standardized protocol for rich editor integration.

---

## 2. Architecture: ACP vs OpenCode Internals

The ACP integration has three files in `packages/opencode/src/acp/`:

| File | Purpose |
|------|---------|
| `agent.ts` | The `ACP.Agent` class that implements the ACP agent interface |
| `session.ts` | `ACPSessionManager` that maps ACP sessions to OpenCode sessions |
| `types.ts` | Type definitions for ACP session state and config |

The ACP agent does not directly access OpenCode internals. Instead, it communicates through the **OpenCode SDK client** (`@opencode-ai/sdk/v2`), the same SDK that the TUI uses. This means ACP is a thin adapter between the ACP protocol and OpenCode's HTTP API:

```
ACP Client  --(ACP Protocol)-->  ACP.Agent  --(OpenCode SDK)-->  OpenCode Server
```

### Type Definitions

```typescript
// types.ts
export interface ACPSessionState {
  id: string
  cwd: string
  mcpServers: McpServer[]
  createdAt: Date
  model?: {
    providerID: string
    modelID: string
  }
  variant?: string
  modeId?: string
}

export interface ACPConfig {
  sdk: OpencodeClient
  defaultModel?: {
    providerID: string
    modelID: string
  }
}
```

---

## 3. The ACP Agent Class

The `ACP.Agent` class implements the `ACPAgent` interface from `@agentclientprotocol/sdk`. It handles all protocol methods:

```typescript
export class Agent implements ACPAgent {
  private connection: AgentSideConnection
  private config: ACPConfig
  private sdk: OpencodeClient
  private sessionManager: ACPSessionManager
  private eventAbort = new AbortController()

  constructor(connection: AgentSideConnection, config: ACPConfig) {
    this.connection = connection
    this.config = config
    this.sdk = config.sdk
    this.sessionManager = new ACPSessionManager(this.sdk)
    this.startEventSubscription()  // Start listening for OpenCode events
  }
```

### Initialize

The first method called by an ACP client. Returns capabilities and auth methods:

```typescript
async initialize(params: InitializeRequest): Promise<InitializeResponse> {
  const authMethod: AuthMethod = {
    description: "Run `opencode auth login` in the terminal",
    name: "Login with opencode",
    id: "opencode-login",
  }

  // If client supports terminal-auth capability, provide command info
  if (params.clientCapabilities?._meta?.["terminal-auth"] === true) {
    authMethod._meta = {
      "terminal-auth": {
        command: "opencode",
        args: ["auth", "login"],
        label: "OpenCode Login",
      },
    }
  }

  return {
    protocolVersion: 1,
    agentCapabilities: {
      loadSession: true,
      mcpCapabilities: { http: true, sse: true },
      promptCapabilities: { embeddedContext: true, image: true },
      sessionCapabilities: { fork: {}, list: {}, resume: {} },
    },
    authMethods: [authMethod],
    agentInfo: { name: "OpenCode", version: Installation.VERSION },
  }
}
```

### Prompt

The core method -- sends a user message and waits for the response:

```typescript
async prompt(params: PromptRequest) {
  const sessionID = params.sessionId
  const session = this.sessionManager.get(sessionID)
  const model = session.model ?? (await defaultModel(this.config, session.cwd))
  const agent = session.modeId ?? (await AgentModule.defaultAgent())

  // Convert ACP prompt parts to OpenCode format
  const parts = []
  for (const part of params.prompt) {
    switch (part.type) {
      case "text":
        const audience = part.annotations?.audience
        const forAssistant = audience?.length === 1 && audience[0] === "assistant"
        const forUser = audience?.length === 1 && audience[0] === "user"
        parts.push({
          type: "text",
          text: part.text,
          ...(forAssistant && { synthetic: true }),
          ...(forUser && { ignored: true }),
        })
        break
      case "image":
        parts.push({
          type: "file",
          url: `data:${part.mimeType};base64,${part.data}`,
          filename: "image",
          mime: part.mimeType,
        })
        break
      case "resource_link":
        parts.push(parseUri(part.uri))
        break
      case "resource":
        // Handle text and blob resources
        break
    }
  }

  // Check if this is a /command
  const cmd = extractCommand(parts)

  if (!cmd) {
    // Regular prompt
    const response = await this.sdk.session.prompt({
      sessionID, model, variant, parts, agent, directory,
    })
    await sendUsageUpdate(this.connection, this.sdk, sessionID, directory)
    return { stopReason: "end_turn", usage: buildUsage(response.data.info) }
  }

  // Handle /commands (e.g., /compact)
  if (cmd.name === "compact") {
    await this.sdk.session.summarize({ sessionID, directory, ... })
  } else {
    const response = await this.sdk.session.command({
      sessionID, command: cmd.name, arguments: cmd.args, model, agent, directory,
    })
  }

  return { stopReason: "end_turn" }
}
```

### Cancel

Aborts a running session:

```typescript
async cancel(params: CancelNotification) {
  const session = this.sessionManager.get(params.sessionId)
  await this.config.sdk.session.abort({
    sessionID: params.sessionId,
    directory: session.cwd,
  })
}
```

---

## 4. Session Management

The `ACPSessionManager` (`packages/opencode/src/acp/session.ts`) maps ACP sessions to OpenCode sessions. It is an in-memory store:

```typescript
export class ACPSessionManager {
  private sessions = new Map<string, ACPSessionState>()
  private sdk: OpencodeClient

  async create(cwd: string, mcpServers: McpServer[], model?): Promise<ACPSessionState> {
    // Create an OpenCode session via the SDK
    const session = await this.sdk.session.create({
      title: `ACP Session ${crypto.randomUUID()}`,
      directory: cwd,
    }).then((x) => x.data!)

    const state: ACPSessionState = {
      id: session.id,
      cwd,
      mcpServers,
      createdAt: new Date(),
      model,
    }
    this.sessions.set(session.id, state)
    return state
  }

  async load(sessionId, cwd, mcpServers, model): Promise<ACPSessionState> {
    // Load an existing OpenCode session
    const session = await this.sdk.session.get({ sessionID: sessionId, directory: cwd }).then((x) => x.data!)
    const state: ACPSessionState = {
      id: sessionId, cwd, mcpServers,
      createdAt: new Date(session.time.created),
      model,
    }
    this.sessions.set(sessionId, state)
    return state
  }

  get(sessionId: string): ACPSessionState {
    const session = this.sessions.get(sessionId)
    if (!session) throw RequestError.invalidParams(`Session not found: ${sessionId}`)
    return session
  }

  setModel(sessionId, model) { ... }
  setVariant(sessionId, variant) { ... }
  setMode(sessionId, modeId) { ... }
}
```

The session manager also stores per-session state that ACP needs but OpenCode does not track (like variant selection and mode selection).

---

## 5. The Event Subscription Loop

The ACP agent subscribes to OpenCode events and forwards relevant ones to the ACP client. This is how the editor gets real-time updates (streaming text, tool progress, etc.):

```typescript
private async runEventSubscription() {
  while (true) {
    if (this.eventAbort.signal.aborted) return
    const events = await this.sdk.global.event({ signal: this.eventAbort.signal })
    for await (const event of events.stream) {
      if (this.eventAbort.signal.aborted) return
      await this.handleEvent(event.payload)
    }
  }
}
```

The `handleEvent` method processes each event type:

### Message Part Updates

```typescript
case "message.part.updated": {
  const part = props.part
  const session = this.sessionManager.tryGet(part.sessionID)
  if (!session) return  // Not our session

  if (part.type === "tool") {
    switch (part.state.status) {
      case "pending":
        await this.connection.sessionUpdate({
          sessionId, update: {
            sessionUpdate: "tool_call",
            toolCallId: part.callID,
            title: part.tool,
            kind: toToolKind(part.tool),
            status: "pending",
          },
        })
        break

      case "running":
        await this.connection.sessionUpdate({
          sessionId, update: {
            sessionUpdate: "tool_call_update",
            toolCallId: part.callID,
            status: "in_progress",
            kind: toToolKind(part.tool),
            locations: toLocations(part.tool, part.state.input),
            rawInput: part.state.input,
          },
        })
        break

      case "completed":
        // Include diff content for edit operations
        const content: ToolCallContent[] = [
          { type: "content", content: { type: "text", text: part.state.output } },
        ]
        if (toToolKind(part.tool) === "edit") {
          content.push({
            type: "diff",
            path: part.state.input.filePath,
            oldText: part.state.input.oldString,
            newText: part.state.input.newString,
          })
        }
        // ... send tool_call_update with completed status
        break

      case "error":
        // ... send tool_call_update with failed status
        break
    }
  }

  if (part.type === "text") {
    // Stream text chunks to the editor
    await this.connection.sessionUpdate({
      sessionId, update: {
        sessionUpdate: "agent_message_chunk",
        content: { type: "text", text: delta },
      },
    })
  }

  if (part.type === "reasoning") {
    // Stream thinking/reasoning chunks
    await this.connection.sessionUpdate({
      sessionId, update: {
        sessionUpdate: "agent_thought_chunk",
        content: { type: "text", text: delta },
      },
    })
  }
}
```

---

## 6. Permission Handling

When OpenCode needs permission to execute a tool (e.g., file edit, bash command), it publishes a `permission.asked` event. The ACP agent converts this to an ACP permission request:

```typescript
case "permission.asked": {
  const permission = event.properties
  const session = this.sessionManager.tryGet(permission.sessionID)
  if (!session) return

  // Queue permissions per session to avoid concurrent permission dialogs
  const prev = this.permissionQueues.get(permission.sessionID) ?? Promise.resolve()
  const next = prev.then(async () => {
    const res = await this.connection.requestPermission({
      sessionId: permission.sessionID,
      toolCall: {
        toolCallId: permission.tool?.callID ?? permission.id,
        status: "pending",
        title: permission.permission,
        rawInput: permission.metadata,
        kind: toToolKind(permission.permission),
        locations: toLocations(permission.permission, permission.metadata),
      },
      options: [
        { optionId: "once",   kind: "allow_once",   name: "Allow once" },
        { optionId: "always", kind: "allow_always",  name: "Always allow" },
        { optionId: "reject", kind: "reject_once",   name: "Reject" },
      ],
    })

    // For edit permissions that are approved, send the file content to the editor
    if (res.outcome.optionId !== "reject" && permission.permission === "edit") {
      const filepath = permission.metadata?.filepath
      const diff = permission.metadata?.diff
      const content = await Bun.file(filepath).text()
      const newContent = applyPatch(content, diff)  // Apply unified diff

      if (newContent) {
        this.connection.writeTextFile({
          sessionId: session.id,
          path: filepath,
          content: newContent,
        })
      }
    }

    // Reply to OpenCode with the permission decision
    await this.sdk.permission.reply({
      requestID: permission.id,
      reply: res.outcome.optionId,  // "once" | "always" | "reject"
      directory: session.cwd,
    })
  })

  this.permissionQueues.set(permission.sessionID, next)
}
```

The permission queue is important: it ensures that within a single session, permission requests are handled one at a time, preventing the editor from showing multiple overlapping permission dialogs.

---

## 7. Content Conversion -- Messages and Parts

ACP uses different content types than OpenCode internally. The agent converts between them in both directions.

### ACP to OpenCode (prompt input)

```typescript
// Text with audience annotations
case "text":
  const audience = part.annotations?.audience
  const forAssistant = audience?.length === 1 && audience[0] === "assistant"
  const forUser = audience?.length === 1 && audience[0] === "user"
  parts.push({
    type: "text",
    text: part.text,
    ...(forAssistant && { synthetic: true }),  // System-injected context
    ...(forUser && { ignored: true }),          // User-only context
  })
  break

// Images (base64 data URL)
case "image":
  parts.push({
    type: "file",
    url: `data:${part.mimeType};base64,${part.data}`,
    filename: "image",
    mime: part.mimeType,
  })
  break

// File references
case "resource_link":
  parts.push(parseUri(part.uri))  // Convert file://, zed:// URIs
  break

// Embedded resources
case "resource":
  if ("text" in resource) {
    parts.push({ type: "text", text: resource.text })
  } else if ("blob" in resource) {
    parts.push({ type: "file", url: `data:${resource.mimeType};base64,${resource.blob}`, ... })
  }
  break
```

### OpenCode to ACP (session replay)

When loading an existing session, the agent replays all messages to the ACP client:

```typescript
private async processMessage(message: SessionMessageResponse) {
  for (const part of message.parts) {
    if (part.type === "text") {
      const audience = part.synthetic ? ["assistant"] : part.ignored ? ["user"] : undefined
      await this.connection.sessionUpdate({
        sessionId, update: {
          sessionUpdate: message.info.role === "user" ? "user_message_chunk" : "agent_message_chunk",
          content: {
            type: "text",
            text: part.text,
            ...(audience && { annotations: { audience } }),
          },
        },
      })
    }

    if (part.type === "file") {
      // Convert OpenCode file parts back to ACP format
      if (url.startsWith("file://")) {
        // Local file -> resource_link
        await this.connection.sessionUpdate({ ... content: { type: "resource_link", uri: url } })
      } else if (url.startsWith("data:") && mime.startsWith("image/")) {
        // Base64 image -> image block
        await this.connection.sessionUpdate({ ... content: { type: "image", data: base64Data } })
      } else if (url.startsWith("data:")) {
        // Other data -> resource
        await this.connection.sessionUpdate({ ... content: { type: "resource", resource: { ... } } })
      }
    }

    if (part.type === "tool") {
      // Replay tool calls with their final status
      // (pending, running, completed, error)
    }

    if (part.type === "reasoning") {
      // Replay thinking chunks
      await this.connection.sessionUpdate({ ... sessionUpdate: "agent_thought_chunk", ... })
    }
  }
}
```

### Todo List Conversion

When the `todowrite` tool completes, the agent converts todo items to ACP plan entries:

```typescript
if (part.tool === "todowrite") {
  const parsedTodos = z.array(Todo.Info).safeParse(JSON.parse(part.state.output))
  if (parsedTodos.success) {
    await this.connection.sessionUpdate({
      sessionId, update: {
        sessionUpdate: "plan",
        entries: parsedTodos.data.map((todo) => ({
          priority: "medium",
          status: todo.status === "cancelled" ? "completed" : todo.status,
          content: todo.content,
        })),
      },
    })
  }
}
```

---

## 8. Mode and Model Management

ACP clients can switch models and modes (agents). The agent maps between ACP concepts and OpenCode concepts.

### Modes = Agents

In ACP terminology, a "mode" corresponds to an OpenCode "agent" (primary agents like "build" and "plan"):

```typescript
private async loadAvailableModes(directory: string): Promise<ModeOption[]> {
  const agents = await this.config.sdk.app.agents({ directory }).then((resp) => resp.data!)
  return agents
    .filter((agent) => agent.mode !== "subagent" && !agent.hidden)
    .map((agent) => ({
      id: agent.name,
      name: agent.name,
      description: agent.description,
    }))
}

async setSessionMode(params: SetSessionModeRequest) {
  const session = this.sessionManager.get(params.sessionId)
  const availableModes = await this.loadAvailableModes(session.cwd)
  if (!availableModes.some((mode) => mode.id === params.modeId)) {
    throw new Error(`Agent not found: ${params.modeId}`)
  }
  this.sessionManager.setMode(params.sessionId, params.modeId)
}
```

### Model Selection with Variants

Models can have variants (e.g., "high" thinking for claude-sonnet-4). The ACP agent parses model IDs that may include variants:

```typescript
function parseModelSelection(modelId, providers) {
  const parsed = Provider.parseModel(modelId)  // "anthropic/claude-sonnet-4"
  const provider = providers.find((p) => p.id === parsed.providerID)

  // Check if modelID exists directly
  if (provider?.models[parsed.modelID]) {
    return { model: parsed, variant: undefined }
  }

  // Try extracting variant: "anthropic/claude-sonnet-4/high"
  const segments = parsed.modelID.split("/")
  if (segments.length > 1) {
    const candidateVariant = segments[segments.length - 1]
    const baseModelId = segments.slice(0, -1).join("/")
    if (provider?.models[baseModelId]?.variants?.[candidateVariant]) {
      return { model: { providerID: parsed.providerID, modelID: baseModelId }, variant: candidateVariant }
    }
  }

  return { model: parsed, variant: undefined }
}
```

### Default Model Resolution

When no model is specified, the agent follows a priority chain:

```typescript
async function defaultModel(config: ACPConfig, cwd?: string) {
  // 1. Use config's default model if set
  if (config.defaultModel) return config.defaultModel

  // 2. Check opencode.json for configured model
  const specified = await sdk.config.get({ directory }).then(cfg => {
    if (cfg.model) return Provider.parseModel(cfg.model)
  })

  // 3. Validate against available providers
  if (specified && providers.find(p => p.id === specified.providerID)?.models[specified.modelID]) {
    return specified
  }

  // 4. Try OpenCode provider's best model
  const opencodeProvider = providers.find(p => p.id === "opencode")
  if (opencodeProvider?.models["big-pickle"]) {
    return { providerID: "opencode", modelID: "big-pickle" }
  }

  // 5. Fall back to best available model across all providers
  const [best] = Provider.sort(providers.flatMap(p => Object.values(p.models)))
  if (best) return { providerID: best.providerID, modelID: best.id }

  // 6. Last resort
  return { providerID: "opencode", modelID: "big-pickle" }
}
```

---

## 9. Tool Kind Mapping

ACP uses tool "kinds" for UI categorization. OpenCode maps its tool names to ACP kinds:

```typescript
function toToolKind(toolName: string): ToolKind {
  const tool = toolName.toLocaleLowerCase()
  switch (tool) {
    case "bash":                        return "execute"
    case "webfetch":                    return "fetch"
    case "edit":
    case "patch":
    case "write":                       return "edit"
    case "grep":
    case "glob":
    case "context7_resolve_library_id":
    case "context7_get_library_docs":   return "search"
    case "list":
    case "read":                        return "read"
    default:                            return "other"
  }
}
```

Tool locations are also extracted for the editor to show relevant file paths:

```typescript
function toLocations(toolName: string, input: Record<string, any>): { path: string }[] {
  switch (toolName.toLocaleLowerCase()) {
    case "read":
    case "edit":
    case "write":
      return input["filePath"] ? [{ path: input["filePath"] }] : []
    case "glob":
    case "grep":
    case "list":
      return input["path"] ? [{ path: input["path"] }] : []
    default:
      return []
  }
}
```

---

## 10. Usage Tracking

After each prompt or session operation, the agent sends a usage update to the ACP client so the editor can display token counts and costs:

```typescript
async function sendUsageUpdate(connection, sdk, sessionID, directory) {
  const messages = await sdk.session.messages({ sessionID, directory })
  const assistantMessages = messages.filter(m => m.info.role === "assistant")
  const lastAssistant = assistantMessages[assistantMessages.length - 1]
  if (!lastAssistant) return

  const msg = lastAssistant.info
  const size = await getContextLimit(sdk, msg.providerID, msg.modelID, directory)
  if (!size) return

  const used = msg.tokens.input + (msg.tokens.cache?.read ?? 0)
  const totalCost = assistantMessages.reduce((sum, m) => sum + m.info.cost, 0)

  await connection.sessionUpdate({
    sessionId: sessionID,
    update: {
      sessionUpdate: "usage_update",
      used,
      size,
      cost: { amount: totalCost, currency: "USD" },
    },
  })
}
```

The `buildUsage` function converts OpenCode token counts to ACP format:

```typescript
const buildUsage = (msg: AssistantMessage): Usage => ({
  totalTokens: msg.tokens.input + msg.tokens.output + msg.tokens.reasoning
    + (msg.tokens.cache?.read ?? 0) + (msg.tokens.cache?.write ?? 0),
  inputTokens: msg.tokens.input,
  outputTokens: msg.tokens.output,
  thoughtTokens: msg.tokens.reasoning || undefined,
  cachedReadTokens: msg.tokens.cache?.read || undefined,
  cachedWriteTokens: msg.tokens.cache?.write || undefined,
})
```

---

## 11. Rebuilding This System

If you want to expose your coding agent to editor extensions via ACP:

**1. Use the ACP SDK:**
```
npm install @agentclientprotocol/sdk
```

**2. Implement the Agent interface.** At minimum you need:
- `initialize()` -- return capabilities
- `newSession()` -- create a session
- `prompt()` -- handle user messages
- `cancel()` -- abort running operations

**3. Design your content conversion layer carefully.** The biggest complexity is mapping between your internal message format and ACP's content types (TextContent, ImageContent, ResourceContent, ToolCallContent, DiffContent). Get this right and everything else follows.

**4. Stream events in real-time.** ACP clients expect live updates as the agent works. You need:
- `agent_message_chunk` for streaming text
- `agent_thought_chunk` for streaming reasoning
- `tool_call` / `tool_call_update` for tool lifecycle
- `usage_update` for token counts
- `plan` for todo/plan updates

**5. Handle permissions bidirectionally.** When your agent needs permission (file edit, command execution), forward the request to the ACP client and wait for the response. Queue permission requests per session to avoid UI conflicts.

**6. Support session replay.** When a client loads an existing session, replay all historical messages so the editor can rebuild its state. This is the `processMessage()` method.

**7. Map your agents to ACP modes.** ACP uses "modes" for different agent behaviors. If your system has agents (build, plan, explore), expose them as modes.

**Files to study:**
- `/packages/opencode/src/acp/agent.ts` -- Main ACP agent implementation (1674 lines)
- `/packages/opencode/src/acp/session.ts` -- Session manager mapping ACP to OpenCode sessions
- `/packages/opencode/src/acp/types.ts` -- Type definitions
- `/sdks/vscode/` -- VS Code extension (the ACP client side)
