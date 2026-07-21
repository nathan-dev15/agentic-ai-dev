# Koobrain — Settings & Platform Tables

**Version:** 1.0 | **Date:** July 20, 2026

---

## Table: system_settings

```sql
CREATE TABLE system_settings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    key             VARCHAR(100) NOT NULL,
    value           TEXT,
    type            VARCHAR(20) DEFAULT 'string', -- string, number, boolean, json
    category        VARCHAR(50),                   -- general, sales, inventory, finance, ai, notifications
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, key)
);
```

## Table: feature_flags

```sql
CREATE TABLE feature_flags (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID REFERENCES tenants(id),   -- NULL = global
    feature         VARCHAR(100) NOT NULL,
    is_enabled      BOOLEAN DEFAULT false,
    config          JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
```

## Table: subscriptions

```sql
CREATE TABLE subscriptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    plan            VARCHAR(20) NOT NULL,           -- free, starter, professional, enterprise
    status          VARCHAR(20) DEFAULT 'active',   -- active, cancelled, expired, past_due
    amount          DECIMAL(15,2),
    currency        VARCHAR(10) DEFAULT 'INR',
    billing_cycle   VARCHAR(10) DEFAULT 'monthly',
    starts_at       TIMESTAMPTZ NOT NULL,
    expires_at      TIMESTAMPTZ,
    cancelled_at    TIMESTAMPTZ,
    payment_gateway VARCHAR(30),                    -- razorpay, stripe
    gateway_sub_id  VARCHAR(255),
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
```

## Table: ai_provider_config

```sql
CREATE TABLE ai_provider_config (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider        VARCHAR(30) NOT NULL,           -- openai, anthropic, google, openrouter
    api_key_encrypted VARCHAR(500) NOT NULL,
    models          JSONB NOT NULL,                 -- available models and pricing
    is_active       BOOLEAN DEFAULT true,
    priority        INTEGER DEFAULT 0,              -- routing priority
    rate_limit      INTEGER,
    monthly_budget  DECIMAL(15,2),
    current_spend   DECIMAL(15,2) DEFAULT 0,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
```

**Total Settings Tables: 4**
