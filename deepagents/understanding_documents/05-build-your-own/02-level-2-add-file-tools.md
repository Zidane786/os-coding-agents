# Level 2: Add File Tools

> Prerequisite: [Level 1 -- Minimal Agent Loop](01-level-1-minimal-agent-loop.md)
>
> Next: [Level 3 -- Add Shell Execution](03-level-3-add-shell-execution.md)

---

## Goal

Add three tools -- `read_file`, `write_file`, and `edit_file` -- that let the LLM interact with your filesystem. This transforms a chatbot into an **agent**: the LLM can now take actions in the real world.

---

## The Concept: Tool Calling

When you give an LLM tool definitions, it can respond with a **tool call** instead of text. The agent loop becomes: send messages + tools to LLM, if it returns tool calls execute them and feed results back, repeat until it returns text.

```
User input --> LLM (with tools) --> tool_use? --YES--> execute --> feed back --> LLM again
                                       |
                                      NO --> display text, done
```

---

## Step 1: Define Tool Schemas

```python
TOOLS = [
    {
        "name": "read_file",
        "description": "Read a file. Returns content with line numbers.",
        "input_schema": {
            "type": "object",
            "properties": {
                "file_path": {"type": "string", "description": "Absolute path to read."}
            },
            "required": ["file_path"],
        },
    },
    {
        "name": "write_file",
        "description": "Create or overwrite a file. Use edit_file for partial changes.",
        "input_schema": {
            "type": "object",
            "properties": {
                "file_path": {"type": "string", "description": "Absolute path to write."},
                "content": {"type": "string", "description": "Content to write."},
            },
            "required": ["file_path", "content"],
        },
    },
    {
        "name": "edit_file",
        "description": "Replace exact string in file. old_string must be unique unless replace_all is true.",
        "input_schema": {
            "type": "object",
            "properties": {
                "file_path": {"type": "string", "description": "Absolute path to edit."},
                "old_string": {"type": "string", "description": "Exact text to find."},
                "new_string": {"type": "string", "description": "Replacement text."},
                "replace_all": {"type": "boolean", "description": "Replace all occurrences.", "default": False},
            },
            "required": ["file_path", "old_string", "new_string"],
        },
    },
]
```

---

## Step 2: Implement Tool Functions

```python
from pathlib import Path

def read_file(file_path: str) -> str:
    path = Path(file_path)
    if not path.exists():
        return f"Error: File not found: {file_path}"
    if path.is_dir():
        return f"Error: {file_path} is a directory, not a file."
    content = path.read_text(encoding="utf-8")
    lines = content.splitlines()
    return "\n".join(f"{i+1:6}\t{line}" for i, line in enumerate(lines))

def write_file(file_path: str, content: str) -> str:
    path = Path(file_path)
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(content, encoding="utf-8")
    return f"Successfully wrote {len(content)} characters to {file_path}"

def edit_file(file_path: str, old_string: str, new_string: str,
              replace_all: bool = False) -> str:
    path = Path(file_path)
    if not path.exists():
        return f"Error: File not found: {file_path}"
    content = path.read_text(encoding="utf-8")
    count = content.count(old_string)
    if count == 0:
        return f"Error: old_string not found in {file_path}."
    if count > 1 and not replace_all:
        return f"Error: old_string appears {count} times. Set replace_all=true."
    new_content = content.replace(old_string, new_string)
    path.write_text(new_content, encoding="utf-8")
    return f"Successfully replaced {count} occurrence(s) in {file_path}"
```

### The String Replacement Pattern (same as Deep Agents)

1. Count occurrences of `old_string`. If 0: error. If >1 without `replace_all`: error. Otherwise: `str.replace()`.

This forces the LLM to be precise -- ambiguous replacements are rejected.

---

## Step 3: Tool Dispatch

```python
def dispatch_tool(name: str, args: dict) -> str:
    if name == "read_file":
        return read_file(args["file_path"])
    elif name == "write_file":
        return write_file(args["file_path"], args["content"])
    elif name == "edit_file":
        return edit_file(args["file_path"], args["old_string"],
                         args["new_string"], args.get("replace_all", False))
    return f"Error: Unknown tool: {name}"
```

---

## Step 4: Updated Agent Loop

