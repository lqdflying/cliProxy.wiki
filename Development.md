# Development

## Architecture Overview

- `api/proxy.js` — Vercel Edge Function (and shared logic for Docker). Must stay safe for the Edge Runtime: no Node.js built-ins, no `ioredis` imports.
- `api/kv.js` — KV abstraction supporting three backends. **Never import `ioredis` here.**
- `server.js` — Node.js HTTP adapter for Docker. Imports `ioredis` here only, then injects it via `setKvDriver()`.
- `vercel.json` — URL rewrites; every new provider route must have a matching entry here.
- `edge-functions/*/v1/[[default]].js` — EdgeOne Pages edge function route handlers. One file per provider path + unified `/v1` handler.
- `edge-functions/_shared/proxy.js` — Shared EdgeOne setup utility: `process.env` shim, KV binding registration, URL rewriting.

The codebase uses **ES modules** (`"type": "module"` in package.json). Always use `import`/`export`, never `require()`.

---

## Adding a New Upstream Provider

Follow this checklist exactly — all four locations must be updated together:

1. **`api/proxy.js` — `PROVIDERS` map**
   ```js
   newprovider: {
     url:  process.env.UPSTREAM_NEWPROVIDER || "https://api.newprovider.com",
     host: "api.newprovider.com",
   },
   ```

2. **`vercel.json` — rewrite rule**
   ```json
   { "source": "/newprovider/v1/:path*", "destination": "/api/proxy?provider=newprovider&path=:path*" }
   ```

3. **`server.js` — `ROUTES` array**
   ```js
   { pattern: /^\/newprovider\/v1\/(.+)$/, provider: "newprovider" },
   ```

4. **`README.md` / env table** — document `UPSTREAM_NEWPROVIDER` and the base URL override.

5. **`edge-functions/<provider>/v1/[[default]].js`** — create the EdgeOne Pages route handler for the new provider:
   ```js
   import { setupCompatibility, rewriteUrl } from "../../_shared/proxy.js";
   export async function onRequest(context) {
     setupCompatibility(context);
     const { default: handler } = await import("../../../api/proxy.js");
     const targetUrl = rewriteUrl(context.request, "newprovider");
     return handler(new Request(targetUrl, context.request));
   }
   ```

If a provider exposes reasoning outside `content`, add provider-aware cache, strip, and inject handling for that field. MiniMax uses `reasoning_split: true` with `reasoning_details`; DeepSeek and Kimi use `reasoning_content`.

---

## KV Caching Rules

- Cache key = `conv:<sha256(scope + ":" + JSON.stringify(messages[0..i-1]))>` where `scope = providerKey + ":" + apiKeyHash`.
- The `scope` prefix is **mandatory** — it prevents cross-provider and cross-user cache collisions.
- Default TTL is **7200 seconds (2 hours)**. Only change this if there is a clear product reason.
- `kvGet` / `kvSet` must never throw — both backends catch errors silently to keep the proxy non-blocking.
- `proxy.js` must **never** import `ioredis` directly; it must call only `kvGet`/`kvSet` from `kv.js`.

---

## Security Rules

- **No secrets in source code.** All API keys, tokens, and URLs are environment variables. Use `process.env.VAR_NAME`.
- **API keys are never logged.** Only a 16-character SHA-256 prefix of the Authorization header is used as a cache scope identifier (`apiKeyHash`).
- **Upstream `host` header** must always be overridden to the provider's actual hostname before forwarding. Never forward the client's `host` header to the upstream.
- **Strip hop-by-hop headers** before forwarding: `content-length`, `transfer-encoding`, `accept-encoding` are deleted and `accept-encoding: identity` is set explicitly.
- Do not add new environment variables that store raw API keys in vercel.json or any committed file.

---

## Deployment Notes

### Vercel (Edge, default)

Required env vars:
| Variable | Description |
|---|---|
| `KV_URL` | Upstash REST URL |
| `KV_TOKEN` | Upstash read-write token |
| `UPSTREAM_DEEPSEEK` | (optional) override DeepSeek base URL |
| `UPSTREAM_KIMI` | (optional) override Kimi base URL |
| `UPSTREAM_MINIMAX` | (optional) override MiniMax base URL |

- The 15-second `AbortController` timeout in `server.js` is **Vercel-only** — it is gated on `process.env.VERCEL`. Do not apply it unconditionally.
- `export const config = { runtime: "edge" }` in `proxy.js` is required for Vercel Edge deployment; do not remove it.

### Docker

- Pass `REDIS_URL=redis://redis:6379` to use local Redis. Upstash (`KV_URL` + `KV_TOKEN`) is also supported.
- The `ioredis` client is created in `server.js` and injected via `setKvDriver()`. This pattern must be preserved so `proxy.js` remains Edge-safe.
- Health check endpoint: `GET /health` → `200 ok`.

### EdgeOne Pages

EdgeOne Pages edge functions live in the `edge-functions/` directory with file-based routing. Each file exports an `onRequest(context)` handler.

- **KV variable binding:** defaults to `cursorproxy_kv` — override via `EDGEONE_KV_BINDING` env var. Create and bind the namespace in the EdgeOne console, then `edgeone pages deploy .`.
- **`edge-functions/_shared/proxy.js`** provides:
  - `setupCompatibility(context)` — shims `process.env` from `context.env` and registers the KV binding. Must be called before `api/proxy.js` is loaded (proxy.js reads `process.env` at module evaluation time).
  - `rewriteUrl(req, provider)` — rewrites incoming URLs to `/api/proxy?provider=X&path=Y` format.
- Each route handler in `edge-functions/*/v1/[[default]].js` imports the shared utility, calls `setupCompatibility`, then dynamically imports `api/proxy.js` to ensure `process.env` is available at import time.
- EdgeOne KV has no native TTL — `api/kv.js` wraps values as `{v: "<value>", e: <expiry_ms>}` and sanitizes keys by replacing `:` with `_` (EdgeOne KV only allows `[a-zA-Z0-9_]` in key names).
- No Dockerfile, `server.js`, or external Redis is needed for EdgeOne deployment.

---

## Code Style

- **ES modules only** — `import`/`export`, top-level `await` is allowed (Node 18+, Edge Runtime).
- **No external dependencies in `api/`** — keep the edge bundle minimal. New utilities belong in `api/` only if they have no Node-only imports.
- Async iteration (`for await`) over request body chunks is the established pattern in `server.js`; keep it consistent.
- Use `crypto.subtle.digest("SHA-256", …)` for hashing — it is available in both Edge Runtime and Node 18+. Do not add a crypto npm package.
- Log lines use the prefix `[cursorProxy]`; keep it consistent for easy `grep`.
- `DEBUG` mode (`process.env.DEBUG === "true"`) gates verbose `log()` calls. Do not add unconditional `console.log` statements to hot paths.