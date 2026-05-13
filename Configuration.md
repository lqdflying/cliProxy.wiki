# Configuration

## Required Client Settings

For VS Code OAI/OpenAI-compatible plugins:

| Field | Value |
|---|---|
| Base URL | `https://<your-host>/v1` |
| API key | value of `VSCODEPROXY_API_KEY` |
| Endpoint/API type | OpenAI Chat Completions |
| Model | bare model ID or `vscodeproxy/<model>` |

Example models:

```text
deepseek-v4-pro
vscodeproxy/deepseek-v4-pro
gpt-general
vscodeproxy/gpt-5.5
```

## Core Environment Variables

| Variable | Required | Description |
|---|---|---|
| `VSCODEPROXY_API_KEY` | Recommended | Client auth secret for `Authorization: Bearer ...` or `x-api-key` |
| `VSCODEPROXY_MODELS` | Optional | Comma/newline-separated model IDs exposed by `/v1/models` |
| `DEBUG` | Optional | `true` enables verbose request logs |

If `VSCODEPROXY_API_KEY` is unset, requests are anonymous and cache scope is shared.

## Provider Variables

| Provider | Variables |
|---|---|
| DeepSeek | `DEEPSEEK_API_KEY`, optional `UPSTREAM_DEEPSEEK` |
| Kimi | `KIMI_API_KEY`, optional `UPSTREAM_KIMI` |
| MiniMax | `MINIMAX_API_KEY`, optional `UPSTREAM_MINIMAX` |
| Azure OpenAI | `AZURE_FOUNDRY_API_KEY`, `AZURE_FOUNDRY_RESOURCE`, optional `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_API_VERSION` |
| Azure Anthropic | `AZURE_FOUNDRY_API_KEY`, `AZURE_FOUNDRY_RESOURCE`, optional `AZURE_ANTHROPIC_ENDPOINT` |

## Model Routing

| Model name | Provider |
|---|---|
| `deepseek-*` | DeepSeek |
| `kimi-*` | Kimi |
| `minimax-*` / `MiniMax-*` | MiniMax |
| `claude-*` | Azure Anthropic |
| `gpt-*`, `o*`, `gpt-general` | Azure OpenAI |

`vscodeproxy/` is stripped before forwarding upstream. Azure deployment names must match the real Azure deployment casing.

## Azure OpenAI Alias

`gpt-general` is a public alias for a real Azure OpenAI deployment:

```env
AZURE_OPENAI_GENERAL_ALIAS_TARGET=gpt-5.5-mini
```

Expose it through discovery:

```env
VSCODEPROXY_MODELS=gpt-general,gpt-5.5
```

Optional reasoning effort overrides:

```env
AZURE_OPENAI_REASONING_EFFORT=medium
AZURE_OPENAI_GENERAL_REASONING_EFFORT=low
```

Alias-specific effort wins over global effort, which wins over client-provided effort.

## Azure Foundry Kimi

For Azure Foundry Kimi, configure the upstream base without the final `/v1`:

```env
UPSTREAM_KIMI=https://<resource>.services.ai.azure.com/openai
KIMI_API_KEY=<azure-foundry-key>
VSCODEPROXY_MODELS=Kimi-K2.6
```

## KV and Vision

| Feature | Variables |
|---|---|
| Vercel KV | `KV_URL`, `KV_TOKEN` |
| Docker Redis | `REDIS_URL` |
| EdgeOne KV | `EDGEONE_KV_BINDING`, default `vscodeproxy_kv` |
| Vision backend | `VISION_API_PROVIDER`, `VISION_API_KEY`, `VISION_API_URL`, `VISION_MODEL` |

KV is recommended for reasoning reuse, Azure response ID chaining, Claude thinking reuse, and image-description caching.
