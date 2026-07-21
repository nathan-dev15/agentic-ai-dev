# Koobrain — Logging Tables

**Version:** 1.0 | **Date:** July 20, 2026

> **CRITICAL:** These tables are the backbone of observability. Every table includes tenant_id and correlation_id for full request tracing.

---

## Table: error_logs

```sql
CREATE TABLE error_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID REFERENCES tenants(id),
    user_id         UUID REFERENCES users(id),
    correlation_id  VARCHAR(100) NOT NULL,
    module          VARCHAR(50),
    page            VARCHAR(255),
    api_endpoint    VARCHAR(255),
    method          VARCHAR(10),
    request_body    JSONB,
    response_body   JSONB,
    status_code     INTEGER,
    error_message   TEXT,
    stack_trace     TEXT,
    exception_type  VARCHAR(255),
    inner_exception TEXT,
    browser         VARCHAR(100),
    device          VARCHAR(100),
    os              VARCHAR(100),
    ip_address      VARCHAR(50),
    severity        VARCHAR(10) DEFAULT 'error',          -- info, warning, error, critical
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_errors_tenant ON error_logs(tenant_id);
CREATE INDEX idx_errors_correlation ON error_logs(correlation_id);
CREATE INDEX idx_errors_date ON error_logs(created_at DESC);
CREATE INDEX idx_errors_severity ON error_logs(severity) WHERE severity IN ('error', 'critical');
```

## Table: audit_logs

```sql
CREATE TABLE audit_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID REFERENCES users(id),
    correlation_id  VARCHAR(100),
    table_name      VARCHAR(100) NOT NULL,
    record_id       UUID NOT NULL,
    action          VARCHAR(10) NOT NULL,                 -- CREATE, UPDATE, DELETE
    old_value       JSONB,
    new_value       JSONB,
    changed_fields  TEXT[],
    ip_address      VARCHAR(50),
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_audit_tenant ON audit_logs(tenant_id);
CREATE INDEX idx_audit_table ON audit_logs(table_name, record_id);
CREATE INDEX idx_audit_date ON audit_logs(tenant_id, created_at DESC);
```

## Table: api_logs

```sql
CREATE TABLE api_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID REFERENCES tenants(id),
    user_id         UUID REFERENCES users(id),
    correlation_id  VARCHAR(100) NOT NULL,
    request_url     VARCHAR(500) NOT NULL,
    method          VARCHAR(10) NOT NULL,
    request_headers JSONB,
    request_body    JSONB,
    response_status INTEGER,
    response_body   JSONB,
    execution_ms    INTEGER,
    ip_address      VARCHAR(50),
    user_agent      TEXT,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_api_date ON api_logs(created_at DESC);
CREATE INDEX idx_api_correlation ON api_logs(correlation_id);
CREATE INDEX idx_api_slow ON api_logs(execution_ms DESC) WHERE execution_ms > 1000;
```

## Table: login_logs

```sql
CREATE TABLE login_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID REFERENCES tenants(id),
    user_id         UUID REFERENCES users(id),
    email           VARCHAR(255),
    status          VARCHAR(20) NOT NULL,                 -- success, failed, locked, mfa_required
    browser         VARCHAR(100),
    device          VARCHAR(100),
    os              VARCHAR(100),
    ip_address      VARCHAR(50),
    location        VARCHAR(255),
    login_at        TIMESTAMPTZ DEFAULT NOW(),
    logout_at       TIMESTAMPTZ
);
CREATE INDEX idx_login_user ON login_logs(user_id);
CREATE INDEX idx_login_failed ON login_logs(email) WHERE status = 'failed';
```

## Table: ai_usage_logs

```sql
CREATE TABLE ai_usage_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID REFERENCES users(id),
    agent_id        UUID REFERENCES ai_agents(id),
    task_id         UUID REFERENCES ai_tasks(id),
    correlation_id  VARCHAR(100),
    provider        VARCHAR(30) NOT NULL,                 -- openai, anthropic, google, openrouter
    model           VARCHAR(50) NOT NULL,
    tokens_input    INTEGER NOT NULL,
    tokens_output   INTEGER NOT NULL,
    cost            DECIMAL(10,6) NOT NULL,
    latency_ms      INTEGER NOT NULL,
    prompt_preview  VARCHAR(500),
    is_cached       BOOLEAN DEFAULT false,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_aiusage_tenant ON ai_usage_logs(tenant_id);
CREATE INDEX idx_aiusage_date ON ai_usage_logs(tenant_id, created_at DESC);
CREATE INDEX idx_aiusage_cost ON ai_usage_logs(tenant_id, cost DESC);
```

