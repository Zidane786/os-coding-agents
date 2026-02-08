# Level 4: Build a TUI

> Prerequisite: [Level 3 -- Add Shell Execution](03-level-3-add-shell-execution.md)
>
> Next: [Level 5 -- Edit Visualization](05-level-5-edit-visualization.md)

---

## Goal

Replace `print()` and `input()` with a proper Terminal User Interface (TUI)
that supports streaming output, markdown rendering, syntax highlighting, and
scrollable history. This transforms your CLI from a toy into a tool that
developers actually want to use.

---

## Why a TUI Matters

With `print()`, your agent has several UX problems:

1. **No streaming**: You wait for the entire LLM response before seeing anything.
2. **No formatting**: Markdown, code blocks, and tables render as raw text.
3. **No scrollback**: Long outputs scroll off the screen.
4. **No input editing**: You cannot use arrow keys, history, or multi-line input.
5. **Ugly output**: Tool calls and results are hard to distinguish from text.

A TUI solves all of these. Deep Agents uses `textual` (a Python TUI framework)
to provide a rich, interactive terminal experience.

---

## Architecture: Async Event Loop + Widgets

A TUI-based agent has a different structure from the simple `while True` loop:

```
+--------------------------+
|       TUI Application    |
|  +--------------------+  |
|  |   Output Panel     |  |  <-- scrollable, renders markdown
|  |   (messages,       |  |
|  |    tool calls,     |  |
|  |    results)        |  |
|  +--------------------+  |
|  +--------------------+  |
|  |   Input Area       |  |  <-- multi-line, history, keybindings
|  +--------------------+  |
+--------------------------+
           |
           v
     Async Event Loop
     (handles input, LLM calls, streaming, UI updates)
```

The key change: everything becomes **async**. The LLM call runs in the
background while the UI remains responsive, and tokens stream in one at
a time as they arrive.

---

## Python: Textual Framework

Textual is what Deep Agents uses. It provides a full TUI framework with CSS
styling, widget composition, and async support.

```bash
pip install textual rich
```

### Minimal Textual Agent

```python
import anthropic
from textual.app import App, ComposeResult
from textual.widgets import Header, Footer, Static, Input
from textual.containers import VerticalScroll
from rich.markdown import Markdown

class AgentApp(App):
    CSS = """
    #output {
        height: 1fr;
        overflow-y: auto;
        padding: 1;
    }
    #user-input {
        dock: bottom;
        margin: 1;
    }
    """

    def __init__(self):
        super().__init__()
        self.client = anthropic.Anthropic()
        self.messages = []

    def compose(self) -> ComposeResult:
        yield Header(show_clock=True)
        yield VerticalScroll(id="output")
        yield Input(placeholder="Type a message...", id="user-input")
        yield Footer()

    async def on_input_submitted(self, event: Input.Submitted) -> None:
        user_text = event.value
        event.input.clear()

        # Display user message
        output = self.query_one("#output")
        output.mount(Static(f"[bold blue]You:[/bold blue] {user_text}"))

        self.messages.append({"role": "user", "content": user_text})

        # Call LLM with streaming
        response_text = ""
        response_widget = Static("")
        output.mount(response_widget)

        with self.client.messages.stream(
            model="claude-sonnet-4-5-20250929",
            max_tokens=8096,
            system="You are a helpful coding assistant.",
            messages=self.messages,
        ) as stream:
            for text in stream.text_stream:
                response_text += text
                response_widget.update(Markdown(response_text))

        self.messages.append({"role": "assistant", "content": response_text})
        output.scroll_end()

if __name__ == "__main__":
    AgentApp().run()
```

### Key Concepts

**`ComposeResult`**: Textual uses a `compose()` method to define the widget
tree. Widgets are yielded in order and laid out according to CSS rules.

**Streaming**: Instead of `client.messages.create()`, we use
`client.messages.stream()` which yields text tokens as they arrive. Each
token updates the response widget in real-time.

**`Markdown()`**: Rich's Markdown renderer converts markdown to styled
terminal output. Code blocks get syntax highlighting automatically.

**CSS styling**: Textual supports a CSS dialect for layout and styling.
`height: 1fr` means "take all available space", `dock: bottom` pins
the input to the bottom.

---

## Adding Tool Call Display

When the agent calls tools, you want to show them distinctively:

```python
from textual.widgets import Static

class ToolCallWidget(Static):
    """Display a tool call with its result."""
    DEFAULT_CSS = """
    ToolCallWidget {
        background: $surface-darken-1;
        padding: 0 1;
        margin: 0 0 1 2;
        border-left: thick $warning;
    }
    """

    def __init__(self, tool_name: str, tool_input: dict, result: str):
        content = f"[yellow bold]{tool_name}[/yellow bold]"
        content += f"\n[dim]{tool_input}[/dim]"
        if result:
            content += f"\n{result[:200]}{'...' if len(result) > 200 else ''}"
        super().__init__(content)
```

Mount this widget whenever a tool call is executed, before continuing
the agent loop.

---

## Python Packages for TUI Development

| Package         | Purpose                        | Used By       |
|-----------------|--------------------------------|---------------|
| `textual`       | Full TUI framework, CSS, widgets| Deep Agents  |
| `rich`          | Rich text, markdown, syntax HL | Deep Agents  |
| `prompt-toolkit`| Input handling, history, completion | many CLIs |

