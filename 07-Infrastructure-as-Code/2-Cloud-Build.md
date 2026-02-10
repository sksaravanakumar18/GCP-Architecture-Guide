# Cloud Build - Architecture Deep Dive

## 1. Technical Definition (with industry jargon)

**Cloud Build** is GCP's fully managed continuous integration/continuous deployment (CI/CD) service supporting Git webhooks (GitHub, GitLab, Bitbucket), containerized build steps, inline scripts, caching, artifact storage via Artifact Registry, integration with Cloud Deploy for automated deployment, parallel step execution, configurable build timeouts (8-24 hours), pay-per-build-minute pricing enabling serverless CI/CD pipelines without managing build infrastructure while maintaining complete audit logs and triggering based on commit/tag/branch patterns.

---

## 2. Plain English Meaning

Cloud Build is like **an automated factory for deploying code**:

- **Detects changes**: When you push code
- **Runs tests**: Automatically
- **Builds container**: Packages your app
- **Deploys**: Pushes to production
- **Reports**: Shows success/failure
- **All automatic**: No manual steps

---

## 3. Why This Exists

**Before Cloud Build:**
- Manage Jenkins servers
- Complex setup (weeks)
- Maintain build agents
- Manual triggers

**Cloud Build solves:**
- No servers to manage
- Push code → auto-deploy
- Instant setup
- Reliable

---

## 4. Core Components

### **Build Steps**
- **Meaning**: Sequential actions
- **Examples**:
  1. Checkout code
  2. Run tests
  3. Build Docker image
  4. Push to registry
  5. Deploy

### **Build Configuration**
- **File**: `cloudbuild.yaml` (in repository)
- **Defines**: Steps, images, substitutions
- **Language**: YAML

### **Build Trigger**
- **Meaning**: What starts the build
- **Examples**: Push to main branch, new tag, schedule
- **Webhook**: GitHub sends event automatically

### **Artifact Registry**
- **Meaning**: Store built artifacts
- **Types**: Docker images, NPM packages, Maven jars
- **Access**: From Cloud Run, GKE, etc.

### **Build Service Account**
- **Meaning**: Identity for build steps
- **Permissions**: Needs access to deploy targets
- **Security**: Least privilege

---

## 5. How It Works

### **Git Webhook Build Flow:**

```
1. Developer workflow:
   $ git add .
   $ git commit -m "Fix login bug"
   $ git push origin main

2. GitHub sends webhook:
   POST https://cloudbuild.googleapis.com/v1/projects/my-project/triggers/abc123
   {
     "repository": "company/webapp",
     "branch": "main",
     "commit": "abc123def456"
   }

3. Cloud Build receives:
   - Clones repository
   - Reads cloudbuild.yaml
   - Starts build steps

4. Execute steps (in order):
   Step 1 - Build image:
   - Input: Dockerfile, source code
   - Command: docker build -t gcr.io/project/app:abc123 .
   - Time: 2 minutes
   - Output: Docker image pushed to registry

   Step 2 - Run tests:
   - Input: Code
   - Command: npm test
   - Time: 1 minute
   - Output: Pass/Fail

   Step 3 - Deploy:
   - Input: Docker image from Step 1
   - Command: Deploy to Cloud Run
   - Time: 30 seconds
   - Output: Cloud Run service updated

5. Notification:
   - Build complete: SUCCESS
   - Duration: 3.5 minutes
   - Slack notification: "Deployment complete"
   - GitHub check: ✅ Pass
```

### **Build Configuration (cloudbuild.yaml):**

```yaml
steps:
  # Step 1: Build Docker image
  - name: 'gcr.io/cloud-builders/docker'
    args:
      - 'build'
      - '-t'
      - 'gcr.io/$PROJECT_ID/my-app:$COMMIT_SHA'
      - '-t'
      - 'gcr.io/$PROJECT_ID/my-app:latest'
      - '.'
    id: 'build'

  # Step 2: Run tests
  - name: 'gcr.io/$PROJECT_ID/my-app:$COMMIT_SHA'
    args: ['npm', 'test']
    id: 'test'
    waitFor: ['build']  # Wait for step 1

  # Step 3: Push image
  - name: 'gcr.io/cloud-builders/docker'
    args:
      - 'push'
      - 'gcr.io/$PROJECT_ID/my-app:$COMMIT_SHA'
    id: 'push'
    waitFor: ['test']  # Wait for tests pass

  # Step 4: Deploy to Cloud Run
  - name: 'gcr.io/cloud-builders/gke-deploy'
    args:
      - 'run'
      - '--cluster=prod-cluster'
      - '--location=us-central1'
      - '--filename=k8s/'
      - '--image=gcr.io/$PROJECT_ID/my-app:$COMMIT_SHA'

# Store Docker image
images:
  - 'gcr.io/$PROJECT_ID/my-app:$COMMIT_SHA'
  - 'gcr.io/$PROJECT_ID/my-app:latest'

# Timeout (max 24 hours)
timeout: 3600s

# Substitutions (variables)
substitutions:
  _REGION: 'us-central1'
```

---

## 6. Advantages

### **Automated**
- Triggers on code push
- No manual steps
- Consistent deployments

### **Fast**
- Parallel steps
- Caching
- Quick feedback

### **Reliable**
- Atomic operations
- Rollback support
- Audit trail

---

## 7. Comparison with Alternatives

### **Cloud Build vs Jenkins**

