# Database Indexing

---

## 1. B-Tree Index Internals

### 📖 Definition
A B-tree (Balanced Tree) index is a self-balancing tree data structure that maintains sorted key-value pairs, enabling O(log n) lookups, range scans, and ordered retrieval — the default index type in PostgreSQL, MySQL, Oracle, and SQL Server.

### 💡 Why it exists
Without an index, finding a row requires scanning every row in the table (O(n)). A B-tree index on a 100M-row table reduces lookups to ~27 comparisons (log₂(100M) ≈ 27).

### 🌍 Real-world analogy
A B-tree index is a book's index: alphabetically sorted entries with page numbers. Instead of reading every page to find "PostgreSQL", you binary-search the index to find it in seconds.

### 🔍 Deep explanation
**B-tree structure:**
```
Root Node: [500]
├── Left Subtree: all keys < 500
│   ├── [100, 250]
│   │   ├── Leaf: [50, 75, 90]  → heap pointers
│   │   ├── Leaf: [110, 180, 230] → heap pointers
│   │   └── Leaf: [260, 310, 490] → heap pointers
│   └── ...
└── Right Subtree: all keys >= 500
    └── ...
```

**Properties:**
- All leaf nodes at same depth (balanced)
- Leaf nodes linked as doubly-linked list → efficient range scans
- Each node holds multiple keys (fill factor ~70% default — leaves room for updates)
- Height ~3-4 for most production tables (millions of rows)

**PostgreSQL B-tree specifics:**
- Each page is 8KB by default
- Internal nodes: ~340 keys per page (for 8-byte keys + 6-byte pointer = 14 bytes)
- Leaf nodes: hold `(key, ItemPointer)` pairs — ItemPointer = (block, offset) pointing to heap row
- VACUUM removes dead index entries and updates visibility information
- Index bloat: frequent UPDATE/DELETE without VACUUM causes pages with many dead entries

**Index scan vs sequential scan trade-off:**
- Index scan: ~8ms random I/O per page fetch (HDD) vs ~0.1ms (SSD NVMe)
- Sequential scan: reads pages in order, can use OS readahead
- PostgreSQL planner switches to seq scan when > ~5-10% of rows match (configurable via `random_page_cost`)

### ❌ Bad code
```sql
-- No index on foreign key — JOIN is O(n) per outer row
CREATE TABLE order_items (
    order_id UUID NOT NULL REFERENCES orders(id)
    -- No index on order_id!
);

-- Comparing different types — implicit cast prevents index use
CREATE INDEX idx_users_age ON users(age);  -- INTEGER
SELECT * FROM users WHERE age = '25';     -- '25' is TEXT → cast breaks index

-- Function on indexed column
SELECT * FROM orders WHERE EXTRACT(YEAR FROM placed_at) = 2024;
-- idx_orders_placed_at NOT used — wrap in range instead
```

### ✅ Good code
```sql
-- Index all foreign keys
CREATE INDEX idx_order_items_order_id ON order_items (order_id);

-- Match types exactly
SELECT * FROM users WHERE age = 25;  -- INTEGER literal

-- Range instead of function
SELECT * FROM orders
WHERE placed_at >= '2024-01-01' AND placed_at < '2025-01-01';
```

### 💻 Complete working code

