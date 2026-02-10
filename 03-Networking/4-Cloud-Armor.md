# Cloud Armor - Architecture Deep Dive

## 1. Technical Definition (with industry jargon)

**Cloud Armor** is GCP's DDoS protection and Web Application Firewall (WAF) service integrated with Cloud Load Balancer, providing Layer 7 filtering, custom rules via Cloud Armor policies, geographic restrictions, rate limiting, bot management (reCAPTCHA), OWASP Top 10 protection (SQL injection, XSS), adaptive protection with machine learning threat detection, and complete attack visibility via Cloud Monitoring enabling enterprise-grade security for web applications without infrastructure overhead.

---

## 2. Plain English Meaning

Cloud Armor is like **a security guard for your website**:

- **Blocks attacks**: DDoS, bot traffic
- **Filters malicious**: SQL injection, XSS
- **Geographic control**: Allow/block by country
- **Rate limiting**: Limit requests per IP
- **Smart**: Machine learning detects threats
- **Invisible**: No changes to your app

---

## 3. Why This Exists

**Before Cloud Armor:**
- DDoS attacks crash websites
- Hackers inject SQL attacks
- Bot traffic wastes bandwidth
- No protection layer
- Manual blocking

**Cloud Armor solves:**
- Automatic DDoS protection
- Attack pattern detection
- Block bots automatically
- Seamless integration

---

## 4. Core Components

### **Cloud Armor Policy**
- **Meaning**: Set of security rules
- **Applied to**: Cloud Load Balancer
- **Actions**: Allow, Deny, Rate-limit

### **WAF Rules**
- **Protection**: OWASP Top 10
- **Examples**: SQL injection, XSS, RFI
- **Automatic**: Known attack patterns

### **Rate Limiting**
- **Meaning**: Max requests per IP
- **Example**: 100 requests per minute
- **Action**: Block/log on exceed

### **Geographic Restrictions**
- **Meaning**: Allow/block countries
- **Use**: Compliance, business rules
- **Example**: Allow only US traffic

### **Custom Rules**
- **Meaning**: Your own logic
- **Examples**: Whitelist IPs, block file extensions
- **Language**: CEL (Common Expression Language)

---

## 5. How It Works

### **DDoS Attack Mitigation:**

```
1. Attacker sends flood:
   - Bot network: 100,000 requests/second
   - Goal: Overwhelm servers

2. Cloud Armor detects:
   - Spike in traffic
   - Same IP patterns
   - Unusual geographic distribution

3. Automatic protection:
   - Challenge with reCAPTCHA
   - Block if suspicious
   - Rate limit aggressive IPs

4. Your app receives:
   - Legitimate traffic only
   - Performance: Unaffected
   - Attack traffic: Blocked upstream

5. Result:
   - Website: Still responsive
   - Your servers: Protected
   - No code changes needed
```

### **Custom Rules Example:**

```
Policy: Protect admin panel

Rule 1: SQL Injection protection
- Pattern: "(union|select|insert|delete|drop)"
- Action: Block

Rule 2: Geographic restriction
- Origin: Only US, UK, Canada
- Action: Block if outside

Rule 3: Rate limiting
- Threshold: 100 requests/minute
- Action: Block

Result:
- Admin panel protected
- Attacks blocked at load balancer
- Legitimate traffic unaffected
```

---

## 6. Advantages

### **Protection**
- DDoS mitigation
- WAF (OWASP Top 10)
- Bot detection

### **Easy**
- No code changes
- Seamless integration
- Policy-based

### **Visibility**
- Attack logs
- Metrics
- Actionable insights

---

## 7. Comparison with Alternatives

### **Cloud Armor vs Manual Firewall**

| Aspect | Cloud Armor | Manual Rules |
|--------|---|---|
| **DDoS protection** | Automatic | Manual response |
| **Bot detection** | ML-powered | Rule-based |
| **Updates** | Google maintains | You maintain |
| **Cost** | $5/month + per policy | Infrastructure |

**When Cloud Armor**: Web applications, exposed to internet

**When manual**: Simple internal apps

---

## 8. Real Cloud Usage

### **Example 1: E-commerce Site Protection**

