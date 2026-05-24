# Architecture

## How It Works

### Request / response flow

Single base URL **`/v1`**: Chat clients call `/v1/chat/completions`, and Codex CLI calls `/v1/responses`. Each request carries a **`model`** (for example `claude-sonnet-4-6`). The proxy validates **`CLIPROXY_API_KEY`**, maps the model name to the correct provider (DeepSeek / Kimi / MiniMax / Azure OpenAI / Azure Anthropic), strips the `cliproxy/` prefix, merges cached provider-specific reasoning into assistant messages when needed, **converts images to text descriptions** for text-only providers, and calls the upstream with **`DEEPSEEK_API_KEY` / `KIMI_API_KEY` / `MINIMAX_API_KEY` / `AZURE_FOUNDRY_API_KEY`** from the environment.

```mermaid
flowchart TB
    subgraph turnN [Turn N]
        C1["Client"]
        Px["Proxy"]
        Prep["Validate proxy key route by model inject from KV convert images"]
        Up["Provider API"]
        KV[("KV cache")]
        Vis["Vision API<br/>MiniMax VL-01"]
        C2["Client"]
    end

    C1 -->|"POST /v1/chat/completions or /v1/responses"| Px
    Px --> Prep
    Prep -->|"images? → describe"| Vis
    Vis -->|"text descriptions"| Prep
    Prep -->|"HTTPS env upstream Bearer"| Up
    Up -->|"JSON or SSE"| Px
    Px -->|"cache reasoning / response state"| KV
    Px -->|"same public API shape requested"| C2

    subgraph turnN1 [Turn N+1]
        C3["Client"]
        Py["Proxy"]
        Up2["Provider API"]
    end

    C3 -->|"follow-up request"| Py
    KV -->|"read reasoning / response state"| Py
    Py -->|"HTTPS env upstream Bearer"| Up2
```

**Turn N:** The client sends the proxy secret and model. The proxy checks the client, resolves the provider from the model string, injects prior-turn reasoning from KV when present, forwards with the server-side provider key, then preserves the public response shape the client requested. For streaming responses, reasoning is snapshotted during the stream so very fast follow-up requests can still recover it.

**Turn N+1:** The proxy reads KV and injects stored reasoning into the right assistant slots before calling the provider again. DeepSeek and Kimi use `reasoning_content`; MiniMax requests are sent with `reasoning_split: true` and use `reasoning_details`. If a follow-up arrives while the previous turn is still finishing, the proxy briefly retries cache reads before treating the reasoning as missing.

> [!NOTE]
> MiniMax can embed thinking as `<think>` tags in `content` by default. The proxy forces split reasoning so thinking is returned as `reasoning_details`, hidden from the client, cached, and injected on the next turn. Images in MiniMax chat messages are converted to text descriptions just like DeepSeek.

### Azure-specific bridges

**Azure OpenAI — `previous_response_id` chaining:** Azure OpenAI Responses API supports server-side conversation state. After every successful turn the proxy saves the response ID to KV under `azresp:conv:<hash>`; on the next turn it sends only new input items plus `previous_response_id`, and Azure replays prior reasoning server-side. This avoids resending the full conversation history (and re-paying for reasoning tokens) on every turn.

**Responses bridge state:** When `/v1/responses` targets DeepSeek, Kimi, MiniMax, or Azure Anthropic, cliProxy converts the request to the provider's Chat-style shape. If the request is stored, it saves the reconstructed conversation under `respstate:<api-key-scope>:<response-id>` so later `previous_response_id` requests can be rebuilt before forwarding upstream.

> [!NOTE]
> Reasoning bridge re-injection is **skipped** for Azure providers — Azure Anthropic rejects `reasoning_content` ("Extra inputs are not permitted") and Azure OpenAI preserves reasoning server-side via response chaining instead.

**Azure Anthropic — Claude adaptive-thinking cache:** When `thinking: { type: "adaptive" }` is set, Claude returns multi-block content arrays containing `thinking` / `redacted_thinking` blocks. The proxy extracts and caches these blocks under `claude_thinking:asst:<hash>` (separate hash function with typed-canonical content normalization, since clients may mutate message content format between turns) and re-injects them into prior assistant messages on the next turn. Without this, Claude re-reasons from scratch every turn, doubling token cost.

**Format adapters:** cliProxy preserves the public API shape the client requested.
- `/v1/chat/completions`: Azure OpenAI is called through upstream Responses and mapped back to Chat Completions; Azure Anthropic is called through Messages and mapped back to Chat Completions.
- `/v1/responses`: Azure OpenAI uses native upstream Responses; DeepSeek, Kimi, MiniMax, and Azure Anthropic are bridged internally and mapped back to Responses JSON/SSE.
- Function and custom Responses tools are converted to Chat Completions tools for bridged providers. Built-in tools without a Chat Completions equivalent are skipped, and malformed historical tool-call turns are repaired before forwarding upstream.
- Tool execution is owned by the client. Responses API clients such as Codex must execute MCP, shell, web, approval, and other built-in tools locally and return tool results; cliProxy only translates the protocol subset that the upstream provider can represent.

### TLS / encryption flow

