# 06 - Edit and Diff

## Overview

The Edit tool is one of the most critical tools in OpenCode. It lets the LLM modify existing files by specifying an `oldString` to find and a `newString` to replace it with. The challenge: LLMs are imprecise. They often get whitespace wrong, add or remove indentation, escape characters differently, or slightly misremember the exact text. OpenCode solves this with a cascade of nine matching strategies, each progressively more forgiving. This document explains every strategy, how diffs are computed, and the safety mechanisms that prevent data loss.

---

## The Edit Tool Interface

```
Source: packages/opencode/src/tool/edit.ts
```

The Edit tool takes four parameters:

```typescript
parameters: z.object({
  filePath: z.string().describe("The absolute path to the file to modify"),
  oldString: z.string().describe("The text to replace"),
  newString: z.string().describe("The text to replace it with (must be different from oldString)"),
  replaceAll: z.boolean().optional().describe("Replace all occurrences of oldString (default false)"),
})
```

Special case: when `oldString` is empty, it means "create this file with `newString` as its content" (or overwrite if the file exists).

---

## The Execute Flow

Here is what happens when the Edit tool runs:

```
LLM calls edit(filePath, oldString, newString)
    |
    v
+---------------------------+
| Resolve absolute path     |
| Assert external directory |
+---------------------------+
    |
    v
+---------------------------+
| FileTime.withLock(path)   |     Acquire file lock
+---------------------------+
    |
    v
+---------------------------+
| FileTime.assert()         |     Verify file hasn't changed since last read
+---------------------------+
    |
    v
+---------------------------+
| replace(content,          |     Try 9 matching strategies
|   oldString, newString)   |
+---------------------------+
    |
    v
+---------------------------+
| Generate diff             |     createTwoFilesPatch()
+---------------------------+
    |
    v
+---------------------------+
| ctx.ask(permission:"edit")|     Request permission (shows diff to user)
+---------------------------+
    |
    v
+---------------------------+
| Write file                |     Apply the change
+---------------------------+
    |
    v
+---------------------------+
| LSP diagnostics check     |     Report any errors back to LLM
+---------------------------+
    |
    v
Return { title, metadata, output }
```

---

## File Safety

### File Locking

The `FileTime.withLock()` function prevents concurrent edits to the same file. If two tool calls try to edit the same file simultaneously, the second one waits for the first to complete:

```
Source: packages/opencode/src/file/time.ts
```

```typescript
export async function withLock<T>(filepath: string, fn: () => Promise<T>): Promise<T> {
  const current = state()
  const currentLock = current.locks.get(filepath) ?? Promise.resolve()
  let release: () => void = () => {}
  const nextLock = new Promise<void>((resolve) => {
    release = resolve
  })
  const chained = currentLock.then(() => nextLock)
  current.locks.set(filepath, chained)
  await currentLock
  try {
    return await fn()
  } finally {
    release()
    if (current.locks.get(filepath) === chained) {
      current.locks.delete(filepath)
    }
  }
}
```

This creates a promise chain per file path. Each caller awaits the previous lock's resolution before proceeding, and releases its own lock when done.

### Read-Before-Write Assertion

Before overwriting a file, `FileTime.assert()` checks that the file hasn't been modified since the LLM last read it:

```typescript
export async function assert(sessionID: string, filepath: string) {
  const time = get(sessionID, filepath)
  if (!time)
    throw new Error(`You must read file ${filepath} before overwriting it. Use the Read tool first`)
  const stats = await Bun.file(filepath).stat()
  if (stats.mtime.getTime() > time.getTime()) {
    throw new Error(
      `File ${filepath} has been modified since it was last read.\n` +
      `Last modification: ${stats.mtime.toISOString()}\n` +
      `Last read: ${time.toISOString()}\n\n` +
      `Please read the file again before modifying it.`,
    )
  }
}
```

This prevents the LLM from clobbering changes made by the user (or by another tool call) since the file was last read. If the timestamps do not match, the LLM is told to re-read the file.

After every successful read or write, `FileTime.read()` updates the timestamp:

```typescript
export function read(sessionID: string, file: string) {
  const { read } = state()
  read[sessionID] = read[sessionID] || {}
  read[sessionID][file] = new Date()
}
```

---

## The Nine Matching Strategies

The core of the Edit tool is the `replace()` function. It tries nine different strategies to find `oldString` in the file content. Each strategy is a generator function (a `Replacer`) that yields zero or more candidate matches.

