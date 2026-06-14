# mintaka-observe

Observability configuration and runbooks for Orion Platform V1.

V1 is config-first. The actual Prometheus, Grafana, Loki, and OpenTelemetry
Collector runtime is started from `../m42-infra/docker-compose.yml`.

## Contents

- `dashboards/orion-overview.json`: starter Grafana dashboard
- `prometheus-rules/orion-alerts.yml`: basic local alert rules
- `otel-config/otel-collector.yml`: reference collector config
- `docs/verification.md`: manual observability checks

## Verify

1. Start the stack from `m42-infra`.
2. Open Grafana at `http://localhost:3000`.
3. Open Prometheus at `http://localhost:9090`.
4. Run the V1 demo flow from `orion-platform/examples/demo-flow.http`.
5. Confirm service health, request metrics, and logs include correlation IDs.
