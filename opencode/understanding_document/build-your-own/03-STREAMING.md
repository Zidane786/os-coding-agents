# Step 3: Streaming

This step adds real-time token display to your agent. Instead of waiting for the LLM to finish its entire response before showing anything, you display each token as it arrives. This is essential for good UX -- without streaming, users stare at a blank screen for 10-30 seconds wondering if anything is happening.

---

## Why Streaming Matters

LLM responses can take 5-60 seconds to generate. During that time:

- **Without streaming**: The user sees nothing. They do not know if the request is being processed, if it will be short or long, or if something went wrong.
- **With streaming**: The user sees the response forming word by word. They can start reading immediately, spot mistakes early, and feel confident the system is working.

Streaming also matters for tool calls. When the LLM decides to read a file, the user wants to see "Reading src/index.ts..." as soon as the tool call starts, not after it completes.

---

## How Streaming Works at the API Level

LLM APIs use **Server-Sent Events (SSE)** for streaming. The server sends a stream of events, each containing a small piece of the response:

```
event: text-delta
data: {"text": "Here"}

event: text-delta
data: {"text": " is"}

event: text-delta
data: {"text": " the"}

event: text-delta
data: {"text": " code"}

event: tool-call
data: {"toolName": "read", "args": {"file_path": "README.md"}}
```

The Vercel AI SDK abstracts this into an async iterable called `fullStream` that yields typed JavaScript objects:

```typescript
const result = streamText({ model, messages, tools })

for await (const chunk of result.fullStream) {
  // chunk.type tells you what kind of event this is
  switch (chunk.type) {
    case "text-delta":    // A piece of text
    case "tool-call":     // The LLM wants to invoke a tool
    case "tool-result":   // A tool has finished executing
    case "finish":        // The stream is complete
    // ... more event types
  }
}
```

---

## Stream Event Types

The `fullStream` from Vercel AI SDK emits these event types. OpenCode handles all of them in `SessionProcessor.create()` (in `packages/opencode/src/session/processor.ts`):

| Event Type | When It Fires | What It Contains |
|-----------|---------------|-----------------|
| `start` | Stream connection established | Nothing meaningful |
| `text-start` | LLM begins a text segment | Provider metadata |
| `text-delta` | Each token of text output | `{ text: string }` |
| `text-end` | Text segment complete | Provider metadata |
| `reasoning-start` | Thinking/reasoning begins | `{ id: string }` |
| `reasoning-delta` | Each token of reasoning | `{ id, text }` |
| `reasoning-end` | Thinking/reasoning complete | `{ id }` |
| `tool-input-start` | LLM begins emitting tool call args | `{ id, toolName }` |
| `tool-input-delta` | Partial tool call arguments | `{ id, delta }` |
| `tool-input-end` | Tool args fully received | `{ id }` |
| `tool-call` | Tool call ready to execute | `{ toolCallId, toolName, args }` |
| `tool-result` | Tool execution finished | `{ toolCallId, result }` |
| `tool-error` | Tool execution failed | `{ toolCallId, error }` |
| `start-step` | New LLM round-trip starting | -- |
| `finish-step` | LLM round-trip complete | `{ usage, finishReason }` |
| `finish` | Entire stream complete | -- |
| `error` | Stream-level error | `{ error }` |

---

## Minimal Streaming Implementation

Here is a minimal but complete streaming handler that processes all the important event types:

