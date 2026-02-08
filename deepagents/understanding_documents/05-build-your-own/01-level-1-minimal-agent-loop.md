# Level 1: Minimal Agent Loop

> Prerequisite: [Roadmap and Overview](00-roadmap-and-overview.md)
>
> Next: [Level 2 -- Add File Tools](02-level-2-add-file-tools.md)

---

## Goal

Build the simplest possible agent: a loop that reads user input, sends it to an
LLM with a system prompt, displays the response, and repeats. No tools, no
files, no fancy UI -- just a conversation loop in ~20 lines of code.

This is the skeleton that every agentic system is built on. Even production
systems with thousands of lines of code have this exact loop at their core.

---

## The Concept

Every agent follows this pattern:

```
+---> Read user input
|         |
|         v
|     Send messages to LLM (system prompt + conversation history)
|         |
|         v
|     Display LLM response
|         |
|         v
+---- Append to history, repeat
```

Three things are essential:

1. **The system prompt** -- tells the LLM who it is and how to behave.
2. **The message history** -- the full conversation so far, so the LLM has
   context for follow-up questions.
3. **The loop** -- keeps going until the user decides to stop.

---

## Python Implementation

Install the Anthropic SDK:

```bash
pip install anthropic
```

Here is the complete agent in ~20 lines:

```python
import anthropic

client = anthropic.Anthropic()
messages = []

while True:
    user_input = input("You: ")
    messages.append({"role": "user", "content": user_input})
    response = client.messages.create(
        model="claude-sonnet-4-5-20250929",
        max_tokens=8096,
        system="You are a helpful coding assistant.",
        messages=messages,
    )
    assistant_msg = response.content[0].text
    messages.append({"role": "assistant", "content": assistant_msg})
    print(f"Assistant: {assistant_msg}")
```

Save this as `agent.py` and run it:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
python agent.py
```

### What Each Part Does

**`client = anthropic.Anthropic()`** -- Creates the API client. It automatically
reads `ANTHROPIC_API_KEY` from your environment variables.

**`messages = []`** -- The conversation history. This list grows with every
exchange. The LLM sees the entire history each time, which is how it maintains
context across turns.

**`messages.append({"role": "user", "content": user_input})`** -- Every message
has a `role` (either `"user"` or `"assistant"`) and `content` (the text). We
append the user's input before sending.

**`client.messages.create(...)`** -- The API call. We pass:
- `model`: Which LLM to use. Claude Sonnet 4.5 is a strong default.
- `max_tokens`: Maximum length of the response (in tokens, roughly 4 chars each).
- `system`: The system prompt. This is separate from the messages array.
- `messages`: The full conversation history.

**`response.content[0].text`** -- The response is a list of content blocks. For
a simple text response, there is one block with a `.text` attribute.

**`messages.append({"role": "assistant", ...})`** -- We append the assistant's
response to the history so the next turn sees it.

---

## JavaScript Implementation

Install the Anthropic SDK:

```bash
npm install @anthropic-ai/sdk
```

```javascript
import Anthropic from "@anthropic-ai/sdk";
import * as readline from "readline";

const client = new Anthropic();
const messages = [];

const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
});

function ask() {
  rl.question("You: ", async (userInput) => {
    if (!userInput.trim()) {
      ask();
      return;
    }

    messages.push({ role: "user", content: userInput });

    const response = await client.messages.create({
      model: "claude-sonnet-4-5-20250929",
      max_tokens: 8096,
      system: "You are a helpful coding assistant.",
      messages: messages,
    });

    const assistantMsg = response.content[0].text;
    messages.push({ role: "assistant", content: assistantMsg });
    console.log(`Assistant: ${assistantMsg}`);

    ask();
  });
}

ask();
```

Save as `agent.mjs` and run with:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
node agent.mjs
```

The JavaScript version is slightly longer because Node.js requires explicit
readline handling for interactive input. The core logic -- build messages, call
the API, append the response -- is identical.

---

## Go Implementation

Initialize a module and install the SDK:

```bash
go mod init myagent
go get github.com/anthropics/anthropic-sdk-go
```

