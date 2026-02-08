# Python Ecosystem for Building Agentic CLIs

> This document catalogs every major Python package you would use to build an
> agentic CLI like Deep Agents. For each package: what it does, when to use it,
> how to install it, and a brief code example.
>
> Packages marked with **(used by Deep Agents)** are direct dependencies of the
> Deep Agents project.

---

## LLM SDKs

These packages provide direct access to LLM provider APIs.

### `anthropic` -- Anthropic API SDK

```
pip install anthropic
```

The official Python SDK for the Anthropic API. Provides access to Claude models
with streaming, tool calling, and prompt caching support.

**When to use:** When you want direct, low-level access to Claude models without
a framework abstraction layer.

```python
from anthropic import Anthropic

client = Anthropic()
message = client.messages.create(
    model="claude-sonnet-4-5-20250929",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello, Claude"}],
)
print(message.content[0].text)
```

---

### `openai` -- OpenAI API SDK

```
pip install openai
```

The official Python SDK for the OpenAI API. Provides access to GPT models,
including streaming, function calling, and structured outputs.

**When to use:** When you want direct access to OpenAI models (GPT-4o, o1, o3,
etc.) without a framework layer.

```python
from openai import OpenAI

client = OpenAI()
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "Hello, GPT"}],
)
print(response.choices[0].message.content)
```

---

### `google-generativeai` -- Google Gemini SDK

```
pip install google-generativeai
```

The official Python SDK for Google's Gemini models. Supports multimodal inputs,
tool calling, and streaming.

**When to use:** When you want direct access to Gemini models without a
framework layer.

```python
import google.generativeai as genai

genai.configure(api_key="YOUR_KEY")
model = genai.GenerativeModel("gemini-2.0-flash")
response = model.generate_content("Hello, Gemini")
print(response.text)
```

---

## Agent Frameworks

Frameworks that provide the orchestration layer (agent loops, state management,
tool routing) on top of raw LLM APIs.

### `langgraph` + `langchain` -- State Machine Agent Runtime **(used by Deep Agents)**

```
pip install langgraph langchain langchain-core
```

LangGraph is a state machine runtime built on LangChain for building agents with
loops, branching, checkpointing, and streaming. LangChain provides the model
abstraction layer, tool definitions, and message types.

Deep Agents uses LangGraph's `create_agent()` to build its `CompiledStateGraph`,
with a middleware stack that adds filesystem tools, sub-agents, summarization,
and more.

**When to use:** When you need a production-grade agent framework with
checkpointing, middleware, human-in-the-loop interrupts, and multi-provider
model support.

```python
from langchain.agents import create_agent
from langchain.chat_models import init_chat_model

model = init_chat_model("anthropic:claude-sonnet-4-5-20250929")
agent = create_agent(model, tools=[...])
result = agent.invoke({"messages": [{"role": "user", "content": "Hello"}]})
```

---

### `langchain-anthropic` / `langchain-openai` -- Provider Packages **(used by Deep Agents)**

```
pip install langchain-anthropic langchain-openai
```

Provider-specific packages that implement LangChain's `BaseChatModel` interface
for each LLM provider. Deep Agents uses `langchain-anthropic` for its default
`ChatAnthropic` model and `AnthropicPromptCachingMiddleware`.

**When to use:** Whenever you use LangChain/LangGraph and need to connect to a
specific provider.

```python
from langchain_anthropic import ChatAnthropic
from langchain_openai import ChatOpenAI

claude = ChatAnthropic(model_name="claude-sonnet-4-5-20250929", max_tokens=20000)
gpt = ChatOpenAI(model="gpt-4o")
```

---

### `autogen` -- Microsoft Multi-Agent Framework

```
pip install autogen-agentchat
```

Microsoft's framework for building multi-agent conversations. Agents can
converse with each other, delegate tasks, and collaborate on complex problems.

**When to use:** When you need multiple agents to converse and collaborate rather
than a single agent with sub-agents.

```python
from autogen import AssistantAgent, UserProxyAgent

assistant = AssistantAgent("assistant", llm_config={"model": "gpt-4o"})
user_proxy = UserProxyAgent("user_proxy", code_execution_config={"work_dir": "coding"})
user_proxy.initiate_chat(assistant, message="Plot a chart of NVDA stock price")
```

