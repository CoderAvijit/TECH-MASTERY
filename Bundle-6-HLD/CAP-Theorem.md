# CAP Theorem & Distributed Systems

---

## 1. CAP Theorem

### 📖 Definition
The CAP Theorem states that a distributed system can guarantee at most two of three properties simultaneously: **C**onsistency (every read receives the most recent write), **A**vailability (every request receives a response), and **P**artition tolerance (the system continues operating despite network partitions).

### 💡 Why it exists
Distributed systems always experience network partitions (cable cut, timeout, routing failure). CAP theorem forces architects to explicitly choose: when a partition occurs, do you sacrifice Consistency (serve possibly stale data) or Availability (reject requests until partition heals)?

### 🌍 Real-world analogy
Three accountants (C, A, P) — you can only hire two. If you hire C+A (consistent + available): impossible to guarantee when accountants in different buildings can't communicate (partition). So in reality, P is always required. The real choice is CA during normal operation, but must choose C or A during partition.

### 🔍 Deep explanation
**Why P is non-negotiable:** Network partitions are not optional — any distributed system will experience them (network failures, slow nodes, GC pauses). Giving up P means giving up distribution. So the real trade-off is: **CP vs AP**.

**CP (Consistent + Partition-tolerant):**
- During partition: refuse writes/reads rather than serve stale data
- Examples: ZooKeeper, HBase, MongoDB (default), Redis (Cluster with WAIT), etcd
- Use when: financial transactions, inventory, leader election — correctness > availability

**AP (Available + Partition-tolerant):**
- During partition: serve data (possibly stale) and accept writes (possible divergence)
- Examples: Cassandra, CouchDB, DynamoDB (eventual), DNS
- Use when: shopping cart, user preferences, social media feeds — availability > consistency

**Database examples:**
| Database | Default Mode | CAP Position |
|----------|-------------|-------------|
| PostgreSQL (single) | Consistent | CA (single node — no partition) |
| PostgreSQL + Streaming Replication | Consistent | CP (sync) or AP (async with lag) |
| Cassandra | Eventually consistent | AP |
| DynamoDB | Eventually consistent | AP (strongly consistent reads available) |
| ZooKeeper | Consistent | CP |
| Redis Cluster | Eventually consistent | AP |
| etcd | Consistent | CP |

**Beyond CAP — PACELC:**
PACELC extends CAP: "if Partition, choose Availability or Consistency; Else (no partition), choose Latency or Consistency."
- Latency-Consistency trade-off exists even without partitions
- DynamoDB: PA/EL (available during partition, low latency normally)
- MongoDB: PC/EC (consistent during partition, consistent normally)

### ❌ Bad code (Design mistake)
```java
// Assuming distributed database is always consistent
// Using two services with separate DBs as if they were one
@Transactional  // local transaction only!
public void placeOrder(Order order) {
    orderRepository.save(order);          // saves to order-service DB
    inventoryService.reduce(order);       // calls inventory-service (separate DB!)
    // If inventory-service call fails AFTER order saved: inconsistency!
    // @Transactional only covers the local DB, not the remote call
}
```

### ✅ Good code
```java
// Acknowledge the distribution — use Saga pattern
@Service
public class PlaceOrderSaga {

    @Transactional
    public void start(PlaceOrderCommand cmd) {
        Order order = orderRepository.save(Order.create(cmd));
        // Publish event — inventory service subscribes and reserves stock
        eventPublisher.publish(new OrderCreatedEvent(order.getId(), cmd.items()));
        // If inventory reservation fails → compensation event → cancel order
    }

    @EventHandler
    public void onInventoryReservationFailed(InventoryReservationFailedEvent event) {
        orderRepository.cancel(event.orderId(), "Insufficient inventory");
    }
}
```

### 💻 Complete working code

