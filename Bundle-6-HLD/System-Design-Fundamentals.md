# System Design Fundamentals

---

## 1. The System Design Process

### 📖 Definition
System design is the process of defining the architecture, components, interfaces, and data flow of a system to satisfy specified requirements — balancing functional correctness with non-functional constraints (scale, availability, latency, cost).

### 💡 Why it exists
Individual algorithms solve small problems. System design solves the "how do we build this at scale" problem — how millions of users interact with a system that must be fast, reliable, and maintainable over years.

### 🌍 Real-world analogy
System design is urban planning, not building a single house. A city planner considers roads (network), utilities (infrastructure), neighborhoods (services), emergency services (monitoring), zoning laws (access control), and population growth (scaling) — not just how to build one building.

### 🔍 Deep explanation
**REACTO framework for system design interviews:**
1. **R**equirements — functional + non-functional
2. **E**stimations — scale, storage, bandwidth
3. **A**PI design — define the contract
4. **C**omponents — high-level diagram
5. **T**rade-offs — CAP theorem, SQL vs NoSQL, sync vs async
6. **O**ptimize — bottlenecks, caching, sharding

**Functional vs Non-Functional Requirements:**
| Functional | Non-Functional |
|-----------|----------------|
| "Users can post tweets" | "Tweets visible in < 200ms" |
| "Generate short URLs" | "99.99% availability" |
| "Process payments" | "Handle 100k RPS" |
| "Send notifications" | "Data durability: no loss" |

**Back-of-envelope estimation template:**
- DAU (Daily Active Users): X
- RPS: DAU × (events/day per user) / 86400
- Peak RPS: avg RPS × 3-5 (peak factor)
- Storage: objects/day × object size × retention days
- Bandwidth: RPS × response size

### 💻 Complete working code

**System design: URL Shortener (worked example)**

**Step 1: Requirements**
```
Functional:
- Given a long URL, generate a short URL (e.g., bit.ly/abc123)
- Given a short URL, redirect to original long URL
- Custom aliases (optional)
- Analytics: click count per URL

Non-Functional:
- 100M URLs created per day
- 10:1 read:write ratio → 1B redirects/day
- URLs never expire (unless specified)
- 99.99% availability for redirect
- Latency: redirect < 50ms P99
```

**Step 2: Estimations**
```
Write: 100M / 86400 ≈ 1,160 RPS writes
Read: 1B / 86400 ≈ 11,600 RPS reads (10x)
Peak: 11,600 × 5 = 58,000 RPS peak reads

Storage (10 years):
  100M URLs/day × 365 × 10 = 365B URLs
  Each URL record: ~500 bytes (long URL avg 200, short 7, metadata)
  Total: 365B × 500B = 182 TB

Short URL length: 7 chars (base62) = 62^7 = 3.5T combinations — sufficient

Bandwidth (reads):
  58,000 RPS × 1KB (redirect response) = 58 MB/s
```

**Step 3: API Design**
```
POST /api/v1/urls
  Body: { "longUrl": "https://...", "alias": "optional" }
  Response: { "shortUrl": "https://bit.ly/abc123", "shortCode": "abc123" }

GET /{shortCode}
  Response: 301/302 redirect to long URL
  Headers: Location: https://original.com

GET /api/v1/urls/{shortCode}/stats
  Response: { "clicks": 1234, "createdAt": "...", "lastClickedAt": "..." }
```

