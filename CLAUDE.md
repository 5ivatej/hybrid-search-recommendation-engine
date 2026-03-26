# Recommendation Engine

## Quick Reference
- **Install**: `pip install -r requirements.txt`
- **Run API + Web UI**: `python -m uvicorn api:app --port 8000`
- **Run demo**: `python demo.py`
- **Run benchmark**: `python benchmark.py`

## Architecture
Hybrid retrieval engine: BM25 (sparse) + FAISS (dense) + Cross-Encoder re-ranking.
- `engine/` — core library (document_loader, chunker, embedder, retriever, core)
- `api.py` — FastAPI REST backend
- `static/index.html` — single-file web UI
- `benchmark.py` — comparison against TF-IDF, BM25-only, Dense-only baselines

## Conventions
- Embedding tiers: "fast", "balanced", "quality"
- Chunking uses tiktoken (cl100k_base encoding)
- All embeddings are L2-normalized (cosine sim via dot product)
- Supported file types: CSV, Excel, Word, PDF
