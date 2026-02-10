# Cloud Monitoring — Metrics, Dashboards & Alerting

## Overview
Collect, visualize, and alert on metrics from GCP resources, applications, and custom sources. Build dashboards, set up alerting policies, and integrate with incident management.

## When to use
Use for all production systems: monitor resource utilization (CPU, memory, disk), application performance (latency, throughput, errors), and custom business metrics.

## Key Concepts
- Metrics: time-series data (CPU %, requests/sec, latency).
- Resource types: gke_container, cloud_run_revision, gce_instance, cloud_sql_database.
- Dimensions (labels): project, zone, pod_name, response_code for filtering and grouping.
- Dashboards: visualize multiple metrics, drill-down for root cause analysis.
- Alerting policies: thresholds and notification channels (email, PagerDuty, Slack).

## Predefined Metrics
GCP automatically emits metrics for:
- Compute resources: CPU %, memory %, disk I/O, network I/O.
- Cloud Run: request count, latency p50/p95/p99, cold starts, errors.
- Cloud SQL: CPU, memory, connections, replication lag.
- GKE: pod CPU/memory, node count, persistent volume usage.

## Custom Metrics (Application Instrumentation)
Use Micrometer (Java) or OpenTelemetry SDKs to emit custom metrics:

```java
MeterRegistry meterRegistry;

Counter requestCount = Counter.builder("http.requests")
    .tag("method", "GET")
    .tag("endpoint", "/api/users")
    .register(meterRegistry);

Timer timer = Timer.builder("http.request.duration")
    .publishPercentiles(0.5, 0.95, 0.99)
    .register(meterRegistry);
```

For Spring Boot:
```yaml
management:
  metrics:
    export:
      prometheus:
        enabled: true
      stackdriver:
        project-id: YOUR_PROJECT
```

## Dashboard Creation
Build dashboards in Cloud Console:
- Add cards for key metrics (latency, error rate, throughput).
- Set alert thresholds visually.
- Share dashboards with team.

Example dashboard layout:
- Top row: SLI indicators (availability, latency, error rate).
- Middle: dependency health (DB, Pub/Sub, external APIs).
- Bottom: resource utilization (CPU, memory, disk).

## Alerting Policies
Create alerts for:
- Threshold-based: CPU > 80% for 5 minutes.
- Threshold-based (rate of change): error rate increases > 10% in 1 minute.
- Absence: no traffic for 15 minutes (service down?).
- Missing data: metric stops reporting (check agent health).

Notification channels:
- Email, PagerDuty, Slack, SMS, webhook, Cloud Pub/Sub.

Example alert JSON:
```json
{
  "display_name": "High Error Rate",
  "conditions": [{
    "metric": "http.server.requests",
    "filter": "metric.response_code=500",
    "threshold_value": 100,
    "comparison": "COMPARISON_GT",
    "duration": "300s"
  }],
  "notification_channels": ["projects/PROJECT/notificationChannels/12345"]
}
```

## SLI/SLO Monitoring
Monitor Service-Level Indicators (SLI):
- **Availability**: successful requests / total requests.
- **Latency**: p99 latency < 100ms.
- **Error rate**: errors / requests < 0.1%.

Create alerts for SLO violations (e.g., availability < 99.5% over 30 days).

## Log-Based Metrics
Create metrics from log patterns:
- Count logs with `severity=ERROR` → alert if > 10/minute.
- Helpful for infrequent events not captured in app metrics.

## Cost Optimization
- Metric ingestion: pay per time series per month (~$0.01/TS/month).
- Reduce cardinality: avoid high-cardinality labels (user_id, request_id).
- Aggregate at source: compute p95 in app, send one aggregated metric.
- Delete unused custom metrics.

## Best Practices
- Use standard metric names (follow OpenTelemetry conventions).
- Label strategically: include service, environment, endpoint; avoid user-specific IDs.
- Monitor business metrics: user signups, transaction volume, conversion rates.
- Set meaningful alert thresholds (avoid alert fatigue).
- Use incident response integration: alert → auto-create incident → notify on-call.

## Integration with Other Tools
- BigQuery export: historical analysis and trend detection.
- Datadog/New Relic: multi-cloud visibility.
- PagerDuty: incident response automation.
- Slack: team notifications.

## Anti-Patterns
- High-cardinality metrics (unbounded labels) causing cost explosion.
- Alert thresholds too sensitive (false alarms) or too loose (missing issues).
- No correlation with application performance (metrics in isolation).

## Common Troubleshooting
- **No data**: Check agent permissions (monitoring.metricWriter role).
- **High costs**: Review cardinality, delete unused metrics.
- **Alerts not firing**: Check notification channel configuration and alert condition logic.

---

**Last Updated: February 8, 2026**
