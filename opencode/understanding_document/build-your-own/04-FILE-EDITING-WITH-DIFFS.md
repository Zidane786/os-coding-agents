# Step 4: File Editing with Diffs

This step builds a robust file editing tool. Naive approaches (write the whole file, or find-and-replace with exact strings) fail in practice because LLMs frequently introduce small differences in whitespace, indentation, or escape characters when reproducing code. OpenCode solves this with a cascade of increasingly fuzzy matching strategies.

---

## Why Naive File Writing Is Not Enough

There are two common approaches to file editing, and both have problems:

### Approach 1: Write the entire file

The LLM outputs the complete new file content. This works for small files but fails for large ones:
- The LLM may forget or truncate parts of the file
- It wastes tokens reproducing unchanged content
- Large files exceed the output token limit

### Approach 2: Exact string find-and-replace

The LLM provides an `oldString` to find and a `newString` to replace it with. This is much more efficient but has a critical problem: **LLMs do not reproduce exact strings reliably**.

Common failure modes:
- Extra or missing whitespace
- Different indentation (tabs vs. spaces, wrong indent level)
- Escaped characters rendered differently (`\"` vs `"`)
- Trailing whitespace differences
- Line ending differences (`\r\n` vs `\n`)

In practice, exact match fails 10-30% of the time. That 10-30% results in the LLM retrying, wasting tokens, and often getting stuck in a loop.

### The solution: Fuzzy matching

OpenCode uses the search-and-replace approach but with **fuzzy matching**. When the LLM provides an `oldString` that does not match exactly, OpenCode tries progressively fuzzier matching strategies until one succeeds.

---

## The Edit Tool Interface

The edit tool takes four parameters:

```typescript
parameters: z.object({
  filePath: z.string().describe("The absolute path to the file to modify"),
  oldString: z.string().describe("The text to replace"),
  newString: z.string().describe("The text to replace it with"),
  replaceAll: z.boolean().optional().describe("Replace all occurrences"),
})
```

Special case: when `oldString` is empty, the tool creates a new file with `newString` as its content. This dual-purpose design means the LLM only needs one tool for both creating and editing files.

---

## The Replacer Cascade

OpenCode defines a `Replacer` type -- a generator function that takes the file content and the search string, and yields possible matches found in the content:

```typescript
type Replacer = (content: string, find: string) => Generator<string, void, unknown>
```

The `replace()` function tries each replacer in order. For each replacer, it checks if the yielded match exists exactly once in the file (unless `replaceAll` is true). If a replacer finds a unique match, the replacement is made and the function returns.

```typescript
// From packages/opencode/src/tool/edit.ts
export function replace(
  content: string,
  oldString: string,
  newString: string,
  replaceAll = false,
): string {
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

      // Ensure there is exactly one match
      const lastIndex = content.lastIndexOf(search)
      if (index !== lastIndex) continue  // Multiple matches, try next replacer

      return (
        content.substring(0, index) +
        newString +
        content.substring(index + search.length)
      )
    }
  }

  if (notFound) {
    throw new Error("oldString not found in content")
  }
  throw new Error(
    "Found multiple matches for oldString. " +
    "Provide more surrounding lines to identify the correct match."
  )
}
```

The cascade is ordered from most precise (fastest, safest) to most fuzzy (slower, riskier):

### 1. SimpleReplacer -- Exact match

```typescript
export const SimpleReplacer: Replacer = function* (_content, find) {
  yield find
}
```

Just yields the search string as-is. This succeeds when the LLM reproduces the text exactly. This is the fastest path and the most common success case.

### 2. LineTrimmedReplacer -- Trim whitespace per line

