# Tech Stack Recommendations

This document covers library/framework recommendations for building your own agentic coding CLI in **Python**, **TypeScript**, or **Go**. Each section lists options per component, with code examples and phase-based recommendations.

---

# Python Stack

Python is the fastest to prototype with. Rich LLM SDK ecosystem, great TUI libraries, and the bottleneck is the LLM API anyway — not your language speed.

## LLM Client

| Library | Best For | Notes |
|---------|----------|-------|
| **`openai`** (recommended) | OpenAI, Azure, and OpenAI-compatible APIs | Works with Ollama, Together, LM Studio too — just change `base_url` |
| **`anthropic`** | Anthropic Claude models | Different API format, native tool use support |
| **`litellm`** | Multi-provider | Unified API for 100+ providers. More dependencies but maximum flexibility |
| **`httpx`** | Custom/raw | If you want full control over HTTP requests |

**Recommendation:** Start with `openai`. It works with most providers via `base_url`.

```python
# OpenAI
from openai import OpenAI
client = OpenAI()

# Ollama (same library!)
client = OpenAI(base_url="http://localhost:11434/v1", api_key="dummy")

# Anthropic (different library)
import anthropic
client = anthropic.Anthropic()
```

## Terminal UI

| Library | Complexity | Best For |
|---------|-----------|----------|
| **`print()` + `input()`** | Simplest | Phase 1 — just get it working |
| **`rich`** (recommended for Phase 2-3) | Low | Pretty output: colors, markdown, diffs, spinners, tables |
| **`prompt_toolkit`** | Medium | Advanced input: history, autocomplete, multi-line |
| **`textual`** (recommended for Phase 4) | High | Full TUI: scrollable views, overlays, widgets |
| **`curses`** | High | Low-level terminal control (not recommended, use textual instead) |

```python
# Phase 1: Plain
user_input = input("> ")
print(f"Agent: {response}")

# Phase 2-3: Rich
from rich.console import Console
from rich.markdown import Markdown
console = Console()
console.print(Markdown(response))

# Phase 4: Textual (full TUI framework)
from textual.app import App, ComposeResult
from textual.widgets import Header, Footer, RichLog, Input

class AgentApp(App):
    def compose(self) -> ComposeResult:
        yield Header()
        yield RichLog(id="chat")
        yield Input(placeholder="Type your prompt...")
        yield Footer()
```

## CLI Argument Parsing

| Library | Best For |
|---------|----------|
| **`argparse`** | Built-in, no dependencies |
| **`click`** | Clean decorator-based CLI |
| **`typer`** (recommended) | Modern, type-hint based (built on click) |

```python
import typer
app = typer.Typer()

@app.command()
def main(
    prompt: str = typer.Argument(None, help="Initial prompt"),
    model: str = typer.Option("gpt-4o", "--model", "-m"),
    auto_approve: bool = typer.Option(False, "--auto", "-a"),
):
    ...
```

## Diff & Patching

| Library | Best For |
|---------|----------|
| **`difflib`** (recommended) | Built-in, no dependencies. Generates unified diffs. |
| **`unidiff`** | Parsing existing unified diffs |
| **`git apply`** via subprocess | Applying diffs using git's battle-tested engine |

```python
import difflib

diff = difflib.unified_diff(old_lines, new_lines, fromfile="a/file", tofile="b/file")

from rich.syntax import Syntax
console.print(Syntax("".join(diff), "diff"))
```

## Streaming

| Approach | Best For |
|----------|----------|
| **`openai` stream=True** | Basic streaming with the OpenAI SDK |
| **`rich.live.Live`** | Live-updating rich output (streaming markdown) |
| **`sys.stdout.write` + flush** | Lowest level, most control |
| **Async generators** | If your app is async |

```python
# Basic streaming
for chunk in client.chat.completions.create(..., stream=True):
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)

# Rich live streaming
from rich.live import Live
from rich.markdown import Markdown
with Live() as live:
    for chunk in stream:
        full_text += chunk
        live.update(Markdown(full_text))
```

## Async Runtime

