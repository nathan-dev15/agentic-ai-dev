# Koobrain — Finance Tables

**Version:** 1.0 | **Date:** July 20, 2026

---

## Table: expense_categories

```sql
CREATE TABLE expense_categories (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(100) NOT NULL,                -- Rent, Salaries, Marketing, Travel, Utilities
    parent_id       UUID REFERENCES expense_categories(id),
    is_system       BOOLEAN DEFAULT false,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

## Table: expenses

```sql
CREATE TABLE expenses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    category_id     UUID NOT NULL REFERENCES expense_categories(id),
    amount          DECIMAL(15,2) NOT NULL,
    currency        VARCHAR(10) DEFAULT 'INR',
    description     TEXT,
    vendor          VARCHAR(255),
    receipt_url     VARCHAR(500),
    expense_date    DATE NOT NULL,
    payment_method  VARCHAR(30),
    is_recurring    BOOLEAN DEFAULT false,
    is_ai_categorized BOOLEAN DEFAULT false,
    status          VARCHAR(20) DEFAULT 'recorded',       -- recorded, approved, rejected
    approved_by     UUID REFERENCES users(id),
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_expenses_tenant ON expenses(tenant_id);
CREATE INDEX idx_expenses_date ON expenses(tenant_id, expense_date DESC);
CREATE INDEX idx_expenses_category ON expenses(category_id);
```

## Table: ledger

```sql
CREATE TABLE ledger (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    account_name    VARCHAR(100) NOT NULL,
    type            VARCHAR(20) NOT NULL,                 -- income, expense, asset, liability
    description     TEXT,
    balance         DECIMAL(15,2) DEFAULT 0,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
```

## Table: transactions

```sql
CREATE TABLE transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    ledger_id       UUID NOT NULL REFERENCES ledger(id),
    type            VARCHAR(10) NOT NULL,                 -- debit, credit
    amount          DECIMAL(15,2) NOT NULL,
    reference_type  VARCHAR(30),                          -- invoice, payment, expense, salary
    reference_id    UUID,
    description     TEXT,
    transaction_date DATE NOT NULL,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_transactions_tenant ON transactions(tenant_id);
CREATE INDEX idx_transactions_date ON transactions(tenant_id, transaction_date DESC);
```

## Table: tax_rates

```sql
CREATE TABLE tax_rates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(50) NOT NULL,                 -- GST 5%, GST 12%, GST 18%, GST 28%
    rate            DECIMAL(5,2) NOT NULL,
    type            VARCHAR(20) DEFAULT 'gst',
    is_default      BOOLEAN DEFAULT false,
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

**Total Finance Tables: 5**
