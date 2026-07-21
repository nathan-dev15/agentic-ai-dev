# Koobrain — RAG Strategy

## What Gets Embedded

| Source | Collection | Update Frequency | Purpose |
|---|---|---|---|
| Product catalog | {tenant}_products | On product change | Accurate product info for quotations |
| Customer interactions | {tenant}_customers | On activity creation | Context for follow-ups |
| Company documents | {tenant}_knowledge | On upload | FAQ, policies, guidelines |
| AI memories | {tenant}_memory | On memory creation | Long-term customer insights |

## Embedding Pipeline
```
Source Data → Text Extraction → Chunking (500 tokens, 50 overlap)
  → Embedding (text-embedding-3-small) → Store in Qdrant with metadata
```

## Retrieval at Query Time
```
User query → Generate embedding → Qdrant search (top 5, filtered by tenant_id)
  → Inject results as context in LLM prompt → Generate response
```

## Chunk Metadata
```json
{
    "tenant_id": "uuid",
    "source_type": "product|customer|document|memory",
    "source_id": "uuid",
    "created_at": "2026-07-20",
    "importance": 0.8
}
```

## Cost Optimization
- Cache frequently retrieved chunks in Valkey (TTL: 1 hour)
- Only re-embed documents that changed (track content hash)
- Use text-embedding-3-small ($0.02/1M tokens) not large model
- Limit context to top 5 results (balance relevance vs token cost)
