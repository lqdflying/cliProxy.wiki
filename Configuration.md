# Configuration

## Environment Variables

Most deployments only need the basic variables below. Set the provider keys only for the upstreams you plan to use.

### Basic Recommended Variables

| Variable | When to set | Description |
|---|---|---|
| `CLIPROXY_API_KEY` | **Recommended** (required for production) | Secret the client sends as `Authorization: Bearer …` or `x-api-key`. If unset, the proxy does **not** authenticate clients (local dev only). |
| `CLIPROXY_MODELS` | Optional | Comma- or newline-separated model IDs. `GET /v1/models` returns each as a bare ID plus `cliproxy/<id>` for client discovery. Duplicates are removed. |
| `DEEPSEEK_API_KEY` | Yes, when routing to DeepSeek | Upstream DeepSeek API key (server-side only) |
| `KIMI_API_KEY` | Yes, when routing to Kimi | Upstream Kimi API key. For Azure Foundry Kimi routed through the `kimi` provider, set this to the Azure Foundry key |
| `MINIMAX_API_KEY` | Yes, when routing to MiniMax | Upstream MiniMax API key |
| `AZURE_FOUNDRY_API_KEY` | Yes, when routing to Azure Foundry | Upstream Azure Foundry API key (used as `api-key` for OpenAI, `x-api-key` for Anthropic) |
| `AZURE_FOUNDRY_RESOURCE` | Yes, when routing to Azure Foundry | Azure Foundry resource name (e.g. `your-foundry-resource`) |
| `AZURE_OPENAI_GENERAL_ALIAS_TARGET` | Required when clients use the alias | Real Azure OpenAI deployment that the public alias `cliproxy/gpt-general` resolves to (e.g. `gpt-5.5-mini`). When unset and a client requests `gpt-general`, the proxy returns `503 azure_alias_unconfigured`. |
| `REDIS_URL` | Docker: recommended | Local Redis URL e.g. `redis://redis:6379` — takes priority over Upstash |
| `KV_URL` | Vercel: recommended | Upstash Redis REST URL |
| `KV_TOKEN` | Vercel: recommended | Upstash Redis read-write token |
| `EDGEONE_KV_BINDING` | EdgeOne optional | KV namespace binding variable name in EdgeOne Pages Cloud Functions. Default: `cliproxy_kv`. |

### Advanced / Extra Variables

Use these for endpoint overrides, model tuning, vision behavior, runtime limits, and diagnostics.

