# Grafana — Complete Guide

## Table of Contents
1. [What is Grafana](#1-what-is-grafana)
2. [Prometheus and Metrics Collection](#2-prometheus-and-metrics-collection)
3. [Spring Boot Metrics with Micrometer](#3-spring-boot-metrics-with-micrometer)
4. [Grafana Dashboards](#4-grafana-dashboards)
5. [Alerting](#5-alerting)
6. [Grafana Loki — Log Aggregation](#6-grafana-loki--log-aggregation)
7. [Grafana Tempo — Distributed Tracing](#7-grafana-tempo--distributed-tracing)
8. [LGTM Stack Setup](#8-lgtm-stack-setup)
9. [Common Mistakes](#9-common-mistakes)
10. [Best Practices](#10-best-practices)
11. [Interview Q&A](#11-interview-qa)

---

## 1. What is Grafana

### 📖 Definition
Grafana is an open-source analytics and monitoring platform. It connects to data sources (Prometheus, Loki, Tempo, Elasticsearch, CloudWatch) and provides dashboards, alerting, and visualization for metrics, logs, and traces.

### 💡 Why it exists
In microservices, understanding system behavior requires looking at three "observability pillars" together: metrics (Prometheus), logs (Loki), and traces (Tempo). Grafana unifies all three in one UI, allowing operators to correlate a spike in error rate (metrics), find the error logs (Loki), and trace the failing request across services (Tempo).

### 🌍 Real-world analogy
Grafana is like the cockpit dashboard of an aircraft. Instead of scattered instruments across multiple panels, the cockpit brings everything together: altitude (metrics), flight log (logs), GPS track (traces). The pilot (operator) can see the full picture in one place and be alerted immediately when something goes wrong.

---

## 2. Prometheus and Metrics Collection

### 📖 Definition
Prometheus is an open-source monitoring system that scrapes metrics from instrumented applications via HTTP, stores them as time series, and provides a powerful query language (PromQL).

### 🔍 Deep explanation

**Prometheus architecture:**
```
Spring Boot Apps
  └── /actuator/prometheus  ← metrics endpoint (pull model)
        ↑ scrape every 15s
Prometheus Server
  └── stores time-series data
        ↓ query
Grafana Dashboard (via PromQL)
Alertmanager (fire alerts)
```

**PromQL examples:**
```promql
# Request rate per endpoint (last 5 min)
rate(http_server_requests_seconds_count{application="order-service"}[5m])

# Error rate (%)
100 * sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
  / sum(rate(http_server_requests_seconds_count[5m]))

# 95th percentile latency
histogram_quantile(0.95, 
  sum(rate(http_server_requests_seconds_bucket[5m])) by (le, uri))

# JVM heap usage (%)
100 * jvm_memory_used_bytes{area="heap"} / jvm_memory_max_bytes{area="heap"}

# Active DB connections
hikaricp_connections_active{application="order-service"}

# Kafka consumer lag
kafka_consumer_fetch_manager_records_lag{group="order-service"}
```

**Prometheus scrape config:**
```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'spring-boot-services'
    metrics_path: '/actuator/prometheus'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
        action: replace
        target_label: __metrics_path__
        regex: (.+)
      - source_labels: [__meta_kubernetes_namespace, __meta_kubernetes_pod_name]
        action: replace
        separator: "/"
        target_label: instance
```

---

## 3. Spring Boot Metrics with Micrometer

### 💻 Complete working code

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, prometheus, metrics
  metrics:
    tags:
      application: ${spring.application.name}
      environment: ${SPRING_PROFILES_ACTIVE:dev}
      version: ${APP_VERSION:unknown}
    distribution:
      percentiles-histogram:
        http.server.requests: true      # enables histogram for latency percentiles
        spring.data.repository.invocations: true
      percentiles:
        http.server.requests: 0.5, 0.9, 0.95, 0.99
      slo:
        http.server.requests: 100ms, 500ms, 1s  # SLO buckets for compliance
```

**Custom metrics:**
```java
@Service
@RequiredArgsConstructor
public class OrderService {
    
    private final MeterRegistry meterRegistry;
    private final Counter ordersCreatedCounter;
    private final Counter ordersFailedCounter;
    private final Timer orderProcessingTimer;
    private final AtomicInteger activeOrdersGauge;
    
    @PostConstruct
    public void initMetrics() {
        // Counter — monotonically increasing
        ordersCreatedCounter = Counter.builder("orders.created.total")
            .description("Total orders created")
            .tags("service", "order-service")
            .register(meterRegistry);
        
        ordersFailedCounter = Counter.builder("orders.failed.total")
            .description("Total orders that failed")
            .tag("service", "order-service")
            .register(meterRegistry);
        
        // Timer — measures duration + count + rate
        orderProcessingTimer = Timer.builder("orders.processing.duration")
            .description("Order processing time")
            .publishPercentiles(0.5, 0.9, 0.99)
            .publishPercentileHistogram()
            .sla(Duration.ofMillis(500), Duration.ofSeconds(1))
            .register(meterRegistry);
        
        // Gauge — current value (can go up and down)
        activeOrdersGauge = new AtomicInteger(0);
        Gauge.builder("orders.active", activeOrdersGauge, AtomicInteger::get)
            .description("Currently active orders")
            .register(meterRegistry);
        
        // Distribution summary — for non-time values (sizes, amounts)
        DistributionSummary.builder("orders.amount")
            .description("Order amount distribution")
            .baseUnit("USD")
            .publishPercentileHistogram()
            .register(meterRegistry);
    }
    
    @Timed(value = "orders.create", description = "Time to create an order")
    public Order createOrder(CreateOrderRequest request) {
        return orderProcessingTimer.record(() -> {
            activeOrdersGauge.incrementAndGet();
            try {
                Order order = buildAndSaveOrder(request);
                ordersCreatedCounter.increment();
                
                meterRegistry.summary("orders.amount")
                    .record(order.getTotal().doubleValue());
                
                return order;
            } catch (Exception ex) {
                ordersFailedCounter.increment(Tags.of(
                    "reason", ex.getClass().getSimpleName()));
                throw ex;
            } finally {
                activeOrdersGauge.decrementAndGet();
            }
        });
    }
}
```

---

## 4. Grafana Dashboards

### 🔍 Deep explanation

**Key panels for a Spring Boot service dashboard:**

```json
// Dashboard JSON structure (simplified)
{
  "title": "Order Service Dashboard",
  "panels": [
    {
      "title": "Request Rate",
      "type": "graph",
      "targets": [{
        "expr": "sum(rate(http_server_requests_seconds_count{application='order-service'}[5m])) by (uri)"
      }]
    },
    {
      "title": "Error Rate %",
      "type": "stat",
      "targets": [{
        "expr": "100 * sum(rate(http_server_requests_seconds_count{application='order-service',status=~'5..'}[5m])) / sum(rate(http_server_requests_seconds_count{application='order-service'}[5m]))"
      }],
      "thresholds": [
        {"value": 0, "color": "green"},
        {"value": 1, "color": "yellow"},
        {"value": 5, "color": "red"}
      ]
    },
    {
      "title": "P99 Latency",
      "type": "graph",
      "targets": [{
        "expr": "histogram_quantile(0.99, sum(rate(http_server_requests_seconds_bucket{application='order-service'}[5m])) by (le, uri))"
      }]
    },
    {
      "title": "JVM Heap Usage",
      "type": "graph",
      "targets": [{
        "expr": "jvm_memory_used_bytes{application='order-service', area='heap'} / jvm_memory_max_bytes{application='order-service', area='heap'}"
      }]
    },
    {
      "title": "DB Connection Pool",
      "type": "graph",
      "targets": [
        {"expr": "hikaricp_connections_active{application='order-service'}", "legendFormat": "Active"},
        {"expr": "hikaricp_connections_idle{application='order-service'}", "legendFormat": "Idle"},
        {"expr": "hikaricp_connections_pending{application='order-service'}", "legendFormat": "Pending"}
      ]
    },
    {
      "title": "Kafka Consumer Lag",
      "type": "graph",
      "targets": [{
        "expr": "kafka_consumer_fetch_manager_records_lag{group='order-service'}"
      }]
    }
  ]
}
```

**Use Grafana provisioning for GitOps:**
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
    
  - name: Tempo
    type: tempo
    url: http://tempo:3200
    jsonData:
      lokiSearch:
        datasourceUid: loki-uid  # enables trace → logs correlation
      tracesToLogs:
        datasourceUid: loki-uid
        tags: ['traceId']

# grafana/provisioning/dashboards/dashboards.yml
apiVersion: 1
providers:
  - name: default
    folder: ''
    type: file
    options:
      path: /etc/grafana/dashboards  # mount dashboard JSONs here
```

---

## 5. Alerting

### 💻 Complete working code

```yaml
# Prometheus alerting rules
groups:
  - name: order-service-alerts
    interval: 30s
    rules:
      # High error rate
      - alert: HighErrorRate
        expr: |
          100 * sum(rate(http_server_requests_seconds_count{application="order-service",status=~"5.."}[5m]))
          / sum(rate(http_server_requests_seconds_count{application="order-service"}[5m])) > 5
        for: 5m
        labels:
          severity: critical
          team: backend
        annotations:
          summary: "High error rate on {{ $labels.application }}"
          description: "Error rate is {{ $value }}% for the last 5 minutes"
          runbook: "https://runbooks.example.com/high-error-rate"
          
      # High latency
      - alert: HighLatency
        expr: |
          histogram_quantile(0.99, sum(rate(http_server_requests_seconds_bucket{application="order-service"}[5m])) by (le)) > 2
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "P99 latency is high: {{ $value }}s"
          
      # Kafka lag
      - alert: KafkaConsumerLagHigh
        expr: |
          kafka_consumer_fetch_manager_records_lag{group="order-service"} > 10000
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Kafka consumer lag is {{ $value }} for group {{ $labels.group }}"
          
      # Pod down
      - alert: ServiceDown
        expr: up{job="spring-boot-services", application="order-service"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Order service is down"
```

**Alertmanager routing:**
```yaml
# alertmanager.yml
route:
  group_by: ['alertname', 'application']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  receiver: 'slack-default'
  routes:
    - match:
        severity: critical
      receiver: 'pagerduty-oncall'
    - match:
        severity: warning
      receiver: 'slack-alerts'

receivers:
  - name: 'pagerduty-oncall'
    pagerduty_configs:
      - routing_key: ${PAGERDUTY_KEY}
        
  - name: 'slack-alerts'
    slack_configs:
      - api_url: ${SLACK_WEBHOOK_URL}
        channel: '#alerts'
        text: '{{ .CommonAnnotations.summary }}'
```

---

## 6. Grafana Loki — Log Aggregation

### 📖 Definition
Loki is Grafana's log aggregation system — "like Prometheus, but for logs." It stores log streams indexed by labels (not full text), making it efficient and cheap compared to Elasticsearch.

### 💻 Complete working code

```yaml
# docker-compose.yml — Loki setup
services:
  loki:
    image: grafana/loki:2.9.0
    ports:
      - "3100:3100"
    volumes:
      - ./loki-config.yml:/etc/loki/local-config.yaml
    command: -config.file=/etc/loki/local-config.yaml

  promtail:  # log shipper: reads files/Docker logs, sends to Loki
    image: grafana/promtail:2.9.0
    volumes:
      - /var/log:/var/log
      - /var/lib/docker/containers:/var/lib/docker/containers
      - ./promtail-config.yml:/etc/promtail/config.yml
```

```yaml
# Spring Boot: send logs to Loki directly (Spring Boot 3.4+ native support)
logging:
  structured:
    format: logstash  # or ecs
    
# Or use Loki4j appender:
# <appender name="LOKI" class="com.github.loki4j.logback.Loki4jAppender">
#   <http>
#     <url>http://loki:3100/loki/api/v1/push</url>
#   </http>
#   <format>
#     <label>
#       <pattern>app=order-service,host=${HOSTNAME},level=%level</pattern>
#     </label>
#     <message>
#       <pattern>l=%level h=${HOSTNAME} traceId=%X{traceId} spanId=%X{spanId} %logger{20} | %msg %ex</pattern>
#     </message>
#   </format>
# </appender>
```

**LogQL queries:**
```logql
# All error logs from order-service
{app="order-service"} |= "ERROR"

# JSON parsing + filtering
{app="order-service"} | json | level="ERROR" | traceId != ""

# Count errors per minute
sum(count_over_time({app="order-service"} |= "ERROR" [1m]))

# Latency from structured logs
{app="order-service"} | json | http_response_time_ms > 1000

# Find logs for specific trace
{namespace="production"} | json | traceId="4bf92f3577b34da6"
```

---

## 7. Grafana Tempo — Distributed Tracing

### 🔍 Deep explanation

```yaml
# docker-compose.yml — Tempo
services:
  tempo:
    image: grafana/tempo:2.4.0
    ports:
      - "3200:3200"   # Tempo HTTP API (queried by Grafana)
      - "4317:4317"   # OTLP gRPC
      - "4318:4318"   # OTLP HTTP
    volumes:
      - ./tempo-config.yml:/etc/tempo.yaml
    command: -config.file=/etc/tempo.yaml
```

```yaml
# application.yml — send traces to Tempo
management:
  otlp:
    tracing:
      endpoint: http://tempo:4318/v1/traces
  tracing:
    sampling:
      probability: 1.0  # dev: 100%, prod: 0.1
```

**Grafana → Tempo → Loki correlation:**
```
1. Grafana shows Tempo trace
2. User clicks "View Logs" on a span
3. Grafana queries Loki: {app="order-service"} | json | traceId="abc..."
4. Shows all logs from ALL services for that trace
```

---

## 8. LGTM Stack Setup

### 💻 Complete working code

```yaml
# docker-compose.yml — Full LGTM stack (Loki, Grafana, Tempo, Mimir/Prometheus)
version: '3.9'

services:
  prometheus:
    image: prom/prometheus:v2.51.0
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - ./alert-rules.yml:/etc/prometheus/alert-rules.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--web.enable-lifecycle'  # allow POST /reload
      - '--storage.tsdb.retention.time=30d'

  alertmanager:
    image: prom/alertmanager:v0.27.0
    ports:
      - "9093:9093"
    volumes:
      - ./alertmanager.yml:/etc/alertmanager/alertmanager.yml

  loki:
    image: grafana/loki:2.9.0
    ports:
      - "3100:3100"

  tempo:
    image: grafana/tempo:2.4.0
    ports:
      - "3200:3200"
      - "4317:4317"
      - "4318:4318"

  grafana:
    image: grafana/grafana:10.4.0
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_PASSWORD:-admin}
      GF_FEATURE_TOGGLES_ENABLE: traceqlEditor
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning
      - ./grafana/dashboards:/etc/grafana/dashboards

volumes:
  prometheus_data:
  grafana_data:
```

---

## 9. Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| High-cardinality labels | Prometheus OOM — millions of time series | Use only low-cardinality labels (status, method, service) |
| No percentile histograms | Can't calculate P99 latency | `percentiles-histogram: http.server.requests: true` |
| Alert on every metric | Alert fatigue — team ignores all alerts | Alert on symptoms (errors, latency), not causes |
| Grafana without provisioning | Dashboards lost on restart | GitOps: provision via YAML files mounted at startup |
| Prometheus scrape interval too low (1s) | Huge storage, targets overwhelmed | Use 15s default; 5s only for critical metrics |
| No alert thresholds on error budget | Alerts fire on noise | Use `for: 5m` to avoid transient alerts |
| Logging too verbosely in production | Loki/ELK overwhelmed, high cost | INFO+ in production; DEBUG only via dynamic log level |
| Sending all traces to Tempo | Huge storage cost | Sample 1-10%; always sample errors |
| No correlation between metrics/logs/traces | Three separate investigations | Configure Grafana data source links between Tempo/Loki |

---

## 10. Best Practices

1. **RED method for services** — Rate, Errors, Duration — minimum three panels per service dashboard
2. **USE method for resources** — Utilization, Saturation, Errors — for infrastructure monitoring
3. **SLO dashboards** — Define SLOs (P99 < 500ms, error rate < 0.1%); burn rate alerts
4. **Label discipline** — Only `application`, `environment`, `namespace`, `status`, `method` as Prometheus labels
5. **Dashboard as code** — Store Grafana dashboard JSON in Git; provision via ConfigMap/volume
6. **Alerting hierarchy** — Only alert on customer-impacting symptoms; link to runbooks
7. **Log structured JSON** — Enables LogQL JSON parsing; field-based filtering is much faster than text search
8. **Trace sampling** — 100% dev, 1-10% prod; always sample 100% of errors
9. **Retention policy** — Prometheus: 30 days; Loki: 7-90 days; Tempo: 7-30 days
10. **Grafana OnCall** — Integrate with Alertmanager for on-call rotation, escalation policies

---

## 11. Interview Q&A

**Q1: What is the difference between Prometheus metrics and logs?**

Metrics are numerical time series — counters, gauges, histograms — aggregated data about what's happening (request rate, error count, latency percentiles). They're compact and efficient for trending, dashboards, and alerting on patterns.

Logs are discrete event records — what specifically happened at a point in time. They contain rich context (stack traces, request parameters, user IDs) but are more expensive to store and query.

For monitoring: metrics for alerting (fast, cheap queries). For debugging: logs for understanding root cause (what exactly happened). For tracing: distributed traces for following a request across services.

**Q2: What is PromQL and give an example of a useful query?**

PromQL (Prometheus Query Language) is a functional query language for selecting, aggregating, and transforming time series data.

Example: P99 latency over 5 minutes grouped by URI:
```promql
histogram_quantile(0.99, 
  sum(rate(http_server_requests_seconds_bucket{application="order-service"}[5m])) 
  by (le, uri))
```
This: takes the histogram metric, calculates rate per bucket over 5 min, sums by URI and bucket boundary, then calculates the 99th percentile. Result: "P99 for `/api/v1/orders POST` is 1.2s"

**Q3: How do you avoid high-cardinality problems in Prometheus?**

High cardinality = many unique label value combinations = many time series = OOM in Prometheus.

Avoid high-cardinality labels: user_id (millions of values), order_id, request_id. These belong in logs/traces, not metrics.

Use low-cardinality labels: status (200, 404, 500), method (GET, POST), application (order-service), environment (prod). Rule: if number of unique values > 100, it's too high for a metric label.

Spring Boot auto-configures `uri` label on HTTP metrics — but normalizes URLs: `/api/orders/{id}` not `/api/orders/abc-123`. This prevents cardinality explosion.

**Q4: What is the difference between Loki and Elasticsearch for logging?**

Elasticsearch indexes the full text of every log message — enables fast full-text search but is expensive (CPU + memory for indexing, storage).

Loki only indexes labels (like Prometheus) — `{app="order-service", env="prod"}`. The log content is stored compressed, not indexed. This is much cheaper. LogQL queries filter by labels first (fast), then scan matching log streams (slower than ES full-text).

Loki is best for: structured logs with good labels, cost-sensitive deployments, cloud-native environments (K8s, Grafana stack). Elasticsearch for: complex full-text search, existing ELK infrastructure, compliance with rich query needs.
