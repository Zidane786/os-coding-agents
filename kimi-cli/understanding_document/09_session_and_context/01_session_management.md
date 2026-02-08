# Session Management

> **What is this?** How sessions are created, stored, listed, and resumed. The session is the container for a conversation --- it tracks the working directory, conversation history, and wire event log.

---

## What Is a Session?

A session represents one conversation between a user and the agent within a specific working directory. It contains:
- A unique ID (UUID)
- The working directory path
- A conversation history file (`context.jsonl`)
- A wire event log file (`wire.jsonl`)
- A title (derived from the first user message)

**Source:** `src/kimi_cli/session.py`

## The Session Dataclass

```python
@dataclass(slots=True, kw_only=True)
class Session:
    id: str                    # UUID string
    work_dir: KaosPath         # Absolute path of the working directory
    work_dir_meta: WorkDirMeta # Metadata for this working directory
    context_file: Path         # Path to context.jsonl
    wire_file: WireFile        # Wire event logger
    title: str                 # Human-readable title
    updated_at: float          # Timestamp of last update
```

## Where Sessions Are Stored

Sessions live in a metadata directory, organized by working directory:

```
~/.local/share/kimi-code/          # or platform-appropriate data dir
├── kimi.json                       # Global metadata (maps work dirs to session IDs)
└── sessions/
    └── <md5_hash_of_work_dir>/    # One directory per working directory
        ├── <uuid>/                 # One directory per session
        │   ├── context.jsonl       # Conversation history
        │   └── wire.jsonl          # Wire event log
        └── <uuid>/
            ├── context.jsonl
            └── wire.jsonl
```

## Session Lifecycle

### Creating a New Session

```python
session = await Session.create(work_dir)
```

1. Canonicalize the working directory path
2. Load global metadata (`kimi.json`)
3. Get or create `WorkDirMeta` for this directory
4. Generate a UUID for the session
5. Create the session directory
6. Create an empty `context.jsonl` file
7. Initialize `WireFile` for `wire.jsonl`
8. Save metadata

### Resuming a Session (`--continue` or `-c`)

```python
session = await Session.continue_(work_dir)
```

1. Load global metadata
2. Find the `last_session_id` for this working directory
3. Locate the session directory
4. Return the Session object with paths to existing files

The context is then restored in the Soul initialization:

```python
context = Context(file_backend=session.context_file)
restored = await context.restore()  # Reads context.jsonl line by line
```

### Listing Sessions

```python
sessions = await Session.list(work_dir)
```

Returns all sessions for a working directory, sorted by `updated_at` (newest first). Empty sessions are filtered out.

### Finding a Specific Session

```python
session = await Session.find(work_dir, session_id)
```

Looks up a session by its UUID.

## Session Title

The title is derived from the first user message:

```python
async def refresh(self):
    async for record in self.wire_file.iter_records():
        wire_msg = record.to_wire_message()
        if isinstance(wire_msg, TurnBegin):
            title = shorten(
                Message(role="user", content=wire_msg.user_input).extract_text(" "),
                width=50,
            )
            self.title = f"{title} ({self.id})"
            return
```

For example, if the first message is "Fix the authentication bug in the login flow", the title would be `"Fix the authentication bug in the login... (a1b2c3d4)"`.

## Session Metadata

The global metadata file (`kimi.json`) tracks:

```python
class WorkDirMeta:
    sessions_dir: Path       # Where sessions for this work dir are stored
    last_session_id: str     # Most recent session (for --continue)
```

This enables the `--continue` flag to resume without specifying a session ID.

## Why This Matters for Building Your Own

Session management enables a critical feature: **resumable conversations**. Without it, every time the user restarts the CLI, they lose all context.

Key decisions:
1. **Storage format** --- JSONL is simple and appendable (no need to rewrite the whole file)
2. **Session discovery** --- Organize by working directory so `--continue` works naturally
3. **Metadata** --- A small index file maps working directories to their latest session
4. **Wire logging** --- Separate from context; enables replay and debugging

---

**Next:** [02_context_and_history.md](./02_context_and_history.md) --- How conversation history is persisted and restored
