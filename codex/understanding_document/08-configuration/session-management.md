# Session Management

## What Is a Session?

A session is one continuous conversation between you and the agent. It starts when you launch Codex and ends when you quit. Sessions can be persisted to disk and resumed later.

---

## Session Storage

### History File
**Location:** `~/.codex/history.jsonl`
**Format:** JSON Lines (one JSON object per line)

```json
{"session_id":"abc-123-def","ts":1706745600,"text":"fix the bug in auth.rs"}
{"session_id":"abc-123-def","ts":1706745605,"text":"I'll read the file first..."}
{"session_id":"abc-123-def","ts":1706745610,"text":"[tool:read_file] auth.rs contents..."}
```

**Design choices:**
- **Append-only:** Never overwrites, only appends. Safe against crashes.
- **Atomic writes:** Uses O_APPEND flag for atomic operations.
- **Soft cap:** Trims to 80% of max size when file gets too large.

### State Database
**Location:** `~/.codex/state.db` (SQLite)
**Stores:**
- Session metadata (ID, start time, working directory, model)
- Turn metadata (token usage, duration)
- Configuration snapshots
- Feature flag states at the time of the session

---

## Resume a Session

```bash
# Interactive picker — shows recent sessions
codex resume

# Resume the most recent session
codex resume --last

# Resume a specific session by ID
codex resume abc-123-def

# Only show sessions from current directory
codex resume            # default: filters by cwd

# Show all sessions globally
codex resume --all
```

**What happens:**
1. Load session entries from history.jsonl
2. Filter by session ID
3. Rebuild in-memory conversation state
4. Continue from where you left off

---

## Fork a Session

```bash
# Fork from a previous session
codex fork

# Fork a specific session
codex fork abc-123-def
```

**What happens:**
1. Load the original session's history
2. Create a **new** session ID
3. Copy the history into the new session
4. Continue from here — changes don't affect the original

**Use case:** "I liked the agent's approach up to turn 5, but want to try something different from there."

---

## Session Lifecycle

```
codex starts
    │
    ▼
Generate new session_id (UUID)
    │
    ▼
Load config, authenticate
    │
    ▼
Begin session
    │
    ├── User sends message → recorded in history
    ├── Agent responds → recorded in history
    ├── Tool calls → recorded in history
    ├── Tool results → recorded in history
    │
    ▼ (repeat for each turn)
    │
    ▼
User quits (Ctrl+D or exit)
    │
    ▼
Session data persisted to disk
    │
    ▼
Session can be resumed later with `codex resume`
```

---

## For Building Your Own

### Minimal Session Persistence (Python)

```python
import json
import uuid
import time
from pathlib import Path

HISTORY_FILE = Path.home() / ".myagent" / "history.jsonl"

class Session:
    def __init__(self, session_id=None):
        self.session_id = session_id or str(uuid.uuid4())
        self.messages = []

        if session_id:
            self._load()

    def add_message(self, role, content):
        entry = {
            "session_id": self.session_id,
            "ts": int(time.time()),
            "role": role,
            "content": content,
        }
        self.messages.append(entry)
        self._append(entry)

    def _append(self, entry):
        HISTORY_FILE.parent.mkdir(parents=True, exist_ok=True)
        with open(HISTORY_FILE, "a") as f:
            f.write(json.dumps(entry) + "\n")

    def _load(self):
        if not HISTORY_FILE.exists():
            return
        with open(HISTORY_FILE) as f:
            for line in f:
                entry = json.loads(line.strip())
                if entry["session_id"] == self.session_id:
                    self.messages.append(entry)

    @staticmethod
    def list_sessions():
        if not HISTORY_FILE.exists():
            return []
        sessions = {}
        with open(HISTORY_FILE) as f:
            for line in f:
                entry = json.loads(line.strip())
                sid = entry["session_id"]
                if sid not in sessions:
                    sessions[sid] = {"id": sid, "started": entry["ts"], "messages": 0}
                sessions[sid]["messages"] += 1
        return sorted(sessions.values(), key=lambda s: s["started"], reverse=True)
```

---

**Previous:** [Feature Flags →](./feature-flags.md) | **Next:** [Learning Path →](../09-build-your-own/learning-path.md)
