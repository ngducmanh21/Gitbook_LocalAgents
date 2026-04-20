# ATLAS — Local Agent Coding

> **Adaptive Test-time Learning and Autonomous Specialization**

ATLAS is a self-hosted benchmark infrastructure for evaluating LLM code generation. It runs a local **Qwen3-14B** model on consumer hardware (single 16GB GPU) and combines constraint-driven generation, energy-based verification, self-verified iterative refinement, and adaptive routing to maximize pass rates within a fixed VRAM budget.

## Headline Result

**V3.0 achieves 74.6% LiveCodeBench pass@1** (447/599 tasks) — up from 37% in V2 — on a frozen Qwen3-14B model with **no fine-tuning**, achieved entirely through test-time compute strategies.

## Four Core Subsystems

| Subsystem | Package | Purpose |
|-----------|---------|---------|
| **Coding Agent** | `src/coding_agent/` | V3 benchmark runner — generates, selects, and refines code solutions |
| **RAG API** | `src/rag_api/` | FastAPI service — retrieval, pattern cache, routing, Geometric Lens |
| **Code Review Graph** | `src/code_review_graph/` | AST-based graph analysis — parsing, search, flows, wiki, MCP server |
| **Migration Architect** | `src/migration_architect/` | Project-migration planning — consumes CRG facts, generates task packets |

## Hardware Requirements

| Component | Specification |
|-----------|--------------|
| GPU | NVIDIA GPU with ≥16GB VRAM (e.g., RTX 5060 Ti 16GB) |
| Model (main) | `Qwen3-14B-Q4_K_M.gguf` (8.38 GiB) |
| Model (draft) | `Qwen3-0.6B-Q8_0.gguf` (610 MiB) |
| Python | ≥ 3.10 |
| VRAM Usage | ~14,400 / 16,311 MiB (88%) |

## Quick Links

- 📖 [Quick Start](quick-start.md) — Get running in 5 minutes
- 🏗️ [Architecture Overview](architecture.md) — System diagrams and data flows
- 🔧 [Configuration](configuration.md) — All configuration options
- 📡 [API Reference](api-reference.md) — HTTP endpoint documentation
- 📊 [Benchmark Results](benchmark-results.md) — V3 ablation study and results
