# Step 7: Rich Terminal UI Experience

A coding agent can work through a plain REPL -- read input, print output, repeat. But a rich terminal UI transforms the experience: streaming text appears in real time, diffs are syntax-highlighted, tool calls show progress spinners, and dialogs let users pick models, switch sessions, and manage permissions without leaving the terminal.

This document covers the architectural choices, key components, and implementation patterns for building a terminal UI for your coding agent, using OpenCode's SolidJS + opentui approach as the reference.

---

## Options for Terminal UI Frameworks

Before diving into OpenCode's approach, here are the main options for building a terminal UI:

### Raw ANSI Codes

Write escape sequences directly: `\x1b[31m` for red text, `\x1b[2J` to clear the screen, `\x1b[H` to move the cursor home.

- **Pros:** Total control, zero dependencies, no framework overhead.
- **Cons:** Enormous effort. You must handle cursor positioning, scroll regions, text wrapping, color themes, resize events, and input parsing yourself. Maintenance burden grows with complexity.
- **Best for:** Simple output formatting, not full UIs.

### blessed / blessed-contrib

The classic Node.js terminal UI library. Provides widgets (boxes, lists, tables, forms) in an ncurses-like API.

- **Pros:** Mature, feature-rich, many widget types.
- **Cons:** Unmaintained since ~2018. No TypeScript types. Imperative API that becomes unwieldy for complex UIs. Does not support flexbox layout.
- **Best for:** Legacy projects or simple dashboards.

### ink (React for the terminal)

Uses React's component model and reconciler to render to the terminal. Components return JSX that gets laid out with Yoga (Facebook's flexbox engine) and rendered as ANSI output.

- **Pros:** Familiar React model. Hooks, state, effects all work. Yoga gives you flexbox layout. Active community.
- **Cons:** React's reconciliation overhead. No built-in widgets beyond `<Box>` and `<Text>`. You build everything from primitives.
- **Best for:** Teams already comfortable with React who want a modern, composable terminal UI.

### opentui (SolidJS for the terminal)

OpenCode's choice. Uses SolidJS's fine-grained reactivity with Yoga layout. SolidJS components compile to direct DOM (terminal buffer) updates without a virtual DOM diffing step.

- **Pros:** SolidJS's reactivity is more efficient than React's reconciliation for streaming UIs. No virtual DOM overhead. Fine-grained updates mean only changed text regions are re-rendered. Yoga flexbox layout.
- **Cons:** Smaller ecosystem than ink. Newer, less battle-tested.
- **Best for:** High-performance terminal UIs with lots of streaming content.

### Web-Based TUI via WebSocket

Run a web server, open a browser tab, render with HTML/CSS. The terminal just launches the browser.

- **Pros:** Full web rendering capabilities. CSS, images, interactive elements.
- **Cons:** Leaves the terminal. Feels disconnected. Requires a browser. Not a true terminal experience.
- **Best for:** When you need rich rendering that terminals cannot provide (e.g., image previews, interactive graphs).

---

## OpenCode's Architecture: SolidJS + opentui

OpenCode renders its entire UI using SolidJS components with opentui as the rendering layer. The architecture looks like this:

```
  Worker Thread                          Main Thread (TUI)
  ============                          ================

  Server (Hono)                         SolidJS App
  Session processing                    opentui renderer
  LLM streaming                         Yoga layout engine
  Tool execution                        Terminal output
  Storage                               Keyboard input
       |                                     |
       +-- RPC (Rpc module) -----------------+
       +-- SDK client (fetch over RPC) ------+
       +-- Event stream (SSE over RPC) ------+
```

### Worker Thread Separation

The server (LLM calls, tool execution, storage) runs in a **worker thread**. The TUI runs in the **main thread**. Communication happens via an RPC layer built on `Rpc`:

```typescript
// packages/opencode/src/cli/cmd/tui/thread.ts
function createWorkerFetch(client: RpcClient): typeof fetch {
  const fn = async (input: RequestInfo | URL, init?: RequestInit) => {
    const request = new Request(input, init)
    const body = request.body ? await request.text() : undefined
    const result = await client.call("fetch", {
      url: request.url,
      method: request.method,
      headers: Object.fromEntries(request.headers.entries()),
      body,
    })
    return new Response(result.body, {
      status: result.status,
      headers: result.headers,
    })
  }
  return fn as typeof fetch
}
```

