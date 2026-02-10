# Java Deep Dive — Comprehensive Topics

This deep-dive expands on core Java topics interviewers and senior engineers expect. Each section includes key concepts, practical guidance, pitfalls, and quick examples or commands where applicable.

## 1. Collections & Data Structures
- Core interfaces: `List`, `Set`, `Map`, `Queue`, `Deque`.
- Implementations: `ArrayList` (fast random access), `LinkedList` (fast insert/remove), `HashMap` (amortized O(1) lookup), `TreeMap` (sorted), `ConcurrentHashMap` (thread-safe, lock-striping / per-bin CAS operations).
- When to use: use `ArrayList` for dynamic arrays with few middle inserts; `LinkedList` rarely recommended in modern apps; prefer `ArrayDeque` for stacks/queues.
- HashMap internals: buckets, resize threshold, load factor, collision chains and treeification (since Java 8 when bucket length > TREEIFY_THRESHOLD).
- Memory/time tradeoffs and iteration ordering.

## 2. Concurrency & Multithreading
- Thread basics: `Thread`, `Runnable`, `Callable`, `ExecutorService`, `ForkJoinPool`.
- Concurrency constructs: `synchronized`, `Lock` (`ReentrantLock`), `volatile`, `Atomic*` classes, `Semaphore`, `CountDownLatch`, `CyclicBarrier`, `Phaser`.
- Executors: fixed pool, cached pool, scheduled pool; prefer `Executors.newFixedThreadPool()` with bounded queues for server workloads.
- `CompletableFuture` for async pipelines: composition, combining, exception handling, and non-blocking transforms.
- Concurrency pitfalls: deadlocks, livelocks, starvation, visibility issues.
- Java Memory Model: happens-before, `volatile` semantics, safe publication patterns.

## 3. Synchronization Patterns & Performance
- Use `ConcurrentHashMap` instead of synchronized maps for throughput.
- Prefer `LongAdder` over `AtomicLong` under high contention.
- Minimize lock scope; prefer lock-free / optimistic designs where appropriate.
- Use thread confinement and immutable objects where possible.

## 4. Garbage Collection & Memory Management
- Heap layout: Young (eden + survivor), Old (tenured), Metaspace (class metadata), Native memory.
- GC algorithms: Serial, Parallel, CMS (deprecated), G1 (default), ZGC, Shenandoah. Trade-offs: throughput vs latency vs footprint.
- GC logs and monitoring: enable `-Xlog:gc*` (JDK11+) and analyze with tools (GCEasy, GCViewer). Use `jstat -gc` for live stats.
- OOM types: Java heap OOM, Metaspace OOM, Native OOM. Capture heap dumps (`jmap -dump`) and analyze with Eclipse MAT (dominators, leak suspects).
- Tuning basics: proper sizing (`-Xms`/`-Xmx`), `MaxRAMPercentage` for containers, `-XX:MaxGCPauseMillis` for pause targets.

## 5. JVM Internals & Performance
- Classloading: bootstrap/system/app classloaders, classloader leaks (common in long-running app servers/containers).
- JIT compilation & warm-up: tiered compilation, method inlining, escape analysis — affects performance in short-lived processes.
- Profiling: Java Flight Recorder (JFR), async-profiler, VisualVM, Mission Control.
- Common performance improvements: reduce allocations, reuse buffers, avoid autoboxing hot paths, optimize hotspot methods.

## 6. I/O and Networking
- Blocking IO (streams, sockets) vs NIO (non-blocking, selectors) vs asynchronous IO (NIO.2, `AsynchronousSocketChannel`).
- Prefer streaming and backpressure-aware libraries for network services (Reactive Streams for high concurrency).
- File I/O: `Files.newInputStream`, memory-mapped IO for large sequential reads.

## 7. Serialization & Data Formats
- Common formats: JSON (Jackson/Gson), Protobuf, Avro, Thrift.
- Use schema-based binary formats (Protobuf/Avro) for performance and compatibility in large systems.
- Security: avoid Java native serialization for untrusted data; use explicit serializers.

## 8. Design Patterns & Architecture
- Important patterns: Factory, Builder, Singleton (prefer `enum`), Strategy, Adapter, Observer, Dependency Injection.
- Layered architecture: controller -> service -> repository; keep boundaries clear and testable.
- Microservices patterns: circuit breakers, bulkheads, sagas, event sourcing (where appropriate).

## 9. Testing & Quality
- Unit tests: JUnit 5, Mockito/MockK for mocks, AssertJ for fluent assertions.
- Integration tests: `@SpringBootTest`, Testcontainers for DB/emulator dependencies.
- Property-based testing and contract testing for APIs.
- CI: run fast unit tests on PRs, slower integration tests in pipeline stages.

## 10. Build Tooling & Dependency Management
- Maven vs Gradle: dependency scopes, BOMs (importing Bill of Materials), reproducible builds.
- Shade vs layered images for containers; use minimal runtime images (Distroless, JRE slim).

## 11. Security
- Secure coding: validate inputs, avoid SQL injection (use prepared statements / parameterized queries), avoid leaking secrets in logs.
- Authentication/Authorization: JWT, OAuth2, roles, principle of least privilege.
- Dependencies: use dependency scanning (Snyk/Dependabot) and keep libs updated.

## 12. Reactive Programming
- Reactive Streams, Project Reactor, RxJava: backpressure, non-blocking IO, event loops.
- When to use: high-concurrency I/O-bound services; otherwise prefer simpler imperative models.

## 13. Modules & Packaging
- JAR layout, multi-module projects, Java Platform Module System (JPMS) basics and when to avoid complexity.
- Container packaging: multi-stage Docker builds, clean classpath, small image sizes.

## 14. Observability & Instrumentation
- Metrics: Micrometer; expose Prometheus metrics.
- Tracing: OpenTelemetry, propagate trace ids in headers, correlate logs/traces/metrics.
- Logging: structured logs (JSON), correlation IDs via MDC.

## 15. Debugging & Production Troubleshooting
- Thread dumps (`jstack`), heap dumps (`jmap`), native memory (`jcmd VM.native_memory`), JFR for low-overhead sampling.
- Flamegraphs: async-profiler to identify CPU hot-spots.
- Production-safe debugging: Cloud Debugger, snapshotting, avoid enabling JDWP persistently.

## 16. Best Practices & Coding Standards
- Prefer immutability where possible, small methods, single responsibility.
- Fail-fast and validate inputs early.
- Use feature flags and gradual rollouts for risky changes.

## 17. Common Interview Questions (overview)
- Explain `ConcurrentHashMap` internals.
- How does the JVM garbage collector work (G1 vs ZGC)?
- Implement LRU cache in O(1).
- Diagnose a memory leak with heap dumps and MAT.

---

**Last Updated: February 8, 2026**
