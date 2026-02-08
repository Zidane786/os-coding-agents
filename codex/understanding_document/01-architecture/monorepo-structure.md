# Monorepo Structure

## Top-Level Directory Layout

```
codex/
├── codex-rs/              # All Rust code (47 crates) — THE REAL PROJECT
├── codex-cli/             # Legacy TypeScript CLI (DEPRECATED, ignore)
├── shell-tool-mcp/        # TypeScript MCP server for shell tool
├── sdk/                   # TypeScript SDK (minimal)
├── docs/                  # User-facing documentation
├── scripts/               # Build and utility scripts
├── patches/               # Dependency patches
├── third_party/           # Third-party code
├── MODULE.bazel           # Bazel build configuration
├── Cargo.lock             # Rust dependency lock
├── pnpm-lock.yaml         # Node.js dependency lock
├── justfile               # Task runner commands
└── understanding_document/ # (This documentation)
```

---

## The Rust Workspace: All 47 Crates Explained

Everything important is under `codex-rs/`. Here's every crate grouped by role:

### Tier 1: Core (You Must Understand These)

| Crate | Directory | What It Does |
|-------|-----------|-------------|
| `codex-core` | `codex-rs/core/` | **The brain.** Contains the agent loop, LLM client, tool system, sandboxing, configuration, and session management. This is 80% of the project's logic. |
| `codex-cli` | `codex-rs/cli/` | **The entry point.** A "multitool" dispatcher that parses CLI arguments and routes to the right interface (TUI, exec, login, etc.) |
| `codex-tui` | `codex-rs/tui/` | **The terminal UI.** Built with Ratatui. Renders the chat interface, diffs, approvals, file search, and all visual elements. |
| `codex-exec` | `codex-rs/exec/` | **Headless mode.** Non-interactive execution — send a prompt, get a result, no UI. |

### Tier 2: Important Supporting Crates

| Crate | Directory | What It Does |
|-------|-----------|-------------|
| `codex-apply-patch` | `codex-rs/apply-patch/` | **Diff engine.** Parses unified diff format and applies patches to files. This is how the agent edits your code. |
| `codex-app-server` | `codex-rs/app-server/` | **IDE bridge.** JSON-RPC 2.0 server that powers VS Code/Cursor extensions. Communicates via stdio or WebSocket. |
| `codex-app-server-protocol` | `codex-rs/app-server-protocol/` | **IDE protocol definitions.** Defines the JSON-RPC messages between the app server and IDE extensions. |
| `codex-exec-server` | `codex-rs/exec-server/` | **Shell execution server.** Produces two binaries: `codex-exec-mcp-server` (shell as MCP) and `codex-execve-wrapper` (intercepts system calls for sandboxing). |
| `codex-mcp-server` | `codex-rs/mcp-server/` | **Codex as MCP server.** Exposes Codex itself as a tool that other agents can call. |
| `codex-rmcp-client` | `codex-rs/rmcp-client/` | **MCP client.** Connects to external MCP tool servers so the agent can use their tools. |
| `codex-login` | `codex-rs/login/` | **Authentication.** Handles ChatGPT OAuth, API keys, and device code flow. |

### Tier 3: Platform-Specific Sandboxing

| Crate | Directory | What It Does |
|-------|-----------|-------------|
| `codex-linux-sandbox` | `codex-rs/linux-sandbox/` | **Linux isolation.** Uses Landlock LSM and seccomp to restrict what commands can access. |
| `codex-windows-sandbox` | `codex-rs/windows-sandbox-rs/` | **Windows isolation.** Uses Windows restricted tokens to limit process capabilities. |
| `codex-execpolicy` | `codex-rs/execpolicy/` | **Execution policy.** Rules engine that decides which commands are allowed, denied, or need approval. |
| `codex-execpolicy-legacy` | `codex-rs/execpolicy-legacy/` | **Legacy policy.** Older version of execution policy, kept for backward compatibility. |
| `codex-process-hardening` | `codex-rs/process-hardening/` | **Process hardening.** Additional security measures for spawned processes. |

### Tier 4: API & Backend

| Crate | Directory | What It Does |
|-------|-----------|-------------|
| `codex-backend-client` | `codex-rs/backend-client/` | **OpenAI API client.** Low-level HTTP/WebSocket client for the OpenAI Responses API. |
| `codex-backend-openapi-models` | `codex-rs/backend-openapi-models/` | **API type definitions.** Auto-generated Rust types from OpenAI's OpenAPI spec. |
| `codex-responses-api-proxy` | `codex-rs/responses-api-proxy/` | **API proxy.** Middleware that can intercept and modify API requests/responses. |
| `codex-chatgpt` | `codex-rs/chatgpt/` | **ChatGPT client.** Specifically for ChatGPT integration (vs generic OpenAI API). |
| `codex-api` | `codex-rs/api/` | **API types.** Shared API type definitions. |

