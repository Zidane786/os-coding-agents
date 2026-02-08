# What Is an Agentic CLI?

> Prerequisite: None. This is the starting point.
>
> Next: [The Agent Loop](the-agent-loop.md)

---

## Definition

An **agentic CLI** is a command-line interface that uses a Large Language Model
(LLM) to autonomously complete tasks by calling tools. Instead of the user
typing every command, the user describes what they want, and the agent figures
out *which* commands to run, *in what order*, and *how to handle* the results.

The word "agentic" means the system has **agency** -- it makes decisions about
what actions to take. A regular CLI waits for you to type a command. An agentic
CLI takes your goal and pursues it on its own.

```
Traditional CLI:
    You type:   git status
    You read:   modified: src/app.py
    You type:   git diff src/app.py
    You read:   <diff output>
    You type:   git add src/app.py
    You type:   git commit -m "fix bug"

Agentic CLI:
    You type:   "commit the changes to app.py with a good message"
    Agent does:  reads the diff, understands the change, writes a commit
                 message, stages the file, and commits -- all autonomously.
```

---

## How It Differs From Other Systems

There are several things that look similar to an agentic CLI but are
fundamentally different. Understanding these distinctions clarifies what makes
the agentic approach unique.

### Agentic CLI vs. Chatbot

A **chatbot** (like a basic ChatGPT conversation) takes your text and returns
text. It has no ability to interact with the outside world.

```
 CHATBOT                           AGENTIC CLI
 +------------------+              +------------------+
 |  User: "fix the  |              |  User: "fix the  |
 |   bug in app.py" |              |   bug in app.py" |
 +--------+---------+              +--------+---------+
          |                                 |
          v                                 v
 +------------------+              +------------------+
 |  LLM generates   |              |  LLM decides to  |
 |  text advice     |              |  read app.py     |
 |  "You should..." |              |  (tool call)     |
 +------------------+              +--------+---------+
                                            |
                                            v
                                   +------------------+
                                   |  Reads file,     |
                                   |  finds bug,      |
                                   |  edits file,     |
                                   |  runs tests      |
                                   +------------------+
                                            |
                                            v
                                   +------------------+
                                   |  "Fixed the null |
                                   |   check on L42.  |
                                   |   Tests pass."   |
                                   +------------------+
```

The key difference: the chatbot can only *talk about* fixing the bug. The
agentic CLI can actually *fix* it.

### Agentic CLI vs. Script

A **script** (like a bash script or a Makefile) executes a predetermined
sequence of commands. It does not adapt to unexpected situations.

| Aspect          | Script                          | Agentic CLI                      |
|-----------------|---------------------------------|----------------------------------|
| Decision making | None -- follows a fixed path    | LLM decides at each step         |
| Error handling  | Predefined (if/else)            | Reasons about errors dynamically |
| Flexibility     | Only does what was coded        | Handles novel situations         |
| Input           | Structured (flags, args)        | Natural language                 |

A script to "fix a bug" would need to know exactly where the bug is and what
the fix looks like. An agentic CLI can be told "there's a bug in the login
flow" and it will search for relevant code, read it, reason about the problem,
write a fix, and verify it.

### Agentic CLI vs. IDE Plugin

An **IDE plugin** (like GitHub Copilot in VS Code) typically operates within
the context of an editor. It sees your open files and cursor position.

An agentic CLI:
- Runs standalone in a terminal (no IDE required)
- Has its own tool suite (filesystem, shell, search)
- Manages its own context window and conversation history
- Can spawn sub-agents for parallel work

Deep Agents runs purely in the terminal via a TUI (Terminal User Interface)
built with the Textual framework, though it can also integrate with editors
like Zed via the Agent Client Protocol (ACP).

---

## Real-World Examples

Several agentic coding CLIs exist today:

| Tool         | Built With       | Key Approach                           |
|--------------|------------------|----------------------------------------|
| **Deep Agents** | LangChain/LangGraph | Middleware stack, sub-agents, backends |
| **Claude Code** | Custom runtime   | Direct Anthropic integration           |
| **Cursor Agent** | Custom (IDE)    | Editor-native, file-focused            |
| **Aider**    | Custom Python    | Git-centric, diff-based editing        |

What they all share: an LLM at the core that decides which tools to call and
when.

---

## The Key Insight

The fundamental insight behind all agentic systems is:

```
LLMs + Tool Calling = Autonomous Agents
```

By themselves, LLMs can only generate text. They are incredibly capable
reasoners, but they cannot *do* anything in the real world.

**Tool calling** bridges that gap. When you give an LLM the ability to output
structured requests like "read this file" or "run this command," and you wire
up code that actually executes those requests and feeds the results back, the
LLM can now act on the world.

The LLM becomes the *brain* that decides what to do. The tools become the
*hands* that carry out the actions. The agent loop (covered in the next
document) is the *nervous system* that connects them.

```
+---------------------------------------------------+
|                  AGENTIC SYSTEM                    |
|                                                    |
|  +----------+    +---------+    +---------------+  |
|  |   LLM    |--->|  Tools  |--->|  Real World   |  |
|  |  (brain) |<---|  (hands)|<---|  (filesystem, |  |
|  +----------+    +---------+    |   shell, web) |  |
|       ^                         +---------------+  |
|       |                                            |
|  +----------+                                      |
|  |  System  |                                      |
|  |  Prompt  |                                      |
|  | (instru- |                                      |
|  |  ctions) |                                      |
|  +----------+                                      |
+---------------------------------------------------+
```

In Deep Agents specifically:
- The **brain** is Claude Sonnet 4.5 (or any LLM with tool-calling support)
- The **hands** are tools like `read_file`, `edit_file`, `execute`, `grep`, `glob`, `task`
- The **instructions** are `BASE_AGENT_PROMPT` plus middleware-injected prompts
- The **nervous system** is LangGraph's `CompiledStateGraph` running the agent loop

---

## Why a CLI?

You might wonder: why build an agent as a CLI instead of a web app or IDE
plugin?

1. **Universality** -- Every developer has a terminal. No IDE lock-in.
2. **Composability** -- CLIs can be piped, scripted, and integrated into workflows.
3. **Full system access** -- A CLI can run any shell command, access any file,
   and interact with any local tool.
4. **Simplicity** -- No browser, no GUI framework, no OAuth flows. Just a terminal.
5. **Developer ergonomics** -- Developers already live in the terminal. Meeting
   them where they are reduces friction.

Deep Agents builds its TUI with the Textual framework, which provides a rich
terminal interface (syntax highlighting, panels, scrolling) while remaining
a standard terminal application.

---

## Summary

An agentic CLI is:
- A **command-line tool** (runs in your terminal)
- Powered by an **LLM** (understands natural language, reasons about problems)
- Equipped with **tools** (can read files, write code, run commands, search)
- **Autonomous** (decides what to do at each step, without you typing each command)

The rest of this documentation series will show you exactly how Deep Agents
implements each of these pieces, starting with the most fundamental concept:
the agent loop.

---

> Next: [The Agent Loop](the-agent-loop.md) -- The core loop that makes agents work.
