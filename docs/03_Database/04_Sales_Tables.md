# Koobrain — Sales Tables

**Version:** 1.0 | **Date:** July 20, 2026

---

## Table: quotations

```sql
CREATE TABLE quotations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    quotation_number VARCHAR(20) NOT NULL,
    customer_id     UUID NOT NULL REFERENCES customers(id),
    subject         VARCHAR(255),
    subtotal        DECIMAL(15,2) NOT NULL DEFAULT 0,
    discount_type   VARCHAR(10),                          -- percentage, fixed
    discount_value  DECIMAL(15,2) DEFAULT 0,
    tax_amount      DECIMAL(15,2) DEFAULT 0,
    total           DECIMAL(15,2) NOT NULL DEFAULT 0,
    currency        VARCHAR(10) DEFAULT 'INR',
    status          VARCHAR(20) DEFAULT 'draft',          -- draft, sent, viewed, accepted, rejected, expired
    valid_until     DATE,
    terms           TEXT,
    notes           TEXT,
    pdf_url         VARCHAR(500),
    is_ai_generated BOOLEAN DEFAULT false,
    ai_agent_id     UUID,
    sent_at         TIMESTAMPTZ,
    viewed_at       TIMESTAMPTZ,
    responded_at    TIMESTAMPTZ,
    assigned_to     UUID REFERENCES users(id),
    approved_by     UUID REFERENCES users(id),
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, quotation_number)
);
CREATE INDEX idx_quotations_tenant ON quotations(tenant_id);
CREATE INDEX idx_quotations_customer ON quotations(customer_id);
CREATE INDEX idx_quotations_status ON quotations(tenant_id, status);
CREATE INDEX idx_quotations_expiry ON quotations(tenant_id, valid_until) WHERE status = 'sent';
```

## Table: quotation_items

```sql
CREATE TABLE quotation_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    quotation_id    UUID NOT NULL REFERENCES quotations(id) ON DELETE CASCADE,
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    product_id      UUID NOT NULL REFERENCES products(id),
    description     VARCHAR(255),
    quantity        DECIMAL(15,3) NOT NULL,
    unit_price      DECIMAL(15,2) NOT NULL,
    discount_pct    DECIMAL(5,2) DEFAULT 0,
    tax_rate        DECIMAL(5,2) DEFAULT 0,
    line_total      DECIMAL(15,2) NOT NULL,
    sort_order      INTEGER DEFAULT 0,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_qitems_quotation ON quotation_items(quotation_id);
```

## Table: sales_orders

```sql
CREATE TABLE sales_orders (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    order_number    VARCHAR(20) NOT NULL,
    customer_id     UUID NOT NULL REFERENCES customers(id),
    quotation_id    UUID REFERENCES quotations(id),
    subtotal        DECIMAL(15,2) NOT NULL,
    tax_amount      DECIMAL(15,2) DEFAULT 0,
    total           DECIMAL(15,2) NOT NULL,
    status          VARCHAR(20) DEFAULT 'confirmed',      -- confirmed, processing, shipped, delivered, cancelled
    delivery_date   DATE,
    shipping_address TEXT,
    notes           TEXT,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, order_number)
);
CREATE INDEX idx_orders_tenant ON sales_orders(tenant_id);
CREATE INDEX idx_orders_customer ON sales_orders(customer_id);
```

## Table: sales_order_items

```sql
CREATE TABLE sales_order_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id        UUID NOT NULL REFERENCES sales_orders(id) ON DELETE CASCADE,
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    product_id      UUID NOT NULL REFERENCES products(id),
    quantity        DECIMAL(15,3) NOT NULL,
    unit_price      DECIMAL(15,2) NOT NULL,
    tax_rate        DECIMAL(5,2) DEFAULT 0,
    line_total      DECIMAL(15,2) NOT NULL,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

## Table: invoices

```sql
CREATE TABLE invoices (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    invoice_number  VARCHAR(20) NOT NULL,
    customer_id     UUID NOT NULL REFERENCES customers(id),
    order_id        UUID REFERENCES sales_orders(id),
    subtotal        DECIMAL(15,2) NOT NULL,
    tax_amount      DECIMAL(15,2) DEFAULT 0,
    total           DECIMAL(15,2) NOT NULL,
    paid_amount     DECIMAL(15,2) DEFAULT 0,
    balance         DECIMAL(15,2) GENERATED ALWAYS AS (total - paid_amount) STORED,
    status          VARCHAR(20) DEFAULT 'unpaid',         -- unpaid, partial, paid, overdue, cancelled
    due_date        DATE NOT NULL,
    paid_at         TIMESTAMPTZ,
    notes           TEXT,
    pdf_url         VARCHAR(500),
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, invoice_number)
);
CREATE INDEX idx_invoices_tenant ON invoices(tenant_id);
CREATE INDEX idx_invoices_overdue ON invoices(tenant_id, due_date) WHERE status IN ('unpaid', 'partial');
```

## Table: payments

```sql
CREATE TABLE payments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    invoice_id      UUID NOT NULL REFERENCES invoices(id),
    customer_id     UUID NOT NULL REFERENCES customers(id),
    amount          DECIMAL(15,2) NOT NULL,
    method          VARCHAR(30),                          -- cash, bank_transfer, upi, cheque, card, online
    reference_number VARCHAR(100),
    payment_date    DATE NOT NULL,
    notes           TEXT,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_payments_tenant ON payments(tenant_id);
CREATE INDEX idx_payments_invoice ON payments(invoice_id);
```

**Total Sales Tables: 6**
