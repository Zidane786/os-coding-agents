# The Subagent System

> **What is this?** How the Task tool spawns child agents with isolated contexts, how the LaborMarket manages available subagents, and how subagent events flow back to the parent UI.

---

## Why Subagents?

Some tasks benefit from parallel work or isolation:
- **Research** --- "Investigate how authentication works" while the main agent continues
- **Specialization** --- A subagent with a different system prompt (e.g., focused on testing)
- **Context isolation** --- The subagent's file reads don't clutter the parent's context

**Source:** `src/kimi_cli/tools/multiagent/task.py`, `src/kimi_cli/soul/agent.py`

## The Task Tool

The LLM calls the Task tool to spawn a subagent:

```json
{
  "name": "Task",
  "arguments": {
    "description": "Investigate the authentication module",
    "prompt": "Read all files in src/auth/ and explain how authentication works.",
    "agent": "researcher"
  }
}
```

| Parameter | Description |
|-----------|-------------|
| `description` | Brief summary (shown in UI) |
| `prompt` | Detailed instructions for the subagent |
| `agent` | Which subagent to use (from LaborMarket) |

## How Subagents Work

```
Parent Agent (main context)
    │
    ├── Calls Task tool
    │
    ▼
Task tool creates:
    ├── New Context (empty context.jsonl)
    ├── New Runtime (copy of parent, with own DenwaRenji)
    ├── New KimiSoul
    │
    ▼
Subagent runs independently:
    ├── Receives the prompt as its user message
    ├── Runs its own agent loop
    ├── Has its own tool set (may differ from parent)
    ├── Shares approval state with parent
    │
    ▼
Returns summary to parent
    ├── The subagent's final text response
    ├── Becomes the Task tool's result
```

## Context Isolation

The key design: **subagents have NO access to the parent's context**. They start with an empty conversation history. This means:
- The subagent's file reads don't consume parent context space
- The subagent can explore freely without impacting the parent's token budget
- Only the final summary returns to the parent

## The LaborMarket

**Source:** `src/kimi_cli/soul/agent.py`

```python
class LaborMarket:
    def __init__(self):
        self.fixed_subagents: dict[str, Agent] = {}       # From agent spec YAML
        self.fixed_subagent_descs: dict[str, str] = {}
        self.dynamic_subagents: dict[str, Agent] = {}     # Created at runtime
```

### Fixed Subagents
Declared in the agent spec YAML and loaded at startup:

```yaml
subagents:
  researcher:
    path: agents/researcher/agent.yaml
    description: "Agent specialized in code research and analysis"
```

### Dynamic Subagents
Created at runtime by the LLM via the `CreateAgent` tool. The LLM can define a custom system prompt and tool set for a new subagent, which is then available via the Task tool.

## Runtime Copying

When creating a subagent, the parent's Runtime is copied:

```python
def copy_for_fixed_subagent(self) -> Runtime:
    return Runtime(
        config=self.config,          # shared
        llm=self.llm,               # shared (same LLM)
        session=self.session,        # shared (same session directory)
        denwa_renji=DenwaRenji(),   # NEW (own D-Mail handler)
        approval=self.approval.share(),  # shared state, own queue
        labor_market=LaborMarket(), # NEW (own subagent registry)
        # ...
    )
```

Key sharing rules:
- **Shared:** Config, LLM, session, OAuth, environment, skills
- **New:** DenwaRenji (own checkpoints), LaborMarket (own subagents)
- **Shared state, own queue:** Approval (YOLO and auto-approve carry over)

## SubagentEvent in the Wire

Subagent events are wrapped in `SubagentEvent` and sent to the parent's Wire:

```python
class SubagentEvent(BaseModel):
    task_tool_call_id: str  # Links to the parent's Task tool call
    event: Event            # The actual event from the subagent
```

This allows the UI to:
- Show subagent activity nested under the Task tool call
- Display subagent approval requests (they route to the parent's UI)
- Track progress of concurrent subagents

## Minimum Response Length

If the subagent's response is too short (< 200 characters), the Task tool re-runs it with a message asking for more detail. This prevents subagents from giving unhelpfully brief summaries.

## Why This Matters for Building Your Own

Subagents are a power feature, not a requirement:

1. **Start without subagents** --- A single agent handles most tasks
2. **Add when needed** --- Subagents shine for parallel research and specialization
3. **Isolate context** --- The main benefit is keeping the parent's context clean
4. **Share approval** --- Users shouldn't have to approve the same action type multiple times
5. **Consider simpler alternatives** --- Before building subagents, try a "focused mode" where the agent temporarily ignores irrelevant context

---

**Next:** [02_skills_and_flows.md](./02_skills_and_flows.md) --- Slash commands and graph-based workflows
