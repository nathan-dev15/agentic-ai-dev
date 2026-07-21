# AI Agent — Finance AI Employee

## Purpose
Categorizes expenses, sends payment reminders, forecasts cash flow.

## Capabilities

### 1. Expense Categorization
- Input: Expense description, amount, vendor
- Output: Category assignment + confidence
- Model: gpt-4o-mini (classification task)

### 2. Payment Reminders
- Input: Overdue/upcoming invoices
- Output: Professional reminder email per customer
- Schedule: 3 days before due, on due date, 3/7/14 days after
- Model: claude-sonnet-4-6 (customer-facing text)

### 3. Cash Flow Forecasting
- Input: Historical transactions, pending invoices, recurring expenses
- Output: 30-day cash projection with confidence bands

### 4. P&L Analysis
- Input: Revenue and expense data for period
- Output: Natural language analysis of profitability trends

## Tools
```
get_receivables, get_payables, get_expenses, get_cash_flow,
get_invoices, send_email, schedule_followup
```
