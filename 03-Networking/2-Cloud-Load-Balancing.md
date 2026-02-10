# Cloud Load Balancing - Architecture Deep Dive

## 1. Technical Definition (with industry jargon)

**Cloud Load Balancing** is GCP's globally distributed load balancing service providing Layer 7 (application) and Layer 4 (transport) routing, with global load balancing for anycast IP distribution, regional load balancing for internal traffic, health checks with programmable logic, session affinity options, URL-based and header-based routing, automatic failover, SSL/TLS termination, integration with Cloud Armor for DDoS protection, and support for gRPC, HTTP/2, and WebSockets enabling massive scale, low latency, and high availability across single or multiple regions and backends (GKE, Cloud Run, Compute Engine, Cloud Storage).

---

## 2. Plain English Meaning

Cloud Load Balancing is like **a smart receptionist directing customers**:

- **Single entry point**: Customers call one phone number
- **Automatic distribution**: Receptionist routes to available staff
- **Health check**: Receptionist confirms staff available before routing
- **Failover**: If one staff member unavailable, route to others
- **Global**: Nearest receptionist (location) routes locally
- **Sticky routing**: Same customer → same staff member (session affinity)
- **Smart routing**: Route based on request details (URL, headers)
- **DDoS protection**: Receptionist blocks malicious callers

---

## 3. Why This Exists (Problem It Solves)

