# Deep Agents: Project Overview

## What is Deep Agents?

Deep Agents is an agentic coding CLI built with Python, LangChain, and LangGraph. It provides
a general-purpose "deep agent" with sub-agent spawning, todo list capabilities, filesystem
operations, and shell execution. The project is structured as a monorepo containing four
packages that work together.

**Current version:** 0.3.11 (SDK), 0.0.18 (CLI)

---

## Monorepo Layout

```
deepagents/
├── libs/
│   ├── deepagents/          # SDK - core library
│   │   ├── deepagents/
│   │   │   ├── __init__.py
│   │   │   ├── _version.py          # __version__ = "0.3.11"
│   │   │   ├── graph.py             # create_deep_agent() entry point
│   │   │   ├── backends/            # Storage and execution backends
│   │   │   │   ├── protocol.py      # BackendProtocol, SandboxBackendProtocol
│   │   │   │   ├── state.py         # StateBackend (in-memory)
│   │   │   │   ├── filesystem.py    # FilesystemBackend (disk I/O)
│   │   │   │   ├── store.py         # StoreBackend (LangGraph BaseStore)
│   │   │   │   ├── composite.py     # CompositeBackend (path-based routing)
│   │   │   │   ├── local_shell.py   # LocalShellBackend (unrestricted shell)
│   │   │   │   └── sandbox.py       # BaseSandbox (Daytona, Modal, etc.)
│   │   │   └── middleware/          # Agent middleware stack
│   │   │       ├── _utils.py        # append_to_system_message()
│   │   │       ├── filesystem.py    # FilesystemMiddleware + FileData + tools
│   │   │       ├── memory.py        # MemoryMiddleware (AGENTS.md)
│   │   │       ├── skills.py        # SkillsMiddleware (progressive disclosure)
│   │   │       ├── subagents.py     # SubAgentMiddleware (task tool)
│   │   │       ├── summarization.py # SummarizationMiddleware
│   │   │       └── patch_tool_calls.py  # PatchToolCallsMiddleware
│   │   └── pyproject.toml
│   │
│   ├── cli/                 # CLI - terminal interface
│   │   ├── deepagents_cli/
│   │   └── pyproject.toml
│   │
│   ├── acp/                 # ACP - Agent Client Protocol (editor integration)
│   │   ├── deepagents_acp/
│   │   └── pyproject.toml
│   │
│   └── harbor/              # Harbor - evaluation framework
│       ├── deepagents_harbor/
│       └── pyproject.toml
│
├── understanding_documents/  # Architecture documentation (you are here)
└── AGENTS.md
```

---

## Package Descriptions

### 1. `deepagents` (SDK) -- `libs/deepagents`

The core library. Provides `create_deep_agent()` which assembles the full agent with
middleware, tools, and backends. This is the package you import when building agents
programmatically.

| Field         | Value                                              |
|---------------|----------------------------------------------------|
| Package name  | `deepagents`                                       |
| Version       | `0.3.11`                                           |
| Python        | `>=3.11,<4.0`                                      |
| Build system  | `setuptools>=73.0.0`                               |
| License       | MIT                                                |
| Entry point   | `from deepagents import create_deep_agent`         |

**Key dependencies:**

- `langchain-core>=1.2.7,<2.0.0`
- `langchain>=1.2.7,<2.0.0`
- `langchain-anthropic>=1.3.1,<2.0.0`
- `langchain-google-genai>=4.2.0,<5.0.0`
- `wcmatch` (glob matching)

### 2. `deepagents-cli` (CLI) -- `libs/cli`

Terminal interface for interactive use. Provides the `deepagents` command-line tool with
rich TUI using Textual, prompt-toolkit, and Rich.

| Field         | Value                                              |
|---------------|----------------------------------------------------|
| Package name  | `deepagents-cli`                                   |
| Version       | `0.0.18`                                           |
| Build system  | `hatchling`                                        |
| Entry points  | `deepagents`, `deepagents-cli`                     |
| License       | MIT                                                |

