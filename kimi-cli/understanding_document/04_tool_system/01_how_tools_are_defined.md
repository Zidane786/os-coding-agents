# How Tools Are Defined

> **What is this?** How tool definitions go from Python classes with Pydantic models to JSON schemas that LLMs can understand and call. The core pattern used by every tool in the system.

---

## The Base Class: `CallableTool2`

Every tool in Kimi CLI extends `CallableTool2` from Kosong (`packages/kosong/src/kosong/tooling/__init__.py`). This is a generic class parameterized by a Pydantic model that defines the tool's parameters:

```python
class CallableTool2[ParamsT: BaseModel]:
    name: str                      # Tool name (sent to LLM)
    description: str               # What this tool does (sent to LLM)
    params: type[ParamsT]          # Pydantic model class for parameters

    async def __call__(self, params: ParamsT) -> ToolReturnValue:
        """Execute the tool. Override this in subclasses."""
        ...
```

### The Three Parts of a Tool

1. **Name** --- A string identifier like `"ReadFile"`, `"Shell"`, `"StrReplaceFile"`
2. **Description** --- A detailed explanation of what the tool does. This is what the LLM reads to decide when to use it. Often loaded from a markdown file.
3. **Params** --- A Pydantic `BaseModel` subclass that defines the arguments the tool accepts

## Complete Example: The Shell Tool

```python
# From src/kimi_cli/tools/shell/__init__.py

from pydantic import BaseModel, Field
from kosong.tooling import CallableTool2, ToolReturnValue

class Params(BaseModel):
    command: str = Field(description="The bash command to execute.")
    timeout: int = Field(
        description="The timeout in seconds for the command to execute.",
        default=60,
        ge=1,           # minimum value = 1
        le=300,         # maximum value = 300
    )

class Shell(CallableTool2[Params]):
    name: str = "Shell"
    params: type[Params] = Params

    def __init__(self, approval: Approval, environment: Environment):
        # Description is loaded from a markdown file
        super().__init__(description=load_desc(Path(__file__).parent / "bash.md"))
        self._approval = approval

    async def __call__(self, params: Params) -> ToolReturnValue:
        # Request user approval before running the command
        if not await self._approval.request(self.name, "run command", f"Run: {params.command}"):
            return ToolRejectedError()

        # Execute the command...
        exitcode = await self._run_shell_command(params.command, ...)

        if exitcode == 0:
            return ToolOk(output="Command executed successfully.")
        else:
            return ToolError(message=f"Failed with exit code: {exitcode}")
```

## Pydantic to JSON Schema

The key magic: Pydantic models automatically generate JSON schemas. When `CallableTool2` builds the tool definition for the LLM, it calls Pydantic's schema generator:

```python
# What Pydantic generates from the Shell Params model:
{
  "type": "object",
  "properties": {
    "command": {
      "type": "string",
      "description": "The bash command to execute."
    },
    "timeout": {
      "type": "integer",
      "description": "The timeout in seconds for the command to execute.",
      "default": 60,
      "minimum": 1,
      "maximum": 300
    }
  },
  "required": ["command"]
}
```

Fields with `default` values become optional. Fields without defaults are required.

## The `Field()` Function

Pydantic's `Field()` lets you add metadata that flows into the JSON schema:

```python
class Params(BaseModel):
    path: str = Field(description="The file path to read")        # required string
    line_start: int = Field(description="Starting line", default=1)  # optional with default
    line_end: int = Field(description="Ending line", ge=1)         # must be >= 1
    query: str = Field(description="Search query", max_length=500) # max 500 chars
```

## Tool Return Values

Every tool returns a `ToolReturnValue`, which is one of:

| Return Type | Meaning | Example |
|------------|---------|---------|
| `ToolOk(output=...)` | Success with output text | File content, command output |
| `ToolError(message=..., brief=...)` | Error with description | "File not found" |
| `ToolRejectedError()` | User rejected the action | Approval denied |

These values are formatted into tool result messages and appended to the conversation history.

## Tool Descriptions from Markdown Files

Many tools load their descriptions from separate markdown files:

```python
class Shell(CallableTool2[Params]):
    def __init__(self, ...):
        super().__init__(description=load_desc(
            Path(__file__).parent / "bash.md",  # loads from tools/shell/bash.md
            {"SHELL": f"{environment.shell_name}"},  # template variables
        ))
```

This keeps descriptions long and detailed (which helps the LLM) without cluttering the Python code. The markdown files can include:
- What the tool does
- When to use it vs. other tools
- Important constraints and safety notes
- Examples of proper usage

## The `Tool` Object (What Gets Sent to the LLM)

Each `CallableTool2` generates a `Tool` object with the JSON schema:

```python
@property
def base(self) -> Tool:
    return Tool(
        name=self.name,
        description=self.description,
        parameters=self.params.model_json_schema(),  # Auto-generated!
    )
```

The `Toolset.tools` property collects all these `Tool` objects and sends them with each LLM API call.

## Why This Matters for Building Your Own

The Pydantic-to-JSON-Schema pattern is extremely powerful:

1. **Define parameters once** --- The Python class is both the validation and the schema
2. **Type safety** --- Pydantic validates arguments before your tool code runs
3. **No manual schemas** --- JSON schemas are generated automatically from type annotations
4. **Self-documenting** --- Field descriptions double as LLM instructions

To add a new tool, you just:
1. Create a `Params(BaseModel)` class
2. Create a `MyTool(CallableTool2[Params])` class
3. Implement `__call__()`
4. Register it in the agent spec

---

**Next:** [02_tool_loading_and_registry.md](./02_tool_loading_and_registry.md) --- How tools are dynamically loaded and registered