---

### `crewai` -- Role-Based Multi-Agent Framework

```
pip install crewai
```

A framework for orchestrating role-based AI agents. Each agent has a role,
backstory, and goal. Agents are organized into crews that execute tasks
sequentially or in parallel.

**When to use:** When you want to define agents by their roles and have them
collaborate on structured workflows.

```python
from crewai import Agent, Task, Crew

researcher = Agent(role="Researcher", goal="Find information", backstory="Expert researcher")
task = Task(description="Research quantum computing trends", agent=researcher)
crew = Crew(agents=[researcher], tasks=[task])
result = crew.kickoff()
```

---

### `litellm` -- Universal LLM Proxy

```
pip install litellm
```

A unified interface that wraps 100+ LLM providers with OpenAI-compatible API
calls. Handles retries, fallbacks, and load balancing.

**When to use:** When you need to switch between providers without changing your
code, or need features like fallback chains and spend tracking.

```python
from litellm import completion

response = completion(
    model="anthropic/claude-sonnet-4-5-20250929",
    messages=[{"role": "user", "content": "Hello"}],
)
print(response.choices[0].message.content)
```

---

## TUI / Terminal

Packages for building rich terminal user interfaces.

### `textual` -- Full TUI Framework with CSS **(used by Deep Agents)**

```
pip install textual
```

A modern Python TUI framework that uses a CSS-like styling system, reactive
widgets, and an async event loop. Supports mouse events, scrolling, focus
management, and rich rendering.

Deep Agents uses Textual for its entire CLI interface, including the chat view,
diff rendering, tool output widgets, approval dialogs, and status indicators.

**When to use:** When you need a full-featured terminal application with multiple
interactive widgets, layout management, and rich rendering.

```python
from textual.app import App, ComposeResult
from textual.widgets import Header, Footer, Static

class MyApp(App):
    def compose(self) -> ComposeResult:
        yield Header()
        yield Static("Hello from Textual!")
        yield Footer()

MyApp().run()
```

---

### `rich` -- Rich Text, Markdown, and Syntax Highlighting

```
pip install rich
```

A library for rich text formatting in the terminal: tables, trees, progress bars,
syntax highlighting, markdown rendering, and more. Textual is built on top of
Rich.

**When to use:** When you need beautiful terminal output without building a full
TUI application. Also used for one-shot rendering of diffs, tables, or
highlighted code.

```python
from rich.console import Console
from rich.syntax import Syntax
from rich.markdown import Markdown

console = Console()
console.print(Markdown("# Hello\n**Bold** and *italic*"))
console.print(Syntax("def hello(): pass", "python", theme="monokai"))
```

---

### `prompt-toolkit` -- Advanced Input with History and Completion

```
pip install prompt-toolkit
```

A library for building interactive command-line prompts with autocompletion,
history, vi/emacs key bindings, syntax highlighting, and multi-line editing.

**When to use:** When you need a sophisticated input prompt with features like
history search, tab completion, and keybinding modes.

```python
from prompt_toolkit import prompt
from prompt_toolkit.history import FileHistory
from prompt_toolkit.auto_suggest import AutoSuggestFromHistory

user_input = prompt(
    "> ",
    history=FileHistory(".history"),
    auto_suggest=AutoSuggestFromHistory(),
)
```

---

### `blessed` -- Curses Wrapper

```
pip install blessed
```

A thin, Pythonic wrapper around the curses library for terminal control:
positioning, colors, keyboard input, and screen clearing.

**When to use:** When you need low-level terminal control without the complexity
of curses, but do not need a full widget framework like Textual.

```python
from blessed import Terminal

term = Terminal()
print(term.bold("Bold text") + " and " + term.green("green text"))
with term.fullscreen(), term.cbreak():
    print(term.move_y(term.height // 2) + term.center("Centered!"))
```

---

## Shell Execution

Packages for running external commands and processes.

### `subprocess` -- Standard Library **(used by Deep Agents)**

```python
import subprocess  # stdlib, no install needed
```

Python's built-in module for spawning processes, capturing output, and handling
exit codes. Deep Agents uses `subprocess.run()` in its `LocalShellBackend` for
executing shell commands.

