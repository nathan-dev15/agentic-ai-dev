# Koobrain — Database Overview & ER Diagram

**Version:** 1.0 | **Date:** July 20, 2026

---

## Complete Table Count

| Category | Tables | Document |
|---|---|---|
| Master Data | 11 | 01_Master_Tables.md |
| CRM | 6 | 02_CRM_Tables.md |
| Inventory | 7 | 03_Inventory_Tables.md |
| Sales | 6 | 04_Sales_Tables.md |
| Purchase | 4 | 05_Purchase_Tables.md |
| Finance | 5 | 06_Finance_Tables.md |
| AI | 6 | 07_AI_Tables.md |
| Logging | 10 | 08_Logging_Tables.md |
| Analytics | 2 | 09_Analytics_Tables.md |
| Notifications | 2 | 10_Notification_Tables.md |
| Settings & Platform | 4 | 11_Settings_Tables.md |
| **TOTAL** | **63** | |

---

## Core Entity Relationships

```
tenants (root)
├── companies (1:1)
├── branches (1:N)
├── departments (1:N)
├── roles (1:N)
│   └── role_permissions (N:N with permissions)
├── users (1:N)
│   ├── sessions (1:N)
│   └── notifications (1:N)
│
├── CRM
│   ├── customers (1:N)
│   │   ├── contacts (1:N)
│   │   ├── leads (1:N)
│   │   │   └── opportunities (1:N)
│   │   ├── activities (1:N)
│   │   └── follow_ups (1:N)
│   │
│   └── [customers feed into Sales]
│
├── Inventory
│   ├── categories (self-referencing hierarchy)
│   ├── products (1:N)
│   │   └── stock (per warehouse)
│   ├── warehouses (1:N)
│   ├── stock_movements (1:N)
│   ├── suppliers (1:N)
│   │   └── supplier_products (N:N with products)
│   │
│   └── [products feed into Sales + Purchase]
│
├── Sales
│   ├── quotations (1:N)
│   │   └── quotation_items (1:N, refs products)
│   ├── sales_orders (from quotations)
│   │   └── sales_order_items (1:N)
│   ├── invoices (from sales_orders)
│   └── payments (against invoices)
│
├── Purchase
│   ├── purchase_orders (1:N, refs suppliers)
│   │   └── purchase_order_items (1:N, refs products)
│   ├── goods_receipts (against POs)
│   └── vendor_invoices (from suppliers)
│
├── Finance
│   ├── expense_categories (self-referencing)
│   ├── expenses (1:N)
│   ├── ledger (1:N)
│   ├── transactions (against ledger)
│   └── tax_rates (1:N)
│
├── AI
│   ├── ai_agents (1:N)
│   ├── ai_conversations (1:N)
│   │   └── ai_messages (1:N)
│   ├── ai_tasks (1:N, refs agents)
│   ├── ai_memory (per entity)
│   └── ai_prompts (1:N)
│
├── Logging (10 tables)
│   ├── error_logs
│   ├── audit_logs
│   ├── api_logs
│   ├── login_logs
│   ├── ai_usage_logs
│   ├── job_logs
│   ├── notification_logs
│   ├── activity_logs
│   ├── security_logs
│   └── integration_logs
│
└── Settings & Platform
    ├── system_settings
    ├── feature_flags
    ├── subscriptions
    └── ai_provider_config
```

---

## Key Design Decisions

### 1. Multi-Tenancy: Row-Level Security
Every table has `tenant_id`. Every query includes `WHERE tenant_id = @current_tenant`.

```sql
-- Middleware enforces this on every query
CREATE POLICY tenant_isolation ON customers
    USING (tenant_id = current_setting('app.current_tenant')::UUID);
```

### 2. Correlation ID
Present in: error_logs, audit_logs, api_logs, ai_usage_logs, ai_tasks, job_logs, integration_logs, notification_logs, activity_logs.

```sql
-- Middleware generates and propagates
correlation_id VARCHAR(100)  -- format: "corr_{uuid}"
```

### 3. Soft Deletes
Critical tables use `is_active` or `status` instead of hard deletes:
- users.is_active
- products.is_active
- suppliers.is_active
- customers.status

### 4. Timestamps
Every table has `created_at TIMESTAMPTZ DEFAULT NOW()`. Mutable tables also have `updated_at`.

### 5. UUID Primary Keys
All primary keys are UUIDs (not auto-increment integers). Prevents ID prediction attacks and works across distributed systems.

### 6. JSONB for Flexible Data
Used for: settings, config, metadata, tool_calls, AI responses — where schema may evolve.

### 7. Indexing Strategy
- Every `tenant_id` column has an index
- Composite indexes for common queries: `(tenant_id, status)`, `(tenant_id, created_at DESC)`
- Full-text search indexes on customers and products
- Partial indexes for performance: `WHERE status = 'pending'`

---

## Migration Strategy

Using **Alembic** (Python) for migrations:

```
database/
├── migrations/
│   ├── versions/
│   │   ├── 001_create_tenants.py
│   │   ├── 002_create_master_tables.py
│   │   ├── 003_create_crm_tables.py
│   │   ├── 004_create_inventory_tables.py
│   │   ├── 005_create_sales_tables.py
│   │   ├── 006_create_purchase_tables.py
│   │   ├── 007_create_finance_tables.py
│   │   ├── 008_create_ai_tables.py
│   │   ├── 009_create_logging_tables.py
│   │   ├── 010_create_settings_tables.py
│   │   └── 011_seed_initial_data.py
│   └── env.py
├── seeds/
│   ├── roles_and_permissions.py
│   ├── expense_categories.py
│   └── tax_rates.py
└── schemas/
    └── (SQLAlchemy model files)
```

---

## Seed Data

### Default Roles
```
super_admin, tenant_admin, manager, employee, viewer
```

### Default Permissions (30+)
```
crm.create, crm.read, crm.update, crm.delete, crm.export
inventory.create, inventory.read, inventory.update, inventory.adjust
sales.create, sales.read, sales.approve, sales.export
finance.create, finance.read, finance.approve
ai.chat, ai.configure, ai.approve_actions
admin.manage_users, admin.manage_roles, admin.view_audit
```

### Default Expense Categories
```
Rent, Salaries, Marketing, Travel, Utilities, Office Supplies, Software, Insurance, Taxes, Miscellaneous
```

### Default Tax Rates (India GST)
```
GST 0% (Exempt), GST 5%, GST 12%, GST 18%, GST 28%
```

---

## Performance Estimates

| Table | Rows at 100 tenants | Rows at 1000 tenants | Index Size |
|---|---|---|---|
| customers | 100K | 1M | ~200MB |
| products | 50K | 500K | ~100MB |
| stock | 100K | 1M | ~150MB |
| quotations | 50K | 500K | ~100MB |
| ai_messages | 500K | 5M | ~1GB |
| ai_usage_logs | 1M | 10M | ~2GB |
| audit_logs | 2M | 20M | ~4GB |
| api_logs | 5M | 50M | ~10GB |

**Recommendation:** Partition api_logs and audit_logs by month after 1M rows.

---

**Database schema is complete. 63 tables across 11 categories.**

**Next step: docs/05_API/ — API Specifications**
