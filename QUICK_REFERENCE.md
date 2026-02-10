# GCP Services Quick Reference - Architect Edition

## 🎯 Quick Decision Matrix

### **Choose Compute:**

| Need | Best Choice | When to Use |
|------|------------|-----------|
| **Container orchestration** | GKE | Microservices, stateful apps, complex deployments |
| **Serverless containers** | Cloud Run | Stateless APIs, event handlers, auto-scale to zero |
| **Virtual machines** | Compute Engine | Full OS control, legacy apps, custom kernels |
| **Simple functions** | Cloud Functions | Event triggers, < 9 min execution, simple code |
| **Managed apps** | App Engine | Full managed platform, language-specific, rapid deploy |

### **Choose Storage:**

| Need | Best Choice | When to Use |
|------|------------|-----------|
| **Unstructured data** | Cloud Storage | Files, backups, logs, archives |
| **Relational DB** | Cloud SQL | MySQL, PostgreSQL, SQL Server, transactions |
| **Document DB** | Firestore | JSON documents, real-time queries, mobile |
| **Time-series DB** | Bigtable | High-throughput, analytics, massive scale |
| **Cache layer** | Memorystore | Redis/Memcached, fast access, sessions |
| **Global transactions** | Cloud Spanner | Globally distributed, strong consistency |

### **Choose Data & Analytics:**

| Need | Best Choice | When to Use |
|------|------------|-----------|
| **Data warehouse** | BigQuery | Petabyte analytics, dashboards, ML training data |
| **Data transformation** | Dataflow | ETL pipelines, batch/streaming, Apache Beam |
| **Data cleaning** | Dataprep | GUI-based data prep, no coding |
| **Dashboards** | Data Studio / Looker | BI visualization, reporting |
| **Workflow orchestration** | Cloud Composer | DAGs, Apache Airflow workflows |

### **Choose Messaging:**

| Need | Best Choice | When to Use |
|------|------------|-----------|
| **Event streaming** | Cloud Pub/Sub | Multi-subscriber events, async processing |
| **Task queue** | Cloud Tasks | Single workflow, strict ordering, retries |
| **Orchestration** | Cloud Workflows | Serverless workflows, complex logic |
| **Job scheduling** | Cloud Scheduler | Cron-like scheduling, periodic tasks |

### **Choose Networking:**

| Need | Best Choice | When to Use |
|------|------------|-----------|
| **Private network** | VPC | All apps need this (foundation) |
| **Load balancing** | Cloud Load Balancer | Distribute traffic globally |
| **DDoS/WAF** | Cloud Armor | Protect public APIs, security |
| **CDN** | Cloud CDN | Cache static content globally |
| **VPN** | Cloud VPN | On-premises connectivity, encrypted |
| **Dedicated connection** | Cloud Interconnect | On-premises, high bandwidth, low latency |

### **Choose Security:**

| Need | Best Choice | When to Use |
|------|------------|-----------|
| **Access control** | Cloud IAM | Who can access what (foundation) |
| **Key management** | Cloud KMS | Encryption keys, CMEK |
| **Secrets storage** | Secret Manager | API keys, passwords, credentials |
| **Binary security** | Binary Authorization | Verify container images |
| **Network perimeter** | VPC Service Controls | Data exfiltration prevention |

---

## 📊 Comparison Cheat Sheet

### **Compute Decision Tree:**

```
Need to run code?
├─ Stateless, events/HTTP?
│  ├─ < 15 minutes? → Cloud Functions
│  └─ any runtime, any duration? → Cloud Run
├─ Stateful, orchestration needed?
│  └─ → GKE (Kubernetes)
├─ Full OS control?
│  └─ → Compute Engine (VMs)
└─ Simple web app?
   └─ → App Engine
```

### **Storage Decision Tree:**

```
What data type?
├─ Files/objects?
│  └─ → Cloud Storage
├─ Structured data?
│  ├─ Transactions needed?
│  │  └─ → Cloud SQL or Cloud Spanner
│  └─ Real-time queries?
│     └─ → Firestore
├─ Time-series/analytics?
│  └─ → Bigtable
└─ Really large analytics?
   └─ → BigQuery
```

### **Analytics Decision Tree:**