**Before Load Balancing:**
- Single server: Bottleneck (1 server can't handle 100K requests/sec)
- Multiple servers: No way to distribute traffic
- Server failure: All traffic lost
- Geographic distance: Users slow (far away)
- Sticky sessions: No affinity (shopping cart lost)

**Load Balancing solves by:**
- Distribute traffic across many servers
- Automatic failover (no manual intervention)
- Global presence (users connect locally)
- Health checks (send to healthy backends only)
- Session persistence (same user → same backend)
- Extreme scale (Google's infrastructure)

---

## 4. Core Components and Related Keywords

### **Global Load Balancer**
- **Meaning**: Anycast IP distributed globally
- **Where used**: Multi-region, global applications
- **Why it matters**: Lowest latency to users worldwide

### **Regional Load Balancer**
- **Meaning**: Load balance within one region
- **Where used**: Single-region applications, internal traffic
- **Why it matters**: Lower cost, simpler setup

### **HTTP(S) Load Balancer**
- **Meaning**: Layer 7 routing (application layer)
- **Where used**: Web applications, REST APIs
- **Why it matters**: URL/header-based routing

### **TCP/UDP Load Balancer**
- **Meaning**: Layer 4 routing (transport layer)
- **Where used**: Gaming, real-time, non-HTTP protocols
- **Why it matters**: Handles any protocol, lower latency

### **Backend Pool**
- **Meaning**: Group of servers receiving traffic
- **Where used**: Multiple identical servers
- **Why it matters**: Central target for load balancing

### **Health Check**
- **Meaning**: Periodic test to confirm server health
- **Where used**: Before sending traffic
- **Why it matters**: Removes unhealthy backends

### **Session Affinity**
- **Meaning**: Same client always routed to same backend
- **Where used**: Stateful applications
- **Why it matters**: Session persistence

### **URL Mapping**
- **Meaning**: Route based on request path (/api/*, /images/*)
- **Where used**: Microservices routing
- **Why it matters**: Single LB for multiple services

### **SSL/TLS Termination**
- **Meaning**: LB handles encryption, talks plain to backends
- **Where used**: HTTPS traffic
- **Why it matters**: CPU saved on backends

### **Anycast**
- **Meaning**: Same IP returned globally, traffic routes to nearest
- **Where used**: Global applications
- **Why it matters**: Lowest latency for all users

---

## 5. How It Works Internally (Architecture View)

### **Global Load Balancing Architecture:**

```
Global Users:
├─ User in US
├─ User in EU
├─ User in APAC
└─ User in Australia

All hit same IP (Anycast):
203.0.113.0

GCP Routing:
- User in US → Routes to us-central1 LB
- User in EU → Routes to europe-west1 LB
- User in APAC → Routes to asia-southeast1 LB
- User in AU → Routes to australia-southeast1 LB

Regional Load Balancers:
us-central1 LB → Backend pool (10 instances in us-central1)
europe-west1 LB → Backend pool (8 instances in europe-west1)
asia-southeast1 LB → Backend pool (6 instances in asia-southeast1)

Each regional LB distributes traffic to backends:
us-central1 LB:
├─ Instance 1 (CPU 30%)
├─ Instance 2 (CPU 20%)
├─ Instance 3 (CPU 40%)
└─ ... (Instance 10)

Result:
- Traffic routed to nearest region
- Within region, distributed evenly
- Failed instance → Traffic rerouted
- Global reach with local performance
```

### **HTTP Request Flow:**

```
Client Request:
GET /api/products HTTP/1.1
Host: example.com
Cookie: session_id=abc123

Load Balancer Processing:

1. SSL Termination (if HTTPS):
   - Decrypt TLS (LB has certificates)
   - Client talks HTTPS, backend talks HTTP
   - Reduce backend CPU usage

2. URL Mapping:
   - Path: /api/products
   - Rules: /api/* → backend_pool_api
   - Route to API backend pool

3. Health Check:
   - Check: All 10 backends healthy?
   - Sick backend: Marked unhealthy
   - Remove from rotation
   - Route only to 9 healthy backends

4. Session Affinity (if enabled):
   - Cookie: session_id=abc123
   - Hash session_id
   - Always route to same backend
   - Session data stays local

5. Round-Robin (if no affinity):
   - Distribute evenly across backends
   - Instance 1: 3 requests
   - Instance 2: 3 requests
   - Instance 3: 4 requests

6. Route to Backend:
   - Connection to backend instance
   - Pass through request headers
   - Backend processes request

7. Response:
   - Backend returns response
   - LB sends to client
   - Latency: ~10ms added (LB overhead)

Complete latency:
- Network routing: 50ms (US-EU)
- LB processing: 2-5ms
- Backend processing: 100ms
- Total: 152-155ms
```

### **Health Check Mechanism:**

```
Setup:
Protocol: HTTP
Path: /healthz
Interval: 10 seconds
Timeout: 5 seconds
Threshold: 2 consecutive failures

Health check from LB:
Every 10 seconds:
GET /healthz HTTP/1.1
Host: backend.example.com

Backend response (healthy):
HTTP/1.1 200 OK
Body: {"status": "healthy"}

LB decision:
- Healthy (200 OK) → Include in pool
- Unhealthy (500 error, timeout) → Mark unhealthy

Failure scenario:
Time 0s: GET /healthz → 200 OK (healthy)
Time 10s: GET /healthz → 200 OK (healthy)
Time 20s: GET /healthz → 500 ERROR (failure 1)
Time 30s: GET /healthz → timeout ERROR (failure 2)
Time 31s: Backend marked unhealthy
Time 31s+: LB stops sending traffic
Time 31s: Other 9 backends get all traffic

Recovery:
Time 40s: GET /healthz → 200 OK (recovery 1)
Time 50s: GET /healthz → 200 OK (recovery 2)
Time 51s: Backend marked healthy again
Time 51s+: LB resumes sending traffic
```

### **Cost Impact of Load Balancing:**

```
Without LB:
- Users connect directly to single server
- IP: 203.0.113.1 (single server)
- Capacity: 100K requests/sec max
- Cost: Compute instance $500/month
- Failure: 100% downtime

With LB (10 backends):
- Users connect to LB IP (anycast)
- LB IP: 203.0.113.0 (global)
- Capacity: 1M requests/sec (10 servers)
- Cost: Compute (10 × $500) + LB ($20/month)
- Failure: 90% capacity available
- Latency: +5ms (LB overhead, usually acceptable)

Cost analysis:
Extra cost: LB $20 + 9 extra instances $4500 = $4520
Extra capacity: 9M requests/sec additional
Extra uptime: 99.99% (vs 99%)
Worth it? Usually yes (revenue > cost)
```

---

## 6. Advantages and Strengths

### **Global Scale**
- Anycast IP (same for all users globally)
- Automatically routes to nearest region
- Lowest latency for worldwide users
- Single entry point, automatic routing

### **High Availability**
- Automatic failover (traffic to healthy backends)
- No single point of failure
- Multi-region replication
- 99.99% uptime SLA

### **Intelligent Routing**
- URL-based routing (different services)
- Header-based routing (custom logic)
- Session affinity (sticky sessions)
- Weighted routing (gradual rollouts)

### **Security**
- SSL/TLS termination
- DDoS protection (Cloud Armor)
- Network-level filtering
- Health checks prevent bad backends

### **Performance**
- Connection pooling
- Keep-alive reuse
- HTTP/2, gRPC support
- Low latency (single digit ms)

### **Cost Efficient**
- Only pay for LB ($20/month)
- No per-request charge
- Enables scale-out (cheap instances instead of 1 big)
- Automatic scaling based on load

---

## 7. Comparison with Alternatives

### **Cloud Load Balancing vs Self-Managed**

| Aspect | GCP LB | Self-Managed (HAProxy) |
|--------|--------|----------------------|
| **Setup** | Minutes | Weeks |
| **Maintenance** | Managed | Your team |
| **Global** | Built-in (anycast) | Requires multiple regions |
| **Scaling** | Automatic | Manual |
| **DDoS** | Cloud Armor integration | Separate solution |
| **Cost** | $20/month + bandwidth | Compute + ops time |

**When Self-Managed**: Extreme customization, on-premises

**When Cloud LB**: Standard deployments, global scale

---

### **Global vs Regional Load Balancer**

| Aspect | Global | Regional |
|--------|--------|----------|
| **Scale** | Multi-region | Single region |
| **Latency** | Optimal (route to nearest) | Single region only |
| **Cost** | Higher ($20+) | Lower ($10+) |
| **Use case** | Global apps | Regional apps |
| **Setup** | Complex | Simpler |

**When Regional**: Single region, cost sensitive

**When Global**: Multi-region, worldwide users

---

## 8. Real Cloud Usage (GCP Example)

### **Example 1: Global E-Commerce (Multi-Region)**

```
Problem:
- Website with global users
- 500K requests/second
- Need < 100ms latency for all users
- Single server: Can't handle 500K/sec

Solution - Global Load Balancing:

Architecture:
```
Users Worldwide:
├─ 200K/sec from US
├─ 150K/sec from EU
├─ 100K/sec from Asia
└─ 50K/sec from Australia

Global Anycast IP: 203.0.113.0

Regional Load Balancers & Backends:

us-central1:
├─ LB routes anycast IP US traffic
└─ 50 instances (handles 200K/sec)

europe-west1:
├─ LB routes anycast IP EU traffic
└─ 40 instances (handles 150K/sec)

asia-southeast1:
├─ LB routes anycast IP Asia traffic
└─ 25 instances (handles 100K/sec)

australia-southeast1:
├─ LB routes anycast IP AU traffic
└─ 15 instances (handles 50K/sec)

Results:
- Global latency: 50-100ms (before LB: 200-300ms)
- Capacity: 500K requests/sec (vs 10K single server)
- Availability: 99.99% (auto-failover)
- Cost: $20 LB + 130 instances = $65,000/month
- Alternative (single big server): $100,000+/month

DDoS Attack Scenario:
- 10 Gbps attack on anycast IP
- Cloud Armor: Blocks at edge (doesn't hit backends)
- Backend: Never sees attack
- Traffic flows normally
- Cost of protection: Included with Cloud Armor
```

---

### **Example 2: Microservices Routing**

```
Problem:
- Hundreds of microservices
- Each needs external IP
- Cost of IPs: $X per service
- Management complexity: High

Solution - Single LB with URL routing:

Setup:
All services use same anycast IP: 203.0.113.0

URL Mapping:
- /api/users/* → users-service backend pool
- /api/products/* → products-service backend pool
- /api/orders/* → orders-service backend pool
- /api/auth/* → auth-service backend pool
- /static/* → cdn-backend pool

Client requests:
GET /api/users/123
→ Matched by URL mapper
→ Routed to users-service backend pool
→ One of N instances in pool handles
→ Response: {"id": 123, "name": "Alice"}

Benefits:
- Single IP for all services (no IP hunger)
- Automatic routing (no DNS SRV records needed)
- Each service scales independently
- Each service has health checks
- Cost: One LB ($20) vs many IPs/services ($X × 100)

Scaling:
- Users service: 1000 RPS → Add 5 more instances
- Products service: 100 RPS → Keep as-is
- Each scales independently
- No manual traffic management needed
```

---

## 9. Real-World Analogy

### **Hotel Concierge Analogy:**

```
Load Balancing = Hotel concierge desk

Single server (no LB):
- One concierge
- All guests wait in line
- If concierge sick: Hotel closes
- Bottleneck: 1000 guests max/day

With load balancing:
- Multiple concierges (10)
- Guests distributed evenly
- If one sick: Others handle (99% operational)
- Capacity: 10,000 guests/day (10x!)

Smart routing:
- VIP guests → Senior concierge
- Regular guests → Any available
- International guests → Multilingual concierge
- Late checkout requests → Specific concierge

Health check:
- Manager checks each concierge (able to work?)
- Sick concierge: Sent home, not routing guests
- Only healthy concierges get guests

Failover:
- Senior concierge gets sick
- Auto-promoted junior to handle
- No guest even notices
- Service continues
```

---

## 10. When To Use

### **Perfect for Cloud Load Balancing:**

✅ **High Traffic Applications**
- Thousands of requests/sec
- Need scale beyond single server
- Global users

✅ **Multi-Region Deployments**
- Users worldwide
- Want lowest latency
- Anycast routing

✅ **Microservices**
- Many services per IP
- URL-based routing
- Independent scaling

✅ **High Availability**
- Cannot tolerate downtime
- Need automatic failover
- Multi-region replication

✅ **DDoS Protection**
- Combine with Cloud Armor
- Attack mitigation at edge
- Transparent to backend

---

## 11. When NOT To Use (Anti-Patterns)

### **DON'T use Cloud LB when:**

❌ **Single Server Enough**
- < 1000 requests/sec
- Single region
- Overhead not justified

❌ **Internal Traffic Only**
- Between internal services
- Use internal load balancer (cheaper)

❌ **Specialized Protocols**
- Highly specialized (proprietary)
- Need custom routing
- Might need self-managed

### **Common Anti-Patterns:**

❌ **Unequal backend capacity**
- All backends same size
- Some can handle more
- Fix: Use weighted routing

❌ **No health checks**
- LB sends to failed backends
- Users see errors
- Fix: Configure proper health checks

❌ **Sticky sessions overuse**
- Forces same backend (prevents scaling)
- Prevents rolling updates
- Fix: Use only when needed

---

## 12. Interview & Architect Perspective

**Junior Level:**
```
"Cloud Load Balancing distributes traffic to multiple servers.

How it works:
1. Client connects to single IP (anycast)
2. LB routes based on health/location
3. Traffic distributed to healthy backends
4. If backend fails: LB skips it
5. User gets response from any backend

Benefits:
- Scale beyond single server
- Automatic failover
- High availability
"
```

**Mid-Level:**
```
Multi-region global architecture:

Problem: 500K RPS globally, need <100ms latency

Solution:
- Global anycast IP: 203.0.113.0
- Regional LBs (US, EU, Asia, AU)
- Each region: 50-150 instances
- Total: 130 instances globally

Traffic flow:
- US user → Anycast IP → US LB → US backends
- EU user → Anycast IP → EU LB → EU backends
- Auto-routing by geography

Health checks:
- Each regional LB pings backends
- Unhealthy → Removed
- Regional failover (quick, no latency)
- Cross-region failover (optional, slower)

Cost model:
- LB: $20/month
- 130 instances: $65K/month
- No per-request charges
- Scaling: Add instances as needed
```

**Senior Level:**
```
Enterprise multi-region with canary deployments:

Architecture:
- Global LB with URL mapping
- Microservices per URL path
- Independent scaling per service
- A/B testing with weighted routing
- Canary: 10% new version, 90% stable

Traffic distribution:
- /api/users/* → users-service (weighted: 90% v1, 10% v2)
- /api/products/* → products-service (100% v1)
- /api/orders/* → orders-service (100% v2 - fully rolled out)

Monitoring:
- Per-service metrics (latency, error rate)
- Per-region metrics
- Health check status
- Backend capacity planning

Failover strategy:
- Regional: Auto (seconds)
- Cross-region: Manual trigger (minutes)
- Canary: Automatic rollback on errors
- Circuit breaker: Stop traffic on high error rate
```

---

## 13. Memory Trick

### **"GASH" - Load Balancer Benefits**

- **G**lobal (anycast worldwide)
- **A**utomatic failover (no downtime)
- **S**cale (beyond single server)
- **H**ealth checks (only healthy backends)

### **"Anycast-Health-Route" - Core Concepts**

- **A**nycast: Same IP globally
- **H**ealth: Check backends alive
- **R**oute: Distribute to available

### **"Load Balancer = Traffic Cop for Your App"**

- Directs traffic to available servers
- Removes failed servers from rotation
- Handles global traffic intelligently
- Enables massive scaling

---

## Key Takeaway for Architects

**Cloud Load Balancing enables unlimited scale** - use global for worldwide users with anycast routing, regional for single-region apps. Implement proper health checks, session affinity when needed, and combine with Cloud Armor for DDoS protection. Most critical component for high-availability systems.

---
