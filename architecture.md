# Architecture Overview

## System Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        ATLAS Platform                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐  │
│  │ Coding Agent │───▶│   RAG API    │───▶│  llama-server    │  │
│  │  (V3 Runner) │    │ (FastAPI)    │    │  (Qwen3-14B)     │  │
│  │              │◀───│              │◀───│                  │  │
│  └──────────────┘    └──────────────┘    └──────────────────┘  │
│         │                   │                                   │
│         │            ┌──────┴──────┐                           │
│         │            │             │                            │
│         ▼            ▼             ▼                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐                 │
│  │ Results  │  │ Pattern  │  │  Geometric   │                  │
│  │ Storage  │  │  Cache   │  │    Lens      │                  │
│  └──────────┘  └──────────┘  └──────────────┘                 │
│                                                                 │
│  ┌──────────────────┐    ┌──────────────────────┐              │
│  │ Code Review      │    │ Migration Architect   │              │
│  │ Graph (CRG)      │───▶│                      │              │
│  │ AST analysis     │    │ Plan + task packets   │              │
│  └──────────────────┘    └──────────────────────┘              │
└─────────────────────────────────────────────────────────────────┘
```

## Data Flow

### Benchmark Pipeline (V3)

```
Dataset (JSONL)
  │
  ▼
┌─────────────────┐
│  V3 Runner      │  Loads tasks, orchestrates pipeline
│  (Coordinator)  │
└────────┬────────┘
         │
    ┌────┴────┐
    │ Phase 1 │  Constraint extraction + diversity sampling
    └────┬────┘
         │
    ┌────┴────┐
    │ Phase 2 │  Best-of-K generation via llama-server
    └────┬────┘
         │
    ┌────┴────┐
    │ Phase 3 │  Self-test generation + sandbox execution
    └────┬────┘
         │
    ┌────┴────┐
    │ Phase 4 │  Iterative refinement (reASC loop)
    └────┬────┘
         │
    ┌────┴────┐
    │ Phase 5 │  Energy-based verification + final selection
    └────┬────┘
         │
         ▼
   Results (JSONL + summary)
```

### RAG API Request Flow

```
Client Request
  │
  ▼
┌──────────┐     ┌──────────────┐     ┌──────────────┐
│  Router  │────▶│  Retriever   │────▶│  Indexer     │
│          │     │  (BM25/vec)  │     │  (embed)     │
└──────────┘     └──────────────┘     └──────────────┘
  │                                          │
  ▼                                          ▼
┌──────────┐     ┌──────────────┐     ┌──────────────┐
│ Pattern  │     │  Geometric   │     │  Provenance  │
│  Cache   │     │    Lens      │     │  Tracking    │
└──────────┘     └──────────────┘     └──────────────┘
```

## Key Design Principles

1. **Single-GPU Budget** — Everything runs on one 16GB GPU card
2. **Test-Time Compute** — No fine-tuning; all gains from inference-time strategies
3. **Modular Architecture** — Four independent packages, each with its own README and tests
4. **Configuration-Driven** — `atlas.conf` controls all service endpoints and feature flags
5. **Contract-First Testing** — 200+ tests ensure module boundaries stay clean

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Language | Python ≥ 3.10 |
| LLM Server | llama.cpp (`llama-server`) |
| API Framework | FastAPI + Uvicorn |
| Model Format | GGUF (quantized) |
| Graph Storage | Neo4j (for CRG) |
| Containerization | Docker Compose |
| Package Management | pyproject.toml (PEP 621) |
| Testing | pytest |
