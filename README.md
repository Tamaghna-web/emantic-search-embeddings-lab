# Semantic Search with Embeddings

Compares semantic search (`sentence-transformers/all-MiniLM-L6-v2` 384-dim normalized embeddings + cosine similarity) against shared-word keyword search across library help articles and 12 test questions.

## Key Results (9 Answerable Questions)
- **Meaning search:** 6/9 first, 7/9 in top 3
- **Keyword search:** 4/9 first, 6/9 in top 3
- **No-answer (`Q10`-`Q12`):** `meaning_best` max 0.321 (mean 0.316) overlaps answerable min 0.319 (mean 0.514, max 0.719); no strict cut-off cleanly separates them.
- **Exact-match edge case:** `form M-3` scores 3 shared words on `A01` via keyword search (next highest 1).
