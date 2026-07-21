# Koobrain — Customer & CRM API

**Base URL:** `/api/v1`  
**Auth:** Bearer token required  
**Tenant:** Auto-resolved from token

---

## Customers

### GET /customers

```
Query Params:
  page=1, limit=20, search="kumar", status=active,
  sort_by=created_at, sort_order=desc,
  assigned_to={user_id}, tags=["vip","retail"]

Response: 200
{
    "data": [
        {
            "id": "uuid", "company_name": "ABC Corp", "first_name": "Vikram",
            "last_name": "Singh", "email": "vikram@abc.com", "phone": "+91...",
            "city": "Mumbai", "ai_score": 85, "status": "active",
            "assigned_to": { "id": "uuid", "name": "Priya Sharma" },
            "tags": ["vip"], "created_at": "2026-07-20T..."
        }
    ],
    "meta": { "page": 1, "limit": 20, "total": 156, "total_pages": 8 }
}
```

### GET /customers/{id}

Full customer profile with related data.

```
Response: 200
{
    "customer": { ... },
    "stats": {
        "total_orders": 12, "total_revenue": 450000,
        "open_quotations": 3, "pending_payments": 75000,
        "last_interaction": "2026-07-18T...",
        "ai_score": 85, "ai_score_reason": "High order frequency, quick payment history"
    },
    "recent_activities": [ ... ],
    "recent_quotations": [ ... ],
    "recent_invoices": [ ... ]
}
```

### POST /customers

```
Request:
{
    "first_name": "Vikram", "last_name": "Singh",
    "company_name": "ABC Corp", "email": "vikram@abc.com",
    "phone": "+919876543210", "city": "Mumbai", "state": "Maharashtra",
    "source": "referral", "tags": ["wholesale"],
    "assigned_to": "user_uuid"
}

Response: 201
{ "id": "uuid", ... }

Errors: 409 (duplicate email), 422 (validation)
```

### PUT /customers/{id}

```
Request: { "phone": "+919999999999", "tags": ["wholesale", "vip"] }
Response: 200 { ... updated customer }
```

### DELETE /customers/{id}

Soft delete (sets status = inactive).

```
Response: 200 { "message": "Customer deactivated" }
```

### POST /customers/import

```
Request: multipart/form-data
  file: customers.csv

Response: 200
{ "imported": 145, "skipped": 3, "errors": [ { "row": 12, "error": "Invalid email" } ] }
```

### GET /customers/export

```
Query: format=csv|xlsx, status=active
Response: 200 (file download)
```

---

## Leads

### GET /leads

```
Query: stage=new|contacted|qualified|proposal|negotiation|won|lost,
       assigned_to={id}, priority=high, sort_by=ai_score

Response: 200
{
    "data": [
        {
            "id": "uuid", "title": "500 units of Widget X",
            "customer": { "id": "uuid", "name": "Vikram Singh" },
            "stage": "proposal", "deal_value": 250000,
            "probability": 70, "ai_score": 88,
            "expected_close": "2026-08-15",
            "assigned_to": { "id": "uuid", "name": "Priya" }
        }
    ],
    "meta": { ... },
    "pipeline_summary": {
        "new": 12, "contacted": 8, "qualified": 5,
        "proposal": 3, "negotiation": 2,
        "total_pipeline_value": 1500000
    }
}
```

### POST /leads

```
Request:
{
    "customer_id": "uuid", "title": "500 units of Widget X",
    "deal_value": 250000, "stage": "new",
    "expected_close": "2026-08-15", "source": "website",
    "assigned_to": "user_uuid", "priority": "high"
}

Response: 201
```

### PUT /leads/{id}

```
Request: { "stage": "proposal", "probability": 70 }
Response: 200
```

### PUT /leads/{id}/stage

Move lead to new stage (triggers AI scoring).

```
Request: { "stage": "qualified", "notes": "Budget confirmed" }
Response: 200
```

---

## Activities

### GET /activities?customer_id={id}

```
Response: 200
{
    "data": [
        {
            "id": "uuid", "type": "call", "subject": "Discussed pricing",
            "description": "Customer interested in bulk order...",
            "outcome": "interested", "duration_mins": 15,
            "is_ai_generated": false,
            "created_by": { "id": "uuid", "name": "Priya" },
            "created_at": "2026-07-20T10:30:00Z"
        }
    ]
}
```

### POST /activities

```
Request:
{
    "customer_id": "uuid", "lead_id": "uuid",
    "type": "call", "subject": "Follow-up on quotation",
    "description": "Discussed delivery timeline...",
    "outcome": "interested", "duration_mins": 10
}

Response: 201
```

---

## Follow-ups

### GET /follow-ups

```
Query: status=pending, customer_id={id}, due_before=2026-07-25

Response: 200
{
    "data": [
        {
            "id": "uuid", "customer": { "name": "Vikram" },
            "type": "email", "subject": "Quotation reminder",
            "scheduled_at": "2026-07-22T09:00:00Z",
            "status": "pending", "is_ai_generated": true
        }
    ],
    "summary": { "pending": 15, "overdue": 3, "sent_today": 8 }
}
```

### POST /follow-ups

```
Request:
{
    "customer_id": "uuid", "type": "email",
    "subject": "Following up on our proposal",
    "message": "Hi Vikram, ...",
    "scheduled_at": "2026-07-22T09:00:00Z"
}

Response: 201
```

### DELETE /follow-ups/{id}

Cancel a scheduled follow-up.
```
Response: 200
```
