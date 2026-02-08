# Level 9: Codebase Indexing

> Prerequisite: [Level 8: Session Persistence](08-level-8-session-persistence.md)
>
> Next: [Level 10: IDE Integration](10-level-10-ide-integration.md)

---

## Goal

Give your agent fast file discovery and content search across codebases of
any size. By the end of this level, your agent can find any file or code
pattern instantly -- without vector databases, embeddings, or upfront
indexing.

---

## The Key Insight

**You do NOT need vector databases or embeddings for coding agents.**

This is counterintuitive if you come from the RAG (Retrieval-Augmented
Generation) world, where semantic search over embeddings is standard. But
coding is fundamentally different from natural language search:

- When a developer says "find the authentication middleware," they mean a file
  or function with "auth" or "authentication" in its name or contents.
- When they say "where is `UserSession` defined," they want an exact string
  match, not a semantically similar concept.
- Code has structure (file paths, function names, class names, imports) that
  makes exact search extremely effective.

The right tools for code search are the same ones developers already use:
**glob patterns** for file discovery and **ripgrep** for content search.

---

## Glob-Based File Discovery

Glob patterns let the agent find files by name patterns. This is the
equivalent of "show me all Python files in the src directory."

### Pattern Syntax

| Pattern | Matches | Example Matches |
|---------|---------|-----------------|
| `*.py` | Python files in current dir | `main.py`, `test.py` |
| `**/*.py` | Python files recursively | `src/auth/login.py` |
| `src/**/*.ts` | TypeScript in src/ | `src/api/routes.ts` |
| `**/test_*.py` | Test files anywhere | `tests/test_auth.py` |
| `*.{js,ts}` | JS or TS files | `index.js`, `app.ts` |

### Python

```python
from pathlib import Path

def glob_files(root: str, pattern: str) -> list[str]:
    """Find files matching a glob pattern."""
    root_path = Path(root)
    matches = sorted(root_path.rglob(pattern))
    return [str(m.relative_to(root_path)) for m in matches if m.is_file()]

# Usage
files = glob_files("/project", "**/*.py")
# ['src/main.py', 'src/auth/login.py', 'tests/test_auth.py']
```

**Packages:** `pathlib` (stdlib), `wcmatch` (extended glob with brace
expansion and negation patterns)

For more advanced matching:

```python
from wcmatch import glob as wcglob

# wcmatch supports brace expansion and negation
matches = wcglob.glob("**/*.{py,ts}", flags=wcglob.BRACE | wcglob.GLOBSTAR)
```

### JavaScript

```javascript
import fastGlob from "fast-glob";

async function globFiles(root, pattern) {
  const matches = await fastGlob(pattern, {
    cwd: root,
    onlyFiles: true,
    dot: false, // skip dotfiles by default
  });
  return matches.sort();
}

// Usage
const files = await globFiles("/project", "**/*.ts");
// ['src/api/routes.ts', 'src/index.ts']
```

**Packages:** `fast-glob` (fastest, most popular), `glob` (Node.js built-in
since v22), `globby` (convenience wrapper)

### Go

```go
import (
    "path/filepath"
    "github.com/bmatcuk/doublestar/v4"
)

func globFiles(root, pattern string) ([]string, error) {
    // Standard library -- single-level wildcards only
    matches, err := filepath.Glob(filepath.Join(root, pattern))
    if err != nil {
        return nil, err
    }
    return matches, nil
}

func doublestarGlob(root, pattern string) ([]string, error) {
    // doublestar -- supports ** recursive patterns
    matches, err := doublestar.Glob(os.DirFS(root), pattern)
    if err != nil {
        return nil, err
    }
    return matches, nil
}
```

**Packages:** `filepath` (stdlib, limited), `github.com/bmatcuk/doublestar`
(full glob support including `**`)

---

## Content Search with Ripgrep

Ripgrep (`rg`) is the fastest file content search tool available. It is
purpose-built for searching codebases:

- **Speed**: Multi-threaded, often 10-100x faster than `grep`
- **Smart defaults**: Respects `.gitignore`, skips binary files, skips
  hidden directories
- **Structured output**: `--json` flag produces machine-parseable results
- **Unicode-aware**: Handles any file encoding correctly

### Integration: Shell Out to `rg`

The simplest and most effective approach is to call ripgrep as a subprocess
and parse its JSON output:

