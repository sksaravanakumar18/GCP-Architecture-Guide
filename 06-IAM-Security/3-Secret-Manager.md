# Secret Manager - Architecture Deep Dive

## 1. Technical Definition (with industry jargon)

**Secret Manager** is GCP's managed service for storing, managing, and accessing sensitive information (API keys, passwords, database credentials, OAuth tokens) with encrypted storage, automatic rotation policies, version control, IAM-based access control, automatic expiration, and integration with Cloud Functions, Cloud Run, compute services enabling secure credential management without embedding secrets in application code or environment variables while maintaining complete audit logs of all secret access attempts.

---

## 2. Plain English Meaning

Secret Manager is like **a secure drawer for passwords**:

- **Store passwords**: API keys, database passwords
- **Access control**: Only apps that need can access
- **No hardcoding**: Keep secrets out of code
- **Automatic rotation**: Change passwords regularly
- **Audit trail**: See who accessed what
- **Version history**: Keep old passwords for rollback

---

## 3. Why This Exists

**Before Secret Manager:**
- Hardcoded passwords in code (exposed on GitHub)
- Environment variables (shared with everyone)
- Stored in config files (version controlled)
- Manual rotation (forgotten, outdated)
- No audit trail (who accessed when?)

**Secret Manager solves:**
- Never hardcode secrets
- Central, secure storage
- IAM-based access
- Automatic rotation
- Full audit trail

---

## 4. Core Components

### **Secret**
- **Meaning**: Named container for sensitive data
- **Example**: "database-password", "stripe-api-key", "oauth-token"
- **Lifecycle**: Create → Add version → Access → Rotate → Delete

### **Secret Version**
- **Meaning**: Specific value at point in time
- **Example**: "stripe-api-key:1" (v1), "stripe-api-key:2" (v2)
- **Creation**: Automatic (rotation), manual (new passwords)
- **Enabled/Disabled**: Can enable/disable versions

### **IAM Policy**
- **Meaning**: Who can access secret
- **Granularity**: "alice can read stripe-api-key"
- **Not**: "alice can see secret exists but not value"

### **Automatic Rotation**
- **Meaning**: Regular password changes
- **Frequency**: User-defined (daily, weekly)
- **Method**: You define rotation function (Cloud Function)
- **Result**: New version created automatically

### **Expiration**
- **Meaning**: Secret deleted after date
- **Use**: Temporary credentials
- **Example**: One-time passwords, temporary tokens

---

## 5. How It Works

### **Store and Retrieve Secret:**

```
1. Create secret (one-time):
   $ gcloud secrets create database-password \
     --data-file=- <<< "mysecretpassword123"
   
   Process:
   - Google creates secret named "database-password"
   - Encrypts value with Google-managed key
   - Stores in Secret Manager vault
   - Creates version 1

2. Application needs password:
   ```python
   from google.cloud import secretmanager
   
   def get_secret(secret_id):
       client = secretmanager.SecretManagerServiceClient()
       project_id = "my-project"
       name = f"projects/{project_id}/secrets/{secret_id}/versions/latest"
       
       # Access secret
       response = client.access_secret_version(request={"name": name})
       secret_value = response.payload.data.decode("UTF-8")
       return secret_value
   
   password = get_secret("database-password")
   # password = "mysecretpassword123"
   ```

3. Behind the scenes:
   - App: "Give me database-password"
   - Secret Manager: Checks IAM
   - App has permission? Yes
   - Returns encrypted secret
   - App decrypts with Google's key
   - App gets plaintext

4. Audit log:
   - Timestamp: 2024-01-15 14:32:00
   - Service: cloud-run-app
   - Action: secretmanager.versions.access
   - Secret: database-password
   - Result: SUCCESS
```

### **Automatic Rotation:**

```
1. Set rotation policy:
   $ gcloud secrets add-iam-policy-binding database-password \
     --member=serviceAccount:rotation-func@project.iam.gserviceaccount.com \
     --role=roles/secretmanager.admin

2. Create Cloud Function (rotation handler):
   ```python
   def rotate_database_password(request):
       import subprocess
       
       # Connect to database (using old password)
       old_password = get_secret("database-password")
       
       # Generate new password
       new_password = generate_secure_password()
       
       # Update database user password
       update_db_password("app_user", new_password)
       
       # Store new password in Secret Manager
       client = secretmanager.SecretManagerServiceClient()
       client.add_secret_version(
           request={
               "parent": "projects/my-project/secrets/database-password",
               "payload": {"data": new_password.encode("UTF-8")}
           }
       )
       
       return "Rotation complete"
   ```

3. Schedule rotation:
   - Cloud Scheduler: Every 30 days
   - Triggers: rotation Cloud Function
   - Function: Updates database password
   - Result: New version in Secret Manager

4. Timeline:
   - Day 1: database-password:1 (created)
   - Day 30: Scheduler triggers rotation
   - Function: Updates DB password
   - Result: database-password:2 (new)
   - Day 60: Automatic rotation again
   - Result: database-password:3
```

---

## 6. Advantages

### **Security**
- Encrypted storage
- IAM access control
- No environment variables
- No hardcoded secrets

### **Management**
- Centralized
- Version control
- Automatic rotation
- Audit trail

### **Developer Experience**
- Simple API
- One line to access
- Works with all GCP services

