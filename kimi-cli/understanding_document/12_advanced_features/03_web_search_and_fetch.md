# Web Search and Fetch

> **What is this?** How the SearchWeb and FetchURL tools give the agent access to the internet --- searching for documentation, fetching web pages, and extracting clean text from HTML.

---

## SearchWeb Tool

**Source:** `src/kimi_cli/tools/web/search.py`

Searches the web and returns results with titles, URLs, and snippets.

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | string (required) | The search query |
| `limit` | integer | Number of results (1-20) |
| `include_content` | boolean | Include page content snippets |

### How It Works

The tool calls an external search service API (Moonshot's search service) and returns structured results. If the search service isn't configured (no API key), the tool is skipped during loading.

### When the Agent Uses It

- Looking up documentation for a library
- Finding solutions to error messages
- Checking current API specifications
- Researching best practices

## FetchURL Tool

**Source:** `src/kimi_cli/tools/web/fetch.py`

Fetches a web page and extracts the main content, stripping away navigation, ads, and boilerplate.

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `url` | string (required) | The URL to fetch |

### The Extraction Pipeline

```
URL
  │
  ▼
HTTP GET (with Chrome user-agent)
  │
  ▼
Raw HTML
  │
  ▼
trafilatura extraction (see Glossary)
  │
  ▼
Clean text content
```

### Two-Tier Strategy

1. **Service-based fetch** --- Try the Moonshot fetch service first (may have better extraction)
2. **Direct fetch** --- Fall back to direct HTTP GET + trafilatura for HTML-to-text conversion

### Why trafilatura?

Raw HTML is full of noise:
- Navigation menus
- Sidebars and footers
- Ads and tracking scripts
- Cookie banners

trafilatura (see [Glossary](../GLOSSARY.md)) intelligently extracts just the main content --- the article text, documentation body, or code examples.

## No Approval Required

Both web tools are read-only and don't modify the user's system, so they don't require approval.

## Why This Matters for Building Your Own

Web access extends your agent beyond the local codebase:

1. **SearchWeb** --- Useful for finding docs, but requires a search API
2. **FetchURL** --- More universally useful; just needs HTTP + trafilatura
3. **Start with FetchURL** --- It's simpler and lets the agent read docs you link to
4. **Add search later** --- Requires a search API integration (or use a web search API)
5. **Always extract text** --- Never send raw HTML to the LLM (wastes tokens)

---

**Next:** [04_dmail_time_travel.md](./04_dmail_time_travel.md) --- How the agent can undo its mistakes
