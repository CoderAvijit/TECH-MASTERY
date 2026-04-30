# Database Design

---

## 1. Normalization

### 📖 Definition
Normalization is the process of organizing a relational database schema to reduce data redundancy and improve data integrity, following a series of normal forms (1NF through BCNF and beyond).

### 💡 Why it exists
Without normalization, the same data appears in multiple places — update one copy and forget another, creating inconsistencies. Normalization eliminates redundancy, making updates atomic and consistent.

### 🌍 Real-world analogy
Normalization is like keeping one address book (the source of truth) instead of writing a customer's address on every invoice. If the customer moves, you update one record — not hundreds of invoices.

### 🔍 Deep explanation
**Normal Forms:**

**1NF (First Normal Form):**
- Each cell contains atomic (indivisible) values
- No repeating groups or arrays
- Each row uniquely identifiable (has a primary key)

```sql
-- VIOLATES 1NF: comma-separated tags in one column
CREATE TABLE products_bad (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    tags VARCHAR(500)  -- "electronics,mobile,5G" — not atomic!
);

-- SATISFIES 1NF: separate table for multi-valued attribute
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(100));
CREATE TABLE product_tags (product_id INT, tag VARCHAR(50), PRIMARY KEY (product_id, tag));
```

**2NF (Second Normal Form):**
- Must be in 1NF
- Every non-key attribute fully depends on the entire primary key (no partial dependency — applies to composite keys)

```sql
-- VIOLATES 2NF: supplier_name depends only on supplier_id, not on (product_id, supplier_id)
CREATE TABLE product_supplier_bad (
    product_id   INT,
    supplier_id  INT,
    supplier_name VARCHAR(100),  -- depends only on supplier_id!
    unit_price   NUMERIC(10,2),  -- depends on both
    PRIMARY KEY (product_id, supplier_id)
);

-- SATISFIES 2NF: move partial dependency to its own table
CREATE TABLE suppliers (supplier_id INT PRIMARY KEY, supplier_name VARCHAR(100));
CREATE TABLE product_suppliers (
    product_id  INT, supplier_id INT, unit_price NUMERIC(10,2),
    PRIMARY KEY (product_id, supplier_id)
);
```

**3NF (Third Normal Form):**
- Must be in 2NF
- No transitive dependencies (non-key attribute depends on another non-key attribute)

```sql
-- VIOLATES 3NF: zip → city → state (transitive chain)
CREATE TABLE employees_bad (
    id       INT PRIMARY KEY,
    name     VARCHAR(100),
    zip      VARCHAR(10),
    city     VARCHAR(100),  -- depends on zip, not on id!
    state    VARCHAR(2)     -- depends on zip, not on id!
);

-- SATISFIES 3NF
CREATE TABLE zip_codes (zip VARCHAR(10) PRIMARY KEY, city VARCHAR(100), state VARCHAR(2));
CREATE TABLE employees (id INT PRIMARY KEY, name VARCHAR(100), zip VARCHAR(10) REFERENCES zip_codes);
```

**BCNF (Boyce-Codd Normal Form):**
- Stricter than 3NF: every functional dependency X → Y, X must be a superkey

### 💻 Complete working code