### Tier 5: State & Data

| Crate | Directory | What It Does |
|-------|-----------|-------------|
| `codex-state` | `codex-rs/state/` | **Session state.** SQLite-based persistence for sessions, turns, and metadata. |
| `codex-file-search` | `codex-rs/file-search/` | **File search tool.** Standalone tool for searching files in a codebase (also used as a CLI tool). |
| `codex-secrets` | `codex-rs/secrets/` | **Secret detection.** Identifies and protects sensitive data in code. |
| `codex-keyring-store` | `codex-rs/keyring-store/` | **Credential storage.** OS-level keyring integration for storing auth tokens securely. |

### Tier 6: Protocol & Communication

| Crate | Directory | What It Does |
|-------|-----------|-------------|
| `codex-protocol` | `codex-rs/protocol/` | **Wire protocol.** Defines all events, messages, and data structures exchanged between core and interfaces. |
| `codex-common` | `codex-rs/common/` | **Shared types.** Common data structures used across multiple crates. |
| `codex-client` | `codex-rs/client/` | **Client types.** Client-side protocol types. |

### Tier 7: Specialized Features

| Crate | Directory | What It Does |
|-------|-----------|-------------|
| `codex-ollama` | `codex-rs/ollama/` | **Ollama integration.** Connects to locally running Ollama for open-source models. |
| `codex-lmstudio` | `codex-rs/lmstudio/` | **LM Studio integration.** Connects to locally running LM Studio. |
| `codex-otel` | `codex-rs/otel/` | **Telemetry.** OpenTelemetry integration for performance monitoring and tracing. |
| `codex-feedback` | `codex-rs/feedback/` | **User feedback.** Collects and sends user feedback about the experience. |
| `codex-network-proxy` | `codex-rs/network-proxy/` | **Network proxy.** HTTP proxy for monitoring/controlling network access. |
| `codex-cloud-tasks` | `codex-rs/cloud-tasks/` | **Cloud tasks.** Integration with cloud-based task execution. |
| `codex-cloud-requirements` | `codex-rs/cloud-requirements/` | **Cloud requirements.** Defines requirements for cloud execution environments. |
| `codex-debug-client` | `codex-rs/debug-client/` | **Debug client.** Testing utility for debugging the protocol. |

### Tier 8: Utilities (Small Helper Crates)

| Crate | Directory | What It Does |
|-------|-----------|-------------|
| `codex-utils-absolute-path` | `codex-rs/utils/absolute-path/` | Path normalization to absolute paths |
| `codex-utils-cargo-bin` | `codex-rs/utils/cargo-bin/` | Finds cargo binary paths |
| `codex-utils-cache` | `codex-rs/utils/cache/` | Generic caching utilities |
| `codex-utils-home-dir` | `codex-rs/utils/home-dir/` | Cross-platform home directory detection |
| `codex-utils-image` | `codex-rs/utils/image/` | Image processing for vision models |
| `codex-utils-json-to-toml` | `codex-rs/utils/json-to-toml/` | JSON to TOML config conversion |
| `codex-utils-pty` | `codex-rs/utils/pty/` | Pseudo-terminal management |
| `codex-utils-readiness` | `codex-rs/utils/readiness/` | Service readiness checks |
| `codex-utils-string` | `codex-rs/utils/string/` | String manipulation helpers |

### Other

| Crate | Directory | What It Does |
|-------|-----------|-------------|
| `codex-ansi-escape` | `codex-rs/ansi-escape/` | ANSI escape code parsing for terminal output |
| `codex-arg0` | `codex-rs/arg0/` | argv[0] manipulation for process naming |
| `codex-async-utils` | `codex-rs/async-utils/` | Async helper functions |
| `codex-stdio-to-uds` | `codex-rs/stdio-to-uds/` | Bridges stdio to Unix domain sockets |
| `codex-experimental-api-macros` | `codex-rs/experimental-api-macros/` | Procedural macros for API definitions |
| `codex-app-server-test-client` | `codex-rs/app-server-test-client/` | Test harness for app server |

---

## What to Focus On If Building Your Own

**Read deeply:**
1. `codex-rs/core/` — The agent loop, tool system, client
2. `codex-rs/apply-patch/` — The diff engine
3. `codex-rs/tui/` — The UI (for inspiration)

**Skim:**
4. `codex-rs/cli/` — CLI argument parsing
5. `codex-rs/exec/` — Headless mode

**Skip (unless you need the specific feature):**
6. Everything else

---

**Previous:** [Overall Architecture →](./overall-architecture.md) | **Next:** [Build System →](./build-system.md)
