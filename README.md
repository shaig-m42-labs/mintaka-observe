# mintaka-observe
Observability service for metrics, logs, traces, and health monitoring.

**Language:** `Go və ya config-heavy repo`
**Stack:** `OpenTelemetry, Prometheus, Grafana, Loki, Tempo.`

**simple version:**
``
dashboards/
alerts/
otel-config/
prometheus-rules/
README.md
``

**Advanced:**
```
GET /system/status
GET /system/services
GET /system/incidents/summary
GET /system/health-map
```
