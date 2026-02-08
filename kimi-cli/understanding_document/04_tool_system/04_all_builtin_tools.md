# All Built-in Tools

> **What is this?** A reference of every built-in tool in Kimi CLI, what it does, its key parameters, and where to find its source code.

---

## File Operations

### ReadFile
**Source:** `src/kimi_cli/tools/file/read.py`

Reads the contents of a file and returns them as text. Supports reading specific line ranges to avoid overwhelming the context with large files.

| Parameter | Type | Description |
|-----------|------|-------------|
| `path` | string (required) | Path to the file to read |
| `line_start` | integer | Starting line number (1-indexed) |
| `line_end` | integer | Ending line number (inclusive) |

**Approval needed:** No (read-only operation)

### WriteFile
**Source:** `src/kimi_cli/tools/file/write.py`

Writes content to a file, creating it if it doesn't exist. Before writing, it reads the current content (if any), computes a diff preview, and requests approval showing the diff.

| Parameter | Type | Description |
|-----------|------|-------------|
| `path` | string (required) | Path to the file to write |
| `content` | string (required) | The content to write |

**Approval needed:** Yes (shows diff before writing)

### StrReplaceFile
**Source:** `src/kimi_cli/tools/file/replace.py`

Edits a file by replacing specific strings. This is the primary editing tool --- it takes an old string and a new string, finds the old string in the file, and replaces it. Can apply multiple edits at once.

| Parameter | Type | Description |
|-----------|------|-------------|
| `path` | string (required) | Path to the file to edit |
| `edit` | Edit or list of Edits (required) | The replacement(s) to make |
| `edit.old` | string | The string to find |
| `edit.new` | string | The string to replace it with |
| `edit.replace_all` | boolean | Replace all occurrences (default: false) |

**Approval needed:** Yes (shows diff before applying)

### ReadMedia
**Source:** `src/kimi_cli/tools/file/read_media.py`

Reads media files (images, audio) and returns them in a format the LLM can process (e.g., base64-encoded image URLs).

**Approval needed:** No (read-only operation)

---

## Search Operations

### Glob
**Source:** `src/kimi_cli/tools/file/glob.py`

Searches for files matching a glob pattern (like `**/*.py` or `src/**/*.test.ts`). Returns a list of matching file paths. Respects `.gitignore` and has safety limits on result count.

| Parameter | Type | Description |
|-----------|------|-------------|
| `pattern` | string (required) | The glob pattern (e.g., `"**/*.py"`) |
| `path` | string | Directory to search in (default: working directory) |

**Approval needed:** No (read-only operation)

### Grep
**Source:** `src/kimi_cli/tools/file/grep_local.py`

Searches file contents using regular expressions. Wraps `ripgrep` (see [Glossary](../GLOSSARY.md)) for extremely fast searching. Can filter by file type, show context lines, and limit results.

| Parameter | Type | Description |
|-----------|------|-------------|
| `pattern` | string (required) | Regular expression to search for |
| `path` | string | File or directory to search in |
| `include` | string | Glob filter for files (e.g., `"*.py"`) |
| `context_lines` | integer | Lines of context around matches |
| `max_results` | integer | Maximum number of results |

**Approval needed:** No (read-only operation)

---

## Shell Execution

### Shell
**Source:** `src/kimi_cli/tools/shell/__init__.py`

Executes a bash (or PowerShell on Windows) command in the working directory. Streams stdout and stderr as the command runs. Has a configurable timeout.

| Parameter | Type | Description |
|-----------|------|-------------|
| `command` | string (required) | The command to execute |
| `timeout` | integer | Timeout in seconds (default: 60, max: 300) |

**Approval needed:** Yes (shows the command before running)

---

## Web Operations

### SearchWeb
**Source:** `src/kimi_cli/tools/web/search.py`

Searches the web using a search engine API and returns relevant results with titles, URLs, and snippets.

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | string (required) | The search query |

**Approval needed:** No

### FetchURL
**Source:** `src/kimi_cli/tools/web/fetch.py`

Fetches a web page and extracts the main content using `trafilatura` (see [Glossary](../GLOSSARY.md)). Strips navigation, ads, and boilerplate, returning clean text.

| Parameter | Type | Description |
|-----------|------|-------------|
| `url` | string (required) | The URL to fetch |

**Approval needed:** No

---

## Multi-Agent

### Task
**Source:** `src/kimi_cli/tools/multiagent/task.py`

Spawns a subagent to handle a task independently. The subagent runs with its own context (isolated from the parent) and returns a summary when done. See [12_advanced_features/01_subagent_system.md](../12_advanced_features/01_subagent_system.md).

| Parameter | Type | Description |
|-----------|------|-------------|
| `description` | string (required) | Brief description of the task |
| `prompt` | string (required) | Detailed instructions for the subagent |
| `agent` | string | Which subagent to use (from LaborMarket) |

**Approval needed:** No (subagent inherits approval settings)

### CreateAgent
**Source:** `src/kimi_cli/tools/multiagent/create.py`

Creates a new dynamic subagent with a custom system prompt and tool set. The created agent is added to the LaborMarket and can be used by the Task tool.

**Approval needed:** No

---

## Reasoning & Organization

### Think
**Source:** `src/kimi_cli/tools/think/__init__.py`

A scratchpad tool for extended reasoning. The LLM can "think out loud" by writing to this tool. The content is recorded but not shown prominently to the user. Useful for complex reasoning that would clutter the main response.

| Parameter | Type | Description |
|-----------|------|-------------|
| `thought` | string (required) | The reasoning content |

**Approval needed:** No

### TodoWrite
**Source:** `src/kimi_cli/tools/todo/__init__.py`

Creates and manages a task checklist. Helps the LLM organize multi-step work and track progress.

**Approval needed:** No

---

## Time Travel

### SendDMail
**Source:** `src/kimi_cli/tools/dmail/__init__.py`

Sends a "D-Mail" --- a message to the agent's past self. When called, it reverts the conversation to an earlier checkpoint and injects a message about what to do differently. See [12_advanced_features/04_dmail_time_travel.md](../12_advanced_features/04_dmail_time_travel.md).

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | string (required) | The message to send to past self |
| `checkpoint_id` | integer (required) | Which checkpoint to revert to |

**Approval needed:** No (automatic)

---

## Tool Count Summary

| Category | Tools | Require Approval |
|----------|-------|-----------------|
| File operations | 4 (Read, Write, Replace, ReadMedia) | Write and Replace only |
| Search | 2 (Glob, Grep) | No |
| Shell | 1 (Shell) | Yes |
| Web | 2 (SearchWeb, FetchURL) | No |
| Multi-agent | 2 (Task, CreateAgent) | No |
| Reasoning | 2 (Think, TodoWrite) | No |
| Time travel | 1 (SendDMail) | No |
| **Total** | **14** | **3** |

## Why This Matters for Building Your Own

Start with these essential tools (in priority order):

1. **ReadFile** --- The agent needs to read code
2. **StrReplaceFile** --- The agent needs to edit code
3. **Shell** --- The agent needs to run commands
4. **Glob** --- The agent needs to find files
5. **Grep** --- The agent needs to search code

These five tools cover 90% of coding tasks. Add more as needed.

---

**Next:** [../05_file_editing_and_diff/01_string_replacement_editing.md](../05_file_editing_and_diff/01_string_replacement_editing.md) --- The string replacement approach to file editing