```typescript
export const LineTrimmedReplacer: Replacer = function* (content, find) {
  const originalLines = content.split("\n")
  const searchLines = find.split("\n")

  for (let i = 0; i <= originalLines.length - searchLines.length; i++) {
    let matches = true
    for (let j = 0; j < searchLines.length; j++) {
      if (originalLines[i + j].trim() !== searchLines[j].trim()) {
        matches = false
        break
      }
    }
    if (matches) {
      // Yield the ORIGINAL text (preserving actual whitespace)
      yield originalLines.slice(i, i + searchLines.length).join("\n")
    }
  }
}
```

Compares lines after trimming leading/trailing whitespace on each line. If the trimmed lines match, it yields the original (untrimmed) text from the file. This handles the common case where the LLM gets the indentation slightly wrong.

### 3. BlockAnchorReplacer -- First/last line anchors with Levenshtein distance

```typescript
export const BlockAnchorReplacer: Replacer = function* (content, find) {
  const originalLines = content.split("\n")
  const searchLines = find.split("\n")

  if (searchLines.length < 3) return  // Need at least 3 lines

  const firstLineSearch = searchLines[0].trim()
  const lastLineSearch = searchLines[searchLines.length - 1].trim()

  // Find all positions where first and last lines match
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
  for (const { startLine, endLine } of candidates) {
    let similarity = computeMiddleLineSimilarity(
      originalLines, searchLines, startLine, endLine
    )
    if (similarity >= THRESHOLD) {
      yield originalLines.slice(startLine, endLine + 1).join("\n")
    }
  }
}
```

This strategy uses the first and last lines as "anchors" and then checks if the middle lines are similar enough using Levenshtein distance. This handles cases where the LLM gets a few characters wrong in the middle of a block. The similarity threshold is relaxed for single candidates (the LLM probably meant this block) and stricter when there are multiple candidates.

### 4. WhitespaceNormalizedReplacer -- Collapse all whitespace

```typescript
export const WhitespaceNormalizedReplacer: Replacer = function* (content, find) {
  const normalize = (text: string) => text.replace(/\s+/g, " ").trim()
  const normalizedFind = normalize(find)

  const lines = content.split("\n")
  for (const line of lines) {
    if (normalize(line) === normalizedFind) {
      yield line
    }
    // Also check for substring matches within a line
  }

  // Also check multi-line blocks
  const findLines = find.split("\n")
  if (findLines.length > 1) {
    for (let i = 0; i <= lines.length - findLines.length; i++) {
      const block = lines.slice(i, i + findLines.length).join("\n")
      if (normalize(block) === normalizedFind) {
        yield block
      }
    }
  }
}
```

Collapses all whitespace (spaces, tabs, newlines) to single spaces before comparing. This handles cases where the LLM adds or removes blank lines, or changes spacing within expressions.

### 5. IndentationFlexibleReplacer -- Handle indentation differences

```typescript
export const IndentationFlexibleReplacer: Replacer = function* (content, find) {
  const removeIndentation = (text: string) => {
    const lines = text.split("\n")
    const nonEmpty = lines.filter((l) => l.trim().length > 0)
    const minIndent = Math.min(
      ...nonEmpty.map((l) => l.match(/^(\s*)/)?.[1].length ?? 0)
    )
    return lines.map((l) => l.trim() ? l.slice(minIndent) : l).join("\n")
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

Removes the common indentation prefix from both the search string and each candidate block. This handles the frequent case where the LLM provides code at a different indentation level (e.g., it shows the code starting at column 0, but in the actual file it is indented 4 spaces inside a function).

### 6. EscapeNormalizedReplacer -- Handle escape sequences

```typescript
export const EscapeNormalizedReplacer: Replacer = function* (content, find) {
  const unescape = (str: string) =>
    str.replace(/\\(n|t|r|'|"|`|\\|\n|\$)/g, (_, ch) => {
      switch (ch) {
        case "n": return "\n"
        case "t": return "\t"
        // ... etc
      }
    })

  const unescapedFind = unescape(find)
  if (content.includes(unescapedFind)) {
    yield unescapedFind
  }
}
```

Handles cases where the LLM uses escape sequences (`\n`, `\t`, `\"`) that should be interpreted as literal characters, or vice versa.

