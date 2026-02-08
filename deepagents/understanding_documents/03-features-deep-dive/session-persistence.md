# Session Persistence

The session persistence system enables conversations to be saved and resumed across
CLI invocations. It uses LangGraph's checkpointing infrastructure backed by SQLite
for durable storage, with thread IDs as the primary key for conversation identification.

**Source files:**
- `libs/cli/deepagents_cli/sessions.py` (thread management and SQLite operations)
- `libs/cli/deepagents_cli/agent.py` (checkpointer setup)
- `libs/cli/deepagents_cli/main.py` (resume flow and CLI arguments)

## Overview

Every conversation in the Deep Agents CLI is identified by a thread ID -- an 8-character
hexadecimal string (e.g., `a1b2c3d4`). When a checkpointer is configured, the full
agent state (messages, tool call history, middleware state) is saved after each step.
Users can resume a previous conversation by providing the thread ID.

## SQLite Checkpointing

### AsyncSqliteSaver

The CLI uses LangGraph's `AsyncSqliteSaver` for persistent sessions. The checkpointer
is obtained via the `get_checkpointer()` context manager in
**sessions.py:310-318**:

```python
@asynccontextmanager
async def get_checkpointer() -> AsyncIterator[AsyncSqliteSaver]:
    async with AsyncSqliteSaver.from_conn_string(str(get_db_path())) as checkpointer:
        yield checkpointer
```

### Database Location

The SQLite database is stored at a fixed location:

```
~/.deepagents/sessions.db
```

The `get_db_path()` function at **sessions.py:55-63** ensures the parent directory
exists:

```python
def get_db_path() -> Path:
    db_dir = Path.home() / ".deepagents"
    db_dir.mkdir(parents=True, exist_ok=True)
    return db_dir / "sessions.db"
```

### Database Schema

LangGraph's checkpointer automatically creates and manages two tables:

| Table | Purpose |
|-------|---------|
| `checkpoints` | Stores serialized graph state snapshots |
| `writes` | Stores incremental state writes (used with certain durability modes) |

The `checkpoints` table contains:
- `thread_id`: The conversation identifier.
- `checkpoint_id`: Auto-incrementing ID for ordering.
- `checkpoint`: Serialized state blob.
- `type`: Serialization type indicator.
- `metadata`: JSON metadata including `agent_name` and `updated_at`.

## Thread ID Management

### Generation

New thread IDs are generated using the `generate_thread_id()` function at
**sessions.py:66-72**:

```python
def generate_thread_id() -> str:
    return uuid.uuid4().hex[:8]
```

This produces 8-character hex strings like `a1b2c3d4`, providing approximately
4 billion unique combinations (32 bits of entropy).

### Thread ID in LangGraph Config

The thread ID is passed to LangGraph via the `configurable` key in the runnable
config:

```python
config = {"configurable": {"thread_id": thread_id}}
result = agent.invoke({"messages": [...]}, config=config)
```

This is how the checkpointer knows which conversation to save/load state for.

## How State Is Serialized

LangGraph uses `JsonPlusSerializer` (from `langgraph.checkpoint.serde.jsonplus`)
to serialize agent state. The serialized data includes:

1. **channel_values**: The core state channels, including:
   - `messages`: The full message array (HumanMessage, AIMessage, ToolMessage, etc.)
   - Middleware state (memory contents, skills metadata, etc.)
   - Todo list state
2. **channel_versions**: Version tracking for each state channel.
3. **versions_seen**: Version information for dependency tracking.

The serialization preserves LangChain message types, tool calls, and all associated
metadata. Private state attributes (marked with `PrivateStateAttr`) are not included
in the serialized checkpoint.

## Resume Mechanism

### CLI Resume Flow

The resume flow is implemented in `libs/cli/deepagents_cli/main.py`:

1. **Resume most recent:** `deepagents -r` (no thread ID) loads the most recent thread:
   ```python
   thread_id = asyncio.run(get_most_recent(agent_filter))
   ```

2. **Resume specific thread:** `deepagents -r a1b2c3d4` loads the specified thread:
   ```python
   if asyncio.run(thread_exists(args.resume_thread)):
       thread_id = args.resume_thread
       is_resumed = True
   ```

3. **Fuzzy matching:** If an exact match is not found, the CLI searches for threads
   with matching prefixes via `find_similar_threads()` at **sessions.py:261-286**:
   ```python
   async def find_similar_threads(thread_id: str, limit: int = 3) -> list[str]:
       query = "SELECT DISTINCT thread_id FROM checkpoints WHERE thread_id LIKE ?"
       prefix = thread_id + "%"
   ```

### State Restoration

When resuming, the checkpointer automatically:

1. Loads the latest checkpoint for the given `thread_id`.
2. Deserializes the message array and all state channels.
3. The agent continues from exactly where it left off.

