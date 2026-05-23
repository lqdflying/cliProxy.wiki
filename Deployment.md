# Deployment

## Prerequisites

Before deploying, make sure you have:

- A **[Vercel](https://vercel.com)** account — for Option A
- An **[Upstash](https://upstash.com)** account for Redis KV storage — recommended for Vercel stateful features, optional for Docker (local Redis is faster)
- A **[Tencent Cloud EdgeOne](https://edgeone.ai)** account — for Option C (EdgeOne Pages + built-in KV)
- A **proxy API key** you generate yourself (`CLIPROXY_API_KEY`) — clients send this on every request; it is not an upstream provider key. Generate a random secret (see below) and set the same value in your deployment env and in your client's API key field.
- **Upstream API keys** stored only on the server:
  - **DeepSeek**: [platform.deepseek.com](https://platform.deepseek.com) → API Keys → `DEEPSEEK_API_KEY`
  - **Kimi**: [platform.moonshot.ai](https://platform.moonshot.ai) → [API Keys](https://platform.moonshot.ai/console/api-keys) → `KIMI_API_KEY` (set `UPSTREAM_KIMI=https://api.moonshot.cn` if your account uses the China API endpoint)
  - **MiniMax**: [platform.minimax.io](https://platform.minimax.io) → API Keys → `MINIMAX_API_KEY`
  - **Azure Foundry**: [ai.azure.com](https://ai.azure.com) → Deploy models → Get API key. Set `AZURE_FOUNDRY_API_KEY` and `AZURE_FOUNDRY_RESOURCE` (your resource name, e.g. `my-resource-eastus2`).
- **Vision API** (required if you want to paste screenshots/images in chat):
  - **MiniMax VL-01** (default): reuses `MINIMAX_API_KEY` — no extra key needed
  - **OpenAI Vision**: requires a separate key (set `VISION_API_PROVIDER=openai`, `VISION_API_KEY`)

> [!TIP]
> The fastest way to get image support is to use **MiniMax VL-01** — it uses the same `MINIMAX_API_KEY` you already have. No extra signup or billing setup required.

---

## Step 1: Set Up KV / Redis

The proxy uses KV / Redis to cache provider-specific reasoning and bridged Responses state between conversation turns.

### Option A (Vercel) — Upstash (recommended)

1. Go to **[upstash.com](https://upstash.com)** and sign up or log in.
2. In the Upstash Console, click **Create Database**.
3. Choose a name (e.g. `cliproxy`), select a region close to your Vercel deployment, and click **Create**.
4. On the database detail page, scroll to **REST API** and copy:
   - **REST URL** → this is your `KV_URL`
   - **Token** (the read-write token) → this is your `KV_TOKEN`

### Option B (Docker) — Local Redis (recommended)

No external account needed. Add a Redis container to your compose stack and set `REDIS_URL=redis://redis:6379`. See the compose examples below. Upstash still works for Docker if you prefer a managed service.

### Option C (EdgeOne Pages) — Built-in KV (no external account needed)

EdgeOne Pages KV provides managed key-value storage at the edge with no external accounts required.

1. In the [EdgeOne console](https://console.cloud.tencent.com/edgeone/kv), enable KV storage. If the console requires activation or allowlisting, complete that first.
2. Create a namespace (e.g. `cliproxy`).
3. Data is persisted at edge nodes globally with eventual consistency. Check the console for the current quota and billing limits.

---

## Step 2: Deploy

### Option A — Vercel (Edge, recommended)

The proxy runs as a **Vercel Edge Function** — zero cold starts, global distribution.

#### One-click deploy

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/lqdflying/cliProxy)

#### Manual deploy

1. Fork or clone this repo.
2. Go to **[vercel.com/new](https://vercel.com/new)** and import the repository.
3. In **Build and Development Settings**, set **Framework Preset** to **Other**.
4. In the **Environment Variables** section, add the variables from the [[Configuration]] page.
5. Click **Deploy**.

`server.js` is only for Docker/local Node. Vercel should serve `api/proxy.js` through the checked-in rewrites.

#### Minimum DeepSeek example

```env
CLIPROXY_API_KEY=<random-secret>
CLIPROXY_MODELS=deepseek-v4-pro
DEEPSEEK_API_KEY=<deepseek-key>
```

#### Minimum Azure OpenAI example

```env
CLIPROXY_API_KEY=<random-secret>
CLIPROXY_MODELS=gpt-5.5,gpt-general
AZURE_FOUNDRY_API_KEY=<azure-key>
AZURE_FOUNDRY_RESOURCE=<resource-name>
AZURE_OPENAI_GENERAL_ALIAS_TARGET=<real-deployment>
```

#### KV on Vercel

```env
KV_URL=<upstash-rest-url>
KV_TOKEN=<upstash-rest-token>
```

### Option B — Docker (self-hosted)

A Node.js HTTP server wraps the same proxy logic for self-hosted deployments. The same `api/proxy.js` is used — only the runtime adapter differs.

Build the local image from this checkout, then run it with your `.env` file.

Create a **`.env`** file with your secrets and Redis/KV settings, then:

```bash
docker build -t cliproxy:latest .
docker run -d -p 127.0.0.1:3000:3000 --env-file .env cliproxy:latest
```

Do **not** commit `.env`; keep keys only on the server or in your secrets manager.

#### Standard Docker Compose (with local Redis)

A ready-to-use `docker-compose.yml` is included in the repo. Create `.env` with your API keys and `REDIS_URL=redis://redis:6379`, then:

```bash
# Create .env with your API keys, then:
docker compose up -d --build
```

The compose file includes:

- **Local Redis 7** with health check and persistent data volume
- **Log rotation**: json-file driver capped at 10 MiB x 3 files per container
- **`DEBUG`** support: set `DEBUG=true` in `.env` to enable verbose request/response logs

```yaml
services:
  cliproxy:
    image: cliproxy:latest
    build: .
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    env_file:
      - .env
    depends_on:
      redis:
        condition: service_healthy
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: redis-server --loglevel warning --save 60 1 --save 300 10
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

volumes:
  redis_data:
```

> [!NOTE]
> **Log control.** Set `DEBUG=true` in `.env` to enable per-request access logs (`[cliProxy:server]`) and verbose proxy internals (`[cliProxy:proxy]` START, INJECT_SUMMARY, etc.). Leave it unset for production — `diag()` lines (REQ, RES, AZURE_BODY_SANITIZED, CLAUDE_THINKING_CACHED, ...) emit unconditionally and are usually all you need. Log rotation prevents disk exhaustion even with DEBUG on.

#### 1Panel server

1Panel creates a shared Docker network called `1panel-network`. Add your container to it so 1Panel's built-in OpenResty/Nginx can reach the proxy by container name without exposing the port publicly.

```yaml
services:
  cliproxy:
    image: cliproxy:latest
    build: .
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    env_file:
      - .env
    depends_on:
      redis:
        condition: service_healthy
    networks:
      - 1panel-network
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: redis-server --loglevel warning --save 60 1 --save 300 10
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    networks:
      - 1panel-network
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  redis-exporter:
    image: oliver006/redis_exporter:v1.66.0-alpine
    container_name: redis-exporter
    restart: unless-stopped
    environment:
      REDIS_ADDR: "redis://redis:6379"
    expose:
      - "9121"
    depends_on:
      redis:
        condition: service_healthy
    networks:
      - 1panel-network
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

networks:
  1panel-network:
    external: true

volumes:
  redis_data:
```

```bash
docker compose up -d --remove-orphans

# Verify exporter is working
docker compose exec redis-exporter wget -qO- http://localhost:9121/metrics | grep redis_uptime_in_seconds
```

Then in **1Panel -> Website -> Reverse Proxy**, set the upstream to `http://cliproxy:3000` (container name) or `http://127.0.0.1:3000`. Enable **streaming** / disable buffering in the proxy settings so SSE responses are not buffered.

#### Redis Monitoring (Prometheus + Grafana)

After deploying the stack above, monitor Redis via **Prometheus** and **Grafana** — both installable from the 1Panel App Store.

**Stack overview:**

- **redis_exporter** — scrapes Redis metrics, exposes on `:9121`
- **Prometheus** — scrapes `redis-exporter`
- **Grafana** — visualizes Prometheus data

**Prometheus Config**

Edit via 1Panel UI (do not use shell append — 1Panel controls the file lifecycle):

```
1Panel -> Apps -> Prometheus -> Config file editor
/opt/1panel/apps/prometheus/prometheus/conf/prometheus.yml
```

Append under `scrape_configs`:

```yaml
  - job_name: "redis"
    static_configs:
      - targets: ["redis-exporter:9121"]
```

Restart Prometheus via 1Panel. Verify:

```bash
curl -s http://localhost:9090/api/v1/targets | python3 -m json.tool | grep -A5 "redis"
# Expected: "health": "up"
```

**Grafana Data Source**

1. Grafana -> Connections -> Data sources -> **Add data source** -> Prometheus
2. URL: `http://<prometheus-container-name>:9090` — find it with `docker ps | grep prometheus` (e.g. `1Panel-prometheus-xxxx`)
3. **Save & Test** -> green checkmark

**Import Dashboard**

1. Grafana -> Dashboards -> **Import**
2. Dashboard ID: `14091` -> **Load**
3. Select the Prometheus data source -> **Import**

**Grafana Site Integrity (1Panel)**

1Panel -> Security -> Site Integrity -> `grafana.yourdomain` row:
- **Website** row: leave as-is
- **Application** row: **Stop** (disable)

Grafana is a dynamic app that continuously writes to its own directory (sqlite, sessions, plugins). File tamper protection conflicts with this by design. Grafana's own login auth + HTTPS reverse proxy is sufficient.

> [!NOTE]
> - `redis-exporter` uses `expose` not `ports` — Prometheus reaches it via `1panel-network`, host cannot access `:9121` directly (correct by design)
> - Always edit `prometheus.yml` via 1Panel UI editor, never via shell append
> - `build: .` on cliproxy — builds the local checkout when using `docker compose up --build`

#### Custom Redis Commands Stat Panel

Add a Stat panel to the dashboard showing Redis **Reads** (GET), **Writes** (SET), and **Total** for the selected time window.

**PromQL Queries**

| Query | PromQL |
|-------|--------|
| A (Reads) | `avg(increase(redis_commands_total{instance=~"$instance", cmd="get"}[$__range]))` |
| B (Writes) | `avg(increase(redis_commands_total{instance=~"$instance", cmd="set"}[$__range]))` |

Expression C (Total) uses `$A + $B` — click **+ Expression** (not _+ Add query_), set operation to `Math`.

**Panel Settings**

| Setting | Value |
|---------|-------|
| Visualization | **Stat** |
| Query A Legend | `Reads` |
| Query B Legend | `Writes` |
| Value options -> Show | **All values** |
| Calculation | **Last** |
| Unit | **Number** |
| Decimals | `0` |
| Graph mode | **None** |
| Field min/max | ON |
| Color scheme | **Classic palette** |
| Query options -> Relative time | `now/M` (locks to current month) |

**Rename Expression C to "Total"**

Transformations tab -> Add transformation -> **Rename fields by regex**:

| Field | Value |
|-------|-------|
| Match | `C` |
| Replace | `Total` |

#### Loki Log Integration

Loki aggregates Docker container logs and makes them queryable in Grafana. This is the recommended way to inspect cliProxy logs in production.

##### Install Loki Docker Driver

```bash
docker plugin install grafana/loki-docker-driver:latest --alias loki --grant-all-permissions
```

##### loki-config.yaml

Create alongside your `docker-compose.yml`:

```yaml
auth_enabled: false

server:
  http_listen_port: 3100

common:
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  replication_factor: 1
  ring:
    instance_addr: 127.0.0.1
    kvstore:
      store: inmemory

schema_config:
  configs:
    - from: 2020-10-24
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h

compactor:
  working_directory: /loki/compactor
  retention_enabled: true
  delete_request_store: filesystem

limits_config:
  retention_period: 168h
```

##### Updated docker-compose.yml (1Panel + Loki)

Add the `loki` service and switch `cliproxy` to the Loki logging driver:

```yaml
services:
  cliproxy:
    image: cliproxy:latest
    build: .
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    env_file:
      - .env
    depends_on:
      redis:
        condition: service_healthy
    networks:
      - 1panel-network
    logging:
      driver: loki
      options:
        loki-url: "http://127.0.0.1:3100/loki/api/v1/push"
        loki-external-labels: "container=cliproxy"
        max-size: "10m"
        max-file: "3"

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: redis-server --loglevel warning --save 60 1 --save 300 10
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    networks:
      - 1panel-network
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  redis-exporter:
    image: oliver006/redis_exporter:latest
    pull_policy: always
    container_name: redis-exporter
    restart: unless-stopped
    environment:
      REDIS_ADDR: "redis://redis:6379"
    expose:
      - "9121"
    depends_on:
      redis:
        condition: service_healthy
    networks:
      - 1panel-network
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  loki:
    image: grafana/loki:latest
    pull_policy: always
    restart: unless-stopped
    ports:
      - "127.0.0.1:3100:3100"
    volumes:
      - ./loki-config.yaml:/etc/loki/local-config.yaml
      - loki_data:/loki
    command: -config.file=/etc/loki/local-config.yaml
    networks:
      - 1panel-network

networks:
  1panel-network:
    external: true

volumes:
  redis_data:
  loki_data:
```

Start and verify Loki is ready:

```bash
docker compose up -d --build

# Wait ~20s for Loki startup
sleep 20 && curl http://127.0.0.1:3100/ready
# Expected output: ready
```

##### Add Loki Data Source in Grafana

1. Grafana -> Connections -> Data sources -> **Add data source** -> **Loki**
2. URL: `http://loki:3100`
3. **Save & Test** -> green checkmark

##### Add Logs Panel to Dashboard

1. Open the dashboard -> **Add** -> **Visualization**
2. Visualization type: **Logs**
3. Data source: **Loki**
4. Query:

```logql
{container="cliproxy"}
```

5. Panel settings:
   - **Show timestamps**: ON
   - **Order**: Newest first (or Oldest first + enable _Show controls_ for scroll-to-bottom)
   - **Enable log details**: ON

> [!TIP]
> Filter by time range in the top-right date picker to narrow down logs. To view raw log lines with their metadata, toggle **Table** view in the panel.

The checked-in Dockerfile builds a local `cliproxy:latest` image. If you publish your own registry image, replace `image: cliproxy:latest` in the examples with that registry tag.

### Option C — EdgeOne Pages

EdgeOne Pages runs Cloud Functions globally with built-in KV storage — no Dockerfile, server.js, or external Redis needed. The `cloud-functions/` directory is auto-detected.

**Prerequisites:** A Tencent Cloud EdgeOne account at [edgeone.ai](https://edgeone.ai).

#### Git-based deploy (recommended)

1. In the [EdgeOne Pages console](https://console.cloud.tencent.com/edgeone/pages) -> Create Project -> Import Git Repository.
2. Connect your GitHub/Gitee account, select the cliProxy repository.
3. In **Environment Variables**, add the same variables as Vercel (`CLIPROXY_API_KEY`, `DEEPSEEK_API_KEY`, etc.). Do NOT set `REDIS_URL`, `KV_URL`, or `KV_TOKEN`.
4. Every push to your branch triggers an automatic deploy.

#### CLI deploy

Install the [EdgeOne CLI](https://www.npmjs.com/package/edgeone) and deploy from your local repo:

```bash
npm install -g edgeone
edgeone pages deploy .
```

#### Bind KV namespace

After deploying, go to your project -> KV Storage -> Bind Namespace. Select the namespace you created in Step 1 and set the **Variable Name** to `cliproxy_kv` (default). If you use a different name, set `EDGEONE_KV_BINDING` in environment variables.

---

## Reverse Proxy (Nginx)

For Docker deployments behind Nginx or 1Panel's OpenResty, use this config to enable SSE streaming:

```nginx
server {
    listen 443 ssl;
    server_name proxy.example.com;

    ssl_certificate     /etc/ssl/certs/proxy.example.com.crt;
    ssl_certificate_key /etc/ssl/private/proxy.example.com.key;

    location / {
        proxy_pass         http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header   Host              $host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_set_header   X-Forwarded-Host  $host;

        # Required for streaming (SSE)
        proxy_buffering    off;
        proxy_cache        off;
        chunked_transfer_encoding on;

        proxy_read_timeout 60s;
        proxy_send_timeout 60s;
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name proxy.example.com;
    return 301 https://$host$request_uri;
}
```

Or with Docker Compose including Nginx:

```yaml
services:
  cliproxy:
    image: cliproxy:latest
    build: .
    env_file:
      - .env
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./certs:/etc/ssl:ro
    depends_on:
      - cliproxy
    restart: unless-stopped
```

---

## Client Test

After deployment, verify the proxy is running:

```bash
curl https://<host>/v1/models \
  -H "Authorization: Bearer <CLIPROXY_API_KEY>"
```

Then configure your client. See [[Client Setup|Client-Setup]] for full details:

- **Copilot CLI / Chat clients:** base URL `https://<host>/v1`, API key `CLIPROXY_API_KEY`, and one selected model such as `deepseek-v4-pro`. GitHub Copilot CLI uses `COPILOT_PROVIDER_BASE_URL`, `COPILOT_PROVIDER_API_KEY`, and `COPILOT_MODEL`.
- **Codex CLI:** set top-level `model_provider = "cliProxy"` and one default `model`, then add `[model_providers.cliProxy]` with `wire_api = "responses"`. Switch models with `codex -m <model>` or Codex profiles.
