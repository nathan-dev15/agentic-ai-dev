# Koobrain — High Level Design (HLD)

**Version:** 1.0 | **Date:** July 20, 2026

---

## 1. System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENTS                              │
│  Browser (Next.js)  │  Mobile (Responsive)  │  API Clients  │
└──────────┬──────────┴───────────┬───────────┴──────┬────────┘
           │                      │                   │
           ▼                      ▼                   ▼
┌─────────────────────────────────────────────────────────────┐
│                      NGINX (Reverse Proxy)                  │
│            SSL Termination │ Rate Limiting │ CORS           │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                   FastAPI APPLICATION                        │
│  ┌──────────┐  ┌──────────────┐  ┌───────────────────────┐ │
│  │   Auth   │  │  Middleware   │  │    API Router         │ │
│  │  (JWT)   │  │ (Tenant,RBAC │  │  /customers           │ │
│  │          │  │  Correlation) │  │  /products            │ │
│  └──────────┘  └──────────────┘  │  /quotations          │ │
│                                   │  /ai/chat             │ │
│  ┌──────────────────────────┐    │  /admin                │ │
│  │     Service Layer        │    └───────────────────────┘ │
│  │  CustomerService         │                              │
│  │  QuotationService        │    ┌───────────────────────┐ │
│  │  InventoryService        │    │   Background Workers  │ │
│  │  FinanceService          │    │  (Celery / RQ)        │ │
│  │  AIService               │    │  - Email sending      │ │
│  └──────────────────────────┘    │  - AI batch tasks     │ │
│                                   │  - Report generation  │ │
│                                   │  - Scheduled jobs     │ │
│                                   └───────────────────────┘ │
└────┬─────────┬──────────┬──────────┬───────────────────────┘
     │         │          │          │
     ▼         ▼          ▼          ▼
┌────────┐ ┌────────┐ ┌────────┐ ┌────────────┐
│Postgres│ │ Qdrant │ │ Valkey │ │ RabbitMQ   │
│  (DB)  │ │(Vector)│ │(Cache) │ │  (Queue)   │
└────────┘ └────────┘ └────────┘ └────────────┘
```

---

## 2. Component Responsibilities

| Component | Technology | Responsibility |
|---|---|---|
| **Web Frontend** | Next.js 14, React 18, TypeScript | User interface, SSR, client-side routing |
| **Reverse Proxy** | Nginx | SSL, rate limiting, static files, load balancing |
| **API Server** | FastAPI (Python 3.12) | REST API, authentication, business logic, AI orchestration |
| **Auth** | JWT + Keycloak (optional) | Token issuance, refresh, MFA, SSO |
| **Task Queue** | RabbitMQ + Celery | Async jobs: emails, AI batch, reports, scheduled tasks |
| **Primary DB** | PostgreSQL 16 | Relational data, 63 tables, row-level security |
| **Vector DB** | Qdrant | Embeddings for RAG, semantic search, AI memory |
| **Cache** | Valkey (Redis fork) | Session cache, API response cache, rate limit counters |
| **File Storage** | MinIO (self-hosted) / S3 | PDFs, images, receipts, exports |
| **AI Orchestrator** | LangGraph + LangChain | Agent routing, tool calling, memory, RAG |
| **Monitoring** | Prometheus + Grafana | Metrics, dashboards, alerting |
| **Error Tracking** | Sentry | Error capture, stack traces, performance |
| **Logging** | Structured JSON logs | 10 log tables, Correlation ID tracing |

---

## 3. Request Flow

```
1. User clicks "Generate Quotation" in browser
   │
2. Browser sends: POST /api/v1/ai/generate-quotation
   │  Headers: Authorization, X-Tenant-ID, X-Correlation-ID
   │
3. Nginx receives request
   │  - Rate limit check (100 req/min per tenant)
   │  - Forward to FastAPI
   │
4. FastAPI Middleware Chain
   │  a) Correlation ID middleware (generate if missing)
   │  b) Auth middleware (validate JWT, extract user + tenant)
   │  c) Tenant middleware (set current_tenant in context)
   │  d) RBAC middleware (check permission: ai.chat)
   │  e) Request logging middleware (log to api_logs)
   │
5. API Router → AIController.generate_quotation()
   │
6. AIService called
   │  a) Fetch customer data from PostgreSQL
   │  b) Fetch product catalog from PostgreSQL
   │  c) Fetch customer memory from Qdrant (RAG)
   │  d) Check cache for recent similar queries (Valkey)
   │
7. LangGraph Agent executes
   │  a) Planner Agent determines steps
   │  b) Sales Agent generates quotation
   │  c) Tool calls: get_products(), get_customer(), calculate_tax()
   │  d) LLM API call (Claude/GPT) with context
   │
8. Response flows back
   │  a) AI task logged (ai_tasks table)
   │  b) AI usage logged (ai_usage_logs table)
   │  c) Quotation draft saved (quotations table)
   │  d) Audit log written
   │  e) Response sent to browser
   │
9. All logs tagged with same Correlation ID
```

---

## 4. Data Flow Architecture

```
WRITE PATH (User creates data):
  Browser → Nginx → FastAPI → Validate → PostgreSQL → Audit Log → Response
                                      └→ Cache Invalidate (Valkey)
                                      └→ Event Publish (RabbitMQ)

READ PATH (User views data):
  Browser → Nginx → FastAPI → Cache Check (Valkey)
                            ├→ HIT: Return cached data
                            └→ MISS: PostgreSQL → Cache Set → Response

AI PATH (AI generates content):
  Browser → FastAPI → AIService → Qdrant (RAG context)
                               → Valkey (cached prompts)
                               → LLM API (Claude/GPT/Gemini)
                               → PostgreSQL (save result)
                               → Response (streamed)

