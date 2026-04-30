# 100-Hour Tech-Mastery Study Plan

## Philosophy

- **Read → Understand → Code → Build** per topic. Reading alone is zero retention.
- Each session = 2 hours max. After that, diminishing returns kick in.
- Plan is ordered by dependency: Java → Spring → Microservices → Cloud → DB → HLD → Frontend.
- **The rule that matters most:** After reading each section, close the notes and write the code from memory. If you can't, re-read once. This single habit is worth more than reading everything 3 times.

---

## Hour Allocation

| Bundle | Topic | Hours |
|--------|-------|------:|
| 1 | Java OOP + LLD | 12h |
| 2 | Spring Boot | 22h |
| 3 | Microservices | 22h |
| 4 | DevOps & Cloud | 16h |
| 5 | Database & Git | 12h |
| 6 | HLD | 10h |
| 7 | Frontend | 6h |
| | **Total** | **100h** |

---

## Bundle 1 — Java OOP + LLD (12 hours)

| Session | Topic | Hours | What to Do |
|---------|-------|------:|------------|
| 1 | `javawithoops.md` — OOP (Encapsulation, Inheritance, Polymorphism, Abstraction) | 3h | Read all sections. For each concept: write the bad code first, then the good code from memory — not by copying. |
| 2 | `javawithoops.md` — Collections, Generics, Functional (streams, lambdas) | 3h | Same drill. Then open IntelliJ: solve 5 stream problems (filter+map+collect, groupingBy, flatMap). |
| 3 | `LLD.md` — SOLID + Design Patterns (Creational, Structural) | 3h | Read each pattern. Draw the UML on paper. Implement Factory, Builder, Singleton, Adapter, Decorator from scratch without looking. |
| 4 | `LLD.md` — Behavioral Patterns + LLD Case Studies | 3h | Implement Observer, Strategy, Command. Do one full LLD case study (Parking Lot or Library Management) in IntelliJ with proper interfaces and patterns. |

> **Checkpoint:** Can you design a parking lot system with proper OOP without looking at notes? If yes, move on.

---

## Bundle 2 — Spring Boot (22 hours)

| Session | Topic | Hours | What to Do |
|---------|-------|------:|------------|
| 5 | `Spring-Boot-Basics.md` — IoC, DI, Bean lifecycle, Auto-configuration | 3h | Create a new Spring Boot project from scratch. Wire beans manually, then with `@Component`, observe the difference. Debug Spring context with actuator. |
| 6 | `JPA.md` — Entity mapping, relationships, N+1 fix | 3h | Create Order + Customer + OrderItem entities. Test N+1 with `@OneToMany`, then fix with `@EntityGraph`. Verify with Hibernate SQL logging. |
| 7 | `Hibernate.md` — Session, caching, `@DynamicUpdate`, multi-tenancy | 2h | Add L2 cache with Caffeine. Enable Hibernate statistics. Compare query counts before and after caching. |
| 8 | `REST-APIs.md` — Controller, validation, global exception handler | 3h | Build complete CRUD API for orders. Add `@RestControllerAdvice` with RFC 7807 error responses. Test with Postman or HTTPie. |
| 9 | `Spring-Security.md` — JWT auth, SecurityFilterChain | 4h | Add JWT login flow: `/login` returns token, all `/orders` endpoints require valid Bearer token. Test with expired token, missing token, wrong role. |
| 10 | `Testing.md` — Unit, `@WebMvcTest`, `@DataJpaTest`, Testcontainers | 4h | Write: one service unit test (Mockito), one `@WebMvcTest` for controller, one `@DataJpaTest` with real queries, one Testcontainers integration test. Target 80% coverage. |
| 11 | REST-APIs revisit + OpenAPI + pagination | 3h | Add springdoc-openapi. Add cursor-based pagination. Run the whole app end-to-end. Fix anything broken. |

> **Checkpoint:** Can you build a secured, tested, documented Spring Boot API from scratch in 3 hours? Practice this.

