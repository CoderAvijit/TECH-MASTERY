# Advanced SQL

---

## 1. Query Optimization & EXPLAIN

### 📖 Definition
Query optimization is the process of making SQL queries execute faster by understanding and influencing the query planner's chosen execution plan — the sequence of operations (scans, joins, sorts) used to produce the result.

### 💡 Why it exists
The same result can be produced via dozens of different physical plans. A bad plan on a 100M-row table turns a 50ms query into a 30-second timeout. The query planner usually makes good choices, but understanding when and why it doesn't is essential for production systems.

### 🌍 Real-world analogy
`EXPLAIN ANALYZE` is like GPS turn-by-turn analytics — not just the route taken, but how long each segment actually took vs what was estimated, and where the detours happened.

### 🔍 Deep explanation
**EXPLAIN output nodes (PostgreSQL):**
- `Seq Scan` — full table scan; fine for small tables, devastating for large ones
- `Index Scan` — random access via B-tree index; good for selective queries
- `Index Only Scan` — all needed columns in index (covering index); fastest
- `Bitmap Heap Scan` — builds bitmap of matching pages, then fetches; good for moderate selectivity
- `Hash Join` — hash table on smaller side; good for large equality joins
- `Merge Join` — both sides sorted; good for sorted data
- `Nested Loop` — for small inner sides with index; O(n*m) without index
- `Sort` — explicit sort (needs `work_mem`); look for sort spill to disk
- `Hash Aggregate` — GROUP BY via hash table
- `Materialize` — caches inner side of nested loop

**Key metrics in `EXPLAIN ANALYZE`:**
```
->  Seq Scan on orders  (cost=0.00..15234.00 rows=500000 width=68)
                              ^          ^          ^
                         startup cost  total cost  estimated rows
    (actual time=0.028..234.567 rows=487291 loops=1)
                   ^          ^         ^
               first row   last row  actual rows
```

**Row estimate mismatch** — `rows=500 actual rows=487291` — statistics are stale or data is skewed. Run `ANALYZE table_name`.

### ❌ Bad code
```sql
-- Function on indexed column — prevents index use
SELECT * FROM orders
WHERE DATE_TRUNC('month', placed_at) = '2024-01-01';

-- Leading wildcard — can't use B-tree index
SELECT * FROM customers WHERE email LIKE '%@example.com';

-- OR across different columns — can't use single index
SELECT * FROM orders WHERE status = 'pending' OR customer_id = $1;

-- N+1 via correlated subquery
SELECT c.email,
  (SELECT COUNT(*) FROM orders o WHERE o.customer_id = c.id) AS cnt
FROM customers c;
```

### ✅ Good code
```sql
-- Range instead of function — uses index
SELECT * FROM orders
WHERE placed_at >= '2024-01-01' AND placed_at < '2024-02-01';

-- pg_trgm index for suffix/contains search
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_customers_email_trgm ON customers USING GIN (email gin_trgm_ops);
SELECT * FROM customers WHERE email LIKE '%@example.com';  -- now uses GIN index

-- UNION ALL instead of OR
SELECT * FROM orders WHERE status = 'pending'
UNION ALL
SELECT * FROM orders WHERE customer_id = $1 AND status != 'pending';

-- JOIN instead of correlated subquery
SELECT c.email, COALESCE(agg.cnt, 0)
FROM customers c
LEFT JOIN (
    SELECT customer_id, COUNT(*) AS cnt
    FROM orders
    GROUP BY customer_id
) agg ON agg.customer_id = c.id;
```

### 💻 Complete working code

