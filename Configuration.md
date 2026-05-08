# Configuration

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `CURSORPROXY_API_KEY` | **Recommended** (required for production) | Secret the client sends as `Authorization: Bearer …` or `x-api-key`. If unset, the proxy does **not** authenticate clients (local dev only). |
| `CURSORPROXY_MODELS` | No | Comma- or newline-separated **bare model IDs** (no prefix). `GET /v1/models` returns them as `cursorproxy/<id>` for client discovery. Duplicates are removed. |
| `DEEPSEEK_API_KEY` | Yes, when routing to DeepSeek | Upstream DeepSeek API key (server-side only) |
| `DEEPSEEK_REASONING_EFFORT` | No | DeepSeek thinking effort. Default: `high`. Also accepts `max`. |
| `KIMI_API_KEY` | Yes, when routing to Kimi | Upstream Kimi API key |
| `MINIMAX_API_KEY` | Yes, when routing to MiniMax | Upstream MiniMax API key |
| `AZURE_FOUNDRY_API_KEY` | Yes, when routing to Azure Foundry | Upstream Azure Foundry API key (used as `api-key` for OpenAI, `x-api-key` for Anthropic) |
| `AZURE_FOUNDRY_RESOURCE` | Yes, when routing to Azure Foundry | Azure Foundry resource name (e.g. `cloudops-llm-us2-api`) |
| `AZURE_OPENAI_API_VERSION` | No | Azure OpenAI Responses API version (YYYY-MM-DD format). Default: `2025-04-01-preview`. |
| `AZURE_OPENAI_ENDPOINT` | No | Override Azure OpenAI base URL. Default: `https://{resource}.cognitiveservices.azure.com`. |
| `AZURE_ANTHROPIC_ENDPOINT` | No | Override Azure Anthropic base URL. Default: `https://{resource}.services.ai.azure.com`. |
| `AZURE_OPENAI_REASONING_EFFORT` | No | Force `reasoning.effort` for Azure OpenAI reasoning models: `none`, `minimal`, `low`, `medium`, `high`, `xhigh` (model support varies) |
| `AZURE_ANTHROPIC_THINKING` | No | Default Claude thinking mode when request omits it: `adaptive` or `disabled` |
| `AZURE_ANTHROPIC_EFFORT` | No | Default Claude `output_config.effort` when request omits it: `low`, `medium`, `high`, or `max` |
| `REDIS_URL` | Docker: recommended | Local Redis URL e.g. `redis://redis:6379` — takes priority over Upstash |
| `KV_URL` | Vercel: **Yes** | Upstash Redis REST URL |
| `KV_TOKEN` | Vercel: **Yes** | Upstash Redis read-write token |
| `EDGEONE_KV_BINDING` | EdgeOne: no | KV namespace binding variable name in EdgeOne Pages edge functions. Default: `cursorproxy_kv`. |
| `UPSTREAM_DEEPSEEK` | No | Override DeepSeek upstream base URL. Default: `https://api.deepseek.com`. |
| `UPSTREAM_KIMI` | No | Override Kimi upstream base URL. Default: `https://api.moonshot.ai`. |
| `UPSTREAM_MINIMAX` | No | Override MiniMax upstream base URL. Default: `https://api.minimax.io`. |
| `VISION_API_PROVIDER` | No | Vision backend: `minimax_vl` (uses `MINIMAX_API_KEY`) or `openai` (requires `VISION_API_KEY`). Default: `minimax_vl`. |
| `VISION_API_URL` | No | Override vision API endpoint. Default: `https://api.minimax.io/v1/coding_plan/vlm`. |
| `VISION_MODEL` | No | Vision model name. Default: `MiniMax-VL-01` (or `gpt-4o-mini` for OpenAI). |
| `VISION_API_KEY` | Only if `VISION_API_PROVIDER=openai` | OpenAI API key for vision (not needed for MiniMax VL-01) |
| `VISION_TIMEOUT_MS` | No | Per-image vision API call timeout (ms). Default: `15000`. On Vercel the function is killed at ~25 s if no initial response is sent, so a stuck vision call would block the whole request. Failed images become a placeholder; siblings still succeed. Set to `0` to disable (recommended only on Docker). |
| `VISION_CONCURRENCY` | No | Maximum parallel vision API calls per request. Default: `2`. Lower if the vision endpoint rate-limits on bursts; raise if your quota allows. |
| `DEBUG` | No | Set to `"true"` to enable verbose logs. Default: `false`. |
| `PORT` | No | HTTP port (Docker only). Default: `3000`. |
| `KV_TTL_SECONDS` | No | Default TTL (seconds) for cached reasoning + vision results. Default: `7200`. |
| `KV_RETRY_DELAYS_MS` | No | Comma-separated retry waits (ms) when fetching cached reasoning on the next turn. Total = sum. Default: `40,120,240,400`. Tune up if your KV has cold-start latency. |
| `UPSTREAM_CONNECT_TIMEOUT_MS` | No | Connect-phase fetch timeout (ms) for upstream providers. Default: `15000`. Cleared once headers arrive — does **not** abort streaming bodies. Set to `0` to disable. Applies on both Vercel and Docker. |
| `STREAM_TIMEOUT_SECONDS` | No | Wall-clock cap on a streaming response. Default: `280` (Vercel) / `0` (Docker). `0` disables. |
| `PRESTREAM_BUDGET_MS` | No | **Vercel only.** If reasoning-injection + vision conversion take longer than this, return a clean `504 prestream_timeout` instead of being killed by the platform at ~25 s. Default: `22000`. Ignored on Docker. |
| `SHUTDOWN_GRACE_MS` | No | Docker only. After `SIGTERM`/`SIGINT`, drain in-flight requests up to this many ms before forcing exit. Default: `25000`. |