---

## 7. Comparison with Alternatives

### **Secret Manager vs Environment Variables**

| Aspect | Secret Manager | Env Variables |
|--------|---|---|
| **Security** | Encrypted, IAM controlled | Visible to all processes |
| **Rotation** | Automatic | Manual redeploy |
| **Audit** | Yes | No |
| **Access control** | Fine-grained | All or nothing |
| **Convenience** | Slightly complex | Simple |

**When Secret Manager**: Production, sensitive data

**When env vars**: Development, non-sensitive

---

## 8. Real Cloud Usage

### **Example 1: API Key Management**

```
Scenario: SaaS app using third-party APIs (Stripe, Twilio)

Current problem:
- Stripe API key in config.json (exposed on GitHub)
- Developers can see Twilio token
- Rotating keys requires code changes

Solution:

1. Store secrets:
   $ gcloud secrets create stripe-api-key --data-file=-
   $ gcloud secrets create twilio-token --data-file=-

2. Application code:
   ```python
   import stripe
   from google.cloud import secretmanager
   
   def process_payment(user_id, amount):
       # Get Stripe key
       stripe_key = get_secret("stripe-api-key")
       stripe.api_key = stripe_key
       
       # Process payment
       charge = stripe.Charge.create(
           amount=amount*100,
           currency="usd",
           customer=user_id
       )
       return charge

   def send_sms(phone, message):
       # Get Twilio token
       twilio_token = get_secret("twilio-token")
       client = Client("account_sid", twilio_token)
       
       # Send SMS
       client.messages.create(
           to=phone,
           from_="+1234567890",
           body=message
       )
   ```

3. Rotation:
   - Admin: Update Stripe API key in Secret Manager
   - App: Automatically uses new key (next request)
   - No redeploy needed

**Benefit:**
- Code: Never exposes secrets
- Admin: Can rotate keys without dev
- Audit: Every API call logged
```

---

### **Example 2: Database Credentials**

```
Scenario: Multi-environment database access

Architecture:
- Development: dev-database-password
- Staging: staging-database-password
- Production: prod-database-password

Each developer gets access to dev only:

1. Create secrets:
   $ gcloud secrets create dev-database-password --data-file=-
   $ gcloud secrets create prod-database-password --data-file=-

2. Set IAM permissions:
   # Developers: Can access dev
   $ gcloud secrets add-iam-policy-binding dev-database-password \
     --member=group:developers@company.com \
     --role=roles/secretmanager.secretAccessor
   
   # Only admin/prod-service: Can access prod
   $ gcloud secrets add-iam-policy-binding prod-database-password \
     --member=serviceAccount:prod-app@project.iam.gserviceaccount.com \
     --role=roles/secretmanager.secretAccessor

3. Application:
   ```python
   import os
   
   environment = os.getenv("ENVIRONMENT", "dev")
   secret_name = f"{environment}-database-password"
   
   db_password = get_secret(secret_name)
   # Dev: Gets dev password
   # Prod: Gets prod password (only if deployed as prod-app service)
   ```

**Result:**
- Dev: Uses dev DB (even if they try, can't access prod)
- Prod: Uses prod DB (credentials rotated weekly)
- Audit: Every access logged
```

---

## 9. Real-World Analogy

**Secret Manager = Safe Deposit Box at Bank**

- **Secret**: Your valuables
- **Bank**: Google's infrastructure
- **Guard**: IAM access control
- **Keycard**: Service account
- **Log**: Bank's record of who accessed vault

---

## 10. When To Use

✅ **API keys** (Stripe, Twilio, etc.)  
✅ **Database passwords** (Cloud SQL)  
✅ **OAuth tokens** (third-party APIs)  
✅ **SSH keys** (VM access)  
✅ **Certificates** (TLS)  

---

## 11. When NOT To Use

❌ **Development local testing** (use simple files)  
❌ **Non-sensitive data** (use environment variables)  
❌ **Very high-frequency access** (overhead)  

---

## 12. Interview Perspective

**Junior:**
```
"Secret Manager stores sensitive data like passwords.

Process:
1. Create secret with password
2. Application requests secret
3. Secret Manager returns password
4. Application uses password

Benefit: Passwords not in code
"
```

**Senior:**
```
Secrets rotation strategy:

Challenge: Update passwords without downtime

Solution:
1. Create new password
2. Add to secret as new version
3. App uses "latest" version (gets new)
4. Test: Confirm app works with new password
5. Delete old password from database
6. Remove old version from Secret Manager

Versioning:
- Multiple versions: Support gradual rollout
- App can use specific version if needed
- Automatic expiration: Delete old versions

Audit trail:
- Every access logged with identity
- Prevents unauthorized access
- Compliance requirement (HIPAA, PCI)
```

---

## 13. Memory Trick

**"SACRAR" - Secret Manager priorities:**

- **S**ecure storage (encrypted)
- **A**utomatic rotation (password updates)
- **C**entralized management (one place)
- **R**otation policies (scheduled)
- **A**udit (all access logged)
- **R**oles/IAM (fine-grained access)

---

## Key Takeaway

**Secret Manager for centralized, secure credential management** - essential for keeping secrets out of code, enabling automatic rotation, and maintaining compliance audit trails. Integrates seamlessly with Cloud Functions, Cloud Run, and Compute Engine.

---