**Demonstrating consistency vs availability trade-off**
```java
// PostgreSQL synchronous replication — CP during partition
@Configuration
public class DatabaseConfig {
    // Primary DB
    @Bean
    @Primary
    public DataSource primaryDataSource() {
        return DataSourceBuilder.create()
            .url("jdbc:postgresql://primary:5432/orderdb")
            .build();
    }

    // Read replica — may serve stale data (AP behavior for reads)
    @Bean
    @Qualifier("replica")
    public DataSource replicaDataSource() {
        return DataSourceBuilder.create()
            .url("jdbc:postgresql://replica:5432/orderdb")
            .build();
    }
}

// Route reads to replica (acceptable staleness)
@Service
public class ProductService {

    @Autowired @Qualifier("replica")
    private JdbcTemplate replicaJdbc;

    @Autowired
    private JdbcTemplate primaryJdbc;

    // Read from replica — fast but possibly 50-100ms stale
    public List<Product> listProducts() {
        return replicaJdbc.query("SELECT * FROM products WHERE is_active = true", PRODUCT_MAPPER);
    }

    // Write and immediately re-read: use primary to avoid replica lag
    public Product createProduct(Product product) {
        primaryJdbc.update("INSERT INTO products ...", ...);
        return primaryJdbc.queryForObject("SELECT * FROM products WHERE id = ?", PRODUCT_MAPPER, product.getId());
    }
}
```

**Cassandra — AP database configuration**
```java
@Configuration
public class CassandraConfig extends AbstractCassandraConfiguration {

    @Override
    protected String getKeyspaceName() { return "orderdb"; }

    // ConsistencyLevel.ONE — available during partition, may read stale
    @Bean
    public CqlSessionFactoryBean cassandraSession() {
        CqlSessionFactoryBean session = new CqlSessionFactoryBean();
        session.setContactPoints("cassandra-1,cassandra-2,cassandra-3");
        session.setKeyspaceName("orderdb");
        return session;
    }
}

// CQL: Create table with appropriate replication factor
/*
CREATE KEYSPACE orderdb WITH replication = {
    'class': 'NetworkTopologyStrategy',
    'us-east': 3,   -- 3 replicas in us-east
    'eu-west': 3    -- 3 replicas in eu-west
} AND durable_writes = true;

-- Consistency choices:
-- QUORUM: majority of replicas must agree -- CP behavior
-- ONE: any one replica -- AP behavior (may be stale)
-- LOCAL_QUORUM: majority in local DC -- balance of both
*/

@Repository
public class CassandraOrderRepository {

    private final CqlSession session;

    public Optional<Order> findById(UUID orderId) {
        // LOCAL_QUORUM: consistent within local DC, eventually consistent globally
        Statement stmt = SimpleStatement.builder(
            "SELECT * FROM orders WHERE id = ?"
        ).addPositionalValues(orderId)
         .setConsistencyLevel(ConsistencyLevel.LOCAL_QUORUM)
         .build();
        return session.execute(stmt).one() != null
            ? Optional.of(mapToOrder(session.execute(stmt).one()))
            : Optional.empty();
    }
}
```

**ZooKeeper — CP system for distributed coordination**
```java
// ZooKeeper: consistent leader election — only one node wins
@Component
public class LeaderElection {

    private final CuratorFramework curator;
    private final LeaderLatch leaderLatch;

    public void start() throws Exception {
        leaderLatch = new LeaderLatch(curator, "/services/order-processor/leader");
        leaderLatch.addListener(new LeaderLatchListener() {
            @Override
            public void isLeader() {
                log.info("Became leader — starting order processing");
                orderProcessor.startProcessing();
            }

            @Override
            public void notLeader() {
                log.info("Lost leadership — stopping order processing");
                orderProcessor.stopProcessing();
            }
        });
        leaderLatch.start();
        // During ZK partition: election pauses (CP — prefer consistency over availability)
    }
}
```

### ⚠️ Common mistakes
- **"I want CAP"** — you can't have all three during a partition; explicitly choose your trade-off
- **Assuming database replication is instant** — async replication has lag (seconds); reads from replica may be stale
- **Using a CP system where you need high availability** — ZooKeeper pauses during partition; don't use it for data serving
- **Ignoring PACELC** — even without partitions, there's a latency/consistency trade-off (synchronous replication vs. async)

