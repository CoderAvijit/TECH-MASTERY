# System Design Case Studies

---

## 1. Design a Notification System

### 📖 Definition
A notification system sends alerts, messages, and updates to users across multiple channels (email, SMS, push notification, in-app) reliably and at scale.

### 🌍 Real-world analogy
A notification system is a post office with multiple delivery methods — letters (email), telegrams (SMS), doorbells (push), and bulletin boards (in-app). The same message may be delivered via multiple methods, and delivery must be confirmed.

### 💻 Complete working code

**Step 1: Requirements**
```
Functional:
- Send notifications via: email, SMS, push notification, in-app
- Support templates with variable substitution
- User notification preferences (opt-in/out per channel)
- Track delivery status
- Retry failed notifications

Non-Functional:
- 100M notifications/day = ~1,160/second
- Delivery latency: push < 1s, email < 5s, SMS < 10s
- 99.9% delivery guarantee (not 100% — some channels are unreliable)
- Support notification batching for bulk campaigns
```

**Step 2: Estimations**
```
100M notifications/day:
  - Push: 60% = 60M/day = 700/s
  - Email: 30% = 30M/day = 350/s
  - SMS: 10% = 10M/day = 115/s

Storage:
  - Notification record: ~1KB
  - 100M/day × 365 × 1KB = 36.5TB/year
  - Keep 90 days: ~9TB (manageable)

Template storage: negligible (thousands of templates, KB each)
```

**Step 3: Architecture**
```
┌────────────────────────────────────────────────────────────────┐
│                     API Gateway / Load Balancer                │
└──────────────────────────┬─────────────────────────────────────┘
                           │
┌──────────────────────────▼─────────────────────────────────────┐
│                   Notification API Service                      │
│  POST /notifications (single)                                  │
│  POST /campaigns (bulk)                                         │
│  GET  /notifications/{id}/status                               │
└─────┬──────────────────────────────────────────────────────────┘
      │  (validate, enrich, route)
      ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Kafka Topics                             │
│  notifications.email   notifications.sms   notifications.push  │
└──────┬───────────────────────┬──────────────────┬──────────────┘
       ▼                       ▼                  ▼
┌────────────┐         ┌──────────────┐    ┌────────────────┐
│   Email    │         │     SMS      │    │  Push Notif.   │
│  Worker    │         │   Worker     │    │    Worker      │
│(SES/SendGrid│        │(Twilio/SNS)  │    │(FCM/APNs)     │
└──────┬─────┘         └──────┬───────┘    └───────┬────────┘
       │                      │                    │
       └──────────────────────┴────────────────────┘
                              │
                     ┌────────▼────────┐
                     │  Status Updates │
                     │     (Kafka)     │
                     └────────┬────────┘
                              ▼
                    ┌──────────────────┐
                    │  Notification DB  │
                    │   (PostgreSQL)    │
                    └──────────────────┘
```

**Step 4: Implementation**
```java
// Notification Service API
@RestController
@RequestMapping("/api/v1/notifications")
@RequiredArgsConstructor
public class NotificationController {

    private final NotificationService notificationService;

    @PostMapping
    public ResponseEntity<NotificationResponse> send(@Valid @RequestBody SendNotificationRequest req) {
        Notification notification = notificationService.send(req);
        return ResponseEntity.accepted().body(NotificationResponse.from(notification));
    }
}

// Domain model
@Entity
public class Notification {
    @Id UUID id;
    UUID userId;
    String templateId;
    @Enumerated(EnumType.STRING) NotificationType type;  // EMAIL, SMS, PUSH
    @Enumerated(EnumType.STRING) NotificationStatus status;  // PENDING, SENT, FAILED, DELIVERED
    @Type(JsonType.class) Map<String, String> variables;
    String recipient;  // email/phone/device token
    int retryCount;
    String failureReason;
    Instant scheduledAt;
    Instant sentAt;
    Instant deliveredAt;
    Instant createdAt;
}

// Service layer
@Service
@RequiredArgsConstructor
public class NotificationService {

    private final NotificationRepository repository;
    private final UserPreferenceService preferences;
    private final TemplateService templates;
    private final KafkaTemplate<String, String> kafka;

    @Transactional
    public Notification send(SendNotificationRequest request) {
        // 1. Check user preferences
        UserPreferences prefs = preferences.getFor(request.userId());
        if (!prefs.isChannelEnabled(request.type())) {
            return Notification.skipped(request, "User opted out");
        }

        // 2. Resolve template
        String content = templates.render(request.templateId(), request.variables());

        // 3. Get recipient (email/phone/device token)
        String recipient = resolveRecipient(request.userId(), request.type());

        // 4. Persist notification
        Notification notification = repository.save(Notification.builder()
            .userId(request.userId())
            .templateId(request.templateId())
            .type(request.type())
            .status(NotificationStatus.PENDING)
            .variables(request.variables())
            .recipient(recipient)
            .createdAt(Instant.now())
            .build());

        // 5. Publish to channel-specific topic (via Outbox pattern)
        String topic = "notifications." + request.type().name().toLowerCase();
        kafka.send(topic, notification.getId().toString(), content);

        return notification;
    }
}

// Email worker
@Service
@RequiredArgsConstructor
public class EmailWorker {

    private final SesClient ses;
    private final NotificationRepository repository;

    @KafkaListener(topics = "notifications.email", concurrency = "10")
    @Transactional
    public void processEmail(
            @Payload String content,
            @Header(KafkaHeaders.RECEIVED_KEY) String notificationId) {

        Notification notification = repository.findById(UUID.fromString(notificationId)).orElseThrow();

        try {
            ses.sendEmail(SendEmailRequest.builder()
                .destination(Destination.builder().toAddresses(notification.getRecipient()).build())
                .message(Message.builder()
                    .subject(Content.builder().data("Notification").build())
                    .body(Body.builder().text(Content.builder().data(content).build()).build())
                    .build())
                .source("noreply@example.com")
                .build());

            notification.setStatus(NotificationStatus.SENT);
            notification.setSentAt(Instant.now());

        } catch (Exception e) {
            notification.setRetryCount(notification.getRetryCount() + 1);
            notification.setFailureReason(e.getMessage());
            if (notification.getRetryCount() >= 3) {
                notification.setStatus(NotificationStatus.FAILED);
            }
        }

        repository.save(notification);
    }
}
```

