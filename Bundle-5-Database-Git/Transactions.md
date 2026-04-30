# Database Transactions

---

## 1. ACID Properties

### 📖 Definition
ACID is a set of properties that guarantee database transactions are processed reliably: **A**tomicity (all or nothing), **C**onsistency (valid state before and after), **I**solation (concurrent transactions don't interfere), **D**urability (committed data survives crashes).

### 💡 Why it exists
Without ACID, concurrent writes produce partial updates (bank transfer deducts money but doesn't credit), crashes lose committed data, and simultaneous reads see inconsistent states (phantom reads, dirty reads).

### 🌍 Real-world analogy
A bank wire transfer: either the full transaction completes (debit source, credit destination, record fee) — or nothing happens. Not "debit happened but credit failed." That's Atomicity. The transfer can't leave your account negative (Consistency). Other bank employees seeing your balance while transfer is in progress see either the old or new balance, never a partial state (Isolation). Once you get the confirmation receipt, the transfer survives even if the bank's systems crash 1 second later (Durability).

### 🔍 Deep explanation
**Atomicity** — implemented via WAL (Write-Ahead Log) / Undo log. On crash mid-transaction, the DB uses the log to roll back uncommitted changes.

**Consistency** — enforced by constraints (NOT NULL, UNIQUE, FK, CHECK). The application must also maintain application-level consistency (e.g., total_cents = sum of line items).

**Isolation** — implemented via MVCC (Multi-Version Concurrency Control) in PostgreSQL. Each transaction sees a snapshot of the database as of its start time. Writers don't block readers.

**Durability** — WAL (Write-Ahead Log): all changes written to WAL before being applied to data pages. On crash, WAL replay restores committed state. `fsync = on` ensures WAL is flushed to disk.

**MVCC (Multi-Version Concurrency Control):**
- Each row has `xmin` (transaction that created it) and `xmax` (transaction that deleted it)
- A reading transaction sees rows where `xmin` ≤ its snapshot and `xmax` is NULL or > its snapshot
- Old versions are cleaned up by VACUUM
- Enables concurrent reads and writes without blocking each other

### ❌ Bad code
```java
// No transaction — each operation is auto-committed separately
// If second operation fails, first is not rolled back
public void transferFunds(Account from, Account to, int cents) {
    accountRepository.debit(from.getId(), cents);   // auto-committed
    accountRepository.credit(to.getId(), cents);   // if this fails, money disappears
}

// Transaction but exception swallowed — transaction committed even on error
@Transactional
public void placeOrder(Order order) {
    try {
        orderRepository.save(order);
        inventoryService.reduce(order);
    } catch (Exception e) {
        log.error("Error", e);
        // No rethrow — transaction commits with inconsistent state
    }
}
```

### ✅ Good code
```java
@Transactional
public void transferFunds(UUID fromId, UUID toId, int cents) {
    Account from = accountRepository.findByIdForUpdate(fromId); // SELECT FOR UPDATE
    Account to = accountRepository.findByIdForUpdate(toId);

    if (from.getBalanceCents() < cents) {
        throw new InsufficientFundsException(fromId);
    }

    from.debit(cents);
    to.credit(cents);
    // Single transaction: both committed or both rolled back
    // Exception propagates → Spring rolls back transaction
}
```

### 💻 Complete working code

**Transaction management in Spring**
```java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;
    private final InventoryService inventoryService;
    private final PaymentService paymentService;
    private final EventPublisher eventPublisher;

    @Transactional(
        isolation = Isolation.READ_COMMITTED,  // default in PostgreSQL
        propagation = Propagation.REQUIRED,
        timeout = 30,
        rollbackFor = Exception.class
    )
    public Order placeOrder(PlaceOrderCommand cmd) {
        // 1. Reserve inventory (within same transaction)
        inventoryService.reserve(cmd.items());

        // 2. Create order
        Order order = Order.create(cmd);
        orderRepository.save(order);

        // 3. Charge payment (external call — if this fails, whole TX rolls back)
        paymentService.charge(order);

        // 4. Publish event AFTER commit (use TransactionalEventListener)
        eventPublisher.publish(new OrderPlacedEvent(order.getId()));

        return order;
    }

    // Separate transaction for non-critical operations
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void sendConfirmationEmail(UUID orderId) {
        // Runs in its own transaction
        // Failure doesn't roll back the order placement
        emailService.sendOrderConfirmation(orderId);
    }
}
```

**TransactionalEventListener — publish after commit**
```java
@Component
@RequiredArgsConstructor
public class OrderEventHandler {

    private final KafkaTemplate<String, OrderPlacedEvent> kafkaTemplate;

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handleOrderPlaced(OrderPlacedEvent event) {
        // Only fires if transaction committed successfully
        // If commit fails, this never runs
        kafkaTemplate.send("orders", event.orderId().toString(), event);
    }

    @TransactionalEventListener(phase = TransactionPhase.AFTER_ROLLBACK)
    public void handleOrderFailed(OrderPlacedEvent event) {
        log.warn("Order placement rolled back: {}", event.orderId());
    }
}
```

**Programmatic transactions for fine-grained control**
```java
@Service
@RequiredArgsConstructor
public class BulkOrderProcessor {

    private final TransactionTemplate transactionTemplate;
    private final OrderRepository orderRepository;

    public void processBatch(List<PlaceOrderCommand> commands) {
        // Process each order in its own transaction
        for (PlaceOrderCommand cmd : commands) {
            try {
                transactionTemplate.execute(status -> {
                    Order order = orderRepository.save(Order.create(cmd));
                    if (order.hasRisk()) {
                        status.setRollbackOnly();  // programmatic rollback
                        return null;
                    }
                    return order;
                });
            } catch (Exception e) {
                log.warn("Failed to process order for customer {}", cmd.customerId(), e);
                // Continue processing remaining orders
            }
        }
    }
}
```

**PostgreSQL transaction control**
```sql
BEGIN;

-- Savepoint — partial rollback
SAVEPOINT before_inventory;
UPDATE inventory SET quantity = quantity - 2 WHERE product_id = $1;

-- Check if OK
SELECT quantity FROM inventory WHERE product_id = $1;
-- If quantity < 0:
ROLLBACK TO SAVEPOINT before_inventory;
-- Else:
RELEASE SAVEPOINT before_inventory;

-- Continue with other operations
UPDATE orders SET status = 'confirmed' WHERE id = $2;

COMMIT;
```

### ⚠️ Common mistakes
- **Long-running transactions** — hold locks for minutes; other transactions queue behind them; set `statement_timeout` and `lock_timeout`
- **Transaction with external HTTP calls** — if HTTP call takes 10s, transaction holds DB locks for 10s; do external calls outside transactions
- **Catching and swallowing exceptions in @Transactional** — Spring marks transaction for rollback when exception propagates; if you catch and don't rethrow, transaction commits despite error
- **`fsync = off`** — disables WAL durability for speed; data loss on crash; never in production

### 🔄 Version evolution
| Feature | Version |
|---------|---------|
| MVCC | PostgreSQL original |
| Savepoints | SQL:2003, PG 8.0 |
| DDL in transactions | PostgreSQL (unique) |
| `@Transactional` | Spring Framework 1.0 |
| `TransactionalEventListener` | Spring 4.2 |
| Logical replication | PostgreSQL 10 |

### 🎯 Best practices
- Keep transactions short — acquire locks late, release early
- Never make HTTP calls inside a transaction — use outbox pattern instead
- Use `@TransactionalEventListener(AFTER_COMMIT)` for post-commit side effects
- Set `spring.datasource.hikari.connection-timeout = 3000` — fail fast if pool exhausted
- Set PostgreSQL `lock_timeout = '5s'` to avoid indefinite lock waits

### ❓ Interview Q&A
**Q: How does MVCC enable non-blocking reads?**
A: MVCC stores multiple versions of each row (xmin/xmax transaction IDs). When a transaction reads, it sees the snapshot from its start time — rows created before it started with xmin ≤ snapshot, not yet deleted (xmax = NULL or > snapshot). Writers create new row versions; they don't overwrite existing ones. Thus readers never block on writers and vice versa. VACUUM later removes row versions no longer visible to any transaction.

**Q: What happens if you throw an exception inside a @Transactional method?**
A: By default, Spring rolls back the transaction for unchecked exceptions (RuntimeException, Error) and commits for checked exceptions. To rollback on checked exceptions: `@Transactional(rollbackFor = Exception.class)`. If you catch the exception and don't rethrow, Spring sees normal completion and commits — even if state is inconsistent. Always rethrow or use `TransactionAspectSupport.currentTransactionStatus().setRollbackOnly()`.

---

## 2. Isolation Levels

### 📖 Definition
Transaction isolation levels control what data a transaction can see that was modified by other concurrent transactions. Higher isolation = fewer anomalies but more contention; lower isolation = better concurrency but more anomalies.

### 💡 Why it exists
Perfect isolation (serializable) requires transactions to run one at a time — not scalable. Lower isolation levels allow concurrent execution at the cost of specific, well-defined anomalies that applications must handle or accept.

### 🌍 Real-world analogy
Reading a book while someone edits it: Serializable = you get a locked private copy; Repeatable Read = your copy is frozen at checkout time; Read Committed = you see the latest saved version each time you look; Read Uncommitted = you see their work-in-progress (dirty) edits.

### 🔍 Deep explanation
**SQL standard anomalies:**
| Anomaly | Description |
|---------|-------------|
| Dirty Read | Reading uncommitted data from another transaction |
| Non-repeatable Read | Same row read twice returns different values (row updated by other TX) |
| Phantom Read | Same query run twice returns different set of rows (rows inserted/deleted by other TX) |
| Serialization Anomaly | Result differs from any serial execution order |

**Isolation levels vs anomalies:**
| Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|-------|-----------|--------------------|-|
| Read Uncommitted | Possible | Possible | Possible |
| Read Committed | Prevented | Possible | Possible |
| Repeatable Read | Prevented | Prevented | Possible* |
| Serializable | Prevented | Prevented | Prevented |

*PostgreSQL Repeatable Read also prevents phantom reads (MVCC implementation)

**PostgreSQL specifics:**
- PostgreSQL doesn't implement Read Uncommitted (always uses Read Committed behavior)
- Serializable uses SSI (Serializable Snapshot Isolation) — detects conflicts without locking
- Default: Read Committed

### 💻 Complete working code

**Demonstrating isolation level anomalies**
```sql
-- Session 1: demonstrate non-repeatable read (READ COMMITTED)
BEGIN;  -- READ COMMITTED
SELECT balance FROM accounts WHERE id = 1;  -- returns 1000

-- Session 2 (concurrent):
BEGIN;
UPDATE accounts SET balance = 1500 WHERE id = 1;
COMMIT;

-- Session 1 continued:
SELECT balance FROM accounts WHERE id = 1;  -- returns 1500 (non-repeatable read!)
COMMIT;

---

-- Session 1: repeatable read — sees consistent snapshot
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SELECT balance FROM accounts WHERE id = 1;  -- returns 1000

-- Session 2: UPDATE + COMMIT (same as above)

-- Session 1 continued:
SELECT balance FROM accounts WHERE id = 1;  -- still returns 1000 (repeatable!)
COMMIT;

---

-- Serializable — SSI detects write-write conflicts
-- Classic: concurrent inventory check + reservation race condition

-- Both sessions run simultaneously:
-- Session 1:
BEGIN ISOLATION LEVEL SERIALIZABLE;
SELECT quantity FROM inventory WHERE product_id = 1;  -- 5 units
UPDATE inventory SET quantity = quantity - 3 WHERE product_id = 1;
COMMIT;  -- succeeds

-- Session 2 (concurrent):
BEGIN ISOLATION LEVEL SERIALIZABLE;
SELECT quantity FROM inventory WHERE product_id = 1;  -- also sees 5 units
UPDATE inventory SET quantity = quantity - 4 WHERE product_id = 1;
COMMIT;  -- ERROR: could not serialize access due to concurrent update
-- Application must retry
```

**Spring isolation level configuration**
```java
@Service
public class AccountService {

    // Default: READ_COMMITTED — for normal OLTP
    @Transactional
    public void updateBalance(UUID accountId, int delta) {
        // ...
    }

    // REPEATABLE_READ — for read-then-write logic
    @Transactional(isolation = Isolation.REPEATABLE_READ)
    public void transferWithCheck(UUID fromId, UUID toId, int amount) {
        Account from = accountRepository.findById(fromId).orElseThrow();
        // Guaranteed: balance won't change by another TX during this TX
        if (from.getBalance() < amount) throw new InsufficientFundsException();
        from.setBalance(from.getBalance() - amount);
        // ...
    }

    // SERIALIZABLE — for critical financial operations
    @Transactional(isolation = Isolation.SERIALIZABLE)
    public void criticalOperation() {
        // Retry logic needed — serialization failures expected
    }
}
```

**Optimistic locking — application-level isolation**
```java
@Entity
public class Product {
    @Id UUID id;
    int stockQuantity;

    @Version  // JPA optimistic lock — incremented on every update
    Long version;
}

@Transactional
public void reserveStock(UUID productId, int quantity) {
    Product product = productRepository.findById(productId).orElseThrow();
    if (product.getStockQuantity() < quantity) throw new InsufficientStockException();
    product.setStockQuantity(product.getStockQuantity() - quantity);
    // If another transaction updated this product since we read it:
    // UPDATE ... WHERE version = {old_version} fails (0 rows)
    // → ObjectOptimisticLockingFailureException thrown
    // → caller retries
}

// Retry wrapper
@Retryable(
    retryFor = ObjectOptimisticLockingFailureException.class,
    maxAttempts = 3,
    backoff = @Backoff(delay = 100, multiplier = 2)
)
@Transactional
public void reserveStockWithRetry(UUID productId, int quantity) {
    reserveStock(productId, quantity);
}
```

**Pessimistic locking — SELECT FOR UPDATE**
```java
// Spring Data JPA
public interface OrderRepository extends JpaRepository<Order, UUID> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT o FROM Order o WHERE o.id = :id")
    Optional<Order> findByIdForUpdate(@Param("id") UUID id);

    @Lock(LockModeType.PESSIMISTIC_READ)  // SELECT FOR SHARE — allows other reads
    @Query("SELECT o FROM Order o WHERE o.id = :id")
    Optional<Order> findByIdForShare(@Param("id") UUID id);
}

// Usage — guarantees no concurrent modification
@Transactional
public void processOrder(UUID orderId) {
    Order order = orderRepository.findByIdForUpdate(orderId)
        .orElseThrow(() -> new OrderNotFoundException(orderId));
    // Other transactions trying to UPDATE this order will WAIT
    order.setStatus(OrderStatus.PROCESSING);
}
```

```sql
-- PostgreSQL lock modes
SELECT * FROM orders WHERE id = $1 FOR UPDATE;           -- exclusive: blocks read+write
SELECT * FROM orders WHERE id = $1 FOR SHARE;            -- shared: blocks write only
SELECT * FROM orders WHERE id = $1 FOR UPDATE SKIP LOCKED; -- skip locked rows (queue processing)
SELECT * FROM orders WHERE id = $1 FOR UPDATE NOWAIT;    -- fail immediately if locked
```

**SKIP LOCKED — work queue pattern**
```java
@Transactional
public List<Order> claimPendingOrders(int batchSize) {
    // Each worker claims a different batch — no conflicts
    return em.createNativeQuery("""
        SELECT * FROM orders
        WHERE status = 'pending'
        ORDER BY placed_at
        LIMIT :limit
        FOR UPDATE SKIP LOCKED
        """, Order.class)
        .setParameter("limit", batchSize)
        .getResultList();
}
```

### ⚠️ Common mistakes
- **Using SERIALIZABLE without retry logic** — serialization failures (ERROR 40001) are expected and must be retried
- **Long pessimistic locks** — `SELECT FOR UPDATE` on a row held for 10s blocks all other transactions; use short transactions
- **Optimistic lock on high-contention rows** — if 100 threads update same product, 99 will fail and retry; pessimistic lock is better for hot rows
- **READ COMMITTED + read-then-update race** — non-repeatable read causes lost update: two transactions read balance=100, both add 50, final balance is 150 not 200

### 🎯 Best practices
- Use READ COMMITTED (default) for most OLTP; only upgrade when you have specific anomaly concerns
- Use optimistic locking (`@Version`) for low-contention data
- Use pessimistic locking (`FOR UPDATE`) for high-contention hot rows (inventory, account balance)
- Use `SKIP LOCKED` for work queues — enables multiple workers without deadlocks
- Always implement retry for SERIALIZABLE transactions (HTTP layer or @Retryable)

### ❓ Interview Q&A
**Q: What is a lost update and how do you prevent it?**
A: A lost update occurs when two transactions read the same value, both compute a new value based on the old, and both write back — the first write is overwritten by the second. Example: both transactions read balance=100, both subtract 50, both write 50 — net result: -50 was subtracted but -100 should have been. Prevention: pessimistic locking (`SELECT FOR UPDATE`), optimistic locking (`@Version`), or upgrading to REPEATABLE READ or SERIALIZABLE isolation.

---

## 3. Deadlocks

### 📖 Definition
A deadlock occurs when two or more transactions are each waiting for a lock held by the other, creating a circular wait that can never resolve without external intervention.

### 💡 Why it exists
Locking enables isolation, but locking in different orders creates circular dependencies. The database detects and resolves deadlocks by killing one victim transaction (which must be retried).

### 🌍 Real-world analogy
Two people in a narrow hallway, both trying to pass, each waiting for the other to move first — they're stuck. A manager (deadlock detector) tells one person to step back so the other can pass.

### 🔍 Deep explanation
**Deadlock detection** — PostgreSQL runs a deadlock checker when a lock wait exceeds `deadlock_timeout` (default: 1s). It builds a "wait-for graph" and looks for cycles. The "cheapest" transaction (fewest locks held) is chosen as victim and aborted with `ERROR 40P01: deadlock detected`. The victim's transaction is rolled back; the other transaction proceeds.

**Common deadlock patterns:**
1. **Opposite lock order** — TX1 locks row A then B; TX2 locks row B then A
2. **Phantom insert deadlocks** — two transactions insert rows that trigger the same unique index check
3. **FK cascade deadlocks** — deleting parent while inserting child

### 💻 Complete working code

**Deadlock example and fix**
```java
// WRONG — different lock acquisition order causes deadlock
// Transaction A: lockAccount(from=1, to=2)
// Transaction B: lockAccount(from=2, to=1)

@Transactional
public void transfer_WRONG(UUID fromId, UUID toId, int cents) {
    Account from = accountRepo.findByIdForUpdate(fromId);  // locks fromId first
    Account to = accountRepo.findByIdForUpdate(toId);      // then locks toId
    // If concurrent transfer does toId first, then fromId → DEADLOCK
}

// RIGHT — always lock in consistent order (e.g., alphabetical UUID)
@Transactional
public void transfer_CORRECT(UUID fromId, UUID toId, int cents) {
    // Always acquire locks in consistent order
    UUID firstId = fromId.compareTo(toId) < 0 ? fromId : toId;
    UUID secondId = fromId.compareTo(toId) < 0 ? toId : fromId;

    Account first = accountRepo.findByIdForUpdate(firstId);
    Account second = accountRepo.findByIdForUpdate(secondId);

    Account from = first.getId().equals(fromId) ? first : second;
    Account to = first.getId().equals(toId) ? first : second;

    from.debit(cents);
    to.credit(cents);
}
```

**Deadlock monitoring and alerting**
```sql
-- Current lock waits
SELECT
    blocked.pid,
    blocked_activity.query                      AS blocked_query,
    blocking.pid                                AS blocking_pid,
    blocking_activity.query                     AS blocking_query,
    EXTRACT(EPOCH FROM NOW() - blocked_activity.wait_start) AS wait_seconds
FROM pg_catalog.pg_locks blocked
JOIN pg_catalog.pg_stat_activity blocked_activity ON blocked_activity.pid = blocked.pid
JOIN pg_catalog.pg_locks blocking ON blocking.locktype = blocked.locktype
    AND blocking.relation = blocked.relation
    AND blocking.pid != blocked.pid
JOIN pg_catalog.pg_stat_activity blocking_activity ON blocking_activity.pid = blocking.pid
WHERE NOT blocked.granted;

-- Deadlock frequency from logs
-- PostgreSQL logs: LOG: deadlock detected
-- Alert if > 10 deadlocks per minute
SELECT COUNT(*) FROM pg_stat_activity WHERE wait_event_type = 'Lock';
```

**Deadlock retry in Spring**
```java
@Service
public class AccountService {

    @Retryable(
        retryFor = {
            CannotAcquireLockException.class,  // Spring wrapper for PG 40P01 deadlock
            PessimisticLockingFailureException.class
        },
        maxAttempts = 3,
        backoff = @Backoff(delay = 100, multiplier = 1.5, random = true)
    )
    @Transactional
    public void transfer(UUID fromId, UUID toId, int cents) {
        // ...
    }

    @Recover
    public void recoverTransfer(CannotAcquireLockException e, UUID fromId, UUID toId, int cents) {
        log.error("Transfer deadlocked after 3 retries: {} → {}", fromId, toId);
        throw new TransferFailedException("Could not complete transfer due to high contention");
    }
}
```

### ⚠️ Common mistakes
- **No retry on deadlock** — deadlock victim transaction throws exception; without retry, the user sees a 500 error for what's a transient conflict
- **Long lock hold time** — holding `SELECT FOR UPDATE` for seconds while doing computation → more deadlock opportunities; minimize work inside transaction
- **Batch operations without ordering** — batch insert/update of multiple rows without consistent ordering → deadlocks between batches

### 🎯 Best practices
- Always acquire locks in a consistent global order (sort IDs before locking)
- Keep transactions as short as possible
- Implement retry with jitter for deadlock and serialization failure exceptions
- Monitor deadlock frequency — > 1/minute suggests a systematic lock ordering problem
- Use `lock_timeout = '5s'` to fail fast instead of waiting indefinitely for locks

### ❓ Interview Q&A
**Q: How does PostgreSQL resolve a deadlock?**
A: When a transaction has waited for `deadlock_timeout` (default 1 second), PostgreSQL's deadlock checker runs, builds a wait-for graph, detects the cycle, selects the "cheapest" transaction (the one with fewest locks or least work done) as the deadlock victim, and aborts it with `ERROR 40P01: deadlock detected`. The victim's transaction is rolled back, its locks released, and the other transaction(s) can proceed. The application must catch this error and retry the transaction.