### 🎯 Best practices
- Choose AP for user-facing services where availability > consistency (catalog, cart, notifications)
- Choose CP for coordination and financial operations (inventory reservation, payments, leader election)
- Document your consistency choices in ADRs (Architecture Decision Records)
- Design for eventual consistency: idempotent operations, conflict resolution strategies

### ❓ Interview Q&A
**Q: Is it possible to have all three CAP properties?**
A: No, and specifically: P (partition tolerance) is non-negotiable in any real distributed system. Network partitions WILL happen. So the practical choice is CP (sacrifice availability during partition) or AP (sacrifice consistency during partition). A "CA" system is essentially a single-node system (no distribution → no partition risk) — it doesn't scale. When you see databases advertised as "CA," they typically mean "consistent and available when the network is healthy" — which is true for all databases.

---

## 2. Consistency Patterns & BASE

### 📖 Definition
BASE (Basically Available, Soft-state, Eventually Consistent) is the alternative to ACID for distributed systems. It accepts temporary inconsistency in exchange for higher availability and performance.

### 💡 Why it exists
ACID requires coordination between nodes (distributed transactions), which is slow and reduces availability. BASE accepts that distributed systems will be temporarily inconsistent and designs to handle it gracefully.

### 🌍 Real-world analogy
A bank's ATM network is BASE: you can withdraw money from an ATM even when it's offline from the central bank (Basically Available). Your account state might not reflect the withdrawal immediately (Soft state). All transactions sync when connectivity is restored (Eventually consistent). This is why you can sometimes overdraw during network issues.

### 🔍 Deep explanation
**Consistency models (weakest to strongest):**

| Model | Description | Example |
|-------|-------------|---------|
| Eventual | All reads eventually return the latest write | DNS, DynamoDB default |
| Monotonic Read | Once you read a value, you never read an older one | Session guarantees |
| Read-Your-Writes | After a write, you always read your own write | Required for UX |
| Consistent Prefix | Reads see writes in the order they were written | Cassandra |
| Causal | Causally related writes are seen in order | Facebook posts+comments |
| Linearizable | Strongest — equivalent to a single copy | ZooKeeper, etcd |
| Serializable | Transactions appear in a serial order | PostgreSQL Serializable |

**Conflict resolution (for AP systems):**
- **Last Write Wins (LWW)** — timestamp-based; simple but risks losing writes
- **Vector Clocks** — track causality; detect concurrent writes
- **CRDTs** — Conflict-free Replicated Data Types; mathematically guaranteed to merge without conflict
  - G-Counter: only increments (distributed visit counter)
  - LWW-Register: last write wins per field
  - OR-Set: add/remove set with unique tags

### 💻 Complete working code

**Shopping cart as AP with CRDT-like merge**
```java
// Shopping cart: user adds/removes items on different devices while offline
// When online: merge carts without data loss

@Service
public class CartService {

    private final RedisTemplate<String, Cart> redis;

    // Merge carts using last-write-wins per item (simple CRDT-like)
    public Cart mergeCarts(Cart local, Cart remote) {
        Map<UUID, CartItem> merged = new HashMap<>();

        // Add all local items
        local.items().forEach(item -> merged.put(item.productId(), item));

        // Merge remote items (last write wins per item based on timestamp)
        remote.items().forEach(item -> {
            merged.merge(item.productId(), item, (existing, incoming) ->
                incoming.updatedAt().isAfter(existing.updatedAt()) ? incoming : existing
            );
        });

        // Items removed (quantity = 0) override older adds
        // But if remote has qty > 0 and local deleted, and local deletion is newer: keep deletion

        return new Cart(merged.values().stream()
            .filter(item -> item.quantity() > 0)
            .collect(Collectors.toList()));
    }
}

// Idempotent order processing (handle duplicate events safely)
@Service
public class IdempotentOrderProcessor {

    private final Set<String> processedEventIds = ConcurrentHashMap.newKeySet();  // or Redis SET

    @KafkaListener(topics = "order.created")
    public void processOrder(OrderCreatedEvent event) {
        // Exactly-once processing via idempotency key
        String idempotencyKey = "order:created:" + event.orderId();

        if (!redis.opsForValue().setIfAbsent(idempotencyKey, "processed", Duration.ofDays(7))) {
            log.info("Duplicate event ignored: {}", event.orderId());
            return;  // already processed
        }

        try {
            doProcessOrder(event);
        } catch (Exception e) {
            redis.delete(idempotencyKey);  // allow retry
            throw e;
        }
    }
}
```