> [!IMPORTANT]
> `VISION_API_KEY` is **only required when using OpenAI Vision**. If you use the default `minimax_vl` provider, the proxy automatically reuses your `MINIMAX_API_KEY` — no extra key needed.

> [!WARNING]
> If **none** of `REDIS_URL`, `KV_URL`+`KV_TOKEN`, or an EdgeOne Pages KV binding are set, the proxy still runs but **all KV-backed features are disabled**:
>
> - Multi-turn reasoning will fail on DeepSeek / Kimi / split-reasoning MiniMax (provider returns 400 demanding `reasoning_content`).
> - Azure OpenAI `previous_response_id` chaining falls back to stateless mode (every turn resends the full conversation; reasoning-token costs go up substantially).
> - Claude adaptive thinking is regenerated from scratch every turn.
> - Vision descriptions are recomputed on every paste of the same screenshot.
>
> Configure at least one KV backend for any production-like usage.

---

## Generating `CURSORPROXY_API_KEY`

Use any long random string (treat it like a password). On Linux or macOS with OpenSSL:

```bash
openssl rand -hex 32
```

Copy the output into your deployment env and into Cursor (no spaces or newlines). Alternative:

```bash
openssl rand -base64 32 | tr -d '\n'
```

---

## Routing

For the unified base URL `https://<host>/v1`, the upstream provider is chosen from the JSON `model` field by bare name pattern (`deepseek…`, `kimi…`, `minimax…` / `MiniMax…`, `claude…`, `gpt-…`, case-insensitive). A `cursorproxy/` prefix (or legacy `azure/`) is automatically stripped before forwarding. Requests without a model default to **DeepSeek** unless you append `?provider=kimi`, `?provider=minimax`, `?provider=azureopenai`, or `?provider=azureanthropic`.

`claude*` models (e.g. `claude-sonnet-4-6`) route to the **Azure Anthropic** endpoint. `gpt-*` and `o*` models (e.g. `gpt-5.5`, `o4-mini`) route to the **Azure OpenAI** endpoint. The `cursorproxy/` prefix is stripped before forwarding — Azure expects only the bare deployment name. For backward compatibility, legacy `azure/` prefixed IDs are also accepted.

`GET /v1/models` is handled locally by the proxy and returns an OpenAI-compatible model list from `CURSORPROXY_MODELS`. If `CURSORPROXY_MODELS` is unset or empty, the endpoint returns an empty list. The endpoint follows the same `CURSORPROXY_API_KEY` authentication as chat requests.

