# Approval Dialog in Terminal

> **What is this?** How the terminal renders approval dialogs with colored diffs, keyboard navigation, and the Ctrl+E pager for full diff review.

---

## What the User Sees

When a tool requires approval, the streaming display pauses and shows:

```
╭─ StrReplaceFile wants to edit src/auth.py ────────╮
│                                                     │
│  @@ -10,4 +10,4 @@                                │
│   def authenticate(user):                           │
│  -    if user:                                      │  ← Red: removed
│  +    if user is not None:                          │  ← Green: added
│           return True                               │
│                                                     │
│  ▸ Approve    Always approve    Reject              │
│                                                     │
│  Ctrl+E to view full diff                           │
╰────────────────────────────────────────────────────╯
```

**Source:** `src/kimi_cli/ui/shell/visualize.py`

## The Approval Dialog Components

### 1. Header
Shows the tool name and what it wants to do: "StrReplaceFile wants to edit src/auth.py"

### 2. Diff Display
The `DiffDisplayBlock` is rendered with:
- **Red lines** (`-` prefix) --- Content being removed
- **Green lines** (`+` prefix) --- Content being added
- **Gray lines** (space prefix) --- Unchanged context (3 lines around changes)
- **Line numbers** --- On both old and new sides
- **File path** --- Which file is being modified

### 3. Shell Command Display
For the Shell tool, instead of a diff, the command is shown with syntax highlighting:
```
$ ls -la src/
```

### 4. Button Bar
Three options navigable with arrow keys:
- **Approve** (Enter) --- Execute this action
- **Always approve** --- Execute and auto-approve same action type for the rest of the session
- **Reject** (Escape) --- Cancel the action

### 5. Pager (Ctrl+E)
For large diffs that don't fit on screen, Ctrl+E opens a full-screen pager (like `less`) where the user can scroll through the entire diff.

## Keyboard Handling

| Key | Action |
|-----|--------|
| Left/Right arrows | Navigate between Approve/Always/Reject |
| Enter | Select the highlighted option |
| Escape | Reject (shortcut) |
| Ctrl+E | Open full diff in pager |

**Source:** `src/kimi_cli/ui/shell/keyboard.py`

## The Diff Truncation Strategy

When a diff is very long (many changes across the file):
1. Only the first few hunks (groups of changes) are shown inline
2. A message like "... and 5 more changes" appears
3. Ctrl+E shows the complete diff in a pager

This keeps the approval dialog compact while still allowing full review.

## Audio Bell

When an approval dialog appears, a terminal bell sound plays (`\a`). This alerts the user if they've looked away from the terminal.

## Multiple Pending Approvals

If multiple tool calls request approval simultaneously (e.g., multiple file edits):
1. They queue up in the approval system
2. The UI shows one at a time
3. "Always approve" applies to queued items of the same action type
4. "Reject" rejects all pending approvals and stops the turn

## Why This Matters for Building Your Own

The approval dialog is where safety meets usability:

1. **Always show what will happen** --- Diffs for edits, commands for shell
2. **Make approval fast** --- Arrow keys + Enter is quicker than typing "y"
3. **Provide escape hatches** --- Ctrl+E for full review, Escape for quick reject
4. **Auto-approve for repetitive tasks** --- "Always approve" saves time during large refactors
5. **Alert the user** --- A bell sound for when they're not watching

---

**Next:** [../08_communication_layer/01_the_wire_pattern.md](../08_communication_layer/01_the_wire_pattern.md) --- How the Wire decouples the agent from the UI
