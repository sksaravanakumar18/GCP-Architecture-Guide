# Cloud VPN - Architecture Deep Dive

## 1. Technical Definition (with industry jargon)

**Cloud VPN** is GCP's managed VPN service establishing encrypted IPSec tunnels between on-premises networks and GCP VPCs with static/dynamic routing via Cloud Router, supporting multi-cloud connectivity, IKEv2 protocol, 99.9% availability SLA, automatic failover, AES-256 encryption for data in transit, and enabling hybrid cloud architectures for secure site-to-site connectivity without exposing traffic to public internet.

---

## 2. Plain English Meaning

Cloud VPN is like **a secret tunnel between office and cloud**:

- **Encrypted tunnel**: All data scrambled in transit
- **Secure**: No one can see traffic
- **Always-on**: Continuous connection
- **Automatic**: Handles failures
- **Hybrid**: Office + cloud work together

---

## 3. Why This Exists

**Before Cloud VPN:**
- Office data on internet (unsecure)
- Employees exposed to interception
- No integration between office/cloud
- Expensive dedicated lines

**Cloud VPN solves:**
- Encrypted connection
- All data private
- Office and cloud seamless
- Low cost

---

## 4. Core Components

### **VPN Gateway**
- **Purpose**: Cloud endpoint
- **Location**: VPC (Google Cloud)
- **Role**: Encrypts/decrypts traffic

### **VPN Tunnel**
- **Meaning**: IPSec encrypted connection
- **Between**: On-prem gateway ↔ Cloud gateway
- **Number**: Typically 2 (redundancy)
- **Speed**: 1.5-3 Gbps

### **Cloud Router**
- **Purpose**: Dynamic routing
- **Protocol**: BGP (Border Gateway Protocol)
- **Benefit**: Automatic route updates

### **Static vs Dynamic Routes**
- **Static**: You specify routes (subnets)
- **Dynamic**: Cloud Router learns automatically

---

## 5. How It Works

### **Establishing VPN Connection:**

```
1. Create VPN resources:
   - VPN Gateway (Google side)
   - Firewall rules (allow traffic)
   - Cloud Router (optional but recommended)

2. Create forwarding rules:
   - Maps public IP to VPN Gateway
   - Google assigns public IP
   - On-prem gateway talks to this IP

3. Create VPN tunnel:
   - Configuration:
     * Peer IP: On-prem gateway public IP
     * Shared secret: Pre-shared key (PSK)
     * IKE version: IKEv1 or IKEv2
     * Encryption: AES-256

4. On-premises setup:
   - Configure VPN gateway
   - Enter Google public IP
   - Enter shared secret
   - Enable tunnel

5. Connection established:
   - Tunnel status: Connected
   - Traffic flows encrypted
```

### **Traffic Flow:**

```
Scenario: Employee in office connecting to database in cloud

1. Employee (office):
   - Requests: SELECT * FROM customers
   - Destination IP: 10.128.0.5 (Cloud SQL)

2. Traffic enters on-prem router:
   - Is destination in cloud? Check routing table
   - Cloud subnet (10.128.0.0/20)? Yes!
   - Send to VPN gateway

3. VPN Gateway encrypts:
   - Original packet:
     Source: 192.168.1.100 (office)
     Dest: 10.128.0.5 (cloud)
     Data: SELECT * FROM customers
   
   - Encrypted packet:
     Source: 203.0.113.10 (on-prem public IP)
     Dest: 34.28.101.50 (Google public IP)
     Data: [encrypted gibberish]

4. Internet transmits:
   - Encrypted packet crosses internet
   - Anyone sniffing: Sees encrypted data only

5. Google VPN Gateway receives:
   - Decrypts packet
   - Gets original: 192.168.1.100 → 10.128.0.5
   - Routes to Cloud SQL instance

6. Cloud SQL responds:
   - Returns: Customer data
   - Sent back through VPN (encrypted)
   - Employee receives unencrypted result
```

---

## 6. Advantages

### **Security**
- Encrypted traffic
- Private connection
- No internet exposure

### **Hybrid Cloud**
- On-prem + Cloud seamless
- Access cloud DBs from office
- Unified network

### **Reliability**
- 99.9% availability
- Automatic failover
- Multiple tunnels

---

## 7. Comparison with Alternatives

