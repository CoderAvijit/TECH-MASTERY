# Logging & Monitoring

---

## 1. Structured Logging

### 📖 Definition
Structured logging emits log records as machine-parseable key-value pairs (JSON) instead of free-form strings, enabling downstream tools to filter, aggregate, and alert without regex.

### 💡 Why it exists
Free-text logs break search at scale. Structured logs make every field queryable, correlatable with trace IDs, and ingestible by log management systems (Loki, Elasticsearch, Splunk, CloudWatch Logs Insights).

### 🌍 Real-world analogy
A structured log is a spreadsheet row — every column has a name. A plain-text log is a sticky note — you must read the whole thing to find what you need.

### 🔍 Deep explanation
**Log levels** — TRACE → DEBUG → INFO → WARN → ERROR → FATAL. Production default: INFO. Never log sensitive data (PII, passwords, tokens).

**Logback (Spring Boot default)** — SLF4J API → Logback implementation → Logstash Encoder → JSON output.

**MDC (Mapped Diagnostic Context)** — thread-local key-value store. Add `traceId`, `spanId`, `userId` once at filter level; every log line in that thread auto-includes them.

**Log correlation** — Micrometer Tracing auto-populates MDC with `traceId`/`spanId` when using the `logging.pattern.correlation` property (Spring Boot 3.x).

### ❌ Bad code
```java
// String concatenation — expensive, unstructured, leaks PII
log.info("User " + user.getEmail() + " placed order " + orderId + " for $" + amount);

// Exception swallowed — stack trace lost
try {
    processOrder(order);
} catch (Exception e) {
    log.error("Error"); // no exception param!
}
```

### ✅ Good code
```java
// Structured key-value pairs via SLF4J fluent API (2.0+)
log.atInfo()
   .addKeyValue("userId", user.getId())
   .addKeyValue("orderId", orderId)
   .addKeyValue("amountCents", amountCents)
   .log("Order placed");

// Exception with full stack trace
try {
    processOrder(order);
} catch (OrderException e) {
    log.error("Order processing failed", e); // exception as second arg
}
```

### 💻 Complete working code

**pom.xml dependencies**
```xml
<dependency>
    <groupId>net.logstash.logback</groupId>
    <artifactId>logstash-logback-encoder</artifactId>
    <version>7.4</version>
</dependency>
<!-- Micrometer Tracing auto-populates MDC -->
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-brave</artifactId>
</dependency>
<dependency>
    <groupId>io.zipkin.reporter2</groupId>
    <artifactId>zipkin-reporter-brave</artifactId>
</dependency>
```

**logback-spring.xml**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <springProfile name="!local">
        <!-- JSON output for cloud environments -->
        <appender name="JSON_CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
            <encoder class="net.logstash.logback.encoder.LogstashEncoder">
                <includeMdcKeyName>traceId</includeMdcKeyName>
                <includeMdcKeyName>spanId</includeMdcKeyName>
                <includeMdcKeyName>userId</includeMdcKeyName>
                <includeMdcKeyName>requestId</includeMdcKeyName>
                <customFields>{"app":"order-service","env":"${spring.profiles.active}"}</customFields>
                <throwableConverter class="net.logstash.logback.stacktrace.ShortenedThrowableConverter">
                    <maxDepthPerCause>10</maxDepthPerCause>
                    <rootCauseFirst>true</rootCauseFirst>
                </throwableConverter>
            </encoder>
        </appender>
        <root level="INFO">
            <appender-ref ref="JSON_CONSOLE"/>
        </root>
        <logger name="com.example" level="DEBUG"/>
        <logger name="org.hibernate.SQL" level="DEBUG"/>
    </springProfile>

    <springProfile name="local">
        <!-- Human-readable for local dev -->
        <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
            <encoder>
                <pattern>%d{HH:mm:ss} [%X{traceId:-}] %-5level %logger{36} - %msg%n</pattern>
            </encoder>
        </appender>
        <root level="DEBUG">
            <appender-ref ref="CONSOLE"/>
        </root>
    </springProfile>
