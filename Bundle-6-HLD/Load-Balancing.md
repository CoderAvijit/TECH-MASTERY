# Load Balancing

---

## 1. Load Balancer Types & Algorithms

### 📖 Definition
A load balancer distributes incoming network traffic across multiple backend servers to ensure no single server becomes overwhelmed, improving availability, scalability, and throughput.

### 💡 Why it exists
A single application server has finite capacity. A load balancer is the entry point that fans out requests across a fleet, enabling horizontal scaling and providing a single endpoint for clients regardless of how many servers are running.

### 🌍 Real-world analogy
A load balancer is a hotel front desk manager who assigns arriving guests to available rooms. If room 101 is occupied (server busy), they route the next guest to room 102. If a room goes out of service (server down), they stop assigning guests there.

### 🔍 Deep explanation
**Layer 4 vs Layer 7:**
- **L4 (Transport)** — routes based on IP + TCP/UDP port. Fast, simple, no application awareness. Used for: raw TCP connections (databases, message brokers)
- **L7 (Application)** — routes based on HTTP content (URL path, headers, cookies). Smart routing, SSL termination, compression, WAF. Used for: HTTP APIs, WebSockets

**Load balancing algorithms:**

| Algorithm | Description | Best for |
|-----------|-------------|----------|
| Round Robin | Requests distributed in order (A, B, C, A, B, C...) | Uniform servers, uniform requests |
| Weighted Round Robin | More traffic to higher-capacity servers | Heterogeneous server fleet |
| Least Connections | Route to server with fewest active connections | Long-lived connections (WebSocket) |
| Least Response Time | Route to server with lowest latency | Latency-sensitive APIs |
| IP Hash | Same IP always goes to same server | Session affinity (no external session store) |
| Random | Random server selection | Simple, good enough for stateless |
| Consistent Hash | Key-based routing to same server | Caching layers, CDN |

**Health checks:**
- Active health check — LB pings `/health` endpoint every N seconds
- Passive health check — monitor real traffic; mark unhealthy after N consecutive errors
- Health check must actually test dependencies (DB connectivity), not just "process is running"

### ❌ Bad code
```yaml
# Bad: IP Hash with load balancer — defeats horizontal scaling benefits
upstream order_service {
    ip_hash;  # same client always hits same server — no distribution benefit
    server backend1:8080;
    server backend2:8080;
}
```

### ✅ Good code
```yaml
# Good: Least connections with active health checks
upstream order_service {
    least_conn;
    keepalive 32;  # connection pool to backends
    server backend1:8080 weight=2 max_fails=3 fail_timeout=30s;
    server backend2:8080 weight=2 max_fails=3 fail_timeout=30s;
    server backend3:8080 weight=1 max_fails=3 fail_timeout=30s;  # smaller instance
}
```

### 💻 Complete working code

**NGINX as L7 load balancer**
```nginx
# /etc/nginx/nginx.conf
worker_processes auto;
worker_rlimit_nofile 65535;

events {
    worker_connections 4096;
    use epoll;
    multi_accept on;
}

http {
    # Connection pooling to backends
    upstream order_service {
        least_conn;
        keepalive 64;          # keep 64 idle connections per worker to each backend
        keepalive_requests 1000;
        keepalive_timeout 60s;

        server order-svc-1:8080 weight=1 max_fails=3 fail_timeout=30s;
        server order-svc-2:8080 weight=1 max_fails=3 fail_timeout=30s;
        server order-svc-3:8080 weight=1 max_fails=3 fail_timeout=30s;
    }

    # Rate limiting zone (shared memory)
    limit_req_zone $binary_remote_addr zone=api:10m rate=100r/s;

    server {
        listen 80;
        listen 443 ssl http2;
        server_name api.example.com;

        ssl_certificate /etc/ssl/certs/api.example.com.crt;
        ssl_certificate_key /etc/ssl/private/api.example.com.key;
        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;

        location /api/orders {
            # Rate limiting
            limit_req zone=api burst=200 nodelay;
            limit_req_status 429;

            proxy_pass http://order_service;
            proxy_http_version 1.1;
            proxy_set_header Connection "";    # enable keepalive to upstream
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Request-ID $request_id;

            # Timeouts
            proxy_connect_timeout 5s;
            proxy_read_timeout 30s;
            proxy_send_timeout 10s;

            # Retry on failures (idempotent methods only)
            proxy_next_upstream error timeout http_502 http_503;
            proxy_next_upstream_tries 3;
            proxy_next_upstream_timeout 10s;
        }

        location /actuator/health {
            proxy_pass http://order_service;
            access_log off;
        }
    }
}
```

