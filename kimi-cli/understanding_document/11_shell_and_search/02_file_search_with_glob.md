# File Search with Glob

> **What is this?** How the Glob tool finds files by pattern matching, its safety constraints, and how it prevents the agent from scanning too broadly.

---

## What Is Glob?

The Glob tool searches for files matching a pattern --- like `**/*.py` (all Python files) or `src/components/*.tsx` (React components in one directory). It's the agent's way of discovering file structure.

**Source:** `src/kimi_cli/tools/file/glob.py` (~147 lines)

## Key Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `pattern` | string (required) | The glob pattern (e.g., `"**/*.py"`) |
| `path` | string | Directory to search in (default: working directory) |

## How Glob Patterns Work

| Pattern | Matches |
|---------|---------|
| `*.py` | Python files in current directory |
| `**/*.py` | Python files in any subdirectory (recursive) |
| `src/**/*.test.ts` | Test files under `src/` |
| `*.{js,ts}` | JavaScript and TypeScript files |
| `config.*` | Any file named "config" regardless of extension |

## Safety Constraints

The Glob tool has important limits to prevent abuse:

### 1. Result Cap
Maximum of 1000 matching files. Beyond that, the tool returns an error asking the agent to narrow its search.

### 2. Directory Restriction
The search must be within the working directory. Attempts to glob outside it are blocked.

### 3. Pattern Restrictions
Overly broad patterns like bare `**` (match everything recursively) are blocked. The agent must provide a meaningful pattern.

## No Approval Required

Glob is a read-only operation --- it only lists file paths, doesn't read contents. So it doesn't require user approval.

## When Is Glob Used?

The agent typically uses Glob to:
1. **Discover project structure** --- "What files exist in this project?"
2. **Find related files** --- "Where are the test files?"
3. **Locate specific files** --- "Find all configuration files"

## Glob vs Grep

| Tool | Purpose | Example |
|------|---------|---------|
| **Glob** | Find files by **name pattern** | "Find all `.py` files" |
| **Grep** | Find files by **content** | "Find files containing `def authenticate`" |

The agent often uses them together: Glob to find relevant files, then Grep to search within them.

## Why This Matters for Building Your Own

File discovery is essential for an agent that needs to navigate a codebase:

1. **Use the `pathlib.glob()` or similar** --- Built-in glob support is sufficient
2. **Cap results** --- Unbounded glob results can overwhelm the context
3. **Restrict to working directory** --- Don't let the agent scan the entire filesystem
4. **No approval needed** --- Reading file paths is safe

---

**Next:** [03_content_search_with_grep.md](./03_content_search_with_grep.md) --- How the Grep tool searches file contents
