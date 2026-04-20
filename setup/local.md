# Local Setup

## Step 1: Clone the Repository

```bash
git clone https://github.com/anminhhung/Local_Agent_Coding.git
cd Local_Agent_Coding
```

## Step 2: Install Python Dependencies

```bash
python -m pip install --upgrade pip setuptools wheel
python -m pip install -e .
```

This installs the project in editable mode with all dependencies defined in `pyproject.toml`.

## Step 3: Install llama.cpp

You need `llama-server` from llama.cpp. Build from source or install a pre-built binary:

```bash
# Option A: Build from source (recommended for CUDA)
git clone https://github.com/ggml-org/llama.cpp.git
cd llama.cpp
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release -j
# Binary at: build/bin/llama-server

# Option B: Pre-built (check llama.cpp releases)
```

## Step 4: Download Models

```bash
mkdir -p models

# Main model (8.38 GiB)
wget -P models/ https://huggingface.co/Qwen/Qwen3-14B-GGUF/resolve/main/Qwen3-14B-Q4_K_M.gguf

# Draft model (610 MiB)
wget -P models/ https://huggingface.co/Qwen/Qwen3-0.6B-GGUF/resolve/main/Qwen3-0.6B-Q8_0.gguf
```

## Step 5: Configure

```bash
cp atlas.conf.example atlas.conf
```

Edit `atlas.conf` as needed. Key settings:

```ini
LLAMA_URL=http://127.0.0.1:32735
RAG_API_URL=http://127.0.0.1:31144
MODEL_PATH=models/Qwen3-14B-Q4_K_M.gguf
DRAFT_MODEL_PATH=models/Qwen3-0.6B-Q8_0.gguf
```

## Step 6: Start llama-server

```bash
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

### Key Flags Explained

| Flag | Purpose |
|------|---------|
| `-c 16384` | Context length (16K tokens) |
| `--parallel 1` | Single concurrent request (fits 16GB VRAM) |
| `--embeddings` | Enable embedding endpoint (required for RAG) |
| `--flash-attn` | Flash Attention for memory efficiency |
| `-ctk q4_0 -ctv q4_0` | KV-cache quantization (saves VRAM) |
| `-ngl 99` | Offload all layers to GPU |
| `--mlock` | Lock model in RAM to prevent swapping |
| `-md ...` | Draft model for speculative decoding |
| `--draft-max 16` | Max speculative tokens per step |

### Verify

```bash
curl http://127.0.0.1:32735/health
# Expected: {"status":"ok"}
```

## Step 7: Start RAG API

In a new terminal:

```bash
export LLAMA_URL="http://127.0.0.1:32735"
export GEOMETRIC_LENS_ENABLED="false"
export ROUTING_ENABLED="false"

python -m uvicorn rag_api.main:app --app-dir src --host 0.0.0.0 --port 31144
```

### Verify

```bash
curl http://127.0.0.1:31144/health
```

## Step 8: Run a Smoke Test

```bash
export LLAMA_URL="http://127.0.0.1:32735"
export RAG_API_URL="http://127.0.0.1:31144"

python -m coding_agent.v3_runner \
  --run-id smoke_test \
  --dataset-file src/coding_agent/datasets/smoke_data/livecodebench_sample1_easy.jsonl
```

## Neo4j (for Code Review Graph)

If you want to use the Code Review Graph, you also need Neo4j:

```bash
# Docker (easiest)
docker run -d \
  --name neo4j \
  -p 7474:7474 -p 7687:7687 \
  -e NEO4J_AUTH=neo4j/password \
  neo4j:5

# Then set environment
export NEO4J_URI="bolt://localhost:7687"
export NEO4J_USER="neo4j"
export NEO4J_PASSWORD="password"
```
