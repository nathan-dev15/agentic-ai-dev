# Koobrain — Features Document

**Version:** 1.0  
**Date:** July 20, 2026  
**Author:** Founder  
**Status:** Draft

---

## Feature Phases

### Phase 1: MVP (Month 1–6)
### Phase 2: Core Expansion (Month 7–9)
### Phase 3: AI Advanced (Month 10–12)
### Phase 4: Growth & Scale (Year 2+)

---

## Module 1: Authentication

| Feature | Phase | Priority | Description |
|---|---|---|---|
| Email/Password Login | 1 | Critical | JWT-based authentication |
| Registration | 1 | Critical | Company + admin user creation |
| Forgot Password | 1 | Critical | Email-based password reset |
| Google SSO | 2 | High | Login with Google account |
| Microsoft SSO | 2 | High | Login with Microsoft account |
| MFA (2FA) | 2 | High | TOTP-based two-factor auth |
| Session Management | 1 | Critical | Active sessions, logout all devices |
| Account Lockout | 1 | High | Lock after 5 failed attempts |

---

## Module 2: Company & Tenant Management

| Feature | Phase | Priority | Description |
|---|---|---|---|
| Company Setup | 1 | Critical | Name, logo, address, tax info, industry |
| Branch Management | 2 | Medium | Multiple branches per company |
| Department Setup | 2 | Medium | Sales, Operations, Finance, HR |
| User Invitation | 1 | Critical | Invite users via email with role assignment |
| Role Management | 1 | Critical | 5 predefined roles + custom roles (future) |
| Permission Matrix | 1 | Critical | Module-level and action-level permissions |
| Company Branding | 2 | Medium | Logo, colors for quotation PDFs |

---

## Module 3: CRM (Customer Relationship Management)

| Feature | Phase | Priority | Description |
|---|---|---|---|
| Customer CRUD | 1 | Critical | Add, edit, delete, search customers |
| Customer Profile | 1 | Critical | 360-view: orders, quotations, invoices, interactions |
| Lead Management | 1 | Critical | Lead capture, pipeline stages, assignment |
| Lead Scoring (AI) | 1 | Critical | AI ranks leads by conversion probability |
| Opportunity Tracking | 1 | High | Deal value, expected close date, probability |
| Activity Logging | 1 | High | Log calls, emails, meetings, notes per customer |
| Follow-up Scheduler | 1 | Critical | Manual + AI-automated follow-ups |
| Follow-up Automation (AI) | 1 | Critical | AI sends email/WhatsApp on schedule |
| Contact Management | 2 | Medium | Multiple contacts per customer company |
| Import/Export CSV | 1 | Medium | Bulk import customers from spreadsheet |
| Pipeline Kanban View | 1 | High | Drag-drop lead stages |
| Customer Tags/Segments | 2 | Medium | Group customers by tag for bulk actions |

---

## Module 4: Inventory

| Feature | Phase | Priority | Description |
|---|---|---|---|
| Product Catalog | 1 | Critical | Name, SKU, category, price, description, images |
| Category Management | 1 | High | Hierarchical product categories |
| Stock Tracking | 1 | Critical | Current stock per product per warehouse |
| Warehouse Management | 2 | High | Multiple warehouses, stock per location |
| Stock Movements | 1 | Critical | Stock in, stock out, transfer, adjustment |
| Low Stock Alerts | 1 | Critical | Configurable threshold per product |
| Demand Forecasting (AI) | 2 | High | AI predicts next 7/14/30 day demand |
| Dead Stock Detection (AI) | 2 | Medium | AI identifies products with no movement 90+ days |
| Reorder Recommendation (AI) | 2 | High | AI suggests what and how much to reorder |
| Supplier Management | 2 | High | Supplier profiles, products supplied, pricing |
| Batch Tracking | 3 | Medium | Track products by manufacturing batch |
| Serial Number Tracking | 3 | Medium | Unique serial per unit |
| Barcode/QR Code | 3 | Medium | Generate and scan product codes |
| Stock Valuation Report | 2 | Medium | Total inventory value at cost/sell price |