```typescript
import { streamText, tool } from "ai"
import { anthropic } from "@ai-sdk/anthropic"
import { z } from "zod"

const tools = { /* ... your tool definitions from Step 2 ... */ }

async function chat(messages: any[]) {
  const result = streamText({
    model: anthropic("claude-sonnet-4-20250514"),
    system: "You are a coding assistant.",
    messages,
    tools,
    maxSteps: 25,
  })

  for await (const chunk of result.fullStream) {
    switch (chunk.type) {
      // -- Text output --
      case "text-delta":
        process.stdout.write(chunk.textDelta)
        break

      // -- Reasoning/thinking (extended thinking models) --
      case "reasoning":
        // Some models emit thinking tokens. You can display them
        // dimmed or hidden based on user preference.
        process.stdout.write(`\x1b[2m${chunk.textDelta}\x1b[0m`)
        break

      // -- Tool calls --
      case "tool-call":
        console.log(`\n> Tool: ${chunk.toolName}`)
        console.log(`  Args: ${JSON.stringify(chunk.args, null, 2).slice(0, 200)}`)
        break

      case "tool-result":
        const output = chunk.result?.output ?? ""
        const preview = output.length > 200
          ? output.slice(0, 200) + "..."
          : output
        console.log(`  Result: ${preview}`)
        break

      case "tool-error":
        console.error(`  Error: ${chunk.error}`)
        break

      // -- Step boundaries --
      case "finish-step":
        // This fires after each LLM round-trip. Useful for tracking
        // token usage and knowing when tool execution is complete.
        break

      case "error":
        console.error(`\nStream error: ${chunk.error}`)
        break
    }
  }
  console.log() // newline after response
}
```

---

## How OpenCode Handles Streaming

OpenCode's stream processing lives in `SessionProcessor` (`packages/opencode/src/session/processor.ts`). It is more complex than the minimal example because it:

1. Persists every event to the database (so the UI can render them)
2. Tracks tool call state across multiple events
3. Handles retries on transient errors
4. Detects doom loops (same tool called with same args 3+ times)
5. Manages snapshots for undo/redo

Here is the annotated structure:

```typescript
// Simplified from packages/opencode/src/session/processor.ts
export namespace SessionProcessor {
  export function create(input: {
    assistantMessage: MessageV2.Assistant
    sessionID: string
    model: Provider.Model
    abort: AbortSignal
  }) {
    // Track in-progress tool calls by their callID
    const toolcalls: Record<string, MessageV2.ToolPart> = {}
    let attempt = 0

    return {
      async process(streamInput: LLM.StreamInput) {
        while (true) {  // Retry loop for transient errors
          try {
            let currentText: MessageV2.TextPart | undefined
            const stream = await LLM.stream(streamInput)

            for await (const value of stream.fullStream) {
              input.abort.throwIfAborted()

              switch (value.type) {
                case "start":
                  // Mark session as busy
                  SessionStatus.set(input.sessionID, { type: "busy" })
                  break

                // -- Reasoning tokens --
                case "reasoning-start":
                  // Create a ReasoningPart in the database
                  break
                case "reasoning-delta":
                  // Append text to the ReasoningPart
                  // Publish update so UI can render it
                  break
                case "reasoning-end":
                  // Finalize the ReasoningPart
                  break

                // -- Tool call lifecycle --
                case "tool-input-start":
                  // Create a ToolPart with status "pending"
                  toolcalls[value.id] = await Session.updatePart({
                    type: "tool",
                    tool: value.toolName,
                    callID: value.id,
                    state: { status: "pending", input: {}, raw: "" },
                  })
                  break

                case "tool-call":
                  // Update ToolPart to status "running"
                  // Check for doom loop (same tool+args 3 times)
                  break

                case "tool-result":
                  // Update ToolPart to status "completed" with output
                  break

                case "tool-error":
                  // Update ToolPart to status "error"
                  // If permission denied, may break the loop
                  break

                // -- Text output --
                case "text-start":
                  currentText = {
                    type: "text",
                    text: "",
                    time: { start: Date.now() },
                  }
                  break

                case "text-delta":
                  if (currentText) {
                    currentText.text += value.text
                    // Publish delta to UI for real-time display
                    await Session.updatePart({
                      part: currentText,
                      delta: value.text,
                    })
                  }
                  break

                case "text-end":
                  if (currentText) {
                    currentText.text = currentText.text.trimEnd()
                    await Session.updatePart(currentText)
                  }
                  currentText = undefined
                  break

                // -- Step lifecycle --
                case "start-step":
                  // Take a snapshot for undo
                  break

                case "finish-step":
                  // Record token usage and cost
                  // Check for context window overflow
                  break

                case "error":
                  throw value.error
              }
            }
          } catch (e) {
            // Retry logic for transient errors (rate limits, etc.)
            const error = MessageV2.fromError(e)
            const retry = SessionRetry.retryable(error)
            if (retry !== undefined) {
              attempt++
              const delay = SessionRetry.delay(attempt, error)
              await SessionRetry.sleep(delay, input.abort)
              continue  // Try again
            }
            // Non-retryable error: save and break
            input.assistantMessage.error = error
            break
          }

          // Clean up any tool calls that never completed
          // Return "continue" (tool calls pending), "stop", or "compact"
          return determineResult()
        }
      },
    }
  }
}
```

### Key patterns in OpenCode's stream handler

**1. Persisting every part**: Each text chunk, reasoning block, and tool call is saved to the database as a "Part" of the assistant message. This means the UI can always reconstruct the current state by reading parts from storage, and the data survives crashes.

**2. Delta publishing**: When text arrives incrementally, OpenCode publishes both the accumulated text and the delta (the new chunk). The UI uses the delta for efficient updates -- it appends to the existing text rather than re-rendering everything.

```typescript
// The updatePart overload for deltas
case "text-delta":
  if (currentText) {
    currentText.text += value.text
    await Session.updatePart({
      part: currentText,   // full part object
      delta: value.text,   // just the new chunk
    })
  }
  break
```

**3. Tool call state machine**: Each tool call goes through states:
```
pending -> running -> completed
                   -> error
```

The "pending" state means the LLM has started emitting tool call arguments but they are not yet complete. "Running" means the tool is executing. This allows the UI to show a spinner for in-progress tools.

**4. Doom loop detection**: If the same tool is called 3 times in a row with the same arguments, OpenCode asks the user for permission to continue. This prevents infinite loops where the LLM keeps retrying a failing operation.

```typescript
case "tool-call": {
  const parts = await MessageV2.parts(input.assistantMessage.id)
  const lastThree = parts.slice(-DOOM_LOOP_THRESHOLD)
  if (
    lastThree.length === DOOM_LOOP_THRESHOLD &&
    lastThree.every(
      (p) => p.type === "tool" &&
             p.tool === value.toolName &&
             JSON.stringify(p.state.input) === JSON.stringify(value.input),
    )
  ) {
    // Ask user for permission to continue
    await PermissionNext.ask({ permission: "doom_loop", ... })
  }
  break
}
```

**5. Error retry with exponential backoff**: Transient errors (HTTP 429 rate limits, 500 server errors, network timeouts) are retried with increasing delays. The session status shows "retry" so the UI can display a countdown.

---

## Handling Concurrent Tool Calls

Some models (particularly Claude) can emit multiple tool calls in a single response. The Vercel AI SDK handles this automatically -- the `tool-call` and `tool-result` events include a `toolCallId` to match calls with their results.

In the stream, concurrent tool calls look like:

```
tool-input-start  { id: "call_1", toolName: "read" }
tool-input-start  { id: "call_2", toolName: "read" }
tool-input-delta  { id: "call_1", delta: '{"file_' }
tool-input-delta  { id: "call_2", delta: '{"file_' }
tool-input-delta  { id: "call_1", delta: 'path": "a.ts"}' }
tool-input-end    { id: "call_1" }
tool-call         { toolCallId: "call_1", toolName: "read", args: {...} }
tool-input-delta  { id: "call_2", delta: 'path": "b.ts"}' }
tool-input-end    { id: "call_2" }
tool-call         { toolCallId: "call_2", toolName: "read", args: {...} }
tool-result       { toolCallId: "call_1", result: {...} }
tool-result       { toolCallId: "call_2", result: {...} }
```

Notice that `tool-input-delta` events for different calls are interleaved. This is why OpenCode tracks tool calls in a map keyed by ID:

```typescript
const toolcalls: Record<string, MessageV2.ToolPart> = {}

case "tool-input-start":
  toolcalls[value.id] = createToolPart(value)
  break

case "tool-call":
  const match = toolcalls[value.toolCallId]
  if (match) { /* update to running state */ }
  break

case "tool-result":
  const match = toolcalls[value.toolCallId]
  if (match) { /* update to completed state */ }
  delete toolcalls[value.toolCallId]  // cleanup
  break
```

---

## Challenges

### Partial JSON in tool arguments

Tool arguments arrive incrementally via `tool-input-delta` events. The raw delta is a partial JSON string:

```
delta: '{"file_'
delta: 'path": "'
delta: 'src/index'
delta: '.ts"}'
```

You cannot parse each delta individually -- you need to accumulate them and parse when `tool-input-end` arrives (or when `tool-call` fires with the complete, parsed args). The Vercel AI SDK handles this for you when using `tool()` definitions, but if you implement the loop manually, you need to buffer the partial JSON.

### Interleaved reasoning

Models with extended thinking (Claude with thinking enabled, o1) emit reasoning tokens between text tokens. The stream might look like:

```
reasoning-start
reasoning-delta: "Let me think about this..."
reasoning-delta: "The user wants to..."
reasoning-end
text-delta: "Here is..."
text-delta: " the solution:"
```

You need to handle these as separate display elements. OpenCode creates separate `ReasoningPart` and `TextPart` objects and renders them differently in the UI (reasoning is typically dimmed or collapsible).

### Error recovery during streaming

If the stream breaks mid-response (network error, provider outage), you have a partial response. OpenCode's approach:

1. Catch the error in the `try/catch` around the stream loop
2. Check if the error is retryable (rate limit, server error, timeout)
3. If retryable: increment attempt counter, wait with backoff, retry the entire `LLM.stream()` call
4. If not retryable: save the error to the message and break

```typescript
} catch (e) {
  const error = MessageV2.fromError(e, { providerID: input.model.providerID })
  const retry = SessionRetry.retryable(error)
  if (retry !== undefined) {
    attempt++
    const delay = SessionRetry.delay(attempt, error)
    SessionStatus.set(input.sessionID, {
      type: "retry",
      attempt,
      message: retry,
      next: Date.now() + delay,
    })
    await SessionRetry.sleep(delay, input.abort)
    continue  // retry the while(true) loop
  }
  // Non-retryable: save error and stop
  input.assistantMessage.error = error
}
```

### Abort handling

When the user cancels a request (Ctrl+C or UI cancel button), the abort signal fires. OpenCode checks for this at the top of each stream iteration:

```typescript
for await (const value of stream.fullStream) {
  input.abort.throwIfAborted()  // throws if cancelled
  // ... handle events
}
```

The abort signal is also passed to `streamText()` which closes the HTTP connection, and to tool executions which kill running processes.

---

## Minimal Terminal Display

For a basic terminal display during streaming, here is a pattern that handles text, tools, and reasoning:

```typescript
let isInTool = false

for await (const chunk of result.fullStream) {
  switch (chunk.type) {
    case "text-delta":
      if (isInTool) {
        console.log()  // newline after tool output
        isInTool = false
      }
      process.stdout.write(chunk.textDelta)
      break

    case "tool-call":
      isInTool = true
      const argsPreview = JSON.stringify(chunk.args).slice(0, 100)
      process.stdout.write(`\n\x1b[36m> ${chunk.toolName}\x1b[0m ${argsPreview}\n`)
      break

    case "tool-result":
      const output = chunk.result?.output ?? ""
      if (output.length > 500) {
        process.stdout.write(`  \x1b[2m${output.slice(0, 500)}...\x1b[0m\n`)
      } else if (output) {
        process.stdout.write(`  \x1b[2m${output}\x1b[0m\n`)
      }
      break

    case "reasoning":
      // Show thinking in dim italic
      process.stdout.write(`\x1b[2m\x1b[3m${chunk.textDelta}\x1b[0m`)
      break
  }
}
```

This uses ANSI escape codes for basic formatting:
- `\x1b[36m` -- cyan (for tool names)
- `\x1b[2m` -- dim (for tool output and reasoning)
- `\x1b[3m` -- italic (for reasoning)
- `\x1b[0m` -- reset

---

## Exercises

1. **Add a spinner**: While waiting for the first token, display a spinning character. Clear it when text starts arriving.

2. **Track token usage**: Use the `finish-step` event to accumulate input/output token counts. Display a summary after each response.

3. **Implement retry logic**: Add exponential backoff for HTTP 429 (rate limit) errors. Start with a 1-second delay and double it each retry, up to 30 seconds.

4. **Display a progress bar for tools**: When a bash command is running, show a timer counting the elapsed seconds.

---

## Next Step

With streaming working, the next step is to build a robust file editing tool. Simple write-the-whole-file approaches fail because LLMs make mistakes with exact string matching. OpenCode solves this with a cascade of fuzzy matching strategies.

Continue to [Step 4: File Editing with Diffs](./04-FILE-EDITING-WITH-DIFFS.md).