**Saga compensating transactions (for eventual consistency)**
```java
// When distributed transaction fails midway: compensate (undo) completed steps
@Service
public class OrderSaga {

    @Transactional
    public void placeOrder(PlaceOrderCommand cmd) {
        // Step 1: Reserve inventory
        InventoryReservation reservation = inventoryService.reserve(cmd.items());

        // Step 2: Create order
        Order order = null;
        try {
            order = orderRepository.save(Order.create(cmd, reservation.id()));
        } catch (Exception e) {
            // Compensate step 1
            inventoryService.cancelReservation(reservation.id());
            throw e;
        }

        // Step 3: Charge payment
        try {
            paymentService.charge(order);
        } catch (Exception e) {
            // Compensate step 2
            orderRepository.cancel(order.getId(), "Payment failed");
            // Compensate step 1
            inventoryService.cancelReservation(reservation.id());
            throw e;
        }

        // All steps succeeded — confirm inventory reservation
        inventoryService.confirmReservation(reservation.id());
    }
}
```

**Vector clock for causal consistency**
```java
// Track causal ordering of events across distributed nodes
@Data
public class VectorClock {
    private final Map<String, Long> clock = new ConcurrentHashMap<>();

    public void increment(String nodeId) {
        clock.merge(nodeId, 1L, Long::sum);
    }

    public void merge(VectorClock other) {
        other.getClock().forEach((node, time) ->
            clock.merge(node, time, Math::max));
    }

    // Returns: BEFORE, AFTER, CONCURRENT, EQUAL
    public Ordering compare(VectorClock other) {
        boolean thisAhead = false, otherAhead = false;
        Set<String> allNodes = new HashSet<>(clock.keySet());
        allNodes.addAll(other.clock.keySet());

        for (String node : allNodes) {
            long thisTime = clock.getOrDefault(node, 0L);
            long otherTime = other.clock.getOrDefault(node, 0L);
            if (thisTime > otherTime) thisAhead = true;
            if (thisTime < otherTime) otherAhead = true;
        }

        if (thisAhead && !otherAhead) return Ordering.AFTER;
        if (!thisAhead && otherAhead) return Ordering.BEFORE;
        if (!thisAhead && !otherAhead) return Ordering.EQUAL;
        return Ordering.CONCURRENT;  // conflict — needs resolution
    }
}
```

### ⚠️ Common mistakes
- **Assuming eventual consistency is "fast enough"** — in practice, Cassandra replication is milliseconds, but during partition, could be minutes or hours; design UI to handle stale data gracefully
- **No read-your-writes guarantee** — user updates profile, immediately reads it back and sees old value; use consistent reads or sticky routing after writes
- **No idempotency for retries** — retry of a payment creates duplicate charges; every mutating operation needs an idempotency key

### 🎯 Best practices
- Implement idempotency keys for all critical operations (payments, order placement)
- Design compensating transactions for every step in a distributed workflow
- Use monotonic read sessions in Cassandra (`session.execute(bound.setConsistencyLevel(LOCAL_QUORUM))`)
- Show users indication when data might be stale (e.g., "updated 2 minutes ago — refresh for latest")

### ❓ Interview Q&A
**Q: How do you handle the situation where a user updates their profile and immediately doesn't see the change?**
A: This is the "read-your-writes" consistency violation caused by serving reads from asynchronous replicas. Solutions: 1) After a write, route subsequent reads for that user to the primary for 10-30 seconds. 2) Include a `version` or `updated_at` in the response; client sends it in the next request and the server waits/retries until the replica is current. 3) Use synchronous replication for critical entities (user profile) even if async for others. 4) Use a session token that includes the write version; reads check version before serving from replica.