### 7. TrimmedBoundaryReplacer -- Trim the search string itself

```typescript
export const TrimmedBoundaryReplacer: Replacer = function* (content, find) {
  const trimmed = find.trim()
  if (trimmed === find) return  // Already trimmed

  if (content.includes(trimmed)) {
    yield trimmed
  }

  // Also try finding blocks where trimmed content matches
  const lines = content.split("\n")
  const findLines = find.split("\n")
  for (let i = 0; i <= lines.length - findLines.length; i++) {
    const block = lines.slice(i, i + findLines.length).join("\n")
    if (block.trim() === trimmed) {
      yield block
    }
  }
}
```

The LLM sometimes adds leading/trailing whitespace or blank lines to the search string. This replacer trims the boundaries and tries again.

### 8. ContextAwareReplacer -- Use surrounding context as anchors

```typescript
export const ContextAwareReplacer: Replacer = function* (content, find) {
  const findLines = find.split("\n")
  if (findLines.length < 3) return  // Need context

  const contentLines = content.split("\n")
  const firstLine = findLines[0].trim()
  const lastLine = findLines[findLines.length - 1].trim()

  for (let i = 0; i < contentLines.length; i++) {
    if (contentLines[i].trim() !== firstLine) continue
    for (let j = i + 2; j < contentLines.length; j++) {
      if (contentLines[j].trim() !== lastLine) continue

      const blockLines = contentLines.slice(i, j + 1)
      if (blockLines.length === findLines.length) {
        // Check middle line similarity (at least 50% exact match)
        let matching = 0, total = 0
        for (let k = 1; k < blockLines.length - 1; k++) {
          if (blockLines[k].trim() || findLines[k].trim()) {
            total++
            if (blockLines[k].trim() === findLines[k].trim()) matching++
          }
        }
        if (total === 0 || matching / total >= 0.5) {
          yield blockLines.join("\n")
        }
      }
      break
    }
  }
}
```

Similar to BlockAnchorReplacer but with a simpler 50% line-match heuristic instead of Levenshtein distance. This catches cases where the block size matches but some middle lines differ.

### 9. MultiOccurrenceReplacer -- Find all exact matches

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

This is a fallback that yields every exact match. It is useful when the earlier replacers all found multiple matches and rejected them, but the user specified `replaceAll: true`.

---

## Generating Diffs for Display

After performing the replacement, OpenCode generates a unified diff for display in the terminal UI and for the permission system (users see the diff before approving an edit):

```typescript
import { createTwoFilesPatch, diffLines } from "diff"

// Generate a unified diff
const diff = createTwoFilesPatch(
  filePath,      // old file name
  filePath,      // new file name
  contentOld,    // original content
  contentNew,    // modified content
)

// Count additions and deletions
const filediff = { file: filePath, additions: 0, deletions: 0 }
for (const change of diffLines(contentOld, contentNew)) {
  if (change.added) filediff.additions += change.count ?? 0
  if (change.removed) filediff.deletions += change.count ?? 0
}
```

OpenCode also applies a `trimDiff()` function that removes common leading indentation from diff lines. This makes diffs easier to read when the edited code is deeply nested:

```typescript
// Before trimDiff:
-        const x = computeValue(input)
+        const x = computeNewValue(input)

// After trimDiff:
-const x = computeValue(input)
+const x = computeNewValue(input)
```

The diff is stored in the tool's metadata and displayed to the user:

```typescript
ctx.metadata({
  metadata: {
    diff,       // For the UI to render
    filediff,   // Addition/deletion counts
    diagnostics: {},
  },
})
```

---

## File Safety

OpenCode implements several safety mechanisms to prevent data loss:

### Read-before-write enforcement

