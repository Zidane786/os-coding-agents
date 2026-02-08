# Streaming Visualization

> **What is this?** How the terminal UI renders streaming LLM responses in real-time --- the block system, content accumulation, tool call display, and the 10fps refresh cycle.

---

## The Challenge

LLM responses arrive token-by-token. The UI must:
1. Show text as it arrives (no waiting for the full response)
2. Seamlessly transition from text to tool calls and back
3. Show tool execution status (running, success, error)
4. Handle multiple tool calls in the same response
5. Not flicker or stutter during rapid updates

**Source:** `src/kimi_cli/ui/shell/visualize.py` (~766 lines)

## The Block System

The visualizer maintains an ordered list of "blocks" --- each representing a distinct visual element:

```
┌─────────────────────────────────────┐
│ _ContentBlock("I'll read the file") │  ← Text from LLM
├─────────────────────────────────────┤
│ _ToolCallBlock(ReadFile, running)   │  ← Tool executing
├─────────────────────────────────────┤
│ _ContentBlock("The bug is on...")   │  ← More text
├─────────────────────────────────────┤
│ _ToolCallBlock(StrReplace, pending) │  ← Awaiting approval
└─────────────────────────────────────┘
```

### _ContentBlock

Accumulates streaming text and renders as Rich Markdown:

```python
# Conceptual structure
class _ContentBlock:
    text: str = ""

    def append(self, new_text: str):
        self.text += new_text
        # Rich re-renders the full markdown on each update

    def render(self) -> Markdown:
        return Markdown(self.text)
```

Each `TextPart` event from the Wire appends to the current content block. The Rich `Live` display re-renders the markdown at up to 10fps.

### _ToolCallBlock

Shows a tool call with its status:

```
Running:   ⠋ Shell("ls -la")
Success:   ✓ Shell (exit code 0)
Error:     ✗ Shell (timeout after 60s)
Pending:   ⠋ StrReplaceFile (awaiting approval)
```

Tool arguments stream in character by character (using the partial JSON from the streaming response), so you can see what the LLM is asking the tool to do before the call is complete.

## The Event-to-Block Pipeline

```
Wire Event              Action                        Visual Result
─────────────────────────────────────────────────────────────────────
TextPart("I'll")     → Append to _ContentBlock     → "I'll"
TextPart(" read")    → Append to _ContentBlock     → "I'll read"
ToolCallPart(name)   → Create _ToolCallBlock       → ⠋ ReadFile(...)
ToolCallPart(args)   → Update arguments            → ⠋ ReadFile({"path":"a.py"})
ToolResult(ok)       → Mark block success          → ✓ ReadFile
TextPart("The bug")  → New _ContentBlock           → "The bug"
TextPart(" is...")   → Append to _ContentBlock     → "The bug is..."
```

## The Live Display Cycle

```python
# Simplified rendering loop
with Live(refresh_per_second=10, transient=True) as live:
    async for event in wire_subscription:
        update_blocks(event)  # Modify the block list

        # Compose all blocks into one renderable
        renderables = [block.render() for block in blocks]
        composed = Group(*renderables)

        live.update(composed)  # Rich refreshes at 10fps
```

The `transient=True` flag means the live display disappears when the turn ends, replaced by the final static output.

## Spinner Animation

During LLM "thinking" time (before any tokens arrive), a dots spinner provides visual feedback:

```
⠋ Thinking...
⠙ Thinking...
⠹ Thinking...
⠸ Thinking...
```

Rich handles the spinner animation within the `Live` context --- no manual frame management needed.

## Status Bar

At the bottom (or inline), the status bar shows:
- **Context usage** --- `78% context used` (from `StatusUpdate` events)
- **Token count** --- How many tokens were used in this step
- **Model name** --- Which LLM is being used

## Why This Matters for Building Your Own

For streaming visualization:

1. **Use Rich's `Live` context** --- It handles the refresh loop and terminal clearing
2. **Accumulate text, don't reprint** --- Keep a buffer and re-render the full markdown
3. **Show tool status** --- Spinners for running, checkmarks for success
4. **10fps is enough** --- Higher rates waste CPU without visible improvement
5. **Transient display** --- Clear the live display and print the final output statically

---

**Next:** [04_approval_dialog_in_terminal.md](./04_approval_dialog_in_terminal.md) --- How diff-based approval dialogs work in the terminal
