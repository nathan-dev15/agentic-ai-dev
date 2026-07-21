# Koobrain — Master Tables

**Version:** 1.0  
**Date:** July 20, 2026

---

## Table: tenants

The root table. Every other table references this.

```sql
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) UNIQUE NOT NULL,
    domain          VARCHAR(255),
    logo_url        VARCHAR(500),
    status          VARCHAR(20) DEFAULT 'active',       -- active, suspended, deleted
    plan            VARCHAR(20) DEFAULT 'free',          -- free, starter, professional, enterprise
    plan_expires_at TIMESTAMPTZ,
    settings        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
```

---

## Table: companies

Company profile per tenant.

```sql
CREATE TABLE companies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(255) NOT NULL,
    legal_name      VARCHAR(255),
    industry        VARCHAR(100),
    website         VARCHAR(255),
    email           VARCHAR(255),
    phone           VARCHAR(50),
    address_line1   VARCHAR(255),
    address_line2   VARCHAR(255),
    city            VARCHAR(100),
    state           VARCHAR(100),
    country         VARCHAR(100) DEFAULT 'India',
    postal_code     VARCHAR(20),
    tax_id          VARCHAR(50),                          -- GSTIN for India
    logo_url        VARCHAR(500),
    currency        VARCHAR(10) DEFAULT 'INR',
    timezone        VARCHAR(50) DEFAULT 'Asia/Kolkata',
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id)
);
```

---

## Table: branches

Multiple branches per company.

```sql
CREATE TABLE branches (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    company_id      UUID NOT NULL REFERENCES companies(id),
    name            VARCHAR(255) NOT NULL,
    code            VARCHAR(20),
    address         TEXT,
    city            VARCHAR(100),
    state           VARCHAR(100),
    phone           VARCHAR(50),
    is_headquarters BOOLEAN DEFAULT false,
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_branches_tenant ON branches(tenant_id);
```

---

## Table: departments

```sql
CREATE TABLE departments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(100) NOT NULL,                -- Sales, Operations, Finance, HR
    description     TEXT,
    head_user_id    UUID,                                  -- department head
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_departments_tenant ON departments(tenant_id);
```

---

## Table: roles

```sql
CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID REFERENCES tenants(id),           -- NULL = system role
    name            VARCHAR(50) NOT NULL,                   -- super_admin, tenant_admin, manager, employee, viewer
    display_name    VARCHAR(100) NOT NULL,
    description     TEXT,
    is_system       BOOLEAN DEFAULT false,                  -- system roles can't be deleted
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
```

---

## Table: permissions

```sql
CREATE TABLE permissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    module          VARCHAR(50) NOT NULL,                   -- crm, inventory, sales, finance, ai, admin
    action          VARCHAR(50) NOT NULL,                   -- create, read, update, delete, export, approve
    description     VARCHAR(255),
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Example data:
-- ('crm', 'create', 'Create customers and leads')
-- ('crm', 'read', 'View customers and leads')
-- ('sales', 'approve', 'Approve discounts above threshold')
-- ('ai', 'configure', 'Configure AI employee settings')
```

---

## Table: role_permissions

```sql
CREATE TABLE role_permissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    permission_id   UUID NOT NULL REFERENCES permissions(id) ON DELETE CASCADE,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(role_id, permission_id)
);
```

---

## Table: users

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    email           VARCHAR(255) NOT NULL,
    password_hash   VARCHAR(255) NOT NULL,
    first_name      VARCHAR(100) NOT NULL,
    last_name       VARCHAR(100),
    phone           VARCHAR(50),
    avatar_url      VARCHAR(500),
    role_id         UUID NOT NULL REFERENCES roles(id),
    department_id   UUID REFERENCES departments(id),
    branch_id       UUID REFERENCES branches(id),
    is_active       BOOLEAN DEFAULT true,
    is_verified     BOOLEAN DEFAULT false,
    mfa_enabled     BOOLEAN DEFAULT false,
    mfa_secret      VARCHAR(255),
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, email)
);
CREATE INDEX idx_users_tenant ON users(tenant_id);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role_id);
```

---

## Table: sessions

```sql
CREATE TABLE sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    token_hash      VARCHAR(255) NOT NULL,
    refresh_token_hash VARCHAR(255),
    ip_address      VARCHAR(50),
    user_agent      TEXT,
    device          VARCHAR(100),
    browser         VARCHAR(100),
    os              VARCHAR(100),
    location        VARCHAR(255),
    expires_at      TIMESTAMPTZ NOT NULL,
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_sessions_user ON sessions(user_id);
CREATE INDEX idx_sessions_token ON sessions(token_hash);
```

---

## Table: password_resets

```sql
CREATE TABLE password_resets (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    token_hash      VARCHAR(255) NOT NULL,
    expires_at      TIMESTAMPTZ NOT NULL,
    used_at         TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

---

## Table: user_invitations

```sql
CREATE TABLE user_invitations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    email           VARCHAR(255) NOT NULL,
    role_id         UUID NOT NULL REFERENCES roles(id),
    invited_by      UUID NOT NULL REFERENCES users(id),
    token_hash      VARCHAR(255) NOT NULL,
    status          VARCHAR(20) DEFAULT 'pending',         -- pending, accepted, expired
    expires_at      TIMESTAMPTZ NOT NULL,
    accepted_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

---

## Summary: Master Tables

| Table | Purpose | Row Count Estimate (per tenant) |
|---|---|---|
| tenants | Platform-level tenant registry | 1 per customer |
| companies | Company profile | 1 per tenant |
| branches | Office/warehouse locations | 1–10 |
| departments | Organizational units | 3–10 |
| roles | Access control roles | 5–10 |
| permissions | Granular action permissions | 30–50 (shared) |
| role_permissions | Role-to-permission mapping | 50–200 |
| users | All platform users | 5–500 |
| sessions | Active login sessions | 5–50 active |
| password_resets | Password reset tokens | Low volume |
| user_invitations | Pending invitations | Low volume |

**Total Master Tables: 11**
