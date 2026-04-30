# GCP for Java Developers — Complete Guide

## Table of Contents
1. [GCP Core Services Overview](#1-gcp-core-services-overview)
2. [GKE — Google Kubernetes Engine](#2-gke--google-kubernetes-engine)
3. [Cloud SQL and Spanner](#3-cloud-sql-and-spanner)
4. [Cloud Storage](#4-cloud-storage)
5. [Pub/Sub — Messaging](#5-pubsub--messaging)
6. [Cloud Run — Serverless Containers](#6-cloud-run--serverless-containers)
7. [IAM and Workload Identity](#7-iam-and-workload-identity)
8. [Cloud Monitoring and Logging](#8-cloud-monitoring-and-logging)
9. [Spring Boot on GCP](#9-spring-boot-on-gcp)
10. [Common Mistakes](#10-common-mistakes)
11. [Best Practices](#11-best-practices)
12. [Interview Q&A](#12-interview-qa)

---

## 1. GCP Core Services Overview

### 📖 Definition
Google Cloud Platform (GCP) is Google's cloud computing platform. It leverages Google's global infrastructure and is particularly strong in Kubernetes (Google invented K8s), BigQuery (analytics), ML/AI (Vertex AI, TPUs), and global networking.

### 🌍 Real-world analogy
GCP is like renting Google's own backbone infrastructure — the same network and Kubernetes clusters that power Google Search, Gmail, and YouTube. You get access to technology that took Google two decades to build.

### 🔍 Deep explanation

**Key GCP services for Java developers:**
```
Compute:
  GKE           — Managed Kubernetes (Google invented K8s)
  Cloud Run     — Serverless containers (HTTP, pay per request)
  Cloud Functions — Serverless functions (event-driven)
  Compute Engine — Virtual machines

Storage:
  Cloud Storage (GCS) — Object storage (like S3)
  Filestore     — Managed NFS
  Persistent Disk — Block storage for VMs

Database:
  Cloud SQL     — Managed PostgreSQL/MySQL/SQL Server
  Cloud Spanner — Globally distributed SQL database
  Firestore     — Serverless NoSQL document database
  Bigtable      — Managed HBase (wide-column, petabyte scale)
  Memorystore   — Managed Redis/Memcached
  BigQuery      — Serverless data warehouse

Messaging:
  Pub/Sub       — Managed pub/sub messaging
  Eventarc      — Event routing
  Cloud Tasks   — Task queue (SQS equivalent)

AI/ML:
  Vertex AI     — Managed ML platform
  Cloud AI APIs — Vision, Speech, Translation, NLP
  Gemini API    — Access to Google's LLMs

Networking:
  Cloud Load Balancing — Global HTTP(S) LB, TCP/UDP LB
  Cloud CDN     — Content delivery network
  Cloud Armor   — WAF + DDoS protection
  VPC           — Virtual Private Cloud

Developer Tools:
  Cloud Build   — CI/CD pipeline
  Artifact Registry — Container/package registry
  Cloud Deploy  — Continuous delivery for GKE/Cloud Run
```

---

## 2. GKE — Google Kubernetes Engine

### 💻 Complete working code

```bash
# Create GKE Autopilot cluster (Google manages node sizing)
gcloud container clusters create-auto production-cluster \
  --region us-central1 \
  --project my-project

# Or Standard cluster (you manage nodes)
gcloud container clusters create production-cluster \
  --zone us-central1-a \
  --machine-type e2-standard-4 \
  --num-nodes 3 \
  --enable-autoscaling \
  --min-nodes 2 \
  --max-nodes 10 \
  --workload-pool=my-project.svc.id.goog  # enable Workload Identity

# Configure kubectl
gcloud container clusters get-credentials production-cluster --zone us-central1-a

# Enable GKE features
gcloud container clusters update production-cluster \
  --enable-vertical-pod-autoscaling
```

**GKE Autopilot (recommended):**
```
- Google manages node provisioning, sizing, and upgrades
- Pay per pod resource request (not for idle node capacity)
- Security hardened by default (no privileged pods, non-root required)
- Automatic scaling — no need to configure HPA node groups
- Faster to get started; less operational overhead
```

**GKE-specific Ingress (creates Google Cloud Load Balancer):**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: order-service-ingress
  annotations:
    kubernetes.io/ingress.class: "gce"
    kubernetes.io/ingress.global-static-ip-name: "order-service-ip"
    networking.gke.io/managed-certificates: "order-service-cert"
    kubernetes.io/ingress.allow-http: "false"
    networking.gke.io/v1beta1.FrontendConfig: "frontend-config"
spec:
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /api/*
            pathType: ImplementationSpecific
            backend:
              service:
                name: order-service
                port:
                  number: 80

---
apiVersion: networking.gke.io/v1
kind: ManagedCertificate
metadata:
  name: order-service-cert
spec:
  domains:
    - api.example.com  # Google auto-provisions and renews TLS cert
```

---

## 3. Cloud SQL and Spanner

### 💻 Complete working code

```bash
# Create Cloud SQL PostgreSQL instance
gcloud sql instances create order-db \
  --database-version=POSTGRES_15 \
  --tier=db-f1-micro \  # or db-custom-4-16384 for 4 vCPU, 16GB
  --region=us-central1 \
  --availability-type=REGIONAL \  # Multi-zone HA
  --backup-start-time=02:00 \
  --enable-point-in-time-recovery \
  --storage-type=SSD \
  --storage-size=100GB \
  --storage-auto-increase

# Create database and user
gcloud sql databases create orders --instance=order-db
gcloud sql users create orders_user --instance=order-db --password=SECRET
```

**Connect via Cloud SQL Proxy (recommended for GKE):**
```yaml
# Sidecar container approach
spec:
  containers:
    - name: order-service
      image: gcr.io/my-project/order-service:1.0.0
      env:
        - name: DB_URL
          value: "jdbc:postgresql://127.0.0.1:5432/orders"  # localhost via proxy
        
    - name: cloud-sql-proxy
      image: gcr.io/cloud-sql-connectors/cloud-sql-proxy:2.11.0
      args:
        - "--port=5432"
        - "my-project:us-central1:order-db"
        - "--auto-iam-authn"  # use Workload Identity, no password!
      securityContext:
        runAsNonRoot: true
```

**Java with Cloud SQL connector:**
```xml
<dependency>
    <groupId>com.google.cloud.sql</groupId>
    <artifactId>postgres-socket-factory</artifactId>
    <version>1.18.0</version>
</dependency>
```

```yaml
spring:
  datasource:
    url: "jdbc:postgresql:///orders?cloudSqlInstance=my-project:us-central1:order-db&socketFactory=com.google.cloud.sql.postgres.SocketFactory&enableIamAuth=true"
    username: orders_user@my-project.iam  # IAM service account email
    # No password — uses Workload Identity!
```

---

## 4. Cloud Storage

### 💻 Complete working code

```java
@Configuration
public class GcsConfig {
    
    @Bean
    Storage gcsStorage() {
        return StorageOptions.getDefaultInstance().getService();  // uses ADC/Workload Identity
    }
}

@Service
@RequiredArgsConstructor
public class GcsStorageService {
    
    private final Storage storage;
    
    @Value("${gcs.bucket-name}")
    private String bucketName;
    
    public String uploadFile(String objectName, byte[] content, String contentType) {
        BlobId blobId = BlobId.of(bucketName, objectName);
        BlobInfo blobInfo = BlobInfo.newBuilder(blobId)
            .setContentType(contentType)
            .setStorageClass(StorageClass.STANDARD)
            .build();
        
        storage.create(blobInfo, content);
        return "gs://" + bucketName + "/" + objectName;
    }
    
    // Signed URL for client-direct upload
    public URL generateSignedUploadUrl(String objectName, Duration validity) {
        BlobInfo blobInfo = BlobInfo.newBuilder(BlobId.of(bucketName, objectName)).build();
        return storage.signUrl(blobInfo, validity.toMinutes(), TimeUnit.MINUTES,
            Storage.SignUrlOption.httpMethod(HttpMethod.PUT),
            Storage.SignUrlOption.withV4Signature());
    }
    
    // Stream large files
    public void downloadLargeFile(String objectName, OutputStream outputStream) {
        storage.downloadTo(BlobId.of(bucketName, objectName), outputStream);
    }
    
    // List objects with prefix
    public List<String> listObjects(String prefix) {
        return StreamSupport
            .stream(storage.list(bucketName, Storage.BlobListOption.prefix(prefix)).iterateAll().spliterator(), false)
            .map(Blob::getName)
            .toList();
    }
}
```

---

## 5. Pub/Sub — Messaging

### 💻 Complete working code

```xml
<dependency>
    <groupId>com.google.cloud</groupId>
    <artifactId>spring-cloud-gcp-starter-pubsub</artifactId>
</dependency>
```

```java
@Service
@RequiredArgsConstructor
public class PubSubEventPublisher {
    
    private final PubSubTemplate pubSubTemplate;
    
    public void publishOrderPlaced(Order order) {
        Map<String, String> attributes = Map.of(
            "eventType", "OrderPlaced",
            "version", "1",
            "orderId", order.getId().toString()
        );
        
        OrderPlacedEvent event = OrderPlacedEvent.from(order);
        
        pubSubTemplate.publish("orders-placed", event, attributes)
            .addCallback(
                id -> log.info("Published OrderPlaced, messageId={}", id),
                ex -> log.error("Failed to publish OrderPlaced", ex)
            );
    }
}

@Component
@Slf4j
public class PubSubOrderConsumer {
    
    @Autowired
    private PubSubInboundChannelAdapter orderInboundAdapter;
    
    @Bean
    public MessageChannel orderInputChannel() {
        return new DirectChannel();
    }
    
    @Bean
    @InboundChannelAdapter(channel = "orderInputChannel")
    public PubSubInboundChannelAdapter orderInboundAdapter(
        PubSubTemplate pubSubTemplate,
        @Qualifier("orderInputChannel") MessageChannel orderInputChannel
    ) {
        PubSubInboundChannelAdapter adapter = new PubSubInboundChannelAdapter(
            pubSubTemplate, "orders-placed-subscription");
        adapter.setOutputChannel(orderInputChannel);
        adapter.setAckMode(AckMode.MANUAL);  // manual ack
        return adapter;
    }
    
    @ServiceActivator(inputChannel = "orderInputChannel")
    public void handleOrder(Message<String> message) {
        BasicAcknowledgeablePubsubMessage originalMessage =
            message.getHeaders().get(GcpPubSubHeaders.ORIGINAL_MESSAGE,
                BasicAcknowledgeablePubsubMessage.class);
        
        try {
            OrderPlacedEvent event = objectMapper.readValue(message.getPayload(), OrderPlacedEvent.class);
            inventoryService.reserveStock(event);
            originalMessage.ack();  // message processed successfully
        } catch (Exception ex) {
            log.error("Failed to process order event", ex);
            originalMessage.nack();  // retry (goes back to subscription)
        }
    }
}
```

---

## 6. Cloud Run — Serverless Containers

### 📖 Definition
Cloud Run runs stateless containers without managing infrastructure. It auto-scales to zero (no traffic = no cost), scales to thousands of instances on traffic spikes, and bills by CPU + memory used during request processing.

### 💻 Complete working code

```bash
# Deploy Spring Boot service to Cloud Run
gcloud run deploy order-service \
  --image gcr.io/my-project/order-service:2.1.0 \
  --region us-central1 \
  --platform managed \
  --allow-unauthenticated \
  --memory 512Mi \
  --cpu 1 \
  --min-instances 0 \  # scale to zero (cold start ~2s for JVM)
  --max-instances 100 \
  --concurrency 80 \  # requests per container instance
  --timeout 300s \
  --service-account order-service@my-project.iam.gserviceaccount.com \
  --set-env-vars SPRING_PROFILES_ACTIVE=cloud-run \
  --set-secrets DATABASE_PASSWORD=order-db-password:latest \
  --vpc-connector my-vpc-connector \  # access private resources (Cloud SQL, Memorystore)
  --vpc-egress all-traffic

# Cloud Run with GRPC
gcloud run deploy order-grpc \
  --image gcr.io/my-project/order-grpc:1.0.0 \
  --port 50051 \
  --use-http2  # required for gRPC (HTTP/2)
```

**Optimize for Cloud Run cold starts:**
```java
// application-cloud-run.yml
spring:
  main:
    lazy-initialization: true  # defer bean initialization
  datasource:
    hikari:
      minimum-idle: 0          # allow pool to shrink to zero
      maximum-pool-size: 5     # Cloud Run: one container handles few requests
      connection-timeout: 5000

# Use GraalVM native for 10x faster startup (< 200ms vs 2-5s JVM)
# ./mvnw spring-boot:build-image -Pnative -Dspring-boot.build-image.imageName=...
```

---

## 7. IAM and Workload Identity

### 🔍 Deep explanation

```bash
# Create Service Account for order-service
gcloud iam service-accounts create order-service-sa \
  --description="Order Service service account" \
  --display-name="Order Service"

# Grant permissions (principle of least privilege)
gcloud projects add-iam-policy-binding my-project \
  --member="serviceAccount:order-service-sa@my-project.iam.gserviceaccount.com" \
  --role="roles/cloudsql.client"

gcloud projects add-iam-policy-binding my-project \
  --member="serviceAccount:order-service-sa@my-project.iam.gserviceaccount.com" \
  --role="roles/storage.objectAdmin" \
  --condition='expression=resource.name.startsWith("projects/_/buckets/order-attachments")'

# Workload Identity: link K8s ServiceAccount to GCP Service Account
gcloud iam service-accounts add-iam-policy-binding \
  order-service-sa@my-project.iam.gserviceaccount.com \
  --role roles/iam.workloadIdentityUser \
  --member "serviceAccount:my-project.svc.id.goog[production/order-service-sa]"

# Annotate K8s ServiceAccount
kubectl annotate serviceaccount order-service-sa \
  --namespace production \
  iam.gke.io/gcp-service-account=order-service-sa@my-project.iam.gserviceaccount.com
```

---

## 8. Cloud Monitoring and Logging

### 💻 Complete working code

```yaml
# Spring Boot → Cloud Monitoring (Google Cloud Operations)
management:
  metrics:
    export:
      stackdriver:
        project-id: my-project
        enabled: true
        step: 60s

# Structured logging to Cloud Logging
logging:
  appenders:
    - type: json  # logs parsed by Cloud Logging automatically
```

```java
// Custom Cloud Monitoring metric
@Component
@RequiredArgsConstructor
public class CloudMonitoringService {
    
    private final MetricServiceClient metricClient;
    
    public void recordCustomMetric(String metricType, double value, Map<String, String> labels) {
        String projectName = ProjectName.of("my-project").toString();
        
        TimeInterval interval = TimeInterval.newBuilder()
            .setEndTime(Timestamp.newBuilder().setSeconds(Instant.now().getEpochSecond()))
            .build();
        
        TypedValue typedValue = TypedValue.newBuilder().setDoubleValue(value).build();
        Point point = Point.newBuilder().setInterval(interval).setValue(typedValue).build();
        
        Metric metric = Metric.newBuilder()
            .setType("custom.googleapis.com/" + metricType)
            .putAllLabels(labels)
            .build();
        
        TimeSeries timeSeries = TimeSeries.newBuilder()
            .setMetric(metric)
            .addAllPoints(List.of(point))
            .build();
        
        metricClient.createTimeSeries(projectName, List.of(timeSeries));
    }
}
```

---

## 9. Spring Boot on GCP

### 💻 Complete working code

```xml
<!-- Spring Cloud GCP BOM -->
<dependencyManagement>
    <dependency>
        <groupId>com.google.cloud</groupId>
        <artifactId>spring-cloud-gcp-dependencies</artifactId>
        <version>5.0.4</version>
        <type>pom</type>
        <scope>import</scope>
    </dependency>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>com.google.cloud</groupId>
        <artifactId>spring-cloud-gcp-starter</artifactId>
    </dependency>
    <dependency>
        <groupId>com.google.cloud</groupId>
        <artifactId>spring-cloud-gcp-starter-storage</artifactId>
    </dependency>
    <dependency>
        <groupId>com.google.cloud</groupId>
        <artifactId>spring-cloud-gcp-starter-pubsub</artifactId>
    </dependency>
    <dependency>
        <groupId>com.google.cloud</groupId>
        <artifactId>spring-cloud-gcp-starter-secretmanager</artifactId>
    </dependency>
</dependencies>
```

```yaml
spring:
  cloud:
    gcp:
      project-id: my-project
      credentials:
        location: classpath:key.json  # dev only; production uses Workload Identity
        
  config:
    import: "sm://"  # pull secrets from Secret Manager
    
  # Secrets available as: ${sm://secret-name} or ${sm://projects/my-project/secrets/name}
  datasource:
    password: "${sm://orders-db-password}"
```

---

## 10. Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Service account keys (JSON files) | Rotated manually, can be leaked | Use Workload Identity; no key files |
| VMs in single zone | Zone failure = outage | Use regional MIGs or GKE regional clusters |
| Not enabling VPC Service Controls | Data exfiltration risk | Enable for production projects with sensitive data |
| Cloud Run with min-instances=0 for synchronous | Cold starts add latency | Set min-instances=1 for latency-sensitive services |
| Using basic tier Memorystore | No HA, single zone | Use standard tier for production Redis |
| Cloud SQL with external IP | DB exposed to internet | Use private IP + Cloud SQL Proxy + Workload Identity |
| Not setting budget alerts | Surprise bills | Set budget alerts at 50%, 90%, 100% of expected spend |
| Pub/Sub without dead-letter topic | Failed messages silently discarded | Configure dead-letter topic on every subscription |
| GKE Standard without auto-repair/upgrade | Manual K8s upgrades, node failures unhandled | Enable both |

---

## 11. Best Practices

1. **Workload Identity over service account keys** — No credentials files; automatic rotation
2. **Private IPs for databases** — Cloud SQL private IP + Cloud SQL Proxy; no public exposure
3. **Autopilot for new GKE clusters** — Less operational overhead; Google optimizes node sizing
4. **Cloud Run for stateless services** — No infrastructure management; scales to zero; pay per use
5. **Secret Manager for secrets** — Not environment variables; versioning + audit trail + IAM
6. **Regional resources** — Multi-zone for compute, regional for Cloud SQL, globally distributed for Spanner
7. **VPC native networking** — Use VPC-native clusters for Cloud Run/GKE; enables VPC Service Controls
8. **Cloud Build for CI/CD** — Native integration with GCP registries, GKE, Cloud Run
9. **Budget alerts** — Set alerts at 50%, 90%, 100% to avoid surprises
10. **Committed use discounts** — 1-year CUDs for 37% savings; 3-year for 55%

---

## 12. Interview Q&A

**Q1: What is the difference between Cloud Run and GKE?**

**Cloud Run**: serverless containers. Google manages the infrastructure entirely. Auto-scales to zero. Stateless HTTP/gRPC only. Bill per 100ms CPU+memory used. Best for: microservices with variable traffic, event-driven workloads, APIs.

**GKE**: managed Kubernetes. You have full K8s control (StatefulSets, DaemonSets, custom controllers). Supports any workload type. Bill for node compute regardless of usage. Best for: complex microservices with many services, stateful workloads, existing K8s expertise.

**Q2: How does Pub/Sub compare to Kafka?**

| | Pub/Sub | Kafka |
|---|---------|-------|
| Management | Fully managed (no operations) | Self-managed or MSK/Confluent Cloud |
| Retention | 7 days (configurable up to 7 days) | Configurable (forever if needed) |
| Replay | Limited (snapshot + seek) | Full replay (set offset) |
| Throughput | Very high (Google-scale) | Very high |
| Ordering | Per ordering key | Per partition |
| Consumers | Multiple subscriptions | Consumer groups |
| Cost | Pay per GB transferred | Pay for broker instances |

Pub/Sub is better for event notifications, fan-out, when operational simplicity matters. Kafka for event sourcing, audit logs, long retention replay, when you need Kafka Streams.

**Q3: What is Workload Identity and why is it better than service account keys?**

Service account keys are JSON files with private keys — they must be rotated manually, can be leaked (committed to Git, exposed in container images), and key rotation requires application restarts.

Workload Identity Federation lets GKE pods authenticate to GCP services using their Kubernetes service account identity — no keys. The K8s admission webhook injects a Federated Token (short-lived, auto-rotated) into each pod. The pod exchanges it for a GCP access token via STS. The developer never sees or manages credentials.

**Q4: When would you choose Cloud Spanner over Cloud SQL?**

Choose **Cloud SQL**: for standard relational workloads, < 30,000 writes/sec, single region is sufficient, familiar PostgreSQL/MySQL tools needed, cost-sensitive.

Choose **Cloud Spanner**: for global, multi-region consistency requirements (bank transfers across regions), > 30,000 writes/sec, petabytes of relational data, 99.999% availability SLA required. Spanner is extremely expensive but the only truly globally-distributed strongly-consistent relational database.