---

## Bundle 3 — Microservices (22 hours)

| Session | Topic | Hours | What to Do |
|---------|-------|------:|------------|
| 12 | `Microservices-Architecture.md` — Decomposition, CQRS, Saga | 3h | Read theory. Draw the architecture for an e-commerce system (Order, Inventory, Payment, Notification) on paper. Identify sync vs async. |
| 13 | `Kafka.md` — Producer, consumer, topics, partitions | 4h | Run Kafka via Docker Compose. Write a producer sending `OrderPlaced` events. Write a consumer in a separate service. Verify offset management. Add DLT on failure. |
| 14 | `Spring-Cloud.md` — Config Server, Eureka, Resilience4j | 3h | Set up Config Server with Git backend. Register two services to Eureka. Add circuit breaker to one service call. Watch breaker open and fallback fire. |
| 15 | `API-Gateway.md` + `Distributed-Tracing.md` | 3h | Add Spring Cloud Gateway. Implement JWT global filter. Add Micrometer Tracing + Zipkin. Trace a request across 3 services in Zipkin UI. |
| 16 | `SOAP.md` — Spring-WS, WSDL, contract-first | 2h | Read for interview awareness. Write one Spring-WS endpoint with a simple WSDL. Test with SoapUI. |
| 17 | `Spring-AI.md` — ChatClient, RAG, embeddings | 3h | Connect to Ollama locally (free). Build a simple RAG: ingest 3 product descriptions into PgVector, ask "what phones do you have?" and verify context is used. |
| 18 | Microservices integration — Outbox Pattern + Saga | 4h | Implement the Outbox pattern: `outbox_events` table, polling relay, Kafka publish. Then implement a 3-step Saga (reserve inventory → charge payment → confirm order) with compensation on failure. |

> **Checkpoint:** Can you explain how an order flows through 4 microservices using events, what happens on payment failure, and how you'd trace the request? No notes.

---

## Bundle 4 — DevOps & Cloud (16 hours)

| Session | Topic | Hours | What to Do |
|---------|-------|------:|------------|
| 19 | `Docker.md` — Multi-stage build, Compose, layered JARs | 3h | Write a multi-stage Dockerfile for your Spring Boot app. Verify layered JAR output. Write a `docker-compose.yml` with app + postgres + kafka. Start everything with one command. |
| 20 | `Kubernetes.md` — Deployment, Service, HPA, probes | 4h | Deploy your app to local Kubernetes (minikube or kind). Add liveness/readiness probes. Add HPA. Simulate a pod crash and watch auto-restart. |
| 21 | `AWS.md` — EKS, RDS, S3, SQS, Lambda | 3h | Read for awareness. Map each scenario: queue=SQS, files=S3, compute=Lambda, containers=EKS. Draw the production AWS architecture for a Spring Boot app. |
| 22 | `Grafana.md` + `Logging-Monitoring.md` | 3h | Run the LGTM docker-compose (Prometheus + Grafana + Loki + Tempo). Import your Spring Boot app. Create one dashboard: RPS, error rate, P95 latency, JVM heap. |
| 23 | `GCP.md` + `CI-CD-Basics.md` | 3h | Write a GitHub Actions pipeline: test → build image → push to GHCR → deploy (mock). Set up branch protection requiring green CI. |

> **Checkpoint:** Can you take a Spring Boot app from code to deployed container with monitoring in one day? That's the bar.

---

## Bundle 5 — Database & Git (12 hours)

