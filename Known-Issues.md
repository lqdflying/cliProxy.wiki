# Known Issues

Cursor-side bugs that affect cursorProxy users. These cannot be fixed in the
proxy — they require a fix from the Cursor team.

---

## Issue 1 — `gpt-general` Does Not Receive `apply_patch` Tools

**Status:** Open — requires Cursor fix  
**Cursor bug:** https://forum.cursor.com/t/gpt-5-5-byok-not-working/160004

### Summary

When using the `gpt-general` alias, Cursor never includes the `apply_patch`
(batch apply) tool in requests — even though the underlying deployment (e.g.
`gpt-5.5`) fully supports it. Cursor decides which tools to send based on the
**client-facing model name** before the request reaches the proxy.

### Root Cause

Cursor matches the model name against an internal pattern to decide which tools
to include:

```
/^(?:o\d(?:[-.]|$)|gpt-5(?:\.\d+)?(?:[-.]|$))/i
```

| Model Cursor sees | Matches pattern | `apply_patch` sent? |
|---|---|---|
| `cursorproxy/gpt-5.4` | ✅ yes | ✅ yes |
| `cursorproxy/gpt-general` | ❌ no — alias, not a `gpt-5.x` name | ❌ never |

The proxy intentionally stamps `cursorproxy/gpt-general` into every response
chunk so the real Azure deployment name is not leaked. Cursor always sees the
alias — never `gpt-5.5` — and never activates the `apply_patch` surface.

Returning `cursorproxy/gpt-5.5` in responses would cause Cursor to route
subsequent requests directly to OpenAI (bypassing the proxy), which broke as of
~May 4 2025.

### Trade-off with Issue 2

The same pattern check also controls Cursor's BYOK vision validation. This
creates a direct inverse trade-off between the two model configurations:

| Model | `apply_patch` | Vision / images |
|---|---|---|
| `gpt-general` (alias) | ❌ Not sent | ✅ Works |
| `gpt-5.4` (named directly) | ✅ Sent | ❌ Broken |

### Current Workaround

Use `cursorproxy/gpt-5.4` directly instead of `gpt-general` when `apply_patch`
is needed. Note that `gpt-5.5` named directly is intercepted by Cursor and no
longer routes through custom base URLs — use `gpt-5.4`. Add it to
`CURSORPROXY_MODELS` alongside `gpt-general`.

**Risk:** Cursor may intercept `gpt-5.4` in a future update as it did with
`gpt-5.5`. This is a temporary mitigation, not a permanent fix.

### Affected Proxy Files

| File | Role | Fixable here? |
|---|---|---|
| `api/models.js` — `withPublicResponseModel` | Forces alias name in responses | No — changing this breaks routing |
| `api/proxy.js` — `azureAliasPublicId` | Preserves alias as response model | No — same constraint |

---

## Issue 2 — Vision / Image Attachment Broken for `gpt-5.x` Named Directly

**Status:** Open — confirmed by Cursor staff, no ETA  
**Cursor bug:** https://forum.cursor.com/t/bug-images-vision-completely-broken-with-openai-byok-custom-endpoint-override-unauthorized-error/158460  
**Older duplicate:** https://forum.cursor.com/t/images-break-custom-openai-endpoint-config/116176

### Summary

When a model with a name that matches Cursor's `gpt-5.x` pattern (e.g.
`gpt-5.4`, `gpt-5.5`) is used with an image attachment via BYOK + custom base
URL, Cursor aborts the request with an `Unauthorized` / 401 error before the
proxy is ever reached.

The `gpt-general` alias is **not affected** — its name does not match the
`gpt-5.x` pattern, so Cursor skips the validation and images reach the proxy
and Azure OpenAI backend normally. See the trade-off table in Issue 1.

### What Happens (`gpt-5.x` named directly)

```
Cursor sees gpt-5.x name + image
  → matches gpt-5.x pattern
  → fires BYOK validation: GET api.openai.com/v1/models
  → api.openai.com returns 401 (CURSORPROXY_API_KEY is not a real OpenAI key)
  → request aborted — cursorProxy never reached
  → user sees "Unauthorized User OpenAI API key" error
```

### Which Providers Are Affected

| Model | Vision handling | Affected? |
|---|---|---|
| DeepSeek / MiniMax | Proxy vision bridge (not natively vision-capable) | ❌ Not affected — non-GPT name |
| Kimi | Natively vision-capable, images forwarded as-is | ❌ Not affected — non-GPT name |
| Azure Anthropic (Claude) | Natively vision-capable, Anthropic key path | ❌ Not affected — separate key path |
| `gpt-general` (alias) | Natively vision-capable, images forwarded as-is | ❌ Not affected — alias skips pattern |
| `gpt-5.x` named directly | Natively vision-capable — proxy never reached | ✅ Broken |

### Current Workaround

Use `gpt-general` instead of a direct `gpt-5.x` model name for image-bearing
requests. The alias resolves to the real deployment (e.g. `gpt-5.5`) on the
Azure side, which handles vision natively. The trade-off is that `gpt-general`
does not receive the `apply_patch` tool (see Issue 1).

### Affected Proxy Files

| File | Role | Fixable here? |
|---|---|---|
| `api/vision-bridge.js` | Works correctly for DeepSeek/MiniMax | No |
| `api/vision.js` | Vision API calls | No |
| `api/proxy.js` | For `gpt-5.x` directly: request aborted before arrival | No |
