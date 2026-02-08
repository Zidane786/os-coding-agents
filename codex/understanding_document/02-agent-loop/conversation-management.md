# Conversation Management

## The Problem

LLMs have a limited context window (e.g., 128K tokens). Every message in the conversation — user messages, agent responses, tool calls, tool results — takes up space. A long coding session can easily exceed this limit.

Codex CLI manages this with three strategies: **history persistence**, **truncation**, and **compaction**.

---

## 1. History Persistence

### How Messages Are Stored

**File:** `codex-rs/core/src/message_history.rs`

Messages are stored in a JSON Lines file at `~/.codex/history.jsonl`. Each line is one entry:

```json
{"session_id":"abc-123","ts":1706745600,"text":"fix the bug in auth.rs"}
{"session_id":"abc-123","ts":1706745605,"text":"I'll read the file first..."}
```

**Key design choices:**
- **Append-only:** New messages are always appended, never overwritten. This prevents data loss from crashes.
- **Atomic writes:** Uses the `O_APPEND` flag, which guarantees writes up to `PIPE_BUF` bytes are atomic (no interleaving with other processes).
- **File locking:** Advisory locks prevent concurrent writes from corrupting the file.
- **Soft cap:** When the file exceeds a maximum size, it trims to 80% of the cap (removes oldest entries first).

### In-Memory History

During a session, the conversation is also kept in memory:
- `clone_history()` — Returns the full conversation for prompt construction
- `record_conversation_items()` — Adds new items
- `record_user_prompt_and_emit_turn_item()` — Logs a user message and notifies the UI

---

## 2. Truncation

### What Gets Truncated

**File:** `codex-rs/core/src/truncate.rs`

When individual messages or tool outputs are too large, they get truncated before being sent to the LLM.

**Truncation targets:**
- **Tool output:** Shell command output can be huge (think `npm install` or `cargo build`). Truncated to a configured limit.
- **File contents:** Large files read via `read_file` are capped at ~2000 lines.
- **Individual lines:** Lines longer than 500 characters are truncated.

**Truncation policies:**
```
Bytes(N)  — Hard limit of N bytes
Tokens(N) — Token budget of N tokens (estimated at ~4 bytes per token)
```

**How truncation works:**
1. Measures the content size
2. If under the limit: keeps it as-is
3. If over the limit: preserves the **prefix** and **suffix**, removes the middle
4. Adds a note like `[... 5000 lines omitted ...]`
5. Ensures cuts happen at UTF-8 character boundaries (never breaks a character)

### Why Prefix + Suffix?

The beginning of output often has important headers/setup, and the end often has the final result or error. The middle is usually repetitive. Keeping both ends gives the LLM the most useful context.

---

## 3. Compaction (Auto-Compact)

### When It Triggers

Compaction happens automatically when a sampling request fails because the conversation history exceeds the LLM's context window.

### How It Works

1. **Detect:** `run_sampling_request()` gets a "context too long" error
2. **Compact:** `auto_compact()` is called
3. **Ghost snapshot:** Old turns are compressed into a summary (a "ghost" that captures the key points without the full text)
4. **Remove detail:** The oldest detailed messages are removed from history
5. **Keep recent:** The most recent 2-3 turns are kept intact (the LLM needs recent context)
6. **Retry:** The sampling request is retried with the shorter history

### Example

**Before compaction (10 turns, 150K tokens):**
```
Turn 1: User asked about auth system (3K tokens)
Turn 2: Agent read 5 files (40K tokens)
Turn 3: User asked for refactor (2K tokens)
Turn 4: Agent refactored auth.rs (35K tokens)
Turn 5: User asked to fix test (2K tokens)
... (more turns)
Turn 10: User asked current question (5K tokens)
```

**After compaction (~80K tokens):**
```
[Ghost: Summary of turns 1-7 — discussed auth system, refactored auth.rs, fixed tests]
Turn 8: (kept in full)
Turn 9: (kept in full)
Turn 10: User asked current question (kept in full)
```

---

## 4. Session Resume & Fork

### Resume

**Command:** `codex resume`

Loads a previous session's conversation history and continues from where you left off.

**How it works:**
1. Reads session entries from `~/.codex/history.jsonl`
2. Filters by session ID
3. Rebuilds in-memory conversation state
4. Shows a picker UI if no session ID specified

**Options:**
- `codex resume` — Interactive picker
- `codex resume --last` — Resume the most recent session
- `codex resume <SESSION_ID>` — Resume a specific session

### Fork

**Command:** `codex fork`

Creates a new session that starts with the history of a previous session. Like branching in git — you diverge from a point in history.

**Use case:** "I liked where the agent was going in that session, but I want to try a different approach from turn 5 onwards."

---

## State Database

**File:** `codex-rs/core/src/state_db.rs`

Beyond JSONL files, Codex also uses SQLite for structured state:
- Session metadata (start time, working directory, model used)
- Turn metadata (token usage, duration)
- Configuration snapshots
- Feature flag states

This is separate from the conversation history — it's operational data, not message content.

---

## Key Takeaways for Building Your Own

1. **Start simple:** A Python list of message dicts is fine initially
2. **Add persistence early:** Save to a JSON file so sessions can resume
3. **Implement truncation:** You WILL hit context limits. Truncate tool output first.
4. **Defer compaction:** This is complex. Start by just keeping the last N messages.
5. **Token counting:** Use `tiktoken` (Python) for accurate counts, or estimate at 4 bytes/token

### Minimal Python Example

```python
class ConversationManager:
    def __init__(self, max_tokens=100_000):
        self.messages = []
        self.max_tokens = max_tokens

    def add(self, message):
        self.messages.append(message)
        self._maybe_truncate()

    def _maybe_truncate(self):
        """Remove oldest messages if over token limit."""
        while self._estimate_tokens() > self.max_tokens and len(self.messages) > 2:
            # Keep system message + most recent, remove oldest
            self.messages.pop(1)  # Remove second message (first after system)

    def _estimate_tokens(self):
        total_chars = sum(len(str(m)) for m in self.messages)
        return total_chars // 4  # Rough estimate

    def get_messages(self):
        return self.messages.copy()

    def save(self, path):
        with open(path, 'w') as f:
            json.dump(self.messages, f)

    def load(self, path):
        with open(path) as f:
            self.messages = json.load(f)
```

---

**Previous:** [Core Functions Glossary →](./core-functions-glossary.md) | **Next:** [LLM Connection →](../03-llm-client/llm-connection.md)
