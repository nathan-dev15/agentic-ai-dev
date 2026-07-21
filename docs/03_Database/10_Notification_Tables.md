# Koobrain — Notification Tables

**Version:** 1.0 | **Date:** July 20, 2026

---

## Table: notification_preferences

```sql
CREATE TABLE notification_preferences (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    event_type      VARCHAR(50) NOT NULL,         -- low_stock, follow_up_due, payment_due, ai_action, new_lead
    email           BOOLEAN DEFAULT true,
    sms             BOOLEAN DEFAULT false,
    whatsapp        BOOLEAN DEFAULT false,
    push            BOOLEAN DEFAULT true,
    in_app          BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(user_id, event_type)
);
```

## Table: notifications

```sql
CREATE TABLE notifications (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    title           VARCHAR(255) NOT NULL,
    message         TEXT NOT NULL,
    type            VARCHAR(30) NOT NULL,          -- info, success, warning, error, ai_action
    entity_type     VARCHAR(50),
    entity_id       UUID,
    action_url      VARCHAR(500),
    is_read         BOOLEAN DEFAULT false,
    read_at         TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_notif_user ON notifications(user_id);
CREATE INDEX idx_notif_unread ON notifications(user_id) WHERE is_read = false;
```

**Total Notification Tables: 2**
