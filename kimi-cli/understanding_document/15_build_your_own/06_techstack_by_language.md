# Tech Stack by Language — Python, Go, TypeScript

> **What is this?** A complete package-by-package comparison for building an agentic coding CLI with a rich, customizable TUI in Python, Go, or TypeScript. Every package listed here serves a specific role in the agentic CLI architecture. Use this to pick your language based on ecosystem strength.

---

## How to Read This Guide

Each section maps to a capability your agentic CLI needs. For each capability, we list the **best packages** in all three languages with:
- **Package name** and import/install path
- **What it does** in one line
- **Why this one** over alternatives

At the end, there's a [recommended stack per language](#recommended-stacks) and a [comparison matrix](#language-comparison-matrix) to help you decide.

---

## 1. LLM SDKs — Talking to AI Models

Your agent needs to call LLM APIs with support for **function calling** (tool use), **streaming**, and **token counting**. See [GLOSSARY.md](../GLOSSARY.md) for what these terms mean.

### Python

| Package | Install | What It Does |
|---------|---------|-------------|
| **openai** | `pip install openai` | Official OpenAI SDK — chat completions, streaming, function calling, async support |
| **anthropic** | `pip install anthropic` | Official Anthropic SDK — Claude models, streaming, tool use, async support |
| **google-genai** | `pip install google-genai` | Official Google SDK — Gemini models, function calling, streaming |
| **litellm** | `pip install litellm` | Unified interface to 100+ LLM providers — one API call, switch providers by changing a string |

**Recommendation:** Start with `openai` or `anthropic` directly. Switch to `litellm` when you need multiple providers without writing separate integrations.

### Go

| Package | Import Path | What It Does |
|---------|-------------|-------------|
| **openai-go** | `github.com/openai/openai-go` | Official OpenAI SDK — chat completions, streaming, tool calling |
| **anthropic-sdk-go** | `github.com/anthropic-ai/anthropic-sdk-go` | Official Anthropic SDK — Claude models, streaming, tool use |
| **generative-ai-go** | `github.com/google/generative-ai-go` | Official Google SDK — Gemini models, function calling |
| **langchaingo** | `github.com/tmc/langchaingo` | Go port of LangChain — unified interface to multiple providers, composable chains |

**Recommendation:** Use official SDKs directly. Go's strong typing makes provider abstraction less painful to build yourself. Use `langchaingo` if you want a pre-built multi-provider setup.

### TypeScript

| Package | Install | What It Does |
|---------|---------|-------------|
| **openai** | `npm install openai` | Official OpenAI SDK — chat completions, streaming, function calling, Zod integration |
| **@anthropic-ai/sdk** | `npm install @anthropic-ai/sdk` | Official Anthropic SDK — Claude models, streaming, tool use |
| **ai** (Vercel AI SDK) | `npm install ai` | Unified multi-provider SDK — OpenAI, Anthropic, Google with standardized streaming and tool calling |

**Recommendation:** The Vercel AI SDK (`ai`) is excellent for multi-provider support with minimal code. Use official SDKs if you need maximum control over streaming behavior.

---

## 2. TUI Framework — Rich Terminal Rendering

This is the foundation of your CLI's visual experience. A good TUI framework provides formatted text, colors, layouts, live-updating displays, and interactive components (spinners, progress bars, tables).

### Python

| Package | Install | What It Does |
|---------|---------|-------------|
| **Rich** | `pip install rich` | Full-featured terminal rendering — markdown, syntax highlighting, tables, progress bars, spinners, live displays, tree views. Think of it as "CSS for your terminal" |
| **Textual** | `pip install textual` | Full TUI application framework built on Rich — widgets, layouts, CSS-like styling, event system. Use this if you want a full GUI-like experience in the terminal |

**Why Rich:** It's the gold standard in Python. Used by pip, Django, FastAPI, and hundreds of projects. `Console` for output, `Live` for streaming updates, `Markdown` for rendering LLM responses, `Syntax` for code highlighting. Nothing else comes close.

**Why Textual:** If you want a full application with panels, sidebars, scrollable views, and mouse support. Overkill for a simple CLI, perfect for a complex one.

### Go