**Reading EXPLAIN ANALYZE output**
```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT c.email, COUNT(o.id), SUM(o.total_cents)
FROM customers c
JOIN orders o ON o.customer_id = c.id
WHERE o.placed_at >= NOW() - INTERVAL '30 days'
GROUP BY c.id, c.email
HAVING SUM(o.total_cents) > 5000;

/*
HashAggregate  (cost=8234.56..8289.56 rows=5500 width=48)
               (actual time=234.123..237.456 rows=1823 loops=1)
  Filter: (sum(o.total_cents) > 5000)
  Rows Removed by Filter: 3677
  Buffers: shared hit=4321 read=1234
  ->  Hash Join  (cost=2345.00..7123.45 rows=45000 width=40)
                 (actual time=45.123..198.456 rows=43221 loops=1)
        Hash Cond: (o.customer_id = c.id)
        Buffers: shared hit=3100 read=1221
        ->  Index Scan using idx_orders_placed_at on orders  
                        (cost=0.43..3456.78 rows=45000 width=24)
                        (actual time=0.045..123.456 rows=43221 loops=1)
              Index Cond: (placed_at >= (now() - '30 days'::interval))
              Buffers: shared hit=2100 read=1100
        ->  Hash  (cost=1456.00..1456.00 rows=72000 width=24)
                  (actual time=34.567..34.567 rows=72000 loops=1)
              Buckets: 131072  Batches: 1  Memory Usage: 4321kB
              ->  Seq Scan on customers  (cost=0.00..1456.00 rows=72000 width=24)
                  (actual time=0.012..18.234 rows=72000 loops=1)
Planning Time: 2.345 ms
Execution Time: 238.123 ms
*/
```

**Statistics and planner configuration**
```sql
-- Update statistics (after large data changes)
ANALYZE orders;
ANALYZE VERBOSE customers;

-- Check table statistics
SELECT
    tablename,
    n_live_tup       AS live_rows,
    n_dead_tup       AS dead_rows,
    last_analyze,
    last_autoanalyze
FROM pg_stat_user_tables
WHERE tablename = 'orders';

-- Check per-column statistics
SELECT
    attname,
    n_distinct,
    correlation  -- 1.0 = physically sorted, 0 = random
FROM pg_stats
WHERE tablename = 'orders' AND attname IN ('status', 'customer_id', 'placed_at');

-- Increase statistics target for skewed columns
ALTER TABLE orders ALTER COLUMN status SET STATISTICS 500;
ANALYZE orders;

-- Force planner to use index (for testing)
SET enable_seqscan = OFF;
EXPLAIN SELECT * FROM orders WHERE customer_id = $1;
SET enable_seqscan = ON;

-- Increase work_mem for sorts/hashes
SET work_mem = '256MB';
EXPLAIN ANALYZE SELECT * FROM orders ORDER BY total_cents DESC;
RESET work_mem;
```

**Query plan hints via query rewriting**
```sql
-- CTE fence (PostgreSQL < 12 always materializes CTEs)
WITH recent_orders AS MATERIALIZED (
    SELECT * FROM orders WHERE placed_at >= NOW() - INTERVAL '7 days'
)
SELECT * FROM recent_orders WHERE customer_id = $1;

-- Pull up predicate to help planner
-- Instead of:
SELECT * FROM (SELECT * FROM orders LIMIT 1000) sub
WHERE sub.customer_id = $1;

-- Do:
SELECT * FROM orders WHERE customer_id = $1 LIMIT 1000;
```

### ⚠️ Common mistakes
- **EXPLAIN without ANALYZE** — cost estimates only, no actual timing; always use `EXPLAIN ANALYZE`
- **Not checking `Buffers`** — `shared read` means disk I/O; `shared hit` means cache; high `read` = needs index
- **Ignoring row estimate mismatch** — huge difference between estimated and actual rows → stale stats or parameter sniffing issue
- **Adding indexes blindly** — every index slows writes; add indexes for queries, verify with EXPLAIN

### 🎯 Best practices
- Run `EXPLAIN (ANALYZE, BUFFERS)` on every slow query in staging with production data volume
- Check `Planning Time` — > 100ms means too many indexes or overly complex query
- Monitor `pg_stat_user_tables` for tables with high `n_dead_tup` needing VACUUM
- Use `pg_stat_statements` extension to find the slowest queries automatically

### ❓ Interview Q&A
**Q: A query suddenly became slow after 6 months in production. What's your debugging approach?**
A: 1) `EXPLAIN (ANALYZE, BUFFERS)` — compare plan to when it was fast. 2) Check `n_distinct` in `pg_stats` — did data distribution change (e.g., one customer now has 90% of orders, ruining cardinality estimates)? 3) Run `ANALYZE` on affected tables. 4) Check if `Seq Scan` replaced `Index Scan` — planner switched because table grew and old index selectivity estimate became inaccurate. 5) Check `pg_stat_statements` for the query's historical stats.