### **Cloud VPN vs Interconnect**

| Aspect | Cloud VPN | Interconnect |
|--------|---|---|
| **Speed** | 1.5-3 Gbps | 10-100 Gbps |
| **Cost** | ~$36/month | ~$0.30/Gbps/month |
| **Setup** | Hours | Weeks (physical connection) |
| **Availability** | 99.9% | 99.99% |
| **Encryption** | Built-in | No (you add) |

**When VPN**: Speed not critical, quick setup

**When Interconnect**: High bandwidth, permanent

---

## 8. Real Cloud Usage

### **Example 1: Office to Cloud Database**

```
Company: E-commerce with 100 employees

Current: Employees access internal database locally

Goal: Move database to cloud, keep office accessing it

Solution:
1. Create Cloud SQL instance (10.128.0.5)
2. Set up Cloud VPN
3. Configure on-premises router
4. Establish tunnel

Result:
- Employees transparently access cloud DB
- All traffic encrypted
- Database protected

Network:
Office Network:      Cloud Network:
192.168.1.0/24       10.128.0.0/20
├─ Employees         ├─ Cloud SQL (10.128.0.5)
├─ File server       ├─ Cloud Run services
└─ Mail server       └─ BigQuery
    │                    │
    └──────[VPN Tunnel]─── 
         (Encrypted)
```

---

### **Example 2: Multi-Cloud (AWS + GCP)**

```
Company: Uses both AWS and GCP

Architecture:
- AWS: Application servers (running in AWS VPC)
- GCP: Database, BigQuery, Vertex AI

Problem: AWS and GCP not connected

Solution: VPN + Cloud Router

1. Create Cloud VPN (Google side)
2. Create AWS Site-to-Site VPN (AWS side)
3. Configure dynamic routing

Result:
- AWS servers: Can access GCP databases
- GCP services: Can call AWS APIs
- All traffic encrypted

Example:
- AWS Lambda: Queries BigQuery in GCP
- GCP Vertex AI: Uses data from AWS S3
- Both: Use encrypted tunnel
```

---

## 9. Real-World Analogy

**Cloud VPN = Secure Tunnel**

- **Office**: Home
- **Cloud**: Bank
- **Internet**: Public street
- **VPN**: Underground tunnel
- **No VPN**: Walking on street with money (exposed)
- **With VPN**: Underground tunnel (private, secure)

---

## 10. When To Use

✅ **Hybrid cloud** (office + cloud)  
✅ **Private database access** (on-prem → cloud)  
✅ **Multi-cloud** (AWS ↔ GCP)  
✅ **Low latency** (better than internet)  

---

## 11. When NOT To Use

❌ **Very high bandwidth** (>3 Gbps, use Interconnect)  
❌ **Public APIs** (no need for VPN)  

---

## 12. Interview Perspective

**Junior:**
```
"Cloud VPN creates encrypted tunnel.

Process:
1. Set up VPN gateway (cloud)
2. Connect on-prem gateway
3. Establish tunnel
4. Traffic encrypted automatically

Benefit: Secure hybrid cloud
"
```

**Senior:**
```
HA VPN with redundancy:

Single tunnel (not HA):
- Single point of failure
- If tunnel down: No connectivity

HA VPN (99.9% SLA):
1. Multiple tunnels (typically 2-4)
2. To multiple interfaces
3. Automatic failover

Configuration:
- Tunnel 1: 35.235.64.0/24
- Tunnel 2: 35.235.64.1/24
- On-prem sees both
- If one fails: Traffic reroutes

BGP dynamic routing:
- Cloud Router learns routes via BGP
- On-prem gateway advertises subnets
- Changes propagate automatically
- No manual route updates
```

---

## 13. Memory Trick

**"VESHR" - Cloud VPN priorities:**

- **V**PN tunnel (IPSec encryption)
- **E**ncryption (AES-256)
- **S**ite-to-site (office ↔ cloud)
- **H**ybrid cloud (multi-cloud)
- **R**outer (Cloud Router BGP)

---

## Key Takeaway

**Cloud VPN for secure hybrid cloud connectivity** - essential for offices accessing cloud resources privately. Enables seamless integration between on-premises and GCP infrastructure with encrypted tunnels. Use with Cloud Router for dynamic routing.

---
