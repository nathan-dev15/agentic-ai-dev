# Koobrain — Multi-Tenant Architecture

**Version:** 1.0 | **Date:** July 20, 2026

---

## 1. Tenancy Model: Shared Database, Row-Level Isolation

```
┌─────────────────────────────────────────────────┐
│              SINGLE PostgreSQL DATABASE          │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │  customers table                         │   │
│  │  ┌─────────┬──────────┬────────────────┐ │   │
│  │  │tenant_id│ name     │ email          │ │   │
│  │  ├─────────┼──────────┼────────────────┤ │   │
│  │  │ AAA     │ Vikram   │ v@abc.com      │ │   │
│  │  │ AAA     │ Priya    │ p@xyz.com      │ │   │
│  │  │ BBB     │ Rahul    │ r@def.com      │ │   │
│  │  │ CCC     │ Meena    │ m@ghi.com      │ │   │
│  │  └─────────┴──────────┴────────────────┘ │   │
│  │                                           │   │
│  │  Tenant AAA sees: Vikram, Priya          │   │
│  │  Tenant BBB sees: Rahul                  │   │
│  │  Tenant CCC sees: Meena                  │   │
│  │  NEVER cross-visible                     │   │
│  └──────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

**Why shared database?**
- Simplest to manage for a solo founder
- No overhead of managing 1000 separate databases
- Easier migrations (one schema, one Alembic run)
- Cost-effective (one PostgreSQL instance)
- Can evolve to schema-per-tenant or DB-per-tenant later

---

## 2. Isolation Enforcement Layers

```
Layer 1: JWT Token
  → Token contains tenant_id
  → Extracted on every request
  → Cannot be forged (signed with secret)

Layer 2: Middleware
  → Sets tenant_id in request context
  → Sets PostgreSQL session variable for RLS

Layer 3: PostgreSQL Row-Level Security (RLS)
  → Database enforces tenant isolation
  → Even if app code has bugs, DB prevents cross-tenant access

Layer 4: ORM Query Filter
  → Every SQLAlchemy query auto-filters by tenant_id
  → Belt-and-suspenders with RLS
```

---

## 3. Implementation

### PostgreSQL Row-Level Security

```sql
-- Enable RLS on every tenant-scoped table
ALTER TABLE customers ENABLE ROW LEVEL SECURITY;
ALTER TABLE products ENABLE ROW LEVEL SECURITY;
ALTER TABLE quotations ENABLE ROW LEVEL SECURITY;
-- ... repeat for all 50+ tables

-- Create policy: users can only see their tenant's data
CREATE POLICY tenant_isolation_customers ON customers
    USING (tenant_id = current_setting('app.current_tenant')::UUID);

CREATE POLICY tenant_isolation_products ON products
    USING (tenant_id = current_setting('app.current_tenant')::UUID);

-- For Super Admin: bypass RLS
CREATE ROLE super_admin_role;
ALTER TABLE customers FORCE ROW LEVEL SECURITY;
GRANT ALL ON customers TO super_admin_role;
```

### FastAPI Middleware

```python
class TenantMiddleware:
    async def __call__(self, request: Request, call_next):
        # Extract tenant from JWT
        token = request.headers.get("Authorization", "").replace("Bearer ", "")
        payload = decode_jwt(token)
        tenant_id = payload.get("tenant_id")
        
        if not tenant_id:
            return JSONResponse(status_code=401, content={"error": "No tenant context"})
        
        # Verify tenant is active
        tenant = await get_tenant(tenant_id)
        if not tenant or tenant.status != "active":
            return JSONResponse(status_code=403, content={"error": "Tenant suspended"})
        
        # Set in request state
        request.state.tenant_id = tenant_id
        request.state.tenant = tenant
        
        # Set PostgreSQL session variable for RLS
        db = request.state.db
        await db.execute(text(f"SET app.current_tenant = '{tenant_id}'"))
        
        response = await call_next(request)
        return response
```

### SQLAlchemy Auto-Filter

```python
class TenantQuery(Query):
    """Auto-filters all queries by tenant_id"""
    
    def get(self, ident):
        obj = super().get(ident)
        if obj and hasattr(obj, 'tenant_id'):
            if obj.tenant_id != g.tenant_id:
                return None  # Prevent cross-tenant access
        return obj
    
    def __iter__(self):
        # Auto-add WHERE tenant_id = current_tenant
        return super().filter_by(tenant_id=g.tenant_id).__iter__()
```

---

## 4. Tenant Lifecycle

```
CREATION:
  1. Super Admin creates tenant via /admin/tenants
  2. System creates: tenants row + companies row
  3. System creates: default roles (tenant_admin, manager, employee, viewer)
  4. System creates: default permissions
  5. System creates: default settings (currency, timezone, tax rates)
  6. System creates: default expense categories
  7. Admin user invited via email
  8. Tenant status = 'active'

ONBOARDING:
  1. Admin logs in → Onboarding wizard
  2. Step 1: Company profile (name, logo, address, GST)
  3. Step 2: Add first products (or import CSV)
  4. Step 3: Add first customers (or import CSV)
  5. Step 4: Enable AI employees
  6. Step 5: Invite team members
  7. Onboarding complete → Dashboard

