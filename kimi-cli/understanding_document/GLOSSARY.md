# Glossary of Technical Terms

> **What is this?** A reference of every technical term, library, protocol, and concept used throughout this guide. If you encounter an unfamiliar term in any file, look it up here.

---

## Python Libraries & Tools

### Rich
A Python library for creating beautiful terminal output. It provides formatted text, tables, markdown rendering, syntax highlighting, progress bars, spinners, and live-updating displays. Think of it as "CSS for your terminal". Used in this project to render LLM responses as formatted markdown, show colored diffs, display spinners while tools execute, and create interactive approval dialogs.

### prompt-toolkit
A Python library for building interactive command-line interfaces with features like multi-line editing, syntax highlighting, auto-completion, key bindings, and history. It powers the input prompt where you type messages to the agent, providing features like fuzzy autocomplete for slash commands and `@file` mentions.

### Pydantic
A Python library for data validation using type annotations. You define a class with typed fields, and Pydantic automatically validates input data, converts types, and generates JSON schemas. In this project, every tool's parameters are Pydantic models --- the JSON schema generated from them is what gets sent to the LLM so it knows what arguments to pass.

### FastAPI
A modern Python web framework for building APIs. It uses Pydantic for request/response validation and supports async/await natively. In this project, it powers the web UI backend --- serving API endpoints for session management and handling WebSocket connections for real-time streaming.

### Typer
A Python library for building CLI applications using type hints. It turns a Python function with annotated parameters into a command-line interface with argument parsing, help text, and validation. This project uses it to parse command-line flags like `--model`, `--yolo`, `--print`, etc.

### asyncio
Python's built-in library for writing concurrent code using the async/await syntax. It lets you run multiple operations concurrently without threads --- for example, streaming LLM responses while simultaneously waiting for user input, or running multiple tool calls in parallel.

### aiofiles
A Python library that wraps file operations (read, write, append) to work with asyncio. Normal file operations block the event loop; aiofiles makes them non-blocking so other async tasks can continue while files are being read/written.

### tenacity
A Python library for adding retry logic to functions. It supports configurable retry strategies: exponential backoff (wait longer between each retry), jitter (add randomness to prevent thundering herd), and conditions for when to retry (specific error codes like 429 rate limit, 500 server error).

### difflib
Python's built-in library for computing differences between sequences (like two versions of a file). It provides algorithms like `SequenceMatcher` (finds matching blocks between sequences) and `unified_diff` (generates the familiar `+`/`-` diff format used by git).

### trafilatura
A Python library for extracting the main text content from HTML web pages. Given a raw HTML page full of navigation, ads, and boilerplate, it intelligently extracts just the article/content text. Used by the URL fetch tool to clean up web pages before showing them to the agent.

### ripgrep (rg)
An extremely fast command-line search tool written in Rust. It searches file contents using regular expressions, respects `.gitignore`, and is much faster than traditional `grep`. The Grep tool in this project wraps ripgrep to give the agent fast code search capabilities.

### ripgrepy
A Python wrapper library around ripgrep that provides a method-chaining API for building ripgrep commands programmatically. Instead of constructing shell commands as strings, you chain Python methods like `.glob("*.py").max_count(100)`.

### importlib
Python's built-in module for dynamically importing other modules at runtime (instead of at the top of the file with `import`). Used in this project to load tool classes from strings like `"kimi_cli.tools.file:ReadFile"` --- it splits the string, imports the module, and gets the class by name.

### streamingjson
A library for parsing JSON incrementally as it arrives chunk by chunk (instead of waiting for the complete JSON string). Used to parse tool call arguments as they stream from the LLM, so the UI can show partial arguments in real-time.

### Jinja2
A Python templating engine. You write templates with placeholders like `${VARIABLE}`, and Jinja2 replaces them with actual values at runtime. Used in this project to render system prompts --- the prompt template contains variables like `${KIMI_WORK_DIR}` that get replaced with the actual working directory path.

### loguru
A Python logging library with a simpler API than the standard `logging` module. Provides structured logging with lazy string formatting (`logger.info("Loading {path}", path=path)`), automatic color output, and easy configuration.

