# SQL Fundamentals

---

## 1. SQL Basics & Data Types

### 📖 Definition
SQL (Structured Query Language) is a declarative language for managing relational databases — defining schemas, inserting/updating/deleting rows, and querying data across normalized tables.

### 💡 Why it exists
Data must outlive applications. Relational databases provide ACID guarantees, enforce constraints at the storage layer, and allow any application to query data without knowing how it was inserted.

### 🌍 Real-world analogy
SQL is like asking a librarian (the database engine) to fetch books. You describe what you want ("books by Tolkien published after 1950") not how to find them — the query planner handles the physical search.

### 🔍 Deep explanation
**Data types (PostgreSQL):**
| Category | Types |
|----------|-------|
| Integer | `SMALLINT` (2B), `INTEGER` (4B), `BIGINT` (8B) |
| Decimal | `NUMERIC(p,s)` — exact; `DOUBLE PRECISION` — approximate |
| Text | `VARCHAR(n)`, `TEXT` (unlimited), `CHAR(n)` (padded) |
| Boolean | `BOOLEAN` |
| Date/Time | `DATE`, `TIME`, `TIMESTAMP`, `TIMESTAMPTZ`, `INTERVAL` |
| JSON | `JSON` (stored as text), `JSONB` (binary, indexable) |
| UUID | `UUID` |
| Array | `INTEGER[]`, `TEXT[]` |
| Enum | `CREATE TYPE status AS ENUM ('active','inactive')` |

**NULL semantics** — NULL is "unknown", not zero or empty. Any comparison with NULL returns NULL (not false). Use `IS NULL` / `IS NOT NULL`. `NULL = NULL` is NULL.

**DDL vs DML vs DCL:**
- DDL — `CREATE`, `ALTER`, `DROP` (schema changes)
- DML — `SELECT`, `INSERT`, `UPDATE`, `DELETE` (data changes)
- DCL — `GRANT`, `REVOKE` (permissions)

### ❌ Bad code
```sql
-- String concatenation for dynamic queries (SQL injection)
SELECT * FROM users WHERE email = '{{ user_input }}';

-- Selecting all columns (*) in production queries
SELECT * FROM orders;

-- VARCHAR(255) for everything without thinking about actual size
CREATE TABLE products (
    id VARCHAR(255),        -- should be UUID or BIGINT
    price VARCHAR(255),     -- should be NUMERIC(10,2)
    created_at VARCHAR(255) -- should be TIMESTAMPTZ
);
```

### ✅ Good code
```sql
-- Use parameterized queries (handled by JDBC/JPA)
SELECT * FROM users WHERE email = $1;

-- Select only needed columns
SELECT o.id, o.status, o.total_cents, c.email
FROM orders o
JOIN customers c ON c.id = o.customer_id;

-- Proper data types
CREATE TABLE products (
    id          UUID            DEFAULT gen_random_uuid() PRIMARY KEY,
    name        VARCHAR(200)    NOT NULL,
    price_cents INTEGER         NOT NULL CHECK (price_cents > 0),
    description TEXT,
    status      product_status  NOT NULL DEFAULT 'active',
    created_at  TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ     NOT NULL DEFAULT NOW()
);
```

### 💻 Complete working code

**Schema design — e-commerce**
```sql
-- Enums
CREATE TYPE order_status AS ENUM ('pending', 'confirmed', 'shipped', 'delivered', 'cancelled');
CREATE TYPE payment_method AS ENUM ('card', 'bank_transfer', 'paypal');

-- Customers
CREATE TABLE customers (
    id          UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    email       VARCHAR(320)    NOT NULL,
    first_name  VARCHAR(100)    NOT NULL,
    last_name   VARCHAR(100)    NOT NULL,
    created_at  TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    CONSTRAINT uq_customers_email UNIQUE (email)
);

-- Products
CREATE TABLE products (
    id              UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    sku             VARCHAR(50)     NOT NULL,
    name            VARCHAR(200)    NOT NULL,
    price_cents     INTEGER         NOT NULL CHECK (price_cents > 0),
    stock_quantity  INTEGER         NOT NULL DEFAULT 0 CHECK (stock_quantity >= 0),
    is_active       BOOLEAN         NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    CONSTRAINT uq_products_sku UNIQUE (sku)
);

-- Orders
CREATE TABLE orders (
    id              UUID            PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id     UUID            NOT NULL REFERENCES customers(id),
    status          order_status    NOT NULL DEFAULT 'pending',
    total_cents     INTEGER         NOT NULL CHECK (total_cents >= 0),
    payment_method  payment_method,
    notes           TEXT,
    placed_at       TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ     NOT NULL DEFAULT NOW()
);

-- Order items
CREATE TABLE order_items (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id        UUID        NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    product_id      UUID        NOT NULL REFERENCES products(id),
    quantity        INTEGER     NOT NULL CHECK (quantity > 0),
    unit_price_cents INTEGER    NOT NULL CHECK (unit_price_cents > 0),
    CONSTRAINT uq_order_items UNIQUE (order_id, product_id)
);

-- Updated_at trigger (PostgreSQL)
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER customers_updated_at
    BEFORE UPDATE ON customers
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE TRIGGER orders_updated_at
    BEFORE UPDATE ON orders
    FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

**INSERT / UPDATE / DELETE**
```sql
-- INSERT with RETURNING (get generated ID)
INSERT INTO customers (email, first_name, last_name)
VALUES ('alice@example.com', 'Alice', 'Smith')
RETURNING id, created_at;

