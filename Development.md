# Development

## Project Intent

vscodeProxy serves two primary clients:

- **VS Code OAI / OpenAI-compatible plugins** via `/v1/chat/completions` (Chat Completions wire format, all providers).
- **Codex CLI** via `/v1/responses` (Responses wire format, Azure OpenAI only).

Keep both paths stable. See [[Client Setup|Client-Setup]] for end-user configuration.

## Naming Rules

- Use `vscodeProxy` for product text.
- Use `VSCODEPROXY_API_KEY` and `VSCODEPROXY_MODELS`.
- Use bare model IDs or `vscodeproxy/<model>`.
- Logs should use `[vscodeProxy:<module>]`.

## Checks

Before committing JavaScript changes:

```bash
for f in $(rg --files -g '*.js'); do node --check "$f" || exit 1; done
git diff --check
```

Useful smoke tests:

- `GET /v1/models`
- `POST /v1/chat/completions` with `deepseek-v4-pro`
- `POST /v1/chat/completions` with `vscodeproxy/deepseek-v4-pro`
- `POST /v1/responses` with an Azure OpenAI model

## Important Files

| File | Role |
|---|---|
| `api/proxy.js` | Main handler and streaming pipeline |
| `api/models.js` | Model parsing, discovery, alias routing |
| `api/azure-openai.js` | Azure Responses normalization and Chat Completions mapping |
| `api/azure-anthropic.js` | Azure Anthropic Messages mapping |
| `api/reasoning.js` | Reasoning cache injection/extraction |
| `api/vision-bridge.js` | Image-to-text conversion |
| `api/kv.js` | Redis, Upstash, EdgeOne KV abstraction |