The `FileTime` module (`packages/opencode/src/file/time.ts`) tracks when each file was last read in each session. Before writing, the edit tool checks that the file has been read:

```typescript
// packages/opencode/src/file/time.ts
export async function assert(sessionID: string, filepath: string) {
  const time = get(sessionID, filepath)
  if (!time) {
    throw new Error(
      `You must read file ${filepath} before overwriting it. ` +
      `Use the Read tool first`
    )
  }
  // Also check if the file was modified since last read
  const stats = await Bun.file(filepath).stat()
  if (stats.mtime.getTime() > time.getTime()) {
    throw new Error(
      `File ${filepath} has been modified since it was last read.\n` +
      `Last modification: ${stats.mtime.toISOString()}\n` +
      `Last read: ${time.toISOString()}\n\n` +
      `Please read the file again before modifying it.`
    )
  }
}
```

This prevents two classes of bugs:
1. **Blind edits**: The LLM tries to edit a file it has never seen, likely producing incorrect changes
2. **Stale edits**: The file was modified (by the user, another tool, or a concurrent process) after the LLM read it, so the LLM's `oldString` may no longer match

### Concurrent edit protection

Multiple tool calls can run concurrently. If two edit operations target the same file, they could corrupt it. OpenCode uses file-level locks:

```typescript
// packages/opencode/src/file/time.ts
export async function withLock<T>(
  filepath: string,
  fn: () => Promise<T>,
): Promise<T> {
  const current = state()
  const currentLock = current.locks.get(filepath) ?? Promise.resolve()

  let release: () => void = () => {}
  const nextLock = new Promise<void>((resolve) => { release = resolve })
  const chained = currentLock.then(() => nextLock)
  current.locks.set(filepath, chained)

  await currentLock  // Wait for any previous lock on this file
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

The edit tool wraps its entire read-modify-write sequence in `FileTime.withLock()`:

```typescript
await FileTime.withLock(filePath, async () => {
  await FileTime.assert(ctx.sessionID, filePath)  // Check staleness
  const contentOld = await file.text()             // Read current
  const contentNew = replace(contentOld, ...)       // Compute edit
  await file.write(contentNew)                     // Write result
  FileTime.read(ctx.sessionID, filePath)           // Update timestamp
})
```

### Permission checking

Before performing the edit, OpenCode shows the diff to the user and asks for permission (based on the permission configuration):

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

---

## LSP Integration

After an edit, OpenCode checks for compiler/linter errors using the Language Server Protocol. If the edit introduced errors, they are included in the tool output so the LLM can fix them:

```typescript
// After the edit
await LSP.touchFile(filePath, true)   // Notify LSP of the change
const diagnostics = await LSP.diagnostics()
const errors = diagnostics[filePath]?.filter((d) => d.severity === 1) ?? []

if (errors.length > 0) {
  output += `\n\nLSP errors detected, please fix:\n`
  output += `<diagnostics file="${filePath}">\n`
  output += errors.map(LSP.Diagnostic.pretty).join("\n")
  output += `\n</diagnostics>`
}
```

This creates a feedback loop: the LLM edits a file, gets immediate compiler/linter feedback, and can fix errors in the next tool call. Without this, the LLM would not know about errors until the user runs a build command.

---

## Minimal Implementation

Here is a minimal edit tool with the three most impactful replacers:

```typescript
import { z } from "zod"
import * as fs from "fs/promises"
import * as path from "path"
import { createTwoFilesPatch } from "diff"

type Replacer = (content: string, find: string) => Generator<string>

// 1. Exact match
const SimpleReplacer: Replacer = function* (_, find) { yield find }

// 2. Trim whitespace per line
const LineTrimmedReplacer: Replacer = function* (content, find) {
  const lines = content.split("\n")
  const searchLines = find.split("\n").filter((l, i, a) =>
    i < a.length - 1 || l !== ""
  )
  for (let i = 0; i <= lines.length - searchLines.length; i++) {
    if (searchLines.every((s, j) =>
      lines[i + j].trim() === s.trim()
    )) {
      yield lines.slice(i, i + searchLines.length).join("\n")
    }
  }
}