-- Upsert (INSERT ON CONFLICT)
INSERT INTO products (sku, name, price_cents)
VALUES ('SKU-001', 'Widget Pro', 2999)
ON CONFLICT (sku) DO UPDATE
    SET name = EXCLUDED.name,
        price_cents = EXCLUDED.price_cents,
        updated_at = NOW();

-- UPDATE with JOIN (PostgreSQL syntax)
UPDATE orders o
SET status = 'confirmed'
FROM customers c
WHERE c.id = o.customer_id
  AND c.email = 'alice@example.com'
  AND o.status = 'pending';

-- Soft delete pattern
ALTER TABLE products ADD COLUMN deleted_at TIMESTAMPTZ;

UPDATE products
SET deleted_at = NOW()
WHERE id = $1;

-- DELETE with RETURNING
DELETE FROM order_items
WHERE order_id = $1
RETURNING product_id, quantity;
```

**SELECT fundamentals**
```sql
-- Basic SELECT with WHERE, ORDER, LIMIT
SELECT id, email, first_name, last_name
FROM customers
WHERE created_at >= NOW() - INTERVAL '30 days'
  AND is_active = true
ORDER BY last_name, first_name
LIMIT 20 OFFSET 0;

-- Aggregate functions
SELECT
    status,
    COUNT(*)                                AS order_count,
    SUM(total_cents)                        AS total_revenue_cents,
    AVG(total_cents)                        AS avg_order_cents,
    MIN(total_cents)                        AS min_order_cents,
    MAX(total_cents)                        AS max_order_cents
FROM orders
WHERE placed_at >= NOW() - INTERVAL '7 days'
GROUP BY status
HAVING COUNT(*) > 5
ORDER BY order_count DESC;

-- String functions
SELECT
    LOWER(email)                            AS email,
    CONCAT(first_name, ' ', last_name)      AS full_name,
    SUBSTRING(email FROM 1 FOR POSITION('@' IN email) - 1)  AS username,
    LENGTH(first_name)                      AS name_length
FROM customers;

-- Date functions
SELECT
    DATE_TRUNC('month', placed_at)          AS month,
    COUNT(*)                                AS orders,
    SUM(total_cents) / 100.0                AS revenue
