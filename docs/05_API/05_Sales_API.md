# Koobrain — Sales API

**Base URL:** `/api/v1`

---

## Quotations

### GET /quotations
```
Query: status=draft|sent|viewed|accepted|rejected|expired, customer_id, assigned_to,
       expiring_soon=true (within 3 days), page, limit, sort_by
Response: 200
{
    "data": [ { id, quotation_number, customer, subject, total, status, valid_until,
                is_ai_generated, created_at } ],
    "meta": {...},
    "summary": { "draft": 5, "sent": 12, "expiring_soon": 3, "total_value": 2500000 }
}
```

### GET /quotations/{id}
```
Response: 200
{ quotation: {...}, items: [...], customer: {...}, activities: [...], follow_ups: [...] }
```

### POST /quotations
```
Request:
{
    "customer_id": "uuid", "subject": "Bulk order - Widget X",
    "items": [
        { "product_id": "uuid", "quantity": 500, "unit_price": 150.00, "discount_pct": 5, "tax_rate": 18 }
    ],
    "valid_until": "2026-08-15", "terms": "Payment within 30 days",
    "notes": "Free delivery for orders above 1000 units"
}
Response: 201
```

### PUT /quotations/{id}
### DELETE /quotations/{id}

### POST /quotations/{id}/send
```
Request: { "to": "vikram@abc.com", "message": "Please find our quotation attached." }
Response: 200 { "message": "Quotation sent", "pdf_url": "..." }
```

### POST /quotations/{id}/convert
Convert accepted quotation to sales order.
```
Response: 201 { "sales_order": { "id": "uuid", "order_number": "SO-2026-0001" } }
```

### GET /quotations/{id}/pdf
```
Response: 200 (PDF file download)
```

---

## Sales Orders

### GET /sales-orders
### GET /sales-orders/{id}
### PUT /sales-orders/{id}
```
Request: { "status": "shipped", "delivery_date": "2026-07-25" }
```

---

## Invoices

### GET /invoices
```
Query: status=unpaid|partial|paid|overdue, customer_id, due_before
```
### GET /invoices/{id}
### POST /invoices
```
Request: { "order_id": "uuid", "due_date": "2026-08-20" }
Response: 201
```
### GET /invoices/{id}/pdf

---

## Payments

### GET /payments
### POST /payments
```
Request:
{ "invoice_id": "uuid", "amount": 50000, "method": "bank_transfer",
  "reference_number": "NEFT12345", "payment_date": "2026-07-20" }
Response: 201
```
