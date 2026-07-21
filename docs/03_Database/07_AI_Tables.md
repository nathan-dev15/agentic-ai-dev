# Koobrain — AI Tables

**Version:** 1.0 | **Date:** July 20, 2026

---

## Table: ai_agents

```sql
CREATE TABLE ai_agents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            VARCHAR(50) NOT NULL,                 -- sales_ai, inventory_ai, finance_ai, ceo_ai, procurement_ai, support_ai, hr_ai
    display_name    VARCHAR(100) NOT NULL,
    description     TEXT,
    is_enabled      BOOLEAN DEFAULT true,
    config          JSONB DEFAULT '{}',                    -- agent-specific settings
    model_preference VARCHAR(50) DEFAULT 'auto',          -- auto, claude, gpt4, gemini
    max_actions_per_day INTEGER DEFAULT 100,
    requires_approval_above DECIMAL(15,2),                -- human approval for actions above this amount
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_agents_tenant ON ai_agents(tenant_id);
```

## Table: ai_conversations

```sql
CREATE TABLE ai_conversations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID NOT NULL REFERENCES users(id),
    agent_id        UUID REFERENCES ai_agents(id),
    title           VARCHAR(255),
    status          VARCHAR(20) DEFAULT 'active',         -- active, archived
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_conversations_tenant ON ai_conversations(tenant_id);
CREATE INDEX idx_conversations_user ON ai_conversations(user_id);
```

## Table: ai_messages

```sql
CREATE TABLE ai_messages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID NOT NULL REFERENCES ai_conversations(id) ON DELETE CASCADE,
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    role            VARCHAR(20) NOT NULL,                 -- user, assistant, system, tool
    content         TEXT NOT NULL,
    tool_calls      JSONB,                                -- function calls made by AI
    tool_results    JSONB,                                -- results from tool execution
    model           VARCHAR(50),                          -- claude-sonnet-4-6, gpt-4o, gemini-pro
    tokens_input    INTEGER,
    tokens_output   INTEGER,
    cost            DECIMAL(10,6),
    latency_ms      INTEGER,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_messages_conversation ON ai_messages(conversation_id);
CREATE INDEX idx_messages_tenant ON ai_messages(tenant_id);
```

## Table: ai_tasks

```sql
CREATE TABLE ai_tasks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    agent_id        UUID NOT NULL REFERENCES ai_agents(id),
    conversation_id UUID REFERENCES ai_conversations(id),
    type            VARCHAR(50) NOT NULL,                 -- lead_score, generate_quotation, send_followup, forecast_demand, process_invoice, reorder_stock
    status          VARCHAR(20) DEFAULT 'pending',        -- pending, running, completed, failed, requires_approval, approved, rejected
    input           JSONB NOT NULL,
    output          JSONB,
    reasoning       TEXT,                                  -- AI explanation for the action
    confidence      DECIMAL(3,2),                          -- 0.00-1.00
    reference_type  VARCHAR(30),                           -- customer, quotation, product, invoice
    reference_id    UUID,
    error_message   TEXT,
    approved_by     UUID REFERENCES users(id),
    approved_at     TIMESTAMPTZ,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    correlation_id  VARCHAR(100),
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_tasks_tenant ON ai_tasks(tenant_id);
CREATE INDEX idx_tasks_agent ON ai_tasks(agent_id);
CREATE INDEX idx_tasks_status ON ai_tasks(tenant_id, status);
CREATE INDEX idx_tasks_correlation ON ai_tasks(correlation_id);
```

## Table: ai_memory

```sql
CREATE TABLE ai_memory (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    agent_id        UUID REFERENCES ai_agents(id),
    entity_type     VARCHAR(30) NOT NULL,                 -- customer, product, supplier, company
    entity_id       UUID NOT NULL,
    memory_type     VARCHAR(30) NOT NULL,                 -- fact, preference, interaction, insight
    content         TEXT NOT NULL,
    importance      DECIMAL(3,2) DEFAULT 0.50,
    embedding       VECTOR(1536),                          -- for semantic search (if using pgvector)
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_memory_tenant ON ai_memory(tenant_id);
CREATE INDEX idx_memory_entity ON ai_memory(entity_type, entity_id);
```

## Table: ai_prompts

```sql
CREATE TABLE ai_prompts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID REFERENCES tenants(id),          -- NULL = system prompt
    agent_id        UUID REFERENCES ai_agents(id),
    name            VARCHAR(100) NOT NULL,
    category        VARCHAR(50),                          -- system, task, tool, format
    template        TEXT NOT NULL,
    variables       JSONB,                                 -- expected variables
    version         INTEGER DEFAULT 1,
    is_active       BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
```

**Total AI Tables: 6**