</configuration>
```

**MDC Filter — inject request context**
```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class MdcLoggingFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {
        String requestId = Optional
            .ofNullable(request.getHeader("X-Request-ID"))
            .orElse(UUID.randomUUID().toString());

        MDC.put("requestId", requestId);
        MDC.put("httpMethod", request.getMethod());
        MDC.put("uri", request.getRequestURI());

        // userId populated after authentication in security filter
        response.setHeader("X-Request-ID", requestId);

        try {
            filterChain.doFilter(request, response);
        } finally {
            MDC.clear(); // MUST clear to prevent thread pool leakage
        }
    }
}
```

**Security context propagation to MDC**
```java
@Component
public class SecurityMdcFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain)
            throws ServletException, IOException {
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        if (auth instanceof JwtAuthenticationToken token) {
            MDC.put("userId", token.getName());
            MDC.put("roles", token.getAuthorities().stream()
                .map(GrantedAuthority::getAuthority)
                .collect(Collectors.joining(",")));
        }
        chain.doFilter(request, response);
    }

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) {
        return request.getRequestURI().startsWith("/actuator");
    }
}
```

**Service with structured logging**
```java
@Service
@Slf4j
public class OrderService {

    public Order placeOrder(PlaceOrderCommand cmd) {
        log.atInfo()
           .addKeyValue("customerId", cmd.customerId())
           .addKeyValue("itemCount", cmd.items().size())
           .log("Placing order");

        long start = System.currentTimeMillis();
        try {
            Order order = processOrder(cmd);
            log.atInfo()
               .addKeyValue("orderId", order.getId())
               .addKeyValue("durationMs", System.currentTimeMillis() - start)
               .addKeyValue("status", order.getStatus())
               .log("Order placed successfully");
            return order;
        } catch (InsufficientInventoryException e) {
            log.atWarn()
               .addKeyValue("customerId", cmd.customerId())
               .addKeyValue("productId", e.getProductId())
               .addKeyValue("requested", e.getRequested())
               .addKeyValue("available", e.getAvailable())
               .log("Insufficient inventory");
            throw e;
        } catch (Exception e) {
            log.error("Unexpected error placing order for customer {}", cmd.customerId(), e);
            throw e;
        }
    }
}
```

**application.yml — Spring Boot 3 logging config**
```yaml
logging:
  level:
    root: INFO
    com.example: DEBUG
    org.springframework.security: WARN
  pattern:
    correlation: "[${spring.application.name:},%X{traceId:-},%X{spanId:-}]"
  include-application-name: false  # handled by logstash encoder customFields

management:
  tracing:
    sampling:
      probability: 1.0  # 100% in dev; use 0.1 in prod
