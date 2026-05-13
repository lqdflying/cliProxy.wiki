# Known Issues

## `/v1/responses` Provider Coverage

Public `/v1/responses` is currently backed by Azure OpenAI only. Requests routed to DeepSeek, Kimi, MiniMax, or Azure Anthropic return `responses_provider_unsupported`.

Use `/v1/chat/completions` for those providers.

## Model Discovery Shows Two IDs

Each configured model is advertised as:

- bare model ID
- `vscodeproxy/<model>`

Use either form in VS Code or Codex CLI. Bare IDs are usually cleaner.

## KV Disabled

The proxy works without KV, but these optimizations are disabled:

- reasoning reuse for DeepSeek, Kimi, and MiniMax
- Azure OpenAI response ID chaining
- Azure Anthropic thinking reuse
- image description caching

## Vision Bridge Limits

DeepSeek and MiniMax image inputs are converted through a vision backend before forwarding. If the vision backend is unavailable, non-streaming all-image-failure requests return an error and streaming requests include placeholder text.