**Trade-offs discussed:**
```
Push vs Pull delivery for status:
- Webhook (push): provider calls back our endpoint on delivery
  → Real-time but requires public endpoint + retry from provider
- Polling (pull): we poll provider API for status
  → Simpler but delayed; OK for email/SMS, bad for push

Notification deduplication:
- Same notification sent twice (retry on network failure)
- Solution: idempotency key in request → check before processing
- Or: `notification_id` in Kafka message key → Kafka deduplication within window

Rate limiting per user:
- Don't send 100 emails to same user in 1 hour
- Counter in Redis per (userId, channel, window)
- Digest: batch multiple notifications into one email

Bulk campaigns:
- Send to 10M users at once
- Rate: 10M / 3600 seconds ≈ 2,778/second
- Partition by user_id for ordered delivery
- Use batch API of email providers (SES: 50/request)
- Track campaign progress via materialized view
```

### ❓ Interview Q&A
**Q: How do you handle notification delivery failures with retries without spamming users?**
A: Exponential backoff with jitter per notification: attempt 1 immediately, retry 2 after 1 min, retry 3 after 5 min, retry 4 after 30 min, mark FAILED after 3-5 attempts. For transient failures (provider rate limit, timeout): retry. For permanent failures (invalid email, unsubscribed): mark FAILED, update user contact info as invalid. For push notifications: use FCM/APNs canonical IDs to handle token rotation. Never retry after permanent delivery failure codes (user removed app, invalid token).

---

## 2. Design a Rate Limiter Service

### 📖 Definition
A standalone rate limiter service (or library) that enforces request limits across multiple services in a distributed system, preventing API abuse and ensuring fair resource allocation.

### 💻 Complete working code

