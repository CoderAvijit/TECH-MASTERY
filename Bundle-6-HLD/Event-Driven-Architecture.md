# Event-Driven Architecture

---

## 1. Event-Driven Architecture Fundamentals

### 📖 Definition
Event-Driven Architecture (EDA) is a design pattern where components communicate by producing and consuming events — records of things that happened — rather than direct synchronous calls. Services are decoupled: producers don't know who consumes events.

### 💡 Why it exists
Synchronous REST calls couple services temporally (both must be running) and structurally (caller knows callee's API). Events decouple producers from consumers: the order service publishes `OrderPlaced` and doesn't care which services listen.

### 🌍 Real-world analogy
EDA is like a news broadcast. The TV station (producer) broadcasts news. Multiple viewers (consumers) watch — the station doesn't know who's watching. A new viewer can tune in without the station changing anything. Compare to a phone call (synchronous REST): the caller must dial specifically and wait for a specific person to answer.

### 🔍 Deep explanation
**Event categories:**
- **Event notification** — "something happened" (tiny payload, consumer fetches details)
- **Event-carried state transfer** — "something happened + here's all the relevant data" (fat event, consumer needs no further calls)
- **Domain event** — business fact: `OrderPlaced`, `PaymentFailed`, `UserRegistered`
- **Integration event** — cross-service domain event (published to message broker)
- **Change Data Capture (CDC) event** — database row change captured from WAL

**Event anatomy:**
```json
{
  "eventId": "evt-123",            // unique event ID (idempotency key)
  "eventType": "OrderPlaced",      // discriminator
  "aggregateId": "order-456",      // which aggregate it happened to
  "aggregateType": "Order",
  "occurredAt": "2024-01-15T10:30:00Z",  // when it happened (past tense)
  "version": 1,                    // event schema version
  "correlationId": "req-789",      // original request ID for tracing
  "causationId": "evt-012",        // event that caused this event
  "data": {
    "customerId": "cust-123",
    "items": [...]
  }
}
```

**EDA patterns:**
- **Event streaming** (Kafka) — events stored durably, replayed, processed in order; event log is the source of truth
- **Message queuing** (SQS, RabbitMQ) — events consumed once and deleted; for task distribution
- **Pub/Sub** (SNS, Redis Pub/Sub) — events broadcast to all subscribers; typically not durable

**When NOT to use events:**
- When you need a synchronous response (REST is simpler)
- When strict ordering with single consumer is needed and volume is low
- When the event processing chain is complex and hard to debug

### ❌ Bad code
```java
// Event with generic payload — loses schema, hard to evolve
publisher.publish("order.placed", orderId.toString());  // consumers must fetch details

// Mutable events — events should be immutable facts
@Data
public class OrderEvent {
    private String status;  // mutable — consumers can't trust they received the original state
    private String message; // ambiguous
}
```

### ✅ Good code
```java
// Immutable, self-contained event
public record OrderPlacedEvent(
    UUID eventId,
    UUID orderId,
    UUID customerId,
    List<OrderItem> items,
    int totalCents,
    Instant occurredAt,
    String correlationId
) {
    // Events are immutable value objects — no setters
}
```

### 💻 Complete working code

**Event sourcing pattern**
```java
// Events are stored, not state — current state is derived from event replay
@Entity
@Table(name = "order_events")
public class OrderEvent {
    @Id UUID id;
    UUID orderId;
    String eventType;  // OrderCreated, ItemAdded, OrderConfirmed, OrderCancelled
    @Column(columnDefinition = "jsonb") String data;
    int sequenceNumber;  // monotonically increasing per aggregate
    Instant occurredAt;
}

// Aggregate — rebuilds state from events
public class Order {
    private UUID id;
    private OrderStatus status;
    private List<OrderItem> items = new ArrayList<>();
    private int totalCents;
    private final List<OrderEvent> pendingEvents = new ArrayList<>();

    // Reconstitute from event stream
    public static Order reconstitute(List<OrderEvent> events) {
        Order order = new Order();
        events.forEach(order::apply);
        return order;
    }

    // Command handlers produce events
    public void placeOrder(PlaceOrderCommand cmd) {
        if (status != null) throw new OrderAlreadyPlacedException(id);
        addEvent(new OrderCreatedEvent(UUID.randomUUID(), cmd.customerId(), cmd.items()));
    }

    public void cancel(String reason) {
        if (status == OrderStatus.DELIVERED) throw new CannotCancelDeliveredOrderException(id);
        addEvent(new OrderCancelledEvent(UUID.randomUUID(), id, reason));
    }

    // Event handlers mutate state
    private void apply(OrderEvent event) {
        switch (event.getEventType()) {
            case "OrderCreated" -> {
                OrderCreatedEvent e = deserialize(event.getData(), OrderCreatedEvent.class);
                this.id = e.orderId();
                this.status = OrderStatus.PENDING;
                this.items = new ArrayList<>(e.items());
                this.totalCents = e.items().stream()
                    .mapToInt(i -> i.quantity() * i.unitPriceCents()).sum();
            }
            case "OrderCancelled" -> this.status = OrderStatus.CANCELLED;
        }
    }

    private void addEvent(Object event) {
        OrderEvent stored = OrderEvent.builder()
            .id(UUID.randomUUID())
            .orderId(this.id)
            .eventType(event.getClass().getSimpleName())
            .data(serialize(event))
            .sequenceNumber(pendingEvents.size() + 1)
            .occurredAt(Instant.now())
            .build();
        apply(stored);         // update in-memory state
        pendingEvents.add(stored);  // to be persisted
    }
}

// Repository: load by replaying events
@Repository
public class OrderEventSourcedRepository {

    private final JdbcTemplate jdbc;

    public Order findById(UUID orderId) {
        List<OrderEvent> events = jdbc.query(
            "SELECT * FROM order_events WHERE order_id = ? ORDER BY sequence_number",
            ORDER_EVENT_ROW_MAPPER, orderId);
        if (events.isEmpty()) throw new OrderNotFoundException(orderId);
        return Order.reconstitute(events);
    }

    @Transactional
    public void save(Order order) {
        for (OrderEvent event : order.getPendingEvents()) {
            jdbc.update(
                "INSERT INTO order_events (id, order_id, event_type, data, sequence_number, occurred_at) VALUES (?,?,?,?,?,?)",
                event.getId(), event.getOrderId(), event.getEventType(),
                event.getData(), event.getSequenceNumber(), event.getOccurredAt());
        }
    }
}
```

**Event schema registry and evolution**
```java
// Avro schema evolution — backwards compatible
// v1 schema
{
  "type": "record",
  "name": "OrderPlaced",
  "fields": [
    {"name": "orderId", "type": "string"},
    {"name": "customerId", "type": "string"},
    {"name": "totalCents", "type": "int"}
  ]
}

// v2 schema — add optional field (backwards compatible)
{
  "type": "record",
  "name": "OrderPlaced",
  "fields": [
    {"name": "orderId", "type": "string"},
    {"name": "customerId", "type": "string"},
    {"name": "totalCents", "type": "int"},
    {"name": "channel", "type": ["null", "string"], "default": null}  // optional
  ]
}

// Spring Kafka with Avro + Schema Registry
@Bean
public KafkaTemplate<String, OrderPlacedEvent> orderKafkaTemplate(ProducerFactory<String, OrderPlacedEvent> factory) {
    return new KafkaTemplate<>(factory);
}

@KafkaListener(topics = "orders.placed", groupId = "notification-service")
public void onOrderPlaced(@Payload OrderPlacedEvent event,
                          @Header(KafkaHeaders.RECEIVED_TOPIC) String topic) {
    notificationService.sendOrderConfirmation(event.getCustomerId(), event.getOrderId());
}
```

**Dead Letter Queue handling**
```java
@Configuration
public class KafkaErrorConfig {

    @Bean
    public DefaultErrorHandler errorHandler(KafkaTemplate<String, Object> kafkaTemplate) {
        DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(
            kafkaTemplate,
            (record, ex) -> new TopicPartition(record.topic() + ".DLT", record.partition())
        );

        ExponentialBackOffWithMaxRetries backOff = new ExponentialBackOffWithMaxRetries(5);
        backOff.setInitialInterval(1000L);  // 1s
        backOff.setMultiplier(2.0);         // 1s, 2s, 4s, 8s, 16s
        backOff.setMaxInterval(30_000L);

        return new DefaultErrorHandler(recoverer, backOff);
    }
}

// DLT consumer — manual investigation/reprocessing
@KafkaListener(topics = "orders.placed.DLT", groupId = "dlt-handler")
public void handleDLT(
        @Payload String payload,
        @Header(KafkaHeaders.DLT_ORIGINAL_TOPIC) String originalTopic,
        @Header(KafkaHeaders.DLT_EXCEPTION_MESSAGE) String errorMessage) {

    log.error("DLT message from {}: error={}, payload={}",
        originalTopic, errorMessage, payload);

    // Alert operations team; log to DB for manual review
    dltRepository.save(DltRecord.of(originalTopic, payload, errorMessage));
}
```

**Event fan-out with SNS + SQS (AWS)**
```java
@Service
public class EventFanOutService {

    private final SnsClient sns;

    // Publish to SNS topic → fans out to multiple SQS queues
    public void publishOrderPlaced(OrderPlacedEvent event) {
        sns.publish(PublishRequest.builder()
            .topicArn("arn:aws:sns:us-east-1:123:order-events")
            .message(objectMapper.writeValueAsString(event))
            .messageAttributes(Map.of(
                "eventType", MessageAttributeValue.builder()
                    .dataType("String")
                    .stringValue("OrderPlaced")
                    .build()
            ))
            .build());
        // SNS fans out to:
        // → inventory-service SQS queue
        // → notification-service SQS queue
        // → analytics SQS queue
        // Each has independent retry, DLQ, scaling
    }
}

// SQS consumer
@SqsListener("order-events-inventory-queue")
public void handleOrderPlaced(OrderPlacedEvent event, @Header("MessageId") String messageId) {
    idempotencyService.executeOnce("inventory:" + messageId, () ->
        inventoryService.reserve(event.orderId(), event.items()));
}
```

### ⚠️ Common mistakes
- **Fat events with internal state** — event contains entire order history; consumers can't parse future fields; keep events focused on what changed
- **No idempotency in consumers** — message brokers deliver at-least-once; consumer processes same event twice, creates duplicate records
- **Event ordering assumptions** — in Kafka, ordering guaranteed within partition; across partitions, no guarantee; design consumers to handle out-of-order events
- **Long chains of synchronous events** — if service A → event → B → event → C → event → D, it's still synchronous; failures propagate and debugging is harder than a direct call chain

### 🔄 Version evolution
| Era | Approach |
|-----|----------|
| 2000s | JMS, ActiveMQ — queue-based messaging |
| 2010s | RabbitMQ — exchange-based routing |
| 2011 | Kafka — distributed log, durable streaming |
| 2016 | AWS SQS/SNS — managed messaging at cloud scale |
| 2020+ | Event sourcing + CQRS mainstream, Kafka Streams, Flink |

### 🎯 Best practices
- Use past-tense names for events: `OrderPlaced`, not `PlaceOrder`
- Include `eventId` for idempotency; `correlationId` for distributed tracing
- Store events immutably — never modify a published event
- Design consumers to be idempotent by default
- Use Schema Registry for Avro schemas — enforces compatibility
- Monitor consumer lag — alert when lag > threshold (processing can't keep up)

### ❓ Interview Q&A
**Q: How do you ensure exactly-once processing in an event-driven system?**
A: True exactly-once across a distributed system requires coordination. Practical approaches: 1) At-least-once delivery + idempotent consumers = effectively exactly-once processing. Use event ID as idempotency key, store processed event IDs in Redis/DB with TTL. 2) Kafka's exactly-once semantics (transactional producer + consumer) — within Kafka ecosystem, possible. 3) Outbox + transactional inbox — store incoming event in DB within same transaction as processing; query DB to check if already processed before acting. Most production systems use option 1: at-least-once + idempotent consumers.

