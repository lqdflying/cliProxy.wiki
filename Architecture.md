# Architecture

## How It Works

### Request / response flow

Single base URL **`/v1`**: each chat request carries a **`model`** (for example `claude-sonnet-4-6`). The proxy validates **`CURSORPROXY_API_KEY`**, maps the model name to the correct provider (DeepSeek / Kimi / MiniMax / Azure OpenAI / Azure Anthropic), strips the `cursorproxy/` prefix, merges cached provider-specific reasoning into assistant messages, **converts images to text descriptions** (for DeepSeek and MiniMax), and calls the upstream with **`DEEPSEEK_API_KEY` / `KIMI_API_KEY` / `MINIMAX_API_KEY` / `AZURE_FOUNDRY_API_KEY`** from the environment (never from Cursor).

```mermaid
flowchart TB
    subgraph turnN [Turn N]
        C1["Cursor"]
        Px["Proxy"]
        Prep["Validate proxy key route by model inject from KV convert images"]
        Up["Provider API"]
        KV[("KV Redis")]
        Vis["Vision API<br/>MiniMax VL-01"]
        C2["Cursor"]
    end

    C1 -->|"POST /v1 JSON model messages proxy auth"| Px
    Px --> Prep
    Prep -->|"images? → describe"| Vis
    Vis -->|"text descriptions"| Prep
    Prep -->|"HTTPS env upstream Bearer"| Up
    Up -->|"JSON or SSE with reasoning fields"| Px
    Px -->|"strip and cache by conversation hash"| KV
    Px -->|"content without reasoning"| C2

    subgraph turnN1 [Turn N+1]
        C3["Cursor"]
        Py["Proxy"]
        Up2["Provider API"]
    end

    C3 -->|"POST /v1 same pattern"| Py
    KV -->|"read merge into assistant messages"| Py
    Py -->|"HTTPS env upstream Bearer"| Up2
```

**Turn N:** Cursor sends the proxy secret and model. The proxy checks the client, resolves the host from the model string, injects prior-turn reasoning from KV when present, forwards with the server-side provider key, then strips the provider's reasoning field from the response and writes it to KV. For streaming responses, reasoning is also snapshotted during the stream so very fast follow-up requests can still recover it.

**Turn N+1:** The proxy reads KV and injects stored reasoning into the right assistant slots before calling the provider again. DeepSeek and Kimi use `reasoning_content`; MiniMax requests are sent with `reasoning_split: true` and use `reasoning_details`. If a follow-up arrives while the previous turn is still finishing, the proxy briefly retries cache reads before treating the reasoning as missing.

> MiniMax can embed thinking as `<think>` tags in `content` by default. The proxy forces split reasoning so thinking is returned as `reasoning_details`, hidden from Cursor, cached, and injected on the next turn. Images in MiniMax chat messages are converted to text descriptions just like DeepSeek.

### TLS / encryption flow

```mermaid
flowchart TB
    subgraph Outside["Outside Vercel"]
        C["Cursor"]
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
- Cursor sends only the **proxy** secret to your deployment; **upstream** keys are added inside the proxy and never go to the browser.

---

## Additional Notes

- Supports both streaming (`text/event-stream`) and non-streaming responses.
- `GET /v1/models` is served locally from `CURSORPROXY_MODELS`, returning IDs with a `cursorproxy/` prefix for client model discovery.
- Caches provider-specific reasoning even when the stream ends without an explicit `[DONE]` frame.
- **Vision descriptions are cached by image hash** in KV (24h TTL) — pasting the same screenshot twice only calls the vision API once.
- Built on the [Vercel Edge Runtime](https://vercel.com/docs/functions/edge-functions) — no cold-start penalty (Vercel deployment).
- On **EdgeOne Pages**, edge functions run on 3200+ global edge nodes via EdgeOne's distributed infrastructure, with built-in KV storage at the edge.
- **Legacy URL prefixes** (`/deepseek/v1`, `/kimi/v1`, `/minimax/v1`) still work if you prefer a fixed provider per base URL; they do **not** bypass `CURSORPROXY_API_KEY` when it is configured.
- **Reasoning cache scope** is per `CURSORPROXY_API_KEY` client secret when that env var is set; otherwise all clients share the `anon` cache bucket (fine for solo local dev only).

## Files

```
api/proxy.js                    Core proxy logic (shared by all deployments)
api/vision.js                   Image-to-text bridge (MiniMax VL-01 / OpenAI)
api/kv.js                       KV abstraction (Redis / Upstash / EdgeOne Pages KV)
server.js                       Node.js HTTP adapter (Docker / self-hosted)
Dockerfile                      Docker image definition
.github/workflows/docker.yml    CI — build & push to DockerHub on every commit
vercel.json                     Vercel path rewrites
edge-functions/                 EdgeOne Pages edge functions (file-based routing)
  _shared/proxy.js              Shared setup utility (process.env shim, URL rewriting)
  v1/[[default]].js             Unified /v1/* handler (model-based routing)
  deepseek/v1/[[default]].js    Legacy /deepseek/v1/* handler
  kimi/v1/[[default]].js        Legacy /kimi/v1/* handler
  minimax/v1/[[default]].js     Legacy /minimax/v1/* handler
package.json                    Package descriptor
```

## License

MIT
