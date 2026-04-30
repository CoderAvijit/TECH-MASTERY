# Distributed Tracing — Complete Guide

## Table of Contents
1. [What is Distributed Tracing](#1-what-is-distributed-tracing)
2. [Core Concepts — Traces, Spans, Context](#2-core-concepts--traces-spans-context)
3. [OpenTelemetry Standard](#3-opentelemetry-standard)
4. [Micrometer Tracing with Spring Boot 3](#4-micrometer-tracing-with-spring-boot-3)
5. [Zipkin Setup and Integration](#5-zipkin-setup-and-integration)
6. [Jaeger Setup and Integration](#6-jaeger-setup-and-integration)
7. [Custom Spans and Instrumentation](#7-custom-spans-and-instrumentation)
8. [Log Correlation](#8-log-correlation)
9. [Kafka Trace Propagation](#9-kafka-trace-propagation)
10. [Common Mistakes](#10-common-mistakes)
11. [Best Practices](#11-best-practices)
12. [Interview Q&A](#12-interview-qa)

---

## 1. What is Distributed Tracing

### 📖 Definition
Distributed tracing tracks a single request as it flows through multiple microservices, recording timing, relationships, and metadata at each hop. It answers: "Why was this request slow?" and "Which service caused this error?"

### 💡 Why it exists
In a monolith, a stack trace shows exactly where an error occurred. In microservices, a request may touch 10 services — logging individually tells you what each service did, but not how they relate. Distributed tracing stitches individual service logs into a complete request timeline.

### 🌍 Real-world analogy
Distributed tracing is like package tracking for logistics companies. When you send a parcel (request), each facility it passes through (service) scans it and records: arrived at, departed, duration at each stage. You get a complete timeline: "Package was stuck at distribution center X for 2 hours" — pinpointing exactly where the delay was.

### 🔍 Deep explanation

**Without tracing:**
```
Log from Order Service:     [10:00:01] Processing order abc-123
Log from Inventory Service: [10:00:01] Reserving stock for ???
Log from Payment Service:   [10:00:04] TIMEOUT waiting for inventory
Log from Order Service:     [10:00:05] Order abc-123 FAILED

Questions: Which inventory request timed out? Why 3 seconds? Was it a DB issue?
```

**With distributed tracing:**
```
TraceId: 4bf92f3577b34da6
  │
  ├── [Span] Order Service.processOrder (1ms → 5000ms)
  │     ├── [Span] HTTP GET product-service/products/xyz (50ms) ✅
  │     ├── [Span] HTTP POST inventory-service/reserve (4800ms) ← SLOW!
  │     │     ├── [Span] DB SELECT inventory (4700ms) ← DB BOTTLENECK!
  │     │     └── [Span] DB UPDATE inventory (50ms)
  │     └── [Span] Payment Service NEVER CALLED (timeout before reaching it)

Root cause: Inventory service DB query taking 4.7s — missing index on product_id column
```

---

## 2. Core Concepts — Traces, Spans, Context

### 🔍 Deep explanation

**Trace:** A collection of spans that represent a single end-to-end request across all services. Identified by a unique `traceId`.

**Span:** A named, timed operation within a trace. Has:
- `spanId` — unique identifier
- `parentSpanId` — parent operation (null for root span)
- `traceId` — which trace this belongs to
- `name` — operation name
- `startTime`, `endTime`
- `status` — OK, ERROR
- `attributes` — key-value metadata (HTTP method, DB query, etc.)
- `events` — timestamped events within the span (exception thrown, cache hit)

**Context propagation:** The mechanism by which trace context (traceId, spanId) travels between services.

```
W3C Trace Context (standard, preferred):
  Request Header: traceparent: 00-{traceId}-{spanId}-{flags}
  Example: traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01

B3 Format (Zipkin, older):
  X-B3-TraceId: 4bf92f3577b34da6a3ce929d0e0e4736
  X-B3-SpanId: 00f067aa0ba902b7
  X-B3-ParentSpanId: b9c7c989f97918e1
  X-B3-Sampled: 1
```

**Sampling strategies:**
```
Always sample (1.0):     Good for development; expensive in production (high storage, CPU)
Probabilistic (0.1):     10% of requests traced; cheap; may miss rare errors
Rate-limited (100/min):  Trace 100 requests per minute; predictable cost
Tail-based sampling:     Decide AFTER request completes; always sample errors/slow requests
Parent-based:            If incoming request is sampled, keep sampling; otherwise decide
```

---

## 3. OpenTelemetry Standard

### 📖 Definition
OpenTelemetry (OTel) is a CNCF project providing vendor-neutral APIs, SDKs, and tooling for collecting telemetry (traces, metrics, logs). It replaces vendor-specific solutions (Zipkin client, Jaeger client).

### 🔍 Deep explanation

```
OpenTelemetry Architecture:
┌─────────────────────────────────────────────────┐
│           Your Application                       │
│  OTel SDK (auto-instruments HTTP, DB, Kafka...) │
└─────────────────────┬───────────────────────────┘
                      │ OTLP (OpenTelemetry Protocol)
                      ▼
         ┌────────────────────────┐
         │  OpenTelemetry Collector│  ← receives, processes, exports
         │  (optional, recommended)│
         └─────────────┬──────────┘
              ┌────────┼────────┐
              ▼        ▼        ▼
           Jaeger   Zipkin   Grafana Tempo
           (traces) (traces) (traces)
           + Prometheus (metrics)
           + Loki (logs)
```

**Benefits of OTel:**
- Write instrumentation code once, export to any backend (Jaeger, Zipkin, Tempo, Datadog, New Relic)
- Vendor lock-in eliminated
- Auto-instrumentation for popular frameworks (Spring, gRPC, JDBC, Kafka)

---

## 4. Micrometer Tracing with Spring Boot 3

### 📖 Definition
Micrometer Tracing (Spring Boot 3.x) replaces Spring Cloud Sleuth. It provides the tracing API that Spring Boot auto-instruments, with bridge implementations for Brave (Zipkin) and OTel.

### 💻 Complete working code

```xml
<!-- Brave bridge (Zipkin-compatible) -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-brave</artifactId>
</dependency>
<dependency>
    <groupId>io.zipkin.reporter2</groupId>
    <artifactId>zipkin-reporter-brave</artifactId>
</dependency>

<!-- OR: OTel bridge (OpenTelemetry-compatible) -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
```

```yaml
management:
  tracing:
    sampling:
      probability: 0.1     # 10% in production
      # probability: 1.0   # 100% in development
    
  zipkin:
    tracing:
      endpoint: http://zipkin:9411/api/v2/spans
      
  # For OTel:
  otlp:
    tracing:
      endpoint: http://otel-collector:4318/v1/traces

# Log pattern — includes traceId and spanId for correlation
logging:
  pattern:
    level: "%5p [${spring.application.name:},%X{traceId:-},%X{spanId:-}]"
    # Produces: INFO [order-service,4bf92f3577b34da6,00f067aa0ba902b7]
```

**What gets auto-instrumented:**
```java
// Spring MVC / WebFlux controllers — spans created automatically
@GetMapping("/orders/{id}")
public OrderResponse getOrder(@PathVariable UUID id) {
    // Span "GET /orders/{id}" created automatically
    return orderService.getById(id);  // child spans created for DB, HTTP calls
}

// RestClient — propagates trace context in headers automatically
restClient.get().uri("http://product-service/products/{id}", id).retrieve()...
// Outgoing request gets: traceparent: 00-{traceId}-{newSpanId}-01

// Spring Data JPA — DB queries get spans automatically
// Table: span name = "SELECT orders"
// Full query available as span attribute: "db.statement"

// @Async methods — trace context propagated to child threads automatically
```

---

## 5. Zipkin Setup and Integration

### 💻 Complete working code

```yaml
# docker-compose.yml — Zipkin server
services:
  zipkin:
    image: openzipkin/zipkin:3
    ports:
      - "9411:9411"
    environment:
      STORAGE_TYPE: elasticsearch     # or mem (dev only)
      ES_HOSTS: http://elasticsearch:9200
```

```java
// Custom Zipkin configuration
@Configuration
public class ZipkinConfig {
    
    @Bean
    ZipkinSpanHandler zipkinSpanHandler(Reporter<Span> reporter) {
        return ZipkinSpanHandler.create(reporter);
    }
    
    // Add custom tags to all spans
    @Bean
    SpanCustomizer spanCustomizer(Tracer tracer) {
        return tracer.currentSpanCustomizer();
    }
    
    // Add environment tag to all spans
    @Bean
    @ConditionalOnBean(Tracing.class)
    SpanHandler environmentTagHandler(@Value("${spring.profiles.active:default}") String profile) {
        return new SpanHandler() {
            @Override
            public boolean end(TraceContext context, MutableSpan span, Cause cause) {
                span.tag("environment", profile);
                span.tag("service.version", "2.1.0");
                return true;
            }
        };
    }
}
```

**Zipkin UI queries:**
```
Find traces with errors:         tags[error]=true
Find slow traces (> 1s):        minDuration=1000000  (microseconds)
Find traces for specific user:  tags[user.id]=abc-123
Find traces by service:         serviceName=order-service
```

---

## 6. Jaeger Setup and Integration

### 💻 Complete working code

```yaml
# docker-compose.yml
services:
  jaeger:
    image: jaegertracing/all-in-one:1.57
    ports:
      - "16686:16686"   # Jaeger UI
      - "4317:4317"     # OTLP gRPC
      - "4318:4318"     # OTLP HTTP
    environment:
      COLLECTOR_OTLP_ENABLED: "true"
```

```yaml
# application.yml — send to Jaeger via OTLP
management:
  otlp:
    tracing:
      endpoint: http://jaeger:4318/v1/traces
  tracing:
    sampling:
      probability: 1.0
```

```java
// OTel resource attributes (shown in Jaeger)
@SpringBootApplication
public class OrderApplication {
    public static void main(String[] args) {
        System.setProperty("otel.service.name", "order-service");
        System.setProperty("otel.resource.attributes", 
            "service.version=2.1.0,deployment.environment=prod");
        SpringApplication.run(OrderApplication.class, args);
    }
}
```

---

## 7. Custom Spans and Instrumentation

### 💻 Complete working code

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class OrderService {
    
    private final Tracer tracer;
    private final ObservationRegistry observationRegistry;
    
    // Method 1: Using Micrometer Observation API (recommended, Spring Boot 3)
    public Order processOrder(CreateOrderRequest request) {
        return Observation.createNotStarted("order.process", observationRegistry)
            .lowCardinalityKeyValue("order.type", request.type().toString())
            .lowCardinalityKeyValue("payment.method", request.paymentMethod().toString())
            .highCardinalityKeyValue("order.id", request.correlationId())  // high cardinality — not indexed
            .observe(() -> {
                Order order = buildOrder(request);
                
                // Create child observation for inventory check
                Observation.createNotStarted("inventory.check", observationRegistry)
                    .lowCardinalityKeyValue("product.count", String.valueOf(order.getLines().size()))
                    .observe(() -> checkInventory(order));
                
                // Add event (timestamped annotation within span)
                Observation.getCurrentObservation()
                    .event(Observation.Event.of("order.validated"));
                
                return order;
            });
    }
    
    // Method 2: Using Tracer API directly (for more control)
    public Order placeOrderWithManualSpan(CreateOrderRequest request) {
        Span span = tracer.nextSpan().name("order.place").start();
        
        try (Tracer.SpanInScope scope = tracer.withSpan(span)) {
            span.tag("order.customerId", request.customerId().toString());
            span.tag("order.lineCount", String.valueOf(request.lines().size()));
            
            Order order = doPlaceOrder(request);
            span.tag("order.id", order.getId().toString());
            
            return order;
            
        } catch (Exception ex) {
            span.error(ex);
            throw ex;
        } finally {
            span.end();
        }
    }
    
    // @NewSpan creates a new span for this method
    @NewSpan("pricing.calculate")
    public BigDecimal calculatePrice(@SpanTag("product.id") UUID productId, int quantity) {
        return pricingEngine.calculate(productId, quantity);
    }
    
    // @ContinueSpan adds to current span (doesn't create new)
    @ContinueSpan
    public void enrichOrder(@SpanTag("enrichment.type") String type, Order order) {
        // Adds tag to current span; doesn't create a new span
    }
}
```

---

## 8. Log Correlation

### 💻 Complete working code

```xml
<!-- Logback JSON encoder for structured logging with trace correlation -->
<dependency>
    <groupId>net.logstash.logback</groupId>
    <artifactId>logstash-logback-encoder</artifactId>
    <version>7.4</version>
</dependency>
```

```xml
<!-- logback-spring.xml -->
<configuration>
    <appender name="JSON_STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="net.logstash.logback.encoder.LogstashEncoder">
            <!-- traceId and spanId are automatically in MDC via Micrometer Tracing -->
            <customFields>{"service":"order-service","environment":"prod"}</customFields>
        </encoder>
    </appender>
    
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{ISO8601} [%X{traceId:-},%X{spanId:-}] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>
    
    <root level="INFO">
        <appender-ref ref="${LOG_FORMAT:-STDOUT}" />
    </root>
</configuration>
```

```json
// Log output with traceId for Kibana/Loki correlation:
{
  "@timestamp": "2024-01-15T10:00:01.234Z",
  "level": "INFO",
  "message": "Processing order abc-123",
  "logger": "com.example.OrderService",
  "traceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "spanId": "00f067aa0ba902b7",
  "service": "order-service",
  "environment": "prod",
  "orderId": "abc-123",
  "customerId": "xyz-456"
}
```

**Correlating logs with traces in Grafana:**
```
1. In Grafana Tempo (trace view): click traceId → "Show logs"
2. Grafana queries Loki with filter: {traceId="4bf92f3577b34da6..."}
3. See all logs from ALL services for this specific trace timeline
```

---

## 9. Kafka Trace Propagation

### 💻 Complete working code

```java
// Spring Kafka auto-propagates trace context via message headers
// Producer: adds traceparent header to Kafka message
// Consumer: extracts traceparent header, continues trace

// Verify in producer:
kafkaTemplate.send("orders.placed", orderId.toString(), event);
// → Message headers: {traceparent: "00-4bf92..."}

// Consumer automatically creates child span:
@KafkaListener(topics = "orders.placed")
public void handleOrderPlaced(OrderPlacedEvent event) {
    // Span "orders.placed receive" created automatically
    // Parent: the producer's span
    log.info("Processing event");  // traceId matches producer's traceId in logs!
}

// Manual Kafka span for when you need to add tags:
@KafkaListener(topics = "orders.placed", groupId = "inventory-service")
public void handleOrderPlaced(
    @Payload OrderPlacedEvent event,
    @Header(KafkaHeaders.RECEIVED_TOPIC) String topic,
    ConsumerRecord<String, OrderPlacedEvent> record
) {
    Span currentSpan = tracer.currentSpan();
    if (currentSpan != null) {
        currentSpan.tag("kafka.topic", topic);
        currentSpan.tag("kafka.partition", String.valueOf(record.partition()));
        currentSpan.tag("kafka.offset", String.valueOf(record.offset()));
        currentSpan.tag("event.type", event.getClass().getSimpleName());
    }
    
    inventoryService.reserve(event);
}
```

---

## 10. Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Sampling 100% in production | Massive storage cost, performance overhead | Use 1-10% probabilistic; 100% only in dev |
| No trace context propagation in async threads | Child threads lose trace context | Use `@Async` with `TaskDecorator` that copies MDC |
| High-cardinality span tags indexed | Index explosion in Jaeger/Zipkin | Use low-cardinality for indexed tags (status, type); high-cardinality as attributes |
| Creating spans for every method call | Too many spans — noise, overhead | Span only meaningful business operations and external calls |
| Not adding error info to spans | Spans show OK even on error | `span.error(exception)` in catch blocks |
| Ignoring Kafka trace propagation | Async event flows appear disconnected | Spring Kafka auto-propagates; verify headers are transmitted |
| Different services using different trace formats | B3 vs W3C — services can't correlate | Standardize on W3C `traceparent` (OTel default) |
| Trace IDs not in logs | Can't correlate logs with traces | Use Micrometer Tracing — automatically puts traceId in MDC |

---

## 11. Best Practices

1. **Trace all external I/O** — HTTP calls, DB queries, Kafka — these are where latency hides
2. **Log correlation** — Always include traceId/spanId in logs (Micrometer Tracing does this automatically)
3. **Sample by risk** — Always sample errors and slow requests (tail-based); probabilistic for normal requests
4. **Low-cardinality tags for indexed fields** — `http.status` (few values), not `user.id` (millions of values)
5. **Use Observation API** — Micrometer's `Observation` creates both spans AND metrics from one annotation
6. **OTel collector in production** — Buffer, process, and fan-out traces to multiple backends; decouples app from backend
7. **Service name + version in traces** — Every span should have `service.name` and `service.version`
8. **Track business context** — Add `order.type`, `payment.method` as span tags — correlate technical traces to business impact
9. **Set trace timeout** — Spans that are never closed cause memory leaks; set a max span duration
10. **Grafana Tempo for cost-effective storage** — Object storage backend (S3/GCS) is much cheaper than Elasticsearch for traces

---

## 12. Interview Q&A

**Q1: What is the difference between a trace and a span?**

A **trace** is the complete journey of a single request across all services — identified by a unique `traceId`. It is composed of multiple spans.

A **span** is a single operation within a trace — one unit of work in one service (one DB query, one HTTP call). It has a `spanId`, parent `spanId`, start time, duration, and metadata. Spans form a tree (parent-child relationship) representing the call hierarchy.

**Q2: What is context propagation and how does it work across HTTP?**

Context propagation is how trace context (traceId, spanId) travels between services. Over HTTP, it uses standardized headers. W3C Trace Context (preferred):
```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             version-traceId-spanId-flags(sampled=01)
```
The caller adds this header to outgoing requests. The receiver reads it to continue the same trace, creating a child span with the caller's spanId as parentSpanId. Spring's `RestClient` and `WebClient` add/read this automatically when Micrometer Tracing is on the classpath.

**Q3: How do you handle distributed tracing with Kafka?**

Kafka messages carry trace context in message headers (just like HTTP headers). Spring Kafka auto-instrumentation:
- **Producer**: before sending, copies current trace context into Kafka message headers (`traceparent` header)
- **Consumer**: on receipt, reads trace context from headers and starts a child span with the producer's span as parent

This links the producing service's trace to the consuming service's trace, creating an end-to-end trace across asynchronous boundaries. You can see the full flow: HTTP request → produce to Kafka → consume → downstream calls.

**Q4: What is sampling and why is it necessary?**

Tracing every request in high-traffic systems would generate enormous data volume (terabytes/day), causing high storage costs and performance overhead. Sampling selects a subset of requests to trace.

Common strategies:
- **Probabilistic (0.1)**: 10% of requests traced — simple, predictable cost
- **Rate-limited**: max N traces per second — protects storage during traffic spikes  
- **Tail-based**: decide after request completes — always trace errors/slow requests (most valuable), probabilistic for normal requests

Spring Boot: set `management.tracing.sampling.probability=0.1` for 10% sampling.

**Q5: How does Micrometer Tracing differ from Spring Cloud Sleuth?**

Spring Cloud Sleuth (for Spring Boot 2.x) was a Spring Cloud project that added tracing by auto-configuring Brave (Zipkin client). It required Spring Cloud dependency.

Micrometer Tracing (Spring Boot 3.x) is built into Spring Boot directly via the Micrometer library. It provides a vendor-neutral tracing API with pluggable bridges — `micrometer-tracing-bridge-brave` for Zipkin/Zipkin-compatible, `micrometer-tracing-bridge-otel` for OpenTelemetry. Same instrumentation code works regardless of which backend you use.
