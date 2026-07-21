# Koobrain — Modules Document

**Version:** 1.0  
**Date:** July 20, 2026  
**Author:** Founder  
**Status:** Draft

---

## Module Overview

Koobrain has 12 modules organized by business function. Each module is self-contained with its own database tables, API endpoints, UI pages, and (where applicable) AI capabilities.

---

## Module Map

| # | Module | Phase | AI Powered | Description |
|---|---|---|---|---|
| 1 | Authentication | 1 | No | Login, register, MFA, SSO, RBAC |
| 2 | Company Setup | 1 | No | Tenant config, branches, departments |
| 3 | CRM | 1 | Yes (Sales AI) | Customers, leads, pipeline, follow-ups |
| 4 | Inventory | 2 | Yes (Inventory AI) | Products, stock, warehouses, suppliers |
| 5 | Sales | 1 | Yes (Sales AI) | Quotations, orders, invoices |
| 6 | Purchase | 2 | Yes (Procurement AI) | POs, goods receipt, vendor invoices |
| 7 | Finance | 2 | Yes (Finance AI) | Expenses, payments, cash flow, tax |
| 8 | HR | 4 | Yes (HR AI) | Employees, attendance, leave, payroll |
| 9 | AI Employees | 1 | Yes (All) | Chat, agents, memory, RAG, tool calling |
| 10 | Dashboard & Reports | 1 | Yes (CEO AI) | KPIs, analytics, exports |
| 11 | Settings | 1 | No | Company, users, roles, notifications |
| 12 | Super Admin | 1 | No | Tenants, billing, monitoring, AI providers |

---

## Module 1: Authentication

**Purpose:** Secure user access and identity management.

| Component | Details |
|---|---|
| **Pages** | Login, Register, Forgot Password, Reset Password, MFA Setup |
| **Database** | User, Session, PasswordReset, MFASecret |
| **APIs** | POST /auth/login, POST /auth/register, POST /auth/reset-password, POST /auth/mfa/verify |
| **Permissions** | Public (login, register), Authenticated (profile, logout) |
| **AI Features** | None |
| **Notifications** | Welcome email, Password reset email, Login from new device alert |
| **Audit** | Login attempts, Password changes, MFA enable/disable |
| **Dependencies** | None (foundation module) |

---

## Module 2: Company Setup

**Purpose:** Configure the tenant's company profile and organizational structure.

| Component | Details |
|---|---|
| **Pages** | Company Profile, Branches, Departments, Onboarding Wizard |
| **Database** | Company, Branch, Department |
| **APIs** | CRUD /companies, CRUD /branches, CRUD /departments |
| **Permissions** | Tenant Admin only |
| **AI Features** | None (future: AI-guided onboarding) |
| **Notifications** | Setup completion email |
| **Audit** | Company profile changes |
| **Dependencies** | Authentication |

---

## Module 3: CRM

**Purpose:** Manage customer relationships, leads, and sales pipeline.

| Component | Details |
|---|---|
| **Pages** | Customer List, Customer Detail, Lead Pipeline (Kanban), Activity Log, Follow-up Calendar |
| **Database** | Customer, Lead, Opportunity, Activity, FollowUp, Contact |
| **APIs** | CRUD /customers, CRUD /leads, CRUD /activities, CRUD /followups, GET /leads/scores |
| **Permissions** | Employee: own customers. Manager: team customers. Admin: all. |
| **AI Features** | Lead scoring, Auto follow-ups, Customer insights, Churn prediction |
| **Notifications** | Follow-up reminders, Lead score changes, New lead assigned |
| **Audit** | Customer create/edit/delete, Lead stage changes |
| **Dependencies** | Authentication, Company Setup |

---

## Module 4: Inventory

**Purpose:** Track products, stock levels, and supply chain.

