# Architecture Decisions

Every design choice you'll face when building your own agentic coding CLI, how Codex solved each one, and what you should do.

---

## Decision 1: File Editing Strategy

### Option A: Full File Rewrite
The LLM generates the entire file content, replacing the old file completely.

```python
# LLM outputs:
{"tool": "write_file", "args": {"path": "auth.py", "content": "entire file content..."}}
```

**Pros:** Simple to implement, LLM can't produce invalid edits
**Cons:** Wastes tokens (500 lines for a 3-line change), risky (could delete code), no reviewable diff

### Option B: Unified Diff (Codex's approach)
The LLM generates a diff patch.

```python
# LLM outputs:
{"tool": "apply_patch", "args": {"patch": "--- a/auth.py\n+++ b/auth.py\n@@ ...\n-old\n+new"}}
```

**Pros:** Token-efficient, produces reviewable diffs, context validation catches stale edits
**Cons:** Complex to implement, LLMs sometimes generate invalid diffs

### Option C: Search-and-Replace (Recommended for your project)
The LLM specifies exact text to find and replace.

```python
# LLM outputs:
{"tool": "edit_file", "args": {"path": "auth.py", "old_text": "exact old code", "new_text": "new code"}}
```

**Pros:** Simple, reliable, LLMs generate it well, produces reviewable diffs
**Cons:** Can't handle very large edits in one call, requires unique matches

**Recommendation:** Start with **Option C** (search-and-replace). It's the sweet spot of simplicity and reliability. This is what Claude Code uses.

---

## Decision 2: Streaming vs Batch Responses

### Option A: Batch (No Streaming)
Wait for the full LLM response, then display it all at once.

```python
response = client.chat.completions.create(model=MODEL, messages=messages)
print(response.choices[0].message.content)
```

**Pros:** Simpler code, easier to handle tool calls
**Cons:** User stares at blank screen for 5-30 seconds

### Option B: Streaming
Display text as it arrives, token by token.

```python
for chunk in client.chat.completions.create(..., stream=True):
    print(chunk.choices[0].delta.content, end="", flush=True)
```

**Pros:** Much better UX, feels responsive
**Cons:** More complex (accumulating tool calls from stream, handling partial JSON)

**Recommendation:** Start with **batch** (Option A) to get the logic right. Switch to **streaming** (Option B) in Phase 3-4. The UX improvement is dramatic.

---

## Decision 3: Approval Granularity

### Option A: Approve Everything
Every tool call needs approval.

**Pros:** Maximum safety
**Cons:** Extremely annoying (user approves `ls` 20 times)

### Option B: Approve by Category (Codex's approach)
Read operations = auto-approve. Write/execute operations = ask.

**Pros:** Good balance. Safe but not annoying.
**Cons:** Must correctly categorize each tool

### Option C: Approve Nothing
Full auto mode.

**Pros:** Fastest
**Cons:** Dangerous. One bad LLM output and you lose files.

**Recommendation:** Start with **Option B**. Auto-approve reads, ask for writes/commands. Add "always approve" caching to reduce friction.

---

## Decision 4: Context Window Management

### Option A: No Management
Keep adding messages until you hit the limit, then crash.

**Pros:** Simple
**Cons:** Will break on any non-trivial session

### Option B: Sliding Window
Keep the last N messages, drop the oldest.

```python
if len(messages) > MAX_MESSAGES:
    messages = [messages[0]] + messages[-MAX_MESSAGES:]  # Keep system + recent
```

**Pros:** Simple, works well enough
**Cons:** Loses early context that might be important

### Option C: Smart Compaction (Codex's approach)
Summarize old messages, keep recent ones in full.

**Pros:** Preserves important context, handles long sessions
**Cons:** Complex to implement, requires an extra LLM call for summarization

**Recommendation:** Start with **Option B** (sliding window). It handles 90% of cases. Add **Option C** later if sessions get very long.

---

## Decision 5: Sync vs Async

### Option A: Synchronous
Everything runs sequentially. Simple but blocking.

```python
response = client.chat.completions.create(...)  # Blocks until done
result = subprocess.run(command)                  # Blocks until done
```

**Pros:** Simple, easy to debug
**Cons:** Can't stream + handle input simultaneously

### Option B: Async
Use `asyncio` for concurrent operations.