---

## 2. Message Queue Design

### 📖 Definition
A message queue is a component that buffers messages between producers and consumers, enabling asynchronous processing, load leveling, and decoupling. Unlike event streaming (Kafka), messages in a queue are typically consumed once and deleted.

### 💡 Why it exists
Synchronous APIs are blocked: if the consumer is slow, the producer waits. A message queue lets the producer fire-and-forget, while the consumer processes at its own pace. Load spikes are absorbed by the queue rather than crashing the consumer.

### 🌍 Real-world analogy
A message queue is a ticket system at a deli counter. Customers (producers) take a number and leave. The server (consumer) calls numbers in order. If 100 customers arrive at once, they don't swamp the server — they wait in line. The server processes at their optimal rate.

### 💻 Complete working code

**AWS SQS — managed queue**
```java
@Service
@RequiredArgsConstructor
public class OrderQueueService {

    private final SqsTemplate sqsTemplate;

    // Producer — fire and forget
    public void queueForProcessing(UUID orderId) {
        sqsTemplate.send("order-processing-queue", SendMessageRequest.builder()
            .messageBody(orderId.toString())
            .messageGroupId("orders")           // FIFO queue grouping
            .messageDeduplicationId(orderId.toString())  // FIFO dedup
            .build());
    }
}

// Consumer
@Component
public class OrderProcessingConsumer {

    @SqsListener(value = "order-processing-queue",
                 deletionPolicy = SqsMessageDeletionPolicy.ON_SUCCESS)
    public void processOrder(String orderId,
                             @Header("ApproximateReceiveCount") int receiveCount) {
        if (receiveCount > 3) {
            log.error("Message exceeded retry count for order {}", orderId);
            return;  // Move to DLQ automatically
        }
        orderService.processOrder(UUID.fromString(orderId));
    }
}
```

