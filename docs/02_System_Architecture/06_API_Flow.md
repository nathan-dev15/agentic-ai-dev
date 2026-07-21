# Koobrain — API Flow & Standards

**Version:** 1.0 | **Date:** July 20, 2026

---

## 1. Request Lifecycle

```
INCOMING REQUEST
  │
  ▼
┌─────────────────────────────────────────────┐
│ 1. NGINX                                    │
│    ├── SSL termination                      │
│    ├── Rate limit check (by IP)             │
│    ├── Request size limit (10MB)            │
│    └── Forward to FastAPI                   │
└──────────────────┬──────────────────────────┘
                   ▼
┌─────────────────────────────────────────────┐
│ 2. MIDDLEWARE CHAIN (order matters)         │
│    ├── Correlation ID (generate/extract)    │
│    ├── Request Logger (start timer)         │
│    ├── JWT Auth (validate token)            │
│    ├── Tenant Resolver (set context + RLS)  │
│    ├── RBAC Check (verify permission)       │
│    └── Rate Limiter (per tenant, 100/min)   │
└──────────────────┬──────────────────────────┘
                   ▼
┌─────────────────────────────────────────────┐
│ 3. ENDPOINT (Controller)                    │
│    ├── Validate request (Pydantic schema)   │
│    ├── Call service layer                   │
│    └── Return response                      │
└──────────────────┬──────────────────────────┘
                   ▼
┌─────────────────────────────────────────────┐
│ 4. SERVICE LAYER                            │
│    ├── Business logic                       │
│    ├── Database queries (ORM)               │
│    ├── Cache check/set (Valkey)             │
│    ├── Queue async tasks (RabbitMQ)         │
│    └── Write audit log                      │
└──────────────────┬──────────────────────────┘
                   ▼
┌─────────────────────────────────────────────┐
│ 5. RESPONSE                                 │
│    ├── Serialize (Pydantic response model)  │
│    ├── Add Correlation ID header            │
│    ├── Log response (api_logs)              │
│    └── Send to client                       │
└─────────────────────────────────────────────┘
```

---

## 2. API Versioning

```
/api/v1/customers      ← current version
/api/v2/customers      ← future breaking changes

Strategy:
- v1 stays active until all clients migrate
- Minimum 6-month deprecation window
- Breaking changes only in new version
- Non-breaking additions (new fields) go in current version
```

---

## 3. URL Convention

```
GET    /api/v1/{resource}            ← List (paginated)
GET    /api/v1/{resource}/{id}       ← Get one
POST   /api/v1/{resource}            ← Create
PUT    /api/v1/{resource}/{id}       ← Update (full or partial)
DELETE /api/v1/{resource}/{id}       ← Delete (soft)

Nested resources:
GET    /api/v1/customers/{id}/activities     ← Customer's activities
GET    /api/v1/quotations/{id}/items         ← Quotation items

Actions:
POST   /api/v1/quotations/{id}/send          ← Send quotation
POST   /api/v1/quotations/{id}/convert       ← Convert to order
POST   /api/v1/ai/chat                       ← AI interaction
POST   /api/v1/reports/export                ← Generate report

Naming: plural nouns, lowercase, hyphens for multi-word (sales-orders)
```

---

## 4. Standard Response Formats

### Success (single item)
```json
{
    "data": { "id": "uuid", "name": "...", ... },
    "correlation_id": "corr_abc123"
}
```

### Success (list)
```json
{
    "data": [ ... ],
    "meta": {
        "page": 1,
        "limit": 20,
        "total": 156,
        "total_pages": 8
    },
    "correlation_id": "corr_abc123"
}
```

### Error
```json
{
    "error": {
        "code": "VALIDATION_ERROR",
        "message": "Email is required",
        "details": [
            { "field": "email", "message": "This field is required" },
            { "field": "phone", "message": "Invalid phone format" }
        ]
    },
    "correlation_id": "corr_abc123"
}
```

---

## 5. Query Parameters Standard

| Parameter | Example | Purpose |
|---|---|---|
| page | ?page=2 | Pagination page number |
| limit | ?limit=20 | Items per page (max 100) |
| search | ?search=kumar | Full-text search |
| sort_by | ?sort_by=created_at | Sort field |
| sort_order | ?sort_order=desc | asc or desc |
| status | ?status=active | Filter by status |
| date_from | ?date_from=2026-07-01 | Date range start |
| date_to | ?date_to=2026-07-31 | Date range end |
| fields | ?fields=id,name,email | Sparse fieldsets (future) |

---

## 6. Error Codes

| Code | HTTP | Meaning |
|---|---|---|
| AUTH_REQUIRED | 401 | No token or expired |
| INVALID_CREDENTIALS | 401 | Wrong email/password |
| FORBIDDEN | 403 | No permission for this action |
| TENANT_SUSPENDED | 403 | Tenant account suspended |
| NOT_FOUND | 404 | Resource doesn't exist |
| DUPLICATE | 409 | Resource already exists |
| VALIDATION_ERROR | 422 | Invalid input data |
| RATE_LIMITED | 429 | Too many requests |
| AI_ERROR | 500 | AI agent failed |
| INTERNAL_ERROR | 500 | Unexpected server error |
