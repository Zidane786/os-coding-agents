# Tool Loading and Registry

> **What is this?** How tools are dynamically loaded from YAML specifications using `importlib`, how dependency injection provides tools with the resources they need, and how the `KimiToolset` manages everything.

---

## The Loading Pipeline

```
Agent Spec YAML          importlib           Dependency Injection        KimiToolset
┌──────────────┐    ┌──────────────────┐    ┌───────────────────┐    ┌─────────────┐
│ tools:        │    │ Import module    │    │ Inspect __init__  │    │ Store tool  │
│ - "kimi_cli. │───►│ Get class by    │───►│ Match params to   │───►│ in dict by  │
│   tools.file │    │ name             │    │ provided deps     │    │ name        │
│   :ReadFile" │    └──────────────────┘    └───────────────────┘    └─────────────┘
└──────────────┘
```

## Step 1: Agent Spec YAML

The agent specification file declares which tools the agent can use:

```yaml
# Example agent spec (simplified)
name: kimi
system_prompt: prompts/init.md
tools:
  - "kimi_cli.tools.file:ReadFile"
  - "kimi_cli.tools.file:StrReplaceFile"
  - "kimi_cli.tools.file:WriteFile"
  - "kimi_cli.tools.file:Glob"
  - "kimi_cli.tools.file:Grep"
  - "kimi_cli.tools.shell:Shell"
  - "kimi_cli.tools.web:SearchWeb"
  - "kimi_cli.tools.web:FetchURL"
  - "kimi_cli.tools.multiagent:Task"
  - "kimi_cli.tools.think:Think"
  - "kimi_cli.tools.todo:TodoWrite"
  - "kimi_cli.tools.dmail:SendDMail"
```

Each entry is a string in the format `"module.path:ClassName"`.

## Step 2: Dynamic Import via importlib

The `KimiToolset._load_tool()` method (in `src/kimi_cli/soul/toolset.py`) splits the string and imports the class:

```python
@staticmethod
def _load_tool(tool_path: str, dependencies: dict[type, Any]) -> ToolType | None:
    # Split "kimi_cli.tools.shell:Shell" into module and class name
    module_name, class_name = tool_path.rsplit(":", 1)
    # "kimi_cli.tools.shell" and "Shell"

    # Dynamically import the module
    module = importlib.import_module(module_name)

    # Get the class from the module
    tool_cls = getattr(module, class_name, None)
    if tool_cls is None:
        return None

    # Dependency injection (see next section)
    args = []
    if "__init__" in tool_cls.__dict__:
        for param in inspect.signature(tool_cls).parameters.values():
            if param.kind == inspect.Parameter.KEYWORD_ONLY:
                break  # Stop at keyword-only params
            if param.annotation not in dependencies:
                raise ValueError(f"Tool dependency not found: {param.annotation}")
            args.append(dependencies[param.annotation])

    return tool_cls(*args)
```

This approach means:
- New tools can be added without modifying any existing code
- Tools are loaded on demand, not all at once
- The agent spec controls which tools are available

## Step 3: Dependency Injection

Tools often need access to shared resources (approval system, config, session). Instead of tools creating these themselves, the framework **inspects their constructor** and provides the right dependencies.

### How It Works

The framework prepares a dependency map:

```python
# In src/kimi_cli/soul/agent.py → load_agent()
tool_deps = {
    KimiToolset: toolset,
    Runtime: runtime,
    Config: runtime.config,
    BuiltinSystemPromptArgs: runtime.builtin_args,
    Session: runtime.session,
    DenwaRenji: runtime.denwa_renji,
    Approval: runtime.approval,
    LaborMarket: runtime.labor_market,
    Environment: runtime.environment,
}
```

Then, for each tool's `__init__`, it inspects the type annotations and matches them:

```python
# The Shell tool's __init__:
class Shell(CallableTool2[Params]):
    def __init__(self, approval: Approval, environment: Environment):
        # approval and environment are injected automatically
        ...

# The framework sees:
#   param 1: type=Approval     → look up Approval in deps → found!
#   param 2: type=Environment  → look up Environment in deps → found!
# Calls: Shell(runtime.approval, runtime.environment)
```

### Why Dependency Injection?

- **Loose coupling** --- Tools don't import or create their own dependencies
- **Testability** --- You can inject mocks for testing
- **No global state** --- Each agent instance can have different deps (important for subagents)

## Step 4: The KimiToolset Registry

Once loaded, tools are stored in the `KimiToolset` (in `src/kimi_cli/soul/toolset.py`):

```python
class KimiToolset:
    def __init__(self):
        self._tool_dict: dict[str, ToolType] = {}  # name → tool instance

    def add(self, tool: ToolType):
        self._tool_dict[tool.name] = tool

    @property
    def tools(self) -> list[Tool]:
        """JSON schema definitions for all tools (sent to the LLM)."""
        return [tool.base for tool in self._tool_dict.values()]

    def handle(self, tool_call: ToolCall) -> HandleResult:
        """Dispatch a tool call to the right tool."""
        if tool_call.function.name not in self._tool_dict:
            return ToolResult(return_value=ToolNotFoundError(...))

        tool = self._tool_dict[tool_call.function.name]
        arguments = json.loads(tool_call.function.arguments or "{}")

        async def _call():
            return ToolResult(return_value=await tool.call(arguments))

        return asyncio.create_task(_call())
```

### Tool Dispatch Flow

```
LLM returns: {"name": "Shell", "arguments": "{\"command\": \"ls\"}"}
    │
    ▼
KimiToolset.handle(tool_call)
    │
    ├── Look up "Shell" in _tool_dict → found!
    ├── Parse arguments JSON → {"command": "ls"}
    └── Create async task → tool.call({"command": "ls"})
            │
            ▼
        Shell.__call__(Params(command="ls"))
            │
            ▼
        ToolResult(return_value=ToolOk(output="file1.py\nfile2.py"))
```

## MCP Tool Loading

In addition to built-in tools, `KimiToolset` can load tools from MCP servers (see [Glossary: MCP](../GLOSSARY.md)):

```python
async def load_mcp_tools(self, mcp_configs, runtime, in_background=True):
    for server_name, server_config in mcp_configs:
        client = fastmcp.Client(config)
        # Connect to MCP server
        async with client as connected:
            for tool in await connected.list_tools():
                # Wrap as MCPTool and add to toolset
                self.add(MCPTool(server_name, tool, client, runtime=runtime))
```

MCP tools use the same `handle()` dispatch as built-in tools, so the LLM doesn't know (or care) whether a tool is built-in or from an MCP server.

## Why This Matters for Building Your Own

The tool loading system demonstrates several good patterns:

1. **String-based registration** --- Tools are referenced by importable paths, not hardcoded
2. **Dependency injection** --- Tools receive what they need without tight coupling
3. **Uniform dispatch** --- One `handle()` method for all tools, regardless of source
4. **Dynamic loading** --- New tools can be added by editing config, not code

For a simpler implementation, you could start with a plain dictionary:
```python
tools = {"read_file": ReadFileTool(), "shell": ShellTool()}
```
And evolve toward importlib-based loading as your tool count grows.

---

**Next:** [03_tool_execution_flow.md](./03_tool_execution_flow.md) --- What happens when a tool is actually called
