# Minimum Viable Agent

> **What is this?** A complete, working agentic coding CLI in ~70 lines of Python. This is the simplest possible implementation that demonstrates the core concepts.

---

## The Code

```python
"""
Minimum Viable Agentic CLI
Requires: pip install openai
Set OPENAI_API_KEY environment variable before running.
"""

import asyncio
import json
import os
from openai import AsyncOpenAI

# --- Tool Definitions (sent to the LLM as JSON schemas) ---

TOOLS = [
    {
        "type": "function",
        "function": {
            "name": "read_file",
            "description": "Read the contents of a file.",
            "parameters": {
                "type": "object",
                "properties": {
                    "path": {"type": "string", "description": "The file path to read."}
                },
                "required": ["path"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "run_command",
            "description": "Run a shell command and return its output.",
            "parameters": {
                "type": "object",
                "properties": {
                    "command": {"type": "string", "description": "The command to run."}
                },
                "required": ["command"],
            },
        },
    },
]


# --- Tool Implementations ---

async def read_file(path: str) -> str:
    """Read a file and return its contents."""
    try:
        with open(path) as f:
            return f.read()
    except Exception as e:
        return f"Error reading file: {e}"


async def run_command(command: str) -> str:
    """Run a shell command and return its output."""
    print(f"\n  [Tool] Running: {command}")
    proc = await asyncio.create_subprocess_shell(
        command,
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE,
    )
    stdout, stderr = await asyncio.wait_for(proc.communicate(), timeout=30)
    output = stdout.decode() + stderr.decode()
    return output[:5000]  # Truncate to avoid context overflow


TOOL_MAP = {"read_file": read_file, "run_command": run_command}


# --- The Agent Loop ---

async def agent_loop(client: AsyncOpenAI, user_message: str):
    """The core agent loop: call LLM → execute tools → repeat until done."""

    # Start with the user's message
    messages = [
        {"role": "system", "content": "You are a coding assistant. Use tools to help the user."},
        {"role": "user", "content": user_message},
    ]

    for step in range(20):  # Safety limit: max 20 steps
        # Call the LLM
        response = await client.chat.completions.create(
            model="gpt-4o",
            messages=messages,
            tools=TOOLS,
        )

        choice = response.choices[0]
        messages.append(choice.message.model_dump())

        # If no tool calls, we're done
        if not choice.message.tool_calls:
            print(f"\n{choice.message.content}")
            return

        # Execute each tool call
        for tool_call in choice.message.tool_calls:
            name = tool_call.function.name
            args = json.loads(tool_call.function.arguments)
            print(f"\n  [Tool] Calling {name}({args})")

            # Execute the tool
            func = TOOL_MAP.get(name)
            if func:
                result = await func(**args)
            else:
                result = f"Unknown tool: {name}"

            # Add the tool result to the conversation
            messages.append({
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": result,
            })

    print("\n[Agent] Reached maximum steps.")


# --- Main REPL ---

async def main():
    client = AsyncOpenAI(api_key=os.environ["OPENAI_API_KEY"])

    print("Minimal Agentic CLI (type 'quit' to exit)")
    while True:
        user_input = input("\n> ")
        if user_input.strip().lower() in ("quit", "exit"):
            break
        await agent_loop(client, user_input)


if __name__ == "__main__":
    asyncio.run(main())
```

## How It Works

### 1. Tool Definitions (Lines 10-36)
Two tools defined as JSON schemas: `read_file` and `run_command`. These schemas are sent to the LLM with every API call.

### 2. Tool Implementations (Lines 41-60)
Simple async functions that actually read files and run commands. The `TOOL_MAP` dictionary maps tool names to functions.

### 3. The Agent Loop (Lines 65-95)
The core pattern:
1. Call the LLM with messages + tools
2. If the LLM responds with text only → print and return
3. If the LLM responds with tool calls → execute each one, add results to messages, loop

### 4. The REPL (Lines 100-108)
A simple Read-Eval-Print Loop: prompt for input, run the agent loop, repeat.

## What This Demonstrates

| Concept | How It's Shown |
|---------|---------------|
| **Function calling** | `tools=TOOLS` in the API call |
| **Agent loop** | The `while True` loop with tool execution |
| **Tool dispatch** | `TOOL_MAP.get(name)` |
| **Conversation history** | `messages` list grows with each exchange |
| **Safety limit** | `for step in range(20)` prevents infinite loops |
| **Output truncation** | `output[:5000]` prevents context overflow |

## What This DOESN'T Have

This minimal version omits everything else covered in this guide:

| Missing Feature | Where to Learn |
|----------------|----------------|
| File editing with diffs | [05_file_editing_and_diff/](../05_file_editing_and_diff/) |
| Approval system | [06_permission_system/](../06_permission_system/) |
| Streaming responses | [03_llm_communication/03_streaming](../03_llm_communication/03_streaming_and_chunk_merging.md) |
| Rich terminal output | [07_terminal_ui/](../07_terminal_ui/) |
| Session persistence | [09_session_and_context/](../09_session_and_context/) |
| Context compaction | [09_session_and_context/03_context_compaction](../09_session_and_context/03_context_compaction.md) |
| Multi-provider support | [03_llm_communication/02_kosong](../03_llm_communication/02_kosong_llm_abstraction.md) |

## Try It

```bash
pip install openai
export OPENAI_API_KEY="your-key-here"
python minimal_agent.py
```

Then try:
```
> What files are in the current directory?
> Read the README.md and summarize it
> Run the tests and tell me if any fail
```

## Why This Matters

This 70-line script contains the essential architecture of every agentic CLI, including Kimi CLI. Everything else is progressive enhancement built on this foundation.

---

**Next:** [02_what_to_add_next.md](./02_what_to_add_next.md) --- What features to add and in what order
