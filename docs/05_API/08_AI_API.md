# Koobrain — AI API

**Base URL:** `/api/v1/ai`

---

## Chat

### POST /ai/chat

Main AI interaction endpoint.

```
Request:
{
    "conversation_id": "uuid",  // null for new conversation
    "message": "How is my business doing today?",
    "agent": "auto"  // auto, sales_ai, inventory_ai, finance_ai, ceo_ai
}

Response: 200 (streamed)
{
    "conversation_id": "uuid",
    "agent": "ceo_ai",
    "message": "Here's your business summary for today:\n\n**Revenue:** ₹2.5L (up 12% vs last week)\n**Open Quotations:** 8 worth ₹15L\n**Stock Alerts:** 3 products below minimum\n**Pending Payments:** ₹7.5L from 5 customers\n\n**Recommendations:**\n1. Follow up on 3 expiring quotations (₹4.2L at risk)\n2. Reorder Widget X — stock will run out in 4 days\n3. Send payment reminder to ABC Corp (₹2.5L overdue 7 days)",
    "actions_taken": [],
    "actions_suggested": [
        { "type": "follow_up", "description": "Send follow-ups for 3 expiring quotations", "requires_approval": true },
        { "type": "reorder", "description": "Create PO for Widget X (500 units)", "requires_approval": true }
    ],
    "model": "claude-sonnet-4-6",
    "tokens": { "input": 1200, "output": 350 },
    "cost": 0.004,
    "correlation_id": "corr_abc123"
}
```

---

## Agents

### GET /ai/agents

List all AI employees for this tenant.

```
Response: 200
{
    "agents": [
        { "id": "uuid", "name": "sales_ai", "display_name": "Sales AI", "is_enabled": true,
          "tasks_today": 15, "tasks_total": 1250, "accuracy": 0.94, "cost_today": 12.50 },
        { "id": "uuid", "name": "inventory_ai", "display_name": "Inventory AI", "is_enabled": true, ... },
        { "id": "uuid", "name": "finance_ai", "display_name": "Finance AI", "is_enabled": false, ... }
    ]
}
```

### PUT /ai/agents/{id}

Configure an AI employee.

```
Request:
{
    "is_enabled": true,
    "config": {
        "auto_follow_up": true,
        "follow_up_frequency_days": 3,
        "max_discount_pct": 15,
        "requires_approval_above": 100000
    },
    "model_preference": "auto"
}
Response: 200
```

---

## Tasks

### GET /ai/tasks

```
Query: agent_id, status=pending|completed|requires_approval, date_from, date_to, page, limit
Response: 200
{
    "data": [
        {
            "id": "uuid", "agent": "sales_ai", "type": "generate_quotation",
            "status": "requires_approval", "confidence": 0.88,
            "reasoning": "Customer requested bulk pricing. Applied 10% discount based on order size.",
            "reference_type": "quotation", "reference_id": "uuid",
            "created_at": "2026-07-20T10:30:00Z"
        }
    ],
    "meta": {...},
    "summary": { "pending": 3, "completed_today": 45, "requires_approval": 2, "failed": 0 }
}
```

### POST /ai/tasks/{id}/approve

```
Request: { "notes": "Approved, good pricing strategy" }
Response: 200 { "message": "Task approved and executed" }
```

### POST /ai/tasks/{id}/reject

```
Request: { "reason": "Discount too high, reduce to 5%" }
Response: 200 { "message": "Task rejected" }
```

---

## Conversations

### GET /ai/conversations
```
Query: page, limit
Response: 200 { data: [ { id, title, agent, last_message_at, message_count } ] }
```

### GET /ai/conversations/{id}
```
Response: 200 { conversation: {...}, messages: [...] }
```

### DELETE /ai/conversations/{id}
Archive a conversation.

---

## Usage

### GET /ai/usage

```
Query: date_from, date_to, agent_id, group_by=day|agent|model
Response: 200
{
    "total_cost": 450.00,
    "total_tokens": { "input": 250000, "output": 85000 },
    "total_tasks": 1250,
    "by_agent": [
        { "agent": "sales_ai", "tasks": 800, "cost": 280.00, "accuracy": 0.94 },
        { "agent": "inventory_ai", "tasks": 300, "cost": 120.00, "accuracy": 0.91 }
    ],
    "by_model": [
        { "model": "claude-sonnet-4-6", "requests": 900, "cost": 350.00 },
        { "model": "gpt-4o-mini", "requests": 350, "cost": 100.00 }
    ],
    "daily": [ { "date": "2026-07-20", "cost": 15.00, "tasks": 42 } ]
}
```

---

## Memory

### GET /ai/memory?entity_type=customer&entity_id={id}

```
Response: 200
{
    "memories": [
        { "id": "uuid", "type": "preference", "content": "Prefers email over WhatsApp", "importance": 0.8 },
        { "id": "uuid", "type": "fact", "content": "Always negotiates 5-10% discount", "importance": 0.9 },
        { "id": "uuid", "type": "interaction", "content": "Last meeting: interested in new product line", "importance": 0.7 }
    ]
}
```

### DELETE /ai/memory/{id}

Remove a specific memory entry.
