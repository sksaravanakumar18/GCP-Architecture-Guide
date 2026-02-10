# Error Reporting — Automated Error Aggregation

## Overview
Automatically collect, aggregate, and group application errors. Get alerts when new error types appear and track error trends over time.

## When to use
Use for all production applications: aggregate exceptions and errors, get immediate notifications, and track resolution progress.

## Key Concepts
- Error groups: automatically clusters similar errors by stack trace.
- Error rate: errors per minute, trend chart.
- Resolved errors: mark errors as fixed (verify in next build).
- Error context: stack trace, request context, user info, timestamp.

## Setup
Error Reporting automatically ingests from:
- Cloud Logging (parse ERROR level logs).
- App Engine standard/flexible.
- Cloud Functions.
- Custom applications (via logging libraries or API).

No explicit setup required if using Cloud Logging.

## Sending Custom Errors
Send errors to Cloud Error Reporting API:
```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  https://clouderrorreporting.googleapis.com/v1beta1/projects/PROJECT_ID/events:report \
  -d '{
    "message": "Request failed: 500 Internal Server Error",
    "context": {
      "reportLocation": {
        "filePath": "com/example/UserService.java",
        "lineNumber": 42,
        "functionName": "getUserById"
      }
    }
  }'
```

For Java, use client library:
```java
ErrorReportingClient errorClient = ErrorReportingClient.create();
ErrorContext context = ErrorContext.newBuilder()
    .setSourceLocation(SourceLocation.newBuilder()
        .setFilePath("UserService.java")
        .setLineNumber(42)
        .setFunctionName("getUserById")
        .build())
    .build();

ReportedErrorEvent event = ReportedErrorEvent.newBuilder()
    .setMessage("Request failed: 500")
    .setContext(context)
    .build();

errorClient.reportErrorEvent(projectName, event);
```

## Error Grouping
Error Reporting automatically groups similar errors:
- By stack trace pattern (ignores dynamic parts like URLs, IDs).
- Shows aggregate error rate, first occurrence, last occurrence.

## Tracking & Resolution
Mark errors as resolved when deployed:
- Set `status: RESOLVED` in Error Reporting.
- Verify in next deploy that error rate drops.
- Re-open if error reappears.

## Alerts
Enable alerts for:
- New error types (not previously seen).
- Error rate spike (> 10x normal).
- First occurrence of critical errors.

Configure notifications: email, Slack, PagerDuty.

## Cost Optimization
- Error Reporting is free (limits apply for very high volumes).
- Filter noisy errors in Cloud Logging (e.g., health check failures).

## Best Practices
- Use meaningful error messages (not generic "Error").
- Include context: user_id, operation, relevant state.
- Keep error messages consistent (avoid dynamic text for grouping).
- Review error trends weekly; prioritize high-frequency errors.

---

**Last Updated: February 8, 2026**