| Variable | When to set | Description |
|---|---|---|
| `DEEPSEEK_REASONING_EFFORT` | Optional | DeepSeek thinking effort. Default: `high`. Also accepts `max`. |
| `AZURE_OPENAI_API_VERSION` | Optional | Azure OpenAI Responses API version (YYYY-MM-DD format). Default: `2025-04-01-preview`. |
| `AZURE_OPENAI_ENDPOINT` | Optional | Override Azure OpenAI base URL. Default: `https://{resource}.cognitiveservices.azure.com`. |
| `AZURE_ANTHROPIC_ENDPOINT` | Optional | Override Azure Anthropic base URL. Default: `https://{resource}.services.ai.azure.com`. |
| `AZURE_OPENAI_REASONING_EFFORT` | Optional | Force `reasoning.effort` for Azure OpenAI reasoning models: `none`, `minimal`, `low`, `medium`, `high`, `xhigh` (model support varies) |
| `AZURE_OPENAI_GENERAL_REASONING_EFFORT` | Optional | Alias-only override of `reasoning.effort` for `cliproxy/gpt-general`. Precedence: alias env > `AZURE_OPENAI_REASONING_EFFORT` > client value. Same allowed values as `AZURE_OPENAI_REASONING_EFFORT`. |
| `AZURE_ANTHROPIC_THINKING` | Optional | Default Claude thinking mode when request omits it: `adaptive` or `disabled` |
| `AZURE_ANTHROPIC_EFFORT` | Optional | Default Claude `output_config.effort` when request omits it: `low`, `medium`, `high`, or `max` |
| `UPSTREAM_DEEPSEEK` | Optional | Override DeepSeek upstream base URL. Default: `https://api.deepseek.com`. |
| `UPSTREAM_KIMI` | Optional | Override Kimi upstream base URL. Default: `https://api.moonshot.ai`. For current-code Azure Foundry Kimi, set `https://<resource>.services.ai.azure.com/openai` (without trailing `/v1/`) because the proxy appends `/v1/<path>` itself. |
| `UPSTREAM_MINIMAX` | Optional | Override MiniMax upstream base URL. Default: `https://api.minimax.io`. |
| `VISION_API_PROVIDER` | Optional | Vision backend: `minimax_vl` (uses `MINIMAX_API_KEY`) or `openai` (requires `VISION_API_KEY`). Default: `minimax_vl`. |
| `VISION_API_URL` | Optional | Override vision API endpoint. Default: `https://api.minimax.io/v1/coding_plan/vlm`. |
| `VISION_MODEL` | Optional | Vision model name. Default: `MiniMax-VL-01` (or `gpt-4o-mini` for OpenAI). |
| `VISION_API_KEY` | Only if `VISION_API_PROVIDER=openai` | OpenAI API key for vision (not needed for MiniMax VL-01) |
| `VISION_TIMEOUT_MS` | Optional | Per-image vision API call timeout (ms). Default: `15000`. On Vercel the function is killed at ~25 s if no initial response is sent, so a stuck vision call would block the whole request. Failed images become a placeholder; siblings still succeed. Set to `0` to disable (recommended only on Docker). |
| `VISION_CONCURRENCY` | Optional | Maximum parallel vision API calls per request. Default: `2`. Lower if the vision endpoint rate-limits on bursts; raise if your quota allows. |
| `VISION_ALLOW_REMOTE_URLS` | Optional | Default `false`. When false, only `data:` image URIs are sent to the vision backend. Set to `true` only if clients send remote `http(s)` image URLs and you accept the SSRF caveats in the vision docs. |
| `DEBUG` | Optional | Set to `"true"` to enable verbose logs. Default: `false`. |
| `PORT` | Docker only | HTTP port. Default: `3000`. |
| `KV_TTL_SECONDS` | Optional | Default TTL (seconds) for cached reasoning + vision results. Default: `7200`. |
| `KV_RETRY_DELAYS_MS` | Optional | Comma-separated retry waits (ms) when fetching cached reasoning on the next turn. Total = sum. Default: `40,120,240,400`. Tune up if your KV has cold-start latency. |
| `UPSTREAM_CONNECT_TIMEOUT_MS` | Optional | Connect-phase fetch timeout (ms) for upstream providers. Default: `15000`. Cleared once headers arrive — does **not** abort streaming bodies. Set to `0` to disable. Applies on both Vercel and Docker. |
| `STREAM_TIMEOUT_SECONDS` | Optional | Wall-clock cap on a streaming response. Default: `280` (Vercel) / `110` (EdgeOne Cloud Functions) / `0` (Docker). `0` disables; avoid disabling on EdgeOne unless the platform limit is raised. |
| `PRESTREAM_BUDGET_MS` | Vercel only | If reasoning-injection + vision conversion take longer than this, return a clean `504 prestream_timeout` instead of being killed by the platform at ~25 s. Default: `22000`. Ignored on Docker. |
| `TRUST_PROXY` | Docker optional | Default `false`. Set `true` only behind a reverse proxy you control so `X-Forwarded-Proto` / `X-Forwarded-Host` are honored. |
| `MAX_BODY_BYTES` | Docker optional | Request body size cap in bytes. Default: `26214400` (25 MiB). Oversized requests return `413 payload_too_large`. |
| `OVERSIZE_DRAIN_MS` | Docker optional | After a `413`, how long to drain the body before destroying the socket. Default: `2000`; set `0` to destroy immediately. |
| `SHUTDOWN_GRACE_MS` | Docker optional | After `SIGTERM`/`SIGINT`, drain in-flight requests up to this many ms before forcing exit. Default: `25000`. |

> [!IMPORTANT]
> `VISION_API_KEY` is **only required when using OpenAI Vision**. If you use the default `minimax_vl` provider, the proxy automatically reuses your `MINIMAX_API_KEY` — no extra key needed.

> [!WARNING]
> If **none** of `REDIS_URL`, `KV_URL`+`KV_TOKEN`, or an EdgeOne Pages KV binding are set, the proxy still runs but **all KV-backed features are disabled**:
>
> - Multi-turn reasoning will fail on DeepSeek / Kimi / split-reasoning MiniMax (provider returns 400 demanding `reasoning_content`).
> - Azure OpenAI `previous_response_id` chaining falls back to stateless mode (every turn resends the full conversation; reasoning-token costs go up substantially).
> - Responses-to-Chat `previous_response_id` chaining for DeepSeek, Kimi, MiniMax, and Azure Anthropic cannot recover earlier turns.
> - Claude adaptive thinking is regenerated from scratch every turn.
> - Vision descriptions are recomputed on every paste of the same screenshot.
>
> Configure at least one KV backend for any production-like usage.

