# Skills System

The skills system enables agents to discover and use specialized capabilities and
domain knowledge packaged as SKILL.md files. Skills follow a progressive disclosure
pattern: the agent sees only names and descriptions in its system prompt and reads
full instructions on demand.

**Source file:** `libs/deepagents/deepagents/middleware/skills.py`

## Overview

Skills are organized as directories in backend storage, each containing a `SKILL.md`
file with YAML frontmatter (metadata) and a markdown body (instructions). The
`SkillsMiddleware` discovers available skills, extracts their metadata, and injects
a summary into the system prompt. When the agent decides a skill is relevant, it
reads the full SKILL.md content using the `read_file` tool.

## SKILL.md Format

Each skill lives in a named directory containing at minimum a `SKILL.md` file:

```
/skills/user/web-research/
    SKILL.md          # Required: YAML frontmatter + markdown instructions
    helper.py         # Optional: supporting files
    config.json       # Optional: configuration
```

The SKILL.md file has two parts:

### YAML Frontmatter

Delimited by `---` markers at the top of the file:

```yaml
---
name: web-research
description: Structured approach to conducting thorough web research
license: MIT
compatibility: "Requires web_search and fetch_url tools"
metadata:
  author: team-name
  version: "1.0"
allowed-tools: web_search fetch_url read_file
---
```

### Markdown Body

The rest of the file contains full instructions, examples, and workflows:

```markdown
# Web Research Skill

## When to Use
- User asks you to research a topic
- You need to gather information from multiple sources

## Workflow
1. Formulate search queries
2. Execute searches
3. Read and analyze results
4. Synthesize findings

## Best Practices
- Always cite sources
- Cross-reference claims across multiple sources
...
```

## SkillMetadata TypedDict

Parsed skill metadata is represented by the `SkillMetadata` TypedDict at
**skills.py:129-151**:

```python
class SkillMetadata(TypedDict):
    name: str               # Skill identifier (max 64 chars, lowercase alphanumeric + hyphens)
    description: str        # What the skill does (max 1024 chars)
    path: str               # Backend path to the SKILL.md file
    license: str | None     # License name or reference
    compatibility: str | None  # Environment requirements (max 500 chars)
    metadata: dict[str, str]   # Arbitrary key-value pairs
    allowed_tools: list[str]   # Pre-approved tools (experimental)
```

## Name Validation Rules

The `_validate_skill_name()` function at **skills.py:168-194** enforces the
Agent Skills specification constraints:

| Rule | Constraint |
|------|-----------|
| Maximum length | 64 characters (`MAX_SKILL_NAME_LENGTH`) |
| Allowed characters | Lowercase alphanumeric and hyphens (`a-z`, `0-9`, `-`) |
| Hyphen rules | Cannot start or end with hyphen; no consecutive hyphens |
| Directory match | Name must match the parent directory name |
| Regex pattern | `^[a-z0-9]+(-[a-z0-9]+)*$` |

If validation fails, a warning is logged but loading continues for backwards
compatibility.

## Description Constraints

- Maximum length: 1024 characters (`MAX_SKILL_DESCRIPTION_LENGTH`).
- Descriptions exceeding the limit are truncated with a warning.

## Security Constraints

- Maximum SKILL.md file size: 10 MB (`MAX_SKILL_FILE_SIZE = 10 * 1024 * 1024`).
- Files exceeding this limit are skipped with a warning.

## Discovery Process

### The _list_skills Function

The `_list_skills(backend, source_path)` function at **skills.py:284-356** discovers
skills from a single backend source:

1. **List directory contents:** Calls `backend.ls_info(base_path)` to get all entries.

2. **Find skill directories:** Filters for entries where `is_dir` is `True`.

3. **Construct SKILL.md paths:** For each directory, constructs the expected path
   using `PurePosixPath`: `{skill_dir}/SKILL.md`.

4. **Batch download:** Calls `backend.download_files(paths_to_download)` to fetch
   all SKILL.md files in a single batch operation.

5. **Parse each file:** For each successfully downloaded file:
   - Decodes content from bytes to UTF-8.
   - Extracts the directory name using `PurePosixPath(skill_dir_path).name`.
   - Calls `_parse_skill_metadata()` to extract and validate frontmatter.
   - Appends valid metadata to the results list.

6. **Return:** A list of `SkillMetadata` dicts for all successfully parsed skills.

### The _parse_skill_metadata Function

The `_parse_skill_metadata()` function at **skills.py:197-281** handles frontmatter
extraction:

1. **Size check:** Rejects content larger than `MAX_SKILL_FILE_SIZE`.
2. **Frontmatter extraction:** Uses regex `^---\s*\n(.*?)\n---\s*\n` with `re.DOTALL`
   to find YAML between `---` delimiters.
3. **YAML parsing:** Uses `yaml.safe_load()` for secure parsing.
4. **Field validation:** Checks for required `name` and `description` fields.
5. **Name validation:** Calls `_validate_skill_name()` for spec compliance.
6. **Description truncation:** Truncates to 1024 chars if needed.
7. **Allowed tools parsing:** Splits the `allowed-tools` field on spaces.
8. **Returns:** `SkillMetadata` dict or `None` on failure.

## Source Priority (Last Wins)

Skills are loaded from multiple sources in order, with later sources overriding
earlier ones when skills share the same name. This enables layered configuration:

