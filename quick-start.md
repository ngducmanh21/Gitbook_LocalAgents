# Quick Start

## Prerequisites

- Python ≥ 3.10
- NVIDIA GPU with ≥16GB VRAM (for full benchmark)
- GGUF model files:
  - `Qwen3-14B-Q4_K_M.gguf` (main model)
  - `Qwen3-0.6B-Q8_0.gguf` (draft model for speculative decoding)

## 1. Clone & Install

```bash
git clone https://github.com/anminhhung/Local_Agent_Coding.git
cd Local_Agent_Coding

# Install in editable mode
python -m pip install --upgrade pip setuptools wheel
python -m pip install -e .
```

## 2. Configure

```bash
cp atlas.conf.example atlas.conf
# Edit atlas.conf if needed — defaults work for local usage
```

## 3. Start llama-server

Place your GGUF models in a `models/` directory, then start the server:

```bash
# GPU mode (recommended)
llama-server \
  -m models/Qwen3-14B-Q4_K_M.gguf \
  --host 127.0.0.1 --port 32735 \
  -c 16384 --parallel 1 --embeddings \
  --flash-attn --no-mmap \
  -ctk q4_0 -ctv q4_0 \
  -b 4096 -ub 4096 \
  -ngl 99 --mlock \
  -md models/Qwen3-0.6B-Q8_0.gguf \
  --draft-max 16 --draft-min 1
```

Verify: `curl http://127.0.0.1:32735/health`

## 4. Start RAG API

```bash
export LLAMA_URL="http://127.0.0.1:32735"
export GEOMETRIC_LENS_ENABLED="false"   # true if you have trained .pt files
export ROUTING_ENABLED="false"
python -m uvicorn rag_api.main:app --app-dir src --host 0.0.0.0 --port 31144
```

Verify: `curl http://127.0.0.1:31144/health`

## 5. Run Benchmark (Smoke Test)

```bash
export LLAMA_URL="http://127.0.0.1:32735"
export RAG_API_URL="http://127.0.0.1:31144"

# Quick 1-task test
python -m coding_agent.v3_runner \
  --run-id smoke_test \
  --dataset-file src/coding_agent/datasets/smoke_data/livecodebench_sample1_easy.jsonl

# 10-task test
python -m coding_agent.v3_runner \
  --run-id sample10 \
  --dataset-file src/coding_agent/datasets/smoke_data/livecodebench_sample10_easy.jsonl
```

Results appear in `var/benchmark/results/<run_id>/`.

## 6. Run Code Review Graph

```bash
# Build graph for current repo
python -m code_review_graph build --repo .

# Check status
python -m code_review_graph status --repo .

# Generate wiki docs
python -m code_review_graph wiki --repo .
```

## 7. Run Migration Architect

```bash
# Analyze a source repo
python -m migration_architect analyze \
  --source-repo <path> \
  --artifact-dir <output-path>

# Generate migration plan
python -m migration_architect plan \
  --source-repo <path> \
  --artifact-dir <output-path> \
  --migration-request <request.json> \
  --provider deterministic
```

## 8. Run Tests

```bash
# V3 logic tests
pytest tests/v3

# Code Review Graph tests
pytest tests/code_review_graph

# Migration Architect tests
pytest tests/migration_architect

# All tests
pytest tests/

# Test integrity validator
python tests/validate_tests.py
```

## Alternative: Docker Setup

```bash
# GPU profile
docker compose -f docker/docker-compose.yml --env-file atlas.conf --profile gpu up --build

# CPU profile
docker compose -f docker/docker-compose.yml --env-file atlas.conf --profile cpu up --build
```

Default ports: llama-server → `localhost:32735`, rag-api → `localhost:31144`
