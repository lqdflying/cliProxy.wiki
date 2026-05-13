# vscodeProxy

vscodeProxy is an OpenAI-compatible proxy for **VS Code OAI/Copilot-compatible plugins**. It lets editor plugins call one `/v1` API endpoint while the proxy routes requests to DeepSeek, Kimi, MiniMax, Azure OpenAI, or Azure Anthropic using server-side provider keys.

The main target is:

```text
VS Code OAI plugin -> https://<your-host>/v1 -> vscodeProxy -> upstream model provider
```

Codex CLI is also supported through `/v1/responses` for Azure OpenAI-backed GPT/o-series models.

## Client Surfaces

| Client | Public endpoint | Notes |
|---|---|---|
| VS Code OAI / OpenAI-compatible plugins | `/v1/chat/completions` | Primary compatibility path |
| Codex CLI | `/v1/responses` | Azure OpenAI only |
| All clients | `/v1/models` | Model discovery from `VSCODEPROXY_MODELS` |

## Model IDs

Configure bare model names:

```env
VSCODEPROXY_MODELS=deepseek-v4-pro,Kimi-K2.6,MiniMax-M2.7,claude-sonnet-4-6,gpt-5.5,gpt-general
```

`GET /v1/models` advertises:

- bare IDs, such as `deepseek-v4-pro`
- vscodeProxy IDs, such as `vscodeproxy/deepseek-v4-pro`

The proxy forwards the bare model/deployment name upstream.

## Core Features

- **Provider routing:** model name chooses DeepSeek, Kimi, MiniMax, Azure OpenAI, or Azure Anthropic.
- **Server-side secrets:** clients send only `VSCODEPROXY_API_KEY`; upstream keys stay in deployment env vars.
- **OpenAI-compatible chat:** VS Code plugins use normal Chat Completions requests and SSE streams.
- **Azure Responses bridge:** Chat Completions requests for Azure OpenAI are forwarded to Azure Responses and mapped back.
- **Codex Responses mode:** `/v1/responses` preserves Responses-shaped JSON/SSE for Codex CLI.
- **Reasoning cache:** KV stores provider reasoning state and Azure response IDs.
- **Vision bridge:** DeepSeek and MiniMax image inputs can be converted to text descriptions.

## Pages

- [[Deployment]]
- [[Configuration]]
- [[Architecture]]
- [[Advanced Usage|Advanced-Usage]]
- [[Known Issues]]
- [[Development]]
