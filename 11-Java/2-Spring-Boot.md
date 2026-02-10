# Spring Boot — Production Debugging & Resilience

## Overview
Practical Spring Boot runtime guidance: Actuator, health checks, debugging, memory tuning, exception handling, resilience patterns, and production-safe configuration.

## When to use
Apply to services built with Spring Boot (REST APIs, microservices, scheduled jobs) running in containers, VMs, or managed platforms.

## Key Features
- Spring Boot Actuator (health, metrics, thread dumps, HeapDump endpoint)
- Spring Profiles for environment-specific config
- Centralized exception handling via `@ControllerAdvice`
- Integration with Micrometer and OpenTelemetry

## Actuator & Health
- Enable actuator endpoints selectively in production (`management.endpoints.web.exposure.include=health,info,metrics,threaddump,heapdump` guarded by auth).
- Implement readiness and liveness: readiness should fail when app can't serve traffic; liveness should detect stuck states.

Example (application-prod.yml):
```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,threaddump
  endpoint:
    health:
      show-details: when_authenticated
```

## Debugging Spring Boot in Production
- Use Actuator endpoints (metrics, health, threaddump) behind secure access.
- Remote debugging: use JDWP carefully (avoid open ports). Example (attach temporarily):
```text
-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005
```
- Prefer logs + traces + thread dumps over long-lived remote debuggers.

## Handling Memory Issues in Spring Boot
- Use `-XX:+HeapDumpOnOutOfMemoryError` to capture heap on OOM.
- Profile using JFR or async-profiler; compare heap snapshots across versions.
- Pay attention to common Spring sources of leaks: caching beans, static references, large session objects.
- Tune embedded Tomcat/Netty thread pools to avoid unbounded thread growth.

Container-specific JVM flags:
```text
-XX:MaxRAMPercentage=70.0 -XX:+UseG1GC -XX:MaxGCPauseMillis=200
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/tmp/heap.hprof
```

## Exception Handling Patterns
- Use `@ControllerAdvice` with `@ExceptionHandler` for REST controllers to map exceptions to HTTP responses consistently.
- Example:
```java
@ControllerAdvice
public class GlobalExceptionHandler {
  @ExceptionHandler({IllegalArgumentException.class})
  public ResponseEntity<ErrorDto> handleBadRequest(IllegalArgumentException ex) {
    // log and return 400
  }
}
```
- For background workers, wrap handlers to log exceptions, emit metrics and apply retry/backoff strategies for transient errors.

## Resilience & Retries
- Use Resilience4j for circuit breakers, bulkheads, and retries.
- Avoid retries for non-idempotent operations unless guarded by idempotency tokens.

Example Resilience4j usage:
```yaml
resilience4j.retry:
  instances:
    serviceApi:
      maxAttempts: 3
      waitDuration: 500ms
```

## Observability
- Integrate Micrometer (prometheus) and OpenTelemetry for traces and metrics.
- Instrument controllers, important services, and outbound HTTP/DB calls.
- Add correlation IDs via filters and propagate to logs (MDC).

## Security Considerations
- Protect Actuator endpoints with authentication and network controls.
- Mask sensitive info in `management.endpoints.web.exposure.include` and in logs.

## Deployment & Runtime Tips
- Use readiness/liveness probes: readiness checks DB connectivity or downstream dependencies; liveness checks basic thread responsiveness.
- Graceful shutdown: enable `server.shutdown=graceful` and allow time for inflight requests to finish.
- Avoid `-Xmx` > container memory limit; prefer RAM percentage tuning.

## Troubleshooting Checklist
- High CPU: capture flamegraph with async-profiler.
- High memory: get heap dump, analyze retained size in MAT.
- Thread leaks: capture thread dumps, check blocked/waiting threads.
- Unexpected restarts: check OOM and liveness probe failures.

## Examples & Commands
```bash
# capture 3 thread dumps
jstack $PID > thr1.txt; sleep 5; jstack $PID > thr2.txt; sleep 5; jstack $PID > thr3.txt

# start JFR for 120s
jcmd $PID JFR.start name=prod duration=120s filename=/tmp/prod.jfr

# heap dump on demand
jmap -dump:format=b,file=/tmp/heap.hprof $PID
```

## References
- Spring Boot Actuator docs
- Micrometer and Prometheus
- Resilience4j
- OpenTelemetry Java Instrumentation

**Last Updated: February 8, 2026**