---

## JavaScript/TypeScript Libraries

### React
A JavaScript library for building user interfaces using components. Each UI element is a component that re-renders when its data changes. Version 19 is used in this project's web frontend.

### Vite
A fast build tool for modern web projects. It provides instant hot module replacement (HMR) during development and optimized production builds. Think of it as "the thing that compiles and serves your React app".

### Tailwind CSS
A utility-first CSS framework where you style elements by adding utility classes directly in HTML/JSX (like `className="text-red-500 p-4 flex"`). Instead of writing separate CSS files, you compose styles from predefined classes.

### shadcn/ui
A collection of pre-built, customizable React UI components (buttons, dialogs, forms, etc.) that you copy into your project rather than importing from a package. Built on top of Radix UI primitives with Tailwind CSS styling.

### Zustand
A lightweight state management library for React. It provides a simple store that components can subscribe to, simpler than Redux. Used in this project to manage application state like the current session, messages, and UI state.

### react-virtuoso
A React library for rendering very long lists efficiently. Instead of rendering all 10,000 items at once (which would be slow), it only renders the items currently visible on screen plus a small buffer. Used for the message list in the web UI.

### Shiki
A syntax highlighting library that uses the same grammars as VS Code. Given a code string and a language name, it produces beautifully highlighted HTML. Used in this project's web UI for highlighting code blocks in agent responses.

---

## Protocols & Standards

### JSON-RPC 2.0
A protocol for making remote procedure calls (function calls over a network) using JSON. A client sends `{"method": "do_something", "params": {...}, "id": 1}`, the server responds with `{"result": ..., "id": 1}`. Used in this project for the Wire protocol (communication between the CLI and external clients/IDEs).

### WebSocket
A protocol that provides full-duplex (two-way) communication over a single TCP connection. Unlike HTTP (request-response), WebSocket keeps a persistent connection open so both client and server can send messages at any time. Used for real-time streaming between the web UI and the backend.

### ACP (Agent Client Protocol)
An open standard that defines how code editors (like Zed, JetBrains) communicate with AI coding agents. The agent runs as a subprocess and speaks ACP over stdin/stdout, allowing any supporting editor to integrate with it.

### MCP (Model Context Protocol)
A standard for extending AI agents with external tools. MCP servers provide tools that can be dynamically loaded into an agent, allowing third-party integrations without modifying the agent's core code.

### OAuth 2.0
An industry-standard authorization protocol that lets applications access user data without handling passwords directly. The user authorizes the app through a trusted provider, and the app receives tokens to make API calls.

### Device Authorization Grant
A specific OAuth 2.0 flow designed for devices without a browser (like CLI tools). The device shows a code, the user enters it in their browser to authorize, and the device polls until authorization completes.

### NDJSON / JSONL (JSON Lines)
Newline-Delimited JSON. A format where each line of a file or stream is a separate JSON object. Makes it easy to append new records and read/parse line by line. Used for session context files (`context.jsonl`) and wire recordings (`wire.jsonl`).

---

## Architecture & Design Concepts

### TUI (Text User Interface)
A user interface that runs in a terminal/console but has interactive elements like menus, forms, and formatted text. Think of it as a "GUI in your terminal" --- more than just plain text, but doesn't need a graphical window.

### REPL (Read-Eval-Print Loop)
An interactive programming pattern: read user input, evaluate/process it, print the result, loop back. The core interaction pattern of this CLI: read the user's prompt, process it through the agent, display the response, wait for the next prompt.

### SPMC (Single Producer, Multiple Consumer)
A concurrency pattern where one producer generates data and multiple consumers read from it independently. The Wire uses this: one soul (producer) sends events, and multiple UI subscribers (consumers) each receive all events.

### Publish-Subscribe (Pub-Sub)
A messaging pattern where senders (publishers) don't send to specific receivers --- they publish to a channel, and any number of subscribers receive the messages. The Wire's `BroadcastQueue` implements this pattern.

### Context Window
The maximum number of tokens (roughly words/subwords) an LLM can process in a single request. This includes the system prompt + entire conversation history + tool definitions + the new response. When you exceed it, the LLM can't process your request. This is why context compaction exists.

