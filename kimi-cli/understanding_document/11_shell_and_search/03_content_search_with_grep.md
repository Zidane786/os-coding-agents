# Content Search with Grep

> **What is this?** How the Grep tool wraps ripgrep for fast code search, its parameter options, and how ripgrep is auto-downloaded if not available.

---

## What Is the Grep Tool?

The Grep tool searches file **contents** using regular expressions. It wraps `ripgrep` (see [Glossary](../GLOSSARY.md)), an extremely fast search tool written in Rust.

**Source:** `src/kimi_cli/tools/file/grep_local.py` (~315 lines)

## Why ripgrep?

Traditional `grep` is slow on large codebases. ripgrep is:
- **10-100x faster** than grep on large projects
- **Respects `.gitignore`** --- automatically skips ignored files
- **Unicode-aware** --- handles all encodings correctly
- **Available everywhere** --- can be auto-downloaded

## Key Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `pattern` | string (required) | Regular expression to search for |
| `path` | string | File or directory to search in |
| `include` | string | Glob filter for files (e.g., `"*.py"`) |
| `type` | string | File type filter (e.g., `"py"`, `"js"`) |
| `context_lines` | integer | Lines of context around matches |
| `ignore_case` | boolean | Case-insensitive search |
| `max_results` | integer | Maximum matches to return |
| `head_limit` | integer | Limit output to first N lines |
| `multiline` | boolean | Enable multiline pattern matching |
| `output_mode` | string | `"content"` (show lines), `"files_with_matches"` (just paths), `"count"` |

## How It Works

The Grep tool uses the `ripgrepy` library (see [Glossary](../GLOSSARY.md)) to build ripgrep commands programmatically:

```python
# Conceptual example
rg = RipGrepPython(pattern, path)
rg.glob(include_pattern)         # Filter by file pattern
rg.max_count(max_results)        # Limit results
rg.ignore_case()                 # Case insensitive
rg.context(context_lines)        # Context around matches
result = rg.run()                # Execute ripgrep
```

## ripgrep Binary Management

The tool searches for ripgrep in multiple locations:

1. **Share directory** --- A known location where Kimi may have downloaded it
2. **Local deps** --- A `deps/` directory within the project
3. **System PATH** --- The user's installed `rg` command
4. **Auto-download** --- If not found, downloads the appropriate binary for the platform

This ensures the Grep tool works even if the user hasn't installed ripgrep manually.

## Output Modes

### `"content"` --- Show Matching Lines
```
src/auth.py:15:    if user is not None:
src/auth.py:16:        return True
```

### `"files_with_matches"` --- Just File Paths
```
src/auth.py
src/user.py
tests/test_auth.py
```

### `"count"` --- Match Counts Per File
```
src/auth.py:3
src/user.py:1
tests/test_auth.py:5
```

## No Approval Required

Like Glob, Grep is a read-only operation. It searches contents but doesn't modify anything.

## Typical Usage Patterns

The agent uses Grep for:
1. **Finding function definitions** --- `pattern="def authenticate"`, `type="py"`
2. **Finding usages** --- `pattern="authenticate\("`, `include="*.py"`
3. **Finding imports** --- `pattern="from auth import"`, `path="src/"`
4. **Finding error messages** --- `pattern="Error:.*timeout"`, `ignore_case=true`

## Why This Matters for Building Your Own

Code search is the second most important tool after file reading:

1. **Use ripgrep** --- It's the gold standard for code search speed
2. **Support regex** --- LLMs generate good regex patterns
3. **Add file type filters** --- Prevents searching in binaries or node_modules
4. **Limit results** --- Unbounded search results overwhelm the context
5. **Consider auto-download** --- Don't require users to install ripgrep manually

---

**Next:** [../12_advanced_features/01_subagent_system.md](../12_advanced_features/01_subagent_system.md) --- How the agent spawns child agents for parallel work
