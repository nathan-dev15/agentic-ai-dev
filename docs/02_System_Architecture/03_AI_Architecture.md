# Koobrain — AI Architecture

**Version:** 1.0 | **Date:** July 20, 2026

---

## 1. AI System Overview

```
User Message: "Create quotation for Vikram, 500 Widget X with 5% discount"
    │
    ▼
┌─────────────────────────────────────────────────────┐
│                    AI ROUTER                        │
│  Analyzes intent → Routes to correct agent          │
│  Intent: quotation_generation → Sales Agent         │
└────────────────────┬────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────┐
│                 PLANNER AGENT                       │
│  Breaks task into steps:                            │
│  1. Find customer "Vikram"                          │
│  2. Find product "Widget X"                         │
│  3. Calculate pricing with 5% discount              │
│  4. Generate quotation                              │
│  5. Save as draft                                   │
└────────────────────┬────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────┐
│              SPECIALIZED AGENT (Sales AI)           │
│                                                     │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────┐ │
│  │ Tool Calling │  │   RAG        │  │  Memory   │ │
│  │ get_customer │  │ Company docs │  │ Past      │ │
│  │ get_products │  │ Product info │  │ customer  │ │
│  │ calc_tax     │  │ Price rules  │  │ context   │ │
│  │ save_quote   │  │              │  │           │ │
│  └──────┬──────┘  └──────┬───────┘  └─────┬─────┘ │
│         │                │                 │        │
│         ▼                ▼                 ▼        │
│  ┌─────────────────────────────────────────────┐   │
│  │              LLM PROVIDER                    │   │
│  │     Claude / GPT / Gemini (via router)       │   │
│  └─────────────────────────────────────────────┘   │
└────────────────────┬────────────────────────────────┘
                     │
                     ▼
              Quotation Draft Created
              → Logged in ai_tasks
              → Cost tracked in ai_usage_logs
              → Returned to user for review
```

---

## 2. Agent Hierarchy

```
AI Router (Intent Classification)
│
├── Planner Agent (Task Decomposition)
│   │
│   ├── Sales Agent
│   │   ├── Lead Scoring
│   │   ├── Quotation Generation
│   │   ├── Follow-up Composition
│   │   ├── Pipeline Analysis
│   │   └── Sales Forecasting
│   │
│   ├── Inventory Agent
│   │   ├── Demand Forecasting
│   │   ├── Stock Alert Analysis
│   │   ├── Dead Stock Detection
│   │   ├── Reorder Recommendation
│   │   └── Supplier Comparison
│   │
│   ├── Finance Agent
│   │   ├── Expense Categorization
│   │   ├── Payment Reminder Generation
│   │   ├── Cash Flow Forecasting
│   │   └── P&L Analysis
│   │
│   ├── CEO Agent
│   │   ├── Business Summary
│   │   ├── Risk Identification
│   │   ├── Recommendation Generation
│   │   └── KPI Analysis
│   │
│   ├── Procurement Agent
│   │   ├── Supplier Comparison
│   │   ├── PO Generation
│   │   └── Price Prediction
│   │
│   └── Support Agent
│       ├── Ticket Classification
│       ├── FAQ Matching
│       └── Response Generation
│
└── General Chat (Fallback)
```

---

## 3. LangGraph Implementation

```python
from langgraph.graph import StateGraph, END

class AgentState(TypedDict):
    messages: list
    tenant_id: str
    user_id: str
    agent_type: str
    tools_output: dict
    plan: list
    current_step: int
    final_response: str
    correlation_id: str

# Define the graph
workflow = StateGraph(AgentState)

# Add nodes
workflow.add_node("router", route_to_agent)
workflow.add_node("planner", create_plan)
workflow.add_node("executor", execute_step)
workflow.add_node("tool_caller", call_tools)
workflow.add_node("responder", generate_response)
workflow.add_node("logger", log_task)

# Add edges
workflow.set_entry_point("router")
workflow.add_edge("router", "planner")
workflow.add_edge("planner", "executor")
workflow.add_conditional_edges("executor", should_call_tool, {
    "yes": "tool_caller",
    "no": "responder"
})
workflow.add_edge("tool_caller", "executor")
workflow.add_edge("responder", "logger")
workflow.add_edge("logger", END)

app = workflow.compile()
```

---

## 4. Tool Definitions

