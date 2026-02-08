# What to Add Next

> **What is this?** A priority-ordered list of features to add after the minimum viable agent, with brief explanations of what each adds and approximate complexity.

---

## The Priority Order

After you have the [minimum viable agent](./01_minimum_viable_agent.md) working, add features in this order:

### Priority 1: File Editing with Diffs

**What:** A `StrReplaceFile` tool that finds a string in a file, replaces it, and shows a diff before applying.

**Why first:** This is the killer feature. Without it, the agent can only read files and run commands --- it can't actually edit code.

**How:** See [05_file_editing_and_diff/01_string_replacement_editing.md](../05_file_editing_and_diff/01_string_replacement_editing.md)

**Complexity:** ~50 lines for basic replace + diff display

### Priority 2: Streaming Responses

**What:** Show LLM tokens as they arrive instead of waiting for the complete response.

**Why:** Without streaming, the user stares at a blank screen for 5-30 seconds. Streaming provides immediate feedback.

**How:** Use `stream=True` in your OpenAI call, iterate over chunks, print each token.

**Complexity:** ~20 lines to add to the agent loop

### Priority 3: Rich Terminal Output

**What:** Use the Rich library for markdown rendering, syntax highlighting, spinners, and formatted diffs.

**How:** See [07_terminal_ui/01_rendering_with_rich.md](../07_terminal_ui/01_rendering_with_rich.md)

**Complexity:** ~100 lines for Rich integration with Live streaming display

### Priority 4: Approval System

**What:** Ask the user before executing dangerous actions (shell commands, file writes).

**Why:** Safety. An agent without approval can accidentally delete files or run destructive commands.

**How:** See [06_permission_system/01_how_approvals_work.md](../06_permission_system/01_how_approvals_work.md)

**Complexity:** ~50 lines for a basic approve/reject dialog

### Priority 5: Session Persistence

**What:** Save conversation history to disk and resume later.

**Why:** Long tasks shouldn't start over if you close the terminal.

**How:** See [09_session_and_context/01_session_management.md](../09_session_and_context/01_session_management.md)

**Complexity:** ~80 lines for JSONL-based session save/restore

### Priority 6: Search Tools (Glob + Grep)

**What:** Tools for finding files by name pattern and searching file contents.

**Why:** The agent needs to navigate codebases efficiently without reading every file.

**How:** See [11_shell_and_search/02_file_search_with_glob.md](../11_shell_and_search/02_file_search_with_glob.md) and [03_content_search_with_grep.md](../11_shell_and_search/03_content_search_with_grep.md)

**Complexity:** ~60 lines for basic glob + grep wrappers

### Priority 7: Context Management

**What:** Track token usage and compress old messages when context gets too large.

**Why:** Without this, long conversations crash with "context too long" errors.

**How:** See [09_session_and_context/03_context_compaction.md](../09_session_and_context/03_context_compaction.md)

**Complexity:** ~100 lines for basic compaction

### Priority 8: Multi-line Input

**What:** Use prompt-toolkit for multi-line editing, history, and autocomplete.

**How:** See [07_terminal_ui/02_interactive_input.md](../07_terminal_ui/02_interactive_input.md)

**Complexity:** ~40 lines with prompt-toolkit

---

## Advanced Features (Add When Needed)

| Feature | When You Need It | Complexity |
|---------|-----------------|------------|
| **Subagents** | When tasks benefit from parallel research | High |
| **Wire pattern** | When you want multiple UI frontends | Medium |
| **Skills system** | When you want user-customizable commands | Medium |
| **Web UI** | When you want a browser interface | High |
| **IDE integration** | When you want editor embedding | High |
| **D-Mail** | When you want undo/retry capabilities | Medium |
| **Multi-provider LLM** | When you want to switch between models | Medium |
| **OAuth** | When you deploy for multiple users | High |

---

## Suggested Timeline

| Week | Focus | Features |
|------|-------|----------|
| **Week 1** | Get it working | Minimum agent + file editing |
| **Week 2** | Make it usable | Streaming + Rich output + approval |
| **Week 3** | Make it persistent | Sessions + search tools |
| **Week 4** | Make it robust | Context management + error handling |
| **Week 5+** | Add power features | Subagents, skills, web UI, etc. |

## Why This Order?

Each feature builds on the previous:
1. File editing makes the agent useful
2. Streaming makes it feel responsive
3. Rich output makes it readable
4. Approval makes it safe
5. Sessions make it persistent
6. Search makes it efficient
7. Context management makes it reliable

---

**Next:** [03_architecture_decisions.md](./03_architecture_decisions.md) --- Choices you'll face and alternatives to consider