**Rate limiter service design**
```java
// Standalone rate limiter service API
@RestController
@RequestMapping("/api/v1/rate-limit")
@RequiredArgsConstructor
public class RateLimiterController {

    private final RateLimiterService rateLimiter;

    @PostMapping("/check")
    public ResponseEntity<RateLimitResult> checkRateLimit(@RequestBody RateLimitRequest request) {
        RateLimitResult result = rateLimiter.check(request);
        if (!result.allowed()) {
            return ResponseEntity.status(429).body(result);
        }
        return ResponseEntity.ok(result);
    }
}

public record RateLimitRequest(
    String key,          // "api-key:abc123" or "ip:1.2.3.4"
    String rule,         // "default", "premium", "enterprise"
    int cost             // usually 1, but expensive endpoints cost more
) {}

public record RateLimitResult(
    boolean allowed,
    long remaining,
    long resetAt,
    String retryAfter
) {}

// Sliding window counter implementation
@Service
@RequiredArgsConstructor
public class RateLimiterService {

    private final RedisTemplate<String, String> redis;

    // Rate limit rules
    private static final Map<String, int[]> RULES = Map.of(
        "default",    new int[]{100, 60},    // 100 req per 60 seconds
        "premium",    new int[]{1000, 60},
        "enterprise", new int[]{10000, 60}
    );

    // Sliding window with Redis Sorted Set (log-based)
    private static final String SLIDING_WINDOW_LUA = """
        local key = KEYS[1]
        local window = tonumber(ARGV[1])   -- window in seconds
        local limit = tonumber(ARGV[2])    -- max requests
        local now = tonumber(ARGV[3])      -- current time in ms
        local cost = tonumber(ARGV[4])     -- request cost
        
        -- Remove old entries outside the window
        redis.call('ZREMRANGEBYSCORE', key, 0, now - window * 1000)
        
        -- Count current requests in window
        local count = redis.call('ZCARD', key)
        
        if count + cost > limit then
            local oldest = redis.call('ZRANGE', key, 0, 0, 'WITHSCORES')
            local reset_at = tonumber(oldest[2] or now) + window * 1000
            return {0, limit - count, reset_at}  -- denied
        end
        
        -- Add current request(s)
        for i = 1, cost do
            redis.call('ZADD', key, now, now .. '-' .. i)
        end
        redis.call('EXPIRE', key, window + 1)
        
        return {1, limit - count - cost, now + window * 1000}  -- allowed
        """;

    public RateLimitResult check(RateLimitRequest request) {
        int[] rule = RULES.getOrDefault(request.rule(), RULES.get("default"));
        int limit = rule[0];
        int windowSeconds = rule[1];

        String key = "rl:" + request.key();
        long now = System.currentTimeMillis();

        List<Long> result = redis.execute(
            new DefaultRedisScript<>(SLIDING_WINDOW_LUA, List.class),
            List.of(key),
            String.valueOf(windowSeconds),
            String.valueOf(limit),
            String.valueOf(now),
            String.valueOf(request.cost())
        );

        boolean allowed = result.get(0) == 1L;
        long remaining = result.get(1);
        long resetAt = result.get(2) / 1000;

        return new RateLimitResult(allowed, remaining, resetAt,
            allowed ? null : String.valueOf(resetAt - now / 1000));
    }
}
```

**How rate limiter integrates with API Gateway**
```yaml
# Spring Cloud Gateway with external rate limiter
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
                rate-limiter: "#{@externalRateLimiter}"

@Bean
public RateLimiter externalRateLimiter() {
    return (id, route) -> {
        String apiKey = exchange.getRequest().getHeaders().getFirst("X-API-Key");
        RateLimitResult result = rateLimiterClient.check(new RateLimitRequest(apiKey, "default", 1));
        return Mono.just(new Response(result.allowed(), Map.of(
            "X-RateLimit-Remaining", String.valueOf(result.remaining()),
            "X-RateLimit-Reset", String.valueOf(result.resetAt())
        )));
    };
}
```

### ❓ Interview Q&A
**Q: Design a rate limiter for a distributed system with 10 API gateway nodes.**
A: Use Redis as the shared counter store. Each gateway node checks and decrements the user's rate limit counter in Redis atomically using a Lua script. For the sliding window algorithm: a Redis Sorted Set stores request timestamps; on each request, remove entries older than the window, count remaining, add new entry if under limit — all in one atomic Lua script. For very high throughput (millions RPS), local rate limiting with Redis sync: each node has a local counter that's reset every second; a background thread syncs the sum to Redis; allows 5-10% overcounting but reduces Redis RPS by 100×. The right choice depends on how strict the limit enforcement needs to be.

---

## 3. Design Twitter/X Feed

### 📖 Definition
Design a social media feed system that shows a user's timeline — posts from accounts they follow — with recent posts first, at scale.

### 💻 Architecture and trade-offs

**Requirements**
```
Functional:
- Users post tweets (280 chars + media)
- Users follow/unfollow other users
- Timeline: see tweets from followed users, newest first
- Search tweets by hashtag
- Trending topics

Non-Functional:
- 500M users, 200M DAU
- 500M tweets/day = ~5,800/s writes
- 28B timeline views/day = ~325,000/s reads
- Read:write ratio = 100:1
- Latency: timeline load < 500ms P99
```

**The fan-out problem:**
```
Option A: Fan-out on Write (push model)
When user A tweets:
  For each of A's followers → write tweet to follower's timeline cache
  
  Pro: timeline reads are O(1) — just read from cache
  Con: celebrity with 100M followers × 1 tweet = 100M cache writes (slow!)
  
Option B: Fan-out on Read (pull model)  
When user reads timeline:
  Fetch all followed users' recent tweets → merge → return
  
  Pro: writes are O(1) — just save the tweet
  Con: reads are O(following_count) — too slow for power users following 5000 accounts

Option C: Hybrid (Twitter's actual approach)
  - Regular users (<1M followers): fan-out on write
  - Celebrities (>1M followers): fan-out on read (merge at read time)
  - Timeline = fan-out cache + real-time celebrity tweets merged at read
```

