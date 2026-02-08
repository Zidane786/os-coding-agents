# Deep Agents: Complete Understanding & Build Guide

This documentation suite provides a comprehensive, from-the-ground-up understanding
of how Deep Agents works -- an agentic coding CLI built with LangChain and LangGraph
that uses tool-calling LLMs to autonomously complete tasks.

Whether you are a beginner learning what an "agent" even is, or an advanced developer
looking to build your own agentic system, this guide has you covered.

---

## Recommended Reading Order

Start from the foundations and work your way up:

```
1. Foundations (01-foundations/)
   What is an agentic CLI? -> The agent loop -> Tool calling ->
   LLM providers -> System prompts -> LangGraph/LangChain basics

2. Architecture (02-architecture/)          [coming soon]
   Monorepo layout -> graph.py walkthrough -> Middleware stack ->
   Backends -> State management

3. Features (03-features/)                  [coming soon]
   Filesystem tools -> Grep/Glob -> edit_file -> Summarization ->
   Memory (AGENTS.md) -> Skills -> Sub-agents -> TUI

4. Build Your Own (04-build-your-own/)      [coming soon]
   Minimal agent -> Adding tools -> Adding middleware ->
   Custom backends -> Custom sub-agents -> IDE integration (ACP)
```

---

## Quick Reference: "I Want to Understand X"

| I want to understand...                        | Read this file                                              | Difficulty |
|------------------------------------------------|-------------------------------------------------------------|------------|
| What an agentic CLI is and why it matters      | `01-foundations/what-is-an-agentic-cli.md`                  | Beginner   |
| How the core agent loop works                  | `01-foundations/the-agent-loop.md`                          | Beginner   |
| How tool calling / function calling works      | `01-foundations/tool-calling-and-function-calling.md`        | Beginner   |
| How LLM providers and models are configured    | `01-foundations/llm-providers-and-models.md`                | Beginner   |
| Why system prompts are critical for agents     | `01-foundations/system-prompts-and-why-they-matter.md`       | Intermediate |
| How LangGraph and LangChain fit together       | `01-foundations/langgraph-and-langchain-basics.md`           | Intermediate |

---

## Difficulty Key

- **Beginner** -- No prior knowledge of agents or LangChain required. Starts from first principles.
- **Intermediate** -- Assumes you understand tool calling and the agent loop. Dives into framework-specific details.
- **Advanced** -- Assumes familiarity with LangGraph internals, middleware patterns, and production deployment concerns.

---

## Full Table of Contents

### 01 - Foundations

These documents cover the fundamental concepts you need before diving into the
Deep Agents codebase. If you understand all six of these, you can read any file
in the project and know what it is doing.

1. **[What Is an Agentic CLI?](01-foundations/what-is-an-agentic-cli.md)** -- Beginner
   Defines what makes a CLI "agentic," contrasts it with chatbots, scripts, and
   IDE plugins, and explains the key insight behind LLM-powered autonomous agents.

2. **[The Agent Loop](01-foundations/the-agent-loop.md)** -- Beginner
   The fundamental loop at the heart of every agent: prompt the LLM, check for
   tool calls, execute tools, feed results back. Covers recursion limits and
   how Deep Agents implements this via LangGraph.

3. **[Tool Calling and Function Calling](01-foundations/tool-calling-and-function-calling.md)** -- Beginner
   How LLMs output structured JSON tool calls instead of free text, the schema
   format, the message flow, and how Deep Agents defines tools using
   `StructuredTool.from_function()`.

4. **[LLM Providers and Models](01-foundations/llm-providers-and-models.md)** -- Beginner
   Provider abstraction via `init_chat_model()`, model capabilities that matter,
   and Deep Agents' default configuration (Claude Sonnet 4.5 with 20k max output
   tokens).

5. **[System Prompts and Why They Matter](01-foundations/system-prompts-and-why-they-matter.md)** -- Intermediate
   How system prompts shape agent behavior, how tool descriptions are part of
   the prompt, and how Deep Agents constructs its system prompt from a base
   prompt plus middleware injections.

6. **[LangGraph and LangChain Basics](01-foundations/langgraph-and-langchain-basics.md)** -- Intermediate
   The framework Deep Agents is built on: LangChain for model wrappers and tool
   definitions, LangGraph for the state machine runtime. Covers middleware,
   `CompiledStateGraph`, streaming, and message types.

### 02 - Architecture (coming soon)

Detailed walkthrough of the Deep Agents monorepo structure, the `graph.py` entry
point, the middleware stack ordering, backend abstractions, and state management.

### 03 - Features (coming soon)

Deep dives into every major feature: filesystem tools, search (grep/glob),
exact-string-replacement editing, conversation summarization, AGENTS.md memory,
progressive-disclosure skills, ephemeral sub-agents, and the Textual-based TUI.

### 04 - Build Your Own (coming soon)

Step-by-step guides for building your own agentic CLI, starting from a minimal
10-line agent and progressively adding tools, middleware, custom backends,
sub-agents, and IDE integration via ACP (Agent Client Protocol).

---

## Project Quick Facts

| Property                | Value                                                    |
|-------------------------|----------------------------------------------------------|
| Language                | Python                                                   |
| Framework               | LangChain + LangGraph                                   |
| Default model           | Claude Sonnet 4.5 (`claude-sonnet-4-5-20250929`)        |
| Max output tokens       | 20,000                                                   |
| Monorepo packages       | `libs/deepagents`, `libs/cli`, `libs/acp`, `libs/harbor` |
| Entry point             | `create_deep_agent()` in `libs/deepagents/deepagents/graph.py` |
| Recursion limit         | 1,000                                                    |
| Search strategy         | Filesystem-based (ripgrep + pathlib), no vector indexing |
| TUI framework           | Textual                                                  |
| IDE integration         | ACP (Agent Client Protocol), stdio-based                 |

---

## How to Use This Documentation

- **Read sequentially** if you are new to agents. The foundations section is
  designed as a progressive curriculum.
- **Jump to a specific topic** using the quick-reference table if you already
  have agent experience and want to understand a specific Deep Agents feature.
- **Cross-references** are included throughout. When a document mentions a
  concept covered elsewhere, it links to the relevant file.
- **Code examples** are drawn directly from the Deep Agents codebase with file
  paths noted so you can find the real implementation.
