# Java Core — Production Runtime Guide

## Overview
A concise, practical guide for Java runtime operations in production: debugging, diagnosing memory issues, exception handling, observability, and safe JVM configuration.

## When to use
Use these recommendations for JVM-based services running in containers, VMs, or on-premise where reliability, observability, and predictable performance are required.

## Key Concepts
- JVM process model (heap, metaspace, native memory, threads)
- Garbage collectors (G1, ZGC, Shenandoah) and tuning basics
- Heap dumps, thread dumps, and flamegraphs
- Structured logging and correlation IDs

## Tooling & Diagnostics
- `jstack` — thread dumps
- `jmap` — heap statistics and dumps
- `jcmd` — diagnostic commands (GC, VM, thread, heap)
- `jstat` — GC statistics
- `jinfo` — JVM flags
- `jfr`/Java Flight Recorder — low-overhead profiling
- `async-profiler` / `perf` — flamegraphs
- VisualVM / Mission Control — GUI analysis

## Debugging in Production
1. Prefer non-invasive methods first (metrics, logs, traces).
2. Use `jcmd GC.heap_info` and `jstat` to inspect GC behavior.
3. Capture thread dumps with `jstack -l <pid>` (3 samples 5s apart) to identify deadlocks or stuck threads.
4. Enable low-overhead profiling with JFR: `jcmd <pid> JFR.start name=prod duration=60s filename=/tmp/prod.jfr`
5. For interactive heap inspection, capture a heap dump: `jmap -dump:format=b,file=/tmp/heap.hprof <pid>` and analyze with Eclipse MAT.
6. Use flamegraphs via `async-profiler` to find CPU hotspots.

Commands examples:
```bash
# 3 thread dumps, 5s apart
for i in 1 2 3; do jstack -l $PID > /tmp/threaddump_$i.txt; sleep 5; done

# start JFR (requires appropriate JVM flags or dynamic attach)
jcmd $PID JFR.start name=profile settings=profile filename=/tmp/prod.jfr

# heap dump on demand
jmap -dump:format=b,file=/tmp/heap.hprof $PID
```

## Handling Memory Issues
- Symptoms: OOM (OutOfMemoryError), long GC pauses, frequent Full GCs, high native memory usage.
- Steps:
  1. Confirm OOM type from logs (Java heap, PermGen/Metaspace, or native).
  2. Capture GC logs: start JVM with `-Xlog:gc*:file=/var/log/gc.log:time,level,tags` (JDK11+) or `-XX:+PrintGCDetails -Xloggc:/var/log/gc.log -XX:+PrintGCDateStamps`.
  3. Analyze heap dumps with Eclipse MAT to find memory leak suspects (dominators, retained sets).
  4. Check native memory (libraries, direct buffers) with `jcmd VM.native_memory summary`.
  5. Tune heap size: set `-Xms`/`-Xmx` conservatively; in containers prefer `-XX:MaxRAMPercentage=75.0`.
  6. Configure GC choice: G1 is default and generally good; consider ZGC/Shenandoah for very large heaps and low-pause needs.

Best practices:
- Set `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/tmp/heapdump.hprof` for post-mortem.
- Avoid unbounded caches; use size-limited caches (Caffeine) and eviction policies.
- Monitor `Metaspace` growth; set `-XX:MaxMetaspaceSize` if necessary.
- Profile native memory when using JNI or off-heap buffers.

## Exception Handling at Runtime
- Centralize exception handling where possible (entry points, messaging handlers, web controllers).
- For services: use retry patterns for transient errors, but avoid retriable loops for non-idempotent actions.
- Classify exceptions: transient vs permanent vs operational.
- Preserve original exceptions (cause) when wrapping to avoid losing stack traces.

Example best-practice:
- At top-level worker/controller, catch unexpected exceptions, log structured error with correlation ID, increment error metric, and decide whether to retry or fail fast.

## Observability & Logging
- Structured logs (JSON) with keys: timestamp, level, service, correlation_id, trace_id, span_id, error_code, message.
- Correlation IDs: propagate via MDC (Logback/Log4j) or request headers.
- Emit metrics for: GC pause time, heap usage, thread count, handle count, CPU, request latencies, error rates.
- Integrate with tracing (OpenTelemetry) for distributed traces.

## Production JVM Flags (recommended baseline)
- Recommended minimal flags:
```text
-Xms512m -Xmx1024m -XX:+UseG1GC -XX:MaxGCPauseMillis=200 \
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/var/log/heap.hprof \
-XX:+ExitOnOutOfMemoryError
```
- In container environments (K8s): use `-XX:MaxRAMPercentage=75.0` instead of fixed `-Xmx` unless you set limits precisely.

## Crash Recovery & Safety
- Use `ExitOnOutOfMemoryError` to let orchestrator restart unhealthy JVMs rather than hang in bad state.
- Set liveness/readiness probes to detect hung states: readiness depends on accepting traffic; liveness restarts the container.

## Common Runtime Anti-Patterns
- Logging suppressed exceptions (losing stack traces).
- Using unlimited in-memory caches without eviction.
- Long GC pauses due to undersized heap or poor GC configuration.
- Running in container without setting JVM container-awareness flags.

## Quick Remediation Checklist
- Check logs for `OutOfMemoryError` and GC logs.
- Capture thread dumps (3 samples) and heap dump.
- Analyze heap with MAT; look for large retained size classes.
- Check for native memory growth via `jcmd VM.native_memory`.
- Restart with conservative JVM memory flags and monitor.

## References
- Java Flight Recorder (JFR)
- Eclipse MAT (Memory Analyzer)
- Async-profiler (flamegraphs)
- OpenTelemetry Java Instrumentation

**Last Updated: February 8, 2026**
