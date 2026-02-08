# Level 11: Advanced Features

> Prerequisite: [Level 10: IDE Integration](10-level-10-ide-integration.md)
>
> This is the final level of the Build Your Own guide.

---

## Goal

Add the finishing touches that transform your agentic CLI from a prototype
into a production-quality tool. This level covers six advanced capabilities:
skills/plugins, persistent memory, multi-model support, cloud sandboxing,
evaluation, and prompt caching.

---

## 1. Skills / Plugins System

Skills are reusable instruction sets that teach your agent new workflows.
Think of them as plugins that expand what the agent knows how to do without
changing any code.

### SKILL.md Format

Each skill is a directory containing a `SKILL.md` file with YAML frontmatter
describing the skill, followed by markdown instructions:

```
/skills/user/web-research/
  +-- SKILL.md
  +-- search_template.md   (optional supporting file)
```

```markdown
---
name: web-research
description: Structured approach to conducting thorough web research
license: MIT
---

# Web Research Skill

## When to Use
- User asks you to research a topic
- User needs up-to-date information beyond your training data

## Steps
1. Break the research question into sub-queries
2. Search for each sub-query using the web_search tool
3. Cross-reference findings from multiple sources
4. Synthesize into a structured report with citations

## Output Format
Always include:
- Summary (2-3 sentences)
- Key findings (bulleted list)
- Sources (with URLs)
```

### Progressive Disclosure

Loading every skill into the system prompt would waste tokens. Instead,
use progressive disclosure:

1. **List mode**: Inject only skill names and descriptions into the system
   prompt (a few tokens each)
2. **Load on demand**: When the agent decides to use a skill, it calls a
   tool to load the full content

```python
# What the LLM sees in the system prompt (compact)
SKILL_LIST_PROMPT = """
Available skills (use the `load_skill` tool to activate one):
- web-research: Structured approach to conducting thorough web research
- code-review: Systematic code review with security and performance checks
- git-workflow: Standard git branching and PR workflow
"""

# The load_skill tool returns the full SKILL.md content
def load_skill(name: str) -> str:
    """Load a skill's full instructions."""
    skill_path = find_skill(name)
    return read_file(f"{skill_path}/SKILL.md")
```

### Skill Source Layering

Skills can come from multiple sources with later sources overriding earlier
ones (last wins):

```python
# Deep Agents loads skills from these sources in order:
skill_sources = [
    "/skills/builtin/",     # 1. Built-in skills (shipped with the agent)
    "~/.deepagents/skills/", # 2. User-level skills (personal customizations)
    "./.deepagents/skills/", # 3. Project-level skills (team/repo specific)
]
```

**Source:** `libs/deepagents/deepagents/middleware/skills.py`

### Packages for YAML Frontmatter Parsing

| Language | Package |
|----------|---------|
| Python | `python-frontmatter` (parses YAML frontmatter from markdown) |
| JavaScript | `gray-matter` (most popular frontmatter parser) |
| Go | `github.com/adrg/frontmatter` |

---

## 2. Persistent Memory (AGENTS.md)

Memory lets the agent learn from interactions and remember project-specific
context across sessions.

### How It Works

AGENTS.md files are standard markdown documents that are loaded into the
system prompt at startup. They contain project-specific instructions:

```markdown
# Project: MyApp

## Build Commands
- `npm run dev` -- start development server
- `npm test` -- run test suite
- `npm run lint` -- run ESLint

## Architecture
- Frontend: React + TypeScript in `src/`
- Backend: Express.js in `api/`
- Database: PostgreSQL with Prisma ORM

## Code Style
- Use functional components, no class components
- Prefer named exports over default exports
- All API routes must have input validation
```

### Agent-Writable Memory

The agent can update AGENTS.md files to learn from interactions:

```python
# In the system prompt:
MEMORY_INSTRUCTIONS = """
You have access to AGENTS.md files that contain project context.
When you discover important information during a session, you may
update the relevant AGENTS.md file using the edit_file tool.

Guidelines for what to remember:
- Build/test commands that work
- Architecture decisions and patterns
- Team conventions and preferences
- Common gotchas or workarounds

Do NOT remember:
- Temporary debugging steps
- Personal information
- Secrets, tokens, or credentials
- Conversation-specific details
"""
```

