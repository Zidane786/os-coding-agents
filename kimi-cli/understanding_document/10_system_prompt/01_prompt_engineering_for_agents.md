# Prompt Engineering for Agents

> **What is this?** How the system prompt is designed, what template variables it uses, and the key design choices that make the agent effective.

---

## What Is the System Prompt?

The system prompt is a long set of instructions sent to the LLM with every API call. It defines the agent's identity, behavior, and constraints. Think of it as the "constitution" that governs how the agent acts.

**Source:** `src/kimi_cli/prompts/init.md` (template), `src/kimi_cli/agents/` (agent specs)

## Template Variables

The system prompt is a Jinja2 template (see [Glossary](../GLOSSARY.md)) with variables that are filled in at runtime:

| Variable | Example Value | Purpose |
|----------|--------------|---------|
| `${KIMI_NOW}` | `2024-03-15T10:30:00+08:00` | Current datetime |
| `${KIMI_WORK_DIR}` | `/Users/dev/myproject` | Working directory path |
| `${KIMI_WORK_DIR_LS}` | `README.md\nsrc/\ntests/\n...` | Directory listing |
| `${KIMI_AGENTS_MD}` | Contents of `AGENTS.md` | Project-specific instructions |
| `${KIMI_SKILLS}` | List of available skills | Available slash commands |

### How Variables Are Substituted

```python
# In src/kimi_cli/soul/agent.py → _load_system_prompt()
env = JinjaEnvironment(
    variable_start_string="${",   # Use ${...} instead of Jinja's default {{...}}
    variable_end_string="}",
    undefined=StrictUndefined,    # Error if a variable is missing
)
template = env.from_string(system_prompt)
return template.render(asdict(builtin_args), **args)
```

Using `${}` syntax (instead of `{{}}`) avoids conflicts with JSON and code examples in the prompt.

## Prompt Structure

The system prompt is organized into clear sections:

### 1. Identity
Tells the LLM who it is and what it does:
- "You are a coding assistant..."
- Defines the role and primary capabilities

### 2. Tool Usage Rules
Critical instructions for how to use tools:
- **Call tools in parallel** when possible (speeds up multi-file operations)
- **Don't explain before acting** --- just do it
- **Read before writing** --- always read a file before editing it
- **Prefer editing over rewriting** --- use StrReplaceFile for changes

### 3. Language Matching
Respond in the same language the user uses. If they write in Chinese, respond in Chinese.

### 4. Coding Guidelines
How to write and modify code:
- **Understand first** --- Read the codebase before making changes
- **Minimal changes** --- Only change what's needed
- **Follow existing style** --- Match the codebase's patterns and conventions
- **Don't add unnecessary code** --- No extra comments, no unused imports

### 5. Safety Guidelines
Critical constraints:
- "You are NOT in a sandbox --- actions affect the user's real system"
- Don't run destructive commands without permission
- Don't modify git history unless asked
- Be careful with file operations outside the working directory

### 6. Working Environment
Dynamic context about the current session:
- Current date/time
- Operating system
- Working directory path and contents
- Directory listing

### 7. Project Information
If an `AGENTS.md` file exists in the working directory, its contents are included. This lets projects provide agent-specific instructions like:
- Preferred coding patterns
- Test running commands
- Deployment instructions
- Things to avoid

### 8. Available Skills
Lists all discovered skills and their descriptions, so the LLM knows it can suggest them to the user.

## Key Design Choices

### 1. AGENTS.md Is Separate from README

The `AGENTS.md` file provides agent-specific instructions without cluttering the project README. It might say:
- "Use pytest for testing"
- "The database migrations are in `db/migrations/`"
- "Always run `make lint` after editing Python files"

### 2. "Minimal Changes" Is Heavily Emphasized

Multiple sections reinforce: only change what's necessary. This prevents the LLM from:
- Reformatting code it didn't need to touch
- Adding "helpful" comments everywhere
- Refactoring beyond the scope of the request

### 3. Safety Warnings Are Explicit

The prompt explicitly states the agent is not sandboxed. This makes the LLM more cautious with:
- Shell commands (prefers `ls` over `rm`)
- File operations (reads before writing)
- Git operations (won't push unless asked)

### 4. Tool Descriptions Are Part of the Prompt

While tool JSON schemas are sent separately, the system prompt contains additional guidance about tool usage that the schemas alone can't express:
- When to use Glob vs Grep
- When to use StrReplaceFile vs WriteFile
- How to handle large files (use line ranges)

## Agent Spec Inheritance

Agent specifications can inherit from parent specs:

```yaml
# agents/default/agent.yaml (parent)
name: kimi
system_prompt: prompts/init.md
tools:
  - "kimi_cli.tools.file:ReadFile"
  - "kimi_cli.tools.shell:Shell"
  # ...

# agents/specialized/agent.yaml (child)
extend: "default"
system_prompt_args:
  ROLE_ADDITIONAL: "You specialize in Python debugging."
exclude_tools:
  - "kimi_cli.tools.web:SearchWeb"
```

The child inherits all tools and settings, can add/remove tools, and can inject additional prompt variables.

## Why This Matters for Building Your Own

The system prompt is one of the most important things to get right:

1. **Be explicit about capabilities** --- Tell the LLM exactly what tools are available and when to use them
2. **Set boundaries** --- Clearly state what the agent should NOT do
3. **Include dynamic context** --- Working directory, datetime, and project-specific info make responses relevant
4. **Iterate constantly** --- The system prompt is your primary lever for improving agent behavior
5. **Support project customization** --- An `AGENTS.md` equivalent lets each project tailor the agent

---

**Next:** [../11_shell_and_search/01_shell_command_execution.md](../11_shell_and_search/01_shell_command_execution.md) --- How shell commands are executed safely
