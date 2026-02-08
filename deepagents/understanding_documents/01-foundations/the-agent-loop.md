# The Agent Loop

> Prerequisite: [What Is an Agentic CLI?](what-is-an-agentic-cli.md)
>
> Next: [Tool Calling and Function Calling](tool-calling-and-function-calling.md)

---

## The Fundamental Loop

Every agentic system, regardless of how it is built, runs the same fundamental
loop. This is the single most important concept in this entire documentation.
If you understand this loop, you understand the skeleton of every agent.

```
                    +---------------------------+
                    |   1. User sends a message |
                    +------------+--------------+
                                 |
                                 v
                    +---------------------------+
                    | 2. Build the prompt:      |
                    |    System Prompt           |
                    |    + Conversation History  |
                    |    + Tool Definitions      |
                    +------------+--------------+
                                 |
                                 v
              +------------------+------------------+
              |     3. Send to LLM, get response    |
              +------------------+------------------+
                                 |
                    +------------+------------+
                    |                         |
                    v                         v
        +-----------------+       +-------------------+
        | 4a. Response    |       | 4b. Response      |
        | has TOOL CALLS  |       | is TEXT ONLY      |
        +--------+--------+       +--------+----------+
                 |                          |
                 v                          v
        +-----------------+       +-------------------+
        | 5. Execute each |       | 6. Display to     |
        |    tool call    |       |    user. DONE.    |
        +--------+--------+       +-------------------+
                 |
                 v
        +-----------------+
        | 7. Add tool     |
        |    results to   |
        |    conversation |
        +--------+--------+
                 |
                 +-----------> Go back to step 3
```

Let's walk through each step:

### Step 1: User Input

The user types a message like "find and fix the bug in auth.py". This becomes
a `HumanMessage` in the conversation history.

### Step 2: Build the Prompt

The system assembles everything the LLM needs to see:
- **System prompt**: Base instructions ("you have access to tools...") plus
  middleware injections (filesystem instructions, memory, skills, sub-agent
  instructions).
- **Conversation history**: All previous messages (user messages, assistant
  messages, tool calls, tool results).
- **Tool definitions**: JSON schemas describing each available tool (name,
  description, parameters).

### Step 3: Send to LLM

The assembled prompt is sent to the LLM (e.g., Claude Sonnet 4.5). The LLM
processes everything and generates a response.

### Step 4: Check the Response

The response falls into one of two categories:

- **4a. Tool calls**: The LLM decided it needs to take action. The response
  contains structured JSON objects specifying which tool to call and with what
  arguments. For example: `{"tool": "read_file", "args": {"file_path": "/auth.py"}}`.

- **4b. Text only**: The LLM decided it has enough information to respond
  directly. The response is plain text shown to the user.

### Step 5: Execute Tools

If the response contains tool calls, each one is executed. In Deep Agents,
this means calling the actual Python function behind each tool (reading a file,
running a shell command, searching with grep, etc.).

### Step 6: Display Result

If the response was text only, it is displayed to the user and the loop ends
(for this turn).

### Step 7: Feed Results Back

Tool execution results are added to the conversation as `ToolMessage` objects.
Then the loop goes back to Step 3: the LLM sees the results and decides what
to do next. It might call more tools, or it might finally respond with text.

---

## A Concrete Example

Imagine the user says: "What does the main function in graph.py do?"

```
Turn 1:
  User: "What does the main function in graph.py do?"
  LLM thinks: I need to read graph.py first.
  LLM responds with tool_call: read_file(file_path="/graph.py")

  [execute read_file, get file contents]

Turn 2:
  LLM sees: [file contents of graph.py]
  LLM thinks: Now I can answer the question.
  LLM responds with text: "The main function create_deep_agent() creates
  a configured agent with middleware, tools, and a model..."

  [display to user, done]
```

The loop ran twice. In more complex tasks, it might run dozens or hundreds of
times.

---

## Why Recursion Limits Matter

Because the LLM decides at each step whether to continue (by calling tools) or
stop (by returning text), there is a risk of **infinite loops**. An LLM might
get confused and keep calling tools forever, or get stuck in a cycle.

To prevent this, every agent has a **recursion limit** -- a maximum number of
times the loop can iterate before being forcibly stopped.

Deep Agents sets this limit to **1000**:

```python
# From libs/deepagents/deepagents/graph.py, line 283
return create_agent(
    model,
    system_prompt=final_system_prompt,
    tools=tools,
    middleware=deepagent_middleware,
    # ... other args ...
).with_config({"recursion_limit": 1000})
```

Why 1000? It is high enough to handle complex multi-step tasks (a thorough
code refactoring might involve reading dozens of files, making many edits, and
running tests), but low enough to prevent truly runaway behavior. Each
iteration involves an LLM call, which costs time and money, so 1000 provides
a generous but not unlimited budget.

---

## What "Agentic" Really Means

The word "agentic" is sometimes overused, so let's be precise about what it
means in this context:

**The LLM decides WHICH tools to call and WHEN.**

This is the crucial distinction from traditional programming:

```
Traditional:
    if file_exists("auth.py"):      # Developer wrote this logic
        content = read("auth.py")
        bugs = find_bugs(content)   # Developer wrote this function
        fix_bugs(bugs)              # Developer wrote this function

Agentic:
    LLM("fix the bug in auth.py")
    # LLM decides:
    #   1. First, I should read the file  -> calls read_file
    #   2. I see a null check issue on line 42 -> calls edit_file
    #   3. Let me verify the fix works -> calls execute("pytest")
    #   4. Tests pass, I'll report back -> returns text
```