```

### ⚠️ Common mistakes
- **MDC not cleared** — thread pool reuse leaks previous request's MDC into next request
- **Logging in tight loops** — `log.debug()` in a loop with thousands of iterations; use `log.isDebugEnabled()` guard or move outside loop
- **Exception message only** — `log.error(e.getMessage())` loses stack trace; always pass exception as second arg
- **PII in logs** — email, SSN, card number, tokens — use masking or omit
- **Log level abuse** — noisy DEBUG in production, WARN for expected business events; align level to severity

### 🔄 Version evolution
| Era | Approach |
|-----|----------|
| Pre-2010 | log4j 1.x, properties config, plaintext |
| 2010s | SLF4J + Logback, XML config, MDC |
| 2018+ | Logstash encoder, JSON logs, ELK |
| 2021+ | OpenTelemetry log format, trace correlation |
| 2023 (SB 3.x) | `logging.pattern.correlation`, Micrometer Tracing auto-MDC, OTLP log export |

### 🎯 Best practices
- Always log at service boundaries (entry + exit with duration)
- Include `orderId`, `userId`, `traceId` in every business log
- Use log sampling for high-volume DEBUG (e.g., only log 1% of requests at DEBUG)
- Never log request bodies wholesale — they may contain PII
- Set `WARN` for noisy frameworks (`org.hibernate`, `com.zaxxer.hikari`)
- Use structured `addKeyValue()` fluent API over parameterized `{}` placeholders for richer fields

### ❓ Interview Q&A
**Q: What is MDC and why must it be cleared?**
A: MDC (Mapped Diagnostic Context) is a thread-local map. Servlet containers reuse threads from a pool — if MDC isn't cleared in a `finally` block, the next request on that thread inherits stale data (wrong userId, requestId), causing log correlation bugs.

**Q: How does Micrometer Tracing integrate with logging?**
A: It automatically writes `traceId` and `spanId` into MDC at span start/end using a `CurrentTraceContext` implementation (Brave or OTel). The logback encoder reads those MDC keys and includes them in every JSON log line, enabling log-to-trace correlation in Grafana.

**Q: When would you use WARN vs ERROR?**
A: WARN — expected failure paths, retry-able situations, degraded operation (circuit open, cache miss). ERROR — unexpected failures requiring investigation, exceptions that break request processing, data integrity issues. FATAL (rare) — startup failure preventing application launch.

---

## 2. Application Metrics with Micrometer

### 📖 Definition
Micrometer is a vendor-neutral application metrics facade (similar to SLF4J for logging) that exports dimensional metrics to monitoring systems: Prometheus, Datadog, CloudWatch, InfluxDB, and others.

### 💡 Why it exists
Without metrics, you're flying blind. Micrometer provides a single API regardless of your monitoring backend. Spring Boot auto-configures JVM, HTTP, DB pool, and Kafka metrics out of the box.

### 🌍 Real-world analogy
Micrometer is the instrument panel of an aircraft — it reads engine RPM, altitude, airspeed from the actual sensors (JVM, HTTP, DB) and displays them on whatever cockpit display (Prometheus, Datadog) you have installed.

### 🔍 Deep explanation
**Meter types:**
- `Counter` — monotonically increasing count (requests served, errors, events published)
- `Gauge` — current point-in-time value (queue size, cache size, active sessions)
- `Timer` — latency distribution (P50/P95/P99/MAX) + count + total time
- `DistributionSummary` — distribution of values (payload size, batch size)
- `LongTaskTimer` — measures in-progress long-running tasks

**Tags (dimensions)** — key-value metadata that enable slice-and-dice in queries: `service`, `status`, `endpoint`, `region`.

**Prometheus scrape model** — Prometheus polls `/actuator/prometheus` every 15s, pulls all metrics. Spring Boot auto-configures this endpoint.

### ❌ Bad code
```java
// Creating new meter on every call — memory leak, cardinality explosion
public void processOrder(String orderId) {
    // WRONG: unique tag value per call = unbounded metric series
    Metrics.counter("orders", "orderId", orderId).increment();
}

// Not recording failures
public void callExternalApi() {
    Timer timer = Timer.builder("api.calls").register(registry);
    timer.record(() -> externalApiClient.call()); // exceptions not counted
}
```

### ✅ Good code
```java
@Component
public class OrderMetrics {

    private final Counter ordersPlaced;
    private final Counter ordersFailed;
    private final Timer orderProcessingTimer;
    private final AtomicInteger pendingOrders;

    public OrderMetrics(MeterRegistry registry) {
        this.ordersPlaced = Counter.builder("orders.placed")
            .description("Total orders successfully placed")
            .tag("service", "order-service")
            .register(registry);

        this.ordersFailed = Counter.builder("orders.failed")
            .description("Total orders that failed")
            .tag("service", "order-service")
            .register(registry);

        this.orderProcessingTimer = Timer.builder("order.processing.duration")
            .description("Order processing latency")
            .publishPercentiles(0.5, 0.95, 0.99)
            .publishPercentileHistogram()  // enables Prometheus histogram
            .sla(Duration.ofMillis(500), Duration.ofSeconds(1))
            .register(registry);

        this.pendingOrders = registry.gauge("orders.pending",
            new AtomicInteger(0));
    }

    public void recordOrderPlaced(String channel) {
        ordersPlaced.increment(Tags.of("channel", channel));
    }

