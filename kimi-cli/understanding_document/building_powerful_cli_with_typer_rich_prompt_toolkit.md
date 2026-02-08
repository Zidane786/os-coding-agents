# Building a Powerful CLI with Typer, Rich, and Prompt-Toolkit

This document explains how Kimi Code CLI combines **Typer**, **Rich**, and **prompt-toolkit** to create an advanced, interactive command-line interface with features like:

- Rich command-line parsing with subcommands
- Beautiful terminal output with colors, tables, and panels
- Interactive shell mode with autocomplete and syntax highlighting
- Async-based architecture for concurrent operations
- Multiple UI modes (shell, print, ACP server, Wire protocol)

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Typer: The CLI Framework](#typer-the-cli-framework)
3. [Rich: Beautiful Terminal Output](#rich-beautiful-terminal-output)
4. [Prompt-Toolkit: Interactive TUI](#prompt-toolkit-interactive-tui)
5. [Combining All Three](#combining-all-three)
6. [Advanced Patterns](#advanced-patterns)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Entry Point                              │
│              src/kimi_cli/cli/__init__.py                   │
│                      (Typer)                                │
└───────────────────────┬─────────────────────────────────────┘
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
┌──────────────┐ ┌────────────┐ ┌──────────────┐
│   Commands   │ │ Sub-typer  │ │  Callback    │
│  (login,     │ │  (mcp,     │ │  (default    │
│  logout ...)  │ │  web ...)  │ │   agent)     │
└──────────────┘ └────────────┘ └──────┬───────┘
                                       │
                        ┌──────────────┴──────────────┐
                        ▼                             ▼
               ┌────────────────┐          ┌─────────────────┐
               │   KimiCLI      │          │  Shell / Print  │
               │   (app.py)     │          │    / ACP UI     │
               └────────┬───────┘          └────────┬────────┘
                        │                           │
                        ▼                           ▼
               ┌────────────────┐          ┌─────────────────┐
               │   KimiSoul     │          │ CustomPromptSession
               │  (agent loop)  │          │  (prompt-toolkit)│
               └────────────────┘          └─────────────────┘
```

---

## Typer: The CLI Framework

### 1. Basic Typer Setup

```python
import typer
from typing import Annotated
from pathlib import Path

# Create the main CLI app
cli = typer.Typer(
    help="My awesome CLI tool",
    add_completion=False,  # Disable shell completion for simplicity
    context_settings={"help_option_names": ["-h", "--help"]},
)

# Entry point command (runs when no subcommand is given)
@cli.callback(invoke_without_command=True)
def main(
    ctx: typer.Context,
    version: Annotated[
        bool,
        typer.Option(
            "--version", "-V",
            help="Show version and exit",
            is_eager=True,  # Process before other options
        ),
    ] = False,
    verbose: Annotated[bool, typer.Option("--verbose", "-v")] = False,
):
    """Main entry point - runs when no subcommand is specified."""
    if ctx.invoked_subcommand is not None:
        return  # A subcommand was invoked, skip main logic
    
    # Your main logic here
    typer.echo(f"Running main with verbose={verbose}")

# Define subcommands
@cli.command()
def login(
    username: Annotated[str, typer.Option("--username", "-u", help="Your username")],
    password: Annotated[str, typer.Option("--password", "-p", prompt=True, hide_input=True)],
):
    """Login to the service."""
    typer.echo(f"Logging in as {username}...")

@cli.command()
def process(
    input_file: Annotated[Path, typer.Argument(help="Input file to process")],
    output: Annotated[Path, typer.Option("--output", "-o")] = Path("output.txt"),
    threads: Annotated[int, typer.Option("--threads", "-t", min=1, max=16)] = 4,
):
    """Process a file with multiple threads."""
    if not input_file.exists():
        raise typer.BadParameter(f"File not found: {input_file}")
    typer.echo(f"Processing {input_file} with {threads} threads...")

# Run the CLI
if __name__ == "__main__":
    cli()
```

### 2. Advanced Typer Patterns from Kimi CLI

#### Multi-level Subcommands with `add_typer()`

```python
# Create sub-typers for different feature groups
mcp_cli = typer.Typer(help="MCP server management")
web_cli = typer.Typer(help="Web UI commands")

@mcp_cli.command()
def list():
    """List MCP servers."""
    pass

@mcp_cli.command()
def add(url: str):
    """Add an MCP server."""
    pass

# Attach sub-typers to main CLI
cli.add_typer(mcp_cli, name="mcp")
cli.add_typer(web_cli, name="web")

# Usage: $ mycli mcp list
#        $ mycli mcp add <url>
```

#### Validation and Error Handling

```python
def validate_config_callback(value: str) -> str:
    """Validate configuration string."""
    if not value.strip():
        raise typer.BadParameter("Config cannot be empty")
    try:
        # Try parsing as JSON/TOML
        json.loads(value)
    except json.JSONDecodeError as e:
        raise typer.BadParameter(f"Invalid JSON: {e}")
    return value

@cli.callback()
def main(
    config: Annotated[
        str | None,
        typer.Option(
            "--config",
            help="Config JSON string",
            callback=validate_config_callback,
        ),
    ] = None,
):
    pass
```

#### Conflicting Options Validation

```python
def check_conflicting_options(**options: bool) -> None:
    """Ensure only one option in a group is set."""
    active = [name for name, value in options.items() if value]
    if len(active) > 1:
        raise typer.BadParameter(
            f"Cannot combine {', '.join(active)}",
            param_hint=active[0]
        )

@cli.callback()
def main(
    print_mode: bool = False,
    acp_mode: bool = False,
    wire_mode: bool = False,
):
    check_conflicting_options(
        **{"--print": print_mode, "--acp": acp_mode, "--wire": wire_mode}
    )
```

---

## Rich: Beautiful Terminal Output

### 1. Rich Console Setup

```python
from rich.console import Console
from rich.panel import Panel
from rich.table import Table
from rich.text import Text
from rich.status import Status
from rich.progress import Progress, SpinnerColumn, TextColumn

# Create a global console instance
console = Console()

# Print styled text
console.print("[bold green]Success![/bold green] Operation completed.")
console.print("[red]Error:[/red] Something went wrong.")
console.print("[yellow]Warning:[/yellow] Deprecated feature used.")
```

### 2. Creating Beautiful Panels

```python
def print_welcome():
    """Print a beautiful welcome panel like Kimi CLI."""
    logo = Text.from_markup("""\
[blue]▐█▛█▛█▌
▐█████▌[/blue]
""")
    
    # Create a table for layout
    table = Table(show_header=False, show_edge=False, box=None)
    table.add_column(justify="left")
    table.add_column(justify="left")
    table.add_row(logo, Text("Welcome to My CLI!\nSend /help for help."))
    
    # Info rows
    info_rows = [
        Text("Directory: /home/user/project", style="grey50"),
        Text("Session: abc-123-def", style="grey50"),
        Text("Model: gpt-4 (from env)", style="yellow"),  # Warning style
    ]
    
    # Combine everything in a panel
    from rich.console import Group
    panel = Panel(
        Group(table, *info_rows),
        border_style="blue",
        expand=False,
        padding=(1, 2),
    )
    console.print(panel)
```

### 3. Status Indicators and Progress

```python
async def login_with_status():
    """Show status during async operations."""
    with console.status("[bold green]Authenticating...") as status:
        # Simulate async work
        await asyncio.sleep(2)
        status.update("[bold blue]Fetching user data...")
        await asyncio.sleep(1)
    
    console.print("[green]✓[/green] Login successful!")

# With progress bars
with Progress(
    SpinnerColumn(),
    TextColumn("[progress.description]{task.description}"),
    console=console,
) as progress:
    task = progress.add_task("Processing files...", total=100)
    for i in range(100):
        await process_file(i)
        progress.advance(task)
```

### 4. Tables for Structured Data

```python
def print_server_list(servers: list[dict]):
    """Print servers in a nice table."""
    table = Table(
        title="MCP Servers",
        show_header=True,
        header_style="bold magenta",
    )
    table.add_column("Name", style="cyan")
    table.add_column("URL", style="green")
    table.add_column("Status", style="yellow")
    table.add_column("Tools", justify="right")
    
    for server in servers:
        status_emoji = "🟢" if server["connected"] else "🔴"
        table.add_row(
            server["name"],
            server["url"],
            f"{status_emoji} {server['status']}",
            str(len(server.get("tools", []))),
        )
    
    console.print(table)
```

---

## Prompt-Toolkit: Interactive TUI

### 1. Basic Prompt Session

```python
from prompt_toolkit import PromptSession
from prompt_toolkit.styles import Style
from prompt_toolkit.completion import WordCompleter

# Simple styled prompt
style = Style.from_dict({
    'prompt': '#00aa00 bold',      # Green prompt
    'command': '#ff0000',           # Red commands
})

session = PromptSession(style=style)

# With autocomplete
commands = ['help', 'exit', 'list', 'show', 'config']
completer = WordCompleter(commands, ignore_case=True)

while True:
    try:
        text = session.prompt(
            '> ',
            completer=completer,
            complete_while_typing=True,
        )
        print(f"You entered: {text}")
    except KeyboardInterrupt:
        continue
    except EOFError:
        break
```

### 2. Advanced Prompt Session (Kimi-Style)

```python
from prompt_toolkit import PromptSession
from prompt_toolkit.key_binding import KeyBindings
from prompt_toolkit.lexers import PygmentsLexer
from prompt_toolkit.styles import Style
from prompt_toolkit.completion import Completer, Completion
from prompt_toolkit.document import Document
from pygments.lexers import MarkdownLexer

class SlashCommandCompleter(Completer):
    """Custom completer for slash commands."""
    
    def __init__(self, commands: dict[str, str]):
        self.commands = commands
    
    def get_completions(self, document: Document, complete_event):
        text = document.text_before_cursor
        if text.startswith('/'):
            for cmd, desc in self.commands.items():
                if cmd.startswith(text):
                    yield Completion(
                        cmd,
                        start_position=-len(text),
                        display=f"{cmd} - {desc}",
                    )

class CustomPromptSession:
    """Advanced prompt session like Kimi CLI."""
    
    def __init__(self):
        self.style = Style.from_dict({
            'prompt': '#0088ff bold',
            'shell-mode': '#ff8800',     # Orange for shell mode indicator
        })
        
        self.bindings = KeyBindings()
        self.is_shell_mode = False
        self._setup_key_bindings()
        
        self.completer = SlashCommandCompleter({
            '/help': 'Show help',
            '/exit': 'Exit the application',
            '/clear': 'Clear the screen',
            '/mode': 'Toggle shell mode',
        })
        
        self.session = PromptSession(
            style=self.style,
            key_bindings=self.bindings,
            completer=self.completer,
            complete_while_typing=True,
            lexer=PygmentsLexer(MarkdownLexer),  # Syntax highlighting
            multiline=True,                       # Support multiline input
        )
    
    def _setup_key_bindings(self):
        """Setup custom key bindings."""
        
        @self.bindings.add('c-x')  # Ctrl+X
        def toggle_mode(event):
            """Toggle between agent mode and shell mode."""
            self.is_shell_mode = not self.is_shell_mode
            # Show toast/notification
            mode = "SHELL" if self.is_shell_mode else "AGENT"
            print(f"\n[Switching to {mode} mode]")
        
        @self.bindings.add('c-c')  # Ctrl+C
        def handle_interrupt(event):
            """Handle Ctrl+C gracefully."""
            if len(event.app.current_buffer.text) > 0:
                event.app.current_buffer.reset()
            else:
                event.app.exit(exception=KeyboardInterrupt())
        
        @self.bindings.add('c-d')  # Ctrl+D
        def handle_eof(event):
            """Handle Ctrl+D (EOF)."""
            event.app.exit(exception=EOFError())
    
    def get_prompt_text(self) -> str:
        """Dynamic prompt based on mode."""
        if self.is_shell_mode:
            return [('class:shell-mode', ' $ ')]
        return [('class:prompt', ' Kimi> ')]
    
    async def prompt(self) -> str:
        """Get user input."""
        return await self.session.prompt_async(
            self.get_prompt_text(),
            wrap_lines=True,
        )
```

### 3. Async Prompt Integration

```python
import asyncio
from prompt_toolkit import PromptSession

class InteractiveShell:
    def __init__(self):
        self.session = PromptSession()
        self.running = True
    
    async def run(self):
        """Main async loop."""
        while self.running:
            try:
                # Non-blocking prompt
                user_input = await self.session.prompt_async(
                    '> ',
                    rprompt='Press Ctrl+D to exit',
                )
                
                if not user_input.strip():
                    continue
                
                # Process the command
                await self.process_command(user_input)
                
            except KeyboardInterrupt:
                print("\nTip: Press Ctrl+D to exit")
            except EOFError:
                print("\nGoodbye!")
                break
    
    async def process_command(self, command: str):
        """Process user commands."""
        if command in ('exit', 'quit'):
            self.running = False
            return
        
        # Run shell commands in background
        if command.startswith('!'):
            await self.run_shell_command(command[1:])
            return
        
        # Handle slash commands
        if command.startswith('/'):
            await self.handle_slash_command(command)
            return
        
        # Default: send to agent
        print(f"Agent: Processing '{command}'...")
    
    async def run_shell_command(self, cmd: str):
        """Execute shell command asynchronously."""
        proc = await asyncio.create_subprocess_shell(
            cmd,
            stdout=asyncio.subprocess.PIPE,
            stderr=asyncio.subprocess.PIPE,
        )
        stdout, stderr = await proc.communicate()
        
        if stdout:
            print(stdout.decode())
        if stderr:
            print(f"Error: {stderr.decode()}", file=sys.stderr)

# Run it
async def main():
    shell = InteractiveShell()
    await shell.run()

if __name__ == "__main__":
    asyncio.run(main())
```

---

## Combining All Three

### Complete Example: A Kimi-Style CLI

```python
#!/usr/bin/env python3
"""
Complete example of a powerful CLI combining:
- Typer for command structure
- Rich for beautiful output
- Prompt-toolkit for interactive mode
"""

import asyncio
import sys
from typing import Annotated
from dataclasses import dataclass
from enum import Enum

import typer
from rich.console import Console
from rich.panel import Panel
from rich.text import Text
from rich.table import Table
from rich.status import Status
from prompt_toolkit import PromptSession
from prompt_toolkit.key_binding import KeyBindings
from prompt_toolkit.styles import Style

# ============================================================================
# 1. Rich Console Setup
# ============================================================================

console = Console()

def print_welcome_banner():
    """Print a beautiful welcome banner."""
    logo = Text.from_markup("""\
[bold blue]
╭─────────────────╮
│  MY CLI TOOL    │
╰─────────────────╯
[/bold blue]
""")
    
    info = Text.from_markup("""\
[cyan]Version:[/cyan] 1.0.0
[cyan]Mode:[/cyan] Interactive Shell

[grey50]Tip: Press Ctrl+X to toggle shell mode
     Type /help for available commands[/grey50]
""")
    
    panel = Panel(
        logo + info,
        border_style="blue",
        expand=False,
    )
    console.print(panel)

# ============================================================================
# 2. Prompt-Toolkit Session
# ============================================================================

class PromptMode(Enum):
    AGENT = "agent"
    SHELL = "shell"

@dataclass
class UserInput:
    """Parsed user input."""
    mode: PromptMode
    content: str
    command: str  # For shell mode

class CustomPromptSession:
    """Advanced prompt session with mode switching."""
    
    def __init__(self):
        self.mode = PromptMode.AGENT
        self.bindings = KeyBindings()
        self._setup_bindings()
        
        self.style = Style.from_dict({
            'agent-prompt': '#0088ff bold',
            'shell-prompt': '#ff8800 bold',
            'rprompt': '#666666',
        })
        
        self.session = PromptSession(
            style=self.style,
            key_bindings=self.bindings,
            multiline=False,
        )
    
    def _setup_bindings(self):
        @self.bindings.add('c-x')  # Ctrl+X to toggle mode
        def toggle_mode(event):
            self.mode = PromptMode.SHELL if self.mode == PromptMode.AGENT else PromptMode.AGENT
            # Force prompt refresh
            event.app.invalidate()
        
        @self.bindings.add('c-c')
        def handle_interrupt(event):
            if event.app.current_buffer.text:
                event.app.current_buffer.reset()
            else:
                raise KeyboardInterrupt()
        
        @self.bindings.add('c-d')
        def handle_eof(event):
            raise EOFError()
    
    def get_prompt(self):
        """Get prompt based on current mode."""
        if self.mode == PromptMode.SHELL:
            return [('class:shell-prompt', ' $ ')]
        return [('class:agent-prompt', ' ➜ ')]
    
    def get_rprompt(self):
        """Right-side prompt showing current mode."""
        mode_text = "SHELL MODE" if self.mode == PromptMode.SHELL else "AGENT MODE"
        return [('class:rprompt', f' [{mode_text}] Ctrl+X to toggle')]
    
    async def prompt(self) -> UserInput:
        """Get input from user."""
        text = await self.session.prompt_async(
            self.get_prompt(),
            rprompt=self.get_rprompt(),
        )
        
        return UserInput(
            mode=self.mode,
            content=text,
            command=text.strip(),
        )

# ============================================================================
# 3. Typer CLI Structure
# ============================================================================

cli = typer.Typer(
    help="My Powerful CLI Tool",
    add_completion=False,
)

@cli.callback(invoke_without_command=True)
def main(
    ctx: typer.Context,
    version: Annotated[
        bool,
        typer.Option("--version", "-V", is_eager=True),
    ] = False,
    command: Annotated[
        str | None,
        typer.Option("--command", "-c", help="Run a single command and exit"),
    ] = None,
):
    """Interactive CLI with rich features."""
    if version:
        typer.echo("MyCLI version 1.0.0")
        raise typer.Exit()
    
    if ctx.invoked_subcommand is not None:
        return
    
    # Run interactive shell
    asyncio.run(run_interactive_shell(command))

@cli.command()
def status():
    """Show system status."""
    table = Table(title="System Status")
    table.add_column("Component", style="cyan")
    table.add_column("Status", style="green")
    table.add_column("Details", style="yellow")
    
    table.add_row("API", "✓ Connected", "Latency: 23ms")
    table.add_row("Database", "✓ Healthy", "Uptime: 99.9%")
    table.add_row("Cache", "⚠ Warning", "Usage: 87%")
    
    console.print(table)

# ============================================================================
# 4. Interactive Shell Implementation
# ============================================================================

async def run_interactive_shell(single_command: str | None = None):
    """Run the interactive shell."""
    print_welcome_banner()
    
    if single_command:
        # Run single command in non-interactive mode
        with Status("Processing...", console=console):
            await process_agent_input(single_command)
        return
    
    prompt_session = CustomPromptSession()
    
    while True:
        try:
            user_input = await prompt_session.prompt()
            
            if not user_input.content.strip():
                continue
            
            if user_input.command in ('exit', 'quit', '/exit'):
                console.print("[yellow]Goodbye![/yellow]")
                break
            
            if user_input.mode == PromptMode.SHELL:
                await run_shell_command(user_input.command)
            else:
                await process_agent_input(user_input.content)
                
        except KeyboardInterrupt:
            console.print("\n[grey50]Tip: Type 'exit' or press Ctrl+D to quit[/grey50]")
        except EOFError:
            console.print("\n[yellow]Goodbye![/yellow]")
            break

async def run_shell_command(command: str):
    """Execute a shell command."""
    console.print(f"[dim]$ {command}[/dim]")
    
    proc = await asyncio.create_subprocess_shell(
        command,
        stdout=asyncio.subprocess.PIPE,
        stderr=asyncio.subprocess.PIPE,
    )
    
    stdout, stderr = await proc.communicate()
    
    if stdout:
        console.print(stdout.decode(), end="")
    if stderr:
        console.print(f"[red]{stderr.decode()}[/red]", end="")

async def process_agent_input(content: str):
    """Process input in agent mode."""
    if content.startswith('/'):
        # Handle slash commands
        cmd = content[1:].split()[0]
        console.print(f"[cyan]Executing command: {cmd}[/cyan]")
    else:
        # Simulate AI processing
        with console.status("[bold green]Thinking..."):
            await asyncio.sleep(1)
        console.print(f"[green]Response:[/green] Processed '{content}'")

# ============================================================================
# 5. Run
# ============================================================================

if __name__ == "__main__":
    cli()
```

---

## Advanced Patterns

### 1. Multiple UI Modes

Like Kimi CLI, you can support multiple UI modes:

```python
class KimiCLI:
    """Support shell, print, ACP, and Wire modes."""
    
    async def run_shell(self, command: str | None = None):
        """Interactive shell with prompt-toolkit."""
        from .ui.shell import Shell
        shell = Shell(self.soul)
        return await shell.run(command)
    
    async def run_print(self, command: str | None = None):
        """Non-interactive print mode."""
        from .ui.print import Print
        printer = Print(self.soul)
        return await printer.run(command)
    
    async def run_acp(self):
        """ACP server mode for IDE integration."""
        from .ui.acp import ACP
        acp = ACP(self.soul)
        await acp.run()
```

### 2. Async Architecture with Wire Protocol

```python
from dataclasses import dataclass
from typing import AsyncGenerator

@dataclass
class WireMessage:
    """Message for UI-soul communication."""
    type: str
    content: dict

class Wire:
    """Bidirectional communication channel."""
    
    async def send(self, msg: WireMessage):
        """Send message to UI."""
        pass
    
    async def receive(self) -> WireMessage:
        """Receive message from UI."""
        pass

async def run_soul(
    soul: Soul,
    user_input: str,
    ui_callback: Callable[[Wire], Awaitable],
    cancel_event: asyncio.Event,
) -> None:
    """Run the agent with wire protocol for UI updates."""
    wire = Wire()
    
    # Start UI loop
    ui_task = asyncio.create_task(ui_callback(wire))
    
    # Run agent loop
    try:
        while not cancel_event.is_set():
            # Process and yield updates via wire
            await wire.send(WireMessage("thinking", {}))
            # ... agent logic ...
    finally:
        ui_task.cancel()
```

### 3. Slash Command Registry

```python
from dataclasses import dataclass
from typing import Callable, Any

@dataclass
class SlashCommand:
    name: str
    description: str
    func: Callable[..., Any]

class SlashRegistry:
    """Registry for slash commands."""
    
    def __init__(self):
        self._commands: dict[str, SlashCommand] = {}
    
    def register(self, name: str, description: str):
        """Decorator to register a slash command."""
        def decorator(func):
            self._commands[name] = SlashCommand(name, description, func)
            return func
        return decorator
    
    def find_command(self, name: str) -> SlashCommand | None:
        return self._commands.get(name)
    
    def list_commands(self) -> list[SlashCommand]:
        return list(self._commands.values())

# Usage
registry = SlashRegistry()

@registry.register("help", "Show help information")
def cmd_help(shell, args: str):
    console.print("Available commands: ...")

@registry.register("clear", "Clear the screen")
def cmd_clear(shell, args: str):
    console.clear()
```

### 4. Error Handling and Logging

```python
import logging
from rich.logging import RichHandler

# Setup rich logging
logging.basicConfig(
    level=logging.INFO,
    format="%(message)s",
    datefmt="[%X]",
    handlers=[RichHandler(console=console, rich_tracebacks=True)]
)

logger = logging.getLogger(__name__)

# In your CLI
def handle_errors(func):
    """Decorator for consistent error handling."""
    async def wrapper(*args, **kwargs):
        try:
            return await func(*args, **kwargs)
        except typer.BadParameter as e:
            # Typer handles these with nice output
            raise
        except KeyboardInterrupt:
            console.print("\n[yellow]Interrupted by user[/yellow]")
        except Exception as e:
            logger.exception("Unexpected error")
            console.print(f"[red]Error: {e}[/red]")
            raise typer.Exit(1)
    return wrapper
```

---

## Summary

| Package | Purpose | Key Features Used in Kimi CLI |
|---------|---------|------------------------------|
| **Typer** | CLI framework | Nested subcommands, validation, async support |
| **Rich** | Terminal output | Panels, tables, status, styled text, logging |
| **Prompt-Toolkit** | Interactive TUI | Custom key bindings, autocomplete, multiline input |

### Key Takeaways

1. **Typer** provides the command structure and parsing
2. **Rich** makes output beautiful and user-friendly
3. **Prompt-Toolkit** enables rich interactive experiences
4. **Asyncio** ties it all together for responsive, concurrent operations
5. The **Wire protocol** pattern decouples UI from business logic

This combination allows you to build CLI tools that feel modern, responsive, and professional—just like Kimi Code CLI!