**When to use:** For straightforward command execution where you need stdout,
stderr, and exit codes.

```python
import subprocess

result = subprocess.run(
    ["git", "status"],
    capture_output=True,
    text=True,
    timeout=30,
)
print(result.stdout)
print(f"Exit code: {result.returncode}")
```

---

### `pexpect` -- Interactive Process Control

```
pip install pexpect
```

A library for spawning child processes, controlling them, and responding to
expected patterns in their output. Useful for automating interactive programs
that expect user input.

**When to use:** When you need to interact with programs that prompt for input
(e.g., password prompts, interactive installers, REPLs).

```python
import pexpect

child = pexpect.spawn("ssh user@host")
child.expect("password:")
child.sendline("mypassword")
child.expect(pexpect.EOF)
print(child.before.decode())
```

---

## File Operations

Packages for filesystem manipulation and path handling.

### `pathlib` -- Standard Library **(used by Deep Agents)**

```python
from pathlib import Path  # stdlib, no install needed
```

Object-oriented filesystem paths. Provides an intuitive API for path
manipulation, file reading/writing, and directory traversal.

**When to use:** For all path manipulation and basic file I/O. Preferred over
`os.path` in modern Python.

```python
from pathlib import Path

p = Path("/src/app.py")
print(p.suffix)       # .py
print(p.stem)         # app
print(p.parent)       # /src
content = p.read_text()
p.write_text("new content")
```

---

### `wcmatch` -- Extended Glob Matching **(used by Deep Agents)**

```
pip install wcmatch
```

Extended glob matching library that supports `**` recursive patterns, brace
expansion, and other advanced glob features. Deep Agents uses `wcmatch.glob`
for its glob tool implementation.

**When to use:** When you need glob pattern matching more powerful than
`pathlib.glob()`, especially with `**` patterns across virtual filesystems.

```python
import wcmatch.glob as wcglob

# Match Python files recursively
matches = wcglob.glob("**/*.py", flags=wcglob.GLOBSTAR)
for m in matches:
    print(m)
```

---

## Search

Tools and libraries for searching file contents.

### `ripgrep` (external binary) **(used by Deep Agents)**

```
# Install via package manager (not pip)
brew install ripgrep    # macOS
apt install ripgrep     # Ubuntu/Debian
```

An extremely fast file content search tool written in Rust. Deep Agents calls
ripgrep via subprocess with `--json -F` flags for structured literal search
output.

**When to use:** For searching across large codebases. Significantly faster than
Python-native regex search for file content.

```python
import subprocess
import json

result = subprocess.run(
    ["rg", "--json", "-F", "def create_agent", "."],
    capture_output=True, text=True,
)
for line in result.stdout.splitlines():
    data = json.loads(line)
    if data["type"] == "match":
        print(f"{data['data']['path']['text']}:{data['data']['line_number']}")
```

---

### `re` -- Standard Library Regex

```python
import re  # stdlib, no install needed
```

Python's built-in regular expression module. Used for pattern matching, text
extraction, and string validation throughout the codebase.

**When to use:** For in-memory regex operations on strings. Not suitable for
searching across files (use ripgrep for that).

```python
import re

pattern = re.compile(r"def (\w+)\(")
matches = pattern.findall("def hello(): pass\ndef world(): pass")
# ['hello', 'world']
```

---

## Diff

Libraries for computing and displaying text differences.

### `difflib` -- Standard Library **(used by Deep Agents)**

```python
import difflib  # stdlib, no install needed
```

Python's built-in library for computing differences between sequences. Produces
unified diffs, context diffs, and side-by-side comparisons. Deep Agents uses
this for edit visualization in the TUI.

**When to use:** For computing and displaying diffs of text content, especially
for showing users what an edit operation changed.

```python
import difflib

old = ["line 1\n", "line 2\n", "line 3\n"]
new = ["line 1\n", "line 2 modified\n", "line 3\n"]

diff = difflib.unified_diff(old, new, fromfile="before", tofile="after")
print("".join(diff))
```

---

## Persistence

Databases and ORMs for storing agent state and conversation history.

### `sqlite3` -- Standard Library **(used by Deep Agents)**