```python
TOOLS = {
    # CRM Tools
    "get_customer": {
        "description": "Find customer by name, email, or ID",
        "params": { "query": "string" },
        "returns": "Customer object with contact details and history"
    },
    "get_leads": {
        "description": "Get leads filtered by stage, score, or assigned user",
        "params": { "stage": "string", "min_score": "int" },
        "returns": "List of leads with scores"
    },
    "create_activity": {
        "description": "Log an interaction with a customer",
        "params": { "customer_id": "uuid", "type": "string", "description": "string" },
        "returns": "Created activity"
    },
    
    # Inventory Tools
    "get_products": {
        "description": "Search products by name, SKU, or category",
        "params": { "query": "string", "category": "string" },
        "returns": "List of products with prices and stock levels"
    },
    "check_stock": {
        "description": "Check current stock for a product across warehouses",
        "params": { "product_id": "uuid" },
        "returns": "Stock levels per warehouse"
    },
    "get_low_stock_alerts": {
        "description": "Get all products below minimum stock threshold",
        "returns": "List of products needing reorder"
    },
    
    # Sales Tools
    "create_quotation": {
        "description": "Create a new quotation draft",
        "params": { "customer_id": "uuid", "items": "list", "discount": "float", "terms": "string" },
        "returns": "Created quotation with totals"
    },
    "get_quotations": {
        "description": "Get quotations by status or customer",
        "params": { "status": "string", "customer_id": "uuid" },
        "returns": "List of quotations"
    },
    
    # Finance Tools
    "get_receivables": {
        "description": "Get outstanding customer payments",
        "returns": "List of unpaid/overdue invoices"
    },
    "get_cash_flow": {
        "description": "Get cash flow summary for a period",
        "params": { "days": "int" },
        "returns": "Cash in, cash out, balance, forecast"
    },
    "get_expenses": {
        "description": "Get expenses by category and period",
        "params": { "date_from": "date", "date_to": "date" },
        "returns": "Expenses with totals by category"
    },
    
    # Dashboard Tools
    "get_business_summary": {
        "description": "Get overall business KPIs",
        "returns": "Revenue, orders, leads, stock alerts, payments, AI stats"
    },
    
    # Communication Tools
    "send_email": {
        "description": "Send an email to a customer",
        "params": { "to": "string", "subject": "string", "body": "string" },
        "returns": "Send status",
        "requires_approval": True
    },
    "schedule_followup": {
        "description": "Schedule a follow-up for a customer",
        "params": { "customer_id": "uuid", "type": "string", "message": "string", "scheduled_at": "datetime" },
        "returns": "Created follow-up"
    },
    
    # Calculation Tools
    "calculate_tax": {
        "description": "Calculate GST on an amount",
        "params": { "amount": "float", "tax_rate": "float" },
        "returns": "Tax amount and total"
    }
}
```

---

## 5. RAG Architecture

```
DOCUMENT INGESTION (Background):
  Company docs → Text extraction → Chunking (500 tokens)
  Product catalog → Structured embedding
  Customer interactions → Summary embedding
  Business rules → Rule embedding
      │
      ▼
  Generate embeddings (OpenAI text-embedding-3-small)
      │
      ▼
  Store in Qdrant (vector DB)
  Collection: {tenant_id}_knowledge
  Metadata: { source, type, entity_id, created_at }

RETRIEVAL (At query time):
  User query → Generate embedding
      │
      ▼
  Qdrant similarity search (top 5 results)
  Filter by: tenant_id, entity_type
      │
      ▼
  Inject into LLM prompt as context
```

### Qdrant Collections

```
{tenant_id}_company_knowledge    # Company docs, policies, rules
{tenant_id}_product_catalog      # Product descriptions, features
{tenant_id}_customer_context     # Customer interaction summaries
{tenant_id}_ai_memory            # AI agent memories
```

---

## 6. Model Routing Strategy