### Multiple Memory Sources

Like skills, memory supports layered sources:

```python
memory_sources = [
    "~/.deepagents/AGENTS.md",     # User-level (personal preferences)
    "./.deepagents/AGENTS.md",     # Project-level (shared via git)
]
```

**Source:** `libs/deepagents/deepagents/middleware/memory.py`

---

## 3. Multi-Model Support

Different tasks benefit from different models. A quick question might use a
small, fast model, while a complex refactoring needs the most capable one.

### Provider Abstraction

LangChain's `init_chat_model()` provides a unified interface across providers:

```python
from langchain.chat_models import init_chat_model

# Switch models with a single string
model = init_chat_model("anthropic:claude-sonnet-4-5-20250929")
model = init_chat_model("openai:gpt-4o")
model = init_chat_model("google_genai:gemini-2.5-pro")
model = init_chat_model("deepseek:deepseek-r1")
```

### Per-Task Model Selection

Sub-agents (Level 7) can each use a different model:

```python
subagents = [
    {
        "name": "quick-answer",
        "description": "Answer simple questions quickly",
        "system_prompt": "Answer concisely.",
        "model": "anthropic:claude-haiku-3-5",  # fast and cheap
    },
    {
        "name": "deep-refactor",
        "description": "Complex multi-file refactoring",
        "system_prompt": "Carefully refactor the code...",
        "model": "anthropic:claude-sonnet-4-5-20250929",  # most capable
    },
]
```

### Cost/Capability Tradeoffs

| Model Tier | Use Case | Approximate Cost |
|------------|----------|-----------------|
| Small (Haiku, GPT-4o-mini) | Simple Q&A, summarization | $0.25-1/M tokens |
| Medium (Sonnet, GPT-4o) | Code generation, editing | $3-5/M tokens |
| Large (Opus, o1) | Complex reasoning, architecture | $15-60/M tokens |

### JavaScript Multi-Model

```javascript
// Vercel AI SDK supports multiple providers
import { anthropic } from "@ai-sdk/anthropic";
import { openai } from "@ai-sdk/openai";
import { generateText } from "ai";

const result = await generateText({
  model: anthropic("claude-sonnet-4-5-20250929"), // or openai("gpt-4o")
  prompt: "...",
  tools: { ... },
});
```

**Packages:** `@ai-sdk/anthropic`, `@ai-sdk/openai`, `ai`

### Go Multi-Model

```go
// Use provider-specific SDKs behind a common interface
type LLMProvider interface {
    Chat(messages []Message, tools []Tool) (Response, error)
}

type AnthropicProvider struct { client *anthropic.Client }
type OpenAIProvider struct { client *openai.Client }

func NewProvider(spec string) LLMProvider {
    parts := strings.SplitN(spec, ":", 2)
    switch parts[0] {
    case "anthropic":
        return &AnthropicProvider{client: anthropic.NewClient()}
    case "openai":
        return &OpenAIProvider{client: openai.NewClient()}
    }
    return nil
}
```

**Packages:** `github.com/anthropics/anthropic-sdk-go`,
`github.com/openai/openai-go`

---

## 4. Cloud Sandboxing

Running agent commands locally is convenient but risky. The agent might
`rm -rf /` or install malware. Cloud sandboxes provide isolated environments
where the agent can execute freely without risk to your machine.

### The SandboxBackendProtocol

Deep Agents defines a protocol that all sandbox providers must implement:

```python
class SandboxBackendProtocol(BackendProtocol):
    """Backend that supports command execution in a sandbox."""

    async def execute(
        self,
        command: str,
        *,
        timeout: int = 120,
        working_dir: str | None = None,
    ) -> ExecuteResponse:
        """Execute a shell command in the sandbox."""
        ...
```

**Source:** `libs/deepagents/deepagents/backends/protocol.py`

All file operations (read, write, edit, glob, grep) also go through the
backend, so they operate on sandbox files, not local ones.

### Supported Providers

