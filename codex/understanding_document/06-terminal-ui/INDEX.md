# 06 — Terminal UI

**What's in this folder:** How the CLI looks and feels — the Ratatui-based terminal interface, component hierarchy, rendering pipeline, streaming text animation, and diff display. This is the visual layer of the application.

**Read this if:** You want to understand how to build a polished terminal UI for a coding agent, or want to know how the text "typing effect" works.

---

## Files

| File | What You'll Learn |
|------|------------------|
| [tui-architecture.md](./tui-architecture.md) | The complete component tree (App → ChatWidget → BottomPane), the event loop, how keyboard input is handled, terminal modes, and the Ratatui framework |
| [rendering-system.md](./rendering-system.md) | How UI elements are painted on screen — the Renderable trait, markdown rendering, syntax highlighting, layout composition, and the 60 FPS rendering cycle |
| [streaming-display.md](./streaming-display.md) | The typing animation — how streamed text is buffered, queued, and drained line-by-line for a smooth display effect |
| [diff-display.md](./diff-display.md) | How file changes are shown with red/green coloring, the diffy library, and the approval overlay for reviewing changes |

---

## Key Takeaways

- The TUI is built with **Ratatui** (Rust TUI framework) + **Crossterm** (terminal I/O)
- Component tree: `App` → `ChatWidget` (chat area) + `BottomPane` (input + overlays)
- Runs at **60 FPS** with an async event loop processing keyboard, protocol, and timer events
- Streaming text uses a **queue-drain** system with adaptive pacing
- The UI handles alternate screen mode (full takeover like vim) or inline mode

---

**Previous:** [05 — Safety Layer →](../05-safety-layer/INDEX.md) | **Next:** [07 — MCP Integration →](../07-mcp-integration/INDEX.md)