FROM orders
WHERE status != 'cancelled'
GROUP BY DATE_TRUNC('month', placed_at)
ORDER BY month;
```

### ⚠️ Common mistakes
- **Using `VARCHAR(255)` for everything** — choose types based on actual data; use `TEXT` for variable length, `INTEGER` for IDs, `NUMERIC` for money
- **Storing prices as FLOAT** — floating point imprecision causes `0.1 + 0.2 = 0.30000000000000004`; use `NUMERIC(10,2)` or store cents as `INTEGER`
- **No NOT NULL constraints** — NULLs cause subtle bugs; be explicit about nullable columns
- **Missing primary keys** — every table needs a PK; without it, replication and ORM tools break
- **CHAR instead of VARCHAR** — CHAR(10) pads with spaces; comparison bugs with `'abc' = 'abc   '`

### 🔄 Version evolution
| Feature | Version |
|---------|---------|
| `RETURNING` clause | PostgreSQL 8.2 |
| `UUID` type | PostgreSQL 8.3 |
| `JSON` type | PostgreSQL 9.2 |
| `JSONB` type | PostgreSQL 9.4 |
| `ON CONFLICT` (upsert) | PostgreSQL 9.5 |
| `gen_random_uuid()` built-in | PostgreSQL 13 |
| Logical replication | PostgreSQL 10 |

### 🎯 Best practices
- Use `TIMESTAMPTZ` (not `TIMESTAMP`) — stores UTC, displays in session timezone
- Store monetary values as `INTEGER` cents, not `DECIMAL` dollars
- Always define NOT NULL, CHECK, UNIQUE constraints in schema — catch bad data at insertion
- Use `gen_random_uuid()` for distributed-safe IDs without coordination
- Name constraints explicitly: `CONSTRAINT uq_customers_email UNIQUE(email)` — better error messages
- Implement `updated_at` triggers — auditing is non-negotiable in production

### ❓ Interview Q&A
**Q: Why store money as INTEGER cents instead of DECIMAL?**
A: Floating-point types (FLOAT, DOUBLE PRECISION) have binary representation errors — `0.1 + 0.2` is not exactly `0.3`. `NUMERIC`/`DECIMAL` is exact but slower. Storing as INTEGER cents (2999 = $29.99) is fast, exact, avoids rounding bugs, and makes arithmetic operations trivially correct.

**Q: What is the difference between `DELETE`, `TRUNCATE`, and `DROP`?**
A: `DELETE` removes specific rows, fires triggers, respects FK constraints, is logged row-by-row — slow but precise. `TRUNCATE` removes all rows by deallocating pages, doesn't fire row-level triggers, much faster, can't filter rows. `DROP` removes the entire table structure and all data permanently.

---

## 2. JOINs

### 📖 Definition
JOINs combine rows from two or more tables based on a related column, producing a result set that merges data from multiple sources.

### 💡 Why it exists
Normalization splits data into multiple tables to eliminate redundancy. JOINs are the mechanism to reassemble that data for queries without denormalizing the schema.

### 🌍 Real-world analogy
JOIN is merging two spreadsheets by a shared column — like combining a customer list and an orders list by customer ID to see who ordered what.

### 🔍 Deep explanation
**JOIN types:**
- `INNER JOIN` — rows where condition matches in BOTH tables (intersection)
- `LEFT JOIN` — all rows from left + matched rows from right (NULL for no match)
- `RIGHT JOIN` — all rows from right + matched rows from left (rare; rewrite as LEFT)
- `FULL OUTER JOIN` — all rows from both tables, NULL where no match
- `CROSS JOIN` — cartesian product (every combination) — use rarely and carefully
- `SELF JOIN` — join table to itself (hierarchies, adjacency lists)

**JOIN execution strategies (PostgreSQL planner):**
- `Nested Loop` — for small tables or when inner side has index
- `Hash Join` — build hash table on smaller side, probe with larger — good for equality joins on unsorted data
- `Merge Join` — both sides sorted on join column — good for large sorted tables

### 💻 Complete working code
```sql
-- INNER JOIN — only customers who have orders
SELECT
    c.email,
    COUNT(o.id)         AS order_count,
    SUM(o.total_cents)  AS lifetime_value_cents
FROM customers c
INNER JOIN orders o ON o.customer_id = c.id
WHERE o.status != 'cancelled'
GROUP BY c.id, c.email
ORDER BY lifetime_value_cents DESC;

-- LEFT JOIN — all customers, even those with no orders
SELECT
    c.email,
    COUNT(o.id)     AS order_count,
    COALESCE(SUM(o.total_cents), 0) AS lifetime_value_cents
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id AND o.status != 'cancelled'
GROUP BY c.id, c.email;

-- Multi-table JOIN
SELECT
    o.id            AS order_id,
    c.email         AS customer_email,
    p.name          AS product_name,
    oi.quantity,
    oi.unit_price_cents
FROM orders o
JOIN customers c   ON c.id = o.customer_id
JOIN order_items oi ON oi.order_id = o.id
JOIN products p    ON p.id = oi.product_id
WHERE o.status = 'pending'
ORDER BY o.placed_at DESC;

-- FULL OUTER JOIN — find unmatched on either side
SELECT
    c.email     AS customer_email,
    o.id        AS order_id
FROM customers c
FULL OUTER JOIN orders o ON o.customer_id = c.id
WHERE c.id IS NULL OR o.id IS NULL;  -- orphans on either side