| Component | Details |
|---|---|
| **Pages** | Product List, Product Detail, Stock Overview, Warehouse View, Stock Movements, Supplier List |
| **Database** | Product, Category, Warehouse, Stock, StockMovement, Batch, SerialNumber, Supplier |
| **APIs** | CRUD /products, CRUD /warehouses, CRUD /stock, POST /stock/movements, CRUD /suppliers |
| **Permissions** | Employee: view. Manager: view + adjust. Admin: all + config. |
| **AI Features** | Demand forecasting, Low stock prediction, Dead stock detection, Reorder recommendations |
| **Notifications** | Low stock alerts, Reorder suggestions, Dead stock report |
| **Audit** | Stock adjustments, Product price changes |
| **Dependencies** | Authentication, Company Setup |

---

## Module 5: Sales

**Purpose:** Manage quotations, sales orders, and revenue generation.

| Component | Details |
|---|---|
| **Pages** | Quotation Builder, Quotation List, Quotation Detail, Sales Order List, Invoice List |
| **Database** | Quotation, QuotationItem, SalesOrder, SalesOrderItem, Invoice, Payment |
| **APIs** | CRUD /quotations, POST /quotations/generate-ai, POST /quotations/{id}/convert, CRUD /invoices, POST /payments |
| **Permissions** | Employee: create quotations. Manager: approve discounts. Admin: all. |
| **AI Features** | AI quotation generation, Auto follow-up on expiring quotes, Sales forecasting |
| **Notifications** | Quotation sent, Quotation viewed, Quotation expiring, Payment received |
| **Audit** | Quotation create/edit, Discount applied, Order created |
| **Dependencies** | CRM, Inventory |

---

## Module 6: Purchase

**Purpose:** Manage procurement from suppliers.

| Component | Details |
|---|---|
| **Pages** | Purchase Order List, PO Builder, Goods Receipt, Vendor Invoice List |
| **Database** | PurchaseOrder, PurchaseOrderItem, GoodsReceipt, VendorInvoice |
| **APIs** | CRUD /purchase-orders, POST /goods-receipts, CRUD /vendor-invoices |
| **Permissions** | Employee: create PO draft. Manager: approve PO. Admin: all. |
| **AI Features** | Supplier comparison, Purchase planning, Price prediction |
| **Notifications** | PO approved, Goods received, Vendor payment due |
| **Audit** | PO create/approve, Goods receipt recorded |
| **Dependencies** | Inventory, Finance |

---

## Module 7: Finance

**Purpose:** Track money in and out, manage financial health.

| Component | Details |
|---|---|
| **Pages** | Finance Dashboard, Invoice List, Expense List, Payment History, Cash Flow Chart, P&L Report |
| **Database** | Expense, ExpenseCategory, Ledger, Transaction, Tax |
| **APIs** | CRUD /expenses, GET /finance/cash-flow, GET /finance/pnl, GET /finance/receivables |
| **Permissions** | Employee: log expenses. Manager: view reports. Admin: all + config. |
| **AI Features** | Auto expense categorization, Payment reminders, Cash flow forecasting |
| **Notifications** | Payment due reminders, Large expense alerts, Cash flow warnings |
| **Audit** | Expense create/edit, Payment recorded, Invoice voided |
| **Dependencies** | Sales, Purchase |

---

## Module 8: HR

**Purpose:** Manage employees, attendance, leave, and payroll.

| Component | Details |
|---|---|
| **Pages** | Employee List, Attendance, Leave Calendar, Payroll |
| **Database** | Employee, Attendance, LeaveRequest, PayrollRecord |
| **APIs** | CRUD /employees, POST /attendance, CRUD /leave, GET /payroll |
| **Permissions** | Employee: own data. Manager: team data. Admin: all. |
| **AI Features** | Attendance anomaly detection, Leave pattern analysis |
| **Notifications** | Leave approved/rejected, Payroll processed, Attendance alert |
| **Audit** | Leave approvals, Payroll changes, Attendance corrections |
| **Dependencies** | Authentication, Company Setup |

---

## Module 9: AI Employees

**Purpose:** Core AI layer that powers all AI employees.