    public void recordOrderFailed(String reason) {
        ordersFailed.increment(Tags.of("reason", reason));
    }

    public <T> T timeOrderProcessing(Supplier<T> supplier) {
        return orderProcessingTimer.record(supplier);
    }
}
```

### 💻 Complete working code

**Custom metrics in service layer**
```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;
    private final OrderMetrics metrics;
    private final MeterRegistry registry;

    public Order placeOrder(PlaceOrderCommand cmd) {
        return metrics.timeOrderProcessing(() -> {
            try {
                Order order = doPlaceOrder(cmd);
                metrics.recordOrderPlaced(cmd.channel());
                return order;
            } catch (Exception e) {
                metrics.recordOrderFailed(e.getClass().getSimpleName());
                throw e;
            }
        });
    }

    // @Timed annotation alternative — declarative
    @Timed(value = "inventory.check", percentiles = {0.5, 0.95, 0.99})
    public boolean checkInventory(Long productId, int quantity) {
        return inventoryRepository.isAvailable(productId, quantity);
    }
}
```

**Gauge for live queue depth**
```java
@Component
public class QueueDepthMonitor {

    public QueueDepthMonitor(MeterRegistry registry,
                              OrderRepository orderRepository) {
        Gauge.builder("orders.queue.depth", orderRepository,
                repo -> repo.countByStatus(OrderStatus.PENDING))
            .description("Number of orders waiting to be processed")
            .register(registry);
    }
}
```

**Custom HealthIndicator + metrics**
```java
@Component
public class PaymentGatewayHealthIndicator implements HealthIndicator {

    private final PaymentGatewayClient client;
    private final MeterRegistry registry;

    @Override
    public Health health() {
        Timer.Sample sample = Timer.start(registry);
        try {
            boolean healthy = client.ping();
            sample.stop(Timer.builder("payment.gateway.ping")
                .tag("result", "success")
                .register(registry));
            return healthy ? Health.up().build() : Health.down().build();
        } catch (Exception e) {
            sample.stop(Timer.builder("payment.gateway.ping")
                .tag("result", "failure")
                .register(registry));
            return Health.down(e).build();
        }
    }
}
```

**application.yml**
```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,metrics
  metrics:
    export:
      prometheus:
        enabled: true
    tags:
      application: ${spring.application.name}
      environment: ${spring.profiles.active:default}
    distribution:
      percentiles-histogram:
        http.server.requests: true
      percentiles:
        http.server.requests: 0.5, 0.95, 0.99
      slo:
        http.server.requests: 100ms, 500ms, 1s
  endpoint:
    health:
      show-details: when-authorized
      show-components: always
```

**Prometheus scrape config**
```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'order-service'
    metrics_path: '/actuator/prometheus'
    scrape_interval: 15s
    static_configs:
      - targets: ['order-service:8080']
    relabel_configs:
      - source_labels: [__address__]
        target_label: instance
```

**Key PromQL queries**
```promql
# Request rate per endpoint
rate(http_server_requests_seconds_count{application="order-service"}[5m])

# Error rate
rate(http_server_requests_seconds_count{status=~"5.."}[5m]) /
rate(http_server_requests_seconds_count[5m])

# P95 latency
histogram_quantile(0.95,
  rate(http_server_requests_seconds_bucket{application="order-service"}[5m]))

# JVM heap usage %
jvm_memory_used_bytes{area="heap"} / jvm_memory_max_bytes{area="heap"}

# HikariCP pool saturation
hikaricp_connections_active / hikaricp_connections_max