**Step 4: High-Level Architecture**
```
                    ┌─────────────────────────────────────────┐
                    │               Load Balancer              │
                    └──────────────┬──────────────────────────┘
                                   │
              ┌────────────────────┼────────────────────────┐
              ▼                    ▼                         ▼
     ┌──────────────┐   ┌──────────────────┐   ┌──────────────────┐
     │ URL Creation  │   │  URL Redirect    │   │  Analytics API   │
     │   Service     │   │    Service       │   │    Service       │
     └──────┬───────┘   └────────┬─────────┘   └──────────────────┘
            │                    │                       ▲
            ▼                    ▼                       │
    ┌──────────────┐   ┌──────────────────┐   ┌─────────────────┐
    │ ID Generator  │   │  Redis Cache     │   │  Kafka          │
    │  (Snowflake) │   │  (short→long)    │   │  click events   │
    └──────────────┘   └────────┬─────────┘   └─────────────────┘
            │                   │ cache miss
            ▼                   ▼
    ┌──────────────────────────────────────┐
    │         Primary Database             │
    │    (PostgreSQL with read replicas)   │
    └──────────────────────────────────────┘
```

**Step 5: Deep dive — Short code generation**
```java
// Option A: Random base62 (simple, stateless, collision risk)
public String generateShortCode() {
    String chars = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";
    StringBuilder sb = new StringBuilder(7);
    for (int i = 0; i < 7; i++) {
        sb.append(chars.charAt(ThreadLocalRandom.current().nextInt(chars.length())));
    }
    return sb.toString();
    // Problem: collision check needed; rate: (62^7) = 3.5T — at 100M/day, 
    // birthday paradox collision at ~50B URLs (500 years at this rate — OK)
}

// Option B: Snowflake ID → Base62 encode (no collision, distributed-safe)
// Snowflake: 41-bit timestamp + 10-bit machine ID + 12-bit sequence = 64-bit
// 64-bit number → Base62 = ~11 chars; truncate or use smaller space

// Option C: Counter-based with distributed ID service
// Use Redis INCR for globally unique sequential IDs
// ID → Base62(ID) → short code
// Pro: no collision; Con: single point of failure (Redis); fix with multiple Redis shards

// Chosen: Snowflake ID → base62
@Service
public class ShortCodeGenerator {
    private final SnowflakeIdGenerator snowflake;

    public String generate() {
        long id = snowflake.nextId();
        return toBase62(id).substring(0, 7);  // first 7 chars
    }

    private String toBase62(long id) {
        String chars = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";
        StringBuilder sb = new StringBuilder();
        while (id > 0) {
            sb.append(chars.charAt((int)(id % 62)));
            id /= 62;
        }
        return sb.reverse().toString();
    }
}
```

**Redirect service with caching**
```java
@RestController
@RequiredArgsConstructor
public class RedirectController {

    private final UrlRepository urlRepository;
    private final RedisTemplate<String, String> redis;
    private final ApplicationEventPublisher eventPublisher;

    @GetMapping("/{shortCode}")
    public ResponseEntity<Void> redirect(@PathVariable String shortCode) {
        // Cache-first
        String longUrl = redis.opsForValue().get("url:" + shortCode);
        if (longUrl == null) {
            longUrl = urlRepository.findLongUrl(shortCode)
                .orElseThrow(() -> new UrlNotFoundException(shortCode));
            redis.opsForValue().set("url:" + shortCode, longUrl, 24, TimeUnit.HOURS);
        }

        // Async analytics — don't block the redirect
        eventPublisher.publishEvent(new ClickEvent(shortCode, System.currentTimeMillis()));

        return ResponseEntity.status(HttpStatus.MOVED_PERMANENTLY)
            .header(HttpHeaders.LOCATION, longUrl)
            .header("Cache-Control", "no-store")  // don't let browser cache the redirect
            .build();
    }
}
```

**Step 6: Trade-offs discussed**
```
301 vs 302 redirect:
- 301 (permanent): browser caches → fewer hits to our servers → lower cost
- 302 (temporary): every click hits our servers → accurate analytics
- Choose 302 if analytics matter; 301 to reduce load

SQL vs NoSQL:
- URL mapping is a simple KV lookup → NoSQL (DynamoDB, Cassandra) works
- But we need analytics joins → SQL easier
- Hybrid: SQL for master data, Redis for hot cache

Read replicas for reads:
- 10:1 read/write → route all GETs to read replicas
- Write to primary; replica lag < 100ms acceptable (we have cache anyway)

Expiry / cleanup:
- TTL column in DB; cron job runs nightly to delete expired URLs
- Redis TTL auto-expires cache entries
```

