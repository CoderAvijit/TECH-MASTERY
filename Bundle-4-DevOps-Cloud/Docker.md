# Docker — Complete Guide

## Table of Contents
1. [What is Docker](#1-what-is-docker)
2. [Docker Architecture](#2-docker-architecture)
3. [Dockerfile Best Practices](#3-dockerfile-best-practices)
4. [Docker for Spring Boot](#4-docker-for-spring-boot)
5. [Docker Compose](#5-docker-compose)
6. [Multi-Stage Builds](#6-multi-stage-builds)
7. [Docker Networking and Volumes](#7-docker-networking-and-volumes)
8. [Container Security](#8-container-security)
9. [Docker Registry and Image Management](#9-docker-registry-and-image-management)
10. [Common Mistakes](#10-common-mistakes)
11. [Version Evolution](#11-version-evolution)
12. [Best Practices](#12-best-practices)
13. [Interview Q&A](#13-interview-qa)

---

## 1. What is Docker

### 📖 Definition
Docker is a platform for developing, shipping, and running applications in containers — isolated, lightweight runtime environments that package an application with all its dependencies (code, runtime, libraries, configuration) into a single portable unit.

### 💡 Why it exists
"Works on my machine" was every developer's nightmare. Different OS versions, library conflicts, missing environment variables, wrong Java version — deployment was unpredictable. Docker packages the application with its entire runtime environment, ensuring the same image runs identically on developer laptop, CI server, staging, and production.

### 🌍 Real-world analogy
Docker containers are like shipping containers. Before standardized shipping containers, cargo was loaded piece by piece — slow, inconsistent, and incompatible between ships. Standardized containers are loaded the same way regardless of the ship (infrastructure). Docker containers are the software equivalent: same container runs on any Docker-capable host.

### 🔍 Deep explanation

**Containers vs Virtual Machines:**
```
Virtual Machine:
┌─────────────────────────────────────┐
│  App A  │  App B  │  App C          │
│  Libs   │  Libs   │  Libs           │
│  Guest OS│ Guest OS│ Guest OS       │  ← each VM has full OS (GBs)
│─────────────────────────────────────│
│         Hypervisor                  │
│         Host OS                     │
│         Hardware                    │
└─────────────────────────────────────┘

Container:
┌─────────────────────────────────────┐
│  App A  │  App B  │  App C          │
│  Libs   │  Libs   │  Libs           │
│─────────────────────────────────────│
│         Docker Engine               │  ← shared kernel
│         Host OS (kernel)            │
│         Hardware                    │
└─────────────────────────────────────┘

Containers: smaller (MBs), faster startup (seconds), less overhead
VMs: stronger isolation, different OS support
```

**Docker components:**
- **Image** — Read-only template (like a class in OOP)
- **Container** — Running instance of an image (like an object)
- **Dockerfile** — Instructions to build an image
- **Registry** — Storage for images (Docker Hub, ECR, GCR)
- **Docker Engine** — Runtime that builds and runs containers
- **Docker Compose** — Multi-container orchestration for local dev

---

## 2. Docker Architecture

### 🔍 Deep explanation

```
Docker CLI (docker build, docker run, docker push)
     │
     ▼ REST API
Docker Daemon (dockerd)
     │
     ├── containerd (manages container lifecycle)
     │     └── runc (OCI runtime — actually starts containers)
     │
     └── Image Store (layers stored on disk)
           /var/lib/docker/overlay2/

Image layers (copy-on-write):
ubuntu:22.04          ← base layer (shared across all images using ubuntu)
  └── openjdk:17-jre  ← JRE layer (shared across all Java images)
       └── myapp:1.0  ← app layer (just the JAR — kilobytes)

Container = image layers (read-only) + thin writable layer
Writable layer: only changes (logs, temp files) written here
                Deleted when container stops (unless volume mounted)
```

**Image naming:**
```
registry/repository:tag
docker.io/library/nginx:1.25-alpine
└──────┘ └──────────────┘ └───────┘
registry   repository      tag

myregistry.example.com/myteam/order-service:2.1.0-abc123f
└──────────────────────────────────────────┘ └──────────┘
              repository                         tag
```

---

## 3. Dockerfile Best Practices

### ❌ Bad Dockerfile
```dockerfile
# DON'T — single layer, huge image, runs as root, full JDK
FROM ubuntu:latest
RUN apt-get install -y openjdk-17-jdk maven
COPY . /app
WORKDIR /app
RUN mvn package
CMD ["java", "-jar", "target/app.jar"]
```

Problems:
- `latest` tag: non-deterministic, breaks on new Ubuntu release
- Full JDK in production: 500MB+ unnecessary
- Runs as root: security risk
- Source code + build tools in image: huge and insecure
- No layer caching: every build rebuilds everything

### ✅ Good Dockerfile

```dockerfile
# ── Build Stage ──────────────────────────────────────────────
FROM eclipse-temurin:21-jdk-alpine AS builder

WORKDIR /workspace

# Cache dependencies layer (only re-runs when pom.xml changes)
COPY pom.xml .
COPY .mvn .mvn
COPY mvnw .
RUN chmod +x mvnw && ./mvnw dependency:go-offline -q

# Build (re-runs when source changes)
COPY src src
RUN ./mvnw package -DskipTests -q

# Extract layers for optimized Docker caching
RUN java -Djarmode=layertools -jar target/*.jar extract

# ── Runtime Stage ────────────────────────────────────────────
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

# Security: non-root user
RUN addgroup --system --gid 1001 appgroup && \
    adduser --system --uid 1001 --ingroup appgroup appuser

# Install only what's needed for health checks
RUN apk add --no-cache curl

# Copy only the layers (not the fat JAR)
COPY --from=builder --chown=appuser:appgroup /workspace/dependencies/ ./
COPY --from=builder --chown=appuser:appgroup /workspace/spring-boot-loader/ ./
COPY --from=builder --chown=appuser:appgroup /workspace/snapshot-dependencies/ ./
COPY --from=builder --chown=appuser:appgroup /workspace/application/ ./

USER appuser

EXPOSE 8080

# JVM tuning for containers
ENV JAVA_OPTS="-XX:MaxRAMPercentage=75.0 -XX:+UseContainerSupport -XX:+UseG1GC"

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
    CMD curl -f http://localhost:8080/actuator/health || exit 1

ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

---

## 4. Docker for Spring Boot

### 💻 Complete working code

**Spring Boot Buildpacks (no Dockerfile needed):**
```bash
# pom.xml — Spring Boot's build-image
./mvnw spring-boot:build-image \
  -Dspring-boot.build-image.imageName=myregistry.io/order-service:${VERSION}

# Uses Cloud Native Buildpacks:
# - Auto-detects Java version
# - Creates optimized layered image
# - Non-root user by default
# - Memory calculator built-in
```

**JVM container-aware settings:**
```yaml
# application.yml
spring:
  application:
    name: order-service

# Docker environment variables
---
spring:
  config:
    activate:
      on-profile: docker
  datasource:
    url: ${DATABASE_URL:jdbc:postgresql://postgres:5432/orders}
    username: ${DATABASE_USERNAME:orders}
    password: ${DATABASE_PASSWORD}
  data:
    redis:
      host: ${REDIS_HOST:redis}
      port: ${REDIS_PORT:6379}
  kafka:
    bootstrap-servers: ${KAFKA_BOOTSTRAP_SERVERS:kafka:9092}
```

**Dockerfile with proper Spring Boot layering:**
```dockerfile
FROM eclipse-temurin:21-jre-alpine AS runner

WORKDIR /app

# Non-root user
RUN addgroup -S spring && adduser -S spring -G spring

# Spring Boot layered JAR (created by -Djarmode=layertools)
COPY --chown=spring:spring dependencies/ ./
COPY --chown=spring:spring spring-boot-loader/ ./
COPY --chown=spring:spring snapshot-dependencies/ ./
COPY --chown=spring:spring application/ ./

USER spring:spring

# Container-aware JVM: uses cgroup memory limits
ENV JAVA_TOOL_OPTIONS="\
  -XX:+UseContainerSupport \
  -XX:MaxRAMPercentage=75.0 \
  -XX:InitialRAMPercentage=50.0 \
  -XX:+UseG1GC \
  -XX:+ExitOnOutOfMemoryError \
  -Djava.security.egd=file:/dev/./urandom \
  -Dspring.profiles.active=${SPRING_PROFILES_ACTIVE:default}"

EXPOSE 8080

ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

---

## 5. Docker Compose

### 💻 Complete working code

```yaml
# docker-compose.yml — full microservices local dev environment
version: '3.9'

services:
  # ── Infrastructure ─────────────────────────────────────────
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: apppassword
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d appdb"]
      interval: 10s
      timeout: 5s
      retries: 5
      
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes --requirepass redispassword
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 3
      
  zookeeper:
    image: confluentinc/cp-zookeeper:7.6.0
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
    
  kafka:
    image: confluentinc/cp-kafka:7.6.0
    depends_on:
      - zookeeper
    ports:
      - "9092:9092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092,PLAINTEXT_INTERNAL://kafka:29092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,PLAINTEXT_INTERNAL:PLAINTEXT
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: "false"
      
  # ── Application Services ────────────────────────────────────
  order-service:
    build:
      context: ./order-service
      dockerfile: Dockerfile
      target: runner
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: docker
      DATABASE_URL: jdbc:postgresql://postgres:5432/orders
      DATABASE_USERNAME: appuser
      DATABASE_PASSWORD: apppassword
      KAFKA_BOOTSTRAP_SERVERS: kafka:29092
      REDIS_HOST: redis
      REDIS_PASSWORD: redispassword
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
      kafka:
        condition: service_started
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      start_period: 60s
      retries: 3
    deploy:
      resources:
        limits:
          memory: 512m
          cpus: '0.5'

volumes:
  postgres_data:
  redis_data:

networks:
  default:
    name: app-network
```

**Docker Compose override files:**
```yaml
# docker-compose.override.yml (for local dev — auto-merged)
services:
  order-service:
    build:
      target: builder  # build from source locally
    volumes:
      - ./order-service/src:/workspace/src  # hot reload
    environment:
      JAVA_TOOL_OPTIONS: "-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005"
    ports:
      - "5005:5005"  # debugger port
      
# docker-compose.prod.yml (for production)
# docker compose -f docker-compose.yml -f docker-compose.prod.yml up
services:
  order-service:
    image: myregistry.io/order-service:${IMAGE_TAG}
    restart: unless-stopped
```

---

## 6. Multi-Stage Builds

### 🔍 Deep explanation

```dockerfile
# ── Stage 1: Test ──────────────────────────────────────────────
FROM eclipse-temurin:21-jdk-alpine AS tester

WORKDIR /workspace
COPY pom.xml mvnw .mvn/ ./
RUN ./mvnw dependency:go-offline -q
COPY src src
RUN ./mvnw test  # runs tests in CI

# ── Stage 2: Build ─────────────────────────────────────────────
FROM tester AS builder
RUN ./mvnw package -DskipTests -q && \
    java -Djarmode=layertools -jar target/*.jar extract

# ── Stage 3: Native Image (GraalVM) ────────────────────────────
FROM ghcr.io/graalvm/native-image-community:21 AS native-builder
WORKDIR /workspace
COPY --from=builder /workspace/target/*.jar app.jar
RUN native-image --no-fallback -jar app.jar app

# ── Stage 4: Minimal Runtime ───────────────────────────────────
FROM scratch AS native-runner  # literally empty base image!
COPY --from=native-builder /workspace/app /app
EXPOSE 8080
ENTRYPOINT ["/app"]
# Result: ~30MB image, ~50ms startup vs ~300ms JVM

# ── Stage 5: JVM Runtime (default) ────────────────────────────
FROM eclipse-temurin:21-jre-alpine AS runner
WORKDIR /app
COPY --from=builder /workspace/dependencies/ ./
COPY --from=builder /workspace/spring-boot-loader/ ./
COPY --from=builder /workspace/snapshot-dependencies/ ./
COPY --from=builder /workspace/application/ ./
USER nobody
EXPOSE 8080
ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

```bash
# Build specific stage:
docker build --target tester -t order-service:test .    # just run tests
docker build --target runner -t order-service:jvm .     # JVM image
docker build --target native-runner -t order-service:native .  # native image
```

---

## 7. Docker Networking and Volumes

### 🔍 Deep explanation

**Networks:**
```bash
# Types:
# bridge (default): containers communicate by name within same network
# host: container uses host's network stack (no isolation, Linux only)
# overlay: multi-host networking (Docker Swarm)
# none: no networking

# Create custom network
docker network create app-network --driver bridge

# Containers on same network can reach each other by service name
docker run -d --name postgres --network app-network postgres:16
docker run -d --name order-service --network app-network \
  -e DATABASE_URL=jdbc:postgresql://postgres:5432/db \  # "postgres" is the hostname!
  order-service:latest
```

**Volumes:**
```bash
# Types:
# Named volume (docker manages): data persists across container restarts
docker volume create postgres_data
docker run -v postgres_data:/var/lib/postgresql/data postgres:16

# Bind mount (host path): source code, config files
docker run -v /host/path:/container/path myapp

# tmpfs mount (memory only): sensitive data that shouldn't persist
docker run --tmpfs /tmp myapp

# Volume backup
docker run --rm -v postgres_data:/data -v $(pwd):/backup alpine \
  tar czf /backup/postgres-backup.tar.gz /data
```

---

## 8. Container Security

### 🔍 Deep explanation

```dockerfile
# Security best practices in Dockerfile:

# 1. Non-root user
RUN addgroup -S app && adduser -S app -G app
USER app:app

# 2. Read-only filesystem
# docker run --read-only --tmpfs /tmp myapp

# 3. No new privileges
# docker run --security-opt=no-new-privileges myapp

# 4. Minimal base image
FROM eclipse-temurin:21-jre-alpine  # Alpine: 5MB vs Ubuntu: 70MB
# Or scratch/distroless for native images

# 5. Specific, pinned versions
FROM eclipse-temurin:21.0.3_9-jre-alpine  # digest-pinned is even better
# FROM eclipse-temurin@sha256:abc123...   # immune to tag mutation

# 6. No SUID/SGID binaries
RUN find / -perm /6000 -type f -exec chmod a-s {} \; 2>/dev/null || true

# 7. Remove package manager after use
RUN apk add --no-cache curl && \
    rm -rf /var/cache/apk/*
```

```yaml
# docker-compose security settings:
services:
  order-service:
    security_opt:
      - no-new-privileges:true
    read_only: true
    tmpfs:
      - /tmp
      - /var/run
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE  # only if binding port < 1024
    user: "1001:1001"
```

---

## 9. Docker Registry and Image Management

### 🔍 Deep explanation

```bash
# Tagging strategy
docker build -t myregistry.io/order-service:2.1.0 .
docker build -t myregistry.io/order-service:2.1.0-abc123f .  # git SHA
docker build -t myregistry.io/order-service:latest .  # current stable

# Multi-platform builds (for M1 Mac + AWS x86_64)
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --push \
  -t myregistry.io/order-service:2.1.0 .

# Image scan for vulnerabilities
docker scout cves myregistry.io/order-service:2.1.0
# or: trivy image myregistry.io/order-service:2.1.0

# Layer inspection
docker history myregistry.io/order-service:2.1.0
docker inspect myregistry.io/order-service:2.1.0

# Cleanup
docker image prune -a --filter "until=168h"  # remove images older than 7 days
docker system prune --volumes              # remove all unused resources
```

**GitHub Actions CI/CD:**
```yaml
# .github/workflows/build.yml
name: Build and Push

on:
  push:
    branches: [main]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
        
      - name: Login to registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
          
      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: ${{ github.ref == 'refs/heads/main' }}
          tags: |
            ghcr.io/${{ github.repository }}:latest
            ghcr.io/${{ github.repository }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          platforms: linux/amd64,linux/arm64
```

---

## 10. Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| `FROM ubuntu:latest` | Non-deterministic; breaks on new Ubuntu | Pin: `FROM ubuntu:22.04` or use Alpine |
| Running as root | Container breakout = root on host | `USER appuser` with UID 1001 |
| Copying entire source code | Image too large, source exposed | `.dockerignore`, multi-stage builds |
| Fat JAR without layers | Full JAR rebuilt on any change | Use `spring-boot:build-image` or layered Dockerfile |
| No `.dockerignore` | Node_modules, .git, IDE files copied | Add `.dockerignore` with `**/.git`, `**/node_modules` |
| Hardcoded credentials | Secrets in image layers, in Git | Environment variables or Docker secrets |
| `CMD` instead of `ENTRYPOINT` for main process | PID 1 wrong; signals not forwarded | `ENTRYPOINT` for main process; `CMD` for default args |
| Large image with dev tools | Debug tools (gdb, strace) in production | Multi-stage: build tools only in builder stage |
| No health check | Orchestrator can't know if app is ready | `HEALTHCHECK CMD curl -f http://localhost:8080/actuator/health` |
| Storing app state in container filesystem | Lost on container restart | Use volumes for persistent data |

---

## 11. Version Evolution

| Version | Key Features |
|---------|-------------|
| Docker 1.0 (2014) | Production release |
| Docker 1.9 (2015) | Docker Compose, named volumes |
| Docker 17.05 (2017) | Multi-stage builds |
| Docker 19.03 (2019) | BuildKit (fast, parallel builds) |
| Docker 20.10 (2020) | Docker Compose V2, rootless mode |
| Docker 23.0 (2023) | BuildKit default, improved security |
| Docker 25.0 (2024) | Docker Desktop improvements, Build Cloud |
| Docker Engine 26.0 (2024) | OCI image spec improvements |

---

## 12. Best Practices

1. **Multi-stage builds** — Build in JDK image, run in JRE image; never ship build tools
2. **Layer caching** — Put dependencies before source code in Dockerfile; `COPY pom.xml` then `RUN mvn dep:go-offline` then `COPY src`
3. **Non-root user** — Always create and `USER appuser`; UID 1000+ for Kubernetes compatibility
4. **Pinned base images** — Specific tags, not `latest`; use digest (`@sha256:...`) for critical images
5. **`.dockerignore`** — Exclude `.git`, `node_modules`, test reports, IDE files from build context
6. **Health checks** — Both `HEALTHCHECK` in Dockerfile and readiness/liveness for Kubernetes
7. **Read-only filesystem** — `--read-only` with `--tmpfs /tmp`; prevents runtime compromise persistence
8. **Environment-specific config** — Use `ENV` for defaults, override with `docker run -e` or Compose `environment`
9. **Scan images** — Run `trivy` or `docker scout` in CI pipeline; block deployments with critical CVEs
10. **Minimize image size** — Alpine base, no dev tools, no source code; aim for < 200MB for JVM apps

---

## 13. Interview Q&A

**Q1: What is the difference between a Docker image and a container?**

An image is a read-only, immutable template — like a class in OOP. It's a snapshot of a filesystem at a point in time, stored as layers. A container is a running instance of an image — like an object. It adds a thin writable layer on top of the image layers. Multiple containers can run from the same image independently.

**Q2: How does Docker layer caching work and how do you optimize it?**

Each `Dockerfile` instruction creates a new layer. Docker caches layers — if nothing in a layer or its inputs has changed, it reuses the cached layer. Layers invalidate from top to bottom: if layer 3 is cache-missed, all subsequent layers also rebuild.

Optimization: put frequently-changing instructions LAST. For Java apps:
1. Copy `pom.xml` → run `mvn dependency:go-offline` (cached until dependencies change)
2. Copy source code → run `mvn package` (rebuilds on every source change)
This way, dependency download (slow, ~2 min) is cached; only compilation (fast, ~30s) runs on code changes.

**Q3: What is Docker Compose and when would you use it?**

Docker Compose defines and runs multi-container applications from a YAML file. It handles: starting containers in dependency order, creating shared networks (containers talk by service name), managing volumes, and passing environment variables.

Use it for: local development environments (replaces manual `docker run` scripts), CI/CD test environments (spin up DB + Kafka + app for integration tests), and simple single-host deployments. For production multi-host deployments, use Kubernetes instead.

**Q4: How do you make JVM applications container-aware?**

By default, JVM reads the host's total memory, not the container's memory limit — can cause OOM kills if container limit < host memory.

Fixes:
- `-XX:+UseContainerSupport` (default in JDK 11+): JVM reads cgroup memory limits
- `-XX:MaxRAMPercentage=75.0`: use 75% of container's memory limit for heap
- Verify with `docker run --memory=512m myapp java -XX:+PrintFlagsFinal -version | grep MaxHeap`

For CPU: JVM also auto-detects CPU quota from cgroups for `Runtime.availableProcessors()`.

**Q5: What is a multi-stage Docker build and why is it important?**

Multi-stage builds use multiple `FROM` statements in one Dockerfile. Each stage starts from a different base image. You can `COPY --from=<stage>` artifacts between stages.

Importance:
- **Build stage**: JDK + Maven + full build tools (1GB+) — needed only to compile
- **Runtime stage**: JRE only (~100MB) — nothing unnecessary
- Final image contains ONLY what's needed to run, not to build
- Source code never in production image — security + size

Without multi-stage, you'd either ship a huge image with build tools, or maintain two separate Dockerfiles and a shell script to orchestrate them.
