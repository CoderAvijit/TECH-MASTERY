# Apache Kafka with Spring Boot — Complete Guide

## Table of Contents
1. [What is Kafka](#1-what-is-kafka)
2. [Kafka Architecture](#2-kafka-architecture)
3. [Topics, Partitions, and Offsets](#3-topics-partitions-and-offsets)
4. [Producers](#4-producers)
5. [Consumers and Consumer Groups](#5-consumers-and-consumer-groups)
6. [Spring Kafka Setup](#6-spring-kafka-setup)
7. [Serialization — Avro and Schema Registry](#7-serialization--avro-and-schema-registry)
8. [Exactly-Once Semantics](#8-exactly-once-semantics)
9. [Error Handling and Dead Letter Topics](#9-error-handling-and-dead-letter-topics)
10. [Kafka Streams](#10-kafka-streams)
11. [Testing Kafka](#11-testing-kafka)
12. [Common Mistakes](#12-common-mistakes)
13. [Version Evolution](#13-version-evolution)
14. [Best Practices](#14-best-practices)
15. [Interview Q&A](#15-interview-qa)

---

## 1. What is Kafka

### 📖 Definition
Apache Kafka is a distributed event streaming platform — a horizontally scalable, fault-tolerant, high-throughput publish-subscribe messaging system. It stores streams of records (events) durably and allows multiple consumers to read independently at their own pace.

### 💡 Why it exists
Traditional message queues (RabbitMQ, ActiveMQ) delete messages after consumption — one consumer gets each message. Kafka retains messages on disk, allows multiple independent consumers to read the same data, and can replay history. This enables decoupled microservices, event sourcing, real-time analytics, and audit logs.

### 🌍 Real-world analogy
Kafka is like a newspaper with a delivery service. The newspaper (event stream) is printed once and distributed to all subscribers (consumer groups). Each subscriber reads independently — one reads sports, another reads business, a third archives everything. If you miss yesterday's paper, you can still get it from the archive (log retention). Importantly, your reading doesn't destroy the paper for others.

### 🔍 Deep explanation

**Kafka vs RabbitMQ:**
| Aspect | Kafka | RabbitMQ |
|--------|-------|---------|
| Message retention | Configurable (hours/days/forever) | Deleted after consumption |
| Consumers | Multiple independent consumer groups | One consumer per message (by default) |
| Throughput | Millions/sec (sequential disk I/O) | Hundreds of thousands/sec |
| Ordering | Guaranteed within partition | Best effort |
| Use case | Event streaming, log aggregation, event sourcing | Task queues, RPC, routing |
| Replay | Yes — set offset to any position | No |
| Protocol | Custom binary (efficient) | AMQP |

---

## 2. Kafka Architecture

### 🔍 Deep explanation

```
┌──────────────────────────────────────────────────────────────┐
│                      Kafka Cluster                           │
│                                                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  Broker 1   │  │  Broker 2   │  │      Broker 3       │  │
│  │             │  │             │  │   (Controller)      │  │
│  │ orders-0 [L]│  │ orders-0 [F]│  │  orders-1 [L]       │  │
│  │ orders-1 [F]│  │ orders-1 [L]│  │  orders-0 [F]       │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
│                                                              │
│                   ZooKeeper (or KRaft)                       │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  Cluster metadata, leader election, config             │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘

L = Leader partition    F = Follower (replica)

Producer ──→ Broker (leader for that partition)
Consumer ──→ Broker (leader for that partition)
```

**Key concepts:**
- **Broker** — Kafka server; a cluster has multiple brokers for redundancy
- **Topic** — Named log of records (like a table or stream)
- **Partition** — Ordered, immutable sequence within a topic; unit of parallelism
- **Replica** — Copy of a partition on another broker; provides fault tolerance
- **Leader** — The one broker that handles reads/writes for a partition
- **ISR (In-Sync Replicas)** — Set of replicas caught up with the leader
- **Controller** — Special broker (or KRaft node) managing metadata, leader election
- **KRaft** — Kafka 3.x: ZooKeeper replaced with built-in Raft consensus

---

## 3. Topics, Partitions, and Offsets

### 📖 Definition
A topic is a named stream of events. Each topic is split into partitions — ordered, immutable logs. Each record in a partition has a monotonically increasing offset (position).

### 🔍 Deep explanation

```
Topic: "orders"
├── Partition 0: [0: OrderPlaced][1: OrderConfirmed][2: OrderShipped][3: OrderDelivered]
├── Partition 1: [0: OrderPlaced][1: OrderCancelled]
└── Partition 2: [0: OrderPlaced][1: OrderConfirmed]

Consumer Group A (Order Service):
  - Consumer 1 reads Partition 0 (current offset: 3)
  - Consumer 2 reads Partition 1 (current offset: 1)
  - Consumer 3 reads Partition 2 (current offset: 2)
  
Consumer Group B (Analytics Service):
  - Reads all 3 partitions independently
  - Has its own offsets — completely decoupled from Group A

Key insight: offset is per consumer-group per partition
             Consumer Group A can be at offset 3 while Group B is at offset 0
```

**Choosing partition count:**
```
Partitions = max consumer parallelism in a group
             If 6 consumers, need ≥ 6 partitions to utilize all consumers

Throughput planning:
  - Measure: each partition handles ~10-100 MB/s (depends on hardware)
  - Target: partitions × 50MB/s ≥ peak topic throughput
  - Rule of thumb: 10-50 partitions for most topics

⚠️ Partitions can be increased but NEVER decreased
   Increasing partitions changes which partition a key maps to — breaks key ordering
```

**Message key → partition mapping:**
```java
// Key determines partition (default: Murmur2 hash of key % partition count)
kafkaTemplate.send("orders", customerId.toString(), orderEvent);
//                              ↑ key             ↑ value

// Same customerId always → same partition → ordered processing per customer
// null key → round-robin across partitions (no ordering guarantee)
```

---

## 4. Producers

### 📖 Definition
Kafka producers publish records to topics. Key configurations control throughput, durability, and ordering.

### 🔍 Deep explanation

**Producer internals:**
```
Application
  ↓ send()
ProducerRecord → Serializer → Partitioner → RecordAccumulator (buffer)
                                                    ↓ (when batch full OR linger.ms elapsed)
                                              NetworkClient → Broker Leader
```

**Critical producer configs:**
```yaml
spring:
  kafka:
    producer:
      # Durability
      acks: all              # wait for all ISR replicas to confirm (strongest guarantee)
      # acks: 1 = leader only (fast, can lose data if leader fails)
      # acks: 0 = fire and forget (highest throughput, no guarantee)
      
      # Batching (throughput vs latency tradeoff)
      batch-size: 65536      # 64KB — accumulate this much before sending
      properties:
        linger.ms: 10        # wait up to 10ms for more records to batch
        
      # Reliability
      retries: 2147483647    # retry indefinitely
      properties:
        max.in.flight.requests.per.connection: 5  # for ordering with retries, set to 1
                                                   # or use idempotent producer
        enable.idempotence: true   # exactly-once semantics per producer session
        
      # Compression
      compression-type: lz4  # none, gzip, snappy, lz4, zstd
      
      # Serialization
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
```

**Idempotent producer:**
```java
// With enable.idempotence=true:
// Producer assigns sequence numbers to each message
// Broker deduplicates: if retry sends duplicate sequence number, it's ignored
// Guarantees exactly-once delivery from producer to broker (within a session)
```

---

## 5. Consumers and Consumer Groups

### 📖 Definition
Consumers read messages from topics. A consumer group is a logical set of consumers that collectively process all partitions of a topic — load-balanced automatically.

### 🔍 Deep explanation

**Consumer group rebalancing:**
```
Initial state (3 partitions, 1 consumer):
  Consumer 1 → [P0, P1, P2]

Scale up (2 consumers):
  Consumer 1 → [P0, P1]
  Consumer 2 → [P2]
  ← REBALANCE triggered! Short pause.

Scale up (3 consumers):
  Consumer 1 → [P0]
  Consumer 2 → [P1]
  Consumer 3 → [P2]

Scale up (4 consumers):
  Consumer 1 → [P0]
  Consumer 2 → [P1]
  Consumer 3 → [P2]
  Consumer 4 → IDLE (no partition to read)
  ← 4 consumers for 3 partitions: one is always idle
```

**Critical consumer configs:**
```yaml
spring:
  kafka:
    consumer:
      group-id: order-service
      auto-offset-reset: earliest  # start from beginning for new groups
                                   # latest = only new messages (default)
      
      # Commit strategy
      enable-auto-commit: false    # ← IMPORTANT: manual commit for reliability
      
      # Polling
      properties:
        max.poll.records: 500          # max records per poll()
        max.poll.interval.ms: 300000   # consumer has 5 min between polls
                                       # if exceeded, rebalance triggered
        session.timeout.ms: 45000      # heartbeat timeout
        heartbeat.interval.ms: 15000   # send heartbeat every 15s
        
      # Deserialization
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      properties:
        spring.json.trusted.packages: "com.example.events"
```

---

## 6. Spring Kafka Setup

### 💻 Complete working code

```xml
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

**Kafka Configuration:**
```java
@Configuration
@EnableKafka
public class KafkaConfig {
    
    @Bean
    KafkaAdmin kafkaAdmin(KafkaProperties kafkaProperties) {
        return new KafkaAdmin(kafkaProperties.buildAdminProperties(null));
    }
    
    // Declare topics programmatically
    @Bean
    NewTopic orderPlacedTopic() {
        return TopicBuilder.name("orders.placed")
            .partitions(6)
            .replicas(3)
            .config(TopicConfig.RETENTION_MS_CONFIG, String.valueOf(Duration.ofDays(7).toMillis()))
            .config(TopicConfig.CLEANUP_POLICY_CONFIG, TopicConfig.CLEANUP_POLICY_DELETE)
            .build();
    }
    
    @Bean
    NewTopic orderDeadLetterTopic() {
        return TopicBuilder.name("orders.placed.DLT")
            .partitions(1)
            .replicas(3)
            .build();
    }
}
```

**Producer:**
```java
@Service
@RequiredArgsConstructor
@Slf4j
public class OrderEventProducer {
    
    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;
    
    @Transactional("kafkaTransactionManager")  // transactional producer
    public void publishOrderPlaced(Order order) {
        OrderPlacedEvent event = OrderPlacedEvent.from(order);
        
        kafkaTemplate.send(
                ProducerRecord.<String, OrderEvent>builder()
                    .topic("orders.placed")
                    .key(order.getCustomerId().toString())  // key = customerId for ordering
                    .value(event)
                    .header("event-type", "OrderPlaced".getBytes())
                    .header("schema-version", "1".getBytes())
                    .build()
            )
            .whenComplete((result, ex) -> {
                if (ex != null) {
                    log.error("Failed to publish OrderPlaced event for order {}",
                        order.getId(), ex);
                    throw new KafkaPublishException("Failed to publish event", ex);
                }
                log.debug("Published OrderPlaced: topic={}, partition={}, offset={}",
                    result.getRecordMetadata().topic(),
                    result.getRecordMetadata().partition(),
                    result.getRecordMetadata().offset());
            });
    }
}
```

**Consumer:**
```java
@Component
@RequiredArgsConstructor
@Slf4j
public class OrderEventConsumer {
    
    private final InventoryService inventoryService;
    
    @KafkaListener(
        topics = "orders.placed",
        groupId = "inventory-service",
        containerFactory = "kafkaListenerContainerFactory",
        concurrency = "3"  // 3 consumer threads (each handles assigned partitions)
    )
    public void handleOrderPlaced(
        @Payload OrderPlacedEvent event,
        @Header(KafkaHeaders.RECEIVED_TOPIC) String topic,
        @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
        @Header(KafkaHeaders.OFFSET) long offset,
        Acknowledgment ack  // manual ack
    ) {
        log.info("Processing order.placed: orderId={}, partition={}, offset={}",
            event.orderId(), partition, offset);
        
        try {
            inventoryService.reserveStock(event.orderId(), event.lines());
            ack.acknowledge();  // commit offset AFTER successful processing
            
        } catch (Exception ex) {
            log.error("Failed to process order.placed for orderId={}", event.orderId(), ex);
            // Don't ack — will be retried (or configure error handler)
            throw ex;
        }
    }
    
    // Batch listener for high throughput
    @KafkaListener(topics = "analytics.events", groupId = "analytics-service")
    public void handleBatch(
        List<ConsumerRecord<String, AnalyticsEvent>> records,
        Acknowledgment ack
    ) {
        log.info("Processing batch of {} records", records.size());
        
        List<AnalyticsEvent> events = records.stream()
            .map(ConsumerRecord::value)
            .toList();
        
        analyticsService.processBatch(events);
        ack.acknowledge();  // commit entire batch at once
    }
}
```

**KafkaListenerContainerFactory configuration:**
```java
@Bean
ConcurrentKafkaListenerContainerFactory<String, Object> kafkaListenerContainerFactory(
    ConsumerFactory<String, Object> consumerFactory,
    KafkaTransactionManager<String, Object> txManager
) {
    var factory = new ConcurrentKafkaListenerContainerFactory<String, Object>();
    factory.setConsumerFactory(consumerFactory);
    factory.getContainerProperties().setAckMode(ContainerProperties.AckMode.MANUAL_IMMEDIATE);
    factory.getContainerProperties().setTransactionManager(txManager);  // for exactly-once
    
    // Retry with backoff
    factory.setCommonErrorHandler(new DefaultErrorHandler(
        new DeadLetterPublishingRecoverer(kafkaTemplate),
        new FixedBackOff(1000L, 3L)  // 3 retries, 1s apart
    ));
    
    return factory;
}
```

---

## 7. Serialization — Avro and Schema Registry

### 📖 Definition
Avro is a compact binary serialization format with schema. Schema Registry stores schemas centrally, enabling schema evolution with backward/forward compatibility.

### 🔍 Deep explanation

**Why Avro + Schema Registry:**
```
Problem with JSON serialization:
- No schema enforcement: producer sends {"amount": "99.99"} (string)
  Consumer expects {"amount": 99.99} (number) → deserialize fails silently
- Large payload: JSON field names repeated for every message
- No schema evolution tracking

Avro + Schema Registry:
- Schema enforced: producer registers schema before sending
- Consumer validates: can the received schema be read with my schema?
- Compact: field names stored once in schema, messages use field IDs
- Evolution: backward/forward compatible changes are tracked
```

**Avro schema:**
```json
// order-placed-event.avsc
{
  "type": "record",
  "name": "OrderPlacedEvent",
  "namespace": "com.example.events",
  "fields": [
    {"name": "orderId", "type": "string"},
    {"name": "customerId", "type": "string"},
    {"name": "totalAmount", "type": {"type": "bytes", "logicalType": "decimal", 
                                     "precision": 10, "scale": 2}},
    {"name": "lines", "type": {
      "type": "array",
      "items": {
        "type": "record",
        "name": "OrderLine",
        "fields": [
          {"name": "productId", "type": "string"},
          {"name": "quantity", "type": "int"},
          {"name": "price", "type": {"type": "bytes", "logicalType": "decimal",
                                     "precision": 10, "scale": 2}}
        ]
      }
    }},
    {"name": "placedAt", "type": {"type": "long", "logicalType": "timestamp-millis"}},
    {"name": "notes", "type": ["null", "string"], "default": null}  // optional field
  ]
}
```

**Spring Boot + Avro:**
```yaml
spring:
  kafka:
    producer:
      value-serializer: io.confluent.kafka.serializers.KafkaAvroSerializer
    consumer:
      value-deserializer: io.confluent.kafka.serializers.KafkaAvroDeserializer
    properties:
      schema.registry.url: http://schema-registry:8081
      specific.avro.reader: true  # deserialize to generated Java class
```

**Schema compatibility rules:**
```
BACKWARD:   New schema can read old data  (add optional fields with defaults)
FORWARD:    Old schema can read new data  (remove optional fields)
FULL:       Both backward and forward     (add/remove optional fields)
NONE:       No compatibility check        (any change allowed - dangerous!)

Recommendation: Set FULL_TRANSITIVE for all topics in production
```

---

## 8. Exactly-Once Semantics

### 📖 Definition
Kafka's exactly-once semantics (EOS) guarantee that each message is processed exactly once — not at-least-once (duplicate processing) or at-most-once (lost messages).

### 🔍 Deep explanation

**Three delivery guarantees:**
```
At-most-once:  Producer → Broker (no ack, no retry)
               Consumer: auto-commit before processing
               Result: messages can be lost

At-least-once: Producer: acks=all, retries=∞
               Consumer: manual commit AFTER processing
               Result: duplicates possible on retry

Exactly-once:  Producer: enable.idempotence=true, transactional.id set
               Consumer: isolation.level=read_committed
               Kafka Streams: processing.guarantee=exactly_once_v2
               Result: no duplicates, no loss
```

**Transactional producer:**
```java
@Configuration
public class KafkaTransactionConfig {
    
    @Bean
    KafkaTransactionManager<String, Object> kafkaTransactionManager(
        ProducerFactory<String, Object> producerFactory
    ) {
        return new KafkaTransactionManager<>(producerFactory);
    }
}

// Produce multiple messages in one transaction
@Transactional("kafkaTransactionManager")
public void processOrderAtomically(Order order) {
    // Either ALL of these are committed or NONE
    kafkaTemplate.send("orders.placed", order.getId().toString(), OrderPlacedEvent.from(order));
    kafkaTemplate.send("inventory.reserve", order.getId().toString(), ReserveCommand.from(order));
    kafkaTemplate.send("audit.log", AuditEvent.from(order));
}

// Kafka + DB transaction (read-process-write exactly-once)
@Transactional  // DB + Kafka together (via ChainedKafkaTransactionManager)
public void consumeAndPersist(ConsumerRecord<String, OrderEvent> record) {
    Order order = processEvent(record.value());
    orderRepository.save(order);  // DB save
    kafkaTemplate.send("orders.processed", order.getId().toString(), OrderProcessedEvent.from(order));
    // Both committed atomically or both rolled back
}
```

---

## 9. Error Handling and Dead Letter Topics

### 💻 Complete working code

```java
@Configuration
public class KafkaErrorHandlingConfig {
    
    @Bean
    DefaultErrorHandler errorHandler(
        KafkaTemplate<String, Object> kafkaTemplate
    ) {
        // Dead letter publisher: failed messages → topic.DLT
        DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(
            kafkaTemplate,
            (record, ex) -> {
                // Custom routing: which DLT topic?
                return new TopicPartition(record.topic() + ".DLT", 0);
            }
        );
        
        // Configure what the DLT message includes
        recoverer.setHeadersFunction((consumerRecord, ex) -> {
            RecordHeaders headers = new RecordHeaders(consumerRecord.headers().toArray());
            headers.add("exception-class", ex.getClass().getName().getBytes());
            headers.add("exception-message", ex.getMessage().getBytes());
            headers.add("original-topic", consumerRecord.topic().getBytes());
            headers.add("original-partition", String.valueOf(consumerRecord.partition()).getBytes());
            headers.add("original-offset", String.valueOf(consumerRecord.offset()).getBytes());
            headers.add("failed-at", Instant.now().toString().getBytes());
            return headers;
        });
        
        // Exponential backoff: 1s, 2s, 4s, 8s (4 attempts total)
        ExponentialBackOffWithMaxRetries backOff = new ExponentialBackOffWithMaxRetries(4);
        backOff.setInitialInterval(1000L);
        backOff.setMultiplier(2.0);
        backOff.setMaxInterval(10_000L);
        
        DefaultErrorHandler handler = new DefaultErrorHandler(recoverer, backOff);
        
        // Don't retry these — send directly to DLT
        handler.addNotRetryableExceptions(
            JsonParseException.class,
            DeserializationException.class,
            IllegalArgumentException.class
        );
        
        return handler;
    }
}

// DLT Consumer — monitor and handle failed messages
@Component
@Slf4j
public class DeadLetterConsumer {
    
    @KafkaListener(topics = "orders.placed.DLT", groupId = "dlt-processor")
    public void handleDeadLetter(
        ConsumerRecord<String, String> record,
        @Header("exception-class") String exceptionClass,
        @Header("exception-message") String exceptionMessage,
        @Header("failed-at") String failedAt
    ) {
        log.error("DLT message received: topic={}, key={}, exception={}, message={}, failedAt={}",
            record.topic(), record.key(), exceptionClass, exceptionMessage, failedAt);
        
        // Alert on-call, create incident ticket, store for manual review
        alertingService.createAlert(AlertSeverity.HIGH,
            "Kafka DLT: " + exceptionMessage);
        
        deadLetterRepository.save(new DeadLetterRecord(
            record.key(), record.value(), exceptionClass,
            exceptionMessage, Instant.parse(failedAt)));
    }
}
```

---

## 10. Kafka Streams

### 📖 Definition
Kafka Streams is a client library for building stream processing applications that read from and write to Kafka topics with stateful processing, windowing, and joins.

### 💻 Complete working code

```xml
<dependency>
    <groupId>org.apache.kafka</groupId>
    <artifactId>kafka-streams</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
```

```java
@Configuration
@EnableKafkaStreams
public class OrderStreamProcessor {
    
    @Bean
    KStream<String, OrderEvent> orderProcessingStream(StreamsBuilder builder) {
        
        // Source: read from orders.placed topic
        KStream<String, OrderEvent> ordersStream = builder.stream(
            "orders.placed",
            Consumed.with(Serdes.String(), JsonSerde.of(OrderEvent.class))
        );
        
        // Filter: only high-value orders
        KStream<String, OrderEvent> highValueOrders = ordersStream
            .filter((key, order) -> order.totalAmount().compareTo(BigDecimal.valueOf(1000)) > 0);
        
        // Transform: enrich with customer tier
        KTable<String, CustomerTier> customerTiers = builder.table(
            "customers.tiers",
            Consumed.with(Serdes.String(), JsonSerde.of(CustomerTier.class))
        );
        
        // Join stream with table
        KStream<String, EnrichedOrder> enrichedOrders = ordersStream.join(
            customerTiers,
            (order, tier) -> EnrichedOrder.builder()
                .order(order)
                .customerTier(tier)
                .build(),
            Joined.with(Serdes.String(), JsonSerde.of(OrderEvent.class), JsonSerde.of(CustomerTier.class))
        );
        
        // Aggregate: count orders per customer per hour
        enrichedOrders
            .groupByKey()
            .windowedBy(TimeWindows.ofSizeWithNoGrace(Duration.ofHours(1)))
            .count(Materialized.as("orders-per-customer-hourly"))
            .toStream()
            .to("analytics.orders.hourly", Produced.with(
                WindowedSerdes.sessionWindowedSerdeFrom(String.class),
                Serdes.Long()
            ));
        
        // Branch: route based on fraud score
        Map<String, KStream<String, EnrichedOrder>> branches = enrichedOrders.split()
            .branch((key, order) -> order.fraudScore() > 0.8,
                Branched.withConsumer(s -> s.to("orders.high-risk")))
            .branch((key, order) -> order.fraudScore() > 0.5,
                Branched.withConsumer(s -> s.to("orders.medium-risk")))
            .defaultBranch(Branched.withConsumer(s -> s.to("orders.confirmed")));
        
        return ordersStream;
    }
}
```

---

## 11. Testing Kafka

### 💻 Complete working code

```java
@SpringBootTest
@Testcontainers
class KafkaIntegrationTest {
    
    @Container
    @ServiceConnection
    static KafkaContainer kafka = new KafkaContainer(
        DockerImageName.parse("confluentinc/cp-kafka:7.6.0"));
    
    @Autowired
    KafkaTemplate<String, OrderEvent> kafkaTemplate;
    
    @Autowired
    OrderRepository orderRepository;
    
    @Test
    void publishOrderPlaced_consumerProcesses_inventoryReserved() throws Exception {
        UUID orderId = UUID.randomUUID();
        OrderPlacedEvent event = new OrderPlacedEvent(orderId, CUSTOMER_ID, List.of(
            new OrderLineEvent(PRODUCT_ID, 2, BigDecimal.valueOf(49.99))
        ), BigDecimal.valueOf(99.98), Instant.now());
        
        // Publish event
        kafkaTemplate.send("orders.placed", orderId.toString(), event).get();
        
        // Wait for consumer to process
        await()
            .atMost(Duration.ofSeconds(10))
            .pollInterval(Duration.ofMillis(500))
            .untilAsserted(() -> {
                Optional<Reservation> reservation = reservationRepository.findByOrderId(orderId);
                assertThat(reservation).isPresent();
                assertThat(reservation.get().getStatus()).isEqualTo(ReservationStatus.RESERVED);
            });
    }
    
    @Test
    void handleOrderPlaced_deserializationFailure_goesToDLT() throws Exception {
        // Send malformed message
        kafkaTemplate.send("orders.placed", "bad-key", "invalid json {{{");
        
        await()
            .atMost(Duration.ofSeconds(10))
            .untilAsserted(() -> {
                List<DeadLetterRecord> dlts = deadLetterRepository.findAll();
                assertThat(dlts).hasSize(1);
                assertThat(dlts.get(0).getExceptionClass())
                    .contains("DeserializationException");
            });
    }
}

// EmbeddedKafka for pure unit tests (no Docker needed)
@SpringBootTest
@EmbeddedKafka(
    partitions = 3,
    topics = {"orders.placed", "orders.placed.DLT"},
    brokerProperties = {
        "auto.create.topics.enable=false",
        "log.retention.ms=10000"
    }
)
class OrderProducerTest {
    
    @Autowired
    KafkaTemplate<String, Object> kafkaTemplate;
    
    @Value("${spring.embedded.kafka.brokers}")
    String brokerAddresses;
    
    @Test
    void publishOrderPlaced_sendsToCorrectPartition() throws Exception {
        // Use same partition key to verify ordering
        OrderPlacedEvent event1 = createEvent(CUSTOMER_ID);
        OrderPlacedEvent event2 = createEvent(CUSTOMER_ID);
        
        kafkaTemplate.send("orders.placed", CUSTOMER_ID.toString(), event1).get();
        kafkaTemplate.send("orders.placed", CUSTOMER_ID.toString(), event2).get();
        
        // Verify both in same partition
        ConsumerRecords<String, Object> records = KafkaTestUtils.getRecords(consumer);
        List<ConsumerRecord<String, Object>> customerRecords = StreamSupport
            .stream(records.spliterator(), false)
            .filter(r -> r.key().equals(CUSTOMER_ID.toString()))
            .toList();
        
        assertThat(customerRecords).hasSize(2);
        assertThat(customerRecords.get(0).partition())
            .isEqualTo(customerRecords.get(1).partition());
    }
}
```

---

## 12. Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Auto commit enabled | Process → crash before commit → message lost; or commit → crash → duplicate | Use `enable-auto-commit: false` + manual ack |
| Blocking in consumer thread | Other partitions starve; rebalance triggered | Process async; use non-blocking I/O |
| Not setting `group-id` | Each instance creates unique group — all read all messages | Always set explicit `group-id` |
| `acks=0` or `acks=1` for critical data | Messages lost on broker failure | Use `acks=all` for important data |
| Too many partitions | Increases leader election time, memory usage | Start with 6-12; scale as needed |
| `auto.offset.reset=latest` for new consumer group | Misses historical events | Use `earliest` unless you explicitly want new-only |
| One consumer thread for high-volume topic | Under-utilizes partitions | Set `concurrency` to match partition count |
| Publishing without key | No ordering guarantee; uneven partition distribution | Use meaningful key (customerId, orderId) |
| Committing offset before processing | At-most-once: if crash after commit, message lost | Always commit AFTER successful processing |
| Shared KafkaTemplate for transactional and non-transactional | Errors in transaction context | Use separate producer configs for tx vs non-tx |

---

## 13. Version Evolution

| Version | Key Changes |
|---------|-------------|
| Kafka 0.10 | Kafka Streams introduced |
| Kafka 0.11 | Exactly-once semantics, idempotent producer |
| Kafka 2.0 | KStreams improvements, AdminClient stable |
| Kafka 2.4 | Follower fetching (read from replicas) |
| Kafka 2.8 | KRaft preview (ZooKeeper-free mode) |
| Kafka 3.0 | KRaft production-ready, Java 11 minimum |
| Kafka 3.3 | ZooKeeper deprecated |
| Kafka 3.5 | KRaft migration tool |
| Kafka 3.7 | ZooKeeper removed in preview |
| Spring Kafka 3.x | Spring Boot 3 support, `@ServiceConnection` for Testcontainers |

---

## 14. Best Practices

1. **Manual offset commit** — Always `enable-auto-commit: false`; commit after successful processing
2. **Meaningful partition keys** — Use business keys (customerId, orderId) for ordering; never null unless order doesn't matter
3. **Dead letter topics** — Every consumer topic should have a `.DLT` counterpart; monitor DLT sizes
4. **Schema Registry** — Use Avro + Schema Registry for all production topics; enforce FULL_TRANSITIVE compatibility
5. **Outbox pattern** — For atomic DB + Kafka: save to outbox table in same DB transaction, poll and publish separately
6. **Idempotent consumers** — Design consumers to be idempotent; deduplication via event ID check
7. **Monitoring** — Track consumer lag (critical!), producer retry rate, DLT message count in Grafana
8. **Partition sizing** — `partitions ≥ max expected consumers per group`; don't reduce partitions
9. **Retention policy** — Set retention based on business need; replay ability is a feature — don't be too aggressive in cleanup
10. **Avoid large messages** — Kafka is optimized for small messages (< 1MB); for large payloads, store in S3/blob, put reference in Kafka

---

## 15. Interview Q&A

**Q1: How does Kafka guarantee message ordering?**

Kafka guarantees ordering within a single partition. Messages with the same key always go to the same partition (via hash). So to guarantee ordered processing per customer, use `customerId` as the message key — all events for that customer land in the same partition and are processed in order.

**Across partitions: no ordering guarantee.** If you need global ordering, use a single partition — but this means single-threaded processing (throughput bottleneck). For most use cases, per-entity ordering (per customer, per order) is sufficient.

**Q2: What is consumer lag and why does it matter?**

Consumer lag = difference between latest offset in a partition and the consumer's current committed offset. It indicates how far behind a consumer group is. High lag means:
- Events are arriving faster than processing
- Consumer may be unhealthy (stuck, slow)
- SLA violations if you have latency requirements

Monitor with Grafana + `kafka_consumer_group_lag` metric. Alert when lag exceeds threshold (e.g., lag > 10,000 for order processing).

**Q3: What is the difference between at-least-once and exactly-once delivery?**

**At-least-once:** Message is processed one or more times. Achieved by: `acks=all`, retry enabled, commit AFTER processing. If consumer crashes after processing but before committing, message is reprocessed. Must make consumers idempotent (deduplication by event ID).

**Exactly-once:** Message is processed exactly once. Achieved by: idempotent producer + transactional producer + `isolation.level=read_committed` on consumer. More complex, higher overhead — use only when at-least-once + idempotency isn't sufficient.

**Q4: How do Kafka partitions affect consumer group scaling?**

Partition count = max parallelism for a consumer group. If you have 6 partitions and 6 consumers in the group, each consumer handles 1 partition. Adding a 7th consumer → 1 is idle. To scale beyond 6 consumers, you must increase partition count (can be done but changes key→partition mapping, can cause reordering during the change).

Rule: `number of consumers ≤ number of partitions`. Set partition count anticipating future scale needs.

**Q5: What is the Outbox pattern and why is it needed with Kafka?**

**Problem:** After saving an Order to the database, publishing an `OrderPlaced` event to Kafka must be atomic — either both happen or neither. If you save to DB then crash before Kafka publish, the event is lost. If Kafka publish succeeds but DB save fails (or you publish before saving), you have an event without a corresponding DB record.

**Outbox pattern:** Save the event to an `outbox_events` table in the same DB transaction as the business entity. A separate polling process reads unprocessed outbox entries and publishes them to Kafka. Since the outbox write is in the same DB transaction, it's atomic. The poller guarantees at-least-once delivery to Kafka. Make consumers idempotent to handle potential duplicates from the poller retrying.