```python
import anthropic

client = anthropic.Anthropic()
messages = []

while True:
    user_input = input("\nYou: ")
    messages.append({"role": "user", "content": user_input})

    while True:  # Inner loop: keep going until LLM returns text
        response = client.messages.create(
            model="claude-sonnet-4-5-20250929", max_tokens=8096,
            system="You are a helpful coding assistant with file tools.",
            messages=messages, tools=TOOLS,
        )
        if response.stop_reason == "tool_use":
            messages.append({"role": "assistant", "content": response.content})
            tool_results = []
            for block in response.content:
                if block.type == "tool_use":
                    print(f"  [Tool: {block.name}({block.input})]")
                    result = dispatch_tool(block.name, block.input)
                    tool_results.append({"type": "tool_result",
                                         "tool_use_id": block.id,
                                         "content": result})
            messages.append({"role": "user", "content": tool_results})
        else:
            text = "".join(b.text for b in response.content if hasattr(b, "text"))
            messages.append({"role": "assistant", "content": response.content})
            print(f"\nAssistant: {text}")
            break
```

---

## JavaScript Implementation

```javascript
import Anthropic from "@anthropic-ai/sdk";
import * as fs from "fs/promises";
import * as path from "path";

const client = new Anthropic();

async function dispatchTool(name, args) {
  if (name === "read_file") {
    try {
      const content = await fs.readFile(args.file_path, "utf-8");
      return content.split("\n")
        .map((line, i) => `${String(i + 1).padStart(6)}\t${line}`).join("\n");
    } catch (e) { return `Error: ${e.message}`; }
  } else if (name === "write_file") {
    await fs.mkdir(path.dirname(args.file_path), { recursive: true });
    await fs.writeFile(args.file_path, args.content, "utf-8");
    return `Successfully wrote to ${args.file_path}`;
  } else if (name === "edit_file") {
    const content = await fs.readFile(args.file_path, "utf-8");
    const count = content.split(args.old_string).length - 1;
    if (count === 0) return "Error: old_string not found.";
    if (count > 1 && !args.replace_all) return `Error: ${count} matches.`;
    await fs.writeFile(args.file_path,
      content.replaceAll(args.old_string, args.new_string));
    return `Replaced ${count} occurrence(s).`;
  }
  return `Error: Unknown tool ${name}`;
}
// Tool schemas and main loop follow the same structure as Python.
```

---

## Go Implementation

```go
package main

import (
    "fmt"; "os"; "path/filepath"; "strings"
)

func readFile(fp string) string {
    data, err := os.ReadFile(fp)
    if err != nil { return fmt.Sprintf("Error: %v", err) }
    lines := strings.Split(string(data), "\n")
    var r []string
    for i, l := range lines { r = append(r, fmt.Sprintf("%6d\t%s", i+1, l)) }
    return strings.Join(r, "\n")
}

func writeFile(fp, content string) string {
    os.MkdirAll(filepath.Dir(fp), 0o755)
    if err := os.WriteFile(fp, []byte(content), 0o644); err != nil {
        return fmt.Sprintf("Error: %v", err)
    }
    return fmt.Sprintf("Successfully wrote to %s", fp)
}

func editFile(fp, old, new_ string, all bool) string {
    data, _ := os.ReadFile(fp)
    content := string(data)
    count := strings.Count(content, old)
    if count == 0 { return "Error: not found." }
    if count > 1 && !all { return fmt.Sprintf("Error: %d matches.", count) }
    os.WriteFile(fp, []byte(strings.ReplaceAll(content, old, new_)), 0o644)
    return fmt.Sprintf("Replaced %d occurrence(s).", count)
}
```

---

## Example Session

```
You: Create a file /tmp/hello.py that prints hello world.
  [Tool: write_file] -> "Successfully wrote 16 characters to /tmp/hello.py"
Assistant: I created /tmp/hello.py with a hello world program.

You: Now change it to say "Hello, Claude!" instead.
  [Tool: read_file] -> (reads the file contents)
  [Tool: edit_file] -> "Successfully replaced 1 occurrence(s)"
Assistant: Done! I updated the greeting.
```

Notice the agent decided on its own to read the file before editing -- agentic behavior.

---

## What You Learned

1. **Tool schemas**: JSON Schema definitions that tell the LLM what tools exist.
2. **Tool dispatch**: Map tool names to functions and pass arguments.
3. **The agent loop with tools**: Inner loop that runs until the LLM stops calling tools.
4. **String replacement pattern**: Count occurrences, reject ambiguous edits -- same as Deep Agents.

---

## Package Reference

| Language   | Package              | Notes                                         |
|------------|----------------------|-----------------------------------------------|
| Python     | `pathlib` (stdlib)   | `Path.read_text()`, `Path.write_text()`       |
| JavaScript | `fs/promises` (stdlib)| `readFile()`, `writeFile()`, `mkdir()`        |
| Go         | `os` (stdlib)        | `ReadFile()`, `WriteFile()`, `MkdirAll()`     |

No external packages needed -- all three languages have filesystem operations in their standard libraries.

---

> Next: [Level 3 -- Add Shell Execution](03-level-3-add-shell-execution.md)