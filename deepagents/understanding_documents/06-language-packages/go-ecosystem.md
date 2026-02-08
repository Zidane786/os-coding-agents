# Go Ecosystem for Building Agentic CLIs

> This document catalogs every major Go package you would use to build an
> agentic CLI. For each package: what it does, when to use it, how to install
> it, and a brief code example.
>
> Deep Agents is written in Python, so none of these packages are direct
> dependencies. This guide is for developers who want to build a similar system
> in Go. The Go ecosystem is particularly strong for CLI tooling thanks to its
> single-binary compilation, fast startup, and the Charmbracelet TUI ecosystem.

---

## LLM SDKs

These packages provide direct access to LLM provider APIs.

### `github.com/anthropics/anthropic-sdk-go` -- Anthropic API SDK

```
go get github.com/anthropics/anthropic-sdk-go
```

The official Go SDK for the Anthropic API. Provides access to Claude models with
streaming, tool calling, and prompt caching support.

**When to use:** When you want direct, typed access to Claude models from a Go
application.

```go
package main

import (
    "context"
    "fmt"

    "github.com/anthropics/anthropic-sdk-go"
    "github.com/anthropics/anthropic-sdk-go/option"
)

func main() {
    client := anthropic.NewClient(option.WithAPIKey("your-key"))

    message, _ := client.Messages.New(context.Background(),
        anthropic.MessageNewParams{
            Model:     anthropic.ModelClaudeSonnet4_5_20250929,
            MaxTokens: 1024,
            Messages: []anthropic.MessageParam{
                anthropic.NewUserMessage(
                    anthropic.NewTextBlock("Hello, Claude"),
                ),
            },
        },
    )
    fmt.Println(message.Content[0].Text)
}
```

---

### `github.com/openai/openai-go` -- OpenAI API SDK

```
go get github.com/openai/openai-go
```

The official Go SDK for the OpenAI API. Provides access to GPT models with
streaming, function calling, and structured outputs.

**When to use:** When you want direct access to OpenAI models from a Go
application.

```go
package main

import (
    "context"
    "fmt"

    "github.com/openai/openai-go"
    "github.com/openai/openai-go/option"
)

func main() {
    client := openai.NewClient(option.WithAPIKey("your-key"))

    response, _ := client.Chat.Completions.New(context.Background(),
        openai.ChatCompletionNewParams{
            Model: openai.ChatModelGPT4o,
            Messages: []openai.ChatCompletionMessageParamUnion{
                openai.UserMessage("Hello, GPT"),
            },
        },
    )
    fmt.Println(response.Choices[0].Message.Content)
}
```

---

## Agent Frameworks

### `github.com/tmc/langchaingo` -- Go Port of LangChain

```
go get github.com/tmc/langchaingo
```

A Go implementation of the LangChain framework. Provides LLM abstractions,
chain composition, tool definitions, and agent builders for multiple providers.

**When to use:** When you want a framework similar to Python's LangChain but in
Go, with support for chains, tools, and multiple LLM providers.

```go
package main

import (
    "context"
    "fmt"

    "github.com/tmc/langchaingo/llms"
    "github.com/tmc/langchaingo/llms/anthropic"
)

func main() {
    llm, _ := anthropic.New()
    response, _ := llms.GenerateFromSinglePrompt(
        context.Background(),
        llm,
        "Hello from LangChainGo",
    )
    fmt.Println(response)
}
```

---

## TUI / Terminal

The Go TUI ecosystem is anchored by the Charmbracelet family of libraries,
which together form the most polished terminal UI toolkit in any language.

### `github.com/charmbracelet/bubbletea` -- Elm-Inspired TUI Framework

```
go get github.com/charmbracelet/bubbletea
```

THE Go TUI framework. Based on The Elm Architecture (TEA): Model, Update, View.
Every UI component is a "bubble" with its own state and update logic. Supports
keyboard/mouse input, async commands, and composable components.

**When to use:** When building any interactive terminal application in Go. This
is the foundation of the Charmbracelet ecosystem and the Go equivalent of
Python's Textual.

```go
package main

import (
    "fmt"

    tea "github.com/charmbracelet/bubbletea"
)

type model struct {
    count int
}

func (m model) Init() tea.Cmd { return nil }

func (m model) Update(msg tea.Msg) (tea.Model, tea.Cmd) {
    switch msg := msg.(type) {
    case tea.KeyMsg:
        switch msg.String() {
        case "q":
            return m, tea.Quit
        case "up":
            m.count++
        case "down":
            m.count--
        }
    }
    return m, nil
}

func (m model) View() string {
    return fmt.Sprintf("Count: %d\n\nPress up/down to change, q to quit.\n", m.count)
}

func main() {
    p := tea.NewProgram(model{})
    p.Run()
}
```