| Session | Topic | Hours | What to Do |
|---------|-------|------:|------------|
| 24 | `SQL.md` — DDL, JOINs, window functions | 3h | Use the e-commerce schema. Write 10 queries: revenue by month, top 5 customers, running total, 7-day moving average, top order per customer (`ROW_NUMBER`). No notes. |
| 25 | `Advanced-SQL.md` + `Indexing.md` | 3h | Take a slow query. Run `EXPLAIN ANALYZE`. Add the right composite index. Run again. Verify Index Scan replaced Seq Scan. Check index bloat with `pgstatindex`. |
| 26 | `Transactions.md` — Isolation, deadlocks, locking | 2h | Reproduce a deadlock in two psql sessions. Fix with consistent lock ordering. Demonstrate lost update with `READ COMMITTED` and fix with `SELECT FOR UPDATE`. |
| 27 | `Git.md` + `GitHub.md` + `Branching-Strategies.md` | 2h | Practice: interactive rebase (squash 5 commits into 2), cherry-pick a commit, use `git bisect` to find a bug. Write a real PR description for one of your features. |
| 28 | Review + SQL interview prep | 2h | Solve without notes: "customers who ordered in January but not February," "rank products by revenue per category," "month with highest order count." |

---

## Bundle 6 — HLD (10 hours)

| Session | Topic | Hours | What to Do |
|---------|-------|------:|------------|
| 29 | `System-Design-Fundamentals.md` + `Scalability.md` | 2h | Practice the REACTO framework on a timer: design a URL shortener in 40 minutes. Whiteboard only. Then check your design against the notes. |
| 30 | `Caching.md` + `Load-Balancing.md` | 2h | For each caching strategy: write the use case on paper. Draw the NGINX upstream config from memory. Identify which algorithm fits each scenario. |
| 31 | `CAP-Theorem.md` + `Consistency-Patterns.md` + `Database-Design.md` | 2h | Pick 5 databases. For each: CAP position and when you'd use it. Then draw the normalized e-commerce schema from memory. |
| 32 | `API-Design.md` + `Event-Driven-Architecture.md` | 2h | Design the API for a payments service from scratch. Choose REST or events for each operation. Justify every decision. |
| 33 | `Case-Studies.md` — Mock interviews | 2h | Two timed system design sessions (40 min each): "Design Instagram" and "Design a ride-sharing app." Record yourself. Watch it back. |

> **Checkpoint:** Can you complete a system design question in 40 minutes with coherent architecture, trade-off discussion, and back-of-envelope numbers?

---

## Bundle 7 — Frontend (6 hours)

| Session | Topic | Hours | What to Do |
|---------|-------|------:|------------|
| 34 | `HTML.md` + `CSS.md` | 2h | Build an accessible order list page: semantic HTML, CSS Grid layout, responsive, dark mode toggle, proper focus styles. No CSS framework. |
| 35 | `JavaScript.md` | 2h | Implement from memory: debounce, `Promise.all`, event loop explanation with code example. |
| 36 | `React.md` + `State-Management.md` | 2h | Build a mini order dashboard: TanStack Query for fetching, Zustand for cart, optimistic update on status change. Verify no unnecessary re-renders with React DevTools. |

---

## Pacing Options

### Aggressive (5 weeks)

| Days | Sessions/Day | Hours/Day | Weekly Total |
|------|-------------|-----------|-------------|
| Weekdays | 2 sessions | 4h | — |
| Weekends | 3 sessions | 6h | — |
| **Week total** | — | — | **32h** |

3 weeks = 96h + 4h buffer = **100h**

### Sustainable (6 weeks)

| Days | Sessions/Day | Hours/Day | Weekly Total |
|------|-------------|-----------|-------------|
| Weekdays | 1 session | 2h | — |
| Weekends | 2 sessions | 4h | — |
| **Week total** | — | — | **18h** |

6 weeks = 108h ≈ **100h**

---

## Priority Cut — Only Have 60 Hours?

Focus exclusively on backend. Cut in this order:

| Cut | Hours Saved |
|-----|------------|
| `SOAP.md` | 2h |
| `Spring-AI.md` | 2h |
| `GCP.md` | 2h |
| Bundle 7 Frontend (entire) | 6h |
| HLD Case Studies → read only, skip mock interview | 1h |
| Advanced SQL (partitioning, stored procedures) | 1h |
| **Total saved** | **14h** |

This leaves **~86 hours of focused backend content** — more than enough for a Java backend role.