### Python

```python
import subprocess
import json

def ripgrep_search(
    pattern: str,
    path: str,
    *,
    glob_filter: str | None = None,
    context_lines: int = 0,
    max_results: int = 100,
    fixed_strings: bool = False,
) -> list[dict]:
    """Search file contents using ripgrep."""
    cmd = ["rg", "--json", "--max-count", str(max_results)]

    if fixed_strings:
        cmd.append("--fixed-strings")  # literal search, not regex
    if context_lines > 0:
        cmd.extend(["-C", str(context_lines)])
    if glob_filter:
        cmd.extend(["--glob", glob_filter])

    cmd.extend([pattern, path])

    try:
        result = subprocess.run(cmd, capture_output=True, text=True, timeout=30)
    except FileNotFoundError:
        # ripgrep not installed -- fall back to Python regex search
        return python_fallback_search(pattern, path)

    matches = []
    for line in result.stdout.strip().split("\n"):
        if not line:
            continue
        data = json.loads(line)
        if data["type"] == "match":
            match_data = data["data"]
            matches.append({
                "file": match_data["path"]["text"],
                "line_number": match_data["line_number"],
                "content": match_data["lines"]["text"].rstrip(),
            })
    return matches

def python_fallback_search(pattern: str, path: str) -> list[dict]:
    """Fallback when ripgrep is not installed."""
    import re
    from pathlib import Path

    matches = []
    regex = re.compile(pattern)
    for file_path in Path(path).rglob("*"):
        if not file_path.is_file():
            continue
        try:
            text = file_path.read_text(errors="ignore")
            for i, line in enumerate(text.splitlines(), 1):
                if regex.search(line):
                    matches.append({
                        "file": str(file_path),
                        "line_number": i,
                        "content": line.rstrip(),
                    })
        except (OSError, UnicodeDecodeError):
            continue
    return matches
```

### JavaScript

```javascript
import { execFile } from "node:child_process";
import { promisify } from "node:util";

const execFileAsync = promisify(execFile);

async function ripgrepSearch(pattern, path, options = {}) {
  const args = ["--json"];

  if (options.fixedStrings) args.push("--fixed-strings");
  if (options.glob) args.push("--glob", options.glob);
  if (options.context) args.push("-C", String(options.context));

  args.push(pattern, path);

  try {
    const { stdout } = await execFileAsync("rg", args, { timeout: 30000 });
    return stdout
      .trim()
      .split("\n")
      .filter(Boolean)
      .map((line) => JSON.parse(line))
      .filter((entry) => entry.type === "match")
      .map((entry) => ({
        file: entry.data.path.text,
        lineNumber: entry.data.line_number,
        content: entry.data.lines.text.trimEnd(),
      }));
  } catch (err) {
    if (err.code === "ENOENT") {
      // ripgrep not installed -- use Node.js fallback
      return nodeFallbackSearch(pattern, path);
    }
    throw err;
  }
}
```

### Go

```go
import (
    "bufio"
    "encoding/json"
    "os/exec"
)

type GrepMatch struct {
    File       string `json:"file"`
    LineNumber int    `json:"line_number"`
    Content    string `json:"content"`
}

func ripgrepSearch(pattern, path string, fixedStrings bool) ([]GrepMatch, error) {
    args := []string{"--json"}
    if fixedStrings {
        args = append(args, "--fixed-strings")
    }
    args = append(args, pattern, path)

    cmd := exec.Command("rg", args...)
    stdout, err := cmd.StdoutPipe()
    if err != nil {
        return nil, err
    }
    if err := cmd.Start(); err != nil {
        return nil, err
    }

    var matches []GrepMatch
    scanner := bufio.NewScanner(stdout)
    for scanner.Scan() {
        var entry map[string]interface{}
        json.Unmarshal(scanner.Bytes(), &entry)
        if entry["type"] == "match" {
            data := entry["data"].(map[string]interface{})
            pathData := data["path"].(map[string]interface{})
            linesData := data["lines"].(map[string]interface{})
            matches = append(matches, GrepMatch{
                File:       pathData["text"].(string),
                LineNumber: int(data["line_number"].(float64)),
                Content:    linesData["text"].(string),
            })
        }
    }

    cmd.Wait()
    return matches, nil
}
```

---

## Output Modes

