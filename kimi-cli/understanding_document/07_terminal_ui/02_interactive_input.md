# Interactive Input with prompt-toolkit

> **What is this?** How the prompt-toolkit library provides the rich input experience --- multi-line editing, command history, fuzzy autocomplete for slash commands, and `@file` mentions.

---

## What Is prompt-toolkit?

prompt-toolkit (see [Glossary](../GLOSSARY.md)) is a library for building interactive command-line prompts. It goes far beyond Python's built-in `input()` --- it supports multi-line editing, syntax highlighting, autocomplete, key bindings, and persistent history.

**Source:** `src/kimi_cli/ui/shell/prompt.py`

## Key Features Used

### PromptSession

The core input component. It maintains state across prompts (history, settings):

```python
from prompt_toolkit import PromptSession
from prompt_toolkit.history import FileHistory

session = PromptSession(
    history=FileHistory("~/.kimi/history"),  # persist across restarts
    multiline=True,                          # Shift+Enter for new lines
    prompt_continuation="  ",                # indent for continuation lines
)

user_input = await session.prompt_async("> ")
```

### Multi-line Input

Users can type multi-line messages:
- **Enter** --- Submit the message
- **Shift+Enter** --- New line (continue typing)
- **Ctrl+C** --- Cancel current input

### Fuzzy Autocomplete

When the user types `/`, autocomplete suggests available slash commands:

```
> /com
  /compact    Compact conversation context
  /commit     Create a git commit
```

Autocomplete also works for `@file` mentions --- typing `@` triggers file path completion from the working directory.

### Command History

Previous inputs are saved to a file and can be navigated with Up/Down arrow keys. This persists across sessions.

### Key Bindings

Custom key bindings are defined in `src/kimi_cli/ui/shell/keyboard.py`:

| Key | Action |
|-----|--------|
| Enter | Submit input |
| Shift+Enter | New line |
| Ctrl+C | Cancel current input / Interrupt agent |
| Ctrl+D | Exit the CLI |
| Ctrl+E | Open full diff in pager (during approval) |
| Up/Down | Navigate history / approval options |

## The Input-to-Agent Pipeline

```
User types in prompt-toolkit
        │
        ▼
PromptSession.prompt_async()
        │
        ├── Autocomplete provides suggestions
        ├── History enables Up/Down navigation
        └── Returns final string when Enter pressed
        │
        ▼
Parse input:
        ├── Starts with "/" → Slash command
        ├── Contains "@file" → Expand file mention
        └── Regular text → User message
        │
        ▼
soul.run(user_input)
```

## File Mentions

When the user types `@filename`, the prompt expands this into the file's content. This is handled before the message reaches the agent:

```
User types: "Fix the bug in @src/auth.py"
Expanded to: "Fix the bug in [contents of src/auth.py]"
```

## Why This Matters for Building Your Own

For a basic agent CLI, Python's `input()` works fine. But for a polished experience:

1. **Use prompt-toolkit** --- Multi-line input is essential for longer prompts
2. **Add history** --- Users expect Up/Down to work
3. **Add autocomplete** --- Slash commands and file paths
4. **Handle Ctrl+C gracefully** --- Interrupt the agent, not the CLI

---

**Next:** [03_streaming_visualization.md](./03_streaming_visualization.md) --- How streaming responses render in real-time
