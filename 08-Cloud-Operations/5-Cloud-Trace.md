# Cloud Trace — Distributed Tracing

## Overview
Collect and visualize distributed traces across microservices. Track request flow end-to-end, identify latency bottlenecks, and correlate with logs and metrics.

## When to use
Use for all microservice architectures: trace requests across services, identify slow dependencies, and correlate with application errors.

## Key Concepts
- Trace: complete request flow across all services (root span).
- Spans: individual operations within a service (method, RPC, DB query).
- Span context: trace_id, span_id, and propagation headers for distributed tracing.
- Latency breakdown: which service/operation is slowest?

## Setup with OpenTelemetry
Add OpenTelemetry Java agent (automatic instrumentation):
```bash
java -javaagent:/path/to/opentelemetry-javaagent.jar \
  -Dotel.exporter.otlp.endpoint=https://cloudtrace.googleapis.com:443 \
  -Dotel.projectid=YOUR_PROJECT \
  -jar app.jar
```

For Spring Boot manual instrumentation:
```xml
<dependency>
  <groupId>io.opentelemetry</groupId>
  <artifactId>opentelemetry-spring-boot-starter</artifactId>
</dependency>
```

## Span Propagation
Propagate trace context across services via HTTP headers:
- `traceparent` header: W3C standard format.
- `x-cloud-trace-context` header: GCP format.

OpenTelemetry automatically handles propagation.

## Custom Spans
Instrument important operations:
```java
Tracer tracer = GlobalTracer.get();
Span span = tracer.startSpan("processPayment");
try {
  // business logic
} finally {
  span.end();
}
```

## Latency Analysis
Cloud Trace dashboard shows:
- Average latency per endpoint.
- Latency percentiles (p50, p95, p99).
- Slowest spans per service.
- Error rates by operation.

## Cost Optimization
- Sample traces: 10% or 1% to reduce costs (adjust sampling rate).
- Only trace expensive operations (external API calls, DB queries).
- Set retention: keep recent traces, archive to BigQuery if needed.

## Best Practices
- Use standard span names: "http.server.request", "db.query".
- Add meaningful attributes: user_id (not as span_id), endpoint, status.
- Trace all critical user flows (checkout, login, payment).
- Set sampling rate appropriate for traffic volume.

## Integration with Logs & Metrics
Correlate via trace_id:
- Logs include trace_id → cross-reference in Cloud Trace.
- Metrics tagged with trace_id → correlate slow traces.

## Common Issues
- **Missing traces**: Check sampling rate, agent configuration, permissions.
- **Incomplete traces**: Ensure all services propagate trace context correctly.
- **High costs**: Reduce sampling rate, trace only expensive operations.

---

**Last Updated: February 8, 2026**
