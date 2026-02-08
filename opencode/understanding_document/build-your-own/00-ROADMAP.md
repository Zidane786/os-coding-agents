# Build Your Own: Roadmap

This is the starting point for the "Build Your Own" guide series. These documents walk you through building an agentic coding CLI from scratch, using OpenCode as the reference implementation. By the end, you will have a tool that can read, write, and edit files, run shell commands, search code, and interact with any LLM -- all from the terminal.

---

## What You Will Build

A terminal-based coding agent that:

1. Accepts natural language instructions from the user
2. Sends those instructions (with a system prompt) to an LLM
3. Streams the LLM's response back in real time
4. Lets the LLM invoke tools -- read files, edit files, run bash commands, search code
5. Loops autonomously: the LLM keeps calling tools and reasoning until the task is done
6. Displays diffs, tool output, and status in the terminal

This is the same architecture used by OpenCode, Claude Code, Cursor Agent, Aider, and other agentic coding tools.

---

## Prerequisites

- **Runtime**: Node.js 20+ or Bun 1.1+ (OpenCode uses Bun, but the patterns translate to Node)
- **Language**: TypeScript (all examples and references use TypeScript)
- **LLM API access**: At least one provider -- Anthropic, OpenAI, Google, or any OpenAI-compatible endpoint
- **Basic understanding of**:
  - How LLM chat APIs work (messages, roles, tokens)
  - What tool calling / function calling is (the LLM can request that you run a function)
  - TypeScript async/await and generators

No prior experience with Vercel AI SDK, terminal UI frameworks, or LSP is needed. Each step introduces the relevant library when it becomes necessary.

---

## The 8 Steps

Each step builds on the previous one. Estimated complexity is relative (1 = straightforward, 3 = significant design decisions).

| Step | Document | What It Adds | Complexity | Key OpenCode Reference |
|------|----------|-------------|------------|----------------------|
| 1 | [Foundation: CLI Loop](./01-FOUNDATION-CLI-LOOP.md) | Read input, call LLM, display output, repeat | 1 | `packages/opencode/src/session/llm.ts`, `packages/opencode/src/session/system.ts` |
| 2 | [Tool Calling](./02-TOOL-CALLING.md) | Define tools (read, write, bash), agentic loop | 2 | `packages/opencode/src/tool/tool.ts`, `packages/opencode/src/tool/registry.ts` |
| 3 | [Streaming](./03-STREAMING.md) | Real-time token display, stream event handling | 2 | `packages/opencode/src/session/processor.ts` |
| 4 | [File Editing with Diffs](./04-FILE-EDITING-WITH-DIFFS.md) | Fuzzy matching, diff generation, file safety | 3 | `packages/opencode/src/tool/edit.ts`, `packages/opencode/src/file/time.ts` |
| 5 | Multi-Provider Support | Provider abstraction, model registry, API key management | 2 | `packages/opencode/src/provider/provider.ts` |
| 6 | Conversation Management | Sessions, message history, context window compaction | 3 | `packages/opencode/src/session/index.ts`, `packages/opencode/src/session/compaction.ts` |
| 7 | Permission System | Ask/allow/deny rules, per-tool permission checking | 2 | `packages/opencode/src/permission/next.ts` |
| 8 | Terminal UI | Full TUI with SolidJS + Ink, status bar, diff rendering | 3 | `packages/app/src/` |

Steps 1-4 are covered in this initial set of documents. Steps 5-8 are planned for future expansion.

---

## How OpenCode Serves as Reference

Every step points to specific source files in the OpenCode monorepo. The goal is not to copy OpenCode line-for-line, but to understand the patterns it uses and adapt them to your own design. Here is how the major source directories map to the build steps:

