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
   What is an agentic CLI? → The agent loop → Tool calling →
   LLM providers → System prompts → LangGraph/LangChain basics

2. Architecture (02-deepagents-architecture/)
   Project overview → Middleware pattern → Backends & protocols →
   State management → Agent loop in detail → System prompt construction

3. Features Deep Dive (03-features-deep-dive/)
   File operations → Editing mechanism → Shell execution → Search →
   Sub-agents → Planning → Summarization → Memory → Skills → HITL →
   Sessions → Sandboxing

4. UI & Visualization (04-ui-and-visualization/)
   Textual TUI → Streaming → Edit visualization → Tool calls → IDE integration

5. Build Your Own (05-build-your-own/)
   Roadmap → Level 1-11 progressive guide → Language ecosystems (Python, JS, Go)

6. Reference (06-reference/)
   Glossary → Code map
```

---

## Quick Reference: "I Want to Understand X"

| I want to understand...                        | Read this file                                                   | Difficulty     |
|------------------------------------------------|------------------------------------------------------------------|----------------|
| What an agentic CLI is and why it matters      | `01-foundations/what-is-an-agentic-cli.md`                       | Beginner       |
| How the core agent loop works                  | `01-foundations/the-agent-loop.md`                               | Beginner       |
| How tool calling / function calling works      | `01-foundations/tool-calling-and-function-calling.md`             | Beginner       |
| How LLM providers and models are configured    | `01-foundations/llm-providers-and-models.md`                     | Beginner       |
| Why system prompts are critical for agents     | `01-foundations/system-prompts-and-why-they-matter.md`           | Intermediate   |
| How LangGraph and LangChain fit together       | `01-foundations/langgraph-and-langchain-basics.md`               | Intermediate   |
| The Deep Agents monorepo layout                | `02-deepagents-architecture/project-overview.md`                 | Beginner       |
| How the middleware stack works                  | `02-deepagents-architecture/the-middleware-pattern.md`           | Intermediate   |
| How backends and file protocols work           | `02-deepagents-architecture/backends-and-protocols.md`           | Intermediate   |
| How LangGraph state and checkpointing work     | `02-deepagents-architecture/state-management-and-checkpointing.md` | Intermediate |
| A step-by-step trace of the agent loop         | `02-deepagents-architecture/agent-loop-in-detail.md`            | Advanced       |
| How the system prompt is assembled             | `02-deepagents-architecture/system-prompt-construction.md`       | Advanced       |
| How file operations (ls, read, write) work     | `03-features-deep-dive/file-operations.md`                      | Intermediate   |
| How edit_file and string replacement work      | `03-features-deep-dive/file-editing-mechanism.md`               | Intermediate   |
| How shell execution works                      | `03-features-deep-dive/shell-execution.md`                      | Intermediate   |
| How glob and grep search the codebase          | `03-features-deep-dive/codebase-indexing-and-search.md`         | Intermediate   |
| How sub-agents and the task tool work          | `03-features-deep-dive/sub-agents.md`                           | Advanced       |
| How the todo/planning system works             | `03-features-deep-dive/planning-and-todos.md`                   | Intermediate   |
| How context summarization prevents overflow    | `03-features-deep-dive/context-summarization.md`                | Advanced       |
| How the AGENTS.md memory system works          | `03-features-deep-dive/memory-system.md`                        | Intermediate   |
| How the skills/plugins system works            | `03-features-deep-dive/skills-system.md`                        | Advanced       |
| How human-in-the-loop approval works           | `03-features-deep-dive/human-in-the-loop-approval.md`           | Intermediate   |
| How session persistence and resume work        | `03-features-deep-dive/session-persistence.md`                  | Intermediate   |
| How sandbox providers (Daytona, Modal) work    | `03-features-deep-dive/sandbox-providers.md`                    | Advanced       |
| How the Textual TUI is built                   | `04-ui-and-visualization/textual-tui-overview.md`               | Intermediate   |
| How streaming and rendering work               | `04-ui-and-visualization/streaming-and-rendering.md`            | Advanced       |
| How edit diffs are visualized in the CLI       | `04-ui-and-visualization/edit-visualization-in-cli.md`          | Intermediate   |
| How tool calls are displayed                   | `04-ui-and-visualization/tool-call-visualization.md`            | Intermediate   |
| How IDE/editor integration (ACP) works         | `04-ui-and-visualization/ide-integration-acp.md`                | Advanced       |
| How to build a minimal agent from scratch      | `05-build-your-own/01-level-1-minimal-agent-loop.md`            | Beginner       |
| What Python packages to use                    | `05-build-your-own/12-python-ecosystem.md`                      | Beginner       |
| What JavaScript packages to use                | `05-build-your-own/13-javascript-ecosystem.md`                  | Beginner       |
| What Go packages to use                        | `05-build-your-own/14-go-ecosystem.md`                          | Beginner       |
| Any jargon term or concept                     | `06-reference/glossary.md`                                      | All levels     |
| Which file implements which feature            | `06-reference/code-map.md`                                      | All levels     |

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

### 02 - Deep Agents Architecture

Detailed walkthrough of the Deep Agents monorepo structure, the `graph.py` entry
point, the middleware stack ordering, backend abstractions, and state management.

1. **[Project Overview](02-deepagents-architecture/project-overview.md)** -- Beginner
   High-level view: what Deep Agents is, monorepo layout, package versions,
   build system, and quick-start usage.

2. **[The Middleware Pattern](02-deepagents-architecture/the-middleware-pattern.md)** -- Intermediate
   How the middleware stack works, execution order, how each middleware adds
   tools and modifies behavior, the `AgentMiddleware` interface.

3. **[Backends and Protocols](02-deepagents-architecture/backends-and-protocols.md)** -- Intermediate
   `BackendProtocol`, `SandboxBackendProtocol`, and all concrete implementations:
   StateBackend, FilesystemBackend, StoreBackend, CompositeBackend, LocalShellBackend.

4. **[State Management and Checkpointing](02-deepagents-architecture/state-management-and-checkpointing.md)** -- Intermediate
   How LangGraph state works, FileData format, reducers, checkpointers
   (InMemorySaver, SqliteSaver), and conversation resume.

5. **[Agent Loop in Detail](02-deepagents-architecture/agent-loop-in-detail.md)** -- Advanced
   Step-by-step trace through `create_deep_agent()` -> `invoke()`, covering
   model initialization, middleware assembly, prompt construction, and the
   main execution loop.

6. **[System Prompt Construction](02-deepagents-architecture/system-prompt-construction.md)** -- Advanced
   How the system prompt is assembled: base prompt, filesystem instructions,
   memory injection, skill listings, and dynamic assembly via middleware.

### 03 - Features Deep Dive

Deep dives into every major feature with code references.

1. **[File Operations](03-features-deep-dive/file-operations.md)** -- Intermediate
   `ls`, `read_file`, `write_file` tool definitions, backend calls, and
   `StructuredTool` creation.

2. **[File Editing Mechanism](03-features-deep-dive/file-editing-mechanism.md)** -- Intermediate
   The exact string replacement approach: `perform_string_replacement()`,
   why not diffs, and how edits update state.

3. **[Shell Execution](03-features-deep-dive/shell-execution.md)** -- Intermediate
   The `execute` tool, `LocalShellBackend`, subprocess handling, timeout,
   and output truncation.

4. **[Codebase Indexing and Search](03-features-deep-dive/codebase-indexing-and-search.md)** -- Intermediate
   Glob (pathlib.rglob), grep (ripgrep + fallback), and why there is no
   vector/embedding indexing.

5. **[Sub-Agents](03-features-deep-dive/sub-agents.md)** -- Advanced
   The `task` tool, SubAgent/CompiledSubAgent types, context isolation,
   and parallel execution.

6. **[Planning and Todos](03-features-deep-dive/planning-and-todos.md)** -- Intermediate
   `write_todos`/`read_todos`, `TodoListMiddleware`, and how the agent
   tracks multi-step tasks.

7. **[Context Summarization](03-features-deep-dive/context-summarization.md)** -- Advanced
   Trigger at 85% window, offload to markdown, summary injection, and
   argument truncation.

8. **[Memory System](03-features-deep-dive/memory-system.md)** -- Intermediate
   AGENTS.md discovery and loading, XML injection into system prompt,
   and how the agent writes back to learn.

9. **[Skills System](03-features-deep-dive/skills-system.md)** -- Advanced
   SKILL.md format, YAML frontmatter, progressive disclosure pattern,
   and skill validation.

10. **[Human-in-the-Loop Approval](03-features-deep-dive/human-in-the-loop-approval.md)** -- Intermediate
    Interrupt system, approval widget, session modes, and resume flow.

11. **[Session Persistence](03-features-deep-dive/session-persistence.md)** -- Intermediate
    SQLite checkpointing, resume, thread management, and CLI commands.

12. **[Sandbox Providers](03-features-deep-dive/sandbox-providers.md)** -- Advanced
    Daytona, Modal, Runloop providers, `SandboxProvider` abstraction,
    and CLI integration.

### 04 - UI and Visualization

How the terminal UI works, from the Textual framework to edit diff rendering.

1. **[Textual TUI Overview](04-ui-and-visualization/textual-tui-overview.md)** -- Intermediate
   Textual framework, app.py structure, widget system, and layout.

2. **[Streaming and Rendering](04-ui-and-visualization/streaming-and-rendering.md)** -- Advanced
   TextualUIAdapter, MarkdownStream, chunked rendering, and event flow.

3. **[Edit Visualization in CLI](04-ui-and-visualization/edit-visualization-in-cli.md)** -- Intermediate
   Diff rendering with gutter bars, color coding, and the EnhancedDiff widget.

4. **[Tool Call Visualization](04-ui-and-visualization/tool-call-visualization.md)** -- Intermediate
   ToolCallMessage states, spinners, expandable output, and tool-specific formatters.

5. **[IDE Integration (ACP)](04-ui-and-visualization/ide-integration-acp.md)** -- Advanced
   Agent Client Protocol, stdio communication, Zed integration, and content
   block conversion.

### 05 - Build Your Own

Progressive guide for building your own agentic CLI, from a minimal loop to
advanced features, with package recommendations for Python, JavaScript, and Go.

1. **[Roadmap and Overview](05-build-your-own/00-roadmap-and-overview.md)** -- Beginner
   The full build path visualized, prerequisites, and the incremental philosophy.

2. **[Level 1: Minimal Agent Loop](05-build-your-own/01-level-1-minimal-agent-loop.md)** -- Beginner
   The simplest agent: LLM + input/output loop in under 50 lines.

3. **[Level 2: Add File Tools](05-build-your-own/02-level-2-add-file-tools.md)** -- Beginner
   Adding read_file, write_file, and edit_file tools.

4. **[Level 3: Add Shell Execution](05-build-your-own/03-level-3-add-shell-execution.md)** -- Beginner
   Adding the execute tool via subprocess.

5. **[Level 4: Build a TUI](05-build-your-own/04-level-4-build-a-tui.md)** -- Intermediate
   Moving from print() to a proper terminal UI with streaming.

6. **[Level 5: Edit Visualization](05-build-your-own/05-level-5-edit-visualization.md)** -- Intermediate
   Showing diffs beautifully when files are edited.

7. **[Level 6: Context Management](05-build-your-own/06-level-6-context-management.md)** -- Intermediate
   Token counting, summarization, and conversation offloading.

8. **[Level 7: Sub-Agents](05-build-your-own/07-level-7-sub-agents.md)** -- Intermediate
   Delegating to isolated sub-agents for complex tasks.

9. **[Level 8: Session Persistence](05-build-your-own/08-level-8-session-persistence.md)** -- Intermediate
   Save/resume conversations with SQLite checkpointing.

10. **[Level 9: Codebase Indexing](05-build-your-own/09-level-9-codebase-indexing.md)** -- Intermediate
    Glob and grep-based search, ripgrep integration.

11. **[Level 10: IDE Integration](05-build-your-own/10-level-10-ide-integration.md)** -- Advanced
    LSP, editor protocols, connecting to VS Code and Zed.

12. **[Level 11: Advanced Features](05-build-your-own/11-level-11-advanced-features.md)** -- Advanced
    Skills, memory, sandboxing, and multi-model support.

13. **[Python Ecosystem](05-build-your-own/12-python-ecosystem.md)** -- Beginner
    Every major Python package for building agentic CLIs, with install commands
    and code examples.

14. **[JavaScript Ecosystem](05-build-your-own/13-javascript-ecosystem.md)** -- Beginner
    Every major JavaScript/TypeScript package for building agentic CLIs.

15. **[Go Ecosystem](05-build-your-own/14-go-ecosystem.md)** -- Beginner
    Every major Go package for building agentic CLIs, with emphasis on the
    Charmbracelet TUI ecosystem.

### 06 - Reference

Quick-lookup resources for terms and code locations.

1. **[Glossary](06-reference/glossary.md)** -- All levels
   Every jargon term explained with a description paragraph, from ACP to
   Virtual Mode.

2. **[Code Map](06-reference/code-map.md)** -- All levels
   Feature-to-file mapping with exact paths and line numbers.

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