-- SELF JOIN — employee hierarchy
CREATE TABLE employees (
    id          INTEGER PRIMARY KEY,
    name        VARCHAR(100),
    manager_id  INTEGER REFERENCES employees(id)
);

SELECT
    e.name      AS employee,
    m.name      AS manager
FROM employees e
LEFT JOIN employees m ON m.id = e.manager_id;

-- CROSS JOIN — generate a grid (e.g., date × product for reporting)
SELECT d.date, p.name
FROM generate_series('2024-01-01'::date, '2024-01-07'::date, '1 day') AS d(date)
CROSS JOIN products p
ORDER BY d.date, p.name;
```

### ⚠️ Common mistakes
- **Joining on nullable columns** — NULLs never match; rows silently disappear
- **Forgetting `ON` condition** — becomes CROSS JOIN, exponential result size
- **LEFT JOIN in WHERE clause kills nulls** — `WHERE right_table.col = 'x'` turns LEFT JOIN into INNER JOIN; put conditions in `ON` clause

```sql
-- WRONG — customers with no orders excluded (acts as INNER JOIN)
SELECT c.email FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.status = 'pending';  -- NULLs filtered out!

-- RIGHT — condition in ON clause preserves all customers
SELECT c.email FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id AND o.status = 'pending';
```

### 🎯 Best practices
- Prefer `LEFT JOIN` over `RIGHT JOIN` — easier to read (put driving table first)
- Always alias tables in multi-table joins
- Index all foreign key columns — JOIN speed depends on index seeks
- Use `EXPLAIN ANALYZE` to verify planner chose Hash Join not Nested Loop for large tables

### ❓ Interview Q&A
**Q: When does a LEFT JOIN behave like an INNER JOIN?**
A: When you add a `WHERE` clause that filters on a column from the right (optional) table — `WHERE right.col = 'x'` eliminates NULL rows from unmatched left-side rows, effectively converting it to an INNER JOIN. Move the condition into the `ON` clause to preserve the LEFT JOIN behavior.

---

## 3. Subqueries & CTEs

### 📖 Definition
A subquery is a `SELECT` nested inside another SQL statement. A CTE (Common Table Expression) is a named subquery defined with `WITH` — it executes once and can be referenced multiple times.

### 💡 Why it exists
Complex queries need intermediate result sets. CTEs make multi-step logic readable, debuggable, and reusable within a single query without creating temp tables.

### 🌍 Real-world analogy
CTE is like assigning a calculation to a variable in code — `monthly_revenue AS (SELECT ...)` — then referencing `monthly_revenue` in subsequent joins instead of repeating the subquery.

### 🔍 Deep explanation
**Subquery types:**
- **Scalar** — returns single value, used in `SELECT` or `WHERE`
- **Row** — returns single row
- **Table** — returns multiple rows, used in `FROM` (derived table)
- **Correlated** — references outer query columns, re-executed per row (can be slow)
- **EXISTS** — returns true/false based on subquery returning any rows

**CTE vs subquery:**
- CTE is read once (by default in PostgreSQL); subquery in `FROM` may re-execute
- CTE with `MATERIALIZED` hint forces it to execute once and cache
- Recursive CTEs (`WITH RECURSIVE`) handle hierarchical/graph data

### 💻 Complete working code
```sql
-- Scalar subquery
SELECT
    o.id,
    o.total_cents,
    (SELECT AVG(total_cents) FROM orders WHERE status = 'delivered') AS avg_order_cents
FROM orders o
WHERE o.status = 'delivered';

-- Subquery in WHERE
SELECT email FROM customers
WHERE id IN (
    SELECT customer_id FROM orders
    WHERE total_cents > 10000
      AND status = 'delivered'
);

-- EXISTS (faster than IN for large subqueries — stops at first match)
SELECT email FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o
    WHERE o.customer_id = c.id
      AND o.total_cents > 10000
);

-- Correlated subquery (use carefully — O(n) executions)
SELECT
    c.email,
    (SELECT MAX(placed_at) FROM orders o WHERE o.customer_id = c.id) AS last_order_date
FROM customers c;