---

### `github.com/charmbracelet/lipgloss` -- CSS-Like Terminal Styling

```
go get github.com/charmbracelet/lipgloss
```

A CSS-inspired styling library for terminal applications. Define styles with
padding, margins, borders, colors, and alignment, then apply them to strings.

**When to use:** When you need styled, aligned, bordered text rendering in the
terminal. Typically used alongside Bubble Tea for component styling.

```go
package main

import (
    "fmt"

    "github.com/charmbracelet/lipgloss"
)

func main() {
    style := lipgloss.NewStyle().
        Bold(true).
        Foreground(lipgloss.Color("205")).
        Background(lipgloss.Color("236")).
        Padding(1, 2).
        Border(lipgloss.RoundedBorder()).
        BorderForeground(lipgloss.Color("62"))

    fmt.Println(style.Render("Agent Status: Running"))
}
```

---

### `github.com/charmbracelet/glamour` -- Terminal Markdown Rendering

```
go get github.com/charmbracelet/glamour
```

Renders markdown as styled terminal output. Supports headers, bold, italic, code
blocks, tables, lists, and links with configurable themes.

**When to use:** When you need to display markdown content (like LLM responses)
in the terminal with proper formatting.

```go
package main

import (
    "fmt"

    "github.com/charmbracelet/glamour"
)

func main() {
    md := `# Response

**Bold text** and some ` + "`inline code`" + `

` + "```go" + `
fmt.Println("Hello, World!")
` + "```"

    rendered, _ := glamour.Render(md, "dark")
    fmt.Println(rendered)
}
```

---

### `github.com/charmbracelet/bubbles` -- Common TUI Components

```
go get github.com/charmbracelet/bubbles
```

A collection of pre-built Bubble Tea components: text inputs, spinners, lists,
viewports, progress bars, paginated tables, file pickers, timers, and more.

**When to use:** When you need standard UI components for a Bubble Tea
application without building them from scratch.

```go
package main

import (
    "github.com/charmbracelet/bubbles/spinner"
    "github.com/charmbracelet/bubbles/textinput"
    tea "github.com/charmbracelet/bubbletea"
)

type model struct {
    input   textinput.Model
    spinner spinner.Model
    loading bool
}

func initialModel() model {
    ti := textinput.New()
    ti.Placeholder = "Ask me anything..."
    ti.Focus()

    s := spinner.New()
    s.Spinner = spinner.Dot

    return model{input: ti, spinner: s}
}
// ... implement Init, Update, View as per Bubble Tea pattern
```

---

### `github.com/charmbracelet/huh` -- Form and Input Components

```
go get github.com/charmbracelet/huh
```

A library for building interactive forms and prompts in the terminal. Supports
text inputs, selects, confirms, multi-selects, and grouped forms with
validation.

**When to use:** When you need to collect structured user input (e.g., agent
configuration, approval prompts, multi-step forms).

```go
package main

import "github.com/charmbracelet/huh"

func main() {
    var model string
    var confirm bool

    huh.NewForm(
        huh.NewGroup(
            huh.NewSelect[string]().
                Title("Select a model").
                Options(
                    huh.NewOption("Claude Sonnet 4.5", "claude-sonnet-4-5-20250929"),
                    huh.NewOption("GPT-4o", "gpt-4o"),
                ).
                Value(&model),
            huh.NewConfirm().
                Title("Enable debug mode?").
                Value(&confirm),
        ),
    ).Run()
}
```

---

## CLI Framework

Libraries for parsing command-line arguments and building CLI applications.

### `github.com/spf13/cobra` -- CLI Argument Parsing

```
go get github.com/spf13/cobra
```

The most popular Go library for building modern CLI applications. Provides
command/subcommand hierarchies, flags, auto-generated help, shell completions,
and man page generation. Used by Docker, Kubernetes, Hugo, and many others.

**When to use:** When building any CLI application with commands, subcommands,
and flags.

```go
package main

import (
    "fmt"

    "github.com/spf13/cobra"
)