**Full normalized e-commerce schema**
```sql
-- ═══════════════════════════════════════════════════════
-- Reference/Lookup tables
-- ═══════════════════════════════════════════════════════
CREATE TYPE order_status AS ENUM ('pending','confirmed','shipped','delivered','cancelled');
CREATE TYPE address_type AS ENUM ('billing','shipping');
CREATE TYPE payment_status AS ENUM ('pending','authorized','captured','refunded','failed');

-- ═══════════════════════════════════════════════════════
-- Core entities (no foreign keys yet)
-- ═══════════════════════════════════════════════════════
CREATE TABLE customers (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(320) NOT NULL,
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100) NOT NULL,
    phone           VARCHAR(20),
    is_active       BOOLEAN     NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT uq_customers_email UNIQUE (email)
);

CREATE TABLE categories (
    id          UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_id   UUID        REFERENCES categories(id),  -- self-referencing hierarchy
    name        VARCHAR(100) NOT NULL,
    slug        VARCHAR(100) NOT NULL,
    CONSTRAINT uq_categories_slug UNIQUE (slug)
);

CREATE TABLE products (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    sku             VARCHAR(50) NOT NULL,
    name            VARCHAR(200) NOT NULL,
    description     TEXT,
    base_price_cents INTEGER    NOT NULL CHECK (base_price_cents > 0),
    is_active       BOOLEAN     NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CONSTRAINT uq_products_sku UNIQUE (sku)
);

-- ═══════════════════════════════════════════════════════
-- Dependent entities
-- ═══════════════════════════════════════════════════════

-- Product → Category (many-to-many)
CREATE TABLE product_categories (
    product_id  UUID    NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    category_id UUID    NOT NULL REFERENCES categories(id),
    is_primary  BOOLEAN NOT NULL DEFAULT false,
    PRIMARY KEY (product_id, category_id)
);

-- Product variants (size, color, etc.)
CREATE TABLE product_variants (
    id          UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id  UUID        NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    sku         VARCHAR(50) NOT NULL,
    attributes  JSONB       NOT NULL DEFAULT '{}',  -- {"size": "L", "color": "red"}
    price_cents INTEGER     NOT NULL,
    stock       INTEGER     NOT NULL DEFAULT 0 CHECK (stock >= 0),
    CONSTRAINT uq_variants_sku UNIQUE (sku)
);

-- Customer addresses (separate from customer — customer can have multiple)
CREATE TABLE addresses (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id     UUID        NOT NULL REFERENCES customers(id) ON DELETE CASCADE,
    type            address_type NOT NULL,
    line1           VARCHAR(200) NOT NULL,
    line2           VARCHAR(200),
    city            VARCHAR(100) NOT NULL,
    state           VARCHAR(100) NOT NULL,
    postal_code     VARCHAR(20)  NOT NULL,
    country_code    CHAR(2)      NOT NULL DEFAULT 'US',
    is_default      BOOLEAN      NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);

-- Orders
CREATE TABLE orders (
    id                  UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id         UUID        NOT NULL REFERENCES customers(id),
    shipping_address_id UUID        REFERENCES addresses(id),
    billing_address_id  UUID        REFERENCES addresses(id),
    status              order_status NOT NULL DEFAULT 'pending',
    subtotal_cents      INTEGER     NOT NULL DEFAULT 0,
    discount_cents      INTEGER     NOT NULL DEFAULT 0,
    tax_cents           INTEGER     NOT NULL DEFAULT 0,
    shipping_cents      INTEGER     NOT NULL DEFAULT 0,
    total_cents         INTEGER     GENERATED ALWAYS AS (subtotal_cents - discount_cents + tax_cents + shipping_cents) STORED,
    notes               TEXT,
    placed_at           TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Order line items (snapshot of price at time of purchase)
CREATE TABLE order_items (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id        UUID        NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    product_id      UUID        NOT NULL REFERENCES products(id),
    variant_id      UUID        REFERENCES product_variants(id),
    product_name    VARCHAR(200) NOT NULL,  -- snapshot — product name may change
    sku             VARCHAR(50)  NOT NULL,  -- snapshot
    quantity        INTEGER     NOT NULL CHECK (quantity > 0),
    unit_price_cents INTEGER    NOT NULL CHECK (unit_price_cents > 0),
    total_cents     INTEGER     GENERATED ALWAYS AS (quantity * unit_price_cents) STORED,
    CONSTRAINT uq_order_items UNIQUE (order_id, variant_id)
);

-- Payments (separate from orders — one order can have multiple payment attempts)
CREATE TABLE payments (
    id              UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id        UUID        NOT NULL REFERENCES orders(id),
    gateway         VARCHAR(50) NOT NULL,  -- 'stripe', 'paypal'
    gateway_tx_id   VARCHAR(200),          -- gateway's transaction ID
    amount_cents    INTEGER     NOT NULL,
    status          payment_status NOT NULL DEFAULT 'pending',
    processed_at    TIMESTAMPTZ,
    failure_reason  TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Indexes for common queries
CREATE INDEX idx_orders_customer_placed ON orders (customer_id, placed_at DESC);
CREATE INDEX idx_order_items_order ON order_items (order_id);
CREATE INDEX idx_order_items_product ON order_items (product_id);
CREATE INDEX idx_payments_order ON payments (order_id);
CREATE INDEX idx_product_variants_product ON product_variants (product_id);
CREATE INDEX idx_addresses_customer ON addresses (customer_id);
```

