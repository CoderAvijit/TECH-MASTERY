# Caching

---

## 1. Caching Fundamentals

### 📖 Definition
Caching stores copies of frequently-accessed data in a faster-access layer (memory) to avoid repeating expensive operations (database queries, external API calls, complex computations).

### 💡 Why it exists
Memory access is ~100ns; disk access is ~1ms; network call is ~100ms. Caching exploits this hierarchy by keeping hot data in the fastest accessible layer, making read-heavy applications serve responses orders of magnitude faster.

### 🌍 Real-world analogy
Caching is like keeping your most-used tools on your desk (L1 cache) rather than walking to the storeroom (disk) or waiting for parts to be shipped from a warehouse (network/database) every time you need them.

### 🔍 Deep explanation
**Cache hierarchy:**
```
CPU L1 Cache → L2 Cache → L3 Cache → RAM → Local Disk → Network Storage → Remote API
  0.5ns         7ns         40ns      100ns    10ms          100ms           200ms
```

**Cache metrics:**
- **Hit ratio** = cache hits / (cache hits + cache misses); target > 90%
- **Hit latency** — how fast a cache hit is (Redis: ~0.5ms)
- **Miss penalty** — cost of a cache miss (DB query: 10-100ms)
- **Expected latency** = (hit ratio × hit latency) + (miss ratio × miss penalty)

**Eviction policies:**
| Policy | Description | Best for |
|--------|-------------|----------|
| LRU | Evict Least Recently Used | General purpose; temporal locality |
| LFU | Evict Least Frequently Used | Long-running caches; frequency matters |
| TTL | Time-based expiry | Data with known freshness requirements |
| FIFO | Evict oldest entry | Simple, predictable |
| Random | Random eviction | Low overhead; good enough for some cases |

**Cache patterns:**
- **Cache-Aside (Lazy Loading)** — app checks cache; on miss, loads from DB and populates cache
- **Write-Through** — write to cache and DB simultaneously; always consistent
- **Write-Behind (Write-Back)** — write to cache; async flush to DB; risk of data loss
- **Read-Through** — cache automatically loads from DB on miss (transparent to app)
- **Refresh-Ahead** — proactively refresh cache before TTL expires

### ❌ Bad code
```java
// Cache stampede — many threads hit DB simultaneously on cold start
public Product getProduct(UUID id) {
    String cached = redis.get("product:" + id);
    if (cached == null) {
        Product product = db.findById(id);  // 1000 threads hit this simultaneously
        redis.set("product:" + id, serialize(product), 300);
    }
    return deserialize(cached);
}

// Caching user-specific data without user context in key
redis.set("recent-orders", orders);  // ALL users share one "recent-orders" key!
```

### ✅ Good code
```java
// Cache-aside with proper key namespacing
public Product getProduct(UUID id) {
    String key = "product:v1:" + id;
    Product cached = redisTemplate.opsForValue().get(key);
    if (cached != null) return cached;

    Product product = productRepository.findById(id).orElseThrow();
    redisTemplate.opsForValue().set(key, product, Duration.ofMinutes(5));
    return product;
}

// User-scoped cache key
String key = "user:" + userId + ":recent-orders";
```

### 💻 Complete working code