---

## 2. Advanced Indexing

### 📖 Definition
Beyond basic B-tree indexes, PostgreSQL supports partial indexes (index a subset of rows), expression indexes (index computed values), covering indexes (include non-key columns), and composite indexes — each targeting specific query patterns.

### 💡 Why it exists
A single B-tree index on one column handles basic lookups. Real production queries have multiple filter columns, computed predicates, and need to avoid heap fetches entirely — requiring specialized index types.

### 🌍 Real-world analogy
A partial index is a VIP-only index — "only index rows where status='active'" — keeping the index small and fast, ignoring the 99% inactive rows you never query.

### 🔍 Deep explanation
**Index types:**
| Type | Use case |
|------|----------|
| `B-tree` | Default; equality, range, ORDER BY, LIKE 'prefix%' |
| `Hash` | Equality only; slightly faster than B-tree for exact match |
| `GIN` | Multi-valued types: arrays, JSONB, full-text, trgm |
| `GiST` | Geometric types, range types, full-text |
| `BRIN` | Block Range Index; very large tables with physical ordering (time-series) |
| `SP-GiST` | Partitioned search trees; IP ranges, phone trees |

**Composite index column order:** Put equality columns first, range columns last. `(status, placed_at)` serves `WHERE status = 'pending' AND placed_at > $1` but `(placed_at, status)` doesn't serve the range+filter combination as well.

**Index selectivity:** High selectivity = few rows per value = index is useful. Low selectivity (boolean, status with 2 values) = index ignored by planner unless used with partial index.

### 💻 Complete working code
```sql
-- Composite index — equality first, range second
CREATE INDEX idx_orders_status_placed_at
    ON orders (status, placed_at DESC);

-- Query that uses this index perfectly
SELECT * FROM orders
WHERE status = 'pending'
  AND placed_at > NOW() - INTERVAL '24 hours'
ORDER BY placed_at DESC;

-- Partial index — only index active records (90% savings if 90% are deleted)
CREATE INDEX idx_orders_pending
    ON orders (placed_at DESC, customer_id)
    WHERE status = 'pending';

-- Must match WHERE clause exactly
SELECT * FROM orders WHERE status = 'pending' AND customer_id = $1;

-- Expression index — case-insensitive email lookup
CREATE INDEX idx_customers_email_lower
    ON customers (LOWER(email));

SELECT * FROM customers WHERE LOWER(email) = LOWER($1);

-- Covering index (INCLUDE) — avoid heap fetch
CREATE INDEX idx_orders_customer_covering
    ON orders (customer_id, placed_at DESC)
    INCLUDE (status, total_cents);

-- This query is served entirely from the index (Index Only Scan)
SELECT customer_id, placed_at, status, total_cents
FROM orders
WHERE customer_id = $1
ORDER BY placed_at DESC
LIMIT 10;

-- GIN index for JSONB
ALTER TABLE products ADD COLUMN metadata JSONB;
CREATE INDEX idx_products_metadata ON products USING GIN (metadata);

SELECT * FROM products WHERE metadata @> '{"color": "red"}';
SELECT * FROM products WHERE metadata ? 'warranty';
SELECT * FROM products WHERE metadata->>'brand' = 'Apple';

-- Full-text search with GIN
ALTER TABLE products ADD COLUMN search_vector TSVECTOR;

UPDATE products
SET search_vector = TO_TSVECTOR('english', name || ' ' || COALESCE(description, ''));

CREATE INDEX idx_products_fts ON products USING GIN (search_vector);

SELECT name, TS_RANK(search_vector, query) AS rank
FROM products, TO_TSQUERY('english', 'widget & pro') query
WHERE search_vector @@ query
ORDER BY rank DESC;

-- Auto-update search vector with trigger
CREATE OR REPLACE FUNCTION update_product_search_vector()
RETURNS TRIGGER AS $$
BEGIN
    NEW.search_vector = TO_TSVECTOR('english',
        NEW.name || ' ' || COALESCE(NEW.description, ''));
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER products_search_vector_update
    BEFORE INSERT OR UPDATE ON products
    FOR EACH ROW EXECUTE FUNCTION update_product_search_vector();

-- BRIN index for time-series (very large tables, physically ordered)
CREATE INDEX idx_events_created_brin
    ON events USING BRIN (created_at)
    WITH (pages_per_range = 128);

-- Concurrent index build — no table lock
CREATE INDEX CONCURRENTLY idx_orders_customer_id
    ON orders (customer_id);

-- Check index usage statistics
SELECT
    indexrelname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
WHERE relname = 'orders'
ORDER BY idx_scan DESC;

-- Find unused indexes (candidates for removal)
SELECT indexrelname, idx_scan
FROM pg_stat_user_indexes
WHERE relname = 'orders' AND idx_scan = 0;
```

