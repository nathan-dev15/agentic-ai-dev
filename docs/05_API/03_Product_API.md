# Koobrain — Product API

**Base URL:** `/api/v1`

---

## GET /products
```
Query: page, limit, search, category_id, is_active, min_stock_alert=true, sort_by=name
Response: 200 { data: [...], meta: {...} }
```

## GET /products/{id}
```
Response: 200 { product: {...}, stock_by_warehouse: [...], recent_movements: [...], suppliers: [...] }
```

## POST /products
```
Request: { sku, name, description, category_id, unit, selling_price, cost_price, tax_rate, hsn_code, min_stock, reorder_point, reorder_qty, image_url, tags }
Response: 201
```

## PUT /products/{id}
```
Request: { ...partial fields }
Response: 200
```

## DELETE /products/{id}
Soft delete (is_active = false).

---

## Categories

### GET /categories
```
Response: 200 { data: [ { id, name, parent_id, children: [...] } ] }  // nested tree
```

### POST /categories
```
Request: { name, parent_id, description }
Response: 201
```

### PUT /categories/{id}
### DELETE /categories/{id}