```python
import sqlite3  # stdlib, no install needed
```

Python's built-in SQLite interface. Deep Agents uses SQLite via LangGraph's
`SqliteSaver` checkpointer to persist agent state across sessions, enabling
conversation resume.

**When to use:** For lightweight, file-based persistence that requires no
external database server. Ideal for local CLI tools.

```python
import sqlite3

conn = sqlite3.connect("agent_state.db")
cursor = conn.cursor()
cursor.execute("CREATE TABLE IF NOT EXISTS checkpoints (id TEXT, data BLOB)")
cursor.execute("INSERT INTO checkpoints VALUES (?, ?)", ("thread-1", b"state_data"))
conn.commit()
```

---

### `sqlalchemy` -- SQL ORM and Toolkit

```
pip install sqlalchemy
```

A comprehensive SQL toolkit and ORM for Python. Supports multiple database
backends (SQLite, PostgreSQL, MySQL) with both Core (SQL expression) and ORM
(object-relational) interfaces.

**When to use:** When you need a full-featured ORM for complex database
operations, schema management, or when working with databases beyond SQLite.

```python
from sqlalchemy import create_engine, Column, String
from sqlalchemy.orm import declarative_base, Session

Base = declarative_base()

class Conversation(Base):
    __tablename__ = "conversations"
    id = Column(String, primary_key=True)
    summary = Column(String)

engine = create_engine("sqlite:///conversations.db")
Base.metadata.create_all(engine)
```

---

## Token Counting

Libraries for counting tokens (important for context window management).

### `tiktoken` -- OpenAI Tokenizer

```
pip install tiktoken
```

A fast BPE tokenizer for OpenAI models. Used to accurately count how many tokens
a string will consume in the context window.

**When to use:** When you need precise token counts for OpenAI models, or need
a fast general-purpose BPE tokenizer.

```python
import tiktoken

enc = tiktoken.encoding_for_model("gpt-4o")
tokens = enc.encode("Hello, how are you?")
print(f"Token count: {len(tokens)}")  # 6
```

---

### `langchain_core.messages.utils.count_tokens_approximately` -- Approximate Counting **(used by Deep Agents)**

```
pip install langchain-core  # included with langchain
```

A lightweight token counter built into LangChain that estimates token counts
without loading a full tokenizer model. Deep Agents uses this in
`SummarizationMiddleware` to decide when to trigger context compression.

**When to use:** When you need fast, approximate token counts and do not require
per-model precision.

```python
from langchain_core.messages.utils import count_tokens_approximately
from langchain_core.messages import HumanMessage

messages = [HumanMessage(content="Hello, how are you?")]
count = count_tokens_approximately(messages)
print(f"Approximate tokens: {count}")
```

---

## Markdown / Rendering

Libraries for parsing and rendering markdown in the terminal.

### `rich.markdown` -- Terminal Markdown Rendering

```
pip install rich  # included with rich
```

Rich's built-in markdown renderer that converts markdown to styled terminal
output with headers, bold, italic, code blocks, lists, and tables.

**When to use:** When you need to display markdown content in the terminal
(e.g., agent responses, documentation).

```python
from rich.console import Console
from rich.markdown import Markdown

console = Console()
md = Markdown("# Title\n\n**Bold text** and `inline code`\n\n```python\nprint('hello')\n```")
console.print(md)
```

---

### `markdownify` -- HTML to Markdown Converter

```
pip install markdownify
```

Converts HTML to markdown. Useful for converting web page content to a format
that fits cleanly into LLM context windows.

**When to use:** When you scrape or fetch HTML content and need to convert it to
clean markdown for the LLM.

```python
from markdownify import markdownify

html = "<h1>Title</h1><p>Paragraph with <strong>bold</strong> text.</p>"
md = markdownify(html)
print(md)  # # Title\n\nParagraph with **bold** text.
```

---

## YAML Parsing

### `pyyaml` -- YAML Parser **(used by Deep Agents)**

```
pip install pyyaml
```

The standard YAML parser for Python. Deep Agents uses it to parse skill
frontmatter in SKILL.md files (YAML between `---` delimiters at the top of
markdown files).

**When to use:** When you need to read or write YAML configuration files,
frontmatter, or structured data.

