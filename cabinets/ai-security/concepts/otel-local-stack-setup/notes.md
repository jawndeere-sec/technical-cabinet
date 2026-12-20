# OTel + Grafana Local Stack Setup

- Minimal local Docker Compose recipe to run OTel Collector, Tempo, Prometheus, Loki, and Grafana for a Python FastAPI service—for learning and debugging, not production hardening.

## 1. Install Python packages

Inside your activated `.venv`:

```bash
source .venv/bin/activate
pip install opentelemetry-api opentelemetry-sdk \
  opentelemetry-exporter-otlp-proto-http \
  opentelemetry-instrumentation-logging
```

## 2. Config files (`observability/`)

**`observability/otel-collector-config.yaml`** (receives all 3 signals on `:4318`, fans out to each backend):

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: "0.0.0.0:4318"

processors:
  batch: {}

exporters:
  debug: { verbosity: detailed }
  otlp_http/tempo:
    endpoint: "http://tempo:4318"
  prometheus:
    endpoint: "0.0.0.0:8889"
  otlp_http/loki:
    endpoint: "http://loki:3100/otlp"

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug, otlp_http/tempo]
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug, prometheus]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug, otlp_http/loki]
```

**`observability/tempo.yaml`**:

```yaml
server:
  http_listen_port: 3200

distributor:
  receivers:
    otlp:
      protocols:
        http:
          endpoint: "0.0.0.0:4318"

storage:
  trace:
    backend: local
    local:
      path: /tmp/tempo/blocks
    wal:
      path: /tmp/tempo/wal
```

**`observability/prometheus.yaml`**:

```yaml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: "otel-collector"
    static_configs:
      - targets: ["otel-collector:8889"]
```

*(Loki uses the built-in `/etc/loki/local-config.yaml` inside `grafana/loki:latest`, so no extra file is needed.)*

## 3. `docker-compose.yml` (repo root)

```yaml
services:
  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest
    command: ["--config=/etc/otelcol-contrib/config.yaml"]
    volumes:
      - ./observability/otel-collector-config.yaml:/etc/otelcol-contrib/config.yaml:ro
    ports:
      - "4318:4318"

  tempo:
    image: grafana/tempo:latest
    command: ["-config.file=/etc/tempo.yaml"]
    volumes:
      - ./observability/tempo.yaml:/etc/tempo.yaml:ro
    ports:
      - "3200:3200"

  prometheus:
    image: prom/prometheus:latest
    command: ["--config.file=/etc/prometheus/prometheus.yml"]
    volumes:
      - ./observability/prometheus.yaml:/etc/prometheus/prometheus.yml:ro
    ports:
      - "9090:9090"

  loki:
    image: grafana/loki:latest
    command: ["-config.file=/etc/loki/local-config.yaml"]
    ports:
      - "3100:3100"

  grafana:
    image: grafana/grafana:latest
    environment:
      - GF_AUTH_ANONYMOUS_ENABLED=true
      - GF_AUTH_ANONYMOUS_ORG_ROLE=Admin
      - GF_AUTH_DISABLE_LOGIN_FORM=true
    ports:
      - "3000:3000"
```

## 4. Start, wire Grafana, and stop

```bash
# Wake Docker + Ollama on macOS
open -a Docker
open -a Ollama

# Start all 5 containers
docker compose up -d

# Start FastAPI from the repo root (not inside app/)
source .venv/bin/activate
uvicorn app.main:app --reload
```

In Grafana (port `3000` -> **Connections -> Data sources -> Add data source**), use Docker service names, not `localhost`:

- **Tempo:** `tempo` on port `3200` (HTTP)
- **Prometheus:** `prometheus` on port `9090` (HTTP)
- **Loki:** `loki` on port `3100` (HTTP)

Smoke-test queries in **Explore** (after sending a matched and an off-topic request to `POST /ollama/chat` via FastAPI Swagger `/docs` on port `8000`):

- **Tempo -> Search:** filter by `Service Name = portcullis-rag`
- **Prometheus -> Code:** `rag_no_match_total / rag_requests_total`
- **Loki -> Code:** `{service_name="portcullis-rag"}` (reset the clock picker to **Last 15 minutes** if empty)

To shut down for the night: `docker compose stop` pauses containers and keeps your Grafana data sources; `docker compose down` deletes them.

## What can go wrong

- **`otel-collector` ignores config edits:** `docker compose up -d` does not restart a container when only a mounted `.yaml` changed. Run `docker compose restart otel-collector`.
- **`Connection refused` on port `11434`:** `build_index()` runs at FastAPI startup and requires Ollama to be running first.
- **`ModuleNotFoundError: No module named 'app'`:** Run `uvicorn app.main:app --reload` from the repo root, not from inside `app/`.
- **Anonymous Admin login:** `GF_AUTH_ANONYMOUS_ORG_ROLE=Admin` is strictly for a local loopback lab—never copy it to a shared or public deployment.
- **`batch` processor warning in Collector logs:** `otelcol-contrib` `0.167.0` warns that the `batch` processor is deprecated in favor of exporter-level batching or `queue_batch`; it still runs cleanly in this lab.

## Evidence

Verified locally in `ai-security-lab` with Docker `28.3.2`, Python `3.14.7`, `opentelemetry-api`/`sdk` `1.46.1`, and `otelcol-contrib` `0.167.0` (`observability/otel-collector-config.yaml`, `observability/tempo.yaml`, `observability/prometheus.yaml`, `docker-compose.yml`). All 3 data sources passed **Save & test** and returned live telemetry in Grafana Explore. Related: [OpenTelemetry RAG observability](/cabinet/ai-security/otel-rag-observability/).
