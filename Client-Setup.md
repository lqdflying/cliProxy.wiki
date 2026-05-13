# Client Setup

vscodeProxy serves two primary client surfaces:

- **VS Code OAI / OpenAI-compatible plugins** via `/v1/chat/completions`
- **Codex CLI** via `/v1/responses`

Both use the same base URL and API key.

---

## VS Code OAI / OpenAI-Compatible Plugins

Any VS Code extension that talks to an OpenAI-compatible API can use vscodeProxy. Point the extension at the proxy and let it pick models from `/v1/models`.

### Extension Settings

Add these to your VS Code `settings.json` (the exact keys depend on the extension):

```jsonc
// Generic OpenAI-compatible extension
{
  "openai.apiBaseUrl": "https://<your-host>/v1",
  "openai.apiKey": "<VSCODEPROXY_API_KEY>",
  "openai.model": "deepseek-v4-pro"
}
```

```jsonc
// CodeGPT
{
  "CodeGPT.apiKey": "<VSCODEPROXY_API_KEY>",
  "CodeGPT.provider": "OpenAI",
  "CodeGPT.baseUrl": "https://<your-host>/v1",
  "CodeGPT.model": "deepseek-v4-pro"
}
```

```jsonc
// Continue (config.json)
{
  "models": [
    {
      "title": "DeepSeek via vscodeProxy",
      "provider": "openai",
      "apiBase": "https://<your-host>/v1",
      "apiKey": "<VSCODEPROXY_API_KEY>",
      "model": "deepseek-v4-pro"
    },
    {
      "title": "GPT via vscodeProxy",
      "provider": "openai",
      "apiBase": "https://<your-host>/v1",
      "apiKey": "<VSCODEPROXY_API_KEY>",
      "model": "gpt-5.5"
    }
  ]
}
```

```jsonc
// OAI Copilot (settings.json)
{
  "oaicopilot.baseUrl": "https://<your-host>/v1",
  "oaicopilot.models": [
    {
      "id": "vscodeproxy/deepseek-v4-pro",
      "owned_by": "deepseek",
      "vision": true,
      "context_length": 1048576,
      "max_tokens": 65536,
      "reasoning_effort": "high",
      "apiMode": "openai"
    },
    {
      "id": "vscodeproxy/kimi-k2.6",
      "owned_by": "moonshot",
      "vision": true,
      "context_length": 262144,
      "max_tokens": 65536,
      "apiMode": "openai"
    },
    {
      "id": "vscodeproxy/MiniMax-M2.7",
      "owned_by": "minimax",
      "vision": true,
      "context_length": 196608,
      "max_tokens": 65536,
      "apiMode": "openai"
    },
    {
      "id": "vscodeproxy/gpt-general",
      "owned_by": "openai",
      "vision": true,
      "context_length": 1050000,
      "max_tokens": 128000,
      "reasoning_effort": "high",
      "apiMode": "openai"
    },
    {
      "id": "vscodeproxy/claude-sonnet-4-6",
      "owned_by": "anthropic",
      "vision": true,
      "context_length": 200000,
      "max_tokens": 64000,
      "apiMode": "openai"
    }
  ]
}
```

### Key Points

| Field | Value |
|---|---|
| Base URL | `https://<your-host>/v1` |
| API key | value of `VSCODEPROXY_API_KEY` |
| API type | OpenAI Chat Completions |
| Model | bare model ID or `vscodeproxy/<model>` |

### Model Discovery

If the plugin supports a model list, it can call:

```http
GET /v1/models
Authorization: Bearer <VSCODEPROXY_API_KEY>
```

If the plugin requires manual entry, use bare IDs or `vscodeproxy/` IDs:

```text
deepseek-v4-pro
kimi-k2.6
MiniMax-M2.7
claude-sonnet-4-6
gpt-5.5
gpt-general
```

### Smoke Test

```bash
curl https://<your-host>/v1/chat/completions \
  -H "Authorization: Bearer <VSCODEPROXY_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4-pro",
    "messages": [{"role": "user", "content": "Say hello"}],
    "stream": false
  }'
```

---

## Codex CLI

Codex CLI uses `/v1/responses` (Responses wire format) for Azure OpenAI-backed models.

### Configuration

Add a vscodeProxy provider to `~/.codex/config.toml`:

```toml
# ~/.codex/config.toml

[model_providers.vscodeProxy]
name = "vscodeProxy"
base_url = "https://<your-host>/v1"
env_key = "VSCODEPROXY_API_KEY"
wire_api = "responses"

model_provider = "vscodeProxy"
model = "gpt-5.5"
```

Then export the key in your shell:

```bash
export VSCODEPROXY_API_KEY="<your-proxy-key>"
```

### Available Models for Codex

`/v1/responses` is backed by Azure OpenAI. Use Azure OpenAI-routed models:

| Model | Notes |
|---|---|
| `gpt-5.5` | GPT-5.5 via Azure OpenAI |
| `gpt-general` | Public alias mapped to a real Azure deployment |
| `o3` | o-series reasoning model |

For DeepSeek, Kimi, MiniMax, and Azure Anthropic, use `/v1/chat/completions` instead. Those providers do not support the Responses wire format.

### Smoke Test

```bash
curl https://<your-host>/v1/responses \
  -H "Authorization: Bearer <VSCODEPROXY_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-5.5",
    "input": "Say hello"
  }'
```

---

## Summary

| Client | Endpoint | Wire Format | Providers |
|---|---|---|---|
| VS Code OAI plugins | `/v1/chat/completions` | Chat Completions | All (DeepSeek, Kimi, MiniMax, Azure OpenAI, Azure Anthropic) |
| Codex CLI | `/v1/responses` | Responses | Azure OpenAI only |
| Both | `/v1/models` | Model list | All configured models |
