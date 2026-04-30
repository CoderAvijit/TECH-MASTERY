# AWS for Java Developers — Complete Guide

## Table of Contents
1. [AWS Core Services Overview](#1-aws-core-services-overview)
2. [EC2 and Auto Scaling](#2-ec2-and-auto-scaling)
3. [EKS — Managed Kubernetes](#3-eks--managed-kubernetes)
4. [RDS and Aurora](#4-rds-and-aurora)
5. [S3 — Object Storage](#5-s3--object-storage)
6. [SQS and SNS — Messaging](#6-sqs-and-sns--messaging)
7. [Lambda — Serverless](#7-lambda--serverless)
8. [IAM — Identity and Access Management](#8-iam--identity-and-access-management)
9. [VPC — Networking](#9-vpc--networking)
10. [CloudWatch — Observability](#10-cloudwatch--observability)
11. [Spring Boot on AWS](#11-spring-boot-on-aws)
12. [Common Mistakes](#12-common-mistakes)
13. [Best Practices](#13-best-practices)
14. [Interview Q&A](#14-interview-qa)

---

## 1. AWS Core Services Overview

### 📖 Definition
AWS (Amazon Web Services) is the world's largest cloud platform, providing compute, storage, networking, databases, AI/ML, and security services. For Java/Spring Boot developers, the most commonly used services are: EC2, EKS, RDS, S3, SQS/SNS, Lambda, IAM, CloudWatch.

### 🌍 Real-world analogy
AWS is like renting a city's entire infrastructure instead of owning it. Need more servers? Rent more in minutes. Need a database? Provision RDS instead of running your own PostgreSQL cluster. AWS manages the physical hardware, power, cooling, and network — you focus on your application.

### 🔍 Deep explanation

**Services by category:**
```
Compute:
  EC2        — Virtual machines (choose instance type, OS)
  ECS        — Container service (managed Docker, simpler than K8s)
  EKS        — Managed Kubernetes
  Lambda     — Serverless functions (event-driven, pay per invocation)
  Fargate    — Serverless containers (EC2 instances managed by AWS)

Storage:
  S3         — Object storage (files, images, backups)
  EBS        — Block storage (EC2 disk drives)
  EFS        — Elastic file system (shared NFS)
  Glacier    — Long-term archival storage (cheap, slow)

Database:
  RDS        — Managed relational DB (PostgreSQL, MySQL, Oracle, SQL Server)
  Aurora     — AWS-optimized PostgreSQL/MySQL (3x faster, auto-scaling)
  DynamoDB   — Managed NoSQL (key-value, document, serverless)
  ElastiCache — Managed Redis/Memcached
  Redshift   — Data warehouse (analytics queries)

Messaging:
  SQS        — Simple Queue Service (message queue)
  SNS        — Simple Notification Service (pub/sub, push)
  EventBridge — Event bus (routing rules, scheduled events)
  Kinesis    — Real-time streaming (like Kafka, managed)
  MSK        — Managed Kafka

Networking:
  VPC        — Virtual Private Cloud (your own network)
  Route 53   — DNS service + health checks
  CloudFront — CDN (edge caching)
  ALB/NLB    — Application/Network Load Balancer
  API Gateway — Managed API gateway (REST, WebSocket, gRPC)

Security:
  IAM        — Identity and Access Management
  Cognito    — User authentication (OAuth2, OIDC)
  Secrets Manager — Encrypted secrets storage
  KMS        — Key Management Service (encryption keys)
  WAF        — Web Application Firewall

Observability:
  CloudWatch — Metrics, logs, alarms
  X-Ray      — Distributed tracing
  CloudTrail — API audit logging
```

---

## 2. EC2 and Auto Scaling

### 🔍 Deep explanation

**Instance types:**
```
General Purpose: t3.micro, t3.medium, m6i.large
  - Balanced CPU/memory
  - t-series: burstable (save credits during idle, spend during spikes)
  - m-series: steady workloads

Compute Optimized: c6i.large, c7g.large (Graviton ARM)
  - High CPU: batch processing, API servers, web apps

Memory Optimized: r6i.large, x1e.32xlarge
  - High RAM: in-memory DB, caching, large Java heaps

Storage Optimized: i3.xlarge
  - NVMe SSDs: Kafka brokers, Elasticsearch

Accelerated: p3.2xlarge, g4dn.xlarge
  - GPU: ML training, inference
```

**Auto Scaling Group (ASG):**
```yaml
# CloudFormation / Terraform — ASG for Spring Boot service
AutoScalingGroup:
  Type: AWS::AutoScaling::AutoScalingGroup
  Properties:
    MinSize: 2
    MaxSize: 20
    DesiredCapacity: 4
    HealthCheckType: ELB           # use ALB health checks
    HealthCheckGracePeriod: 120    # wait 120s before checking (app startup)
    TargetGroupARNs:
      - !Ref OrderServiceTargetGroup
    LaunchTemplate:
      LaunchTemplateId: !Ref OrderServiceLT
      Version: !GetAtt OrderServiceLT.LatestVersionNumber

ScalingPolicy:
  Type: AWS::AutoScaling::ScalingPolicy
  Properties:
    AutoScalingGroupName: !Ref AutoScalingGroup
    PolicyType: TargetTrackingScaling
    TargetTrackingConfiguration:
      PredefinedMetricSpecification:
        PredefinedMetricType: ASGAverageCPUUtilization
      TargetValue: 70.0  # scale to maintain 70% average CPU
```

---

## 3. EKS — Managed Kubernetes

### 💻 Complete working code

```bash
# Create EKS cluster
eksctl create cluster \
  --name production-cluster \
  --region us-east-1 \
  --nodegroup-name standard-workers \
  --node-type m6i.large \
  --nodes 3 \
  --nodes-min 2 \
  --nodes-max 10 \
  --managed  # managed node group (AWS handles k8s version upgrades)

# Configure kubectl
aws eks update-kubeconfig --region us-east-1 --name production-cluster

# Install AWS Load Balancer Controller (creates ALB from Ingress)
helm repo add eks https://aws.github.io/eks-charts
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=production-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller
```

**EKS-specific Ingress (creates AWS ALB):**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: order-service-ingress
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:us-east-1:123:certificate/abc
    alb.ingress.kubernetes.io/ssl-redirect: '443'
    alb.ingress.kubernetes.io/healthcheck-path: /actuator/health
    alb.ingress.kubernetes.io/wafv2-acl-arn: arn:aws:wafv2:...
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
```

**IRSA — IAM Roles for Service Accounts (no access keys needed):**
```yaml
# ServiceAccount with IAM role annotation
apiVersion: v1
kind: ServiceAccount
metadata:
  name: order-service-sa
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789:role/OrderServiceRole

# IAM Role Trust Policy (allows EKS pods to assume it)
# {
#   "Principal": {
#     "Federated": "arn:aws:iam::123456789:oidc-provider/oidc.eks.us-east-1.amazonaws.com/..."
#   },
#   "Action": "sts:AssumeRoleWithWebIdentity",
#   "Condition": {"StringEquals": {"...sub": "system:serviceaccount:production:order-service-sa"}}
# }
```

---

## 4. RDS and Aurora

### 💻 Complete working code

```java
// Spring Boot with RDS PostgreSQL
// application-aws.yml:
spring:
  datasource:
    url: jdbc:postgresql://${RDS_HOSTNAME:localhost}:${RDS_PORT:5432}/${RDS_DB_NAME:orders}
    username: ${RDS_USERNAME}
    password: ${RDS_PASSWORD}
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 30000
      idle-timeout: 600000
      max-lifetime: 1800000
      # RDS Proxy: use IAM auth instead of password
      
// RDS Proxy with IAM authentication (no password stored):
@Configuration
public class RdsProxyConfig {
    
    @Bean
    DataSource rdsProxyDataSource(
        @Value("${RDS_PROXY_ENDPOINT}") String proxyEndpoint,
        @Value("${AWS_REGION:us-east-1}") String region
    ) {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:postgresql://" + proxyEndpoint + ":5432/orders");
        config.setUsername("orders_user");
        config.addDataSourceProperty("ssl", "true");
        config.addDataSourceProperty("sslmode", "verify-full");
        
        // Generate IAM auth token (short-lived password replacement)
        RdsUtilities rdsUtils = RdsUtilities.builder().region(Region.of(region)).build();
        String authToken = rdsUtils.generateAuthenticationToken(builder -> builder
            .hostname(proxyEndpoint).port(5432).username("orders_user"));
        config.setPassword(authToken);
        
        // Refresh token before expiry (15 min TTL)
        ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);
        scheduler.scheduleAtFixedRate(() -> {
            String newToken = rdsUtils.generateAuthenticationToken(/* same params */);
            // Update connection pool password
        }, 10, 10, TimeUnit.MINUTES);
        
        return new HikariDataSource(config);
    }
}
```

**Aurora-specific features:**
```yaml
# Aurora Global Database — replicate across regions
# Aurora Serverless v2 — scales from 0.5 to 128 ACUs automatically
# Aurora proxy — connection pooling built-in

spring:
  datasource:
    # Read/write splitting with Aurora Read Replicas
    url: jdbc:postgresql://${AURORA_CLUSTER_ENDPOINT}:5432/orders  # write
    
# For reads, use read replica endpoint:
# jdbc:postgresql://${AURORA_READER_ENDPOINT}:5432/orders
```

---

## 5. S3 — Object Storage

### 💻 Complete working code

```java
// AWS SDK v2
@Configuration
public class S3Config {
    
    @Bean
    S3Client s3Client(@Value("${AWS_REGION:us-east-1}") String region) {
        return S3Client.builder()
            .region(Region.of(region))
            .credentialsProvider(DefaultCredentialsProvider.create())  // uses IRSA in K8s
            .build();
    }
    
    @Bean
    S3TransferManager s3TransferManager(S3AsyncClient s3AsyncClient) {
        return S3TransferManager.builder()
            .s3Client(s3AsyncClient)
            .build();
    }
}

@Service
@RequiredArgsConstructor
@Slf4j
public class S3StorageService {
    
    private final S3Client s3Client;
    private final S3TransferManager transferManager;
    
    @Value("${aws.s3.bucket}")
    private String bucketName;
    
    public String uploadFile(String key, byte[] content, String contentType) {
        PutObjectRequest request = PutObjectRequest.builder()
            .bucket(bucketName)
            .key(key)
            .contentType(contentType)
            .serverSideEncryption(ServerSideEncryption.AES256)
            .tagging("service=order-service&environment=prod")
            .build();
        
        PutObjectResponse response = s3Client.putObject(request,
            RequestBody.fromBytes(content));
        
        log.info("Uploaded to S3: s3://{}/{} (etag={})", bucketName, key, response.eTag());
        return "s3://" + bucketName + "/" + key;
    }
    
    public byte[] downloadFile(String key) {
        GetObjectRequest request = GetObjectRequest.builder()
            .bucket(bucketName)
            .key(key)
            .build();
        
        return s3Client.getObjectAsBytes(request).asByteArray();
    }
    
    // Pre-signed URL — client uploads directly to S3 (bypass your server)
    public String generatePresignedUploadUrl(String key, Duration validity) {
        try (S3Presigner presigner = S3Presigner.create()) {
            PutObjectPresignRequest presignRequest = PutObjectPresignRequest.builder()
                .signatureDuration(validity)
                .putObjectRequest(r -> r.bucket(bucketName).key(key))
                .build();
            
            return presigner.presignPutObject(presignRequest).url().toString();
        }
    }
    
    // Pre-signed download URL
    public String generatePresignedDownloadUrl(String key, Duration validity) {
        try (S3Presigner presigner = S3Presigner.create()) {
            GetObjectPresignRequest presignRequest = GetObjectPresignRequest.builder()
                .signatureDuration(validity)
                .getObjectRequest(r -> r.bucket(bucketName).key(key))
                .build();
            
            return presigner.presignGetObject(presignRequest).url().toString();
        }
    }
    
    // Large file upload with multipart
    public void uploadLargeFile(String key, Path filePath) {
        UploadFileRequest uploadRequest = UploadFileRequest.builder()
            .putObjectRequest(r -> r.bucket(bucketName).key(key))
            .source(filePath)
            .build();
        
        CompletedFileUpload upload = transferManager.uploadFile(uploadRequest).completionFuture().join();
        log.info("Large file uploaded: s3://{}/{}", bucketName, key);
    }
}
```

---

## 6. SQS and SNS — Messaging

### 💻 Complete working code

```java
// Spring Cloud AWS SQS Listener
@Component
@Slf4j
public class OrderSqsConsumer {
    
    @SqsListener(value = "${aws.sqs.order-queue-url}")
    public void handleOrderMessage(
        OrderMessage message,
        @Header("MessageGroupId") String groupId,
        SqsMessageDeletionPolicy.NEVER  // manual ack (Spring Cloud AWS 3.x)
    ) {
        log.info("Received order message: orderId={}", message.orderId());
        try {
            orderService.process(message);
            // Spring Cloud AWS auto-deletes message on successful return
        } catch (Exception ex) {
            log.error("Failed to process order: {}", message.orderId(), ex);
            throw ex;  // re-throw → message not deleted → goes to DLQ after maxReceiveCount
        }
    }
}

// SNS — publish notifications to multiple subscribers
@Service
@RequiredArgsConstructor
public class SnsNotificationService {
    
    private final SnsClient snsClient;
    
    @Value("${aws.sns.order-events-topic-arn}")
    private String topicArn;
    
    public void publishOrderPlaced(Order order) {
        Map<String, MessageAttributeValue> messageAttributes = Map.of(
            "eventType", MessageAttributeValue.builder()
                .dataType("String")
                .stringValue("OrderPlaced")
                .build()
        );
        
        PublishRequest request = PublishRequest.builder()
            .topicArn(topicArn)
            .message(objectMapper.writeValueAsString(new OrderPlacedEvent(order)))
            .messageGroupId(order.getCustomerId().toString())  // for FIFO topics
            .messageDeduplicationId(order.getId().toString())  // dedup FIFO
            .messageAttributes(messageAttributes)
            .build();
        
        snsClient.publish(request);
    }
}
```

---

## 7. Lambda — Serverless

### 💻 Complete working code

```java
// Spring Boot Lambda with AWS Lambda Powertools
@SpringBootApplication
public class LambdaApplication implements RequestHandler<APIGatewayProxyRequestEvent, APIGatewayProxyResponseEvent> {
    
    private static ApplicationContext context;
    
    static {
        context = SpringApplication.run(LambdaApplication.class);
    }
    
    @Override
    public APIGatewayProxyResponseEvent handleRequest(
        APIGatewayProxyRequestEvent input,
        Context lambdaContext
    ) {
        OrderHandler handler = context.getBean(OrderHandler.class);
        return handler.handle(input);
    }
}

@Component
@RequiredArgsConstructor
@Slf4j
public class OrderHandler {
    
    private final OrderService orderService;
    private final ObjectMapper objectMapper;
    
    @Traced  // AWS Lambda Powertools tracing
    @Logged  // structured logging
    public APIGatewayProxyResponseEvent handle(APIGatewayProxyRequestEvent input) {
        try {
            CreateOrderRequest request = objectMapper.readValue(
                input.getBody(), CreateOrderRequest.class);
            
            Order order = orderService.create(request);
            
            return APIGatewayProxyResponseEvent.builder()
                .withStatusCode(201)
                .withBody(objectMapper.writeValueAsString(OrderResponse.from(order)))
                .withHeaders(Map.of("Content-Type", "application/json"))
                .build();
                
        } catch (Exception ex) {
            log.error("Handler failed", ex);
            return APIGatewayProxyResponseEvent.builder()
                .withStatusCode(500)
                .withBody("{\"error\": \"Internal server error\"}")
                .build();
        }
    }
}

// GraalVM native for fast Lambda cold starts (~10ms vs 2-5s for JVM)
// spring-boot:build-image with native profile
```

---

## 8. IAM — Identity and Access Management

### 🔍 Deep explanation

```json
// IAM Policy for Order Service — least privilege
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:GetObject",
                "s3:PutObject"
            ],
            "Resource": "arn:aws:s3:::order-attachments-prod/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "sqs:SendMessage",
                "sqs:ReceiveMessage",
                "sqs:DeleteMessage",
                "sqs:GetQueueAttributes"
            ],
            "Resource": "arn:aws:sqs:us-east-1:123456789:order-events.fifo"
        },
        {
            "Effect": "Allow",
            "Action": [
                "secretsmanager:GetSecretValue"
            ],
            "Resource": "arn:aws:secretsmanager:us-east-1:123456789:secret:prod/order-service/*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "rds-db:connect"
            ],
            "Resource": "arn:aws:rds-db:us-east-1:123456789:dbuser:*/orders_user"
        }
    ]
}
```

---

## 9. VPC — Networking

### 🔍 Deep explanation

```
VPC: 10.0.0.0/16 (65,536 IPs)
├── Public Subnets (10.0.0.0/20, 10.0.16.0/20, 10.0.32.0/20)
│   ├── Internet Gateway attached
│   ├── NAT Gateway (for private subnets to reach internet)
│   └── Load Balancers, Bastion hosts
│
└── Private Subnets (10.0.128.0/20, 10.0.144.0/20, 10.0.160.0/20)
    ├── Application servers (EC2, EKS nodes)
    ├── No direct internet access (outbound via NAT Gateway)
    └── RDS, ElastiCache, MSK (databases/queues)

Security Groups (stateful firewalls):
  ALB-SG:       inbound 80, 443 from 0.0.0.0/0
  App-SG:       inbound 8080 from ALB-SG only
  DB-SG:        inbound 5432 from App-SG only
  Kafka-SG:     inbound 9092 from App-SG only
```

---

## 10. CloudWatch — Observability

### 💻 Complete working code

```yaml
# application-aws.yml — CloudWatch metrics and logs
management:
  cloudwatch:
    metrics:
      export:
        enabled: true
        namespace: OrderService/Metrics
        step: 60s  # send metrics every 60 seconds

logging:
  appenders:
    - type: cloudwatch
      logGroupName: /order-service/application
      logStreamName: ${POD_NAME:unknown}
```

```java
// Custom CloudWatch alarm via CDK/CloudFormation
// Alarm: error rate > 1% for 5 minutes
CloudWatch.Alarm.builder()
    .alarmName("OrderService-ErrorRate-High")
    .namespace("OrderService/Metrics")
    .metricName("http_server_requests_seconds_count")
    .dimensions(List.of(
        Dimension.builder().name("status").value("5xx").build()
    ))
    .comparisonOperator(ComparisonOperator.GREATER_THAN_THRESHOLD)
    .threshold(0.01)  // 1% error rate
    .evaluationPeriods(5)
    .alarmActions(List.of(snsAlertTopicArn))
    .build();
```

---

## 11. Spring Boot on AWS

### 💻 Complete working code

```yaml
# application-aws.yml
spring:
  config:
    import:
      - "aws-secretsmanager:/prod/order-service"  # pulls all keys from Secrets Manager
      - "aws-parameterstore:/prod/order-service/"  # pulls from Parameter Store
      
  datasource:
    url: ${spring.datasource.url}  # from Secrets Manager
    
  cloud:
    aws:
      region:
        static: us-east-1
      credentials:
        use-default-aws-credentials-chain: true  # uses IRSA in K8s
```

**Spring Cloud AWS dependencies:**
```xml
<dependency>
    <groupId>io.awspring.cloud</groupId>
    <artifactId>spring-cloud-aws-starter</artifactId>
</dependency>
<dependency>
    <groupId>io.awspring.cloud</groupId>
    <artifactId>spring-cloud-aws-starter-s3</artifactId>
</dependency>
<dependency>
    <groupId>io.awspring.cloud</groupId>
    <artifactId>spring-cloud-aws-starter-sqs</artifactId>
</dependency>
<dependency>
    <groupId>io.awspring.cloud</groupId>
    <artifactId>spring-cloud-aws-starter-secrets-manager</artifactId>
</dependency>
```

---

## 12. Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Hardcoded AWS credentials | Security breach, key rotation nightmare | Use IAM roles (IRSA for K8s, Instance Profile for EC2) |
| Resources in default VPC | Poor isolation, shared with everything | Create dedicated VPC with proper subnets |
| `*` permissions in IAM policies | Overly permissive — blast radius if compromised | Least privilege: exact service/action/resource |
| Not enabling RDS encryption | Data at rest unencrypted | `storage_encrypted = true` on all RDS instances |
| No S3 bucket versioning | Overwritten files unrecoverable | Enable versioning + Object Lock for critical data |
| SQS message without DLQ | Failed messages silently discarded | Every SQS queue needs a Dead Letter Queue |
| Single AZ deployment | AZ failure = full outage | Deploy across at least 2 AZs (3 for critical) |
| Not setting memory for Lambda | Default 128MB — usually OOM for JVM | Set 512-1024MB for JVM Lambdas |
| Lambda JVM cold starts | 2-10s for JVM init on first invocation | Use GraalVM native or provisioned concurrency |
| Public S3 bucket | Data exposed to internet | Block all public access by default; use presigned URLs |

---

## 13. Best Practices

1. **IRSA over access keys** — Never embed AWS access keys; use IAM Roles for Service Accounts in K8s
2. **Secrets Manager for credentials** — `spring.config.import: aws-secretsmanager:...` instead of env vars
3. **Multi-AZ everything** — RDS Multi-AZ, EKS nodes in 3 AZs, SQS (already replicated)
4. **VPC endpoints** — S3/DynamoDB/Secrets Manager via VPC endpoint — traffic stays in AWS network
5. **Cost tagging** — Tag all resources with `team`, `service`, `environment`; use Cost Explorer
6. **CloudTrail** — Enable across all regions + all services for audit; send to S3 + CloudWatch
7. **GuardDuty** — Enable for threat detection; costs pennies, catches compromised credentials
8. **Reserved Instances / Savings Plans** — 30-60% cost savings for predictable workloads
9. **Auto Scaling for EC2/EKS** — HPA for K8s pods; ASG for EC2; KEDA for event-driven
10. **X-Ray tracing** — Enable for Lambda + ALB + API Gateway; correlate with CloudWatch Logs

---

## 14. Interview Q&A

**Q1: What is the difference between SQS and SNS?**

**SQS** (Simple Queue Service) is a message queue — point-to-point. One producer sends, one consumer group reads. Messages persist until consumed (or TTL). Use for: task queues, decoupling services, load leveling. FIFO SQS guarantees ordering.

**SNS** (Simple Notification Service) is pub/sub — fan-out. One publisher, multiple subscribers. SNS can deliver to: SQS queues, Lambda functions, HTTP endpoints, email, SMS. Use for: broadcasting events to multiple consumers, notifications.

Common pattern: SNS → multiple SQS queues (fan-out queue). Order placed → SNS → [Inventory SQS, Email SQS, Analytics SQS]

**Q2: How do IAM roles work vs IAM users?**

IAM Users have permanent credentials (access key + secret). Credentials can be stolen, are hard to rotate.

IAM Roles have no permanent credentials — generate temporary credentials via STS `AssumeRole`. EC2 instances use Instance Profiles (role attached to instance), K8s pods use IRSA (IAM Roles for Service Accounts — role assumed via OIDC federation). Applications never see long-term credentials — AWS SDK calls STS automatically.

Best practice: no IAM users for applications; only roles. IAM users only for human console access, with MFA enforced.

**Q3: What is the difference between RDS and Aurora?**

RDS runs standard PostgreSQL/MySQL on EC2 instances. You pick the instance type; storage is EBS.

Aurora is AWS's rewrite of PostgreSQL/MySQL. The storage layer is a distributed, self-healing cluster replicated 6 ways across 3 AZs (vs RDS's 2-way EBS sync). Aurora is 3x faster for reads, supports read replicas that lag by < 100ms, has automatic failover in ~30s, and Aurora Serverless v2 scales from 0.5 to 128 ACUs automatically. More expensive per hour but often cheaper overall due to efficiency.

**Q4: How do you secure S3 buckets?**

1. **Block Public Access** — enable for all buckets by default
2. **Bucket policy** — restrict to specific IAM roles/accounts
3. **Server-side encryption** — SSE-S3 (AWS managed) or SSE-KMS (customer key)
4. **Versioning** — recover from accidental deletes/overwrites
5. **Object Lock** — WORM compliance (can't delete)
6. **Access Logging** — log all access to audit bucket
7. **Pre-signed URLs** — for temporary client-direct access (not your server)
8. **VPC Endpoint** — S3 traffic doesn't leave AWS network
9. **Glacier** — automatically transition old data to cheap archival storage
