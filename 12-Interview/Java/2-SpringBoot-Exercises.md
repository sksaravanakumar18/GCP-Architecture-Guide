# Spring Boot Exercises — Practical Tasks

Exercises focused on Spring Boot microservices, reliability, observability, and common interview topics.

1) Build a RESTful CRUD Service
- Difficulty: Easy-Medium
- Task: Create a Spring Boot application exposing CRUD endpoints for `User` (id, name, email). Use H2 or in-memory DB and write integration tests (`MockMvc`).
- Hints: Use Spring Data JPA, HikariCP, write `@SpringBootTest` and `@WebMvcTest` tests.
- Interview checks: REST best practices, validation, tests, DTO vs entity separation.

2) Global Exception Handling
- Difficulty: Easy
- Task: Implement `@ControllerAdvice` with custom error response body and mapping for validation and database errors.
- Hints: Use `@ExceptionHandler`, structured error DTO, proper HTTP codes.
- Interview checks: error classification and logging, preserving stack traces.

3) Actuator + Custom Health Indicator
- Difficulty: Medium
- Task: Add Spring Boot Actuator and implement a custom `HealthIndicator` that checks DB connectivity and an external API.
- Hints: Secure actuator endpoints in `application-prod.yml` and expose only `health` and `metrics`.
- Interview checks: security of endpoints, meaningful health checks.

4) Idempotent POST and Retry Safety
- Difficulty: Medium
- Task: Implement an idempotent POST API using idempotency keys stored in DB to prevent duplicate processing.
- Hints: Use DB constraint or token table; consider eventual cleanup of tokens.
- Interview checks: idempotency design and race conditions.

5) Integration with Pub/Sub (Local Test)
- Difficulty: Medium
- Task: Implement a simple publisher that sends JSON messages to Pub/Sub and a subscriber endpoint that acknowledges and processes messages.
- Hints: Use `spring-cloud-gcp-starter-pubsub` for simplicity or mock the Pub/Sub client for unit tests.
- Interview checks: ack semantics, message ordering, idempotency.

6) Metrics & Tracing (Micrometer + OpenTelemetry)
- Difficulty: Medium
- Task: Expose custom business metrics (request count, processing time) and add trace spans for external calls.
- Hints: Add Micrometer dependency and configure Prometheus/OpenTelemetry exporter.
- Interview checks: instrumentation strategy and sampling trade-offs.

7) Graceful Shutdown & Readiness/Liveness
- Difficulty: Medium
- Task: Configure graceful shutdown and readiness probe; simulate long-running requests and ensure graceful termination.
- Hints: Use `server.shutdown=graceful` and adjust Kubernetes probes.
- Interview checks: safe shutdown and in-flight request draining.

8) Secure Actuator & Secrets in Secret Manager
- Difficulty: Medium
- Task: Store DB credentials in Secret Manager and fetch them at startup; secure actuator endpoints behind auth.
- Hints: Use Google Secret Manager client and Workload Identity when on GCP.
- Interview checks: secret rotation and least privilege.

9) Performance Tuning — DB Connection Pool
- Difficulty: Medium
- Task: Demonstrate tuning HikariCP for a cloud environment; explain sizing for pool, maxLifetime, and leak detection.
- Hints: Consider Cloud SQL connection limits and number of app replicas.
- Interview checks: reasoning about connection pooling vs scale.

10) Testing Microservice Integration Locally
- Difficulty: Medium
- Task: Provide Docker Compose stack with the service, a mock database, and a mock Pub/Sub emulator for end-to-end tests.
- Hints: Use `testcontainers` or local emulators; write integration tests.
- Interview checks: reproducible tests and CI strategy.

---

Practice tips:
- Submit code with clear README and commands to run tests.
- Demonstrate how you'd deploy to Cloud Run or GKE and what observability you’d add.
- Emphasize idempotency, error handling, and secure endpoints.

**Last Updated: February 8, 2026**