func main() {
    rootCmd := &cobra.Command{
        Use:   "agent",
        Short: "An agentic CLI tool",
    }

    chatCmd := &cobra.Command{
        Use:   "chat [message]",
        Short: "Start a chat session",
        Args:  cobra.MinimumNArgs(1),
        Run: func(cmd *cobra.Command, args []string) {
            fmt.Printf("You said: %s\n", args[0])
        },
    }

    rootCmd.AddCommand(chatCmd)
    rootCmd.Execute()
}
```

---

### `github.com/urfave/cli` -- Alternative CLI Framework

```
go get github.com/urfave/cli/v2
```

An alternative CLI framework with a simpler, more declarative API. Good for
straightforward CLI apps that do not need the full power of Cobra.

**When to use:** When you want a lighter-weight CLI framework with a simpler
API.

```go
package main

import (
    "fmt"
    "os"

    "github.com/urfave/cli/v2"
)

func main() {
    app := &cli.App{
        Name:  "agent",
        Usage: "An agentic CLI tool",
        Commands: []*cli.Command{
            {
                Name:  "chat",
                Usage: "Start a chat session",
                Action: func(c *cli.Context) error {
                    fmt.Println("Starting chat...")
                    return nil
                },
            },
        },
    }
    app.Run(os.Args)
}
```

---

## Shell Execution

### `os/exec` -- Standard Library

```go
import "os/exec" // stdlib, no install needed
```

Go's standard library package for running external commands. Provides
`exec.Command` for synchronous execution and piped I/O.

**When to use:** For all external command execution in Go. This is the only
option in the standard library and is well-designed.

```go
package main

import (
    "fmt"
    "os/exec"
)

func main() {
    cmd := exec.Command("git", "status")
    output, _ := cmd.CombinedOutput()
    fmt.Println(string(output))
}
```

---

## File Operations

### `os`, `path/filepath`, `io/fs` -- Standard Library

```go
import (
    "os"
    "path/filepath"
    "io/fs"
) // stdlib, no install needed
```

Go's standard library provides comprehensive file operations: `os` for reading,
writing, and file info; `path/filepath` for path manipulation; `io/fs` for
filesystem abstraction.

**When to use:** For all basic file operations. Go's standard library is
batteries-included for filesystem work.

```go
package main

import (
    "fmt"
    "os"
    "path/filepath"
)

func main() {
    // Read a file
    content, _ := os.ReadFile("config.yaml")
    fmt.Println(string(content))

    // Walk a directory
    filepath.WalkDir(".", func(path string, d os.DirEntry, err error) error {
        if filepath.Ext(path) == ".go" {
            fmt.Println(path)
        }
        return nil
    })
}
```

---

### `github.com/bmatcuk/doublestar` -- Glob with `**` Support

```
go get github.com/bmatcuk/doublestar/v4
```

Extends Go's `filepath.Glob` with `**` recursive directory matching. The Go
equivalent of Python's `wcmatch`.

**When to use:** When you need recursive glob patterns with `**` that the
standard library does not support.

```go
package main

import (
    "fmt"

    "github.com/bmatcuk/doublestar/v4"
)

func main() {
    matches, _ := doublestar.Glob(os.DirFS("."), "**/*.go")
    for _, match := range matches {
        fmt.Println(match)
    }
}
```

---

## Search

### ripgrep (external via `os/exec`)

```
# Install via package manager
brew install ripgrep    # macOS
apt install ripgrep     # Ubuntu/Debian
```

As in Python and JavaScript, the recommended approach for fast file search in Go
is to call the `rg` binary via `os/exec`.

**When to use:** For searching across large codebases.

```go
package main

import (
    "encoding/json"
    "fmt"
    "os/exec"
    "strings"
)

func main() {
    cmd := exec.Command("rg", "--json", "-F", "func main", ".")
    output, _ := cmd.Output()

    for _, line := range strings.Split(string(output), "\n") {
        if line == "" {
            continue
        }
        var entry map[string]interface{}
        json.Unmarshal([]byte(line), &entry)
        if entry["type"] == "match" {
            data := entry["data"].(map[string]interface{})
            path := data["path"].(map[string]interface{})["text"]
            fmt.Println(path)
        }
    }
}
```

---

### `regexp` -- Standard Library Regex

```go
import "regexp" // stdlib, no install needed
```

Go's built-in regular expression package based on RE2 syntax. Guaranteed linear
time matching (no catastrophic backtracking).

**When to use:** For in-memory regex operations on strings.

```go
package main