| Package | Import Path | What It Does |
|---------|-------------|-------------|
| **Bubble Tea** | `github.com/charmbracelet/bubbletea` | TUI framework using The Elm Architecture (model-update-view) — functional, declarative, component-based |
| **Lip Gloss** | `github.com/charmbracelet/lipgloss` | Style definitions for terminal layouts — CSS-like API for colors, borders, padding, alignment |
| **Bubbles** | `github.com/charmbracelet/bubbles` | Pre-built components for Bubble Tea — text inputs, spinners, progress bars, viewports, tables, paginator |
| **Glamour** | `github.com/charmbracelet/glamour` | Stylesheet-based markdown renderer — renders markdown with syntax highlighting in the terminal |

**Why Charm ecosystem:** This is the gold standard in Go, equivalent to Rich in Python. Bubble Tea + Lip Gloss + Bubbles + Glamour together give you everything: layout, styling, components, and markdown rendering. Used by GitHub CLI, Glow, and thousands of Go CLIs.

### TypeScript

| Package | Install | What It Does |
|---------|---------|-------------|
| **Ink** | `npm install ink` | React renderer for the terminal — build TUIs with React components, JSX, hooks, and state management |
| **@inkjs/ui** | `npm install @inkjs/ui` | Component library for Ink — spinners, text inputs, select menus, progress bars, all with theming support |
| **blessed** / **neo-blessed** | `npm install neo-blessed` | Mature terminal interface library — extensive widgets, mouse events, scrollable boxes, forms |

**Why Ink:** If you know React, Ink lets you build terminal UIs with the same patterns — components, hooks, state, effects. Most customizable TUI framework in any language because you can compose any UI from React primitives. Used by Gatsby, Parcel, Yarn 2.

**Why blessed:** More traditional approach with direct widget manipulation. Choose if you want lower-level control than React provides, or if you don't like React's paradigm.

---

## 3. Terminal Input — Interactive Prompts

The input system handles multi-line editing, command history, autocomplete for slash commands, and `@file` mentions.

### Python

| Package | Install | What It Does |
|---------|---------|-------------|
| **prompt-toolkit** | `pip install prompt-toolkit` | Full-featured input library — multi-line editing, syntax highlighting, fuzzy autocomplete, key bindings, history, Vi/Emacs modes |

**Why prompt-toolkit:** No real alternative in Python. It powers IPython, pgcli, and every serious Python CLI. `PromptSession` for persistent history, `FuzzyWordCompleter` for slash commands, custom key bindings for multi-line input.

### Go

| Package | Import Path | What It Does |
|---------|-------------|-------------|
| **readline** | `github.com/chzyer/readline` | Pure Go readline — line editing, command history, autocomplete, multi-platform |
| **readline** (reeflective) | `github.com/reeflective/readline` | Modern readline with advanced features — more actively maintained, extensive rewrites |
| **Bubbles text input** | `github.com/charmbracelet/bubbles` | Text input component for Bubble Tea — integrates with the Charm TUI ecosystem |

**Recommendation:** Use Bubbles text input if you're already using Bubble Tea (stays in the same ecosystem). Use `reeflective/readline` for a standalone solution with more GNU readline compatibility.

### TypeScript

| Package | Install | What It Does |
|---------|---------|-------------|
| **@inquirer/prompts** | `npm install @inquirer/prompts` | Modern prompt library — confirm, select, input, autocomplete, all composable and type-safe |
| **enquirer** | `npm install enquirer` | Alternative prompt library — built-in autocomplete, used by eslint and webpack |
| **Ink text input** | Included in `@inkjs/ui` | Text input component for Ink — integrates with the React TUI ecosystem |

**Recommendation:** Use `@inkjs/ui` text input if you're building with Ink. Use `@inquirer/prompts` for standalone prompt flows outside the TUI.

---

## 4. Markdown Rendering in Terminal

LLM responses contain markdown (headers, code blocks, lists, bold/italic). You need to render this beautifully in the terminal.

### Python

| Package | Install | What It Does |
|---------|---------|-------------|
| **Rich** | (same as TUI) | `Markdown()` renderable — renders headers, lists, code blocks with syntax highlighting, tables, blockquotes directly in the terminal |

**Why Rich:** Markdown rendering is built into Rich. No separate package needed. `console.print(Markdown(text))` — done.

### Go

| Package | Import Path | What It Does |
|---------|-------------|-------------|
| **Glamour** | `github.com/charmbracelet/glamour` | Stylesheet-based markdown renderer — customizable themes, syntax highlighting in code blocks, tables, lists |

**Why Glamour:** Part of the Charm ecosystem. Renders markdown with customizable stylesheets (dark theme, light theme, or your own). Syntax highlighting via Chroma built in.

