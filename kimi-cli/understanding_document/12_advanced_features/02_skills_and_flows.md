# Skills and Flows

> **What is this?** How slash commands work, the SKILL.md format for custom commands, and how FlowRunner executes graph-based multi-step workflows.

---

## What Are Skills?

Skills are custom slash commands that users can create. Instead of typing a long prompt, you type `/skill:commit` and the skill's instructions are sent to the agent.

**Source:** `src/kimi_cli/skill/`, `src/kimi_cli/soul/kimisoul.py`

## Skill Discovery

Skills are discovered from multiple locations (first match wins per level):

| Level | Example Locations |
|-------|-------------------|
| **User-level** | `~/.config/agents/skills/`, `~/.agents/skills/`, `~/.kimi/skills/` |
| **Project-level** | `./.agents/skills/`, `./.kimi/skills/` |
| **Built-in** | `src/kimi_cli/skills/` |

Each skill is a directory containing a `SKILL.md` file.

## The SKILL.md Format

```markdown
---
name: commit
description: Create a git commit with a meaningful message
type: standard
---

Review all staged and unstaged changes using `git diff` and `git status`.
Then create a git commit with a descriptive message that summarizes the changes.
Follow conventional commit format (feat:, fix:, chore:, etc.).
```

The YAML frontmatter defines:
- **name** --- The slash command name (used as `/skill:commit`)
- **description** --- Shown in autocomplete
- **type** --- `standard` (single prompt) or `flow` (multi-step workflow)

## Standard Skills

A standard skill simply feeds its markdown content as a user message to the agent:

```python
# Simplified from soul/kimisoul.py
async def _run_skill(soul, args, *, _skill):
    skill_text = await read_skill_text(_skill)
    extra = args.strip()
    if extra:
        skill_text = f"{skill_text}\n\nUser request:\n{extra}"
    await soul._turn(Message(role="user", content=skill_text))
```

The user can append additional context: `/skill:commit fix the typo` adds "fix the typo" to the skill's prompt.

## Flow Skills

Flow skills define multi-step workflows using flowcharts. The `type: flow` skill contains a Mermaid or D2 diagram:

```markdown
---
name: review
description: Code review workflow
type: flow
---

```mermaid
graph TD
    BEGIN --> analyze["Analyze all changed files and identify issues"]
    analyze --> decide{"Are there critical issues?"}
    decide -->|CRITICAL| fix["Fix the critical issues"]
    decide -->|MINOR| report["Report minor suggestions"]
    fix --> END
    report --> END
```​
```

### Flow Node Types

| Node Type | Shape | Behavior |
|-----------|-------|----------|
| **begin** | `BEGIN` | Entry point |
| **end** | `END` | Exit point |
| **task** | Rectangle `[...]` | Run the agent with this label as the prompt |
| **decision** | Diamond `{...}` | Agent picks from labeled edges using `<choice>` tags |

### FlowRunner

**Source:** `src/kimi_cli/soul/kimisoul.py` --- `FlowRunner`

The FlowRunner traverses the flow graph:

```python
class FlowRunner:
    async def run(self, soul, args):
        current_id = self._flow.begin_id
        while True:
            node = self._flow.nodes[current_id]

            if node.kind == "end":
                return  # Done

            if node.kind == "begin":
                current_id = edges[0].dst  # Follow first edge
                continue

            # Execute the node (task or decision)
            next_id, steps = await self._execute_flow_node(soul, node, edges)
            current_id = next_id
```

For **task** nodes: the label becomes the user prompt, the agent runs a full turn.
For **decision** nodes: the label + options become the prompt, the agent responds with `<choice>OPTION</choice>`.

## The Ralph Loop

The Ralph loop is a special flow that repeats until the agent says it's done:

```
BEGIN → Execute Task → "Are you done?" → CONTINUE (loop) or STOP (end)
```

Activated by `--max-ralph-iterations`:
```bash
kimi --max-ralph-iterations 5 -p "Implement the feature"
```

The agent runs, then is asked if it's complete. If it says CONTINUE, it runs again with the same prompt. If it says STOP, the loop ends.

```python
@staticmethod
def ralph_loop(user_message, max_ralph_iterations):
    # Create a synthetic flow graph:
    # BEGIN → R1 (task: original prompt) → R2 (decision: CONTINUE or STOP) → END
    nodes = {
        "BEGIN": FlowNode(kind="begin"),
        "R1": FlowNode(kind="task", label=prompt_content),
        "R2": FlowNode(kind="decision", label="Are you done?"),
        "END": FlowNode(kind="end"),
    }
    # R2 loops back to itself on CONTINUE, goes to END on STOP
```

## Slash Command Registration

Skills are registered as slash commands during `KimiSoul.__init__()`:

```python
def _build_slash_commands(self):
    commands = list(soul_slash_registry.list_commands())  # Built-in commands

    for skill in self._runtime.skills.values():
        if skill.type in ("standard", "flow"):
            commands.append(SlashCommand(
                name=f"skill:{skill.name}",
                func=self._make_skill_runner(skill),
                description=skill.description,
            ))

    # Flow skills also get "flow:" prefix commands
    for skill in self._runtime.skills.values():
        if skill.type == "flow" and skill.flow:
            runner = FlowRunner(skill.flow, name=skill.name)
            commands.append(SlashCommand(
                name=f"flow:{skill.name}",
                func=runner.run,
            ))
```

## Why This Matters for Building Your Own

Skills are an excellent extensibility mechanism:

1. **Start with built-in slash commands** --- `/help`, `/clear`, `/compact`
2. **Add user-defined skills** --- Let users create SKILL.md files
3. **Consider flows** --- For complex multi-step processes (CI, deployment, review)
4. **The Ralph loop** --- An easy way to add "keep going until done" behavior

---

**Next:** [03_web_search_and_fetch.md](./03_web_search_and_fetch.md) --- How the agent searches the web and reads pages
