# 07 -- LLM Providers

This document explains how OpenCode supports 20+ LLM providers through a single unified abstraction. It covers the provider data model, the model discovery pipeline, SDK initialization, custom loaders, dynamic package installation, model variants, and small model selection. By the end you will understand the full lifecycle from "user picks a model" to "an HTTP request goes to an LLM API."

---

## Table of Contents

1. [Why a Provider Abstraction?](#1-why-a-provider-abstraction)
2. [The Vercel AI SDK Layer](#2-the-vercel-ai-sdk-layer)
3. [Data Model](#3-data-model)
4. [Model Discovery Pipeline](#4-model-discovery-pipeline)
5. [BUNDLED_PROVIDERS Map](#5-bundled_providers-map)
6. [CUSTOM_LOADERS](#6-custom_loaders)
7. [Provider State Initialization](#7-provider-state-initialization)
8. [SDK Instantiation (getSDK)](#8-sdk-instantiation-getsdk)
9. [Getting a Language Model (getLanguage)](#9-getting-a-language-model-getlanguage)
10. [Dynamic Package Installation](#10-dynamic-package-installation)
11. [Model Variants](#11-model-variants)
12. [Small Model Selection](#12-small-model-selection)
13. [Provider Transforms](#13-provider-transforms)
14. [Configuration and Overrides](#14-configuration-and-overrides)
15. [Architecture Diagram](#15-architecture-diagram)
16. [If You Were Building This Yourself](#16-if-you-were-building-this-yourself)

---

## 1. Why a Provider Abstraction?

Every LLM provider has its own API format, authentication method, model naming convention, and quirks. A coding agent needs to work with all of them without coupling the rest of the system to any single provider. OpenCode solves this with a layered approach:

```
  User selects "anthropic/claude-sonnet-4"
              |
              v
  +----------------------------+
  |  Provider Namespace        |  OpenCode's own abstraction
  |  (provider.ts)             |  Merges config, env, auth, models.dev
  +----------------------------+
              |
              v
  +----------------------------+
  |  Vercel AI SDK v5          |  Standard LanguageModelV2 interface
  |  (@ai-sdk/*)               |  Handles request/response serialization
  +----------------------------+
              |
              v
  +----------------------------+
  |  HTTP to provider API      |  The actual network call
  +----------------------------+
```

The rest of OpenCode only ever sees `LanguageModelV2` objects. It never touches raw HTTP calls to LLM APIs.

---

## 2. The Vercel AI SDK Layer

OpenCode uses **Vercel AI SDK v5** (the `ai` npm package) as its core abstraction. The AI SDK defines a standard interface called `LanguageModelV2` that every provider adapter implements. Each adapter lives in its own package:

- `@ai-sdk/anthropic` -- Anthropic (Claude)
- `@ai-sdk/openai` -- OpenAI (GPT)
- `@ai-sdk/google` -- Google Generative AI (Gemini)
- `@ai-sdk/amazon-bedrock` -- AWS Bedrock
- `@openrouter/ai-sdk-provider` -- OpenRouter
- ...and 15+ more

Each package exports a `create*` factory function that returns a `Provider` (SDK) object. That object has methods like `.languageModel(modelID)` that return a `LanguageModelV2` instance.

```typescript
import { createAnthropic } from "@ai-sdk/anthropic"

const provider = createAnthropic({ apiKey: "sk-..." })
const model = provider.languageModel("claude-sonnet-4-20250514")
// model is a LanguageModelV2 -- can be passed to streamText(), generateText(), etc.
```

OpenCode wraps this pattern so the user never calls `create*` directly.

---

## 3. Data Model

Two Zod schemas define the core data model. These are in `packages/opencode/src/provider/provider.ts`.

### Provider.Info

Describes a provider (e.g., "anthropic", "openai", "amazon-bedrock"):

```typescript
export const Info = z.object({
  id: z.string(),                          // "anthropic"
  name: z.string(),                        // "Anthropic"
  source: z.enum(["env", "config", "custom", "api"]),  // How it was discovered
  env: z.string().array(),                 // ["ANTHROPIC_API_KEY"]
  key: z.string().optional(),              // The actual API key (if found)
  options: z.record(z.string(), z.any()),  // Extra options passed to SDK
  models: z.record(z.string(), Model),     // All models for this provider
})
```

The `source` field tells you how the provider was activated:
- `"env"` -- An environment variable was found (e.g., `ANTHROPIC_API_KEY`)
- `"config"` -- Defined in `opencode.json`
- `"custom"` -- Activated by a CUSTOM_LOADER (e.g., bedrock with AWS credentials)
- `"api"` -- API key stored via `opencode auth` command

### Provider.Model

Describes a specific model (e.g., "claude-sonnet-4-20250514"):

```typescript
export const Model = z.object({
  id: z.string(),                  // "claude-sonnet-4-20250514"
  providerID: z.string(),         // "anthropic"
  api: z.object({
    id: z.string(),               // The actual model ID sent to the API
    url: z.string(),              // API base URL
    npm: z.string(),              // "@ai-sdk/anthropic"
  }),
  name: z.string(),               // "Claude Sonnet 4"
  family: z.string().optional(),  // "claude"
  capabilities: z.object({
    temperature: z.boolean(),     // Supports temperature parameter
    reasoning: z.boolean(),       // Extended thinking / chain-of-thought
    attachment: z.boolean(),      // File attachments
    toolcall: z.boolean(),        // Tool/function calling
    input: z.object({             // Input modalities
      text: z.boolean(),
      audio: z.boolean(),
      image: z.boolean(),
      video: z.boolean(),
      pdf: z.boolean(),
    }),
    output: z.object({            // Output modalities
      text: z.boolean(),
      audio: z.boolean(),
      image: z.boolean(),
      video: z.boolean(),
      pdf: z.boolean(),
    }),
    interleaved: z.union([        // Interleaved thinking support
      z.boolean(),
      z.object({ field: z.enum(["reasoning_content", "reasoning_details"]) }),
    ]),
  }),
  cost: z.object({
    input: z.number(),            // $/million input tokens
    output: z.number(),           // $/million output tokens
    cache: z.object({
      read: z.number(),
      write: z.number(),
    }),
  }),
  limit: z.object({
    context: z.number(),          // Max context window (tokens)
    input: z.number().optional(), // Max input tokens
    output: z.number(),           // Max output tokens
  }),
  status: z.enum(["alpha", "beta", "deprecated", "active"]),
  options: z.record(z.string(), z.any()),      // Provider-specific options
  headers: z.record(z.string(), z.string()),   // Custom HTTP headers
  variants: z.record(z.string(), z.record(z.string(), z.any())).optional(),
})
```

Key design insight: the `api.npm` field tells OpenCode which AI SDK package to use for this model. This decouples the provider ID from the SDK package. A single provider can have models that use different SDK packages.

---

## 4. Model Discovery Pipeline

Models are not hardcoded. They flow through a multi-stage discovery pipeline:

```
  +-----------------+
  |  models.dev     |  External database of all known models
  |  (api.json)     |  Fetched periodically, cached locally
  +-----------------+
          |
          v
  +-----------------+
  |  Config Merge   |  opencode.json can add, override, or remove models
  +-----------------+
          |
          v
  +-----------------+
  |  Env Vars       |  API keys in environment activate providers
  +-----------------+
          |
          v
  +-----------------+
  |  Auth Store     |  Keys saved via `opencode auth` command
  +-----------------+
          |
          v
  +-----------------+
  |  Plugins        |  Plugins can add auth loaders (e.g., GitHub Copilot)
  +-----------------+
          |
          v
  +-----------------+
  |  Custom Loaders |  Per-provider initialization logic
  +-----------------+
          |
          v
  +-----------------+
  |  Final Filter   |  Remove deprecated, alpha, disabled, blacklisted
  +-----------------+
```

### models.dev

The `ModelsDev` namespace (`packages/opencode/src/provider/models.ts`) manages the external model database:

```typescript
export async function get() {
  const result = await Data()
  return result as Record<string, Provider>
}
```

Data loading has a fallback chain:
1. Local cache file (`~/.opencode/cache/models.json`)
2. Bundled snapshot (baked into the build)
3. Live fetch from `https://models.dev/api.json`

The database refreshes every hour in the background. This means OpenCode picks up new models from providers without needing a software update.

---

## 5. BUNDLED_PROVIDERS Map

The `BUNDLED_PROVIDERS` constant maps npm package names to their `create*` factory functions:

```typescript
const BUNDLED_PROVIDERS: Record<string, (options: any) => SDK> = {
  "@ai-sdk/amazon-bedrock": createAmazonBedrock,
  "@ai-sdk/anthropic": createAnthropic,
  "@ai-sdk/azure": createAzure,
  "@ai-sdk/google": createGoogleGenerativeAI,
  "@ai-sdk/google-vertex": createVertex,
  "@ai-sdk/google-vertex/anthropic": createVertexAnthropic,
  "@ai-sdk/openai": createOpenAI,
  "@ai-sdk/openai-compatible": createOpenAICompatible,
  "@openrouter/ai-sdk-provider": createOpenRouter,
  "@ai-sdk/xai": createXai,
  "@ai-sdk/mistral": createMistral,
  "@ai-sdk/groq": createGroq,
  "@ai-sdk/deepinfra": createDeepInfra,
  "@ai-sdk/cerebras": createCerebras,
  "@ai-sdk/cohere": createCohere,
  "@ai-sdk/gateway": createGateway,
  "@ai-sdk/togetherai": createTogetherAI,
  "@ai-sdk/perplexity": createPerplexity,
  "@ai-sdk/vercel": createVercel,
  "@gitlab/gitlab-ai-provider": createGitLab,
  "@ai-sdk/github-copilot": createGitHubCopilotOpenAICompatible,
}
```

These packages are statically imported and bundled into the binary. When `getSDK()` needs to create a provider instance, it first checks this map. If the package is found here, no runtime installation is needed.

---

## 6. CUSTOM_LOADERS

Some providers need special initialization logic beyond "pass the API key." The `CUSTOM_LOADERS` record maps provider IDs to async initialization functions:

```typescript
type CustomLoader = (provider: Info) => Promise<{
  autoload: boolean                          // Auto-activate even without explicit env var?
  getModel?: CustomModelLoader               // Custom model resolution
  options?: Record<string, any>              // Extra SDK options
}>
```

### Examples of what custom loaders do:

**Anthropic** -- Adds beta feature headers:

```typescript
async anthropic() {
  return {
    autoload: false,
    options: {
      headers: {
        "anthropic-beta":
          "claude-code-20250219,interleaved-thinking-2025-05-14,...",
      },
    },
  }
}
```

**OpenAI** -- Uses the Responses API instead of Chat Completions:

```typescript
openai: async () => ({
  autoload: false,
  async getModel(sdk: any, modelID: string) {
    return sdk.responses(modelID)
  },
  options: {},
})
```

**Amazon Bedrock** -- Handles AWS credential chain, region prefixing, and cross-region inference:

```typescript
"amazon-bedrock": async () => {
  // 1. Resolve region: config > env var > default "us-east-1"
  // 2. Set up AWS credential provider chain
  // 3. Return getModel that prefixes model IDs with region (e.g., "us.anthropic.claude...")
  return {
    autoload: true,   // Auto-activate if credentials found
    options: providerOptions,
    async getModel(sdk, modelID, options) {
      // Prefix model ID with region for cross-region inference
      const region = options?.region ?? defaultRegion
      modelID = `${regionPrefix}.${modelID}`
      return sdk.languageModel(modelID)
    },
  }
}
```

**Google Vertex** -- Requires project ID and location from env:

```typescript
"google-vertex": async () => {
  const project = Env.get("GOOGLE_CLOUD_PROJECT") ?? ...
  const location = Env.get("GOOGLE_CLOUD_LOCATION") ?? "us-east5"
  if (!project) return { autoload: false }
  return {
    autoload: true,
    options: { project, location },
  }
}
```

**GitLab** -- Passes instance URL, feature flags, and user agent:

```typescript
gitlab: async (input) => {
  const instanceUrl = Env.get("GITLAB_INSTANCE_URL") || "https://gitlab.com"
  const apiKey = /* resolve from auth or env */
  return {
    autoload: !!apiKey,
    options: { instanceUrl, apiKey, featureFlags: { ... } },
    async getModel(sdk, modelID) {
      return sdk.agenticChat(modelID, { ... })
    },
  }
}
```

The `autoload` flag is important: when `true`, the provider is activated even if the user did not explicitly set an environment variable. This is used for providers that have their own credential discovery (like AWS Bedrock with IAM roles).

---

## 7. Provider State Initialization

The `state()` function is the heart of the provider system. It runs once per project instance (using the `Instance.state()` pattern) and produces the complete provider registry.

Here is the initialization sequence, step by step:

```
  Step 1: Load models.dev database
  Step 2: Convert to Provider.Info format
  Step 3: Merge config overrides from opencode.json
  Step 4: Check environment variables for API keys
  Step 5: Check Auth store for saved API keys
  Step 6: Run plugin auth loaders
  Step 7: Run CUSTOM_LOADERS
  Step 8: Apply final config overrides
  Step 9: Filter: remove disabled, deprecated, alpha, blacklisted
  Step 10: Return { providers, models, sdk, modelLoaders }
```

The `mergeProvider` helper handles deep-merging new data into an existing provider:

```typescript
function mergeProvider(providerID: string, provider: Partial<Info>) {
  const existing = providers[providerID]
  if (existing) {
    providers[providerID] = mergeDeep(existing, provider)
    return
  }
  const match = database[providerID]
  if (!match) return
  providers[providerID] = mergeDeep(match, provider)
}
```

This layered merge approach means:
- models.dev provides the base data (model names, costs, limits)
- Config can override or add fields
- Env vars and auth activate the provider
- Custom loaders add provider-specific options
- Config overrides are applied last for final customization

### Disabling and Enabling Providers

Configuration supports three mechanisms:

```typescript
const disabled = new Set(config.disabled_providers ?? [])
const enabled = config.enabled_providers ? new Set(config.enabled_providers) : null

function isProviderAllowed(providerID: string): boolean {
  if (enabled && !enabled.has(providerID)) return false
  if (disabled.has(providerID)) return false
  return true
}
```

If `enabled_providers` is set, only those providers are loaded (whitelist). If `disabled_providers` is set, those are excluded (blacklist). At the model level, providers can also use `whitelist` and `blacklist` arrays per-provider in the config.

---

## 8. SDK Instantiation (getSDK)

When a model needs to actually make an API call, `getSDK()` creates (or retrieves) the AI SDK provider instance:

```typescript
async function getSDK(model: Model) {
  const s = await state()
  const provider = s.providers[model.providerID]
  const options = { ...provider.options }

  // Set base URL if not already set
  if (!options["baseURL"]) options["baseURL"] = model.api.url
  // Set API key if not already set
  if (options["apiKey"] === undefined && provider.key)
    options["apiKey"] = provider.key
  // Merge model-specific headers
  if (model.headers)
    options["headers"] = { ...options["headers"], ...model.headers }

  // Cache key based on provider + npm + options
  const key = Bun.hash.xxHash32(JSON.stringify({
    providerID: model.providerID, npm: model.api.npm, options
  }))
  const existing = s.sdk.get(key)
  if (existing) return existing

  // Wrap fetch for timeout handling and OpenAI itemId stripping
  options["fetch"] = async (input, init) => {
    // ... timeout logic, itemId stripping ...
  }

  // Look up bundled provider
  const bundledFn = BUNDLED_PROVIDERS[model.api.npm]
  if (bundledFn) {
    const loaded = bundledFn({ name: model.providerID, ...options })
    s.sdk.set(key, loaded)
    return loaded
  }

  // Dynamic installation (see section 10)
  const installedPath = await BunProc.install(model.api.npm, "latest")
  const mod = await import(installedPath)
  // Find the create* function
  const fn = mod[Object.keys(mod).find(key => key.startsWith("create"))!]
  const loaded = fn({ name: model.providerID, ...options })
  s.sdk.set(key, loaded)
  return loaded
}
```

Key details:

1. **Caching**: SDK instances are cached by a hash of `(providerID, npm package, options)`. The same provider with different options gets a different SDK instance.

2. **Custom fetch wrapper**: Every SDK instance gets a custom `fetch` that:
   - Applies configurable timeouts via `AbortSignal.timeout()`
   - Strips `id` fields from OpenAI Responses API input items (following the Codex pattern)
   - Disables Bun's built-in timeout to avoid double-timeout issues

3. **Bundled vs. dynamic**: If the npm package is in `BUNDLED_PROVIDERS`, it is used directly. Otherwise, it is installed at runtime (see section 10).

---

## 9. Getting a Language Model (getLanguage)

The final step in the chain. `getLanguage()` takes a `Model` object and returns a `LanguageModelV2`:

```typescript
export async function getLanguage(model: Model): Promise<LanguageModelV2> {
  const s = await state()
  const key = `${model.providerID}/${model.id}`
  if (s.models.has(key)) return s.models.get(key)!

  const provider = s.providers[model.providerID]
  const sdk = await getSDK(model)

  const language = s.modelLoaders[model.providerID]
    ? await s.modelLoaders[model.providerID](sdk, model.api.id, provider.options)
    : sdk.languageModel(model.api.id)

  s.models.set(key, language)
  return language
}
```

If a custom model loader was registered by a CUSTOM_LOADER (e.g., OpenAI's `sdk.responses()` instead of `sdk.languageModel()`), it is used. Otherwise, the standard `sdk.languageModel()` is called.

The `LanguageModelV2` object is cached so that repeated calls for the same model do not create new instances.

---

## 10. Dynamic Package Installation

When a model references an npm package that is not in `BUNDLED_PROVIDERS`, OpenCode installs it at runtime using Bun:

```typescript
if (!model.api.npm.startsWith("file://")) {
  installedPath = await BunProc.install(model.api.npm, "latest")
} else {
  installedPath = model.api.npm  // Local file:// protocol
}

const mod = await import(installedPath)
const fn = mod[Object.keys(mod).find(key => key.startsWith("create"))!]
```

This means users can configure custom providers in `opencode.json` that reference any npm package implementing the AI SDK provider interface, and OpenCode will install and use it without requiring a rebuild.

The convention is simple: the package must export a function whose name starts with `create` (e.g., `createMyProvider`).

---

## 11. Model Variants

Many reasoning models support different "thinking levels" (e.g., low/medium/high effort). OpenCode represents these as **variants** -- named configuration presets for a model.

The `ProviderTransform.variants()` function generates variants based on the model's capabilities and its SDK package:

```typescript
// Anthropic models: thinking budget variants
{
  high: {
    thinking: { type: "enabled", budgetTokens: 16000 }
  },
  max: {
    thinking: { type: "enabled", budgetTokens: 31999 }
  },
}

// OpenAI models: reasoning effort variants
{
  low:    { reasoningEffort: "low" },
  medium: { reasoningEffort: "medium" },
  high:   { reasoningEffort: "high" },
}

// Google Gemini: thinking config variants
{
  high: {
    thinkingConfig: { includeThoughts: true, thinkingBudget: 16000 }
  },
  max: {
    thinkingConfig: { includeThoughts: true, thinkingBudget: 24576 }
  },
}
```

Variants are per-model and per-SDK. The same conceptual model on different providers (e.g., Claude on Anthropic vs. Claude on Bedrock) may have different variant shapes because the APIs differ.

Users can select a variant in the TUI, and agents can have a default variant configured. Variants can be disabled in config:

```json
{
  "provider": {
    "anthropic": {
      "models": {
        "claude-sonnet-4-20250514": {
          "variants": {
            "max": { "disabled": true }
          }
        }
      }
    }
  }
}
```

---

## 12. Small Model Selection

For internal tasks like generating session titles and compaction summaries, OpenCode uses a cheap "small model" rather than the user's main model. The `getSmallModel()` function implements a priority-based fallback:

```typescript
export async function getSmallModel(providerID: string) {
  const cfg = await Config.get()

  // 1. Explicit config override
  if (cfg.small_model) {
    const parsed = parseModel(cfg.small_model)
    return getModel(parsed.providerID, parsed.modelID)
  }

  // 2. Search the current provider for a small model
  const provider = await state().then(s => s.providers[providerID])
  if (provider) {
    let priority = [
      "claude-haiku-4-5",
      "gemini-3-flash",
      "gemini-2.5-flash",
      "gpt-5-nano",
    ]
    // Provider-specific overrides
    if (providerID.startsWith("opencode")) {
      priority = ["gpt-5-nano"]
    }
    if (providerID.startsWith("github-copilot")) {
      priority = ["gpt-5-mini", "claude-haiku-4.5", ...priority]
    }
    for (const item of priority) {
      for (const model of Object.keys(provider.models)) {
        if (model.includes(item)) return getModel(providerID, model)
      }
    }
  }

  // 3. Fallback to opencode provider
  const opencodeProvider = await state().then(s => s.providers["opencode"])
  if (opencodeProvider?.models["gpt-5-nano"]) {
    return getModel("opencode", "gpt-5-nano")
  }

  return undefined
}
```

The logic: try to find a small model from the same provider the user is already using (to avoid extra auth configuration). If nothing is found, fall back to the opencode provider.

---

## 13. Provider Transforms

The `ProviderTransform` namespace (`packages/opencode/src/provider/transform.ts`) handles all the per-provider quirks that the AI SDK does not abstract away:

### Message Normalization

Different providers have different requirements for message formatting:

- **Anthropic**: Rejects empty content, requires alphanumeric `toolCallId` values
- **Mistral**: Requires exactly 9-character alphanumeric tool call IDs, cannot have tool messages followed by user messages
- **Interleaved thinking providers**: Reasoning parts must be moved to `providerOptions` fields

```typescript
export function message(msgs, model, options) {
  msgs = unsupportedParts(msgs, model)        // Replace unsupported media with error text
  msgs = normalizeMessages(msgs, model, options)  // Provider-specific fixes
  if (model is anthropic) {
    msgs = applyCaching(msgs, model.providerID)   // Add cache control hints
  }
  // Remap providerOptions keys
  return msgs
}
```

### Prompt Caching

For Anthropic/Claude models, OpenCode marks the first 2 system messages and the last 2 messages with `cacheControl: { type: "ephemeral" }`. This enables Anthropic's prompt caching, which can significantly reduce costs for long conversations.

### Temperature and Sampling

Each model family has different optimal temperature/topP/topK settings:

```typescript
export function temperature(model) {
  if (id.includes("qwen")) return 0.55
  if (id.includes("claude")) return undefined  // Let the API choose
  if (id.includes("gemini")) return 1.0
  if (id.includes("kimi-k2")) return 0.6
  return undefined
}
```

### Schema Sanitization

Google/Gemini has specific requirements for JSON schemas used in tool calling:
- Integer enums must be converted to string enums
- Array items must always have a type
- Non-object types must not have `properties`/`required` fields

The `schema()` function applies these fixes before passing tool schemas to the model.

---

## 14. Configuration and Overrides

Users configure providers through `opencode.json`:

```json
{
  "provider": {
    "anthropic": {
      "options": {
        "apiKey": "sk-ant-..."
      }
    },
    "my-custom-provider": {
      "name": "My Custom LLM",
      "npm": "@ai-sdk/openai-compatible",
      "api": "https://my-llm.example.com/v1",
      "env": ["MY_API_KEY"],
      "models": {
        "my-model-v1": {
          "name": "My Model v1",
          "limit": { "context": 128000, "output": 4096 },
          "cost": { "input": 1.0, "output": 3.0 },
          "tool_call": true,
          "reasoning": false,
          "temperature": true
        }
      }
    }
  },
  "disabled_providers": ["cohere"],
  "model": "anthropic/claude-sonnet-4-20250514",
  "small_model": "anthropic/claude-haiku-4-5-20250514"
}
```

Config models are deep-merged with models.dev data. This means you can override just the fields you care about (e.g., change the cost for a model without re-specifying all its capabilities).

---

## 15. Architecture Diagram

```
  opencode.json          Environment              Auth Store
  (provider config)      (API_KEY vars)           (opencode auth)
       |                      |                        |
       v                      v                        v
  +------------------------------------------------------------------+
  |                    Provider.state()                               |
  |                                                                   |
  |  1. Load models.dev -----+                                       |
  |                           |                                       |
  |  2. Convert to Info ------+---> database: Record<string, Info>   |
  |                           |                                       |
  |  3. Merge config ---------+                                       |
  |                           |                                       |
  |  4. Check env vars -------+--> providers: Record<string, Info>   |
  |                           |    (only providers with credentials)  |
  |  5. Check auth store -----+                                       |
  |                           |                                       |
  |  6. Run plugin loaders ---+                                       |
  |                           |                                       |
  |  7. Run CUSTOM_LOADERS ---+--> modelLoaders: { [id]: fn }       |
  |                           |                                       |
  |  8. Final config pass ----+                                       |
  |                           |                                       |
  |  9. Filter ---------------+                                       |
  +------------------------------------------------------------------+
       |
       | Provider.getModel(providerID, modelID) -> Model
       | Provider.getLanguage(model) -> LanguageModelV2
       v
  +------------------------------------------------------------------+
  |                      getSDK(model)                                |
  |                                                                   |
  |  1. Build options (baseURL, apiKey, headers, fetch wrapper)      |
  |  2. Check BUNDLED_PROVIDERS or BunProc.install()                 |
  |  3. Call create*(options) -> SDK                                  |
  |  4. Cache by hash(providerID, npm, options)                      |
  +------------------------------------------------------------------+
       |
       | sdk.languageModel(apiId) or modelLoader(sdk, apiId, opts)
       v
  +------------------------------------------------------------------+
  |  LanguageModelV2 instance                                        |
  |  (passed to streamText / generateText from AI SDK)               |
  +------------------------------------------------------------------+
```

---

## 16. If You Were Building This Yourself

Here are the essential pieces you would need:

1. **A model database**: You need a source of truth for model names, capabilities, costs, and limits. OpenCode uses models.dev. You could start with a static JSON file.

2. **An SDK abstraction layer**: Use the Vercel AI SDK. It saves enormous effort. Each provider has its own npm package. Import the ones you need.

3. **A provider registry**: A map from provider IDs to their configuration and available models. Populate it from your database, then activate providers when credentials are found.

4. **Credential discovery**: Check (in order): environment variables, stored API keys, config file. The layered approach lets users choose their preferred method.

5. **Custom loaders**: Some providers need special handling (AWS credential chains, region prefixing, beta headers). A loader map keyed by provider ID handles these cases cleanly.

6. **SDK caching**: Do not create a new SDK instance for every request. Cache by the options hash.

7. **Variant support**: If you support reasoning models, you need a way to configure thinking effort levels. Represent them as named presets.

8. **Small model selection**: Internal tasks (titles, summaries) should use cheap models. Have a priority list per provider.

9. **Dynamic loading**: For extensibility, support installing provider packages at runtime. This lets users add providers you have never heard of.

10. **Message normalization**: Each provider has quirks. You will need a transform layer between your internal message format and what each provider API expects.

The key files to study:
- `packages/opencode/src/provider/provider.ts` -- The complete provider system
- `packages/opencode/src/provider/transform.ts` -- Provider-specific message/option transforms
- `packages/opencode/src/provider/models.ts` -- Model database loading from models.dev
