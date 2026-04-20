# Configuration

ATLAS uses a combination of configuration files and environment variables.

## Configuration File: `atlas.conf`

Copy the example configuration:

```bash
cp atlas.conf.example atlas.conf
```

The config file uses INI format and is sourced as environment variables.

## Environment Variables

### Core Services

| Variable | Default | Description |
|----------|---------|-------------|
| `LLAMA_URL` | `http://127.0.0.1:32735` | llama-server endpoint |
| `RAG_API_URL` | `http://127.0.0.1:31144` | RAG API endpoint |

### Model Paths

| Variable | Default | Description |
|----------|---------|-------------|
| `MODEL_PATH` | `models/Qwen3-14B-Q4_K_M.gguf` | Main model GGUF file |
| `DRAFT_MODEL_PATH` | `models/Qwen3-0.6B-Q8_0.gguf` | Draft model for speculative decoding |

### RAG API

| Variable | Default | Description |
|----------|---------|-------------|
| `GEOMETRIC_LENS_ENABLED` | `false` | Enable Geometric Lens energy scoring |
| `ROUTING_ENABLED` | `false` | Enable adaptive request routing |
| `RAG_CACHE_DIR` | `var/rag_cache` | Pattern cache directory |

### Code Review Graph (Neo4j)

| Variable | Default | Description |
|----------|---------|-------------|
| `NEO4J_URI` | `bolt://localhost:7687` | Neo4j Bolt endpoint |
| `NEO4J_USER` | `neo4j` | Neo4j username |
| `NEO4J_PASSWORD` | — | Neo4j password |

### Migration Architect

| Variable | Default | Description |
|----------|---------|-------------|
| `OPENAI_API_KEY` | — | OpenAI API key (for OpenAI provider) |
| `OPENAI_MODEL` | `gpt-4` | OpenAI model name |

## llama-server Configuration

Key llama-server flags for optimal ATLAS performance:

```bash
llama-server \
  -m $MODEL_PATH \
  --host 127.0.0.1 --port 32735 \
  -c 16384           # Context length
  --parallel 1        # Concurrent requests (increase with more VRAM)
  --embeddings        # Required for RAG retriever
  --flash-attn        # Memory-efficient attention
  --no-mmap           # Disable memory-mapped I/O
  -ctk q4_0           # KV-cache key quantization
  -ctv q4_0           # KV-cache value quantization
  -b 4096             # Batch size
  -ub 4096            # Micro-batch size
  -ngl 99             # GPU layers (99 = all)
  --mlock             # Lock model in RAM
  -md $DRAFT_MODEL_PATH   # Draft model
  --draft-max 16      # Max speculative tokens
  --draft-min 1       # Min speculative tokens
```

### VRAM Guidelines

| GPU VRAM | Recommended `--parallel` | Context `-c` |
|----------|-------------------------|--------------|
| 16 GB | 1 | 16384 |
| 24 GB | 2 | 16384 |
| 40 GB+ | 4 | 32768 |

## `.code-review-graphignore`

This file (at project root) controls which files CRG ignores during analysis. Uses `.gitignore` syntax:

```gitignore
# Ignore test fixtures
tests/fixtures/
# Ignore generated files
*.generated.py
# Ignore vendor
vendor/
```

## `pyproject.toml`

Project metadata and dependencies are defined in `pyproject.toml`:
- Package name: `atlas-local-agent`
- Python requirement: `>=3.10`
- Entry points for CLI commands
- Test dependencies (`pytest`, etc.)
