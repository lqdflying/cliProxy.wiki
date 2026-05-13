# Advanced Usage

## VS Code OAI Plugin

The primary target for vscodeProxy is a VS Code plugin that can talk to an OpenAI-compatible API.

Use:

```text
Base URL: https://<host>/v1
API key:  <VSCODEPROXY_API_KEY>
Model:    deepseek-v4-pro
```

If the plugin supports a model list, it can read:

```http
GET /v1/models
```

If it requires manual models, use bare IDs or `vscodeproxy/` IDs:

```json
[
  "deepseek-v4-pro",
  "vscodeproxy/deepseek-v4-pro",
  "Kimi-K2.6",
  "MiniMax-M2.7",
  "claude-sonnet-4-6",
  "gpt-general"
]
```

## Chat Completions Smoke Test

```bash
curl https://<host>/v1/chat/completions \
  -H "Authorization: Bearer <VSCODEPROXY_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4-pro",
    "messages": [{"role": "user", "content": "Say hello"}],
    "stream": false
  }'
```

## Codex CLI

Codex CLI can use Azure OpenAI-backed models through `/v1/responses`:

```toml
[model_providers.vscodeProxy]
name = "vscodeProxy"
base_url = "https://<host>/v1"
env_key = "VSCODEPROXY_API_KEY"
wire_api = "responses"

model_provider = "vscodeProxy"
model = "gpt-5.5"
```

`/v1/responses` is Azure OpenAI only. Use `/v1/chat/completions` for DeepSeek, Kimi, MiniMax, and Azure Anthropic.
