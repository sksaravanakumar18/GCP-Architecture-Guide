# Cloud IAM (Identity and Access Management) - Architecture Deep Dive

## 1. Technical Definition (with industry jargon)

**Cloud IAM** is GCP's role-based access control (RBAC) system implementing the principle of least privilege through a hierarchical resource model. It provides predefined and custom roles, supports service accounts for application-to-application authentication, integrates with external identity providers via Workload Identity, and enforces access policies across GCP resources with comprehensive audit logging.

---

## 2. Plain English Meaning

IAM is like **assigning access badges at an office building**:
- Each person gets a badge (user identity)
- Badge grants access to specific rooms (resources)
- Different roles (engineer, manager, executive) have different access
- Temporary contractors get temporary badges
- Admin tracks who enters where (audit logs)
- If badge lost, immediately revoke (remove access)

---

## 3. Why This Exists (Problem It Solves)

**Problems without access control:**
- Everyone can read/modify/delete everything (chaos)
- No way to restrict sensitive data
- Compliance impossible (GDPR, HIPAA requirement: control access)
- Insider threats (malicious employee deletes database)
- Compliance audits fail (no proof of access control)

**IAM solves by:**
- Implementing least privilege (only needed access)
- Enforcing hierarchical access control
- Providing audit trails (who did what, when)
- Enabling compliance (access control is documented)
- Separating duties (developer can't delete production)

---

## 4. Core Components and Related Keywords

### **Principal**
- **Meaning**: Entity requesting access (user, service account, group)
- **Where used**: Who is trying to access something
- **Why it matters**: Resource access granted to principals

### **Resource**
- **Meaning**: GCP object to be protected (project, VM, bucket, dataset)
- **Where used**: What is being controlled
- **Why it matters**: IAM policies applied at resource level

### **Role**
- **Meaning**: Collection of permissions (what actions are allowed)
- **Where used**: Granted to principals
- **Why it matters**: Define granular access (Editor vs Viewer vs Owner)

### **Permission**
- **Meaning**: Specific action allowed (e.g., storage.buckets.get)
- **Where used**: Lowest-level access control
- **Why it matters**: Permissions are combined into roles

### **Service Account**
- **Meaning**: Non-human principal for application-to-application communication
- **Where used**: GKE Pod accessing Cloud SQL, Cloud Function calling API
- **Why it matters**: Applications authenticate without human credentials

### **Workload Identity**
- **Meaning**: Binding Kubernetes Pod to GCP service account
- **Where used**: GKE pods authenticating to GCP services
- **Why it matters**: No need for API keys in containers (more secure)

### **Cloud Audit Logs**
- **Meaning**: Records of who accessed what, when
- **Where used**: Compliance, forensics, debugging
- **Why it matters**: Enables accountability, required for regulations

### **IAM Condition**
- **Meaning**: Additional constraints on role grant (time-based, resource-based)
- **Where used**: Temporary access, environment-specific access
- **Why it matters**: Finer-grained control without creating multiple roles

### **Custom Role**
- **Meaning**: User-defined role combining specific permissions
- **Where used**: Org-specific access requirements
- **Why it matters**: Predefined roles might be too permissive or not fit

### **Organization Policy**
- **Meaning**: Org-wide constraints preventing certain actions
- **Where used**: Security governance
- **Why it matters**: Prevents accidental/malicious violations

---

## 5. How It Works Internally (Architecture View)

### **Access Request Evaluation:**
```
User attempts action: delete gs://bucket/data.csv

1. User sends request:
   gcloud storage buckets delete gs://bucket/
   
2. GCP Gatekeeper intercepts:
   a. Extract identity: user@company.com
   b. Extract action: storage.buckets.delete
   c. Extract resource: gs://bucket/
   
3. IAM Policy Evaluation:
   
   Resource: gs://bucket/
   Policy bindings:
   - Role: roles/storage.objectViewer → user@company.com
     (Can read objects, cannot delete bucket)
   - Role: roles/storage.admin → admin@company.com
     (Can delete bucket)
   
4. Check: Does user@company.com have permission?
   Required permission: storage.buckets.delete
   
5. User has role: roles/storage.objectViewer
   This role includes: storage.objects.get
                       storage.objects.list
   But NOT: storage.buckets.delete
   
6. Decision: DENY ❌
   
7. Return error to user:
   "User does not have permission storage.buckets.delete"
   
8. Log to Cloud Audit Logs:
   {"user": "user@company.com", 
    "action": "storage.buckets.delete",
    "resource": "gs://bucket/",
    "result": "DENIED",
    "timestamp": "2026-02-08T10:30:00Z"}
```

### **Service Account Authentication:**
```
Scenario: GKE Pod needs to write to BigQuery table

1. Pod created in GKE cluster
   Annotation: serviceAccount=data-processor
   
2. Pod startup:
   a. Kubelet fetches service account token from metadata server
   b. Token linked to GCP service account: data-processor@project.iam.gserviceaccount.com
   c. Token valid for 1 hour
   
3. Pod code:
   from google.cloud import bigquery
   client = bigquery.Client()  # Uses service account token automatically
   table = client.get_table("project.dataset.table")
   
4. BigQuery receives request:
   a. Verify token signature
   b. Extract service account: data-processor@project.iam.gserviceaccount.com
   c. Check IAM policy on dataset
   
5. IAM Policy on dataset:
   - Role: roles/bigquery.dataEditor → data-processor@project.iam.gserviceaccount.com
   
6. Decision: ALLOW ✓
   
7. BigQuery performs requested action
```

### **Hierarchy of IAM Policies:**
```
Organization (top level)
├─ Org-wide policies
│  Example: "Cannot delete subnets" (organization policy)
│
└─ Project: my-app-prod
   ├─ Project-level IAM:
   │  └─ Editor role → dev-team@company.com
   │
   ├─ Resource: Cloud Storage bucket
   │  ├─ Bucket-level IAM:
   │  │  └─ objectViewer → data-analysts@company.com
   │  │
   │  └─ Object: /sensitive/data.csv
   │     └─ Object ACL (legacy, not recommended):
   │        └─ read → specific-user@company.com

Permission Resolution (least restrictive wins):
1. Check organization policies (constraints)
2. Check project-level IAM
3. Check resource-level IAM
4. Check object ACL (if legacy enabled)

Example:
- Org policy: "Cannot read sensitive resources"
- Project IAM: user has Editor role
- Bucket ACL: user granted access to object

Result: DENY (organization policy takes precedence)
```

### **Role Application Workflow:**
```
Scenario: Grant Developer access to Cloud SQL database

Admin action:
gcloud sql instances iam add-binding my-database \
  --member=serviceAccount:app@project.iam.gserviceaccount.com \
  --role=roles/cloudsql.client

1. IAM service receives request
2. Verify admin has permission to modify IAM (typically admin-only)
3. Add binding:
   Resource: sql/instances/my-database
   Principal: serviceAccount:app@project.iam.gserviceaccount.com
   Role: roles/cloudsql.client
   
4. Update policy document:
   {
     "bindings": [
       {
         "role": "roles/cloudsql.client",
         "members": [
           "serviceAccount:app@project.iam.gserviceaccount.com"
         ]
       }
     ]
   }
   
5. Replicate policy across GCP infrastructure
6. From now on, app can access Cloud SQL database
7. Log to audit logs
```

---

## 6. Advantages and Strengths

### **Security**
- **Least Privilege**: Grant only minimum needed access
- **Separation of Duties**: Developers separate from operators
- **Audit Trail**: Every action logged, compliance-ready
- **Revocation**: Instant access removal

### **Flexibility**
- **Predefined Roles**: 1000+ ready-to-use roles (common patterns)
- **Custom Roles**: Create exact roles needed
- **Conditions**: Time-based, resource-based access
- **Service Accounts**: Non-human principals for automation

### **Scalability**
- **Hierarchical**: Apply policies at org/project/resource level
- **Group-Based**: Grant access to group (add/remove individuals automatically)
- **Dynamic**: Policies updated instantly across infrastructure

### **Compliance**
- **Audit Ready**: Full logging required by regulators
- **RBAC Standard**: Industry-standard role-based model
- **Organization Policies**: Enforce governance across org
- **Compliance Export**: Export audit logs for compliance teams

---

## 7. Comparison with Alternatives

### **Cloud IAM vs. Service Account Keys**

| Aspect | IAM | Keys |
|--------|-----|------|
| **Security** | Short-lived tokens (1 hour) | Long-lived (risky if exposed) |
| **Rotation** | Automatic | Manual |
| **Audit** | Detailed logs | Limited |
| **Recommended** | Yes (always) | Legacy only |

**IAM is better**: Always use IAM over keys.

---

### **Cloud IAM vs. OAuth/OpenID Connect**

| Aspect | IAM | OAuth |
|--------|-----|-------|
| **Purpose** | GCP resource access | User authentication |
| **Use Case** | Pod accessing BigQuery | Users logging into app |
| **Integration** | GCP services only | Third-party integrations |

**When OAuth**: User authentication in applications

**When IAM**: Application/service-to-GCP access

---

## 8. Real Cloud Usage (GCP Example)

### **Example 1: Multi-Team Enterprise Setup**

```
Organization: acme-corp

Projects:
├─ Project: Frontend (web servers)
├─ Project: Backend (APIs)
├─ Project: Data (BigQuery, storage)
└─ Project: Shared (VPC, KMS)

Team Access:

Frontend Team:
- Role: roles/compute.admin (Frontend project only)
- Can create/delete VMs in Frontend
- Cannot touch Backend or Data project

Backend Team:
- Role: roles/compute.admin (Backend project)
- Role: roles/cloudsql.client (Database access)
- Cannot delete databases (only connect)
- Cannot touch Frontend or Data project

Data Team:
- Role: roles/bigquery.admin (Data project)
- Role: roles/storage.admin (Data project)
- Cannot touch Frontend or Backend

Operations Team:
- Role: roles/resourcemanager.organizationAdmin (org level)
- Can manage all projects
- Limited to read-only on sensitive resources via org policies

Service Accounts:
- API Server SA: roles/cloudsql.client (Backend project)
- Data Pipeline SA: roles/bigquery.dataEditor (Data project)
- Each with minimal required permissions

Org Policies:
- "Cannot disable VPC Flow Logs"
- "Cannot delete Cloud Storage buckets"
- "Cannot remove encryption"
- Enforce org-wide security standards

Result:
- Teams isolated, cannot interfere
- Audit logs show who accessed what
- Compliance: Clear separation of duties
- Security: Least privilege enforced
```

---

### **Example 2: GKE Pod to Cloud SQL via Workload Identity**

```
Setup WITHOUT Workload Identity (older, risky):
1. Create service account key (JSON file)
2. Store in Pod secret
3. Pod uses JSON key to authenticate
4. Risk: Key exposed = database compromise
5. Key rotation required manually

Setup WITH Workload Identity (secure):

1. Create GCP service account:
   gcloud iam service-accounts create app-sa
   
2. Grant Cloud SQL access:
   gcloud sql instances iam add-binding my-db \
     --member=serviceAccount:app-sa@project.iam.gserviceaccount.com \
     --role=roles/cloudsql.client
   
3. Create Kubernetes service account:
   kubectl create serviceaccount app-ksa
   
4. Bind Kubernetes SA to GCP SA:
   gcloud iam service-accounts add-iam-policy-binding \
     app-sa@project.iam.gserviceaccount.com \
     --role=roles/iam.workloadIdentityUser \
     --member=serviceAccount:project.svc.id.goog[namespace/app-ksa]
   
5. Annotate Kubernetes Pod:
   serviceAccount: app-ksa
   containers:
   - name: app
     image: app:latest
     env:
     - name: GOOGLE_APPLICATION_CREDENTIALS
       value: /var/run/secrets/workload-identity/key.json
   
6. Pod startup:
   a. Kubelet fetches token from metadata server
   b. Token automatically linked to GCP service account
   c. Pod can access Cloud SQL without any credentials in container
   
7. Cloud SQL connects:
   a. Pod identity token verified
   b. Cloud SQL checks IAM policy
   c. Grant access
   
Benefits:
- No JSON keys in container images
- No key rotation needed (tokens auto-rotate)
- Audit logs show pod identity
- Compliance: Zero secrets in code
```

---

## 9. Real-World Analogy

### **Hotel Key Card Analogy:**

```
Hotels = GCP
Rooms = GCP Resources (VMs, databases, storage)
Guests = Principals (users, service accounts)
Key Cards = Roles and Permissions

Guest arrives at hotel:
1. Check-in desk: "What type of room?"
   - Regular guest: Access only room 305
   - Manager: Access room + executive lounge
   - Concierge: Access all floors (emergency)

2. Given key card (role):
   - Regular guest: Key opens only room 305 (limited)
   - Manager: Key opens room + lounge
   - Concierge: Master key (full access)

3. Permanent record (audit logs):
   - Who got which key: 2026-02-08 10:00 AM
   - When key used: 2026-02-08 14:30 PM (room door opened)
   - When key returned: 2026-02-09 11:00 AM

Key Card Policies (IAM):
- Regular guest card expires in 3 days (temporary)
- Manager card expires in 1 year
- Cards can't open multiple hotels simultaneously
- Lost cards immediately revoked (system-wide)

Service Accounts:
- Bellhop (service account) granted access to luggage room
- Bellhop uses pass code (service account credentials)
- Bellhop can only access luggage room, nothing else
- Bellhop pass code automatically rotates daily
```

---

## 10. When To Use

### **Perfect for IAM:**

✅ **Multi-Team Organizations**
- Frontend team separate from backend
- Each team only accesses their resources

✅ **Compliance Requirements**
- GDPR: Who accessed customer data?
- HIPAA: Audit trail of all access
- PCI: Separation of duties

✅ **Sensitive Data Protection**
- Financial data: Limited access
- Patient records: Encrypted + IAM restricted
- API keys: Only developers need access

✅ **Production Deployments**
- Applications authenticate via service accounts
- No hardcoded credentials
- Automatic token rotation

✅ **Governance at Scale**
- Org policies prevent mistakes
- Prevent accidental public exposure
- Enforce encryption everywhere

---

## 11. When NOT To Use (Anti-Patterns)

### **DON'T use for:**

❌ **User Authentication (Applications)**
- Use OAuth 2.0, not Cloud IAM
- IAM is for GCP resource access, not user login

❌ **Public/Anonymous Access**
- Not every resource needs IAM
- IAM is for controlled access
- Use public buckets (if appropriate) instead

❌ **Real-Time Dynamic ACLs**
- IAM changes propagate in seconds
- Too slow for microsecond-level decisions
- Use in-app access control instead

### **Common Anti-Patterns:**

❌ **Granting Owner role to everyone**
- Defeats purpose of access control
- Result: Anyone can delete anything
- Fix: Grant specific roles (Editor, Viewer)

❌ **Not using service accounts**
- Hardcoding credentials in code
- Result: Security breach if code leaked
- Fix: Always use service accounts + Workload Identity

❌ **No audit log monitoring**
- Can't detect suspicious activity
- Result: Breach goes undetected
- Fix: Export logs to BigQuery, set alerts

❌ **Ignoring organization policies**
- Teams delete security-critical resources
- Result: Compliance violations
- Fix: Implement org policies

❌ **Not rotating service account keys**
- Old keys exposed = permanent access
- Result: Long-term vulnerability window
- Fix: Use IAM instead of keys, or rotate quarterly

---

## 12. Interview & Architect Perspective

### **What Interviewers Expect:**

**Junior Level (GCP Associate Cloud Engineer):**
- "Explain roles and permissions"
- "What is a service account?"
- "How do you grant access to a project?"

**Your Answer Should Include:**
```
"IAM controls who can access what in GCP.

Components:
- Principal: Who (user, service account)
- Resource: What (project, VM, bucket)
- Role: How much (Editor, Viewer, Admin)
- Permission: Specific action (storage.buckets.delete)

Service accounts:
- Non-human principals for applications
- Each service account has unique email
- Use for pod-to-database access
- More secure than API keys

Granting access:
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member=user:user@example.com \
  --role=roles/editor

Never grant Owner to everyone (principle of least privilege)
"
```

**Mid-Level (GCP Professional Cloud Architect):**
- "Design IAM for multi-team organization"
- "Implement least privilege for microservices"
- "How to use Workload Identity in GKE?"

**Your Answer Should Include:**
```
Multi-Team IAM Design:

Hierarchy:
Organization (policies)
├─ Project: Frontend
│  └─ Role: frontend-developer → Frontend team
├─ Project: Backend
│  └─ Role: backend-developer → Backend team
└─ Project: Data
   └─ Role: data-analyst → Data team

Service Accounts per Service:
- Payment API: payment-processor@project.iam.gserviceaccount.com
  └─ Roles: Cloud SQL client (only)
  
- Data Pipeline: data-transformer@project.iam.gserviceaccount.com
  └─ Roles: BigQuery editor (only), Cloud Storage reader (only)

Workload Identity (GKE):
1. Kubernetes SA → GCP SA binding
2. Pod inherits GCP SA permissions
3. No JSON keys needed
4. Automatic token rotation

Organization Policies:
- Prevent: Resource deletion without approval
- Prevent: Public bucket creation
- Require: Encryption on all new resources
```

**Senior Level (Principal Architect):**
- "Design IAM for compliance-critical organization"
- "Implement zero-trust identity model"
- "Handling identity federation (on-premises)"

**Your Answer Should Include:**
```
Zero-Trust Identity Model:

Never trust, always verify:

1. Identity Verification:
   - Workload Identity for services (not keys)
   - Multi-factor authentication for users
   - OAuth 2.0 for application users

2. Least Privilege:
   - Service accounts with minimal permissions
   - Custom roles limiting to specific resources
   - IAM conditions for time/resource restrictions

3. Audit & Monitoring:
   - All access logged to Cloud Audit Logs
   - Alerts on privilege escalation
   - Regular access reviews

Identity Federation (Hybrid):
- On-premises AD → GCP IAM mapping
- Users login with corporate credentials
- GCP trusts corporate identity provider
- No separate password management

Compliance Implementation (HIPAA):
1. Role-based access (who can see patient data)
2. Audit logs (every access recorded)
3. Encryption (data at rest + in transit)
4. Deletion policies (data retention)
5. Monitoring (unauthorized access alerts)
```

---

## 13. Memory Trick

### **"PRP" - IAM Model**

- **P**rincipal (who: users, service accounts)
- **R**ole (what access: editor, viewer)
- **P**ermission (specific action: delete, read)

### **"SAC" - Service Account Setup**

- **S**ervice account creation
- **A**dd IAM role binding
- **C**reate credentials (keys or Workload Identity)

### **"Least Privilege = Maximum Security"**

- Grant minimum access needed
- Add more only when required
- Regularly review and reduce

---

## Key Takeaway for Architects

**Cloud IAM is your primary security control for GCP**. Master the principle of least privilege, implement service accounts instead of API keys, use Workload Identity in Kubernetes, and leverage organization policies for compliance. Proper IAM design prevents security breaches and ensures regulatory compliance.

---

