# Koobrain — Admin API

**Base URL:** `/api/v1/admin`  
**Auth:** Super Admin role required

---

## Tenants

### GET /admin/tenants
```
Query: status=active|suspended, plan, search, page, limit
Response: 200
{
    "data": [
        { "id": "uuid", "name": "KR Traders", "slug": "kr-traders", "plan": "starter",
          "status": "active", "users_count": 12, "ai_usage_cost": 280.00,
          "mrr": 8000, "created_at": "..." }
    ],
    "meta": {...},
    "summary": { "total": 45, "active": 42, "suspended": 3, "total_mrr": 285000 }
}
```

### POST /admin/tenants
### PUT /admin/tenants/{id}
### PUT /admin/tenants/{id}/suspend
### PUT /admin/tenants/{id}/activate
### DELETE /admin/tenants/{id}

---

## Platform Dashboard

### GET /admin/dashboard
```
Response: 200
{
    "tenants": { "total": 45, "active": 42, "new_this_month": 5 },
    "users": { "total": 520, "active_today": 180 },
    "revenue": { "mrr": 285000, "arr": 3420000, "growth_pct": 15 },
    "ai": { "total_cost_today": 450, "total_cost_month": 12500, "requests_today": 3200 },
    "health": { "api": "healthy", "database": "healthy", "queue": "healthy", "ai_providers": "healthy" }
}
```

---

## Plans & Billing

### GET /admin/plans
### PUT /admin/plans/{id}
### GET /admin/tenants/{id}/billing

---

## Feature Flags

### GET /admin/feature-flags
### PUT /admin/feature-flags/{id}
```
Request: { "tenant_id": "uuid", "feature": "ai_inventory", "is_enabled": true }
```

---

## AI Providers

### GET /admin/ai-providers
### PUT /admin/ai-providers/{id}
```
Request: { "provider": "anthropic", "is_active": true, "priority": 1, "monthly_budget": 50000 }
```

---

## Monitoring

### GET /admin/health
### GET /admin/logs?type=error|security&severity=critical
### GET /admin/audit?tenant_id={id}&date_from&date_to