**AWS ALB with Spring Boot**
```yaml
# Kubernetes Ingress → AWS ALB
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: order-service-ingress
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/load-balancer-attributes: |
      idle_timeout.timeout_seconds=60,
      routing.http.drop_invalid_header_fields.enabled=true
    alb.ingress.kubernetes.io/healthcheck-path: /actuator/health
    alb.ingress.kubernetes.io/healthcheck-interval-seconds: "15"
    alb.ingress.kubernetes.io/healthy-threshold-count: "2"
    alb.ingress.kubernetes.io/unhealthy-threshold-count: "3"
    alb.ingress.kubernetes.io/ssl-redirect: "443"
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:123:certificate/abc
spec:
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /api/orders
            pathType: Prefix
            backend:
              service:
                name: order-service
                port:
                  number: 8080
```

**Spring Cloud LoadBalancer — client-side LB**
```java
// For service-to-service calls (inside Kubernetes)
@Configuration
public class LoadBalancerConfig {

    @Bean
    @LoadBalanced
    public RestClient.Builder restClientBuilder() {
        return RestClient.builder();
    }
}

@Service
public class ProductServiceClient {

    private final RestClient restClient;

    public ProductServiceClient(@LoadBalanced RestClient.Builder builder) {
        this.restClient = builder
            .baseUrl("http://product-service")  // service name, not IP
            .build();
    }

    public Product getProduct(UUID productId) {
        return restClient.get()
            .uri("/api/products/{id}", productId)
            .retrieve()
            .body(Product.class);
        // Spring Cloud LoadBalancer resolves "product-service" to actual pod IP
        // using round-robin by default
    }
}
```

**Custom load balancing configuration**
```java
@Configuration
@LoadBalancerClient(name = "product-service", configuration = ProductServiceLBConfig.class)
public class ProductServiceLBConfig {

    @Bean
    public ReactorLoadBalancer<ServiceInstance> productServiceLoadBalancer(
            Environment env, LoadBalancerClientFactory factory) {
        String name = env.getProperty(LoadBalancerClientFactory.PROPERTY_NAME);
        return new RandomLoadBalancer(
            factory.getLazyProvider(name, ServiceInstanceListSupplier.class),
            name
        );
        // Or WeightedServiceInstanceListSupplier for weighted round-robin
    }
}
```

### ⚠️ Common mistakes
- **Not checking backend health** — LB routes to dead servers; add `/actuator/health` checks
- **Too aggressive health check thresholds** — single failure marks server unhealthy; use `fail_timeout=30s` + 3 failures before marking down
- **No connection draining** — LB stops sending new requests to a server being removed but drops in-flight requests; enable `deregistration_delay.timeout_seconds=30`
- **L4 when you need L7** — L4 LB can't inspect HTTP headers for sticky sessions or path-based routing

### 🎯 Best practices
- Use `Least Connections` algorithm for long-lived connections (WebSocket, gRPC streaming)
- Use `Round Robin` or `Random` for short stateless HTTP requests
- Enable connection draining (30-60s) before removing instances (deployment, scale-down)
- Set `X-Request-ID` header at LB level — propagate through all services for tracing
- Monitor: active connections per backend, requests/sec, error rate, response time per backend

### ❓ Interview Q&A
**Q: What is the difference between L4 and L7 load balancing, and when would you use each?**
A: L4 (transport layer) routes based on IP+port — very fast, minimal overhead, but can't inspect HTTP content. L7 (application layer) routes based on HTTP method, path, headers, cookies — enables path-based routing (`/api/orders` → order-service, `/api/products` → product-service), SSL termination, compression, WAF integration. Use L4 for raw TCP (database proxies, SMTP, MQTT). Use L7 for HTTP APIs where you need content-based routing, authentication, or DDoS protection.

---

## 2. Global Load Balancing & CDN

### 📖 Definition
Global load balancing routes user requests to the nearest or best-performing data center across geographic regions. CDN (Content Delivery Network) caches static content at edge locations distributed worldwide.

### 💡 Why it exists
Speed of light is a physical constraint. A user in Tokyo hitting a server in Virginia has 150ms of unavoidable network latency. Global load balancing and CDNs solve this by serving content from infrastructure close to the user.

### 🌍 Real-world analogy
CDN is like having copies of a book in bookstores worldwide instead of one central library. A reader in Tokyo gets it from a Tokyo bookstore instantly, not shipped from New York.

### 🔍 Deep explanation
**GeoDNS** — DNS responds with different IP based on client's location:
- Client in EU → EU data center IP
- Client in US → US data center IP
- Client in APAC → APAC data center IP

**Anycast** — multiple servers share the same IP address. BGP routing sends traffic to the "closest" server by routing hops (not geographic distance).

**CDN caching:**
- Static assets: JS, CSS, images — cache at edge for days/months
- API responses: cache with short TTL (60s) for read-heavy, slowly-changing data
- Cache key: URL + Vary headers (Accept-Language, Accept-Encoding)

