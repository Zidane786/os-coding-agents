# Web UI Frontend (React)

> **What is this?** How the React 19 frontend renders the chat interface, handles streaming messages, manages state, and provides approval dialogs in the browser.

---

## Tech Stack

| Technology | Purpose |
|-----------|---------|
| **React 19** | Component framework |
| **TypeScript** | Type-safe JavaScript |
| **Vite** | Build tool and dev server |
| **Tailwind CSS** | Utility-first styling |
| **shadcn/ui** | Pre-built UI components |
| **Zustand** | State management |
| **react-virtuoso** | Virtual scrolling for message list |
| **Shiki** | Code syntax highlighting |

**Source:** `web/src/`

## Application Structure

```
web/src/
├── App.tsx                    # Root component
├── main.tsx                   # Entry point
├── features/
│   ├── chat/                  # Chat interface
│   │   ├── chat.tsx           # Main chat component
│   │   ├── components/        # Message rendering components
│   │   ├── useSessionStream.ts # WebSocket streaming hook
│   │   ├── useFileMentions.ts # @file mention handling
│   │   └── useSlashCommands.ts # Slash command suggestions
│   ├── sessions/              # Session list and management
│   └── tool/                  # Tool result rendering
├── components/ui/             # Shared UI components (shadcn/ui)
│   ├── diff/                  # Diff viewer
│   ├── dialog.tsx             # Dialog components
│   └── ...
├── hooks/                     # Shared React hooks
└── lib/                       # Utility functions
```

## The Streaming Hook

The core of the real-time experience is `useSessionStream.ts`:

```typescript
// Simplified concept
function useSessionStream(sessionId: string) {
    const ws = useRef<WebSocket>(null);
    const pendingText = useRef("");    // Accumulate text without re-rendering

    useEffect(() => {
        ws.current = new WebSocket(`/ws/${sessionId}`);
        ws.current.onmessage = (event) => {
            const msg = JSON.parse(event.data);
            handleWireEvent(msg);
        };
    }, [sessionId]);

    function handleWireEvent(event: WireEvent) {
        switch (event.type) {
            case "TextPart":
                pendingText.current += event.payload.text;
                // DON'T setState on every token (causes flicker)
                // Instead, batch updates periodically
                break;
            case "ToolCall":
                // Add tool call to message state
                break;
            case "ApprovalRequest":
                // Show approval dialog
                break;
            // ...
        }
    }
}
```

### Performance Trick: useRef for Streaming

Streaming text is accumulated in a `useRef` (not `useState`) to avoid re-rendering the entire component tree on every token. Only periodic `setState` calls trigger actual re-renders. This prevents the UI from becoming sluggish during fast streaming.

## Message Rendering

Messages are rendered as different variants:

| Variant | Content | Appearance |
|---------|---------|------------|
| **Text** | Markdown from LLM | Rendered markdown with fork button |
| **Thinking** | Model reasoning | Collapsible section |
| **Tool** | Tool call + result | Shows status (pending/running/success/error) |
| **Code** | Code blocks | Syntax-highlighted with Shiki |

### Syntax Highlighting

Code blocks use Shiki (see [Glossary](../GLOSSARY.md)) with VS Code grammars:

```typescript
// Highlighted using Shiki with LRU cache of 50 entries
const highlighted = await shiki.codeToHtml(code, {
    lang: language,
    theme: 'dark-plus',
});
```

The LRU cache prevents re-highlighting the same code blocks when messages re-render.

## Virtual Scrolling

The message list uses react-virtuoso (see [Glossary](../GLOSSARY.md)) for performance:

```tsx
<Virtuoso
    data={messages}
    itemContent={(index, message) => <MessageComponent message={message} />}
    followOutput="smooth"  // Auto-scroll to bottom during streaming
/>
```

Without virtual scrolling, rendering hundreds of messages (each potentially containing code blocks) would be extremely slow. Virtuoso only renders visible messages plus a small buffer.

## Approval Dialog

When an `ApprovalRequest` arrives via WebSocket:

```tsx
<AlertDialog>
    <DiffViewer blocks={request.display} />
    <Button onClick={() => respond("approve")}>Approve</Button>
    <Button onClick={() => respond("approve_for_session")}>Always Approve</Button>
    <Button onClick={() => respond("reject")}>Reject</Button>
</AlertDialog>
```

The response is sent back via WebSocket as a JSON-RPC message.

## State Management

Zustand (see [Glossary](../GLOSSARY.md)) manages global state:

```typescript
const useStore = create((set) => ({
    sessions: [],
    currentSession: null,
    messages: [],
    isStreaming: false,
    // ...
}));
```

Components subscribe to specific slices of state, minimizing re-renders.

## Why This Matters for Building Your Own

If you want a web UI:

1. **Start with the terminal UI** --- It's simpler and covers most use cases
2. **Use WebSocket for streaming** --- HTTP polling is too slow for token-by-token display
3. **Batch text updates** --- Don't re-render on every token
4. **Virtual scrolling** --- Essential for long conversations
5. **Reuse the Wire** --- The same event types work for both terminal and web UIs

---

**Next:** [../14_integration_and_auth/01_acp_ide_integration.md](../14_integration_and_auth/01_acp_ide_integration.md) --- How IDEs connect to the agent
