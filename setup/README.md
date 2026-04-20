# Setup & Installation

ATLAS supports three deployment modes:

| Mode | Best For |
|------|----------|
| [Local Setup](local.md) | Development, full control, best performance |
| [Docker Setup](docker.md) | Reproducible environments, easy deployment |
| [Google Colab](google-colab.md) | Quick experiments on cloud GPUs |

## Prerequisites (All Modes)

- GGUF model files:
  - `Qwen3-14B-Q4_K_M.gguf` (8.38 GiB) — main model
  - `Qwen3-0.6B-Q8_0.gguf` (610 MiB) — draft model for speculative decoding
- Python ≥ 3.10
- NVIDIA GPU with ≥16GB VRAM (for GPU inference)

## Model Downloads

Download the GGUF models from HuggingFace:

```bash
# Main model
wget https://huggingface.co/Qwen/Qwen3-14B-GGUF/resolve/main/Qwen3-14B-Q4_K_M.gguf

# Draft model
wget https://huggingface.co/Qwen/Qwen3-0.6B-GGUF/resolve/main/Qwen3-0.6B-Q8_0.gguf
```

Place them in a `models/` directory at the project root.
