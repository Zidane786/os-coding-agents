# Tool Execution Flow

> **What is this?** The complete journey of a tool call from when the LLM requests it to when the result is added to the conversation history.

---

## The Complete Flow

```
LLM generates tool call
        │
        ▼
1. kosong.step() detects complete tool call
        │
        ▼
2. KimiToolset.handle(tool_call) is called
        │
        ├── Look up tool name in _tool_dict
        ├── Parse JSON arguments string
        └── Create asyncio task for execution
                │
                ▼
3. tool.call(arguments)
        │
        ├── Pydantic validates arguments → Params model
        └── tool.__call__(params) runs
                │
                ├── May request approval (see step 4)
                ├── Executes actual work (read file, run command, etc.)
                └── Returns ToolReturnValue
                        │
                        ▼
4. If approval needed:
        ├── tool calls self._approval.request(...)
        ├── Creates an asyncio.Future
        ├── Queues the request
        ├── _pipe_approval_to_wire() sends ApprovalRequest to Wire
        ├── UI shows dialog, user responds
        ├── Wire sends response back
        ├── Future resolves (True=approved, False=rejected)
        └── Tool proceeds or returns ToolRejectedError
                │
                ▼
5. ToolResult is created
        │
        ▼
6. on_tool_result callback fires → wire_send(ToolResult)
        │
        ▼
7. StepResult.tool_results() awaits all futures
        │
        ▼
8. _grow_context() appends to conversation history:
        ├── Assistant message (with tool calls)
        └── Tool result messages (one per tool call)
```

## Step-by-Step Detail

### 1. Detection in Stream

During streaming, `kosong.generate()` assembles tool calls from partial chunks. When a tool call is complete (all arguments received), it fires the `on_tool_call` callback:

```python
# In kosong.step()
async def on_tool_call(tool_call: ToolCall):
    tool_calls.append(tool_call)
    result = toolset.handle(tool_call)  # starts execution immediately
```

### 2. Dispatch via handle()

```python
# In src/kimi_cli/soul/toolset.py
def handle(self, tool_call: ToolCall) -> HandleResult:
    # Set context variable so tools can access the tool call info
    token = current_tool_call.set(tool_call)
    try:
        # Find the tool
        if tool_call.function.name not in self._tool_dict:
            return ToolResult(return_value=ToolNotFoundError(tool_call.function.name))

        tool = self._tool_dict[tool_call.function.name]

        # Parse the arguments JSON
        arguments = json.loads(tool_call.function.arguments or "{}")

        # Create an async task (tool runs in background)
        async def _call():
            try:
                ret = await tool.call(arguments)
                return ToolResult(tool_call_id=tool_call.id, return_value=ret)
            except Exception as e:
                return ToolResult(tool_call_id=tool_call.id, return_value=ToolRuntimeError(str(e)))

        return asyncio.create_task(_call())
    finally:
        current_tool_call.reset(token)
```

Key detail: `handle()` returns an `asyncio.Task`, not a result. The tool starts executing immediately and runs concurrently with any other tool calls in the same response.

### 3. Argument Validation

`tool.call(arguments)` validates the raw dictionary against the Pydantic model:

```python
# Inside CallableTool2.call()
async def call(self, arguments: dict) -> ToolReturnValue:
    params = self.params.model_validate(arguments)  # Pydantic validation
    return await self.__call__(params)               # Call the tool implementation
```

If validation fails (missing required field, wrong type), a `ToolParseError` is returned.

### 4. Approval (If Needed)

Most tools that modify the system request approval:

```python
# Inside a tool's __call__()
if not await self._approval.request(
    self.name,        # who's asking (e.g., "Shell")
    "run command",    # action name (for auto-approve tracking)
    f"Run: {command}",  # description shown to user
    display=[ShellDisplayBlock(command=command)],  # rich display info
):
    return ToolRejectedError()
```

This creates a chain: Tool → Approval queue → Soul pipes to Wire → UI shows dialog → User responds → Future resolves → Tool continues or stops.

### 5. Result Types

```python
# Success with output
return ToolOk(output="file1.py\nfile2.py\n")

# Success with output and display blocks (rich rendering)
return ToolReturnValue(
    is_error=False,
    output="",
    message="File edited successfully.",
    display=diff_blocks,
)

# Error
return ToolError(
    message="File not found: /path/to/file",
    brief="File not found",  # short version for inline display
)

# Rejected by user
return ToolRejectedError()
```

### 6-7. Result Collection

After `generate()` completes, `kosong.step()` returns a `StepResult` with futures for all tool results:

```python
# In _step()
results = await result.tool_results()  # Awaits all tool futures
```

If multiple tools were called, they execute in parallel. `tool_results()` waits for all of them in order.

### 8. Context Growth

```python
# In _grow_context()
async def _grow_context(self, result: StepResult, tool_results: list[ToolResult]):
    # 1. Append the assistant's message (text + tool calls)
    await self._context.append_message(result.message)

    # 2. Append each tool result as a "tool" role message
    tool_messages = [tool_result_to_message(tr) for tr in tool_results]
    await self._context.append_message(tool_messages)
```

After this, the history contains:
```
[user]: "Fix the bug in auth.py"
[assistant]: (text + tool call: ReadFile(path="auth.py"))
[tool]: (file contents)
[assistant]: (text + tool call: StrReplaceFile(...))
[tool]: "File edited successfully."
[assistant]: "I've fixed the bug by..."
```

## Parallel Tool Execution

When the LLM makes multiple tool calls in one response, they all start executing immediately:

```
LLM response contains: ReadFile(a.py), ReadFile(b.py), Glob("*.test.py")
                              │              │                │
                              ▼              ▼                ▼
                        asyncio.Task   asyncio.Task    asyncio.Task
                              │              │                │
                              └──────────────┼────────────────┘
                                             │
                                    tool_results() waits for all
```

This parallelism significantly speeds up multi-file operations.

## Why This Matters for Building Your Own

The tool execution flow has several important design decisions:

1. **Async by default** --- All tools are async, enabling parallel execution
2. **Immediate dispatch** --- Tools start as soon as detected, not after the full response
3. **Context variable tracking** --- `current_tool_call` lets approval know which tool is asking
4. **Error isolation** --- One tool failing doesn't crash others (errors are returned, not raised)

---

**Next:** [04_all_builtin_tools.md](./04_all_builtin_tools.md) --- Every built-in tool explained