```
Data analysis need?
├─ SQL queries on massive data?
│  └─ → BigQuery
├─ Transform/process data?
│  ├─ Complex logic? → Dataflow
│  └─ Simple cleaning? → Dataprep
├─ Visualize/report?
│  └─ → Data Studio or Looker
└─ Schedule workflows?
   └─ → Cloud Composer
```

---

## 💰 Cost Optimization Checklist

### **Cloud Storage:**
- [ ] Enable lifecycle policies (auto-archive old data)
- [ ] Use Coldline/Archive tiers for infrequent access
- [ ] Delete temporary objects automatically
- [ ] Use Cloud CDN for frequently accessed content
- **Expected savings: 50-90%**

### **BigQuery:**
- [ ] Partition tables by date (scan only needed days)
- [ ] Cluster by filter columns (further optimize)
- [ ] Select only needed columns (not SELECT *)
- [ ] Use materialized views for common aggregations
- [ ] Consider reserved slots for predictable workloads
- **Expected savings: 70-95%**

### **GKE:**
- [ ] Use Preemptible VMs for batch workloads (70% cheaper)
- [ ] Enable Cluster Autoscaler (scale down unused nodes)
- [ ] Set resource requests/limits (prevent wasted capacity)
- [ ] Use vertical pod autoscaler (right-size containers)
- [ ] Delete unused node pools
- **Expected savings: 40-70%**

### **Cloud Run:**
- [ ] Keep execution time short (milliseconds, not seconds)
- [ ] Increase concurrency (fewer instances needed)
- [ ] Only use min_instances if latency critical
- [ ] Batch requests (reduce number of invocations)
- **Expected savings: Already pay per use (optimal)**

### **Compute Engine:**
- [ ] Use Committed Use Discounts (1-3 year commitments)
- [ ] Use Preemptible VMs for non-critical workloads
- [ ] Right-size machine types (monitor actual usage)
- [ ] Delete unused persistent disks
- [ ] Use sole-tenant nodes only if compliance requires
- **Expected savings: 25-70%**

### **Overall Cost Strategy:**
1. **Monitor**: Set up billing alerts ($X/day, $X/month)
2. **Optimize**: BigQuery partitioning, GKE preemptible
3. **Scale**: Auto-scaling to demand, scale-to-zero
4. **Reserved**: Committed Use Discounts for baseline
5. **Cleanup**: Delete unused resources monthly

---

## 🔒 Security Best Practices Checklist

### **Network Security:**
- [ ] Enable VPC Flow Logs (monitor traffic)
- [ ] Restrict ingress (allow specific IPs/ports only)
- [ ] Block all egress by default (whitelist needed)
- [ ] Use Cloud NAT for private instance outbound
- [ ] Enable Cloud Armor on public endpoints
- [ ] Use Cloud VPN/Interconnect for on-prem connectivity

### **IAM & Authentication:**
- [ ] Use Workload Identity (not API keys)
- [ ] Implement least privilege (minimal roles)
- [ ] Use service accounts (not user accounts for apps)
- [ ] Enable Cloud Audit Logs (track access)
- [ ] Rotate credentials quarterly (if any)
- [ ] Use Cloud KMS for encryption keys

### **Data Protection:**
- [ ] Encrypt at rest (Cloud KMS)
- [ ] Encrypt in transit (TLS/mTLS)
- [ ] Enable versioning (Cloud Storage)
- [ ] Use private datasets (not public)
- [ ] Implement DLP (Data Loss Prevention)
- [ ] Enable binary authorization (container verification)

### **Secrets Management:**
- [ ] Store credentials in Secret Manager (not code)
- [ ] Rotate secrets regularly
- [ ] Audit secret access
- [ ] Use least privilege for secret access
- [ ] Never commit secrets to Git

### **Compliance:**
- [ ] Document data residency (regional buckets)
- [ ] Maintain audit trail (Cloud Audit Logs)
- [ ] Enable data deletion (GDPR right to delete)
- [ ] Implement access policies (RBAC)
- [ ] Regular security reviews (monthly)

---

## 📈 Performance Optimization Checklist

### **GKE Performance:**
- [ ] Use node affinity (schedule pods optimally)
- [ ] Enable horizontal pod autoscaling (HPA)
- [ ] Set resource requests/limits (prevent starvation)
- [ ] Use cluster autoscaling (scale nodes)
- [ ] Monitor latency (P95, P99 percentiles)