### ⚠️ Common mistakes
- **Index on low-cardinality column** — `CREATE INDEX ON orders(status)` with 3 status values — planner ignores it; use partial index
- **Forgot `CONCURRENTLY`** — `CREATE INDEX` takes `ACCESS SHARE` lock that blocks writes; always use `CONCURRENTLY` in production
- **Composite index wrong order** — `(placed_at, status)` can't efficiently serve `WHERE status = $1 AND placed_at > $2`
- **Too many indexes** — each index slows INSERT/UPDATE/DELETE by 10-30%; audit unused indexes monthly

### 🎯 Best practices
- Build indexes based on actual query patterns from `pg_stat_statements`
- Use `INCLUDE` columns (covering index) for the most critical read paths
- Partial indexes for hot subsets (active records, recent events)
- Rebuild bloated indexes: `REINDEX INDEX CONCURRENTLY idx_name`
- Monitor index bloat: `pgstattuple` extension or `pg_bloat_check`

### ❓ Interview Q&A
**Q: When does the planner ignore an index?**
A: 1) Table is small — sequential scan is faster. 2) Low selectivity — status with 2 values means 50% of rows match; planner prefers seq scan + filter. 3) Function applied to indexed column — `WHERE LOWER(email) = $1` ignores index on `email`; needs expression index on `LOWER(email)`. 4) Implicit type cast — `WHERE id = '123'` when `id` is INTEGER causes cast that prevents index use. 5) Stale statistics — run `ANALYZE`.

---

## 3. Stored Procedures & Functions

### 📖 Definition
PostgreSQL functions execute logic inside the database server: data transformation, validation, computed columns, triggers, and batch operations — running close to the data without network round-trips.

### 💡 Why it exists
Complex multi-step operations that would require multiple queries and application-level processing can be done in one server-side call, eliminating N round-trips and keeping business rules in the data layer.

### 🌍 Real-world analogy
A database function is like a smart warehouse worker. Instead of calling the warehouse 5 times to "get box", "open box", "count items", "update ledger", "send receipt" — you call once: "process return for order #123" and it handles everything internally.

### 🔍 Deep explanation
**PostgreSQL function types:**
- `FUNCTION` — returns a value, can be used in SELECT; cannot call COMMIT/ROLLBACK
- `PROCEDURE` — called with CALL; can manage transactions (PostgreSQL 11+)
- `TRIGGER FUNCTION` — called by trigger events (BEFORE/AFTER INSERT/UPDATE/DELETE)
- `AGGREGATE FUNCTION` — custom aggregation logic

**Languages:** `plpgsql` (default), `sql` (inline SQL), `plpython3u`, `plv8` (JavaScript).

**Volatility:**
- `VOLATILE` (default) — can modify DB; called once per row
- `STABLE` — read-only; same inputs same result within a transaction (safe for index)
- `IMMUTABLE` — same inputs always same result (safe for expression index)