-- CTE — multi-step revenue analysis
WITH
  monthly_orders AS (
    SELECT
        DATE_TRUNC('month', placed_at)  AS month,
        customer_id,
        SUM(total_cents)                AS monthly_spend
    FROM orders
    WHERE status = 'delivered'
    GROUP BY 1, 2
  ),
  customer_monthly_rank AS (
    SELECT
        month,
        customer_id,
        monthly_spend,
        RANK() OVER (PARTITION BY month ORDER BY monthly_spend DESC) AS spend_rank
    FROM monthly_orders
  )
SELECT
    cmr.month,
    c.email,
    cmr.monthly_spend / 100.0       AS spend_dollars,
    cmr.spend_rank
FROM customer_monthly_rank cmr
JOIN customers c ON c.id = cmr.customer_id
WHERE cmr.spend_rank <= 10
ORDER BY cmr.month, cmr.spend_rank;

-- Recursive CTE — org chart traversal
WITH RECURSIVE org_tree AS (
    -- Base case: CEO (no manager)
    SELECT id, name, manager_id, 0 AS depth, name::TEXT AS path
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- Recursive case: employees reporting to already-found employees
    SELECT e.id, e.name, e.manager_id, ot.depth + 1, ot.path || ' > ' || e.name
    FROM employees e
    JOIN org_tree ot ON ot.id = e.manager_id
)
SELECT depth, path, name
FROM org_tree
ORDER BY path;
```

### ⚠️ Common mistakes
- **Correlated subquery instead of JOIN** — runs once per outer row; replace with JOIN+GROUP BY
- **IN with large subquery** — use `EXISTS` or JOIN; `IN` with 10k values is slow
- **CTE not materialized** — in PostgreSQL < 12, CTEs are always materialized (a fence); in 12+, they may be inlined; add `MATERIALIZED` to force fence

### 🎯 Best practices
- Use CTEs for readability in complex queries; they self-document with meaningful names
- Prefer `EXISTS` over `IN` for subqueries — EXISTS stops at first match, IN evaluates all
- Use recursive CTEs for tree/graph traversal rather than application-level loops
- Profile correlated subqueries with `EXPLAIN ANALYZE` — they often hide as sequential scans

### ❓ Interview Q&A
**Q: What is the difference between `IN` and `EXISTS`?**
A: `IN` evaluates the full subquery, loads all values, and checks membership. `EXISTS` stops as soon as the first matching row is found. For large subqueries, `EXISTS` is faster. Also, `IN (NULL, ...)` behaves unexpectedly — if the subquery returns any NULL, `NOT IN` returns no rows (NULL comparison). `NOT EXISTS` handles NULLs correctly.

---

## 4. Window Functions

### 📖 Definition
Window functions perform calculations across a set of rows related to the current row (a "window"), without collapsing them like `GROUP BY` does. Each row retains its individual identity in the result.

### 💡 Why it exists
Before window functions, running totals, ranks, and moving averages required self-joins or correlated subqueries. Window functions express these patterns cleanly in one pass.

### 🌍 Real-world analogy
`GROUP BY` is like averaging a class's grades into one number per class. A window function is like showing each student's grade alongside the class average — each row is preserved, but enriched with aggregate information about the window.

### 🔍 Deep explanation
```
FUNCTION_NAME() OVER (
    [PARTITION BY col1, col2]   -- defines the window boundary
    [ORDER BY col3 DESC]        -- defines row ordering within window
    [ROWS/RANGE BETWEEN ...]    -- frame specification
)
```

**Common functions:**
| Function | Description |
|----------|-------------|
| `ROW_NUMBER()` | Unique sequential number (no ties) |
| `RANK()` | Rank with gaps (1,1,3) |
| `DENSE_RANK()` | Rank without gaps (1,1,2) |
| `LAG(col, n)` | Value n rows before current |
| `LEAD(col, n)` | Value n rows after current |
| `FIRST_VALUE()` / `LAST_VALUE()` | First/last in window |
| `NTH_VALUE(col, n)` | Nth value in window |
| `NTILE(n)` | Divide into n buckets |
| `SUM() / AVG() / COUNT()` | Running/windowed aggregates |
| `PERCENT_RANK()` | Relative rank 0.0–1.0 |

### 💻 Complete working code
```sql
-- ROW_NUMBER for pagination (more efficient than OFFSET for deep pages)
SELECT *
FROM (
    SELECT
        *,
        ROW_NUMBER() OVER (ORDER BY placed_at DESC) AS rn
    FROM orders
    WHERE customer_id = $1
) ranked
WHERE rn BETWEEN 21 AND 40;  -- page 2

