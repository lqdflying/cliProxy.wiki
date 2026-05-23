# Client Setup

cliProxy serves two CLI-focused public surfaces from the same base URL:

- **Codex CLI** via `/v1/responses`
- **Copilot CLI / OpenAI-compatible Chat clients** via `/v1/chat/completions`

Base URL:

```text
https://<your-host>/v1
```

API key:

```text
CLIPROXY_API_KEY
```

---

## Codex CLI

Codex custom providers use the Responses wire API.

Add a cliProxy provider to `~/.codex/config.toml`:

```toml
model_provider = "cliProxy"
model = "gpt-5.5"

[model_providers.cliProxy]
name = "cliProxy"
base_url = "https://<your-host>/v1"
env_key = "CLIPROXY_API_KEY"
wire_api = "responses"
```

`model = "gpt-5.5"` is the **default active model** Codex uses when you start a session. It is not the full model list. cliProxy can expose many models through `CLIPROXY_MODELS`, but Codex selects one model per session or command.

Then export the proxy key:

```bash
export CLIPROXY_API_KEY="<your-proxy-key>"
```

Codex can use any configured model through `/v1/responses`. To switch models without editing the provider block, pass `-m`:

```bash
codex -m deepseek-v4-pro
codex -m claude-sonnet-4-6
codex -m cliproxy/kimi-k2.6
```

For named presets, define profiles that point at the same provider:

```toml
[profiles.gpt]
model_provider = "cliProxy"
model = "gpt-5.5"

[profiles.deepseek]
model_provider = "cliProxy"
model = "deepseek-v4-pro"

[profiles.claude]
model_provider = "cliProxy"
model = "claude-sonnet-4-6"
```

Run a profile with:

```bash
codex -p deepseek
```

Provider behavior:

| Provider | Behavior |
|---|---|
| Azure OpenAI | Native upstream Responses |
| DeepSeek, Kimi, MiniMax | Responses-to-Chat bridge |
| Azure Anthropic | Responses-to-Anthropic Messages bridge |

Smoke test:

```bash
curl https://<your-host>/v1/responses \
  -H "Authorization: Bearer <CLIPROXY_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-5.5",
    "input": "Say hello"
  }'
```

---

## Copilot CLI / Chat Clients

Use the same base URL and call Chat Completions. The selected model is client-side, just like Codex: cliProxy may advertise many models through `CLIPROXY_MODELS`, but each request still carries one `model`.

```text
Base URL: https://<your-host>/v1
Endpoint: /chat/completions
API key: CLIPROXY_API_KEY
Model: deepseek-v4-pro
```

### GitHub Copilot CLI

For GitHub Copilot CLI custom-provider mode, point the OpenAI-compatible provider at cliProxy:

```bash
export COPILOT_PROVIDER_TYPE=openai
export COPILOT_PROVIDER_BASE_URL="https://<your-host>/v1"
export COPILOT_PROVIDER_API_KEY="<CLIPROXY_API_KEY>"
export COPILOT_MODEL="deepseek-v4-pro"
```

`COPILOT_MODEL="deepseek-v4-pro"` is the recommended form. The namespaced alias `COPILOT_MODEL="cliproxy/deepseek-v4-pro"` also works because cliProxy strips the `cliproxy/` prefix before routing, but the bare model ID is simpler for Copilot CLI configs.

Run with the configured default:

```bash
copilot
```

Override the model per command:

```bash
copilot --model claude-sonnet-4-6
copilot -p "Explain this repository" --model gpt-5.5
```

To persist a GitHub Copilot CLI model selection, set the `model` key in `~/.copilot/settings.json`:

```json
{
  "model": "deepseek-v4-pro"
}
```

GitHub Copilot CLI custom-provider models must support streaming and tool/function calling. Use models exposed by `CLIPROXY_MODELS`, for example `deepseek-v4-pro`, `claude-sonnet-4-6`, `gpt-5.5`, or their optional `cliproxy/<model>` aliases.

References:

- [GitHub Copilot CLI: using your own model provider](https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-copilot-cli#using-your-own-model-provider)
- [GitHub Copilot CLI: choosing a model](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-programmatic-reference#choosing-a-model)

### Other OpenAI-Compatible Chat Clients

For clients with manual provider settings, use:

| Field | Value |
|---|---|
| Provider type | OpenAI-compatible / OpenAI Chat Completions |
| Base URL | `https://<your-host>/v1` |
| API key | `CLIPROXY_API_KEY` |
| Model | Any ID from `GET /v1/models`, for example `deepseek-v4-pro` |

If the client has a model picker, it should call `GET /v1/models`. If it does not, enter the model manually.

Smoke test:

```bash
curl https://<your-host>/v1/chat/completions \
  -H "Authorization: Bearer <CLIPROXY_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-v4-pro",
    "messages": [{"role": "user", "content": "Say hello"}],
    "stream": false
  }'
```

---

## Model Discovery

```http
GET /v1/models
Authorization: Bearer <CLIPROXY_API_KEY>
```

Models are configured with `CLIPROXY_MODELS` and advertised as bare IDs plus `cliproxy/<model>` aliases.

Example manual model IDs:

```text
deepseek-v4-pro
kimi-k2.6
MiniMax-M2.7
claude-sonnet-4-6
gpt-5.5
gpt-general
```

Legacy `vscodeproxy/<model>` and `azure/<model>` inputs are still accepted for migration, but new client configs should use bare or `cliproxy/<model>` IDs.
