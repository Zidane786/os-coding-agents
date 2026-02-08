# JavaScript/TypeScript Ecosystem for Building Agentic CLIs

> This document catalogs every major JavaScript/TypeScript package you would use
> to build an agentic CLI. For each package: what it does, when to use it, how
> to install it, and a brief code example.
>
> Deep Agents is written in Python, so none of these packages are direct
> dependencies. This guide is for developers who want to build a similar system
> in the JavaScript/TypeScript ecosystem.

---

## LLM SDKs

These packages provide direct access to LLM provider APIs.

### `@anthropic-ai/sdk` -- Anthropic API SDK

```
npm install @anthropic-ai/sdk
```

The official TypeScript/JavaScript SDK for the Anthropic API. Provides access to
Claude models with streaming, tool calling, prompt caching, and batch support.

**When to use:** When you want direct, low-level access to Claude models from
Node.js or a browser environment.

```typescript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();
const message = await client.messages.create({
  model: "claude-sonnet-4-5-20250929",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude" }],
});
console.log(message.content[0].text);
```

---

### `openai` -- OpenAI API SDK

```
npm install openai
```

The official TypeScript/JavaScript SDK for the OpenAI API. Supports GPT models,
streaming, function calling, structured outputs, and assistants.

**When to use:** When you want direct access to OpenAI models from a
JavaScript/TypeScript application.

```typescript
import OpenAI from "openai";

const client = new OpenAI();
const response = await client.chat.completions.create({
  model: "gpt-4o",
  messages: [{ role: "user", content: "Hello, GPT" }],
});
console.log(response.choices[0].message.content);
```

---

### `@google/generative-ai` -- Google Gemini SDK

```
npm install @google/generative-ai
```

The official JavaScript SDK for Google's Gemini models. Supports multimodal
inputs, tool calling, and streaming.

**When to use:** When you want direct access to Gemini models from a
JavaScript/TypeScript application.

```typescript
import { GoogleGenerativeAI } from "@google/generative-ai";

const genAI = new GoogleGenerativeAI("YOUR_API_KEY");
const model = genAI.getGenerativeModel({ model: "gemini-2.0-flash" });
const result = await model.generateContent("Hello, Gemini");
console.log(result.response.text());
```

---

## Agent Frameworks

Frameworks that provide agent orchestration on top of raw LLM APIs.

### `ai` (Vercel AI SDK) -- Streaming, Tool Calling, Multi-Provider

```
npm install ai @ai-sdk/anthropic @ai-sdk/openai
```

The Vercel AI SDK provides a unified interface for LLM interactions with
first-class streaming support, tool calling, structured outputs, and
multi-provider compatibility. It is the most popular TypeScript-first AI
framework.

**When to use:** When building a TypeScript agent and you want excellent
streaming support, multi-provider switching, and a clean tool-calling API.

```typescript
import { generateText, tool } from "ai";
import { anthropic } from "@ai-sdk/anthropic";
import { z } from "zod";

const result = await generateText({
  model: anthropic("claude-sonnet-4-5-20250929"),
  tools: {
    readFile: tool({
      description: "Read a file from the filesystem",
      parameters: z.object({ path: z.string() }),
      execute: async ({ path }) => {
        const fs = await import("fs/promises");
        return fs.readFile(path, "utf-8");
      },
    }),
  },
  maxSteps: 10,
  prompt: "Read the package.json and tell me the project name",
});
console.log(result.text);
```

---

### `langchain` -- JavaScript Port of LangChain

```
npm install langchain @langchain/core @langchain/anthropic
```

The JavaScript/TypeScript port of the LangChain framework. Provides model
abstractions, tool definitions, chains, and agent builders.

**When to use:** When you want framework consistency with the Python LangChain
ecosystem, or when porting a Python LangChain agent to JavaScript.

```typescript
import { ChatAnthropic } from "@langchain/anthropic";
import { HumanMessage } from "@langchain/core/messages";

const model = new ChatAnthropic({ modelName: "claude-sonnet-4-5-20250929" });
const response = await model.invoke([new HumanMessage("Hello from LangChain JS")]);
console.log(response.content);
```

---

### `mastra` -- TypeScript Agent Framework

```
npm install mastra
```

A TypeScript-first agent framework focused on building production agents with
tool calling, memory, and workflows. Designed for rapid development with
type safety.

**When to use:** When you want a TypeScript-native agent framework with built-in
workflow orchestration and type-safe tool definitions.