---

## Generating `CLIPROXY_API_KEY`

Use any long random string (treat it like a password). On Linux or macOS with OpenSSL:

```bash
openssl rand -hex 32
```

Copy the output into your deployment env and into your client's API key field (no spaces or newlines). Alternative:

```bash
openssl rand -base64 32 | tr -d '\n'
```

---

## Routing

For the unified base URL `https://<host>/v1`, the upstream provider is chosen from the JSON `model` field by bare name pattern (case-insensitive after lowercasing). A `cliproxy/` prefix (or legacy `azure/`) is automatically stripped before forwarding. Requests without a model default to **DeepSeek** unless you append `?provider=kimi`, `?provider=minimax`, `?provider=azureopenai`, or `?provider=azureanthropic`.

The proxy lowercases the model name and matches by prefix:

| Model pattern | Provider | Examples |
|---|---|---|
| `deepseek*` | DeepSeek | `deepseek-v4-pro`, `deepseek-reasoner` |
| `kimi*` | Kimi | `kimi-k2.6` |
| `minimax*` | MiniMax | `MiniMax-M2.7` |
| `claude*` | Azure Anthropic | `claude-sonnet-4-6` |
| `gpt-*` | Azure OpenAI | `gpt-5.5`, `gpt-5.5-mini` |
| `o` + digit | Azure OpenAI | `o3`, `o4-mini` |
| Azure aliases | Azure OpenAI | `gpt-general` |

`GET /v1/models` is handled locally by the proxy and returns an OpenAI-compatible model list from `CLIPROXY_MODELS`. If `CLIPROXY_MODELS` is unset or empty, the endpoint returns an empty list. The endpoint follows the same `CLIPROXY_API_KEY` authentication as chat requests.

Example:

```bash
CLIPROXY_MODELS=deepseek-v4-pro,kimi-k2.6,MiniMax-M2.7,claude-sonnet-4-6,gpt-5.5,gpt-general
```

Legacy `VSCODEPROXY_API_KEY`, `VSCODEPROXY_MODELS`, and `vscodeproxy/<model>` are accepted for migration. New deployments should use `CLIPROXY_*` and `cliproxy/<model>`.

### Azure Foundry Kimi endpoint reminder

Azure Foundry's official Kimi sample shows the OpenAI-compatible base URL as
`https://<resource>.services.ai.azure.com/openai/v1/`. With the current generic
Kimi provider code, `UPSTREAM_KIMI` is treated as the base before the proxy adds
`/v1/chat/completions`, so configure it without the final `/v1/`:

```env
UPSTREAM_KIMI=https://<resource>.services.ai.azure.com/openai
KIMI_API_KEY=<your-azure-foundry-key>
CLIPROXY_MODELS=kimi-k2.6
```

Do **not** set `UPSTREAM_KIMI` to the full official `/openai/v1/` base unless the
proxy URL builder is changed; otherwise the upstream URL becomes
`/openai/v1/v1/chat/completions` (or `/openai/v1//v1/chat/completions`) and Azure
returns `404 Resource not found`. Use the exact Azure deployment name/case, such
as `kimi-k2.6`.

This URL setting avoids the duplicated `/v1` path. The proxy also isolates
outgoing headers for Azure Foundry Kimi, so EdgeOne/CDN/Cookie headers are not
forwarded upstream and the `Host` header is the Azure hostname. If you still see
HTTP `431`, redeploy the header-isolation fix and verify `UPSTREAM_REQUEST_DUMP`
shows only the minimal upstream headers.

### Azure OpenAI alias `cliproxy/gpt-general`

`cliproxy/gpt-general` is a fixed public alias that resolves to a real Azure OpenAI deployment chosen at runtime via `AZURE_OPENAI_GENERAL_ALIAS_TARGET`. Operators can retarget the alias (e.g. `gpt-5.5` → `gpt-5.5-mini`) with a single env-var change instead of asking every client to update their model setting.

How it works:

