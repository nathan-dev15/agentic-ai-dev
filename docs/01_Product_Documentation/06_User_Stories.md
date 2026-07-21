# Koobrain — User Stories

**Version:** 1.0  
**Date:** July 20, 2026  
**Author:** Founder  
**Status:** Draft

---

## Format

> As a **[role]**, I want to **[action]**, so that **[benefit]**.

Priority: **C** = Critical (MVP), **H** = High, **M** = Medium, **L** = Low

---

## Authentication (8 Stories)

| ID | Story | Priority |
|---|---|---|
| US-001 | As a **new user**, I want to **register with my email and create a company**, so that **I can start using Koobrain**. | C |
| US-002 | As a **registered user**, I want to **log in with email and password**, so that **I can access my company's data**. | C |
| US-003 | As a **user who forgot my password**, I want to **reset it via email link**, so that **I can regain access**. | C |
| US-004 | As a **tenant admin**, I want to **invite team members by email with a specific role**, so that **they can access relevant features**. | C |
| US-005 | As a **security-conscious user**, I want to **enable 2FA on my account**, so that **my data is more secure**. | H |
| US-006 | As a **user**, I want to **log in with Google or Microsoft SSO**, so that **I don't need another password**. | H |
| US-007 | As a **tenant admin**, I want to **see all active sessions and revoke any**, so that **I can manage security**. | H |
| US-008 | As a **user**, I want to **be locked out after 5 failed attempts**, so that **brute-force attacks are prevented**. | H |

---

## CRM & Customers (12 Stories)

| ID | Story | Priority |
|---|---|---|
| US-009 | As a **sales manager**, I want to **add a new customer with name, email, phone, and company**, so that **I can track interactions**. | C |
| US-010 | As a **sales manager**, I want to **view a customer's complete history** (orders, quotations, invoices, notes), so that **I have full context before a call**. | C |
| US-011 | As a **sales rep**, I want to **search and filter customers by name, company, or tag**, so that **I can find them quickly**. | C |
| US-012 | As a **sales manager**, I want to **import customers from a CSV file**, so that **I can migrate from my old system**. | M |
| US-013 | As a **sales rep**, I want to **add a new lead and assign it to a pipeline stage**, so that **I can track its progress**. | C |
| US-014 | As a **sales rep**, I want to **drag leads between pipeline stages on a kanban board**, so that **I can update status visually**. | H |
| US-015 | As a **sales rep**, I want to **log a call/meeting/note against a customer**, so that **the interaction is recorded**. | H |
| US-016 | As a **sales manager**, I want to **see all leads sorted by AI score**, so that **my team focuses on the hottest ones**. | C |
| US-017 | As a **sales rep**, I want to **schedule a follow-up for a specific date**, so that **I don't forget**. | C |
| US-018 | As a **sales manager**, I want to **see overdue follow-ups across all reps**, so that **no lead is forgotten**. | H |
| US-019 | As a **sales rep**, I want to **AI to automatically send follow-up emails on my behalf**, so that **leads are nurtured without manual effort**. | C |
| US-020 | As a **sales manager**, I want to **see conversion rates by stage and rep**, so that **I can identify bottlenecks**. | H |

---

## Sales & Quotations (10 Stories)

| ID | Story | Priority |
|---|---|---|
| US-021 | As a **sales rep**, I want to **create a quotation by selecting a customer and adding products**, so that **I can send a professional proposal**. | C |
| US-022 | As a **sales rep**, I want to **tell AI "create a quotation for Customer X for 100 units of Product Y"**, so that **the quotation is generated in seconds**. | C |
| US-023 | As a **sales rep**, I want to **download the quotation as a branded PDF**, so that **I can share it professionally**. | H |
| US-024 | As a **sales rep**, I want to **send the quotation via email directly from Koobrain**, so that **I don't switch tools**. | H |
| US-025 | As a **sales manager**, I want to **see all pending quotations and their expiry dates**, so that **I can prioritize follow-ups**. | H |
| US-026 | As a **sales rep**, I want to **convert an accepted quotation into a sales order**, so that **the order is tracked**. | H |
| US-027 | As a **sales rep**, I want to **apply a discount and get manager approval if it exceeds 10%**, so that **pricing is controlled**. | M |
| US-028 | As a **sales manager**, I want to **AI to follow up on expiring quotations automatically**, so that **we don't lose deals**. | C |
| US-029 | As a **sales manager**, I want to **see total pipeline value and expected revenue**, so that **I can forecast accurately**. | H |
| US-030 | As a **CEO**, I want to **see quotation-to-order conversion rate**, so that **I understand sales efficiency**. | H |

---

## Inventory (8 Stories)

| ID | Story | Priority |
|---|---|---|
| US-031 | As an **inventory manager**, I want to **add products with SKU, price, and category**, so that **my catalog is organized**. | C |
| US-032 | As an **inventory manager**, I want to **see current stock levels for all products**, so that **I know what's available**. | C |
| US-033 | As an **inventory manager**, I want to **record stock in/out/adjustment with reason**, so that **movements are tracked**. | C |
| US-034 | As an **inventory manager**, I want to **receive alerts when stock drops below threshold**, so that **I can reorder in time**. | C |
| US-035 | As an **inventory manager**, I want to **AI to predict demand for next 7/14/30 days**, so that **I order the right quantity**. | H |
| US-036 | As an **inventory manager**, I want to **AI to identify dead stock (no movement 90+ days)**, so that **I can discount or liquidate**. | M |
| US-037 | As an **inventory manager**, I want to **AI to recommend what to reorder and how much**, so that **I don't run out or over-order**. | H |
| US-038 | As an **inventory manager**, I want to **see stock across multiple warehouses**, so that **I can transfer between locations**. | H |