| Provider | Type | Key Feature |
|----------|------|-------------|
| Docker | Container | Local, fast startup, familiar |
| Daytona | Cloud VM | Full Linux VM, persistent workspaces |
| Modal | Serverless | Scale to zero, pay-per-second |
| Runloop | Cloud VM | Optimized for AI agent workloads |

### Docker Example

```python
import docker

class DockerSandbox:
    def __init__(self, image: str = "python:3.12-slim"):
        self.client = docker.from_env()
        self.container = self.client.containers.run(
            image, detach=True, tty=True,
            volumes={"/project": {"bind": "/workspace", "mode": "rw"}},
        )

    async def execute(self, command: str, timeout: int = 120) -> dict:
        result = self.container.exec_run(
            ["bash", "-c", command],
            workdir="/workspace",
            timeout=timeout,
        )
        return {
            "stdout": result.output.decode(),
            "exit_code": result.exit_code,
        }

    def cleanup(self):
        self.container.stop()
        self.container.remove()
```

### JavaScript

```javascript
import Docker from "dockerode";

const docker = new Docker();

async function createSandbox() {
  const container = await docker.createContainer({
    Image: "node:20-slim",
    Tty: true,
    HostConfig: {
      Binds: ["/project:/workspace:rw"],
    },
  });
  await container.start();
  return container;
}
```

**Packages:** `dockerode` (Node.js Docker client)

### Go

```go
import (
    "github.com/docker/docker/client"
    "github.com/docker/docker/api/types/container"
)

func createSandbox(ctx context.Context) (string, error) {
    cli, err := client.NewClientWithOpts(client.FromEnv)
    if err != nil {
        return "", err
    }
    resp, err := cli.ContainerCreate(ctx, &container.Config{
        Image: "golang:1.22-alpine",
        Tty:   true,
    }, nil, nil, nil, "")
    if err != nil {
        return "", err
    }
    cli.ContainerStart(ctx, resp.ID, container.StartOptions{})
    return resp.ID, nil
}
```

**Package:** `github.com/docker/docker/client`

---

## 5. Evaluation and Benchmarking

How do you know if your agent actually works? Benchmarks provide objective
measurements.

### Key Benchmarks

| Benchmark | What It Tests | Format |
|-----------|---------------|--------|
| SWE-bench | Real GitHub issues (bug fixes, features) | Repository + issue + test |
| HumanEval | Function-level code generation | Docstring + signature + tests |
| MBPP | Basic Python programming problems | Description + tests |
| Aider polyglot | Multi-language editing accuracy | Edit instructions + verification |

### Running Evaluations

The basic pattern:

```python
def evaluate_agent(agent, benchmark):
    """Run an agent against a benchmark suite."""
    results = []
    for task in benchmark.tasks:
        # Set up the environment (clone repo, checkout commit, etc.)
        env = setup_environment(task)

        # Run the agent
        agent_response = agent.invoke({
            "messages": [HumanMessage(task.prompt)]
        })

        # Check if the task was solved (run tests, check output, etc.)
        passed = verify_solution(env, task, agent_response)
        results.append({"task": task.id, "passed": passed})

    # Report
    pass_rate = sum(r["passed"] for r in results) / len(results)
    return {"pass_rate": pass_rate, "results": results}
```

### Deep Agents' Harbor Package

Deep Agents includes a dedicated evaluation package:

**Source:** `libs/harbor/` (`deepagents-harbor`)

Harbor provides:
- **Benchmark runners**: Automated setup and execution against SWE-bench
  and other benchmarks
- **Tracing**: Integration with LangSmith for detailed execution traces
- **Analysis scripts**: Post-run analysis of results
- **Backend wrappers**: Sandbox backends configured for evaluation environments

---

## 6. Prompt Caching

LLM API calls are expensive, and the system prompt is sent with every
request. Prompt caching avoids re-processing the same system prompt tokens
on each turn.

### How It Works

Anthropic's prompt caching feature lets you mark parts of the prompt as
cacheable. The first request processes and caches those tokens; subsequent
requests reuse the cached version:

