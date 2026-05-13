# vscodeProxy

vscodeProxy is an OpenAI-compatible proxy built for two primary clients:

1. **VS Code OAI / OpenAI-compatible plugins** — editor extensions that speak OpenAI Chat Completions
2. **Codex CLI** — command-line coding agent that uses the Responses wire format

Both clients point at the same `/v1` base URL. The proxy routes requests to DeepSeek, Kimi, MiniMax, Azure OpenAI, or Azure Anthropic using server-side provider keys.

```text
VS Code plugin ──┐
                 ├──> https://<your-host>/v1 ──> vscodeProxy ──> upstream provider
Codex CLI ───────┘
```

## Client Surfaces

| Client | Endpoint | Wire Format | Providers |
|---|---|---|---|
| VS Code OAI plugins | `/v1/chat/completions` | Chat Completions | All |
| Codex CLI | `/v1/responses` | Responses | Azure OpenAI |
| Both | `/v1/models` | Model list | All configured |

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

- [[Client Setup|Client-Setup]]
- [[Deployment]]
- [[Configuration]]
- [[Architecture]]
- [[Known Issues]]
- [[Development]]