### ⚠️ Common mistakes
- **Over-normalizing** — BCNF for every table adds JOINs; OLTP typically stops at 3NF; analytics may want denormalized tables
- **Normalizing frequently co-accessed data** — if address and customer are always fetched together, denormalizing address into customer avoids a JOIN on every request
- **Missing indexes on FK columns** — every JOIN on FK without index is a full table scan

### 🎯 Best practices
- Normalize to 3NF for OLTP; consciously denormalize for specific hot paths
- Store historical snapshots (order_items has product_name/sku snapshot) — normalized reference would break if product is renamed
- Use generated columns for computed values (total_cents) — always consistent
- Design indexes alongside the schema, not as an afterthought

### ❓ Interview Q&A
**Q: Why would you deliberately denormalize a database?**
A: Performance. JOINs have overhead — for read-heavy queries that always JOIN the same tables, precomputing the join (denormalizing) speeds reads at the cost of write complexity (must update multiple places on write). Common denormalization: storing customer_email on orders (avoid JOIN for every order list), embedding product details in order_items (order history stable even if product changes). Analytics databases (OLAP) are almost always denormalized (star/snowflake schema) to avoid the join overhead on billion-row scans.

---

## 2. Data Modeling Patterns

### 📖 Definition
Data modeling patterns are reusable schemas for common real-world structures: hierarchies, time-series data, audit trails, multi-tenancy, and polymorphic relationships.

### 💻 Complete working code

**Hierarchical data (adjacency list + CTE traversal)**
```sql
-- Adjacency list (simplest, supported everywhere)
CREATE TABLE categories (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    parent_id   UUID REFERENCES categories(id),
    name        VARCHAR(100) NOT NULL,
    sort_order  INTEGER NOT NULL DEFAULT 0
);

-- Recursive CTE for full tree
WITH RECURSIVE category_tree AS (
    SELECT id, name, parent_id, 0 AS depth, name::TEXT AS path
    FROM categories WHERE parent_id IS NULL
    UNION ALL
    SELECT c.id, c.name, c.parent_id, ct.depth + 1, ct.path || ' > ' || c.name
    FROM categories c JOIN category_tree ct ON ct.id = c.parent_id
)
SELECT * FROM category_tree ORDER BY path;

-- Materialized path (ltree) — fast subtree queries
CREATE EXTENSION IF NOT EXISTS ltree;
CREATE TABLE categories_ltree (
    id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name    VARCHAR(100),
    path    ltree  -- '1.23.456' = root.electronics.phones
);
CREATE INDEX idx_categories_path ON categories_ltree USING GIST (path);

-- All descendants of "Electronics"
SELECT * FROM categories_ltree WHERE path <@ 'electronics';

-- Immediate children
SELECT * FROM categories_ltree WHERE path ~ 'electronics.*{1}';
```

**Audit trail / temporal data**
```sql
-- Temporal table pattern (history tracking)
CREATE TABLE products (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name        VARCHAR(200) NOT NULL,
    price_cents INTEGER NOT NULL,
    is_active   BOOLEAN NOT NULL DEFAULT true,
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by  UUID  -- FK to users
);

-- Audit history (append-only)
CREATE TABLE product_history (
    history_id  BIGSERIAL PRIMARY KEY,
    product_id  UUID NOT NULL,
    operation   VARCHAR(10) NOT NULL,  -- INSERT, UPDATE, DELETE
    changed_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    changed_by  UUID,
    old_data    JSONB,  -- previous state
    new_data    JSONB   -- new state
);

-- Trigger to maintain history
CREATE OR REPLACE FUNCTION record_product_history()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO product_history (product_id, operation, changed_by, old_data, new_data)
    VALUES (
        COALESCE(NEW.id, OLD.id),
        TG_OP,
        current_user::UUID,
        CASE WHEN TG_OP != 'INSERT' THEN TO_JSONB(OLD) END,
        CASE WHEN TG_OP != 'DELETE' THEN TO_JSONB(NEW) END
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER products_history
    AFTER INSERT OR UPDATE OR DELETE ON products
    FOR EACH ROW EXECUTE FUNCTION record_product_history();

-- Query: what was the price on 2024-01-15?
SELECT new_data->>'price_cents' AS price_cents
FROM product_history
WHERE product_id = $1
  AND changed_at <= '2024-01-15'
ORDER BY changed_at DESC
LIMIT 1;
```

