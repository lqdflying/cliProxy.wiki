# Configuration

For client-side setup (VS Code extensions, Codex CLI), see [[Client Setup|Client-Setup]].

This page covers server-side environment variables.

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
| DeepSeek | `DEEPSEEK_API_KEY`, optional `UPSTREAM_DEEPSEEK`, `DEEPSEEK_REASONING_EFFORT` |
| Kimi | `KIMI_API_KEY`, optional `UPSTREAM_KIMI` |
| MiniMax | `MINIMAX_API_KEY`, optional `UPSTREAM_MINIMAX` |
| Azure OpenAI | `AZURE_FOUNDRY_API_KEY`, `AZURE_FOUNDRY_RESOURCE`, optional `AZURE_OPENAI_ENDPOINT`, `AZURE_OPENAI_API_VERSION` |
| Azure Anthropic | `AZURE_FOUNDRY_API_KEY`, `AZURE_FOUNDRY_RESOURCE`, optional `AZURE_ANTHROPIC_ENDPOINT`, `AZURE_ANTHROPIC_THINKING`, `AZURE_ANTHROPIC_EFFORT` |

### DeepSeek Reasoning

```env
DEEPSEEK_REASONING_EFFORT=high
```

Default is `high`. Set `max` for full reasoning output.

### Azure Anthropic Thinking

```env
AZURE_ANTHROPIC_THINKING=adaptive
AZURE_ANTHROPIC_EFFORT=medium
```

`AZURE_ANTHROPIC_THINKING` can be `adaptive` or `disabled`. `AZURE_ANTHROPIC_EFFORT` can be `low`, `medium`, `high`, or `max`.

## Model Routing

The proxy lowercases the model name and matches by prefix:

| Model pattern | Provider | Examples |
|---|---|---|
| `deepseek*` | DeepSeek | `deepseek-v4-pro`, `deepseek-reasoner` |
| `kimi*` | Kimi | `Kimi-K2.6` |
| `minimax*` | MiniMax | `MiniMax-M2.7` |
| `claude*` | Azure Anthropic | `claude-sonnet-4-6` |
| `gpt-*` | Azure OpenAI | `gpt-5.5`, `gpt-5.5-mini` |
| `o` + digit | Azure OpenAI | `o3`, `o4-mini` |
| Azure aliases | Azure OpenAI | `gpt-general` |

`vscodeproxy/` prefix is stripped before routing. Matching is case-insensitive. Azure deployment names must match the real Azure deployment casing after routing.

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
