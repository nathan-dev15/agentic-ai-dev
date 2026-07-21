# Koobrain — Business Requirements Document (BRD)

**Version:** 1.0  
**Date:** July 20, 2026  
**Author:** Founder  
**Status:** Draft  
**Parent:** 01_Vision.md, 02_Mission.md

---

## 1. Executive Summary

Koobrain is a multi-tenant B2B SaaS platform that provides AI employees to small and medium businesses. This document defines the business requirements that the platform must fulfill to achieve the vision of replacing manual employees with autonomous AI agents.

---

## 2. Business Objectives

### Primary Objectives

| # | Objective | Measurable Target | Timeline |
|---|---|---|---|
| 1 | Launch MVP with Sales AI | Working product with 1 AI employee | Month 6 |
| 2 | Acquire first paying customers | 1–5 customers on paid plans | Month 6 |
| 3 | Prove ROI for customers | Each customer saves ₹1.5L+/month | Month 8 |
| 4 | Expand AI employee roster | 3 AI employees (Sales, Inventory, Finance) | Month 9 |
| 5 | Reach sustainable revenue | ₹5L MRR | Year 1 |
| 6 | Scale customer base | 100 paying customers | Year 2 |
| 7 | Achieve significant ARR | ₹50Cr (~$5M) ARR | Year 3 |

### Secondary Objectives

| # | Objective | Target |
|---|---|---|
| 1 | Build reusable AI agent framework | Framework supports adding new AI employees in < 2 weeks |
| 2 | Establish design system | Consistent UI across all modules |
| 3 | Create documentation culture | Every module documented before coding |
| 4 | Build for team scaling | Codebase ready for 5–10 developers by Year 2 |

---

## 3. Business Context

### Market Opportunity

**Total Addressable Market (TAM):**
- 400 million SMBs globally
- AI SaaS market projected at $150B+ by 2028

**Serviceable Addressable Market (SAM):**
- 63 million SMBs in India
- 10 million with 10–500 employees
- 5 million using some form of digital tools

**Serviceable Obtainable Market (SOM):**
- Year 1: 50 customers (0.001% of SAM)
- Year 3: 1,000 customers (0.01% of SAM)
- Year 5: 100,000 customers (1% of SAM)

### Market Trends Supporting Koobrain

1. **LLM costs dropping rapidly** — GPT-4 class models now cost 10x less than 2023
2. **SMB digital adoption accelerating** — post-pandemic shift to cloud tools
3. **AI agent frameworks maturing** — LangGraph, CrewAI, AutoGen making agents practical
4. **Enterprise AI trickling down** — SMBs now expecting AI-powered features
5. **Labor costs rising** — minimum wage increases making automation more attractive

---

## 4. Stakeholder Requirements

### Business Owner (CEO/Founder)

| Requirement | Priority | Description |
|---|---|---|
| BR-001 | Critical | See complete business overview in one dashboard |
| BR-002 | Critical | AI generates quotations automatically |
| BR-003 | Critical | AI follows up on leads without reminders |
| BR-004 | High | Receive daily business summary via AI |
| BR-005 | High | Control AI actions (approve/reject before execution) |
| BR-006 | Medium | Compare AI employee performance over time |
| BR-007 | Medium | Set business rules and thresholds for AI |

### Sales Manager

| Requirement | Priority | Description |
|---|---|---|
| BR-008 | Critical | Manage customer database (add, edit, search, filter) |
| BR-009 | Critical | Create and send quotations (manual + AI-generated) |
| BR-010 | Critical | Track lead pipeline with stages |
| BR-011 | High | AI scores leads by conversion probability |
| BR-012 | High | Automated follow-up sequences (email, WhatsApp) |
| BR-013 | Medium | Meeting scheduler with calendar integration |
| BR-014 | Medium | Sales forecasting and reports |

### Inventory Manager