**Multi-level caching: L1 (Caffeine) + L2 (Redis)**
```java
@Configuration
@EnableCaching
public class CacheConfig {

    // L1: In-process Caffeine cache (nanoseconds)
    @Bean
    public CacheManager caffeineCacheManager() {
        CaffeineCacheManager manager = new CaffeineCacheManager();
        manager.setCaffeine(Caffeine.newBuilder()
            .maximumSize(1000)
            .expireAfterWrite(60, TimeUnit.SECONDS)  // shorter TTL than Redis
            .recordStats());
        return manager;
    }

    // L2: Redis cache (milliseconds, shared across instances)
    @Bean
    public RedisCacheManager redisCacheManager(RedisConnectionFactory factory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(10))
            .serializeValuesWith(
                RedisSerializationContext.SerializationPair.fromSerializer(
                    new GenericJackson2JsonRedisSerializer()
                )
            )
            .disableCachingNullValues();

        return RedisCacheManager.builder(factory)
            .cacheDefaults(config)
            .withCacheConfiguration("products",
                config.entryTtl(Duration.ofMinutes(5)))
            .withCacheConfiguration("users",
                config.entryTtl(Duration.ofHours(1)))
            .build();
    }
}

// Two-level cache service
@Service
@RequiredArgsConstructor
public class ProductCacheService {

    private final Cache caffeineCache;  // L1
    private final RedisTemplate<String, Product> redis;  // L2
    private final ProductRepository repository;  // source of truth

    public Product getProduct(UUID id) {
        String key = "product:" + id;

        // L1 check (nanoseconds)
        Product l1 = caffeineCache.getIfPresent(key);
        if (l1 != null) return l1;

        // L2 check (milliseconds)
        Product l2 = redis.opsForValue().get(key);
        if (l2 != null) {
            caffeineCache.put(key, l2);  // populate L1
            return l2;
        }

        // Cache miss — load from DB
        Product product = repository.findById(id).orElseThrow();
        redis.opsForValue().set(key, product, Duration.ofMinutes(10));  // populate L2
        caffeineCache.put(key, product);  // populate L1
        return product;
    }

    public void invalidate(UUID id) {
        String key = "product:" + id;
        caffeineCache.invalidate(key);
        redis.delete(key);
    }
}
```

**Spring Cache annotations**
```java
@Service
@CacheConfig(cacheNames = "products")
public class ProductService {

    @Cacheable(key = "#id", unless = "#result == null")
    public Product findById(UUID id) {
        return productRepository.findById(id).orElse(null);
    }

    @Cacheable(key = "'category:' + #category + ':page:' + #page")
    public Page<Product> findByCategory(String category, int page, int size) {
        return productRepository.findByCategory(category, PageRequest.of(page, size));
    }

    @CachePut(key = "#product.id")  // update cache on write
    public Product update(Product product) {
        return productRepository.save(product);
    }

    @CacheEvict(key = "#id")  // invalidate on delete
    public void delete(UUID id) {
        productRepository.deleteById(id);
    }

    @Caching(evict = {
        @CacheEvict(key = "#product.id"),
        @CacheEvict(cacheNames = "productsByCategory", key = "#product.category")
    })
    public void deleteWithCategoryCache(Product product) {
        productRepository.deleteById(product.getId());
    }
}
```

**Cache stampede prevention — probabilistic early expiration**
```java
@Service
public class CacheStampedeProtector {

    private final RedisTemplate<String, CachedValue> redis;

    // XFetch algorithm — probabilistically refresh before TTL expires
    // Prevents multiple threads hitting DB simultaneously when cache expires
    public <T> T getOrLoad(String key, long ttlSeconds, Supplier<T> loader) {
        CachedValue<T> cached = redis.opsForValue().get(key);

        if (cached != null) {
            long remainingTtl = redis.getExpire(key, TimeUnit.SECONDS);
            double beta = 1.0;  // tuning parameter
            double delta = System.currentTimeMillis() - cached.computeTimeMs();

            // Probabilistically refresh: higher probability as TTL approaches 0
            double refresh = -delta * beta * Math.log(Math.random());
            if (refresh < remainingTtl * 1000) {
                return cached.value();  // use cached value
            }
        }

        // Refresh cache
        long startMs = System.currentTimeMillis();
        T value = loader.get();
        long computeTimeMs = System.currentTimeMillis() - startMs;

        redis.opsForValue().set(key,
            new CachedValue<>(value, computeTimeMs),
            Duration.ofSeconds(ttlSeconds));

        return value;
    }
}

// Alternatively: use a distributed lock to prevent stampede
@Service
public class LockedCacheLoader {

    private final RedisTemplate<String, String> redis;

    public Product getProduct(UUID id) {
        String key = "product:" + id;
        String lockKey = "lock:" + key;

        // Try cache first
        String cached = redis.opsForValue().get(key);
        if (cached != null) return deserialize(cached);

        // Acquire lock (SET NX EX — atomic)
        Boolean locked = redis.opsForValue().setIfAbsent(lockKey, "1", Duration.ofSeconds(10));
        if (Boolean.TRUE.equals(locked)) {
            try {
                // Double-check after acquiring lock (another thread may have populated)
                cached = redis.opsForValue().get(key);
                if (cached != null) return deserialize(cached);

                Product product = productRepository.findById(id).orElseThrow();
                redis.opsForValue().set(key, serialize(product), Duration.ofMinutes(5));
                return product;
            } finally {
                redis.delete(lockKey);
            }
        } else {
            // Wait briefly and retry (or return stale data if available)
            Uninterruptibles.sleepUninterruptibly(50, TimeUnit.MILLISECONDS);
            return getProduct(id);
        }
    }
}
```