### 💻 Complete working code
```sql
-- SQL function (simple, inlinable)
CREATE OR REPLACE FUNCTION cents_to_dollars(cents INTEGER)
RETURNS NUMERIC AS $$
    SELECT ROUND(cents / 100.0, 2);
$$ LANGUAGE sql IMMUTABLE;

-- Usage
SELECT cents_to_dollars(total_cents) AS total FROM orders;

-- PL/pgSQL function with error handling
CREATE OR REPLACE FUNCTION place_order(
    p_customer_id   UUID,
    p_items         JSONB  -- [{"product_id": "...", "quantity": 2}]
)
RETURNS UUID AS $$
DECLARE
    v_order_id      UUID;
    v_total_cents   INTEGER := 0;
    v_item          JSONB;
    v_product       products%ROWTYPE;
    v_item_total    INTEGER;
BEGIN
    -- Validate customer exists
    PERFORM 1 FROM customers WHERE id = p_customer_id;
    IF NOT FOUND THEN
        RAISE EXCEPTION 'Customer % not found', p_customer_id
            USING ERRCODE = 'P0001';
    END IF;

    -- Create order
    INSERT INTO orders (customer_id, status, total_cents)
    VALUES (p_customer_id, 'pending', 0)
    RETURNING id INTO v_order_id;

    -- Process each item
    FOR v_item IN SELECT * FROM JSONB_ARRAY_ELEMENTS(p_items)
    LOOP
        -- Lock and fetch product
        SELECT * INTO v_product
        FROM products
        WHERE id = (v_item->>'product_id')::UUID
        FOR UPDATE;  -- pessimistic lock for inventory

        IF NOT FOUND THEN
            RAISE EXCEPTION 'Product % not found', v_item->>'product_id';
        END IF;

        IF v_product.stock_quantity < (v_item->>'quantity')::INTEGER THEN
            RAISE EXCEPTION 'Insufficient stock for product %: % requested, % available',
                v_product.sku,
                (v_item->>'quantity')::INTEGER,
                v_product.stock_quantity
            USING ERRCODE = 'P0002';
        END IF;

        v_item_total := v_product.price_cents * (v_item->>'quantity')::INTEGER;
        v_total_cents := v_total_cents + v_item_total;

        -- Insert order item
        INSERT INTO order_items (order_id, product_id, quantity, unit_price_cents)
        VALUES (
            v_order_id,
            v_product.id,
            (v_item->>'quantity')::INTEGER,
            v_product.price_cents
        );

        -- Decrement stock
        UPDATE products
        SET stock_quantity = stock_quantity - (v_item->>'quantity')::INTEGER
        WHERE id = v_product.id;
    END LOOP;

    -- Update order total
    UPDATE orders SET total_cents = v_total_cents WHERE id = v_order_id;

    RETURN v_order_id;
END;
$$ LANGUAGE plpgsql;

-- Call
SELECT place_order(
    'a1b2c3d4-...',
    '[{"product_id": "e5f6...","quantity": 2}]'::JSONB
);

-- Trigger function — auto-update search vector and audit
CREATE TABLE order_audit_log (
    id          BIGSERIAL PRIMARY KEY,
    order_id    UUID NOT NULL,
    old_status  order_status,
    new_status  order_status,
    changed_by  TEXT,
    changed_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE OR REPLACE FUNCTION audit_order_status_change()
RETURNS TRIGGER AS $$
BEGIN
    IF OLD.status IS DISTINCT FROM NEW.status THEN
        INSERT INTO order_audit_log (order_id, old_status, new_status, changed_by)
        VALUES (NEW.id, OLD.status, NEW.status, current_user);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER orders_status_audit
    AFTER UPDATE OF status ON orders
    FOR EACH ROW EXECUTE FUNCTION audit_order_status_change();

-- Table-returning function (for parameterized views)
CREATE OR REPLACE FUNCTION customer_orders(
    p_customer_id   UUID,
    p_from          TIMESTAMPTZ DEFAULT NOW() - INTERVAL '90 days',
    p_status        order_status DEFAULT NULL
)
RETURNS TABLE (
    order_id    UUID,
    status      order_status,
    total       NUMERIC,
    placed_at   TIMESTAMPTZ,
    item_count  BIGINT
) AS $$
    SELECT
        o.id,
        o.status,
        ROUND(o.total_cents / 100.0, 2),
        o.placed_at,
        COUNT(oi.id)
    FROM orders o
    LEFT JOIN order_items oi ON oi.order_id = o.id
    WHERE o.customer_id = p_customer_id
      AND o.placed_at >= p_from
      AND (p_status IS NULL OR o.status = p_status)
    GROUP BY o.id
    ORDER BY o.placed_at DESC;
$$ LANGUAGE sql STABLE;

-- Usage
SELECT * FROM customer_orders('a1b2...', status => 'delivered');
```