```typescript
export function replace(content: string, oldString: string, newString: string, replaceAll = false): string {
  let notFound = true

  for (const replacer of [
    SimpleReplacer,
    LineTrimmedReplacer,
    BlockAnchorReplacer,
    WhitespaceNormalizedReplacer,
    IndentationFlexibleReplacer,
    EscapeNormalizedReplacer,
    TrimmedBoundaryReplacer,
    ContextAwareReplacer,
    MultiOccurrenceReplacer,
  ]) {
    for (const search of replacer(content, oldString)) {
      const index = content.indexOf(search)
      if (index === -1) continue
      notFound = false
      if (replaceAll) {
        return content.replaceAll(search, newString)
      }
      const lastIndex = content.lastIndexOf(search)
      if (index !== lastIndex) continue   // Multiple matches: skip to next replacer
      return content.substring(0, index) + newString + content.substring(index + search.length)
    }
  }

  if (notFound) {
    throw new Error("oldString not found in content")
  }
  throw new Error(
    "Found multiple matches for oldString. Provide more surrounding lines in oldString to identify the correct match.",
  )
}
```

The logic for each candidate: find it in the content, verify it is unique (appears exactly once), and perform the replacement. If a match appears multiple times and `replaceAll` is false, that replacer is skipped in favor of the next, more specific one. The strategies are tried in order from most precise to most forgiving.

### Strategy 1: SimpleReplacer

```typescript
export const SimpleReplacer: Replacer = function* (_content, find) {
  yield find
}
```

The simplest possible approach: use the exact `oldString` as-is. If the LLM got the text exactly right, this matches immediately. No transformation, no fuzzing.

**When it works**: The LLM copied the exact text, character for character.

### Strategy 2: LineTrimmedReplacer

```typescript
export const LineTrimmedReplacer: Replacer = function* (content, find) {
  const originalLines = content.split("\n")
  const searchLines = find.split("\n")
  // ...
  for (let i = 0; i <= originalLines.length - searchLines.length; i++) {
    let matches = true
    for (let j = 0; j < searchLines.length; j++) {
      if (originalLines[i + j].trim() !== searchLines[j].trim()) {
        matches = false
        break
      }
    }
    if (matches) {
      // Yield the original text (preserving actual whitespace)
      yield content.substring(matchStartIndex, matchEndIndex)
    }
  }
}
```

Compares lines after trimming leading/trailing whitespace from each line. The LLM often gets indentation slightly wrong -- maybe it uses 2 spaces instead of 4, or adds an extra space at the end of a line. This strategy ignores those differences.

**When it works**: The content is correct but the LLM got the indentation wrong.

**Example**:
```
File contains:      "    if (x) {"
LLM sends:          "  if (x) {"
After trimming both: "if (x) {" === "if (x) {"  --> match
```

### Strategy 3: BlockAnchorReplacer

```typescript
export const BlockAnchorReplacer: Replacer = function* (content, find) {
  const originalLines = content.split("\n")
  const searchLines = find.split("\n")
  if (searchLines.length < 3) return  // Need at least 3 lines

  const firstLineSearch = searchLines[0].trim()
  const lastLineSearch = searchLines[searchLines.length - 1].trim()

  // Find blocks where first and last lines match exactly (trimmed)
  const candidates = []
  for (let i = 0; i < originalLines.length; i++) {
    if (originalLines[i].trim() !== firstLineSearch) continue
    for (let j = i + 2; j < originalLines.length; j++) {
      if (originalLines[j].trim() === lastLineSearch) {
        candidates.push({ startLine: i, endLine: j })
        break
      }
    }
  }

  // Score candidates by Levenshtein similarity of middle lines
  // ...
}
```

This uses the first and last lines as "anchors" and allows the middle to be fuzzy. It computes Levenshtein distance between middle lines to score candidates.

Two thresholds are used:
- **Single candidate**: `0.0` (very permissive -- if there is only one block bounded by those anchors, accept it)
- **Multiple candidates**: `0.3` (picks the best match if similarity is above 30%)

**When it works**: The LLM got the boundaries right but mangled some middle lines, or the block has a different number of lines in the middle.

### Strategy 4: WhitespaceNormalizedReplacer

```typescript
export const WhitespaceNormalizedReplacer: Replacer = function* (content, find) {
  const normalizeWhitespace = (text: string) => text.replace(/\s+/g, " ").trim()
  const normalizedFind = normalizeWhitespace(find)

  const lines = content.split("\n")
  for (let i = 0; i < lines.length; i++) {
    const line = lines[i]
    if (normalizeWhitespace(line) === normalizedFind) {
      yield line
    } else {
      // Also check for substring matches within a line
      const normalizedLine = normalizeWhitespace(line)
      if (normalizedLine.includes(normalizedFind)) {
        // Build regex from words to find the actual match
        const words = find.trim().split(/\s+/)
        const pattern = words.map((w) => w.replace(/[.*+?^${}()|[\]\\]/g, "\\$&")).join("\\s+")
        const match = line.match(new RegExp(pattern))
        if (match) yield match[0]
      }
    }
  }

  // Also handles multi-line matches
}
```

