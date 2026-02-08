# 08 -- Permission System

This document explains how OpenCode controls what tools an AI agent is allowed to use. It covers the rule model, the evaluation algorithm, agent-level permission presets, the interactive approval flow, persistence, and the error types that result from denied operations. By the end you will understand how a single tool call goes from "the LLM wants to run `bash rm -rf /`" to "the user sees a dialog and approves or rejects it."

---

## Table of Contents

1. [Why Permissions Matter](#1-why-permissions-matter)
2. [Core Concepts](#2-core-concepts)
3. [Data Model](#3-data-model)
4. [Rule Evaluation Algorithm](#4-rule-evaluation-algorithm)
5. [The Permission Flow](#5-the-permission-flow)
6. [Agent-Level Permission Presets](#6-agent-level-permission-presets)
7. [Default Permissions](#7-default-permissions)
8. [Pattern Matching](#8-pattern-matching)
9. [The "always" Reply and Persistence](#9-the-always-reply-and-persistence)
10. [Error Types](#10-error-types)
11. [Tool Disabling](#11-tool-disabling)
12. [Doom Loop Detection](#12-doom-loop-detection)
13. [Configuration](#13-configuration)
14. [Architecture Diagram](#14-architecture-diagram)
15. [If You Were Building This Yourself](#15-if-you-were-building-this-yourself)

---

## 1. Why Permissions Matter

An AI coding agent has access to powerful tools: file editing, shell commands, code search, web requests. Without a permission system, every tool call executes immediately. This is dangerous because:

- The LLM might edit files it should not touch (`.env`, credentials)
- It might run destructive shell commands
- It might get stuck in a loop calling the same tool repeatedly
- Different agents (build, explore, plan) should have different levels of power

OpenCode solves this with a rule-based permission system where every tool call is evaluated against a ruleset before execution. The ruleset is configurable, hierarchical, and supports interactive approval.

---

## 2. Core Concepts

| Concept | Description |
|---------|-------------|
| **Action** | What to do: `"allow"`, `"deny"`, or `"ask"` (prompt the user) |
| **Rule** | A triple: `(permission, pattern, action)` |
| **Ruleset** | An ordered array of Rules |
| **Permission** | A string identifying what is being requested (e.g., `"bash"`, `"edit"`, `"read"`) |
| **Pattern** | A glob string matching a specific argument (e.g., `"*.env"`, `"/tmp/*"`) |
| **Evaluation** | Find the last matching rule in the ruleset; if none match, default to `"ask"` |

---

## 3. Data Model

The permission system lives in `packages/opencode/src/permission/next.ts` inside the `PermissionNext` namespace.

### Action

Three possible outcomes for any permission check:

```typescript
export const Action = z.enum(["allow", "deny", "ask"])
```

- `"allow"` -- Proceed without asking the user
- `"deny"` -- Block the operation immediately (throws an error)
- `"ask"` -- Pause execution, show a dialog to the user, wait for their response

### Rule

A single permission rule:

```typescript
export const Rule = z.object({
  permission: z.string(),  // What operation (e.g., "bash", "edit", "read")
  pattern: z.string(),     // What argument pattern (e.g., "*.env", "/tmp/*")
  action: Action,          // What to do
})
```

### Ruleset

An ordered array of rules, evaluated in sequence:

```typescript
export const Ruleset = Rule.array()
```

The order matters. Rules are evaluated from first to last, and the **last matching rule wins**. This means later rules override earlier ones, similar to CSS specificity.

### Request

When a tool needs permission, it publishes a `Request`:

```typescript
export const Request = z.object({
  id: Identifier.schema("permission"),
  sessionID: Identifier.schema("session"),
  permission: z.string(),           // "bash", "edit", "read", etc.
  patterns: z.string().array(),     // The arguments to check (file paths, commands)
  metadata: z.record(z.string(), z.any()),  // Extra context for the UI
  always: z.string().array(),       // Patterns to save if user chooses "always"
  tool: z.object({                  // Which tool call triggered this
    messageID: z.string(),
    callID: z.string(),
  }).optional(),
})
```

### Reply

The user's response to a permission request:

```typescript
export const Reply = z.enum(["once", "always", "reject"])
```

- `"once"` -- Allow this specific call, do not remember
- `"always"` -- Allow this and all future calls matching the same pattern
- `"reject"` -- Deny this call (optionally with feedback message)

---

## 4. Rule Evaluation Algorithm

The `evaluate()` function is the core of the permission system:

```typescript
export function evaluate(
  permission: string,
  pattern: string,
  ...rulesets: Ruleset[]
): Rule {
  const merged = merge(...rulesets)
  const match = merged.findLast(
    (rule) =>
      Wildcard.match(permission, rule.permission) &&
      Wildcard.match(pattern, rule.pattern)
  )
  return match ?? { action: "ask", permission, pattern: "*" }
}
```

The algorithm:

1. **Merge all rulesets** into a single flat array (concatenation preserves order)
2. **Scan from end to start** using `findLast()` -- the last matching rule wins
3. **Match both fields**: the rule's `permission` pattern must match the requested permission, AND the rule's `pattern` must match the requested argument pattern
4. **Default**: if no rule matches, the action is `"ask"`

### Example Evaluation

Given this ruleset:

```
Rule 1: permission="*",    pattern="*",      action="allow"
Rule 2: permission="edit",  pattern="*.env",  action="ask"
Rule 3: permission="read",  pattern="*.env",  action="ask"
```

Evaluating `permission="edit", pattern="src/main.ts"`:
- Rule 1 matches (`*` matches anything)
- Rule 2 does not match (`*.env` does not match `src/main.ts`)
- Result: Rule 1 -> `"allow"`

Evaluating `permission="edit", pattern=".env.local"`:
- Rule 1 matches
- Rule 2 matches
- Result: Rule 2 (last match) -> `"ask"`

Evaluating `permission="bash", pattern="ls -la"`:
- Rule 1 matches
- Result: Rule 1 -> `"allow"`

---

## 5. The Permission Flow

Here is the complete flow when a tool call triggers a permission check:

```
  LLM decides to call a tool (e.g., bash with "rm -rf /tmp/cache")
       |
       v
  Tool's execute() calls ctx.ask({
    permission: "bash",
    patterns: ["rm -rf /tmp/cache"],
    ...
  })
       |
       v
  PermissionNext.ask() is called with the request + agent's ruleset
       |
       v
  For each pattern in request.patterns:
    evaluate(permission, pattern, ruleset, approved_rules)
       |
       +-- action = "allow" --> continue to next pattern
       |
       +-- action = "deny"  --> throw DeniedError (tool fails immediately)
       |
       +-- action = "ask"   --> publish Bus event (Event.Asked)
                                 |
                                 v
                            TUI receives event
                            Shows approval dialog to user
                                 |
                                 v
                            User chooses: once / always / reject
                                 |
                                 v
                            PermissionNext.reply() is called
                                 |
                                 +-- "once"   --> resolve promise (tool continues)
                                 |
                                 +-- "always" --> save rules to approved list
                                 |                resolve promise (tool continues)
                                 |                auto-resolve other pending requests
                                 |
                                 +-- "reject" --> reject promise (throw error)
                                                  reject ALL pending requests for this session
```

### The ask() Function

```typescript
export const ask = fn(
  Request.partial({ id: true }).extend({ ruleset: Ruleset }),
  async (input) => {
    const s = await state()
    const { ruleset, ...request } = input

    for (const pattern of request.patterns ?? []) {
      const rule = evaluate(request.permission, pattern, ruleset, s.approved)

      if (rule.action === "deny")
        throw new DeniedError(ruleset.filter(r =>
          Wildcard.match(request.permission, r.permission)
        ))

      if (rule.action === "ask") {
        const id = input.id ?? Identifier.ascending("permission")
        return new Promise<void>((resolve, reject) => {
          const info: Request = { id, ...request }
          s.pending[id] = { info, resolve, reject }
          Bus.publish(Event.Asked, info)
        })
      }

      if (rule.action === "allow") continue
    }
  },
)
```

Key detail: a permission request can have **multiple patterns** (e.g., a tool that reads multiple files). Each pattern is checked independently. If any pattern triggers "deny", the whole request fails. If any pattern triggers "ask", the user is prompted. All patterns must evaluate to "allow" for the tool to proceed without interruption.

### The reply() Function

```typescript
export const reply = fn(
  z.object({
    requestID: Identifier.schema("permission"),
    reply: Reply,
    message: z.string().optional(),
  }),
  async (input) => {
    const s = await state()
    const existing = s.pending[input.requestID]
    if (!existing) return
    delete s.pending[input.requestID]

    if (input.reply === "reject") {
      existing.reject(
        input.message
          ? new CorrectedError(input.message)
          : new RejectedError()
      )
      // Reject ALL other pending permissions for this session
      for (const [id, pending] of Object.entries(s.pending)) {
        if (pending.info.sessionID === sessionID) {
          delete s.pending[id]
          pending.reject(new RejectedError())
        }
      }
      return
    }

    if (input.reply === "once") {
      existing.resolve()
      return
    }

    if (input.reply === "always") {
      // Save new allow rules
      for (const pattern of existing.info.always) {
        s.approved.push({
          permission: existing.info.permission,
          pattern,
          action: "allow",
        })
      }
      existing.resolve()

      // Auto-resolve other pending requests that now pass
      for (const [id, pending] of Object.entries(s.pending)) {
        if (pending.info.sessionID !== sessionID) continue
        const ok = pending.info.patterns.every(
          pattern => evaluate(
            pending.info.permission, pattern, s.approved
          ).action === "allow"
        )
        if (!ok) continue
        delete s.pending[id]
        pending.resolve()
      }
    }
  },
)
```

Important behavior on "reject": when the user rejects a permission request, **all other pending permission requests for the same session are also rejected**. This prevents a cascade of approval dialogs when the user wants to stop the agent.

Important behavior on "always": after saving the new rules, the system re-evaluates all other pending requests for the same session. If any of them now pass (because the new rule covers them), they are automatically approved. This means approving `"edit *.ts"` might also auto-approve a pending request to edit `"src/index.ts"`.

---

## 6. Agent-Level Permission Presets

Each agent in OpenCode has its own ruleset that defines its default permissions. These are defined in `packages/opencode/src/agent/agent.ts`:

### Build Agent (the default)

The most permissive primary agent. Can use all tools, can ask questions, can enter plan mode:

```typescript
build: {
  permission: PermissionNext.merge(
    defaults,
    PermissionNext.fromConfig({
      question: "allow",
      plan_enter: "allow",
    }),
    user,
  ),
  mode: "primary",
}
```

### Plan Agent

Read-only mode for planning. Cannot edit anything except plan files:

```typescript
plan: {
  permission: PermissionNext.merge(
    defaults,
    PermissionNext.fromConfig({
      question: "allow",
      plan_exit: "allow",
      edit: {
        "*": "deny",
        ".opencode/plans/*.md": "allow",
      },
    }),
    user,
  ),
  mode: "primary",
}
```

### Explore Agent (subagent)

Strictly read-only. Can only use search and read tools:

```typescript
explore: {
  permission: PermissionNext.merge(
    defaults,
    PermissionNext.fromConfig({
      "*": "deny",           // Deny everything by default
      grep: "allow",         // Then allow specific tools
      glob: "allow",
      list: "allow",
      bash: "allow",
      webfetch: "allow",
      websearch: "allow",
      codesearch: "allow",
      read: "allow",
    }),
    user,
  ),
  mode: "subagent",
}
```

### General Agent (subagent)

Has most permissions except todo tools:

```typescript
general: {
  permission: PermissionNext.merge(
    defaults,
    PermissionNext.fromConfig({
      todoread: "deny",
      todowrite: "deny",
    }),
    user,
  ),
  mode: "subagent",
}
```

### Hidden Agents (compaction, title, summary)

Internal-only agents that cannot use any tools:

```typescript
compaction: {
  permission: PermissionNext.merge(
    defaults,
    PermissionNext.fromConfig({ "*": "deny" }),
    user,
  ),
  hidden: true,
}
```

---

## 7. Default Permissions

The base permission ruleset that all agents start from:

```typescript
const defaults = PermissionNext.fromConfig({
  "*": "allow",                    // Allow everything by default
  doom_loop: "ask",                // Ask user when loop detected
  external_directory: {
    "*": "ask",                    // Ask before touching files outside project
    "<truncation_dir>": "allow",   // Allow truncation output directory
    "<skill_dirs>": "allow",       // Allow skill directories
  },
  question: "deny",                // Deny question tool by default
  plan_enter: "deny",              // Deny plan mode entry by default
  plan_exit: "deny",               // Deny plan mode exit by default
  read: {
    "*": "allow",                  // Allow reading all files
    "*.env": "ask",                // But ask before reading .env files
    "*.env.*": "ask",              // And .env.* files
    "*.env.example": "allow",      // Except .env.example (safe to read)
  },
})
```

The `fromConfig()` helper converts the nested config format into a flat Ruleset:

```typescript
export function fromConfig(permission: Config.Permission) {
  const ruleset: Ruleset = []
  for (const [key, value] of Object.entries(permission)) {
    if (typeof value === "string") {
      ruleset.push({ permission: key, action: value, pattern: "*" })
      continue
    }
    // Nested: permission -> pattern -> action
    ruleset.push(
      ...Object.entries(value).map(([pattern, action]) =>
        ({ permission: key, pattern: expand(pattern), action })
      ),
    )
  }
  return ruleset
}
```

The `expand()` function resolves `~` and `$HOME` in patterns to the actual home directory path.

---

## 8. Pattern Matching

Pattern matching uses the `Wildcard.match()` utility (`packages/opencode/src/util/wildcard.ts`):

```typescript
export function match(str: string, pattern: string) {
  let escaped = pattern
    .replace(/[.+^${}()|[\]\\]/g, "\\$&")  // Escape regex special chars
    .replace(/\*/g, ".*")                    // * becomes .*
    .replace(/\?/g, ".")                     // ? becomes .

  // "ls *" matches both "ls" and "ls -la"
  if (escaped.endsWith(" .*")) {
    escaped = escaped.slice(0, -3) + "( .*)?"
  }

  return new RegExp("^" + escaped + "$", "s").test(str)
}
```

This is a glob-style matcher:
- `*` matches any sequence of characters (including none)
- `?` matches exactly one character
- All other characters are matched literally
- A trailing ` *` (space-star) is made optional, so `"ls *"` matches both `"ls"` and `"ls -la"`

### Examples

| Pattern | Input | Match? |
|---------|-------|--------|
| `*` | `anything` | Yes |
| `*.env` | `.env` | Yes |
| `*.env` | `.env.local` | No |
| `*.env.*` | `.env.local` | Yes |
| `*.env.example` | `.env.example` | Yes |
| `.opencode/plans/*.md` | `.opencode/plans/my-plan.md` | Yes |
| `.opencode/plans/*.md` | `src/readme.md` | No |
| `bash` | `bash` | Yes |
| `bash` | `edit` | No |

---

## 9. The "always" Reply and Persistence

When a user approves a permission request with "always", new rules are added to the in-memory `approved` list:

```typescript
if (input.reply === "always") {
  for (const pattern of existing.info.always) {
    s.approved.push({
      permission: existing.info.permission,
      pattern,
      action: "allow",
    })
  }
  // ...
}
```

The `always` field on the request specifies which patterns should be saved. This is set by the tool when it calls `ctx.ask()`:

```typescript
await ctx.ask({
  permission: "bash",
  patterns: ["rm -rf /tmp/cache"],
  always: ["rm *"],  // If approved "always", allow all "rm" commands
})
```

The tool author controls the granularity of what "always" means. A conservative tool might use the exact pattern (`["rm -rf /tmp/cache"]`), while a broader tool might use a wildcard (`["rm *"]`).

### Persistence

The approved rules are stored in the project state via `Storage.read/write`:

```typescript
const stored = await Storage.read<Ruleset>(
  ["permission", projectID]
).catch(() => [] as Ruleset)
```

However, the current code has a note indicating that persistence to disk is not yet enabled:

```typescript
// TODO: we don't save the permission ruleset to disk yet until there's
// UI to manage it
// await Storage.write(["permission", Instance.project.id], s.approved)
```

This means "always" approvals currently persist only for the lifetime of the process. They are lost when OpenCode restarts.

---

## 10. Error Types

Three error classes handle different rejection scenarios:

### RejectedError

The user clicked "reject" without providing feedback. The tool execution halts:

```typescript
export class RejectedError extends Error {
  constructor() {
    super("The user rejected permission to use this specific tool call.")
  }
}
```

### CorrectedError

The user rejected but provided a message explaining why or what to do instead. The LLM receives this feedback and can adjust:

```typescript
export class CorrectedError extends Error {
  constructor(message: string) {
    super(
      "The user rejected permission to use this specific tool call " +
      "with the following feedback: " + message
    )
  }
}
```

### DeniedError

The operation was automatically blocked by a config rule (no user interaction). The LLM is told which rules blocked it:

```typescript
export class DeniedError extends Error {
  constructor(public readonly ruleset: Ruleset) {
    super(
      "The user has specified a rule which prevents you from using " +
      "this specific tool call. Here are some of the relevant rules " +
      JSON.stringify(ruleset)
    )
  }
}
```

These error messages are designed to be read by the LLM. When a tool call fails with `CorrectedError`, the LLM sees the user's feedback in the error message and can try a different approach.

---

## 11. Tool Disabling

Before tools are even presented to the LLM, the permission system can remove tools entirely:

```typescript
const EDIT_TOOLS = ["edit", "write", "patch", "multiedit"]

export function disabled(tools: string[], ruleset: Ruleset): Set<string> {
  const result = new Set<string>()
  for (const tool of tools) {
    const permission = EDIT_TOOLS.includes(tool) ? "edit" : tool

    const rule = ruleset.findLast(r =>
      Wildcard.match(permission, r.permission)
    )
    if (!rule) continue
    if (rule.pattern === "*" && rule.action === "deny")
      result.add(tool)
  }
  return result
}
```

If a tool has a blanket `"deny"` rule (pattern is `"*"`), it is not included in the tool set sent to the LLM. This is how the explore agent only "sees" read-only tools -- all edit tools are removed before the LLM even knows they exist.

Note: edit-type tools (`edit`, `write`, `patch`, `multiedit`) all map to the `"edit"` permission. This means a single rule `edit: "deny"` blocks all four tools.

---

## 12. Doom Loop Detection

The `SessionProcessor` detects when the LLM is stuck calling the same tool with the same arguments repeatedly:

```typescript
const DOOM_LOOP_THRESHOLD = 3

// Inside tool-call handler:
const parts = await MessageV2.parts(assistantMessage.id)
const lastThree = parts.slice(-DOOM_LOOP_THRESHOLD)

if (
  lastThree.length === DOOM_LOOP_THRESHOLD &&
  lastThree.every(
    (p) =>
      p.type === "tool" &&
      p.tool === value.toolName &&
      p.state.status !== "pending" &&
      JSON.stringify(p.state.input) === JSON.stringify(value.input)
  )
) {
  await PermissionNext.ask({
    permission: "doom_loop",
    patterns: [value.toolName],
    sessionID: assistantMessage.sessionID,
    metadata: { tool: value.toolName, input: value.input },
    always: [value.toolName],
    ruleset: agent.permission,
  })
}
```

If the same tool is called 3 times in a row with identical arguments, the system triggers a `"doom_loop"` permission check. In the default ruleset, `doom_loop` is set to `"ask"`, so the user gets a dialog asking whether to continue.

---

## 13. Configuration

Users can customize permissions in `opencode.json`:

```json
{
  "permission": {
    "bash": "ask",
    "edit": {
      "*": "allow",
      "*.env": "deny",
      "package.json": "ask"
    },
    "external_directory": {
      "/tmp/*": "allow"
    }
  },
  "agent": {
    "build": {
      "permission": {
        "bash": "allow"
      }
    }
  }
}
```

User-defined permissions are merged after the defaults but before agent-specific overrides. The merge order is:

```
  1. defaults              (base permissions for all agents)
  2. agent-specific rules  (e.g., plan agent denies edit)
  3. user config rules     (from opencode.json "permission")
```

For agent configuration, permissions are additionally merged:

```
  Agent ruleset = merge(agent.permission, session.permission)
```

Where `session.permission` comes from per-session overrides (e.g., API callers can set permissions when creating a prompt).

---

## 14. Architecture Diagram

```
  Tool calls ctx.ask()
       |
       v
  +----------------------------------------------+
  |  PermissionNext.ask()                        |
  |                                               |
  |  For each pattern:                            |
  |    evaluate(permission, pattern,              |
  |             agentRuleset, approvedRules)      |
  |                                               |
  |    +-- "allow" --> continue                   |
  |    |                                          |
  |    +-- "deny"  --> throw DeniedError          |
  |    |                                          |
  |    +-- "ask"   --> create Promise             |
  |                    store in pending map        |
  |                    publish Bus event           |
  +----------------------------------------------+
                         |
                         v
  +----------------------------------------------+
  |  TUI Permission Dialog                       |
  |                                               |
  |  "Agent wants to run: bash rm -rf /tmp/cache"|
  |                                               |
  |  [Once]  [Always]  [Reject]                  |
  +----------------------------------------------+
                         |
                         v
  +----------------------------------------------+
  |  PermissionNext.reply()                      |
  |                                               |
  |  "once"   --> resolve promise                 |
  |  "always" --> save rules, resolve,            |
  |               auto-resolve other pending      |
  |  "reject" --> reject promise,                 |
  |               reject all session pending      |
  +----------------------------------------------+

  Ruleset Merge Order:
  +-----------------------------------------------------+
  |  defaults (base)                                     |
  |    + agent overrides (build/plan/explore/etc.)       |
  |      + user config (opencode.json permission)        |
  |        + session overrides (per-session rules)       |
  |          + approved rules (from "always" replies)    |
  +-----------------------------------------------------+
  |  Rules evaluated: last matching rule wins            |
  +-----------------------------------------------------+
```

---

## 15. If You Were Building This Yourself

Here are the essential design decisions and components:

1. **Rule-based system**: Use an ordered list of `(permission, pattern, action)` triples. The "last match wins" approach is simple and composable. Later rules naturally override earlier ones.

2. **Three actions**: `allow`, `deny`, `ask`. Two of these are fire-and-forget. Only `ask` requires user interaction, which keeps the system responsive.

3. **Async approval**: When the system needs to ask, return a `Promise`. Store the resolve/reject callbacks. Publish an event for the UI. When the user responds, resolve or reject the promise. This cleanly pauses tool execution without blocking the event loop.

4. **Cascading reject**: When a user rejects one request, reject all pending requests for the same session. Users expect "stop" to mean "stop everything," not "stop this one thing and ask me about the next."

5. **Cascading always**: When a user approves "always," re-evaluate all pending requests. If the new rule covers them, auto-approve. This avoids redundant dialogs.

6. **Agent-level presets**: Each agent should have sensible defaults. An "explore" agent should never be able to edit files. A "plan" agent should only edit plan files. Define these as rulesets and merge them with defaults.

7. **Tool removal**: If a tool is blanket-denied for an agent, remove it from the tool set entirely. The LLM cannot call a tool it does not know about. This is more reliable than hoping the LLM respects permission errors.

8. **Loop detection**: Track the last N tool calls. If they repeat identically, ask the user. This catches infinite loops early.

9. **Error messages for the LLM**: Error messages should explain what happened and what the user said (for `CorrectedError`). The LLM can use this feedback to try a different approach.

10. **Glob matching**: Use simple glob patterns (`*`, `?`). They are familiar to developers, easy to implement, and sufficient for file paths and tool names.

The key files to study:
- `packages/opencode/src/permission/next.ts` -- The complete permission system
- `packages/opencode/src/agent/agent.ts` -- Agent definitions with permission rulesets
- `packages/opencode/src/util/wildcard.ts` -- The glob pattern matcher
- `packages/opencode/src/session/processor.ts` -- Doom loop detection and tool error handling