### ⚠️ Common mistakes
- **Business logic that belongs in application** — stored procedures couple logic to DB, making it hard to test, version, and deploy
- **No error handling** — exceptions bubble up as cryptic PostgreSQL errors; catch with `EXCEPTION WHEN` block
- **Overusing FOR LOOP** — set-based SQL is always faster than procedural row-by-row processing
- **Mutable functions used in indexes** — using `VOLATILE` function in expression index causes index to be ignored

### 🎯 Best practices
- Use functions for data-intensive operations (aggregation, ETL) that benefit from data locality
- Keep application business logic in the application; use DB functions for data integrity
- Always declare volatility (`STABLE`, `IMMUTABLE`) explicitly for query optimizer
- Use `RAISE EXCEPTION` with custom `ERRCODE` for structured error handling in callers

### ❓ Interview Q&A
**Q: Should business logic live in stored procedures or the application?**
A: Application layer is generally preferred for business logic: it's testable with unit tests, deployable independently, language-agnostic, debuggable, and not tied to a specific DB vendor. Stored procedures are valuable for: atomicity of multi-step data operations (where round-trips would be a problem), data integrity triggers, ETL transformations, and operations that are computationally intensive on large datasets where data locality matters.

---

## 4. Partitioning

### 📖 Definition
Table partitioning divides a large table into smaller physical pieces (partitions) based on a partition key. Queries against the partition key only access relevant partitions (partition pruning), dramatically reducing scan cost.

### 💡 Why it exists
A 500GB orders table with 3 years of data but queries only ever touch the last 30 days — without partitioning, every query scans or indexes all 500GB. With monthly partitions, queries touch only 1-2 partitions.

### 🌍 Real-world analogy
Partitioning is like filing documents in monthly folders. When you need March's invoices, you open only the March folder — not the entire filing cabinet.

### 🔍 Deep explanation
**Partition strategies (PostgreSQL 10+):**
- `RANGE` — by date range, numeric range (most common for time-series)
- `LIST` — by discrete values (region: 'US', 'EU', 'APAC')
- `HASH` — by hash of partition key (even distribution when no natural range)

**Partition pruning** — planner eliminates partitions that can't contain matching rows based on `WHERE` clause. Requires static or parameterized partition key predicates.

**Local vs global indexes** — indexes are per-partition in PostgreSQL (local). No global indexes across all partitions (unlike Oracle). Unique constraints must include partition key.