**Cache invalidation patterns**
```java
// Pattern 1: Event-driven invalidation via Kafka
@KafkaListener(topics = "product.updated")
public void handleProductUpdated(ProductUpdatedEvent event) {
    String key = "product:" + event.productId();
    redis.delete(key);
    caffeineCache.invalidate(key);
    log.info("Cache invalidated for product {}", event.productId());
}

// Pattern 2: Cache tags / group invalidation
@Service
public class TaggedCacheService {

    // Tag: "category:electronics" → Set of cache keys
    public void cacheWithTag(String key, Object value, String... tags) {
        redis.opsForValue().set(key, value, Duration.ofMinutes(10));
        for (String tag : tags) {
            redis.opsForSet().add("tag:" + tag, key);
        }
    }

    public void invalidateByTag(String tag) {
        Set<Object> keys = redis.opsForSet().members("tag:" + tag);
        if (keys != null) {
            redis.delete(keys.stream().map(Object::toString).collect(Collectors.toList()));
            redis.delete("tag:" + tag);
        }
    }
}

// Pattern 3: Version-based invalidation (cache key includes version)
public String cacheKey(UUID productId) {
    int version = productVersionService.getVersion(productId);
    return "product:v" + version + ":" + productId;
    // When product updates, version increments → old key is naturally invalidated
}
```

### ⚠️ Common mistakes
- **Cache stampede** — TTL expires, 1000 concurrent requests all miss cache and hit DB simultaneously; use locking or probabilistic early refresh
- **Caching null results** — `null` stored as empty string or not stored; DB hit on every request for non-existent ID; cache nulls with short TTL
- **Unbounded cache** — Caffeine/Redis without `maximumSize` or `maxmemory-policy` grows until OOM; always set eviction
- **Caching mutable shared data without invalidation** — product price in cache while DB has updated price; stale reads for hours
- **Thundering herd on startup** — all instances start cold; all queries bypass cache; pre-warm critical caches at startup

### 🔄 Version evolution
| Era | Technology |
|-----|-----------|
| 2000s | Memcached (simple KV, no persistence) |
| 2009 | Redis (data structures, persistence, pub/sub) |
| 2012 | Caffeine / Guava (in-process JVM cache) |
| 2015 | Redis Cluster (distributed, no single point of failure) |
| 2018 | Caffeine W-TinyLFU (near-optimal eviction algorithm) |
| 2020+ | Redis 6+ (ACLs, SSL, multi-threading for I/O) |

### 🎯 Best practices
- Cache key naming: `{service}:{entity}:{version}:{id}` — include version for easy invalidation
- Always set a TTL — no indefinite caching; even slowly-changing data expires eventually
- Monitor hit ratio — if < 80%, either cache is too small or data is too varied to cache effectively
- Use two-level cache: L1 (Caffeine) for sub-millisecond + L2 (Redis) for cross-instance sharing
- Warm critical caches at application startup before serving traffic