```
Scenario: Online store under DDoS attack

Threat:
- Malicious bots: 50,000 requests/second
- Legit traffic: 500 requests/second
- Attack: Trying to steal inventory

Without Cloud Armor:
- Requests flood servers
- Legitimate customers timeout
- Site goes down
- Revenue loss

With Cloud Armor:
```yaml
name: ecommerce-policy
rules:
  # Block obvious bots
  - priority: 1
    action: deny
    match:
      versionedExpr: 'CEL_V1'
      expression: 'evaluatePreconfiguredExpr("sqli-stable")'

  # Rate limit per IP (100 req/min)
  - priority: 2
    action: rate_based_ban
    rateLimitOptions:
      conformAction: allow
      exceedAction: deny
      rateLimitThreshold:
        count: 100
        intervalSec: 60

  # Geographic (allow US, block others)
  - priority: 3
    action: deny
    match:
      origin_region_code: ['CN', 'RU', 'KP']

  # Allow everything else
  - priority: 100
    action: allow
    match:
      versionedExpr: 'CEL_V1'
      expression: 'true'
```

Result:
- Bot traffic: Blocked at load balancer
- Legitimate traffic: Flows normally
- Site: Stays online
- Revenue: Protected
```

---

### **Example 2: Protect Admin Panel**

```
Scenario: Admin panel exposed to internet

Risk: Brute force attacks on login

Solution: Custom Cloud Armor rules

```yaml
name: admin-protection
rules:
  # OWASP Top 10 protection
  - priority: 1
    action: deny
    match:
      expression: |
        evaluatePreconfiguredExpr("sqli-stable") ||
        evaluatePreconfiguredExpr("xss-stable") ||
        evaluatePreconfiguredExpr("rfi-stable")

  # Only allow admin IPs + VPN
  - priority: 2
    action: allow
    match:
      srcIpRanges: ['203.0.113.0/24', '198.51.100.0/24']

  # For external access: Rate limit + reCAPTCHA
  - priority: 3
    action: rate_based_ban
    preview: false
    rateLimitOptions:
      conformAction: allow
      exceedAction: deny_403
      rateLimitThreshold:
        count: 10
        intervalSec: 60
      banDurationSec: 600

  # Deny all others
  - priority: 100
    action: deny_403
```

Result:
- Admin IP: Direct access (fast)
- External IPs: reCAPTCHA + rate-limit
- Brute force: Blocked
- Admin panel: Secure
```

---

## 9. Real-World Analogy

**Cloud Armor = Security Guard at Door**

- **Attacker**: Trying to break in
- **Guard**: Cloud Armor
- **Checks**: Rules (ID, list, patterns)
- **Action**: Allow in or block

---

## 10. When To Use

✅ **Public web apps**  
✅ **E-commerce sites**  
✅ **APIs exposed to internet**  
✅ **Protection against DDoS**  

---

## 11. When NOT To Use

❌ **Internal apps only**  
❌ **No external exposure**  

---

## 12. Interview Perspective

**Junior:**
```
"Cloud Armor protects websites.

Features:
- DDoS protection (blocks floods)
- WAF (blocks attacks like SQL injection)
- Rate limiting (blocks spam)
- Geographic restrictions

Benefit: Integrated with load balancer
"
```

**Senior:**
```
WAF vs DDoS vs Rate Limiting:

WAF (Web Application Firewall):
- Layer 7 (application)
- Protects against: SQL injection, XSS, RFI
- Example: SELECT * FROM users;
- Blocks: Malicious query pattern

DDoS (Distributed Denial of Service):
- Layer 4/7 (flood)
- Protects against: Request flood
- Example: 100,000 requests/sec
- Blocks: Traffic spike

Rate Limiting:
- Per IP/per user
- Protects against: Brute force, abuse
- Example: >100 requests/min from IP
- Blocks: Excessive requests from one source
```

---

## 13. Memory Trick

**"WARBC" - Cloud Armor priorities:**

- **W**AF (Web Application Firewall)
- **A**rm against DDoS
- **R**ate limiting
- **B**ot protection
- **C**ustom rules

---

## Key Takeaway

**Cloud Armor for comprehensive web security** - DDoS protection, WAF, rate limiting in one service. Integrates seamlessly with Cloud Load Balancer. Essential for public-facing applications.

---