### TypeScript

| Package | Install | What It Does |
|---------|---------|-------------|
| **marked-terminal** | `npm install marked-terminal` | Custom renderer for the `marked` markdown parser — outputs ANSI-formatted terminal text with tables and syntax highlighting |
| **ink-markdown** | `npm install ink-markdown` | Markdown component for Ink — renders markdown as React components in the terminal |

**Recommendation:** Use `ink-markdown` if you're building with Ink. Use `marked-terminal` for standalone markdown rendering.

---

## 5. Syntax Highlighting — Code Blocks

When showing code (in diffs, file reads, or LLM responses), syntax highlighting makes it readable.

### Python

| Package | Install | What It Does |
|---------|---------|-------------|
| **Rich** | (same as TUI) | `Syntax()` renderable — highlights code using Pygments grammars with line numbers, word wrap, and theme support |

**Why Rich:** Syntax highlighting is built in. `Syntax(code, "python", theme="monokai")` — done. Uses Pygments under the hood (4000+ languages).

### Go

| Package | Import Path | What It Does |
|---------|-------------|-------------|
| **Chroma** | `github.com/alecthomas/chroma` | General-purpose syntax highlighter — based on Pygments, supports terminal output (8/256/true-color), HTML output |

**Why Chroma:** The only serious option in Go. Used by Hugo, Glamour, and most Go tools that need highlighting. Supports all major languages with Pygments-compatible lexers.

### TypeScript

| Package | Install | What It Does |
|---------|---------|-------------|
| **Shiki** | `npm install shiki` | Syntax highlighter using VS Code's TextMate grammars — highest quality, supports `codeToAnsi()` for terminal output |
| **cli-highlight** | `npm install cli-highlight` | Lightweight terminal syntax highlighter — faster than Shiki, good language support |

**Recommendation:** Use Shiki for highest quality (same as VS Code). Use `cli-highlight` for better performance if startup time matters.

---

## 6. Diff Display — Showing File Changes

When the agent edits a file, you need to compute and display the diff (what changed) before applying it.

### Python

| Package | Install | What It Does |
|---------|---------|-------------|
| **difflib** | (built-in) | Python standard library — `SequenceMatcher` for finding matching blocks, `unified_diff` for generating `+`/`-` diff output |
| **Rich** | (same as TUI) | Renders diffs with color — green for additions, red for deletions, styled with `Syntax` |

**Why difflib:** It's built in and sufficient. `SequenceMatcher` computes the optimal edit sequence, `unified_diff` generates standard diff format. Rich handles the colorized display.

### Go

| Package | Import Path | What It Does |
|---------|-------------|-------------|
| **go-diff** | `github.com/sergi/go-diff` | Text diff library — `DiffMain` computes differences, `DiffPrettyText` for colored output |
| **go-gitdiff** | `github.com/bluekeyes/go-gitdiff` | Parses and applies git-format patches — `unified_diff` compatible, handles binary diffs |

**Recommendation:** Use `go-diff` for simple text diffs. Use `go-gitdiff` if you need git-compatible patch format.

### TypeScript

| Package | Install | What It Does |
|---------|---------|-------------|
| **diff** (jsdiff) | `npm install diff` | Standard JavaScript diff library — character, word, line, JSON diffs with TypeScript types and async support |

**Why jsdiff:** Industry standard, comprehensive algorithms, built-in TypeScript types. `diffLines()` for line-by-line comparison, `createPatch()` for unified diff format.

---

## 7. File Search — Glob Patterns

The agent needs to find files by name pattern (e.g., `**/*.py`, `src/**/*.ts`) for the Glob tool.

### Python

| Package | Install | What It Does |
|---------|---------|-------------|
| **pathlib** | (built-in) | `Path.glob()` and `Path.rglob()` — recursive glob matching built into Python's standard library |
| **wcmatch** | `pip install wcmatch` | Extended glob matching — supports `**`, brace expansion, negation patterns, and more than standard `pathlib` |

### Go

| Package | Import Path | What It Does |
|---------|-------------|-------------|
| **doublestar** | `github.com/bmatcuk/doublestar/v4` | Glob matching with `**` (globstar) support — drop-in replacement for `filepath.Glob` with recursive directory matching |
| **filepath** | (standard library) | `filepath.Glob()` — basic glob matching but does NOT support `**` |

**Recommendation:** Use `doublestar` — you need `**` for recursive search, which the standard library doesn't support.

