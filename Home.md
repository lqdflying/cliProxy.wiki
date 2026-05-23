# cliProxy — Multi-Provider Reasoning & Vision Proxy

cliProxy is an OpenAI-compatible proxy built for CLI clients:

1. **Copilot CLI / OpenAI-compatible Chat clients** — command-line clients that speak OpenAI Chat Completions
2. **Codex CLI** — command-line coding agent that uses the Responses wire format

Both clients point at the same `/v1` base URL. The proxy routes requests to DeepSeek, Kimi, MiniMax, Azure OpenAI, or Azure Anthropic using server-side provider keys.

```text
Copilot CLI ──┐
                 ├──> https://<your-host>/v1 ──> cliProxy ──> upstream provider
Codex CLI ───────┘
```

**Reasoning bridge:** For DeepSeek and Kimi, it **caches `reasoning_content` by conversation position and injects it back into subsequent requests**. For MiniMax, it enables `reasoning_split` and bridges `reasoning_details` the same way.

**Azure Responses chaining:** For Azure OpenAI (`gpt-*` / `o*`), the proxy caches Azure response IDs in KV and chains subsequent turns via `previous_response_id` so Azure replays prior reasoning server-side instead of forcing the proxy to resend the full conversation.

**Claude adaptive-thinking cache:** For Azure Anthropic, the proxy extracts `thinking` / `redacted_thinking` blocks from Claude responses, caches them under a typed-canonical key (`claude_thinking:asst:<hash>`), and re-injects them into prior assistant messages on the next turn so Claude doesn't re-reason from scratch.

**Vision bridge:** When you paste screenshots into chat, DeepSeek and MiniMax chat APIs reject inline images. The proxy **automatically converts images to text descriptions** via a vision API (MiniMax VL-01 by default) and injects the descriptions into the message before forwarding. No more "this model does not support vision" errors.

**Format adapters:** Chat clients use `/v1/chat/completions`; Codex uses `/v1/responses`. The proxy preserves the requested public shape and converts internally for Azure OpenAI Responses, Azure Anthropic Messages, and Chat-only providers.

---

## Client Surfaces

| Client | Endpoint | Wire Format | Providers |
|---|---|---|---|
| Copilot CLI / Chat clients | `/v1/chat/completions` | Chat Completions | All |
| Codex CLI | `/v1/responses` | Responses | All, native Azure OpenAI or bridged |
| Both | `/v1/models` | Model list | All configured |

## Model IDs

Configure bare model names:

```env
CLIPROXY_MODELS=deepseek-v4-pro,kimi-k2.6,MiniMax-M2.7,claude-sonnet-4-6,gpt-5.5,gpt-general
```

`GET /v1/models` advertises:

- bare IDs, such as `deepseek-v4-pro`
- cliProxy IDs, such as `cliproxy/deepseek-v4-pro`

The proxy forwards the bare model/deployment name upstream.

## Why

DeepSeek's and Kimi's reasoning models return a `reasoning_content` field alongside `content` in each response. MiniMax can embed thinking in `<think>` tags, but the proxy forces `reasoning_split: true` so MiniMax returns separate `reasoning_details` instead. On the next turn, the provider needs that reasoning passed back inside the assistant message. If you don't, DeepSeek/Kimi can return a 400 error:

```
{"error": {"message": "The reasoning_content in the thinking mode must be passed back to the API."}}
```

Clients strip or ignore provider-specific reasoning fields, so they never send them back. This proxy:

1. **Injects** cached reasoning into assistant messages before forwarding to the provider
2. **Strips** reasoning fields from responses before returning them to the client
3. **Caches** provider-specific reasoning keyed by conversation position (SHA256 of all messages *before* the assistant reply)

## Vision Bridge

DeepSeek and MiniMax **chat completion APIs do not accept inline images**. When you paste a screenshot, it is sent as a base64 `image_url` in the message content — these models cannot process it.

The proxy solves this by:

1. **Detecting** `image_url` content blocks in incoming messages
2. **Calling** a vision API to describe each image (MiniMax VL-01 by default)
3. **Replacing** the `image_url` with a text description before forwarding to the text model

**Example:**

```
Before (what the text model received):
  [text: "What does this show?"]
  [image_url: data:image/png;base64,...]

After (what it receives now):
  [text: "What does this show?"]
  [text: "[Image content: A solid yellow square with no patterns...]"]
```

> [!IMPORTANT]
> You **must** configure a vision API backend to use screenshots/images. If no vision backend is configured and you paste an image, the proxy will still run but image descriptions will fail and be replaced with an error placeholder.

Choose one:

**Option A — MiniMax VL-01 (default, recommended):**
- Uses your existing **`MINIMAX_API_KEY`** — no extra account needed
- Set `VISION_API_PROVIDER=minimax_vl` (or leave it unset; this is the default)
- MiniMax Coding Plan key (`sk-cp-*`) works with this endpoint

**Option B — OpenAI Vision:**
- Requires a separate **`VISION_API_KEY`**
- Set `VISION_API_PROVIDER=openai` and `VISION_API_KEY=sk-...`
- Supports any OpenAI-compatible vision endpoint via `VISION_API_URL`

> [!NOTE]
> **Kimi and Azure Anthropic (Claude) are left untouched** — they support vision natively, so images pass through directly without conversion.
>
> **Azure OpenAI (`gpt-general` alias)** also supports vision natively and images reach the proxy without issue.

## Why conversation-position hashing?

Clients may send assistant message `content` as a structured array `[{"type":"text","text":"..."}]` instead of a plain string. A content-hash cache would never match. The conversation prefix (all messages before the assistant reply) is identical on both sides regardless of content format, so position-based hashing is robust.

---

## Wiki Pages

- [[Client Setup|Client-Setup]] — OpenAI-compatible Chat client and Codex CLI configuration samples
- [[Deployment]] — Deploy to Vercel, Docker, EdgeOne Pages, or self-hosted with Nginx
- [[Configuration]] — Environment variables, API keys, and routing
- [[Architecture]] — How the proxy works, request flow, and TLS
- [[Known Issues]] — Bridge limitations and operational caveats
- [[Development]] — Contributing, adding providers, and code style
