# Function Calling Explained

> **What is this?** How LLMs decide what tools to use, the JSON schema mechanism that enables it, and how tool definitions flow from Python code to the LLM API.

---

## The Mechanism

Function calling (also called "tool use") is a feature built into modern LLM APIs. When you send a request to an LLM, you can include a list of **tool definitions** alongside the conversation messages. The LLM can then respond with structured **tool calls** instead of (or in addition to) regular text.

### What Gets Sent to the LLM API

Every API request includes three things:

```json
{
  "system": "You are a coding assistant...",
  "messages": [
    {"role": "user", "content": "Fix the bug in auth.py"},
    {"role": "assistant", "content": "", "tool_calls": [...]},
    {"role": "tool", "tool_call_id": "...", "content": "file contents..."}
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "ReadFile",
        "description": "Read the contents of a file...",
        "parameters": {
          "type": "object",
          "properties": {
            "path": {"type": "string", "description": "The file path to read"},
            "line_start": {"type": "integer", "description": "Starting line"}
          },
          "required": ["path"]
        }
      }
    }
  ]
}
```

### What the LLM Returns

Instead of just text, the LLM can return tool calls:

```json
{
  "role": "assistant",
  "content": "I'll read the file to understand the code.",
  "tool_calls": [
    {
      "id": "call_abc123",
      "type": "function",
      "function": {
        "name": "ReadFile",
        "arguments": "{\"path\": \"src/auth.py\"}"
      }
    }
  ]
}
```

Note: the `arguments` field is a JSON *string* (not an object). The framework must parse it.

## From Python to JSON Schema

In Kimi CLI, tools are defined as Python classes with Pydantic models (see [Glossary: Pydantic](../GLOSSARY.md)). The conversion chain is:

```
Python type annotations
        │
        ▼
Pydantic model (BaseModel)
        │
        ▼
JSON Schema (auto-generated)
        │
        ▼
Sent to LLM API as tool definition
```

### Example: The Shell Tool

```python
# In src/kimi_cli/tools/shell/__init__.py

class Params(BaseModel):
    command: str = Field(description="The bash command to execute.")
    timeout: int = Field(
        description="The timeout in seconds...",
        default=60,
        ge=1,            # ge = "greater than or equal to" (minimum value)
        le=MAX_TIMEOUT,  # le = "less than or equal to" (maximum value)
    )

class Shell(CallableTool2[Params]):
    name: str = "Shell"
    params: type[Params] = Params
```

This automatically generates:

```json
{
  "name": "Shell",
  "description": "Execute a bash command...",
  "parameters": {
    "type": "object",
    "properties": {
      "command": {
        "type": "string",
        "description": "The bash command to execute."
      },
      "timeout": {
        "type": "integer",
        "description": "The timeout in seconds...",
        "default": 60,
        "minimum": 1,
        "maximum": 300
      }
    },
    "required": ["command"]
  }
}
```

The LLM reads this schema and knows:
- There's a tool called "Shell"
- It takes a required `command` string and an optional `timeout` integer
- The timeout must be between 1 and 300

## How the LLM Decides

The LLM doesn't execute tools --- it generates structured output that *looks like* a function call. Under the hood, the model has been trained to:

1. Read the tool schemas in the system prompt
2. Understand when a tool would help answer the user's question
3. Generate the correct JSON format for the tool call
4. Generate appropriate arguments based on the schema

The model can also:
- Call **multiple tools** in a single response (they execute in parallel)
- Call **no tools** and just respond with text
- Mix **text and tool calls** in the same response

## The Complete Cycle

```
1. Framework collects all tool JSON schemas
       │
2. Framework sends: system prompt + history + tool schemas → LLM API
       │
3. LLM responds with tool call: {"name": "ReadFile", "arguments": {"path": "foo.py"}}
       │
4. Framework parses the tool call
       │
5. Framework finds the matching tool class
       │
6. Framework calls tool.__call__(parsed_params)
       │
7. Tool executes (reads file, runs command, etc.)
       │
8. Result is formatted as a tool result message
       │
9. Tool result is appended to history
       │
10. Go back to step 2 (or exit if no more tool calls)
```

## Why Descriptions Matter

The descriptions you write for tools and their parameters are **critical**. They are the only way the LLM knows:
- When to use a tool vs. just answering with text
- Which tool to pick when multiple could work
- What values to pass as arguments

Poor descriptions lead to the LLM making wrong tool calls, using wrong arguments, or not using tools when it should.

## Why This Matters for Building Your Own

To add function calling to your own agent:

1. Define your tools with clear names, descriptions, and parameter schemas
2. Send the schemas alongside your messages in every API call
3. Parse the tool calls from the response
4. Execute the tool and format the result
5. Send the result back

Most LLM SDKs (OpenAI, Anthropic) handle the JSON schema format for you. If you use Pydantic, schema generation is free.

---

**Next:** [02_kosong_llm_abstraction.md](./02_kosong_llm_abstraction.md) --- How Kosong abstracts multiple LLM providers
