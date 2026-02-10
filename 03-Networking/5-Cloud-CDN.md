# Cloud CDN - Architecture Deep Dive

## 1. Technical Definition (with industry jargon)

**Cloud CDN** is GCP's content delivery network service integrated with Cloud Load Balancer, caching content at Google's edge locations globally, supporting HTTP/HTTPS with automatic HTTPS redirect, cache invalidation, custom cache keys, signed URLs for secure content delivery, compression (gzip, brotli), range requests for video streaming, Cloud Armor integration for DDoS protection, Google PoPs (Points of Presence) across 150+ countries, and Cache-Control header support enabling fast content delivery with automatic scaling.

---

## 2. Plain English Meaning

Cloud CDN is like **storing copies of your website around the world**:

- **Fast delivery**: Content near users
- **Global**: 150+ countries
- **Automatic**: Caching managed
- **Cache-busting**: Update content instantly
- **Cheaper**: Less traffic to origin
- **Secure**: HTTPS, signed URLs

---

## 3. Why This Exists

**Before CDN:**
- All requests go to your servers
- Users far away: Slow (100-500ms)
- Your servers: Overloaded
- Expensive bandwidth

**Cloud CDN solves:**
- Cache at edge
- Users get local copy (5-50ms)
- Your servers: Less load
- Cheaper bandwidth

---

## 4. Core Components

### **Cache**
- **Meaning**: Copy of content
- **Location**: Edge data centers
- **Automatic**: Google manages

### **Origin**
- **Meaning**: Your backend
- **Types**: Cloud Storage, App Engine, Cloud Run
- **Request**: Only if not cached

### **Cache Key**
- **Meaning**: Identifier for cache entry
- **Default**: Full URL
- **Custom**: Ignore query params, cookies

### **Cache-Control Header**
- **Meaning**: How long to cache
- **Example**: max-age=3600 (1 hour)
- **Public/Private**: Who can cache

### **Cache Invalidation**
- **TTL**: Auto-expire
- **Manual**: Invalidate on demand
- **Instant**: Push new content

---

## 5. How It Works

### **Cache Hit Flow:**

```
1. User in Tokyo: Requests webpage
   GET www.myapp.com/index.html

2. Nearest Google PoP (Tokyo):
   - Check cache: index.html cached?
   - Yes: Cached 1 hour ago (fresh)
   - Return: Cache hit
   - Latency: 5-10ms

3. Response:
   - Content: From Tokyo PoP
   - Speed: Fast (local)
   - Your origin: Not contacted

```

### **Cache Miss Flow:**

```
1. User in Brazil: Requests video
   GET www.myapp.com/video.mp4

2. Nearest Google PoP (Brazil):
   - Check cache: video.mp4 cached?
   - No: Not in cache
   - Cache miss

3. Request forwarded:
   - To origin (Cloud Storage)
   - Download: Full video file
   - Cache: Store in Brazil PoP
   - Return to user: From cache (now)

4. Next user in Brazil:
   - Requests same video
   - Cache hit: Served from Brazil PoP
   - Latency: 5-10ms (not ~200ms to origin)
```

### **Cache Invalidation:**

```
1. You update content:
   - Upload new index.html to Cloud Storage

2. Users still see old version:
   - Cached in edge locations
   - TTL not expired (1 hour)

3. Invalidate cache:
   - gcloud compute backend-services purge-cdn-cache 
   - Pattern: /index.html

4. Instant effect:
   - All edge locations: Purged
   - Next request: Fetches new version
   - Users: See update immediately
```

---

## 6. Advantages

### **Speed**
- Local delivery
- Reduced latency
- Better user experience

### **Cost**
- Less origin traffic
- Bandwidth savings
- Auto-scales

### **Scalability**
- Global reach
- Automatic
- No additional cost (included)

---

## 7. Comparison with Alternatives

### **Cloud CDN vs External CDN**

| Aspect | Cloud CDN | Cloudflare/Akamai |
|--------|---|---|
| **Integration** | Native with GCP | External |
| **Cost** | Included (per GB served) | Monthly fee |
| **Control** | Simple | Complex |
| **DDoS** | Cloud Armor | Separate |