### TypeScript

| Package | Install | What It Does |
|---------|---------|-------------|
| **fast-glob** | `npm install fast-glob` | High-performance glob matching with `**` support — async API, ignores `node_modules` by default |
| **picomatch** | `npm install picomatch` | Blazing fast pattern matcher (7x faster than minimatch) — used by 5+ million projects, comprehensive Bash glob support |

**Recommendation:** Use `fast-glob` for file discovery (returns actual file paths). Use `picomatch` for pattern matching (checking if a path matches a pattern).

---

## 8. Content Search — Grep-Like Functionality

The agent needs to search file contents by regex pattern for the Grep tool.

### Python

| Package | Install | What It Does |
|---------|---------|-------------|
| **ripgrepy** | `pip install ripgrepy` | Python wrapper around ripgrep — method-chaining API for building ripgrep commands, requires ripgrep binary |
| **subprocess** + **ripgrep** | (standard library + binary) | Call ripgrep directly via subprocess — maximum control over arguments and output parsing |

### Go

| Package | Import Path | What It Does |
|---------|-------------|-------------|
| **regexp** | (standard library) | Go's built-in regex engine — compile patterns, search strings and files |
| **os/exec** + **ripgrep** | (standard library + binary) | Call ripgrep as a subprocess — same approach as Python |

### TypeScript

| Package | Install | What It Does |
|---------|---------|-------------|
| **node:child_process** + **ripgrep** | (built-in + binary) | Call ripgrep as a subprocess |
| **vscode-ripgrep** | `npm install @vscode/ripgrep` | Bundles ripgrep binary with your npm package — no separate install needed |

**Cross-language note:** All three languages typically shell out to [ripgrep](../GLOSSARY.md) (`rg`) for performance. The actual search is done by the ripgrep binary; your code just constructs the command and parses the output. Consider bundling ripgrep or auto-downloading it on first use.

---

## 9. Subprocess Management — Running Shell Commands

The Shell tool needs to run user commands, capture stdout/stderr, handle timeouts, and stream output.

### Python

| Package | Install | What It Does |
|---------|---------|-------------|
| **asyncio.create_subprocess_shell** | (built-in) | Async subprocess execution — non-blocking process creation, stdout/stderr streaming via `asyncio.StreamReader` |
| **subprocess** | (built-in) | Synchronous subprocess execution — `run()`, `Popen()`, pipe management |

**Why asyncio subprocess:** The agent loop is async, so subprocess management must be too. `create_subprocess_shell` lets you stream stdout/stderr while the event loop continues handling other tasks.

### Go

| Package | Import Path | What It Does |
|---------|-------------|-------------|
| **os/exec** | (standard library) | Process execution — `Command()`, `Output()`, `CombinedOutput()`, `StdoutPipe()` for streaming |

**Why os/exec:** Go's standard library is sufficient. Goroutines handle concurrent stdout/stderr reading naturally. No external package needed.

### TypeScript

| Package | Install | What It Does |
|---------|---------|-------------|
| **execa** | `npm install execa` | Promise-based process execution — human-friendly API, automatic error handling, cross-platform, streaming support |
| **node:child_process** | (built-in) | Built-in subprocess module — `spawn()`, `exec()`, `fork()`, pipe management |

**Recommendation:** Use `execa` for better DX. It wraps `child_process` with promise support, better error messages, and cross-platform command parsing.

---

## 10. JSON Schema — Tool Definitions for LLMs

LLMs need JSON Schema descriptions of your tools to know what arguments to pass. You need to generate these schemas from your type definitions. See [Function Calling Explained](../03_llm_communication/01_function_calling_explained.md).

### Python

| Package | Install | What It Does |
|---------|---------|-------------|
| **Pydantic** | `pip install pydantic` | Data validation + JSON Schema generation — define a Python class with type annotations, call `.model_json_schema()` to get the JSON Schema automatically |

**Why Pydantic:** The standard in Python for this exact use case. Every major LLM framework uses Pydantic for tool parameter schemas. Define your tool params as a Pydantic model → get JSON Schema for free → send to LLM.

### Go

| Package | Import Path | What It Does |
|---------|-------------|-------------|
| **jsonschema-go** | `github.com/google/jsonschema-go` | Google's official JSON Schema library — schema creation, validation, and inference from Go structs |
| **go-jsonschema** | `github.com/omissis/go-jsonschema` | Generates Go types from JSON Schema definitions — code generation approach |

