# Koobrain — Tool Calling Specification

## Tool Registration

All tools are Python functions registered with LangGraph.

```python
@tool
async def get_customer(query: str, tenant_id: str) -> dict:
    """Find customer by name, email, or ID.
    Args: query - customer name, email, or UUID
    Returns: Customer object with contact details"""
    customer = await customer_service.search(tenant_id, query)
    return customer.to_dict() if customer else {"error": "Customer not found"}
```

## Tool Categories

### Data Retrieval (read-only, no approval needed)
get_customer, get_leads, get_products, check_stock, get_receivables,
get_expenses, get_cash_flow, get_business_summary, get_low_stock_alerts

### Data Creation (may need approval)
create_quotation, create_activity, schedule_followup, create_purchase_order

### Communication (always needs approval unless auto_send=true)
send_email, send_whatsapp

### Calculation (no side effects)
calculate_tax, calculate_discount, forecast_demand

## Execution Safety
1. All tools receive tenant_id — cannot access other tenants
2. Write tools check RBAC permissions of the requesting user
3. Tools above cost threshold flag for human approval
4. Every tool call logged in ai_tasks with input/output
5. Tools have timeout (30 seconds max)
6. Failed tools return structured error (AI can retry or ask user)
