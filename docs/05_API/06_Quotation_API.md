# Koobrain — AI Quotation Generation API

**Base URL:** `/api/v1/ai`

---

## POST /ai/generate-quotation

AI generates a complete quotation from natural language.

```
Request:
{
    "prompt": "Create a quotation for Vikram at ABC Corp for 500 Widget X and 200 Widget Y with 5% bulk discount",
    "customer_id": "uuid"  // optional, AI can infer from name
}

Response: 200
{
    "quotation": {
        "customer": { "id": "uuid", "name": "Vikram Singh" },
        "subject": "Bulk Order - Widget X & Widget Y",
        "items": [
            { "product": "Widget X", "product_id": "uuid", "quantity": 500, "unit_price": 150.00, "discount_pct": 5, "line_total": 71250.00 },
            { "product": "Widget Y", "product_id": "uuid", "quantity": 200, "unit_price": 300.00, "discount_pct": 5, "line_total": 57000.00 }
        ],
        "subtotal": 128250.00,
        "tax_amount": 23085.00,
        "total": 151335.00,
        "valid_until": "2026-08-05",
        "terms": "Payment within 30 days of invoice"
    },
    "ai_reasoning": "Applied 5% bulk discount as requested. Used current catalog prices. GST at 18%. Standard 15-day validity.",
    "confidence": 0.95,
    "requires_approval": false,
    "draft_id": "uuid"  // saved as draft, user can review before sending
}

Errors: 404 (customer/product not found), 422 (ambiguous request)
```

---

## POST /ai/score-leads

AI scores all unscored leads.

```
Request:
{ "lead_ids": ["uuid1", "uuid2"] }  // optional, scores all if empty

Response: 200
{
    "scored": [
        { "lead_id": "uuid", "score": 85, "reason": "High interaction frequency, large deal value, responded to last follow-up within 2 hours" },
        { "lead_id": "uuid", "score": 42, "reason": "Low engagement, no response to last 2 follow-ups, small deal value" }
    ],
    "total_scored": 2
}
```

---

## POST /ai/generate-followup

AI generates follow-up message.

```
Request:
{
    "customer_id": "uuid",
    "context": "quotation_expiring",  // quotation_expiring, no_response, post_meeting, payment_reminder
    "quotation_id": "uuid",
    "channel": "email"  // email, whatsapp
}

Response: 200
{
    "message": {
        "subject": "Quick reminder: Your quotation expires in 2 days",
        "body": "Hi Vikram,\n\nJust a quick reminder that the quotation for Widget X (QT-2026-0042) we shared on July 15th will expire on August 5th.\n\nWould you like to proceed, or shall I adjust anything?\n\nBest regards,\nPriya Sharma\nKR Traders",
        "channel": "email"
    },
    "ai_reasoning": "Quotation QT-2026-0042 expires in 2 days. Customer viewed it on July 16th but hasn't responded. Keeping tone friendly and offering flexibility.",
    "confidence": 0.92,
    "auto_send": false  // requires user approval
}
```
