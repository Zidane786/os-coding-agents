# D-Mail: Time Travel

> **What is this?** How the agent can "send a message to its past self" by reverting the conversation to an earlier checkpoint, enabling it to undo wrong decisions and try a different approach.

---

## The Concept

Named after Steins;Gate (an anime about sending messages to the past), D-Mail lets the agent:
1. Realize it made a wrong decision
2. Choose a checkpoint to revert to
3. Send a message to its "past self" about what to do differently
4. Continue from that earlier point with the new information

**Source:** `src/kimi_cli/soul/denwarenji.py`, `src/kimi_cli/tools/dmail/`, `src/kimi_cli/soul/kimisoul.py`

## How It Works

### Step 1: Checkpoints Are Created Automatically

During the agent loop, checkpoints are created at the start of each turn and step:

```python
# In _turn()
await self._checkpoint()  # checkpoint 0

# In _agent_loop() before each step
await self._checkpoint()  # checkpoint 1, 2, 3, ...
```

If the SendDMail tool is available, checkpoint messages are also visible to the LLM:
```
[system] CHECKPOINT 0
[user] Fix the bug in auth.py
[system] CHECKPOINT 1
[assistant] I'll read the file...
[system] CHECKPOINT 2
[assistant] Let me try approach A...
```

### Step 2: The Agent Calls SendDMail

When the agent realizes its approach isn't working:

```json
{
  "name": "SendDMail",
  "arguments": {
    "message": "Approach A didn't work because the file uses a different pattern. Try approach B instead: use the decorator pattern.",
    "checkpoint_id": 1
  }
}
```

### Step 3: DenwaRenji Stores the D-Mail

```python
# In src/kimi_cli/soul/denwarenji.py
class DenwaRenji:
    def send_dmail(self, dmail: DMail):
        if dmail.checkpoint_id >= self._n_checkpoints:
            raise DenwaRenjiError("There is no checkpoint with the given ID")
        self._pending_dmail = dmail
```

The D-Mail is stored but not processed yet. It waits until the current step finishes.

### Step 4: BackToTheFuture Exception

After the step completes, `_step()` checks for pending D-Mail:

```python
# In _step()
if dmail := self._denwa_renji.fetch_pending_dmail():
    raise BackToTheFuture(
        dmail.checkpoint_id,
        [Message(role="user", content=[
            system(
                "You just got a D-Mail from your future self. "
                "Please read the D-Mail and decide what to do next. "
                "D-Mail content:\n\n" + dmail.message
            )
        ])],
    )
```

### Step 5: Context Revert

The `_agent_loop()` catches `BackToTheFuture`:

```python
# In _agent_loop()
except BackToTheFuture as e:
    back_to_the_future = e

# After the step
if back_to_the_future is not None:
    # Revert context to the checkpoint
    await self._context.revert_to(back_to_the_future.checkpoint_id)
    await self._checkpoint()

    # Add the D-Mail as a hidden user message
    await self._context.append_message(back_to_the_future.messages)
    # Loop continues from this earlier point
```

### Step 6: Agent Continues with New Knowledge

The agent now has:
- The conversation history up to the checkpoint (everything after is gone)
- A new message from its "future self" explaining what went wrong
- It can now try a different approach

## The DenwaRenji Class

```python
class DenwaRenji:
    def __init__(self):
        self._pending_dmail: DMail | None = None
        self._n_checkpoints: int = 0

    def send_dmail(self, dmail: DMail):
        """Called by the SendDMail tool."""
        if self._pending_dmail is not None:
            raise DenwaRenjiError("Only one D-Mail at a time")
        self._pending_dmail = dmail

    def set_n_checkpoints(self, n: int):
        """Called by the soul to update available checkpoints."""
        self._n_checkpoints = n

    def fetch_pending_dmail(self) -> DMail | None:
        """Called by the soul after each step."""
        pending = self._pending_dmail
        self._pending_dmail = None
        return pending
```

## Visual Flow

```
Checkpoint 0 ──── User message
Checkpoint 1 ──── Step 1: Read file
Checkpoint 2 ──── Step 2: Try approach A (fails)
                   │
                   ├── Agent calls SendDMail(message="Try B", checkpoint_id=1)
                   │
                   ▼
Context reverts to Checkpoint 1
                   │
                   ├── Hidden message: "D-Mail from future: Try B"
                   │
Checkpoint 3 ──── Step 3: Try approach B (succeeds!)
```

## File Safety Note

D-Mail reverts the **conversation context** but NOT the filesystem. If the agent already edited files, those changes remain on disk. The D-Mail message should account for this ("Your future self already changed X, so start from there").

## Why This Matters for Building Your Own

D-Mail is an advanced feature, but the underlying concept is valuable:

1. **Checkpoints are cheap** --- Just a marker in the JSONL file
2. **Context revert is simple** --- Read the file up to the checkpoint
3. **The LLM decides when to revert** --- No complex heuristics needed
4. **Start without it** --- Focus on the core loop first, add time-travel later
5. **Consider simpler alternatives** --- A "clear recent context and retry" approach gives 80% of the benefit

---

**Next:** [../13_web_ui/01_backend_fastapi.md](../13_web_ui/01_backend_fastapi.md) --- The web UI backend