Example:

```bash
CURSORPROXY_MODELS=deepseek-v4-pro,kimi-k2.6,MiniMax-M2.7,claude-sonnet-4-6,gpt-5.5
```

## Configure Cursor (or any OpenAI-compatible client)

Use **one** OpenAI-compatible base URL. Cursor sends **`CURSORPROXY_API_KEY`** (never the upstream provider keys). The proxy picks the upstream from the **model** name and adds the correct provider `Authorization` header server-side.

| Mode | Base URL | How provider is chosen |
|---|---|---|
| **Unified (recommended)** | `https://<your-host>/v1` | From `model`: `deepseek*`, `kimi*`, `minimax*` / `MiniMax*`, `claude*`, `gpt-*`, `o*` |
| **Legacy path override** | `https://<your-host>/deepseek/v1`, `/kimi/v1`, `/minimax/v1`, `/azure-openai/v1`, `/azure-anthropic/v1` | Upstream provider is fixed by the path segment only. **Authentication is unchanged:** if `CURSORPROXY_API_KEY` is set, Cursor must still send it on every request (legacy URLs do **not** skip the proxy key). |

When `CURSORPROXY_API_KEY` is unset (local dev only), no client secret is required for any path, unified or legacy.

### Example models (unified URL)

| Provider | Example `model` values |
|---|---|
| DeepSeek | **`deepseek-v4-pro`**, **`deepseek-v4-flash`** ([official V4 IDs](https://api-docs.deepseek.com/news/news260424)) |
| Kimi | `kimi-k2.6`, `kimi-k2-thinking` |
| MiniMax | `MiniMax-M2.7`, `MiniMax-M2.5` |
|| Azure Foundry (OpenAI) | `gpt-5.5`, `gpt-5.3-codex`, `o4-mini` (any `gpt-*` or `o*` model) |
|| Azure Foundry (Claude) | `claude-sonnet-4-6`, `claude-opus-4-7`, `claude-haiku-4-5` |

In Cursor → **Settings → Models → Add Custom Model**:

| Field | Value |
|---|---|
| Base URL | `https://<your-host>/v1` |
| API Key | Your **`CURSORPROXY_API_KEY`** value |
| Model | e.g. **`deepseek-v4-pro`** or `kimi-k2.6` |

**Auth:** Send the proxy secret as `Authorization: Bearer <CURSORPROXY_API_KEY>` (Cursor's default) or as the `x-api-key` header.

---

## Azure OpenAI Plan Mode Limitation

> [!IMPORTANT]
> **Azure OpenAI Plan Mode is unsupported / limited.** Azure OpenAI models (`gpt-*` and `o*`) use the Azure OpenAI Responses API behind Azure AI Foundry content filters. Cursor **Agent Mode** works through this path, but Cursor **Plan Mode** is consistently blocked by Foundry content filtering before useful output is generated. This is an Azure decision, not a proxy routing, auth, JSON-shape, or tool-schema bug.

The common log signature when this happens is:

```text
AZURE_RESPONSE_INCOMPLETE status: incomplete error: (none) incomplete: content_filter
AZURE_STREAM_SUMMARY reason: response.incomplete content: 49 refusal: 0
```

Azure accepted the request and returned HTTP 200, but the Azure content filter terminated the response.

**Known behavior:**

- Azure OpenAI **Agent Mode** works normally.
- Azure OpenAI **Plan Mode** is unsupported/limited and may fail consistently.
- Azure Anthropic / **Claude** models can be used for Cursor Plan Mode.
- The proxy skips caching incomplete Azure OpenAI response IDs, so a blocked Plan Mode response is never reused through `previous_response_id` on a subsequent Agent Mode turn.

> [!CAUTION]
> If you want to experiment with relaxed content filtering anyway: create a custom Azure AI Foundry content filter, attach it to the specific Azure OpenAI deployment, use the least-blocking harm-category settings your tenant allows, and (if permitted) set Prompt Shields for jailbreak attacks to annotate-only. Test in a fresh Cursor Plan Mode conversation. **Even with a relaxed policy, Azure can still return `content_filter`** — your tenant's hard-coded baseline policy may override deployment-level settings.
