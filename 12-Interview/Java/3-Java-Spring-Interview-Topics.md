# Java & Spring Boot Interview Topics — Focus Guide

This file lists high-impact topics to focus on, with suggested depth and sample questions.

Java Core — High Priority
- Collections: ArrayList vs LinkedList, HashMap internals, concurrent collections.
  - Sample Q: "How does HashMap handle collisions? What's the complexity of get/put?"
- Concurrency & Multithreading: Thread creation, synchronization, volatile, `ConcurrentHashMap`, `ExecutorService`, `CompletableFuture`.
  - Sample Q: "Explain happens-before and volatile semantics. When do you use `synchronized` vs `Lock`?"
- Memory Model & GC: Heap vs metaspace, GC algorithms (G1, ZGC), GC logs, tuning basics.
  - Sample Q: "What causes `OutOfMemoryError: Metaspace` and how to diagnose it?"
- JVM Internals & Performance: Classloading, JIT, escape analysis, profiling (JFR, async-profiler).
  - Sample Q: "How does JIT warm-up affect performance?"
- Streams & Functional Programming: Map/flatMap, parallel streams, side-effects.
  - Sample Q: "When are parallel streams a bad idea?"
- I/O & NIO: Blocking vs non-blocking IO, ByteBuffer, selectors.
- Design Patterns & OOP: Singleton, Factory, Strategy, Observer, Dependency Injection.
- Testing: JUnit 5, Mockito, integration testing approaches.

Spring Boot — High Priority
- Dependency Injection & Autowiring: Bean scopes, lifecycle, `@Configuration` vs `@Component`.
  - Sample Q: "How does Spring resolve bean dependencies and handle circular dependencies?"
- Auto-configuration & Starters: How Spring Boot discovers and configures beans.
  - Sample Q: "How does `@ConditionalOnClass` work?"
- Data Access: Spring Data JPA, transactions, isolation levels, `@Transactional` propagation.
  - Sample Q: "Explain `REQUIRED` vs `REQUIRES_NEW`."
- Web Layer: Controllers, filters, interceptors, exception handling (`@ControllerAdvice`).
- Actuator & Observability: Health indicators, metrics, tracing, endpoint security.
- Security: Spring Security basics, stateless JWT vs session, CSRF, OAuth2 basics.
- Messaging: Integration with Pub/Sub/Kafka, consumer ack semantics, retries.
- Testing Spring Boot: `@WebMvcTest`, `@SpringBootTest`, test slices, MockMvc.
- Resilience: Circuit breakers, retries, bulkhead patterns (Resilience4j).

Architecture & System Design (Mid Priority)
- Microservices patterns: service discovery, API gateway, database-per-service, saga patterns.
- Caching strategies: L1/L2 cache, cache invalidation, distributed caches.
- Scalability & Reliability: load balancing, autoscaling, blue-green/canary deployments.

GCP-specific (High Priority for cloud roles)
- Authentication: Workload Identity, Service Accounts, ADC.
- Cloud SQL connection patterns (Socket Factory, connection pooling) and limits.
- Pub/Sub semantics, pull vs push, ack deadlines and ordering.
- Secret Manager and KMS usage patterns.
- Cloud Run vs GKE deployment trade-offs and runtime constraints.
- Observability: Cloud Monitoring, Cloud Trace, Cloud Profiler usage for Java apps.

Interview Preparation Actions
- Build and document a small Spring Boot service that uses Pub/Sub and Cloud SQL; include tests and a Dockerfile.
- Practice whiteboard/system-design answers for caching and scaling session data.
- Walk through a memory-leak debugging scenario end-to-end (logs → thread dumps → heap dump → MAT).
- Time-box coding exercises and practice explaining trade-offs clearly.

**Last Updated: February 8, 2026**
