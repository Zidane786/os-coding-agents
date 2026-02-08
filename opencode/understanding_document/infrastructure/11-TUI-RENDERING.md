# 11 - TUI Rendering

This document explains how OpenCode renders its terminal user interface. The TUI is not a traditional curses-style application -- it is built with **SolidJS** (a reactive UI framework normally used for web apps) and **opentui** (a terminal rendering engine that uses Yoga for flexbox layout). This architecture lets OpenCode use a declarative, component-based approach to build a rich terminal interface with themes, modal dialogs, syntax highlighting, and diff rendering.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [The Worker Thread Model](#2-the-worker-thread-model)
3. [Application Root and Provider Tree](#3-application-root-and-provider-tree)
4. [Routing](#4-routing)
5. [The SDK Context -- Connecting to the Backend](#5-the-sdk-context----connecting-to-the-backend)
6. [The Theme System](#6-the-theme-system)
7. [Keybinding System](#7-keybinding-system)
8. [The Session View -- Message Rendering](#8-the-session-view----message-rendering)
9. [Prompt Input and Autocomplete](#9-prompt-input-and-autocomplete)
10. [Dialog System](#10-dialog-system)
11. [Rendering Pipeline](#11-rendering-pipeline)
12. [Rebuilding This System](#12-rebuilding-this-system)

---

## 1. Architecture Overview

The TUI has three layers:

```
+-------------------------------------------------+
|  SolidJS Components (app.tsx, routes, dialogs)  |   <-- Declarative UI
+-------------------------------------------------+
|  opentui (@opentui/solid, @opentui/core)        |   <-- Terminal renderer
+-------------------------------------------------+
|  Yoga (flexbox layout engine)                   |   <-- Layout computation
+-------------------------------------------------+
|  Terminal (ANSI escape sequences)               |   <-- Output
+-------------------------------------------------+
```

**SolidJS** provides reactivity. When data changes (a new message arrives, a tool completes), SolidJS signals trigger re-rendering of only the affected components.

**opentui** converts the SolidJS component tree into terminal output. It uses Yoga (Facebook's flexbox engine, also used in React Native) to compute layout positions, then generates ANSI escape sequences for colors, positioning, and text attributes.

**Key insight:** The TUI is not a thin shell over an API. It runs the OpenCode server **in a worker thread** and communicates with it via RPC. The TUI itself is a client that connects to this local server using the same SDK that external clients would use.

---

## 2. The Worker Thread Model

The TUI uses a worker thread architecture defined in `packages/opencode/src/cli/cmd/tui/worker.ts`:

```typescript
// worker.ts -- runs in a Bun worker thread
await Log.init({ ... })

// Subscribe to global events and forward them via RPC
GlobalBus.on("event", (event) => {
  Rpc.emit("global.event", event)
})

// Start an event stream to forward server events to the TUI
const startEventStream = (directory: string) => {
  const sdk = createOpencodeClient({
    baseUrl: "http://opencode.internal",
    directory,
    fetch: fetchFn,  // Uses Server.App().fetch() directly, no HTTP
  })
  // Continuously stream events and forward via RPC
  while (!signal.aborted) {
    const events = await sdk.event.subscribe({}, { signal })
    for await (const event of events.stream) {
      Rpc.emit("event", event)
    }
  }
}

export const rpc = {
  // Proxy HTTP requests to the server without actually going through HTTP
  async fetch(input) {
    const request = new Request(input.url, { method: input.method, headers, body: input.body })
    const response = await Server.App().fetch(request)
    return { status: response.status, headers, body: await response.text() }
  },
  // Start a real HTTP server for external access
  async server(input) { ... },
  // Check for updates
  async checkUpgrade(input) { ... },
  // Reload configuration
  async reload() {
    Config.global.reset()
    await Instance.disposeAll()
  },
  // Clean shutdown
  async shutdown() { ... },
}

Rpc.listen(rpc)
```

The worker runs the full OpenCode server (bootstrap, config loading, MCP connections, etc.) and exposes an RPC interface. The main TUI thread sends requests to the worker, and the worker streams events back. This means the heavy lifting (LLM calls, file I/O, MCP communication) never blocks the UI thread.

---

## 3. Application Root and Provider Tree

The TUI entry point is the `tui()` function in `packages/opencode/src/cli/cmd/tui/app.tsx`:

```typescript
export function tui(input: { url: string; args: Args; directory?: string; ... }) {
  return new Promise<void>(async (resolve) => {
    const mode = await getTerminalBackgroundColor()  // Detect dark/light
    render(() => {
      return (
        <ErrorBoundary fallback={...}>
          <ArgsProvider {...input.args}>
            <ExitProvider onExit={onExit}>
              <KVProvider>
                <ToastProvider>
                  <RouteProvider>
                    <SDKProvider url={input.url} ...>
                      <SyncProvider>
                        <ThemeProvider mode={mode}>
                          <LocalProvider>
                            <KeybindProvider>
                              <PromptStashProvider>
                                <DialogProvider>
                                  <CommandProvider>
                                    <FrecencyProvider>
                                      <PromptHistoryProvider>
                                        <PromptRefProvider>
                                          <App />
                                        </PromptRefProvider>
                                      </PromptHistoryProvider>
                                    </FrecencyProvider>
                                  </CommandProvider>
                                </DialogProvider>
                              </PromptStashProvider>
                            </KeybindProvider>
                          </LocalProvider>
                        </ThemeProvider>
                      </SyncProvider>
                    </SDKProvider>
                  </RouteProvider>
                </ToastProvider>
              </KVProvider>
            </ExitProvider>
          </ArgsProvider>
        </ErrorBoundary>
      )
    }, {
      targetFps: 60,
      exitOnCtrlC: false,
      useKittyKeyboard: {},
      autoFocus: false,
    })
  })
}
```

This deeply nested provider tree is a standard SolidJS pattern (similar to React context providers). Each provider makes some piece of state or functionality available to all child components:

| Provider | Purpose |
|----------|---------|
| `ArgsProvider` | CLI arguments (model, agent, session ID) |
| `ExitProvider` | Application exit handling |
| `KVProvider` | Local key-value storage (preferences) |
| `ToastProvider` | Toast notification system |
| `RouteProvider` | Client-side routing (home, session) |
| `SDKProvider` | OpenCode SDK client for API calls |
| `SyncProvider` | Reactive data sync (sessions, messages, config) |
| `ThemeProvider` | Theme colors and syntax styles |
| `LocalProvider` | Local UI state (selected model, agent) |
| `KeybindProvider` | Keybinding parsing and matching |
| `PromptStashProvider` | Prompt stash (save/restore drafts) |
| `DialogProvider` | Modal dialog management |
| `CommandProvider` | Command palette registration |
| `FrecencyProvider` | Frecency-based ordering for commands |
| `PromptHistoryProvider` | Input history (arrow up/down) |

The `render()` call comes from `@opentui/solid` and starts the rendering loop at 60 FPS.

---

## 4. Routing

The TUI has two routes: **home** (session list / new session) and **session** (conversation view). Routing is handled by a simple SolidJS context:

```typescript
// In app.tsx
function App() {
  const route = useRoute()
  return (
    <box width={dimensions().width} height={dimensions().height} backgroundColor={theme.background}>
      <Switch>
        <Match when={route.data.type === "home"}>
          <Home />
        </Match>
        <Match when={route.data.type === "session"}>
          <Session />
        </Match>
      </Switch>
    </box>
  )
}
```

Navigation is done with `route.navigate()`:

```typescript
route.navigate({ type: "session", sessionID: "abc123" })
route.navigate({ type: "home" })
route.navigate({ type: "home", initialPrompt: { input: "...", parts: [] } })
```

---

## 5. The SDK Context -- Connecting to the Backend

The SDK context (`packages/opencode/src/cli/cmd/tui/context/sdk.tsx`) creates an OpenCode API client and sets up event streaming:

```typescript
export const { use: useSDK, provider: SDKProvider } = createSimpleContext({
  name: "SDK",
  init: (props) => {
    const sdk = createOpencodeClient({
      baseUrl: props.url,
      signal: abort.signal,
      directory: props.directory,
      fetch: props.fetch,
    })

    const emitter = createGlobalEmitter<{ [key in Event["type"]]: Extract<Event, { type: key }> }>()

    // Batch events for performance -- flush within 16ms
    const handleEvent = (event: Event) => {
      queue.push(event)
      if (timer) return
      if (Date.now() - last < 16) {
        timer = setTimeout(flush, 16)
        return
      }
      flush()
    }

    const flush = () => {
      const events = queue
      queue = []
      batch(() => {
        for (const event of events) {
          emitter.emit(event.type, event)
        }
      })
    }

    // Subscribe to SSE or use provided event source
    onMount(async () => {
      if (props.events) {
        const unsub = props.events.on(handleEvent)
        onCleanup(unsub)
        return
      }
      // Fall back to SSE polling loop
      while (true) {
        const events = await sdk.event.subscribe({}, { signal: abort.signal })
        for await (const event of events.stream) {
          handleEvent(event)
        }
      }
    })

    return { client: sdk, event: emitter, url: props.url }
  },
})
```

The batching logic is important for performance. When many events arrive in rapid succession (e.g., a tool producing lots of output), they are grouped into batches and emitted inside `batch()` (SolidJS's batching primitive), so the UI only re-renders once per batch instead of once per event.

Components subscribe to events like this:

```typescript
sdk.event.on("message.part.updated", (evt) => {
  // Handle message part update
})

sdk.event.on(SessionApi.Event.Error.type, (evt) => {
  toast.show({ variant: "error", message: "..." })
})
```

---

## 6. The Theme System

The theme system (`packages/opencode/src/cli/cmd/tui/context/theme.tsx`) is sophisticated. It supports 30+ built-in themes, custom themes, dark/light mode variants, and a special "system" theme that reads terminal ANSI colors.

### Built-in Themes

Each theme is a JSON file with a `defs` section for named colors and a `theme` section that maps semantic names to color values:

```json
{
  "$schema": "...",
  "defs": {
    "base": "#1e1e2e",
    "text": "#cdd6f4",
    "blue": "#89b4fa"
  },
  "theme": {
    "primary": "blue",
    "text": "text",
    "background": "base",
    "syntaxKeyword": { "dark": "#cba6f7", "light": "#8839ef" }
  }
}
```

Color values can be: hex strings (`#FF5733`), references to `defs` entries (`blue`), references to other theme keys (`text`), or dark/light variants.

### Theme Resolution

```typescript
function resolveTheme(theme: ThemeJson, mode: "dark" | "light") {
  function resolveColor(c: ColorValue): RGBA {
    if (c instanceof RGBA) return c
    if (typeof c === "string") {
      if (c === "transparent") return RGBA.fromInts(0, 0, 0, 0)
      if (c.startsWith("#")) return RGBA.fromHex(c)
      if (defs[c] != null) return resolveColor(defs[c])
      if (theme.theme[c] !== undefined) return resolveColor(theme.theme[c])
    }
    return resolveColor(c[mode])  // dark/light variant
  }
  // Resolve all theme colors
  const resolved = Object.fromEntries(
    Object.entries(theme.theme).map(([key, value]) => [key, resolveColor(value)])
  )
  return resolved as Theme
}
```

### System Theme

The "system" theme reads the terminal's 16 ANSI colors and generates a complete theme from them:

```typescript
function generateSystem(colors: TerminalColors, mode: "dark" | "light"): ThemeJson {
  const bg = RGBA.fromHex(colors.defaultBackground ?? colors.palette[0])
  const fg = RGBA.fromHex(colors.defaultForeground ?? colors.palette[7])

  return {
    theme: {
      primary: col(6),       // cyan
      secondary: col(5),     // magenta
      text: fg,
      background: transparent,  // respect terminal transparency
      syntaxKeyword: col(5),    // magenta
      syntaxFunction: col(4),   // blue
      syntaxString: col(2),     // green
      // ... maps all semantic colors to ANSI colors
    },
  }
}
```

### Theme Colors

The theme defines a comprehensive set of semantic colors:

```typescript
type ThemeColors = {
  primary: RGBA          // Accent color
  text: RGBA             // Normal text
  textMuted: RGBA        // De-emphasized text
  background: RGBA       // Main background
  backgroundPanel: RGBA  // Panel/card background
  border: RGBA           // Border color

  // Diff colors (9 categories)
  diffAdded: RGBA
  diffRemoved: RGBA
  diffAddedBg: RGBA
  // ...

  // Markdown colors (14 categories)
  markdownHeading: RGBA
  markdownLink: RGBA
  markdownCode: RGBA
  // ...

  // Syntax colors (9 categories)
  syntaxKeyword: RGBA
  syntaxFunction: RGBA
  syntaxString: RGBA
  // ...
}
```

### Syntax Highlighting

Themes generate `SyntaxStyle` objects that map Tree-sitter highlight groups to colors:

```typescript
function generateSyntax(theme: Theme) {
  return SyntaxStyle.fromTheme([
    { scope: ["comment"], style: { foreground: theme.syntaxComment, italic: true } },
    { scope: ["keyword"], style: { foreground: theme.syntaxKeyword, italic: true } },
    { scope: ["string"], style: { foreground: theme.syntaxString } },
    { scope: ["type", "module"], style: { foreground: theme.syntaxType } },
    { scope: ["variable.member", "function"], style: { foreground: theme.syntaxFunction } },
    // ... 50+ rules covering all Tree-sitter scopes
  ])
}
```

---

## 7. Keybinding System

The keybinding system (`packages/opencode/src/cli/cmd/tui/context/keybind.tsx`) supports a **leader key** pattern (like vim) and configurable key combinations.

### Configuration

Keybindings are defined in config with a default for every action:

```typescript
export const Keybinds = z.object({
  leader: z.string().optional().default("ctrl+x"),
  app_exit: z.string().optional().default("ctrl+c,ctrl+d,<leader>q"),
  session_new: z.string().optional().default("<leader>n"),
  session_list: z.string().optional().default("<leader>l"),
  model_list: z.string().optional().default("<leader>m"),
  input_submit: z.string().optional().default("return"),
  input_newline: z.string().optional().default("shift+return,ctrl+return,alt+return,ctrl+j"),
  // ... 70+ configurable keybinds
})
```

### Leader Key Implementation

The leader key works by temporarily intercepting keyboard input:

```typescript
function leader(active: boolean) {
  if (active) {
    setStore("leader", true)
    focus = renderer.currentFocusedRenderable
    focus?.blur()  // Blur current element so keys go to keybind handler
    timeout = setTimeout(() => leader(false), 2000)  // 2 second timeout
    return
  }
  // Restore focus on deactivation
  if (focus && !renderer.currentFocusedRenderable) focus.focus()
  setStore("leader", false)
}
```

When you press `ctrl+x` (the leader), the current element loses focus. The next keypress is matched against `<leader>` keybindings. If no match within 2 seconds, the leader mode cancels.

### Keybind Matching

```typescript
match(key: keyof KeybindsConfig, evt: ParsedKey) {
  const keybind = keybinds()[key]
  if (!keybind) return false
  const parsed = result.parse(evt)
  for (const key of keybind) {
    if (Keybind.match(key, parsed)) return true
  }
}
```

Components use it like:

```typescript
useKeyboard((evt) => {
  if (keybind.match("app_exit", evt)) exit()
  if (keybind.match("session_new", evt)) navigate({ type: "home" })
})
```

---

## 8. The Session View -- Message Rendering

The session view (`packages/opencode/src/cli/cmd/tui/routes/session/index.tsx`) is the most complex component. It renders a scrollable list of messages with tool calls, diffs, and interactive elements.

### Layout Structure

```
+--------------------------------------------------+
|  Header (agent, model, session title)             |
+--------------------------------------------------+
|  scrollbox (messages)                             |
|    UserMessage                                    |
|      [left border colored by agent]               |
|      Text content                                 |
|      File attachments                             |
|    AssistantMessage                               |
|      TextPart (markdown rendered with syntax)     |
|      ReasoningPart (thinking, dimmed)             |
|      ToolPart (bash, edit, read, etc.)            |
|    UserMessage                                    |
|    ...                                            |
+--------------------------------------------------+
|  Permission prompt (if pending)                   |
|  Prompt input                                     |
+--------------------------------------------------+
|  Footer (status info)                             |
+--------------------------------------------------+
|  Sidebar (optional, when wide enough)             |
+--------------------------------------------------+
```

### Message Rendering

Each message is rendered by type:

```jsx
<For each={messages()}>
  {(message) => (
    <Switch>
      <Match when={message.role === "user"}>
        <UserMessage message={message} parts={sync.data.part[message.id] ?? []} />
      </Match>
      <Match when={message.role === "assistant"}>
        <AssistantMessage message={message} parts={sync.data.part[message.id] ?? []} />
      </Match>
    </Switch>
  )}
</For>
```

### Tool Part Rendering

Tool calls are rendered differently based on the tool type:

```jsx
function ToolPart(props) {
  return (
    <Switch>
      <Match when={props.part.tool === "bash"}>    <Bash {...toolprops} />       </Match>
      <Match when={props.part.tool === "edit"}>     <Edit {...toolprops} />       </Match>
      <Match when={props.part.tool === "read"}>     <Read {...toolprops} />       </Match>
      <Match when={props.part.tool === "write"}>    <Write {...toolprops} />      </Match>
      <Match when={props.part.tool === "glob"}>     <Glob {...toolprops} />       </Match>
      <Match when={props.part.tool === "grep"}>     <Grep {...toolprops} />       </Match>
      <Match when={props.part.tool === "task"}>     <Task {...toolprops} />       </Match>
      <Match when={props.part.tool === "todowrite"}><TodoWrite {...toolprops} />  </Match>
      <Match when={true}>                          <GenericTool {...toolprops} /> </Match>
    </Switch>
  )
}
```

Tools have two display modes:

**InlineTool** -- compact, single-line display for simple tools:
```
  * Glob "**/*.ts" in src (42 matches)
  -> Read src/config/config.ts [offset=100, limit=50]
```

**BlockTool** -- expanded display with content for tools that produce rich output:
```
  # Shell: Install dependencies
  +-----------------------------------------+
  | $ npm install                            |
  | added 42 packages in 3s                 |
  +-----------------------------------------+
```

### Diff Rendering

The Edit tool renders diffs using opentui's `<diff>` component with full syntax highlighting:

```jsx
function Edit(props) {
  return (
    <BlockTool title={"Edit " + normalizePath(props.input.filePath)}>
      <diff
        diff={props.metadata.diff}
        view={ctx.width > 120 ? "split" : "unified"}
        filetype={filetype(props.input.filePath)}
        syntaxStyle={syntax()}
        showLineNumbers={true}
        wrapMode={ctx.diffWrapMode()}
        addedBg={theme.diffAddedBg}
        removedBg={theme.diffRemovedBg}
        // ... more color props
      />
    </BlockTool>
  )
}
```

The diff view automatically switches between split (side-by-side) and unified (stacked) based on terminal width, configurable via `tui.diff_style`.

---

## 9. Prompt Input and Autocomplete

The prompt input is located in `packages/opencode/src/cli/cmd/tui/component/prompt/`. It supports:

- Multi-line text input with cursor movement
- History navigation (arrow up/down)
- Autocomplete for `/commands`, `@agents`, and file paths
- Prompt stash (save/restore drafts across sessions)
- File attachments (paste images, drag files)

The prompt is visible only when the session is not in a child session and there are no pending permission or question prompts:

```jsx
<Prompt
  visible={!session()?.parentID && permissions().length === 0 && questions().length === 0}
  ref={(r) => { prompt = r }}
  onSubmit={() => toBottom()}
  sessionID={route.sessionID}
/>
```

---

## 10. Dialog System

Dialogs are modal overlays managed by `DialogProvider`. They stack and replace:

```typescript
// Show a dialog
dialog.replace(() => <DialogModel />)
dialog.replace(() => <DialogSessionList />)

// Clear all dialogs
dialog.clear()
```

OpenCode includes many dialog types:
- `DialogModel` -- model picker with provider grouping and favorites
- `DialogAgent` -- agent switcher
- `DialogSessionList` -- session browser with search
- `DialogThemeList` -- theme picker with live preview
- `DialogStatus` -- system status (MCP connections, LSP status)
- `DialogCommand` -- command palette (ctrl+p)
- `DialogMcp` -- MCP server management
- `DialogConfirm` -- confirmation prompts
- `DialogAlert` -- alert messages

The command palette (`ctrl+p`) aggregates commands from multiple sources:

```typescript
command.register(() => [
  { title: "Switch session", value: "session.list", keybind: "session_list", category: "Session", ... },
  { title: "New session", value: "session.new", keybind: "session_new", category: "Session", ... },
  { title: "Switch model", value: "model.list", keybind: "model_list", category: "Agent", ... },
  { title: "Switch theme", value: "theme.switch", keybind: "theme_list", category: "System", ... },
  // ... 30+ commands
])
```

Commands support slash syntax (`/new`, `/models`, `/compact`) which is detected in the prompt input.

---

## 11. Rendering Pipeline

The rendering pipeline from SolidJS to terminal output works as follows:

1. **SolidJS Reactive Update**: A signal changes (new message, theme switch, etc.).
2. **Component Re-render**: Only affected components re-execute their JSX.
3. **Virtual DOM Diff**: opentui compares the new component tree with the previous state.
4. **Yoga Layout**: Changed elements trigger Yoga layout recalculation (flexbox).
5. **Paint**: opentui generates ANSI escape sequences for changed regions.
6. **Terminal Output**: Escape sequences are written to stdout.

The `render()` call configures this pipeline:

```typescript
render(() => <App />, {
  targetFps: 60,            // Maximum 60 frames per second
  gatherStats: false,       // Disable performance stats in production
  exitOnCtrlC: false,       // Handle ctrl+c ourselves
  useKittyKeyboard: {},     // Use Kitty keyboard protocol for better key detection
  autoFocus: false,         // Manual focus management
})
```

opentui provides primitives that map to terminal concepts:

| opentui Element | Terminal Equivalent |
|-----------------|-------------------|
| `<box>` | A rectangular region with flexbox layout |
| `<text>` | A text node with color/style attributes |
| `<scrollbox>` | A scrollable container with viewport clipping |
| `<code>` | Syntax-highlighted text (uses Tree-sitter) |
| `<diff>` | Unified or split diff display |
| `<markdown>` | Rendered markdown with syntax highlighting |
| `<line_number>` | Line-numbered content display |

**Terminal background detection** happens at startup to determine dark/light mode:

```typescript
async function getTerminalBackgroundColor(): Promise<"dark" | "light"> {
  return new Promise((resolve) => {
    process.stdin.setRawMode(true)
    process.stdin.on("data", handler)
    process.stdout.write("\x1b]11;?\x07")  // Query terminal background color

    const handler = (data: Buffer) => {
      const str = data.toString()
      const match = str.match(/\x1b]11;([^\x07\x1b]+)/)
      if (match) {
        // Parse RGB and calculate luminance
        const luminance = (0.299 * r + 0.587 * g + 0.114 * b) / 255
        resolve(luminance > 0.5 ? "light" : "dark")
      }
    }

    setTimeout(() => resolve("dark"), 1000)  // Default to dark if no response
  })
}
```

---

## 12. Rebuilding This System

If you want to build a similar TUI, here are the key architectural decisions:

**Option A: Use opentui + SolidJS (like OpenCode)**
- Pros: Declarative components, reactive updates, flexbox layout, syntax highlighting built-in.
- Cons: You are depending on a less-common terminal rendering library.

**Option B: Use Ink + React**
- Pros: More widely adopted, larger ecosystem.
- Cons: React's reconciler overhead, less fine-grained reactivity than SolidJS.

**Option C: Use a traditional TUI library (blessed, ncurses bindings)**
- Pros: Battle-tested, well-documented.
- Cons: Imperative style, no component model, manual layout.

**Key patterns to replicate regardless of framework:**

1. **Worker thread separation**: Keep the AI/LLM work off the UI thread. OpenCode's worker model means the UI never freezes during long LLM calls.

2. **Event batching**: When events arrive faster than 60fps, batch them. OpenCode batches within 16ms windows and uses SolidJS's `batch()` to trigger a single render.

3. **Lazy data loading**: The `SyncProvider` loads data on-demand and caches it reactively. The session message list is only fetched when you navigate to that session.

4. **Theme abstraction**: Define semantic color names (not "red" but "error", "diffAdded", "syntaxKeyword") so themes can remap everything.

5. **Leader key pattern**: The 2-second timeout leader key is a great UX pattern for terminal apps with many keybindings. It doubles your keybinding space without conflicts.

**Files to study:**
- `/packages/opencode/src/cli/cmd/tui/app.tsx` -- Root component and provider tree
- `/packages/opencode/src/cli/cmd/tui/worker.ts` -- Worker thread and RPC bridge
- `/packages/opencode/src/cli/cmd/tui/context/sdk.tsx` -- SDK client and event streaming
- `/packages/opencode/src/cli/cmd/tui/context/theme.tsx` -- Theme system with 30+ themes
- `/packages/opencode/src/cli/cmd/tui/context/keybind.tsx` -- Keybinding system with leader key
- `/packages/opencode/src/cli/cmd/tui/routes/session/index.tsx` -- Session view (message list, tool rendering)
- `/packages/opencode/src/cli/cmd/tui/component/prompt/index.tsx` -- Prompt input with autocomplete
- `/packages/opencode/src/cli/cmd/tui/ui/dialog.tsx` -- Dialog management system