ASYNC PATH (Background tasks):
  FastAPI → RabbitMQ (publish task)
         → Celery Worker (consume)
         → Execute (send email, generate report, AI batch)
         → PostgreSQL (update status)
         → Notification (email/push/in-app)
```

---

## 5. Deployment Architecture

### MVP (Month 1-6): Docker Compose

```
┌──────────────────────────────────────┐
│          Single VPS / Cloud VM       │
│          (4 CPU, 16GB RAM)           │
│                                      │
│  ┌──────────┐  ┌──────────────────┐  │
│  │  Nginx   │  │   FastAPI (x2)   │  │
│  │  :80/443 │  │   :8000, :8001   │  │
│  └──────────┘  └──────────────────┘  │
│                                      │
│  ┌──────────┐  ┌──────────────────┐  │
│  │ Next.js  │  │   Celery Worker  │  │
│  │  :3000   │  │   (x2 workers)   │  │
│  └──────────┘  └──────────────────┘  │
│                                      │
│  ┌──────────┐  ┌────────┐ ┌───────┐ │
│  │PostgreSQL│  │ Qdrant │ │Valkey │ │
│  │  :5432   │  │ :6333  │ │ :6379 │ │
│  └──────────┘  └────────┘ └───────┘ │
│                                      │
│  ┌──────────┐  ┌──────────────────┐  │
│  │ RabbitMQ │  │     MinIO        │  │
│  │  :5672   │  │     :9000        │  │
│  └──────────┘  └──────────────────┘  │
└──────────────────────────────────────┘
```

### Growth (Year 2+): Kubernetes

```
┌─────────────────────────────────────────────┐
│              Kubernetes Cluster              │
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │  Ingress (Nginx Ingress Controller) │    │
│  └──────────────┬──────────────────────┘    │
│                 │                            │
│  ┌──────────────┴──────────────────────┐    │
│  │  FastAPI Deployment (3-10 replicas) │    │
│  │  + HPA (auto-scale on CPU/memory)   │    │
│  └─────────────────────────────────────┘    │
│                                             │
│  ┌──────────┐ ┌────────┐ ┌───────────────┐ │
│  │ Next.js  │ │ Celery │ │  Celery Beat  │ │
│  │ (3 pods) │ │(5 pods)│ │  (1 pod)      │ │
│  └──────────┘ └────────┘ └───────────────┘ │
│                                             │
│  ┌───── Managed Services ──────────────┐    │
│  │ RDS (PostgreSQL)                    │    │
│  │ ElastiCache (Valkey)                │    │
│  │ Amazon MQ (RabbitMQ)                │    │
│  │ S3 (File Storage)                   │    │
│  │ Qdrant Cloud                        │    │
│  └─────────────────────────────────────┘    │
└─────────────────────────────────────────────┘
```

---

## 6. Security Architecture

```
┌─ PERIMETER ─────────────────────────────────┐
│  Cloudflare (DDoS, WAF, CDN)                │
│  └→ Nginx (SSL/TLS 1.3, Rate Limiting)      │
│      └→ FastAPI                              │
│          ├─ JWT Validation (every request)   │
│          ├─ Tenant Isolation (middleware)     │
│          ├─ RBAC Check (permission matrix)   │
│          ├─ Input Validation (Pydantic)      │
│          ├─ SQL Injection Prevention (ORM)   │
│          └─ CORS (whitelist origins)         │
│                                              │
│  DATA AT REST                                │
│  ├─ PostgreSQL: Encryption (AES-256)         │
│  ├─ MinIO/S3: Server-side encryption         │
│  └─ Secrets: Environment variables / Vault   │
│                                              │
│  DATA IN TRANSIT                             │
│  ├─ TLS 1.3 (all external)                   │
│  └─ Internal: Docker network isolation       │
│                                              │
│  AUDIT                                       │
│  ├─ Every data change logged (audit_logs)    │
│  ├─ Every login tracked (login_logs)         │
│  ├─ Every API call logged (api_logs)         │
│  └─ Correlation ID links all logs            │
└──────────────────────────────────────────────┘
```

---

## 7. Integration Architecture

```
OUTBOUND INTEGRATIONS (Koobrain → External):
  ├─ LLM APIs: OpenAI, Anthropic, Google (via OpenRouter)
  ├─ Email: SendGrid / AWS SES
  ├─ WhatsApp: WhatsApp Business API (Phase 2)
  ├─ SMS: Twilio (Phase 2)
  ├─ Payments: Razorpay / Stripe
  ├─ Storage: MinIO / AWS S3
  └─ Calendar: Google Calendar API (Phase 3)

INBOUND INTEGRATIONS (External → Koobrain):
  ├─ Webhooks: Payment confirmations, Email delivery status
  ├─ API: Third-party systems pushing data
  └─ Import: CSV/Excel file uploads

FUTURE INTEGRATIONS:
  ├─ Tally (Indian accounting)
  ├─ Zoho CRM (migration path)
  ├─ Google Workspace
  └─ Slack / Teams notifications
```

---

## 8. Scalability Targets

| Metric | MVP (Month 6) | Growth (Year 2) | Scale (Year 3) |
|---|---|---|---|
| Tenants | 10 | 100 | 1,000 |
| Concurrent users | 50 | 500 | 5,000 |
| API requests/sec | 50 | 500 | 5,000 |
| Database size | 5 GB | 50 GB | 500 GB |
| AI requests/day | 500 | 10,000 | 100,000 |
| File storage | 10 GB | 100 GB | 1 TB |
| Infrastructure cost/month | ₹5,000 | ₹50,000 | ₹5,00,000 |