```python
sources = [
    "/skills/base/",       # System defaults (lowest priority)
    "/skills/user/",       # User customizations
    "/skills/project/",    # Project-specific (highest priority)
]
```

The implementation in `before_agent()` at **skills.py:591-624** uses a dict keyed
by skill name:

```python
all_skills: dict[str, SkillMetadata] = {}
for source_path in self.sources:
    source_skills = _list_skills(backend, source_path)
    for skill in source_skills:
        all_skills[skill["name"]] = skill  # Later entries overwrite earlier
```

## Progressive Disclosure Pattern

The skills system uses progressive disclosure to minimize prompt size:

1. **System prompt:** Shows only skill names, descriptions, and read paths.
2. **On demand:** The agent reads the full SKILL.md content when a task matches.
3. **Supporting files:** The agent accesses helper scripts using absolute paths.

This approach avoids loading all skill instructions into every prompt, which would
waste context window space on irrelevant skills.

## SKILLS_SYSTEM_PROMPT Template

The system prompt template is defined at **skills.py:434-473** and contains:

```
## Skills System

You have access to a skills library that provides specialized capabilities
and domain knowledge.

{skills_locations}

**Available Skills:**

{skills_list}

**How to Use Skills (Progressive Disclosure):**

Skills follow a **progressive disclosure** pattern - you see their name and
description above, but only read full instructions when needed:

1. **Recognize when a skill applies**: Check if the user's task matches
   a skill's description
2. **Read the skill's full instructions**: Use the path shown in the skill
   list above
3. **Follow the skill's instructions**: SKILL.md contains step-by-step
   workflows, best practices, and examples
4. **Access supporting files**: Skills may include helper scripts, configs,
   or reference docs - use absolute paths

**When to Use Skills:**
- User's request matches a skill's domain
- You need specialized knowledge or structured workflows
- A skill provides proven patterns for complex tasks

**Executing Skill Scripts:**
Skills may contain Python scripts or other executable files. Always use
absolute paths from the skill list.

**Example Workflow:**

User: "Can you research the latest developments in quantum computing?"

1. Check available skills -> See "web-research" skill with its path
2. Read the skill using the path shown
3. Follow the skill's research workflow (search -> organize -> synthesize)
4. Use any helper scripts with absolute paths
```

### Skills Locations Formatting

The `_format_skills_locations()` method at **skills.py:545-552** generates location
info with priority labels:

```
**User Skills**: `/skills/user/`
**Project Skills**: `/skills/project/` (higher priority)
```

The last source gets the "(higher priority)" suffix.

### Skills List Formatting

The `_format_skills_list()` method at **skills.py:554-567** generates the available
skills list:

```
- **web-research**: Structured approach to conducting thorough web research
  -> Allowed tools: web_search, fetch_url
  -> Read `/skills/user/web-research/SKILL.md` for full instructions
- **code-review**: Systematic code review with best practices
  -> Read `/skills/project/code-review/SKILL.md` for full instructions
```

If no skills are found, a placeholder message is shown with source paths where
skills can be created.

## State Management

Like memory, skills metadata is stored using `PrivateStateAttr`:

```python
class SkillsState(AgentState):
    skills_metadata: NotRequired[Annotated[list[SkillMetadata], PrivateStateAttr]]
```

**Source:** skills.py:154-158

The private annotation ensures skill metadata does not propagate to parent agents
or appear in public output state.

## Middleware Lifecycle

### before_agent (skills.py:591-624)

- Called once per agent invocation.
- Skips if `skills_metadata` already in state.
- Loads skills from all sources via `_list_skills()`.
- Returns `SkillsStateUpdate` with merged skills list.

### wrap_model_call / awrap_model_call (skills.py:661-693)

- Called on every model invocation within the agent loop.
- Delegates to `modify_request()` (skills.py:569-589).
- Formats skills metadata and injects into the system message.

## Async Support

Full async variants are provided:
- `abefore_agent()` at skills.py:626-659 -- uses `_alist_skills()`.
- `_alist_skills()` at skills.py:359-431 -- uses `await backend.als_info()` and
  `await backend.adownload_files()`.
- `awrap_model_call()` at skills.py:678-693.

## Integration with Deep Agents

In `graph.py`, skills are added to both the main agent and subagent middleware
stacks when the `skills` parameter is provided:

```python
if skills is not None:
    deepagent_middleware.append(SkillsMiddleware(backend=backend, sources=skills))
```

Subagents also receive skills middleware if configured:

```python
if skills is not None:
    gp_middleware.append(SkillsMiddleware(backend=backend, sources=skills))
```

## Integration with the CLI

In `libs/cli/deepagents_cli/agent.py`, the CLI discovers skills from two locations:

```python
if enable_skills:
    sources = [str(skills_dir)]         # ~/.deepagents/{agent}/skills/
    if project_skills_dir:
        sources.append(str(project_skills_dir))  # ./.deepagents/skills/

    agent_middleware.append(
        SkillsMiddleware(
            backend=FilesystemBackend(),
            sources=sources,
        )
    )
```

The CLI uses `FilesystemBackend` for skills since they reside on the local filesystem.

## Path Conventions

All paths use POSIX conventions (forward slashes) via `PurePosixPath` from the
Python standard library. This ensures consistent path handling across platforms.
Backends handle any platform-specific conversions as needed.