### 💻 Complete working code
```sql
-- Range partitioned orders by month
CREATE TABLE orders_partitioned (
    id              UUID            DEFAULT gen_random_uuid(),
    customer_id     UUID            NOT NULL,
    status          order_status    NOT NULL DEFAULT 'pending',
    total_cents     INTEGER         NOT NULL,
    placed_at       TIMESTAMPTZ     NOT NULL DEFAULT NOW()
) PARTITION BY RANGE (placed_at);

-- Create monthly partitions
CREATE TABLE orders_2024_01 PARTITION OF orders_partitioned
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE orders_2024_02 PARTITION OF orders_partitioned
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');

-- Default partition for out-of-range data
CREATE TABLE orders_default PARTITION OF orders_partitioned DEFAULT;

-- Automate partition creation with a procedure
CREATE OR REPLACE PROCEDURE create_monthly_partition(p_year INT, p_month INT)
AS $$
DECLARE
    v_partition_name TEXT;
    v_start DATE;
    v_end DATE;
BEGIN
    v_partition_name := FORMAT('orders_%s_%s', p_year, LPAD(p_month::TEXT, 2, '0'));
    v_start := MAKE_DATE(p_year, p_month, 1);
    v_end := v_start + INTERVAL '1 month';

    EXECUTE FORMAT(
        'CREATE TABLE IF NOT EXISTS %I PARTITION OF orders_partitioned
         FOR VALUES FROM (%L) TO (%L)',
        v_partition_name, v_start, v_end
    );

    -- Create local index on each partition
    EXECUTE FORMAT(
        'CREATE INDEX IF NOT EXISTS %I ON %I (customer_id, placed_at DESC)',
        v_partition_name || '_customer_idx',
        v_partition_name
    );
END;
$$ LANGUAGE plpgsql;

CALL create_monthly_partition(2024, 3);

-- Verify partition pruning
EXPLAIN SELECT * FROM orders_partitioned
WHERE placed_at >= '2024-01-01' AND placed_at < '2024-02-01';
-- Should show: Append → Seq Scan on orders_2024_01 (only!)

-- List partitioning by region
CREATE TABLE customers_partitioned (
    id      UUID    PRIMARY KEY DEFAULT gen_random_uuid(),
    email   TEXT    NOT NULL,
    region  TEXT    NOT NULL
) PARTITION BY LIST (region);

CREATE TABLE customers_us  PARTITION OF customers_partitioned FOR VALUES IN ('US');
CREATE TABLE customers_eu  PARTITION OF customers_partitioned FOR VALUES IN ('EU', 'UK');
CREATE TABLE customers_apac PARTITION OF customers_partitioned FOR VALUES IN ('APAC', 'AU');

-- Hash partitioning for even distribution
CREATE TABLE events_partitioned (
    id          BIGSERIAL,
    user_id     UUID NOT NULL,
    event_type  TEXT NOT NULL,
    occurred_at TIMESTAMPTZ NOT NULL
) PARTITION BY HASH (user_id);

CREATE TABLE events_p0 PARTITION OF events_partitioned FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE events_p1 PARTITION OF events_partitioned FOR VALUES WITH (MODULUS 4, REMAINDER 1);
CREATE TABLE events_p2 PARTITION OF events_partitioned FOR VALUES WITH (MODULUS 4, REMAINDER 2);
CREATE TABLE events_p3 PARTITION OF events_partitioned FOR VALUES WITH (MODULUS 4, REMAINDER 3);

-- Partition maintenance — detach old partition for archival
ALTER TABLE orders_partitioned DETACH PARTITION orders_2022_01;
-- Detached table still exists, can be archived to cold storage
-- COPY orders_2022_01 TO '/archive/orders_2022_01.csv';
-- DROP TABLE orders_2022_01;

-- pg_partman — automated partition management extension
CREATE EXTENSION IF NOT EXISTS pg_partman;

SELECT partman.create_parent(
    p_parent_table  => 'public.orders_partitioned',
    p_control       => 'placed_at',
    p_type          => 'native',
    p_interval      => 'monthly',
    p_premake       => 3  -- pre-create 3 future partitions
);
```

### ⚠️ Common mistakes
- **Partition key not in WHERE clause** — query scans all partitions (no pruning); defeats the purpose
- **Too many partitions** — each partition has overhead; > 1000 partitions causes planning overhead
- **Unique constraint without partition key** — impossible in PostgreSQL declarative partitioning; must include partition key in UNIQUE
- **Not pruning on function result** — `WHERE DATE_TRUNC('month', placed_at) = $1` defeats pruning; use range condition

### 🎯 Best practices
- Use `pg_partman` extension for automated partition creation and maintenance
- Set `enable_partition_pruning = on` (default) and verify with EXPLAIN
- Keep partition count between 12-100 for manageable planning overhead
- Align partition boundaries with retention policy — drop old partitions instead of DELETE
- Always create local indexes on each partition after creation

### ❓ Interview Q&A
**Q: How does partition pruning work and when does it fail?**
A: The query planner reads the partition constraint (e.g., `placed_at >= '2024-01-01' AND placed_at < '2024-02-01'`) and uses constraint exclusion to eliminate partitions whose ranges don't overlap the query's WHERE clause. It fails when: the partition key is wrapped in a function (`DATE_TRUNC()`), the condition uses a non-partition column, or the partition key uses a cast that prevents matching.

---

## 5. Materialized Views

### 📖 Definition
A materialized view is a database object that stores the result of a query physically on disk. Unlike regular views (which re-execute the query each time), materialized views serve pre-computed results and must be explicitly refreshed.

### 💡 Why it exists
Complex aggregation queries (revenue by region by week by product) that take 30 seconds can be pre-computed and stored. Dashboards and reports query the materialized view in milliseconds.

### 🌍 Real-world analogy
A materialized view is a printed report. The regular view re-runs the spreadsheet formulas every time you look. The materialized view prints it out once — instant to read, but you must explicitly reprint when data changes.

