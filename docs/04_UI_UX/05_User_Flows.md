# Koobrain — User Flows

## Flow 1: First-Time Registration → Onboarding

```
Landing Page → Click "Start Free"
    │
    ▼
Register Page
  Enter: Name, Email, Password, Company Name, Industry
  Click: "Create Account"
    │
    ▼
Email Verification (optional for MVP, add later)
    │
    ▼
Onboarding Wizard (4 steps)
  Step 1: Company Profile
    → Logo, Address, Tax ID (GSTIN), Currency
  Step 2: Add Products
    → Manual entry or CSV import
    → Minimum 1 product to continue
  Step 3: Add Customers
    → Manual entry or CSV import
    → Minimum 1 customer to continue
  Step 4: Enable AI
    → Toggle Sales AI ON
    → Quick demo: "Try asking AI to generate a quotation"
    │
    ▼
Dashboard (first view)
  → Welcome banner with quick actions
  → "Create your first quotation" prompt
```

## Flow 2: AI Quotation Generation

```
User navigates to AI Chat (or clicks "New Quotation")
    │
    ▼
Types: "Create quotation for Vikram at ABC Corp, 500 Widget X, 5% discount"
    │
    ▼
AI processes:
  1. Finds customer "Vikram" → matches to ABC Corp
  2. Finds product "Widget X" → gets price ₹150
  3. Calculates: 500 × ₹150 = ₹75,000
  4. Applies 5% discount = ₹71,250
  5. Adds GST 18% = ₹12,825
  6. Total = ₹84,075
    │
    ▼
AI shows draft quotation in chat
  → "Here's the quotation for Vikram. Review and approve?"
  → [View Draft] [Edit] [Approve & Send]
    │
    ├── [Edit] → Opens quotation builder with pre-filled data
    │
    └── [Approve & Send] → Generates PDF → Sends email to vikram@abc.com
        → Toast: "Quotation QT-2026-0001 sent to Vikram"
        → Logged in ai_tasks
        → Follow-up auto-scheduled for 3 days later
```

## Flow 3: Daily Business Check (CEO)

```
Owner opens Koobrain (morning)
    │
    ▼
Dashboard loads with KPIs
  Revenue: ₹2.5L this week (↑12%)
  Open Leads: 12 (5 hot)
  Stock Alerts: 3 products low
  Pending Payments: ₹7.5L
    │
    ▼
AI Recommendations card shows:
  1. "3 quotations expiring tomorrow (₹4.2L)" [Follow up]
  2. "Widget X stock will run out in 4 days" [Create PO]
  3. "ABC Corp payment overdue 7 days (₹2.5L)" [Send reminder]
    │
    ▼
Owner clicks [Follow up]
  → AI sends follow-up emails to 3 customers
  → Toast: "Follow-ups sent to 3 customers"
    │
    ▼
Owner asks AI Chat: "How is my business today?"
  → CEO AI responds with natural language summary
  → Includes revenue, risks, recommendations
```

## Flow 4: Lead Pipeline Management

```
Sales Manager opens CRM → Leads
    │
    ▼
Kanban board shows:
  New (12) | Contacted (8) | Qualified (5) | Proposal (3) | Won (2) | Lost (1)
    │
    ▼
Clicks on lead "ABC Corp - 500 Widget X"
  → Lead detail panel slides open
  → Shows: customer info, deal value, AI score (85), activities, follow-ups
    │
    ▼
Drags lead from "Qualified" → "Proposal"
  → AI auto-triggers: generate quotation suggestion
  → Toast: "Sales AI recommends creating a quotation for this lead"
    │
    ▼
Clicks [Generate Quotation]
  → AI creates quotation based on lead details
  → Reviews → Sends to customer
```

## Flow 5: Inventory Alert → Reorder

```
Inventory AI detects: Widget X stock = 8 (min = 10)
    │
    ▼
Creates notification:
  → In-app: "Low stock alert: Widget X (8 remaining, min: 10)"
  → Email to Inventory Manager (if enabled)
  → Dashboard: Stock Alerts card shows red badge
    │
    ▼
Inventory Manager clicks alert
  → Stock detail page for Widget X
  → Shows: current stock, daily sales rate, days until stockout
  → AI recommendation: "Order 500 units from Supplier A (₹150/unit, 5-day delivery)"
    │
    ▼
Clicks [Create Purchase Order]
  → PO pre-filled with AI recommendation
  → Reviews quantities and pricing
  → Clicks [Submit for Approval]
    │
    ▼
Manager receives approval notification
  → Approves PO
  → PO sent to supplier
```

## Flow 6: Payment Collection

```
Finance AI scans overdue invoices daily (background job)
    │
    ▼
Finds: Invoice INV-2026-0042, ABC Corp, ₹2.5L, 7 days overdue
    │
    ▼
AI generates reminder email:
  Subject: "Payment reminder: Invoice INV-2026-0042"
  Body: Professional, friendly reminder with amount and bank details
    │
    ▼
If auto-send enabled:
  → Sends email automatically
  → Logs in ai_tasks + notification_logs
  → Updates follow_ups table

If approval required:
  → Shows in AI Tasks: "Payment reminder for ABC Corp" [Approve] [Edit] [Reject]
  → Finance Manager reviews and approves
```
