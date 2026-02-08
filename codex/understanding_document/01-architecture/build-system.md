# Build System

## Three Build Tools

This project uses three build tools, each for a different purpose:

### 1. Cargo (Rust Package Manager) — For Local Development

```bash
# Build everything
cargo build

# Build the main CLI binary
cargo build -p codex-cli

# Build in release mode (optimized)
cargo build --release -p codex-cli

# Run the CLI directly
cargo run -p codex-cli

# Run tests
cargo test

# Run a specific crate's tests
cargo test -p codex-core
```

**Config:** `Cargo.toml` (workspace root) + `Cargo.toml` in each crate

### 2. Bazel — For CI/CD and Release Builds

Bazel is used for production builds, cross-compilation, and CI:

```bash
# Build with Bazel
bazel build //codex-rs/cli:codex

# Run tests with Bazel
bazel test //...
```

**Config:** `MODULE.bazel` (root) + `BUILD.bazel` files throughout

**Release targets** (from Bazel):
- `codex-aarch64-apple-darwin.tar.gz` — Apple Silicon macOS
- `codex-x86_64-apple-darwin.tar.gz` — Intel macOS
- `codex-x86_64-unknown-linux-musl.tar.gz` — Linux x86_64
- `codex-aarch64-unknown-linux-musl.tar.gz` — Linux ARM64

### 3. Just (Task Runner) — For Convenience

The `justfile` at the repo root defines shortcuts:

```bash
just codex          # Build and run the CLI
just exec           # Run in exec (headless) mode
just fmt            # Format all code
just fix            # Run clippy linter with auto-fix
just test           # Run all tests
just bazel-codex    # Build via Bazel
just mcp-server-run # Run the MCP server
```

---

## Node.js Wrapper (Distribution Only)

The `codex-cli/` directory contains a Node.js package that:
1. Bundles pre-compiled Rust binaries for each platform
2. Detects your OS/architecture at runtime
3. Spawns the correct Rust binary

This is **only for distribution** (via npm). The actual code is all Rust.

```bash
# Install via npm (downloads pre-built Rust binary)
npm install -g @openai/codex

# This just runs the Rust binary under the hood
codex
```

---

## If You're Building Your Own

You don't need Bazel or a Node.js wrapper. Just pick your language's build tool:

| Language | Build Tool | Example |
|----------|-----------|---------|
| Python | `pip` / `poetry` / `uv` | `pip install -e .` |
| Rust | `cargo` | `cargo run` |
| TypeScript | `npm` / `pnpm` | `npx tsx src/index.ts` |
| Go | `go build` | `go run .` |

---

**Previous:** [Monorepo Structure →](./monorepo-structure.md) | **Next:** [How the Agent Works →](../02-agent-loop/how-the-agent-works.md)