No special code is needed for restoration -- LangGraph's `create_agent` (which
`create_deep_agent` wraps) handles this transparently when a checkpointer is
configured and a matching `thread_id` is provided.

### Agent Name Association

Each thread stores the agent name in checkpoint metadata. This allows:

- Filtering threads by agent: `list_threads(agent_name="default")`
- Detecting agent mismatch on resume: `get_thread_agent(thread_id)`

The metadata is stored as JSON in the `metadata` column of the `checkpoints` table
and accessed via `json_extract(metadata, '$.agent_name')`.

## InMemorySaver for Ephemeral Sessions

When no persistent checkpointer is provided, the CLI falls back to `InMemorySaver`:

```python
from langgraph.checkpoint.memory import InMemorySaver

final_checkpointer = checkpointer if checkpointer is not None else InMemorySaver()
```

**Source:** `libs/cli/deepagents_cli/agent.py` line 590

`InMemorySaver` keeps state in a Python dictionary. It:
- Works for within-session state management (e.g., HITL interrupt/resume cycles).
- Does **not** persist across CLI invocations.
- Is used when running without the `--resume` flag or in automated/test scenarios.

## Thread Operations

The sessions module provides several thread management operations:

### list_threads (sessions.py:86-147)

Lists threads with optional agent name filter and message count:

```python
threads = await list_threads(agent_name="default", limit=20, include_message_count=True)
# Returns: [{"thread_id": "a1b2c3d4", "agent_name": "default",
#            "updated_at": "2025-03-15T...", "message_count": 42}]
```

### get_most_recent (sessions.py:192-219)

Returns the most recent thread ID, optionally filtered by agent:

```python
thread_id = await get_most_recent(agent_name="default")
```

### thread_exists (sessions.py:244-258)

Checks if a thread exists in the database:

```python
exists = await thread_exists("a1b2c3d4")
```

### delete_thread (sessions.py:289-307)

Removes a thread and its associated writes:

```python
deleted = await delete_thread("a1b2c3d4")
```

This deletes from both the `checkpoints` and `writes` tables.

### Message Counting

The `_count_messages_from_checkpoint()` function at **sessions.py:150-189** counts
messages by deserializing the most recent checkpoint blob:

```python
data = serde.loads_typed((type_str, checkpoint_blob))
channel_values = data.get("channel_values", {})
messages = channel_values.get("messages", [])
return len(messages)
```

This approach is necessary because messages are stored inside the serialized
checkpoint blob, not in a separate indexed column.

## Persistence Flow Diagram

```
  New conversation                    Resume conversation
       |                                    |
       v                                    v
  generate_thread_id()              get_most_recent() or
  -> "a1b2c3d4"                     thread_exists("a1b2c3d4")
       |                                    |
       v                                    v
  get_checkpointer()                get_checkpointer()
  -> AsyncSqliteSaver               -> AsyncSqliteSaver
       |                                    |
       v                                    v
  agent.invoke(                     agent.invoke(
    messages,                         messages,
    config={                          config={
      "configurable": {                 "configurable": {
        "thread_id": "a1b2c3d4"           "thread_id": "a1b2c3d4"
      }                                }
    }                                 }
  )                                 )
       |                                    |
       v                                    v
  State saved to                    Latest checkpoint loaded
  ~/.deepagents/sessions.db        -> messages restored
  after each step                   -> agent continues
       |
       v
  On exit, show:
  "deepagents -r a1b2c3d4"
```

## CLI Commands

The CLI exposes thread management through subcommands:

| Command | Description |
|---------|-------------|
| `deepagents threads list` | List all threads with message counts |
| `deepagents threads delete <id>` | Delete a specific thread |
| `deepagents -r` | Resume most recent thread |
| `deepagents -r <id>` | Resume specific thread |

## aiosqlite Compatibility Patch

The sessions module includes a monkey-patch for aiosqlite compatibility at
**sessions.py:19-32**:

```python
if not hasattr(aiosqlite.Connection, "is_alive"):
    def _is_alive(self: aiosqlite.Connection) -> bool:
        return self._connection is not None
    aiosqlite.Connection.is_alive = _is_alive
```

This adds the `is_alive()` method required by `langgraph-checkpoint>=2.1.0`,
which expects this method on the connection object for health checking.

## Key Design Decisions

1. **SQLite over PostgreSQL:** SQLite is chosen for the CLI because it requires no
   external database server, making it zero-configuration for local use.

2. **8-char hex thread IDs:** Short enough to be user-friendly while providing
   sufficient entropy for local use.

3. **Agent name in metadata:** Stored as JSON in the checkpoint metadata column
   rather than a dedicated column, maintaining compatibility with LangGraph's
   checkpoint schema.

4. **Fallback to InMemorySaver:** Ensures the agent always has a working
   checkpointer, even without persistence. This is essential for HITL to work
   within a single session.