// 3. Remove common indentation
const IndentationFlexibleReplacer: Replacer = function* (content, find) {
  const dedent = (text: string) => {
    const lines = text.split("\n")
    const nonEmpty = lines.filter((l) => l.trim())
    const min = Math.min(
      ...nonEmpty.map((l) => l.match(/^(\s*)/)?.[1].length ?? 0)
    )
    return lines.map((l) => l.trim() ? l.slice(min) : l).join("\n")
  }
  const target = dedent(find)
  const lines = content.split("\n")
  const findLines = find.split("\n")
  for (let i = 0; i <= lines.length - findLines.length; i++) {
    const block = lines.slice(i, i + findLines.length).join("\n")
    if (dedent(block) === target) yield block
  }
}

const REPLACERS = [SimpleReplacer, LineTrimmedReplacer, IndentationFlexibleReplacer]

function replace(content: string, old: string, replacement: string): string {
  for (const replacer of REPLACERS) {
    for (const match of replacer(content, old)) {
      const idx = content.indexOf(match)
      if (idx === -1) continue
      if (content.lastIndexOf(match) !== idx) continue // multiple matches
      return content.slice(0, idx) + replacement + content.slice(idx + match.length)
    }
  }
  throw new Error("oldString not found in file")
}

// The tool definition
const editTool = {
  description: "Edit a file by replacing oldString with newString",
  parameters: z.object({
    filePath: z.string(),
    oldString: z.string(),
    newString: z.string(),
  }),
  async execute({ filePath, oldString, newString }: any) {
    const resolved = path.isAbsolute(filePath)
      ? filePath
      : path.resolve(process.cwd(), filePath)

    if (oldString === "") {
      // Create new file
      await fs.mkdir(path.dirname(resolved), { recursive: true })
      await fs.writeFile(resolved, newString)
      return { title: filePath, output: "File created.", metadata: {} }
    }

    const original = await fs.readFile(resolved, "utf-8")
    const modified = replace(original, oldString, newString)
    await fs.writeFile(resolved, modified)

    const diff = createTwoFilesPatch(filePath, filePath, original, modified)
    return { title: filePath, output: `Edit applied.\n\n${diff}`, metadata: { diff } }
  },
}
```

This minimal version handles ~85% of edit failures. Adding the remaining replacers (BlockAnchor, WhitespaceNormalized, EscapeNormalized, etc.) handles progressively rarer edge cases.

---

## Exercises

1. **Add the BlockAnchorReplacer**: Implement the first/last line anchor strategy with Levenshtein distance. Test it with cases where the LLM gets a few characters wrong in the middle of a code block.

2. **Implement read-before-write**: Track file read times and reject edits to files that were not previously read. This prevents the LLM from making blind edits.

3. **Add diff display**: When the edit tool runs, display the diff in the terminal using colors (green for additions, red for deletions).

4. **Wire up LSP diagnostics**: After an edit, run `tsc --noEmit` or your language's equivalent and include any errors in the tool output.

5. **Test the cascade**: Create a test file and try editing it with intentionally fuzzy `oldString` values -- wrong indentation, extra whitespace, slightly different characters. Verify that the cascade finds the match.

---

## Summary

The edit tool is one of the most critical components of an agentic coding CLI. The quality of the fuzzy matching directly impacts how often the LLM gets stuck in retry loops. OpenCode's cascade of 9 replacers, combined with file safety mechanisms and LSP feedback, creates a robust editing experience that handles the real-world imprecision of LLM-generated code references.

The approaches used in OpenCode's edit tool are inspired by similar work in [Cline](https://github.com/cline/cline) and [Gemini CLI](https://github.com/google-gemini/gemini-cli), as noted in the source file comments.
