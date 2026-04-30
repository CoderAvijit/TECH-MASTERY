# Spring Cloud — Complete Guide

## Table of Contents
1. [What is Spring Cloud](#1-what-is-spring-cloud)
2. [Spring Cloud Config](#2-spring-cloud-config)
3. [Service Discovery — Eureka](#3-service-discovery--eureka)
4. [Load Balancing — Spring Cloud LoadBalancer](#4-load-balancing--spring-cloud-loadbalancer)
5. [Circuit Breaker — Resilience4j](#5-circuit-breaker--resilience4j)
6. [API Gateway — Spring Cloud Gateway](#6-api-gateway--spring-cloud-gateway)
7. [Spring Cloud OpenFeign](#7-spring-cloud-openfeign)
8. [Distributed Tracing](#8-distributed-tracing)
9. [Spring Cloud Bus](#9-spring-cloud-bus)
10. [Common Mistakes](#10-common-mistakes)
11. [Version Evolution](#11-version-evolution)
12. [Best Practices](#12-best-practices)
13. [Interview Q&A](#13-interview-qa)

---

## 1. What is Spring Cloud

### 📖 Definition
Spring Cloud is a collection of tools and frameworks that address common distributed systems concerns: configuration management, service discovery, load balancing, circuit breaking, API gateway, distributed tracing, and more. It integrates these concerns with Spring Boot's auto-configuration model.

### 💡 Why it exists
Building microservices requires solving many common infrastructure problems. Instead of each team solving these from scratch, Spring Cloud provides opinionated, Spring-native solutions. It wraps battle-tested tools (Consul, Vault, Resilience4j, Zipkin) behind consistent Spring abstractions.

### 🌍 Real-world analogy
Spring Cloud is like a city's municipal services. Individual businesses (microservices) don't build their own water pipes, roads, and electricity grids — they use shared city infrastructure. Spring Cloud provides the "infrastructure services" that all microservices can use without building them.

### 🔍 Deep explanation

**Spring Cloud modules:**
```
spring-cloud-config          — Centralized configuration management
spring-cloud-netflix-eureka  — Service discovery (Netflix OSS)
spring-cloud-loadbalancer    — Client-side load balancing
spring-cloud-gateway         — API Gateway
spring-cloud-openfeign       — Declarative HTTP client
spring-cloud-circuitbreaker  — Circuit breaker abstraction (wraps Resilience4j)
spring-cloud-sleuth          — Distributed tracing (deprecated → Micrometer Tracing)
spring-cloud-bus             — Distributed messaging for config refresh
spring-cloud-vault           — HashiCorp Vault integration
spring-cloud-consul          — Consul service discovery/config
spring-cloud-kubernetes      — Kubernetes native service discovery/config
```

**Release train → version mapping:**
```
Spring Boot 3.x uses Spring Cloud 2023.x (Leyton)
Spring Boot 2.7.x uses Spring Cloud 2021.x (Jubilee)
Spring Boot 2.6.x uses Spring Cloud 2021.x
```

---

## 2. Spring Cloud Config

### 📖 Definition
Spring Cloud Config provides centralized, externalized configuration for distributed systems. Configuration is stored in a Git repo (or Vault, filesystem) and served to services at startup and runtime.

### 💡 Why it exists
Without centralized config, every microservice has its own `application.yml` — updating a database URL or feature flag requires deploying all services. Config Server externalizes configuration: change once, all services pick it up (with Spring Cloud Bus for live refresh).

### 🔍 Deep explanation

**Architecture:**
```
Git Repository
├── application.yml         (shared by all services)
├── order-service.yml       (order-service specific)
├── order-service-prod.yml  (order-service in prod profile)
├── product-service.yml
└── product-service-prod.yml

Config Server (port 8888)
  ↑ pulls from Git
  ↓ serves to

Microservices (bootstrap on startup):
  Order Service    → GET http://config-server:8888/order-service/prod
  Product Service  → GET http://config-server:8888/product-service/prod
```

**Config Server setup:**
```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-config-server</artifactId>
</dependency>
```

```java
@SpringBootApplication
@EnableConfigServer
public class ConfigServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(ConfigServerApplication.class, args);
    }
}
```

```yaml
# application.yml (Config Server)
server:
  port: 8888

spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/myorg/config-repo
          default-label: main
          search-paths: '{application}'  # look in subdirectory matching app name
          clone-on-start: true  # fail fast if git unreachable
          
          # For private repos:
          username: ${GIT_USERNAME}
          password: ${GIT_PASSWORD}
          
        # Health check — verify git connectivity
        health:
          repositories:
            check: enabled: true

# Encryption for sensitive values
encrypt:
  key: ${CONFIG_ENCRYPTION_KEY}  # symmetric key
  # or use asymmetric:
  # key-store.location: classpath:server.jks
```

**Config Client setup:**
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-config</artifactId>
</dependency>
```

```yaml
# application.yml (each microservice)
spring:
  application:
    name: order-service  # ← determines which config file is fetched
  config:
    import: "configserver:http://config-server:8888"
  cloud:
    config:
      fail-fast: true  # fail startup if Config Server unreachable
      retry:
        max-attempts: 6
        initial-interval: 1000ms
        max-interval: 2000ms
      
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:dev}
```

**Encrypted secrets in config:**
```bash
# Encrypt a value:
curl http://config-server:8888/encrypt -d 'mysecretpassword'
# Returns: AQC5L... (encrypted value)

# In config Git repo (order-service.yml):
datasource:
  password: '{cipher}AQC5L...'  # Config Server decrypts before serving
```

**Live config refresh with `@RefreshScope`:**
```java
@RestController
@RefreshScope  // bean recreated when /actuator/refresh is called
@RequiredArgsConstructor
public class FeatureFlagController {
    
    @Value("${features.new-checkout-flow:false}")
    private boolean newCheckoutFlowEnabled;
    
    @GetMapping("/checkout")
    public ResponseEntity<Void> checkout() {
        if (newCheckoutFlowEnabled) {
            return redirectToNewFlow();
        }
        return handleOldFlow();
    }
}

// Trigger refresh on all instances via Spring Cloud Bus:
// POST http://any-service/actuator/busrefresh
// → Config Server notifies all services via message broker
// → Each service calls /actuator/refresh internally
```

---

## 3. Service Discovery — Eureka

### 📖 Definition
Eureka is Netflix's service registry — a REST-based server where microservices register themselves and discover other services by name instead of hardcoded URLs.

### 🔍 Deep explanation

**Eureka Server:**
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>
```

```java
@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
```

```yaml
server:
  port: 8761

eureka:
  client:
    register-with-eureka: false  # server doesn't register itself
    fetch-registry: false
  server:
    enable-self-preservation: true  # don't evict healthy clients during network partition
    eviction-interval-timer-in-ms: 60000
```

**Eureka Client:**
```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

```yaml
spring:
  application:
    name: order-service

eureka:
  client:
    serviceUrl:
      defaultZone: http://eureka-server:8761/eureka/
    register-with-eureka: true
    fetch-registry: true
    registry-fetch-interval-seconds: 30  # how often to update local registry cache
    
  instance:
    prefer-ip-address: true  # register with IP, not hostname
    lease-renewal-interval-in-seconds: 30  # heartbeat interval
    lease-expiration-duration-in-seconds: 90  # evict if no heartbeat for 90s
    
    # Custom metadata
    metadata-map:
      version: "2.1.0"
      zone: "us-east-1a"
    
    # Health check URL
    health-check-url-path: /actuator/health
    status-page-url-path: /actuator/info
```

**Programmatic service lookup:**
```java
@Service
@RequiredArgsConstructor
public class ServiceDiscoveryHelper {
    
    private final DiscoveryClient discoveryClient;
    
    public List<ServiceInstance> getProductServiceInstances() {
        return discoveryClient.getInstances("product-service");
    }
    
    public String getRandomProductServiceUrl() {
        List<ServiceInstance> instances = discoveryClient.getInstances("product-service");
        if (instances.isEmpty()) throw new ServiceUnavailableException("product-service");
        
        ServiceInstance instance = instances.get(ThreadLocalRandom.current().nextInt(instances.size()));
        return instance.getUri().toString();
    }
}
```

**Kubernetes alternative — no Eureka needed:**
```yaml
# With spring-cloud-kubernetes, uses K8s Service DNS:
# http://product-service.default.svc.cluster.local:8080
spring:
  cloud:
    kubernetes:
      discovery:
        enabled: true
      config:
        enabled: true  # reads ConfigMaps/Secrets instead of Config Server
```

---

## 4. Load Balancing — Spring Cloud LoadBalancer

### 📖 Definition
Spring Cloud LoadBalancer performs client-side load balancing — the calling service chooses which instance to call from a list obtained from the service registry.

### 🔍 Deep explanation

```java
@Configuration
public class LoadBalancerConfig {
    
    // Default: round-robin
    // Override with random:
    @Bean
    ReactorLoadBalancer<ServiceInstance> randomLoadBalancer(
        Environment env,
        LoadBalancerClientFactory loadBalancerClientFactory
    ) {
        String name = env.getProperty(LoadBalancerClientFactory.PROPERTY_NAME);
        return new RandomLoadBalancer(
            loadBalancerClientFactory.getLazyProvider(name, ServiceInstanceListSupplier.class),
            name
        );
    }
}

// @LoadBalanced RestClient — resolves service name via LoadBalancer
@Bean
@LoadBalanced
RestClient.Builder loadBalancedRestClientBuilder() {
    return RestClient.builder();
}

@Service
public class ProductServiceClient {
    
    private final RestClient restClient;
    
    public ProductServiceClient(@LoadBalanced RestClient.Builder builder) {
        this.restClient = builder
            .baseUrl("http://product-service")  // resolved via Eureka → actual host:port
            .build();
    }
    
    public ProductDetails getProduct(UUID productId) {
        return restClient.get()
            .uri("/api/v1/products/{id}", productId)
            .retrieve()
            .body(ProductDetails.class);
    }
}
```

**Zone-affinity (prefer instances in same availability zone):**
```yaml
spring:
  cloud:
    loadbalancer:
      zone: us-east-1a  # prefer calling services in same zone (lower latency)
      retry:
        enabled: true
        max-retries-on-same-service-instance: 1
        max-retries-on-next-service-instance: 2
```

---

## 5. Circuit Breaker — Resilience4j

### 💻 Complete working code

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
</dependency>
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      product-service:
        # Sliding window: last 10 calls
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 10
        minimumNumberOfCalls: 5  # need 5 calls before calculating failure rate
        failureRateThreshold: 50  # open if 50% fail
        slowCallRateThreshold: 80  # also open if 80% slow
        slowCallDurationThreshold: 3000ms
        
        # State transitions
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 3
        automaticTransitionFromOpenToHalfOpenEnabled: true
        
        # What counts as failure
        recordExceptions:
          - java.io.IOException
          - java.util.concurrent.TimeoutException
          - org.springframework.web.client.ResourceAccessException
        ignoreExceptions:
          - com.example.ProductNotFoundException  # 404 = not a circuit failure
          
  retry:
    instances:
      product-service:
        maxAttempts: 3
        waitDuration: 500ms
        enableExponentialBackoff: true
        exponentialBackoffMultiplier: 2
        
  timelimiter:
    instances:
      product-service:
        timeoutDuration: 3s
```

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class ProductServiceClient {
    
    private final RestClient restClient;
    private final ProductCacheService cacheService;
    
    @CircuitBreaker(name = "product-service", fallbackMethod = "getProductFallback")
    @Retry(name = "product-service")
    @TimeLimiter(name = "product-service")
    public CompletableFuture<ProductDetails> getProduct(UUID productId) {
        return CompletableFuture.supplyAsync(() ->
            restClient.get()
                .uri("/api/v1/products/{id}", productId)
                .retrieve()
                .body(ProductDetails.class)
        );
    }
    
    public CompletableFuture<ProductDetails> getProductFallback(UUID productId, Throwable ex) {
        log.warn("Circuit breaker fallback for product {}: {}", productId, ex.getMessage());
        
        // Check local cache
        return cacheService.get(productId)
            .map(CompletableFuture::completedFuture)
            .orElse(CompletableFuture.completedFuture(ProductDetails.placeholder(productId)));
    }
    
    // Register event listeners for monitoring
    @EventListener
    public void onStateTransition(CircuitBreakerOnStateTransitionEvent event) {
        log.warn("Circuit breaker '{}' transitioned from {} to {}",
            event.getCircuitBreakerName(),
            event.getStateTransition().getFromState(),
            event.getStateTransition().getToState());
        
        if (event.getStateTransition().getToState() == CircuitBreaker.State.OPEN) {
            alertingService.sendAlert("Circuit breaker opened for: " + event.getCircuitBreakerName());
        }
    }
}
```

---

## 6. API Gateway — Spring Cloud Gateway

### 📖 Definition
Spring Cloud Gateway is an API Gateway built on Spring WebFlux (reactive). It handles cross-cutting concerns: routing, authentication, rate limiting, SSL termination, request/response transformation.

### 💻 Complete working code

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway</artifactId>
</dependency>
```

```yaml
spring:
  cloud:
    gateway:
      routes:
        # Order Service route
        - id: order-service
          uri: lb://order-service  # lb:// = load-balanced (uses Eureka)
          predicates:
            - Path=/api/v1/orders/**
            - Method=GET,POST,PUT,DELETE,PATCH
          filters:
            - StripPrefix=0
            - name: CircuitBreaker
              args:
                name: order-service
                fallbackUri: forward:/fallback/order-service
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 100
                redis-rate-limiter.burstCapacity: 200
                key-resolver: "#{@userKeyResolver}"
                
        # Product Service — public read access
        - id: product-service-public
          uri: lb://product-service
          predicates:
            - Path=/api/v1/products/**
            - Method=GET
          filters:
            - AddRequestHeader=X-Public-Request, true
            - name: AddRequestHeader
              args:
                name: X-Gateway-Version
                value: "2.0"
                
        # WebSocket support
        - id: notification-service-ws
          uri: lb:ws://notification-service
          predicates:
            - Path=/ws/**
            
      # Global filters applied to all routes
      default-filters:
        - name: Retry
          args:
            retries: 3
            statuses: BAD_GATEWAY,SERVICE_UNAVAILABLE
            methods: GET
        - AddResponseHeader=X-Gateway, "spring-cloud-gateway"
        - SecureHeaders
```

**Programmatic route definition:**
```java
@Configuration
@RequiredArgsConstructor
public class GatewayConfig {
    
    private final AuthenticationFilter authFilter;
    
    @Bean
    RouteLocator customRoutes(RouteLocatorBuilder builder) {
        return builder.routes()
            // Auth route — public
            .route("auth-service", r -> r
                .path("/api/v1/auth/**")
                .filters(f -> f
                    .stripPrefix(0)
                    .addRequestHeader("X-Origin", "gateway")
                    .circuitBreaker(c -> c.setName("auth-service")
                        .setFallbackUri("forward:/fallback/auth")))
                .uri("lb://auth-service"))
            
            // Protected routes — require JWT
            .route("order-service-protected", r -> r
                .path("/api/v1/orders/**")
                .and()
                .header("Authorization")  // only if Authorization header present
                .filters(f -> f
                    .filter(authFilter)  // validate JWT
                    .addRequestHeader("X-User-Id", "#{authentication.name}"))
                .uri("lb://order-service"))
            .build();
    }
    
    @Bean
    KeyResolver userKeyResolver() {
        // Rate limit by user ID (from JWT claim)
        return exchange -> Mono.justOrEmpty(exchange.getRequest()
            .getHeaders()
            .getFirst("X-User-Id"))
            .defaultIfEmpty("anonymous");
    }
}
```

**Global JWT filter:**
```java
@Component
@RequiredArgsConstructor
public class AuthenticationFilter implements GatewayFilter, Ordered {
    
    private final JwtService jwtService;
    
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        ServerHttpRequest request = exchange.getRequest();
        
        String authHeader = request.getHeaders().getFirst(HttpHeaders.AUTHORIZATION);
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            return unauthorized(exchange);
        }
        
        String token = authHeader.substring(7);
        
        try {
            Claims claims = jwtService.validateAndExtractClaims(token);
            
            // Pass user info downstream as headers
            ServerHttpRequest mutatedRequest = request.mutate()
                .header("X-User-Id", claims.getSubject())
                .header("X-User-Roles", String.join(",", 
                    claims.get("roles", List.class)))
                .build();
            
            return chain.filter(exchange.mutate().request(mutatedRequest).build());
            
        } catch (JwtException ex) {
            return unauthorized(exchange);
        }
    }
    
    private Mono<Void> unauthorized(ServerWebExchange exchange) {
        exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
        exchange.getResponse().getHeaders()
            .add("Content-Type", MediaType.APPLICATION_JSON_VALUE);
        DataBuffer buffer = exchange.getResponse().bufferFactory()
            .wrap("{\"error\":\"Unauthorized\"}".getBytes());
        return exchange.getResponse().writeWith(Mono.just(buffer));
    }
    
    @Override
    public int getOrder() { return -1; }  // run before other filters
}
```

**Rate limiting with Redis:**
```yaml
spring:
  data:
    redis:
      host: redis
      port: 6379
  cloud:
    gateway:
      routes:
        - id: api-route
          uri: lb://backend
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter:
                  replenishRate: 10    # tokens added per second
                  burstCapacity: 20    # max tokens in bucket
                  requestedTokens: 1  # tokens per request
```

---

## 7. Spring Cloud OpenFeign

### 📖 Definition
OpenFeign is a declarative HTTP client — define an interface, annotate it, and Spring generates the implementation. Integrates with Eureka for service discovery and Resilience4j for circuit breaking.

### 💻 Complete working code

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

```java
@SpringBootApplication
@EnableFeignClients  // scans for @FeignClient interfaces
public class OrderApplication { ... }

// Declare the client interface
@FeignClient(
    name = "product-service",        // resolves via Eureka
    path = "/api/v1",
    fallbackFactory = ProductClientFallbackFactory.class,
    configuration = FeignClientConfig.class
)
public interface ProductServiceClient {
    
    @GetMapping("/products/{id}")
    ProductDetails getProduct(@PathVariable UUID id);
    
    @PostMapping("/products/batch")
    List<ProductDetails> getProductsByIds(@RequestBody List<UUID> ids);
    
    @GetMapping("/products")
    Page<ProductSummary> searchProducts(
        @RequestParam(required = false) String query,
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "20") int size
    );
    
    @PutMapping("/products/{id}/stock")
    void updateStock(@PathVariable UUID id, @RequestBody StockUpdateRequest request);
}

// Fallback factory (gets the exception, unlike plain @Component fallback)
@Component
public class ProductClientFallbackFactory implements FallbackFactory<ProductServiceClient> {
    
    @Override
    public ProductServiceClient create(Throwable cause) {
        return new ProductServiceClient() {
            @Override
            public ProductDetails getProduct(UUID id) {
                log.error("Product service unavailable for id={}: {}", id, cause.getMessage());
                return ProductDetails.placeholder(id);  // stub response
            }
            
            @Override
            public List<ProductDetails> getProductsByIds(List<UUID> ids) {
                log.error("Product service unavailable for batch: {}", cause.getMessage());
                return ids.stream().map(ProductDetails::placeholder).toList();
            }
            
            @Override
            public Page<ProductSummary> searchProducts(String q, int page, int size) {
                return Page.empty();
            }
            
            @Override
            public void updateStock(UUID id, StockUpdateRequest req) {
                throw new ServiceUnavailableException("product-service");
            }
        };
    }
}

// Feign configuration
@Configuration
public class FeignClientConfig {
    
    // Request interceptor — adds auth header to all Feign calls
    @Bean
    RequestInterceptor authInterceptor() {
        return requestTemplate -> {
            String token = SecurityContextHolder.getContext()
                .getAuthentication()
                .getCredentials()
                .toString();
            requestTemplate.header("Authorization", "Bearer " + token);
            requestTemplate.header("X-Request-Id", RequestContextHolder.getRequestId());
        };
    }
    
    // Custom error decoder
    @Bean
    ErrorDecoder errorDecoder() {
        return (methodKey, response) -> {
            if (response.status() == 404) {
                return new ResourceNotFoundException("Resource not found");
            }
            if (response.status() == 503) {
                return new ServiceUnavailableException("Downstream unavailable");
            }
            return new FeignException.InternalServerError("", response.request(), null, null);
        };
    }
    
    // Logging
    @Bean
    Logger.Level feignLoggerLevel() {
        return Logger.Level.FULL;  // NONE, BASIC, HEADERS, FULL
    }
}
```

```yaml
# Feign config in application.yml
feign:
  client:
    config:
      product-service:
        connectTimeout: 2000
        readTimeout: 5000
        loggerLevel: basic
  circuitbreaker:
    enabled: true
    alphanumeric-ids:
      enabled: true  # Resilience4j circuit breaker names without special chars
```

---

## 8. Distributed Tracing

### 📖 Definition
Distributed tracing tracks a request as it flows across multiple services, building a complete picture of latency and failure points. Spring Boot 3.x uses Micrometer Tracing (replaces Spring Cloud Sleuth).

### 💻 Complete working code

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-brave</artifactId>  <!-- Zipkin-compatible -->
</dependency>
<dependency>
    <groupId>io.zipkin.reporter2</groupId>
    <artifactId>zipkin-reporter-brave</artifactId>
</dependency>
```

```yaml
management:
  tracing:
    sampling:
      probability: 0.1  # 10% sampling in production; 1.0 in dev
  zipkin:
    tracing:
      endpoint: http://zipkin:9411/api/v2/spans

logging:
  pattern:
    level: "%5p [${spring.application.name:},%X{traceId:-},%X{spanId:-}]"
```

```java
// Traces propagate automatically through:
// - RestClient/WebClient (HTTP headers: traceparent, X-B3-TraceId)
// - Kafka (message headers)
// - @KafkaListener

// Custom spans
@Service
@RequiredArgsConstructor
public class OrderService {
    
    private final ObservationRegistry observationRegistry;
    
    public Order processOrder(CreateOrderRequest request) {
        return Observation.createNotStarted("order.process", observationRegistry)
            .lowCardinalityKeyValue("order.type", request.type().toString())
            .observe(() -> {
                Order order = buildOrder(request);
                
                // Create sub-span for inventory check
                Observation.createNotStarted("inventory.check", observationRegistry)
                    .observe(() -> checkInventory(order));
                
                return order;
            });
    }
}
```

---

## 9. Spring Cloud Bus

### 📖 Definition
Spring Cloud Bus links all service instances via a message broker (Kafka/RabbitMQ) to broadcast state changes — most commonly used for live config refresh.

### 🔍 Deep explanation

```yaml
# application.yml (all services)
spring:
  cloud:
    bus:
      enabled: true
      destination: spring-cloud-bus  # Kafka topic or RabbitMQ exchange
      
management:
  endpoints:
    web:
      exposure:
        include: busrefresh  # expose /actuator/busrefresh endpoint
```

```bash
# Trigger config refresh on ALL instances of ALL services:
curl -X POST http://any-service/actuator/busrefresh

# Trigger for specific service only:
curl -X POST http://any-service/actuator/busrefresh/order-service:**

# How it works:
# 1. POST /busrefresh → publishes RefreshRemoteApplicationEvent to Kafka/RabbitMQ
# 2. All service instances consume the event
# 3. Each instance calls its own /actuator/refresh
# 4. @RefreshScope beans are recreated with new config values
```

---

## 10. Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Using Eureka in Kubernetes | K8s has built-in service discovery (DNS) | Use `spring-cloud-kubernetes` or just K8s Services |
| `fail-fast: false` for Config Server | Service starts with stale/default config | Set `fail-fast: true`; always want correct config at start |
| Not versioning Config Server changes | Bad config deployed to all services instantly | Use Git branching; test config changes in staging first |
| OpenFeign without circuit breaker | Slow downstream cascades to caller | Enable `feign.circuitbreaker.enabled: true` |
| No fallback in circuit breaker | Circuit open → 500 error to user | Always define fallback with meaningful response |
| Gateway routing everything synchronously | Gateway becomes bottleneck | Use reactive Gateway (WebFlux-based) — it is reactive by default |
| Too aggressive retry | Retry storm amplifies failures | Backoff + jitter; only retry on transient errors |
| Storing secrets in Config Git repo in plaintext | Credentials exposed in Git history | Use `{cipher}` with Config Server encryption or integrate Vault |
| Missing health checks on registered services | Eureka shows service UP even when dead | Configure `health-check-url-path: /actuator/health` |
| One Config Server — single point of failure | All services fail to start if Config Server down | Run 2+ Config Server instances behind a load balancer |

---

## 11. Version Evolution

| Release Train | Spring Boot | Key Changes |
|--------------|-------------|-------------|
| Camden (2016) | 1.4 | First major release, Sleuth, Zuul |
| Dalston (2017) | 1.5 | Config improvements, Zipkin |
| Finchley (2018) | 2.0 | Gateway replaces Zuul, WebFlux |
| Greenwich (2019) | 2.1 | Resilience4j integration |
| Hoxton (2020) | 2.2-2.4 | Bootstrap context removed by default |
| 2020.0 (Ilford) | 2.4+ | Sleuth 3.0, Spring Cloud Config bootstrap rework |
| 2021.0 (Jubilee) | 2.6 | Sleuth deprecated in favor of Micrometer Tracing |
| 2022.0 (Kilburn) | 3.0 | Spring Boot 3, Jakarta EE 9, Sleuth removed |
| 2023.0 (Leyton) | 3.2+ | Native compilation support, @ServiceConnection |

---

## 12. Best Practices

1. **Config Server HA** — Run 2+ Config Server instances; without it, all services fail to start
2. **Encrypt secrets** — Use `{cipher}` or integrate HashiCorp Vault for credentials in Config Server
3. **Fail fast for config** — `spring.cloud.config.fail-fast: true` — fail at startup if can't reach Config Server
4. **Gateway as single entry point** — All external traffic through Gateway; internal service-to-service can bypass
5. **Circuit breaker + fallback** — Never deploy a service that calls another without circuit breaker + meaningful fallback
6. **Propagate request IDs** — Gateway generates `X-Request-ID`; all services pass it through; log in every entry
7. **Kubernetes over Eureka** — In K8s environments, prefer `spring-cloud-kubernetes` — native DNS is simpler and more reliable than Eureka
8. **OpenFeign for internal calls** — Cleaner than RestClient for service-to-service; auto-integrates with Eureka + circuit breaker
9. **Health check endpoints** — Eureka/K8s use health endpoints; implement both liveness and readiness
10. **Test with WireMock** — Don't start real dependent services for unit/integration tests; mock with WireMock

---

## 13. Interview Q&A

**Q1: What is the difference between Spring Cloud Gateway and Zuul?**

Zuul 1.x is blocking (Servlet-based) — each request holds a thread. Under high load, threads are exhausted and the gateway becomes a bottleneck. Zuul 2.x was reactive but never integrated well with Spring.

Spring Cloud Gateway is built on Spring WebFlux (Project Reactor) — fully non-blocking. It handles many concurrent connections with fewer threads. Spring team recommends Gateway over Zuul; Zuul support is deprecated.

**Q2: How does Spring Cloud Config handle config updates without service restarts?**

Two options:
1. **Actuator refresh** — `POST /actuator/refresh` triggers re-loading of `@RefreshScope` beans. Must call each instance separately.
2. **Spring Cloud Bus** — `POST /actuator/busrefresh` publishes event to Kafka/RabbitMQ; all instances consume and self-refresh simultaneously.

Note: `@Value` fields in non-`@RefreshScope` beans don't update. Must use `@RefreshScope` or `@ConfigurationProperties` (which auto-refreshes with Bus).

**Q3: What is the difference between Resilience4j CircuitBreaker and the original Hystrix?**

Hystrix (Netflix) uses a thread pool per dependency — each call runs in a separate thread, which allows timeout but has thread overhead. Hystrix is in maintenance mode.

Resilience4j is lighter — uses function decoration (no extra threads unless you explicitly use `@TimeLimiter`). It supports circuit breaking, retry, rate limiting, bulkhead — all as composable decorators. Integrates natively with Spring Boot 3 and Micrometer metrics.

**Q4: How does service discovery work in Spring Cloud with Eureka?**

1. Each service registers on startup: `POST /eureka/apps/{service-name}` with host, port, health URL
2. Eureka stores registry in memory and replicates across Eureka server cluster
3. Clients fetch registry: `GET /eureka/apps` (cached locally, refreshed every 30s)
4. Client-side load balancer (`@LoadBalanced` RestClient) resolves `http://product-service` → real IP:port from local cache
5. Services send heartbeats every 30s; Eureka evicts if no heartbeat for 90s

**Q5: What is the role of an API Gateway in microservices?**

The API Gateway is the single entry point for all client traffic. It handles:
- **Routing** — Routes requests to the correct service based on path/headers
- **Authentication** — Validates JWT tokens once (clients don't handle auth)
- **Rate limiting** — Protects services from being overwhelmed
- **SSL termination** — Handles HTTPS; internal calls can be HTTP
- **Request/response transformation** — Add headers, rewrite paths, strip prefixes
- **Aggregation** — Combine multiple service responses into one (BFF pattern)
- **Circuit breaking** — Fail fast when downstream is unavailable

Without a gateway, every service must implement auth, rate limiting, and CORS independently.