### ❓ Interview Q&A
**Q: What is cache invalidation and why is it called one of the hardest problems in computer science?**
A: Cache invalidation is ensuring the cache doesn't serve stale data after the underlying source changes. It's hard because: 1) Distributed invalidation — you must invalidate all instances' caches (Caffeine L1 on every pod). 2) Race conditions — invalidate then write can race (write happens, then old invalidation arrives and no re-population). 3) Cascade invalidation — one entity change might invalidate dozens of cache keys (all product variants). Solutions: event-driven invalidation, TTL-based expiry (accept eventual staleness), version-in-key (old versions naturally unused), write-through pattern.

**Q: Design a caching strategy for a product catalog that's read 1M times/day but updated 100 times/day.**
A: 10,000:1 read/write ratio — ideal for aggressive caching. Strategy: Cache individual products (by ID) in Redis with 10-minute TTL. On product update, publish `product.updated` event to Kafka → all instances invalidate L1 Caffeine cache and Redis L2 for that product ID. Pre-warm top-1000 products at startup. Cache search results by query hash with 5-minute TTL (or invalidate on any product update in the result set). Use CDN for public product pages with `stale-while-revalidate=600`. Expected hit ratio: > 99%.

---

## 2. Redis Patterns

### 📖 Definition
Redis is an in-memory data structure store used as a cache, message broker, distributed lock manager, session store, rate limiter, and real-time leaderboard — far beyond simple key-value caching.

### 💡 Why it exists
Many distributed systems problems (distributed locking, session storage, pub/sub messaging, rate limiting) need a fast, atomic, shared state store. Redis's atomic data structure operations enable these patterns without application-level locking.

### 💻 Complete working code

**Distributed lock (Redlock algorithm)**
```java
@Service
public class DistributedLockService {

    private final RedisTemplate<String, String> redis;

    public boolean acquireLock(String lockKey, String lockValue, long ttlSeconds) {
        Boolean result = redis.opsForValue().setIfAbsent(
            "lock:" + lockKey,
            lockValue,   // unique value (UUID) to identify lock owner
            Duration.ofSeconds(ttlSeconds)
        );
        return Boolean.TRUE.equals(result);
    }

    // Release only if we own the lock (Lua for atomicity)
    private static final String RELEASE_SCRIPT = """
        if redis.call('GET', KEYS[1]) == ARGV[1] then
            return redis.call('DEL', KEYS[1])
        else
            return 0
        end
        """;

    public boolean releaseLock(String lockKey, String lockValue) {
        Long result = redis.execute(
            new DefaultRedisScript<>(RELEASE_SCRIPT, Long.class),
            List.of("lock:" + lockKey),
            lockValue
        );
        return Long.valueOf(1L).equals(result);
    }

    // Usage
    public <T> T executeWithLock(String lockKey, long ttlSeconds, Supplier<T> operation) {
        String lockValue = UUID.randomUUID().toString();
        if (!acquireLock(lockKey, lockValue, ttlSeconds)) {
            throw new LockAcquisitionException("Could not acquire lock: " + lockKey);
        }
        try {
            return operation.get();
        } finally {
            releaseLock(lockKey, lockValue);
        }
    }
}

// Usage
orderService.executeWithLock("inventory:" + productId, 30, () -> {
    inventoryService.reserve(productId, quantity);
    return null;
});
```

