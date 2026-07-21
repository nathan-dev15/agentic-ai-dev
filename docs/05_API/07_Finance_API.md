# Koobrain — Finance API

**Base URL:** `/api/v1`

---

## Expenses

### GET /expenses
```
Query: category_id, date_from, date_to, status, page, limit
Response: 200 { data: [...], meta: {...}, summary: { total: 125000, by_category: {...} } }
```

### POST /expenses
```
Request: { category_id, amount, description, vendor, expense_date, payment_method, receipt_url }
Response: 201
```

### PUT /expenses/{id}
### DELETE /expenses/{id}

### GET /expense-categories
```
Response: 200 { data: [ { id, name, parent_id, children: [...] } ] }
```

---

## Cash Flow

### GET /finance/cash-flow
```
Query: period=daily|weekly|monthly, date_from, date_to
Response: 200
{
    "current_balance": 1250000,
    "cash_in": [ { "date": "2026-07-20", "amount": 150000, "source": "payments" } ],
    "cash_out": [ { "date": "2026-07-20", "amount": 45000, "source": "expenses" } ],
    "net_flow": 105000,
    "forecast_30d": { "expected_in": 450000, "expected_out": 280000, "projected_balance": 1420000 }
}
```

### GET /finance/receivables
```
Response: 200
{
    "total_outstanding": 750000,
    "overdue": 250000,
    "due_this_week": 150000,
    "by_customer": [ { customer, amount, oldest_invoice_date } ]
}
```

### GET /finance/payables
```
Response: 200
{ "total_outstanding": 320000, "due_this_week": 80000, "by_supplier": [...] }
```

### GET /finance/pnl
```
Query: date_from, date_to
Response: 200
{
    "revenue": 2500000, "cost_of_goods": 1500000, "gross_profit": 1000000,
    "expenses": 400000, "net_profit": 600000, "margin_pct": 24.0,
    "breakdown": { "revenue_by_product": [...], "expenses_by_category": [...] }
}
```
