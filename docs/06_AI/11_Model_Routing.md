# Koobrain — Model Routing

## Provider Configuration

```python
PROVIDERS = {
    "anthropic": {
        "models": ["claude-sonnet-4-6"],
        "strengths": "Reasoning, customer-facing text, complex analysis",
        "cost_per_1k_input": 0.003,
        "cost_per_1k_output": 0.015
    },
    "openai": {
        "models": ["gpt-4o", "gpt-4o-mini"],
        "strengths": "General tasks, fast responses, classification",
        "cost_per_1k_input": {"gpt-4o": 0.005, "gpt-4o-mini": 0.00015},
        "cost_per_1k_output": {"gpt-4o": 0.015, "gpt-4o-mini": 0.0006}
    },
    "google": {
        "models": ["gemini-1.5-pro", "gemini-1.5-flash"],
        "strengths": "Long context, multimodal",
        "cost_per_1k_input": {"pro": 0.00125, "flash": 0.000075}
    }
}
```

## Routing Logic

```python
async def route_request(task_type: str, tenant_config: dict) -> ModelConfig:
    # 1. Check tenant preference
    if tenant_config.model_preference != "auto":
        return get_model(tenant_config.model_preference)
    
    # 2. Check task-specific routing
    routing = TASK_ROUTING.get(task_type)
    
    # 3. Check budget
    if await tenant_over_budget(tenant_config.tenant_id):
        return get_cheapest_model(routing.fallback)
    
    # 4. Check provider health
    if not await provider_healthy(routing.provider):
        return get_fallback(routing)
    
    return routing.model
```

## Cost Optimization
- Cache identical prompts (Valkey, TTL 1 hour)
- Use gpt-4o-mini for classification/scoring (10x cheaper)
- Use claude-sonnet for customer-facing content (quality matters)
- Batch lead scoring (score 50 leads in one API call)
- Track cost per tenant per day in ai_usage_logs
- Alert when tenant approaches daily budget limit
