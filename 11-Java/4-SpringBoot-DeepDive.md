# Spring Boot Deep Dive — Comprehensive Topics

This document expands on Spring Boot internals, production patterns, testing, observability, security, and deployment considerations.

## 1. Dependency Injection & Bean Lifecycle
- DI basics: constructor vs field vs setter injection; prefer constructor injection for testability.
- Bean scopes: `singleton`, `prototype`, `request`, `session`, `application`.
- Lifecycle callbacks: `@PostConstruct`, `@PreDestroy`, `SmartLifecycle`, `DisposableBean`.
- Lazy initialization and conditional beans (`@ConditionalOnProperty`, `@ConditionalOnClass`).

## 2. Auto-Configuration & Starters
- How auto-configuration works: `@EnableAutoConfiguration`, `spring.factories` (Spring Boot 2) or `spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (Boot 3), and `@Conditional` annotations.
- Creating custom starter modules and auto-configuration.

## 3. Web Layer & REST
- Controllers: `@Controller`, `@RestController`, request mapping and content negotiation.
- Filters, Interceptors, and `HandlerMethodArgumentResolver` for cross-cutting concerns.
- Exception handling: `@ControllerAdvice`, `@ExceptionHandler` and consistent error payloads.
- Validation: `javax.validation` (Bean Validation) with `@Valid` and custom validators.

## 4. Data Access & Transactions
- Spring Data JPA basics: repositories, query methods, pagination.
- Connection pooling: HikariCP tuning (`maximumPoolSize`, `maxLifetime`, `connectionTimeout`).
- Transactions: `@Transactional` propagation, isolation levels, rollback rules, and transactional boundaries.
- Optimistic vs pessimistic locking.

## 5. Security
- Spring Security fundamentals: filter chain, `AuthenticationManager`, `UserDetailsService`.
- OAuth2 & OIDC: resource servers vs client, JWT validation.
- CSRF, CORS, method-level security (`@PreAuthorize`).

## 6. Actuator & Health
- Built-in endpoints: `health`, `metrics`, `info`, `env`, `threaddump`, `heapdump`.
- Custom `HealthIndicator` and `HealthContributor` implementations.
- Secure actuator endpoints: restrict to admin networks or require auth.

## 7. Observability & Metrics
- Micrometer: counters, gauges, timers; bind to Prometheus or Cloud Monitoring.
- Tracing: instrument with OpenTelemetry/Brave; create spans for entry/exit and important business operations.
- Correlate logs, metrics, and traces via trace_id and correlation_id.

## 8. Resilience Patterns
- Resilience4j: retries, circuit breakers, bulkheads, rate limiters.
- Bulkhead patterns: limit concurrent threads for external calls to avoid cascading failures.
- Idempotency: design for retries using idempotency keys and idempotent APIs.

## 9. Messaging & Integration
- Pub/Sub/Kafka integration patterns: consumer groups, partitioning, ordering (use message keys), ack semantics.
- Use Spring Cloud Stream for binding abstractions or native clients for fine-grained control.
- Retry and dead-letter handling strategies.

## 10. Testing Strategies
- Unit tests: `@ExtendWith(SpringExtension.class)` and Mockito for mocks.
- Slice tests: `@WebMvcTest`, `@DataJpaTest` for fast focused tests.
- Integration tests: `@SpringBootTest` with Testcontainers or emulators.
- Contract and consumer-driven tests for microservices (Pact).

## 11. Configuration & Profiles
- Externalize config: `application.yml`, env vars, and property sources.
- Profiles: `dev`, `test`, `prod`; use `@Profile` and `spring.profiles.active`.
- Configuration properties binding: `@ConfigurationProperties` with validation.

## 12. Deployment, Containers & Cloud
- Containerization: set JVM flags for containers (MaxRAMPercentage), small JRE images, layered jars for faster builds.
- Cloud Run: stateless services, scale-to-zero caveats (cold starts), use min-instances for latency-sensitive apps.
- GKE: more control, use horizontal pod autoscaler and resource requests/limits.
- CI/CD: build -> test -> containerize -> push -> deploy; use Artifact Registry and Cloud Build on GCP.

## 13. Performance Tuning
- Threading: tune server thread pool (`server.tomcat.threads.max` or Netty equivalents).
- DB tuning: indexes, batch inserts, proper use of pagination and streaming queries.
- Caching: local (Caffeine) + distributed (Redis/Memorystore). Cache eviction & TTL strategy.

## 14. Exception Handling & Observability
- Global handlers for consistent error responses, structured error logs, and error metrics.
- Emit sufficient context (correlation IDs) and avoid logging sensitive data.

## 15. Graceful Shutdown & Lifecycle
- Enable graceful shutdown (`server.shutdown=graceful`), hook into `SmartLifecycle` for background jobs, and ensure readiness/liveness probes work with draining.

## 16. Security & Secrets
- Store secrets in Secret Manager; use Workload Identity to access.
- Do not commit secrets; rotate regularly and test rotation.

## 17. Migration & Upgrades
- Migration strategies for major Spring or Java upgrades: test classpath, check breaking changes, upgrade dependencies incrementally, use compatibility modules.

## 18. Common Pitfalls
- Exposing actuator endpoints without auth.
- Using blocking libraries in reactive stacks.
- Unbounded thread pools and caches.
- Excessive allocations leading to GC pressure.

## 19. Recommended Study Exercises
- Build a resilient microservice: REST + DB + Pub/Sub + metrics + tracing + health checks.
- Add fault injection to test circuit breakers and bulkheads.
- Set up CI with integration tests using Testcontainers.

---

**Last Updated: February 8, 2026**
