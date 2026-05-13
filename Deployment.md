# Deployment

## Vercel

1. Import `lqdflying/vscodeProxy` into Vercel.
2. Set environment variables.
3. Deploy.
4. Use this client base URL:

```text
https://<vercel-host>/v1
```

Minimum DeepSeek example:

```env
VSCODEPROXY_API_KEY=<random-secret>
VSCODEPROXY_MODELS=deepseek-v4-pro
DEEPSEEK_API_KEY=<deepseek-key>
```

Minimum Azure OpenAI example:

```env
VSCODEPROXY_API_KEY=<random-secret>
VSCODEPROXY_MODELS=gpt-5.5,gpt-general
AZURE_FOUNDRY_API_KEY=<azure-key>
AZURE_FOUNDRY_RESOURCE=<resource-name>
AZURE_OPENAI_GENERAL_ALIAS_TARGET=<real-deployment>
```

Use Upstash Redis REST for KV on Vercel:

```env
KV_URL=<upstash-rest-url>
KV_TOKEN=<upstash-rest-token>
```

## Docker

```bash
docker run -d --pull always \
  -p 127.0.0.1:3000:3000 \
  --env-file .env \
  lqdflying/vscodeproxy:latest
```

Docker Compose:

```bash
docker compose up -d
```

The compose service is `vscodeproxy` and includes Redis for local KV caching.

## EdgeOne Pages

Use the checked-in `cloud-functions/` routes. Bind KV as `vscodeproxy_kv`, or set:

```env
EDGEONE_KV_BINDING=<binding-name>
```

## Client Test

After deployment, verify the proxy is running:

```bash
curl https://<host>/v1/models \
  -H "Authorization: Bearer <VSCODEPROXY_API_KEY>"
```

Then configure your client. See [[Client Setup|Client-Setup]] for full details:

- **VS Code OAI plugins:** base URL `https://<host>/v1`, API key `VSCODEPROXY_API_KEY`, model `deepseek-v4-pro`
- **Codex CLI:** add a `[model_providers.vscodeProxy]` section to `~/.codex/config.toml` with `wire_api = "responses"` and model `gpt-5.5`