**Key dependencies:** `deepagents`, `textual`, `prompt-toolkit`, `rich`, `langgraph-checkpoint-sqlite`,
sandbox SDKs (`daytona`, `modal`, `runloop-api-client`), `tavily-python`.

### 3. `deepagents-acp` (ACP) -- `libs/acp`

Agent Client Protocol integration for editor-based workflows (e.g., VS Code extensions).
Exposes Deep Agents over the ACP protocol.

| Field         | Value                                              |
|---------------|----------------------------------------------------|
| Package name  | `deepagents-acp`                                   |
| Version       | `0.0.1`                                            |
| Build system  | `hatchling`                                        |
| Entry point   | `deepagents-acp` CLI                               |

### 4. `deepagents-harbor` (Harbor) -- `libs/harbor`

Evaluation framework using Harbor for benchmarking agent performance with LangSmith
tracing.

| Field         | Value                                              |
|---------------|----------------------------------------------------|
| Package name  | `deepagents-harbor`                                |
| Version       | `0.0.1`                                            |
| Build system  | `setuptools>=75.0`                                 |
| Dependencies  | `harbor`, `deepagents`, `deepagents-cli`, `modal`  |

---

## Dependency Graph

```
deepagents-harbor ──> deepagents-cli ──> deepagents
deepagents-acp ──────────────────────┘       │
                                              │
                                              v
                                 langchain / langgraph / langchain-anthropic
```

The SDK (`deepagents`) is the foundation. The CLI depends on the SDK. Harbor depends on
both the CLI and SDK. ACP depends on the SDK.

---

## Build System

The monorepo uses **uv** as its package manager with workspace-level configuration:

- **SDK** (`libs/deepagents`): Uses `setuptools>=73.0.0` with `setuptools.build_meta`.
- **CLI** (`libs/cli`): Uses `hatchling` with `hatchling.build`.
- **ACP** (`libs/acp`): Uses `hatchling`.
- **Harbor** (`libs/harbor`): Uses `setuptools>=75.0`.

Local development uses `uv` source links for editable installs:

```toml
# In libs/cli/pyproject.toml
[tool.uv.sources]
deepagents = { path = "../deepagents", editable = true }
```

---

## Quick Start: SDK Usage

```python
from deepagents import create_deep_agent
from langgraph.checkpoint.memory import InMemorySaver

# Create a basic deep agent with defaults
# Default model: claude-sonnet-4-5-20250929, max_tokens=20000
agent = create_deep_agent(checkpointer=InMemorySaver())

# Invoke the agent
result = agent.invoke(
    {"messages": [{"role": "user", "content": "List all Python files"}]},
    config={"configurable": {"thread_id": "my-session"}},
)
print(result["messages"][-1].content)
```

### With a custom model and backend

```python
from deepagents import create_deep_agent
from deepagents.backends.local_shell import LocalShellBackend

agent = create_deep_agent(
    model="openai:gpt-4o",                # Use any provider:model string
    backend=LocalShellBackend(root_dir="/my/project"),
    memory=["/AGENTS.md"],                 # Load project context
    skills=["/skills/"],                   # Load skill definitions
)
```

---

## Quick Start: CLI Usage

```bash
# Install the CLI
pip install deepagents-cli

# Run in interactive mode
deepagents

# Run with a specific prompt
deepagents "Find all TODO comments in this project"
```

---

## Public API Surface

The SDK exports the following from `deepagents/__init__.py`
(file: `libs/deepagents/deepagents/__init__.py`):

```python
__all__ = [
    "CompiledSubAgent",
    "FilesystemMiddleware",
    "MemoryMiddleware",
    "SubAgent",
    "SubAgentMiddleware",
    "__version__",
    "create_deep_agent",
]
```

---

## Related Documentation

- [The Middleware Pattern](./the-middleware-pattern.md) -- How middleware wraps the agent loop
- [Backends and Protocols](./backends-and-protocols.md) -- Storage and execution backends
- [State Management and Checkpointing](./state-management-and-checkpointing.md) -- LangGraph state
- [Agent Loop in Detail](./agent-loop-in-detail.md) -- Full execution trace
- [System Prompt Construction](./system-prompt-construction.md) -- How the prompt is assembled