In the traditional approach, the developer must anticipate every step. In the
agentic approach, the LLM figures out the steps dynamically based on what it
sees. This is why agents can handle novel situations that no one explicitly
programmed for.

---

## How Deep Agents Implements the Loop

Deep Agents does not implement the agent loop from scratch. It uses
**LangGraph**, a state machine runtime built on top of LangChain.

### The `create_agent()` Function

LangGraph provides `create_agent()`, which creates a compiled state graph with
the agent loop already wired up:

```python
from langchain.agents import create_agent

graph = create_agent(
    model,
    system_prompt="...",
    tools=[...],
    middleware=[...],
)
```

Under the hood, this creates a graph with:
- An **agent node** that calls the LLM
- A **tool node** that executes tool calls
- **Conditional edges** that route to tools or to the end based on the response

### The `CompiledStateGraph`

The result of `create_agent()` is a `CompiledStateGraph` -- LangGraph's
compiled, optimized representation of a state machine. It can be invoked
in two ways:

1. **`invoke()`** -- Runs the full loop synchronously and returns the final state:
   ```python
   result = graph.invoke({"messages": [HumanMessage("fix the bug")]})
   ```

2. **`astream()`** -- Streams events as the loop runs (used by the CLI for
   real-time output):
   ```python
   async for event in graph.astream({"messages": [HumanMessage("fix the bug")]}):
       # Process each event as it happens (tool calls, text chunks, etc.)
   ```

### The `create_deep_agent()` Wrapper

Deep Agents wraps `create_agent()` with `create_deep_agent()` (defined in
`libs/deepagents/deepagents/graph.py`). This wrapper adds:

1. **Default model**: Claude Sonnet 4.5 with 20k max output tokens
2. **Middleware stack**: TodoList, Memory, Skills, Filesystem, SubAgents,
   Summarization, Prompt Caching, and Patch Tool Calls middleware
3. **System prompt construction**: Base prompt + user prompt + middleware injections
4. **Recursion limit**: 1000
5. **Backend configuration**: Defaults to `StateBackend` if none provided

```python
# Simplified view of create_deep_agent()
def create_deep_agent(model=None, tools=None, ...):
    if model is None:
        model = get_default_model()  # Claude Sonnet 4.5

    # Build middleware stack
    middleware = [
        TodoListMiddleware(),
        MemoryMiddleware(...),
        SkillsMiddleware(...),
        FilesystemMiddleware(...),
        SubAgentMiddleware(...),
        SummarizationMiddleware(...),
        AnthropicPromptCachingMiddleware(...),
        PatchToolCallsMiddleware(),
        # ... user middleware ...
        HumanInTheLoopMiddleware(...),  # if configured
    ]

    return create_agent(
        model,
        system_prompt=BASE_AGENT_PROMPT,
        tools=tools,
        middleware=middleware,
    ).with_config({"recursion_limit": 1000})
```

---

## The Loop in Practice

Here is what a real interaction looks like at the message level:

```
Messages array at each step:

Step 1: [
  SystemMessage("In order to complete the objective..."),
  HumanMessage("fix the null check in auth.py")
]

Step 2 (LLM responds): [
  SystemMessage("..."),
  HumanMessage("fix the null check in auth.py"),
  AIMessage(tool_calls=[{name: "read_file", args: {file_path: "/auth.py"}}])
]

Step 3 (tool executed): [
  SystemMessage("..."),
  HumanMessage("fix the null check in auth.py"),
  AIMessage(tool_calls=[{name: "read_file", args: {file_path: "/auth.py"}}]),
  ToolMessage("     1  def authenticate(user):\n     2    if user.token:\n...")
]

Step 4 (LLM responds again): [
  ... all previous messages ...,
  AIMessage(tool_calls=[{name: "edit_file", args: {
    file_path: "/auth.py",
    old_string: "if user.token:",
    new_string: "if user.token is not None:"
  }}])
]

Step 5 (tool executed): [
  ... all previous messages ...,
  ToolMessage("Successfully replaced 1 instance(s)")
]

Step 6 (LLM responds with text): [
  ... all previous messages ...,
  AIMessage("Fixed the null check on line 2. Changed `if user.token:` to
            `if user.token is not None:` to properly handle falsy values.")
]
```

Each iteration adds messages to the growing conversation. The LLM sees the
*entire* history each time (until summarization kicks in at 85% of the context
window -- more on that in [System Prompts and Why They Matter](system-prompts-and-why-they-matter.md)).

---

## Summary

1. The agent loop is: **Prompt LLM -> Check response -> If tools, execute and loop -> If text, display and stop**
2. The LLM decides what to do at each step -- this is what makes it "agentic"
3. A recursion limit (1000 in Deep Agents) prevents infinite loops
4. Deep Agents implements the loop via LangGraph's `create_agent()`, which returns a `CompiledStateGraph`
5. `create_deep_agent()` wraps this with Deep Agents' specific middleware, model, and configuration

---

> Next: [Tool Calling and Function Calling](tool-calling-and-function-calling.md) -- How LLMs tell us what tools to call.
