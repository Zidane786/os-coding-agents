# Web UI Backend (FastAPI)

> **What is this?** How the FastAPI server powers the web UI --- REST endpoints for session management, WebSocket connections for real-time streaming, and session workers that run the agent.

---

## Architecture

```
Browser (React)     FastAPI Server        Session Worker
┌───────────┐      ┌──────────────┐      ┌──────────────┐
│  React App │◄────►│  WebSocket   │◄────►│  KimiSoul    │
│            │      │  endpoint    │      │  (subprocess) │
│            │      │              │      │              │
│  REST API  │◄────►│  API routes  │      │              │
└───────────┘      └──────────────┘      └──────────────┘
```

**Source:** `src/kimi_cli/web/`

## Starting the Web UI

```bash
kimi web
```

This launches:
1. A FastAPI server (via Uvicorn)
2. Serves the React frontend (static files)
3. Provides REST API endpoints
4. Handles WebSocket connections

## REST API Endpoints

**Source:** `src/kimi_cli/web/api/`

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/sessions` | GET | List all sessions for the working directory |
| `/api/sessions` | POST | Create a new session |
| `/api/sessions/{id}` | GET | Get session details |
| `/api/sessions/{id}` | DELETE | Delete a session |
| `/api/sessions/{id}/fork` | POST | Fork a session (branch from a point) |
| `/api/config` | GET | Get configuration |
| `/api/open-in` | POST | Open a file in the user's editor |

## WebSocket Endpoint

The real-time streaming connection:

```python
# Simplified from src/kimi_cli/web/app.py
@app.websocket("/ws/{session_id}")
async def websocket_endpoint(ws: WebSocket, session_id: str):
    await ws.accept()

    # 1. Validate authentication
    # 2. Replay wire.jsonl history (so the client sees past events)
    # 3. Send HistoryComplete signal
    # 4. Bridge WebSocket to session worker

    # Forward client messages to worker
    # Forward worker events to client
```

### WebSocket Flow

```
1. Client connects to /ws/{session_id}
        │
        ▼
2. Server replays wire.jsonl (past events)
        │ → TurnBegin, TextPart, ToolCall, ToolResult, ...
        │ → HistoryComplete
        │
        ▼
3. Client is caught up with history
        │
        ▼
4. User types a message
        │ → {"method": "prompt", "params": {"text": "Fix the bug"}}
        │
        ▼
5. Server forwards to session worker
        │
        ▼
6. Worker runs agent loop, streams events
        │ → TextPart, ToolCall, ApprovalRequest, ToolResult, ...
        │
        ▼
7. Server forwards events to WebSocket
        │
        ▼
8. Client renders in real-time
```

## Session Workers

**Source:** `src/kimi_cli/web/runner/worker.py`

Each active session runs in a separate subprocess (worker):

```python
class SessionWorker:
    """Manages a subprocess that runs the agent loop."""

    async def start(self, session_id: str):
        # Spawn a subprocess that runs the agent
        self._process = await asyncio.create_subprocess_exec(...)

    async def send_prompt(self, text: str):
        # Send user input to the worker via stdin
        ...

    async def read_events(self):
        # Read Wire events from worker via stdout
        ...
```

Workers communicate with the server via JSON-RPC over stdin/stdout, similar to the Wire JSON-RPC protocol.

## Authentication

**Source:** `src/kimi_cli/web/auth.py`

The web UI uses simple security measures:

- **LAN-only** --- Only accepts connections from localhost/LAN
- **Origin checking** --- Validates the request origin header
- **Session token** --- A timing-safe token comparison for API requests

## Session Forking

A unique feature: users can "fork" a session from any assistant response, creating a new conversation branch:

```
Original session:
  User: "Fix auth.py"
  Assistant: "I see two approaches..."   ← Fork from here
  Assistant: "I'll use approach A..."

Forked session:
  User: "Fix auth.py"
  Assistant: "I see two approaches..."
  User: "Use approach B instead"         ← New direction
```

## Why This Matters for Building Your Own

If you want a web UI for your agent:

1. **FastAPI + WebSocket** --- The standard choice for Python real-time web servers
2. **Subprocess workers** --- Keep each session isolated
3. **Replay history on connect** --- So the client sees past conversation
4. **JSON-RPC over WebSocket** --- A clean protocol for bidirectional communication
5. **Consider starting with terminal only** --- Add web UI as a second phase

---

**Next:** [02_frontend_react.md](./02_frontend_react.md) --- The React frontend
