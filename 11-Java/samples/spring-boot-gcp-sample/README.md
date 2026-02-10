# Spring Boot Sample — Quick Start

A minimal Spring Boot microservice demonstrating best practices with Cloud SQL, Pub/Sub integration, Actuator, testing, and deployment patterns.

## Structure

- `pom.xml`: Maven build with Spring Cloud GCP, Pub/Sub, PostgreSQL, OpenTelemetry, and Testcontainers
- `src/main/java/com/example/gcp/`: Application code (entity, repository, service, controller)
- `src/main/resources/application.yml`: Configuration for dev environment
- `src/test/java/`: Integration tests with MockMvc and Testcontainers

## Quick Start (Local)

### Prerequisites
- Java 17+
- Maven 3.8+
- Docker (for PostgreSQL)

### Steps

1. Start PostgreSQL:
```bash
docker run --name postgres-local -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=gcp_sample -p 5432:5432 -d postgres:15
```

2. Build and run tests:
```bash
mvn clean test
```

3. Run the application:
```bash
mvn spring-boot:run
```

4. Test endpoints:
```bash
# Create user
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"John Doe","email":"john@example.com"}'

# Get all users
curl http://localhost:8080/api/users

# Get health
curl http://localhost:8080/actuator/health

# Get metrics
curl http://localhost:8080/actuator/metrics
```

## Deployment to GCP

### 1. Build Container
```bash
mvn clean package
docker build -t gcr.io/YOUR_PROJECT/spring-boot-sample:latest .
docker push gcr.io/YOUR_PROJECT/spring-boot-sample:latest
```

### 2. Deploy to Cloud Run
```bash
gcloud run deploy spring-boot-sample \
  --image gcr.io/YOUR_PROJECT/spring-boot-sample:latest \
  --region us-central1 \
  --memory 512M \
  --set-env-vars SPRING_CLOUD_GCP_SQL_INSTANCE_CONNECTION_NAME="project:region:instance"
```

### 3. Deploy to GKE
```bash
kubectl apply -f k8s-deployment.yaml
```

## Key Features

- **CRUD REST API**: User management with validation
- **Spring Data JPA**: Database access with transaction support
- **Actuator**: Built-in health, metrics, and threaddump endpoints
- **Testing**: MockMvc integration tests with Testcontainers
- **Observability**: Structured logging, metrics export, OpenTelemetry tracing
- **GCP Integration**: Cloud SQL, Pub/Sub (extensible), Secret Manager support

## Configuration

Edit `src/main/resources/application.yml`:
- Database connection (Cloud SQL socket factory on GCP)
- Actuator endpoints (security-sensitive in prod)
- Logging levels and format

## Testing

Run tests with Testcontainers (automatically spins up PostgreSQL):
```bash
mvn test
```

For integration tests with real Cloud SQL (on GCP):
- Update pom.xml to use Spring Cloud GCP SQL connector
- Configure test profiles

---

**Last Updated: February 8, 2026**
