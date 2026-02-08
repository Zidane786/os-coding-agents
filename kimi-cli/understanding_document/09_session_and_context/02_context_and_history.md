# Context and History

> **What is this?** How conversation history is stored, persisted to disk as JSONL, restored on session resume, and how checkpoints enable time-travel.

---

## What Is the Context?

The `Context` class (`src/kimi_cli/soul/context.py`) manages the conversation history --- the sequence of messages that gets sent to the LLM with each API call. It's the agent's "memory" of the conversation.

```python
class Context:
    def __init__(self, file_backend: Path):
        self._file_backend = file_backend   # Path to context.jsonl
        self._history: list[Message] = []   # In-memory message list
        self._token_count: int = 0          # Current token count
        self._next_checkpoint_id: int = 0   # For D-Mail time-travel
```

## The JSONL Format

Context is persisted as JSONL (JSON Lines --- see [Glossary](../GLOSSARY.md)). Each line is one record:

```jsonl
{"role": "user", "content": [{"type": "text", "text": "Fix the bug in auth.py"}]}
{"role": "_checkpoint", "id": 0}
{"role": "assistant", "content": [{"type": "text", "text": "I'll read the file."}]}
{"role": "tool", "content": [{"type": "text", "text": "def authenticate(user):..."}]}
{"role": "_usage", "token_count": 5432}
{"role": "assistant", "content": [{"type": "text", "text": "I see the issue..."}]}
```

### Record Types

| Role | Purpose |
|------|---------|
| `"user"` | User message |
| `"assistant"` | LLM response (text + tool calls) |
| `"tool"` | Tool execution result |
| `"_checkpoint"` | Metadata: checkpoint marker (for D-Mail) |
| `"_usage"` | Metadata: token count at this point |

The `_checkpoint` and `_usage` entries are metadata --- they don't get sent to the LLM. They're filtered out during restoration.

## Key Operations

### Appending Messages

```python
async def append_message(self, message: Message | Sequence[Message]):
    messages = [message] if isinstance(message, Message) else message
    self._history.extend(messages)

    async with aiofiles.open(self._file_backend, "a") as f:
        for msg in messages:
            await f.write(msg.model_dump_json(exclude_none=True) + "\n")
```

Messages are both added to the in-memory list and appended to the file. Using `aiofiles` (see [Glossary](../GLOSSARY.md)) keeps this non-blocking.

### Restoring from Disk

```python
async def restore(self) -> bool:
    async with aiofiles.open(self._file_backend) as f:
        async for line in f:
            line_json = json.loads(line)
            if line_json["role"] == "_usage":
                self._token_count = line_json["token_count"]
                continue
            if line_json["role"] == "_checkpoint":
                self._next_checkpoint_id = line_json["id"] + 1
                continue
            message = Message.model_validate(line_json)
            self._history.append(message)
    return True
```

On restore, metadata lines update internal state but are not added to the message history.

### Checkpointing

```python
async def checkpoint(self, add_user_message: bool):
    checkpoint_id = self._next_checkpoint_id
    self._next_checkpoint_id += 1

    async with aiofiles.open(self._file_backend, "a") as f:
        await f.write(json.dumps({"role": "_checkpoint", "id": checkpoint_id}) + "\n")

    if add_user_message:
        await self.append_message(
            Message(role="user", content=[system(f"CHECKPOINT {checkpoint_id}")])
        )
```

Checkpoints are created at the start of each turn and each step. When `add_user_message` is True (because SendDMail is available), a visible checkpoint message is added to the history so the LLM knows which checkpoint it's at.

### Reverting to a Checkpoint

```python
async def revert_to(self, checkpoint_id: int):
    # Rotate the current file (rename to .1, .2, etc. for safety)
    rotated = await next_available_rotation(self._file_backend)
    await aiofiles.os.replace(self._file_backend, rotated)

    # Rebuild context up to the specified checkpoint
    self._history.clear()
    self._token_count = 0
    self._next_checkpoint_id = 0

    async with (
        aiofiles.open(rotated) as old_file,
        aiofiles.open(self._file_backend, "w") as new_file,
    ):
        async for line in old_file:
            line_json = json.loads(line)
            if line_json["role"] == "_checkpoint" and line_json["id"] == checkpoint_id:
                break  # Stop here
            await new_file.write(line)
            # ... rebuild in-memory state
```

The old file is rotated (not deleted) for safety. The new file contains everything up to but not including the target checkpoint.

### Clearing (for Compaction)

```python
async def clear(self):
    rotated = await next_available_rotation(self._file_backend)
    await aiofiles.os.replace(self._file_backend, rotated)
    self._file_backend.touch()
    self._history.clear()
    self._token_count = 0
    self._next_checkpoint_id = 0
```

Similar to revert, but removes everything. Used during compaction to start fresh with the summarized context.

## Token Count Tracking

```python
async def update_token_count(self, token_count: int):
    self._token_count = token_count
    async with aiofiles.open(self._file_backend, "a") as f:
        await f.write(json.dumps({"role": "_usage", "token_count": token_count}) + "\n")
```

The token count is updated after each LLM call. This value is used to decide when compaction is needed.

## Why This Matters for Building Your Own

JSONL is an excellent format for conversation history:

1. **Append-only** --- Fast writes, no need to rewrite the file
2. **Line-by-line restoration** --- Easy to parse, memory-efficient
3. **Human-readable** --- You can inspect the file with a text editor
4. **Metadata alongside data** --- `_checkpoint` and `_usage` lines interleave with messages

Start with simple append and restore. Add checkpointing and revert when you implement time-travel features.

---

**Next:** [03_context_compaction.md](./03_context_compaction.md) --- How the LLM summarizes old messages when context gets too large
