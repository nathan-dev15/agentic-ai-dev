# Koobrain — Reports & Dashboard API

**Base URL:** `/api/v1`

---

## Dashboard

### GET /dashboard
```
Query: period=today|this_week|this_month|custom, date_from, date_to

Response: 200
{
    "revenue": { "total": 250000, "change_pct": 12, "period": "this_week" },
    "orders": { "total": 15, "change_pct": 8 },
    "quotations": { "sent": 22, "accepted": 8, "expiring_soon": 3 },
    "leads": { "new": 12, "hot": 5, "conversion_rate": 18.5 },
    "stock_alerts": { "low_stock": 8, "out_of_stock": 2 },
    "payments": { "received": 180000, "pending": 750000, "overdue": 250000 },
    "ai": { "tasks_today": 42, "cost_today": 15.00, "top_agent": "sales_ai" },
    "recent_activities": [ ... ]
}
```

---

## Reports

### GET /reports/sales
```
Query: period, date_from, date_to, group_by=product|customer|rep|month
Response: 200
{
    "total_revenue": 2500000, "total_orders": 120, "avg_order_value": 20833,
    "top_products": [...], "top_customers": [...], "top_reps": [...],
    "trend": [ { "period": "2026-07", "revenue": 250000, "orders": 15 } ]
}
```

### GET /reports/inventory
```
Query: warehouse_id
Response: 200
{
    "total_products": 500, "total_value": 5000000,
    "low_stock": [...], "dead_stock": [...],
    "top_selling": [...], "movement_summary": { "in": 5000, "out": 4200, "adjustments": 50 }
}
```

### GET /reports/finance
```
Query: period, date_from, date_to
Response: 200
{
    "revenue": 2500000, "expenses": 400000, "profit": 600000,
    "cash_flow": {...}, "receivables": 750000, "payables": 320000,
    "expense_breakdown": [ { "category": "Salaries", "amount": 200000 } ]
}
```

### GET /reports/ai
```
Query: period, agent_id
Response: 200
{
    "total_tasks": 1250, "success_rate": 94,
    "total_cost": 450.00, "cost_per_task": 0.36,
    "by_agent": [...], "by_model": [...],
    "roi": { "hours_saved": 320, "estimated_value": 160000 }
}
```

### POST /reports/export
```
Request: { "report": "sales", "format": "pdf|xlsx", "date_from": "...", "date_to": "..." }
Response: 200 { "download_url": "..." }
```

---

## API Response Standards

### Success Response
```json
{ "data": {...}, "meta": { "page": 1, "limit": 20, "total": 100 } }
```

### Error Response
```json
{
    "error": {
        "code": "VALIDATION_ERROR",
        "message": "Email is required",
        "details": [ { "field": "email", "message": "This field is required" } ]
    },
    "correlation_id": "corr_abc123"
}
```

### HTTP Status Codes
| Code | Meaning |
|---|---|
| 200 | Success |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict (duplicate) |
| 422 | Validation Error |
| 429 | Rate Limited |
| 500 | Server Error |

### Common Headers
```
Authorization: Bearer {token}
X-Tenant-ID: {tenant_uuid}
X-Correlation-ID: {correlation_uuid}
Content-Type: application/json
X-Request-ID: {unique_request_id}
```

### Pagination
```
GET /resource?page=1&limit=20&sort_by=created_at&sort_order=desc
```

### Filtering
```
GET /resource?status=active&search=kumar&date_from=2026-07-01&date_to=2026-07-31
```
