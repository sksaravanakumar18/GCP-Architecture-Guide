# Cloud Logging — Log Aggregation & Analysis

## Overview
Centralized log aggregation, retention, and querying for all GCP resources. Store, filter, search, and analyze logs from applications, infrastructure, and audit trails.

## When to use
Use for all production systems: collect app logs, infrastructure logs, and audit logs; centralize for compliance, debugging, and observability.

## Key Concepts
- Log entries: structured JSON logs with severity, resource type, labels, trace ID.
- Log sinks: forward logs to BigQuery, Cloud Storage, Pub/Sub, or other projects for retention or analysis.
- Log exclusions: filter out noisy logs (e.g., health checks) to reduce ingestion costs.
- Log-based metrics: create metrics from log patterns (e.g., error rate).
- Query language: Cloud Logging query syntax for filtering.

## Setup & Configuration
Enable Cloud Logging on GKE, Cloud Run, Compute Engine, App Engine — libraries automatically emit logs.

For Spring Boot via Logback:
```xml
<dependency>
  <groupId>com.google.cloud</groupId>
  <artifactId>google-cloud-logging-logback</artifactId>
</dependency>
```

Configure application.yml:
```yaml
logging:
  level:
    root: INFO
  config: classpath:logback-spring.xml
```

## Structured Logging (Best Practice)
Emit JSON logs with correlation IDs and trace IDs:
```json
{
  "timestamp": "2026-02-08T10:00:00Z",
  "severity": "ERROR",
  "message": "Request failed",
  "trace": "project/traces/abc123",
  "spanId": "span456",
  "correlation_id": "req-789",
  "user_id": "user123",
  "service": "api-v2"
}
```

## Log Ingestion & Retention
- Default retention: 30 days in Logs Viewer, 90 days in Cloud Storage.
- Sink to BigQuery for long-term analysis (partition and cluster for performance).
- Set retention policies: keep sensitive logs shorter, archive historical logs to Storage.

## Querying & Filtering
Cloud Logging query syntax examples:
```
severity=ERROR
resource.type=gke_container
jsonPayload.error_code=500
timestamp >= "2026-02-08T10:00:00Z"
trace="projects/PROJECT_ID/traces/TRACE_ID"
```

## Log-Based Metrics
Create metrics from log patterns:
- Example: count ERROR severity logs per minute → alert if > threshold.
- Use for custom alerts before they appear in application metrics.

## Cost Optimization
- Exclude low-value logs: health checks, info-level logs in non-prod.
- Use log exclusion filters: `severity!=INFO AND resource.type!=api`
- Archive to Cloud Storage (Nearline/Coldline) for compliance retention.
- Use log-based metrics instead of application metrics for infrequent events.

## Privacy & Compliance
- Redact PII: use log processors or BigQuery ML to mask emails, credit cards.
- Audit logs: automatically collect admin activity and data access logs.
- Access control: use IAM to restrict who can read logs (per resource, per project).

## Best Practices
- Emit correlation IDs in all logs for request tracing.
- Use severity levels correctly (DEBUG, INFO, WARNING, ERROR, CRITICAL).
- Avoid logging secrets; use Secret Manager instead.
- Monitor log volume; set up quotas and exclusions.
- Export to BigQuery for long-term analysis and compliance audits.

## Anti-Patterns
- Logging secrets or PII (passwords, credit cards, emails).
- No correlation IDs (impossible to trace requests).
- Logging every line of code (noise, high cost).

## Integration Examples
- Java/Spring: Logback appender to Cloud Logging.
- Python: Python logging handler.
- Pub/Sub triggered workflows: subscribe to ERROR logs → notify team.
- BigQuery sink: query logs with SQL, create dashboards, run analysis.

## Common Troubleshooting
- **Missing logs**: Check service account IAM (logging.logWriter role).
- **High costs**: Review exclusion filters, lower retention for non-prod.
- **Slow queries**: Partition and cluster BigQuery sink, use log exclusions.

---

**Last Updated: February 8, 2026**