```typescript
import { Agent } from "mastra";

const agent = new Agent({
  name: "researcher",
  instructions: "You are a helpful research assistant.",
  model: { provider: "ANTHROPIC", name: "claude-sonnet-4-5-20250929" },
});

const response = await agent.generate("What is quantum computing?");
console.log(response.text);
```

---

## TUI / Terminal

Packages for building terminal user interfaces in JavaScript.

### `ink` -- React for CLI (JSX Components in Terminal)

```
npm install ink react
```

A React renderer for the terminal. Write CLI apps using JSX components with the
full power of React (state, hooks, effects). This is the closest JavaScript
equivalent to Python's Textual framework.

**When to use:** When you want to build a rich, interactive terminal UI using
React's component model.

```tsx
import React, { useState, useEffect } from "react";
import { render, Text, Box } from "ink";

const App = () => {
  const [count, setCount] = useState(0);
  useEffect(() => {
    const timer = setInterval(() => setCount((c) => c + 1), 1000);
    return () => clearInterval(timer);
  }, []);
  return (
    <Box flexDirection="column">
      <Text bold>Agent Running</Text>
      <Text>Steps completed: {count}</Text>
    </Box>
  );
};

render(<App />);
```

---

### `blessed` -- Curses-Like Terminal UI

```
npm install blessed
```

A comprehensive curses-like library for building terminal UIs with windows,
forms, lists, tables, and more. Lower-level than Ink but more powerful for
complex layouts.

**When to use:** When you need a traditional curses-style terminal application
with windows, scrollable lists, and complex layouts.

```javascript
const blessed = require("blessed");

const screen = blessed.screen({ smartCSR: true });
const box = blessed.box({
  top: "center",
  left: "center",
  width: "50%",
  height: "50%",
  content: "Hello, Agent!",
  border: { type: "line" },
});
screen.append(box);
screen.key(["q", "C-c"], () => process.exit(0));
screen.render();
```

---

### `terminal-kit` -- Comprehensive Terminal Toolkit

```
npm install terminal-kit
```

A comprehensive terminal library with cursor control, color, input handling,
menus, progress bars, and drawing. A batteries-included solution.

**When to use:** When you need a full-featured terminal toolkit without adopting
a React-like paradigm.

```javascript
const term = require("terminal-kit").terminal;

term.bold.cyan("Agent Status: ");
term.green("Running\n");
term.progressBar({
  width: 40,
  title: "Processing:",
  percent: true,
});
```

---

### `ora` -- Elegant Terminal Spinners

```
npm install ora
```

Provides elegant, animated spinners for terminal output. Perfect for showing
loading states during LLM API calls.

**When to use:** When you need a simple loading indicator while waiting for
async operations like API calls.

```javascript
import ora from "ora";

const spinner = ora("Thinking...").start();
// ... await LLM response
spinner.succeed("Response received");
```

---

### `chalk` -- Terminal Colors

```
npm install chalk
```

A library for styling terminal strings with colors, bold, underline, and other
modifiers. The most popular Node.js terminal color library.

**When to use:** When you need colored or styled terminal output.

```javascript
import chalk from "chalk";

console.log(chalk.blue.bold("Agent:") + " " + chalk.green("Task completed"));
console.log(chalk.red("Error:") + " File not found");
```

---

### `cli-spinners` -- Spinner Frame Data

```
npm install cli-spinners
```

A collection of spinner frame data (dots, lines, arrows, etc.) for terminal
spinners. Typically used as a data source for custom spinner implementations.

**When to use:** When building a custom spinner and you want access to many
animation frame sets.

```javascript
import cliSpinners from "cli-spinners";

console.log(cliSpinners.dots.frames);   // ['⠋', '⠙', '⠹', '⠸', '⠼', '⠴', '⠦', '⠧', '⠇', '⠏']
console.log(cliSpinners.dots.interval); // 80
```

---

## Shell Execution

Packages for running external commands and processes.

### `child_process` -- Node.js Standard Library

```javascript
import { exec, spawn } from "node:child_process"; // stdlib, no install
```

Node.js built-in module for spawning child processes. Provides `exec` (buffered
output), `spawn` (streaming output), and `execFile` (direct binary execution).

**When to use:** For basic command execution needs without additional
dependencies.

```javascript
import { execSync } from "node:child_process";

const output = execSync("git status", { encoding: "utf-8" });
console.log(output);
```

---

### `execa` -- Better Subprocess Management

```
npm install execa
```

A modern replacement for `child_process` with a cleaner API, better error
handling, promise-based execution, and piping support.