Collapses all whitespace (spaces, tabs, newlines) into single spaces. This catches cases where the LLM uses different whitespace patterns -- like tabs vs. spaces, or multiple spaces where there should be one.

**When it works**: The content is correct but whitespace usage differs significantly.

### Strategy 5: IndentationFlexibleReplacer

```typescript
export const IndentationFlexibleReplacer: Replacer = function* (content, find) {
  const removeIndentation = (text: string) => {
    const lines = text.split("\n")
    const nonEmptyLines = lines.filter((line) => line.trim().length > 0)
    const minIndent = Math.min(
      ...nonEmptyLines.map((line) => {
        const match = line.match(/^(\s*)/)
        return match ? match[1].length : 0
      }),
    )
    return lines.map((line) =>
      line.trim().length === 0 ? line : line.slice(minIndent)
    ).join("\n")
  }

  const normalizedFind = removeIndentation(find)
  const contentLines = content.split("\n")
  const findLines = find.split("\n")

  for (let i = 0; i <= contentLines.length - findLines.length; i++) {
    const block = contentLines.slice(i, i + findLines.length).join("\n")
    if (removeIndentation(block) === normalizedFind) {
      yield block
    }
  }
}
```

Strips the common leading indentation from both the search and the content block, then compares. Unlike the line-trimmed replacer, this preserves the relative indentation between lines.

**When it works**: The entire block is indented more or less than what the LLM expects, but the internal structure is correct.

**Example**:
```
File content:           LLM sends:
    function foo() {    function foo() {
        return 1        return 1
    }                   }

After removing common indent (4 spaces from file, 0 from LLM):
function foo() {        function foo() {
    return 1            return 1
}                       }
--> match
```

### Strategy 6: EscapeNormalizedReplacer