| Requirement | Priority | Description |
|---|---|---|
| BR-015 | Critical | Track products with stock levels across warehouses |
| BR-016 | Critical | Low stock alerts (configurable thresholds) |
| BR-017 | High | AI predicts demand for next 7/14/30 days |
| BR-018 | High | Auto-generate purchase orders when stock is low |
| BR-019 | Medium | Dead stock identification |
| BR-020 | Medium | Batch and serial number tracking |
| BR-021 | Medium | Barcode/QR code support |

### Finance Manager

| Requirement | Priority | Description |
|---|---|---|
| BR-022 | Critical | Create and track invoices |
| BR-023 | Critical | Record and categorize expenses |
| BR-024 | High | Payment reminders (automated) |
| BR-025 | High | Cash flow forecasting |
| BR-026 | Medium | Tax calculation and reports |
| BR-027 | Medium | Ledger and transaction history |

### Platform Admin (Super Admin)

| Requirement | Priority | Description |
|---|---|---|
| BR-028 | Critical | Create and manage tenant accounts |
| BR-029 | Critical | Manage subscription plans and billing |
| BR-030 | Critical | Monitor platform health (API, DB, queue, AI) |
| BR-031 | High | Configure AI providers (OpenAI, Claude, Gemini) |
| BR-032 | High | Feature flags (enable/disable features per tenant) |
| BR-033 | Medium | View audit logs across tenants |
| BR-034 | Medium | Revenue and usage analytics dashboard |

---

## 5. Functional Requirements

### 5.1 Authentication & Authorization

| ID | Requirement | Priority |
|---|---|---|
| FR-001 | Email + password login with JWT tokens | Critical |
| FR-002 | Google and Microsoft SSO | High |
| FR-003 | Multi-factor authentication (MFA/2FA) | High |
| FR-004 | Role-based access control (5 roles) | Critical |
| FR-005 | Session management (logout, expire, revoke) | Critical |
| FR-006 | Password reset via email | Critical |
| FR-007 | Account lockout after failed attempts | High |

### 5.2 Multi-Tenancy