# Orders placed per minute
rate(orders_placed_total[1m]) * 60
```

### ⚠️ Common mistakes
- **High-cardinality tags** — using userId, orderId, IP as tag values creates millions of metric series, crashing Prometheus
- **Missing percentile histogram** — without `publishPercentileHistogram()`, Prometheus can't compute quantiles server-side with `histogram_quantile()`
- **Gauge with mutable lambda** — capturing non-thread-safe mutable state in gauge supplier causes races
- **Not tagging with environment** — can't distinguish prod vs staging metrics without `environment` tag

### 🎯 Best practices
- Tag with low-cardinality dimensions only: `status`, `method`, `endpoint pattern` (not raw URI), `region`
- Use `Timer.Sample` for manual timing with start/stop around try/catch blocks
- Export percentile histograms for SLO dashboards
- Set SLO boundaries (100ms, 500ms, 1s) for HTTP timers — enables error budget tracking
- Keep metric names in snake_case with unit suffix: `order_processing_duration_seconds`

### ❓ Interview Q&A
**Q: Difference between Counter and Gauge?**
A: Counter is always increasing (reset only on restart) — use for events like requests, errors, orders. Gauge is a current point-in-time reading that can go up or down — use for queue depth, connection pool size, memory usage. Never use Counter for something that decreases.

**Q: What is high cardinality and why is it dangerous?**
A: Cardinality is the number of unique tag value combinations. A tag like `userId` with 1M users creates 1M metric series per metric — Prometheus stores each series separately, causing memory exhaustion and slow queries. Keep tags to dimensions with <100 distinct values.

---

## 3. Alerting

### 📖 Definition
Alerting is the automatic detection of anomalies or threshold breaches in metrics/logs and notifying on-call engineers via PagerDuty, Slack, email, or SMS.

### 💡 Why it exists
You can't watch dashboards 24/7. Alerts encode your SLOs (Service Level Objectives) into rules that fire when error rate, latency, or availability breach thresholds — enabling rapid incident response.

### 🌍 Real-world analogy
Alerting is a smoke detector. You don't watch your house constantly — the detector watches for you and only wakes you when something is wrong.

### 🔍 Deep explanation
**Alert anatomy:**
- **Expr** — PromQL condition
- **For** — duration condition must hold before firing (prevents flapping on transient spikes)
- **Labels** — route to correct receiver (team, severity)
- **Annotations** — human-readable summary, runbook URL

**Alert routing:** Prometheus → Alertmanager → receiver (PagerDuty P1, Slack #alerts, email).

**Alertmanager features:** grouping (batch related alerts into one notification), inhibition (suppress child alerts when parent fires), silences (maintenance window).

**SLO-based alerting (Google SRE):** Alert on burn rate of error budget rather than raw error rate. Burn rate = actual error rate / SLO error rate. Burn rate > 14.4 over 1h = fire P1 (burns 1 month budget in 2 days).

### 💻 Complete working code

**Prometheus alert rules**
```yaml
# alerts/order-service.yml
groups:
  - name: order-service-slo
    interval: 1m
    rules:
      # High error rate — SLO burn rate
      - alert: HighErrorBurnRate
        expr: |
          (
            rate(http_server_requests_seconds_count{
              application="order-service", status=~"5.."
            }[1h]) /
            rate(http_server_requests_seconds_count{
              application="order-service"
            }[1h])
          ) > 0.001 * 14.4
        for: 5m
        labels:
          severity: critical
          team: platform
        annotations:
          summary: "Order service high error burn rate"
          description: "Error rate {{ $value | humanizePercentage }} exceeds 1h burn rate threshold"
          runbook: "https://wiki.example.com/runbooks/order-service-errors"

      # P99 latency breach
      - alert: HighP99Latency
        expr: |
          histogram_quantile(0.99,
            rate(http_server_requests_seconds_bucket{
              application="order-service"
            }[5m])
          ) > 2.0
        for: 5m
        labels:
          severity: warning
          team: platform
        annotations:
          summary: "Order service P99 latency high"
          description: "P99 latency is {{ $value }}s (threshold: 2s)"

      # Service down
      - alert: OrderServiceDown
        expr: up{job="order-service"} == 0
        for: 1m
        labels:
          severity: critical
          team: platform
        annotations:
          summary: "Order service is down"

      # High JVM heap
      - alert: HighJvmHeapUsage
        expr: |
          jvm_memory_used_bytes{area="heap", application="order-service"} /
          jvm_memory_max_bytes{area="heap", application="order-service"} > 0.85
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "JVM heap usage above 85%"

      # DB connection pool exhausted
      - alert: DbPoolExhausted
        expr: |
          hikaricp_connections_active{application="order-service"} /
          hikaricp_connections_max{application="order-service"} > 0.9
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "HikariCP connection pool > 90% utilized"

      # Kafka consumer lag
      - alert: KafkaConsumerLagHigh
        expr: |
          kafka_consumer_group_lag{
            group="order-service-consumer",
            topic="orders"
          } > 10000
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Kafka consumer lag exceeding 10k messages"
```

**Alertmanager config**
```yaml
# alertmanager.yml
global:
  resolve_timeout: 5m
  pagerduty_url: 'https://events.pagerduty.com/v2/enqueue'
  slack_api_url: 'https://hooks.slack.com/services/YOUR/WEBHOOK/URL'