**Index internals inspection**
```sql
-- Index size and bloat
SELECT
    indexname,
    pg_size_pretty(pg_relation_size(indexname::regclass)) AS index_size,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
WHERE relname = 'orders'
ORDER BY pg_relation_size(indexname::regclass) DESC;

-- B-tree structure inspection (pageinspect extension)
CREATE EXTENSION IF NOT EXISTS pageinspect;

-- View root page stats
SELECT * FROM bt_metap('idx_orders_placed_at');
/*
magic  | version | root | level | fastroot | fastlevel
-------+---------+------+-------+----------+----------
340322 |       4 |  412 |     3 |      412 |        3
*/
-- level=3 means tree is 4 levels deep (0-indexed)

-- View an internal page
SELECT * FROM bt_page_stats('idx_orders_placed_at', 412);

-- Index fill factor — reduce for write-heavy tables
CREATE INDEX idx_orders_status ON orders (status)
    WITH (fillfactor = 70);  -- 30% free space for updates without page splits

-- Rebuild index to remove bloat
REINDEX INDEX CONCURRENTLY idx_orders_placed_at;

-- Check for bloat using pgstattuple
CREATE EXTENSION IF NOT EXISTS pgstattuple;
SELECT * FROM pgstatindex('idx_orders_placed_at');
/*
version            | 4
tree_level         | 3
index_size         | 1073741824  -- 1GB
root_block_no      | 412
internal_pages     | 1253
leaf_pages         | 129000
empty_pages        | 42
deleted_pages      | 3821  -- dead pages -- reindex if high
avg_leaf_density   | 67.45 -- below 70% = bloat
*/
```

**random_page_cost tuning**
```sql
-- Default: 4.0 (spinning disk assumptions)
-- For SSD: set to 1.1–2.0
-- For NVMe in-memory: set to 1.0

ALTER SYSTEM SET random_page_cost = 1.5;
SELECT pg_reload_conf();

-- Per-session override
SET random_page_cost = 1.1;
EXPLAIN SELECT * FROM orders WHERE customer_id = $1;
-- Compare: does planner choose Index Scan or Seq Scan?
```

### ⚠️ Common mistakes
- **Index on foreign key missing** — `DELETE FROM customers` forces full scan of `orders` to find referencing rows; add index on `order_items.order_id`
- **Ignoring index bloat** — dead entries accumulate from UPDATE/DELETE; monitor `pgstatindex` and `REINDEX CONCURRENTLY` when `avg_leaf_density` < 50%
- **Not setting fillfactor on write-heavy tables** — HOT (Heap Only Tuple) updates require free space on the same page; `fillfactor = 70` enables HOT updates and avoids index bloat

### 🎯 Best practices
- Always index foreign key columns (prevents sequential scan during FK constraint checks)
- Set `fillfactor = 70-80` on tables with frequent in-place updates
- Monitor index bloat monthly with `pgstatindex`; rebuild when avg_leaf_density < 50%
- Set `random_page_cost = 1.5` on SSDs so planner correctly prefers index scans

### ❓ Interview Q&A
**Q: Why is a B-tree called "balanced" and why does that matter?**
A: Balanced means all leaf nodes are at the same depth. The tree automatically rebalances when insertions cause a node to overflow (page split) or underflow. This guarantees O(log n) worst-case for all operations regardless of insertion order — unlike a naive binary search tree which degenerates to O(n) for sorted insertions.

---

## 2. Index Strategies for Common Query Patterns

### 📖 Definition
Different query patterns require different index configurations — equality, range, multi-column, partial, covering — understanding which to apply for each pattern is the core skill of database performance engineering.

### 💡 Why it exists
A single B-tree index handles basic lookups. Production applications have dozens of query patterns, each needing a tailored index strategy to avoid full scans.

### 🌍 Real-world analogy
A library with only author-alphabetical ordering is useless if you want books by year. You need different "indexes" for different search patterns — one by author, one by title, one by subject. Same with database queries.

### 🔍 Deep explanation
**Index selectivity** = 1 / (distinct values / total rows).
- `email` on 1M rows with 1M distinct values: selectivity = 1/1M — highly selective, index is ideal
- `status` with 3 distinct values on 1M rows: selectivity = 1/3 — low selectivity, planner prefers seq scan
- Solution for low-selectivity: partial index on the rare value (`WHERE status = 'cancelled'`)

**Index-only scan** — query satisfied entirely from index without heap access. Requires:
1. All SELECT columns in index (key + INCLUDE)
2. All rows visible to the query (visibility map; requires VACUUM)

