# Spring Boot — Complete Guide
### Auto-Configuration · Starters · Actuator · Profiles · Java 17–21

---

## TABLE OF CONTENTS

- [1. What is Spring Boot?](#1-what-is-spring-boot)
- [2. Spring vs Spring Boot vs Spring MVC](#2-spring-vs-spring-boot-vs-spring-mvc)
- [3. Project Setup & Starters](#3-project-setup--starters)
- [4. Auto-Configuration Internals](#4-auto-configuration-internals)
- [5. Application Properties & Profiles](#5-application-properties--profiles)
- [6. Dependency Injection in Spring Boot](#6-dependency-injection-in-spring-boot)
- [7. Spring Boot MVC — Controllers](#7-spring-boot-mvc--controllers)
- [8. Spring Boot Data — Repositories](#8-spring-boot-data--repositories)
- [9. Spring Boot Actuator](#9-spring-boot-actuator)
- [10. Exception Handling in Spring Boot](#10-exception-handling-in-spring-boot)
- [11. Validation](#11-validation)
- [12. Common Mistakes](#12-common-mistakes)
- [13. Version Evolution](#13-version-evolution)
- [14. Best Practices](#14-best-practices)
- [15. Interview Q&A](#15-interview-qa)

---

## 1. What is Spring Boot?

### 📖 Definition

Spring Boot is an opinionated framework built on top of the Spring Framework that provides:
- **Auto-configuration** — automatically configures beans based on classpath and properties
- **Starter dependencies** — curated dependency bundles (`spring-boot-starter-web`, etc.)
- **Embedded servers** — Tomcat, Jetty, or Undertow baked in — no WAR deployment needed
- **Production-ready features** — health checks, metrics, externalized configuration

### 💡 Why It Exists

Spring Framework (pre-Boot) required extensive XML or Java configuration — hundreds of lines just to set up a web app. Spring Boot answers: *"If you have Hibernate on the classpath and a `DataSource`, you probably want a JPA setup."*

### 🌍 Real-World Analogy

Spring Framework is a fully-equipped kitchen with every tool available — but you must find and set up each tool yourself. Spring Boot is a catering service that pre-arranges the most common setup for you. You walk in and the stove is on, the knives are laid out, and common ingredients are already prepped. You still have full control to rearrange everything.

### 🔍 Deep Explanation

```
Spring Boot Boot Sequence:
  1. @SpringBootApplication triggers three annotations:
     @Configuration     — this class defines beans
     @EnableAutoConfiguration — trigger auto-config processing
     @ComponentScan     — scan current package + sub-packages for @Component
  2. SpringApplication.run() creates ApplicationContext
  3. Auto-configuration classes (from META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports)
     are evaluated — each uses @ConditionalOnClass, @ConditionalOnMissingBean, etc.
  4. Your @Bean definitions override auto-configured beans (missing bean condition fails)
  5. Embedded server starts, DispatcherServlet registered
  6. Application ready
```

---

## 2. Spring vs Spring Boot vs Spring MVC

### 📖 Comparison

| | Spring Framework | Spring MVC | Spring Boot |
|--|-----------------|------------|-------------|
| **What** | Core IoC/DI container | Web MVC layer on top of Spring | Opinionated Spring wrapper |
| **Config** | XML / @Configuration | @EnableWebMvc, ViewResolver beans | Auto-configured |
| **Server** | External (WAR to Tomcat) | External | Embedded |
| **Start time** | Slow (manual setup) | Moderate | Fast |
| **Dependency mgmt** | Manual version alignment | Manual | Bill-of-Materials (BOM) via parent POM |

---

## 3. Project Setup & Starters

### 📖 Definition

**Starters** are dependency descriptors that pull in everything needed for a feature. Each starter is a POM with curated, version-compatible dependencies.

### 💡 Core Starters

```xml
<!-- pom.xml — Spring Boot parent BOM manages all versions -->
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.3.0</version>
</parent>

<dependencies>
    <!-- Web: Tomcat + Spring MVC + Jackson -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- JPA: Hibernate + Spring Data JPA + HikariCP -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- Security: Spring Security auto-config -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>

    <!-- Validation: Hibernate Validator (Bean Validation 3.0) -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>

    <!-- Actuator: /actuator/health, /actuator/metrics, etc. -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>

    <!-- Test: JUnit 5 + Mockito + MockMvc + Testcontainers support -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>

    <!-- H2 in-memory DB for dev/test -->
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

### 💻 Minimal Application

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication   // = @Configuration + @EnableAutoConfiguration + @ComponentScan
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
        // Starts embedded Tomcat on port 8080 by default
    }
}
```

---

## 4. Auto-Configuration Internals

### 📖 Definition

Auto-configuration uses `@Conditional` annotations to register beans only when certain conditions are met.

### 🔍 How It Works

```java
// Example: Spring Boot's DataSourceAutoConfiguration (simplified)
@AutoConfiguration
@ConditionalOnClass({ DataSource.class, EmbeddedDatabaseType.class })
@ConditionalOnMissingBean(type = "io.r2dbc.spi.ConnectionFactory")
@EnableConfigurationProperties(DataSourceProperties.class)
public class DataSourceAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean  // Only if YOU haven't defined a DataSource bean
    public DataSource dataSource(DataSourceProperties properties) {
        return properties.initializeDataSourceBuilder().build();
    }
}
```

**Key Conditionals:**

| Annotation | When it activates |
|-----------|-------------------|
| `@ConditionalOnClass` | Class is on classpath |
| `@ConditionalOnMissingBean` | No bean of that type already defined |
| `@ConditionalOnProperty` | Property has specific value |
| `@ConditionalOnWebApplication` | Running as web application |
| `@ConditionalOnExpression` | SpEL expression is true |

### 🔍 Override Auto-Config

```java
// To override auto-configured DataSource, just define your own:
@Configuration
public class DatabaseConfig {
    @Bean  // ConditionalOnMissingBean sees this → auto-config bean skipped
    public DataSource dataSource() {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl("jdbc:postgresql://localhost:5432/mydb");
        ds.setMaximumPoolSize(20);
        return ds;
    }
}
```

### 🔍 Exclude Auto-Configuration

```java
@SpringBootApplication(exclude = {
    DataSourceAutoConfiguration.class,
    SecurityAutoConfiguration.class
})
public class App { ... }
```

---

## 5. Application Properties & Profiles

### 📖 Definition

Spring Boot externalizes configuration through `application.properties` or `application.yml`, with **profiles** for environment-specific overrides.

### 💻 Properties File

```yaml
# application.yml (preferred for structured config)
spring:
  application:
    name: order-service

  datasource:
    url: jdbc:postgresql://localhost:5432/orders
    username: ${DB_USER}         # environment variable injection
    password: ${DB_PASS}
    hikari:
      maximum-pool-size: 10
      connection-timeout: 30000

  jpa:
    hibernate:
      ddl-auto: validate          # never use create/create-drop in production
    show-sql: false
    properties:
      hibernate:
        format_sql: true

  jackson:
    default-property-inclusion: non_null
    serialization:
      write-dates-as-timestamps: false

server:
  port: 8080
  servlet:
    context-path: /api

logging:
  level:
    com.example: DEBUG
    org.hibernate.SQL: WARN

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: when-authorized
```

### 📖 Profiles

```yaml
# application-dev.yml  (activated with spring.profiles.active=dev)
spring:
  datasource:
    url: jdbc:h2:mem:testdb
  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true
logging:
  level:
    com.example: DEBUG

---
# application-prod.yml
spring:
  datasource:
    url: jdbc:postgresql://prod-db:5432/orders
  jpa:
    hibernate:
      ddl-auto: validate
logging:
  level:
    com.example: WARN
```

```java
// Activate programmatically
SpringApplication app = new SpringApplication(App.class);
app.setAdditionalProfiles("dev");
app.run(args);

// Or via environment variable:
// SPRING_PROFILES_ACTIVE=prod

// Conditional beans per profile
@Bean
@Profile("dev")
public DataInitializer devDataInitializer() { return new DataInitializer(); }

@Bean
@Profile("prod")
public DataInitializer prodDataInitializer() { return new ProdDataInitializer(); }
```

### 📖 @ConfigurationProperties — Typed Configuration

```java
@ConfigurationProperties(prefix = "app.payment")
@Validated
public record PaymentConfig(
    @NotBlank String apiKey,
    @NotBlank String baseUrl,
    @Min(1) @Max(60) int timeoutSeconds,
    boolean sandboxMode
) {}

// In application.yml:
// app:
//   payment:
//     api-key: ${PAYMENT_API_KEY}
//     base-url: https://payment.example.com
//     timeout-seconds: 30
//     sandbox-mode: false

// Enable in @SpringBootApplication class or separate @Configuration:
@EnableConfigurationProperties(PaymentConfig.class)
```

---

## 6. Dependency Injection in Spring Boot

### 📖 Definition

Spring Boot's IoC container manages beans — objects whose lifecycle and dependencies are controlled by the framework.

### 🔍 Stereotypes

```java
@Component      // Generic Spring-managed bean
@Service        // Business service layer (semantic alias for @Component)
@Repository     // Data access layer — also translates DB exceptions to Spring exceptions
@Controller     // Web MVC controller
@RestController // @Controller + @ResponseBody
@Configuration  // Bean factory class
```

### ✅ Good Code — Constructor Injection (Preferred)

```java
@Service
public class OrderService {

    private final OrderRepository  orderRepo;
    private final PaymentService   paymentService;
    private final NotificationPort notifications;

    // Constructor injection: dependencies explicit, final, testable
    // Spring auto-detects single constructor — no @Autowired needed
    public OrderService(OrderRepository orderRepo,
                        PaymentService paymentService,
                        NotificationPort notifications) {
        this.orderRepo     = orderRepo;
        this.paymentService = paymentService;
        this.notifications  = notifications;
    }

    @Transactional
    public Order placeOrder(CreateOrderRequest request) {
        Order order = Order.create(request.customerId(), request.items());
        orderRepo.save(order);
        paymentService.charge(order);
        notifications.sendConfirmation(order);
        return order;
    }
}
```

### ❌ Bad Code — Field Injection

```java
@Service
public class OrderService {
    @Autowired private OrderRepository orderRepo;      // Cannot be final
    @Autowired private PaymentService  paymentService; // Hard to unit test
    // No way to construct this class without Spring container
    // Can have null fields if Spring wiring fails — NPE at runtime, not startup
}
```

### 🔍 Bean Scopes

```java
@Component
@Scope("singleton")   // default — one instance per ApplicationContext
public class SingletonService { }

@Component
@Scope("prototype")   // new instance every time injected
public class PrototypeService { }

@Component
@Scope("request")     // one instance per HTTP request (web apps)
public class RequestScopedService { }

@Component
@Scope("session")     // one instance per HTTP session
public class SessionScopedService { }
```

### 🔍 @Qualifier & @Primary

```java
interface PaymentGateway { String charge(double amount); }

@Component("stripe")
public class StripeGateway implements PaymentGateway { ... }

@Component("paypal")
@Primary  // default when no qualifier specified
public class PayPalGateway implements PaymentGateway { ... }

@Service
public class CheckoutService {
    private final PaymentGateway gateway;

    // Uses @Primary (PayPal) by default
    public CheckoutService(PaymentGateway gateway) { this.gateway = gateway; }
}

@Service
public class SubscriptionService {
    private final PaymentGateway gateway;

    @Autowired
    public SubscriptionService(@Qualifier("stripe") PaymentGateway gateway) {
        this.gateway = gateway;
    }
}
```

---

## 7. Spring Boot MVC — Controllers

### 📖 Definition

Spring MVC's `DispatcherServlet` routes HTTP requests to handler methods annotated with `@RequestMapping` and its shortcuts.

### 💻 Complete REST Controller

```java
import org.springframework.http.*;
import org.springframework.web.bind.annotation.*;
import jakarta.validation.Valid;
import java.net.URI;
import java.util.List;

@RestController
@RequestMapping("/api/v1/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    // GET /api/v1/orders?status=PENDING&page=0&size=20
    @GetMapping
    public ResponseEntity<Page<OrderDto>> getOrders(
            @RequestParam(required = false) String status,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size) {
        return ResponseEntity.ok(orderService.findAll(status, page, size));
    }

    // GET /api/v1/orders/{id}
    @GetMapping("/{id}")
    public ResponseEntity<OrderDto> getOrder(@PathVariable String id) {
        return orderService.findById(id)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }

    // POST /api/v1/orders
    @PostMapping
    public ResponseEntity<OrderDto> createOrder(
            @Valid @RequestBody CreateOrderRequest request) {
        OrderDto created = orderService.create(request);
        URI location = URI.create("/api/v1/orders/" + created.id());
        return ResponseEntity.created(location).body(created);
    }

    // PUT /api/v1/orders/{id}
    @PutMapping("/{id}")
    public ResponseEntity<OrderDto> updateOrder(
            @PathVariable String id,
            @Valid @RequestBody UpdateOrderRequest request) {
        return orderService.update(id, request)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }

    // PATCH /api/v1/orders/{id}/cancel
    @PatchMapping("/{id}/cancel")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void cancelOrder(@PathVariable String id) {
        orderService.cancel(id);
    }

    // DELETE /api/v1/orders/{id}
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteOrder(@PathVariable String id) {
        if (orderService.delete(id)) return ResponseEntity.noContent().build();
        return ResponseEntity.notFound().build();
    }
}
```

---

## 8. Spring Boot Data — Repositories

### 📖 Spring Data JPA Repository Hierarchy

```
Repository<T, ID>                 (marker)
  └── CrudRepository<T, ID>       (save, findById, findAll, delete, count)
        └── PagingAndSortingRepository<T, ID>  (findAll(Sort), findAll(Pageable))
              └── JpaRepository<T, ID>         (flush, saveAndFlush, deleteInBatch)
```

### 💻 Entity + Repository

```java
import jakarta.persistence.*;
import java.time.*;

@Entity
@Table(name = "orders",
       indexes = @Index(name = "idx_customer_status", columnList = "customer_id, status"))
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private String id;

    @Column(name = "customer_id", nullable = false)
    private String customerId;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private OrderStatus status;

    @Column(name = "total_cents", nullable = false)
    private long totalCents;

    @CreationTimestamp
    @Column(name = "created_at", updatable = false)
    private Instant createdAt;

    @UpdateTimestamp
    @Column(name = "updated_at")
    private Instant updatedAt;

    @Version  // optimistic locking
    private long version;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY)
    private List<OrderItem> items = new ArrayList<>();

    // constructors, getters, setters
}

// Repository
public interface OrderRepository extends JpaRepository<Order, String> {

    // Derived query — Spring Data generates SQL from method name
    List<Order> findByCustomerIdAndStatus(String customerId, OrderStatus status);

    // Custom JPQL
    @Query("SELECT o FROM Order o WHERE o.customerId = :customerId ORDER BY o.createdAt DESC")
    Page<Order> findByCustomer(@Param("customerId") String customerId, Pageable pageable);

    // Native SQL
    @Query(value = "SELECT * FROM orders WHERE total_cents > :minCents", nativeQuery = true)
    List<Order> findHighValueOrders(@Param("minCents") long minCents);

    // Modifying query (UPDATE/DELETE)
    @Modifying
    @Query("UPDATE Order o SET o.status = :status WHERE o.id = :id")
    int updateStatus(@Param("id") String id, @Param("status") OrderStatus status);

    // Exists check
    boolean existsByCustomerIdAndStatus(String customerId, OrderStatus status);

    // Count
    long countByStatus(OrderStatus status);

    // Projection — fetch only needed fields
    @Query("SELECT o.id as id, o.status as status, o.totalCents as totalCents FROM Order o WHERE o.customerId = :id")
    List<OrderSummary> findSummariesByCustomer(@Param("id") String customerId);
}

// Projection interface
interface OrderSummary {
    String getId();
    OrderStatus getStatus();
    long getTotalCents();
}
```

---

## 9. Spring Boot Actuator

### 📖 Definition

Actuator adds production-ready endpoints to monitor and manage a Spring Boot application.

### 💻 Key Endpoints

```yaml
# Expose all endpoints (restrict in production!)
management:
  endpoints:
    web:
      exposure:
        include: "*"
  endpoint:
    health:
      show-details: always    # always / when-authorized / never
    shutdown:
      enabled: false          # NEVER enable in prod without auth
```

| Endpoint | URL | Description |
|----------|-----|-------------|
| Health | `/actuator/health` | App + dependency health |
| Info | `/actuator/info` | App version, build info |
| Metrics | `/actuator/metrics` | JVM, HTTP, custom metrics |
| Prometheus | `/actuator/prometheus` | Metrics in Prometheus format |
| Env | `/actuator/env` | All properties (mask sensitive) |
| Loggers | `/actuator/loggers` | View/change log levels at runtime |
| Httptrace | `/actuator/httptrace` | Last 100 HTTP requests |
| Beans | `/actuator/beans` | All registered beans |
| Mappings | `/actuator/mappings` | All @RequestMapping |
| ThreadDump | `/actuator/threaddump` | All thread stacks |
| HeapDump | `/actuator/heapdump` | Download heap dump |

### 💻 Custom Health Indicator

```java
@Component
public class PaymentGatewayHealthIndicator implements HealthIndicator {

    private final PaymentGatewayClient client;

    public PaymentGatewayHealthIndicator(PaymentGatewayClient client) {
        this.client = client;
    }

    @Override
    public Health health() {
        try {
            boolean reachable = client.ping();
            if (reachable) {
                return Health.up()
                    .withDetail("gateway", "payment-api.example.com")
                    .withDetail("latencyMs", client.getLastLatency())
                    .build();
            }
            return Health.down().withDetail("reason", "Payment gateway not responding").build();
        } catch (Exception e) {
            return Health.down(e).build();
        }
    }
}
```

### 💻 Custom Metrics with Micrometer

```java
@Service
public class OrderService {

    private final Counter orderCounter;
    private final Timer   orderTimer;
    private final Gauge   pendingOrdersGauge;

    public OrderService(MeterRegistry registry, OrderRepository repo) {
        this.orderCounter = Counter.builder("orders.created")
            .description("Total orders created")
            .tag("service", "order-service")
            .register(registry);

        this.orderTimer = Timer.builder("orders.processing.time")
            .description("Order processing duration")
            .register(registry);

        // Gauge reads live value
        Gauge.builder("orders.pending.count", repo, r -> r.countByStatus(OrderStatus.PENDING))
            .description("Current pending orders")
            .register(registry);
    }

    public Order createOrder(CreateOrderRequest req) {
        return orderTimer.record(() -> {
            Order order = doCreateOrder(req);
            orderCounter.increment();
            return order;
        });
    }
}
```

---

## 10. Exception Handling in Spring Boot

### 📖 Global Exception Handler

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    record ErrorResponse(String errorCode, String message, int status,
                         Instant timestamp, List<String> details) {}

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(ResourceNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(new ErrorResponse("NOT_FOUND", ex.getMessage(), 404,
                Instant.now(), List.of()));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException ex) {
        List<String> errors = ex.getBindingResult()
            .getFieldErrors().stream()
            .map(fe -> fe.getField() + ": " + fe.getDefaultMessage())
            .toList();

        return ResponseEntity.badRequest()
            .body(new ErrorResponse("VALIDATION_FAILED", "Request validation failed",
                400, Instant.now(), errors));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGeneral(Exception ex, HttpServletRequest req) {
        log.error("Unhandled exception on {}", req.getRequestURI(), ex);
        return ResponseEntity.internalServerError()
            .body(new ErrorResponse("INTERNAL_ERROR", "An unexpected error occurred",
                500, Instant.now(), List.of()));
    }
}
```

---

## 11. Validation

### 💻 Request DTO Validation

```java
public record CreateOrderRequest(
    @NotBlank(message = "Customer ID is required")
    String customerId,

    @NotEmpty(message = "At least one item required")
    @Size(max = 50, message = "Maximum 50 items per order")
    List<@Valid OrderItemRequest> items,

    @Valid
    ShippingAddressRequest shippingAddress
) {}

public record OrderItemRequest(
    @NotBlank String productId,
    @Min(value = 1, message = "Quantity must be at least 1")
    @Max(value = 999, message = "Quantity cannot exceed 999")
    int quantity
) {}

// Custom validator
@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = ValidCurrencyValidator.class)
public @interface ValidCurrency {
    String message() default "Invalid currency code";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class ValidCurrencyValidator implements ConstraintValidator<ValidCurrency, String> {
    private static final Set<String> VALID = Set.of("USD", "EUR", "GBP", "INR");

    @Override
    public boolean isValid(String value, ConstraintValidatorContext ctx) {
        return value != null && VALID.contains(value.toUpperCase());
    }
}
```

---

## 12. Common Mistakes

| Mistake | Impact | Fix |
|---------|--------|-----|
| Field injection (`@Autowired`) | Untestable, nullable fields | Constructor injection |
| `spring.jpa.hibernate.ddl-auto=create` in prod | Drops tables on restart! | Use `validate` in prod |
| Returning entities directly from controllers | Exposes internals, circular serialization | Use DTOs / projections |
| No `@Transactional` on write operations | Partial updates committed | Add `@Transactional` on service methods |
| Loading all data without pagination | OutOfMemoryError | Always use `Pageable` |
| N+1 query problem | 1000 users → 1001 queries | Use `@EntityGraph` or JOIN FETCH |
| `@SpringBootTest` for every test | Slow test suite | Use `@WebMvcTest`, `@DataJpaTest` for slice tests |
| Hardcoding secrets in properties | Security breach | Use environment variables / Vault |
| Not setting `server.shutdown=graceful` | In-flight requests killed on deploy | Add graceful shutdown config |

---

## 13. Version Evolution

| Version | Key Feature |
|---------|-------------|
| Spring Boot 1.x | First release, basic auto-config, embedded Tomcat |
| Spring Boot 2.0 | Spring 5, reactive (WebFlux), Micrometer metrics, Java 8+ required |
| Spring Boot 2.3 | Graceful shutdown, Docker layers, Kubernetes probes |
| Spring Boot 2.7 | Auto-configuration import file changed to `.imports` |
| Spring Boot 3.0 | Jakarta EE 9 (`javax` → `jakarta`), Java 17 baseline, native image (GraalVM) |
| Spring Boot 3.1 | Testcontainers first-class support, Docker Compose integration |
| Spring Boot 3.2 | Virtual threads (Project Loom) support, RestClient (replaces RestTemplate) |
| Spring Boot 3.3 | CDS (Class Data Sharing) for faster startup, improved observability |

---

## 14. Best Practices

1. Always use **constructor injection** — final fields, easy to test.
2. Use **`@ConfigurationProperties`** for typed, validated configuration.
3. **Never expose JPA entities** through REST — use DTOs.
4. Always **paginate** collection endpoints — `Pageable` parameter.
5. Set `spring.jpa.open-in-view=false` — avoids lazy-loading in view layer.
6. Use **`@Transactional(readOnly = true)`** on read methods — performance hint to Hibernate.
7. Define `spring.application.name` — used in logs, distributed tracing, service discovery.
8. Use **profiles** for environment-specific config — never branch on env in code.
9. Expose only needed Actuator endpoints — secure `/actuator` behind authentication.
10. Write **slice tests** (`@WebMvcTest`, `@DataJpaTest`) — fast and focused.

---

## 15. Interview Q&A

**Q: What is the difference between `@Component`, `@Service`, `@Repository`, and `@Controller`?**  
A: All four are specializations of `@Component` — they are all detected by component scan. The differences are semantic and enable additional framework features: `@Repository` enables persistence exception translation (JPA exceptions → Spring DataAccessException). `@Controller` marks it as a web handler for `DispatcherServlet`. `@Service` is purely semantic — no additional behavior. Use the right stereotype to communicate intent.

**Q: How does Spring Boot auto-configuration work?**  
A: Spring Boot reads `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` from all JARs on the classpath. Each listed class is a `@Configuration` class guarded by `@Conditional` annotations. If all conditions pass (e.g., class is on classpath AND no user-defined bean of that type), the auto-configured beans are registered. Your own `@Bean` definitions take precedence via `@ConditionalOnMissingBean`.

**Q: What is the difference between `@SpringBootTest` and `@WebMvcTest`?**  
A: `@SpringBootTest` starts the full application context — slow, used for integration tests. `@WebMvcTest` starts only the web layer (controllers, filters, `MockMvc`) — fast, used for testing controller logic in isolation. You mock service dependencies with `@MockBean`. Similarly, `@DataJpaTest` starts only the JPA slice with an in-memory DB.

**Q: How do you prevent the N+1 problem in Spring Data JPA?**  
A: (1) Use `@EntityGraph` on repository methods to JOIN FETCH associated entities. (2) Use JPQL with `JOIN FETCH`. (3) Use projections/DTOs instead of loading full entities. (4) Enable Hibernate's `@BatchSize` for lazy collections. (5) Use `spring.jpa.properties.hibernate.default_batch_fetch_size=50` as a global setting.

**Q: What is `@Transactional` and where should it be applied?**  
A: `@Transactional` marks a method to run within a database transaction — begin on entry, commit on exit, rollback on unchecked exception. Apply it at the **service layer**, not controller or repository. Annotate read methods with `@Transactional(readOnly = true)` to tell Hibernate to skip dirty checking. Never annotate `private` methods — Spring's proxy won't intercept them.
