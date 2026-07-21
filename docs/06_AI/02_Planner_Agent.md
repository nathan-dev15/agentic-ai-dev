# AI Agent — Planner

## Purpose
Decomposes complex user requests into executable steps.

## When Triggered
- Multi-entity requests ("Create quotation AND schedule follow-up")
- Ambiguous requests requiring clarification
- Requests needing data from multiple modules

## Behavior
```
Input: "Create quotation for Vikram, 500 Widget X, 5% discount, and follow up in 3 days"

Planner Output:
  Step 1: find_customer("Vikram") → customer_id
  Step 2: find_product("Widget X") → product_id, price
  Step 3: create_quotation(customer_id, [{product_id, qty:500, discount:5%}])
  Step 4: schedule_followup(customer_id, quotation_id, days:3)
  
Each step feeds into the next. If step 1 fails (customer not found),
planner asks user for clarification.
```

## Model
- Default: gpt-4o-mini (fast, cheap for planning)
- Fallback: claude-sonnet-4-6

## Prompt
```
You are a task planner for a business AI platform. Given a user request,
break it into ordered steps. Each step must use exactly one tool.
Output steps as JSON array. If information is ambiguous, ask one clarifying question.
```
