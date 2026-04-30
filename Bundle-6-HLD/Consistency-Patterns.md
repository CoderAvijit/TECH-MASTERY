# Consistency Patterns

---

## 1. Outbox Pattern

### 📖 Definition
The Outbox Pattern ensures that a database write and a message/event publication are either both committed or both rolled back, by storing outgoing messages in an "outbox" table within the same database transaction as the business data change.

### 💡 Why it exists
Without the Outbox pattern, `db.save(order); kafka.publish(event)` can fail partially — the order is saved but the event is not published (or vice versa). The Outbox pattern guarantees atomicity across the database write and the message publication.

### 🌍 Real-world analogy
The Outbox pattern is like a post office drop box. You write a letter and drop it in the box in one atomic action. A mail carrier (relay worker) picks it up later and sends it. Even if the carrier is slow, the letter is safely in the box — it will be sent eventually, guaranteed.

### 🔍 Deep explanation
**The dual-write problem:**
```java
// DANGEROUS — dual write, not atomic
@Transactional
public Order placeOrder(PlaceOrderCommand cmd) {
    Order order = orderRepository.save(Order.create(cmd));
    // Application crashes here? Order saved, event lost forever!
    kafkaTemplate.send("orders", new OrderPlacedEvent(order.getId()));
    return order;
}
```

**Outbox pattern:**
1. Within the same DB transaction: save business entity + save event to `outbox` table
2. A separate relay process (poller or CDC) reads from `outbox` and publishes to Kafka
3. Once published + acknowledged, mark outbox record as published (or delete)
4. On failure: relay retries; Kafka consumer must be idempotent

**Relay implementations:**
- **Polling relay** — background thread polls `outbox` table every 100ms; simple but adds DB load
- **Debezium CDC** — PostgreSQL logical replication captures WAL changes to `outbox` table; near real-time, no polling overhead

### ❌ Bad code
```java
// Dual write — loses events on crash
@Transactional
public Order placeOrder(PlaceOrderCommand cmd) {
    Order order = orderRepository.save(Order.create(cmd));
    kafkaTemplate.send("orders.placed", OrderPlacedEvent.from(order));
    return order;
}
```

### ✅ Good code
```java
// Outbox pattern — atomic event storage
@Transactional
public Order placeOrder(PlaceOrderCommand cmd) {
    Order order = orderRepository.save(Order.create(cmd));
    outboxRepository.save(OutboxEvent.builder()
        .aggregateType("Order")
        .aggregateId(order.getId().toString())
        .eventType("OrderPlaced")
        .payload(objectMapper.writeValueAsString(OrderPlacedEvent.from(order)))
        .build());
    return order;
    // Both saves in same transaction — all-or-nothing
}
```

### 💻 Complete working code

**Outbox table and entity**
```sql
CREATE TABLE outbox_events (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type  VARCHAR(100) NOT NULL,
    aggregate_id    VARCHAR(200) NOT NULL,
    event_type      VARCHAR(100) NOT NULL,
    payload         JSONB       NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    published_at    TIMESTAMPTZ,           -- NULL = not yet published
    error           TEXT,                  -- last error if failed
    retry_count     INTEGER     NOT NULL DEFAULT 0
);

CREATE INDEX idx_outbox_unpublished ON outbox_events (created_at)
    WHERE published_at IS NULL;
```

```java
@Entity
@Table(name = "outbox_events")
@Data
@Builder
public class OutboxEvent {
    @Id UUID id;
    String aggregateType;
    String aggregateId;
    String eventType;
    @Type(JsonType.class) Object payload;
    Instant createdAt;
    Instant publishedAt;
    String error;
    int retryCount;
}

@Repository
public interface OutboxRepository extends JpaRepository<OutboxEvent, UUID> {
    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("""
        SELECT e FROM OutboxEvent e
        WHERE e.publishedAt IS NULL
          AND e.retryCount < 5
        ORDER BY e.createdAt
        LIMIT :limit
        """)
    List<OutboxEvent> findUnpublishedForUpdate(@Param("limit") int limit);
}
```