### 💻 Complete working code

**Pattern: equality + equality (most selective first)**
```sql
-- Query pattern
SELECT * FROM orders WHERE customer_id = $1 AND status = 'pending';

-- Index: higher selectivity (customer_id) first
CREATE INDEX idx_orders_customer_status
    ON orders (customer_id, status)
    WHERE status IN ('pending', 'confirmed');  -- partial for hot statuses
```

**Pattern: equality + range + ORDER BY (avoid sort)**
```sql
-- Query pattern
SELECT * FROM orders
WHERE customer_id = $1
  AND placed_at > NOW() - INTERVAL '30 days'
ORDER BY placed_at DESC
LIMIT 10;

-- Index: equality first, range/order column second with same direction
CREATE INDEX idx_orders_customer_placed
    ON orders (customer_id, placed_at DESC);
-- Planner can use this for both WHERE and ORDER BY — no Sort node
```

**Pattern: covering index (avoid heap fetch)**
```sql
-- Query pattern — API endpoint: list orders for customer
SELECT id, status, total_cents, placed_at
FROM orders
WHERE customer_id = $1
ORDER BY placed_at DESC
LIMIT 20;

-- Covering index: key columns (customer_id, placed_at) + INCLUDE rest
CREATE INDEX idx_orders_customer_covering
    ON orders (customer_id, placed_at DESC)
    INCLUDE (id, status, total_cents);

-- EXPLAIN shows: Index Only Scan — zero heap accesses
```

**Pattern: low-cardinality column (partial index)**
```sql
-- Query pattern — process pending orders
SELECT * FROM orders WHERE status = 'pending' ORDER BY placed_at;

-- Problem: status has 5 values; index on status alone has poor selectivity
-- Solution: partial index — only index the 2% of rows that are 'pending'
CREATE INDEX idx_orders_pending
    ON orders (placed_at)
    WHERE status = 'pending';

-- 98% smaller, perfectly selective for this query
```

**Pattern: OR queries**
```sql
-- Query pattern
SELECT * FROM orders WHERE customer_id = $1 OR placed_by_agent = $2;

-- Solution: two separate indexes + UNION ALL
-- OR on two different columns cannot use a single index efficiently
CREATE INDEX idx_orders_customer ON orders (customer_id);
CREATE INDEX idx_orders_agent ON orders (placed_by_agent);

-- Rewrite query
(SELECT * FROM orders WHERE customer_id = $1)
UNION ALL
(SELECT * FROM orders WHERE placed_by_agent = $2 AND customer_id != $1);
-- Planner uses bitmap index scan OR combine with BitmapOr node
```

**Pattern: LIKE prefix search**
```sql
-- B-tree handles LIKE 'prefix%' but NOT '%suffix' or '%contains%'
CREATE INDEX idx_products_name ON products (name text_pattern_ops);
-- text_pattern_ops needed for LIKE in non-default locale

SELECT * FROM products WHERE name LIKE 'Widget%';

-- For suffix/contains: pg_trgm + GIN
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_products_name_trgm ON products USING GIN (name gin_trgm_ops);

SELECT * FROM products WHERE name LIKE '%widget%';
SELECT * FROM products WHERE name ILIKE '%Widget%';  -- case-insensitive
```

**Pattern: JSON field queries**
```sql
ALTER TABLE products ADD COLUMN attributes JSONB;

-- GIN index for containment (@>) and key existence (?)
CREATE INDEX idx_products_attributes ON products USING GIN (attributes);

-- Containment
SELECT * FROM products WHERE attributes @> '{"color": "red"}';

-- Key existence
SELECT * FROM products WHERE attributes ? 'warranty';

-- For specific path queries, expression index is faster
CREATE INDEX idx_products_brand
    ON products ((attributes->>'brand'));

SELECT * FROM products WHERE attributes->>'brand' = 'Apple';
```