The TUI uses an SDK client that sends HTTP requests to the server -- but instead of going over a network socket, the requests are serialized and sent through the worker thread's message channel. This gives clean separation: the UI never imports server code directly.

Events (message updates, permission requests, session changes) flow from the worker to the TUI through an event stream, also routed through RPC.

---

## Key UI Components

### The App Shell

The top-level component sets up providers (SolidJS context) and routes:

```typescript
// packages/opencode/src/cli/cmd/tui/app.tsx (simplified)
function App() {
  return (
    <ArgsProvider>
      <ThemeProvider>
        <SDKProvider>
          <SyncProvider>
            <LocalProvider>
              <KeybindProvider>
                <DialogProvider>
                  <RouteProvider>
                    <Switch>
                      <Match when={route() === "home"}><Home /></Match>
                      <Match when={route() === "session"}><Session /></Match>
                    </Switch>
                    {/* Dialogs rendered as overlays */}
                    <DialogModel />
                    <DialogSessionList />
                    <DialogThemeList />
                    <DialogHelp />
                    <DialogAgent />
                    <DialogMcp />
                    ...
                  </RouteProvider>
                </DialogProvider>
              </KeybindProvider>
            </LocalProvider>
          </SyncProvider>
        </SDKProvider>
      </ThemeProvider>
    </ArgsProvider>
  )
}
```

The provider hierarchy:

| Provider | Purpose |
|----------|---------|
| `ArgsProvider` | CLI arguments (project path, session ID, model) |
| `ThemeProvider` | Current theme colors, dark/light mode detection |
| `SDKProvider` | SDK client instance, fetch wrapper, event source |
| `SyncProvider` | Subscribes to server events, updates local state |
| `LocalProvider` | Local UI state (current session, messages, agents, models) |
| `KeybindProvider` | Keyboard shortcut registration and dispatch |
| `DialogProvider` | Dialog stack management (open, close, layer) |
| `RouteProvider` | Simple router (home screen vs. session view) |

### Message List

The session view renders a scrollable list of messages. Each message is rendered based on its role and parts:

- **User messages:** Show the user's text input, any attached files, and the per-turn summary (title, diff stats).
- **Assistant messages:** Stream text as it arrives, show reasoning blocks (collapsible), render tool calls with status indicators, display diffs for file edits.

Text streaming uses SolidJS signals. When a `message.part.updated` event arrives with a `delta`, the signal updates and only the affected text region re-renders.

### Prompt Input

The prompt at the bottom of the screen supports:

- **Multi-line editing** with a textarea-like component.
- **History** -- up/down arrows cycle through previous inputs, persisted to disk via `PromptHistoryProvider`.
- **Autocomplete** -- typing `@` triggers agent mention completion (e.g., `@explore`, `@plan`).
- **Stashing** -- save a draft and switch sessions without losing your input (`PromptStashProvider`).
- **Frecency** -- frequently and recently used completions are ranked higher (`FrecencyProvider`).
- **Keybindings** -- Enter to send, Shift+Enter for newline, Ctrl+C to cancel, etc.

### Dialog System

Dialogs are modal overlays rendered on top of the main UI. OpenCode uses a dialog stack so multiple dialogs can be layered.

Key dialogs:

| Dialog | Trigger | Purpose |
|--------|---------|---------|
| `DialogModel` | Ctrl+M | Pick a model from available providers |
| `DialogSessionList` | Ctrl+L | Switch between sessions |
| `DialogThemeList` | Ctrl+T | Change the color theme |
| `DialogHelp` | ? | Show keyboard shortcuts |
| `DialogAgent` | Ctrl+A | Switch between agents (build, plan, custom) |
| `DialogCommand` | / | Run a slash command |
| `DialogMcp` | -- | MCP server status and management |
| `DialogStatus` | -- | Show system status, diagnostics |
| `DialogSkill` | -- | Invoke a skill |