---

## Module 5: Sales

| Feature | Phase | Priority | Description |
|---|---|---|---|
| Quotation Builder | 1 | Critical | Create quotation with products, quantities, pricing |
| AI Quotation Generator | 1 | Critical | AI creates quotation from natural language request |
| Quotation PDF | 1 | High | Generate branded PDF with company logo, terms |
| Quotation Email/Share | 1 | High | Send quotation via email or WhatsApp |
| Quotation Tracking | 1 | High | Track viewed, accepted, rejected, expired |
| Quotation to Order | 1 | High | Convert accepted quotation to sales order |
| Sales Order Management | 2 | High | Track order fulfillment |
| Invoice Generation | 2 | High | Generate invoice from sales order |
| Payment Recording | 2 | High | Record payments against invoices |
| Discount Management | 2 | Medium | Percentage/fixed discounts with approval rules |
| Sales Pipeline Dashboard | 1 | High | Visual pipeline with deal values |
| Sales Reports | 1 | High | By period, product, customer, rep |
| Sales Forecasting (AI) | 3 | Medium | AI predicts monthly/quarterly revenue |

---

## Module 6: Purchase & Procurement

| Feature | Phase | Priority | Description |
|---|---|---|---|
| Purchase Order Creation | 2 | High | Create PO with products, supplier, terms |
| PO Approval Workflow | 3 | Medium | Manager approval for POs above threshold |
| Goods Receipt | 2 | High | Record received goods against PO |
| Vendor Invoice | 2 | High | Record supplier invoice |
| Supplier Comparison (AI) | 3 | Medium | AI compares supplier pricing, delivery times |
| Purchase Planning (AI) | 3 | Medium | AI recommends purchase plan based on demand |
| Price Prediction (AI) | 4 | Low | AI predicts supplier price trends |

---

## Module 7: Finance

| Feature | Phase | Priority | Description |
|---|---|---|---|
| Invoice Management | 2 | High | Create, track, send invoices |
| Expense Recording | 2 | High | Log expenses with categories, receipts |
| Expense Categorization (AI) | 3 | Medium | AI auto-categorizes expenses |
| Payment Tracking | 2 | High | Track payments received and made |
| Payment Reminders (AI) | 2 | High | AI sends reminders before/on/after due date |
| Cash Flow Dashboard | 2 | High | Real-time cash in/out visualization |
| Cash Flow Forecasting (AI) | 3 | Medium | AI predicts 30-day cash flow |
| P&L Report | 2 | Medium | Profit and loss statement |
| Tax Management | 3 | Medium | GST calculation, tax reports |
| Ledger | 3 | Medium | Account-wise transaction ledger |

---

## Module 8: AI Employees

| Feature | Phase | Priority | Description |
|---|---|---|---|
| AI Chat Interface | 1 | Critical | Natural language chat with AI employees |
| AI Sales Employee | 1 | Critical | Lead scoring, quotation gen, follow-ups |
| AI Inventory Employee | 2 | High | Forecasting, alerts, reorder |
| AI Finance Employee | 2 | High | Invoice processing, reminders, cash flow |
| AI CEO Dashboard | 3 | Medium | Business summary, risks, recommendations |
| AI Procurement Employee | 3 | Medium | Supplier comparison, PO generation |
| AI Support Employee | 3 | Medium | Ticket handling, FAQ, chat |
| AI HR Employee | 4 | Low | Attendance, leave, payroll |
| AI Action Log | 1 | Critical | Every AI action logged with reasoning |
| AI Confidence Score | 1 | High | AI shows confidence level per action |
| Human-in-the-Loop | 1 | High | Approve/reject AI actions for high-value items |
| AI Settings | 1 | High | Enable/disable agents, set rules, thresholds |
| Multi-Model Routing | 2 | High | Route tasks to Claude/GPT/Gemini by cost/speed |
| RAG (Company Knowledge) | 2 | High | AI uses company docs/data for context |
| AI Memory | 2 | High | AI remembers past interactions per customer |
| Prompt Library | 3 | Medium | Predefined prompts for common tasks |
| Workflow Builder (AI) | 4 | Low | Create custom AI workflows (no-code) |

