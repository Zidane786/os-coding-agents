# Minimum Viable Agent

## Complete Working Agent in Python (~200 lines)

This is the simplest possible agentic coding CLI. Copy it, run it, then iterate.

### Prerequisites

```bash
pip install openai rich
export OPENAI_API_KEY="sk-..."
```

### The Code

```python
#!/usr/bin/env python3
"""
Minimum Viable Agentic Coding CLI
A simple agent that can read files, edit files, and run shell commands.
"""

import json
import os
import subprocess
import sys
from openai import OpenAI
from rich.console import Console
from rich.markdown import Markdown
from rich.syntax import Syntax

console = Console()
client = OpenAI()
MODEL = os.environ.get("MODEL", "gpt-4o")

# ─── Tool Definitions (sent to the LLM) ────────────────────────

TOOLS = [
    {
        "type": "function",
        "function": {
            "name": "shell",
            "description": "Run a shell command and return stdout/stderr/exit_code. Use for: running tests, installing packages, git operations, checking file structure, etc.",
            "parameters": {
                "type": "object",
                "properties": {
                    "command": {
                        "type": "string",
                        "description": "The shell command to execute"
                    }
                },
                "required": ["command"]
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "read_file",
            "description": "Read the contents of a file. Always read files before editing them.",
            "parameters": {
                "type": "object",
                "properties": {
                    "path": {
                        "type": "string",
                        "description": "Path to the file to read"
                    }
                },
                "required": ["path"]
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "edit_file",
            "description": "Replace exact text in a file. The old_text must match exactly (including whitespace). Always read the file first to get the exact text.",
            "parameters": {
                "type": "object",
                "properties": {
                    "path": {
                        "type": "string",
                        "description": "Path to the file to edit"
                    },
                    "old_text": {
                        "type": "string",
                        "description": "The exact text to find and replace"
                    },
                    "new_text": {
                        "type": "string",
                        "description": "The text to replace it with"
                    }
                },
                "required": ["path", "old_text", "new_text"]
            }
        }
    },
    {
        "type": "function",
        "function": {
            "name": "create_file",
            "description": "Create a new file with the given content.",
            "parameters": {
                "type": "object",
                "properties": {
                    "path": {
                        "type": "string",
                        "description": "Path for the new file"
                    },
                    "content": {
                        "type": "string",
                        "description": "Content to write"
                    }
                },
                "required": ["path", "content"]
            }
        }
    },
]

# ─── Tool Handlers (executed locally) ──────────────────────────

def handle_shell(args):
    command = args["command"]
    console.print(f"[dim]$ {command}[/dim]")

    # Ask for approval
    approval = console.input("[yellow]Run this command? [y/n/a(lways)]: [/yellow]").strip().lower()
    if approval not in ("y", "a"):
        return "User denied this command."

    try:
        result = subprocess.run(
            command, shell=True, capture_output=True, text=True,
            timeout=120, cwd=os.getcwd()
        )
        output = ""
        if result.stdout:
            output += result.stdout[:50000]  # Truncate
        if result.stderr:
            output += f"\nSTDERR:\n{result.stderr[:10000]}"
        output += f"\nExit code: {result.returncode}"

        # Show truncated output
        lines = output.strip().split("\n")
        for line in lines[:10]:
            console.print(f"  [dim]{line}[/dim]")
        if len(lines) > 10:
            console.print(f"  [dim]... ({len(lines) - 10} more lines)[/dim]")

        return output
    except subprocess.TimeoutExpired:
        return "Command timed out after 120 seconds"
    except Exception as e:
        return f"Error: {e}"


def handle_read_file(args):
    path = args["path"]
    try:
        with open(path) as f:
            content = f.read()
        console.print(f"[dim]Read {path} ({len(content)} chars)[/dim]")
        # Truncate very large files
        if len(content) > 100000:
            content = content[:100000] + f"\n\n[... truncated, {len(content)} total chars ...]"
        return content
    except FileNotFoundError:
        return f"File not found: {path}"
    except Exception as e:
        return f"Error reading {path}: {e}"


def handle_edit_file(args):
    path, old_text, new_text = args["path"], args["old_text"], args["new_text"]
    try:
        with open(path) as f:
            content = f.read()

        if old_text not in content:
            return f"Error: old_text not found in {path}. Read the file first to get exact text."

        if content.count(old_text) > 1:
            return f"Error: old_text appears {content.count(old_text)} times. Provide more context to match uniquely."

        # Show diff
        console.print(f"\n[bold]Edit: {path}[/bold]")
        for line in old_text.split("\n"):
            console.print(f"  [red]- {line}[/red]")
        for line in new_text.split("\n"):
            console.print(f"  [green]+ {line}[/green]")

        # Ask approval
        approval = console.input("[yellow]Apply this edit? [y/n]: [/yellow]").strip().lower()
        if approval != "y":
            return "User denied this edit."

        updated = content.replace(old_text, new_text, 1)
        with open(path, "w") as f:
            f.write(updated)
        return f"Successfully edited {path}"
    except Exception as e:
        return f"Error editing {path}: {e}"


def handle_create_file(args):
    path, content = args["path"], args["content"]
    console.print(f"\n[bold]Create: {path}[/bold] ({len(content)} chars)")
    approval = console.input("[yellow]Create this file? [y/n]: [/yellow]").strip().lower()
    if approval != "y":
        return "User denied file creation."

    os.makedirs(os.path.dirname(path) or ".", exist_ok=True)
    with open(path, "w") as f:
        f.write(content)
    return f"Created {path}"


HANDLERS = {
    "shell": handle_shell,
    "read_file": handle_read_file,
    "edit_file": handle_edit_file,
    "create_file": handle_create_file,
}

# ─── Agent Loop ────────────────────────────────────────────────

def run_agent(user_message, messages):
    """Run the agent loop for one user message."""
    messages.append({"role": "user", "content": user_message})

    while True:
        # Call the LLM
        response = client.chat.completions.create(
            model=MODEL,
            messages=messages,
            tools=TOOLS,
        )

        choice = response.choices[0]
        message = choice.message

        # Add assistant response to history
        messages.append(message.model_dump())

        # If no tool calls, we're done — show the response
        if not message.tool_calls:
            if message.content:
                console.print()
                console.print(Markdown(message.content))
            break

        # Execute each tool call
        for tool_call in message.tool_calls:
            name = tool_call.function.name
            args = json.loads(tool_call.function.arguments)

            console.print(f"\n[cyan]Tool: {name}[/cyan]")

            handler = HANDLERS.get(name)
            if handler:
                result = handler(args)
            else:
                result = f"Unknown tool: {name}"

            # Add tool result to history
            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": result,
            })

    return messages


# ─── Main ──────────────────────────────────────────────────────

def main():
    console.print("[bold cyan]Agentic Coding CLI[/bold cyan]")
    console.print(f"[dim]Model: {MODEL} | Working dir: {os.getcwd()}[/dim]")
    console.print("[dim]Type your request. Ctrl+D to exit.[/dim]\n")

    system_prompt = f"""You are an expert coding assistant. You help users with their codebase.

Working directory: {os.getcwd()}

Rules:
- Always read files before editing them
- Show your reasoning before making changes
- Run tests after making changes to verify
- Be concise in your explanations
"""

    messages = [{"role": "system", "content": system_prompt}]

    # If a prompt was given as CLI argument, use it
    if len(sys.argv) > 1:
        prompt = " ".join(sys.argv[1:])
        console.print(f"[bold]> {prompt}[/bold]")
        messages = run_agent(prompt, messages)
        return

    # Interactive loop
    while True:
        try:
            user_input = console.input("\n[bold cyan]> [/bold cyan]").strip()
            if not user_input:
                continue
            messages = run_agent(user_input, messages)
        except (EOFError, KeyboardInterrupt):
            console.print("\n[dim]Goodbye![/dim]")
            break


if __name__ == "__main__":
    main()
```

---

## What This Code Does

1. **Defines 4 tools** the LLM can use (shell, read_file, edit_file, create_file)
2. **Implements handlers** for each tool
3. **Runs the agent loop:** send messages → get response → execute tools → repeat
4. **Asks for approval** before running commands or editing files
5. **Shows diffs** with red/green coloring before applying edits

---

## How to Run It

```bash
# Save as agent.py
python agent.py

# Or with a prompt
python agent.py "fix the failing test in auth.py"
```

---

## What to Add Next

After this works, add features in this order (see [learning-path.md](./learning-path.md)):

1. **Streaming** — Show text as it arrives instead of waiting for full response
2. **Approval caching** — "Always approve" option so you don't approve `cargo test` 10 times
3. **Output truncation** — Cap tool output to prevent token overflow
4. **Better error handling** — Timeouts, API errors, graceful degradation
5. **Session persistence** — Save/resume conversations
6. **TUI** — Full terminal UI with scrolling, history, overlays

---

**Previous:** [Learning Path →](./learning-path.md) | **Next:** [Tech Stack Recommendations →](./tech-stack-recommendations.md)