### Function Calling / Tool Use
A feature of modern LLMs where the model can output structured "tool calls" in addition to text. Instead of just saying "I'll read the file", the model outputs `{"name": "read_file", "arguments": {"path": "foo.py"}}` which the framework then executes. This is how the agent actually takes actions.

### Dependency Injection
A design pattern where a class receives its dependencies from outside rather than creating them itself. Example: instead of a tool creating its own Approval instance, the framework inspects what the tool needs and provides it during construction. This makes tools testable and loosely coupled.

### JSON Schema
A specification for describing the structure of JSON data. It defines what fields exist, their types, which are required, and descriptions. LLMs use JSON schemas to understand what arguments each tool accepts. Pydantic can auto-generate JSON schemas from Python type annotations.

### Checkpoint
A saved point in the conversation history that you can revert to later. Like a "save point" in a video game. The context stores checkpoint markers, and the D-Mail system uses them to "go back in time" to a previous state.

### Compaction
The process of summarizing older parts of a conversation to free up space within the context window. Instead of keeping every message verbatim, an LLM summarizes the older messages into a shorter summary while preserving the most recent messages in full.

---

## Project-Specific Terms

### Soul
The "brain" of the agent. The module that runs the agentic loop: receives user input, calls the LLM, handles tool calls, and manages the conversation. Named `soul/` in the codebase (`src/kimi_cli/soul/`).

### Wire
The communication channel between the Soul (agent logic) and the UI (display). An event-based system where the Soul publishes events and the UI subscribes to them. Allows the same agent core to drive terminal, web, or IDE interfaces.

### KAOS
The OS abstraction layer (`packages/kaos/`). Provides path and file operations that work both locally and over SSH, allowing the agent to edit files on remote machines. The Python package is called `pykaos`.

### Kosong
The LLM abstraction library (`packages/kosong/`). Provides a unified interface for calling different LLM providers (OpenAI, Anthropic, Google, Kimi) with streaming, tool schemas, and token counting.

### D-Mail
A time-travel feature (inspired by the anime Steins;Gate). When the agent realizes it made a wrong decision, it can "send a message to its past self" by reverting the context to an earlier checkpoint and adding a note about what to do differently. Implemented by the `DenwaRenji` class.

### Ralph Loop
An automated re-execution loop. The agent runs, then is asked "are you done?", and if not, runs again. Repeats until the agent says it's done or a max iteration count is reached. Named after a pattern of self-checking completion.

### LaborMarket
The registry of available subagents. Contains both "fixed" subagents (defined in the agent spec YAML) and "dynamic" subagents (created at runtime by the LLM). Found in `src/kimi_cli/soul/agent.py`.

### Agent Spec
A YAML file that declares an agent's identity: its system prompt template, the list of tools it can use, and its subagents. Supports inheritance so you can create specialized agents that extend a base agent. Loaded by `src/kimi_cli/agentspec.py`.

### YOLO Mode
A setting that auto-approves all tool actions without asking the user. Named after "You Only Live Once" --- it skips all safety confirmations for faster but riskier operation. Controlled by the `--yolo` flag or the `default_yolo` config option.

### CallableTool2
The base class for all tools in kosong. A generic class parameterized by a Pydantic model that defines the tool's parameters. Each tool implements `__call__(self, params) -> ToolReturnValue`. Found in `packages/kosong/src/kosong/tooling/`.

### KimiToolset
The container that holds all loaded tools for an agent. It implements the `Toolset` protocol from kosong. Responsible for loading tools via importlib, handling tool dispatch, and managing MCP tools. Found in `src/kimi_cli/soul/toolset.py`.

### BroadcastQueue
An asyncio queue that supports multiple independent consumers. When one producer writes a message, all consumers receive it. This is the core data structure used by the Wire for its SPMC pattern.

### FlowRunner
The engine that executes graph-based workflows (skills with decision nodes). It traverses a flow graph where each node is either a task (run the agent with a prompt) or a decision (agent picks from labeled branches). Found in `src/kimi_cli/soul/kimisoul.py`.