**Implementation**
```java
@Service
@RequiredArgsConstructor
public class TweetService {

    private final TweetRepository tweetRepo;
    private final FollowerService followerService;
    private final TimelineCache timelineCache;
    private final KafkaTemplate<String, TweetEvent> kafka;

    @Transactional
    public Tweet post(PostTweetCommand cmd) {
        // Save tweet
        Tweet tweet = tweetRepo.save(Tweet.create(cmd));

        // Determine fan-out strategy
        long followerCount = followerService.countFollowers(cmd.userId());
        kafka.send("tweets.posted", TweetEvent.builder()
            .tweetId(tweet.getId())
            .authorId(cmd.userId())
            .followerCount(followerCount)
            .isCelebrity(followerCount > 1_000_000)
            .build());

        return tweet;
    }

    // Timeline — hybrid model
    public List<Tweet> getTimeline(UUID userId, String cursor, int limit) {
        // 1. Get precomputed timeline from cache (regular users' tweets)
        List<UUID> tweetIds = timelineCache.getTimeline(userId, cursor, limit);

        // 2. Merge celebrity tweets in real-time
        List<UUID> followedCelebrities = followerService.getFollowedCelebrities(userId);
        List<UUID> celebrityTweetIds = tweetRepo.findRecentByAuthors(followedCelebrities, limit);

        // 3. Merge and sort by recency
        List<UUID> mergedIds = mergeSorted(tweetIds, celebrityTweetIds);
        return tweetRepo.findAllByIdIn(mergedIds.subList(0, Math.min(limit, mergedIds.size())));
    }
}

// Fan-out worker
@KafkaListener(topics = "tweets.posted")
public void fanOut(TweetEvent event) {
    if (event.isCelebrity()) {
        return;  // celebrities' tweets fetched at read time
    }

    // Fan out to followers' timeline caches
    List<UUID> followers = followerService.getFollowers(event.authorId());

    // Batch update timeline caches
    for (List<UUID> batch : partition(followers, 1000)) {
        batch.forEach(followerId -> {
            timelineCache.prepend(followerId, event.tweetId());
            timelineCache.trim(followerId, 800);  // keep last 800 tweets in cache
        });
    }
}

// Timeline cache (Redis Sorted Set — score = tweet timestamp)
@Service
@RequiredArgsConstructor
public class TimelineCache {

    private final RedisTemplate<String, String> redis;

    public void prepend(UUID userId, UUID tweetId) {
        String key = "timeline:" + userId;
        double score = System.currentTimeMillis();
        redis.opsForZSet().add(key, tweetId.toString(), score);
    }

    public void trim(UUID userId, int maxSize) {
        String key = "timeline:" + userId;
        redis.opsForZSet().removeRange(key, 0, -(maxSize + 1));
    }

    public List<UUID> getTimeline(UUID userId, String cursor, int limit) {
        String key = "timeline:" + userId;
        double maxScore = cursor != null ? Double.parseDouble(cursor) : Double.MAX_VALUE;

        Set<String> tweetIds = redis.opsForZSet()
            .reverseRangeByScore(key, 0, maxScore, 0, limit);

        return tweetIds.stream().map(UUID::fromString).collect(Collectors.toList());
    }
}
```

**Key design decisions**
```
Tweet storage:
- Tweets: Cassandra (write-heavy, distributed, time-range scans)
- Partitioned by (author_id, month) for efficient reads per author

Media storage:
- Images/videos → S3 → CDN (CloudFront)
- Thumbnail generation: Lambda triggered by S3 upload event

Search (hashtags):
- Elasticsearch index on tweet content, hashtags
- Sync via Kafka → Elasticsearch sink connector

Trending topics:
- Count hashtag occurrences per minute using sliding window
- Redis Sorted Set: ZINCRBY "trending:2024-01-15:10:30", score, "#hashtag"
- Top 10 by score → trending topics

Hot tweets (viral):
- Cache individual tweets in Redis (TTL 1h for < 10K views, 24h for viral)
- CDN for tweet metadata on viral tweets
```

### ❓ Interview Q&A
**Q: How does Twitter handle the celebrity tweet problem in their fan-out approach?**
A: Twitter uses a hybrid approach. For regular users (<1M followers), tweets are proactively pushed to all followers' timeline caches (fan-out on write). For celebrities (>1M followers), their tweets are NOT pushed to follower caches — they're stored only in the celebrity's own tweet store. When a user loads their timeline, the system reads their precomputed cache (regular users' tweets) and merges in real-time the latest tweets from any celebrities they follow. This bounds the write amplification: even if Elon Musk tweets, it's written once to his store — not 100M times to follower caches.