**Pattern: timestamp range with partition pruning**
```sql
-- For partitioned table: predicate must be a constant or parameter, not a function
-- WRONG — prevents pruning:
SELECT * FROM events WHERE DATE_TRUNC('day', occurred_at) = '2024-01-15';

-- RIGHT — enables pruning:
SELECT * FROM events
WHERE occurred_at >= '2024-01-15'
  AND occurred_at < '2024-01-16';
```

### ⚠️ Common mistakes
- **Multi-column index wrong order** — `(placed_at, customer_id)` can't efficiently serve `WHERE customer_id = $1 AND placed_at > $2`; equality column must come first
- **Missing INCLUDE for covering** — adding too many key columns to avoid heap fetch is wrong; use `INCLUDE` for non-filter columns (they're not searchable but are stored in leaf)
- **Not using partial index for hot subsets** — 2% of rows are 'pending' but the index covers all rows; 50x smaller partial index is far more efficient

### 🎯 Best practices
- Follow the "ESR rule": Equality columns first, then Sort columns, then Range columns
- Use `INCLUDE` for covering indexes instead of adding non-selective columns to key
- Monitor index hit rate: `idx_scan / (idx_scan + seq_scan)` from `pg_stat_user_tables`
- Regularly audit `pg_stat_user_indexes` for unused indexes (idx_scan = 0) and remove them

### ❓ Interview Q&A
**Q: What is the ESR rule for composite indexes?**
A: ESR = Equality, Sort, Range. Put equality-predicate columns first (highest discrimination, most selective), sort columns next (ORDER BY matches index order — avoids sort step), and range columns last. Example: `WHERE status = 'pending' ORDER BY placed_at DESC` → index `(status, placed_at DESC)`. Switching order loses either the equality efficiency or requires a sort step.

---

## 3. Index Maintenance

### 📖 Definition
Index maintenance is the ongoing process of monitoring, maintaining, and optimizing database indexes — removing unused ones, rebuilding bloated ones, and ensuring autovacuum keeps statistics current.

### 💡 Why it exists
Indexes degrade over time: dead tuples cause bloat, statistics become stale, query patterns change making some indexes redundant while new ones are needed. Without maintenance, query performance drifts silently.

### 💻 Complete working code

**Comprehensive index health dashboard**
```sql
-- Index usage and size report
SELECT
    schemaname,
    tablename,
    indexname,
    idx_scan                                                AS scans,
    pg_size_pretty(pg_relation_size(indexrelid::regclass)) AS index_size,
    CASE WHEN idx_scan = 0 THEN 'UNUSED'
         WHEN idx_scan < 100 THEN 'RARELY USED'
         ELSE 'ACTIVE' END                                  AS status
FROM pg_stat_user_indexes
WHERE schemaname = 'public'
ORDER BY pg_relation_size(indexrelid::regclass) DESC;

-- Tables with high seq_scan rate (candidates for new indexes)
SELECT
    relname         AS table_name,
    seq_scan,
    idx_scan,
    n_live_tup      AS live_rows,
    ROUND(100.0 * seq_scan / NULLIF(seq_scan + idx_scan, 0), 2) AS seq_scan_pct
FROM pg_stat_user_tables
WHERE seq_scan > 100
ORDER BY seq_scan DESC;

-- Duplicate/redundant indexes
SELECT
    a.indexname AS index_a,
    b.indexname AS index_b,
    a.tablename
FROM pg_indexes a
JOIN pg_indexes b ON a.tablename = b.tablename
    AND a.indexname < b.indexname
    AND (a.indexdef LIKE '%' || b.indexname || '%'
         OR a.indexdef = b.indexdef);

-- Index bloat estimate
SELECT
    schemaname,
    tablename,
    indexname,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size,
    ROUND(100 - avg_leaf_density, 2)              AS bloat_pct
FROM pg_stat_user_indexes
JOIN (
    SELECT indexname AS iname, avg_leaf_density
    FROM pgstatindex('idx_orders_placed_at')
    -- Run for each index, or use pg_bloat_check extension
) bloat ON bloat.iname = indexname
WHERE 100 - avg_leaf_density > 30;  -- > 30% bloat

-- REINDEX bloated indexes without downtime
REINDEX INDEX CONCURRENTLY idx_orders_placed_at;

-- Autovacuum monitoring — tables not being vacuumed
SELECT
    relname,
    n_dead_tup,
    n_live_tup,
    ROUND(100.0 * n_dead_tup / NULLIF(n_live_tup, 0), 2) AS dead_pct,
    last_autovacuum,
    last_autoanalyze
FROM pg_stat_user_tables
WHERE n_dead_tup > 10000
ORDER BY n_dead_tup DESC;

-- Tune autovacuum for busy tables
ALTER TABLE orders SET (
    autovacuum_vacuum_scale_factor = 0.01,   -- vacuum when 1% dead (default: 20%)
    autovacuum_analyze_scale_factor = 0.005, -- analyze when 0.5% changed
    autovacuum_vacuum_cost_delay = 2         -- reduce throttle for this table
);
```

**Weekly index maintenance procedure**
```sql
CREATE OR REPLACE PROCEDURE weekly_index_maintenance()
AS $$
DECLARE
    r RECORD;
BEGIN
    -- Rebuild indexes with > 40% bloat
    FOR r IN
        SELECT indexname
        FROM pg_stat_user_indexes
        WHERE schemaname = 'public'
          -- In real system, join with pgstatindex output
    LOOP
        EXECUTE FORMAT('REINDEX INDEX CONCURRENTLY %I', r.indexname);
        RAISE NOTICE 'Rebuilt index: %', r.indexname;
    END LOOP;

    -- Update statistics on tables with > 10% new rows since last analyze
    FOR r IN
        SELECT relname
        FROM pg_stat_user_tables
        WHERE n_mod_since_analyze > n_live_tup * 0.1
    LOOP
        EXECUTE FORMAT('ANALYZE %I', r.relname);
        RAISE NOTICE 'Analyzed table: %', r.relname;
    END LOOP;
END;
$$ LANGUAGE plpgsql;

-- Schedule with pg_cron
SELECT cron.schedule('weekly-index-maintenance', '0 2 * * 0',
    'CALL weekly_index_maintenance()');
```

### ⚠️ Common mistakes
- **Dropping index in production without testing** — verify idx_scan = 0 over a full week (covers weekly reporting queries) before dropping
- **Forgetting CONCURRENTLY** — `REINDEX INDEX` takes exclusive lock, blocking all reads and writes; always use `CONCURRENTLY`
- **Not tuning autovacuum for high-traffic tables** — default autovacuum triggers at 20% dead tuples; a 10M-row table needs 2M dead tuples before autovacuum fires; lower the threshold

### 🎯 Best practices
- Review `pg_stat_user_indexes` monthly; drop indexes with `idx_scan = 0` after verifying with full weekly cycle
- Set up `pg_cron` job for weekly `ANALYZE` on large tables
- Monitor autovacuum lag in production — `pg_stat_user_tables.last_autovacuum` should be recent
- Use `pg_partman` maintenance for partitioned tables — handles partition-level autovacuum separately

### ❓ Interview Q&A
**Q: How do you safely remove an index in production?**
A: 1) Check `pg_stat_user_indexes.idx_scan = 0` — but wait a full business cycle (1 week minimum, 1 month for reporting queries). 2) Use `DROP INDEX CONCURRENTLY idx_name` — this takes no exclusive lock, allows reads/writes to continue. 3) Monitor query latency after dropping for 30 minutes. 4) If performance degrades, `CREATE INDEX CONCURRENTLY` to restore. Never drop and immediately recreate — that's two separate table locks.