| Component | Details |
|---|---|
| **Pages** | AI Chat, AI Dashboard, AI Settings, AI Action History |
| **Database** | AIAgent, AIConversation, AIPrompt, AIResponse, AITask, AIMemory, AIUsage |
| **APIs** | POST /ai/chat, GET /ai/agents, GET /ai/history, POST /ai/approve, GET /ai/usage |
| **Permissions** | Employee: chat with AI. Manager: view AI actions. Admin: configure AI. |
| **AI Features** | This IS the AI module — chat, agents, memory, RAG, tool calling |
| **Notifications** | AI action requires approval, AI task completed, AI error |
| **Audit** | Every AI action, every tool call, every LLM request |
| **Dependencies** | All other modules (AI interacts with all data) |

---

## Module 10: Dashboard & Reports

**Purpose:** Visualize business data and generate insights.

| Component | Details |
|---|---|
| **Pages** | Main Dashboard, Sales Report, Inventory Report, Finance Report, AI Report |
| **Database** | ReportConfig, ScheduledReport (future) |
| **APIs** | GET /dashboard, GET /reports/sales, GET /reports/inventory, GET /reports/finance, GET /reports/ai |
| **Permissions** | Employee: own dashboard. Manager: department reports. Admin: all reports. |
| **AI Features** | CEO AI business summary, Trend analysis, Anomaly detection |
| **Notifications** | Scheduled report delivery, KPI threshold alerts |
| **Audit** | Report generation, Data export |
| **Dependencies** | CRM, Inventory, Sales, Finance, AI |

---

## Module 11: Settings

**Purpose:** Configure tenant-level settings.

| Component | Details |
|---|---|
| **Pages** | Company Profile, Users, Roles, Notifications, AI Config, Integrations, Branding |
| **Database** | Setting, NotificationPreference, IntegrationConfig |
| **APIs** | CRUD /settings, CRUD /users, CRUD /roles, PUT /notifications/preferences |
| **Permissions** | Tenant Admin only |
| **AI Features** | None |
| **Notifications** | User invited, Role changed, Settings updated |
| **Audit** | All setting changes, User role changes |
| **Dependencies** | Authentication |

---

## Module 12: Super Admin Portal

**Purpose:** Manage the entire Koobrain platform.

| Component | Details |
|---|---|
| **Pages** | Platform Dashboard, Tenant List, Billing, AI Providers, Feature Flags, Monitoring, Audit |
| **Database** | Tenant, Subscription, Plan, FeatureFlag, AIProviderConfig |
| **APIs** | CRUD /admin/tenants, CRUD /admin/plans, PUT /admin/feature-flags, GET /admin/monitoring |
| **Permissions** | Super Admin only |
| **AI Features** | None (manages AI providers for all tenants) |
| **Notifications** | New tenant signup, Billing alerts, System health alerts |
| **Audit** | Tenant create/suspend, Plan changes, Feature flag toggles |
| **Dependencies** | All modules |

---

## Module Dependencies

```
Authentication (foundation)
  ↓
Company Setup
  ↓
CRM ←→ Inventory
  ↓       ↓
Sales → Purchase
  ↓       ↓
Finance ←←←┘
  ↓
Dashboard & Reports
  ↓
AI Employees (connects to ALL)
  ↓
Settings (configures ALL)
  ↓
Super Admin (manages ALL)
```

---

## Module Build Order

| Order | Module | Month | Why This Order |
|---|---|---|---|
| 1 | Authentication | 2 | Everything depends on login and RBAC |
| 2 | Company Setup | 2 | Tenant config needed before data entry |
| 3 | CRM | 3 | Customer data is the foundation |
| 4 | Sales (Quotations) | 3 | Revenue-generating, MVP core |
| 5 | AI Employees (Sales AI) | 3 | MVP differentiator |
| 6 | Dashboard | 3 | Visibility into data |
| 7 | Settings | 3 | Configuration needed |
| 8 | Super Admin | 3 | Tenant management |
| 9 | Inventory | 4 | Next business module |
| 10 | Purchase | 4 | Depends on inventory |
| 11 | Finance | 4 | Depends on sales + purchase |
| 12 | HR | 6+ | Lower priority for MVP |

---

**Next document: 08_Roadmap.md**