---

## Finance (8 Stories)

| ID | Story | Priority |
|---|---|---|
| US-039 | As a **finance manager**, I want to **create an invoice from a sales order**, so that **billing is linked to orders**. | H |
| US-040 | As a **finance manager**, I want to **record a payment against an invoice**, so that **receivables are updated**. | H |
| US-041 | As a **finance manager**, I want to **AI to send payment reminders 3 days before, on, and 3 days after due date**, so that **collections improve**. | H |
| US-042 | As a **finance manager**, I want to **log expenses with category and receipt**, so that **spending is tracked**. | H |
| US-043 | As a **finance manager**, I want to **see cash flow dashboard (money in vs money out)**, so that **I know our cash position**. | H |
| US-044 | As a **finance manager**, I want to **AI to forecast cash flow for next 30 days**, so that **I can plan payments**. | M |
| US-045 | As a **finance manager**, I want to **generate P&L report for any period**, so that **I know profitability**. | M |
| US-046 | As a **CEO**, I want to **see outstanding receivables and payables**, so that **I understand financial health**. | H |

---

## AI Employees (10 Stories)

| ID | Story | Priority |
|---|---|---|
| US-047 | As a **user**, I want to **chat with AI in natural language**, so that **I can ask questions or give instructions without navigating menus**. | C |
| US-048 | As a **CEO**, I want to **ask "How is my business today?" and get a plain-language summary**, so that **I don't need to read reports**. | M |
| US-049 | As a **sales rep**, I want to **tell AI "follow up with all leads from last week"**, so that **it sends personalized messages**. | C |
| US-050 | As a **CEO**, I want to **see every AI action with its reasoning**, so that **I can trust and verify AI decisions**. | C |
| US-051 | As a **tenant admin**, I want to **enable/disable specific AI employees**, so that **I only use what I need**. | H |
| US-052 | As a **tenant admin**, I want to **set rules for AI** (e.g., "never offer > 15% discount"), so that **AI respects business policies**. | H |
| US-053 | As a **user**, I want to **approve or reject AI actions before execution for items > ₹1L**, so that **high-value decisions have human oversight**. | H |
| US-054 | As a **tenant admin**, I want to **see AI cost breakdown** (tokens used, cost per agent, cost per task), so that **I can manage expenses**. | H |
| US-055 | As a **user**, I want to **AI to remember past conversations and customer context**, so that **interactions feel continuous**. | H |
| US-056 | As a **sales rep**, I want to **AI to use our product catalog and pricing to generate accurate quotations**, so that **I don't correct errors**. | C |

---

## Dashboard & Reports (6 Stories)

| ID | Story | Priority |
|---|---|---|
| US-057 | As a **CEO**, I want to **see a real-time dashboard with revenue, orders, leads, and stock alerts**, so that **I have a pulse on the business**. | C |
| US-058 | As a **sales manager**, I want to **see sales reports by rep, product, customer, and period**, so that **I can identify trends**. | H |
| US-059 | As an **inventory manager**, I want to **see inventory reports** (stock levels, movements, valuation), so that **I can make informed decisions**. | H |
| US-060 | As a **CEO**, I want to **see AI usage reports** (tasks completed, accuracy, cost), so that **I can evaluate AI ROI**. | H |
| US-061 | As a **manager**, I want to **export any report to PDF or Excel**, so that **I can share with stakeholders**. | M |
| US-062 | As a **CEO**, I want to **receive a daily AI-generated business summary via email**, so that **I'm informed before I open the app**. | M |

---

## Settings & Admin (6 Stories)

| ID | Story | Priority |
|---|---|---|
| US-063 | As a **tenant admin**, I want to **update company profile** (name, logo, address, tax ID), so that **documents are branded correctly**. | C |
| US-064 | As a **tenant admin**, I want to **manage users** (invite, edit role, deactivate), so that **team access is controlled**. | C |
| US-065 | As a **tenant admin**, I want to **configure notification preferences**, so that **I get alerts through my preferred channel**. | M |
| US-066 | As a **user**, I want to **switch between dark and light theme**, so that **the interface suits my preference**. | M |
| US-067 | As a **super admin**, I want to **create and manage tenant accounts**, so that **new customers can be onboarded**. | C |
| US-068 | As a **super admin**, I want to **monitor platform health** (API, DB, queue, AI), so that **issues are caught early**. | C |

---

## Summary

| Category | Stories | Critical | High | Medium |
|---|---|---|---|---|
| Authentication | 8 | 4 | 4 | 0 |
| CRM & Customers | 12 | 6 | 5 | 1 |
| Sales & Quotations | 10 | 4 | 5 | 1 |
| Inventory | 8 | 4 | 3 | 1 |
| Finance | 8 | 0 | 6 | 2 |
| AI Employees | 10 | 4 | 5 | 1 |
| Dashboard & Reports | 6 | 1 | 3 | 2 |
| Settings & Admin | 6 | 3 | 0 | 3 |
| **Total** | **68** | **26** | **31** | **11** |

---

**Next document: 07_Modules.md**