**Polling relay**
```java
@Component
@RequiredArgsConstructor
@Slf4j
public class OutboxRelay {

    private final OutboxRepository outboxRepository;
    private final KafkaTemplate<String, String> kafkaTemplate;
    private final ObjectMapper objectMapper;

    @Scheduled(fixedDelay = 100)  // poll every 100ms
    @Transactional
    public void processOutbox() {
        List<OutboxEvent> events = outboxRepository.findUnpublishedForUpdate(100);

        for (OutboxEvent event : events) {
            try {
                String topic = topicFor(event.getEventType());
                kafkaTemplate.send(topic, event.getAggregateId(), event.getPayload().toString())
                    .get(5, TimeUnit.SECONDS);  // sync send with timeout

                event.setPublishedAt(Instant.now());
                outboxRepository.save(event);

            } catch (Exception e) {
                log.error("Failed to publish outbox event {}: {}", event.getId(), e.getMessage());
                event.setRetryCount(event.getRetryCount() + 1);
                event.setError(e.getMessage());
                outboxRepository.save(event);
            }
        }
    }

    private String topicFor(String eventType) {
        return switch (eventType) {
            case "OrderPlaced"     -> "orders.placed";
            case "OrderCancelled"  -> "orders.cancelled";
            case "PaymentFailed"   -> "payments.failed";
            default -> throw new IllegalArgumentException("Unknown event type: " + eventType);
        };
    }
}
```

**Debezium CDC relay (production grade)**
```yaml
# Debezium connector config (REST API to Kafka Connect)
{
  "name": "outbox-connector",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "postgres",
    "database.port": "5432",
    "database.user": "debezium",
    "database.password": "secret",
    "database.dbname": "orderdb",
    "plugin.name": "pgoutput",
    "table.include.list": "public.outbox_events",
    "transforms": "outbox",
    "transforms.outbox.type": "io.debezium.transforms.outbox.EventRouter",
    "transforms.outbox.table.field.event.id": "id",
    "transforms.outbox.table.field.event.key": "aggregate_id",
    "transforms.outbox.table.field.event.type": "event_type",
    "transforms.outbox.table.field.event.payload": "payload",
    "transforms.outbox.route.by.field": "event_type",
    "transforms.outbox.route.topic.regex": ".*",
    "transforms.outbox.route.topic.replacement": "orders.$1"
  }
}
```

**Idempotent consumer (handle duplicate events)**
```java
@Service
@RequiredArgsConstructor
public class OrderPlacedConsumer {

    private final RedisTemplate<String, String> redis;
    private final InventoryService inventoryService;

    @KafkaListener(topics = "orders.placed", groupId = "inventory-service")
    public void handleOrderPlaced(
            @Payload String payload,
            @Header(KafkaHeaders.RECEIVED_KEY) String eventId) {

        String idempotencyKey = "processed:orders.placed:" + eventId;
        Boolean isNew = redis.opsForValue().setIfAbsent(
            idempotencyKey, "1", Duration.ofDays(7));

        if (!Boolean.TRUE.equals(isNew)) {
            log.info("Duplicate event skipped: {}", eventId);
            return;
        }

        OrderPlacedEvent event = deserialize(payload);
        inventoryService.reserveStock(event.orderId(), event.items());
    }
}
```

### ⚠️ Common mistakes
- **Polling interval too high** — polling every 5 seconds = 5 second event delay; use CDC (Debezium) or polling at 100ms
- **No cleanup of old outbox events** — outbox table grows unboundedly; delete `published_at IS NOT NULL` records older than 7 days
- **Consumer not idempotent** — relay may deliver the same event twice (at-least-once); consumer must handle duplicates
- **Outbox payload too large** — storing full domain objects in JSONB; prefer event stubs with IDs, let consumers fetch details

### 🎯 Best practices
- Use Debezium CDC in production — lower latency, no polling overhead, transactional guarantee
- Include `aggregate_id` as Kafka message key for partition-ordered processing
- Implement outbox cleanup job: delete records older than 7 days where published
- Monitor `outbox_events` with `published_at IS NULL` count — alert if > 100 pending

### ❓ Interview Q&A
**Q: How does the Outbox pattern compare to using @TransactionalEventListener(AFTER_COMMIT)?**
A: `@TransactionalEventListener(AFTER_COMMIT)` fires after the DB transaction commits and attempts to publish to Kafka. If the Kafka publish fails, the event is lost — there's no retry mechanism. The Outbox pattern stores the event in the DB (within the transaction) and uses a separate relay process that can retry indefinitely. Outbox is more resilient: even if the application crashes between commit and publish, the relay will pick it up on restart.

