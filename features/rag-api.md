# RAG API

> Package: `src/rag_api/`

The RAG API is a **FastAPI** microservice that provides retrieval-augmented generation, pattern caching, adaptive routing, and the Geometric Lens energy-based verification system.

## Key Modules

| Module | Description |
|--------|-------------|
| `main.py` | FastAPI application entry point, endpoint definitions |
| `rag.py` | Core RAG orchestration logic |
| `config.py` | Configuration (`RAGConfig`) — URLs, feature flags |
| `storage.py` | Persistent storage for patterns and results |
| `provenance.py` | Provenance tracking for solution lineage |

## Sub-packages

### `router/`
Adaptive request routing — selects the best strategy (direct generation, RAG-augmented, cached pattern) based on task characteristics.

### `retriever/`
Retrieval backends:
- **BM25** — keyword-based sparse retrieval
- **Vector** — embedding-based dense retrieval via llama-server `/embedding` endpoint

### `indexer/`
Document indexing and embedding pipeline. Processes code patterns and stores them for retrieval.

### `cache/`
Pattern cache — stores and retrieves previously successful solution patterns to speed up similar future tasks.

### `geometric_lens/`
Energy-based neural verification. See [Geometric Lens](geometric-lens.md) for details.

## Running

```bash
# Set environment variables
export LLAMA_URL="http://127.0.0.1:32735"
export GEOMETRIC_LENS_ENABLED="false"
export ROUTING_ENABLED="false"

# Start the API server
python -m uvicorn rag_api.main:app --app-dir src --host 0.0.0.0 --port 31144
```

## Health Check

```bash
curl http://127.0.0.1:31144/health
```

## Key Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Service health check |
| `POST` | `/v1/completions` | Proxied LLM completion with optional RAG |
| `POST` | `/v1/chat/completions` | Chat completion with RAG context |
| `POST` | `/index` | Index new documents/patterns |
| `POST` | `/retrieve` | Retrieve relevant patterns |
| `GET` | `/cache/stats` | Pattern cache statistics |

## Docker

The RAG API has its own Dockerfile for containerized deployment:

```bash
docker build -f src/rag_api/Dockerfile -t rag-api .
docker run -p 31144:31144 -e LLAMA_URL=http://host:32735 rag-api
```

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `LLAMA_URL` | `http://127.0.0.1:32735` | llama-server endpoint |
| `GEOMETRIC_LENS_ENABLED` | `false` | Enable Geometric Lens scoring |
| `ROUTING_ENABLED` | `false` | Enable adaptive routing |
| `RAG_CACHE_DIR` | `var/rag_cache` | Pattern cache directory |
