# Koobrain — Purchase Tables

**Version:** 1.0 | **Date:** July 20, 2026

---

## Table: purchase_orders

```sql
CREATE TABLE purchase_orders (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    po_number       VARCHAR(20) NOT NULL,
    supplier_id     UUID NOT NULL REFERENCES suppliers(id),
    subtotal        DECIMAL(15,2) NOT NULL,
    tax_amount      DECIMAL(15,2) DEFAULT 0,
    total           DECIMAL(15,2) NOT NULL,
    status          VARCHAR(20) DEFAULT 'draft',          -- draft, sent, confirmed, received, cancelled
    expected_date   DATE,
    notes           TEXT,
    is_ai_generated BOOLEAN DEFAULT false,
    approved_by     UUID REFERENCES users(id),
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, po_number)
);
CREATE INDEX idx_po_tenant ON purchase_orders(tenant_id);
```

## Table: purchase_order_items

```sql
CREATE TABLE purchase_order_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    po_id           UUID NOT NULL REFERENCES purchase_orders(id) ON DELETE CASCADE,
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    product_id      UUID NOT NULL REFERENCES products(id),
    quantity        DECIMAL(15,3) NOT NULL,
    unit_price      DECIMAL(15,2) NOT NULL,
    line_total      DECIMAL(15,2) NOT NULL,
    received_qty    DECIMAL(15,3) DEFAULT 0,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

## Table: goods_receipts

```sql
CREATE TABLE goods_receipts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    receipt_number  VARCHAR(20) NOT NULL,
    po_id           UUID NOT NULL REFERENCES purchase_orders(id),
    supplier_id     UUID NOT NULL REFERENCES suppliers(id),
    warehouse_id    UUID NOT NULL REFERENCES warehouses(id),
    received_date   DATE NOT NULL,
    notes           TEXT,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, receipt_number)
);
```

## Table: vendor_invoices

```sql
CREATE TABLE vendor_invoices (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    invoice_number  VARCHAR(50) NOT NULL,
    supplier_id     UUID NOT NULL REFERENCES suppliers(id),
    po_id           UUID REFERENCES purchase_orders(id),
    amount          DECIMAL(15,2) NOT NULL,
    tax_amount      DECIMAL(15,2) DEFAULT 0,
    total           DECIMAL(15,2) NOT NULL,
    status          VARCHAR(20) DEFAULT 'unpaid',
    due_date        DATE,
    paid_at         TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_vinvoices_tenant ON vendor_invoices(tenant_id);
```

**Total Purchase Tables: 4**