### **BigQuery Performance:**
- [ ] Partition tables (reduce scan size)
- [ ] Cluster by query filter columns
- [ ] Use approximate aggregation if exact not needed
- [ ] Cache results (same query < 1 hour)
- [ ] Use BI Engine for sub-second latency

### **Cloud Storage Performance:**
- [ ] Use multipart upload (parallel chunks)
- [ ] Enable Cloud CDN (global caching)
- [ ] Use appropriate storage class
- [ ] Batch operations (reduce API calls)
- [ ] Monitor request latency

### **Cloud SQL Performance:**
- [ ] Create indexes on filter columns
- [ ] Enable read replicas (read scaling)
- [ ] Monitor slow queries
- [ ] Use connection pooling
- [ ] Archive old data (reduce table size)

---

## 🚀 Scalability Patterns

### **Scale to Zero (Serverless):**
```
Cloud Run: Perfect for bursty traffic
- 0 instances when no requests: $0
- Auto-scales to thousands: Instant
- Cost only for execution time
- Example: Webhooks, APIs, event handlers
```

### **Scale Horizontally (Stateless):**
```
GKE Pods or Compute Engine:
- Auto-scale by adding instances
- Load balance across instances
- Stateless = can kill any instance
- Example: Web APIs, microservices
```

### **Scale Vertically (When Needed):**
```
Larger machines = more powerful
- More CPU/memory per instance
- Fewer instances needed
- Higher cost per instance
- Example: Memory-intensive batch jobs
```

### **Scale Data Infrastructure:**
```
BigQuery: No scaling needed (automatic)
- Query terabytes instantly
- No cluster management
- Automatic resource allocation
- Example: Analytics on massive datasets
```

---

## 🔄 Migration Paths

### **From AWS to GCP:**

| AWS | GCP | Notes |
|-----|-----|-------|
| EC2 | Compute Engine / GKE | Choose based on needs |
| RDS | Cloud SQL | Similar managed databases |
| S3 | Cloud Storage | Very similar (same pricing model) |
| Lambda | Cloud Functions / Cloud Run | Use Cloud Run for better DX |
| SQS/SNS | Cloud Pub/Sub | Pub/Sub cleaner design |
| Redshift | BigQuery | BigQuery simpler, cheaper |
| ECS | GKE | GKE more mature K8s |
| CloudFormation | Terraform / Deployment Manager | Terraform recommended |

### **From On-Premises to GCP:**

```
Phase 1: Foundation
- VPC setup (networking)
- Cloud Interconnect/VPN (connectivity)
- Cloud IAM (access control)
- Cloud KMS (encryption)

Phase 2: Infrastructure
- GKE clusters (compute)
- Cloud SQL (databases)
- Cloud Storage (backups)

Phase 3: Workloads
- Migrate applications
- Update configurations
- Test, validate, cutover

Phase 4: Optimization
- Tune performance
- Optimize costs
- Monitor, improve
```

---

## 📋 Architecture Templates

### **E-Commerce Platform:**
```
Load Balancer
  ├─ GKE (Frontend + Backend)
  ├─ Cloud SQL (Orders, Users)
  ├─ Firestore (Sessions, Cache)
  ├─ Cloud Storage (Images, Files)
  ├─ Cloud Pub/Sub (Events)
  └─ BigQuery (Analytics)
```

### **Real-Time Analytics:**
```
Data Sources
  └─ Cloud Pub/Sub (Event Stream)
      ├─ Dataflow (Transform)
      ├─ BigQuery (Storage)
      └─ Data Studio (Visualization)
```

### **Multi-Tenant SaaS:**
```
VPC (Shared)
  ├─ Cloud Load Balancer
  ├─ GKE (Shared cluster)
  ├─ Cloud SQL (Shared database, namespaced)
  ├─ Firestore (Per-tenant documents)
  ├─ Cloud IAM (RBAC per customer)
  └─ BigQuery (Per-tenant datasets)
```

### **Data Lake:**
```
Cloud Storage (Raw Data)
  ├─ Dataflow (ETL)
  ├─ BigQuery (Processed Data)
  └─ BigQuery ML (Predictions)
```

---

## 🎯 Interview Preparation Summary

### **Key Concepts to Memorize:**

