# Koobrain — Analytics & Settings Tables

**Version:** 1.0 | **Date:** July 20, 2026

---

## Table: dashboard_widgets

```sql
CREATE TABLE dashboard_widgets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    widget_type     VARCHAR(50) NOT NULL,         -- revenue_chart, lead_pipeline, stock_alerts, ai_usage, recent_quotations
    position        INTEGER DEFAULT 0,
    config          JSONB DEFAULT '{}',
    is_visible      BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

## Table: scheduled_reports

```sql
CREATE TABLE scheduled_reports (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(100) NOT NULL,
    report_type     VARCHAR(50) NOT NULL,         -- sales, inventory, finance, ai_usage
    schedule        VARCHAR(20) NOT NULL,          -- daily, weekly, monthly
    recipients      TEXT[] NOT NULL,
    filters         JSONB DEFAULT '{}',
    format          VARCHAR(10) DEFAULT 'pdf',
    is_active       BOOLEAN DEFAULT true,
    last_sent_at    TIMESTAMPTZ,
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

**Total Analytics Tables: 2**