**When to use:** When you need improved subprocess handling with better defaults,
error messages, and streaming support.

```javascript
import { execa } from "execa";

const { stdout } = await execa("git", ["status"]);
console.log(stdout);

// Piping
const { stdout: grepResult } = await execa("git", ["log", "--oneline"]).pipe(
  execa("head", ["-5"])
);
```

---

### `node-pty` -- Pseudo-Terminal for Interactive Commands

```
npm install node-pty
```

Creates pseudo-terminals (PTYs) for running interactive commands that expect a
real terminal (colors, cursor movement, password prompts).

**When to use:** When you need to run interactive commands that require a
terminal (e.g., SSH, vim, interactive installers).

```javascript
import * as pty from "node-pty";

const shell = pty.spawn("bash", [], {
  name: "xterm-color",
  cols: 80,
  rows: 30,
});
shell.onData((data) => process.stdout.write(data));
shell.write("ls -la\r");
```

---

## File Operations

Packages for filesystem manipulation.

### `fs/promises` -- Node.js Async File System

```javascript
import { readFile, writeFile, readdir } from "node:fs/promises"; // stdlib
```

Node.js built-in async filesystem API. Provides promise-based file reading,
writing, directory listing, and stat operations.

**When to use:** For all basic file operations in Node.js.

```javascript
import { readFile, writeFile, mkdir } from "node:fs/promises";

const content = await readFile("src/app.ts", "utf-8");
await mkdir("output", { recursive: true });
await writeFile("output/result.txt", content);
```

---

### `glob` / `fast-glob` -- Pattern Matching

```
npm install fast-glob
```

Libraries for matching files using glob patterns. `fast-glob` is significantly
faster than the older `glob` package and supports `**` recursive matching.

**When to use:** When you need to find files matching a pattern across a
directory tree.

```javascript
import fg from "fast-glob";

const pyFiles = await fg("**/*.py", { cwd: "/project" });
const configs = await fg(["*.json", "*.yaml"], { cwd: "/project" });
console.log(pyFiles);
```

---

### `chokidar` -- File Watching

```
npm install chokidar
```

A reliable, efficient file watcher that handles edge cases across operating
systems. Uses native OS file-watching APIs.

**When to use:** When your agent needs to react to file changes in real-time
(e.g., hot-reload, file sync).

```javascript
import chokidar from "chokidar";

const watcher = chokidar.watch("src/**/*.ts", { ignoreInitial: true });
watcher.on("change", (path) => console.log(`File changed: ${path}`));
watcher.on("add", (path) => console.log(`File added: ${path}`));
```

---

## Search

Tools and libraries for searching file contents.

### ripgrep (external via `child_process`)

```
# Install via package manager
brew install ripgrep    # macOS
apt install ripgrep     # Ubuntu/Debian
```

Just like in Python, the recommended approach for fast file search in
JavaScript/TypeScript is to call the `rg` binary via `child_process` or `execa`.

**When to use:** For searching across large codebases. Use `--json` flag for
structured output that is easy to parse.

```javascript
import { execa } from "execa";

const { stdout } = await execa("rg", [
  "--json", "-F", "import", "--glob", "*.ts", ".",
]);
const matches = stdout
  .split("\n")
  .filter(Boolean)
  .map((line) => JSON.parse(line))
  .filter((entry) => entry.type === "match");
```

---

### `fdir` -- Fast Directory Crawler

```
npm install fdir
```

An extremely fast directory crawler for Node.js, significantly faster than
`fs.readdir` recursive. Useful for building file indexes.

**When to use:** When you need to crawl large directory trees quickly (e.g.,
building a file index for glob matching).

```javascript
import { fdir } from "fdir";

const files = new fdir()
  .withFullPaths()
  .filter((path) => path.endsWith(".ts"))
  .crawl("/project")
  .sync();
console.log(`Found ${files.length} TypeScript files`);
```

---

## Diff

Libraries for computing text differences.

### `diff` / `jsdiff` -- Text Diffing Library

```
npm install diff
```

A JavaScript library for computing text differences. Produces unified diffs,
word-level diffs, and character-level diffs. The equivalent of Python's `difflib`.

**When to use:** For computing and displaying diffs of text content in your
agent's edit visualization.

```javascript
import { createTwoFilesPatch, diffLines } from "diff";

const patch = createTwoFilesPatch(
  "before.py",
  "after.py",
  "line 1\nline 2\nline 3\n",
  "line 1\nline 2 modified\nline 3\n"
);
console.log(patch);
```

---

## Persistence

