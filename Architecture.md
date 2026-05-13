# Architecture

vscodeProxy exposes one OpenAI-compatible base URL:

```text
https://<host>/v1
```

The request model determines the upstream provider. Provider API keys are never sent by the VS Code plugin; they are injected server-side by the proxy.

## Flow

```mermaid
flowchart TD
    C["VS Code OAI plugin\nor Codex CLI"]
    E["vscodeProxy /v1"]
    A["Auth\nVSCODEPROXY_API_KEY"]
    R["Model routing"]
    F["Format adapter"]
    K["KV cache"]
    U["Upstream provider"]

    C -->|"GET /models"| E
    C -->|"POST /chat/completions"| E
    C -->|"POST /responses"| E
    E --> A --> R --> F --> U
    F <-->|reasoning, response IDs,\nvision, thinking| K
    U --> F --> E --> C
```

## Public API Modes

| Endpoint | Returned shape | Main use |
|---|---|---|
| `/v1/models` | OpenAI model list | Model discovery |
| `/v1/chat/completions` | Chat Completions JSON/SSE | VS Code OAI plugins |
| `/v1/responses` | Responses JSON/SSE | Codex CLI with Azure OpenAI |

## Format Adapters

- DeepSeek, Kimi, and MiniMax use OpenAI-style Chat Completions upstream.
- Azure OpenAI uses Responses upstream.
- Azure Anthropic uses Anthropic Messages upstream.
- Chat Completions clients always receive OpenAI Chat Completions output.
- Responses clients receive Responses output when routed to Azure OpenAI.

## Caching

KV stores:

- provider reasoning state for DeepSeek, Kimi, and MiniMax
- Azure OpenAI response IDs for `previous_response_id`
- Azure Anthropic thinking blocks
- image descriptions from the vision bridge

Cache scope is isolated by `VSCODEPROXY_API_KEY` when auth is configured.
