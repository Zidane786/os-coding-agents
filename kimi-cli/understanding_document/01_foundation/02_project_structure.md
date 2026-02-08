# Project Structure & Tech Stack

> **What is this?** A map of how the Kimi CLI project is organized on disk, what each directory does, what technologies it uses, and how to run it.

---

## Top-Level Directory Layout

```
kimi-cli/
├── src/kimi_cli/          # Main Python application source code
├── packages/              # Internal libraries (workspace packages)
│   ├── kosong/            # LLM abstraction layer (multi-provider)
│   ├── kaos/              # OS abstraction (local + SSH file ops)
│   └── kimi-code/         # Kimi-specific API integration
├── web/                   # Web UI frontend (React + TypeScript)
├── tests/                 # Unit tests
├── tests_e2e/             # End-to-end tests
├── tests_ai/              # AI-powered tests
├── docs/                  # VitePress documentation site
├── examples/              # Example projects and demos
├── sdks/                  # SDK for external consumers
│   └── kimi-sdk/          # Python SDK package
├── scripts/               # Build and utility scripts
├── .agents/skills/        # Agent skill definitions
├── .github/workflows/     # CI/CD pipeline definitions
└── pyproject.toml         # Project configuration (uv workspace root)
```

## The Main Application: `src/kimi_cli/`

This is where all the core logic lives:

```
src/kimi_cli/
├── cli/                   # CLI entry points (Typer commands)
│   ├── __init__.py        # Main `kimi` command definition
│   ├── info.py            # `kimi info` subcommand
│   ├── mcp.py             # `kimi mcp` subcommand (MCP management)
│   ├── toad.py            # `kimi toad` subcommand
│   └── web.py             # `kimi web` subcommand (launch web UI)
│
├── soul/                  # The "brain" --- agent loop and core logic
│   ├── kimisoul.py        # Main soul: run(), _turn(), _agent_loop(), _step()
│   ├── agent.py           # Agent dataclass, Runtime, LaborMarket, load_agent()
│   ├── context.py         # Conversation history (JSONL persistence)
│   ├── compaction.py       # Context summarization when too large
│   ├── approval.py        # Permission system (approve/reject actions)
│   ├── denwarenji.py      # D-Mail time-travel (checkpoint revert)
│   ├── toolset.py         # KimiToolset: tool loading, dispatch, MCP tools
│   ├── message.py         # Message utilities and validation
│   └── slash.py           # Built-in slash command registry
│
├── tools/                 # All tool implementations
│   ├── file/              # File operations
│   │   ├── read.py        # ReadFile tool
│   │   ├── write.py       # WriteFile tool
│   │   ├── replace.py     # StrReplaceFile tool (string-based editing)
│   │   ├── glob.py        # Glob tool (file search by pattern)
│   │   ├── grep_local.py  # Grep tool (content search via ripgrep)
│   │   └── read_media.py  # ReadMedia tool (images, audio)
│   ├── shell/             # Shell tool (command execution)
│   ├── web/               # Web tools
│   │   ├── search.py      # SearchWeb tool
│   │   └── fetch.py       # FetchURL tool
│   ├── multiagent/        # Subagent tools
│   │   ├── task.py        # Task tool (spawn subagent)
│   │   └── create.py      # CreateAgent tool (dynamic subagents)
│   ├── dmail/             # SendDMail tool (time-travel)
│   ├── think/             # Think tool (scratchpad for reasoning)
│   └── todo/              # TodoWrite tool (task tracking)
│
├── wire/                  # Communication layer (Soul <-> UI)
│   ├── types.py           # All wire message types (events, requests)
│   ├── protocol.py        # Wire protocol (BroadcastQueue, pub-sub)
│   ├── jsonrpc.py         # JSON-RPC 2.0 implementation for external clients
│   ├── server.py          # Wire server for IDE integration
│   ├── file.py            # Wire message logging (wire.jsonl)
│   └── serde.py           # Serialization/deserialization helpers
│
├── ui/                    # User interface implementations
│   ├── shell/             # Terminal UI (interactive mode)
│   │   ├── __init__.py    # Main shell UI logic
│   │   ├── visualize.py   # Streaming response visualization
│   │   ├── console.py     # Rich console setup
│   │   ├── prompt.py      # Input prompt (prompt-toolkit)
│   │   ├── keyboard.py    # Key bindings
│   │   └── slash.py       # Slash command completion
│   ├── print/             # Non-interactive print mode
│   └── acp/               # ACP (IDE integration) UI
│
├── web/                   # Web UI backend
│   ├── app.py             # FastAPI application setup
│   ├── auth.py            # Web authentication
│   ├── models.py          # API request/response models
│   ├── api/               # REST API endpoints
│   │   ├── sessions.py    # Session management endpoints
│   │   ├── config.py      # Configuration endpoints
│   │   └── open_in.py     # "Open in editor" endpoint
│   ├── runner/            # Session execution
│   │   ├── worker.py      # Background session workers
│   │   ├── process.py     # Process management
│   │   └── messages.py    # Worker message types
│   └── store/             # Data persistence
│       └── sessions.py    # Session storage
│
├── auth/                  # Authentication
│   ├── oauth.py           # OAuth 2.0 device flow
│   └── platforms.py       # Platform-specific auth configs
│
├── prompts/               # System prompt templates
│   ├── init.md            # Main system prompt template
│   └── compact.md         # Compaction prompt template
│
├── skills/                # Skills module
├── skill/                 # Skill loading and flow execution
├── acp/                   # Agent Client Protocol implementation
├── utils/                 # Shared utilities (~26 modules)
├── app.py                 # Application orchestration
├── config.py              # Configuration management
├── session.py             # Session dataclass and lifecycle
├── agentspec.py           # Agent specification parser (YAML)
├── llm.py                 # LLM wrapper with capabilities
├── metadata.py            # Metadata persistence
└── constant.py            # Project constants
```