---

## 2. Saga Pattern

### 📖 Definition
The Saga pattern manages distributed transactions by breaking them into a sequence of local transactions, each publishing events/messages that trigger the next step. If a step fails, compensating transactions undo the previous steps.

### 💡 Why it exists
Distributed transactions (2PC) require locking across services for the duration of the transaction — expensive and availability-reducing. Sagas coordinate multi-step workflows asynchronously without holding locks.

### 🌍 Real-world analogy
A trip booking saga: Book flight → Book hotel → Book car rental. If car rental fails: Cancel hotel → Cancel flight. Each step is independently committed; failures are handled by cancellation (compensation), not rollback.

### 🔍 Deep explanation
**Choreography vs Orchestration:**

**Choreography (event-driven):**
- Services react to events; no central coordinator
- Pros: loose coupling, no single point of failure
- Cons: hard to track overall flow, distributed logic harder to debug

```
OrderService → [OrderCreated] → InventoryService → [StockReserved] → PaymentService → [PaymentCaptured] → ShippingService
                                                   → [StockFailed]  → OrderService.cancel()
```

**Orchestration (centralized coordinator):**
- Saga orchestrator directs each step, handles compensation
- Pros: explicit flow, easy to monitor, single place for business logic
- Cons: orchestrator is a central component; must be reliable

```
SagaOrchestrator:
  1. → InventoryService.reserve()
  2. ← StockReserved
  3. → PaymentService.charge()
  4. ← PaymentFailed
  5. → InventoryService.cancel() (compensation)
  6. → OrderService.markFailed()
```

### 💻 Complete working code

**Orchestration-based Saga**
```java
@Service
@RequiredArgsConstructor
public class PlaceOrderSaga {

    private final SagaRepository sagaRepository;
    private final InventoryServiceClient inventoryClient;
    private final PaymentServiceClient paymentClient;
    private final OrderRepository orderRepository;

    @Transactional
    public UUID start(PlaceOrderCommand cmd) {
        Order order = orderRepository.save(Order.create(cmd));
        SagaInstance saga = sagaRepository.save(SagaInstance.builder()
            .sagaType("PlaceOrder")
            .orderId(order.getId())
            .state(SagaState.RESERVING_INVENTORY)
            .build());

        // Step 1: Reserve inventory
        inventoryClient.reserve(ReserveInventoryCommand.from(order, saga.getId()));
        return order.getId();
    }

    // Step 2: Handle inventory response
    @KafkaListener(topics = "inventory.reserved")
    @Transactional
    public void onInventoryReserved(InventoryReservedEvent event) {
        SagaInstance saga = sagaRepository.findByOrderId(event.orderId()).orElseThrow();
        saga.setState(SagaState.CHARGING_PAYMENT);

        Order order = orderRepository.findById(event.orderId()).orElseThrow();
        paymentClient.charge(ChargePaymentCommand.from(order, saga.getId()));
        sagaRepository.save(saga);
    }

    @KafkaListener(topics = "inventory.reservation.failed")
    @Transactional
    public void onInventoryFailed(InventoryReservationFailedEvent event) {
        SagaInstance saga = sagaRepository.findByOrderId(event.orderId()).orElseThrow();
        saga.setState(SagaState.FAILED);
        orderRepository.cancel(event.orderId(), "Insufficient inventory");
        sagaRepository.save(saga);
    }

    // Step 3: Handle payment response
    @KafkaListener(topics = "payment.captured")
    @Transactional
    public void onPaymentCaptured(PaymentCapturedEvent event) {
        SagaInstance saga = sagaRepository.findByOrderId(event.orderId()).orElseThrow();
        saga.setState(SagaState.COMPLETED);
        orderRepository.confirm(event.orderId());
        sagaRepository.save(saga);
    }

    @KafkaListener(topics = "payment.failed")
    @Transactional
    public void onPaymentFailed(PaymentFailedEvent event) {
        SagaInstance saga = sagaRepository.findByOrderId(event.orderId()).orElseThrow();
        saga.setState(SagaState.COMPENSATING);

        // Compensate: cancel inventory reservation
        inventoryClient.cancelReservation(
            CancelReservationCommand.of(event.orderId(), saga.getReservationId()));
        orderRepository.cancel(event.orderId(), "Payment failed");
        sagaRepository.save(saga);
    }
}

@Entity
@Table(name = "saga_instances")
@Data @Builder
public class SagaInstance {
    @Id UUID id;
    String sagaType;
    UUID orderId;
    UUID reservationId;
    @Enumerated(EnumType.STRING)
    SagaState state;
    String failureReason;
    Instant createdAt;
    Instant updatedAt;
}

public enum SagaState {
    RESERVING_INVENTORY,
    CHARGING_PAYMENT,
    COMPENSATING,
    COMPLETED,
    FAILED
}
```