| ID | Requirement | Priority |
|---|---|---|
| FR-008 | Every record tied to a tenant_id | Critical |
| FR-009 | Row-level security (tenants cannot access other tenants' data) | Critical |
| FR-010 | Tenant-specific settings (branding, notifications, AI config) | High |
| FR-011 | Tenant creation and suspension by Super Admin | Critical |
| FR-012 | Tenant data export (GDPR compliance) | Medium |

### 5.3 CRM Module

| ID | Requirement | Priority |
|---|---|---|
| FR-013 | CRUD for customers (name, email, phone, company, address) | Critical |
| FR-014 | Lead management with pipeline stages | Critical |
| FR-015 | Activity logging (calls, emails, meetings, notes) | High |
| FR-016 | Follow-up scheduling and reminders | High |
| FR-017 | Customer search, filter, and sort | Critical |
| FR-018 | Import/export customers (CSV) | Medium |
| FR-019 | Customer 360 view (all interactions, orders, invoices) | High |

### 5.4 Inventory Module

| ID | Requirement | Priority |
|---|---|---|
| FR-020 | Product catalog (name, SKU, category, price, description) | Critical |
| FR-021 | Stock tracking per warehouse | Critical |
| FR-022 | Stock movements (in, out, transfer, adjustment) | Critical |
| FR-023 | Low stock alerts (configurable per product) | High |
| FR-024 | Category management (hierarchical) | Medium |
| FR-025 | Supplier management (name, contact, products, pricing) | High |
| FR-026 | Batch and serial number tracking | Medium |

### 5.5 Sales Module

| ID | Requirement | Priority |
|---|---|---|
| FR-027 | Create quotation (select customer, add products, set terms) | Critical |
| FR-028 | Quotation to sales order conversion | Critical |
| FR-029 | Invoice generation from sales order | High |
| FR-030 | Payment recording and tracking | High |
| FR-031 | Quotation PDF generation (branded template) | High |
| FR-032 | Quotation expiry and auto-follow-up | Medium |
| FR-033 | Sales pipeline dashboard | High |

### 5.6 AI Employees

| ID | Requirement | Priority |
|---|---|---|
| FR-034 | AI Sales Employee — lead scoring, quotation generation, follow-ups | Critical (MVP) |
| FR-035 | AI Inventory Employee — demand forecasting, reorder alerts | High (Phase 2) |
| FR-036 | AI Finance Employee — invoice processing, payment reminders | High (Phase 2) |
| FR-037 | AI CEO — business summary, risk alerts, recommendations | Medium (Phase 3) |
| FR-038 | AI Procurement — supplier comparison, PO generation | Medium (Phase 3) |
| FR-039 | AI Support — ticket handling, FAQ, chat | Medium (Phase 3) |
| FR-040 | AI HR — attendance, leave, payroll | Low (Phase 4) |
| FR-041 | AI Chat interface (natural language interaction with any agent) | Critical |
| FR-042 | AI action logging (every action recorded with reasoning) | Critical |
| FR-043 | Human-in-the-loop (approve/reject AI actions for high-value items) | High |

### 5.7 Dashboard & Reports

| ID | Requirement | Priority |
|---|---|---|
| FR-044 | Real-time dashboard (revenue, orders, stock, leads) | Critical |
| FR-045 | Sales reports (by period, product, customer, rep) | High |
| FR-046 | Inventory reports (stock levels, movements, valuation) | High |
| FR-047 | Finance reports (P&L, cash flow, expenses) | Medium |
| FR-048 | AI usage reports (tasks completed, costs, accuracy) | High |
| FR-049 | Export reports to PDF/Excel | Medium |

### 5.8 Settings & Configuration

| ID | Requirement | Priority |
|---|---|---|
| FR-050 | Company profile (name, logo, address, tax info) | Critical |
| FR-051 | User management (invite, edit, deactivate) | Critical |
| FR-052 | Role and permission management | Critical |
| FR-053 | Notification preferences (email, SMS, WhatsApp, push) | Medium |
| FR-054 | AI employee configuration (enable/disable, set rules) | High |
| FR-055 | API key management (for integrations) | Medium |
| FR-056 | Branding (custom logo, colors for quotation PDFs) | Medium |

---

## 6. Non-Functional Requirements

### 6.1 Performance

| ID | Requirement | Target |
|---|---|---|
| NFR-001 | API response time (p95) | < 200ms |
| NFR-002 | Page load time | < 2 seconds |
| NFR-003 | AI agent response time | < 5 seconds |
| NFR-004 | Concurrent users per tenant | 50+ |
| NFR-005 | Database query time (p95) | < 100ms |

### 6.2 Scalability

| ID | Requirement | Target |
|---|---|---|
| NFR-006 | Support 1,000+ tenants | By Year 2 |
| NFR-007 | Support 100,000+ records per tenant | By Year 1 |
| NFR-008 | Horizontal scaling for backend | Via Docker/K8s |
| NFR-009 | Database connection pooling | 100+ connections |

### 6.3 Security

| ID | Requirement | Target |
|---|---|---|
| NFR-010 | Data encryption at rest | AES-256 |
| NFR-011 | Data encryption in transit | TLS 1.3 |
| NFR-012 | OWASP Top 10 compliance | All 10 addressed |
| NFR-013 | Rate limiting per tenant | 100 req/min |
| NFR-014 | Audit logging for all data changes | Every CREATE/UPDATE/DELETE |
| NFR-015 | GDPR compliance (data export, deletion) | By launch |

### 6.4 Reliability

| ID | Requirement | Target |
|---|---|---|
| NFR-016 | System uptime | 99.9% |
| NFR-017 | Automated backups | Daily |
| NFR-018 | Disaster recovery time | < 4 hours |
| NFR-019 | Zero data loss | RPO = 0 |

### 6.5 Observability

| ID | Requirement | Target |
|---|---|---|
| NFR-020 | Correlation ID on every request | 100% coverage |
| NFR-021 | 10 logging tables operational | By MVP launch |
| NFR-022 | Real-time monitoring dashboard | Prometheus + Grafana |
| NFR-023 | Error alerting | Sentry + Slack/Email |
| NFR-024 | AI cost tracking per tenant | Per-request granularity |

---

## 7. Business Rules

### Sales Rules
- Quotation validity: configurable (default 15 days)
- Quotation requires at least 1 product line item
- Discount approval: > 10% requires manager approval
- Follow-up frequency: configurable (default every 3 days)
- Lead scoring: based on interaction frequency, deal size, recency

### Inventory Rules
- Low stock threshold: configurable per product (default 10 units)
- Reorder point: calculated from average daily sales x lead time
- Dead stock: no movement for 90+ days
- Stock adjustment requires reason and approval

### Finance Rules
- Invoice due date: configurable (default 30 days)
- Payment reminder: 3 days before due, on due date, 3 days after
- Expense categories: predefined + custom
- Tax rates: configurable per product/service

### AI Rules
- High-value actions (> ₹1L) require human approval
- AI must log reasoning for every decision
- AI cost per tenant cannot exceed plan limits
- AI actions are reversible within 24 hours
- Fallback to human when AI confidence < 70%

---

## 8. Constraints

### Technical Constraints
- Must use open-source or affordable technologies (no expensive licenses)
- Must support Indian languages (Hindi, Tamil) in Phase 2
- Must work on low-bandwidth connections (India's tier-2/3 cities)
- Mobile-responsive (not a separate app for MVP)

### Business Constraints
- Solo founder for first 3–6 months
- Limited budget (bootstrapped)
- Must generate revenue by Month 6
- Cannot afford dedicated DevOps initially (use managed services)

### Regulatory Constraints
- GDPR compliance for data handling
- Indian IT Act compliance
- GST-compliant invoice generation
- Data residency: India for Indian customers

---

## 9. Assumptions

1. LLM API costs will continue to decrease over time
2. SMBs in India are ready to adopt AI-powered tools
3. A single founder can build MVP in 6 months with AI coding assistance
4. Sales AI is the highest-value AI employee for initial customers
5. Customers will pay ₹8K–25K/month if ROI is demonstrated
6. Multi-tenant architecture overhead is acceptable for MVP
7. Cloud hosting costs will be manageable at ₹50K–1L/month for first 100 customers

---

## 10. Dependencies

| Dependency | Type | Risk | Mitigation |
|---|---|---|---|
| OpenAI/Claude/Gemini API availability | External | Medium | Provider-agnostic layer, multiple providers |
| PostgreSQL hosting | External | Low | Multiple cloud options (Supabase, AWS RDS, self-hosted) |
| Email delivery service | External | Low | SendGrid, AWS SES, or Resend |
| WhatsApp Business API | External | Medium | Start with email, add WhatsApp in Phase 2 |
| Payment gateway (Razorpay/Stripe) | External | Low | Well-documented, reliable services |
| Domain and SSL | External | Low | Standard procurement |

---

## 11. Acceptance Criteria

### MVP is complete when:

- [ ] User can register, log in, and set up a company
- [ ] User can add customers and products
- [ ] User can create quotations manually
- [ ] AI Sales Employee can score leads
- [ ] AI Sales Employee can generate quotations from natural language
- [ ] AI Sales Employee can send follow-up emails
- [ ] Dashboard shows key metrics (revenue, leads, quotations)
- [ ] Multi-tenant isolation is verified (Tenant A cannot see Tenant B data)
- [ ] RBAC works (Employee cannot access Admin features)
- [ ] All actions are logged with Correlation IDs
- [ ] System handles 50 concurrent users without degradation
- [ ] At least 1 real customer is using the platform

---

## Summary

| Aspect | Detail |
|---|---|
| **Total Functional Requirements** | 56 (FR-001 to FR-056) |
| **Total Non-Functional Requirements** | 24 (NFR-001 to NFR-024) |
| **Total Business Rules** | 15+ across Sales, Inventory, Finance, AI |
| **MVP Acceptance Criteria** | 12 checkpoints |
| **Priority Distribution** | Critical: 22, High: 20, Medium: 14 |

---

**Next document: 04_User_Personas.md**
