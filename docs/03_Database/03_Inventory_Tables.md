# Koobrain — Inventory Tables

**Version:** 1.0  
**Date:** July 20, 2026

---

## Table: categories

```sql
CREATE TABLE categories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(100) NOT NULL,
    parent_id       UUID REFERENCES categories(id),     -- hierarchical categories
    description     TEXT,
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_categories_tenant ON categories(tenant_id);
CREATE INDEX idx_categories_parent ON categories(parent_id);
```

---

## Table: products

```sql
CREATE TABLE products (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    sku             VARCHAR(50),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    category_id     UUID REFERENCES categories(id),
    unit            VARCHAR(20) DEFAULT 'pcs',           -- pcs, kg, ltr, box, pack
    selling_price   DECIMAL(15,2) NOT NULL,
    cost_price      DECIMAL(15,2),
    mrp             DECIMAL(15,2),
    tax_rate        DECIMAL(5,2) DEFAULT 0,              -- GST percentage
    hsn_code        VARCHAR(20),                          -- HSN/SAC code for GST
    barcode         VARCHAR(50),
    image_url       VARCHAR(500),
    min_stock       INTEGER DEFAULT 10,                   -- low stock threshold
    reorder_point   INTEGER DEFAULT 20,
    reorder_qty     INTEGER DEFAULT 50,
    weight          DECIMAL(10,3),
    dimensions      VARCHAR(100),
    is_active       BOOLEAN DEFAULT true,
    tags            TEXT[],
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, sku)
);
CREATE INDEX idx_products_tenant ON products(tenant_id);
CREATE INDEX idx_products_category ON products(category_id);
CREATE INDEX idx_products_sku ON products(tenant_id, sku);
CREATE INDEX idx_products_search ON products USING gin(to_tsvector('english', coalesce(name,'') || ' ' || coalesce(sku,'')));
```

---

## Table: warehouses

```sql
CREATE TABLE warehouses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(100) NOT NULL,
    code            VARCHAR(20),
    address         TEXT,
    city            VARCHAR(100),
    manager_id      UUID REFERENCES users(id),
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_warehouses_tenant ON warehouses(tenant_id);
```

---

## Table: stock

```sql
CREATE TABLE stock (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    product_id      UUID NOT NULL REFERENCES products(id),
    warehouse_id    UUID NOT NULL REFERENCES warehouses(id),
    quantity        INTEGER NOT NULL DEFAULT 0,
    reserved_qty    INTEGER DEFAULT 0,                    -- reserved for pending orders
    available_qty   INTEGER GENERATED ALWAYS AS (quantity - reserved_qty) STORED,
    last_counted_at TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, product_id, warehouse_id)
);
CREATE INDEX idx_stock_tenant ON stock(tenant_id);
CREATE INDEX idx_stock_product ON stock(product_id);
CREATE INDEX idx_stock_low ON stock(tenant_id) WHERE quantity <= 0;
```

---

## Table: stock_movements

```sql
CREATE TABLE stock_movements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    product_id      UUID NOT NULL REFERENCES products(id),
    warehouse_id    UUID NOT NULL REFERENCES warehouses(id),
    type            VARCHAR(20) NOT NULL,                 -- in, out, adjustment, transfer, return
    quantity        INTEGER NOT NULL,                      -- positive for in, negative for out
    reference_type  VARCHAR(30),                           -- sales_order, purchase_order, manual, ai_reorder
    reference_id    UUID,
    reason          TEXT,
    batch_number    VARCHAR(50),
    serial_number   VARCHAR(50),
    cost_price      DECIMAL(15,2),
    created_by      UUID REFERENCES users(id),
    is_ai_generated BOOLEAN DEFAULT false,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_movements_tenant ON stock_movements(tenant_id);
CREATE INDEX idx_movements_product ON stock_movements(product_id);
CREATE INDEX idx_movements_date ON stock_movements(tenant_id, created_at DESC);
```

---

## Table: suppliers

```sql
CREATE TABLE suppliers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    contact_person  VARCHAR(100),
    email           VARCHAR(255),
    phone           VARCHAR(50),
    address         TEXT,
    city            VARCHAR(100),
    state           VARCHAR(100),
    tax_id          VARCHAR(50),
    payment_terms   VARCHAR(50),                          -- net_30, net_60, advance
    lead_time_days  INTEGER,                              -- avg delivery days
    rating          DECIMAL(3,2),                          -- 1.00-5.00
    notes           TEXT,
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_suppliers_tenant ON suppliers(tenant_id);
```

---

## Table: supplier_products

```sql
CREATE TABLE supplier_products (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    supplier_id     UUID NOT NULL REFERENCES suppliers(id),
    product_id      UUID NOT NULL REFERENCES products(id),
    supplier_sku    VARCHAR(50),
    unit_price      DECIMAL(15,2) NOT NULL,
    min_order_qty   INTEGER DEFAULT 1,
    lead_time_days  INTEGER,
    is_preferred    BOOLEAN DEFAULT false,
    last_ordered_at TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, supplier_id, product_id)
);
```

---

## Summary: Inventory Tables

| Table | Purpose | Rows (per tenant) |
|---|---|---|
| categories | Product categorization | 10–100 |
| products | Product catalog | 50–10,000 |
| warehouses | Storage locations | 1–10 |
| stock | Current stock levels | 50–100,000 |
| stock_movements | Stock change history | 500–500,000 |
| suppliers | Vendor master data | 10–500 |
| supplier_products | Supplier-product pricing | 50–5,000 |

**Total Inventory Tables: 7**