```python
async def run_agent():
    async for chunk in await client.chat.completions.create(..., stream=True):
        ...
```

**Pros:** Streaming + input handling, better UX
**Cons:** More complex, async virality (everything becomes async)

**Recommendation:** Start **synchronous** (Option A). Go async when you add streaming in Phase 4.

---

## Decision 6: Error Recovery

### How Should the Agent Handle Errors?

**Codex's approach:** Report the error to the LLM and let it adapt.

```python
try:
    result = execute_tool(tool_call)
except Exception as e:
    result = f"Error: {e}"

# The error goes back to the LLM as a tool result
# The LLM sees the error and tries a different approach
messages.append({"role": "tool", "content": result})
```

**This is the right approach.** The LLM is surprisingly good at recovering from errors:
- "File not found" → LLM lists the directory to find the right file
- "Command failed" → LLM reads the error and fixes the issue
- "Permission denied" → LLM tries a different approach

**Recommendation:** Always return errors to the LLM. Never silently swallow them. Never crash on tool errors.

---

## Decision 7: Tool Output Format

### What Format Should Tool Results Be In?

**Option A: Plain text**
```
$ cargo test
running 5 tests
test auth::test_login ... ok
Exit code: 0
```

**Option B: Structured JSON**
```json
{"stdout": "running 5 tests...", "exit_code": 0, "duration": 1.5}
```

**Codex supports both.** Different models handle them differently.

**Recommendation:** Use **plain text** (Option A). It's simpler and LLMs parse it well. Add structure only if you find the LLM struggling to extract information.

---

## Decision 8: Language Choice

### What Language Should You Build In?

| Language | Pros | Cons |
|----------|------|------|
| **Python** (recommended) | Fast development, rich ecosystem, easy LLM SDK support | Slower execution, harder to distribute |
| **TypeScript** | Good ecosystem, easy distribution (npm) | Async complexity |
| **Rust** (Codex's choice) | Fast, safe, cross-platform binaries | Slow development, steep learning curve |
| **Go** | Fast compilation, easy distribution, good concurrency | Smaller ML/AI ecosystem |

**Recommendation:** Use **Python** for a showcase project. Development speed matters more than runtime performance for a coding agent (the bottleneck is the LLM API, not your code).

---

## Decision 9: System Prompt Design

### What Should You Tell the LLM?

**Codex's system prompt includes:**
1. Available tools and their descriptions
2. Working directory path
3. Rules (read before edit, run tests after changes)
4. Platform information

**Your system prompt should include at minimum:**

```python
system_prompt = f"""You are an expert coding assistant working in {os.getcwd()}.

Available tools: shell (run commands), read_file, edit_file, create_file.

Rules:
1. Always read a file before editing it
2. Run tests after making changes
3. Explain what you're doing before each action
4. If a command fails, read the error and try to fix it

Platform: {sys.platform}
Python: {sys.version}
"""
```

**Recommendation:** Keep it short and specific. The LLM doesn't need a novel — it needs clear rules and context.

---

## Summary: Your Architecture

For a showcase project, here's the recommended architecture:

```
┌──────────────────────────────────────┐
│  CLI Entry Point (typer)              │
│  Parse args, load config, start loop │
└──────────────┬───────────────────────┘
               │
┌──────────────▼───────────────────────┐
│  Agent Loop                           │
│  while True:                          │
│    response = llm.chat(messages, tools)│
│    if tool_calls: execute + loop      │
│    else: display + break              │
└──────────────┬───────────────────────┘
               │
┌──────────────▼───────────────────────┐
│  Tool Handlers                        │
│  shell: subprocess.run()             │
│  read_file: open().read()            │
│  edit_file: find-and-replace         │
│  create_file: open().write()         │
└──────────────┬───────────────────────┘
               │
┌──────────────▼───────────────────────┐
│  Safety Layer                         │
│  Approval for commands + edits       │
│  Output truncation                   │
└──────────────┬───────────────────────┘
               │
┌──────────────▼───────────────────────┐
│  Display (rich / textual)             │
│  Markdown rendering                  │
│  Colored diffs                       │
│  Streaming text                      │
└──────────────────────────────────────┘
```

**Total lines for a great showcase: ~1000-2000 Python lines**
Compared to Codex's ~200,000+ Rust lines, but covers the core value proposition.
