# Understanding OpenCode

This document set is a comprehensive educational guide to the OpenCode project -- an open-source, provider-agnostic AI coding agent CLI. It is written for someone who wants to understand OpenCode deeply enough to build their own agentic coding CLI from scratch.

OpenCode is a production-grade system with a client/server architecture, support for 20+ LLM providers, a terminal UI built with SolidJS, file editing tools, code search, LSP integration, and a plugin system. These documents decompose that system into understandable pieces.

---

## Learning Path

If you are new to the project, read the documents in this order:

1. **Glossary** -- Learn the vocabulary first. Every technical term, library, and concept used in OpenCode is defined here. Refer back to it whenever you encounter an unfamiliar term.
2. **Project Overview** -- Understand what OpenCode is, how it compares to similar tools, the monorepo layout, the tech stack, and how to run it.
3. **Architecture** -- Dive into the internal architecture: entry point, bootstrap sequence, client/server split, event bus, data flow from user message to LLM response, storage, and the Instance pattern.
4. **Core Concepts** (04-09) -- Deep dives into each major subsystem: the agent loop, tool system, file editing, LLM providers, permissions, and session management.
5. **Infrastructure** (10-13) -- Supporting systems: config loading, TUI rendering, MCP protocol, and ACP protocol.
6. **Build Your Own** (00-08) -- Step-by-step guide to building your own agentic coding CLI, in order from simplest to most advanced.

---

## Table of Contents

### Foundation

| # | Document | Description |
|---|----------|-------------|
| 00 | [Index](./00-INDEX.md) | This file -- master navigation and learning path |
| 01 | [Glossary](./01-GLOSSARY.md) | Every technical term, library, and concept used in OpenCode |
| 02 | [Project Overview](./02-PROJECT-OVERVIEW.md) | What OpenCode is, monorepo structure, tech stack, how to run it |
| 03 | [Architecture](./03-ARCHITECTURE.md) | Entry point, bootstrap, client/server, event bus, data flow, storage, Instance pattern |

### Core Concepts

| # | Document | Description |
|---|----------|-------------|
| 04 | [Agent Loop](./core-concepts/04-AGENT-LOOP.md) | The heart of the system: how the agent thinks and acts in a loop |
| 05 | [Tool System](./core-concepts/05-TOOL-SYSTEM.md) | How tools are defined, registered, filtered, and executed |
| 06 | [Edit and Diff](./core-concepts/06-EDIT-AND-DIFF.md) | File editing with 9 fuzzy matching strategies, diff generation |
| 07 | [LLM Providers](./core-concepts/07-LLM-PROVIDERS.md) | How 20+ LLM APIs are unified through the Vercel AI SDK |
| 08 | [Permission System](./core-concepts/08-PERMISSION-SYSTEM.md) | Security: allow/ask/deny rules, evaluation, doom loop detection |
| 09 | [Session Management](./core-concepts/09-SESSION-MANAGEMENT.md) | Conversations, messages, parts, compaction, forking, cost tracking |

### Infrastructure

| # | Document | Description |
|---|----------|-------------|
| 10 | [Config and Bootstrap](./infrastructure/10-CONFIG-AND-BOOTSTRAP.md) | How the app starts, 7-layer config loading, the Instance pattern |
| 11 | [TUI Rendering](./infrastructure/11-TUI-RENDERING.md) | Terminal UI framework: SolidJS + opentui, themes, keybindings |
| 12 | [MCP Protocol](./infrastructure/12-MCP-PROTOCOL.md) | External tool integration via Model Context Protocol |
| 13 | [ACP Protocol](./infrastructure/13-ACP-PROTOCOL.md) | Editor integration via Agent Client Protocol |

### Build Your Own

| # | Document | Description |
|---|----------|-------------|
| 00 | [Roadmap](./build-your-own/00-ROADMAP.md) | Overview: what to build, in what order, key decisions |
| 01 | [Foundation: CLI Loop](./build-your-own/01-FOUNDATION-CLI-LOOP.md) | Step 1: Basic input -> LLM -> output loop |
| 02 | [Tool Calling](./build-your-own/02-TOOL-CALLING.md) | Step 2: Give the LLM hands (read, write, bash) |
| 03 | [Streaming](./build-your-own/03-STREAMING.md) | Step 3: Real-time token display and event handling |
| 04 | [File Editing with Diffs](./build-your-own/04-FILE-EDITING-WITH-DIFFS.md) | Step 4: Smart file editing with fuzzy matching + diff generation |
| 05 | [Permission System](./build-your-own/05-PERMISSION-SYSTEM.md) | Step 5: Safety guardrails for tool execution |
| 06 | [Session Persistence](./build-your-own/06-SESSION-PERSISTENCE.md) | Step 6: Save and resume conversations |
| 07 | [Terminal UI](./build-your-own/07-TERMINAL-UI.md) | Step 7: Rich TUI experience |
| 08 | [Advanced Features](./build-your-own/08-ADVANCED-FEATURES.md) | Step 8: MCP, multi-provider, subagents, plugins, LSP |

---

## How to Use These Documents

- **Hyperlinks**: Documents reference each other. When you see a term you do not recognize, check the [Glossary](./01-GLOSSARY.md).
- **Code references**: File paths are given as relative paths from the monorepo root (e.g., `packages/opencode/src/index.ts`). All references point to real files in the codebase.
- **ASCII diagrams**: Architecture diagrams use plain text so they render correctly in any terminal or text editor.
- **Accuracy**: These documents are derived from reading the actual source code, not from external documentation. If the code and these documents disagree, the code is correct.
- **Total scope**: ~14,000 lines across 23 documents covering the entire OpenCode architecture.