### 💻 Complete working code
```sql
-- Materialized view — daily revenue summary
CREATE MATERIALIZED VIEW daily_revenue_mv AS
SELECT
    DATE_TRUNC('day', placed_at)    AS day,
    status,
    COUNT(*)                        AS order_count,
    SUM(total_cents)                AS total_revenue_cents,
    AVG(total_cents)                AS avg_order_cents,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY total_cents) AS median_order_cents
FROM orders
WHERE placed_at >= '2020-01-01'
GROUP BY DATE_TRUNC('day', placed_at), status
WITH DATA;  -- populate immediately

-- Index on materialized view
CREATE INDEX idx_daily_revenue_mv_day ON daily_revenue_mv (day DESC);
CREATE INDEX idx_daily_revenue_mv_status ON daily_revenue_mv (status);

-- Query — fast, no aggregation at runtime
SELECT day, SUM(total_revenue_cents) / 100.0 AS revenue
FROM daily_revenue_mv
WHERE status = 'delivered'
  AND day >= NOW() - INTERVAL '30 days'
GROUP BY day
ORDER BY day;

-- Refresh strategies

-- Full refresh (blocks reads during refresh in PG < 9.4)
REFRESH MATERIALIZED VIEW daily_revenue_mv;

-- Concurrent refresh (PostgreSQL 9.4+) — reads continue during refresh
-- Requires unique index
CREATE UNIQUE INDEX idx_daily_revenue_mv_unique
    ON daily_revenue_mv (day, status);

REFRESH MATERIALIZED VIEW CONCURRENTLY daily_revenue_mv;

-- Schedule refresh with pg_cron
CREATE EXTENSION IF NOT EXISTS pg_cron;

SELECT cron.schedule(
    'refresh-daily-revenue',
    '5 0 * * *',  -- 00:05 daily
    'REFRESH MATERIALIZED VIEW CONCURRENTLY daily_revenue_mv'
);

-- Incremental refresh workaround (PostgreSQL doesn't support natively)
-- Pattern: maintain a "last_refreshed" timestamp and merge new data
CREATE TABLE daily_revenue_base AS SELECT * FROM daily_revenue_mv WHERE 1=0;

CREATE OR REPLACE PROCEDURE refresh_incremental_revenue()
AS $$
BEGIN
    -- Insert/update only recent days
    INSERT INTO daily_revenue_base
    SELECT
        DATE_TRUNC('day', placed_at)    AS day,
        status,
        COUNT(*),
        SUM(total_cents),
        AVG(total_cents),
        PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY total_cents)
    FROM orders
    WHERE placed_at >= NOW() - INTERVAL '2 days'  -- recompute last 2 days
    GROUP BY 1, 2
    ON CONFLICT (day, status) DO UPDATE
        SET order_count = EXCLUDED.order_count,
            total_revenue_cents = EXCLUDED.total_revenue_cents,
            avg_order_cents = EXCLUDED.avg_order_cents,
            median_order_cents = EXCLUDED.median_order_cents;
END;
$$ LANGUAGE plpgsql;
```

### ⚠️ Common mistakes
- **No refresh schedule** — stale data served indefinitely; set up pg_cron or application-level refresh
- **Refresh without CONCURRENTLY** — blocks all reads during refresh on large views
- **Using for real-time data** — materialized views are for near-real-time (hourly/daily) aggregations, not live data

### 🎯 Best practices
- Always create a unique index before using `REFRESH CONCURRENTLY`
- Use materialized views for reporting queries that take > 1s and tolerate minutes of staleness
- Monitor view staleness with `pg_stat_user_tables` `last_analyze` on the mat view
- For complex dashboards, chain materialized views (daily → monthly → yearly)

### ❓ Interview Q&A
**Q: When would you choose a materialized view over an application-level cache (Redis)?**
A: Materialized views are better when: queries are SQL-based and joins are complex, data is queried by multiple services (cache invalidation is hard), you need to run further SQL aggregations on top of the pre-computed data, or the data size is too large for Redis. Redis cache is better when: the data is accessed from many application instances simultaneously, you need sub-millisecond latency, or the data is non-relational.
