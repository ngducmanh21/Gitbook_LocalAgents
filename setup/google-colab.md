# Google Colab Setup

> Notebook: `notebook/gg_colab_setup.ipynb`  
> Guide: `docs/GG-COLAB-SETUP.md`

Google Colab provides a quick way to experiment with ATLAS using a free or paid cloud GPU.

## Quick Start

1. Open `notebook/gg_colab_setup.ipynb` in Google Colab
2. Select a GPU runtime (T4 free tier works, A100 recommended)
3. Run all cells

The notebook will automatically:
- Clone the repository
- Install dependencies
- Download model files
- Build llama.cpp with CUDA
- Start llama-server and RAG API
- Run a smoke test

## Manual Steps

If you prefer to set up manually in Colab:

### 1. Clone and Install

```python
!git clone https://github.com/anminhhung/Local_Agent_Coding.git
%cd Local_Agent_Coding
!pip install -e .
```

### 2. Build llama.cpp

```python
!git clone https://github.com/ggml-org/llama.cpp.git
%cd llama.cpp
!cmake -B build -DGGML_CUDA=ON
!cmake --build build --config Release -j$(nproc)
%cd ..
```

### 3. Download Models

```python
!mkdir -p models
!wget -P models/ https://huggingface.co/Qwen/Qwen3-14B-GGUF/resolve/main/Qwen3-14B-Q4_K_M.gguf
!wget -P models/ https://huggingface.co/Qwen/Qwen3-0.6B-GGUF/resolve/main/Qwen3-0.6B-Q8_0.gguf
```

### 4. Start Services

```python
import subprocess, os, time

# Start llama-server in background
proc = subprocess.Popen([
    "llama.cpp/build/bin/llama-server",
    "-m", "models/Qwen3-14B-Q4_K_M.gguf",
    "--host", "127.0.0.1", "--port", "32735",
    "-c", "16384", "--parallel", "1", "--embeddings",
    "--flash-attn", "--no-mmap",
    "-ctk", "q4_0", "-ctv", "q4_0",
    "-ngl", "99",
    "-md", "models/Qwen3-0.6B-Q8_0.gguf",
    "--draft-max", "16", "--draft-min", "1"
])

time.sleep(30)  # Wait for model to load

# Verify
!curl http://127.0.0.1:32735/health
```

### 5. Run Benchmark

```python
os.environ["LLAMA_URL"] = "http://127.0.0.1:32735"
os.environ["RAG_API_URL"] = "http://127.0.0.1:31144"

!python -m coding_agent.v3_runner \
  --run-id colab_run \
  --dataset-file src/coding_agent/datasets/smoke_data/livecodebench_sample1_easy.jsonl
```

## GPU Recommendations

| GPU | VRAM | Performance |
|-----|------|-------------|
| T4 (free) | 16 GB | Works, slower (~2 tok/s) |
| A100 (paid) | 40 GB | Fast (~15 tok/s), supports parallel=2 |
| L4 (paid) | 24 GB | Good balance (~8 tok/s) |

## Tips

- **Save models to Google Drive** to avoid re-downloading on each session:
  ```python
  from google.colab import drive
  drive.mount('/content/drive')
  # Copy models from Drive instead of downloading
  ```
- **Use Colab Pro** for longer runtimes and better GPUs
- **Monitor VRAM** with `!nvidia-smi` to ensure the model fits
