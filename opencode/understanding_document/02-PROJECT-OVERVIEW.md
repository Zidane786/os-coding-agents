# Project Overview

## What OpenCode Is

OpenCode is an open-source, provider-agnostic AI coding agent that runs in your terminal. You launch it in a project directory, and it starts a conversation where an AI model can read your code, edit files, run shell commands, search the web, and perform multi-step tasks -- all while streaming results back to a terminal UI in real time.

It is similar in concept to Anthropic's Claude Code, but with several key differences:

| Feature | OpenCode | Claude Code |
|---------|----------|-------------|
| Source | Open source (MIT) | Closed source |
| LLM providers | 20+ providers (Anthropic, OpenAI, Google, Bedrock, OpenRouter, etc.) | Anthropic only |
| Architecture | Client/server (HTTP API + TUI/web/desktop clients) | Monolithic CLI |
| LSP integration | Built-in (diagnostics after edits) | No |
| UI options | Terminal TUI, Web app, Desktop app (Tauri) | Terminal only |
| Extension model | Plugins, MCP servers, custom agents/commands | MCP servers |
| Runtime | Bun | Node.js |

OpenCode's provider-agnostic design means you can switch between Claude, GPT, Gemini, or any supported model with a config change or keyboard shortcut. The client/server architecture means the same backend can power a terminal UI, a web dashboard, or a desktop application.

---

## Monorepo Structure

OpenCode is a monorepo managed by Turborepo with workspaces defined in the root `package.json`. All packages live under `packages/`:

```
packages/
  opencode/        The core package. Contains the CLI, server, agent loop,
                   tools, providers, config, storage, TUI, and everything
                   that makes OpenCode work. This is where 90% of the
                   interesting code lives.

  app/             Web application UI. A SolidJS web app that connects to
                   the OpenCode server and provides a browser-based interface.

  desktop/         Desktop application. A Tauri wrapper around the web app
                   that provides native desktop integration (system tray,
                   native menus, etc.).

  ui/              Shared UI components. SolidJS components used by both
                   the web app and the TUI.

  plugin/          Plugin SDK. Defines the plugin interface and types that
                   plugin authors use to extend OpenCode.

  sdk/             Client SDK. TypeScript SDK for programmatically
                   interacting with the OpenCode server API.

  util/            Shared utilities. Error types (NamedError), slug
                   generation, function helpers, and other small utilities
                   used across packages.

  web/             Web-related infrastructure (likely the hosted web
                   version at opencode.ai).

  console/         Admin console for enterprise deployments.

  containers/      Container definitions (Docker) for running OpenCode
                   in containerized environments.

  docs/            Documentation site source.

  enterprise/      Enterprise features (SSO, managed config, etc.).

  extensions/      Editor extensions (VS Code, etc.).

  function/        Serverless function handlers.

  identity/        Authentication/identity service.

  script/          Build and utility scripts shared across the monorepo.

  slack/           Slack integration package.
```

For understanding the core system, focus on `packages/opencode/`. Everything else is either a client, a deployment artifact, or an extension.

---

## Tech Stack

### Runtime and Language

- **Bun** -- JavaScript/TypeScript runtime. Provides fast startup, native TS execution, built-in bundler, fast file I/O, shell scripting, and SQLite support.
- **TypeScript** -- The entire codebase is TypeScript with strict typing.

### Frameworks

- **Hono** -- HTTP framework for the server. Lightweight, fast, middleware-based.
- **SolidJS** -- Reactive UI framework for both the TUI (via opentui) and web app.
- **opentui** (`@opentui/core`, `@opentui/solid`) -- Terminal UI rendering engine. Takes SolidJS components and renders them to the terminal.
- **yargs** -- CLI argument parsing and command routing.

### AI / LLM

- **Vercel AI SDK** (`ai` v5) -- Unified interface for 20+ LLM providers. Provides streaming, tool calling, object generation, and provider abstraction.
- **Provider SDKs** (`@ai-sdk/anthropic`, `@ai-sdk/openai`, `@ai-sdk/google`, etc.) -- Individual provider adapters that plug into the Vercel AI SDK.

### Data and Validation

- **Zod** (v4) -- Schema validation. Used for config parsing, API validation, event typing, data modeling.
- **Storage** -- JSON files on disk (not SQLite in the core CLI). Session data, messages, parts, and project info are stored as JSON files in XDG data directories.
- **JSONC** (`jsonc-parser`) -- Config file format (JSON with comments).

### Development Tools

- **Turborepo** -- Monorepo build orchestration.
- **Remeda** -- Functional utility library (data transformations).

### Code Intelligence

- **Ripgrep** (`rg`) -- Fast code search (shelled out as subprocess).
- **Tree-sitter** (`web-tree-sitter`) -- Code parsing.
- **LSP** (`vscode-jsonrpc`) -- Language server communication for diagnostics.

