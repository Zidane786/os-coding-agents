# Build Your Own Agentic CLI: Roadmap

> This guide teaches you how to build your own agentic coding CLI from scratch,
> step by step, starting from ~20 lines of code and ending with a full-featured
> tool that rivals production systems like Deep Agents.

---

## Philosophy: Build Incrementally

Every level in this guide adds **one capability**. You will never be asked to
rewrite what you have -- you will always be extending. By the end, you will have
built something you deeply understand because you wrote every line yourself.

```
Start here               You are building this
    |                           |
    v                           v
  20 lines of code  --->  A full agentic coding CLI
```

---

## The Roadmap

```
  Level 1            Level 2             Level 3             Level 4
+--------------+  +-----------------+  +-----------------+  +-----------------+
| Minimal      |  | Add File Tools  |  | Add Shell       |  | Build a TUI     |
| Agent Loop   |->| read, write,    |->| Execution       |->| (Terminal UI)   |
| (~20 lines)  |  | edit            |  | (subprocess)    |  |                 |
+--------------+  +-----------------+  +-----------------+  +-----------------+
  [*]               [**]                 [**]                 [***]

  Level 5            Level 6             Level 7             Level 8
+--------------+  +-----------------+  +-----------------+  +-----------------+
| Edit         |  | Context         |  | Sub-Agents      |  | Session         |
| Visualization|->| Management      |->| (Delegation)    |->| Persistence     |
| (diffs)      |  | (summarization) |  |                 |  | (SQLite)        |
+--------------+  +-----------------+  +-----------------+  +-----------------+
  [***]             [***]                [****]               [***]

  Level 9            Level 10            Level 11
+--------------+  +-----------------+  +----------------------+
| Codebase     |  | IDE Integration |  | Advanced Features    |
| Indexing     |->| (Editor         |->| (skills, memory,     |
| (glob, grep) |  |  protocols)     |  |  sandboxing)         |
+--------------+  +-----------------+  +----------------------+
  [***]             [****]               [*****]
```

---

## Level Summaries

| Level | Name                     | Complexity   | What You Add                                      |
|-------|--------------------------|--------------|---------------------------------------------------|
| 1     | Minimal Agent Loop       | `*`          | Input -> LLM -> Output loop, ~20 lines            |
| 2     | Add File Tools           | `**`         | read_file, write_file, edit_file with tool calling |
| 3     | Add Shell Execution      | `**`         | Run shell commands via subprocess                  |
| 4     | Build a TUI              | `***`        | Terminal UI with streaming, markdown rendering     |
| 5     | Edit Visualization       | `***`        | Color-coded diffs when files are edited            |
| 6     | Context Management       | `***`        | Summarize old messages to stay within token limits |
| 7     | Sub-Agents               | `****`       | Delegate sub-tasks to specialized child agents     |
| 8     | Session Persistence      | `***`        | Save/restore conversations with SQLite             |
| 9     | Codebase Indexing        | `***`        | Fast file search with glob patterns and grep       |
| 10    | IDE Integration          | `****`       | Connect to editors via LSP or Agent Client Protocol|
| 11    | Advanced Features        | `*****`      | Skills, AGENTS.md memory, sandbox backends         |

---

## Prerequisites

Before you start, you need:

1. **Basic programming knowledge** in at least one of: Python, JavaScript, or Go.
   The primary examples use Python, with equivalent code in JS and Go.

2. **An API key for an LLM provider.** This guide uses Anthropic's Claude as the
   default, but the architecture works with any provider that supports tool
   calling (OpenAI, Google, etc.). Set your key as an environment variable:
   ```bash
   export ANTHROPIC_API_KEY="sk-ant-..."
   ```

3. **A terminal.** You will be building a CLI tool, so you need a terminal
   emulator (Terminal.app, iTerm2, Windows Terminal, Alacritty, etc.).

4. **Python 3.11+** (for the primary examples). Install the Anthropic SDK:
   ```bash
   pip install anthropic
   ```

---

## What You Will Have at the End

After completing all 11 levels, you will have built a CLI tool that can:

- Carry on multi-turn conversations with an LLM
- Read, write, and edit files on your filesystem
- Run shell commands and capture their output
- Display a polished terminal UI with streaming output
- Show color-coded diffs when files are modified
- Manage its context window by summarizing old messages
- Delegate complex tasks to specialized sub-agents
- Persist sessions across restarts
- Search codebases with glob and grep
- Integrate with your editor/IDE
- Load skills dynamically, remember project context, and run in sandboxes

This is, in essence, what production agentic CLIs like Deep Agents do. You will
understand every layer because you built it yourself.

---

## How to Use This Guide

- **Read in order.** Each level assumes you completed the previous ones.
- **Type the code yourself.** Do not copy-paste. Typing builds understanding.
- **Experiment.** After each level, try to break it. Ask the agent to do
  something unexpected. See what fails. That tells you what the next level
  needs to fix.
- **Pick your language.** Python is the primary language with full examples.
  JavaScript and Go have equivalent code snippets at each level so you can
  follow along in your preferred language.

---

## File Index

| File                                        | Level | Title                     |
|---------------------------------------------|-------|---------------------------|
| `01-level-1-minimal-agent-loop.md`          | 1     | Minimal Agent Loop        |
| `02-level-2-add-file-tools.md`              | 2     | Add File Tools            |
| `03-level-3-add-shell-execution.md`         | 3     | Add Shell Execution       |
| `04-level-4-build-a-tui.md`                 | 4     | Build a TUI               |
| `05-level-5-edit-visualization.md`          | 5     | Edit Visualization        |
| `06-level-6-context-management.md`          | 6     | Context Management        |
| `07-level-7-sub-agents.md`                  | 7     | Sub-Agents                |
| `08-level-8-session-persistence.md`         | 8     | Session Persistence       |
| `09-level-9-codebase-indexing.md`           | 9     | Codebase Indexing         |
| `10-level-10-ide-integration.md`            | 10    | IDE Integration           |
| `11-level-11-advanced-features.md`          | 11    | Advanced Features         |

---

## Complexity Key

| Symbol   | Meaning                                                    |
|----------|------------------------------------------------------------|
| `*`      | Beginner. Under 50 lines of new code.                      |
| `**`     | Easy. 50-150 lines. One new concept.                       |
| `***`    | Moderate. 100-300 lines. Multiple interacting concepts.    |
| `****`   | Advanced. 200-500 lines. Architectural decisions required. |
| `*****`  | Expert. 300+ lines. Production-grade patterns.             |

---

> Next: [Level 1 -- Minimal Agent Loop](01-level-1-minimal-agent-loop.md)
