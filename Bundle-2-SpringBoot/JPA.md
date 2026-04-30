# JPA — Complete Guide (Java Persistence API)

## Table of Contents
1. [What is JPA](#1-what-is-jpa)
2. [Entity Mapping](#2-entity-mapping)
3. [Relationships](#3-relationships)
4. [JPQL and Criteria API](#4-jpql-and-criteria-api)
5. [Spring Data JPA Repositories](#5-spring-data-jpa-repositories)
6. [Transactions](#6-transactions)
7. [Caching](#7-caching)
8. [Performance Optimization](#8-performance-optimization)
9. [Auditing](#9-auditing)
10. [Projections and DTOs](#10-projections-and-dtos)
11. [Common Mistakes](#11-common-mistakes)
12. [Version Evolution](#12-version-evolution)
13. [Best Practices](#13-best-practices)
14. [Interview Q&A](#14-interview-qa)

---

## 1. What is JPA

### 📖 Definition
JPA (Java Persistence API) is a Java specification (JSR 338) that defines a standard ORM (Object-Relational Mapping) API. It bridges the gap between Java objects and relational database tables. Hibernate is the most popular JPA provider implementation.

### 💡 Why it exists
Without JPA, developers wrote verbose JDBC code: `PreparedStatement`, `ResultSet`, manual column mapping, connection management. JPA eliminates this boilerplate by mapping Java classes to database tables and handling the SQL translation automatically, while still allowing native SQL when needed.

### 🌍 Real-world analogy
JPA is like a translator between two languages (Java objects and SQL tables). You speak Java — "give me all Orders placed this week" — and JPA translates to SQL behind the scenes. You don't need to know the SQL dialect of every database; the translator handles it.

### 🔍 Deep explanation

**JPA vs JDBC vs Hibernate vs Spring Data JPA:**
```
JDBC          — Raw SQL, manual ResultSet mapping, maximum control
JPA           — Specification (interface/standard): EntityManager API
Hibernate     — JPA implementation (provider), adds extra features beyond spec
Spring Data JPA — Repository abstraction on top of JPA/Hibernate, reduces boilerplate
```

**JPA Persistence Context:**
The `EntityManager` maintains a **persistence context** — a first-level cache of managed entity instances. Within a transaction, every entity loaded from DB is tracked for changes:

```
Application         Persistence Context          Database
     │                      │                       │
     │── find(User, 1) ────►│                       │
     │                      │── SELECT * FROM ... ──►│
     │                      │◄── User{id=1, ...} ───│
     │◄── User instance ────│                       │
     │                      │                       │
     │── user.setName("X") ─►│ (dirty tracking)      │
     │                      │                       │
     │── commit() ──────────►│── UPDATE users ... ──►│
     │                      │                       │
```

**Entity states:**
- **Transient** — new object, not associated with EntityManager
- **Managed** — loaded from DB or persisted, changes tracked
- **Detached** — was managed, EntityManager closed; changes NOT tracked
- **Removed** — marked for deletion, deleted at transaction commit

---

## 2. Entity Mapping

### 📖 Definition
JPA annotations map Java classes and fields to database tables and columns.

### ❌ Bad code
```java
// Using field names as column names without thought
// Long/String PK — not optimal
// No validation constraints
@Entity
public class user {  // ← lowercase class name
    public Long id;  // ← public field
    public String firstName;  // ← no @Column, no constraints
    public String lastName;
}
```

### ✅ Good code

```java
@Entity
@Table(name = "users",
    indexes = {
        @Index(name = "idx_users_email", columnList = "email"),
        @Index(name = "idx_users_created_at", columnList = "created_at")
    },
    uniqueConstraints = @UniqueConstraint(name = "uk_users_email", columnNames = "email"))
@EntityListeners(AuditingEntityListener.class)
public class User {
    
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)  // UUID preferred over IDENTITY for distributed
    @Column(name = "id", updatable = false, nullable = false)
    private UUID id;
    
    @Column(name = "email", nullable = false, length = 255)
    @Email
    private String email;
    
    @Column(name = "first_name", nullable = false, length = 100)
    @NotBlank
    private String firstName;
    
    @Column(name = "last_name", length = 100)
    private String lastName;
    
    @Enumerated(EnumType.STRING)  // never use ORDINAL — fragile to enum reordering
    @Column(name = "status", nullable = false, length = 20)
    private UserStatus status = UserStatus.ACTIVE;
    
    @Column(name = "created_at", nullable = false, updatable = false)
    @CreatedDate
    private Instant createdAt;
    
    @Column(name = "updated_at")
    @LastModifiedDate
    private Instant updatedAt;
    
    @Version  // optimistic locking
    private Long version;
    
    // Embeddable value object
    @Embedded
    private Address address;
}

@Embeddable
public class Address {
    @Column(name = "street")
    private String street;
    
    @Column(name = "city")
    private String city;
    
    @Column(name = "zip_code", length = 20)
    private String zipCode;
    
    @Column(name = "country_code", length = 3)
    private String countryCode;
}

public enum UserStatus { ACTIVE, INACTIVE, BANNED, PENDING_VERIFICATION }
```

### 💻 Complete working code — Entity with all ID strategies

```java
// Strategy 1: Auto-increment (good for single DB, bad for distributed)
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)  // DB auto_increment
private Long id;

// Strategy 2: Sequence (efficient for Oracle/PostgreSQL)
@Id
@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "user_seq")
@SequenceGenerator(name = "user_seq", sequenceName = "users_id_seq", allocationSize = 50)
private Long id;

// Strategy 3: UUID (distributed, no coordination needed)
@Id
@GeneratedValue(strategy = GenerationType.UUID)  // JPA 3.1 / Hibernate 6+
private UUID id;

// Strategy 4: Custom ID generator
@Id
@GenericGenerator(name = "prefixed_id", strategy = "com.example.PrefixedIdGenerator")
@GeneratedValue(generator = "prefixed_id")
private String id;  // generates "USR-20240115-abc123"

// Composite key (avoid when possible)
@Entity
public class OrderItem {
    @EmbeddedId
    private OrderItemId id;
    // ...
}

@Embeddable
public class OrderItemId implements Serializable {
    private Long orderId;
    private Long productId;
    // equals() + hashCode() REQUIRED
}
```

---

## 3. Relationships

### 📖 Definition
JPA maps the four relationship types: `@OneToOne`, `@OneToMany`, `@ManyToOne`, `@ManyToMany`, each with fetch strategies and cascade options.

### 🔍 Deep explanation

**@ManyToOne (most common, always EAGER by default — set to LAZY!):**
```java
@Entity
public class Order {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    // ✅ LAZY loading — don't load Customer just because you loaded Order
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "customer_id", nullable = false,
        foreignKey = @ForeignKey(name = "fk_orders_customer"))
    private Customer customer;
    
    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true,
        fetch = FetchType.LAZY)
    @OrderBy("lineNumber ASC")
    private List<OrderLine> lines = new ArrayList<>();  // always initialize collections
    
    // Bidirectional helpers — maintain both sides
    public void addLine(OrderLine line) {
        lines.add(line);
        line.setOrder(this);
    }
    
    public void removeLine(OrderLine line) {
        lines.remove(line);
        line.setOrder(null);
    }
}
```

**@OneToOne (join column vs shared primary key):**
```java
// Option 1: Foreign key approach
@Entity
public class UserProfile {
    @Id
    @GeneratedValue
    private Long id;
    
    @OneToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", unique = true)
    private User user;
}

// Option 2: Shared primary key (better performance)
@Entity
public class UserProfile {
    @Id
    private Long id;  // same as User.id
    
    @OneToOne(fetch = FetchType.LAZY)
    @MapsId  // maps this entity's @Id to the FK
    @JoinColumn(name = "user_id")
    private User user;
}
```

**@ManyToMany (use a join entity instead for extra columns):**
```java
// ❌ Avoid: pure @ManyToMany (can't add extra columns to join table)
@ManyToMany
@JoinTable(name = "student_courses",
    joinColumns = @JoinColumn(name = "student_id"),
    inverseJoinColumns = @JoinColumn(name = "course_id"))
private Set<Course> courses;

// ✅ Prefer: join entity with @EmbeddedId
@Entity
@Table(name = "student_courses")
public class StudentCourse {
    
    @EmbeddedId
    private StudentCourseId id;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @MapsId("studentId")
    private Student student;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @MapsId("courseId")
    private Course course;
    
    private Instant enrolledAt;
    private BigDecimal grade;
}

@Embeddable
public record StudentCourseId(Long studentId, Long courseId) implements Serializable {}
```

**Cascade types:**
```java
CascadeType.PERSIST  // cascades save: save parent → save children
CascadeType.MERGE    // cascades merge: update parent → update children
CascadeType.REMOVE   // cascades delete: delete parent → delete children
CascadeType.REFRESH  // cascades refresh: reload parent → reload children
CascadeType.DETACH   // cascades detach
CascadeType.ALL      // all of the above

// orphanRemoval = true — delete child when removed from collection
// (separate from CascadeType.REMOVE — works on disassociation, not just parent deletion)
```

**N+1 problem and fix:**
```java
// ❌ N+1: loads 1 list of orders, then N queries to load each customer
List<Order> orders = orderRepository.findAll();
orders.forEach(o -> System.out.println(o.getCustomer().getName())); // N queries!

// ✅ Fix 1: JOIN FETCH in JPQL
@Query("SELECT o FROM Order o JOIN FETCH o.customer WHERE o.status = :status")
List<Order> findWithCustomer(@Param("status") OrderStatus status);

// ✅ Fix 2: @EntityGraph
@EntityGraph(attributePaths = {"customer", "lines", "lines.product"})
List<Order> findByStatus(OrderStatus status);

// ✅ Fix 3: @BatchSize (loads N at a time via IN clause)
@OneToMany(mappedBy = "order")
@BatchSize(size = 50)
private List<OrderLine> lines;
```

---

## 4. JPQL and Criteria API

### 📖 Definition
JPQL (Jakarta Persistence Query Language) is an object-oriented query language operating on entities (not tables). Criteria API provides type-safe, programmatic query construction.

### 🔍 Deep explanation

**JPQL:**
```java
// Named parameter
@Query("SELECT u FROM User u WHERE u.email = :email AND u.status = :status")
Optional<User> findByEmailAndStatus(@Param("email") String email,
                                    @Param("status") UserStatus status);

// Projection — select only needed columns
@Query("SELECT new com.example.dto.UserSummary(u.id, u.email, u.firstName) FROM User u")
List<UserSummary> findAllSummaries();

// JOIN
@Query("""
    SELECT o FROM Order o
    JOIN FETCH o.customer c
    JOIN FETCH o.lines l
    JOIN FETCH l.product p
    WHERE c.id = :customerId
    AND o.createdAt >= :since
    ORDER BY o.createdAt DESC
    """)
List<Order> findCustomerOrdersWithDetails(
    @Param("customerId") UUID customerId,
    @Param("since") Instant since);

// Aggregate
@Query("SELECT COUNT(o), SUM(o.totalAmount) FROM Order o WHERE o.status = 'COMPLETED'")
Object[] getOrderStats();

// Bulk update/delete (bypasses persistence context!)
@Modifying
@Query("UPDATE User u SET u.status = 'INACTIVE' WHERE u.lastLoginAt < :cutoff")
int deactivateInactiveUsers(@Param("cutoff") Instant cutoff);
```

**Criteria API (type-safe, dynamic queries):**
```java
@Repository
@RequiredArgsConstructor
public class OrderSearchRepository {
    
    private final EntityManager em;
    
    public List<Order> search(OrderSearchCriteria criteria) {
        CriteriaBuilder cb = em.getCriteriaBuilder();
        CriteriaQuery<Order> query = cb.createQuery(Order.class);
        Root<Order> root = query.from(Order.class);
        
        // Fetch joins to avoid N+1
        root.fetch("customer", JoinType.LEFT);
        root.fetch("lines", JoinType.LEFT);
        
        List<Predicate> predicates = new ArrayList<>();
        
        if (criteria.customerId() != null) {
            predicates.add(cb.equal(root.get("customer").get("id"), criteria.customerId()));
        }
        if (criteria.status() != null) {
            predicates.add(cb.equal(root.get("status"), criteria.status()));
        }
        if (criteria.minAmount() != null) {
            predicates.add(cb.greaterThanOrEqualTo(root.get("totalAmount"), criteria.minAmount()));
        }
        if (criteria.since() != null) {
            predicates.add(cb.greaterThanOrEqualTo(root.get("createdAt"), criteria.since()));
        }
        
        query.where(predicates.toArray(Predicate[]::new));
        query.orderBy(cb.desc(root.get("createdAt")));
        
        return em.createQuery(query)
            .setMaxResults(criteria.limit())
            .setFirstResult(criteria.offset())
            .getResultList();
    }
    
    // Count query for pagination
    public long count(OrderSearchCriteria criteria) {
        CriteriaBuilder cb = em.getCriteriaBuilder();
        CriteriaQuery<Long> countQuery = cb.createQuery(Long.class);
        Root<Order> root = countQuery.from(Order.class);
        
        countQuery.select(cb.count(root));
        // ... same predicates ...
        
        return em.createQuery(countQuery).getSingleResult();
    }
}

// JPA Specification (Spring Data JPA wrapper around Criteria)
public class OrderSpecifications {
    
    public static Specification<Order> byCustomerId(UUID customerId) {
        return (root, query, cb) -> 
            customerId == null ? null : cb.equal(root.get("customer").get("id"), customerId);
    }
    
    public static Specification<Order> byStatus(OrderStatus status) {
        return (root, query, cb) ->
            status == null ? null : cb.equal(root.get("status"), status);
    }
    
    public static Specification<Order> createdAfter(Instant since) {
        return (root, query, cb) ->
            since == null ? null : cb.greaterThanOrEqualTo(root.get("createdAt"), since);
    }
}

// Usage:
orderRepository.findAll(
    byCustomerId(id).and(byStatus(COMPLETED)).and(createdAfter(lastWeek)),
    PageRequest.of(0, 20, Sort.by("createdAt").descending())
);
```

---

## 5. Spring Data JPA Repositories

### 📖 Definition
Spring Data JPA auto-implements repository interfaces from method names, reducing boilerplate to near zero.

### 🔍 Deep explanation

**Repository hierarchy:**
```
Repository<T, ID>               — marker interface
├── CrudRepository<T, ID>       — save, findById, findAll, delete, count
├── ListCrudRepository<T, ID>   — same but returns List (JPA 3.0+)
├── PagingAndSortingRepository  — adds pageable/sortable findAll
└── JpaRepository<T, ID>        — all of above + flush, saveAndFlush, deleteInBatch
```

**Method name query derivation:**
```java
public interface UserRepository extends JpaRepository<User, UUID> {
    
    // Derived from method name:
    Optional<User> findByEmail(String email);
    boolean existsByEmail(String email);
    List<User> findByStatusAndCreatedAtAfter(UserStatus status, Instant since);
    Page<User> findByStatus(UserStatus status, Pageable pageable);
    List<User> findTop10ByOrderByCreatedAtDesc();
    long countByStatus(UserStatus status);
    void deleteByStatusAndCreatedAtBefore(UserStatus status, Instant cutoff);
    
    // Custom JPQL
    @Query("SELECT u FROM User u WHERE LOWER(u.email) = LOWER(:email)")
    Optional<User> findByEmailIgnoreCase(@Param("email") String email);
    
    // Native SQL (use sparingly)
    @Query(value = """
        SELECT * FROM users u
        WHERE u.created_at > :since
        AND u.status = 'ACTIVE'
        ORDER BY u.created_at DESC
        LIMIT :limit
        """, nativeQuery = true)
    List<User> findRecentActiveUsersNative(@Param("since") Instant since, @Param("limit") int limit);
    
    // Exists check without loading entity (more efficient than findById + isPresent)
    @Query("SELECT COUNT(u) > 0 FROM User u WHERE u.email = :email AND u.id != :excludeId")
    boolean existsByEmailExcludingId(@Param("email") String email, @Param("excludeId") UUID excludeId);
    
    // Fetch with JOIN FETCH
    @EntityGraph(attributePaths = {"roles", "profile"})
    @Query("SELECT u FROM User u WHERE u.email = :email")
    Optional<User> findByEmailWithRolesAndProfile(@Param("email") String email);
    
    // Modifying — requires @Transactional at service or repo level
    @Modifying
    @Query("UPDATE User u SET u.lastLoginAt = :time WHERE u.id = :id")
    void updateLastLoginAt(@Param("id") UUID id, @Param("time") Instant time);
}
```

**Pagination:**
```java
// Request
Pageable pageable = PageRequest.of(
    0,                                    // page (0-based)
    20,                                   // size
    Sort.by("createdAt").descending()
        .and(Sort.by("email").ascending())
);

Page<User> page = userRepository.findAll(pageable);

// Response
page.getContent();         // List<User> — actual data
page.getTotalElements();   // total count
page.getTotalPages();      // total pages
page.getNumber();          // current page
page.getSize();            // page size
page.hasNext();
page.hasPrevious();

// Slice (no COUNT query — more efficient when you don't need total)
Slice<User> slice = userRepository.findByStatus(ACTIVE, pageable);
slice.hasNext();  // true if there are more results
```

---

## 6. Transactions

### 📖 Definition
`@Transactional` marks a method or class so all DB operations execute within a single transaction: commit on success, rollback on runtime exception.

### 🔍 Deep explanation

**Transaction propagation:**
```java
// REQUIRED (default) — join existing or create new
@Transactional(propagation = Propagation.REQUIRED)
void doWork() { ... }

// REQUIRES_NEW — always new transaction, suspends existing
@Transactional(propagation = Propagation.REQUIRES_NEW)
void auditLog(AuditEvent event) { ... }  // always commits, even if outer tx rolls back

// SUPPORTS — joins existing if present, non-transactional otherwise
@Transactional(propagation = Propagation.SUPPORTS, readOnly = true)
void readData() { ... }

// NOT_SUPPORTED — always non-transactional
// NEVER — throws if transaction exists
// MANDATORY — throws if no transaction exists
```

**Isolation levels:**
```java
@Transactional(isolation = Isolation.READ_COMMITTED)  // default for most DBs
// Prevents: dirty reads
// Allows: non-repeatable reads, phantom reads

@Transactional(isolation = Isolation.REPEATABLE_READ)
// Prevents: dirty reads, non-repeatable reads
// Allows: phantom reads

@Transactional(isolation = Isolation.SERIALIZABLE)
// Prevents: all anomalies — most restrictive, worst performance
```

**ReadOnly transactions (performance boost):**
```java
@Transactional(readOnly = true)  // Hibernate: skip dirty checking, flush mode NEVER
public List<UserDto> getAllUsers() {
    // ✅ No change detection overhead
    // ✅ DB can use read replica with Spring routing
    return userRepository.findAll().stream().map(mapper::toDto).toList();
}
```

**Rollback rules:**
```java
// Default: rollback on RuntimeException and Error only!
// Checked exceptions do NOT trigger rollback by default

@Transactional(
    rollbackFor = {IOException.class, CustomCheckedException.class},
    noRollbackFor = {ValidationException.class}  // commit even if this is thrown
)
public void processOrder() throws IOException { ... }
```

**Common @Transactional pitfall — self-invocation:**
```java
@Service
public class OrderService {
    
    // ❌ Self-invocation bypasses AOP proxy — @Transactional is ignored!
    public void processOrder(Order order) {
        this.createAuditLog(order);  // called on 'this', not proxy
    }
    
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void createAuditLog(Order order) {
        // This DOES NOT run in a new transaction if called via this.createAuditLog()!
    }
}

// ✅ Fix 1: Inject self via @Autowired / @Lazy
@Autowired
private OrderService self;
self.createAuditLog(order);  // goes through proxy

// ✅ Fix 2: Extract to separate bean
@Service
public class AuditService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void createAuditLog(Order order) { ... }
}
```

---

## 7. Caching

### 📖 Definition
JPA provides two levels of caching: L1 (persistence context, automatic, per-transaction) and L2 (shared cache, optional, configured with providers like EhCache/Redis).

### 🔍 Deep explanation

**L1 Cache (persistence context):**
```java
// Same EntityManager = same persistence context = same L1 cache
// Two calls to findById return SAME object instance within same transaction:
User u1 = em.find(User.class, 1L);  // → DB hit
User u2 = em.find(User.class, 1L);  // → L1 cache hit, no DB query!
assert u1 == u2;  // same reference

// ⚠️ JPQL bypasses L1 cache — always goes to DB then merges into context
User u3 = em.createQuery("FROM User WHERE id = 1", User.class).getSingleResult();
```

**L2 Cache (second-level, shared across sessions):**
```java
// pom.xml — EhCache provider
<dependency>
    <groupId>org.hibernate.orm</groupId>
    <artifactId>hibernate-jcache</artifactId>
</dependency>
<dependency>
    <groupId>org.ehcache</groupId>
    <artifactId>ehcache</artifactId>
</dependency>

// application.yml
spring:
  jpa:
    properties:
      hibernate:
        cache:
          use_second_level_cache: true
          use_query_cache: true
          region.factory_class: org.hibernate.cache.jcache.JCacheRegionFactory

// Entity-level L2 cache
@Entity
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)  // or READ_ONLY, NONSTRICT_READ_WRITE
public class Product { ... }

// Collection cache
@OneToMany(mappedBy = "category")
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
private List<Product> products;

// Query cache (caches result IDs, not entities — requires entity L2 cache too)
@Query("FROM Product p WHERE p.category = :cat")
@QueryHints(@QueryHint(name = "org.hibernate.cacheable", value = "true"))
List<Product> findByCategory(String cat);
```

---

## 8. Performance Optimization

### 🔍 Deep explanation

**1. Projections instead of full entities:**
```java
// ❌ Loads entire entity for display
List<User> users = userRepository.findAll();
return users.stream().map(u -> new UserDto(u.getId(), u.getEmail())).toList();

// ✅ Load only needed columns
public interface UserSummary {
    UUID getId();
    String getEmail();
    String getFirstName();
}
List<UserSummary> users = userRepository.findProjectedBy(UserSummary.class);
```

**2. @BatchSize for collections:**
```java
// Without @BatchSize: N+1 queries (1 for orders, N for each order's lines)
// With @BatchSize(size=25): loads 25 collections per IN query
@OneToMany(mappedBy = "order", fetch = FetchType.LAZY)
@BatchSize(size = 25)
private List<OrderLine> lines;
```

**3. StatelessSession for bulk operations:**
```java
// EntityManager tracks all loaded entities — huge memory overhead for bulk ops
// StatelessSession: no L1 cache, no dirty checking, no events — raw speed
@PersistenceContext EntityManager em;

Session session = em.unwrap(Session.class);
StatelessSession statelessSession = session.getSessionFactory().openStatelessSession();

try (Transaction tx = statelessSession.beginTransaction()) {
    ScrollableResults<Product> results = statelessSession
        .createQuery("FROM Product WHERE status = 'PENDING'", Product.class)
        .scroll(ScrollMode.FORWARD_ONLY);
    
    while (results.next()) {
        Product product = results.get();
        product.setStatus("PROCESSED");
        statelessSession.update(product);  // immediate SQL, no tracking
    }
    tx.commit();
}
```

**4. Save vs saveAll batch insert:**
```java
// application.yml — enable JDBC batch inserts
spring:
  jpa:
    properties:
      hibernate:
        jdbc.batch_size: 50
        order_inserts: true
        order_updates: true
        # ⚠️ GenerationType.IDENTITY disables batching! Use SEQUENCE instead.

// ✅ Batch insert with SEQUENCE id strategy
@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "product_seq")
@SequenceGenerator(name = "product_seq", allocationSize = 50)  // match batch_size

List<Product> products = generateProducts(10000);
productRepository.saveAll(products);  // 200 batch statements instead of 10,000
```

**5. Open Session in View — disable it:**
```java
// application.yml
spring:
  jpa:
    open-in-view: false  # ← default is TRUE — keeps session open through HTTP request
    # This causes lazy loads in view layer (controllers/serialization) — silent N+1!
```

---

## 9. Auditing

### 📖 Definition
Spring Data JPA auditing automatically populates `@CreatedDate`, `@LastModifiedDate`, `@CreatedBy`, `@LastModifiedBy` fields.

### 💻 Complete working code

```java
// Enable in main config
@Configuration
@EnableJpaAuditing(auditorAwareRef = "auditorProvider")
public class JpaConfig {
    
    @Bean
    AuditorAware<UUID> auditorProvider() {
        return () -> Optional.ofNullable(SecurityContextHolder.getContext().getAuthentication())
            .filter(Authentication::isAuthenticated)
            .map(auth -> (AppUser) auth.getPrincipal())
            .map(AppUser::getId);
    }
}

// Auditable base class (embed in entities via @MappedSuperclass)
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class AuditableEntity {
    
    @CreatedDate
    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;
    
    @LastModifiedDate
    @Column(name = "updated_at")
    private Instant updatedAt;
    
    @CreatedBy
    @Column(name = "created_by", updatable = false)
    private UUID createdBy;
    
    @LastModifiedBy
    @Column(name = "updated_by")
    private UUID updatedBy;
}

// Entity extends base
@Entity
@Table(name = "products")
public class Product extends AuditableEntity {
    @Id @GeneratedValue private UUID id;
    private String name;
    private BigDecimal price;
    
    @Version
    private Long version;  // optimistic locking: prevents lost updates
}
```

**Optimistic locking:**
```java
// Scenario: User A and User B load same product concurrently
// User A updates: version 1 → 2, OK
// User B tries to update: WHERE id=X AND version=1 → 0 rows affected
// → ObjectOptimisticLockingFailureException thrown

// Handle in service:
@Transactional
public Product updateProduct(UUID id, UpdateProductRequest req) {
    try {
        Product product = productRepository.findById(id).orElseThrow();
        product.setPrice(req.price());
        return productRepository.save(product);
    } catch (ObjectOptimisticLockingFailureException ex) {
        throw new ConflictException("Product was modified by another user. Please retry.");
    }
}
```

---

## 10. Projections and DTOs

### 📖 Definition
Load only the columns you need — avoid fetching entire entities when only a few fields are displayed.

### 💻 Complete working code

```java
// Interface projection (Spring Data creates proxy)
public interface ProductSummaryProjection {
    UUID getId();
    String getName();
    BigDecimal getPrice();
    
    @Value("#{target.category.name}")  // SpEL for nested field
    String getCategoryName();
}

// Class-based DTO projection
public record ProductDto(UUID id, String name, BigDecimal price, String categoryName) {
    // Constructor expression in @Query must match parameter order
}

// Repository methods:
public interface ProductRepository extends JpaRepository<Product, UUID> {
    
    // Interface projection — Spring Data generates proxy automatically
    List<ProductSummaryProjection> findByCategoryId(UUID categoryId);
    
    // Class-based DTO projection — uses JPQL constructor expression
    @Query("""
        SELECT new com.example.dto.ProductDto(
            p.id, p.name, p.price, p.category.name)
        FROM Product p
        WHERE p.category.id = :categoryId
        AND p.status = 'ACTIVE'
        """)
    List<ProductDto> findActiveDtosByCategoryId(@Param("categoryId") UUID categoryId);
    
    // Dynamic projection — same method, different return type
    <T> List<T> findByCategoryId(UUID categoryId, Class<T> type);
}

// Usage:
List<ProductSummaryProjection> summaries = repo.findByCategoryId(catId);
List<ProductDto> dtos = repo.findByCategoryId(catId, ProductDto.class);
```

---

## 11. Common Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| `FetchType.EAGER` on `@ManyToOne` | N+1 on every query that loads the entity | Use `LAZY` everywhere, JOIN FETCH explicitly when needed |
| `GenerationType.IDENTITY` with batch inserts | Disables JDBC batching | Use `SEQUENCE` with `allocationSize` matching `batch_size` |
| `@Enumerated(EnumType.ORDINAL)` | Breaks when enum order changes | Always use `EnumType.STRING` |
| Loading entities for read-only display | Dirty checking overhead | Use `@Transactional(readOnly=true)` + projections |
| `open-in-view: true` (default!) | Lazy loads during serialization, keeps DB connection open | Disable; fetch all data in service layer |
| `CascadeType.ALL` on `@ManyToOne` | Deleting child deletes parent! | Cascade only on parent → child side |
| Not initializing collections | `NullPointerException` on `add()` | `= new ArrayList<>()` or `= new HashSet<>()` |
| `@Modifying` without `@Transactional` | `TransactionRequiredException` | Add `@Transactional` to repository or service |
| Bidirectional relationship missing helper methods | Both sides get out of sync | Always use `add/remove` helpers |
| Missing `equals()`/`hashCode()` | Sets behave incorrectly for entities | Implement based on business key or UUID, never on DB-generated ID |

---

## 12. Version Evolution

| JPA Version | Java Version | Key Features |
|-------------|--------------|--------------|
| JPA 1.0 | Java EE 5 | Basic ORM, JPQL, EntityManager |
| JPA 2.0 | Java EE 6 | Criteria API, `@ElementCollection`, L2 cache API |
| JPA 2.1 | Java EE 7 | Stored procedures, entity graphs, schema generation |
| JPA 2.2 | Java EE 8 | `Stream` results, Java 8 date/time types |
| Jakarta Persistence 3.0 | Jakarta EE 9 | Namespace renamed `javax.persistence` → `jakarta.persistence` |
| Jakarta Persistence 3.1 | Jakarta EE 10 | `GenerationType.UUID`, math functions in JPQL |
| Hibernate 6.0 | — | Rewritten SQL AST, major performance improvements, `@JdbcTypeCode` |
| Hibernate 6.2 | — | JSON column support, array types, improved PostgreSQL dialect |

---

## 13. Best Practices

1. **Always use `FetchType.LAZY`** — Make every `@ManyToOne`, `@OneToOne` lazy; JOIN FETCH when you need the related entity
2. **Use `@EntityGraph` or JOIN FETCH for known access patterns** — Avoid N+1 proactively
3. **Disable open-in-view** — `spring.jpa.open-in-view=false`; fetch data in service layer before returning from controller
4. **Use `@Transactional(readOnly=true)`** for all read operations — Hibernate skips dirty checking
5. **Never expose entities in REST API responses** — Always map to DTOs; entities leak DB structure and cause serialization issues with lazy proxies
6. **Choose UUID over IDENTITY for distributed systems** — No coordination needed, no batching disabled
7. **Use `@Version` for optimistic locking** — Prevents lost updates in concurrent environments
8. **Batch inserts with SEQUENCE strategy** — `batch_size=50`, `order_inserts=true`, `allocationSize=50`
9. **Never use `CascadeType.REMOVE` on `@ManyToOne`** — Deleting a child would delete the parent
10. **Use projections for list/search APIs** — Return only needed columns, not full entity graphs

---

## 14. Interview Q&A

**Q1: What is the N+1 query problem and how do you fix it?**

N+1 occurs when loading a list of N entities, then executing N additional queries to load a related collection for each entity. Example: load 100 orders, then 100 separate queries to load each order's customer.

**Fixes:**
- `JOIN FETCH` in JPQL — loads both in a single query
- `@EntityGraph(attributePaths = {"customer"})` — declarative fetch plan
- `@BatchSize(size = 25)` — loads related entities in batches via IN clause
- `Hibernate.initialize()` — explicit eager loading within transaction

**Q2: Explain the difference between `merge()` and `persist()`.**

- `persist()` — Transitions a **transient** entity to managed state; the entity must NOT have an ID (or must have a value assigned by the app)
- `merge()` — Copies the state from a **detached** entity into a managed entity instance (or inserts if new). Returns the managed instance; the passed-in entity stays detached

Spring Data's `save()` calls `persist()` for new entities and `merge()` for existing ones (checks via `isNew()` — by default, null ID = new).

**Q3: What is the difference between first-level and second-level cache?**

| Aspect | L1 (Persistence Context) | L2 (Shared Cache) |
|--------|--------------------------|---------------------|
| Scope | Per EntityManager / transaction | Shared across all sessions |
| Automatic | Yes, always active | Optional, must configure |
| Provider | Built into JPA | EhCache, Redis, Infinispan |
| Eviction | Ends with transaction | TTL, size, explicit evict |
| Good for | Within-transaction deduplication | Frequently read, rarely changed data |

**Q4: How does optimistic locking work and when would you use pessimistic locking?**

**Optimistic locking** (`@Version`): Assumes conflicts are rare. Reads without locks. At update, verifies the version hasn't changed: `UPDATE ... WHERE id=? AND version=?`. If 0 rows updated, throws `OptimisticLockException`. Good for high-concurrency read-heavy systems.

**Pessimistic locking** (`LockModeType.PESSIMISTIC_WRITE`): Issues `SELECT ... FOR UPDATE` — locks the row immediately. Use when conflicts are frequent (e.g., ticket booking, inventory decrement) where retrying is expensive.

**Q5: What happens when you call `save()` in Spring Data JPA?**

`SimpleJpaRepository.save()` checks `entityInformation.isNew(entity)`. If new (null ID or implements `Persistable` returning `isNew()=true`): calls `em.persist()`. If existing: calls `em.merge()`, which returns a NEW managed instance — the original passed-in entity remains detached. Always use the returned object after `merge`/`save`.
