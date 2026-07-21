# Koobrain AI — Architecture Overview

Covered in detail in `docs/02_System_Architecture/03_AI_Architecture.md`.

This folder contains individual specifications for each agent, tool, memory system, and prompt strategy.

## Agent Registry

| Agent | Priority | Trigger Examples |
|---|---|---|
| Router | System | Every user message (classifies intent) |
| Planner | System | Complex multi-step tasks |
| Sales | MVP | "Create quotation", "Score leads", "Follow up" |
| Inventory | Phase 2 | "Check stock", "What to reorder", "Dead stock" |
| Finance | Phase 2 | "Send payment reminder", "Cash flow forecast" |
| CEO | Phase 3 | "How is my business", "Risks today" |
| Procurement | Phase 3 | "Compare suppliers", "Create PO" |
| Support | Phase 3 | "Handle ticket", "Answer FAQ" |

## Tech Stack
- **Orchestration:** LangGraph (stateful agent graphs)
- **LLM Access:** OpenRouter (multi-provider routing)
- **Vector DB:** Qdrant (RAG + memory embeddings)
- **Task Queue:** RabbitMQ + Celery (async AI jobs)
- **Logging:** ai_tasks + ai_usage_logs + ai_messages tables