### ⚠️ Common mistakes
- **Diving into implementation immediately** — spend first 5 minutes on requirements; solving the wrong problem perfectly fails the interview
- **Ignoring non-functional requirements** — the hard part of system design is the NFRs (scale, latency, availability), not the happy path
- **No back-of-envelope estimation** — "how much storage?" must have a number, not "a lot"
- **One-size-fits-all database** — choosing SQL or NoSQL without justification; database choice must follow access pattern analysis

### 🎯 Best practices
- Start with requirements (5 min), then estimation (5 min), then design (20 min), then deep dive (10 min)
- Draw boxes and arrows before writing code — architecture before implementation
- Make trade-offs explicit: "I'll use SQL here because X, even though NoSQL would give Y"
- Know the numbers: 1M req/day = 12 RPS; 1B req/day = 12k RPS; 1TB = 1000GB

### ❓ Interview Q&A
**Q: How do you approach estimating system scale?**
A: Start with DAU. Derive writes-per-day from usage patterns (how many actions does a user take per day?). Derive reads as a multiple of writes (read:write ratio). Divide by 86,400 for average RPS, multiply by 3-10 for peak. For storage: daily data volume × retention period. For bandwidth: peak RPS × average response size. These back-of-envelope numbers guide your architecture decisions — whether you need one database or sharding, one server or a fleet.

---

## 2. Reliability & Availability

### 📖 Definition
Availability is the percentage of time a system is operational and serving requests. Reliability is the probability that a system performs its function without failure over a specified time period.

### 💡 Why it exists
Every user-facing system will fail at some point. Designing for reliability means planning what happens when components fail — and making the failure transparent or invisible to users.

### 🌍 Real-world analogy
Availability is the uptime percentage on an airline's website. Reliability is whether your plane will take off without mechanical problems. High reliability reduces the need for high availability engineering.

### 🔍 Deep explanation
**Availability nines:**
| Availability | Downtime/year | Downtime/month | Downtime/day |
|-------------|--------------|----------------|--------------|
| 99% (2 nines) | 3.65 days | 7.3 hours | 14.4 min |
| 99.9% (3 nines) | 8.76 hours | 43.8 min | 1.44 min |
| 99.99% (4 nines) | 52.6 minutes | 4.38 min | 8.6 sec |
| 99.999% (5 nines) | 5.26 minutes | 26.3 sec | 0.86 sec |

**Availability in series (AND):** If service A (99.9%) calls service B (99.9%):
- Combined: 99.9% × 99.9% = 99.8% — worse than either alone

**Availability in parallel (OR):** Two redundant replicas each at 99%:
- Combined: 1 - (1-0.99)² = 1 - 0.0001 = 99.99% — much better

**MTBF and MTTR:**
- MTBF = Mean Time Between Failures
- MTTR = Mean Time To Recovery
- Availability = MTBF / (MTBF + MTTR)
- To improve availability: either reduce failure frequency (higher reliability components) or reduce recovery time (automation, chaos engineering, runbooks)

**Reliability patterns:**
- **Redundancy** — N+1 replicas; geographic redundancy (multi-AZ, multi-region)
- **Graceful degradation** — core features work when non-critical dependencies fail
- **Circuit breaker** — stop calling a failing service; fail fast instead of cascading
- **Bulkhead** — isolate failures to one part; don't let one slow service exhaust all threads
- **Timeout + retry with backoff** — don't wait forever; retry with exponential backoff + jitter
- **Health checks** — automatic traffic removal from unhealthy instances

### 💻 Complete working code

