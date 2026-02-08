# OAuth Authentication

> **What is this?** How the CLI authenticates with LLM providers using OAuth 2.0 Device Authorization Grant, how tokens are stored and refreshed, and the fallback to API keys.

---

## Authentication Methods

Kimi CLI supports two authentication methods:

1. **OAuth 2.0** --- Browser-based authorization (primary)
2. **API Keys** --- Environment variables (fallback)

**Source:** `src/kimi_cli/auth/oauth.py` (~791 lines)

## The Device Authorization Grant

Since a CLI doesn't have a browser, it uses the "Device Authorization Grant" flow (see [Glossary](../GLOSSARY.md)):

```
1. CLI requests a device code from the auth server
        │
        ▼
2. Auth server returns: device_code + user_code + verification_url
        │
        ▼
3. CLI displays to user:
   "Visit https://auth.example.com/device and enter code: ABCD-1234"
        │
        ▼
4. User opens browser, enters code, authorizes
        │
        ▼
5. CLI polls auth server with device_code
   (repeatedly, every few seconds)
        │
        ▼
6. Auth server returns access_token + refresh_token
        │
        ▼
7. CLI saves tokens to disk
```

## Token Storage

Tokens are saved to a secure location:

```
~/.local/share/kimi-code/credentials/{provider_name}.json
```

The file permissions are set to `0600` (owner read/write only) for security.

Token structure:
```json
{
    "access_token": "eyJ...",
    "refresh_token": "abc...",
    "expires_at": 1710500000,
    "scope": "...",
    "token_type": "Bearer"
}
```

## Token Refresh

The `OAuthManager` handles automatic token refresh:

- A background task runs every 60 seconds
- If the token expires within 5 minutes, it refreshes preemptively
- Multi-process safe: re-reads the persisted token before refreshing (another process may have already refreshed it)
- Uses an async lock to prevent concurrent refresh attempts

```python
# Simplified refresh flow
async def ensure_fresh(self, runtime):
    if not self._token or self._token.expires_at - time.time() < 300:
        async with self._lock:
            # Re-read from disk (another process may have refreshed)
            stored = await self._read_stored_token()
            if stored and stored.expires_at - time.time() > 300:
                self._token = stored
                return

            # Refresh the token
            new_token = await self._refresh_token()
            await self._save_token(new_token)
            self._token = new_token
```

## API Key Fallback

If OAuth tokens aren't available, the system falls back to API keys from environment variables:

| Variable | Provider |
|----------|----------|
| `KIMI_API_KEY` | Kimi Moonshot |
| `OPENAI_API_KEY` | OpenAI |
| `ANTHROPIC_API_KEY` | Anthropic |
| `GOOGLE_API_KEY` | Google Gemini |

OAuth tokens take precedence over API keys when both are available.

## Token Refresh at Turn Start

Every turn begins with a token refresh check:

```python
# In KimiSoul.run()
await self._runtime.oauth.ensure_fresh(self._runtime)
```

This prevents expired tokens during long idle periods between user messages.

## Why This Matters for Building Your Own

For most custom agents, API keys are sufficient:

1. **Start with API keys** --- Just read from environment variables
2. **Add OAuth if needed** --- For multi-user deployments or managed services
3. **The device flow** --- The right choice for CLI tools (no browser needed in the CLI itself)
4. **Automatic refresh** --- Essential for long sessions (tokens expire in 1-24 hours typically)
5. **Secure storage** --- Never store tokens in plain text with broad permissions

---

**Next:** [04_configuration_system.md](./04_configuration_system.md) --- How the TOML configuration system works
