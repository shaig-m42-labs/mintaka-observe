# Observability Verification

## Prometheus

Open `http://localhost:9090` and query:

```promql
up
```

Expected result: gateway, auth, core, worker, events, and collector targets are
visible once application containers are running.

## Grafana

Open `http://localhost:3000` and use `admin` / `admin`. The Orion dashboard
should show target health and HTTP request rate.

## Loki

Open Explore in Grafana and select the Loki datasource. Query service logs after
running the demo flow. Logs should include the `correlationId` field where
services support it.

## Traces

The V1 collector accepts OTLP on `4317` and `4318` and writes debug output. Full
trace persistence is intentionally deferred beyond V1.