---

## Module 9: Dashboard & Reports

| Feature | Phase | Priority | Description |
|---|---|---|---|
| Main Dashboard | 1 | Critical | KPIs: revenue, leads, orders, stock alerts |
| Sales Dashboard | 1 | High | Pipeline, quotations, conversion rate |
| Inventory Dashboard | 2 | High | Stock levels, movements, alerts |
| Finance Dashboard | 2 | High | Cash flow, receivables, payables |
| AI Usage Dashboard | 2 | High | Tasks completed, cost, accuracy per agent |
| Custom Date Ranges | 1 | High | Today, this week, this month, custom |
| Export to PDF | 2 | Medium | Download any report as PDF |
| Export to Excel | 2 | Medium | Download data as Excel/CSV |
| Scheduled Reports | 3 | Medium | Auto-email daily/weekly reports |

---

## Module 10: Settings & Configuration

| Feature | Phase | Priority | Description |
|---|---|---|---|
| Company Profile | 1 | Critical | Name, logo, address, tax ID |
| User Management | 1 | Critical | Invite, edit, deactivate users |
| Role & Permissions | 1 | Critical | Manage roles and access levels |
| Notification Preferences | 2 | Medium | Email, SMS, WhatsApp, push toggles |
| AI Configuration | 1 | High | Enable/disable AI employees, set rules |
| Integration Settings | 3 | Medium | API keys for third-party services |
| Branding | 2 | Medium | Custom logo/colors for documents |
| Theme (Dark/Light) | 2 | Medium | User-selectable theme |
| Keyboard Shortcuts | 3 | Low | Power-user shortcuts |

---

## Module 11: Audit & Logging

| Feature | Phase | Priority | Description |
|---|---|---|---|
| Audit Log | 1 | Critical | Track all data changes (who, what, when) |
| Login History | 1 | High | Track all login attempts with IP, device |
| AI Action History | 1 | Critical | Every AI decision logged with reasoning |
| API Logs | 1 | High | Request/response logging with timing |
| Error Logs | 1 | Critical | All errors with stack traces |
| Security Alerts | 2 | High | Failed logins, unauthorized access attempts |

---

## Module 12: Super Admin Portal

| Feature | Phase | Priority | Description |
|---|---|---|---|
| Platform Dashboard | 1 | Critical | Total tenants, users, revenue, AI cost, health |
| Tenant Management | 1 | Critical | Create, suspend, delete tenants |
| Subscription Management | 2 | High | Assign plans, manage billing |
| AI Provider Config | 1 | High | API keys, routing rules per provider |
| Feature Flags | 2 | High | Enable/disable features per tenant |
| Platform Monitoring | 1 | High | API health, DB health, queue health |
| Revenue Dashboard | 2 | Medium | MRR, ARR, churn, LTV |

---

## Feature Count Summary

| Phase | Features | Focus |
|---|---|---|
| Phase 1 (MVP) | ~45 | Auth, CRM, Sales AI, Dashboard, Quotations |
| Phase 2 (Core) | ~35 | Inventory, Finance, Multi-model AI, Reports |
| Phase 3 (AI Advanced) | ~25 | CEO AI, Procurement AI, Forecasting, Workflows |
| Phase 4 (Growth) | ~15 | HR AI, Advanced analytics, Marketplace |
| **Total** | **~120** | **Complete enterprise platform** |

---

**Next document: 06_User_Stories.md**