```typescript
export const EscapeNormalizedReplacer: Replacer = function* (content, find) {
  const unescapeString = (str: string): string => {
    return str.replace(/\\(n|t|r|'|"|`|\\|\n|\$)/g, (match, capturedChar) => {
      switch (capturedChar) {
        case "n": return "\n"
        case "t": return "\t"
        case "r": return "\r"
        // ... other cases
      }
    })
  }

  const unescapedFind = unescapeString(find)

  if (content.includes(unescapedFind)) {
    yield unescapedFind
  }
  // Also tries unescaping both sides
}
```

Handles escape sequence mismatches. The LLM might send `\\n` when the file contains an actual newline, or vice versa. This strategy normalizes escape sequences in both the search string and the content.

**When it works**: The LLM escaped or double-escaped characters that should be literal (or vice versa).

### Strategy 7: TrimmedBoundaryReplacer

```typescript
export const TrimmedBoundaryReplacer: Replacer = function* (content, find) {
  const trimmedFind = find.trim()
  if (trimmedFind === find) return  // Already trimmed, skip

  if (content.includes(trimmedFind)) {
    yield trimmedFind
  }

  // Also tries block-level trimming
  const lines = content.split("\n")
  const findLines = find.split("\n")
  for (let i = 0; i <= lines.length - findLines.length; i++) {
    const block = lines.slice(i, i + findLines.length).join("\n")
    if (block.trim() === trimmedFind) {
      yield block
    }
  }
}
```

Trims leading and trailing whitespace from the entire `oldString` as a unit. This catches the common case where the LLM adds an extra newline before or after the search text.

**When it works**: The LLM added extra blank lines or spaces at the start/end of oldString.

### Strategy 8: ContextAwareReplacer

```typescript
export const ContextAwareReplacer: Replacer = function* (content, find) {
  const findLines = find.split("\n")
  if (findLines.length < 3) return

  const firstLine = findLines[0].trim()
  const lastLine = findLines[findLines.length - 1].trim()

  for (let i = 0; i < contentLines.length; i++) {
    if (contentLines[i].trim() !== firstLine) continue
    for (let j = i + 2; j < contentLines.length; j++) {
      if (contentLines[j].trim() === lastLine) {
        const blockLines = contentLines.slice(i, j + 1)

        // Require same number of lines AND 50% middle-line match
        if (blockLines.length === findLines.length) {
          let matchingLines = 0
          let totalNonEmptyLines = 0
          for (let k = 1; k < blockLines.length - 1; k++) {
            if (blockLines[k].trim().length > 0 || findLines[k].trim().length > 0) {
              totalNonEmptyLines++
              if (blockLines[k].trim() === findLines[k].trim()) matchingLines++
            }
          }
          if (totalNonEmptyLines === 0 || matchingLines / totalNonEmptyLines >= 0.5) {
            yield block
            break
          }
        }
        break
      }
    }
  }
}
```

Similar to BlockAnchorReplacer but stricter: it requires the block to have the same number of lines AND at least 50% of middle lines to match exactly (after trimming). This is a fallback anchor strategy with more stringent matching.

**When it works**: The LLM identified the right region but made small mistakes in a few middle lines.

### Strategy 9: MultiOccurrenceReplacer

```typescript
export const MultiOccurrenceReplacer: Replacer = function* (content, find) {
  let startIndex = 0
  while (true) {
    const index = content.indexOf(find, startIndex)
    if (index === -1) break
    yield find
    startIndex = index + find.length
  }
}
```

This is the final fallback. It yields every exact match of `oldString`. The key difference from `SimpleReplacer` is that it yields multiple times. If `replaceAll` is true, this allows replacing all occurrences. If `replaceAll` is false and there are multiple matches, `replace()` will skip this result (since it cannot determine which occurrence to replace) and throw the "multiple matches" error.

**When it works**: The exact text appears multiple times and `replaceAll` is true.

---

## The Strategy Cascade Visualized

```
              oldString from LLM
                     |
                     v
             +---------------+
             | SimpleReplacer|     Exact match?
             +-------+-------+
                     |
              No unique match
                     |
                     v
           +-----------------+
           | LineTrimmed     |     Match after trimming each line?
           +---------+-------+
                     |
              No unique match
                     |
                     v
           +-----------------+
           | BlockAnchor     |     First/last line match + fuzzy middle?
           +---------+-------+
                     |
              No unique match
                     |
                     v
         +-------------------+
         | WhitespaceNorm    |     Match after collapsing all whitespace?
         +-----------+-------+
                     |
              No unique match
                     |
                     v
         +-------------------+
         | IndentationFlex   |     Match after removing common indent?
         +-----------+-------+
                     |
              No unique match
                     |
                     v
         +-------------------+
         | EscapeNormalized  |     Match after unescaping?
         +-----------+-------+
                     |
              No unique match
                     |
                     v
         +-------------------+
         | TrimmedBoundary   |     Match after trimming whole string?
         +-----------+-------+
                     |
              No unique match
                     |
                     v
         +-------------------+
         | ContextAware      |     Anchor match + 50% middle similarity?
         +-----------+-------+
                     |
              No unique match
                     |
                     v
         +-------------------+
         | MultiOccurrence   |     All exact matches (for replaceAll)
         +-----------+-------+
                     |
              No unique match
                     |
                     v
           +------------------+
           | "oldString not   |
           | found in content"|
           +------------------+