**Sorted set for real-time leaderboard**
```java
@Service
public class LeaderboardService {

    private final RedisTemplate<String, String> redis;
    private static final String LEADERBOARD_KEY = "leaderboard:orders:monthly";

    public void addScore(String userId, double score) {
        redis.opsForZSet().add(LEADERBOARD_KEY, userId, score);
    }

    public void incrementScore(String userId, double delta) {
        redis.opsForZSet().incrementScore(LEADERBOARD_KEY, userId, delta);
    }

    // Top N users (highest score first)
    public List<LeaderboardEntry> getTopN(int n) {
        Set<ZSetOperations.TypedTuple<String>> entries =
            redis.opsForZSet().reverseRangeWithScores(LEADERBOARD_KEY, 0, n - 1);
        // Convert to list with rank
        int rank = 1;
        List<LeaderboardEntry> result = new ArrayList<>();
        for (ZSetOperations.TypedTuple<String> entry : entries) {
            result.add(new LeaderboardEntry(rank++, entry.getValue(), entry.getScore()));
        }
        return result;
    }

    // User's rank and score
    public Optional<LeaderboardEntry> getUserRank(String userId) {
        Long rank = redis.opsForZSet().reverseRank(LEADERBOARD_KEY, userId);
        Double score = redis.opsForZSet().score(LEADERBOARD_KEY, userId);
        return rank != null ? Optional.of(new LeaderboardEntry(rank.intValue() + 1, userId, score)) : Optional.empty();
    }
}
```

**Pub/Sub for real-time notifications**
```java
@Configuration
public class RedisPubSubConfig {

    @Bean
    public RedisMessageListenerContainer redisMessageListener(
            RedisConnectionFactory factory,
            MessageListenerAdapter listenerAdapter) {
        RedisMessageListenerContainer container = new RedisMessageListenerContainer();
        container.setConnectionFactory(factory);
        container.addMessageListener(listenerAdapter, new PatternTopic("order.*"));
        return container;
    }

    @Bean
    public MessageListenerAdapter listenerAdapter(OrderEventHandler handler) {
        return new MessageListenerAdapter(handler, "handleOrderEvent");
    }
}

@Service
public class OrderEventHandler {
    public void handleOrderEvent(String message, String channel) {
        log.info("Received event on channel {}: {}", channel, message);
        // Broadcast to WebSocket clients, etc.
    }
}

// Publisher
@Service
public class OrderEventPublisher {
    private final RedisTemplate<String, String> redis;

    public void publishOrderPlaced(UUID orderId) {
        redis.convertAndSend("order.placed", orderId.toString());
    }
}
```

### ⚠️ Common mistakes
- **No maxmemory-policy** — Redis fills disk on cache server; always set `maxmemory 4gb` and `maxmemory-policy allkeys-lru`
- **Storing large objects** — Redis is single-threaded for commands; large objects (10MB+) block all other commands for milliseconds
- **No Redis persistence for critical data** — if using Redis as session store, enable AOF or RDB; pure cache can be volatile
- **Distributed lock without unique value** — lock released by wrong owner when TTL expires mid-operation

### 🎯 Best practices
- Set `maxmemory` and `maxmemory-policy allkeys-lru` on all Redis instances
- Use Redis pipelines for bulk operations (reduces round-trips by 100×)
- Use Redis Cluster for production (3+ primary nodes for HA)
- Monitor: `redis-cli INFO stats` — `keyspace_hits`, `keyspace_misses`, `evicted_keys`
- Use Lua scripts for multi-key atomic operations (not transactions — they buffer, not lock)

### ❓ Interview Q&A
**Q: How do you implement a distributed lock with Redis and what are the edge cases?**
A: Use `SET key value NX EX ttl` for atomic acquire (NX = only if not exists, EX = TTL). For release, use a Lua script that checks the value matches our lock ID before deleting (prevents releasing someone else's lock). Edge cases: 1) Lock holder dies — TTL automatically releases the lock. 2) Lock expires mid-operation — operation continues but another process acquires lock; need idempotency. 3) Redis failover — if Redis primary fails and replica is promoted, the lock may be lost (Redlock algorithm uses 5 Redis instances for stronger guarantees). For most use cases, single Redis node + TTL is sufficient.