**`textual`** is the most complete option. It handles layout, events, styling,
and async natively. If you just need better text formatting without a full TUI,
`rich` alone is sufficient. `prompt-toolkit` excels at advanced input handling
(auto-complete, history, vim/emacs keybindings) and can be combined with either.

---

## JavaScript Packages

| Package         | Purpose                        | Notes               |
|-----------------|--------------------------------|----------------------|
| `ink`           | React for CLIs (JSX components)| Most popular JS TUI  |
| `blessed`       | Curses-like terminal UI        | Low-level, powerful  |
| `terminal-kit`  | Full terminal toolkit          | Input + output       |
| `ora`           | Elegant terminal spinners      | For loading states   |

### Ink Example (React for Terminal)

```javascript
import React, { useState } from "react";
import { render, Box, Text } from "ink";
import TextInput from "ink-text-input";

function Agent() {
  const [messages, setMessages] = useState([]);
  const [input, setInput] = useState("");

  const handleSubmit = async (value) => {
    setMessages((prev) => [...prev, { role: "user", text: value }]);
    setInput("");
    // Call LLM, stream response, update messages...
  };

  return (
    <Box flexDirection="column">
      <Box flexDirection="column" flexGrow={1}>
        {messages.map((m, i) => (
          <Text key={i} color={m.role === "user" ? "blue" : "green"}>
            {m.role === "user" ? "You" : "Agent"}: {m.text}
          </Text>
        ))}
      </Box>
      <TextInput value={input} onChange={setInput} onSubmit={handleSubmit} />
    </Box>
  );
}

render(<Agent />);
```

---

## Go Packages

| Package      | Purpose                          | Notes                    |
|--------------|----------------------------------|--------------------------|
| `bubbletea`  | Elm-inspired TUI framework       | Charm ecosystem, popular |
| `lipgloss`   | CSS-like terminal styling        | Works with bubbletea     |
| `glamour`    | Markdown rendering in terminal   | Renders to ANSI          |

### Bubbletea Example

```go
package main

import (
    "fmt"
    tea "github.com/charmbracelet/bubbletea"
)

type model struct {
    input    string
    messages []string
}

func (m model) Init() tea.Cmd { return nil }

func (m model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    switch msg := msg.(type) {
    case tea.KeyMsg:
        switch msg.String() {
        case "enter":
            m.messages = append(m.messages, "You: "+m.input)
            // Call LLM here, append response to messages
            m.messages = append(m.messages, "Agent: [response]")
            m.input = ""
        case "ctrl+c":
            return m, tea.Quit
        default:
            m.input += msg.String()
        }
    }
    return m, nil
}

func (m model) View() string {
    s := ""
    for _, msg := range m.messages {
        s += msg + "\n"
    }
    s += "\n> " + m.input
    return s
}

func main() {
    p := tea.NewProgram(model{})
    if _, err := p.Run(); err != nil {
        fmt.Printf("Error: %v\n", err)
    }
}
```

---

## Streaming: Token-by-Token Display

The most important UX improvement is **streaming**. Instead of waiting for
the full response, display each token as it arrives:

```python
# Python with anthropic SDK streaming
with client.messages.stream(
    model="claude-sonnet-4-5-20250929",
    max_tokens=8096,
    messages=messages,
) as stream:
    for text in stream.text_stream:
        # Update the UI widget with accumulated text
        accumulated += text
        widget.update(Markdown(accumulated))
```

```javascript
// JavaScript with anthropic SDK streaming
const stream = client.messages.stream({
  model: "claude-sonnet-4-5-20250929",
  max_tokens: 8096,
  messages: messages,
});
stream.on("text", (text) => {
  // Update terminal with new text chunk
  process.stdout.write(text);
});
await stream.finalMessage();
```

Streaming makes the agent feel responsive even on slow LLM calls that
take 10+ seconds. Users see output within the first second.

---

## What You Learned

1. **TUI frameworks**: Textual (Python), Ink (JS), Bubbletea (Go).
2. **Async architecture**: The UI event loop runs concurrently with LLM calls.
3. **Streaming display**: Token-by-token rendering for responsive UX.
4. **Widget composition**: Separate widgets for output, input, tool calls.
5. **Markdown rendering**: Rich/Glamour convert markdown to styled terminal output.

---

## Package Reference

| Language   | Package         | Install                          | Purpose            |
|------------|-----------------|----------------------------------|---------------------|
| Python     | `textual`       | `pip install textual`            | TUI framework       |
| Python     | `rich`          | `pip install rich`               | Rich text rendering  |
| Python     | `prompt-toolkit`| `pip install prompt-toolkit`     | Input handling       |
| JavaScript | `ink`           | `npm install ink`                | React for terminal   |
| JavaScript | `blessed`       | `npm install blessed`            | Curses-like UI       |
| JavaScript | `ora`           | `npm install ora`                | Spinners             |
| Go         | `bubbletea`     | `go get github.com/charmbracelet/bubbletea` | TUI framework |
| Go         | `lipgloss`      | `go get github.com/charmbracelet/lipgloss`  | Styling       |
| Go         | `glamour`       | `go get github.com/charmbracelet/glamour`   | Markdown      |

---

> Next: [Level 5 -- Edit Visualization](05-level-5-edit-visualization.md)
