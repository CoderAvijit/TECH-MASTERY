# Microservices Architecture — Complete Guide

## Table of Contents
1. [What are Microservices](#1-what-are-microservices)
2. [Microservices vs Monolith](#2-microservices-vs-monolith)
3. [Decomposition Strategies](#3-decomposition-strategies)
4. [Inter-Service Communication](#4-inter-service-communication)
5. [Service Discovery](#5-service-discovery)
6. [Resilience Patterns](#6-resilience-patterns)
7. [Data Management Patterns](#7-data-management-patterns)
8. [Saga Pattern](#8-saga-pattern)
9. [CQRS and Event Sourcing](#9-cqrs-and-event-sourcing)
10. [Security in Microservices](#10-security-in-microservices)
11. [Observability](#11-observability)
12. [Common Mistakes](#12-common-mistakes)
13. [Version Evolution](#13-version-evolution)
14. [Best Practices](#14-best-practices)
15. [Interview Q&A](#15-interview-qa)

---

## 1. What are Microservices

### 📖 Definition
Microservices is an architectural style where an application is composed of small, independently deployable services, each running in its own process and communicating through lightweight APIs. Each service is organized around a business capability, owned by a small team.

### 💡 Why it exists
Monolithic applications — even well-structured ones — suffer from deployment coupling (change one module, redeploy everything), scaling limitations (can't scale one hot path independently), and team coordination overhead (100 engineers on one codebase). Microservices enable independent deployment, independent scaling, and autonomous teams.

### 🌍 Real-world analogy
Amazon vs a department store. A department store (monolith) is one building — if the electronics section renovates, the whole store is disrupted. Amazon (microservices) has independent teams for Search, Cart, Payment, Recommendations — each deploys independently. Search can be redesigned without touching Payment.

### 🔍 Deep explanation

**Core characteristics (per Martin Fowler and Sam Newman):**
1. **Componentization via services** — Independent processes, not in-process libraries
2. **Organized around business capabilities** — Team owns full stack for one capability
3. **Smart endpoints, dumb pipes** — Logic in services, not middleware (unlike ESB)
4. **Decentralized governance** — Teams choose their own tech stack
5. **Decentralized data management** — Each service owns its database
6. **Infrastructure automation** — CI/CD pipeline per service
7. **Design for failure** — Every remote call can fail; services must handle it
8. **Evolutionary design** — Services can be replaced without rebuilding the whole system

**Microservices ecosystem components:**
```
┌─────────────────────────────────────────────────────────┐
│                    Clients                              │
│          Web App    Mobile App    3rd Party             │
└──────────────────────┬──────────────────────────────────┘
                       │
              ┌────────▼────────┐
              │   API Gateway   │  ← Rate limit, auth, routing
              └────────┬────────┘
         ┌─────────────┼─────────────┐
    ┌────▼────┐   ┌────▼────┐   ┌───▼─────┐
    │ Order   │   │ Product │   │ User    │
    │ Service │   │ Service │   │ Service │
    └────┬────┘   └────┬────┘   └───┬─────┘
         │             │             │
    ┌────▼────┐   ┌────▼────┐   ┌───▼─────┐
    │ Orders  │   │Products │   │  Users  │
    │   DB    │   │   DB    │   │   DB    │
    └─────────┘   └─────────┘   └─────────┘
         │             │
    ┌────▼─────────────▼──────┐
    │     Message Broker      │  ← Kafka / RabbitMQ
    │ (async event streaming) │
    └─────────────────────────┘
              │
    ┌─────────▼──────────┐
    │ Notification Service│
    │ Analytics Service   │
    └────────────────────┘

Shared infra:
    Service Registry (Eureka/Consul)
    Config Server
    Distributed Tracing (Zipkin/Jaeger)
    Log Aggregation (ELK/Loki)
    Metrics (Prometheus/Grafana)
```

---

## 2. Microservices vs Monolith

### 🔍 Deep explanation

| Aspect | Monolith | Microservices |
|--------|---------|---------------|
| Deployment | One artifact | Independent per service |
| Scaling | Scale entire app | Scale hot services only |
| Technology | One stack | Polyglot — best tool per job |
| Data | Shared DB | Database per service |
| Latency | In-process call (ns) | Network call (ms) |
| Transactions | ACID database tx | Distributed tx (complex!) |
| Testing | Single test suite | Integration testing is hard |
| Debugging | Stack trace | Distributed trace needed |
| Team size | Works for small teams | Suits large, autonomous teams |
| Complexity | Lower operational complexity | High (service mesh, k8s, etc.) |

**When NOT to use microservices:**
- Small team (< 10 engineers)
- Early-stage startup (domain not well-understood)
- Simple domain with few boundaries
- No DevOps/infrastructure automation maturity

**Strangler Fig Pattern — migrate monolith gradually:**
```
Phase 1: Monolith handles everything
         → Extract User Service (least coupled, easiest start)

Phase 2: API Gateway routes /users/* to User Service
         → Monolith still handles all other endpoints

Phase 3: Extract Order Service
         → API Gateway routes /orders/* to Order Service

Phase 4: Continue until monolith is empty
         → Decomission monolith
```

---

## 3. Decomposition Strategies

### 📖 Definition
Deciding how to split a monolith into microservices — the most critical architectural decision.

### 🔍 Deep explanation

**Strategy 1: Decompose by Business Capability**
```
E-commerce capabilities:
├── Product Catalog
├── Inventory Management
├── Order Management
├── Payment Processing
├── Customer Management
├── Notification (email/SMS)
├── Recommendation Engine
└── Reporting/Analytics
```

**Strategy 2: Decompose by Domain (DDD Bounded Contexts)**
```
Bounded Context = autonomous domain model with clear boundaries

Order Context:
  - Aggregates: Order, OrderLine
  - Entities: Order (root), OrderLine, Address
  - Value Objects: Money, OrderStatus
  - Domain Events: OrderPlaced, OrderCancelled, OrderShipped

Product Context:
  - Aggregates: Product, Category
  - Different "Product" concept — in Order context, Product is just {productId, name, price}
    In Product context, Product has rich catalog data, variants, attributes

Customer Context:
  - Aggregates: Customer, Address
  - In Order context, Customer is just {customerId, email}
```

**Strategy 3: Decompose by Subdomain**
```
Core subdomains (competitive advantage — build, don't buy):
  - Recommendation Engine
  - Dynamic Pricing Algorithm

Supporting subdomains (important but not differentiating):
  - Order Management
  - Inventory

Generic subdomains (commodity — buy/use SaaS):
  - Authentication (Auth0, Cognito)
  - Email (SendGrid, SES)
  - Payments (Stripe, Braintree)
```

**Service sizing guidance:**
```
Too small (nanoservices) — anti-pattern:
  - One service per entity (UserService, AddressService as separate services)
  - More network calls than value
  - Deployment overhead > business value

Too large (distributed monolith) — anti-pattern:
  - "Microservices" that must deploy together
  - Shared database between services
  - Circular dependencies

Right size:
  - One bounded context per service
  - Small team (2-pizza rule: 5-8 engineers) can own and understand it
  - Independent deployability: can deploy without coordinating other teams
  - Single responsibility at business level, not technical level
```

---

## 4. Inter-Service Communication

### 📖 Definition
How services call each other: synchronous (HTTP/gRPC — caller waits) vs asynchronous (messaging/events — caller doesn't wait).

### 🔍 Deep explanation

**Synchronous — REST:**
```java
// RestClient (Spring 6.1+) for service-to-service calls
@Component
@RequiredArgsConstructor
public class ProductServiceClient {
    
    private final RestClient restClient;
    
    public ProductDetails getProduct(UUID productId) {
        return restClient.get()
            .uri("/api/v1/products/{id}", productId)
            .retrieve()
            .onStatus(HttpStatus.NOT_FOUND::isSameCodeAs,
                (req, res) -> { throw new ProductNotFoundException(productId); })
            .body(ProductDetails.class);
    }
    
    public List<ProductDetails> getProducts(List<UUID> productIds) {
        return restClient.post()
            .uri("/api/v1/products/batch")
            .body(new BatchProductRequest(productIds))
            .retrieve()
            .body(new ParameterizedTypeReference<>() {});
    }
}
```

**Synchronous — gRPC (binary protocol, faster, strongly typed):**
```protobuf
// product.proto
syntax = "proto3";
service ProductService {
    rpc GetProduct (GetProductRequest) returns (ProductResponse);
    rpc GetProducts (GetProductsRequest) returns (GetProductsResponse);
    rpc StreamProductUpdates (ProductFilter) returns (stream ProductEvent);
}

message GetProductRequest { string product_id = 1; }
message ProductResponse {
    string id = 1;
    string name = 2;
    string price = 3;  // use string for decimal precision
    int64 stock = 4;
}
```

```java
@GrpcService
public class ProductGrpcService extends ProductServiceGrpc.ProductServiceImplBase {
    
    @Override
    public void getProduct(GetProductRequest req, StreamObserver<ProductResponse> responseObserver) {
        try {
            Product product = productService.getById(UUID.fromString(req.getProductId()));
            responseObserver.onNext(toProto(product));
            responseObserver.onCompleted();
        } catch (ProductNotFoundException ex) {
            responseObserver.onError(Status.NOT_FOUND
                .withDescription("Product not found: " + req.getProductId())
                .asRuntimeException());
        }
    }
}
```

**Asynchronous — Events (Kafka):**
```java
// Producer — fire and forget
@Service
@RequiredArgsConstructor
public class OrderEventPublisher {
    
    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;
    
    public void publishOrderPlaced(Order order) {
        OrderPlacedEvent event = new OrderPlacedEvent(
            order.getId(), order.getCustomerId(),
            order.getLines(), order.getTotal(), Instant.now()
        );
        kafkaTemplate.send("orders.placed", order.getId().toString(), event)
            .whenComplete((result, ex) -> {
                if (ex != null) {
                    log.error("Failed to publish order event: {}", order.getId(), ex);
                    // Store in outbox table for retry
                }
            });
    }
}

// Consumer — inventory service reacts
@Component
@Slf4j
public class OrderEventConsumer {
    
    @KafkaListener(topics = "orders.placed", groupId = "inventory-service")
    public void handleOrderPlaced(OrderPlacedEvent event) {
        log.info("Received order.placed event: orderId={}", event.orderId());
        inventoryService.reserveStock(event.lines());
    }
}
```

**Choosing sync vs async:**
```
Synchronous (REST/gRPC) when:
  - Caller needs the result immediately (user-facing request)
  - Simple request-response (get product details)
  - Strong consistency required

Asynchronous (Kafka/RabbitMQ) when:
  - Fire-and-forget (send email notification)
  - Fan-out (one event → many consumers)
  - Long-running processes (order fulfillment pipeline)
  - Decouple services (don't want Inventory Service to be in Order Service's call chain)
  - Handle traffic spikes (queue absorbs bursts)
```

---

## 5. Service Discovery

### 📖 Definition
Service discovery allows services to find each other dynamically without hardcoded URLs — critical in environments where services are scaled up/down dynamically.

### 🔍 Deep explanation

**Client-side discovery (Eureka):**
```yaml
# Order Service — registers itself
eureka:
  client:
    serviceUrl:
      defaultZone: http://eureka-server:8761/eureka/
  instance:
    prefer-ip-address: true
    instance-id: ${spring.application.name}:${spring.application.instance-id:${random.value}}
```

```java
// Load-balanced RestClient
@Bean
@LoadBalanced  // uses Eureka to resolve "product-service" hostname
RestClient.Builder loadBalancedRestClientBuilder() {
    return RestClient.builder();
}

@Component
public class ProductServiceClient {
    private final RestClient restClient;
    
    public ProductServiceClient(@LoadBalanced RestClient.Builder builder) {
        this.restClient = builder
            .baseUrl("http://product-service")  // "product-service" = Eureka service name
            .build();
    }
}
```

**Server-side discovery (Kubernetes):**
```yaml
# In Kubernetes, service discovery = Kubernetes Services
# No Eureka needed — K8s DNS resolves service names
# product-service.default.svc.cluster.local:8080

apiVersion: v1
kind: Service
metadata:
  name: product-service
spec:
  selector:
    app: product-service
  ports:
    - port: 8080
      targetPort: 8080
```

---

## 6. Resilience Patterns

### 📖 Definition
Patterns that make services handle failures gracefully: Circuit Breaker, Retry, Timeout, Bulkhead, Rate Limiter.

### 💻 Complete working code

```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
</dependency>
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      product-service:
        slidingWindowSize: 10
        failureRateThreshold: 50        # open circuit if 50% fail
        waitDurationInOpenState: 10s    # how long to stay open
        permittedNumberOfCallsInHalfOpenState: 3
        
  retry:
    instances:
      product-service:
        maxAttempts: 3
        waitDuration: 500ms
        retryExceptions:
          - java.io.IOException
          - org.springframework.web.client.ResourceAccessException
        ignoreExceptions:
          - com.example.ProductNotFoundException  # don't retry 404
          
  timelimiter:
    instances:
      product-service:
        timeoutDuration: 2s
        
  bulkhead:
    instances:
      product-service:
        maxConcurrentCalls: 20   # max concurrent calls to this service
        maxWaitDuration: 100ms
        
  ratelimiter:
    instances:
      product-service:
        limitForPeriod: 100
        limitRefreshPeriod: 1s
        timeoutDuration: 500ms
```

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class ProductServiceClient {
    
    private final RestClient restClient;
    
    @CircuitBreaker(name = "product-service", fallbackMethod = "getProductFallback")
    @Retry(name = "product-service")
    @TimeLimiter(name = "product-service")
    @Bulkhead(name = "product-service")
    public CompletableFuture<ProductDetails> getProduct(UUID productId) {
        return CompletableFuture.supplyAsync(() ->
            restClient.get()
                .uri("/products/{id}", productId)
                .retrieve()
                .body(ProductDetails.class));
    }
    
    // Fallback — called when circuit is open or all retries exhausted
    public CompletableFuture<ProductDetails> getProductFallback(UUID productId, Exception ex) {
        log.warn("Product service unavailable for productId={}, using fallback", productId);
        
        if (ex instanceof ProductNotFoundException) {
            return CompletableFuture.failedFuture(ex);  // not retryable
        }
        
        // Return cached/default data
        return CompletableFuture.completedFuture(
            productCacheService.getCachedProduct(productId)
                .orElse(ProductDetails.UNKNOWN)
        );
    }
}
```

---

## 7. Data Management Patterns

### 📖 Definition
In microservices, each service owns its data. Patterns for managing data isolation, cross-service queries, and consistency.

### 🔍 Deep explanation

**Database per service:**
```
Order Service    → PostgreSQL (transactional, relational)
Product Service  → PostgreSQL (catalog data)
User Service     → PostgreSQL (user data, strong consistency needed)
Search Service   → Elasticsearch (full-text search)
Session Service  → Redis (fast reads, TTL)
Analytics        → Cassandra (time-series, append-only)
```

**API Composition (for queries spanning services):**
```java
// Order history page: needs Order + Product + Customer data
@Service
@RequiredArgsConstructor
public class OrderHistoryComposer {
    
    private final OrderServiceClient orderClient;
    private final ProductServiceClient productClient;
    private final CustomerServiceClient customerClient;
    
    public OrderHistoryPage getOrderHistory(UUID customerId) {
        // Parallel calls to reduce latency
        CompletableFuture<List<Order>> ordersFuture =
            CompletableFuture.supplyAsync(() -> orderClient.getByCustomer(customerId));
        
        CompletableFuture<Customer> customerFuture =
            CompletableFuture.supplyAsync(() -> customerClient.getById(customerId));
        
        List<Order> orders = ordersFuture.join();
        
        // Batch fetch all product IDs at once (avoid N+1 across services)
        Set<UUID> productIds = orders.stream()
            .flatMap(o -> o.getLines().stream().map(OrderLine::getProductId))
            .collect(Collectors.toSet());
        
        CompletableFuture<Map<UUID, ProductDetails>> productsFuture =
            CompletableFuture.supplyAsync(() -> productClient.getByIds(productIds));
        
        Customer customer = customerFuture.join();
        Map<UUID, ProductDetails> products = productsFuture.join();
        
        return OrderHistoryPage.build(orders, products, customer);
    }
}
```

**CQRS read model for cross-service queries:**
```java
// Instead of joining across service boundaries,
// maintain a denormalized read model

// Order Projection Service subscribes to events from all services
@Component
@Slf4j
public class OrderProjectionConsumer {
    
    @KafkaListener(topics = {"orders.placed", "products.updated", "customers.updated"})
    public void handleEvent(DomainEvent event) {
        switch (event) {
            case OrderPlacedEvent e -> orderProjectionRepository.save(
                OrderProjection.from(e));
            case ProductUpdatedEvent e -> orderProjectionRepository
                .updateProductDetails(e.productId(), e.name(), e.price());
            case CustomerUpdatedEvent e -> orderProjectionRepository
                .updateCustomerDetails(e.customerId(), e.email(), e.name());
        }
    }
}

// Single denormalized table for order search
@Entity
@Table(name = "order_projections")
public class OrderProjection {
    @Id private UUID orderId;
    private UUID customerId;
    private String customerEmail;
    private String customerName;
    private OrderStatus status;
    private BigDecimal total;
    private List<OrderLineProjection> lines;  // JSON column
    private Instant createdAt;
}
```

---

## 8. Saga Pattern

### 📖 Definition
The Saga pattern manages distributed transactions across multiple services using a sequence of local transactions coordinated either by a central orchestrator or through event choreography.

### 🔍 Deep explanation

**Problem:** Placing an order requires:
1. Create order (Order Service)
2. Reserve inventory (Inventory Service)
3. Charge payment (Payment Service)
4. Send confirmation email (Notification Service)

All must succeed, or all must be compensated (rolled back). You can't use a single DB transaction across services.

**Choreography Saga (event-driven):**
```
Order Service: OrderPlaced event
     ↓
Inventory Service: 
  success → InventoryReserved event
  failure → InventoryFailed event → Order Service compensates (CancelOrder)
     ↓
Payment Service:
  success → PaymentCharged event
  failure → PaymentFailed event → Inventory Service compensates (ReleaseInventory)
                                 → Order Service compensates (CancelOrder)
     ↓
Notification Service: OrderConfirmed event → sends email
```

**Orchestration Saga (central coordinator):**
```java
@Component
@RequiredArgsConstructor
@Slf4j
public class PlaceOrderSaga {
    
    private final InventoryServiceClient inventoryClient;
    private final PaymentServiceClient paymentClient;
    private final OrderRepository orderRepository;
    private final EventPublisher eventPublisher;
    
    @Transactional
    public void execute(PlaceOrderCommand command) {
        Order order = orderRepository.findById(command.orderId()).orElseThrow();
        
        try {
            // Step 1: Reserve inventory
            ReservationId reservationId = inventoryClient.reserve(order.getLines());
            order.setReservationId(reservationId.id());
            orderRepository.save(order);
            
            // Step 2: Charge payment
            try {
                PaymentId paymentId = paymentClient.charge(
                    order.getCustomerId(), order.getTotal());
                order.setPaymentId(paymentId.id());
                order.setStatus(OrderStatus.CONFIRMED);
                orderRepository.save(order);
                
                eventPublisher.publish(new OrderConfirmedEvent(order.getId()));
                
            } catch (PaymentException ex) {
                // Compensate Step 1
                log.warn("Payment failed for order {}, releasing inventory", order.getId());
                inventoryClient.release(reservationId.id());
                order.setStatus(OrderStatus.CANCELLED);
                orderRepository.save(order);
                eventPublisher.publish(new OrderCancelledEvent(order.getId(), "PAYMENT_FAILED"));
            }
            
        } catch (InventoryException ex) {
            order.setStatus(OrderStatus.CANCELLED);
            orderRepository.save(order);
            eventPublisher.publish(new OrderCancelledEvent(order.getId(), "INSUFFICIENT_STOCK"));
        }
    }
}
```

**Outbox Pattern (guarantee event delivery):**
```java
// Problem: Saving to DB and publishing event must be atomic
// If we save order then crash before publishing — event lost

@Entity
@Table(name = "outbox_events")
public class OutboxEvent {
    @Id @GeneratedValue private UUID id;
    private String aggregateType;  // "Order"
    private UUID aggregateId;
    private String eventType;  // "OrderPlaced"
    @JdbcTypeCode(SqlTypes.JSON)
    private String payload;  // serialized event
    private Instant createdAt;
    private boolean processed;
}

@Transactional
public Order placeOrder(CreateOrderRequest request) {
    Order order = new Order(...);
    orderRepository.save(order);
    
    // Save event to outbox IN SAME TRANSACTION as order
    OutboxEvent outboxEvent = new OutboxEvent(
        "Order", order.getId(), "OrderPlaced",
        objectMapper.writeValueAsString(new OrderPlacedEvent(order)));
    outboxRepository.save(outboxEvent);
    
    // Both order + outbox saved atomically, or neither
    return order;
}

// Separate scheduler reads outbox and publishes to Kafka
@Scheduled(fixedDelay = 1000)
@Transactional
public void processOutbox() {
    List<OutboxEvent> pending = outboxRepository.findByProcessedFalseOrderByCreatedAt();
    for (OutboxEvent event : pending) {
        kafkaTemplate.send(event.getEventType(), event.getAggregateId().toString(), event.getPayload());
        event.setProcessed(true);
    }
    outboxRepository.saveAll(pending);
}
```

---

## 9. CQRS and Event Sourcing

### 📖 Definition
**CQRS** (Command Query Responsibility Segregation) — separate write model (commands) from read model (queries). **Event Sourcing** — store state as a sequence of events rather than current state.

### 🔍 Deep explanation

**CQRS:**
```java
// Command side (write) — processes commands, updates DB
@Service
public class OrderCommandService {
    
    @Transactional
    public UUID placeOrder(PlaceOrderCommand command) { ... }
    
    @Transactional
    public void cancelOrder(CancelOrderCommand command) { ... }
}

// Query side (read) — queries optimized read models
@Service
public class OrderQueryService {
    
    public OrderDetail getOrderDetail(UUID orderId) { ... }         // denormalized view
    public Page<OrderSummary> getCustomerOrders(UUID customerId, Pageable p) { ... }
    public OrderStatistics getStatistics(DateRange range) { ... }   // pre-aggregated
}
```

**Event Sourcing:**
```java
// Store events, not state
@Entity
@Table(name = "order_events")
public class OrderEvent {
    @Id @GeneratedValue private UUID eventId;
    private UUID orderId;
    private String eventType;  // "OrderPlaced", "LineAdded", "OrderCancelled"
    @JdbcTypeCode(SqlTypes.JSON)
    private String eventData;
    private Instant occurredAt;
    private long sequenceNumber;
}

// Rebuild current state by replaying events
public Order reconstructOrder(UUID orderId) {
    List<OrderEvent> events = eventRepository
        .findByOrderIdOrderBySequenceNumber(orderId);
    
    Order order = new Order(orderId);
    events.forEach(event -> order.apply(event));  // apply each event to state
    return order;
}

// Order applies its own events
public class Order {
    private UUID id;
    private OrderStatus status;
    private List<OrderLine> lines = new ArrayList<>();
    
    public void apply(OrderEvent event) {
        switch (event.getEventType()) {
            case "OrderPlaced" -> {
                OrderPlacedData data = deserialize(event.getEventData());
                this.status = OrderStatus.PENDING;
                this.lines = data.lines();
            }
            case "OrderConfirmed" -> this.status = OrderStatus.CONFIRMED;
            case "OrderCancelled" -> this.status = OrderStatus.CANCELLED;
        }
    }
}
```

---

## 10. Security in Microservices

### 🔍 Deep explanation

**JWT propagation between services:**
```java
// API Gateway validates JWT from client
// Inner service-to-service calls use service tokens or forward user context

// Option 1: Forward original JWT (user context flows through all services)
@Component
public class JwtForwardingInterceptor implements ClientHttpRequestInterceptor {
    
    @Override
    public ClientHttpResponse intercept(HttpRequest request, byte[] body,
                                         ClientHttpRequestExecution execution) throws IOException {
        String token = SecurityContextHolder.getContext()
            .getAuthentication()
            .getCredentials()
            .toString();
        
        request.getHeaders().setBearerAuth(token);
        return execution.execute(request, body);
    }
}

// Option 2: Service-to-service with M2M token (OAuth2 Client Credentials)
@Bean
@ServiceConnection
OAuth2AuthorizedClientManager authorizedClientManager(...) {
    // Gets access tokens using client_credentials grant
    // Order Service has its own client ID + secret
    // Token contains service identity, not user identity
}
```

**Zero-trust with mTLS:**
```yaml
# Each service has its own certificate
# Mutual TLS: both sides verify each other's certificate
# Even internal traffic is encrypted and authenticated

# In Kubernetes with Istio:
# Service mesh handles mTLS automatically
# No code changes needed — certificate rotation is automatic
```

---

## 11. Observability

### 📖 Definition
The three pillars of observability in microservices: **Metrics** (what is happening), **Logs** (what happened and why), **Traces** (how a request flowed through services).

### 💻 Complete working code

```java
// Distributed tracing — propagate trace context
@Configuration
public class ObservabilityConfig {
    
    // Micrometer Tracing (Spring Boot 3.x) — works with Zipkin, Jaeger, OTLP
    @Bean
    ObservationHandler<Observation.Context> tracingHandler(Tracer tracer) {
        return new TracingObservationHandler<>(tracer);
    }
}

// application.yml
management:
  tracing:
    sampling:
      probability: 0.1  # sample 10% in production
  zipkin:
    tracing:
      endpoint: http://zipkin:9411/api/v2/spans
  observations:
    key-values:
      service: order-service  # added to all spans

logging:
  pattern:
    level: "%5p [${spring.application.name:},%X{traceId:-},%X{spanId:-}]"
    # Logs automatically include traceId + spanId for correlation!
```

```java
// Custom span/observation
@Service
@RequiredArgsConstructor
public class OrderService {
    
    private final ObservationRegistry observationRegistry;
    
    public Order processOrder(CreateOrderRequest request) {
        return Observation.createNotStarted("order.process", observationRegistry)
            .lowCardinalityKeyValue("order.source", request.source().toString())
            .observe(() -> {
                // All code here is wrapped in a span
                Order order = createOrder(request);
                Observation.getCurrentObservation()
                    .event(Observation.Event.of("inventory.reserved"));
                reserveInventory(order);
                return order;
            });
    }
}
```

**Structured logging:**
```java
// application.yml — JSON logs for log aggregation
logging:
  structured:
    format: ecs  # Elastic Common Schema (Spring Boot 3.4+)
  
# Or configure Logback JSON encoder for ELK
```

```java
@Slf4j
public class OrderService {
    public void processOrder(Order order) {
        // Always include correlation IDs in logs
        log.info("Processing order", 
            Map.of("orderId", order.getId(), 
                   "customerId", order.getCustomerId(),
                   "total", order.getTotal()));
        // With JSON logging, these become searchable structured fields in Kibana/Grafana Loki
    }
}
```

---

## 12. Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Shared database between services | Tight coupling — one schema change breaks others | Database per service; share data via API/events |
| Synchronous calls for everything | Cascading failures; latency accumulation | Use async events for decoupled flows |
| No circuit breakers | One slow service cascades through entire system | Resilience4j circuit breaker + fallback |
| Calling services in a chain synchronously | A→B→C→D — D's slowness stalls A | Parallelize; prefer async events |
| Distributed transaction with 2PC | 2-phase commit blocks all participating services | Use Saga pattern instead |
| Chatty APIs (N+1 across services) | Get list of IDs, then N calls for details | Batch API: `GET /products?ids=1,2,3` |
| No service versioning | Adding field breaks consumers | Backwards-compatible changes; version breaking changes |
| Logging without correlation IDs | Can't trace request across service logs | Propagate `X-Request-ID` / `traceId` in all logs |
| No health checks | K8s can't know if service is ready | Actuator `/actuator/health` with liveness + readiness |
| Synchronous saga without compensation | Partial failure leaves system in inconsistent state | Every step has a compensating transaction |

---

## 13. Version Evolution

| Era | Architecture | Characteristics |
|-----|-------------|----------------|
| 2000s | SOA / SOAP | XML, ESB, heavy contracts |
| 2011 | Microservices coined | Martin Fowler + James Lewis |
| 2013-2015 | Netflix OSS | Eureka, Ribbon, Hystrix, Zuul |
| 2016-2018 | Spring Cloud | Spring-native Netflix OSS wrappers |
| 2018-2020 | Kubernetes era | K8s replaces Eureka, Istio/Linkerd service mesh |
| 2020-2022 | OpenTelemetry | Standardized observability; replaces vendor-specific tracing |
| 2022-2024 | Spring Cloud 2022+, Spring Boot 3.x | Native compilation (GraalVM), virtual threads, Micrometer Tracing |
| 2024+ | Platform engineering | Internal developer platforms, golden paths |

---

## 14. Best Practices

1. **Domain-driven decomposition** — Let business boundaries (bounded contexts) define service boundaries, not technical layers
2. **Database per service** — Never share a database; create APIs for cross-service data needs
3. **Async by default** — Use synchronous calls only when the client needs an immediate response
4. **Outbox pattern** — Guarantee exactly-once event publishing; atomic DB + event publishing
5. **Circuit breakers everywhere** — Protect every external call; define fallback behavior
6. **Correlation IDs** — Generate `X-Request-ID` at API Gateway; propagate through all logs, traces, errors
7. **Health checks** — Implement `/health/liveness` (is app alive) and `/health/readiness` (is app ready to serve traffic)
8. **Backward-compatible API changes** — Add fields, never remove/rename in breaking ways; version breaking changes
9. **Observability from day one** — Structured logs, metrics, distributed traces are not afterthoughts
10. **Start with a modular monolith** — Don't start with microservices; extract services when you understand boundaries and when a monolith becomes a bottleneck

---

## 15. Interview Q&A

**Q1: What is the difference between microservices and SOA?**

SOA (Service-Oriented Architecture) uses an Enterprise Service Bus (ESB) for communication — the bus has routing, transformation, orchestration logic ("smart pipes, dumb endpoints"). Microservices flip this: "smart endpoints, dumb pipes" — services contain all business logic; the communication layer (HTTP/Kafka) is just a transport. SOA often shares databases; microservices mandate database per service. SOA services tend to be coarser-grained; microservices are finer-grained around bounded contexts.

**Q2: How do you handle distributed transactions in microservices?**

You avoid them. True ACID transactions across services require 2-phase commit (2PC), which blocks all participating services and is a distributed systems nightmare.

Instead:
- **Saga pattern** — Chain of local transactions with compensating transactions for rollback
- **Eventual consistency** — Accept that different services will be temporarily inconsistent; design the system to converge
- **Idempotency** — Design operations so they can be safely retried without double effects
- **Outbox pattern** — Guarantee event publishing atomically with the DB operation

**Q3: What is the Strangler Fig pattern?**

A migration pattern for decomposing a monolith into microservices gradually. Named after the strangler fig tree that grows around an existing tree until the original tree dies.

1. Put an API Gateway (or facade) in front of the monolith
2. Extract one service at a time — route its traffic to the new service
3. Keep the monolith running for everything not yet extracted
4. Over time, the monolith shrinks and the new services take over
5. Eventually decommission the monolith

This allows incremental migration with reduced risk — you don't need a "big bang" rewrite.

**Q4: Explain the Circuit Breaker pattern and its states.**

Circuit Breaker wraps external calls and tracks failure rate. It has three states:
- **Closed** — Normal operation; calls flow through; failure count tracked
- **Open** — Failure threshold exceeded; all calls immediately fail with fallback (no network call made) — prevents cascading failures
- **Half-Open** — After a wait period, allows limited calls through; if they succeed, returns to Closed; if they fail, returns to Open

This is analogous to an electrical circuit breaker — it trips to prevent damage, then can be reset when the fault is cleared.

**Q5: What is the difference between orchestration and choreography in Sagas?**

**Choreography** — Each service reacts to events and emits events. No central coordinator. Order Service emits `OrderPlaced`, Inventory Service reacts and emits `InventoryReserved`, Payment Service reacts, etc. Advantages: loose coupling. Disadvantages: hard to understand the overall flow; debugging is difficult.

**Orchestration** — A central "Saga Orchestrator" service drives the flow by sending commands to each service and handling responses. Advantages: flow is explicit and centralized; easier to debug. Disadvantages: creates coupling to the orchestrator.

Rule of thumb: Choreography for simple 2-3 step flows. Orchestration for complex multi-step business processes where you need explicit control and audit trail.