```
packages/opencode/src/
  index.ts              -- CLI entry point (yargs), Step 1
  session/
    llm.ts              -- The streamText() call, Step 1
    system.ts            -- System prompt construction, Step 1
    processor.ts         -- Stream event handling loop, Step 3
    prompt.ts            -- The main conversation loop, Steps 1-3
    message-v2.ts        -- Message type definitions, Step 1
    compaction.ts        -- Context window management, Step 6
  tool/
    tool.ts              -- Tool.define() pattern, Step 2
    registry.ts          -- Tool registration, Step 2
    read.ts              -- Read file tool, Step 2
    bash.ts              -- Bash command tool, Step 2
    edit.ts              -- Edit tool with fuzzy matching, Step 4
    write.ts             -- Write file tool, Step 2
    glob.ts              -- File search tool, Step 2
    grep.ts              -- Content search tool, Step 2
  provider/
    provider.ts          -- Provider abstraction, Step 5
  permission/
    next.ts              -- Permission system, Step 7
  file/
    time.ts              -- File timestamp tracking and locks, Step 4
  lsp/                   -- LSP integration (diagnostics after edit), Step 4
  agent/
    agent.ts             -- Agent definitions (build, plan, explore), Step 6
```

---

## Key Architectural Decisions to Make Early

Before you write any code, decide on these. Changing them later is expensive.

### 1. Language and Runtime

OpenCode uses **TypeScript on Bun**. Bun provides fast startup, native TypeScript execution, and a built-in file API. Node.js works too -- you just need `ts-node` or `tsx` for TypeScript, and `fs/promises` instead of `Bun.file()`.

Other viable choices: Python (with `asyncio`), Go, Rust. The LLM SDKs are most mature in TypeScript and Python.

### 2. LLM SDK

OpenCode uses the **Vercel AI SDK** (`ai` package on npm). It provides:

- A unified interface across providers (`LanguageModelV2`)
- Built-in streaming with `streamText()`
- Tool calling with automatic JSON schema validation
- Provider packages: `@ai-sdk/anthropic`, `@ai-sdk/openai`, `@ai-sdk/google`, etc.

Alternatives:
- **LangChain** -- heavier, more abstractions
- **Direct HTTP** -- maximum control, more boilerplate
- **LiteLLM** (Python) -- proxy that unifies provider APIs
- **Anthropic/OpenAI SDKs directly** -- simpler but locks you to one provider

The Vercel AI SDK is recommended for TypeScript projects because it handles the hard parts (streaming, tool calling, provider differences) while staying lightweight.

### 3. UI Framework

For a basic CLI, `process.stdout.write()` and `readline` are sufficient (Steps 1-4).

For a full terminal UI, OpenCode uses **SolidJS + Ink** (a React-like framework for terminal rendering). Alternatives:
- **Ink** alone (React-based terminal UI)
- **Blessed / neo-blessed** (older, widget-based)
- **Textual** (Python, rich terminal UI)
- **Bubbletea** (Go)

You do not need a TUI framework until Step 8. The first 4 steps work with plain stdout.

### 4. Storage

OpenCode stores sessions and messages in **SQLite** via Drizzle ORM. For a minimal version, you can start with in-memory arrays or JSON files. SQLite becomes valuable when you want:
- Persistent conversation history across restarts
- Multiple concurrent sessions
- Efficient querying of message history

### 5. Architecture: Monolith vs. Client/Server

OpenCode uses a **client/server** architecture -- the TUI is a client that communicates with a local HTTP server via Server-Sent Events. This enables multiple clients (CLI, TUI, web) to share the same session.

For Steps 1-4, a **monolith** (single process) is simpler and recommended. You can refactor to client/server later if you need it.

---

## Reading Order

Start with Step 1 and proceed in order. Each document:

1. Explains the concept
2. Shows minimal code to implement it
3. Points to the OpenCode source for the production version
4. Discusses trade-offs and alternatives

If you want to understand OpenCode's architecture before building, read the [Architecture document](../03-ARCHITECTURE.md) first. If you prefer learning by doing, jump straight to [Step 1: Foundation CLI Loop](./01-FOUNDATION-CLI-LOOP.md).