```

At each level, if a unique match is found, the replacement is performed and the cascade stops. This means the most precise strategy always wins.

---

## Diff Generation

After computing the replacement, diffs are generated using the `diff` library's `createTwoFilesPatch()`:

```typescript
diff = trimDiff(
  createTwoFilesPatch(
    filePath, filePath,
    normalizeLineEndings(contentOld),
    normalizeLineEndings(contentNew),
  ),
)
```

The `trimDiff()` function strips common leading indentation from diff output to make it more readable:

```typescript
export function trimDiff(diff: string): string {
  const lines = diff.split("\n")
  const contentLines = lines.filter(
    (line) =>
      (line.startsWith("+") || line.startsWith("-") || line.startsWith(" ")) &&
      !line.startsWith("---") &&
      !line.startsWith("+++"),
  )

  // Find minimum indentation across all content lines
  let min = Infinity
  for (const line of contentLines) {
    const content = line.slice(1)  // Skip the +/-/space prefix
    if (content.trim().length > 0) {
      const match = content.match(/^(\s*)/)
      if (match) min = Math.min(min, match[1].length)
    }
  }

  // Strip that common indentation
  if (min === Infinity || min === 0) return diff
  return lines.map((line) => {
    if (/* is content line */) {
      return line[0] + line.slice(1).slice(min)
    }
    return line
  }).join("\n")
}
```

This is purely cosmetic -- it makes the diff shown to the user more compact when deeply-nested code is being edited.

The diff is used in two places:
1. **Permission request**: When `ctx.ask()` is called, the diff is included in the metadata so the user can review the change before approving.
2. **Tool metadata**: Stored on the tool part for the UI to render.

---

## File Change Tracking

After performing the edit, the tool computes detailed change statistics using `diffLines()`:

```typescript
const filediff: Snapshot.FileDiff = {
  file: filePath,
  before: contentOld,
  after: contentNew,
  additions: 0,
  deletions: 0,
}
for (const change of diffLines(contentOld, contentNew)) {
  if (change.added) filediff.additions += change.count || 0
  if (change.removed) filediff.deletions += change.count || 0
}
```

This `FileDiff` object tracks:
- The file path
- The content before and after
- The number of lines added and deleted

It is stored in the tool part's metadata, enabling the UI to show change summaries like "+5 -3".

---

## LSP Diagnostics

After writing the file, the Edit tool checks for errors using the Language Server Protocol:

```typescript
let output = "Edit applied successfully."
await LSP.touchFile(filePath, true)
const diagnostics = await LSP.diagnostics()
const normalizedFilePath = Filesystem.normalizePath(filePath)
const issues = diagnostics[normalizedFilePath] ?? []
const errors = issues.filter((item) => item.severity === 1)
if (errors.length > 0) {
  const limited = errors.slice(0, MAX_DIAGNOSTICS_PER_FILE)   // max 20
  output += `\n\nLSP errors detected in this file, please fix:\n` +
    `<diagnostics file="${filePath}">\n` +
    `${limited.map(LSP.Diagnostic.pretty).join("\n")}\n` +
    `</diagnostics>`
}
```

This is a powerful feedback loop. If the edit introduced syntax errors, type errors, or other issues that the language server detects, those errors are reported directly back to the LLM in the tool output. The LLM then has the information it needs to issue a follow-up edit to fix the problem.

Only severity 1 (errors) are reported, not warnings. The limit of 20 diagnostics per file prevents flooding the context.

---

## Permission Flow

Every edit requires permission. The permission request includes the diff so users can see exactly what will change:

```typescript
await ctx.ask({
  permission: "edit",
  patterns: [path.relative(Instance.worktree, filePath)],
  always: ["*"],
  metadata: {
    filepath: filePath,
    diff,
  },
})
```

The `patterns` array contains the relative file path. The permission system matches this against the agent's ruleset. For example, the `build` agent allows edits to all files (`"*": "allow"`), so the permission resolves immediately. But if a user has configured specific deny rules (e.g., denying edits to `*.env` files), the system will block the edit.

---

## Line Ending Normalization

Before comparing content, line endings are normalized:

```typescript
function normalizeLineEndings(text: string): string {
  return text.replaceAll("\r\n", "\n")
}
```

This prevents false diffs on Windows where files may use CRLF line endings while the LLM generates LF-only text.

---

## Error Messages

The Edit tool provides clear error messages that guide the LLM to fix its input:

| Condition | Error Message |
|-----------|--------------|
| `oldString === newString` | `"oldString and newString must be different"` |
| File not found | `"File {path} not found"` |
| Path is directory | `"Path is a directory, not a file: {path}"` |
| Not read first | `"You must read file {path} before overwriting it. Use the Read tool first"` |
| File modified since read | `"File {path} has been modified since it was last read..."` |
| No match found | `"oldString not found in content"` |
| Multiple matches | `"Found multiple matches for oldString. Provide more surrounding lines in oldString to identify the correct match."` |

These messages are designed to be actionable. The LLM can read them and adjust its approach -- re-read the file, provide more context lines, or use `replaceAll`.

---

## Attribution

The matching strategies in the Edit tool are sourced from two open-source projects, as noted in the source file:

```typescript
// the approaches in this edit tool are sourced from
// https://github.com/cline/cline/blob/main/evals/diff-edits/diff-apply/diff-06-23-25.ts
// https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/utils/editCorrector.ts
// https://github.com/cline/cline/blob/main/evals/diff-edits/diff-apply/diff-06-26-25.ts
```

---

## Summary of Key Source Files

| File | Purpose |
|------|---------|
| `packages/opencode/src/tool/edit.ts` | Edit tool definition, all 9 replacer strategies, `replace()` function, diff generation |
| `packages/opencode/src/file/time.ts` | `FileTime` -- file locking (`withLock`), read timestamps, modification assertions (`assert`) |
| `packages/opencode/src/snapshot/index.ts` | `Snapshot` -- git-based file change tracking for revert support |
| `packages/opencode/src/lsp/index.ts` | LSP integration -- diagnostics, `touchFile()` |