SUSPENSION:
  1. Super Admin suspends tenant (billing failure, TOS violation)
  2. Tenant status = 'suspended'
  3. All users see "Account suspended" screen
  4. Data remains intact (not deleted)
  5. API returns 403 for all tenant requests

DELETION:
  1. Super Admin initiates deletion
  2. 30-day grace period (can reactivate)
  3. After 30 days: all tenant data permanently deleted
  4. Cascade: all related rows across all tables
  5. Qdrant vectors deleted
  6. Files in MinIO/S3 deleted
```

---

## 5. Tenant-Specific Configuration

```python
TENANT_SETTINGS = {
    # General
    "company_name": "string",
    "currency": "INR",
    "timezone": "Asia/Kolkata",
    "date_format": "DD/MM/YYYY",
    "language": "en",
    
    # Sales
    "quotation_validity_days": 15,
    "quotation_prefix": "QT",
    "order_prefix": "SO",
    "invoice_prefix": "INV",
    "default_tax_rate": 18,
    "max_discount_without_approval": 10,
    "quotation_terms": "Payment within 30 days...",
    
    # Inventory
    "default_min_stock": 10,
    "default_reorder_point": 20,
    "dead_stock_days": 90,
    "low_stock_alert_enabled": True,
    
    # AI
    "ai_sales_enabled": True,
    "ai_inventory_enabled": False,
    "ai_finance_enabled": False,
    "ai_auto_followup": True,
    "ai_followup_frequency_days": 3,
    "ai_approval_threshold": 100000,
    "ai_model_preference": "auto",
    "ai_max_daily_cost": 500,
    
    # Notifications
    "email_notifications": True,
    "whatsapp_notifications": False,
    "daily_summary_email": True,
}
```

---

## 6. Data Isolation Verification

### Automated Tests

```python
async def test_tenant_isolation():
    """Verify Tenant A cannot access Tenant B data"""
    
    # Create data in Tenant A
    customer_a = await create_customer(tenant_id=TENANT_A, name="Customer A")
    
    # Try to access from Tenant B context
    set_current_tenant(TENANT_B)
    
    # Direct query should return None
    result = await get_customer(customer_a.id)
    assert result is None, "CRITICAL: Cross-tenant data access!"
    
    # List query should not include Tenant A data
    customers = await list_customers()
    tenant_a_ids = [c.id for c in customers if c.tenant_id == TENANT_A]
    assert len(tenant_a_ids) == 0, "CRITICAL: Tenant A data visible to Tenant B!"

async def test_rls_enforcement():
    """Verify RLS blocks direct SQL cross-tenant access"""
    
    set_current_tenant(TENANT_B)
    
    # Even raw SQL should be filtered by RLS
    result = await db.execute(text("SELECT * FROM customers"))
    rows = result.fetchall()
    
    for row in rows:
        assert row.tenant_id == TENANT_B, "CRITICAL: RLS not enforcing!"
```

---

## 7. Performance Considerations

### Indexing Strategy

```sql
-- Every table: composite index on (tenant_id, primary_lookup)
CREATE INDEX idx_customers_tenant_name ON customers(tenant_id, first_name, last_name);
CREATE INDEX idx_products_tenant_sku ON products(tenant_id, sku);
CREATE INDEX idx_quotations_tenant_status ON quotations(tenant_id, status);
CREATE INDEX idx_stock_tenant_product ON stock(tenant_id, product_id);

-- Prevents full table scans across all tenants
-- Query: SELECT * FROM customers WHERE tenant_id = X AND first_name LIKE 'V%'
-- Uses index, scans only Tenant X data
```

### Connection Pooling

```python
# Each tenant shares the connection pool
# Pool size based on concurrent tenants, not total tenants
DATABASE_POOL_SIZE = 20          # connections in pool
DATABASE_MAX_OVERFLOW = 30       # extra connections allowed
DATABASE_POOL_TIMEOUT = 30       # seconds to wait for connection

# At 100 tenants with avg 5 concurrent users each:
# ~50 concurrent DB connections needed (well within pool)
```

### Query Performance by Scale

| Tenants | Rows per table | Query time (indexed) | Query time (unindexed) |
|---|---|---|---|
| 10 | 10K | < 5ms | 50ms |
| 100 | 100K | < 10ms | 500ms |
| 1,000 | 1M | < 20ms | 5s |
| 10,000 | 10M | < 50ms | 50s+ |

**Takeaway:** Indexes on tenant_id are critical. Without them, performance degrades linearly.

---

## 8. Future Evolution

```
PHASE 1 (MVP): Shared DB + RLS
  ├── Simple to manage
  ├── All tenants in one database
  └── RLS ensures isolation

PHASE 2 (100+ tenants): Schema-per-tenant (optional)
  ├── Each tenant gets own PostgreSQL schema
  ├── Better isolation for enterprise customers
  └── Slightly more complex migrations

PHASE 3 (1000+ tenants): Shard by region
  ├── India DB, SEA DB, Global DB
  ├── Data residency compliance
  └── Lower latency per region

PHASE 4 (Enterprise): Dedicated DB
  ├── Enterprise customers get their own database
  ├── Full isolation, custom backup schedules
  └── Premium pricing justifies cost
```
