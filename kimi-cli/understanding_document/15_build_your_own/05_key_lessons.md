# Key Lessons

> **What is this?** Six important lessons learned from studying the Kimi CLI codebase, applicable to anyone building their own agentic coding tool.

---

## Lesson 1: The Wire Pattern Separates Agent from UI

**The insight:** The Soul (agent logic) and the UI (display) communicate through an event bus (the Wire), not through direct function calls.

**Why it matters:** This single architectural decision enables:
- Terminal UI, web UI, and IDE integration from the same agent core
- File-based event logging for debugging and replay
- Testing the agent without a UI
- Adding new UIs without changing agent code

**The trade-off:** More complexity upfront. For a terminal-only tool, direct calls are simpler.

**When to adopt:** When you need more than one frontend, or when you want event logging for debugging.

## Lesson 2: Tool Definitions ARE the Agent's Capabilities

**The insight:** An agent can only do what its tools allow. The tool definitions sent to the LLM are the complete description of the agent's abilities.

**Why it matters:**
- Better tool descriptions → better agent behavior
- Better parameter schemas → fewer argument errors
- More tools → more capable agent
- Wrong tools → confused agent

**Practical tip:** Invest time in writing excellent tool descriptions. Include examples, constraints, and "when to use this vs. that" guidance. The description is the most important part of a tool --- it's what the LLM reads to decide when and how to use it.

## Lesson 3: Approval Is Not Optional

**The insight:** Any agent that can modify files or run commands MUST have an approval system. Even during development.

**Why it matters:** LLMs make mistakes. They'll occasionally:
- Delete the wrong file
- Run a command with unintended side effects
- Edit a file they shouldn't touch
- Execute a long-running command that hangs

Without approval, these mistakes happen silently and immediately.

**Practical tip:** Implement approval early (Priority 4, not Priority 8). A simple "y/n" prompt before dangerous actions prevents disasters.

## Lesson 4: String Replacement > Line-Based Editing

**The insight:** Kimi CLI (and Claude Code, and other successful agentic tools) use string replacement for file editing, not line-number-based patching.

**Why it matters:**
- LLMs frequently get line numbers wrong (off-by-one, shifted by previous edits)
- String replacement is anchored by the content itself, not by position
- The "find this, replace with that" mental model is intuitive
- It works regardless of how many edits have happened before

**The pattern:**
```python
content = file.read()
content = content.replace(old_string, new_string, 1)  # Replace first occurrence
file.write(content)
```

## Lesson 5: Context Management Is Essential, Not Optional

**The insight:** Without context management, any non-trivial conversation will exceed the context window and crash.

**Why it matters:**
- A typical coding session involves 10-30+ tool calls
- Each file read adds 500-2000 tokens
- Each tool result adds 100-1000 tokens
- After 15-20 steps, you're approaching 128K token limits

**The approach Kimi uses:**
1. Track token count after each LLM call
2. When approaching the limit, summarize older messages
3. Keep recent messages verbatim (they have the current context)
4. The LLM does the summarization (it knows what's important)

**Simpler alternative:** Drop the oldest messages (sliding window). Loses context but is trivial to implement.

## Lesson 6: Agent Specs Should Be Declarative

**The insight:** Kimi defines agents in YAML files (agent specs), not in Python code. The spec declares the system prompt, tools, and subagents.

**Why it matters:**
- **Non-developers can customize agents** --- Edit a YAML file, not Python
- **Inheritance** --- Create specialized agents that extend a base
- **Runtime flexibility** --- Switch agent configs without restarting
- **Separation of concerns** --- Agent identity vs. agent implementation

**The pattern:**
```yaml
name: my-agent
system_prompt: prompts/system.md
tools:
  - "my_tools.file:ReadFile"
  - "my_tools.shell:Shell"
subagents:
  researcher:
    path: agents/researcher/agent.yaml
```

**When to adopt:** When you have more than one agent configuration or want users to customize the agent.

---

## Bonus: Skills You'll Need

Building an agentic CLI well requires knowledge across several areas:

| Skill | Why |
|-------|-----|
| **Python async** | The agent loop, tool execution, and UI are all concurrent |
| **LLM APIs** | Understanding function calling, streaming, token counting |
| **Terminal rendering** | Rich library for markdown, diffs, spinners |
| **JSON Schema** | How tool parameters are described to the LLM |
| **Process management** | Subprocess execution for shell tools |
| **File I/O** | Reading, writing, diffing, path safety |
| **Pydantic** | Data validation and JSON schema generation |

---

## Final Thought

The most important lesson from this codebase is that agentic CLIs are fundamentally simple at their core: **call LLM, execute tools, repeat**. Everything else --- streaming, approval, sessions, subagents, compaction, flows --- is progressive enhancement built on that foundation.

Start with the [minimum viable agent](./01_minimum_viable_agent.md). Get it working. Then add features one at a time, in the order that matters most for your use case.

---

**Next:** [06_techstack_by_language.md](./06_techstack_by_language.md) --- Complete package comparison for Python, Go, and TypeScript

**Back to:** [../INDEX.md](../INDEX.md) --- Master navigation
