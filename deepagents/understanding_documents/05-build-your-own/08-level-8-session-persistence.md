# Level 8: Session Persistence

> Prerequisite: [Level 7: Sub-Agents](07-level-7-sub-agents.md)
>
> Next: [Level 9: Codebase Indexing](09-level-9-codebase-indexing.md)

---

## Goal

Save and resume conversations across CLI restarts. By the end of this level,
your agent can pick up exactly where it left off -- even after closing the
terminal, rebooting, or switching machines.

---

## Why Persistence Matters

Coding sessions are not short. A developer might spend an hour working with
the agent on a complex refactor, close the terminal for lunch, and want to
resume afterwards. Without persistence, that entire conversation -- all the
context about what was changed, what was tried, what failed -- is gone.

Persistence also enables:
- **Session listing**: See all past conversations and jump back into any one
- **Crash recovery**: If the process dies, no work is lost
- **Multi-device**: Start on your laptop, continue on your desktop
- **Audit trail**: Review what the agent did in past sessions

---

## Storage Options

### SQLite (Recommended for CLIs)

SQLite is the best default choice for a CLI tool:
- **Single file**: The entire database is one file (e.g., `~/.deepagents/sessions.db`)
- **No server**: No database process to start, configure, or manage
- **ACID compliant**: Transactions are atomic -- no half-written states
- **Fast**: Handles millions of rows, more than enough for conversation history
- **Built-in**: Python has `sqlite3` in the standard library

### JSON Files

Simpler but less robust:
- Each session is a JSON file: `~/.deepagents/sessions/{thread_id}.json`
- Easy to inspect and debug (human-readable)
- No transactional guarantees (corruption possible on crash mid-write)
- Fine for prototyping, not recommended for production

### PostgreSQL

For multi-user or cloud deployments:
- Multiple agents/users can share the same database
- Required for web-based or team-oriented agent setups
- Overkill for a single-user CLI

---

## What to Persist

A complete checkpoint must include everything needed to reconstruct the
agent's state:

| Data | Why | Format |
|------|-----|--------|
| Message history | The full conversation (human, AI, tool messages) | Serialized message objects |
| Thread ID | Unique identifier for this session | UUID string |
| Agent state | Todos, file metadata, custom state | JSON blob |
| Metadata | Created time, last active, working directory | Key-value pairs |
| Checkpoint ID | Version of this state (for branching) | UUID string |

---

## Implementation

### The Checkpoint Pattern

The core idea is simple: after every agent step, serialize the full state
and save it. On resume, load the latest checkpoint and continue.

```python
import sqlite3
import json
from datetime import datetime, UTC

class SessionStore:
    """SQLite-based session persistence."""

    def __init__(self, db_path: str = "~/.deepagents/sessions.db"):
        self.db_path = os.path.expanduser(db_path)
        os.makedirs(os.path.dirname(self.db_path), exist_ok=True)
        self.conn = sqlite3.connect(self.db_path)
        self._init_tables()

    def _init_tables(self):
        self.conn.execute("""
            CREATE TABLE IF NOT EXISTS sessions (
                thread_id TEXT PRIMARY KEY,
                created_at TEXT NOT NULL,
                last_active TEXT NOT NULL,
                working_dir TEXT,
                title TEXT
            )
        """)
        self.conn.execute("""
            CREATE TABLE IF NOT EXISTS checkpoints (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                thread_id TEXT NOT NULL,
                checkpoint_id TEXT NOT NULL,
                state_json TEXT NOT NULL,
                created_at TEXT NOT NULL,
                FOREIGN KEY (thread_id) REFERENCES sessions(thread_id)
            )
        """)
        self.conn.commit()

    def save_checkpoint(self, thread_id: str, state: dict):
        """Save a checkpoint after an agent step."""
        now = datetime.now(UTC).isoformat()
        checkpoint_id = str(uuid4())

        # Serialize the full state (messages, todos, metadata)
        state_json = json.dumps(serialize_state(state))

        # Upsert session record
        self.conn.execute("""
            INSERT INTO sessions (thread_id, created_at, last_active)
            VALUES (?, ?, ?)
            ON CONFLICT(thread_id) DO UPDATE SET last_active = ?
        """, (thread_id, now, now, now))

        # Insert checkpoint
        self.conn.execute("""
            INSERT INTO checkpoints (thread_id, checkpoint_id, state_json, created_at)
            VALUES (?, ?, ?, ?)
        """, (thread_id, checkpoint_id, state_json, now))

        self.conn.commit()

    def load_latest(self, thread_id: str) -> dict | None:
        """Load the most recent checkpoint for a session."""
        row = self.conn.execute("""
            SELECT state_json FROM checkpoints
            WHERE thread_id = ?
            ORDER BY id DESC LIMIT 1
        """, (thread_id,)).fetchone()

        if row is None:
            return None
        return deserialize_state(json.loads(row[0]))

    def list_sessions(self) -> list[dict]:
        """List all sessions, most recent first."""
        rows = self.conn.execute("""
            SELECT thread_id, created_at, last_active, title
            FROM sessions ORDER BY last_active DESC
        """).fetchall()
        return [
            {"thread_id": r[0], "created": r[1], "last_active": r[2], "title": r[3]}
            for r in rows
        ]
```

### Serializing Messages

LangChain messages have a built-in serialization mechanism. The key is
handling all message types (Human, AI, Tool) and preserving tool call
metadata:

```python
from langchain_core.messages import (
    HumanMessage, AIMessage, ToolMessage, SystemMessage,
    messages_to_dict, messages_from_dict,
)

def serialize_state(state: dict) -> dict:
    """Serialize agent state for storage."""
    return {
        "messages": messages_to_dict(state["messages"]),
        "todos": state.get("todos", []),
        "metadata": state.get("metadata", {}),
    }

def deserialize_state(data: dict) -> dict:
    """Deserialize agent state from storage."""
    return {
        "messages": messages_from_dict(data["messages"]),
        "todos": data.get("todos", []),
        "metadata": data.get("metadata", {}),
    }
```