### File System

- **@parcel/watcher** -- Native file watching (primary).
- **chokidar** -- File watching (fallback).
- **xdg-basedir** -- Standard directory paths.

### Networking

- **MCP SDK** (`@modelcontextprotocol/sdk`) -- Model Context Protocol client.
- **ACP SDK** (`@agentclientprotocol/sdk`) -- Agent Client Protocol.
- **SSE** (via Hono streaming) -- Server-to-client event streaming.

---

## How to Run It

### Development Mode (TUI)

```bash
cd packages/opencode
bun dev
```

This runs `bun run --conditions=browser ./src/index.ts`, which starts the TUI. With no subcommand, the default command launches the terminal user interface. This boots the server in-process and opens the interactive chat UI.

### Development Mode (Headless Server)

```bash
cd packages/opencode
bun dev serve
```

This starts only the HTTP server without any UI. The server listens on port 4096 (by default) and exposes the full REST API. Clients (web app, desktop app, SDK) can connect to it.

### Production Binary

```bash
opencode          # Start TUI
opencode serve    # Start headless server
opencode run      # Non-interactive: send a prompt, get a response, exit
opencode web      # Start server and open web UI
opencode auth     # Configure provider authentication
opencode mcp      # Manage MCP servers
```

The production binary is built by `bun run script/build.ts` and placed at `packages/opencode/bin/opencode`.

### Other Commands

```bash
opencode models       # List available models
opencode debug        # Debug utilities (config, LSP, agents, etc.)
opencode export       # Export session data
opencode import       # Import session data
opencode stats        # Usage statistics
opencode github       # GitHub integration
opencode pr           # Pull request operations
opencode acp          # Agent Client Protocol server
```

---

## Client/Server Architecture

OpenCode follows a strict client/server split. The server handles all business logic; clients are thin display layers.

```
                    +------------------+
                    |    TUI Client    |  (SolidJS + opentui, in-process)
                    +--------+---------+
                             |
                             | HTTP + SSE
                             |
+------------------+  +------v---------+  +------------------+
|   Web Client     +-->                <--+  Desktop Client   |
| (SolidJS app at  |  |  Hono Server   |  |  (Tauri wrapper)  |
|  localhost:4096) |  |  (port 4096)   |  |                  |
+------------------+  +------+---------+  +------------------+
                             |
              +--------------+--------------+
              |              |              |
        +-----v----+  +-----v----+  +------v-----+
        |  Session  |  | Provider |  |   Storage   |
        |  Manager  |  |  Manager |  | (JSON files)|
        +-----+----+  +-----+----+  +------------+
              |              |
        +-----v----+  +-----v----+
        |   Agent   |  |   LLM    |
        |   Loop    |  | Streaming|
        +-----+----+  +----------+
              |
        +-----v----+
        |   Tools   |
        | (read,edit|
        |  bash,grep|
        |  etc.)    |
        +----------+
```

### The Server

The server (`packages/opencode/src/server/server.ts`) is a Hono HTTP application that:

1. **Exposes REST endpoints** for all operations: creating sessions, sending messages, listing models, reading config, managing MCP servers, etc.
2. **Streams events via SSE** on `GET /event` -- clients subscribe to this to receive real-time updates (new messages, tool call progress, status changes).
3. **Scopes requests to project directories** via the `x-opencode-directory` header or `directory` query parameter. Each request is processed within the appropriate `Instance.provide()` context.
4. **Serves the web UI** by proxying unmatched routes to `app.opencode.ai`.

### Default Port

The server tries port 4096 first. If that is taken, it falls back to a random available port. The port can be configured via the `server.port` config option or `--port` CLI flag.

### Authentication

The server supports optional basic auth via `OPENCODE_SERVER_PASSWORD` and `OPENCODE_SERVER_USERNAME` environment variables. When running locally, authentication is typically not needed.

### CORS

The server allows requests from `localhost`, `127.0.0.1`, `tauri://localhost`, and `*.opencode.ai`. Additional origins can be whitelisted via the `server.cors` config option.

### The TUI Client

When you run `opencode` with no subcommand, the TUI starts. It boots the server in-process (not as a separate process), then renders a SolidJS application to the terminal using opentui. The TUI communicates with the server via the same HTTP/SSE interface that external clients use, except the calls are in-process.

### The Web Client

Running `opencode web` starts the server and opens a browser tab. The web UI is a SolidJS application served from `app.opencode.ai` (proxied through the local server). It connects to the local server via HTTP and SSE.

### The SDK

The `@opencode-ai/sdk` package provides a typed TypeScript client for the server API. External applications can use it to programmatically control OpenCode.
