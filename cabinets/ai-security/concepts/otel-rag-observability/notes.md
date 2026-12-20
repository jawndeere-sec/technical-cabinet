# OpenTelemetry RAG Observability (Traces, Metrics, Logs)

- One vendor-neutral pipeline (`FastAPI` -> `OTel Collector` -> `Tempo`, `Prometheus`, `Loki` -> `Grafana`) that splits what happened on one request, how often it happens over time, and the exact log line—without claiming production alerting, auth, or kernel-level visibility.

## How it works

Think of **OpenTelemetry (OTel)** as USB-C, not the screen you look at. Your Python app emits telemetry over one standard protocol (OTLP/HTTP on `localhost:4318`) to an **OTel Collector**, which routes each signal to the right open-source database. **Grafana** stores nothing—it just queries all three databases from inside Docker's network.

| Pillar | Tool | How data moves | Question it answers |
| --- | --- | --- | --- |
| **Traces** | Tempo (`:3200`) | Collector **pushes** to `http://tempo:4318` | Where did time go on *this* request? |
| **Metrics** | Prometheus (`:9090`) | Prometheus **pulls (scrapes)** `otel-collector:8889/metrics` every `5s` | How often is `no_match` happening over time? |
| **Logs** | Loki (`:3100`) | Collector **pushes** to `http://loki:3100/otlp` | What happened in text, and which `trace_id` owned it? |

### Why hostnames differ (`localhost` vs. service names)

- **Python (`app/telemetry.py`) runs on your Mac**, so it dials `localhost:4318` (the port Docker published).
- **Grafana runs inside Docker**, so it dials sibling containers by their Compose service names (`tempo:3200`, `prometheus:9090`, `loki:3100`).

### Minimal copy-pasteable pattern

From `app/main.py` in `ai-security-lab`:

```python
with tracer.start_as_current_span("rag.retrieve") as span:
    result = search_index(request.prompt, policy_index)
    rag_requests_counter.add(1)
    span.set_attribute("retrieval.matched", result.matched)
    span.set_attribute("retrieval.no_match", not result.matched)
    span.set_attribute("retrieval.top_score", result.top_score)
    if not result.matched:
        logger.warning("RAG retrieval miss (top_score=%.3f)", result.top_score)
    else:
        logger.info("RAG retrieval hit source=%s (top_score=%.3f)", result.chunk.source, result.top_score)
```

Because `logger.info(...)` / `logger.warning(...)` run **inside** the active `rag.retrieve` span, OTel's `LoggingHandler` stamps the exact `trace_id` and `span_id` onto the log record automatically.

## What can go wrong

- **Silent no-op providers:** Creating `MeterProvider(resource=resource)` without `metric_readers=[metric_reader]`—or forgetting `metrics.set_meter_provider(...)` before `metrics.get_meter(...)`—drops metrics silently with no error.
- **60-second default metric flush:** `PeriodicExportingMetricReader` defaults to `60000` ms. Set `export_interval_millis=5000` locally or testing feels broken.
- **Wrong Explore dropdown in Grafana:** Running PromQL (`rag_no_match_total / rag_requests_total`) with `tempo` selected throws a TraceQL parse error. Switch the top dropdown to `prometheus`.
- **Stale query time window in Loki:** `curl http://localhost:3100/loki/api/v1/labels` showed `service_name` present while Grafana returned `No logs found` because the Explore clock was still pointing 2.5 hours earlier (`end_delta=2h34m32s`). Reset the clock picker to **Last 15 minutes** and refresh.
- **Counter math without `rate()`:** Dividing cumulative counters (`rag_no_match_total / rag_requests_total`) shows a lifetime average and breaks on server restarts. Use `rate(rag_no_match_total[5m]) / rate(rag_requests_total[5m])` in production.
- **Deprecated underscore log imports:** In `opentelemetry-sdk` 1.46.1, `opentelemetry.sdk._logs` / `._log_exporter` emit deprecation warnings. Use the public `opentelemetry.logs`, `opentelemetry.sdk.logs`, and `opentelemetry.exporter.otlp.proto.http.log_exporter` paths.

## Setup

For copy-pasteable Docker Compose, Collector/Tempo/Prometheus YAML configs, startup commands, and smoke-test queries, see [OTel + Grafana Local Stack Setup](/cabinet/ai-security/otel-local-stack-setup/).

## Evidence

Verified locally in `ai-security-lab` (`app/telemetry.py`, `app/main.py`, `observability/otel-collector-config.yaml`, `observability/tempo.yaml`, `observability/prometheus.yaml`, `docker-compose.yml`):

- **Tempo trace waterfalls:** Matched broadband request (`trace_id` `ba40632f...6a166`) took `9.04s` across 6 spans (`rag.retrieve` `25.48ms`, `gen_ai.chat` `9s`); off-topic sourdough request (`trace_id` `61c3b506...d20de`) short-circuited in `289.06ms` across 5 spans with zero `gen_ai.chat` span.
- **Prometheus metrics:** Target `http://otel-collector:8889/metrics` reported `UP` (`5s` scrape); `rag_requests_total` = `3`, `rag_no_match_total` = `1`; Grafana Explore plotted `rag_no_match_total / rag_requests_total` stepping `1.0 -> 0.5 -> 0.333`.
- **Loki correlated log:** `{service_name="portcullis-rag"}` returned `RAG retrieval hit source=personal_device_policy.md (top_score=0.806)` carrying `span_id` `d1cc3390fb2a0725` and `trace_id` `0f1dc912c134db00d7a571e5ec0e1344`.

This is a local single-user lab setup—anonymous Grafana Admin login, local ephemeral storage, and `debug` Collector exporters are for learning only, not production use. Related: [OTel + Grafana Local Stack Setup](/cabinet/ai-security/otel-local-stack-setup/) and [RAG grounding and failure tracing](/cabinet/ai-security/rag-grounding/).
