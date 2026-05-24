# Known Issues

## Responses Bridge Tool Coverage

`/v1/responses` is native for Azure OpenAI. For DeepSeek, Kimi, MiniMax, and Azure Anthropic, cliProxy bridges Responses requests through Chat-style upstream calls.

Only Responses tool definitions that can be represented safely as Chat Completions function tools are converted. Function and custom tool definitions are converted to Chat Completions function tools.

Built-in Responses tool definitions without a Chat Completions equivalent are skipped for bridged providers. Historical tool-call turns are repaired before forwarding upstream: delayed tool outputs are moved next to their assistant tool calls, missing tool outputs get an explicit placeholder result, and orphan tool outputs are dropped. This prevents Chat-only upstreams from rejecting malformed transcripts.

Tool execution depends on the client, not the proxy. Chat Completions clients integrate most naturally with Chat-only models because both sides use `tool_calls` plus `role:"tool"` results. Responses API clients, such as Codex, may send richer tool and state items; cliProxy can translate only the overlapping subset. MCP, shell, web, approval, and other built-in tools must be executed by the client and returned as tool results. If the client reports an unsupported tool call, cliProxy cannot execute it on the provider's behalf.

## KV Required For `previous_response_id` On Bridged Providers

When `/v1/responses` targets a Chat-only provider, cliProxy stores converted conversation state in KV under the generated response ID.

If KV is unavailable or the requested ID has expired, a follow-up request with `previous_response_id` returns:

```json
{
  "error": {
    "code": "previous_response_not_found"
  }
}
```

Configure Redis, Upstash, or EdgeOne KV for production.

## Model Discovery Size

Each configured model is advertised two ways:

- bare, for example `gpt-5.5`
- prefixed, for example `cliproxy/gpt-5.5`

Clients with small model pickers may show a longer list. Use manual model entry if the picker becomes noisy.

## Legacy Names

The proxy accepts legacy migration inputs:

- `VSCODEPROXY_API_KEY`
- `VSCODEPROXY_MODELS`
- `vscodeproxy/<model>`
- `azure/<model>`

New deployments should use `CLIPROXY_*` and `cliproxy/<model>`.
