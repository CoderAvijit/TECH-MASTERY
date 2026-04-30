# Hibernate — Complete Guide (Hibernate 5.x → 6.x)

## Table of Contents
1. [What is Hibernate](#1-what-is-hibernate)
2. [Session and SessionFactory](#2-session-and-sessionfactory)
3. [Hibernate-Specific Annotations](#3-hibernate-specific-annotations)
4. [HQL and Native SQL](#4-hql-and-native-sql)
5. [Dirty Checking and Flushing](#5-dirty-checking-and-flushing)
6. [Hibernate Types and Custom Types](#6-hibernate-types-and-custom-types)
7. [Envers — Audit History](#7-envers-audit-history)
8. [Multi-Tenancy](#8-multi-tenancy)
9. [Statistics and Monitoring](#9-statistics-and-monitoring)
10. [Schema Generation and Validation](#10-schema-generation-and-validation)
11. [Common Mistakes](#11-common-mistakes)
12. [Version Evolution](#12-version-evolution)
13. [Best Practices](#13-best-practices)
14. [Interview Q&A](#14-interview-qa)

---

## 1. What is Hibernate

### 📖 Definition
Hibernate is the most widely used JPA provider (implementation). It implements the Jakarta Persistence specification and adds powerful extensions beyond the spec: advanced caching, Envers auditing, search integration, multi-tenancy, custom types, and dialect-specific optimizations.

### 💡 Why it exists
JPA is a specification — a contract. Hibernate is the engine that runs it. Without Hibernate (or another provider like EclipseLink), JPA annotations would do nothing. Hibernate translates entity operations into SQL, manages connections, handles caching, tracks dirty state, and generates DDL.

### 🌍 Real-world analogy
JPA is the blueprint (API contract), Hibernate is the construction crew. The blueprint specifies "build a 3-bedroom house" — the crew chooses the tools, handles the actual materials, and knows which local suppliers to use (database dialects).

### 🔍 Deep explanation

**Hibernate architecture:**
```
Application code
     │
     ▼
JPA EntityManager API  (Hibernate implements as Session)
     │
     ├── L1 Cache (Persistence Context)
     ├── Dirty Checking (bytecode instrumentation or reflection)
     ├── Query Parser (HQL → SQL AST → Dialect-specific SQL)
     ├── Type System (Java type ↔ JDBC type ↔ DB type)
     └── Connection Pool (via HikariCP typically)
```

**Key Hibernate-specific config (application.yml):**
```yaml
spring:
  jpa:
    properties:
      hibernate:
        # SQL formatting
        format_sql: true
        use_sql_comments: true
        
        # Connection pool (prefer HikariCP — Spring Boot default)
        connection.pool_size: 20
        
        # Batching
        jdbc.batch_size: 50
        order_inserts: true
        order_updates: true
        
        # Dialect (usually auto-detected, but explicit is safe)
        dialect: org.hibernate.dialect.PostgreSQLDialect
        
        # Schema management
        hbm2ddl.auto: validate  # never 'create-drop' in production!
        
        # Statistics
        generate_statistics: true
        
        # Logging — use SQL logging in dev only
    show-sql: false  # use Spring's logging instead (below)

logging:
  level:
    org.hibernate.SQL: DEBUG
    org.hibernate.orm.jdbc.bind: TRACE  # shows parameter values (Hibernate 6+)
```

---

## 2. Session and SessionFactory

### 📖 Definition
`SessionFactory` is the Hibernate equivalent of JPA's `EntityManagerFactory` — a heavy, thread-safe factory created once at startup. `Session` is the JPA `EntityManager` equivalent — lightweight, not thread-safe, created per request/transaction.

### 🔍 Deep explanation

```java
// Accessing Hibernate Session from JPA EntityManager
@PersistenceContext
EntityManager entityManager;

// Unwrap to Hibernate Session for Hibernate-specific features
Session session = entityManager.unwrap(Session.class);

// Hibernate-specific operations:
session.byNaturalId(User.class)
    .using("email", "user@example.com")
    .load();  // load by natural ID (non-PK unique identifier)

session.byMultipleIds(User.class)
    .multiLoad(1L, 2L, 3L);  // batch load by IDs — single IN query

// Direct StatelessSession for bulk ops (no L1 cache, no events)
SessionFactory sf = entityManager.getEntityManagerFactory().unwrap(SessionFactory.class);
try (StatelessSession ss = sf.openStatelessSession()) {
    Transaction tx = ss.beginTransaction();
    // bulk operations...
    tx.commit();
}
```

**SessionFactory bean (customization):**
```java
@Configuration
public class HibernateConfig {
    
    @Bean
    LocalSessionFactoryBean sessionFactory(DataSource dataSource) {
        LocalSessionFactoryBean factory = new LocalSessionFactoryBean();
        factory.setDataSource(dataSource);
        factory.setPackagesToScan("com.example.entity");
        
        Properties props = new Properties();
        props.setProperty("hibernate.dialect", "org.hibernate.dialect.PostgreSQLDialect");
        props.setProperty("hibernate.jdbc.batch_size", "50");
        props.setProperty("hibernate.cache.use_second_level_cache", "true");
        factory.setHibernateProperties(props);
        
        return factory;
    }
}
```

---

## 3. Hibernate-Specific Annotations

### 📖 Definition
Annotations in the `org.hibernate.annotations` package that extend JPA functionality.

### 🔍 Deep explanation

**@NaturalId — business key:**
```java
@Entity
public class Product {
    @Id @GeneratedValue private Long id;  // surrogate key
    
    @NaturalId  // business key — adds unique index, enables natural ID lookup
    @Column(nullable = false)
    private String sku;  // "PROD-ABC-123"
}

// Fast natural ID lookup (uses L1/L2 cache, doesn't hit DB if cached)
Product product = session.byNaturalId(Product.class)
    .using("sku", "PROD-ABC-123")
    .load();
```

**@DynamicInsert / @DynamicUpdate:**
```java
@Entity
@DynamicInsert  // INSERT only includes non-null columns
@DynamicUpdate  // UPDATE only includes changed columns (great for wide tables)
public class Product {
    // Without @DynamicUpdate: UPDATE products SET col1=?, col2=?, ... (all 50 columns)
    // With @DynamicUpdate: UPDATE products SET price=? WHERE id=?  (only changed)
}
```

**@Immutable — read-only entity:**
```java
@Entity
@Immutable  // Hibernate never generates UPDATE for this entity; changes silently ignored
public class AuditLog {
    @Id @GeneratedValue private Long id;
    private String action;
    private Instant timestamp;
    private String userId;
}
```

**@Where — soft delete filter:**
```java
@Entity
@Where(clause = "deleted_at IS NULL")  // automatically appended to all queries
public class Product {
    @Id @GeneratedValue private Long id;
    private String name;
    
    @Column(name = "deleted_at")
    private Instant deletedAt;  // null = active, not-null = soft deleted
}

// ⚠️ @Where doesn't apply to JOIN FETCH — use @Filter for dynamic filtering
```

**@Filter — dynamic soft delete:**
```java
@Entity
@FilterDef(name = "activeOnly", parameters = @ParamDef(name = "active", type = Boolean.class))
@Filter(name = "activeOnly", condition = "deleted = :active")
public class Product {
    private boolean deleted;
}

// Enable filter in session:
session.enableFilter("activeOnly").setParameter("active", false);
List<Product> products = productRepository.findAll();  // filters applied
session.disableFilter("activeOnly");
```

**@SelectBeforeUpdate:**
```java
@Entity
@SelectBeforeUpdate  // loads entity before update to detect real changes
public class UserPreferences {
    // Useful when entity reaches service already detached (UI-submitted form data)
    // Hibernate loads DB state, compares, updates only if dirty
}
```

**@ColumnDefault:**
```java
@Column(name = "created_at")
@ColumnDefault("now()")  // DB-level DEFAULT — used in DDL generation
@CreatedDate
private Instant createdAt;
```

---

## 4. HQL and Native SQL

### 📖 Definition
HQL (Hibernate Query Language) is Hibernate's superset of JPQL with additional functions. Native SQL bypasses HQL entirely for database-specific queries.

### 🔍 Deep explanation

**HQL extras over JPQL:**
```java
// TREAT — downcasting
@Query("SELECT TREAT(a AS PremiumAccount) FROM Account a WHERE TYPE(a) = PremiumAccount")
List<PremiumAccount> findPremiumAccounts();

// MEMBER OF
@Query("SELECT o FROM Order o WHERE :productId MEMBER OF o.productIds")
List<Order> findOrdersWithProduct(@Param("productId") Long productId);

// Hibernate window functions (Hibernate 6+)
@Query(value = """
    SELECT p.*, RANK() OVER (PARTITION BY p.category_id ORDER BY p.price DESC) as rank
    FROM products p
    """, nativeQuery = true)
List<Object[]> findProductsWithRank();
```

**Named queries (defined at entity level):**
```java
@Entity
@NamedQuery(
    name = "User.findActiveByEmail",
    query = "SELECT u FROM User u WHERE u.email = :email AND u.status = 'ACTIVE'",
    hints = @QueryHint(name = "org.hibernate.cacheable", value = "true")
)
@NamedNativeQuery(
    name = "User.findTopSpenders",
    query = """
        SELECT u.id, u.email, SUM(o.total_amount) as total_spent
        FROM users u
        JOIN orders o ON u.id = o.user_id
        GROUP BY u.id, u.email
        ORDER BY total_spent DESC
        LIMIT :limit
        """,
    resultSetMapping = "UserSpenderMapping"
)
@SqlResultSetMapping(
    name = "UserSpenderMapping",
    classes = @ConstructorResult(
        targetClass = UserSpenderDto.class,
        columns = {
            @ColumnResult(name = "id", type = UUID.class),
            @ColumnResult(name = "email"),
            @ColumnResult(name = "total_spent", type = BigDecimal.class)
        }
    )
)
public class User { ... }
```

**Stored procedure calls:**
```java
@Entity
@NamedStoredProcedureQuery(
    name = "User.activateUser",
    procedureName = "activate_user",
    parameters = {
        @StoredProcedureParameter(mode = ParameterMode.IN, name = "userId", type = UUID.class),
        @StoredProcedureParameter(mode = ParameterMode.OUT, name = "success", type = Boolean.class)
    }
)
public class User { ... }

// Call via EntityManager:
StoredProcedureQuery proc = em.createNamedStoredProcedureQuery("User.activateUser");
proc.setParameter("userId", userId);
proc.execute();
Boolean success = (Boolean) proc.getOutputParameterValue("success");
```

---

## 5. Dirty Checking and Flushing

### 📖 Definition
Hibernate's **dirty checking** mechanism detects changes to managed entities and generates UPDATE SQL at flush time. Understanding flush modes is critical for performance and correctness.

### 🔍 Deep explanation

**How dirty checking works:**
```
1. Entity loaded from DB → snapshot of original state stored
2. You modify fields
3. At flush → compare current state to snapshot
4. If different → generate UPDATE statement
```

**Hibernate 6 bytecode enhancement (more efficient):**
```xml
<!-- pom.xml — bytecode enhancement plugin -->
<plugin>
    <groupId>org.hibernate.orm.tooling</groupId>
    <artifactId>hibernate-enhance-maven-plugin</artifactId>
    <configuration>
        <enableDirtyTracking>true</enableDirtyTracking>    <!-- intercept field writes -->
        <enableLazyInitialization>true</enableLazyInitialization>
        <enableAssociationManagement>true</enableAssociationManagement>
    </configuration>
</plugin>
```

With bytecode enhancement, Hibernate intercepts field setters at compile time — no snapshot comparison needed. Field writes are tracked directly, making dirty checking O(changed fields) instead of O(all fields).

**Flush modes:**
```java
// AUTO (default) — flushes before queries to ensure consistent reads
session.setFlushMode(FlushModeType.AUTO);

// COMMIT — only flushes at transaction commit (better for bulk operations)
session.setFlushMode(FlushModeType.COMMIT);
// ⚠️ Can cause stale reads if you query after modifying in same tx

// MANUAL — never auto-flushes, must call session.flush() explicitly
session.setFlushMode(FlushModeType.MANUAL);
```

**Manual flush for batch processing:**
```java
@Transactional
public void processBatch(List<ImportRecord> records) {
    int batchSize = 50;
    for (int i = 0; i < records.size(); i++) {
        Product product = mapToProduct(records.get(i));
        em.persist(product);
        
        if (i % batchSize == 0) {
            em.flush();   // write batch to DB
            em.clear();   // clear L1 cache to free memory
        }
    }
    em.flush();  // flush remaining
}
```

---

## 6. Hibernate Types and Custom Types

### 📖 Definition
Hibernate maps Java types to JDBC types. For non-standard mappings (JSON columns, arrays, enums with custom DB types), you can register custom `UserType` or use `@JdbcTypeCode`.

### 🔍 Deep explanation

**Built-in type mapping (Hibernate 6):**
```java
// JSON column (PostgreSQL jsonb, MySQL JSON)
@JdbcTypeCode(SqlTypes.JSON)
@Column(columnDefinition = "jsonb")
private Map<String, Object> metadata;

// JSON to POJO
@JdbcTypeCode(SqlTypes.JSON)
private OrderMetadata metadata;  // serialized/deserialized as JSON

// Array types (PostgreSQL)
@JdbcTypeCode(SqlTypes.ARRAY)
@Column(columnDefinition = "text[]")
private List<String> tags;

// UUID (stored as binary or text depending on DB)
@JdbcTypeCode(SqlTypes.UUID)  // or SqlTypes.CHAR for UUID as VARCHAR(36)
private UUID externalId;
```

**Custom UserType:**
```java
// Custom money type: stored as BigDecimal + currency code
public class MoneyType implements UserType<Money> {
    
    @Override
    public int getSqlType() { return Types.DECIMAL; }
    
    @Override
    public Class<Money> returnedClass() { return Money.class; }
    
    @Override
    public boolean equals(Money x, Money y) { return Objects.equals(x, y); }
    
    @Override
    public Money nullSafeGet(ResultSet rs, int position, SharedSessionContractImplementor session,
                              Object owner) throws SQLException {
        BigDecimal amount = rs.getBigDecimal(position);
        return amount == null ? null : new Money(amount, Currency.getInstance("USD"));
    }
    
    @Override
    public void nullSafeSet(PreparedStatement st, Money value, int index,
                             SharedSessionContractImplementor session) throws SQLException {
        if (value == null) st.setNull(index, Types.DECIMAL);
        else st.setBigDecimal(index, value.amount());
    }
}

// Register globally
@TypeRegistration(basicClass = Money.class, userType = MoneyType.class)
@Configuration
public class HibernateTypesConfig { }

// Or per-field
@Type(MoneyType.class)
private Money price;
```

**Hibernate Types library (hypersistence-utils):**
```xml
<dependency>
    <groupId>io.hypersistence</groupId>
    <artifactId>hypersistence-utils-hibernate-63</artifactId>
    <version>3.7.0</version>
</dependency>
```

```java
// Rich type support: JSONB, ARRAY, INET, HSTORE, etc.
@Type(JsonBinaryType.class)
@Column(columnDefinition = "jsonb")
private Map<String, Object> properties;

@Type(ListArrayType.class)
@Column(columnDefinition = "integer[]")
private List<Integer> scores;
```

---

## 7. Envers — Audit History

### 📖 Definition
Hibernate Envers automatically records every change to `@Audited` entities in audit tables, creating a full historical log with revision numbers.

### 💻 Complete working code

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.hibernate.orm</groupId>
    <artifactId>hibernate-envers</artifactId>
</dependency>
```

```java
// Mark entity as audited
@Entity
@Audited  // all fields audited
public class Product {
    @Id @GeneratedValue private UUID id;
    private String name;
    
    @Audited(targetAuditMode = NOT_AUDITED)  // don't audit this relationship
    @ManyToOne(fetch = FetchType.LAZY)
    private Category category;
    
    @NotAudited  // exclude this field from audit
    private byte[] thumbnail;
}

// Envers creates:
// PRODUCT_AUD table: id, REV (revision #), REVTYPE (0=insert, 1=update, 2=delete), all columns
// REVINFO table: REV (PK), REVTSTMP (timestamp)

// Custom revision entity (add user who made the change):
@Entity
@RevisionEntity(CustomRevisionListener.class)
public class CustomRevision extends DefaultRevisionEntity {
    
    @Column(name = "modified_by")
    private String modifiedBy;
}

public class CustomRevisionListener implements RevisionListener {
    @Override
    public void newRevision(Object revisionEntity) {
        CustomRevision rev = (CustomRevision) revisionEntity;
        rev.setModifiedBy(getCurrentUsername());
    }
    
    private String getCurrentUsername() {
        return Optional.ofNullable(SecurityContextHolder.getContext().getAuthentication())
            .map(Authentication::getName)
            .orElse("system");
    }
}

// Querying audit history:
@Repository
@RequiredArgsConstructor
public class AuditRepository {
    
    @PersistenceContext
    private EntityManager em;
    
    public List<Product> getProductHistory(UUID productId) {
        AuditReader reader = AuditReaderFactory.get(em);
        
        // All revisions of a product
        return reader.createQuery()
            .forRevisionsOfEntity(Product.class, true, true)
            .add(AuditEntity.id().eq(productId))
            .addOrder(AuditEntity.revisionNumber().desc())
            .getResultList();
    }
    
    public Product getProductAtRevision(UUID productId, int revisionNumber) {
        AuditReader reader = AuditReaderFactory.get(em);
        return reader.find(Product.class, productId, revisionNumber);
    }
    
    public List<Number> getRevisionNumbers(UUID productId) {
        AuditReader reader = AuditReaderFactory.get(em);
        return reader.getRevisions(Product.class, productId);
    }
    
    // Find all products changed between two dates
    public List<Product> getChangedBetween(Instant from, Instant to) {
        AuditReader reader = AuditReaderFactory.get(em);
        return reader.createQuery()
            .forRevisionsOfEntity(Product.class, true, false)
            .add(AuditEntity.revisionProperty("timestamp")
                .between(from.toEpochMilli(), to.toEpochMilli()))
            .getResultList();
    }
}
```

---

## 8. Multi-Tenancy

### 📖 Definition
Multi-tenancy allows a single application instance to serve multiple tenants (customers) with data isolation. Hibernate supports three strategies: schema per tenant, database per tenant, and row-level (discriminator column).

### 🔍 Deep explanation

**Strategy 1: Schema per tenant (PostgreSQL schemas):**
```java
public class SchemaBasedMultiTenantConnectionProvider
    implements MultiTenantConnectionProvider<String> {
    
    @Autowired
    private DataSource dataSource;
    
    @Override
    public Connection getConnection(String tenantId) throws SQLException {
        Connection conn = dataSource.getConnection();
        conn.createStatement().execute("SET search_path = " + sanitize(tenantId) + ", public");
        return conn;
    }
    
    @Override
    public void releaseConnection(String tenantId, Connection conn) throws SQLException {
        conn.createStatement().execute("SET search_path = public");
        conn.close();
    }
    
    private String sanitize(String tenantId) {
        // Prevent SQL injection in schema name
        if (!tenantId.matches("[a-z0-9_]+")) throw new IllegalArgumentException("Invalid tenant ID");
        return tenantId;
    }
}

public class TenantIdentifierResolver implements CurrentTenantIdentifierResolver<String> {
    
    @Override
    public String resolveCurrentTenantIdentifier() {
        // Extract from request context (e.g., header, JWT claim, subdomain)
        return TenantContext.getCurrentTenant();
    }
    
    @Override
    public boolean validateExistingCurrentSessions() { return true; }
}

// Hibernate config:
spring.jpa.properties.hibernate.multiTenancy: SCHEMA
spring.jpa.properties.hibernate.tenant_identifier_resolver: com.example.TenantIdentifierResolver
spring.jpa.properties.hibernate.multi_tenant_connection_provider: com.example.SchemaBasedMultiTenantConnectionProvider
```

**Strategy 2: Row-level (discriminator):**
```java
// Simpler but less isolation — all tenants in same table
@Entity
@Table(name = "products")
@FilterDef(name = "tenantFilter", parameters = @ParamDef(name = "tenantId", type = String.class))
@Filter(name = "tenantFilter", condition = "tenant_id = :tenantId")
public class Product {
    @Column(name = "tenant_id", nullable = false, updatable = false)
    private String tenantId;
}

// Aspect to automatically enable filter on every EntityManager operation:
@Aspect
@Component
public class TenantFilterAspect {
    
    @PersistenceContext
    private EntityManager em;
    
    @Before("@annotation(org.springframework.transaction.annotation.Transactional)")
    public void enableTenantFilter() {
        String tenant = TenantContext.getCurrentTenant();
        if (tenant != null) {
            Session session = em.unwrap(Session.class);
            session.enableFilter("tenantFilter").setParameter("tenantId", tenant);
        }
    }
}
```

---

## 9. Statistics and Monitoring

### 💻 Complete working code

```java
@Configuration
public class HibernateMonitoringConfig {
    
    @Bean
    MeterBinder hibernateStatistics(EntityManagerFactory emf) {
        return new HibernateMetrics(
            emf.unwrap(SessionFactory.class),
            "hibernate",
            Tags.empty()
        );
    }
}

// Enable in application.yml:
// spring.jpa.properties.hibernate.generate_statistics: true

// Key metrics exposed:
// hibernate.sessions.open
// hibernate.sessions.closed
// hibernate.transactions (committed/rollback)
// hibernate.second_level_cache.hits/misses/puts
// hibernate.query.executions.total
// hibernate.query.executions.max_time

// Programmatic stats check:
@Component
@RequiredArgsConstructor
@Slf4j
public class HibernateStatisticsLogger {
    
    private final EntityManagerFactory emf;
    
    @Scheduled(fixedDelay = 60_000)
    public void logStats() {
        Statistics stats = emf.unwrap(SessionFactory.class).getStatistics();
        log.info("Hibernate stats: sessions={}, queries={}, l2cHitRatio={}",
            stats.getSessionOpenCount(),
            stats.getQueryExecutionCount(),
            stats.getSecondLevelCacheHitCount() * 100.0 /
                Math.max(1, stats.getSecondLevelCacheHitCount() + stats.getSecondLevelCacheMissCount()));
    }
}
```

**Slow query detection:**
```yaml
logging:
  level:
    org.hibernate.SQL: DEBUG
    org.hibernate.orm.jdbc.bind: TRACE

spring:
  jpa:
    properties:
      hibernate:
        session.events.log.LOG_QUERIES_SLOWER_THAN_MS: 100  # log queries > 100ms
```

---

## 10. Schema Generation and Validation

### 🔍 Deep explanation

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate  # NEVER use 'create' or 'create-drop' in production!
```

**ddl-auto values:**
| Value | Behavior | Use in |
|-------|----------|--------|
| `none` | Do nothing | Production (use Flyway/Liquibase) |
| `validate` | Validate schema matches entities, error if not | Production sanity check |
| `update` | Add missing columns/tables (never drops) | Development |
| `create` | Drop and recreate on startup | Tests only |
| `create-drop` | Create on start, drop on stop | Unit tests |

**Schema validation in CI:**
```java
@SpringBootTest
@TestPropertySource(properties = "spring.jpa.hibernate.ddl-auto=validate")
class SchemaValidationTest {
    // If this test passes, DB schema matches entities
    @Test
    void contextLoads() {}
}
```

**Flyway + Hibernate (production pattern):**
```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: none  # Hibernate hands off DDL to Flyway
  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: true
```

```sql
-- V1__create_users_table.sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE,
    version BIGINT NOT NULL DEFAULT 0
);

CREATE INDEX idx_users_email ON users (email);
CREATE INDEX idx_users_status ON users (status);
```

---

## 11. Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| `ddl-auto: create-drop` in production | Wipes entire database on app restart! | Use `validate` or `none` |
| `FetchType.EAGER` on collections | Cartesian product when multiple EAGER joins | Use `LAZY` + explicit fetching |
| Not calling `em.clear()` in batch loops | OutOfMemoryError — L1 cache grows unbounded | Flush + clear every `batchSize` records |
| `session.load()` vs `session.get()` | `load()` returns proxy, NPE if not found; `get()` returns null | Use `findById()` (Spring Data) or `get()` |
| `@Transactional` on private methods | AOP proxy can't intercept private methods | Make transactional methods public |
| Using `toString()` on Hibernate entities | Can trigger lazy loading, cause `LazyInitializationException` | Exclude lazy collections from `toString()` |
| Missing `equals()`/`hashCode()` | Set operations broken, `contains()` unreliable | Implement based on natural key or UUID |
| `hibernate.enable_lazy_load_no_trans` | Silently opens new connection per lazy load — connection leak | Never enable; fix the root N+1 instead |
| Mixing DTO constructors with all columns | Defeats purpose if adding `SELECT *` | Use precise `SELECT new Dto(col1, col2)` |
| `@Table` name mismatch with actual DB | `SchemaManagementException` on validate | Keep annotation names in sync with DDL |

---

## 12. Version Evolution

| Version | Key Changes |
|---------|-------------|
| Hibernate 3.x | HQL, Criteria, Hibernate Types, Envers introduced |
| Hibernate 4.x | ServiceRegistry, multi-tenancy, better L2 cache |
| Hibernate 5.0 | Java 8 date/time types, `SequenceStyleGenerator` |
| Hibernate 5.4 | `@DynamicInsert`, `@DynamicUpdate` improvements |
| Hibernate 6.0 | Complete SQL AST rewrite, major perf improvements, Jakarta namespace |
| Hibernate 6.1 | JSON/array type support, `@JdbcTypeCode` |
| Hibernate 6.2 | JSON functions in HQL, Discriminated unions, improved batch loading |
| Hibernate 6.3 | UUID auto generation, `@SoftDelete` annotation |
| Hibernate 6.4 | Vector support (pgvector integration), improved sequence batching |

**Hibernate 6 breaking changes:**
```java
// Old (Hibernate 5): org.hibernate.annotations.Type
@Type(type = "json")
private Map<String, Object> data;

// New (Hibernate 6): @JdbcTypeCode or @Type with class
@JdbcTypeCode(SqlTypes.JSON)
private Map<String, Object> data;

// Old: org.hibernate.Criteria (deprecated)
// New: JPA CriteriaBuilder or HQL
```

---

## 13. Best Practices

1. **Use `validate` in production** — Let Flyway/Liquibase manage schema; Hibernate validates against it
2. **Bytecode enhancement** — Enable `enableDirtyTracking` for O(changes) dirty checking vs O(all fields)
3. **@DynamicUpdate on wide tables** — Reduces UPDATE payload for tables with 20+ columns
4. **@NaturalId for business keys** — Hibernate caches natural ID lookups in L1/L2; faster than JPQL by-field queries
5. **Envers for audit trails** — One annotation `@Audited` vs custom trigger/shadow table logic
6. **COMMIT flush mode for bulk ops** — Avoids premature flushes when running large batch loops
7. **Statistics in production** — Enable `generate_statistics=true` with Micrometer; monitor query counts and L2 hit ratio
8. **`@Immutable` for lookup tables** — Reference data (countries, currencies) — Hibernate skips dirty checking entirely
9. **Use Hibernate's `@Filter` over `@Where`** — `@Filter` is dynamically toggleable; `@Where` is always active but doesn't apply to fetch joins
10. **Never enable `hibernate.enable_lazy_load_no_trans`** — It masks N+1 problems and causes connection leaks; fix the real issue

---

## 14. Interview Q&A

**Q1: What is the difference between `Session.get()` and `Session.load()`?**

`get()` immediately hits the database and returns `null` if not found. `load()` returns a proxy object without hitting the database; the proxy is initialized lazily on first access. If the entity doesn't exist, `load()` throws `ObjectNotFoundException` on first proxy access. In Spring Data JPA terms: `findById()` = `get()`, `getReferenceById()` = `load()` (use `getReferenceById()` when you only need a reference for a FK relationship without actually loading the entity).

**Q2: Explain Hibernate's dirty checking mechanism.**

On entity load, Hibernate stores a snapshot of the original state. At flush time, it compares current field values to the snapshot — if any differ, it generates an UPDATE. With bytecode enhancement, field writes are intercepted directly (no snapshot comparison), making it more efficient. To disable dirty checking for read-only scenarios, use `@Transactional(readOnly=true)` which sets flush mode to `MANUAL`.

**Q3: What is the persistence context lifecycle in a Spring application?**

In Spring with `@Transactional`, the persistence context opens at the start of the transaction and closes at the end (commit/rollback). This is the "transaction-scoped persistence context" — the default. Entities loaded within this scope are managed; after the method returns, they become detached. 

With `open-in-view=true` (Spring Boot default, which should be disabled), the persistence context extends through the entire HTTP request, which allows lazy loading in the view layer but keeps a database connection open for the entire request duration.

**Q4: How does Hibernate handle the "LazyInitializationException"?**

`LazyInitializationException` occurs when accessing a lazily-loaded association outside a transaction (persistence context is closed). Common causes:
1. Accessing lazy field in controller after service method returns
2. Serializing entity to JSON (Jackson traverses lazy collections)

**Solutions:**
- Use `@EntityGraph` or JOIN FETCH in the service layer
- Use DTO projection instead of entities in response
- Enable `@Transactional(readOnly=true)` to keep context open in service
- Never: enable `hibernate.enable_lazy_load_no_trans` (masks the problem)

**Q5: How does Hibernate's second-level cache work?**

L2 cache is a session-factory-scoped shared cache, sitting between the persistence context and the database. When enabled (`@Cache(usage = READ_WRITE)` on entity + `hibernate.cache.use_second_level_cache=true`):
1. `findById()` checks L2 cache first → if hit, no DB query
2. On cache miss → DB query → result stored in L2 cache
3. On entity update → cache entry invalidated (for READ_WRITE)
4. On transaction commit → updated entity stored in cache

Best for read-mostly reference data (product categories, country codes). Not suitable for frequently-updated entities — cache invalidation overhead outweighs benefits.