1. The client sends `model: "cliproxy/gpt-general"` (or bare `gpt-general`).
2. The proxy resolves the alias to whatever `AZURE_OPENAI_GENERAL_ALIAS_TARGET` points at, rewrites `parsedBody.model` to the resolved deployment, and forwards to Azure.
3. Every response chunk's `model` field is rewritten back to `cliproxy/gpt-general` so the client sees the alias it asked for. The resolved deployment name never leaks back.

`AZURE_OPENAI_GENERAL_REASONING_EFFORT`, when set, applies **only** to alias requests. Precedence (highest first), all gated on the resolved deployment being a reasoning model (`gpt-5.x`, `o<digit>`):

1. `AZURE_OPENAI_GENERAL_REASONING_EFFORT` — alias-specific.
2. `AZURE_OPENAI_REASONING_EFFORT` — global Azure OpenAI knob.
3. Whatever the client sent.

Add `gpt-general` to `CLIPROXY_MODELS` to expose it via `GET /v1/models`. `CLIPROXY_MODELS` is **discovery-only** — not an allowlist for routing, so the alias works as long as `AZURE_OPENAI_GENERAL_ALIAS_TARGET` is set, even if it's omitted from `CLIPROXY_MODELS`.

Diagnostics for verifying the alias path:

```text
[cliProxy:proxy] AZURE_ALIAS_RESOLVED  alias: gpt-general  target: <deployment>
[cliProxy:azure-openai] REASONING_EFFORT  effort: <value>  source: alias  alias: gpt-general
```

`source: alias` confirms the alias env won the precedence ladder. If you see `source: global` or `source: client`, the alias env was unset or set to a value outside the allowed list.

## Configure Codex CLI / Copilot CLI / OpenAI-Compatible Clients

Use **one** OpenAI-compatible base URL. The client sends **`CLIPROXY_API_KEY`** (never the upstream provider keys). The proxy picks the upstream from the **model** name and adds the correct provider `Authorization` header server-side.

See [[Client Setup|Client-Setup]] for full configuration samples.

| Mode | Base URL | How provider is chosen |
|---|---|---|
| **Unified (recommended)** | `https://<your-host>/v1` | From `model`: `deepseek*`, `kimi*`, `minimax*`, `claude*`, `gpt-*`, `o<digit>` |
| **Legacy path override** | `https://<your-host>/deepseek/v1`, `/kimi/v1`, `/minimax/v1`, `/azure-openai/v1`, `/azure-anthropic/v1` | Upstream provider is fixed by the path segment only. **Authentication is unchanged:** if `CLIPROXY_API_KEY` is set, the client must still send it on every request (legacy URLs do **not** skip the proxy key). |

When `CLIPROXY_API_KEY` is unset (local dev only), no client secret is required for any path, unified or legacy.

### Example models (unified URL)

| Provider | Example `model` values |
|---|---|
| DeepSeek | **`deepseek-v4-pro`**, **`deepseek-v4-flash`** ([official V4 IDs](https://api-docs.deepseek.com/news/news260424)) |
| Kimi | `kimi-k2.6`, `kimi-k2-thinking` |
| MiniMax | `MiniMax-M2.7`, `MiniMax-M2.5` |
| Azure Foundry (OpenAI) | `gpt-5.5`, `gpt-5.3-codex`, `o4-mini` (any `gpt-*` or `o<digit>` model), or the alias `gpt-general` |
| Azure Foundry (Claude) | `claude-sonnet-4-6`, `claude-opus-4-7`, `claude-haiku-4-5` |

**Auth:** Send the proxy secret as `Authorization: Bearer <CLIPROXY_API_KEY>` (default) or as the `x-api-key` header.

---

## Azure OpenAI Content Filter Diagnostics

If an Azure OpenAI request returns HTTP 200 but ends with no useful content, the Azure AI Foundry content filter likely terminated the response. The proxy logs this as:

```text
AZURE_RESPONSE_INCOMPLETE status: incomplete error: (none) incomplete: content_filter
AZURE_STREAM_SUMMARY reason: response.incomplete content: 49 refusal: 0
```

This is an Azure decision, not a proxy routing, auth, JSON-shape, or tool-schema bug.

> [!NOTE]
> The proxy does not cache incomplete Azure OpenAI response IDs, so a content-filter-blocked response is never reused through `previous_response_id` on a later turn.

If you hit this, try a relaxed custom Azure AI Foundry content filter attached to your specific deployment, use the least-blocking harm-category settings your tenant allows, and — if permitted — set Prompt Shields to annotate-only. Tenant-baseline policies can still override deployment-level settings.