```mermaid
flowchart TB
    subgraph Outside["Outside Vercel"]
        C["Client"]
        D["Provider"]
    end

    subgraph Inside["Inside Vercel"]
        VT["TLS Terminate<br/>decrypt HTTPS → plaintext"]
        P["api/proxy.js<br/>reads & modifies JSON"]
        VE["TLS Encrypt<br/>plaintext → HTTPS"]
    end

    C -->|"HTTPS<br/>encrypted"| VT
    VT -->|"plaintext JSON<br/>proxy Authorization"| P
    P -->|"plaintext JSON<br/>provider Authorization + modified body"| VE
    VE -->|"HTTPS<br/>encrypted"| D
```

- **Two independent TLS connections** — no plaintext ever travels the public internet.
- Vercel's edge infrastructure handles TLS termination (decrypt) and re-encryption (encrypt) around the Edge Function.
- The proxy sees the request/response body in plaintext **only inside Vercel's sandbox** (required to modify the JSON).
- The client sends only the **proxy** secret to your deployment; **upstream** keys are added inside the proxy and never go to the browser.

---

## Additional Notes

- Supports both streaming (`text/event-stream`) and non-streaming responses.
- `GET /v1/models` is served locally from `CLIPROXY_MODELS`, returning bare IDs plus `cliproxy/` IDs for client model discovery.
- **Azure OpenAI alias `cliproxy/gpt-general`** resolves to a real Azure deployment chosen via `AZURE_OPENAI_GENERAL_ALIAS_TARGET` so operators can retarget without touching every client's settings. The alias is invisible upstream (request body uses the resolved deployment) but preserved in every response chunk's `model` field. `AZURE_OPENAI_GENERAL_REASONING_EFFORT` overrides the global reasoning effort only for alias requests. See [Configuration → Azure OpenAI alias](Configuration#azure-openai-alias-cliproxygpt-general).
- Caches provider-specific reasoning even when the stream ends without an explicit `[DONE]` frame.
- **Vision descriptions are cached by image hash** in KV (default TTL: 2 h, controlled by `KV_TTL_SECONDS`) — pasting the same screenshot twice only calls the vision API once.
- Built on the [Vercel Edge Runtime](https://vercel.com/docs/functions/edge-functions) for Vercel deployment.
- On **EdgeOne Pages**, Cloud Functions under `cloud-functions/` route through the same shared proxy handler, with built-in KV storage available.
- **Legacy URL prefixes** (`/deepseek/v1`, `/kimi/v1`, `/minimax/v1`) still work if you prefer a fixed provider per base URL; they do **not** bypass `CLIPROXY_API_KEY` when it is configured.
- **Reasoning cache scope** is per `CLIPROXY_API_KEY` client secret when that env var is set; otherwise all clients share the `anon` cache bucket (fine for solo local dev only).

## Files

```
api/proxy.js                    Main handler — auth, routing, sanitizer orchestration,
                                reasoning + thinking injection, vision bridge,
                                upstream fetch, non-stream + streaming SSE pipeline
api/auth.js                     checkProxyAuth, extractProxySecret, jsonErrorResponse
api/models.js                   Model ID parsing, provider routing, /v1/models discovery
api/cache.js                    Hashing helpers — conversationHash (raw),
                                normalizedConversationHash (typed canonical for
                                Claude thinking), sha256ImageHash, cacheScopeUserId
api/reasoning.js                Reasoning bridge + Claude thinking injection orchestrator
api/azure-openai.js             Azure OpenAI Responses API — body sanitizer,
                                tool format normalizer, response/SSE mappers
api/azure-anthropic.js          Azure Anthropic Messages API — body sanitizer,
                                input remap, content-type fix, response/SSE mappers
api/responses-bridge.js        Responses-to-Chat request bridge and Chat-to-Responses
                                JSON/SSE mapper for Chat-only providers
api/vision-bridge.js            convertImagesToText — flatten image_url parts,
                                bounded-concurrency vision calls, KV caching
api/vision.js                   Upstream vision HTTP call (MiniMax VL-01 / OpenAI)
api/kv.js                       KV abstraction (Redis / Upstash / EdgeOne Pages KV)
api/edgeone.js                  EdgeOne compatibility helpers (env shim,
                                KV binding registration, URL rewriting)
api/logger.js                   createLogger(tag) factory — single source of truth
                                for DEBUG gating in extracted modules
server.js                       Node.js HTTP adapter (Docker / self-hosted)
                                — only place ioredis is imported
Dockerfile                      Docker image definition
vercel.json                     Vercel path rewrites
cloud-functions/                EdgeOne Pages Cloud Functions
  _shared/proxy.js              Shared Cloud Function wrapper around api/proxy.js
  v1/[[default]].js             Unified /v1/* handler (model-based routing)
  v0/[[default]].js             Legacy /v0/* handler
  deepseek/v1/[[default]].js    Legacy /deepseek/v1/* handler
  kimi/v1/[[default]].js        Legacy /kimi/v1/* handler
  minimax/v1/[[default]].js     Legacy /minimax/v1/* handler
  azure-openai/v1/[[default]].js     Legacy /azure-openai/v1/* handler
  azure-anthropic/v1/[[default]].js  Legacy /azure-anthropic/v1/* handler
package.json                    Package descriptor
```

> [!IMPORTANT]
> Every `api/*.js` file must stay Vercel Edge-safe: no `node:*` imports, no `ioredis`, no Buffer-only APIs. Use `TextEncoder` / `TextDecoder` / `crypto.subtle` / `Request` / `Response`. Only `server.js` (Docker-only) is allowed to import Node-specific modules.

## License

MIT