| Library | Best For |
|---------|----------|
| **`asyncio`** (recommended) | Standard async. Works with `openai`'s async client |
| **`trio`** | Structured concurrency (if you prefer trio's model) |

Most of your code can be synchronous for a first version. Only go async when you need concurrent operations (e.g., streaming + user input simultaneously).

## Configuration

| Library | Best For |
|---------|----------|
| **`tomllib`** (Python 3.11+) | TOML parsing (built-in) |
| **`pyyaml`** | YAML config files |
| **`pydantic`** | Config validation with type safety |
| **`dotenv`** | .env file support |

```python
import tomllib
with open("~/.myagent/config.toml", "rb") as f:
    config = tomllib.load(f)
```

## Session Persistence

| Library | Best For |
|---------|----------|
| **JSON files** (recommended to start) | Simplest persistence |
| **`sqlite3`** (built-in) | Structured data, queries |
| **`tinydb`** | Document-oriented, file-based |

## Testing

| Library | Best For |
|---------|----------|
| **`pytest`** | Standard testing |
| **`unittest.mock`** | Mocking LLM API calls |
| **`vcrpy`** | Recording/replaying HTTP interactions |

## Full Python Stack by Phase

### Phase 1 (MVP)
```
openai          — LLM client
rich            — Pretty output
(no other deps)
```

### Phase 3 (Polished)
```
openai          — LLM client
rich            — Pretty output
typer           — CLI arguments
tomllib         — Config (built-in)
```

### Phase 4 (Full TUI)
```
openai          — LLM client
textual         — Full TUI framework
typer           — CLI arguments
tomllib         — Config (built-in)
prompt_toolkit  — Advanced input (if not using textual)
```

### Phase 5 (Production)
```
openai/litellm  — Multi-provider LLM
textual          — Full TUI
typer            — CLI
pydantic         — Config validation
sqlite3          — Session persistence
```

---

# TypeScript / Node.js Stack

TypeScript gives you easy distribution (npm), excellent async primitives, and a huge ecosystem. The original Codex CLI was prototyped in TypeScript before being rewritten in Rust.

## LLM Client

| Library | Best For | Notes |
|---------|----------|-------|
| **`openai`** (recommended) | OpenAI and compatible APIs | Official SDK, excellent TypeScript types, streaming support |
| **`@anthropic-ai/sdk`** | Anthropic Claude models | Native tool use, streaming, TypeScript-first |
| **`ai` (Vercel AI SDK)** | Multi-provider + UI | Unified API, React hooks for streaming, supports OpenAI/Anthropic/Google |
| **`node-fetch` / `undici`** | Custom/raw | Full control, no SDK dependency |

```typescript
// OpenAI
import OpenAI from "openai";
const client = new OpenAI();

// Ollama (same library!)
const client = new OpenAI({ baseURL: "http://localhost:11434/v1", apiKey: "dummy" });

// Anthropic
import Anthropic from "@anthropic-ai/sdk";
const client = new Anthropic();

// Vercel AI SDK (multi-provider)
import { generateText } from "ai";
import { openai } from "@ai-sdk/openai";
const result = await generateText({ model: openai("gpt-4o"), prompt: "..." });
```

## Terminal UI

| Library | Complexity | Best For |
|---------|-----------|----------|
| **`console.log`** | Simplest | Phase 1 — just get it working |
| **`chalk` + `ora`** | Low | Colored output + spinners |
| **`ink`** (recommended) | Medium-High | React-based TUI. Components, state, layout — like building a React app in the terminal |
| **`blessed` / `neo-blessed`** | High | Full ncurses-style TUI (lower level than ink) |
| **`terminal-kit`** | Medium | Good balance of features and simplicity |
| **`marked-terminal`** | Low | Markdown rendering in terminal |

```typescript
// Phase 1: Plain
console.log(`Agent: ${response}`);

// Phase 2: Chalk + Ora
import chalk from "chalk";
import ora from "ora";
console.log(chalk.green("+ added line"));
console.log(chalk.red("- removed line"));
const spinner = ora("Thinking...").start();

// Phase 4: Ink (React for terminals)
import React from "react";
import { render, Text, Box } from "ink";

function AgentUI() {
  return (
    <Box flexDirection="column">
      <Text color="cyan">Agent Response:</Text>
      <Text>{response}</Text>
    </Box>
  );
}
render(<AgentUI />);
```

## CLI Argument Parsing

| Library | Best For |
|---------|----------|
| **`commander`** (recommended) | Most popular, clean API |
| **`yargs`** | Feature-rich, auto-generated help |
| **`meow`** | Minimal, for simple CLIs |
| **`clipanion`** | Type-safe, used by Yarn |

```typescript
import { Command } from "commander";

const program = new Command();
program
  .argument("[prompt]", "Initial prompt")
  .option("-m, --model <model>", "Model to use", "gpt-4o")
  .option("-a, --auto", "Auto-approve all actions")
  .action((prompt, options) => {
    // Start agent
  });
program.parse();
```

## Diff & Patching

| Library | Best For |
|---------|----------|
| **`diff`** (recommended) | Generate and apply unified diffs |
| **`jsdiff`** | Same as `diff` (alternate name) |
| **`patch-package`** | Apply patches to node_modules |
| **`git apply`** via `child_process` | Use git's engine |

```typescript
import { createTwoFilesPatch, applyPatch } from "diff";

// Generate diff
const patch = createTwoFilesPatch("a/file.ts", "b/file.ts", oldContent, newContent);

// Apply patch
const result = applyPatch(oldContent, patch);
```

## Streaming

```typescript
// OpenAI streaming
const stream = await client.chat.completions.create({
  model: "gpt-4o", messages, tools, stream: true,
});

for await (const chunk of stream) {
  const content = chunk.choices[0]?.delta?.content;
  if (content) process.stdout.write(content);
}

// Vercel AI SDK streaming (even simpler)
import { streamText } from "ai";
const result = streamText({ model: openai("gpt-4o"), messages });
for await (const chunk of result.textStream) {
  process.stdout.write(chunk);
}
```

## Async Runtime

TypeScript/Node.js has native async/await — no extra libraries needed. Use:
- **`async/await`** everywhere (built-in)
- **`readline`** for user input
- **`child_process`** (or `execa`) for shell execution

## Configuration

| Library | Best For |
|---------|----------|
| **`@iarna/toml`** | TOML parsing |
| **`js-yaml`** | YAML config files |
| **`zod`** (recommended) | Config validation with type inference |
| **`dotenv`** | .env file support |
| **`cosmiconfig`** | Auto-discover config files (package.json, .rc, .config.js) |

```typescript
import { z } from "zod";
import { readFileSync } from "fs";
import TOML from "@iarna/toml";

const ConfigSchema = z.object({
  model: z.string().default("gpt-4o"),
  approval_mode: z.enum(["always", "never", "auto"]).default("auto"),
  sandbox: z.boolean().default(true),
});

const raw = TOML.parse(readFileSync("~/.myagent/config.toml", "utf-8"));
const config = ConfigSchema.parse(raw);
```

## Shell Execution

| Library | Best For |
|---------|----------|
| **`execa`** (recommended) | Modern subprocess with streaming, timeout, kill |
| **`child_process`** | Built-in, no dependencies |
| **`node-pty`** | PTY support (interactive commands) |
| **`zx`** | Shell scripting in JS (Google) |

```typescript
import { execa } from "execa";

async function runShell(command: string, cwd: string) {
  try {
    const result = await execa("bash", ["-c", command], {
      cwd,
      timeout: 120_000,
      reject: false,  // Don't throw on non-zero exit
    });
    return {
      stdout: result.stdout.slice(0, 100_000),
      stderr: result.stderr.slice(0, 10_000),
      exitCode: result.exitCode,
    };
  } catch (e) {
    return { stdout: "", stderr: String(e), exitCode: -1 };
  }
}
```

## Session Persistence

| Library | Best For |
|---------|----------|
| **JSON files** (recommended to start) | Simplest |
| **`better-sqlite3`** | SQLite with sync API (fast) |
| **`lowdb`** | JSON file database (simple queries) |

## Testing

| Library | Best For |
|---------|----------|
| **`vitest`** (recommended) | Fast, Vite-powered, ESM-native |
| **`jest`** | Most popular, huge ecosystem |
| **`nock`** | HTTP mocking for API calls |
| **`msw`** | Mock Service Worker (intercepts network) |

## Full TypeScript Stack by Phase

### Phase 1 (MVP)
```
openai          — LLM client
chalk + ora     — Colored output + spinners
commander       — CLI arguments
```

### Phase 3 (Polished)
```
openai          — LLM client
chalk + ora     — Colored output
commander       — CLI arguments
diff            — Diff generation
execa           — Shell execution
zod             — Config validation
```

### Phase 4 (Full TUI)
```
openai          — LLM client
ink             — React-based TUI
commander       — CLI arguments
diff            — Diff generation
execa           — Shell execution
zod + cosmiconfig — Config
```

### Phase 5 (Production)
```
openai / ai     — Multi-provider LLM
ink             — Full TUI
commander       — CLI
zod             — Validation
better-sqlite3  — Session persistence
node-pty        — Interactive PTY
```

### Distribution Advantage

TypeScript's biggest advantage: **npm distribution**.

```bash
# Users install with one command:
npm install -g my-coding-agent

# Then run:
my-agent "fix the bug"
```

No binary compilation needed. Works on any platform with Node.js.

---

# Go Stack

Go gives you single-binary distribution (no runtime needed), excellent concurrency, fast compilation, and strong cross-compilation. Great for a polished, distributable CLI tool.

## LLM Client

| Library | Best For | Notes |
|---------|----------|-------|
| **`github.com/sashabaranov/go-openai`** (recommended) | OpenAI-compatible APIs | Most popular, streaming support, tool calling |
| **`github.com/anthropics/anthropic-sdk-go`** | Anthropic Claude models | Official SDK |
| **`net/http`** | Custom/raw | Full control with standard library, but more boilerplate |

```go
package main

import (
    "context"
    openai "github.com/sashabaranov/go-openai"
)

// OpenAI
client := openai.NewClient("sk-...")

// Ollama (same library)
config := openai.DefaultConfig("dummy")
config.BaseURL = "http://localhost:11434/v1"
client := openai.NewClientWithConfig(config)

// Make a tool-calling request
resp, err := client.CreateChatCompletion(ctx, openai.ChatCompletionRequest{
    Model:    openai.GPT4o,
    Messages: messages,
    Tools:    tools,
})
```

## Terminal UI

| Library | Complexity | Best For |
|---------|-----------|----------|
| **`fmt.Println`** | Simplest | Phase 1 |
| **`github.com/charmbracelet/lipgloss`** (recommended) | Low | Styled terminal output — colors, borders, layout |
| **`github.com/charmbracelet/glamour`** | Low | Markdown rendering in terminal |
| **`github.com/charmbracelet/bubbletea`** (recommended for Phase 4) | High | Full TUI framework — Elm architecture, components, events |
| **`github.com/charmbracelet/bubbles`** | High | Pre-built components for bubbletea (spinners, text inputs, lists) |
| **`github.com/charmbracelet/huh`** | Medium | Beautiful forms and prompts |

The **Charm** ecosystem in Go is excellent — arguably the best terminal UI ecosystem in any language.

```go
// Phase 1: Plain
fmt.Printf("Agent: %s\n", response)

// Phase 2: Lipgloss + Glamour
import (
    "github.com/charmbracelet/lipgloss"
    "github.com/charmbracelet/glamour"
)

// Styled output
style := lipgloss.NewStyle().Foreground(lipgloss.Color("205")).Bold(true)
fmt.Println(style.Render("Agent Response:"))

// Markdown rendering
rendered, _ := glamour.Render(markdownText, "dark")
fmt.Print(rendered)

// Phase 4: Bubbletea (full TUI)
import tea "github.com/charmbracelet/bubbletea"

type model struct {
    messages []string
    input    textinput.Model
    viewport viewport.Model
}

func (m model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    switch msg := msg.(type) {
    case tea.KeyMsg:
        if msg.Type == tea.KeyEnter {
            // Submit prompt to agent
        }
    }
    return m, nil
}

func (m model) View() string {
    return fmt.Sprintf("%s\n%s", m.viewport.View(), m.input.View())
}
```

## CLI Argument Parsing

| Library | Best For |
|---------|----------|
| **`github.com/spf13/cobra`** (recommended) | Most popular, used by Docker/Kubernetes/Hugo |
| **`flag`** | Built-in standard library |
| **`github.com/urfave/cli`** | Simple and clean API |
| **`github.com/alecthomas/kong`** | Struct-tag based, less boilerplate |

```go
import "github.com/spf13/cobra"

var rootCmd = &cobra.Command{
    Use:   "myagent [prompt]",
    Short: "An agentic coding CLI",
    Args:  cobra.MaximumNArgs(1),
    Run: func(cmd *cobra.Command, args []string) {
        model, _ := cmd.Flags().GetString("model")
        autoApprove, _ := cmd.Flags().GetBool("auto")
        // Start agent
    },
}

func init() {
    rootCmd.Flags().StringP("model", "m", "gpt-4o", "Model to use")
    rootCmd.Flags().BoolP("auto", "a", false, "Auto-approve all actions")
}
```

## Diff & Patching

| Library | Best For |
|---------|----------|
| **`github.com/sergi/go-diff`** (recommended) | Generate unified diffs |
| **`os/exec` + `git apply`** | Apply patches using git |
| **`github.com/sourcegraph/go-diff`** | Parse unified diffs (used by Sourcegraph) |

```go
import (
    "github.com/sergi/go-diff/diffmatchpatch"
    "github.com/sourcegraph/go-diff/diff"
)

// Generate diff
dmp := diffmatchpatch.New()
diffs := dmp.DiffMain(oldText, newText, false)
patch := dmp.PatchMake(oldText, diffs)
patchText := dmp.PatchToText(patch)

// Display with color
for _, d := range diffs {
    switch d.Type {
    case diffmatchpatch.DiffInsert:
        fmt.Printf("\033[32m+%s\033[0m", d.Text)  // Green
    case diffmatchpatch.DiffDelete:
        fmt.Printf("\033[31m-%s\033[0m", d.Text)  // Red
    }
}
```

## Streaming

```go
// OpenAI streaming
stream, err := client.CreateChatCompletionStream(ctx, openai.ChatCompletionRequest{
    Model:    openai.GPT4o,
    Messages: messages,
    Tools:    tools,
    Stream:   true,
})
defer stream.Close()

for {
    chunk, err := stream.Recv()
    if err == io.EOF {
        break
    }
    if chunk.Choices[0].Delta.Content != "" {
        fmt.Print(chunk.Choices[0].Delta.Content)
    }
}
```

## Concurrency

Go's goroutines and channels are perfect for agents:

```go
// Run tool calls in parallel
results := make(chan ToolResult, len(toolCalls))
for _, tc := range toolCalls {
    go func(call ToolCall) {
        results <- executeTool(call)
    }(tc)
}

// Collect results
for range toolCalls {
    result := <-results
    messages = append(messages, result.ToMessage())
}
```

## Shell Execution

```go
import (
    "context"
    "os/exec"
    "time"
)

func runShell(command, cwd string) (string, string, int) {
    ctx, cancel := context.WithTimeout(context.Background(), 120*time.Second)
    defer cancel()

    cmd := exec.CommandContext(ctx, "bash", "-c", command)
    cmd.Dir = cwd

    var stdout, stderr bytes.Buffer
    cmd.Stdout = &stdout
    cmd.Stderr = &stderr

    err := cmd.Run()
    exitCode := 0
    if exitErr, ok := err.(*exec.ExitError); ok {
        exitCode = exitErr.ExitCode()
    }

    // Truncate
    out := stdout.String()
    if len(out) > 100_000 {
        out = out[:100_000] + "\n[... truncated ...]"
    }

    return out, stderr.String(), exitCode
}
```

## Configuration

| Library | Best For |
|---------|----------|
| **`github.com/BurntSushi/toml`** | TOML parsing |
| **`github.com/spf13/viper`** (recommended) | Multi-format config with env var support |
| **`gopkg.in/yaml.v3`** | YAML parsing |
| **`encoding/json`** | JSON (built-in) |

```go
import "github.com/spf13/viper"

func loadConfig() {
    viper.SetConfigName("config")
    viper.SetConfigType("toml")
    viper.AddConfigPath("$HOME/.myagent")
    viper.SetDefault("model", "gpt-4o")
    viper.SetDefault("approval_mode", "auto")
    viper.AutomaticEnv()
    viper.ReadInConfig()
}
```

## Session Persistence

| Library | Best For |
|---------|----------|
| **JSON files** | Simplest |
| **`modernc.org/sqlite`** (recommended) | Pure-Go SQLite (no CGO needed, easy cross-compile) |
| **`github.com/mattn/go-sqlite3`** | SQLite with CGO (faster but harder to cross-compile) |
| **`go.etcd.io/bbolt`** | Embedded key-value store |

## Testing

| Library | Best For |
|---------|----------|
| **`testing`** (built-in, recommended) | Standard Go testing |
| **`github.com/stretchr/testify`** | Assertions and mocking |
| **`net/http/httptest`** | HTTP server mocking (built-in) |

## Full Go Stack by Phase

### Phase 1 (MVP)
```
go-openai       — LLM client
lipgloss        — Styled output
cobra           — CLI arguments
```

### Phase 3 (Polished)
```
go-openai       — LLM client
lipgloss        — Styled output
glamour         — Markdown rendering
cobra           — CLI arguments
go-diff         — Diff generation
```

### Phase 4 (Full TUI)
```
go-openai       — LLM client
bubbletea       — Full TUI framework
bubbles         — TUI components
lipgloss        — Styling
glamour         — Markdown
cobra           — CLI arguments
```

### Phase 5 (Production)
```
go-openai       — LLM client
bubbletea       — Full TUI
cobra + viper   — CLI + config
modernc sqlite  — Session persistence
go-diff         — Diff engine
```

### Distribution Advantage

Go's biggest advantage: **single binary, zero dependencies**.

```bash
# Cross-compile for every platform
GOOS=darwin  GOARCH=arm64 go build -o myagent-mac-arm64
GOOS=linux   GOARCH=amd64 go build -o myagent-linux-amd64
GOOS=windows GOARCH=amd64 go build -o myagent-windows.exe

# Users download one file and run it. No runtime needed.
./myagent "fix the bug"
```

---

# Language Comparison Summary

| Factor | Python | TypeScript | Go |
|--------|--------|------------|-----|
| **Dev speed** | Fastest | Fast | Medium |
| **LLM SDKs** | Excellent | Excellent | Good |
| **TUI ecosystem** | Good (textual, rich) | Good (ink, charm ports) | Excellent (bubbletea) |
| **Distribution** | Needs Python runtime | Needs Node.js runtime | Single binary |
| **Performance** | Slow (doesn't matter for agents) | Medium | Fast |
| **Type safety** | Optional (mypy) | Built-in | Built-in |
| **Async model** | asyncio (can be tricky) | Native async/await | Goroutines (excellent) |
| **Cross-platform** | Interpreter-based | Interpreter-based | Native binaries |
| **Learning curve** | Low | Low-Medium | Medium |
| **Best for** | Prototyping, showcasing | Web-adjacent tools, npm distribution | Polished CLI tools, production distribution |

### Recommendation by Goal

| Your Goal | Best Choice | Why |
|-----------|------------|-----|
| **Fastest prototype / showcase** | Python | Least code, fastest iteration |
| **Distribute via npm** | TypeScript | One `npm install -g` and it works |
| **Polished distributable binary** | Go | Single binary, excellent TUI with Charm |
| **Maximum performance** | Rust (like Codex) | But 10x more development time |
| **Learn agent patterns** | Python | Simplest code to read and modify |

---

**Previous:** [Minimum Viable Agent →](./minimum-viable-agent.md) | **Next:** [Architecture Decisions →](./architecture-decisions.md)
