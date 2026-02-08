# 12 - MCP Protocol Integration

This document explains how OpenCode integrates with the **Model Context Protocol (MCP)**. MCP is a standard protocol that lets AI applications connect to external tool providers. An MCP server exposes tools, resources, and prompts over a transport (stdio or HTTP), and OpenCode connects to these servers as a client, dynamically adding their tools to the agent's toolset.

---

## Table of Contents

1. [What MCP Does for OpenCode](#1-what-mcp-does-for-opencode)
2. [Transport Types](#2-transport-types)
3. [Configuration](#3-configuration)
4. [Connection Lifecycle](#4-connection-lifecycle)
5. [Tool Conversion -- MCP to AI SDK](#5-tool-conversion----mcp-to-ai-sdk)
6. [Status Tracking](#6-status-tracking)
7. [OAuth Authentication for Remote Servers](#7-oauth-authentication-for-remote-servers)
8. [Prompts and Resources](#8-prompts-and-resources)
9. [Dynamic Tool Updates](#9-dynamic-tool-updates)
10. [Timeout and Error Handling](#10-timeout-and-error-handling)
11. [Rebuilding This System](#11-rebuilding-this-system)

---

## 1. What MCP Does for OpenCode

Without MCP, OpenCode has a fixed set of built-in tools (bash, edit, read, write, glob, grep, etc.). MCP makes the tool set extensible at runtime. When you add an MCP server to your config, its tools appear alongside the built-in ones, and the LLM can call them just like any other tool.

Common MCP servers provide:
- Database query tools (SQL execution, schema inspection)
- Browser automation (Playwright, Puppeteer)
- API integrations (GitHub, Jira, Slack)
- File format tools (PDF parsing, image manipulation)
- Specialized search (documentation, code search services)

The MCP integration lives in `packages/opencode/src/mcp/index.ts`.

---

## 2. Transport Types

OpenCode supports three MCP transport types:

### Stdio Transport (local servers)

The server runs as a subprocess. Communication happens over stdin/stdout using JSON-RPC:

```typescript
const transport = new StdioClientTransport({
  stderr: "pipe",
  command: cmd,
  args,
  cwd: Instance.directory,
  env: {
    ...process.env,
    ...(cmd === "opencode" ? { BUN_BE_BUN: "1" } : {}),
    ...mcp.environment,
  },
})

// Capture stderr for logging
transport.stderr?.on("data", (chunk: Buffer) => {
  log.info(`mcp stderr: ${chunk.toString()}`, { key })
})
```

### Streamable HTTP Transport (remote servers, preferred)

Uses HTTP with streaming responses. This is the preferred transport for remote servers:

```typescript
const transport = new StreamableHTTPClientTransport(new URL(mcp.url), {
  authProvider,
  requestInit: mcp.headers ? { headers: mcp.headers } : undefined,
})
```

### SSE Transport (remote servers, fallback)

Uses Server-Sent Events. OpenCode tries StreamableHTTP first, falls back to SSE:

```typescript
const transport = new SSEClientTransport(new URL(mcp.url), {
  authProvider,
  requestInit: mcp.headers ? { headers: mcp.headers } : undefined,
})
```

---

## 3. Configuration

MCP servers are configured in `opencode.json` under the `mcp` key:

```jsonc
{
  "mcp": {
    // Local server -- runs as a subprocess
    "sqlite": {
      "type": "local",
      "command": ["uvx", "mcp-server-sqlite", "--db-path", "./mydb.sqlite"],
      "environment": {
        "SQLITE_EXTENSIONS": "true"
      },
      "timeout": 10000
    },

    // Remote server -- connects via HTTP
    "github-tools": {
      "type": "remote",
      "url": "https://mcp.example.com/github",
      "headers": {
        "Authorization": "Bearer {env:GITHUB_TOKEN}"
      },
      "enabled": true
    },

    // Remote server with OAuth
    "authenticated-service": {
      "type": "remote",
      "url": "https://mcp.example.com/service",
      "oauth": {
        "clientId": "my-client-id",
        "scope": "read write"
      }
    },

    // Disable a server without removing its config
    "disabled-server": {
      "type": "local",
      "command": ["some-server"],
      "enabled": false
    }
  }
}
```

The configuration schemas are defined with Zod:

```typescript
export const McpLocal = z.object({
  type: z.literal("local"),
  command: z.string().array(),
  environment: z.record(z.string(), z.string()).optional(),
  enabled: z.boolean().optional(),
  timeout: z.number().int().positive().optional(),
}).strict()

export const McpRemote = z.object({
  type: z.literal("remote"),
  url: z.string(),
  enabled: z.boolean().optional(),
  headers: z.record(z.string(), z.string()).optional(),
  oauth: z.union([McpOAuth, z.literal(false)]).optional(),
  timeout: z.number().int().positive().optional(),
}).strict()

export const Mcp = z.discriminatedUnion("type", [McpLocal, McpRemote])
```

---

## 4. Connection Lifecycle

MCP connections are managed as `Instance.state`, meaning they are lazily initialized per project directory and cleaned up on disposal.

### Initialization

```typescript
const state = Instance.state(
  async () => {
    const cfg = await Config.get()
    const config = cfg.mcp ?? {}
    const clients: Record<string, MCPClient> = {}
    const status: Record<string, Status> = {}

    await Promise.all(
      Object.entries(config).map(async ([key, mcp]) => {
        if (!isMcpConfigured(mcp)) return

        if (mcp.enabled === false) {
          status[key] = { status: "disabled" }
          return
        }

        const result = await create(key, mcp).catch(() => undefined)
        if (result?.mcpClient) clients[key] = result.mcpClient
        if (result) status[key] = result.status
      }),
    )

    return { status, clients }
  },
  // Cleanup function -- called on Instance.dispose()
  async (state) => {
    await Promise.all(
      Object.values(state.clients).map((client) => client.close().catch(() => {}))
    )
    pendingOAuthTransports.clear()
  },
)
```

### Connection Creation

The `create()` function handles both local and remote servers. For remote servers, it tries transports in order:

```typescript
async function create(key: string, mcp: Config.Mcp) {
  if (mcp.enabled === false) {
    return { mcpClient: undefined, status: { status: "disabled" } }
  }

  if (mcp.type === "remote") {
    // Try StreamableHTTP first, then SSE
    const transports = [
      { name: "StreamableHTTP", transport: new StreamableHTTPClientTransport(...) },
      { name: "SSE",            transport: new SSEClientTransport(...) },
    ]

    for (const { name, transport } of transports) {
      try {
        const client = new Client({ name: "opencode", version: Installation.VERSION })
        await withTimeout(client.connect(transport), mcp.timeout ?? DEFAULT_TIMEOUT)
        registerNotificationHandlers(client, key)
        return { mcpClient: client, status: { status: "connected" } }
      } catch (error) {
        if (error instanceof UnauthorizedError) {
          // Handle OAuth -- see section 7
          return { mcpClient: undefined, status: { status: "needs_auth" } }
        }
        // Try next transport
      }
    }
  }

  if (mcp.type === "local") {
    const [cmd, ...args] = mcp.command
    const transport = new StdioClientTransport({
      command: cmd, args, cwd: Instance.directory,
      env: { ...process.env, ...mcp.environment },
    })

    const client = new Client({ name: "opencode", version: Installation.VERSION })
    await withTimeout(client.connect(transport), mcp.timeout ?? DEFAULT_TIMEOUT)
    registerNotificationHandlers(client, key)
    return { mcpClient: client, status: { status: "connected" } }
  }
}
```

After connecting, the client immediately lists tools to verify the connection is working:

```typescript
const result = await withTimeout(mcpClient.listTools(), mcp.timeout ?? DEFAULT_TIMEOUT)
if (!result) {
  await mcpClient.close()
  return { mcpClient: undefined, status: { status: "failed", error: "Failed to get tools" } }
}
```

### Connect and Disconnect

Servers can be dynamically connected and disconnected at runtime:

```typescript
export async function connect(name: string) {
  const cfg = await Config.get()
  const mcp = cfg.mcp?.[name]
  const result = await create(name, { ...mcp, enabled: true })
  const s = await state()
  s.status[name] = result.status
  if (result.mcpClient) {
    // Close existing client if present to prevent memory leaks
    const existingClient = s.clients[name]
    if (existingClient) await existingClient.close().catch(() => {})
    s.clients[name] = result.mcpClient
  }
}

export async function disconnect(name: string) {
  const s = await state()
  const client = s.clients[name]
  if (client) {
    await client.close().catch(() => {})
    delete s.clients[name]
  }
  s.status[name] = { status: "disabled" }
}
```

---

## 5. Tool Conversion -- MCP to AI SDK

MCP tools use a JSON Schema-based format. OpenCode converts them to the Vercel AI SDK's `Tool` format:

```typescript
async function convertMcpTool(mcpTool: MCPToolDef, client: MCPClient, timeout?: number): Promise<Tool> {
  const inputSchema = mcpTool.inputSchema

  // Ensure schema is always "object" type with no additional properties
  const schema: JSONSchema7 = {
    ...(inputSchema as JSONSchema7),
    type: "object",
    properties: (inputSchema.properties ?? {}) as JSONSchema7["properties"],
    additionalProperties: false,
  }

  return dynamicTool({
    description: mcpTool.description ?? "",
    inputSchema: jsonSchema(schema),
    execute: async (args: unknown) => {
      return client.callTool(
        {
          name: mcpTool.name,
          arguments: (args || {}) as Record<string, unknown>,
        },
        CallToolResultSchema,
        {
          resetTimeoutOnProgress: true,
          timeout,
        },
      )
    },
  })
}
```

The `dynamicTool` from the AI SDK wraps the MCP tool call. When the LLM decides to call a tool, the AI SDK invokes `execute()`, which forwards the call to the MCP server via the client connection.

**Tool naming convention:** MCP tools are namespaced by server name to avoid conflicts:

```typescript
for (const mcpTool of toolsResult.tools) {
  const sanitizedClientName = clientName.replace(/[^a-zA-Z0-9_-]/g, "_")
  const sanitizedToolName = mcpTool.name.replace(/[^a-zA-Z0-9_-]/g, "_")
  result[sanitizedClientName + "_" + sanitizedToolName] = await convertMcpTool(mcpTool, client, timeout)
}
```

So a tool named `query` from a server named `sqlite` becomes `sqlite_query`.

---

## 6. Status Tracking

Each MCP server has a status that is tracked and exposed to the UI:

```typescript
export const Status = z.discriminatedUnion("status", [
  z.object({ status: z.literal("connected") }),
  z.object({ status: z.literal("disabled") }),
  z.object({ status: z.literal("failed"), error: z.string() }),
  z.object({ status: z.literal("needs_auth") }),
  z.object({ status: z.literal("needs_client_registration"), error: z.string() }),
])
```

| Status | Meaning |
|--------|---------|
| `connected` | Successfully connected, tools are available |
| `disabled` | Explicitly disabled in config (`enabled: false`) |
| `failed` | Connection failed (error message included) |
| `needs_auth` | Remote server requires OAuth authentication |
| `needs_client_registration` | OAuth requires a pre-registered client ID |

The `status()` function returns the status of all configured MCP servers:

```typescript
export async function status() {
  const s = await state()
  const cfg = await Config.get()
  const result: Record<string, Status> = {}
  for (const [key, mcp] of Object.entries(cfg.mcp ?? {})) {
    if (!isMcpConfigured(mcp)) continue
    result[key] = s.status[key] ?? { status: "disabled" }
  }
  return result
}
```

---

## 7. OAuth Authentication for Remote Servers

Remote MCP servers can require OAuth authentication. OpenCode supports the full OAuth 2.0 flow with PKCE, including dynamic client registration (RFC 7591).

### OAuth is enabled by default for remote servers

Unless explicitly disabled with `oauth: false`, remote servers get an OAuth provider:

```typescript
if (mcp.type === "remote") {
  const oauthDisabled = mcp.oauth === false
  if (!oauthDisabled) {
    authProvider = new McpOAuthProvider(key, mcp.url, {
      clientId: oauthConfig?.clientId,
      clientSecret: oauthConfig?.clientSecret,
      scope: oauthConfig?.scope,
    }, {
      onRedirect: async (url) => {
        log.info("oauth redirect requested", { key, url: url.toString() })
      },
    })
  }
}
```

### Authentication Flow

When a server returns `UnauthorizedError`, OpenCode initiates the OAuth flow:

1. **Start auth**: Generate a state parameter, create an auth provider, attempt connection to get the authorization URL.

```typescript
export async function startAuth(mcpName: string): Promise<{ authorizationUrl: string }> {
  await McpOAuthCallback.ensureRunning()  // Start local callback server

  // Generate CSRF-protection state
  const oauthState = Array.from(crypto.getRandomValues(new Uint8Array(32)))
    .map((b) => b.toString(16).padStart(2, "0")).join("")
  await McpAuth.updateOAuthState(mcpName, oauthState)

  const authProvider = new McpOAuthProvider(mcpName, mcpConfig.url, {...})
  const transport = new StreamableHTTPClientTransport(new URL(mcpConfig.url), { authProvider })

  try {
    const client = new Client({ name: "opencode", version: Installation.VERSION })
    await client.connect(transport)
    return { authorizationUrl: "" }  // Already authenticated
  } catch (error) {
    if (error instanceof UnauthorizedError && capturedUrl) {
      pendingOAuthTransports.set(mcpName, transport)
      return { authorizationUrl: capturedUrl.toString() }
    }
    throw error
  }
}
```

2. **Authenticate**: Open the browser, wait for the callback, exchange the code.

```typescript
export async function authenticate(mcpName: string): Promise<Status> {
  const { authorizationUrl } = await startAuth(mcpName)
  if (!authorizationUrl) return { status: "connected" }

  const oauthState = await McpAuth.getOAuthState(mcpName)

  // Register callback BEFORE opening browser (race condition prevention)
  const callbackPromise = McpOAuthCallback.waitForCallback(oauthState)

  try {
    await open(authorizationUrl)  // Open browser
  } catch {
    // Headless environment -- emit event for manual URL display
    Bus.publish(BrowserOpenFailed, { mcpName, url: authorizationUrl })
  }

  const code = await callbackPromise  // Wait for OAuth callback

  // Validate state to prevent CSRF
  const storedState = await McpAuth.getOAuthState(mcpName)
  if (storedState !== oauthState) throw new Error("OAuth state mismatch")

  return finishAuth(mcpName, code)
}
```

3. **Finish auth**: Exchange the authorization code, reconnect.

```typescript
export async function finishAuth(mcpName: string, authorizationCode: string): Promise<Status> {
  const transport = pendingOAuthTransports.get(mcpName)
  await transport.finishAuth(authorizationCode)
  await McpAuth.clearCodeVerifier(mcpName)

  // Reconnect with the new credentials
  pendingOAuthTransports.delete(mcpName)
  const result = await add(mcpName, mcpConfig)
  return result.status[mcpName]
}
```

### Toast Notifications

When auth is needed, the TUI shows a toast notification:

```typescript
if (error instanceof UnauthorizedError) {
  Bus.publish(TuiEvent.ToastShow, {
    title: "MCP Authentication Required",
    message: `Server "${key}" requires authentication. Run: opencode mcp auth ${key}`,
    variant: "warning",
    duration: 8000,
  })
}
```

---

## 8. Prompts and Resources

MCP servers can also expose **prompts** (reusable prompt templates) and **resources** (data the agent can read). OpenCode fetches and exposes these:

```typescript
export async function prompts() {
  const clientsSnapshot = await clients()
  const prompts = Object.fromEntries(
    (await Promise.all(
      Object.entries(clientsSnapshot).map(async ([clientName, client]) => {
        if (s.status[clientName]?.status !== "connected") return []
        return Object.entries((await fetchPromptsForClient(clientName, client)) ?? {})
      }),
    )).flat(),
  )
  return prompts
}
```

Prompts are namespaced similarly to tools: `clientName:promptName`.

Resources follow the same pattern:

```typescript
export async function readResource(clientName: string, resourceUri: string) {
  const client = clientsSnapshot[clientName]
  return await client.readResource({ uri: resourceUri })
}
```

---

## 9. Dynamic Tool Updates

MCP servers can notify the client that their tool list has changed. OpenCode registers a notification handler:

```typescript
function registerNotificationHandlers(client: MCPClient, serverName: string) {
  client.setNotificationHandler(ToolListChangedNotificationSchema, async () => {
    log.info("tools list changed notification received", { server: serverName })
    Bus.publish(ToolsChanged, { server: serverName })
  })
}
```

The `ToolsChanged` event propagates through the bus system, and the next time tools are requested (for the next LLM call), the fresh tool list is fetched.

---

## 10. Timeout and Error Handling

### Timeouts

All MCP operations have timeouts:

```typescript
const DEFAULT_TIMEOUT = 30_000  // 30 seconds

// Connection timeout
await withTimeout(client.connect(transport), mcp.timeout ?? DEFAULT_TIMEOUT)

// Tool list timeout
await withTimeout(mcpClient.listTools(), mcp.timeout ?? DEFAULT_TIMEOUT)

// Tool call timeout (per call, resets on progress)
return client.callTool(
  { name: mcpTool.name, arguments: args },
  CallToolResultSchema,
  { resetTimeoutOnProgress: true, timeout },
)
```

The `resetTimeoutOnProgress: true` option is important for long-running tools -- as long as the server sends progress notifications, the timeout resets.

### Error Recovery

When a tool listing fails for a connected server, the server is marked as failed and removed from the active clients:

```typescript
const toolsResult = await client.listTools().catch((e) => {
  s.status[clientName] = { status: "failed", error: e.message }
  delete s.clients[clientName]
  return undefined
})
```

This prevents broken servers from blocking the agent loop.

---

## 11. Rebuilding This System

To build MCP integration into your own coding agent:

**1. Use the official MCP SDK:**
```
npm install @modelcontextprotocol/sdk
```

**2. Support at minimum the stdio transport** -- this is what most MCP servers use. The HTTP transports are important for remote/cloud-hosted servers.

**3. Tool naming must be collision-free.** OpenCode prefixes tools with the server name (`sqlite_query`). Without this, two servers providing a `search` tool would collide.

**4. Handle the full lifecycle:**
- Initialize connections in parallel (all servers at once).
- Track status per server so the UI can show connection state.
- Clean up connections on disposal.
- Support dynamic connect/disconnect without restarting.

**5. OAuth is complex but important.** If you want to support remote MCP servers, you need:
- A local callback server to receive the OAuth redirect.
- PKCE support (code verifier/challenge).
- State parameter for CSRF protection.
- Graceful handling of headless environments (display URL for manual auth).

**6. Timeout all operations.** MCP servers can hang. Use `withTimeout()` on connects, tool lists, and tool calls. The `resetTimeoutOnProgress` pattern is valuable for long-running tools.

**Files to study:**
- `/packages/opencode/src/mcp/index.ts` -- Main MCP namespace (all connection, tool, and auth logic)
- `/packages/opencode/src/mcp/oauth-provider.ts` -- OAuth provider implementation
- `/packages/opencode/src/mcp/oauth-callback.ts` -- Local OAuth callback server
- `/packages/opencode/src/mcp/auth.ts` -- Token storage and management
- `/packages/opencode/src/config/config.ts` -- MCP configuration schemas (McpLocal, McpRemote)