```go
package main

import (
	"bufio"
	"context"
	"fmt"
	"os"

	"github.com/anthropics/anthropic-sdk-go"
	"github.com/anthropics/anthropic-sdk-go/option"
)

func main() {
	client := anthropic.NewClient(
		option.WithAPIKey(os.Getenv("ANTHROPIC_API_KEY")),
	)

	var messages []anthropic.MessageParam
	scanner := bufio.NewScanner(os.Stdin)

	for {
		fmt.Print("You: ")
		if !scanner.Scan() {
			break
		}
		userInput := scanner.Text()

		messages = append(messages, anthropic.NewUserMessage(
			anthropic.NewTextBlock(userInput),
		))

		response, err := client.Messages.New(context.Background(),
			anthropic.MessageNewParams{
				Model:     anthropic.ModelClaudeSonnet4_5_20250929,
				MaxTokens: 8096,
				System: []anthropic.TextBlockParam{
					anthropic.NewTextBlock("You are a helpful coding assistant."),
				},
				Messages: messages,
			},
		)
		if err != nil {
			fmt.Fprintf(os.Stderr, "Error: %v\n", err)
			continue
		}

		assistantMsg := response.Content[0].Text
		messages = append(messages, anthropic.NewAssistantMessage(
			anthropic.NewTextBlock(assistantMsg),
		))
		fmt.Printf("Assistant: %s\n", assistantMsg)
	}
}
```

Run with:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
go run main.go
```

---

## Understanding the Message Format

The messages array is the core data structure. After a few turns, it looks like:

```json
[
  {"role": "user", "content": "What is a goroutine?"},
  {"role": "assistant", "content": "A goroutine is a lightweight thread..."},
  {"role": "user", "content": "How do I create one?"},
  {"role": "assistant", "content": "You use the go keyword: go myFunc()..."}
]
```

The LLM sees this entire history on every call. This is how it "remembers" the
conversation. It does not actually have memory -- it re-reads everything each
time. This has implications:

1. **Cost**: Every turn sends the full history. Longer conversations cost more.
2. **Context window**: LLMs have a maximum context size (e.g., 200K tokens for
   Claude). Eventually the history will not fit, and you will need summarization
   (Level 6).
3. **Order matters**: The most recent messages have the strongest influence on
   the LLM's response.

---

## Why the System Prompt Matters

The system prompt `"You are a helpful coding assistant."` is minimal here. In a
real agent, the system prompt is much longer and more specific. It tells the LLM:

- What tools it has available (Level 2)
- How to use those tools correctly
- What constraints to follow (e.g., "never delete files without asking")
- What its personality and communication style should be

Deep Agents uses a system prompt that is hundreds of lines long, assembled
dynamically from a base prompt plus middleware injections. You will build
toward that incrementally.

---

## Trying It Out

Run your agent and try these conversations:

```
You: Write a Python function that reverses a string.
Assistant: Here's a simple function...

You: Now make it handle Unicode correctly.
Assistant: Good point! The previous version...

You: What did I ask you first?
Assistant: You asked me to write a Python function that reverses a string.
```

The third question works because the LLM sees the full history. Without the
message array, it would have no idea what you asked previously.

---

## What This Agent Cannot Do (Yet)

This agent can only talk. It cannot:

- Read or write files (Level 2)
- Run commands (Level 3)
- Show formatted output (Level 4)
- Take any action in the real world

It is a chatbot, not an agent. The distinction is that an **agent can take
actions** via tools. That is what Level 2 adds.

---

## What You Learned

1. **The conversation loop**: read input, call LLM, display output, repeat.
2. **Message history**: a growing list of `{role, content}` objects that the LLM
   sees in full on every turn.
3. **System prompts**: a separate instruction that shapes the LLM's behavior.
4. **The API pattern**: create a client, call `messages.create()`, read the
   response content.

---

## Package Reference

| Language   | Package                                | Install                          |
|------------|----------------------------------------|----------------------------------|
| Python     | `anthropic`                            | `pip install anthropic`          |
| JavaScript | `@anthropic-ai/sdk`                    | `npm install @anthropic-ai/sdk`  |
| Go         | `github.com/anthropics/anthropic-sdk-go` | `go get github.com/anthropics/anthropic-sdk-go` |

For other LLM providers, the equivalent packages are:

| Provider  | Python           | JavaScript       | Go                             |
|-----------|------------------|------------------|--------------------------------|
| OpenAI    | `openai`         | `openai`         | `github.com/openai/openai-go`  |
| Google    | `google-genai`   | `@google/genai`  | `google.golang.org/genai`      |

---

> Next: [Level 2 -- Add File Tools](02-level-2-add-file-tools.md) -- Make it agentic by giving it tools.