```
First request:
  [System Prompt: 5000 tokens] --> processed and CACHED
  [Messages: 200 tokens]       --> processed normally
  Total: 5200 tokens processed

Second request:
  [System Prompt: 5000 tokens] --> cache HIT (not reprocessed)
  [Messages: 400 tokens]       --> processed normally
  Total: 400 tokens processed (5000 from cache)
```

### Benefits

- **Latency reduction**: Cached tokens are not re-processed, so TTFB
  (time to first byte) decreases significantly
- **Cost reduction**: Cached tokens are billed at a discounted rate
  (typically 90% cheaper)
- **Especially impactful for agents**: The system prompt (base instructions +
  tool definitions + skills + memory) can be 5000-20000 tokens, and it is
  identical across every turn

### Implementation

Deep Agents uses `AnthropicPromptCachingMiddleware` from the
`langchain-anthropic` package:

```python
from langchain_anthropic.middleware import AnthropicPromptCachingMiddleware

# This middleware automatically adds cache_control markers to the
# system prompt and tool definitions
middleware = [
    # ... other middleware ...
    AnthropicPromptCachingMiddleware(),
    # Must be last in the middleware stack (closest to the model)
]
```

For non-Anthropic providers, you may need to implement caching differently
(e.g., OpenAI has its own caching mechanism that is automatic).

### JavaScript

```javascript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

// Mark system prompt as cacheable
const response = await client.messages.create({
  model: "claude-sonnet-4-5-20250929",
  max_tokens: 4096,
  system: [
    {
      type: "text",
      text: systemPrompt,
      cache_control: { type: "ephemeral" }, // <-- enables caching
    },
  ],
  messages: [...],
});
```

**Package:** `@anthropic-ai/sdk`

### Go

```go
import "github.com/anthropics/anthropic-sdk-go"

// Add cache_control to the system message
params := anthropic.MessageNewParams{
    Model:     "claude-sonnet-4-5-20250929",
    MaxTokens: 4096,
    System: []anthropic.TextBlockParam{
        {
            Type: "text",
            Text: systemPrompt,
            CacheControl: &anthropic.CacheControlEphemeralParam{
                Type: "ephemeral",
            },
        },
    },
    Messages: messages,
}
```

**Package:** `github.com/anthropics/anthropic-sdk-go`

---

## Bringing It All Together

At this point, you have built (or understand how to build) every major
component of a production agentic CLI:

```
Level 1:  Minimal agent (LLM + loop)
Level 2:  Tool calling (structured actions)
Level 3:  File operations (read, write, edit)
Level 4:  Shell execution (run commands)
Level 5:  Human-in-the-loop (safety gates)
Level 6:  Context management (summarization)
Level 7:  Sub-agents (delegation)
Level 8:  Session persistence (resume)
Level 9:  Codebase indexing (search)
Level 10: IDE integration (editor protocols)
Level 11: Advanced features (skills, memory, multi-model, sandboxing,
          evaluation, prompt caching)
```

Each level builds on the previous ones. The result is a system that can:
- Understand natural language instructions
- Read, search, and modify code
- Execute commands safely
- Manage long conversations without losing context
- Delegate complex work to specialized sub-agents
- Resume across sessions
- Integrate with any code editor
- Learn from project-specific context
- Run in isolated environments
- Be objectively evaluated

---

## What You Learned

- **Skills** provide extensible workflows via YAML-frontmatter markdown files
  with progressive disclosure
- **AGENTS.md memory** gives the agent persistent, project-specific context
  that it can read and update
- **Multi-model support** lets you use the right model for each task via
  provider abstraction
- **Cloud sandboxing** isolates agent execution for safety, using the
  `SandboxBackendProtocol` pattern
- **Evaluation** against benchmarks like SWE-bench provides objective quality
  measurement
- **Prompt caching** reduces latency and cost by caching the system prompt
  across turns

---

## Further Reading

- [Deep Agents Architecture](../02-deepagents-architecture/project-overview.md)
- [Context Summarization Deep Dive](../03-features-deep-dive/context-summarization.md)
- [File Operations Deep Dive](../03-features-deep-dive/file-operations.md)
- [The Agent Loop](../01-foundations/the-agent-loop.md)