**Priority queuing with Kafka**
```java
// Multiple topics = multiple priority lanes
// High priority partition 0; normal partition 1; low partition 2
@Service
public class PriorityOrderProducer {

    private final KafkaTemplate<String, String> kafka;

    public void send(UUID orderId, Priority priority) {
        int partition = switch (priority) {
            case HIGH -> 0;
            case NORMAL -> 1;
            case LOW -> 2;
        };
        kafka.send(new ProducerRecord<>("orders", partition, orderId.toString(), orderId.toString()));
    }
}

// Consumer: allocate more threads to high-priority partition
@KafkaListener(
    topicPartitions = @TopicPartition(topic = "orders",
        partitions = {"0"},  // high priority partition
        partitionOffsets = @PartitionOffset(partition = "0", initialOffset = "0")
    ),
    concurrency = "5"  // 5 threads for high priority
)
public void consumeHighPriority(String orderId) { ... }

@KafkaListener(topicPartitions = @TopicPartition(topic = "orders", partitions = {"1", "2"}),
               concurrency = "2")  // 2 threads for normal/low
public void consumeNormalLow(String orderId) { ... }
```

### ⚠️ Common mistakes
- **Not setting visibility timeout correctly** — SQS default is 30s; if processing takes 60s, message becomes visible again and is processed twice
- **No DLQ configured** — failed messages keep retrying forever; configure DLQ with max receive count = 3-5
- **Unbounded queue depth** — queue grows faster than consumers process; add CloudWatch alarm on ApproximateNumberOfMessagesVisible > 10000; add consumers (scale horizontally)

### 🎯 Best practices
- Set visibility timeout = expected processing time × 2 (safety margin)
- Always configure a DLQ with `maxReceiveCount = 3-5`
- Monitor queue depth and consumer lag — alert on accumulation
- Use FIFO queues when order matters; standard queues for higher throughput
- Implement exponential backoff before re-queuing failed messages

### ❓ Interview Q&A
**Q: When would you use Kafka vs SQS vs RabbitMQ?**
A: Kafka: for high-throughput event streaming where you need replay, audit trail, multiple consumers of the same event stream, or stream processing (Kafka Streams). Great for event sourcing, data pipelines, log aggregation. SQS: for task queues where each message is processed once and deleted, managed by AWS, no replay needed. Great for decoupled microservice communication, background job processing. RabbitMQ: for complex routing (exchanges, bindings), priority queues, request-reply patterns, or when you need protocol support beyond Kafka/SQS (AMQP, STOMP, MQTT). Kafka is the choice when "the log is the truth"; SQS when you just need point-to-point reliable messaging.
