# What Is an Agentic CLI?

> **What is this?** This file explains the core concept behind agentic coding CLIs --- what they are, why they exist, and the fundamental mechanism (function calling) that makes them possible.

---

## The Core Idea

An agentic coding CLI is a command-line tool that lets you have a conversation with an AI model (an LLM --- Large Language Model) that can **take real actions** on your computer. It's not just a chatbot --- it can read your files, edit your code, run shell commands, search the web, and more.

The key word is **agentic**: the AI doesn't just answer questions, it acts as an agent that can independently decide what actions to take to accomplish a goal. You say "fix the bug in auth.py", and the agent decides to:
1. Read the file to understand the code
2. Search for related files
3. Identify the bug
4. Edit the file to fix it
5. Run the tests to verify

All without you telling it each step.

## How Is This Different From ChatGPT?

A regular chat interface (like ChatGPT in a browser) can only:
- Receive text from you
- Return text to you

An agentic CLI adds a crucial capability: **the AI can call tools**. Between receiving your message and responding, the AI can execute structured function calls that interact with your system.

```
Regular chatbot:
  User message → LLM → Text response

Agentic CLI:
  User message → LLM → [Tool call → Result → LLM → Tool call → Result → ...] → Final response
```

This loop --- where the LLM repeatedly calls tools and incorporates results --- is called the **agent loop** (covered in detail in [02_the_agent_loop/](../02_the_agent_loop/01_how_the_loop_works.md)).

## The Function Calling Mechanism

Modern LLMs support a feature called **function calling** (also called **tool use**). Here's how it works:

### 1. You Tell the LLM What Tools Exist

When sending a request to an LLM API, you include a list of available tools as JSON schemas (see [Glossary: JSON Schema](../GLOSSARY.md)). Each schema describes:
- The tool's **name** (e.g., `"ReadFile"`)
- A **description** of what it does (e.g., `"Read the contents of a file"`)
- The **parameters** it accepts (e.g., `{"path": {"type": "string"}, "line_start": {"type": "integer"}}`)

### 2. The LLM Decides to Call a Tool

Instead of (or in addition to) generating text, the LLM can output a structured tool call:

```json
{
  "name": "ReadFile",
  "arguments": {
    "path": "src/auth.py",
    "line_start": 1
  }
}
```

The LLM doesn't actually execute anything --- it just says "I want to call this tool with these arguments."

### 3. Your Framework Executes the Tool

The agentic CLI framework receives this tool call, finds the matching tool implementation, runs it (e.g., actually reads the file from disk), and captures the result.

### 4. The Result Goes Back to the LLM

The tool result is appended to the conversation history and sent back to the LLM. The LLM can then decide to call another tool, or produce a final text response.

### This Cycle Repeats

The LLM keeps calling tools until it decides it has enough information to answer, or until it completes the requested task. Each cycle through this loop is called a **step** (see [Glossary: REPL](../GLOSSARY.md)).

## What Makes Kimi CLI an "Agentic CLI"

Kimi CLI (the project this guide is based on) is a full implementation of this pattern. It provides:

| Component | What It Does |
|-----------|-------------|
| **Agent Loop** | The core cycle of LLM call → tool execution → repeat |
| **Tool System** | 14+ built-in tools (read, edit, shell, search, etc.) |
| **Permission System** | Safety layer that asks user approval before dangerous actions |
| **Terminal UI** | Rich terminal rendering with streaming, diffs, and syntax highlighting |
| **Web UI** | Alternative browser-based interface using React |
| **Session Management** | Save and resume conversations across restarts |
| **Multi-Provider LLM Support** | Works with OpenAI, Anthropic, Google, Kimi APIs |
| **Subagent System** | Spawn child agents for parallel work |
| **IDE Integration** | Connect to code editors via ACP (Agent Client Protocol) |

## The Architecture at 30,000 Feet

```
┌─────────────────────────────────────────────────────┐
│                    User Interface                     │
│         (Terminal with Rich / Web with React)         │
└──────────────────────┬──────────────────────────────┘
                       │ Wire (event stream)
┌──────────────────────┴──────────────────────────────┐
│                      Soul (Brain)                     │
│  ┌─────────────┐  ┌──────────┐  ┌────────────────┐  │
│  │ Agent Loop   │  │ Context  │  │ Approval       │  │
│  │ (run/step)   │  │ (history)│  │ (permissions)  │  │
│  └──────┬──────┘  └──────────┘  └────────────────┘  │
│         │                                            │
│  ┌──────┴──────┐                                     │
│  │   Kosong    │  LLM abstraction layer              │
│  │ (step/gen)  │  (supports multiple providers)      │
│  └──────┬──────┘                                     │
│         │                                            │
│  ┌──────┴──────┐                                     │
│  │   Toolset   │  14+ tools (read, edit, shell...)   │
│  └─────────────┘                                     │
└─────────────────────────────────────────────────────┘
```

The **Soul** is the brain. It contains the agent loop, manages the conversation context (history), handles permissions, and orchestrates tool execution. The **Wire** is the communication channel that connects the Soul to whatever UI is displaying results.

## Why This Matters for Building Your Own

If you want to build your own agentic CLI, the minimum you need is:

1. **An LLM API client** --- to send messages and receive responses with tool calls
2. **A tool system** --- to define tools and execute them when the LLM requests
3. **An agent loop** --- to cycle between LLM calls and tool execution until done

Everything else (permissions, streaming UI, sessions, subagents) is built on top of this foundation.

See [15_build_your_own/01_minimum_viable_agent.md](../15_build_your_own/01_minimum_viable_agent.md) for a working 70-line implementation of this core.

---

**Next:** [02_project_structure.md](./02_project_structure.md) --- How this project is organized on disk