```python
MODEL_ROUTING = {
    # Fast + cheap tasks → smaller model
    "lead_scoring": {"model": "gpt-4o-mini", "max_tokens": 500},
    "expense_categorization": {"model": "gpt-4o-mini", "max_tokens": 200},
    "intent_classification": {"model": "gpt-4o-mini", "max_tokens": 100},
    
    # Complex reasoning → capable model
    "quotation_generation": {"model": "claude-sonnet-4-6", "max_tokens": 2000},
    "business_summary": {"model": "claude-sonnet-4-6", "max_tokens": 3000},
    "demand_forecasting": {"model": "gpt-4o", "max_tokens": 1500},
    
    # Customer-facing text → best quality
    "follow_up_email": {"model": "claude-sonnet-4-6", "max_tokens": 1000},
    "support_response": {"model": "claude-sonnet-4-6", "max_tokens": 1500},
    
    # Fallback
    "default": {"model": "claude-sonnet-4-6", "max_tokens": 2000}
}

async def route_model(task_type: str, tenant_config: dict) -> str:
    # Check tenant preference
    if tenant_config.get("model_preference") != "auto":
        return tenant_config["model_preference"]
    
    # Check provider availability and budget
    routing = MODEL_ROUTING.get(task_type, MODEL_ROUTING["default"])
    
    # Check if provider budget exceeded
    if await is_budget_exceeded(routing["model"]):
        return get_fallback_model(routing["model"])
    
    return routing["model"]
```

---

## 7. Memory System

```
SHORT-TERM MEMORY:
  - Conversation messages (ai_messages table)
  - Current session context
  - Last 10 messages in conversation

LONG-TERM MEMORY:
  - AI Memory table (ai_memory)
  - Per entity (customer, product, supplier)
  - Types: fact, preference, interaction, insight
  - Stored as text + embedding in Qdrant
  - Importance scoring (0.0-1.0)

WORKING MEMORY:
  - Tool call results within current task
  - Planner state (steps completed, pending)
  - LangGraph state (passed between nodes)

EXAMPLE:
  Customer "Vikram" memories:
  - fact: "Company: ABC Corp, wholesale distributor"
  - preference: "Prefers email over WhatsApp"
  - preference: "Always asks for 5-10% bulk discount"
  - interaction: "Last order was 300 Widget X on June 15"
  - insight: "High value customer, responds within 24 hours"
```

---

## 8. Prompt Management

```
prompts/
├── system/
│   ├── router.txt          # Intent classification prompt
│   ├── planner.txt         # Task decomposition prompt
│   └── base_agent.txt      # Common agent instructions
├── agents/
│   ├── sales.txt           # Sales agent personality + rules
│   ├── inventory.txt       # Inventory agent rules
│   ├── finance.txt         # Finance agent rules
│   └── ceo.txt             # CEO agent summary rules
├── tasks/
│   ├── lead_scoring.txt    # Lead scoring criteria
│   ├── quotation_gen.txt   # Quotation format + rules
│   ├── followup_email.txt  # Follow-up templates
│   ├── demand_forecast.txt # Forecasting instructions
│   └── business_summary.txt
└── formats/
    ├── quotation.txt       # Quotation output format
    ├── email.txt           # Email format
    └── report.txt          # Report format
```

### Prompt Template Example

```
SYSTEM PROMPT (Sales Agent):

You are the Sales AI employee at {company_name}. You help the sales team
manage leads, generate quotations, and follow up with customers.

RULES:
- Always use the product catalog for current prices (never guess)
- Maximum discount without approval: {max_discount_pct}%
- Quotations above ₹{approval_threshold} require human approval
- Use the customer's preferred communication channel
- Be professional but warm in all customer communications
- Always explain your reasoning for lead scores

CONTEXT:
Company: {company_name}
Industry: {industry}
Currency: {currency}
Tax: GST at applicable rates

CUSTOMER CONTEXT (from memory):
{customer_memories}

AVAILABLE TOOLS:
{tool_descriptions}
```

---

## 9. Safety & Guardrails

```
PRE-EXECUTION CHECKS:
  1. Intent validation (is this a valid business task?)
  2. Permission check (does user have access?)
  3. Budget check (is tenant within AI budget?)
  4. Rate limit check (too many requests?)

DURING EXECUTION:
  1. Tool call validation (are parameters valid?)
  2. Data access check (is data within tenant scope?)
  3. Amount threshold check (needs approval above ₹1L?)
  4. Confidence scoring (is AI confident enough?)

POST-EXECUTION:
  1. Output validation (is response well-formed?)
  2. Hallucination check (do numbers match database?)
  3. PII check (no sensitive data exposed?)
  4. Audit logging (record everything)

HUMAN-IN-THE-LOOP TRIGGERS:
  - Quotation total > ₹1,00,000
  - Discount > configured maximum
  - AI confidence < 70%
  - First-time task type for this tenant
  - Any external communication (email, WhatsApp)
```