route:
  group_by: ['alertname', 'application']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  receiver: 'slack-default'
  routes:
    - match:
        severity: critical
      receiver: 'pagerduty-critical'
      continue: true  # also send to Slack
    - match:
        severity: critical
      receiver: 'slack-critical'
    - match:
        severity: warning
      receiver: 'slack-warnings'

receivers:
  - name: 'pagerduty-critical'
    pagerduty_configs:
      - service_key: '<pagerduty-integration-key>'
        description: '{{ range .Alerts }}{{ .Annotations.summary }}{{ end }}'
        details:
          runbook: '{{ (index .Alerts 0).Annotations.runbook }}'

  - name: 'slack-critical'
    slack_configs:
      - channel: '#alerts-critical'
        title: ':fire: {{ .GroupLabels.alertname }}'
        text: |
          *Alert:* {{ (index .Alerts 0).Annotations.summary }}
          *Description:* {{ (index .Alerts 0).Annotations.description }}
          *Runbook:* {{ (index .Alerts 0).Annotations.runbook }}

  - name: 'slack-warnings'
    slack_configs:
      - channel: '#alerts-warnings'
        title: ':warning: {{ .GroupLabels.alertname }}'
        text: '{{ (index .Alerts 0).Annotations.summary }}'

  - name: 'slack-default'
    slack_configs:
      - channel: '#alerts'

inhibit_rules:
  - source_match:
      alertname: 'OrderServiceDown'
    target_match_re:
      alertname: 'High.*'
    equal: ['application']
```

### ⚠️ Common mistakes
- **No `for` duration** — alert fires on single data point; transient spike = false alarm
- **Too many alerts** — alert fatigue causes engineers to ignore all alerts; only alert on actionable conditions
- **Alerting on symptoms not causes** — alert on error rate (symptom), not JVM heap (cause) unless it's an SLO signal
- **Missing runbook links** — on-call engineer can't act without knowing what to do

### 🎯 Best practices
- Alert on SLO error budget burn rate, not raw thresholds
- Every alert must be actionable and have a runbook
- Use `for: 5m` or longer to prevent flapping
- Group related alerts to prevent notification storms
- Inhibit child alerts when parent (service down) fires
- Test alert rules with `promtool check rules alerts.yml`

### ❓ Interview Q&A
**Q: What is an SLO and how do you alert on it?**
A: An SLO (Service Level Objective) is a target for reliability (e.g., 99.9% of requests succeed within 500ms). You alert on error budget burn rate: if you're consuming your monthly error budget 14.4x faster than normal over 1 hour, fire a critical alert — you'd exhaust the budget in 2 days. This is better than raw thresholds which don't account for traffic volume.

**Q: What is Alertmanager inhibition?**
A: Inhibition silences lower-severity alerts when a higher-severity alert is firing for the same service. If `OrderServiceDown` is firing, there's no value in also notifying about `HighErrorRate` for the same service — the root cause is already known. Inhibition prevents alert storms.

---

## 4. Log Aggregation with Loki

### 📖 Definition
Loki is a horizontally-scalable, highly-available log aggregation system by Grafana Labs. Unlike Elasticsearch, it indexes only labels (not log content), making it cost-effective at scale.

### 💡 Why it exists
Distributed microservices produce logs across dozens of pods. Loki aggregates them into one queryable store, correlated with traces and metrics in Grafana.

### 🌍 Real-world analogy
Loki is like a library that only indexes book covers (labels) and stores the full text (log content) in cheap shelving. Elasticsearch indexes every word in every book — powerful but expensive.

### 🔍 Deep explanation
**Loki architecture:**
- **Promtail** (or Alloy) — log shipper running as DaemonSet, tails container logs, adds pod labels
- **Loki** — receives log streams, stores compressed chunks in S3/GCS
- **Grafana** — LogQL query UI with live tail, log-to-trace correlation

**Labels strategy** — low-cardinality only: `app`, `namespace`, `pod`, `environment`. High-cardinality fields (userId, orderId) go in log line content, not labels.

**LogQL** — Loki's query language. Two parts: log stream selector `{app="order-service"}` + pipeline `|= "ERROR" | json | duration > 1s`.

### 💻 Complete working code

**Promtail config (K8s DaemonSet)**
```yaml
# promtail-config.yml
server:
  http_listen_port: 9080

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: kubernetes-pods
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_label_app]
        target_label: app
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
      - source_labels: [__meta_kubernetes_pod_name]
        target_label: pod
      - source_labels: [__meta_kubernetes_pod_container_name]
        target_label: container
    pipeline_stages:
      - json:
          expressions:
            level: level
            traceId: traceId
            message: message
      - labels:
          level:
          traceId:
      - output:
          source: message
