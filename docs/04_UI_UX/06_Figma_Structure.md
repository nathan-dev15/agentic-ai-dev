# Koobrain — Figma Structure

## Figma File Organization

```
Koobrain Design
│
├── 01 Design System
│   ├── Colors (light + dark tokens)
│   ├── Typography (scale + hierarchy)
│   ├── Spacing (4-8-12-16-24-32)
│   ├── Icons (Lucide icon set)
│   ├── Shadows & Borders
│   └── Grid & Breakpoints
│
├── 02 Components
│   ├── Buttons (all variants + states)
│   ├── Inputs (text, select, date, search, toggle)
│   ├── Tables (with sort, filter, pagination, skeleton)
│   ├── Cards (stat, info, action, AI)
│   ├── Badges (status colors)
│   ├── Dialogs (confirm, form, info)
│   ├── Toast (success, error, warning, AI)
│   ├── Navigation (sidebar, header, breadcrumb, tabs)
│   ├── Empty States (per module)
│   ├── Skeleton Loaders
│   └── AI Components (chat bubble, action card, score badge)
│
├── 03 Authentication
│   ├── Login
│   ├── Register
│   ├── Forgot Password
│   ├── MFA Setup
│   └── Accept Invitation
│
├── 04 Onboarding
│   ├── Step 1: Company Profile
│   ├── Step 2: Add Products
│   ├── Step 3: Add Customers
│   └── Step 4: Enable AI
│
├── 05 Dashboard
│   ├── Main Dashboard (KPIs + widgets)
│   ├── AI Recommendations
│   └── Quick Actions
│
├── 06 CRM
│   ├── Customer List (table view)
│   ├── Customer Detail (360 view)
│   ├── Lead Pipeline (kanban)
│   ├── Lead Detail
│   └── Activity Timeline
│
├── 07 Sales
│   ├── Quotation List
│   ├── Quotation Builder
│   ├── Quotation PDF Preview
│   ├── Sales Order List
│   └── Invoice List
│
├── 08 Inventory
│   ├── Product List
│   ├── Product Detail
│   ├── Stock Overview
│   ├── Stock Alerts
│   └── Supplier List
│
├── 09 Finance
│   ├── Finance Dashboard
│   ├── Invoice List
│   ├── Expense List
│   ├── Cash Flow Chart
│   └── P&L Report
│
├── 10 AI
│   ├── AI Chat Interface
│   ├── AI Task History
│   ├── AI Agent Settings
│   └── AI Usage Dashboard
│
├── 11 Reports
│   ├── Sales Report
│   ├── Inventory Report
│   └── AI Report
│
├── 12 Settings
│   ├── Company Profile
│   ├── User Management
│   ├── Roles & Permissions
│   └── AI Configuration
│
├── 13 Admin (Super Admin)
│   ├── Platform Dashboard
│   ├── Tenant List
│   ├── Billing Management
│   └── System Monitoring
│
└── 14 Mobile (Responsive)
    ├── Mobile Dashboard
    ├── Mobile Customer List
    ├── Mobile AI Chat
    └── Mobile Navigation (bottom tabs)
```

## MVP Screens (Design First)
Only these screens need to be designed before coding:

```
Priority 1 (Week 3):
  ✅ Login
  ✅ Dashboard
  ✅ Sidebar + Header
  ✅ Customer List
  ✅ AI Chat

Priority 2 (Week 4):
  ✅ Quotation Builder
  ✅ Lead Pipeline (Kanban)
  ✅ Product List
  ✅ Settings (Company Profile)
  ✅ Empty States

Everything else: design while coding (iterate with real data)
```
