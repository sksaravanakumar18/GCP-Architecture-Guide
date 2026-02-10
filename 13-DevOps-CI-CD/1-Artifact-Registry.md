# Artifact Registry — Container & Package Repository

## Overview
Managed artifact repository for Docker images, Java/Python/Node packages, and Helm charts. Store, manage versioning, and distribute artifacts across teams and regions.

## When to use
Use for all containerized and package-based deployments: store built images, manage versions, scan for vulnerabilities, and authenticate access.

## Key Concepts
- Repositories: store images, packages, or Helm charts by type.
- Docker images: store and pull from Cloud Run, GKE, Compute Engine.
- Package repositories: Maven, npm, Python (pip), NuGet, APT, Yum.
- Versions: tag images (v1.0, latest), track immutable builds.
- IAM: fine-grained access control per repository or artifact.
- Scanning: automated vulnerability scanning (software supply chain).

## Setup
Create repository in Artifact Registry:
```bash
gcloud artifacts repositories create my-repo \
  --repository-format=docker \
  --location=us-central1 \
  --description="Docker images"
```

Configure Docker authentication:
```bash
gcloud auth configure-docker us-central1-docker.pkg.dev
```

## Building & Pushing Images
Build with Cloud Build:
```bash
gcloud builds submit --region=us-central1 --tag=us-central1-docker.pkg.dev/PROJECT/my-repo/app:latest
```

Or build locally and push:
```bash
docker build -t us-central1-docker.pkg.dev/PROJECT/my-repo/app:1.0.0 .
docker push us-central1-docker.pkg.dev/PROJECT/my-repo/app:1.0.0
```

## Pulling Images
From GKE or Cloud Run:
```yaml
image: us-central1-docker.pkg.dev/PROJECT/my-repo/app:1.0.0
imagePullPolicy: IfNotPresent
```

GKE automatically authenticates using Workload Identity.

## Vulnerability Scanning
Enable scanning during build or on-demand:
```bash
gcloud artifacts scan IMAGE_URL
```

View scan results:
```bash
gcloud container images describe us-central1-docker.pkg.dev/PROJECT/my-repo/app:1.0.0 --show-package-vulnerability
```

Set up Binary Authorization to enforce scanning:
- Only deploy images that pass vulnerability scans.

## Package Repository (Maven, npm, Python)
Maven repository example:
```bash
gcloud artifacts repositories create maven-repo \
  --repository-format=maven \
  --location=us-central1
```

Configure Maven settings.xml:
```xml
<repository>
  <id>artifact-registry</id>
  <url>https://us-central1-maven.pkg.dev/PROJECT/maven-repo</url>
</repository>
```

Publish artifact:
```bash
mvn deploy
```

## Versioning & Immutability
- Use semantic versioning: 1.0.0, 1.1.0-beta, etc.
- Mark images immutable after build to prevent accidental overwrites.
- Keep `latest` tag for quick reference; always specify explicit versions for prod.

## Access Control
Grant repository access via IAM:
```bash
gcloud artifacts repositories add-iam-policy-binding my-repo \
  --location=us-central1 \
  --member=serviceAccount:app-sa@PROJECT.iam.gserviceaccount.com \
  --role=roles/artifactregistry.reader
```

## Retention Policies
Set cleanup policies to delete old images:
```bash
gcloud artifacts repositories update my-repo \
  --location=us-central1 \
  --cleanup-policy=DELETE \
  --cleanup-policy-condition-newer-than=100 \
  --cleanup-policy-condition-tag-state=UNTAGGED
```

## Cost Optimization
- Delete unused images and packages regularly.
- Use multi-region replication only if needed.
- Store only production-ready builds; clean up dev/staging artifacts.

## Best Practices
- Use explicit versions; avoid relying on `latest` in production.
- Enable vulnerability scanning and Binary Authorization.
- Automate builds with Cloud Build.
- Use meaningful tags: v1.0.0, v1.0.0-rc1, git-sha, or branch-name.
- Scan images before deployment; fail builds for critical vulnerabilities.

## Integration with CI/CD
Cloud Build automatically pushes to Artifact Registry:
```yaml
steps:
  - name: 'gcr.io/cloud-builders/docker'
    args: ['build', '-t', 'REPO_URL/app:$SHORT_SHA', '.']
  - name: 'gcr.io/cloud-builders/docker'
    args: ['push', 'REPO_URL/app:$SHORT_SHA']
```

## Anti-Patterns
- Pushing `latest` tag in production without pinning exact version.
- Ignoring vulnerability scan results.
- Storing secrets in images (use Secret Manager instead).

---

**Last Updated: February 8, 2026**