```

**LogQL queries**
```logql
# All ERROR logs for order-service
{app="order-service"} |= "ERROR"

# Parse JSON and filter by field
{app="order-service"} | json | level="ERROR" | orderId != ""

# Count errors per minute
count_over_time({app="order-service"} |= "ERROR" [1m])

# P95 duration from structured logs
quantile_over_time(0.95,
  {app="order-service"} | json | unwrap durationMs [5m]
)

# Find slow requests
{app="order-service"} | json | durationMs > 1000

# Trace correlation — find all logs for a trace
{namespace="production"} | json | traceId="abc123def456"

# Error rate as percentage
(
  count_over_time({app="order-service"} | json | level="ERROR" [5m])
  /
  count_over_time({app="order-service"}[5m])
) * 100
```

**Grafana dashboard panel — log panel**
```json
{
  "type": "logs",
  "title": "Order Service Error Logs",
  "targets": [{
    "expr": "{app=\"order-service\"} | json | level=\"ERROR\"",
    "datasource": {"type": "loki"}
  }],
  "options": {
    "showTime": true,
    "sortOrder": "Descending",
    "wrapLogMessage": true,
    "dedupStrategy": "none"
  }
}
```

**Grafana Explore — log to trace correlation**
```
# In Grafana Explore:
# 1. Query Loki: {app="order-service"} | json | level="ERROR"
# 2. Click on a log line with traceId field
# 3. "Open in Tempo" button appears → full trace visualization
```

### ⚠️ Common mistakes
- **High-cardinality labels** — `userId` or `requestId` as Loki labels create billions of streams, crashing Loki
- **Querying without label selector** — `{} |= "error"` scans ALL logs; always specify `{app="..."}` first
- **Not using JSON pipeline** — `|= "userId=123"` is substring match; `| json | userId="123"` is field extraction — much faster
- **Missing traceId in logs** — can't correlate logs to traces without traceId field

### 🎯 Best practices
- Keep label count under 10; add fields to log content not labels
- Use JSON log format — Loki JSON pipeline is fastest
- Include `traceId`, `spanId` in every log line for trace correlation
- Use `unwrap` for extracting numeric values for metric queries from logs
- Set retention per label (30d for prod, 7d for dev) to control storage cost

### ❓ Interview Q&A
**Q: How does Loki differ from Elasticsearch/ELK?**
A: Loki indexes only labels (stream selectors), not log content. Content is stored compressed and searched with grep-like operations. This makes Loki 10x cheaper at scale but slower for arbitrary full-text search. ELK indexes every token — fast for unstructured search but expensive. For structured JSON logs with known fields, Loki's JSON pipeline is competitive.

**Q: What's log-to-trace correlation and how does it work?**
A: Micrometer Tracing writes `traceId`/`spanId` to MDC; Logstash encoder includes them in JSON logs; Promtail promotes `traceId` to a Loki label. In Grafana, clicking a log line with a `traceId` automatically queries Tempo for that trace, enabling seamless switch from log → full distributed trace.

---

## 5. Distributed Tracing Integration

*(See Distributed-Tracing.md for full deep-dive — this section covers monitoring integration.)*

### 💻 Grafana Tempo + Loki + Prometheus — Unified Observability

**Grafana datasource provisioning**
```yaml
# grafana/provisioning/datasources/datasources.yml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    url: http://prometheus:9090
    isDefault: true

  - name: Loki
    type: loki
    url: http://loki:3100
    jsonData:
      derivedFields:
        - datasourceUid: tempo
          matcherRegex: '"traceId":"([a-f0-9]+)"'
          name: TraceID
          url: '$${__value.raw}'  # opens in Tempo

  - name: Tempo
    type: tempo
    uid: tempo
    url: http://tempo:3200
    jsonData:
      tracesToLogsV2:
        datasourceUid: loki
        filterByTraceID: true
        customQuery: true
        query: '{app="${__span.tags.service.name}"} | json | traceId="${__trace.traceId}"'
      serviceMap:
        datasourceUid: prometheus