Databases and ORMs for storing agent state.

### `better-sqlite3` -- Synchronous SQLite

```
npm install better-sqlite3
```

A synchronous SQLite3 driver for Node.js. Faster and simpler than async
alternatives when you do not need concurrent database access.

**When to use:** For local agent state persistence where synchronous operations
are acceptable (typical for CLI tools).

```javascript
import Database from "better-sqlite3";

const db = new Database("agent_state.db");
db.exec("CREATE TABLE IF NOT EXISTS checkpoints (id TEXT, data TEXT)");
const insert = db.prepare("INSERT INTO checkpoints VALUES (?, ?)");
insert.run("thread-1", JSON.stringify({ messages: [] }));
```

---

### `drizzle-orm` -- TypeScript ORM

```
npm install drizzle-orm drizzle-kit
```

A lightweight, type-safe TypeScript ORM with SQL-like syntax. Supports SQLite,
PostgreSQL, and MySQL with zero runtime overhead.

**When to use:** When you need type-safe database operations with migration
support in a TypeScript project.

```typescript
import { sqliteTable, text } from "drizzle-orm/sqlite-core";
import { drizzle } from "drizzle-orm/better-sqlite3";
import Database from "better-sqlite3";

const conversations = sqliteTable("conversations", {
  id: text("id").primaryKey(),
  summary: text("summary"),
});

const sqlite = new Database("agent.db");
const db = drizzle(sqlite);
```

---

### `prisma` -- Schema-First ORM

```
npm install prisma @prisma/client
```

A schema-first ORM for TypeScript/JavaScript with auto-generated type-safe
client, migrations, and a visual database browser.

**When to use:** When you prefer a declarative schema approach and want
auto-generated, fully type-safe database queries.

```prisma
// schema.prisma
model Conversation {
  id      String @id
  summary String?
  messages Message[]
}
```

```typescript
import { PrismaClient } from "@prisma/client";

const prisma = new PrismaClient();
const conversation = await prisma.conversation.create({
  data: { id: "thread-1", summary: "Initial conversation" },
});
```

---

## Token Counting

Libraries for counting tokens.

### `tiktoken` -- JavaScript Port

```
npm install tiktoken
```

The JavaScript/WebAssembly port of OpenAI's tiktoken tokenizer. Provides
accurate token counting for OpenAI models.

**When to use:** When you need precise token counts for OpenAI models in a
JavaScript environment.

```javascript
import { encoding_for_model } from "tiktoken";

const enc = encoding_for_model("gpt-4o");
const tokens = enc.encode("Hello, how are you?");
console.log(`Token count: ${tokens.length}`);
enc.free();
```

---

### `gpt-tokenizer` -- Pure JavaScript Tokenizer

```
npm install gpt-tokenizer
```

A pure JavaScript BPE tokenizer (no WASM dependency). Slightly slower than
tiktoken but has zero native dependencies.

**When to use:** When you need token counting without WASM dependencies, or in
environments where WASM is not supported.

```javascript
import { encode, decode } from "gpt-tokenizer";

const tokens = encode("Hello, how are you?");
console.log(`Token count: ${tokens.length}`);
const text = decode(tokens);
```

---

## Markdown / Rendering

Libraries for rendering content in the terminal.

### `marked` -- Markdown Parser

```
npm install marked
```

A fast markdown parser that converts markdown to HTML. Can be extended with
custom renderers for terminal output.

**When to use:** When you need to parse markdown content (e.g., for converting
LLM output before rendering in a custom terminal renderer).

```javascript
import { marked } from "marked";

const html = marked("# Hello\n\n**Bold text** and `code`");
console.log(html);
```

---

### `chalk` -- Terminal Colors (also listed in TUI section)

Used for applying colors and styles to rendered markdown in the terminal.

---

### `terminal-link` -- Clickable Terminal Links

```
npm install terminal-link
```

Creates clickable hyperlinks in terminal emulators that support them. Falls back
to displaying the URL for unsupported terminals.

**When to use:** When you want to display clickable links in the terminal (e.g.,
linking to documentation or file locations).

```javascript
import terminalLink from "terminal-link";

const link = terminalLink("Documentation", "https://docs.example.com");
console.log(link); // Clickable in supported terminals
```

---

## YAML Parsing

### `yaml` (js-yaml) -- YAML Parser

```
npm install yaml
```

A full-featured YAML parser and serializer for JavaScript. Supports YAML 1.2
specification.

**When to use:** When you need to parse YAML configuration files, skill
frontmatter, or structured data.

