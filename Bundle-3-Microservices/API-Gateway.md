# API Gateway — Complete Guide

## Table of Contents
1. [What is an API Gateway](#1-what-is-an-api-gateway)
2. [Gateway Patterns](#2-gateway-patterns)
3. [Spring Cloud Gateway Deep Dive](#3-spring-cloud-gateway-deep-dive)
4. [Authentication and Authorization](#4-authentication-and-authorization)
5. [Rate Limiting](#5-rate-limiting)
6. [Request/Response Transformation](#6-requestresponse-transformation)
7. [WebSocket and SSE Support](#7-websocket-and-sse-support)
8. [BFF Pattern](#8-bff-pattern)
9. [Gateway Observability](#9-gateway-observability)
10. [Common Mistakes](#10-common-mistakes)
11. [Best Practices](#11-best-practices)
12. [Interview Q&A](#12-interview-qa)

---

## 1. What is an API Gateway

### 📖 Definition
An API Gateway is a server that acts as the single entry point for all client requests to a microservices backend. It is the front door to your system — routing requests, enforcing security, throttling traffic, and aggregating responses.

### 💡 Why it exists
Without a gateway, clients must know about every microservice URL, handle authentication independently per service, and deal with CORS for every origin. This creates tight coupling between clients and backend topology. The gateway provides a stable, unified API surface while backend services evolve freely.

### 🌍 Real-world analogy
An API Gateway is like a hotel concierge. Every guest (client) talks to the concierge (gateway). The concierge checks your reservation (authentication), manages access to floors (authorization), routes you to the right department (routing), handles translation (transformation), and prevents too many people from bothering housekeeping at once (rate limiting). Guests never interact directly with housekeeping, kitchen, or maintenance staff.

### 🔍 Deep explanation

**Gateway responsibilities:**
```
Client Request
      │
      ▼
┌─────────────────────────────────────────────────┐
│                 API Gateway                      │
│                                                  │
│  1. SSL/TLS Termination                          │
│  2. JWT Validation / OAuth2 Token Introspection  │
│  3. Rate Limiting / Throttling                   │
│  4. Request Routing                              │
│  5. Load Balancing (if not using Eureka)         │
│  6. Request Transformation (headers, body)       │
│  7. Response Transformation / Aggregation        │
│  8. Caching                                      │
│  9. Circuit Breaking                             │
│  10. Logging, Metrics, Tracing                   │
└───────────────────┬─────────────────────────────┘
                    │ routes to correct service
        ┌───────────┼───────────┐
        ▼           ▼           ▼
   Order Svc   Product Svc  User Svc
```

**Types of gateways:**
```
Traditional (Nginx, Apache):
  - Configured with static rules
  - Fast, proven, but no dynamic service discovery
  - Good for simple routing and SSL termination

Platform Gateway (Kong, AWS API Gateway):
  - Plugin-based, feature-rich
  - Managed service options
  - Good for teams without Java expertise

Spring Cloud Gateway:
  - Code-based configuration (Java DSL + YAML)
  - Seamless Spring ecosystem integration
  - Eureka/Consul discovery built-in
  - Reactive (WebFlux) — non-blocking

Service Mesh sidecar (Istio, Linkerd):
  - Per-pod proxy (Envoy)
  - mTLS, advanced traffic management
  - No code changes; infrastructure-level
```

---

## 2. Gateway Patterns

### 🔍 Deep explanation

**Pattern 1: Edge Gateway (external-facing)**
```
Internet → [Edge Gateway] → Internal Services
  - Handles all external traffic
  - Auth, SSL, rate limiting
  - Single public IP/domain
```

**Pattern 2: Internal Gateway (service-to-service)**
```
Service A → [Internal Gateway] → Service B, C, D
  - API composition
  - Protocol translation
  - Internal rate limiting
```

**Pattern 3: Backend for Frontend (BFF)**
```
Mobile App   → [Mobile BFF]  → microservices
Web App      → [Web BFF]     → microservices
Partner API  → [Partner BFF] → microservices

Each BFF optimizes response format for its client:
- Mobile: compact JSON, pre-aggregated data, image URLs sized for mobile
- Web: rich JSON with hypermedia links
- Partner: versioned, documented, strict contracts
```

**Pattern 4: Gateway Aggregation**
```
GET /dashboard
  │
  ├── GET /api/users/{id}         (User Service)
  ├── GET /api/orders?userId={id} (Order Service)
  └── GET /api/recommendations    (Recommendation Service)
  
All three called in parallel, responses merged into one:
{
  "user": {...},
  "recentOrders": [...],
  "recommendations": [...]
}
```

---

## 3. Spring Cloud Gateway Deep Dive

### 💻 Complete working code

**Route definition (all features):**
```yaml
spring:
  cloud:
    gateway:
      # Global default filters (applied to ALL routes)
      default-filters:
        - AddResponseHeader=X-Powered-By, Spring-Cloud-Gateway
        - name: Retry
          args:
            retries: 3
            statuses: BAD_GATEWAY,SERVICE_UNAVAILABLE,GATEWAY_TIMEOUT
            methods: GET,HEAD
            backoff:
              firstBackoff: 100ms
              maxBackoff: 500ms
              factor: 2
              
      routes:
        # ── Route 1: Order Service (authenticated) ─────────────
        - id: order-service
          uri: lb://order-service
          predicates:
            - Path=/api/v1/orders/**
            - Method=GET,POST,PUT,PATCH,DELETE
            - Header=Authorization, Bearer.*  # only if auth header present
          filters:
            - StripPrefix=0
            - name: CircuitBreaker
              args:
                name: orderServiceCB
                fallbackUri: forward:/fallback/orders
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 50
                redis-rate-limiter.burstCapacity: 100
                key-resolver: "#{@jwtKeyResolver}"
            - name: RequestSize
              args:
                maxSize: 5MB
                
        # ── Route 2: Product Service (partially public) ─────────
        - id: product-service-public
          uri: lb://product-service
          predicates:
            - Path=/api/v1/products/**
            - Method=GET
          filters:
            - AddRequestHeader=X-Cache-Control, max-age=3600
            
        - id: product-service-admin
          uri: lb://product-service
          predicates:
            - Path=/api/v1/products/**
            - Method=POST,PUT,PATCH,DELETE
          filters:
            - name: AuthFilter  # custom filter — validates ADMIN role
              
        # ── Route 3: WebSocket ──────────────────────────────────
        - id: notification-ws
          uri: lb:ws://notification-service
          predicates:
            - Path=/ws/**
            
        # ── Route 4: Redirect ───────────────────────────────────
        - id: legacy-redirect
          uri: no://op
          predicates:
            - Path=/api/orders/**   # old path
          filters:
            - RedirectTo=301, /api/v1/orders
            
      # CORS global config
      globalcors:
        cors-configurations:
          '[/**]':
            allowedOrigins:
              - "https://app.example.com"
              - "https://admin.example.com"
            allowedMethods: ["GET", "POST", "PUT", "DELETE", "OPTIONS"]
            allowedHeaders: ["*"]
            allowCredentials: true
            maxAge: 3600
```

**Predicates reference:**
```java
// Built-in predicates:
- Path=/api/v1/**              // URL path
- Method=GET,POST              // HTTP method
- Header=Authorization, \w+   // header exists with pattern
- Query=search                 // query param exists
- Cookie=session, .*           // cookie exists
- Host=**.example.com          // host matches pattern
- After=2024-01-01T00:00:00Z   // only after date (canary deploy)
- Before=2024-12-31T00:00:00Z  // only before date
- Between=2024-01-01...,2024-12-31...
- Weight=service-group, 80     // 80% of traffic to this route (blue-green)
- RemoteAddr=192.168.1.0/24    // source IP range
```

**Filters reference:**
```yaml
filters:
  - StripPrefix=1             # strip /api/v1 from URI before forwarding
  - PrefixPath=/api/v1        # add prefix to URI
  - RewritePath=/old/(?<seg>.*), /new/${seg}  # URL rewrite
  - SetPath=/api/${segment}   # set explicit path
  - SetStatus=403             # override response status
  - AddRequestHeader=X-Source, gateway
  - AddResponseHeader=X-Served-By, ${spring.application.name}
  - RemoveRequestHeader=X-Internal-Token
  - SetRequestHeader=X-User-Id, value  # set (override) header
  - RequestSize=10MB          # reject if body > 10MB
  - SecureHeaders             # adds security headers (HSTS, X-Frame-Options, etc.)
  - SaveSession               # saves session before forwarding
  - TokenRelay=               # forwards OAuth2 access token downstream
```

---

## 4. Authentication and Authorization

### 💻 Complete working code

```java
// JWT validation at gateway — services trust X-User-Id header from gateway
@Component
@RequiredArgsConstructor
@Slf4j
public class JwtAuthGatewayFilter implements GlobalFilter, Ordered {
    
    private final JwtService jwtService;
    private final AntPathMatcher pathMatcher = new AntPathMatcher();
    
    // Public paths — no token required
    private final List<String> publicPaths = List.of(
        "/api/v1/auth/**",
        "/api/v1/public/**",
        "/actuator/health"
    );
    
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String path = exchange.getRequest().getPath().toString();
        
        // Skip auth for public paths
        if (publicPaths.stream().anyMatch(p -> pathMatcher.match(p, path))) {
            return chain.filter(exchange);
        }
        
        String authHeader = exchange.getRequest().getHeaders().getFirst(HttpHeaders.AUTHORIZATION);
        
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            return writeErrorResponse(exchange, HttpStatus.UNAUTHORIZED, "Missing authentication");
        }
        
        String token = authHeader.substring(7);
        
        return Mono.fromCallable(() -> jwtService.validateToken(token))
            .subscribeOn(Schedulers.boundedElastic())  // JWT validation may be CPU-intensive
            .flatMap(claims -> {
                // Enrich request with user context
                ServerHttpRequest mutatedRequest = exchange.getRequest().mutate()
                    .header("X-User-Id", claims.getSubject())
                    .header("X-User-Email", claims.get("email", String.class))
                    .header("X-User-Roles", String.join(",", 
                        claims.get("roles", List.class)))
                    .header("X-Token-Exp", String.valueOf(claims.getExpiration().getTime()))
                    .build();
                
                return chain.filter(exchange.mutate().request(mutatedRequest).build());
            })
            .onErrorResume(JwtExpiredException.class, ex ->
                writeErrorResponse(exchange, HttpStatus.UNAUTHORIZED, "Token expired"))
            .onErrorResume(JwtException.class, ex ->
                writeErrorResponse(exchange, HttpStatus.UNAUTHORIZED, "Invalid token"));
    }
    
    private Mono<Void> writeErrorResponse(ServerWebExchange exchange, 
                                            HttpStatus status, String message) {
        exchange.getResponse().setStatusCode(status);
        exchange.getResponse().getHeaders().add(HttpHeaders.CONTENT_TYPE,
            MediaType.APPLICATION_JSON_VALUE);
        
        String body = """
            {"error": "%s", "status": %d}
            """.formatted(message, status.value());
        DataBuffer buffer = exchange.getResponse().bufferFactory()
            .wrap(body.getBytes(StandardCharsets.UTF_8));
        return exchange.getResponse().writeWith(Mono.just(buffer));
    }
    
    @Override
    public int getOrder() { return -100; }  // run very early
}
```

---

## 5. Rate Limiting

### 💻 Complete working code

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis-reactive</artifactId>
</dependency>
```

```java
@Configuration
public class RateLimitConfig {
    
    // Rate limit by authenticated user ID
    @Bean
    KeyResolver jwtKeyResolver() {
        return exchange -> Mono.justOrEmpty(
            exchange.getRequest().getHeaders().getFirst("X-User-Id"))
            .defaultIfEmpty("anonymous");
    }
    
    // Rate limit by IP address
    @Bean
    KeyResolver ipKeyResolver() {
        return exchange -> Mono.just(
            Objects.requireNonNull(exchange.getRequest().getRemoteAddress())
                .getAddress().getHostAddress()
        );
    }
    
    // Rate limit by API key (for external partners)
    @Bean
    KeyResolver apiKeyResolver() {
        return exchange -> Mono.justOrEmpty(
            exchange.getRequest().getHeaders().getFirst("X-API-Key"))
            .switchIfEmpty(Mono.error(new UnauthorizedException("API key required")));
    }
    
    // Custom per-tier rate limiting
    @Bean
    RateLimiter<RateLimiterResponse> customRateLimiter() {
        return (route, exchange) -> {
            String tier = exchange.getRequest().getHeaders()
                .getFirst("X-User-Tier");  // FREE, PRO, ENTERPRISE
            
            int rateLimit = switch (tier != null ? tier : "FREE") {
                case "ENTERPRISE" -> 10000;
                case "PRO" -> 1000;
                default -> 100;
            };
            
            // Implement token bucket using Redis
            return checkRedisRateLimit(exchange, rateLimit);
        };
    }
}
```

---

## 6. Request/Response Transformation

### 💻 Complete working code

```java
// Custom global filter: add request ID and timing
@Component
public class RequestLoggingFilter implements GlobalFilter, Ordered {
    
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String requestId = UUID.randomUUID().toString();
        long startTime = System.currentTimeMillis();
        
        // Add request ID header
        ServerHttpRequest request = exchange.getRequest().mutate()
            .header("X-Request-Id", requestId)
            .header("X-Gateway-Timestamp", String.valueOf(startTime))
            .build();
        
        return chain.filter(exchange.mutate().request(request).build())
            .doOnSuccess(v -> {
                long elapsed = System.currentTimeMillis() - startTime;
                exchange.getResponse().getHeaders()
                    .add("X-Response-Time-Ms", String.valueOf(elapsed));
                exchange.getResponse().getHeaders()
                    .add("X-Request-Id", requestId);
                
                log.info("[{}] {} {} → {} ({}ms)",
                    requestId,
                    exchange.getRequest().getMethod(),
                    exchange.getRequest().getPath(),
                    exchange.getResponse().getStatusCode(),
                    elapsed);
            });
    }
    
    @Override
    public int getOrder() { return Ordered.HIGHEST_PRECEDENCE + 1; }
}

// Modify response body (e.g., add/remove fields)
@Bean
ModifyResponseBodyGatewayFilterFactory.Config responseBodyFilter() {
    return new ModifyResponseBodyGatewayFilterFactory.Config()
        .setNewContentType(MediaType.APPLICATION_JSON_VALUE)
        .setRewriteFunction(String.class, String.class, (exchange, body) -> {
            // Add envelope wrapper
            return Mono.just("""
                {"data": %s, "timestamp": "%s"}
                """.formatted(body, Instant.now()));
        });
}
```

---

## 7. WebSocket and SSE Support

```java
// WebSocket routing — native support
@Bean
RouteLocator wsRoutes(RouteLocatorBuilder builder) {
    return builder.routes()
        .route("notification-ws", r -> r
            .path("/ws/**")
            .uri("lb:ws://notification-service"))  // ws:// for WebSocket
        .route("notification-wss", r -> r
            .path("/wss/**")
            .uri("lb:wss://notification-service"))  // wss:// for secure WebSocket
        .build();
}

// SSE (Server-Sent Events) — works transparently with regular routing
// No special config needed — Gateway proxies the text/event-stream response
```

---

## 8. BFF Pattern

### 💻 Complete working code — API Aggregation at Gateway

```java
@RestController
@RequestMapping("/bff/mobile")
@RequiredArgsConstructor
public class MobileBffController {
    
    private final WebClient userServiceClient;
    private final WebClient orderServiceClient;
    private final WebClient recommendationServiceClient;
    
    @GetMapping("/dashboard")
    public Mono<MobileDashboardResponse> getDashboard(
        @RequestHeader("X-User-Id") String userId
    ) {
        // Parallel calls to multiple services
        Mono<UserSummary> userMono = userServiceClient.get()
            .uri("/api/v1/users/{id}/summary", userId)
            .retrieve()
            .bodyToMono(UserSummary.class)
            .onErrorReturn(UserSummary.empty());
        
        Mono<List<OrderSummary>> ordersMono = orderServiceClient.get()
            .uri("/api/v1/orders?userId={id}&limit=5", userId)
            .retrieve()
            .bodyToFlux(OrderSummary.class)
            .collectList()
            .onErrorReturn(List.of());
        
        Mono<List<ProductSummary>> recsMono = recommendationServiceClient.get()
            .uri("/api/v1/recommendations?userId={id}&limit=10", userId)
            .retrieve()
            .bodyToFlux(ProductSummary.class)
            .collectList()
            .onErrorReturn(List.of());
        
        // Combine all when all complete
        return Mono.zip(userMono, ordersMono, recsMono)
            .map(tuple -> MobileDashboardResponse.builder()
                .user(tuple.getT1())
                .recentOrders(tuple.getT2())
                .recommendations(tuple.getT3())
                .build());
    }
}
```

---

## 9. Gateway Observability

```java
@Configuration
public class GatewayObservabilityConfig {
    
    @Bean
    PrometheusMetricsGlobalFilter prometheusMetricsFilter(
        MeterRegistry meterRegistry
    ) {
        return new PrometheusMetricsGlobalFilter(meterRegistry);
    }
}
```

```yaml
management:
  metrics:
    tags:
      application: api-gateway
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus,gateway
  tracing:
    sampling:
      probability: 1.0  # 100% sampling at gateway — traces enter here

# Key Gateway metrics:
# spring.cloud.gateway.requests.seconds (route, status, outcome)
# spring.cloud.gateway.requests.active
# resilience4j.circuitbreaker.state (per circuit breaker)
# spring.cloud.gateway.upstream.response.size.bytes
```

---

## 10. Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Doing business logic in gateway | Gateway becomes fat; hard to test and deploy | Keep gateway thin: routing, auth, rate-limit only |
| No circuit breakers on routes | Slow service makes gateway queue up threads | Add `CircuitBreaker` filter to all routes |
| Exposing internal service errors to clients | Stack traces, internal hostnames in error responses | Use fallback responses with generic error messages |
| Gateway as synchronous aggregator for many services | Latency accumulates; gateway timeout | Use async aggregation with `Mono.zip`; set aggressive timeouts |
| Not setting timeouts on routes | One slow service blocks all gateway threads indefinitely | `HTTPTimeoutGatewayFilter` or `TimeLimiter` on each route |
| Forgetting CORS configuration | Browser preflight requests fail | Configure `globalcors` or per-route CORS |
| Rate limiting in-memory only | Limit per instance — doesn't work behind load balancer | Use Redis-backed rate limiter |
| Leaking internal service URLs | If gateway is bypassed, clients call services directly | Ensure internal services are on private network only |

---

## 11. Best Practices

1. **Thin gateway** — Route, auth, rate-limit only; no business logic
2. **Timeout everything** — Every route needs a timeout; no unbounded waits
3. **Circuit break every route** — Define fallback responses for when services are down
4. **Rate limit by identity** — Not by IP (shared NAT) but by JWT user ID or API key
5. **Propagate request IDs** — Generate `X-Request-Id` if not present; include in all downstream calls and responses
6. **Secure health endpoints** — Only expose `/actuator/health` externally; hide `/actuator/gateway/routes` (lists all routes)
7. **Versioned routes** — `/api/v1/` and `/api/v2/` can route to different service versions for zero-downtime upgrades
8. **Log at gateway** — Access logs with request ID, user ID, route, response time, status
9. **Blue-green deployments with `Weight` predicate** — Route 10% to new version, gradually increase
10. **Use `lb://` for all internal services** — Let Spring Cloud LoadBalancer handle health-based routing

---

## 12. Interview Q&A

**Q1: Why use an API Gateway instead of having clients call services directly?**

Direct-to-service:
- Each service must implement auth, rate limiting, CORS
- Client must know all service URLs — tight coupling to topology
- Adding a new service requires all clients to update
- Cross-cutting concerns duplicated across N services

With Gateway:
- One place for auth, rate limiting, SSL, CORS
- Clients have stable URLs; backend topology changes transparently
- New service = new route in gateway config; clients need nothing
- Centralized logging, tracing, metrics collection

**Q2: How does Spring Cloud Gateway handle reactive backpressure?**

Gateway is built on WebFlux/Reactor. When a downstream service is slow, backpressure propagates upstream — the gateway doesn't buffer unbounded requests. Instead, it applies flow control via Reactor's demand-based subscription model. Combined with `RequestRateLimiter`, it protects services from being overwhelmed while keeping the gateway itself responsive.

**Q3: What is the difference between a Gateway filter and a GlobalFilter?**

A `GatewayFilter` (added via route configuration) applies to specific routes only. A `GlobalFilter` (implementing `GlobalFilter` interface or configured in `default-filters`) applies to all routes. Use route filters for route-specific concerns (specific auth for one service); use global filters for cross-cutting concerns (request ID, logging, response time headers).

**Q4: How do you implement zero-downtime deployments with API Gateway?**

Use the `Weight` predicate for gradual traffic shifting:
```yaml
routes:
  - id: product-v1
    uri: lb://product-service-v1
    predicates:
      - Path=/api/v1/products/**
      - Weight=products-group, 90
  - id: product-v2
    uri: lb://product-service-v2
    predicates:
      - Path=/api/v1/products/**
      - Weight=products-group, 10
```
Start 10% on v2, gradually shift to 100%. Monitor error rates via Prometheus. Rollback instantly by changing weights.