**Choreography-based Saga (simpler)**
```java
// Each service reacts to events and emits its own events

@Service  // InventoryService
public class InventoryEventHandler {

    @KafkaListener(topics = "orders.created")
    @Transactional
    public void onOrderCreated(OrderCreatedEvent event) {
        try {
            Reservation reservation = inventoryService.reserve(event.items());
            outboxRepository.save(OutboxEvent.builder()
                .eventType("StockReserved")
                .aggregateId(event.orderId().toString())
                .payload(new StockReservedEvent(event.orderId(), reservation.getId()))
                .build());
        } catch (InsufficientStockException e) {
            outboxRepository.save(OutboxEvent.builder()
                .eventType("StockReservationFailed")
                .aggregateId(event.orderId().toString())
                .payload(new StockReservationFailedEvent(event.orderId(), e.getMessage()))
                .build());
        }
    }

    @KafkaListener(topics = "payment.failed")
    @Transactional
    public void onPaymentFailed(PaymentFailedEvent event) {
        // Compensating transaction: release reserved stock
        inventoryService.cancelReservation(event.orderId());
    }
}
```

### ⚠️ Common mistakes
- **No compensation transactions** — if step 3 fails, steps 1 and 2 remain committed with no cleanup
- **Saga state not persisted** — if orchestrator crashes mid-saga, state is lost; always persist saga state to DB
- **Non-idempotent compensation** — compensation event delivered twice cancels something that was never reserved; all operations must be idempotent
- **Missing timeout handling** — if a saga step gets no response (service down), saga waits forever; implement timeouts and dead-letter handling

### 🎯 Best practices
- Persist saga state to database after every step — enables recovery after crash
- Make all saga steps idempotent (can be called multiple times safely)
- Use Outbox pattern within each saga step for at-least-once event delivery
- Implement saga timeouts: if a step doesn't respond within 5 minutes, compensate
- Visualize saga flows in monitoring (track saga state transitions)

### ❓ Interview Q&A
**Q: When would you use choreography vs orchestration in a Saga?**
A: Choreography is better for simple, short sagas (2-3 steps) where loose coupling is more important than visibility. Each service is autonomous. Orchestration is better for complex sagas (5+ steps), when you need a clear audit trail of the saga state, or when compensation logic is complex. Orchestration makes the flow explicit and debuggable — you can query the orchestrator to see where any given saga is stuck. For production order processing (which involves inventory, payment, fraud check, shipping, notifications), orchestration is usually the right choice.

---

## 3. CQRS Pattern

### 📖 Definition
CQRS (Command Query Responsibility Segregation) separates the write model (commands that change state) from the read model (queries that return data), allowing each to be optimized independently.

### 💡 Why it exists
A single model optimized for writes (normalized, ACID) is often poorly suited for reads (requires complex JOINs, aggregations). CQRS lets you maintain a denormalized read model optimized for specific query patterns.

### 🌍 Real-world analogy
A restaurant: the kitchen (command side) receives orders and works with the raw ingredients (normalized data). The menu board (query side) shows finished dish descriptions optimized for customers to read — different representation of the same food system.

### 💻 Complete working code