```javascript
import { parse, stringify } from "yaml";

const data = parse(`
name: web-research
description: Research topics on the web
version: 1.0
`);
console.log(data.name); // web-research
```

---

## Config

Libraries for configuration and schema validation.

### `zod` -- Schema Validation

```
npm install zod
```

A TypeScript-first schema validation library. Used extensively in the Vercel AI
SDK for defining tool parameter schemas. The TypeScript equivalent of Python's
Pydantic.

**When to use:** When you need runtime schema validation with full TypeScript
type inference. Essential for defining tool parameter schemas.

```typescript
import { z } from "zod";

const AgentConfig = z.object({
  model: z.string().default("claude-sonnet-4-5-20250929"),
  maxTokens: z.number().min(1).default(20000),
  temperature: z.number().min(0).max(2).default(0),
});

type AgentConfig = z.infer<typeof AgentConfig>;

const config = AgentConfig.parse({ model: "gpt-4o", maxTokens: 4096 });
```

---

### `dotenv` -- Environment Variable Loading

```
npm install dotenv
```

Loads environment variables from a `.env` file into `process.env`. The standard
way to manage secrets and configuration in Node.js applications.

**When to use:** When your agent needs to load API keys and configuration from
environment files.

```javascript
import "dotenv/config";

// .env file:
// ANTHROPIC_API_KEY=sk-ant-...
// DEFAULT_MODEL=claude-sonnet-4-5-20250929

console.log(process.env.ANTHROPIC_API_KEY);
console.log(process.env.DEFAULT_MODEL);
```

---

## Quick Reference Table

| Category          | Package               | Install                          | Equivalent in Deep Agents (Python) |
|-------------------|-----------------------|----------------------------------|------------------------------------|
| LLM SDK           | `@anthropic-ai/sdk`   | `npm install @anthropic-ai/sdk`  | `anthropic`                        |
| LLM SDK           | `openai`              | `npm install openai`             | `openai`                           |
| LLM SDK           | `@google/generative-ai`| `npm install @google/generative-ai` | `google-generativeai`           |
| Agent Framework   | `ai` (Vercel)         | `npm install ai`                 | `langchain` + `langgraph`          |
| Agent Framework   | `langchain` (JS)      | `npm install langchain`          | `langchain`                        |
| Agent Framework   | `mastra`              | `npm install mastra`             | N/A                                |
| TUI               | `ink`                 | `npm install ink react`          | `textual`                          |
| TUI               | `blessed`             | `npm install blessed`            | `blessed` (Python)                 |
| TUI               | `terminal-kit`        | `npm install terminal-kit`       | `rich`                             |
| TUI               | `ora`                 | `npm install ora`                | `rich.progress`                    |
| TUI               | `chalk`               | `npm install chalk`              | `rich`                             |
| TUI               | `cli-spinners`        | `npm install cli-spinners`       | N/A                                |
| Shell             | `child_process`       | stdlib                           | `subprocess`                       |
| Shell             | `execa`               | `npm install execa`              | `subprocess`                       |
| Shell             | `node-pty`            | `npm install node-pty`           | `pexpect`                          |
| File              | `fs/promises`         | stdlib                           | `pathlib`                          |
| File              | `fast-glob`           | `npm install fast-glob`          | `wcmatch`                          |
| File              | `chokidar`            | `npm install chokidar`           | N/A                                |
| Search            | `ripgrep`             | System package manager           | `ripgrep`                          |
| Search            | `fdir`                | `npm install fdir`               | N/A                                |
| Diff              | `diff`                | `npm install diff`               | `difflib`                          |
| Persistence       | `better-sqlite3`      | `npm install better-sqlite3`     | `sqlite3`                          |
| Persistence       | `drizzle-orm`         | `npm install drizzle-orm`        | `sqlalchemy`                       |
| Persistence       | `prisma`              | `npm install prisma`             | `sqlalchemy`                       |
| Token Counting    | `tiktoken`            | `npm install tiktoken`           | `tiktoken`                         |
| Token Counting    | `gpt-tokenizer`       | `npm install gpt-tokenizer`      | N/A                                |
| Markdown          | `marked`              | `npm install marked`             | `rich.markdown`                    |
| Markdown          | `terminal-link`       | `npm install terminal-link`      | N/A                                |
| YAML              | `yaml`                | `npm install yaml`               | `pyyaml`                           |
| Config            | `zod`                 | `npm install zod`                | `pydantic`                         |
| Config            | `dotenv`              | `npm install dotenv`             | `pydantic-settings`                |