## Table: job_logs

```sql
CREATE TABLE job_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID REFERENCES tenants(id),
    correlation_id  VARCHAR(100),
    job_name        VARCHAR(100) NOT NULL,
    job_type        VARCHAR(50),                          -- scheduled, triggered, ai_initiated
    status          VARCHAR(20) NOT NULL,                 -- queued, running, completed, failed
    input           JSONB,
    output          JSONB,
    error_message   TEXT,
    retry_count     INTEGER DEFAULT 0,
    max_retries     INTEGER DEFAULT 3,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    duration_ms     INTEGER,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_jobs_status ON job_logs(status) WHERE status IN ('queued', 'running');
```

## Table: notification_logs

```sql
CREATE TABLE notification_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID REFERENCES users(id),
    correlation_id  VARCHAR(100),
    channel         VARCHAR(20) NOT NULL,                 -- email, sms, whatsapp, push, in_app
    recipient       VARCHAR(255) NOT NULL,
    subject         VARCHAR(255),
    body_preview    VARCHAR(500),
    status          VARCHAR(20) NOT NULL,                 -- queued, sent, delivered, failed, bounced
    provider        VARCHAR(50),                          -- sendgrid, ses, twilio, whatsapp_api
    provider_id     VARCHAR(255),
    error_message   TEXT,
    sent_at         TIMESTAMPTZ,
    delivered_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_notif_tenant ON notification_logs(tenant_id);
CREATE INDEX idx_notif_status ON notification_logs(status) WHERE status = 'failed';
```

## Table: activity_logs

```sql
CREATE TABLE activity_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    correlation_id  VARCHAR(100),
    module          VARCHAR(50) NOT NULL,
    page            VARCHAR(100),
    action          VARCHAR(100) NOT NULL,                -- viewed_dashboard, created_quotation, exported_report
    entity_type     VARCHAR(50),
    entity_id       UUID,
    metadata        JSONB,
    ip_address      VARCHAR(50),
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_activity_tenant ON activity_logs(tenant_id);
CREATE INDEX idx_activity_user ON activity_logs(user_id);
CREATE INDEX idx_activity_date ON activity_logs(tenant_id, created_at DESC);
```

## Table: security_logs

```sql
CREATE TABLE security_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID REFERENCES tenants(id),
    user_id         UUID REFERENCES users(id),
    event_type      VARCHAR(50) NOT NULL,                 -- failed_login, unauthorized_access, permission_change, password_change, mfa_disable, suspicious_activity
    severity        VARCHAR(10) NOT NULL,                 -- low, medium, high, critical
    description     TEXT,
    ip_address      VARCHAR(50),
    user_agent      TEXT,
    metadata        JSONB,
    resolved        BOOLEAN DEFAULT false,
    resolved_by     UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_security_severity ON security_logs(severity) WHERE severity IN ('high', 'critical');
CREATE INDEX idx_security_unresolved ON security_logs(resolved) WHERE resolved = false;
```

## Table: integration_logs

```sql
CREATE TABLE integration_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    correlation_id  VARCHAR(100),
    integration     VARCHAR(50) NOT NULL,                 -- whatsapp, email, calendar, billing, crm_sync
    direction       VARCHAR(10) NOT NULL,                 -- inbound, outbound
    endpoint        VARCHAR(500),
    method          VARCHAR(10),
    request_body    JSONB,
    response_body   JSONB,
    status_code     INTEGER,
    status          VARCHAR(20) NOT NULL,                 -- success, failed, timeout
    latency_ms      INTEGER,
    error_message   TEXT,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_integration_tenant ON integration_logs(tenant_id);
CREATE INDEX idx_integration_failed ON integration_logs(status) WHERE status = 'failed';
```

**Total Logging Tables: 10**
