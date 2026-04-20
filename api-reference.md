# API Reference

## RAG API Endpoints

Base URL: `http://127.0.0.1:31144`

### Health Check

```
GET /health
```

**Response:**
```json
{"status": "ok"}
```

---

### LLM Completion (with RAG)

```
POST /v1/completions
```

Proxies to llama-server with optional RAG context injection.

**Request Body:**
```json
{
  "prompt": "def solve(n: int) -> int:\n",
  "max_tokens": 2048,
  "temperature": 0.6,
  "stop": ["\n```"]
}
```

**Response:** OpenAI-compatible completion response.

---

### Chat Completion (with RAG)

```
POST /v1/chat/completions
```

**Request Body:**
```json
{
  "messages": [
    {"role": "system", "content": "You are a coding assistant."},
    {"role": "user", "content": "Solve this problem: ..."}
  ],
  "max_tokens": 2048,
  "temperature": 0.6
}
```

---

### Index Documents

```
POST /index
```

Index new code patterns for retrieval.

**Request Body:**
```json
{
  "documents": [
    {"id": "pattern_001", "content": "...", "metadata": {}}
  ]
}
```

---

### Retrieve Patterns

```
POST /retrieve
```

Retrieve relevant patterns for a query.

**Request Body:**
```json
{
  "query": "binary search on sorted array",
  "top_k": 5
}
```

---

### Cache Statistics

```
GET /cache/stats
```

Returns pattern cache hit/miss statistics.

---

## llama-server Endpoints

Base URL: `http://127.0.0.1:32735`

The ATLAS stack uses the standard llama.cpp server API:

| Endpoint | Description |
|----------|-------------|
| `GET /health` | Server health check |
| `POST /completion` | Text completion |
| `POST /v1/chat/completions` | OpenAI-compatible chat |
| `POST /embedding` | Text embedding (used by RAG retriever) |
| `GET /slots` | KV-cache slot status |

See [llama.cpp server documentation](https://github.com/ggml-org/llama.cpp/blob/master/examples/server/README.md) for full API reference.

## Python API

### Coding Agent

```python
from coding_agent.v3_runner import V3Runner
from coding_agent.config import CodingAgentConfig

config = CodingAgentConfig(
    llama_url="http://127.0.0.1:32735",
    rag_api_url="http://127.0.0.1:31144",
)
runner = V3Runner(config)
result = runner.run(task)
```

### Code Review Graph

```python
from code_review_graph.build import build_graph
from code_review_graph.search import search_graph

# Build graph from a repository
build_graph(repo_path="/path/to/repo")

# Search the graph
results = search_graph(query="function_name")
```

### Migration Architect

```python
from migration_architect.app.agent_runner import AgentRunner

runner = AgentRunner(
    source_repo="/path/to/source",
    artifact_dir="/path/to/output",
    provider="deterministic"
)
runner.run(migration_request)
```