```

**Full observability docker-compose**
```yaml
version: '3.8'

services:
  # Application
  order-service:
    image: order-service:latest
    ports: ["8080:8080"]
    environment:
      MANAGEMENT_ZIPKIN_TRACING_ENDPOINT: http://tempo:9411/api/v2/spans
    labels:
      - "prometheus.io/scrape=true"
      - "prometheus.io/path=/actuator/prometheus"
      - "prometheus.io/port=8080"

  # Metrics
  prometheus:
    image: prom/prometheus:v2.50.0
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - ./alerts:/etc/prometheus/alerts
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=15d'
    ports: ["9090:9090"]

  alertmanager:
    image: prom/alertmanager:v0.27.0
    volumes:
      - ./alertmanager.yml:/etc/alertmanager/alertmanager.yml
    ports: ["9093:9093"]

  # Logs
  loki:
    image: grafana/loki:2.9.0
    command: -config.file=/etc/loki/local-config.yaml
    ports: ["3100:3100"]

  promtail:
    image: grafana/promtail:2.9.0
    volumes:
      - /var/log:/var/log:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - ./promtail-config.yml:/etc/promtail/config.yml
    command: -config.file=/etc/promtail/config.yml

  # Traces
  tempo:
    image: grafana/tempo:2.4.0
    command: ["-config.file=/etc/tempo.yaml"]
    volumes:
      - ./tempo.yaml:/etc/tempo.yaml
    ports:
      - "3200:3200"   # Tempo UI/API
      - "9411:9411"   # Zipkin ingest

  # Visualization
  grafana:
    image: grafana/grafana:10.3.0
    ports: ["3000:3000"]
    environment:
      GF_AUTH_ANONYMOUS_ENABLED: "true"
      GF_AUTH_ANONYMOUS_ORG_ROLE: "Admin"
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning
```

### ❓ Interview Q&A
**Q: What are the three pillars of observability and how do they connect?**
A: Metrics (Prometheus/Micrometer) — aggregated numerical data for dashboards and alerts. Logs (Loki) — detailed event records for debugging. Traces (Tempo/Zipkin) — request flow across services for latency analysis. They connect via `traceId`: metrics alert you, logs give context, traces show you exactly which service/span caused the issue. Grafana ties all three into a unified interface.

**Q: Explain the difference between monitoring and observability.**
A: Monitoring is about watching known failure modes (is CPU above 80%?). Observability is about understanding arbitrary system state from external outputs (metrics, logs, traces) without modifying the system — including failures you didn't anticipate. Observability enables asking new questions about system behavior without deploying new instrumentation.