**CDN cache control:**
```
Cache-Control: public, max-age=31536000, immutable   # 1 year, never changes (hashed filename)
Cache-Control: public, max-age=300, stale-while-revalidate=600  # fresh 5min, serve stale while revalidating
Cache-Control: no-cache, no-store  # never cache (user-specific data)
```

### 💻 Complete working code

**Spring Boot — cache headers for static + dynamic content**
```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        registry.addResourceHandler("/static/**")
            .addResourceLocations("classpath:/static/")
            .setCacheControl(CacheControl.maxAge(365, TimeUnit.DAYS).immutable());
    }
}

@RestController
public class ProductController {

    @GetMapping("/api/products/{id}")
    public ResponseEntity<ProductResponse> getProduct(@PathVariable UUID id) {
        Product product = productService.findById(id);
        return ResponseEntity.ok()
            .cacheControl(CacheControl.maxAge(300, TimeUnit.SECONDS)  // 5 min
                .staleWhileRevalidate(600, TimeUnit.SECONDS)           // serve stale 10 min while revalidating
                .cachePublic())
            .eTag(String.valueOf(product.getVersion()))  // ETag for conditional requests
            .body(ProductResponse.from(product));
    }

    @GetMapping("/api/users/{id}/profile")
    public ResponseEntity<UserProfile> getUserProfile(@PathVariable UUID id) {
        return ResponseEntity.ok()
            .cacheControl(CacheControl.noStore())  // NEVER cache user-specific data at CDN
            .body(userService.getProfile(id));
    }
}
```

**CloudFront configuration (AWS CDN)**
```yaml
# CloudFormation / Terraform for CloudFront
Resources:
  CloudFrontDistribution:
    Type: AWS::CloudFront::Distribution
    Properties:
      DistributionConfig:
        Origins:
          - Id: api-origin
            DomainName: api-alb.us-east-1.elb.amazonaws.com
            CustomOriginConfig:
              HTTPSPort: 443
              OriginProtocolPolicy: https-only
        
        DefaultCacheBehavior:
          TargetOriginId: api-origin
          ViewerProtocolPolicy: redirect-to-https
          CachePolicyId: !Ref ApiCachePolicy
          AllowedMethods: [GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE]
          CachedMethods: [GET, HEAD, OPTIONS]
        
        CacheBehaviors:
          - PathPattern: /api/products/*
            TargetOriginId: api-origin
            CachePolicyId: !Ref ProductsCachePolicy
            ViewerProtocolPolicy: redirect-to-https
            AllowedMethods: [GET, HEAD]
            Compress: true
          
          - PathPattern: /static/*
            TargetOriginId: api-origin
            CachePolicyId: !Ref StaticCachePolicy  # 1 year cache
            ViewerProtocolPolicy: redirect-to-https
            AllowedMethods: [GET, HEAD]
            Compress: true

  ProductsCachePolicy:
    Type: AWS::CloudFront::CachePolicy
    Properties:
      CachePolicyConfig:
        DefaultTTL: 300        # 5 minutes
        MaxTTL: 3600           # 1 hour
        MinTTL: 0
        ParametersInCacheKeyAndForwardedToOrigin:
          EnableAcceptEncodingGzip: true
          HeadersConfig:
            HeaderBehavior: none
          QueryStringsConfig:
            QueryStringBehavior: none
          CookiesConfig:
            CookieBehavior: none
```

### ⚠️ Common mistakes
- **Caching user-specific responses** — CDN serves one user's data to another; always `Cache-Control: no-store` for authenticated endpoints
- **No cache invalidation strategy** — content cached for 1 year but you need to update it; use content-addressable filenames (`app.abc123.js`)
- **Caching error responses** — 500 errors cached at CDN for hours; set short TTL for error responses

### 🎯 Best practices
- Cache static assets with hashed filenames for maximum cache lifetime
- Use `stale-while-revalidate` for API responses — users see cached data while CDN refreshes in background
- Set `Vary: Accept-Encoding` to cache compressed and uncompressed versions separately
- Monitor CDN cache hit ratio target > 90% for static content

### ❓ Interview Q&A
**Q: How does a CDN reduce server load beyond just caching?**
A: CDN reduces load in several ways beyond caching: 1) TLS termination at edge — offloads TLS handshake from origin servers. 2) TCP connection management — CDN maintains persistent connections to origin; multiple edge-to-client requests share one origin connection. 3) DDoS mitigation — edge absorbs attack traffic before it reaches origin. 4) Bandwidth savings — compressed, cached responses served from edge don't count against origin bandwidth. 5) Static content serving — JS/CSS/images never hit your application servers at all.