The permission dialog is special -- it appears automatically when the server publishes a `permission.asked` event and the user must respond before the agent can continue.

### Header and Footer

- **Header:** Shows the current session title, agent name, and model name.
- **Footer:** Shows keyboard shortcut hints, token usage for the current session, and cost information.

### Sidebar

An optional sidebar shows file changes for the current session (additions, deletions per file) or session history.

---

## Theme System

OpenCode ships with 30+ themes defined as configuration objects. Each theme specifies colors for:

- Primary, secondary, accent colors
- Background and foreground
- Borders and dividers
- Diff highlighting (additions in green, deletions in red)
- Syntax highlighting tokens

The `ThemeProvider` detects the terminal's background color (dark vs. light) on startup by sending an ANSI escape sequence (`\x1b]11;?\x07`) and parsing the response. It then selects an appropriate default theme.

Themes are hot-swappable -- the user can change themes via the dialog without restarting.

---

## Keybinding System

The `KeybindProvider` manages keyboard shortcuts. Keys are registered with a handler and optional context (e.g., only active when the prompt is focused):

Keybindings are configurable. The default set includes:

| Key | Action |
|-----|--------|
| Enter | Send message |
| Ctrl+C | Cancel current operation / Exit |
| Ctrl+M | Open model picker |
| Ctrl+L | Open session list |
| Ctrl+T | Open theme picker |
| Ctrl+A | Open agent picker |
| Ctrl+J | Toggle sidebar |
| Ctrl+N | New session |
| Ctrl+R | Revert last change |
| / | Slash command |
| Up/Down | Navigate history |

---

## Markdown Rendering in Terminal

The UI renders markdown-formatted text from the LLM, including:

- **Headers** -- rendered with bold and increased prominence.
- **Code blocks** -- syntax-highlighted with a distinct background color. The language tag (```typescript) drives the highlighter.
- **Inline code** -- rendered with a contrasting background.
- **Lists** -- bullet points and numbered lists with proper indentation.
- **Bold and italic** -- rendered using ANSI bold and italic attributes.
- **Links** -- underlined, with the URL shown if the terminal supports hyperlinks.

---

## Diff Display

When the agent edits a file, the UI shows a unified diff:

```
  src/index.ts
  @@ -10,3 +10,5 @@
   const app = express()
  -app.listen(3000)
  +const PORT = process.env.PORT || 3000
  +app.listen(PORT, () => {
  +  console.log(`Listening on ${PORT}`)
  +})
```

Additions are highlighted in green, deletions in red. The diff is computed by comparing the file state before and after the edit (using snapshots stored in `StepStartPart` and `StepFinishPart`).

---

## Real-Time Streaming

The most critical UI feature is real-time streaming of LLM output. Here is the data flow:

```
LLM API (SSE stream)
    |
    v
SessionProcessor (worker thread)
    |  - Creates/updates TextPart, ToolPart, ReasoningPart
    |  - Publishes message.part.updated events with delta
    |
    v
Event stream (RPC to main thread)
    |
    v
SyncProvider (main thread)
    |  - Receives events
    |  - Updates SolidJS signals
    |
    v
SolidJS reactivity
    |  - Signal changes trigger component re-renders
    |  - Only affected DOM (terminal buffer) regions update
    |
    v
opentui renderer
    |  - Yoga computes layout
    |  - Writes ANSI to stdout
```

SolidJS's fine-grained reactivity is particularly valuable here. When a single text delta arrives, only the text signal updates, which triggers a re-render of just that text node. React would re-render the entire component tree and diff the virtual DOM. For high-frequency streaming (tokens arriving every 10-50ms), this difference is significant.

---

## Building Your Own: Choosing an Approach

### If You Want the Fastest Path

Use **ink** (React for terminal). It has the largest community, the most examples, and React is familiar to most developers. Install with `npm install ink` and start writing JSX components.

```tsx
// Minimal ink example
import React from "react"
import { render, Box, Text } from "ink"

function App() {
  const [text, setText] = React.useState("")
  // ... subscribe to LLM stream, update text
  return (
    <Box flexDirection="column">
      <Text bold>Assistant:</Text>
      <Text>{text}</Text>
    </Box>
  )
}

render(<App />)
```

### If You Want Maximum Performance

Use **opentui** (SolidJS for terminal), as OpenCode does. SolidJS's compile-time reactivity avoids virtual DOM overhead, which matters for streaming UIs.

### If You Want Simplicity

Use **raw ANSI** with a simple line-by-line output. No framework, no layout engine. Just print text as it arrives. This works surprisingly well for a basic agent:

```typescript
// Minimal raw approach
process.stdout.write("\x1b[1mAssistant:\x1b[0m ")
for await (const chunk of llmStream) {
  process.stdout.write(chunk.text)
}
process.stdout.write("\n")
```

You lose layout, scrolling, dialogs, and diffs -- but you gain simplicity and zero dependencies.

### If You Want Rich Rendering

Use a **web-based UI** over WebSocket. Your server sends events; a browser-based frontend renders them with full CSS, syntax highlighting, image support, and interactive elements. This is what Cursor, Windsurf, and other IDE-integrated agents do.

---

## Building Your Own: Design Checklist

1. **Separate server from UI.** Run the LLM/tool logic in a worker thread or separate process. Connect via RPC or HTTP. This prevents long-running tool calls from blocking UI rendering.

2. **Use an event-driven data flow.** The server publishes events (message created, part updated, permission asked). The UI subscribes and reacts. Never have the UI poll the server.

3. **Stream text incrementally.** Do not wait for the full response. Send text deltas as they arrive. The UI should append characters in real time.

4. **Support multiple content types.** Text, diffs, tool call results, reasoning, and errors all need different rendering. A discriminated union of part types (as OpenCode does) gives you clean pattern matching in the renderer.

5. **Implement a dialog system.** At minimum you need: model picker, session switcher, permission approval, and help. A dialog stack lets you layer dialogs on top of each other.

6. **Make themes configurable.** Hard-coded colors break on terminals with unusual color schemes. Support both dark and light backgrounds. Detect the terminal background if you can.

7. **Handle terminal resize.** Subscribe to `SIGWINCH` (or use your framework's resize hook) and re-layout when the terminal size changes.

8. **Persist UI state.** Remember the user's theme choice, prompt history, and last session. Store this in a simple KV store or JSON file.

---

## Reference Files

| File | Purpose |
|------|---------|
| `packages/opencode/src/cli/cmd/tui/app.tsx` | Top-level App component, provider hierarchy, dialog registry |
| `packages/opencode/src/cli/cmd/tui/thread.ts` | TUI entry point, worker thread setup, RPC bridge |
| `packages/opencode/src/cli/cmd/tui/worker.ts` | Worker thread: server bootstrap, event forwarding |
| `packages/opencode/src/cli/cmd/tui/context/sdk.tsx` | SDK client provider (fetch and event stream over RPC) |
| `packages/opencode/src/cli/cmd/tui/context/sync.tsx` | Event subscription, local state updates from server events |
| `packages/opencode/src/cli/cmd/tui/context/local.tsx` | Local UI state: current session, messages, agents, models |
| `packages/opencode/src/cli/cmd/tui/context/theme.tsx` | Theme loading, dark/light detection, hot-swap |
| `packages/opencode/src/cli/cmd/tui/context/keybind.tsx` | Keyboard shortcut registration and dispatch |
| `packages/opencode/src/cli/cmd/tui/routes/session/index.tsx` | Session view: message list, prompt, header, footer |
| `packages/opencode/src/cli/cmd/tui/routes/session/permission.tsx` | Permission approval dialog |
| `packages/opencode/src/cli/cmd/tui/component/prompt/index.tsx` | Prompt input with history, autocomplete, stashing |
| `packages/opencode/src/cli/cmd/tui/component/dialog-model.tsx` | Model picker dialog |
| `packages/opencode/src/cli/cmd/tui/component/dialog-session-list.tsx` | Session list dialog |
| `packages/opencode/src/cli/cmd/tui/component/dialog-theme-list.tsx` | Theme picker dialog |
| `packages/opencode/src/cli/cmd/tui/ui/dialog.tsx` | Base dialog component and dialog stack management |
