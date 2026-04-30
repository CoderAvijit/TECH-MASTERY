# Scalability

---

## 1. Horizontal vs Vertical Scaling

### 📖 Definition
**Vertical scaling** (scaling up) means adding more resources (CPU, RAM, disk) to an existing machine. **Horizontal scaling** (scaling out) means adding more machines to distribute the load.

### 💡 Why it exists
Every application eventually hits a single-machine limit. Understanding when to scale vertically (simpler, faster) vs horizontally (more resilient, unlimited) is fundamental to building systems that can grow.

### 🌍 Real-world analogy
Vertical scaling is hiring a stronger individual worker. Horizontal scaling is hiring more workers and dividing the tasks. Eventually, one person can't get stronger (CPU ceiling); you must hire more people.

### 🔍 Deep explanation
**Vertical scaling:**
- Pros: Simple (no code changes), no distributed systems complexity, ACID transactions still work
- Cons: Hard ceiling (largest EC2 = 448 vCPUs, 24TB RAM), single point of failure, expensive, requires downtime for upgrades
- Best for: Databases (scale up before sharding), stateful services

**Horizontal scaling:**
- Pros: Theoretically unlimited, redundancy (no single point of failure), cost-efficient (commodity hardware), add/remove capacity dynamically
- Cons: Stateless requirement (session state can't live on one machine), distributed systems complexity, eventual consistency challenges
- Best for: Stateless services (web servers, API servers), compute-intensive tasks

**The 12-Factor App** (designed for horizontal scaling):
- Config via environment variables
- No local state on disk between requests
- Stateless processes
- Port binding (self-contained HTTP server)
- Disposability (fast start, graceful shutdown)

**Scale cube (AKF Scale Cube):**
- X-axis: Horizontal cloning (run N identical copies)
- Y-axis: Functional decomposition (split into microservices)
- Z-axis: Data partitioning (split by user/region/key)

### 💻 Complete working code

**Stateless Spring Boot for horizontal scaling**
```java
// WRONG: Session state on instance — breaks with horizontal scaling
@RestController
@SessionScope
public class CartController {
    @Autowired
    private CartState cartState;  // lives on one instance — breaks with LB!
}

// RIGHT: Externalized session state (Redis)
@Configuration
@EnableRedisHttpSession
public class SessionConfig {
    // All sessions stored in Redis — any instance can serve any request
}

@RestController
public class CartController {
    @Autowired
    private CartService cartService;  // reads from DB/cache, no instance state
}
```

**Kubernetes Horizontal Pod Autoscaler**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-service
  minReplicas: 3
  maxReplicas: 50
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60  # scale up when avg CPU > 60%
    - type: Resource
      resource:
        name: memory
        target:
          type: AverageValue
          averageValue: 1Gi
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60    # wait 60s before scaling up again
      policies:
        - type: Pods
          value: 5                      # add max 5 pods at once
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300   # wait 5 min before scaling down
      policies:
        - type: Pods
          value: 2                      # remove max 2 pods at once
          periodSeconds: 60
```

**Database connection pool sizing for horizontal scale**
```yaml
# With N instances, each with M connections:
# Total DB connections = N × M
# PostgreSQL max_connections (default 100) will be exhausted
# Solution: PgBouncer connection pooler

# PgBouncer config
[databases]
orderdb = host=postgres port=5432 dbname=orderdb

[pgbouncer]
pool_mode = transaction        # connection released after each transaction
max_client_conn = 5000        # clients (all app instances) can connect
default_pool_size = 20        # 20 actual postgres connections per database

# App config — connect to PgBouncer, not directly to Postgres
spring:
  datasource:
    url: jdbc:postgresql://pgbouncer:5432/orderdb
    hikari:
      maximum-pool-size: 10   # per-instance pool; PgBouncer handles actual PG connections
```

### ⚠️ Common mistakes
- **Sticky sessions with horizontal scaling** — routing user to same instance defeats horizontal scaling; use Redis for sessions
- **Local file storage** — writing uploaded files to `/tmp` on one pod; use S3/GCS for shared storage
- **In-memory caches (Caffeine/Guava)** on multiple instances — each instance has a different cache view; inconsistent data
- **Scaling the database horizontally without read replicas** — adding more app servers without scaling the DB creates a bottleneck

### 🎯 Best practices
- Make services stateless before horizontal scaling — "cattle not pets"
- Scale the database independently (read replicas, then sharding)
- Use connection pooling (PgBouncer) to avoid DB connection exhaustion at scale
- Set minimum replicas > 1 even at low traffic — rolling updates need spare capacity

### ❓ Interview Q&A
**Q: What makes a service "stateless" and why is it required for horizontal scaling?**
A: Stateless means each request is self-contained — the service doesn't rely on any local state (in-memory data, local files, heap objects) from previous requests. Any instance can handle any request. With a load balancer routing requests across instances, only stateless services can be safely replicated — if one instance stores session data in memory, the next request may go to a different instance that doesn't have it. Solutions: externalize state to Redis (sessions), S3 (files), or the database (durable data).

---

## 2. Database Sharding

### 📖 Definition
Database sharding is horizontal partitioning of data across multiple database instances (shards), where each shard holds a subset of the data. Unlike table partitioning (same instance), shards are separate physical databases.

### 💡 Why it exists
A single database server has physical limits (disk, CPU, I/O). When data grows to terabytes and write throughput exceeds what a single server handles, sharding distributes the load across multiple servers.

### 🌍 Real-world analogy
Sharding is like splitting a library across multiple buildings by book category. Fiction is in Building A, Non-fiction in Building B, Reference in Building C. Each building serves its subset of readers independently.

### 🔍 Deep explanation
**Sharding strategies:**

**1. Range sharding** — partition by range of key values
```
Shard 1: user_id 1-1,000,000
Shard 2: user_id 1,000,001-2,000,000
...
```
Pros: Simple range queries stay on one shard
Cons: Hotspot risk (new users all go to highest shard)

**2. Hash sharding** — shard = hash(key) % num_shards
```
shard = MD5(user_id) % 4
user_id "abc123" → shard 2
user_id "def456" → shard 0
```
Pros: Even distribution, no hotspots
Cons: Range queries span all shards, resharding requires full data migration

**3. Directory sharding** — lookup table maps key to shard
```
user_id → shard_id mapping in Redis/DB
```
Pros: Flexible, can move data between shards
Cons: Lookup table is single point of failure + bottleneck

**4. Consistent hashing** — virtual nodes on a ring; add/remove shards without full rehash
- Used by: Cassandra, DynamoDB, Redis Cluster

**Sharding challenges:**
- **Cross-shard queries** — `JOIN orders o JOIN customers c` — orders on shard 0, customer on shard 2; need application-level join
- **Cross-shard transactions** — two-phase commit (2PC) or Saga pattern
- **Resharding** — adding a shard means migrating data; consistent hashing minimizes this
- **Hot shards** — celebrity user's data all on one shard; range sharding with time-based keys

### 💻 Complete working code

**Application-level sharding router**
```java
@Configuration
public class ShardingDataSourceConfig {

    private static final int NUM_SHARDS = 4;

    @Bean
    public DataSource shardingDataSource(List<DataSource> shards) {
        return new ShardingDataSource(shards);
    }
}

@Component
public class ShardingDataSource implements DataSource {

    private final List<DataSource> shards;

    public ShardingDataSource(List<DataSource> shards) {
        this.shards = shards;
    }

    public DataSource shardFor(String shardKey) {
        int shardIndex = (int)(MurmurHash3.hash32(shardKey.getBytes()) & 0x7FFFFFFF) % shards.size();
        return shards.get(shardIndex);
    }
}

@Repository
public class UserRepository {

    private final ShardingDataSource shardingDataSource;

    public Optional<User> findById(String userId) {
        DataSource shard = shardingDataSource.shardFor(userId);
        JdbcTemplate jdbc = new JdbcTemplate(shard);
        return jdbc.query(
            "SELECT * FROM users WHERE id = ?",
            USER_ROW_MAPPER,
            userId
        ).stream().findFirst();
    }

    public void save(User user) {
        DataSource shard = shardingDataSource.shardFor(user.getId());
        JdbcTemplate jdbc = new JdbcTemplate(shard);
        jdbc.update(
            "INSERT INTO users (id, email, name) VALUES (?, ?, ?)",
            user.getId(), user.getEmail(), user.getName()
        );
    }
}
```

**Consistent hashing implementation**
```java
@Component
public class ConsistentHashRing {

    private final TreeMap<Long, String> ring = new TreeMap<>();
    private static final int VIRTUAL_NODES = 150;  // virtual nodes per shard

    public void addShard(String shardId) {
        for (int i = 0; i < VIRTUAL_NODES; i++) {
            long hash = hash(shardId + "-" + i);
            ring.put(hash, shardId);
        }
    }

    public void removeShard(String shardId) {
        for (int i = 0; i < VIRTUAL_NODES; i++) {
            ring.remove(hash(shardId + "-" + i));
        }
    }

    public String getShardFor(String key) {
        if (ring.isEmpty()) throw new IllegalStateException("No shards configured");
        long hash = hash(key);
        Map.Entry<Long, String> entry = ring.ceilingEntry(hash);
        return entry != null ? entry.getValue() : ring.firstEntry().getValue();
    }

    private long hash(String key) {
        // Use MurmurHash3 for uniform distribution
        return MurmurHash3.hash128(key.getBytes())[0] & Long.MAX_VALUE;
    }
}
```

**ShardingSphere YAML config (production sharding middleware)**
```yaml
# ShardingSphere: transparent sharding at JDBC layer
dataSources:
  ds0:
    dataSourceClassName: com.zaxxer.hikari.HikariDataSource
    jdbcUrl: jdbc:postgresql://db-0:5432/orderdb
  ds1:
    dataSourceClassName: com.zaxxer.hikari.HikariDataSource
    jdbcUrl: jdbc:postgresql://db-1:5432/orderdb
  ds2:
    dataSourceClassName: com.zaxxer.hikari.HikariDataSource
    jdbcUrl: jdbc:postgresql://db-2:5432/orderdb

rules:
  - !SHARDING
    tables:
      orders:
        actualDataNodes: ds${0..2}.orders
        tableStrategy:
          standard:
            shardingColumn: customer_id
            shardingAlgorithmName: orders_hash
        keyGenerateStrategy:
          column: id
          keyGeneratorName: snowflake
    shardingAlgorithms:
      orders_hash:
        type: HASH_MOD
        props:
          sharding-count: 3
    keyGenerators:
      snowflake:
        type: SNOWFLAKE
```

### ⚠️ Common mistakes
- **Sharding too early** — adds enormous complexity; exhaust vertical scaling and read replicas first
- **Choosing bad shard key** — shard key with low cardinality or hot value creates hotspots
- **Cross-shard JOINs in application** — N² network calls; denormalize or use a separate OLAP store for analytics
- **No resharding plan** — hash sharding with fixed shard count; when you add shard 5, all keys remap (50% data migrates)

### 🎯 Best practices
- Shard key should be: high cardinality, evenly distributed, part of most queries, immutable
- Consider consistent hashing from the start to simplify future shard additions
- Use a sharding middleware (ShardingSphere, Vitess, Citus) rather than application-level sharding
- Keep cross-shard operations minimal — design data model around shard boundaries

### ❓ Interview Q&A
**Q: How do you handle a cross-shard JOIN in a sharded database?**
A: Several approaches: 1) Denormalization — store duplicate data on the same shard (e.g., embed customer email in orders table on the order shard). 2) Application-level join — fetch orders from shard A, then fetch customer details from shard B in separate query; assemble in application. 3) Global tables — replicate small reference tables to all shards (e.g., product catalog). 4) Move to separate OLAP store (Snowflake, BigQuery) for analytics queries that need cross-shard joins. The correct choice depends on query frequency and acceptable latency.

---

## 3. Rate Limiting

### 📖 Definition
Rate limiting restricts the number of requests a client can make to a system within a time window, protecting against abuse, ensuring fair usage, and preventing resource exhaustion.

### 💡 Why it exists
Without rate limiting, a misbehaving or malicious client can make millions of requests, exhausting server resources for all other clients. Rate limiting enforces a "fair share" contract.

### 🌍 Real-world analogy
Rate limiting is a bouncer at a nightclub: each person can only enter once per hour (token bucket). If you leave and try to re-enter 5 minutes later, you wait until an hour has passed since your first entry.

### 🔍 Deep explanation
**Algorithms:**
| Algorithm | Description | Pros | Cons |
|-----------|-------------|------|------|
| Fixed Window | Count requests in fixed time window | Simple | Burst at window boundary (2× limit) |
| Sliding Window Log | Track timestamp of each request | Accurate | Memory-intensive (stores every request) |
| Sliding Window Counter | Weighted average of current + previous window | Memory efficient | Approximate |
| Token Bucket | Bucket fills at constant rate; request consumes token | Smooth, allows burst | Slightly complex |
| Leaky Bucket | Queue requests; process at constant rate | Smooth output | Drops bursts entirely |

**Token Bucket (most common):**
- Bucket capacity = max burst
- Refill rate = sustained rate
- Request consumes 1 token; if no tokens, reject (429)
- Example: 100 req/s sustained, burst up to 1000 = capacity 1000, refill 100/s

**Distributed rate limiting:**
- Single node: in-memory (Guava RateLimiter)
- Distributed: Redis (INCR + EXPIRE, or Redis Lua script for atomicity)
- Consistent: Redis Cluster; sticky sessions per user key

### 💻 Complete working code

**Redis token bucket rate limiter**
```java
@Component
@RequiredArgsConstructor
public class RedisRateLimiter {

    private final RedisTemplate<String, String> redis;
    private final RedisScript<List<Long>> rateLimitScript;

    // Lua script for atomic token bucket
    private static final String RATE_LIMIT_LUA = """
        local key = KEYS[1]
        local capacity = tonumber(ARGV[1])
        local refill_rate = tonumber(ARGV[2])  -- tokens per second
        local now = tonumber(ARGV[3])          -- current time (ms)
        local requested = tonumber(ARGV[4])    -- tokens requested (usually 1)
        
        local last_refill = tonumber(redis.call('HGET', key, 'last_refill') or now)
        local tokens = tonumber(redis.call('HGET', key, 'tokens') or capacity)
        
        -- Refill tokens based on elapsed time
        local elapsed_seconds = (now - last_refill) / 1000
        local new_tokens = math.min(capacity, tokens + elapsed_seconds * refill_rate)
        
        local allowed = 0
        if new_tokens >= requested then
            new_tokens = new_tokens - requested
            allowed = 1
        end
        
        redis.call('HMSET', key, 'tokens', new_tokens, 'last_refill', now)
        redis.call('EXPIRE', key, 86400)
        
        return {allowed, math.floor(new_tokens), math.floor(capacity - new_tokens)}
        """;

    public RateLimitResult checkRateLimit(String key, int capacity, int refillPerSecond) {
        List<Long> result = redis.execute(
            rateLimitScript,
            List.of("rl:" + key),
            String.valueOf(capacity),
            String.valueOf(refillPerSecond),
            String.valueOf(System.currentTimeMillis()),
            "1"
        );

        boolean allowed = result.get(0) == 1L;
        long remaining = result.get(1);
        long used = result.get(2);

        return new RateLimitResult(allowed, remaining, used);
    }
}

public record RateLimitResult(boolean allowed, long remaining, long used) {}
```

**Spring rate limiting filter**
```java
@Component
@Order(1)
@RequiredArgsConstructor
public class RateLimitingFilter extends OncePerRequestFilter {

    private final RedisRateLimiter rateLimiter;

    // Tier-based rate limits
    private static final Map<String, int[]> TIER_LIMITS = Map.of(
        "FREE",       new int[]{60, 60},      // 60 req/min, 60/s burst
        "BASIC",      new int[]{600, 200},     // 600 req/min, 200/s burst
        "PREMIUM",    new int[]{6000, 1000},   // 6000 req/min, 1000/s burst
        "ENTERPRISE", new int[]{60000, 5000}   // 60k req/min, 5000/s burst
    );

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain)
            throws ServletException, IOException {
        String apiKey = request.getHeader("X-API-Key");
        String tier = apiKeyService.getTier(apiKey); // FREE, BASIC, PREMIUM

        int[] limits = TIER_LIMITS.getOrDefault(tier, TIER_LIMITS.get("FREE"));
        int capacity = limits[0];
        int refillRate = limits[1];

        String rateLimitKey = apiKey != null ? "api:" + apiKey : "ip:" + request.getRemoteAddr();
        RateLimitResult result = rateLimiter.checkRateLimit(rateLimitKey, capacity, refillRate);

        // Add rate limit headers (industry standard)
        response.setHeader("X-RateLimit-Limit", String.valueOf(capacity));
        response.setHeader("X-RateLimit-Remaining", String.valueOf(result.remaining()));
        response.setHeader("X-RateLimit-Reset", String.valueOf(System.currentTimeMillis() / 1000 + 60));

        if (!result.allowed()) {
            response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
            response.setHeader("Retry-After", "60");
            response.getWriter().write("{\"error\":\"Rate limit exceeded\",\"retryAfter\":60}");
            return;
        }

        chain.doFilter(request, response);
    }

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) {
        return request.getRequestURI().startsWith("/actuator");
    }
}
```

**Spring Cloud Gateway rate limiter**
```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: order-service
          uri: lb://order-service
          predicates:
            - Path=/api/orders/**
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 100   # tokens/second
                redis-rate-limiter.burstCapacity: 200   # burst up to 200
                redis-rate-limiter.requestedTokens: 1
                key-resolver: "#{@apiKeyResolver}"

# Custom key resolver bean
@Bean
KeyResolver apiKeyResolver() {
    return exchange -> Mono.just(
        exchange.getRequest().getHeaders().getFirst("X-API-Key") != null
            ? exchange.getRequest().getHeaders().getFirst("X-API-Key")
            : exchange.getRequest().getRemoteAddress().getAddress().getHostAddress()
    );
}
```

### ⚠️ Common mistakes
- **Rate limiting at the wrong layer** — limiting at the LB but not at the service level allows internal services to bypass
- **Fixed window boundary attack** — 1000 req/min allows 2000 in the 2 seconds around the window boundary; use sliding window
- **No Retry-After header** — client doesn't know when to retry; always include `Retry-After` in 429 response
- **Rate limiting by IP behind NAT** — all users behind a corporate NAT share one IP; use API key instead

### 🎯 Best practices
- Use token bucket for most APIs — allows short bursts while enforcing sustained rate
- Rate limit by API key (authenticated) or IP (unauthenticated) + user agent combination
- Implement different limits per tier (free, paid, enterprise)
- Return standard rate limit headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`
- Use Redis with Lua scripts for atomic distributed rate limiting

### ❓ Interview Q&A
**Q: How would you design a rate limiter for a distributed system with multiple API gateway nodes?**
A: Use Redis as the centralized rate limit store. When each gateway node receives a request, it executes a Lua script atomically on Redis to check and decrement the token count for the user's key. This ensures consistency regardless of which gateway node handles the request. For very high throughput (millions of RPS), use Redis Cluster for horizontal scaling of the rate limit store, with the user's key consistently hashed to the same Redis shard. Alternatively, use local rate limiting with periodic sync to Redis (slight overcount possible but acceptable for most use cases).
