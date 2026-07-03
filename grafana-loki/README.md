# Reusable Grafana + Loki stack (central observability)

Standalone **Loki + Grafana** for log storage and dashboards.  
Logs are streamed **directly from your apps** — no log-file mounts required.

## Stack

| Service | Purpose | Default URL |
|---------|---------|-------------|
| Loki | Log ingest + storage | `http://localhost:3100` |
| Grafana | Search + dashboards | `http://localhost:3000` |

## Quick start

```bash
cd grafana-loki
cp .env.example .env
docker compose up -d
```

Grafana: `http://localhost:3000` (`admin` / `admin`)

---

## Recommended: stream logs from the API (built-in)

clariti-rpa pushes logs to Loki over HTTP when enabled. No Promtail, no volume mounts.

### Local dev

```bash
# terminal 1
cd grafana-loki && docker compose up -d

# terminal 2 (repo root)
set LOKI_ENABLED=true
set LOKI_URL=http://localhost:3100
uvicorn app.main:app --host 0.0.0.0 --port 8006 --loop none
```

### Docker on same server as Loki

```bash
cd grafana-loki && docker compose up -d
cd ..
docker compose -f docker-compose.yml -f docker-compose.loki.yml up -d
```

### Docker on a different server

On the **app server**, point to central Loki:

```env
LOKI_ENABLED=true
LOKI_URL=http://<observability-server-ip>:3100
ENVIRONMENT=production
```

Allow TCP `3100` from the app server to the Loki host (private network / security group).

### API environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `LOKI_ENABLED` | `false` | Enable direct Loki shipping |
| `LOKI_URL` | — | Loki base URL, e.g. `http://loki:3100` |
| `LOKI_PROJECT` | `clariti-rpa` | Loki label `project` |
| `LOKI_SERVICE` | `api` | Loki label `service` |
| `ENVIRONMENT` | `development` | Loki label `env` |
| `LOKI_LABELS` | — | Extra labels: `team=platform,region=in` |
| `LOG_TO_FILE` | `true` | Set `false` to skip local log files |

Each log line is labeled with `level` and `logger` automatically.

---

## Alternative: Docker container logs (no app code)

Ship **stdout/stderr** from the API container using Docker's Loki logging driver:

```bash
# once per Docker host
docker plugin install grafana/loki-docker-driver:latest --alias loki --grant-all-permissions

# start API with logging override
docker compose -f docker-compose.yml -f docker-compose.loki-logging.yml up -d
```

Set `LOKI_PUSH_URL` to your Loki push endpoint, e.g. `http://10.0.1.50:3100/loki/api/v1/push`.

Use **either** API push **or** Docker logging driver — not both (avoids duplicates).

---

## Query in Grafana

```logql
{project="clariti-rpa"}
{project="clariti-rpa"} |= "ERROR"
{project="clariti-rpa", logger="app.rpa_amazon_seller.main"}
```

Pre-built dashboard: **Application Logs** (Observability folder).

---

## Reuse in other projects

Copy `grafana-loki/` into any repo and enable the same env vars in that app, or add an equivalent HTTP logging handler that POSTs to:

```txt
<LOKI_URL>/loki/api/v1/push
```

---

## Operations

```bash
docker compose up -d      # start
docker compose down       # stop, keep data
docker compose down -v    # stop, delete data
```

## Production notes

- Change Grafana credentials immediately.
- Do not expose Loki publicly without auth; restrict port 3100 to app servers.
- Default retention: 7 days (`config/loki/loki-config.yaml`).
