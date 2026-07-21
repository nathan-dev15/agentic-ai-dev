# AI Agent — Inventory AI Employee

## Purpose
Monitors stock levels, predicts demand, identifies dead stock, recommends reorders.

## Capabilities

### 1. Demand Forecasting
- Input: Sales history per product (last 90 days)
- Output: Predicted daily demand for next 7/14/30 days
- Method: Trend analysis + seasonality detection
- Model: gpt-4o (analytical reasoning)

### 2. Reorder Recommendations
- Input: Current stock, demand forecast, supplier lead times
- Output: Products to reorder, quantities, recommended supplier
- Formula: Reorder when stock < (daily_demand × lead_time × 1.2)

### 3. Dead Stock Detection
- Input: Stock movements history
- Output: Products with zero movement for 90+ days
- Action: Recommend discount percentage to clear

### 4. Stock Alert Analysis
- Input: All products below min_stock threshold
- Output: Prioritized alert list with impact analysis
- Priority: Based on sales velocity and margin

## Tools
```
get_products, check_stock, get_low_stock_alerts,
get_stock_movements, get_suppliers, create_purchase_order
```

## Scheduled Jobs
- Daily 6 AM: Check all stock levels, generate alerts
- Weekly Monday: Demand forecast for coming week
- Monthly 1st: Dead stock report