import (
    "fmt"
    "regexp"
)

func main() {
    re := regexp.MustCompile(`func (\w+)\(`)
    matches := re.FindAllStringSubmatch("func hello() {}\nfunc world() {}", -1)
    for _, m := range matches {
        fmt.Println(m[1]) // hello, world
    }
}
```

---

## Diff

### `github.com/sergi/go-diff` -- Diff Match Patch

```
go get github.com/sergi/go-diff
```

A Go implementation of Google's Diff Match Patch library. Computes character-
level and line-level diffs between texts.

**When to use:** For computing and displaying text differences in your agent's
edit visualization.

```go
package main

import (
    "fmt"

    "github.com/sergi/go-diff/diffmatchpatch"
)

func main() {
    dmp := diffmatchpatch.New()
    diffs := dmp.DiffMain(
        "line 1\nline 2\nline 3",
        "line 1\nline 2 modified\nline 3",
        false,
    )
    fmt.Println(dmp.DiffPrettyText(diffs))
}
```

---

## Persistence

### `github.com/mattn/go-sqlite3` -- CGo SQLite Driver

```
go get github.com/mattn/go-sqlite3
```

A CGo-based SQLite3 driver for Go's `database/sql` interface. The most mature
SQLite driver for Go, but requires a C compiler.

**When to use:** When you need maximum SQLite compatibility and performance, and
a C compiler is available in your build environment.

```go
package main

import (
    "database/sql"
    "fmt"

    _ "github.com/mattn/go-sqlite3"
)

func main() {
    db, _ := sql.Open("sqlite3", "./agent_state.db")
    defer db.Close()

    db.Exec("CREATE TABLE IF NOT EXISTS checkpoints (id TEXT, data TEXT)")
    db.Exec("INSERT INTO checkpoints VALUES (?, ?)", "thread-1", "{}")

    var data string
    db.QueryRow("SELECT data FROM checkpoints WHERE id = ?", "thread-1").Scan(&data)
    fmt.Println(data)
}
```

---

### `modernc.org/sqlite` -- Pure Go SQLite

```
go get modernc.org/sqlite
```

A pure Go SQLite implementation (no CGo). Compiles to a single binary without
requiring a C compiler. Slightly slower than the CGo version but much simpler
to build and cross-compile.

**When to use:** When you need SQLite without CGo dependencies, or when
cross-compiling for multiple platforms.

```go
package main

import (
    "database/sql"

    _ "modernc.org/sqlite"
)

func main() {
    db, _ := sql.Open("sqlite", "./agent_state.db")
    defer db.Close()
    // Same database/sql API as go-sqlite3
}
```

---

### `gorm.io/gorm` -- Go ORM

```
go get gorm.io/gorm gorm.io/driver/sqlite
```

The most popular Go ORM. Supports associations, hooks, eager loading,
transactions, and migrations across multiple database backends.

**When to use:** When you prefer an ORM-style API over raw SQL for database
operations.

```go
package main

import (
    "gorm.io/driver/sqlite"
    "gorm.io/gorm"
)

type Checkpoint struct {
    ID   string `gorm:"primarykey"`
    Data string
}

func main() {
    db, _ := gorm.Open(sqlite.Open("agent_state.db"), &gorm.Config{})
    db.AutoMigrate(&Checkpoint{})
    db.Create(&Checkpoint{ID: "thread-1", Data: "{}"})
}
```

---

## Token Counting

### `github.com/pkoukk/tiktoken-go` -- Go Tiktoken Port

```
go get github.com/pkoukk/tiktoken-go
```

A Go port of OpenAI's tiktoken tokenizer. Provides accurate token counting for
OpenAI models.

**When to use:** When you need precise token counts for context window management
in a Go application.

```go
package main

import (
    "fmt"

    "github.com/pkoukk/tiktoken-go"
)

func main() {
    enc, _ := tiktoken.EncodingForModel("gpt-4o")
    tokens := enc.Encode("Hello, how are you?", nil, nil)
    fmt.Printf("Token count: %d\n", len(tokens))
}
```

---

## Markdown

### `github.com/charmbracelet/glamour` (also listed in TUI section)

```
go get github.com/charmbracelet/glamour
```

The primary markdown rendering solution for Go terminal applications. Renders
markdown with syntax highlighting, colors, and proper formatting.

---

## YAML

### `gopkg.in/yaml.v3` -- YAML Parser

```
go get gopkg.in/yaml.v3
```

The standard YAML parser for Go. Supports YAML 1.2, struct tags for mapping,
and full serialization/deserialization.

**When to use:** When you need to parse YAML configuration files or skill
frontmatter.

```go
package main

