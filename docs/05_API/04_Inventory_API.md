# Koobrain — Inventory API

**Base URL:** `/api/v1`

---

## Stock

### GET /stock
```
Query: warehouse_id, product_id, low_stock=true, out_of_stock=true
Response: 200
{
    "data": [
        { "product": { "id", "name", "sku" }, "warehouse": { "id", "name" },
          "quantity": 45, "reserved_qty": 5, "available_qty": 40,
          "min_stock": 10, "status": "ok" }
    ],
    "summary": { "total_products": 500, "low_stock": 12, "out_of_stock": 3 }
}
```

### POST /stock/movements
```
Request:
{ "product_id": "uuid", "warehouse_id": "uuid", "type": "in|out|adjustment|transfer",
  "quantity": 100, "reason": "Purchase order received", "reference_type": "purchase_order",
  "reference_id": "uuid", "batch_number": "B2026-07", "cost_price": 150.00 }
Response: 201
```

### GET /stock/movements
```
Query: product_id, warehouse_id, type, date_from, date_to, page, limit
Response: 200 { data: [...], meta: {...} }
```

### GET /stock/alerts
```
Response: 200
{
    "low_stock": [ { product, warehouse, quantity, min_stock, reorder_point } ],
    "out_of_stock": [ ... ],
    "dead_stock": [ { product, last_movement_date, days_stale, quantity, value } ]
}
```

---

## Warehouses

### GET /warehouses
### POST /warehouses
### PUT /warehouses/{id}
### DELETE /warehouses/{id}

Standard CRUD. Response includes stock summary per warehouse.

---

## Suppliers

### GET /suppliers
### GET /suppliers/{id}
```
Response includes: supplier details, products supplied with pricing, order history, rating
```
### POST /suppliers
### PUT /suppliers/{id}
### DELETE /suppliers/{id}

### GET /suppliers/{id}/products
```
Response: products supplied by this supplier with their pricing and lead times
```