```python
import yaml

data = yaml.safe_load("""
name: web-research
description: Research topics on the web
version: 1.0
""")
print(data["name"])  # web-research
```

---

## Config

Libraries for configuration management and data validation.

### `pydantic` -- Data Validation **(used by Deep Agents)**

```
pip install pydantic
```

A data validation library that uses Python type hints to define schemas. Used
extensively in the LangChain ecosystem for tool parameter schemas, structured
outputs, and configuration objects.

**When to use:** When you need validated, typed configuration objects or when
defining tool parameter schemas.

```python
from pydantic import BaseModel, Field

class AgentConfig(BaseModel):
    model: str = "claude-sonnet-4-5-20250929"
    max_tokens: int = Field(default=20000, ge=1)
    temperature: float = Field(default=0.0, ge=0.0, le=2.0)

config = AgentConfig(model="gpt-4o", max_tokens=4096)
print(config.model_dump())
```

---

### `pydantic-settings` -- Environment-Based Config

```
pip install pydantic-settings
```

An extension of Pydantic for loading configuration from environment variables,
`.env` files, and other sources. Provides a clean way to manage API keys and
deployment settings.

**When to use:** When your agent needs to load configuration from environment
variables (API keys, model names, feature flags).

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    anthropic_api_key: str
    default_model: str = "claude-sonnet-4-5-20250929"
    debug: bool = False

    class Config:
        env_file = ".env"

settings = Settings()
print(settings.default_model)
```

---

## Quick Reference Table

| Category          | Package                        | Install                          | Used by Deep Agents? |
|-------------------|--------------------------------|----------------------------------|----------------------|
| LLM SDK           | `anthropic`                    | `pip install anthropic`          | Indirect (via langchain-anthropic) |
| LLM SDK           | `openai`                       | `pip install openai`             | No                   |
| LLM SDK           | `google-generativeai`          | `pip install google-generativeai`| No                   |
| Agent Framework   | `langgraph`                    | `pip install langgraph`          | Yes                  |
| Agent Framework   | `langchain`                    | `pip install langchain`          | Yes                  |
| Agent Framework   | `langchain-anthropic`          | `pip install langchain-anthropic`| Yes                  |
| Agent Framework   | `langchain-openai`             | `pip install langchain-openai`   | Optional             |
| Agent Framework   | `autogen`                      | `pip install autogen-agentchat`  | No                   |
| Agent Framework   | `crewai`                       | `pip install crewai`             | No                   |
| Agent Framework   | `litellm`                      | `pip install litellm`            | No                   |
| TUI               | `textual`                      | `pip install textual`            | Yes                  |
| TUI               | `rich`                         | `pip install rich`               | Yes (via Textual)    |
| TUI               | `prompt-toolkit`               | `pip install prompt-toolkit`     | No                   |
| TUI               | `blessed`                      | `pip install blessed`            | No                   |
| Shell             | `subprocess`                   | stdlib                           | Yes                  |
| Shell             | `pexpect`                      | `pip install pexpect`            | No                   |
| File              | `pathlib`                      | stdlib                           | Yes                  |
| File              | `wcmatch`                      | `pip install wcmatch`            | Yes                  |
| Search            | `ripgrep`                      | System package manager           | Yes                  |
| Search            | `re`                           | stdlib                           | Yes                  |
| Diff              | `difflib`                      | stdlib                           | Yes                  |
| Persistence       | `sqlite3`                      | stdlib                           | Yes                  |
| Persistence       | `sqlalchemy`                   | `pip install sqlalchemy`         | No                   |
| Token Counting    | `tiktoken`                     | `pip install tiktoken`           | No                   |
| Token Counting    | `count_tokens_approximately`   | `pip install langchain-core`     | Yes                  |
| Markdown          | `rich.markdown`                | `pip install rich`               | Yes                  |
| Markdown          | `markdownify`                  | `pip install markdownify`        | No                   |
| YAML              | `pyyaml`                       | `pip install pyyaml`             | Yes                  |
| Config            | `pydantic`                     | `pip install pydantic`           | Yes                  |
| Config            | `pydantic-settings`            | `pip install pydantic-settings`  | No                   |