**When Cloud CDN**: GCP backend, simple needs

**When external**: Multi-cloud, complex DDoS

---

## 8. Real Cloud Usage

### **Example 1: Static Website**

```
Scenario: Company website (html, css, js, images)

Architecture:
```
Users (global)
    ↓
[Cloud CDN - 150+ PoPs]
    ├─ Tokyo PoP
    ├─ London PoP
    ├─ Sydney PoP
    ├─ New York PoP
    └─ São Paulo PoP
    ↓
[Cloud Load Balancer]
    ↓
[Cloud Storage origin]
```

Configuration:
```yaml
- Backend: Cloud Storage bucket
- Cache-Control: max-age=86400 (24 hours)
- HTTPS: Automatic
- DDoS: Cloud Armor enabled
```

Performance:
- User Tokyo: 8ms (local cache)
- User London: 12ms (local cache)
- User Sydney: 10ms (local cache)

Cost:
- Bandwidth: $0.085/GB out
- Cache hit rate: 95%
- Actual cost: ~$0.009/GB
- Savings: 90% vs no CDN
```

---

### **Example 2: Video Streaming**

```
Scenario: Online video platform

Content:
- 1000 videos (1-10 GB each)
- Users: 100+ countries

Without CDN:
- Every video request: To origin
- Bandwidth: Expensive
- Latency: 200-500ms
- Buffering: Common

With Cloud CDN:
- First request: To origin
- Subsequent: From nearest PoP
- Latency: 5-50ms
- Buffering: Rare

Code:
```python
from google.cloud import storage

def serve_video():
    # Video in Cloud Storage
    url = "gs://video-bucket/movie.mp4"
    
    # Load Balancer + Cloud CDN:
    # GET /videos/movie.mp4
    
    # First user (India):
    # 1. Cache miss → Fetch from Cloud Storage
    # 2. Stream to user
    # 3. Cache in India PoP
    
    # Second user (India, 1 hour later):
    # 1. Cache hit → Serve from India PoP
    # 2. Stream immediately (5-10ms latency)
```

Cost comparison:
- No CDN: 1TB daily out = $85/day = $2550/month
- With CDN: 95% cache hit = $4.25/day = $127.50/month
- Savings: $2422/month (95%)
```

---

## 9. Real-World Analogy

**Cloud CDN = Newspaper Distribution**

- **Newspaper**: Your content
- **Printing press**: Your origin
- **Newsstands**: Edge locations
- **Delivery time**: Cached locally (fast)
- **Far away**: Without CDN (slow)

---

## 10. When To Use

✅ **Static content** (images, css, js)  
✅ **Video streaming**  
✅ **Global audience**  
✅ **High bandwidth content**  

---

## 11. When NOT To Use

❌ **Dynamic content** (personalized)  
❌ **Private content** (auth required)  

---

## 12. Interview Perspective

**Junior:**
```
"Cloud CDN caches content globally.

Process:
1. User requests content
2. Nearest PoP: Cached?
3. If yes: Return fast
4. If no: Fetch from origin

Benefit: Fast global delivery
"
```

**Senior:**
```
Cache key optimization:

Default cache key:
- Full URL: www.example.com/images/photo.jpg?size=large
- Problem: Different sizes = Different cache entries

Custom cache key:
- Ignore query param: /images/photo.jpg
- Same cache for size=large, size=small
- Benefit: Higher cache hit rate

Signed URLs:
- For private content
- Client: Requests signed URL
- CDN: Serves without auth check
- Use: Video streaming (auth → signed URL → play)
```

---

## 13. Memory Trick

**"CEDINS" - Cloud CDN priorities:**

- **C**ache (global edge)
- **E**dge locations (150+ PoPs)
- **D**elivery (fast)
- **I**nvalidation (cache purge)
- **N**etwork (reduced bandwidth)
- **S**ecurity (HTTPS, signed URLs)

---

## Key Takeaway

**Cloud CDN for fast global content delivery** - automatic caching at Google's edge locations. Integrated with Cloud Load Balancer and Cloud Storage. Dramatically reduces latency and origin traffic while decreasing bandwidth costs.

---