```java
// COMMAND side — write model (normalized)
@Service
@RequiredArgsConstructor
public class OrderCommandHandler {

    private final OrderRepository orderRepository;
    private final ApplicationEventPublisher events;

    @Transactional
    public UUID handle(PlaceOrderCommand cmd) {
        Order order = Order.create(cmd);
        orderRepository.save(order);
        events.publishEvent(new OrderPlacedEvent(order));  // triggers read model update
        return order.getId();
    }
}

// QUERY side — read model (denormalized, optimized for display)
@Entity
@Table(name = "order_summaries")  // denormalized view table
public class OrderSummary {
    @Id UUID orderId;
    String customerEmail;
    String customerName;
    String status;
    int totalCents;
    int itemCount;
    String primaryProductName;  // precomputed for display
    Instant placedAt;
}

@Repository
public interface OrderSummaryRepository extends JpaRepository<OrderSummary, UUID> {
    List<OrderSummary> findByCustomerEmailOrderByPlacedAtDesc(String email);
    Page<OrderSummary> findByStatusOrderByPlacedAtDesc(String status, Pageable pageable);
}

// READ MODEL UPDATER — listens to events, updates denormalized view
@Component
@RequiredArgsConstructor
public class OrderSummaryProjection {

    private final OrderSummaryRepository summaryRepo;
    private final CustomerRepository customerRepo;
    private final ProductRepository productRepo;

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void on(OrderPlacedEvent event) {
        Order order = event.order();
        Customer customer = customerRepo.findById(order.getCustomerId()).orElseThrow();
        String primaryProduct = order.getItems().stream()
            .max(Comparator.comparing(item -> item.getQuantity() * item.getUnitPriceCents()))
            .map(item -> productRepo.findById(item.getProductId()).map(Product::getName).orElse("Unknown"))
            .orElse("No items");

        summaryRepo.save(OrderSummary.builder()
            .orderId(order.getId())
            .customerEmail(customer.getEmail())
            .customerName(customer.getFullName())
            .status(order.getStatus().name())
            .totalCents(order.getTotalCents())
            .itemCount(order.getItems().size())
            .primaryProductName(primaryProduct)
            .placedAt(order.getPlacedAt())
            .build());
    }

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void on(OrderStatusChangedEvent event) {
        summaryRepo.findById(event.orderId()).ifPresent(summary -> {
            summary.setStatus(event.newStatus().name());
            summaryRepo.save(summary);
        });
    }
}

// QUERY CONTROLLER — uses read model directly
@RestController
@RequestMapping("/api/orders")
@RequiredArgsConstructor
public class OrderQueryController {

    private final OrderSummaryRepository summaryRepo;

    @GetMapping
    public Page<OrderSummary> listOrders(
            @RequestParam(required = false) String status,
            Pageable pageable) {
        if (status != null) return summaryRepo.findByStatusOrderByPlacedAtDesc(status, pageable);
        return summaryRepo.findAll(pageable);
    }

    @GetMapping("/customer/{email}")
    public List<OrderSummary> getCustomerOrders(@PathVariable String email) {
        return summaryRepo.findByCustomerEmailOrderByPlacedAtDesc(email);
    }
}
```

### ⚠️ Common mistakes
- **CQRS without need** — CQRS adds complexity (two models, sync mechanism, eventual consistency); only apply when read/write needs genuinely differ
- **Read model not eventually consistent** — callers must understand the read model may lag the write model by milliseconds; don't expose CQRS via API without documenting this
- **Rebuilding read model on failure** — if the projection misses events, the read model is wrong; maintain event replay capability

### 🎯 Best practices
- Apply CQRS selectively — only for use cases where read and write optimization needs diverge significantly
- Keep command and query APIs separate (`/api/commands/orders`, `/api/queries/orders`)
- Build read models from events (Event Sourcing + CQRS) for full replay capability
- Monitor read model lag — alert if projection falls behind by > 5 seconds

### ❓ Interview Q&A
**Q: What is the difference between CQRS and Event Sourcing? Are they the same?**
A: They're related but distinct. CQRS separates read and write models for optimization. Event Sourcing stores state as a sequence of events (not current state) — you rebuild state by replaying events. They're often used together: commands produce events (Event Sourcing), events update the read model (CQRS). But you can use CQRS without Event Sourcing (update the DB and sync to a read model) or Event Sourcing without CQRS (replay events to compute current state, use same model for reads and writes). CQRS+ES is powerful but complex — use only when both are genuinely needed.
