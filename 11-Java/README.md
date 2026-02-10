# Java on GCP — Integration Guide (Java Core + Spring Boot)

This README explains how common GCP concepts integrate with Java and Spring Boot applications in production: authentication, storage, messaging, databases, secrets, observability, CI/CD, and runtime debugging.

## Authentication & Identity
- Application Default Credentials (ADC): libraries use ADC by default. Locally, set `GOOGLE_APPLICATION_CREDENTIALS`; on GCP use Workload Identity / service account attached to the runtime (GKE, Cloud Run, App Engine).
- Prefer Workload Identity for GKE and Workload Identity Federation for external CI systems.
- Grant least-privilege IAM roles to service accounts (e.g., `roles/pubsub.publisher`, `roles/storage.objectAdmin`).

## Configuration Snippets
- Use environment variables in containers and Cloud Run; use `application-{profile}.yml` for Spring Boot.
- Prefer Secret Manager for secrets. Example to fetch secret via Java client:

```java
SecretManagerServiceClient client = SecretManagerServiceClient.create();
SecretVersionName name = SecretVersionName.of(projectId, secretId, "latest");
AccessSecretVersionResponse resp = client.accessSecretVersion(name);
String secret = resp.getPayload().getData().toStringUtf8();
```

## Cloud SQL (JDBC)
- Use the Cloud SQL JDBC Socket Factory or the native connector when deploying to GCP.
- Example `application.yml` snippet for PostgreSQL using socket factory:

```yaml
spring:
  datasource:
    url: jdbc:postgresql:///<DB_NAME>
    username: user
    password: ${DB_PASSWORD}

cloudsql:
  instance-connection-name: project:region:instance
```

- For Cloud Run/GKE, set the `INSTANCE_CONNECTION_NAME` environment variable and use the socket factory dependency.

## Pub/Sub (Eventing)
- Use `spring-cloud-gcp-starter-pubsub` or the Google Cloud Pub/Sub client.
- For push subscribers, use HTTPS endpoints behind authentication and verify messages.
- For pull subscribers, use background worker threads with ack deadlines and idempotency.

Maven dependency (Pub/Sub starter):
```xml
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-gcp-starter-pubsub</artifactId>
</dependency>
```

## Cloud Storage (Blobs)
- Use the `google-cloud-storage` client for streaming upload/download.
- Store large files in Cloud Storage and keep metadata in DB.

## Caching & In-Memory
- Use Memorystore (Redis) for distributed caches; use Lettuce/Jedis clients.
- Avoid unbounded local caches; configure size limits and TTLs (Caffeine recommended for local L1 caches).

## NoSQL & SQL Databases
- Firestore: use Cloud Firestore client libraries for document workloads.
- Bigtable: use HBase client or Bigtable client for wide-column workloads.
- Spanner: use the Spanner client for globally consistent transactions.
- Cloud SQL: use JDBC + connection pooling (HikariCP). In Kubernetes keep pools modest and rely on Cloud SQL connection limits.

## Secret Management & KMS
- Use Secret Manager for application secrets and rotate regularly.
- For envelope encryption, use Cloud KMS to encrypt keys; store encrypted keys in Secret Manager or secure config.

## Observability (Logging, Metrics, Traces, Profiling)
- Logging: use Cloud Logging (Logback appender) or export structured JSON logs; include correlation IDs and trace IDs.
- Metrics: use Micrometer with Cloud Monitoring (via OpenTelemetry or Stackdriver bridge). Expose `/actuator/metrics`.
- Tracing: instrument via OpenTelemetry or Cloud Trace agent; propagate trace ids through headers.
- Profiling & Debugging: enable Cloud Profiler and Cloud Debugger agents in production for low-overhead sampling and live debugging.

Quick enable example (attach agent JVM flags):
```text
-javaagent:/path/to/opentelemetry-javaagent.jar \
-Dcom.google.cloud.trace.enabled=true \
-Dspring.profiles.active=prod
```

## Error Reporting & Alerts
- Use Error Reporting (Cloud Operations) to capture unhandled exceptions from logs.
- Create alerting policies on error rate, high GC pause time, OOM, and high CPU.

## CI/CD & Artifact Management
- Build with Maven/Gradle, store artifacts in Artifact Registry, and use Cloud Build for pipelines.
- Example pipeline steps: build -> test -> containerize -> push image -> deploy to Cloud Run/GKE.

## Deployment Targets & Runtime Considerations
- Cloud Run: ideal for stateless Spring Boot (scale-to-zero). Use a VPC connector for private resources.
- GKE: for more control, stateful or complex topologies; use Workload Identity for SA auth.
- App Engine: easy managed platform for standard web apps; use standard runtime constraints.

## Runtime Debugging & Memory Guidance (GCP-specific)
- Use Cloud Profiler to locate CPU and allocation hotspots; view flamegraphs in Cloud Console.
- Use Cloud Debugger to capture stack snapshots without stopping the app.
- Export GC logs and Cloud Monitoring metrics to detect memory pressure and set alerts for high heap usage.
- For containerized deployments, prefer `-XX:MaxRAMPercentage` JVM flag and set Kubernetes memory limits to match.

## Networking & Security
- Use VPC Service Controls for sensitive data perimeters.
- Use Private Google Access and Serverless VPC Access connectors to access VPC-only resources from Cloud Run.
- Limit egress and use firewall rules for GKE clusters.

## Common Patterns & Examples
- Pub/Sub-driven microservice: Pub/Sub topic -> Cloud Run service (pull) -> process -> write to Cloud Storage/BigQuery.
- Scheduled jobs: Cloud Scheduler -> Pub/Sub -> Spring Boot worker (Cloud Run/GKE) to run ETL jobs.
- Background tasks: Cloud Tasks for reliable async work with retries and rate-limiting.

## Useful Libraries & Dependencies
- `com.google.cloud:google-cloud-logging-logback`
- `com.google.cloud:google-cloud-secretmanager`
- `com.google.cloud:google-cloud-pubsub`
- `org.springframework.cloud:spring-cloud-gcp-starter` (when using Spring Cloud GCP)
- OpenTelemetry Java agent for unified tracing

## Best Practices
- Use Workload Identity and minimal IAM roles.
- Keep secrets out of code; use Secret Manager and IAM to control access.
- Instrument with OpenTelemetry for traces and metrics.
- Do not enable debug ports persistently in production; attach Cloud Debugger when needed.
- Configure readiness and liveness probes and graceful shutdown.

---

**Last Updated: February 8, 2026**