import (
    "fmt"

    "gopkg.in/yaml.v3"
)

type SkillMeta struct {
    Name        string `yaml:"name"`
    Description string `yaml:"description"`
    Version     string `yaml:"version"`
}

func main() {
    data := []byte(`
name: web-research
description: Research topics on the web
version: "1.0"
`)
    var meta SkillMeta
    yaml.Unmarshal(data, &meta)
    fmt.Println(meta.Name) // web-research
}
```

---

## Config

### `github.com/spf13/viper` -- Configuration Management

```
go get github.com/spf13/viper
```

A complete configuration solution for Go applications. Reads from JSON, YAML,
TOML, environment variables, command-line flags, and remote config systems. Works
seamlessly with Cobra for CLI applications.

**When to use:** When you need a comprehensive configuration system that reads
from multiple sources with precedence ordering.

```go
package main

import (
    "fmt"

    "github.com/spf13/viper"
)

func main() {
    viper.SetDefault("model", "claude-sonnet-4-5-20250929")
    viper.SetDefault("max_tokens", 20000)

    viper.SetConfigName("agent")
    viper.SetConfigType("yaml")
    viper.AddConfigPath(".")
    viper.AddConfigPath("$HOME/.agent")

    viper.AutomaticEnv()

    viper.ReadInConfig()

    fmt.Println("Model:", viper.GetString("model"))
    fmt.Println("Max tokens:", viper.GetInt("max_tokens"))
}
```

---

## Quick Reference Table

| Category          | Package                        | Install                              | Equivalent in Deep Agents (Python)   |
|-------------------|--------------------------------|--------------------------------------|--------------------------------------|
| LLM SDK           | `anthropic-sdk-go`             | `go get github.com/anthropics/anthropic-sdk-go` | `langchain-anthropic`      |
| LLM SDK           | `openai-go`                    | `go get github.com/openai/openai-go` | `langchain-openai`                   |
| Agent Framework   | `langchaingo`                  | `go get github.com/tmc/langchaingo`  | `langchain` + `langgraph`            |
| TUI               | `bubbletea`                    | `go get github.com/charmbracelet/bubbletea` | `textual`                     |
| TUI               | `lipgloss`                     | `go get github.com/charmbracelet/lipgloss` | `rich` styles                  |
| TUI               | `glamour`                      | `go get github.com/charmbracelet/glamour` | `rich.markdown`                |
| TUI               | `bubbles`                      | `go get github.com/charmbracelet/bubbles` | `textual.widgets`              |
| TUI               | `huh`                          | `go get github.com/charmbracelet/huh` | `textual` forms                     |
| CLI               | `cobra`                        | `go get github.com/spf13/cobra`      | `argparse` / `click`                |
| CLI               | `urfave/cli`                   | `go get github.com/urfave/cli/v2`    | `argparse` / `click`                |
| Shell             | `os/exec`                      | stdlib                               | `subprocess`                         |
| File              | `os` / `path/filepath`         | stdlib                               | `pathlib`                            |
| File              | `doublestar`                   | `go get github.com/bmatcuk/doublestar/v4` | `wcmatch`                     |
| Search            | `ripgrep`                      | System package manager               | `ripgrep`                            |
| Search            | `regexp`                       | stdlib                               | `re`                                 |
| Diff              | `go-diff`                      | `go get github.com/sergi/go-diff`    | `difflib`                            |
| Persistence       | `go-sqlite3`                   | `go get github.com/mattn/go-sqlite3` | `sqlite3`                            |
| Persistence       | `modernc.org/sqlite`           | `go get modernc.org/sqlite`          | `sqlite3`                            |
| Persistence       | `gorm`                         | `go get gorm.io/gorm`               | `sqlalchemy`                         |
| Token Counting    | `tiktoken-go`                  | `go get github.com/pkoukk/tiktoken-go` | `count_tokens_approximately`      |
| Markdown          | `glamour`                      | `go get github.com/charmbracelet/glamour` | `rich.markdown`                |
| YAML              | `yaml.v3`                      | `go get gopkg.in/yaml.v3`           | `pyyaml`                             |
| Config            | `viper`                        | `go get github.com/spf13/viper`     | `pydantic-settings`                  |