**Multi-tenancy patterns**
```sql
-- Pattern 1: Shared schema, tenant_id column (simplest, most common)
CREATE TABLE orders (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL,  -- required on every row of every table
    customer_id UUID NOT NULL,
    total_cents INTEGER NOT NULL,
    -- ...
    CONSTRAINT uq_order_per_tenant UNIQUE (tenant_id, id)
);

-- Row-level security (PostgreSQL RLS) — enforce tenant isolation at DB level
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

CREATE POLICY orders_tenant_isolation ON orders
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- In application: set tenant context at query time
-- Spring JPA: @EntityListeners or JPA filter

-- Pattern 2: Separate schema per tenant
CREATE SCHEMA tenant_acme;
CREATE TABLE tenant_acme.orders (...);  -- same structure, separate data

-- Pattern 3: Separate database per tenant (maximum isolation, highest cost)
-- Used for regulatory compliance (GDPR data residency)
```

**Polymorphic relationships**
```sql
-- Pattern: discriminator column (single-table approach)
CREATE TABLE notifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    type            VARCHAR(50) NOT NULL,  -- 'order_placed', 'shipment_update', 'payment_failed'
    recipient_id    UUID NOT NULL REFERENCES customers(id),
    subject         TEXT,
    body            TEXT,
    -- Type-specific columns (nullable based on type)
    order_id        UUID REFERENCES orders(id),      -- for order notifications
    shipment_id     UUID REFERENCES shipments(id),   -- for shipment notifications
    metadata        JSONB NOT NULL DEFAULT '{}',     -- flexible extra data
    is_read         BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Pattern: class-table inheritance
CREATE TABLE events (
    id          BIGSERIAL PRIMARY KEY,
    event_type  VARCHAR(50) NOT NULL,
    occurred_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    user_id     UUID
);

CREATE TABLE order_events (
    id          BIGINT PRIMARY KEY REFERENCES events(id) ON DELETE CASCADE,
    order_id    UUID NOT NULL REFERENCES orders(id),
    status      order_status NOT NULL
);

CREATE TABLE payment_events (
    id          BIGINT PRIMARY KEY REFERENCES events(id) ON DELETE CASCADE,
    payment_id  UUID NOT NULL REFERENCES payments(id),
    amount_cents INTEGER NOT NULL
);
```

### ⚠️ Common mistakes
- **Single-table multi-tenancy without RLS** — tenant A can see tenant B's data with a missing `WHERE tenant_id = ?`; enforce at DB level with RLS
- **Polymorphic FK (belongs_to polymorphic)** — `notable_id + notable_type` columns can't have FK constraint; referential integrity is application-only; prefer explicit FK per type
- **Adjacency list without depth limit** — recursive CTE can infinite-loop on circular references; add `WHERE depth < 10` guard

### 🎯 Best practices
- Add `tenant_id` to every table in multi-tenant apps and enable PostgreSQL RLS
- Use JSONB for flexible/unknown attributes (product variant attributes) rather than EAV anti-pattern
- For audit trails, prefer append-only history tables over `updated_*` columns only
- Use `ltree` extension for hierarchies with frequent subtree queries

### ❓ Interview Q&A
**Q: What is the EAV (Entity-Attribute-Value) pattern and why is it considered an anti-pattern?**
A: EAV stores attribute name and value as rows: `(entity_id, attribute_name, attribute_value)`. It allows arbitrary attributes per entity without schema changes. It's an anti-pattern because: 1) Can't use DB types (all values as VARCHAR). 2) Complex queries — to get all attributes of one entity requires pivoting. 3) Can't enforce constraints (NOT NULL, UNIQUE) on "attributes". 4) Terrible performance at scale. Better alternatives: JSONB column (flexible with GIN indexing), class-table inheritance, or a separate variants table with proper columns.