-- RANK / DENSE_RANK for leaderboards
SELECT
    c.email,
    SUM(o.total_cents)      AS total_spend,
    RANK() OVER (ORDER BY SUM(o.total_cents) DESC) AS spend_rank,
    DENSE_RANK() OVER (ORDER BY SUM(o.total_cents) DESC) AS dense_rank
FROM customers c
JOIN orders o ON o.customer_id = c.id
WHERE o.status = 'delivered'
GROUP BY c.id, c.email;

-- Running total (cumulative sum)
SELECT
    placed_at::DATE         AS date,
    total_cents,
    SUM(total_cents) OVER (
        ORDER BY placed_at
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    )                       AS running_total
FROM orders
WHERE status = 'delivered'
ORDER BY placed_at;

-- 7-day moving average
SELECT
    DATE_TRUNC('day', placed_at)    AS day,
    SUM(total_cents)                AS daily_revenue,
    AVG(SUM(total_cents)) OVER (
        ORDER BY DATE_TRUNC('day', placed_at)
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    )                               AS moving_avg_7d
FROM orders
WHERE status = 'delivered'
GROUP BY DATE_TRUNC('day', placed_at)
ORDER BY day;

-- LAG/LEAD — week-over-week growth
WITH daily AS (
    SELECT
        DATE_TRUNC('day', placed_at) AS day,
        SUM(total_cents)             AS revenue
    FROM orders
    WHERE status = 'delivered'
    GROUP BY 1
)
SELECT
    day,
    revenue,
    LAG(revenue, 7) OVER (ORDER BY day)                                 AS revenue_7d_ago,
    ROUND(100.0 * (revenue - LAG(revenue, 7) OVER (ORDER BY day))
          / NULLIF(LAG(revenue, 7) OVER (ORDER BY day), 0), 2)          AS wow_growth_pct
FROM daily
ORDER BY day;

-- PARTITION BY — per-customer running total
SELECT
    c.email,
    o.placed_at,
    o.total_cents,
    SUM(o.total_cents) OVER (
        PARTITION BY o.customer_id
        ORDER BY o.placed_at
    )                       AS customer_running_total
FROM orders o
JOIN customers c ON c.id = o.customer_id
ORDER BY c.email, o.placed_at;

-- NTILE — quartile segmentation
SELECT
    customer_id,
    total_spend,
    NTILE(4) OVER (ORDER BY total_spend) AS quartile
FROM (
    SELECT customer_id, SUM(total_cents) AS total_spend
    FROM orders
    GROUP BY customer_id
) t;

-- Top N per group (deduplicate per partition)
SELECT * FROM (
    SELECT
        customer_id,
        id AS order_id,
        total_cents,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id
            ORDER BY total_cents DESC
        ) AS rn
    FROM orders
    WHERE status = 'delivered'
) t
WHERE rn = 1;  -- highest-value order per customer
```

### ⚠️ Common mistakes
- **`LAST_VALUE` with default frame** — default frame is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, not the whole partition; need `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`
- **ORDER BY changes aggregate behavior** — `SUM() OVER (ORDER BY date)` is a running total, not total; omit ORDER BY for total over whole partition
- **Window functions after WHERE** — you can't filter on window function results in WHERE; use subquery/CTE

### 🎯 Best practices
- Use `ROW_NUMBER()` for keyset-based pagination instead of `OFFSET` for deep pages
- Use window functions instead of self-joins for running calculations
- Be explicit about frame specification to avoid surprises with `LAST_VALUE`
- Name windows with `WINDOW w AS (...)` clause when reusing same window definition

### ❓ Interview Q&A
**Q: Difference between `RANK()`, `DENSE_RANK()`, and `ROW_NUMBER()`?**
A: All three assign numbers to rows. `ROW_NUMBER()` always assigns unique sequential numbers (no ties). `RANK()` gives tied rows the same rank but skips the next rank (1, 1, 3). `DENSE_RANK()` gives tied rows the same rank without gaps (1, 1, 2). Use `ROW_NUMBER()` for pagination, `RANK()` for competitive ranking, `DENSE_RANK()` for category segmentation.

**Q: How would you find the second-highest salary per department?**
```sql
SELECT * FROM (
    SELECT name, department, salary,
           DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rnk
    FROM employees
) t WHERE rnk = 2;
```