**Recommendation:** Use `google/jsonschema-go` to generate schemas from Go structs (similar to Pydantic's `.model_json_schema()`). Use `go-jsonschema` if you want to start from schemas and generate Go types.

### TypeScript

| Package | Install | What It Does |
|---------|---------|-------------|
| **Zod** | `npm install zod` | TypeScript-first schema validation — define schemas, get TypeScript types AND JSON Schemas automatically via `zod-to-json-schema` |
| **@sinclair/typebox** | `npm install @sinclair/typebox` | JSON Schema type builder — schemas are valid JSON Schema objects, generates TypeScript types from them |

**Why Zod:** The TypeScript equivalent of Pydantic. Define your tool params as a Zod schema → infer TypeScript types → generate JSON Schema → send to LLM. Natively supported by the OpenAI Agents SDK.

**Why TypeBox:** If you want JSON Schema as the source of truth (rather than TypeScript types). 10x faster validation when paired with AJV.

---

## 11. Data Validation — Input and Config

Validate user input, config files, and API responses at runtime.

### Python

| Package | Install | What It Does |
|---------|---------|-------------|
| **Pydantic** | (same as JSON Schema) | Validates data against type annotations at runtime — automatic type coercion, detailed error messages |

### Go

| Package | Import Path | What It Does |
|---------|-------------|-------------|
| **validator** | `github.com/go-playground/validator/v10` | Struct validation via tags — `validate:"required,min=1,max=100"`, cross-field validation, custom validators |
| **ozzo-validation** | `github.com/go-ozzo/ozzo-validation` | Code-based validation (no struct tags) — configurable rules, extensible, type-safe |

### TypeScript

| Package | Install | What It Does |
|---------|---------|-------------|
| **Zod** | (same as JSON Schema) | Runtime validation with TypeScript type inference — parse-don't-validate paradigm, excellent error messages |

---

## 12. CLI Framework — Argument Parsing

Parse command-line flags like `--model gpt-4o`, `--yolo`, `--print`, subcommands, etc.

### Python

| Package | Install | What It Does |
|---------|---------|-------------|
| **Typer** | `pip install typer` | CLI framework using type hints — turns a function signature into a CLI with argument parsing, help text, and validation. Built on Click |
| **Click** | `pip install click` | Flexible CLI framework with decorators — more control than Typer, used by Flask and many tools |

**Recommendation:** Use Typer for simplicity (auto-generates CLI from type annotations). Use Click for more complex command structures.

### Go

| Package | Import Path | What It Does |
|---------|-------------|-------------|
| **Cobra** | `github.com/spf13/cobra` | CLI framework with subcommands — used by kubectl, Docker, Hugo, GitHub CLI. Auto-generates help, integrates with Viper for config |
| **urfave/cli** | `github.com/urfave/cli/v2` | Simpler CLI framework — lightweight alternative to Cobra for less complex CLIs |

**Recommendation:** Use Cobra. It's the industry standard in Go, and its integration with Viper (config) is seamless.

### TypeScript

| Package | Install | What It Does |
|---------|---------|-------------|
| **Commander** | `npm install commander` | Popular CLI framework — subcommands, options, auto-help, TypeScript definitions |
| **Clipanion** | `npm install clipanion` | Zero-dependency CLI framework using TypeScript decorators — type-safe by design, used by Yarn |
| **oclif** | `npm install oclif` | Full-featured CLI framework by Salesforce — plugins, generators, testing utilities, auto-documentation |

**Recommendation:** Use `Commander` for simplicity. Use `oclif` if you want a plugin-based architecture with auto-generated docs.

---

## 13. Configuration — Config Files

Read user settings from config files (TOML, YAML, JSON) and agent specifications.

### Python

| Package | Install | What It Does |
|---------|---------|-------------|
| **tomllib** | (built-in, Python 3.11+) | TOML parser — built into the standard library, read-only |
| **PyYAML** | `pip install pyyaml` | YAML parser — for agent spec files |
| **tomli-w** | `pip install tomli-w` | TOML writer — companion to tomllib for writing config |

### Go

| Package | Import Path | What It Does |
|---------|-------------|-------------|
| **Viper** | `github.com/spf13/viper` | All-in-one config — reads JSON, TOML, YAML, HCL, INI, env vars. Live reloading, environment variable binding. Pairs with Cobra |
| **koanf** | `github.com/knadh/koanf` | Lighter alternative to Viper — fewer dependencies, more extensible, supports the same formats |

**Recommendation:** Use Viper if you're using Cobra (they integrate perfectly). Use koanf if you want fewer dependencies.

### TypeScript

| Package | Install | What It Does |
|---------|---------|-------------|
| **cosmiconfig** | `npm install cosmiconfig` | Smart config loading — searches package.json, `.rc` files, `.config.js/ts` files automatically |
| **dotenv** | `npm install dotenv` | Loads `.env` files into `process.env` — essential for API keys |
| **conf** | `npm install conf` | Persistent config storage — encryption support, JSON Schema validation |

**Recommendation:** Use `cosmiconfig` for loading config files (it finds them automatically). Use `dotenv` for API keys. Use `conf` for persistent user preferences.

---

## 14. Retry Logic — Error Recovery

LLM APIs fail with rate limits (429), server errors (500/502/503), and timeouts. You need retry with exponential backoff and jitter. See [Common Pitfalls — Error Recovery](./04_common_pitfalls.md#pitfall-6-error-recovery).

### Python

| Package | Install | What It Does |
|---------|---------|-------------|
| **tenacity** | `pip install tenacity` | Configurable retry — exponential backoff, jitter, retry conditions (retry on specific exceptions), stop conditions (max attempts, max time) |

**Why tenacity:** The standard Python retry library. `@retry(wait=wait_exponential_jitter(), stop=stop_after_attempt(5))` — one decorator handles everything.

### Go

| Package | Import Path | What It Does |
|---------|-------------|-------------|
| **backoff** | `github.com/cenkalti/backoff/v4` | Go port of Google's exponential backoff algorithm — `Retry()` function, configurable strategies |
| **go-retryablehttp** | `github.com/hashicorp/go-retryablehttp` | HTTP client with automatic retry — used by Terraform, Vault, Consul. Production-proven |

**Recommendation:** Use `cenkalti/backoff` for general retry. Use `go-retryablehttp` specifically for HTTP requests (wraps `net/http` with retry logic).

### TypeScript

| Package | Install | What It Does |
|---------|---------|-------------|
| **p-retry** | `npm install p-retry` | Promise-based retry — exponential backoff, configurable attempts, works with any async function |
| **exponential-backoff** | `npm install exponential-backoff` | Retry with jitter — prevents thundering herd, configurable delay strategies |

**Recommendation:** Use `p-retry` for simple retry logic. Add `exponential-backoff` if you need jitter (randomized delays to avoid synchronized retries).

---

## 15. Streaming JSON — Parsing Partial LLM Responses

When streaming LLM responses, tool call arguments arrive as partial JSON chunks. You need to parse JSON incrementally as it arrives.

### Python

| Package | Install | What It Does |
|---------|---------|-------------|
| **streamingjson** | `pip install streamingjson` | Incremental JSON parser — parses JSON chunk by chunk as it streams from the LLM, so the UI can show partial arguments in real-time |

### Go

| Package | Import Path | What It Does |
|---------|-------------|-------------|
| **encoding/json** | (standard library) | `json.Decoder` — incremental JSON decoding for streams, reads tokens one at a time |
| **jstream** | `github.com/bcicen/jstream` | Depth-aware streaming parser — extracts values at specified depth without full allocation |

**Recommendation:** Start with `json.Decoder` (standard library). Use `jstream` if you need depth-aware extraction from large nested responses.

### TypeScript

| Package | Install | What It Does |
|---------|---------|-------------|
| **@streamparser/json** | `npm install @streamparser/json` | Zero-dependency streaming JSON parser — incremental callbacks as JSON tokens arrive, works in Node.js and browsers |
| **stream-json** | `npm install stream-json` | SAX-inspired streaming JSON parser — handles files exceeding available memory, composable stream components |

**Recommendation:** Use `@streamparser/json` for simplicity (zero deps, callback API). Use `stream-json` for pipeline-based processing of large JSON.

---

## 16. HTTP / WebSocket Server — Web UI Backend

If you add a web UI later, you need an HTTP server for REST endpoints and a WebSocket server for real-time streaming.

### Python

| Package | Install | What It Does |
|---------|---------|-------------|
| **FastAPI** | `pip install fastapi` | Modern async web framework — automatic OpenAPI docs, Pydantic validation, WebSocket support built in |
| **uvicorn** | `pip install uvicorn` | ASGI server to run FastAPI — production-grade, supports HTTP/2 |

### Go

| Package | Import Path | What It Does |
|---------|-------------|-------------|
| **net/http** | (standard library) | Built-in HTTP server — no framework needed for basic REST endpoints |
| **gorilla/websocket** | `github.com/gorilla/websocket` | WebSocket implementation — production-proven, passes Autobahn Test Suite, stable API |
| **melody** | `github.com/olahol/melody` | High-level WebSocket framework — session management, broadcasting, built on gorilla/websocket |

### TypeScript

| Package | Install | What It Does |
|---------|---------|-------------|
| **Fastify** | `npm install fastify` | Fast, low-overhead web framework — first-class TypeScript, plugin architecture, 2-3x faster than Express |
| **@fastify/websocket** | `npm install @fastify/websocket` | WebSocket plugin for Fastify — route-based WebSocket endpoints, built on `ws` |
| **ws** | `npm install ws` | Standalone WebSocket library — lightweight, reliable, most popular Node.js WebSocket implementation |

---

## 17. Session Persistence — Saving Conversations

Store conversation history so users can resume sessions. All three languages use the same format: **JSONL** (one JSON object per line, append-only).

### Python

| Package | Install | What It Does |
|---------|---------|-------------|
| **aiofiles** | `pip install aiofiles` | Async file I/O — non-blocking reads/writes so the event loop isn't blocked during file operations |
| **json** | (built-in) | JSON serialization — `json.dumps()` to serialize each message, one per line |

### Go

| Package | Import Path | What It Does |
|---------|-------------|-------------|
| **os** | (standard library) | File operations — `os.OpenFile()` with `O_APPEND` for append-only writes |
| **encoding/json** | (standard library) | JSON serialization — `json.Marshal()` for each message line |
| **bufio** | (standard library) | Buffered I/O — `bufio.Scanner` to read JSONL line by line efficiently |

### TypeScript

| Package | Install | What It Does |
|---------|---------|-------------|
| **node:fs/promises** | (built-in) | Async file operations — `appendFile()` for JSONL writes, `readFile()` for restoration |
| **node:readline** | (built-in) | Line-by-line file reading — create interface over a read stream to process JSONL line by line |

**Cross-language note:** No special package needed. JSONL is just `JSON.stringify(message) + "\n"` appended to a file. The simplicity is the point.

---

## 18. Async / Concurrency — Running Things in Parallel

The agent loop, tool execution, UI rendering, and streaming all need to run concurrently.

### Python

| Mechanism | What It Does |
|-----------|-------------|
| **asyncio** (built-in) | Event loop with async/await — `asyncio.gather()` for parallel tasks, `asyncio.Queue` for inter-task communication, `asyncio.Future` for approval flow |

**Note:** Python's asyncio is single-threaded concurrency (cooperative multitasking). Great for I/O-bound tasks (API calls, file reads), but CPU-bound work blocks the loop.

### Go

| Mechanism | What It Does |
|-----------|-------------|
| **goroutines** (built-in) | Lightweight threads — `go func()` to launch concurrent tasks, essentially free to create (thousands are normal) |
| **channels** (built-in) | Type-safe communication between goroutines — `chan Message` for passing events, `select` for multiplexing |
| **sync** (built-in) | Synchronization primitives — `WaitGroup` for waiting on multiple goroutines, `Mutex` for shared state |
| **context** (built-in) | Cancellation and timeouts — `context.WithTimeout()` for tool execution timeouts, `context.WithCancel()` for user interrupts |

**Note:** Go has the strongest concurrency story. Goroutines are cheaper than threads, channels prevent shared-state bugs, and context provides clean cancellation. This is Go's biggest advantage for an agentic CLI.

### TypeScript

| Mechanism | What It Does |
|-----------|-------------|
| **async/await** (built-in) | Promise-based concurrency — `Promise.all()` for parallel tasks, `Promise.race()` for timeouts |
| **AbortController** (built-in) | Cancellation — `signal.abort()` to cancel fetch requests, subprocess execution, or long-running operations |
| **EventEmitter** (built-in) | Event-based communication — `emitter.emit("event", data)` for pub-sub between components |

**Note:** Like Python, Node.js is single-threaded event loop. Use `worker_threads` for CPU-bound tasks if needed.

---

## Recommended Stacks

### Python — "Battle-Tested, Richest Ecosystem"

```
LLM:            openai / anthropic / litellm
TUI:            Rich + prompt-toolkit
Markdown:       Rich (built-in)
Syntax:         Rich (built-in, uses Pygments)
Diff:           difflib (built-in) + Rich display
Glob:           pathlib (built-in) + wcmatch
Search:         ripgrepy / subprocess + ripgrep
Subprocess:     asyncio.create_subprocess_shell
Schema:         Pydantic
Validation:     Pydantic
CLI:            Typer
Config:         tomllib + PyYAML
Retry:          tenacity
Streaming JSON: streamingjson
HTTP/WS:        FastAPI + uvicorn
Session:        aiofiles + json
Concurrency:    asyncio
```

### Go — "Best Concurrency, Fastest Binary"

```
LLM:            openai-go / anthropic-sdk-go
TUI:            Bubble Tea + Lip Gloss + Bubbles
Markdown:       Glamour
Syntax:         Chroma
Diff:           go-diff / go-gitdiff
Glob:           doublestar
Search:         os/exec + ripgrep
Subprocess:     os/exec
Schema:         google/jsonschema-go
Validation:     go-playground/validator
CLI:            Cobra
Config:         Viper
Retry:          cenkalti/backoff
Streaming JSON: encoding/json Decoder / jstream
HTTP/WS:        net/http + gorilla/websocket
Session:        os + encoding/json + bufio
Concurrency:    goroutines + channels + context
```

### TypeScript — "React-Powered TUI, Best DX"

```
LLM:            openai / @anthropic-ai/sdk / ai (Vercel)
TUI:            Ink + @inkjs/ui
Markdown:       ink-markdown / marked-terminal
Syntax:         Shiki (codeToAnsi)
Diff:           diff (jsdiff)
Glob:           fast-glob + picomatch
Search:         @vscode/ripgrep / child_process + ripgrep
Subprocess:     execa
Schema:         Zod + zod-to-json-schema
Validation:     Zod
CLI:            Commander / oclif
Config:         cosmiconfig + dotenv
Retry:          p-retry
Streaming JSON: @streamparser/json
HTTP/WS:        Fastify + @fastify/websocket
Session:        node:fs/promises + node:readline
Concurrency:    async/await + AbortController
```

---

## Language Comparison Matrix

| Capability | Python | Go | TypeScript |
|-----------|--------|-----|------------|
| **LLM SDK maturity** | Best (most SDKs are Python-first) | Good (official SDKs exist) | Very Good (official SDKs + Vercel AI SDK) |
| **TUI quality** | Excellent (Rich) | Excellent (Charm ecosystem) | Excellent (Ink/React) |
| **TUI customizability** | High | High | Highest (React component model) |
| **Concurrency model** | Good (asyncio, single-threaded) | Best (goroutines, true parallelism) | Good (event loop, single-threaded) |
| **Binary distribution** | Needs Python runtime | Single binary, zero dependencies | Needs Node.js runtime |
| **Startup time** | Slow (~200-500ms) | Fastest (~10-50ms) | Medium (~100-200ms) |
| **Type safety** | Optional (type hints) | Strong (compiled) | Strong (TypeScript compiler) |
| **Schema generation** | Pydantic (excellent) | Developing (newer libraries) | Zod (excellent) |
| **Ecosystem size** | Largest for AI/ML | Growing for AI | Large and growing |
| **Learning curve** | Lowest | Medium (goroutines, channels) | Low if you know React |
| **Production examples** | Kimi CLI, Aider, Open Interpreter | Charm tools, LazyGit | Claude Code (internal), various |
| **Memory usage** | High | Lowest | Medium |
| **Error handling** | Exceptions | Explicit error returns | Exceptions + async errors |

---

## Decision Guide

**Choose Python if:**
- You want the most LLM libraries and examples available
- You're prototyping and want to iterate fast
- You want Rich's built-in markdown + syntax + diff (all in one package)
- Most agentic CLI examples and tutorials are in Python

**Choose Go if:**
- You want a single binary with zero dependencies for distribution
- Concurrency is critical (many parallel tool executions, subagents)
- You want the fastest startup time
- You enjoy the Charm ecosystem's design philosophy
- Memory efficiency matters (running on resource-constrained systems)

**Choose TypeScript if:**
- You want the most customizable TUI (React component model)
- You plan to add a web UI later (same language, shared types)
- Your team knows React
- You want Zod's developer experience for schema validation
- You want to share code between CLI and web frontend

---

**Back to:** [INDEX.md](../INDEX.md) --- Master navigation
