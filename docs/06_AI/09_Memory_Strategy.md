# Koobrain — AI Memory Strategy

## Memory Types

### Short-Term (Conversation Context)
- Last 10 messages in current conversation
- Stored in ai_messages table
- Cleared when conversation archived

### Long-Term (Entity Memory)
- Per customer, product, supplier
- Types: fact, preference, interaction, insight
- Stored in ai_memory table + Qdrant embedding
- Persists across conversations
- Importance scored (0.0–1.0)

### Working Memory (Task State)
- LangGraph state during task execution
- Tool call results
- Planner step progress
- Ephemeral (cleared after task completes)

## Memory Creation
```python
# After AI interaction, extract memories
async def extract_memories(conversation, agent_response):
    prompt = """Extract key facts and preferences from this interaction.
    Format: [{"type": "fact|preference|insight", "content": "...", "importance": 0.0-1.0}]"""
    
    memories = await llm.extract(prompt, conversation)
    for memory in memories:
        await save_memory(entity_type, entity_id, memory)
        await embed_in_qdrant(memory)
```

## Memory Retrieval
```python
# Before AI responds, fetch relevant memories
async def get_context(customer_id):
    memories = await db.query(AIMemory, entity_id=customer_id, limit=10)
    rag_results = await qdrant.search(query_embedding, filter={"entity_id": customer_id}, top_k=5)
    return format_context(memories + rag_results)
```

## Memory Decay
- Memories older than 1 year: reduce importance by 50%
- Contradicted memories: mark as superseded
- User can delete specific memories via AI settings