## Internal Libraries (Workspace Packages)

### Kosong (`packages/kosong/`)
The LLM abstraction layer. See [03_llm_communication/02_kosong_llm_abstraction.md](../03_llm_communication/02_kosong_llm_abstraction.md).

```
kosong/src/kosong/
├── __init__.py            # step() and generate() functions
├── _generate.py           # Core streaming generation loop
├── message.py             # Message, ContentPart, ToolCall types
├── chat_provider/         # Provider interface + implementations
│   ├── __init__.py        # ChatProvider protocol, TokenUsage
│   ├── openai_common.py   # OpenAI-compatible provider base
│   └── kimi.py            # Kimi API provider
├── contrib/               # Community providers
│   ├── chat_provider/
│   │   ├── anthropic.py   # Anthropic Claude provider
│   │   ├── google_genai.py # Google Gemini provider
│   │   ├── openai_legacy.py    # OpenAI legacy completions
│   │   └── openai_responses.py # OpenAI responses API
│   └── context/
│       └── linear.py      # Linear context management
├── tooling/               # Tool abstractions
│   ├── __init__.py        # Tool, CallableTool, CallableTool2, Toolset
│   ├── simple.py          # SimpleToolset implementation
│   ├── mcp.py             # MCP tool support
│   └── error.py           # Tool error types
└── utils/                 # Shared utilities
    ├── jsonschema.py       # JSON schema helpers
    └── typing.py          # Type utilities
```

### Kaos (`packages/kaos/`)
OS abstraction layer for local and remote file operations.

```
kaos/src/kaos/
├── __init__.py            # Main API (exec, etc.)
├── path.py                # KaosPath --- abstract path that works locally and over SSH
├── local.py               # Local execution backend
├── ssh.py                 # SSH execution backend
└── _current.py            # Current context tracking
```

## Web Frontend (`web/`)

```
web/
├── src/
│   ├── App.tsx            # Root React component
│   ├── main.tsx           # Entry point
│   ├── components/ui/     # Reusable UI components (shadcn/ui)
│   ├── features/
│   │   ├── chat/          # Chat interface components
│   │   ├── sessions/      # Session management UI
│   │   └── tool/          # Tool result rendering
│   ├── hooks/             # React hooks
│   └── lib/               # Utilities
├── package.json           # npm dependencies
├── vite.config.ts         # Vite build configuration
└── tailwind.config.ts     # Tailwind CSS configuration
```

## Tech Stack Summary

| Layer | Technology | Purpose |
|-------|-----------|---------|
| CLI framework | Typer | Command-line argument parsing |
| Core language | Python 3.12+ | Main application language |
| Async runtime | asyncio | Concurrent execution |
| LLM abstraction | Kosong (internal) | Multi-provider LLM interface |
| OS abstraction | Kaos/pykaos (internal) | Local + SSH file operations |
| Data validation | Pydantic | Model validation, JSON schema generation |
| Terminal UI | Rich + prompt-toolkit | Formatted output + interactive input |
| Web backend | FastAPI + Uvicorn | REST API + WebSocket server |
| Web frontend | React 19 + TypeScript | Browser-based UI |
| Build tool | Vite | Frontend build/dev server |
| Styling | Tailwind CSS + shadcn/ui | UI styling and components |
| State management | Zustand | React state management |
| Package manager | uv | Python package/workspace management |
| Testing | pytest + pytest-asyncio | Unit and integration tests |
| CI/CD | GitHub Actions | Automated testing and releases |

## How to Run It

```bash
# Install dependencies (using uv, the Python package manager)
uv sync

# Run the CLI
uv run kimi

# Run the web UI
uv run kimi web

# Run tests
uv run pytest
```

The main entry point is defined in `pyproject.toml`:
```toml
[project.scripts]
kimi = "kimi_cli.cli:cli"
kimi-cli = "kimi_cli.cli:cli"
```

This maps the `kimi` command to the Typer app defined in `src/kimi_cli/cli/__init__.py`.

## Why This Matters for Building Your Own

Understanding this structure reveals the natural layers of an agentic CLI:

1. **Separate the brain from the UI** --- The `soul/` and `ui/` directories are completely independent
2. **Extract reusable libraries** --- `kosong` and `kaos` are standalone packages that could be used by other projects
3. **Tool plugins are isolated** --- Each tool in `tools/` is a self-contained module
4. **The wire is the bridge** --- `wire/` decouples everything, allowing terminal, web, and IDE UIs

---

**Next:** [03_end_to_end_flow.md](./03_end_to_end_flow.md) --- What happens from startup to response
