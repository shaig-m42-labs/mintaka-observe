# Observability Verification

## Prometheus

Open `http://localhost:9090` and query:

```promql
up
```

Expected result: gateway, auth, core, worker, events, and collector targets are
visible once application containers are running.

Useful V1 queries:

```promql
up{job="spring-services"}
up{job="go-services"}
sum(rate(http_server_requests_seconds_count[5m])) by (job)
orion_service_up
```

## Grafana

Open `http://localhost:3000` and use `admin` / `admin`. The Orion dashboard
should show target health and HTTP request rate.

## Loki

Open Explore in Grafana and select the Loki datasource. Query service logs after
running the demo flow. Logs should include the `correlationId` field where
services support it.

Suggested query shape:

```logql
{container=~".*bellatrix-auth.*|.*betelgeuse-core.*|.*rigel-gateway.*"}
```

## Traces

The V1 collector accepts OTLP on `4317` and `4318` and writes debug output. Full
trace persistence is intentionally deferred beyond V1.

## Demo Smoke Check

After `docker compose up --build` from `m42-infra`, run:

```powershell
cd ..\orion-platform
.\scripts\demo-smoke.ps1
```

Expected result: the script prints `Orion V1 smoke test passed`.