1. **GKE**: Container orchestration, stateful apps, Kubernetes
2. **Cloud Run**: Serverless, scale-to-zero, stateless
3. **Cloud Storage**: Object storage, lifecycle policies, archives
4. **BigQuery**: Data warehouse, SQL, analytics
5. **Pub/Sub**: Event streaming, async, decoupling
6. **VPC**: Networking foundation, security
7. **IAM**: Access control, least privilege, service accounts
8. **Terraform**: IaC, multi-environment, reproducibility

### **Talking Points:**

- "Choose based on problem, not preference"
- "Always consider cost optimization"
- "Security requires defense in depth"
- "Scalability must be designed in, not added later"
- "Monitoring enables optimization"
- "Infrastructure as code enables consistency"

### **Design Patterns to Know:**

- Microservices (GKE + Pub/Sub + Cloud SQL)
- Serverless (Cloud Run + Pub/Sub + BigQuery)
- Multi-tenant (VPC + IAM + Firestore)
- Event-driven (Pub/Sub + Cloud Functions/Run)
- CQRS (Command Query Responsibility Segregation)
- Blue-Green Deployment
- Canary Deployment

---

## 📚 Learning Path by Role

### **Backend Engineer:**
1. GKE (container deployment)
2. Cloud SQL (databases)
3. Cloud Pub/Sub (messaging)
4. Cloud IAM (security)

### **Data Engineer:**
1. Cloud Storage (data ingestion)
2. Dataflow (data transformation)
3. BigQuery (analytics)
4. Cloud Composer (orchestration)

### **DevOps/SRE:**
1. Compute Engine / GKE (infrastructure)
2. VPC (networking)
3. Cloud IAM (access control)
4. Terraform (IaC)

### **Cloud Architect:**
All services with emphasis on:
- Trade-offs between alternatives
- Cost optimization
- Security design
- Multi-service integration
- Enterprise governance

---

## 🎓 Certification Alignment

### **Associate Cloud Engineer:**
- Basic understanding of all services
- Know "when to use" each service
- Understand trade-offs
- Practice with hands-on labs

### **Professional Cloud Architect:**
- Design complete systems
- Optimize for cost and performance
- Implement security best practices
- Handle failure scenarios
- Multi-service integration

---

## 📞 Troubleshooting Guide

### **GKE Pod not starting?**
1. Check pod logs: `kubectl logs <pod>`
2. Check pod events: `kubectl describe pod <pod>`
3. Check resource availability: `kubectl top nodes`
4. Check image: Does it exist in Artifact Registry?

### **BigQuery query too slow?**
1. Check partition pruning: Is WHERE clause filtering?
2. Check clustering: Are filters on clustered columns?
3. Check columns: Are you selecting all or only needed?
4. Use materialized view: For common aggregations

### **Cloud Run cold starts?**
1. Set min_instances: 1-5 for predictable latency
2. Optimize container image: Smaller = faster startup
3. Increase memory: More memory = faster CPU

### **High GCP bills?**
1. Check BigQuery scans: Add partitioning/clustering
2. Check unused resources: Delete unneeded VMs/disks
3. Check storage: Archive old data to cheaper tiers
4. Check egress: Minimize cross-region data transfer

---

## 🏆 Architect Mindset

Remember when designing:
1. **Problem First**: Understand the problem before choosing service
2. **Simplicity**: Simpler design is better (fewer moving parts)
3. **Cost**: Every design choice has cost implications
4. **Scale**: Design for growth from day one
5. **Security**: Security is not optional, it's foundational
6. **Monitoring**: You can't optimize what you don't measure
7. **Resilience**: Design for failure (anything can fail)
8. **Documentation**: Your future self will thank you

---

**Last Updated: February 8, 2026**\
**Scope: Production GCP Architecture**\
**Target: Cloud Engineers, Architects, Interviewees**

---

## 🔔 Recent Additions

- Several Tier 1 and Tier 2 service guides were added recently: Cloud Functions, Cloud KMS, Secret Manager, Cloud VPN, Dataflow, Cloud Build, Cloud Armor, App Engine, Cloud Composer, Cloud Spanner, Cloud Workflows, Cloud Tasks, Vertex Workbench, Cloud Scheduler, Looker, Cloud CDN, BigQuery ML, Cloud Profiler, VPC Service Controls, Cloud Interconnect, Memorystore, Cloud Load Balancing, Compute Engine, and related updates to README and INDEX.

