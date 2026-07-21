# Koobrain — Microservice Architecture (Future)

**Version:** 1.0 | **Date:** July 20, 2026

---

## Current: Modular Monolith (MVP)

```
┌──────────────────────────────────────┐
│         SINGLE FastAPI APP           │
│                                      │
│  ├── Auth Module                     │
│  ├── CRM Module                     │
│  ├── Inventory Module               │
│  ├── Sales Module                   │
│  ├── Finance Module                 │
│  ├── AI Module                      │
│  ├── Reports Module                 │
│  └── Admin Module                   │
│                                      │
│  All share: 1 DB, 1 process,        │
│  1 deployment                        │
└──────────────────────────────────────┘
```

**Why monolith first:**
- Solo founder, simpler to build and debug
- One deployment, one codebase
- No network latency between modules
- Easier to refactor while finding product-market fit
- Modules are organized in separate folders (ready to extract later)

---

## Future: Microservices (Year 2+, post-100 tenants)

Only extract a service when a module has a clear scaling bottleneck.

```
Likely first extractions:

1. AI Service (most resource-intensive)
   ├── Separate container with GPU access
   ├── Independent scaling (AI traffic is spiky)
   └── Own queue for AI tasks

2. Notification Service (high volume, async)
   ├── Email, SMS, WhatsApp, Push
   ├── Own queue and retry logic
   └── Doesn't need business DB access

3. Report Service (CPU-intensive)
   ├── PDF/Excel generation
   ├── Scheduled reports
   └── Can run on separate workers
```

### Migration Path

```
STEP 1: Identify bottleneck module
STEP 2: Extract module's service layer to separate package
STEP 3: Create internal API contract (or use RabbitMQ events)
STEP 4: Deploy as separate container
STEP 5: Route traffic to new service
STEP 6: Monitor and validate

Rule: Don't extract unless you MUST. Complexity cost is real.
```

### Communication Patterns

```
SYNC (API-to-API):
  Gateway → Service (REST/gRPC)
  Use for: real-time user requests

ASYNC (Event-driven):
  Service → RabbitMQ → Service
  Use for: background tasks, notifications, AI processing

EVENT EXAMPLES:
  quotation.created → AI Service (score lead)
  stock.low → Notification Service (alert)
  invoice.overdue → AI Service (generate reminder)
  customer.created → AI Service (enrich with web data)
```
