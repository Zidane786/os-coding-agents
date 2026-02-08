# Understanding Agentic Coding CLIs — A Complete Learning Guide

> **What is this?** A structured, progressive learning path for understanding how agentic coding CLIs work — tools like Claude Code, Cursor Agent, and Kimi CLI that let an AI read your code, edit files, run commands, and iterate until a task is done. This guide uses the Kimi CLI codebase as the reference implementation.

---

## How to Use This Guide

This guide is organized as a **progressive learning path**. Each section builds on the previous ones:

- **Sections 1–6** cover the core concepts every agentic CLI needs — start here
- **Sections 7–11** cover the systems that make it polished and production-ready
- **Sections 12–14** cover advanced and optional features
- **Section 15** gives you concrete code and guidance to build your own

Every file is **self-contained** — you can read any file on its own and understand it. Technical jargon is either explained inline or linked to the [GLOSSARY.md](./GLOSSARY.md).

If you just want to **build your own agent**, follow the [shortcut path](#if-you-want-to-build-your-own) at the bottom.

---

## The Learning Path

### 1. Start Here — Foundation
*Understand what we're building and how all the pieces fit together.*

| File | What You'll Learn |
|------|-------------------|
| [01_what_is_an_agentic_cli.md](./01_foundation/01_what_is_an_agentic_cli.md) | What an agentic CLI is, the core loop concept, and how function calling works |
| [02_project_structure.md](./01_foundation/02_project_structure.md) | Directory layout, tech stack, internal libraries, and how to run Kimi CLI |
| [03_end_to_end_flow.md](./01_foundation/03_end_to_end_flow.md) | Complete flow from startup to user prompt to agent response — every step traced |

### 2. The Brain — The Agent Loop
*The core loop that makes everything work: call LLM → execute tools → repeat.*

| File | What You'll Learn |
|------|-------------------|
| [01_how_the_loop_works.md](./02_the_agent_loop/01_how_the_loop_works.md) | High-level loop diagram, the four nesting levels, key classes |
| [02_line_by_line_walkthrough.md](./02_the_agent_loop/02_line_by_line_walkthrough.md) | Annotated code walkthrough of `run()` → `_turn()` → `_agent_loop()` → `_step()` |
| [03_connecting_soul_to_ui.md](./02_the_agent_loop/03_connecting_soul_to_ui.md) | How `kosong.step()` bridges agent and LLM, and how Soul + UI run concurrently |

### 3. Talking to LLMs — LLM Communication
*How the agent sends requests to AI models and processes their responses.*

| File | What You'll Learn |
|------|-------------------|
| [01_function_calling_explained.md](./03_llm_communication/01_function_calling_explained.md) | How LLMs decide which tools to use via JSON schemas — the mechanism behind it all |
| [02_kosong_llm_abstraction.md](./03_llm_communication/02_kosong_llm_abstraction.md) | The multi-provider library: `ChatProvider` protocol, `step()`, `generate()` |
| [03_streaming_and_chunk_merging.md](./03_llm_communication/03_streaming_and_chunk_merging.md) | Real-time token streaming, SSE chunks, and the `MergeableMixin` merge system |
| [04_token_counting.md](./03_llm_communication/04_token_counting.md) | How tokens are tracked, why it matters, and how it prevents context overflow |

### 4. Giving the Agent Abilities — The Tool System
*How tools are defined, loaded, and executed — this is what makes the agent capable.*

| File | What You'll Learn |
|------|-------------------|
| [01_how_tools_are_defined.md](./04_tool_system/01_how_tools_are_defined.md) | Pydantic models → JSON schemas, `CallableTool2` base class, `Field()` metadata |
| [02_tool_loading_and_registry.md](./04_tool_system/02_tool_loading_and_registry.md) | Dynamic import via `importlib`, dependency injection, `KimiToolset` |
| [03_tool_execution_flow.md](./04_tool_system/03_tool_execution_flow.md) | Complete flow: `handle()` → `find()` → `call()` → result back to LLM |
| [04_all_builtin_tools.md](./04_tool_system/04_all_builtin_tools.md) | Every built-in tool explained: what it does, its parameters, and approval requirements |

### 5. The Killer Feature — File Editing with Diffs
*How the agent actually edits code — the string replacement pattern used by all successful agentic CLIs.*

| File | What You'll Learn |
|------|-------------------|
| [01_string_replacement_editing.md](./05_file_editing_and_diff/01_string_replacement_editing.md) | The `StrReplaceFile` approach: find old string → replace with new → show diff |
| [02_the_diff_algorithm.md](./05_file_editing_and_diff/02_the_diff_algorithm.md) | `difflib.SequenceMatcher`, unified diff format, grouped opcodes, `DiffDisplayBlock` |
| [03_write_file_with_preview.md](./05_file_editing_and_diff/03_write_file_with_preview.md) | `WriteFile` tool flow: read original → compute diff → approve → write |

### 6. Safety First — The Permission System
*Why approval is not optional, and how it works under the hood.*

| File | What You'll Learn |
|------|-------------------|
| [01_how_approvals_work.md](./06_permission_system/01_how_approvals_work.md) | Three modes (normal, YOLO, approve-for-session), `asyncio.Future` mechanism, shared state across subagents |

### 7. Making It Look Good — Terminal UI
*Rich terminal rendering, interactive input, and streaming display.*

| File | What You'll Learn |
|------|-------------------|
| [01_rendering_with_rich.md](./07_terminal_ui/01_rendering_with_rich.md) | Rich library: `Console`, `Live`, `Markdown`, `Syntax`, spinners, tables |
| [02_interactive_input.md](./07_terminal_ui/02_interactive_input.md) | prompt-toolkit: `PromptSession`, history, fuzzy autocomplete, `@file` mentions |
| [03_streaming_visualization.md](./07_terminal_ui/03_streaming_visualization.md) | Block system: `_ContentBlock`, `_ToolCallBlock`, 10fps rendering with `Live` |
| [04_approval_dialog_in_terminal.md](./07_terminal_ui/04_approval_dialog_in_terminal.md) | How diffs are shown, keyboard navigation, Ctrl+E pager for large diffs |

### 8. Decoupling Agent from UI — The Communication Layer
*The Wire pattern: how the agent (Soul) and display (UI) communicate through events.*

| File | What You'll Learn |
|------|-------------------|
| [01_the_wire_pattern.md](./08_communication_layer/01_the_wire_pattern.md) | Pub-sub architecture, SPMC queues, `BroadcastQueue`, soul-side vs ui-side handles |
| [02_wire_message_types.md](./08_communication_layer/02_wire_message_types.md) | All event and request types: `TurnBegin`, `ContentPart`, `ToolCall`, `ApprovalRequest`, etc. |

### 9. Remembering Conversations — Sessions and Context
*How conversations persist across restarts and how context is managed.*

| File | What You'll Learn |
|------|-------------------|
| [01_session_management.md](./09_session_and_context/01_session_management.md) | `Session` dataclass, creation, resumption, metadata, directory structure |
| [02_context_and_history.md](./09_session_and_context/02_context_and_history.md) | JSONL persistence: append, checkpoint, restore, revert — the conversation log |
| [03_context_compaction.md](./09_session_and_context/03_context_compaction.md) | LLM-based summarization when context gets too large: when, how, and the compaction prompt |

### 10. Telling the Agent Who It Is — System Prompt
*How the system prompt is constructed and why prompt engineering matters for agents.*

| File | What You'll Learn |
|------|-------------------|
| [01_prompt_engineering_for_agents.md](./10_system_prompt/01_prompt_engineering_for_agents.md) | Template variables, prompt structure, `AGENTS.md`, agent spec inheritance, key design choices |

### 11. Running Commands and Searching — Shell and Search Tools
*How the agent runs shell commands and searches through codebases.*

| File | What You'll Learn |
|------|-------------------|
| [01_shell_command_execution.md](./11_shell_and_search/01_shell_command_execution.md) | `Shell` tool: subprocess execution, streaming stdout/stderr, timeout, safety constraints |
| [02_file_search_with_glob.md](./11_shell_and_search/02_file_search_with_glob.md) | `Glob` tool: pattern matching, path safety, result formatting |
| [03_content_search_with_grep.md](./11_shell_and_search/03_content_search_with_grep.md) | `Grep` tool: ripgrep integration, auto-download, parameters, output modes |

### 12. Power Features — Advanced Capabilities
*Subagents, skills, web tools, and time-travel — features that make the agent truly powerful.*

| File | What You'll Learn |
|------|-------------------|
| [01_subagent_system.md](./12_advanced_features/01_subagent_system.md) | `Task` tool, `LaborMarket`, context isolation, `SubagentEvent`, parallel execution |
| [02_skills_and_flows.md](./12_advanced_features/02_skills_and_flows.md) | Slash commands, `SKILL.md` format, `FlowRunner`, Ralph loop, decision/task nodes |
| [03_web_search_and_fetch.md](./12_advanced_features/03_web_search_and_fetch.md) | `SearchWeb` + `FetchURL` tools, trafilatura content extraction |
| [04_dmail_time_travel.md](./12_advanced_features/04_dmail_time_travel.md) | `DenwaRenji`, `BackToTheFuture` exception, checkpoint-based context revert |

### 13. Web Interface — Browser-Based UI
*The optional web frontend: FastAPI backend + React frontend.*

| File | What You'll Learn |
|------|-------------------|
| [01_backend_fastapi.md](./13_web_ui/01_backend_fastapi.md) | FastAPI server, REST routes, WebSocket endpoint, session workers |
| [02_frontend_react.md](./13_web_ui/02_frontend_react.md) | React 19, `useSessionStream`, virtual scrolling, Shiki syntax highlighting, Zustand state |

### 14. IDE Integration and Authentication
*How the agent connects to code editors and handles user authentication.*

| File | What You'll Learn |
|------|-------------------|
| [01_acp_ide_integration.md](./14_integration_and_auth/01_acp_ide_integration.md) | Agent Client Protocol (ACP) — the standard for editor↔agent communication |
| [02_wire_jsonrpc_protocol.md](./14_integration_and_auth/02_wire_jsonrpc_protocol.md) | JSON-RPC 2.0 over stdio for external clients, methods, message format |
| [03_oauth_authentication.md](./14_integration_and_auth/03_oauth_authentication.md) | Device Authorization Grant flow, token storage, refresh, API key fallback |
| [04_configuration_system.md](./14_integration_and_auth/04_configuration_system.md) | TOML config, agent spec YAML, inheritance, `KimiCLI.create()` startup wiring |

### 15. Build Your Own — Practical Guide
*Concrete code and guidance for building your own agentic coding CLI from scratch.*

| File | What You'll Learn |
|------|-------------------|
| [01_minimum_viable_agent.md](./15_build_your_own/01_minimum_viable_agent.md) | A complete, working 70-line agent with explanation — your starting point |
| [02_what_to_add_next.md](./15_build_your_own/02_what_to_add_next.md) | Priority-ordered features: file editing, streaming, Rich, approval, sessions, search |
| [03_architecture_decisions.md](./15_build_your_own/03_architecture_decisions.md) | Every design choice you'll face, what Kimi chose, and simpler alternatives |
| [04_common_pitfalls.md](./15_build_your_own/04_common_pitfalls.md) | 6 pitfalls to avoid: infinite loops, context overflow, security, path safety, streaming, errors |
| [05_key_lessons.md](./15_build_your_own/05_key_lessons.md) | 6 key lessons from studying this codebase + skills you'll need |
| [06_techstack_by_language.md](./15_build_your_own/06_techstack_by_language.md) | Complete package comparison for Python, Go, and TypeScript — every library you need to build in your language of choice |

---

## Quick Reference — All Files

| # | File | Description |
|---|------|-------------|
| — | [GLOSSARY.md](./GLOSSARY.md) | Every technical term explained with full descriptions (~45 terms) |
| 1 | [01_foundation/01_what_is_an_agentic_cli.md](./01_foundation/01_what_is_an_agentic_cli.md) | Core concepts — what an agentic CLI is and how it works |
| 2 | [01_foundation/02_project_structure.md](./01_foundation/02_project_structure.md) | Directory layout, tech stack, how to install and run |
| 3 | [01_foundation/03_end_to_end_flow.md](./01_foundation/03_end_to_end_flow.md) | Complete flow from startup to response — every step |
| 4 | [02_the_agent_loop/01_how_the_loop_works.md](./02_the_agent_loop/01_how_the_loop_works.md) | High-level loop diagram and key classes |
| 5 | [02_the_agent_loop/02_line_by_line_walkthrough.md](./02_the_agent_loop/02_line_by_line_walkthrough.md) | Annotated code walkthrough of the four loop levels |
| 6 | [02_the_agent_loop/03_connecting_soul_to_ui.md](./02_the_agent_loop/03_connecting_soul_to_ui.md) | How Soul and UI run concurrently via `kosong.step()` |
| 7 | [03_llm_communication/01_function_calling_explained.md](./03_llm_communication/01_function_calling_explained.md) | How LLMs decide which tools to use via JSON schemas |
| 8 | [03_llm_communication/02_kosong_llm_abstraction.md](./03_llm_communication/02_kosong_llm_abstraction.md) | Multi-provider LLM library: ChatProvider, step(), generate() |
| 9 | [03_llm_communication/03_streaming_and_chunk_merging.md](./03_llm_communication/03_streaming_and_chunk_merging.md) | Real-time token streaming and MergeableMixin pattern |
| 10 | [03_llm_communication/04_token_counting.md](./03_llm_communication/04_token_counting.md) | Token tracking and context overflow prevention |
| 11 | [04_tool_system/01_how_tools_are_defined.md](./04_tool_system/01_how_tools_are_defined.md) | Pydantic → JSON Schema, CallableTool2 base class |
| 12 | [04_tool_system/02_tool_loading_and_registry.md](./04_tool_system/02_tool_loading_and_registry.md) | Dynamic import, dependency injection, KimiToolset |
| 13 | [04_tool_system/03_tool_execution_flow.md](./04_tool_system/03_tool_execution_flow.md) | Complete handle() → find() → call() → result flow |
| 14 | [04_tool_system/04_all_builtin_tools.md](./04_tool_system/04_all_builtin_tools.md) | All 14 built-in tools with descriptions and parameters |
| 15 | [05_file_editing_and_diff/01_string_replacement_editing.md](./05_file_editing_and_diff/01_string_replacement_editing.md) | StrReplaceFile: old_string → new_string editing |
| 16 | [05_file_editing_and_diff/02_the_diff_algorithm.md](./05_file_editing_and_diff/02_the_diff_algorithm.md) | difflib.SequenceMatcher, unified diff, DiffDisplayBlock |
| 17 | [05_file_editing_and_diff/03_write_file_with_preview.md](./05_file_editing_and_diff/03_write_file_with_preview.md) | WriteFile tool: diff preview before writing |
| 18 | [06_permission_system/01_how_approvals_work.md](./06_permission_system/01_how_approvals_work.md) | Three approval modes, asyncio.Future, shared state |
| 19 | [07_terminal_ui/01_rendering_with_rich.md](./07_terminal_ui/01_rendering_with_rich.md) | Rich library: Console, Live, Markdown, Syntax, spinners |
| 20 | [07_terminal_ui/02_interactive_input.md](./07_terminal_ui/02_interactive_input.md) | prompt-toolkit: history, fuzzy autocomplete, @file mentions |
| 21 | [07_terminal_ui/03_streaming_visualization.md](./07_terminal_ui/03_streaming_visualization.md) | Block-based streaming display at 10fps |
| 22 | [07_terminal_ui/04_approval_dialog_in_terminal.md](./07_terminal_ui/04_approval_dialog_in_terminal.md) | Diff display, keyboard navigation, Ctrl+E pager |
| 23 | [08_communication_layer/01_the_wire_pattern.md](./08_communication_layer/01_the_wire_pattern.md) | Pub-sub event bus, SPMC queues, BroadcastQueue |
| 24 | [08_communication_layer/02_wire_message_types.md](./08_communication_layer/02_wire_message_types.md) | All Wire event and request types with fields |
| 25 | [09_session_and_context/01_session_management.md](./09_session_and_context/01_session_management.md) | Session lifecycle: create, resume, persist, delete |
| 26 | [09_session_and_context/02_context_and_history.md](./09_session_and_context/02_context_and_history.md) | JSONL persistence: append, checkpoint, restore, revert |
| 27 | [09_session_and_context/03_context_compaction.md](./09_session_and_context/03_context_compaction.md) | LLM-based summarization when context is too large |
| 28 | [10_system_prompt/01_prompt_engineering_for_agents.md](./10_system_prompt/01_prompt_engineering_for_agents.md) | Template variables, prompt structure, AGENTS.md |
| 29 | [11_shell_and_search/01_shell_command_execution.md](./11_shell_and_search/01_shell_command_execution.md) | Shell tool: subprocess, streaming, timeout, safety |
| 30 | [11_shell_and_search/02_file_search_with_glob.md](./11_shell_and_search/02_file_search_with_glob.md) | Glob tool: pattern matching, path constraints |
| 31 | [11_shell_and_search/03_content_search_with_grep.md](./11_shell_and_search/03_content_search_with_grep.md) | Grep tool: ripgrep integration, auto-download |
| 32 | [12_advanced_features/01_subagent_system.md](./12_advanced_features/01_subagent_system.md) | Task tool, LaborMarket, context isolation |
| 33 | [12_advanced_features/02_skills_and_flows.md](./12_advanced_features/02_skills_and_flows.md) | Slash commands, SKILL.md, FlowRunner, Ralph loop |
| 34 | [12_advanced_features/03_web_search_and_fetch.md](./12_advanced_features/03_web_search_and_fetch.md) | SearchWeb + FetchURL, trafilatura extraction |
| 35 | [12_advanced_features/04_dmail_time_travel.md](./12_advanced_features/04_dmail_time_travel.md) | D-Mail: checkpoint revert and BackToTheFuture |
| 36 | [13_web_ui/01_backend_fastapi.md](./13_web_ui/01_backend_fastapi.md) | FastAPI server, WebSocket, session workers |
| 37 | [13_web_ui/02_frontend_react.md](./13_web_ui/02_frontend_react.md) | React 19, useSessionStream, virtual scrolling, Shiki |
| 38 | [14_integration_and_auth/01_acp_ide_integration.md](./14_integration_and_auth/01_acp_ide_integration.md) | Agent Client Protocol for editor integration |
| 39 | [14_integration_and_auth/02_wire_jsonrpc_protocol.md](./14_integration_and_auth/02_wire_jsonrpc_protocol.md) | JSON-RPC 2.0 over stdio for external clients |
| 40 | [14_integration_and_auth/03_oauth_authentication.md](./14_integration_and_auth/03_oauth_authentication.md) | Device flow, token storage, refresh |
| 41 | [14_integration_and_auth/04_configuration_system.md](./14_integration_and_auth/04_configuration_system.md) | TOML config, agent spec YAML, inheritance |
| 42 | [15_build_your_own/01_minimum_viable_agent.md](./15_build_your_own/01_minimum_viable_agent.md) | Complete 70-line working agent — your starting point |
| 43 | [15_build_your_own/02_what_to_add_next.md](./15_build_your_own/02_what_to_add_next.md) | Priority-ordered features to add after the MVA |
| 44 | [15_build_your_own/03_architecture_decisions.md](./15_build_your_own/03_architecture_decisions.md) | Design choices with alternatives |
| 45 | [15_build_your_own/04_common_pitfalls.md](./15_build_your_own/04_common_pitfalls.md) | 6 mistakes to avoid when building agentic CLIs |
| 46 | [15_build_your_own/05_key_lessons.md](./15_build_your_own/05_key_lessons.md) | 6 key lessons + skills you'll need |
| 47 | [15_build_your_own/06_techstack_by_language.md](./15_build_your_own/06_techstack_by_language.md) | Tech stack for Python, Go, and TypeScript — every package you need |

---

## If You Want to Build Your Own

If your goal is to build your own agentic coding CLI, here's the **shortcut path** — the minimum set of sections to read:

1. **[01_foundation/01_what_is_an_agentic_cli.md](./01_foundation/01_what_is_an_agentic_cli.md)** — Understand the concept
2. **[02_the_agent_loop/01_how_the_loop_works.md](./02_the_agent_loop/01_how_the_loop_works.md)** — Understand the core loop
3. **[03_llm_communication/01_function_calling_explained.md](./03_llm_communication/01_function_calling_explained.md)** — Understand how LLMs use tools
4. **[04_tool_system/01_how_tools_are_defined.md](./04_tool_system/01_how_tools_are_defined.md)** — Understand how to define tools
5. **[05_file_editing_and_diff/01_string_replacement_editing.md](./05_file_editing_and_diff/01_string_replacement_editing.md)** — The killer feature: editing code
6. **[06_permission_system/01_how_approvals_work.md](./06_permission_system/01_how_approvals_work.md)** — Safety is not optional
7. **[15_build_your_own/](./15_build_your_own/)** — All 6 files: MVA code, what to add, decisions, pitfalls, lessons, and tech stack by language (Python/Go/TypeScript)

That's 12 files instead of 47. You can always come back for deeper dives later.

---

**Reference implementation:** [Kimi CLI on GitHub](https://github.com/anthropics/kimi-cli) — The codebase this guide is based on

**Glossary:** [GLOSSARY.md](./GLOSSARY.md) — Look up any technical term you encounter