**Reliability patterns in Spring Boot**
```java
// Circuit breaker with Resilience4j
@Service
public class RecommendationService {

    private final RecommendationClient client;

    @CircuitBreaker(name = "recommendations", fallbackMethod = "defaultRecommendations")
    @TimeLimiter(name = "recommendations")
    @Bulkhead(name = "recommendations")
    public CompletableFuture<List<Product>> getRecommendations(UUID userId) {
        return CompletableFuture.supplyAsync(() -> client.getFor(userId));
    }

    // Fallback: serve from cache or return popular items
    public CompletableFuture<List<Product>> defaultRecommendations(UUID userId, Exception e) {
        log.warn("Recommendations unavailable, serving defaults: {}", e.getMessage());
        return CompletableFuture.supplyAsync(() -> popularItemsCache.getTopItems(10));
    }
}
```

```yaml
# application.yml — Resilience4j config
resilience4j:
  circuitbreaker:
    instances:
      recommendations:
        slidingWindowSize: 10
        failureRateThreshold: 50        # open if 50% of last 10 calls fail
        waitDurationInOpenState: 30s    # wait 30s before trying again
        permittedNumberOfCallsInHalfOpenState: 3
  timelimiter:
    instances:
      recommendations:
        timeoutDuration: 2s             # fail fast after 2s
  bulkhead:
    instances:
      recommendations:
        maxConcurrentCalls: 20          # max parallel calls to this service
        maxWaitDuration: 100ms          # queue wait before rejection
```

**Retry with exponential backoff**
```java
@Service
public class PaymentService {

    @Retryable(
        retryFor = {PaymentGatewayException.class, ConnectTimeoutException.class},
        maxAttempts = 3,
        backoff = @Backoff(
            delay = 1000,       // 1 second initial delay
            multiplier = 2,     // double each retry
            random = true       // ±50% jitter to prevent thundering herd
        )
    )
    public PaymentResult charge(PaymentRequest request) {
        return paymentGateway.charge(request);
    }

    @Recover
    public PaymentResult handlePaymentFailure(PaymentGatewayException e, PaymentRequest request) {
        log.error("Payment failed after retries for order: {}", request.orderId(), e);
        return PaymentResult.failed(request.orderId(), "Payment gateway unavailable");
    }
}
```

**Health indicator for dependency checks**
```java
@Component
public class DatabaseHealthIndicator implements HealthIndicator {

    private final DataSource dataSource;

    @Override
    public Health health() {
        try (Connection conn = dataSource.getConnection()) {
            boolean valid = conn.isValid(1);  // 1 second timeout
            return valid
                ? Health.up().withDetail("database", "PostgreSQL 16").build()
                : Health.down().withDetail("reason", "Connection invalid").build();
        } catch (SQLException e) {
            return Health.down(e).build();
        }
    }
}
```

### ⚠️ Common mistakes
- **Single point of failure** — one database, one service instance, one region — any single failure = total outage
- **No timeout on external calls** — hanging external call holds thread forever; set `connectTimeout` and `readTimeout`
- **Retry without backoff/jitter** — all retries hitting a struggling service simultaneously = thundering herd = DDoS your dependency
- **Synchronous coupling for non-critical operations** — sending an email synchronously blocks order processing; use async messaging

### 🎯 Best practices
- Design for "what happens when X fails?" for every external dependency
- Target N+1 redundancy at minimum for all stateful components
- Set explicit timeouts on all network calls: `connection=2s, read=5s`
- Use health checks that reflect actual dependency health, not just process running
- Implement graceful degradation: serve cached/default data when dependencies are unavailable

### ❓ Interview Q&A
**Q: How do you achieve 99.99% availability?**
A: Multiple strategies: 1) Redundancy — multiple instances in multiple AZs, automatic failover. 2) Health checks + auto-healing — K8s restarts failed pods; load balancers remove unhealthy instances. 3) Circuit breakers — fail fast instead of slow cascades. 4) Chaos engineering — proactively find failure modes before they happen in production. 5) Runbooks + on-call — MTTR reduction through automation and practiced incident response. 6) Blue-green deployments — zero-downtime updates. 99.99% = 52 minutes downtime/year — requires automation at every step, no manual recovery.
