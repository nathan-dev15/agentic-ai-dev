# Koobrain — CRM Tables

**Version:** 1.0  
**Date:** July 20, 2026

---

## Table: customers

```sql
CREATE TABLE customers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    company_name    VARCHAR(255),
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100),
    email           VARCHAR(255),
    phone           VARCHAR(50),
    mobile          VARCHAR(50),
    address_line1   VARCHAR(255),
    address_line2   VARCHAR(255),
    city            VARCHAR(100),
    state           VARCHAR(100),
    country         VARCHAR(100) DEFAULT 'India',
    postal_code     VARCHAR(20),
    tax_id          VARCHAR(50),
    website         VARCHAR(255),
    industry        VARCHAR(100),
    source          VARCHAR(50),              -- website, referral, cold_call, social_media, advertisement
    tags            TEXT[],                    -- array of tags for segmentation
    notes           TEXT,
    assigned_to     UUID REFERENCES users(id),
    ai_score        INTEGER DEFAULT 0,         -- AI lead score 0-100
    ai_score_reason TEXT,                      -- AI explanation for score
    status          VARCHAR(20) DEFAULT 'active',  -- active, inactive, blacklisted
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_customers_tenant ON customers(tenant_id);
CREATE INDEX idx_customers_email ON customers(tenant_id, email);
CREATE INDEX idx_customers_assigned ON customers(assigned_to);
CREATE INDEX idx_customers_score ON customers(tenant_id, ai_score DESC);
CREATE INDEX idx_customers_search ON customers USING gin(to_tsvector('english', coalesce(first_name,'') || ' ' || coalesce(last_name,'') || ' ' || coalesce(company_name,'')));
```

---

## Table: leads

```sql
CREATE TABLE leads (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    customer_id     UUID NOT NULL REFERENCES customers(id),
    title           VARCHAR(255) NOT NULL,          -- "500 units of Product X"
    stage           VARCHAR(50) DEFAULT 'new',       -- new, contacted, qualified, proposal, negotiation, won, lost
    deal_value      DECIMAL(15,2),
    currency        VARCHAR(10) DEFAULT 'INR',
    probability     INTEGER DEFAULT 0,               -- 0-100%
    expected_close  DATE,
    actual_close    DATE,
    loss_reason     VARCHAR(255),
    source          VARCHAR(50),
    assigned_to     UUID REFERENCES users(id),
    ai_score        INTEGER DEFAULT 0,
    ai_recommendation TEXT,
    priority        VARCHAR(10) DEFAULT 'medium',    -- low, medium, high, urgent
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_leads_tenant ON leads(tenant_id);
CREATE INDEX idx_leads_stage ON leads(tenant_id, stage);
CREATE INDEX idx_leads_assigned ON leads(assigned_to);
CREATE INDEX idx_leads_score ON leads(tenant_id, ai_score DESC);
```

---

## Table: opportunities

```sql
CREATE TABLE opportunities (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    lead_id         UUID REFERENCES leads(id),
    customer_id     UUID NOT NULL REFERENCES customers(id),
    title           VARCHAR(255) NOT NULL,
    value           DECIMAL(15,2) NOT NULL,
    stage           VARCHAR(50) DEFAULT 'discovery',  -- discovery, proposal, review, closed_won, closed_lost
    probability     INTEGER DEFAULT 50,
    expected_close  DATE,
    notes           TEXT,
    assigned_to     UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_opportunities_tenant ON opportunities(tenant_id);
```

---

## Table: activities

```sql
CREATE TABLE activities (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    customer_id     UUID NOT NULL REFERENCES customers(id),
    lead_id         UUID REFERENCES leads(id),
    type            VARCHAR(30) NOT NULL,              -- call, email, meeting, note, whatsapp, task
    subject         VARCHAR(255),
    description     TEXT,
    outcome         VARCHAR(50),                       -- completed, no_answer, rescheduled, interested, not_interested
    duration_mins   INTEGER,
    scheduled_at    TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    is_ai_generated BOOLEAN DEFAULT false,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_activities_tenant ON activities(tenant_id);
CREATE INDEX idx_activities_customer ON activities(customer_id);
CREATE INDEX idx_activities_lead ON activities(lead_id);
```

---

## Table: follow_ups

```sql
CREATE TABLE follow_ups (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    customer_id     UUID NOT NULL REFERENCES customers(id),
    lead_id         UUID REFERENCES leads(id),
    quotation_id    UUID,                              -- REFERENCES quotations(id)
    type            VARCHAR(30) NOT NULL,              -- email, whatsapp, call, sms
    subject         VARCHAR(255),
    message         TEXT,
    status          VARCHAR(20) DEFAULT 'pending',     -- pending, sent, failed, cancelled
    scheduled_at    TIMESTAMPTZ NOT NULL,
    sent_at         TIMESTAMPTZ,
    is_ai_generated BOOLEAN DEFAULT false,
    ai_agent_id     UUID,
    retry_count     INTEGER DEFAULT 0,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_followups_tenant ON follow_ups(tenant_id);
CREATE INDEX idx_followups_scheduled ON follow_ups(tenant_id, scheduled_at) WHERE status = 'pending';
CREATE INDEX idx_followups_customer ON follow_ups(customer_id);
```

---

## Table: contacts

```sql
CREATE TABLE contacts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    customer_id     UUID NOT NULL REFERENCES customers(id),
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100),
    email           VARCHAR(255),
    phone           VARCHAR(50),
    designation     VARCHAR(100),
    is_primary      BOOLEAN DEFAULT false,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_contacts_customer ON contacts(customer_id);
```

---

## Summary: CRM Tables

| Table | Purpose | Rows (per tenant estimate) |
|---|---|---|
| customers | Customer master data | 100–10,000 |
| leads | Sales pipeline tracking | 50–5,000 |
| opportunities | Deal tracking | 20–2,000 |
| activities | Interaction history | 500–50,000 |
| follow_ups | Scheduled/sent follow-ups | 200–20,000 |
| contacts | Multiple contacts per customer | 200–20,000 |

**Total CRM Tables: 6**