### Integrating with the Agent Loop

Hook persistence into the agent's execution so it saves automatically:

```python
async def run_agent_with_persistence(agent, session_store, thread_id, user_input):
    """Run the agent loop with automatic checkpointing."""
    # Load existing state or start fresh
    state = session_store.load_latest(thread_id)
    if state is None:
        state = {"messages": []}

    # Add new user message
    state["messages"].append(HumanMessage(user_input))

    # Stream agent execution
    async for event in agent.astream(state):
        # Display events to user (tool calls, text, etc.)
        display_event(event)

        # Save checkpoint after each step
        session_store.save_checkpoint(thread_id, event)

    return event  # final state
```

---

## Language-Specific Packages

### Python

| Package | Purpose |
|---------|---------|
| `sqlite3` (stdlib) | SQLite database access, no install needed |
| `langgraph.checkpoint.sqlite.aio.AsyncSqliteSaver` | LangGraph's async SQLite checkpointer |
| `langgraph.checkpoint.memory.MemorySaver` | In-memory checkpointer (for testing) |
| `langgraph.checkpoint.postgres` | PostgreSQL checkpointer |

### JavaScript

| Package | Purpose |
|---------|---------|
| `better-sqlite3` | Synchronous SQLite bindings (fast, no native build issues) |
| `drizzle-orm` | Lightweight ORM with SQLite support |
| `@langchain/langgraph-checkpoint` | LangGraph JS checkpoint interface |
| `sql.js` | Pure JS SQLite (no native deps, WASM-based) |

### Go

| Package | Purpose |
|---------|---------|
| `github.com/mattn/go-sqlite3` | CGo SQLite driver (most mature) |
| `modernc.org/sqlite` | Pure Go SQLite (no CGo, easier cross-compilation) |
| `gorm.io/gorm` | ORM with SQLite and Postgres support |
| `github.com/jmoiron/sqlx` | Extensions to `database/sql` for easier queries |

---

## CLI UX: Resume and Session Management

### The `--resume` Flag

The most common UX pattern: a `--resume` flag that continues the last
session or a specific one:

```bash
# Resume the most recent session
$ myagent --resume

# Resume a specific session by ID
$ myagent --resume abc123

# List all sessions
$ myagent sessions list

# Example output:
# ID        Last Active          Title
# abc123    2025-03-15 10:30    "Refactoring auth module"
# def456    2025-03-14 16:45    "Adding API endpoints"
# ghi789    2025-03-14 09:15    "Bug fix in parser"
```

### Implementation

```python
import argparse

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--resume", nargs="?", const="latest", default=None,
                        help="Resume a session (default: most recent)")
    parser.add_argument("prompt", nargs="?", help="Initial prompt")
    args = parser.parse_args()

    store = SessionStore()

    if args.resume:
        if args.resume == "latest":
            sessions = store.list_sessions()
            if not sessions:
                print("No sessions to resume.")
                return
            thread_id = sessions[0]["thread_id"]
        else:
            thread_id = args.resume

        state = store.load_latest(thread_id)
        if state is None:
            print(f"Session {thread_id} not found.")
            return

        print(f"Resuming session {thread_id}...")
        # Display recent message history for context
        for msg in state["messages"][-5:]:
            print(f"  [{msg.__class__.__name__}] {msg.content[:80]}...")
    else:
        thread_id = str(uuid4())
        state = None

    # Run the agent loop with the (possibly resumed) state
    run_agent_with_persistence(agent, store, thread_id, args.prompt)
```

---

## How Deep Agents Does It

Deep Agents uses LangGraph's built-in checkpointer system:

- **Checkpointer**: The `create_deep_agent()` function accepts a `checkpointer`
  parameter. When provided, LangGraph automatically saves state after every
  node execution.
- **SqliteSaver**: For CLI usage, Deep Agents uses `AsyncSqliteSaver` pointed at
  `~/.deepagents/sessions.db`.
- **MemorySaver**: For testing and ephemeral sessions, `MemorySaver` keeps
  everything in memory (no disk writes).
- **Thread ID**: Passed via LangGraph's `RunnableConfig`:
  ```python
  config = {"configurable": {"thread_id": "my-session-id"}}
  result = agent.invoke({"messages": [...]}, config=config)
  ```

The checkpointer handles all serialization, versioning, and state management
automatically. Resuming is as simple as invoking with the same thread ID.

---

## Common Pitfalls

1. **Not handling message serialization edge cases**: AIMessages with tool
   calls contain nested structures. Test that your serialization round-trips
   correctly for all message types.
2. **Growing database size**: Each checkpoint stores the full state. For very
   long sessions, consider pruning old checkpoints and keeping only the
   latest N per session.
3. **Concurrent writes**: If two processes try to write to the same SQLite
   file, you get locking issues. SQLite handles this with WAL mode, but be
   aware of it.
4. **Sensitive data**: Conversation history may contain API keys, passwords,
   or proprietary code. Ensure the database file has appropriate permissions
   (`chmod 600`).

---

## What You Learned

- Session persistence lets users resume conversations across restarts
- SQLite is the ideal storage for CLI tools: single file, no server, ACID
- Save full state (messages, todos, metadata) after every agent step
- LangGraph's checkpointer system handles this automatically when configured
- CLI UX patterns: `--resume` flag, session listing, recent history display

---

> Next: [Level 9: Codebase Indexing](09-level-9-codebase-indexing.md) -- Fast file discovery and content search.
