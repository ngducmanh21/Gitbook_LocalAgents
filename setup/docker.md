# Docker Setup

> File: `docker/docker-compose.yml`

Docker Compose provides a one-command deployment of the full ATLAS stack.

## Prerequisites

- Docker Engine ≥ 20.10
- Docker Compose ≥ 2.0
- NVIDIA Container Toolkit (for GPU support)
- Downloaded GGUF model files (see [Setup Overview](README.md))

## Quick Start

```bash
# 1. Clone the repo
git clone https://github.com/anminhhung/Local_Agent_Coding.git
cd Local_Agent_Coding

# 2. Place models
mkdir -p models
# Copy Qwen3-14B-Q4_K_M.gguf and Qwen3-0.6B-Q8_0.gguf to models/

# 3. Start the stack
cd docker
docker compose up -d
```

## Services

The `docker-compose.yml` defines the following services:

| Service | Port | Description |
|---------|------|-------------|
| `llama-server` | `32735` | llama.cpp server with Qwen3-14B |
| `rag-api` | `31144` | RAG API (FastAPI) |

## Verifying

```bash
# Check all services are running
docker compose ps

# Check llama-server health
curl http://127.0.0.1:32735/health

# Check RAG API health
curl http://127.0.0.1:31144/health
```

## Running the Benchmark

With the Docker stack running, you can run the benchmark from the host:

```bash
export LLAMA_URL="http://127.0.0.1:32735"
export RAG_API_URL="http://127.0.0.1:31144"

python -m coding_agent.v3_runner \
  --run-id docker_run \
  --dataset-file src/coding_agent/datasets/livecodebench_full.jsonl
```

## Customization

### GPU Configuration

Edit `docker/docker-compose.yml` to adjust GPU allocation:

```yaml
deploy:
  resources:
    reservations:
      devices:
        - driver: nvidia
          count: 1          # Number of GPUs
          capabilities: [gpu]
```

### Environment Variables

Override defaults in the compose file or via `.env`:

```bash
LLAMA_URL=http://llama-server:32735
GEOMETRIC_LENS_ENABLED=false
ROUTING_ENABLED=false
```

## Stopping

```bash
cd docker
docker compose down
```
