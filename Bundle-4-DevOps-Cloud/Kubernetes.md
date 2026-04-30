# Kubernetes — Complete Guide

## Table of Contents
1. [What is Kubernetes](#1-what-is-kubernetes)
2. [Kubernetes Architecture](#2-kubernetes-architecture)
3. [Core Objects — Pod, Deployment, Service](#3-core-objects--pod-deployment-service)
4. [Configuration — ConfigMap and Secret](#4-configuration--configmap-and-secret)
5. [Persistent Storage](#5-persistent-storage)
6. [Networking and Ingress](#6-networking-and-ingress)
7. [Scaling and Autoscaling](#7-scaling-and-autoscaling)
8. [Health Checks — Liveness and Readiness](#8-health-checks--liveness-and-readiness)
9. [Helm — Package Manager](#9-helm--package-manager)
10. [Spring Boot on Kubernetes](#10-spring-boot-on-kubernetes)
11. [Common Mistakes](#11-common-mistakes)
12. [Version Evolution](#12-version-evolution)
13. [Best Practices](#13-best-practices)
14. [Interview Q&A](#14-interview-qa)

---

## 1. What is Kubernetes

### 📖 Definition
Kubernetes (K8s) is an open-source container orchestration platform for automating deployment, scaling, and management of containerized applications. It manages clusters of machines, scheduling containers across nodes, handling failures, scaling workloads, and managing service discovery.

### 💡 Why it exists
Running Docker containers at scale in production requires: auto-restart on crash, load balancing across replicas, rolling updates without downtime, auto-scaling on traffic spikes, secret management, storage management, and health-based routing. Docker alone can't do this. Kubernetes automates all of it.

### 🌍 Real-world analogy
Kubernetes is like an airline operations system. You tell it "I need 5 flights from NY to London" — it figures out which planes (nodes) are available, assigns routes (scheduling), automatically replaces broken planes (self-healing), adds more flights when demand spikes (autoscaling), and ensures passengers get to the right gate (service discovery/routing). You declare the desired state; Kubernetes makes it happen.

### 🔍 Deep explanation

**K8s vs Docker Swarm:**
| Aspect | Kubernetes | Docker Swarm |
|--------|-----------|--------------|
| Complexity | High | Low |
| Scaling | Sophisticated (HPA, VPA, KEDA) | Basic |
| Networking | Advanced (CNI plugins) | Simple overlay |
| Storage | PVC, StorageClasses | Limited |
| Ecosystem | Massive (Helm, Operators, service mesh) | Small |
| Use case | Production at scale | Simple multi-host |

---

## 2. Kubernetes Architecture

### 🔍 Deep explanation

```
Kubernetes Cluster
├── Control Plane (master nodes)
│   ├── kube-apiserver     ← REST API, all communication goes through here
│   ├── etcd               ← distributed key-value store, cluster state/config
│   ├── kube-scheduler     ← decides which node runs each pod
│   └── kube-controller-manager  ← runs control loops (Deployment, ReplicaSet, etc.)
│       ├── ReplicaSet Controller  ← ensures N replicas are running
│       ├── Deployment Controller  ← manages rolling updates
│       ├── Node Controller        ← monitors node health
│       └── Service Controller     ← manages LoadBalancer services
│
└── Worker Nodes
    ├── kubelet            ← node agent, receives pod specs from apiserver
    ├── kube-proxy         ← maintains network rules (iptables/eBPF)
    ├── Container Runtime  ← (containerd, CRI-O) — runs containers
    └── Pods               ← one or more containers sharing network/storage

Control loop pattern (Kubernetes core):
  Current State → Controller observes → Compares to Desired State
  → Takes action to reconcile → Repeat

Example: ReplicaSet wants 3 pods, only 2 running
  → Creates 1 new pod to match desired state
```

---

## 3. Core Objects — Pod, Deployment, Service

### 📖 Definition
- **Pod** — Smallest deployable unit; one or more containers sharing network and storage
- **Deployment** — Manages ReplicaSets for rolling updates and desired replica count
- **Service** — Stable network endpoint for accessing pods (pods have ephemeral IPs)

### 💻 Complete working code

**Pod (bare, rarely used directly):**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: order-service-pod
  labels:
    app: order-service
spec:
  containers:
    - name: order-service
      image: myregistry.io/order-service:2.1.0
      ports:
        - containerPort: 8080
```

**Deployment (production standard):**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
  namespace: production
  labels:
    app: order-service
    version: "2.1.0"
spec:
  replicas: 3
  
  selector:
    matchLabels:
      app: order-service
  
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1         # create 1 extra pod during update
      maxUnavailable: 0   # never take pod offline until replacement is ready (zero-downtime)
  
  template:
    metadata:
      labels:
        app: order-service
        version: "2.1.0"
    
    spec:
      serviceAccountName: order-service-sa  # RBAC
      
      # Pod anti-affinity: spread across nodes
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchExpressions:
                    - key: app
                      operator: In
                      values: [order-service]
                topologyKey: kubernetes.io/hostname
      
      containers:
        - name: order-service
          image: myregistry.io/order-service:2.1.0
          
          ports:
            - containerPort: 8080
              name: http
            - containerPort: 8081
              name: actuator
          
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: "kubernetes"
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: POD_NAMESPACE
              valueFrom:
                fieldRef:
                  fieldPath: metadata.namespace
            - name: DATABASE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: order-service-secrets
                  key: database-password
          
          envFrom:
            - configMapRef:
                name: order-service-config
          
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"      # 250 millicores = 0.25 CPU cores
            limits:
              memory: "512Mi"
              cpu: "500m"
          
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8081
            initialDelaySeconds: 30
            periodSeconds: 15
            failureThreshold: 3
          
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8081
            initialDelaySeconds: 10
            periodSeconds: 5
            failureThreshold: 3
          
          startupProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8081
            failureThreshold: 30
            periodSeconds: 10  # allow 5 min for startup
          
          volumeMounts:
            - name: tmp-dir
              mountPath: /tmp
      
      volumes:
        - name: tmp-dir
          emptyDir: {}
      
      terminationGracePeriodSeconds: 60  # allow in-flight requests to complete
      
      securityContext:
        runAsNonRoot: true
        runAsUser: 1001
        fsGroup: 1001
```

**Service:**
```yaml
# ClusterIP (internal only)
apiVersion: v1
kind: Service
metadata:
  name: order-service
  namespace: production
spec:
  type: ClusterIP  # default
  selector:
    app: order-service
  ports:
    - name: http
      port: 80
      targetPort: 8080
    - name: actuator
      port: 8081
      targetPort: 8081

---
# LoadBalancer (external, cloud provider creates LB)
apiVersion: v1
kind: Service
metadata:
  name: order-service-lb
spec:
  type: LoadBalancer
  selector:
    app: order-service
  ports:
    - port: 80
      targetPort: 8080
      
---
# NodePort (external via node IP + port)
apiVersion: v1
kind: Service
metadata:
  name: order-service-nodeport
spec:
  type: NodePort
  selector:
    app: order-service
  ports:
    - port: 80
      targetPort: 8080
      nodePort: 30080  # accessible at <node-ip>:30080
```

---

## 4. Configuration — ConfigMap and Secret

### 💻 Complete working code

```yaml
# ConfigMap — non-sensitive configuration
apiVersion: v1
kind: ConfigMap
metadata:
  name: order-service-config
  namespace: production
data:
  SPRING_DATASOURCE_URL: "jdbc:postgresql://postgres-service:5432/orders"
  SPRING_DATASOURCE_USERNAME: "orders_user"
  KAFKA_BOOTSTRAP_SERVERS: "kafka-service:9092"
  REDIS_HOST: "redis-service"
  LOG_LEVEL: "INFO"
  application.yml: |
    server:
      port: 8080
    spring:
      jpa:
        open-in-view: false

---
# Secret — sensitive configuration (base64-encoded, not encrypted by default!)
apiVersion: v1
kind: Secret
metadata:
  name: order-service-secrets
  namespace: production
type: Opaque
data:
  # echo -n 'mysecretpassword' | base64
  database-password: bXlzZWNyZXRwYXNzd29yZA==
  jwt-secret: c2VjcmV0LWtleS1mb3Itandl
  stripe-api-key: c2tfdGVzdF8xMjM0NTY3ODk=

# ⚠️ Kubernetes Secrets are base64-encoded, NOT encrypted by default!
# For true encryption, use:
# 1. Sealed Secrets (kubeseal)
# 2. External Secrets Operator (pull from AWS Secrets Manager, Vault)
# 3. Kubernetes secret encryption at rest (etcd encryption)
```

**External Secrets Operator (recommended for production):**
```yaml
# Pull secrets from AWS Secrets Manager
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: order-service-secrets
spec:
  refreshInterval: 15m
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: order-service-secrets
    creationPolicy: Owner
  data:
    - secretKey: database-password
      remoteRef:
        key: prod/order-service
        property: database-password
    - secretKey: jwt-secret
      remoteRef:
        key: prod/order-service
        property: jwt-secret
```

---

## 5. Persistent Storage

```yaml
# StorageClass — defines how storage is provisioned
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp3
  encrypted: "true"
reclaimPolicy: Retain
allowVolumeExpansion: true

---
# PersistentVolumeClaim — request for storage
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-data
spec:
  accessModes: [ReadWriteOnce]  # one node read-write
  storageClassName: fast-ssd
  resources:
    requests:
      storage: 50Gi

---
# StatefulSet — for stateful apps (databases, Kafka brokers)
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          volumeMounts:
            - name: postgres-data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:  # creates PVC per replica automatically
    - metadata:
        name: postgres-data
      spec:
        accessModes: [ReadWriteOnce]
        resources:
          requests:
            storage: 50Gi
```

---

## 6. Networking and Ingress

### 💻 Complete working code

```yaml
# Ingress — routes external HTTP/HTTPS to services
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: order-service-ingress
  annotations:
    kubernetes.io/ingress.class: nginx
    nginx.ingress.kubernetes.io/rewrite-target: /$2
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/rate-limit: "100"
    nginx.ingress.kubernetes.io/rate-limit-burst-multiplier: "2"
spec:
  tls:
    - hosts:
        - api.example.com
      secretName: api-tls-cert
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /api/v1/orders(/|$)(.*)
            pathType: Prefix
            backend:
              service:
                name: order-service
                port:
                  name: http
          - path: /api/v1/products(/|$)(.*)
            pathType: Prefix
            backend:
              service:
                name: product-service
                port:
                  name: http

---
# NetworkPolicy — restrict pod-to-pod communication
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: order-service-netpol
spec:
  podSelector:
    matchLabels:
      app: order-service
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api-gateway  # only API gateway can reach order service
      ports:
        - port: 8080
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: postgres  # can only talk to postgres
        - podSelector:
            matchLabels:
              app: kafka
      ports:
        - port: 5432
        - port: 9092
```

---

## 7. Scaling and Autoscaling

### 💻 Complete working code

```yaml
# HPA — scale based on CPU/memory/custom metrics
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-service
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70  # scale up when avg CPU > 70%
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
    # Custom metric from Prometheus
    - type: Pods
      pods:
        metric:
          name: http_requests_per_second
        target:
          type: AverageValue
          averageValue: "1000"  # scale when > 1000 req/s per pod
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30  # wait 30s before scaling up again
      policies:
        - type: Pods
          value: 4           # add at most 4 pods at a time
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300  # wait 5 min before scaling down
      policies:
        - type: Pods
          value: 2           # remove at most 2 pods at a time
          periodSeconds: 60

---
# KEDA — scale to zero based on Kafka lag
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: order-consumer-scaler
spec:
  scaleTargetRef:
    name: order-consumer
  minReplicaCount: 0     # scale to zero when no messages
  maxReplicaCount: 50
  triggers:
    - type: kafka
      metadata:
        bootstrapServers: kafka:9092
        consumerGroup: order-service
        topic: orders.placed
        lagThreshold: "100"  # 1 pod per 100 messages in lag
```

---

## 8. Health Checks — Liveness and Readiness

### 🔍 Deep explanation

```yaml
# Three probe types:
# livenessProbe:  is the app alive? (restart if fails)
# readinessProbe: is the app ready to receive traffic? (remove from LB if fails)
# startupProbe:   did the app start successfully? (protects slow-starting apps)

containers:
  - name: order-service
    livenessProbe:
      httpGet:
        path: /actuator/health/liveness
        port: 8081
      initialDelaySeconds: 30   # don't check for 30s after start
      periodSeconds: 15         # check every 15s
      timeoutSeconds: 5         # timeout per check
      failureThreshold: 3       # 3 consecutive failures → restart
      successThreshold: 1       # 1 success to be live
    
    readinessProbe:
      httpGet:
        path: /actuator/health/readiness
        port: 8081
      initialDelaySeconds: 5    # check sooner than liveness
      periodSeconds: 5
      timeoutSeconds: 3
      failureThreshold: 3       # 3 failures → remove from Service endpoints
      successThreshold: 1
    
    startupProbe:
      httpGet:
        path: /actuator/health/liveness
        port: 8081
      failureThreshold: 30      # 30 * 10s = 5 minutes max startup time
      periodSeconds: 10         # check every 10s during startup
```

**Spring Boot health config:**
```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true   # enables /actuator/health/liveness and /readiness
      show-details: always
  health:
    livenessstate:
      enabled: true
    readinessstate:
      enabled: true
    db:
      enabled: true
    kafka:
      enabled: true
```

---

## 9. Helm — Package Manager

### 🔍 Deep explanation

```bash
# Install Helm chart
helm install order-service ./charts/order-service \
  --namespace production \
  --values values.production.yaml \
  --set image.tag=2.1.0

# Upgrade (rolling update)
helm upgrade order-service ./charts/order-service \
  --namespace production \
  --set image.tag=2.2.0 \
  --wait  # wait for rollout to complete

# Rollback
helm rollback order-service 1  # rollback to revision 1
```

**Helm chart structure:**
```
charts/order-service/
├── Chart.yaml           # metadata
├── values.yaml          # default values
├── values.production.yaml
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── hpa.yaml
    ├── configmap.yaml
    ├── secret.yaml
    └── _helpers.tpl     # template helpers
```

```yaml
# Chart.yaml
apiVersion: v2
name: order-service
description: Order Service Helm chart
version: 1.3.0
appVersion: "2.1.0"

# values.yaml (defaults)
image:
  repository: myregistry.io/order-service
  tag: "latest"
  pullPolicy: IfNotPresent

replicaCount: 2

resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 20
  targetCPUUtilization: 70

ingress:
  enabled: true
  host: api.example.com
  tls: true

env:
  SPRING_PROFILES_ACTIVE: kubernetes
  LOG_LEVEL: INFO
```

---

## 10. Spring Boot on Kubernetes

### 💻 Complete working code

```yaml
# application-kubernetes.yml
spring:
  application:
    name: order-service
  cloud:
    kubernetes:
      enabled: true
      config:
        enabled: true    # read ConfigMaps as Spring config
        name: order-service-config
      secrets:
        enabled: true    # read Secrets as Spring config
        name: order-service-secrets
      discovery:
        enabled: true    # use K8s service names for discovery
        
  datasource:
    url: jdbc:postgresql://postgres-service.production.svc.cluster.local:5432/orders
    # K8s DNS: <service-name>.<namespace>.svc.cluster.local:<port>

management:
  endpoint:
    health:
      probes:
        enabled: true
  shutdown:
    enabled: true  # enable graceful shutdown endpoint

server:
  shutdown: graceful  # wait for in-flight requests on shutdown
  
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s  # give 30s for in-flight requests
```

**Graceful shutdown with K8s terminationGracePeriodSeconds:**
```yaml
# Deployment:
terminationGracePeriodSeconds: 60  # K8s waits 60s before SIGKILL

# preStop hook — gives load balancer time to stop routing
lifecycle:
  preStop:
    exec:
      command: ["sleep", "15"]  # wait 15s before starting shutdown
      # Without this: LB may still route to pod during shutdown window

# Spring Boot: server.shutdown=graceful waits for active requests
# K8s terminationGracePeriodSeconds: total time allowed
# preStop + spring.lifecycle.timeout = comfortable window
```

---

## 11. Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| No resource requests/limits | Pod gets evicted (OOM), scheduling problems | Always set `requests` and `limits` |
| `latest` image tag | Non-deterministic deployments | Use specific semantic version or git SHA tag |
| No readiness probe | Traffic sent to pod before app ready | Always configure readinessProbe |
| No liveness probe | Dead pod not restarted | Configure livenessProbe with appropriate threshold |
| No pod anti-affinity | All pods on same node — one node failure = full outage | `podAntiAffinity` with `preferredDuringScheduling` |
| No `terminationGracePeriodSeconds` | Requests killed mid-flight on deployment | Set 60s; add preStop sleep; use graceful shutdown |
| Secrets in ConfigMap or env vars | Sensitive data in pod specs visible in `kubectl get` | Use Secret with External Secrets Operator |
| Running as root | Container breakout = root on node | `securityContext.runAsNonRoot: true` |
| One replica for critical services | Zero-downtime deployment impossible | Minimum 2 replicas for all production services |
| No NetworkPolicy | Any pod can reach any pod | Whitelist-only NetworkPolicy |

---

## 12. Version Evolution

| Version | Key Features |
|---------|-------------|
| K8s 1.0 (2015) | Initial release |
| K8s 1.9 (2017) | RBAC stable, Workload APIs (Deployment) stable |
| K8s 1.14 (2019) | Windows node support GA |
| K8s 1.18 (2020) | HPA v2 improvements |
| K8s 1.20 (2020) | Dockershim deprecated (CRI-O/containerd) |
| K8s 1.22 (2021) | Dockershim removed from kubelet |
| K8s 1.24 (2022) | CRI runtime required (containerd/CRI-O) |
| K8s 1.26 (2022) | HPA v2 stable, improved autoscaling |
| K8s 1.29 (2023) | Sidecar container support (GA in 1.30) |
| K8s 1.30 (2024) | Sidecar containers stable, improved scheduling |

---

## 13. Best Practices

1. **Always set resource requests AND limits** — Requests: what the pod needs; Limits: max it can use
2. **Multiple replicas** — Minimum 2 for high availability; 3+ for critical services
3. **Pod anti-affinity** — Spread replicas across nodes and availability zones
4. **Readiness + Liveness + Startup probes** — All three; startup prevents premature kills
5. **Graceful shutdown** — `server.shutdown=graceful` + `preStop` sleep + `terminationGracePeriodSeconds`
6. **GitOps** — Store all K8s manifests in Git; use ArgoCD or Flux for declarative deployment
7. **Namespace per environment** — `development`, `staging`, `production` namespaces with separate secrets
8. **External Secrets Operator** — Never store sensitive values in ConfigMaps or base64-encoded Secrets in Git
9. **NetworkPolicy from day one** — Default deny; explicitly allow only required connections
10. **Helm for packaging** — Parameterize with Helm values; one chart, multiple environments

---

## 14. Interview Q&A

**Q1: What is the difference between a Pod, Deployment, and StatefulSet?**

A **Pod** is the smallest unit — one or more containers. It's ephemeral; if it dies, K8s doesn't restart it automatically.

A **Deployment** manages stateless pods: maintains desired replica count, handles rolling updates, restarts failed pods. All pods are interchangeable.

A **StatefulSet** is for stateful applications (databases, message brokers): gives each pod a stable identity (`pod-0`, `pod-1`), stable DNS name (`pod-0.service-name`), and its own PersistentVolumeClaim. Ordered startup/shutdown. Use for PostgreSQL, Kafka, Zookeeper.

**Q2: How do liveness and readiness probes differ?**

**Readiness probe**: "Is this pod ready to receive traffic?" If it fails, the pod is removed from the Service's endpoints (no new traffic sent). The pod keeps running — it's not restarted. Use for: warming up caches, waiting for DB connection, circuit breaker open.

**Liveness probe**: "Is this pod still alive?" If it fails 3 consecutive times, kubelet kills and restarts the pod. Use for: detecting deadlocks, stuck threads — situations where the process is running but not making progress.

**Q3: How does Kubernetes handle rolling deployments?**

With `RollingUpdate` strategy (default):
1. Create 1 new pod with new image (maxSurge=1)
2. Wait for new pod to pass readiness probe
3. Terminate 1 old pod (maxUnavailable=0)
4. Repeat until all old pods replaced

With `maxUnavailable=0, maxSurge=1`: zero-downtime (always at least N pods serving, briefly N+1). With `maxUnavailable=1, maxSurge=0`: replaces in-place (never more than N pods, briefly N-1 serving).

**Q4: What is the difference between ClusterIP, NodePort, and LoadBalancer services?**

**ClusterIP** (default): Only accessible within the cluster. Gets a virtual IP that routes to pods. Use for internal service-to-service communication.

**NodePort**: Exposes service on a static port on every node (30000-32767). Accessible at `<node-ip>:<nodePort>`. Useful for development; not production.

**LoadBalancer**: Creates a cloud provider's load balancer (AWS ALB, GCP LB) with a public IP. Routes to NodePort on cluster nodes. Use for production external access, but prefer Ingress controller for HTTP services (more features, one LB for many services).

**Q5: What is RBAC in Kubernetes?**

Role-Based Access Control controls who can do what to which resources in K8s. Components:
- **ServiceAccount** — identity for pods (like a user for applications)
- **Role** — set of allowed verbs (get, list, create, delete) on specific resources in a namespace
- **ClusterRole** — same but cluster-wide
- **RoleBinding** — binds a Role to a ServiceAccount
- **ClusterRoleBinding** — binds ClusterRole to ServiceAccount cluster-wide

Best practice: each microservice has its own ServiceAccount with minimal permissions — principle of least privilege. Don't use the `default` ServiceAccount.