Your grep tool should support multiple output modes, depending on what the
agent needs:

| Mode | What it returns | When to use |
|------|-----------------|-------------|
| `files_with_matches` | File paths only | "Which files mention auth?" |
| `content` | Matching lines with context | "Show me where UserSession is used" |
| `count` | Match counts per file | "How many TODOs are in each file?" |

```python
def grep_tool(
    pattern: str,
    path: str = ".",
    output_mode: str = "files_with_matches",
    context_lines: int = 2,
) -> str:
    """Search file contents. Modes: files_with_matches, content, count."""

    if output_mode == "files_with_matches":
        cmd = ["rg", "--files-with-matches", pattern, path]
    elif output_mode == "count":
        cmd = ["rg", "--count", pattern, path]
    else:  # content
        cmd = ["rg", "-n", "-C", str(context_lines), pattern, path]

    result = subprocess.run(cmd, capture_output=True, text=True)
    return result.stdout
```

---

## How the Agent "Indexes" a Codebase

There is no upfront indexing step. The agent explores on demand using a
natural progression:

```
1. ls /project          --> See top-level structure
2. glob **/*.py         --> Find all Python files
3. grep "class Auth"    --> Find where Auth is defined
4. read_file auth.py    --> Read the specific file
```

Each step narrows the search. The agent builds a mental model of the codebase
through these incremental queries -- the same way a human developer would
explore an unfamiliar project.

---

## Why This Beats Vector Search for Coding

| Criterion | Filesystem Search | Vector/Embedding Search |
|-----------|-------------------|------------------------|
| Exact matches | Perfect (literal search) | Approximate (semantic drift) |
| Setup cost | Zero (just install ripgrep) | Embedding generation, vector DB |
| Staleness | Always current (searches live files) | Stale until re-indexed |
| File types | Any text file | Only what you indexed |
| Speed | Milliseconds (ripgrep) | Depends on index size |
| Dependencies | One binary (rg) | Embedding model + vector DB |
| Code-specific | Respects .gitignore, skips binaries | Generic, needs configuration |

Vector search excels at "find code that does something similar to X" -- but
that is rarely what a coding agent needs. The agent knows what it is looking
for (a function name, a class, an import, an error message) and needs exact
results.

---

## How Deep Agents Does It

Deep Agents implements file search through `FilesystemMiddleware` which
provides `glob` and `grep` tools:

**Source:** `libs/deepagents/deepagents/middleware/filesystem.py`

Key design decisions:
- **ripgrep first, Python fallback**: The `grep` tool shells out to `rg` for
  speed, falling back to Python's `re` module if ripgrep is not installed.
- **Backend abstraction**: Search works through the `BackendProtocol`, so it
  functions identically whether files are on the local filesystem, in a
  sandbox, or in memory (StateBackend).
- **Output limiting**: Results are truncated to prevent overwhelming the
  context window. The agent can refine searches if initial results are too
  broad.
- **gitignore respect**: When using ripgrep, `.gitignore` patterns are
  automatically honored, skipping `node_modules/`, `__pycache__/`, etc.

---

## Common Pitfalls

1. **Not installing ripgrep**: Your agent will work without it (via the
   Python fallback), but it will be orders of magnitude slower on large
   codebases. Always include ripgrep as a recommended dependency.
2. **Searching too broadly**: `grep "import" **/*` returns thousands of
   results. Encourage the agent to use glob filters (`--glob "*.py"`) and
   specific patterns.
3. **Missing the fallback**: If you only support ripgrep with no fallback,
   the agent fails entirely when `rg` is not on PATH. Always have a
   backup strategy.
4. **Forgetting binary files**: Without ripgrep's smart filtering, a naive
   search might try to read binary files and crash or return garbage. Filter
   by file extension or check for null bytes.

---

## What You Learned

- Coding agents do not need vector databases -- filesystem search is faster
  and more accurate for code
- Glob patterns handle file discovery: `pathlib.rglob()`, `fast-glob`,
  `doublestar`
- Ripgrep is the gold standard for content search: fast, respects gitignore,
  structured JSON output
- Always provide a fallback for when ripgrep is not installed
- The agent indexes on demand: ls, glob, grep, read -- progressively
  narrowing the search

---

> Next: [Level 10: IDE Integration](10-level-10-ide-integration.md) -- Connect your agent to code editors.