| Aspect | Cloud Build | Jenkins |
|--------|---|---|
| **Setup** | Minutes | Weeks |
| **Management** | Google manages | You maintain |
| **Scaling** | Automatic | Manual |
| **Cost** | Pay per build | Server cost |
| **Learning** | Simple | Complex |

**When Cloud Build**: Simple-moderate pipelines

**When Jenkins**: Complex, existing investment

---

## 8. Real Cloud Usage

### **Example 1: Docker Build and Deploy**

```
Scenario: Web app continuous deployment

Workflow:
```
Developer pushes:
    ↓
GitHub webhook:
    ↓
Cloud Build triggered:
    ├─ Build Docker image
    ├─ Run tests
    ├─ Push to Artifact Registry
    └─ Deploy to Cloud Run
    ↓
Production updated
```

cloudbuild.yaml:
```yaml
steps:
  # Build Docker image
  - name: 'gcr.io/cloud-builders/docker'
    args: ['build', '-t', 'gcr.io/$PROJECT_ID/webapp:$SHORT_SHA', '.']

  # Run tests
  - name: 'gcr.io/$PROJECT_ID/webapp:$SHORT_SHA'
    entrypoint: 'sh'
    args: ['-c', 'npm test']

  # Push image
  - name: 'gcr.io/cloud-builders/docker'
    args: ['push', 'gcr.io/$PROJECT_ID/webapp:$SHORT_SHA']

  # Deploy to Cloud Run
  - name: 'gcr.io/cloud-builders/run'
    args:
      - 'deploy'
      - 'my-app'
      - '--image=gcr.io/$PROJECT_ID/webapp:$SHORT_SHA'
      - '--region=us-central1'
      - '--platform=managed'

images: ['gcr.io/$PROJECT_ID/webapp:$SHORT_SHA']
timeout: 1800s
```

Results:
- Developer pushes code
- 3 minutes later: App updated in production
- Automatic rollback if tests fail
```

---

### **Example 2: Multi-Environment Deployment**

```
Scenario: Dev → Staging → Production

Trigger configuration:
- Branch: main → Deploy to production
- Branch: staging → Deploy to staging
- Branch: feature/* → Run tests only (no deploy)

cloudbuild.yaml:
```yaml
steps:
  # Always: Build and test
  - name: 'gcr.io/cloud-builders/docker'
    args: ['build', '-t', 'gcr.io/$PROJECT_ID/app:$SHORT_SHA', '.']

  - name: 'gcr.io/$PROJECT_ID/app:$SHORT_SHA'
    args: ['npm', 'test']

  # Conditional: Deploy to staging
  - name: 'gcr.io/cloud-builders/gke-deploy'
    args: ['run', '--cluster=staging', '--location=us-central1']
    env:
      - 'CLOUDSDK_COMPUTE_ZONE=us-central1-a'
    onFailure: ['ALLOW']  # Don't fail build
    entrypoint: 'bash'
    args:
      - '-c'
      - |
        if [[ "$BRANCH_NAME" == "staging" ]]; then
          echo "Deploying to staging..."
          gke-deploy run --cluster=staging --location=us-central1
        fi

  # Conditional: Deploy to production
  - name: 'gcr.io/cloud-builders/gke-deploy'
    entrypoint: 'bash'
    args:
      - '-c'
      - |
        if [[ "$BRANCH_NAME" == "main" ]]; then
          echo "Deploying to production..."
          gke-deploy run --cluster=prod --location=us-central1
        fi
```

Result:
- Feature branch: Tests pass → No deploy
- Staging branch: Tests pass → Deploy staging
- Main branch: Tests pass → Deploy production
```

---

## 9. Real-World Analogy

**Cloud Build = Assembly Line Robot**

- **Push code**: Raw materials
- **Build steps**: Robot processing
- **Docker image**: Packaged product
- **Artifact Registry**: Warehouse
- **Deployment**: Delivery

---

## 10. When To Use

✅ **Docker image building**  
✅ **Continuous deployment**  
✅ **Automated testing**  
✅ **Multi-stage pipelines**  

---

## 11. When NOT To Use

❌ **Complex pipelines** (many dependencies)  
❌ **Existing Jenkins investment**  

---

## 12. Interview Perspective

**Junior:**
```
"Cloud Build automates deployment.

Process:
1. Developer pushes code
2. Webhook triggers build
3. Cloud Build runs steps
4. Tests run automatically
5. App deployed on success

Benefit: No manual steps
"
```

**Senior:**
```
CI/CD pipeline design:

Stages:
1. Trigger: Git webhook
2. Clone: Get source code
3. Build: Compile, containerize
4. Test: Unit, integration
5. Push: Artifact Registry
6. Deploy: Canary → Prod

Failure handling:
- Test fails: Stop (don't deploy)
- Deploy fails: Automatic rollback
- Notification: Slack, email

Optimization:
- Caching: Reuse layers
- Parallel steps: Speed up
- Conditional deploy: Only on main branch
```

---

## 13. Memory Trick

**"BSTPCD" - Cloud Build priorities:**

- **B**uild (Docker images)
- **S**teps (sequential or parallel)
- **T**rigger (webhook)
- **P**ush (Artifact Registry)
- **C**ontinuous (automatic)
- **D**eploy (production)

---

## Key Takeaway

**Cloud Build for serverless CI/CD** - automates build, test, and deploy without managing build servers. Git webhooks trigger instant deployments. Perfect for containerized applications with fast feedback loops.

---
