# Project Structure

```
Local_Agent_Coding/
│
├── pyproject.toml                  # Project metadata, dependencies, entry points
├── atlas.conf.example              # Example configuration file
├── .code-review-graphignore        # CRG ignore patterns
├── .gitignore
├── README.md
├── V3_STATUS.md                    # V3 development status tracker
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
│
├── src/                            # ─── Source Packages ───
│   │
│   ├── coding_agent/               # 🤖 Coding Agent (Benchmark Runner)
│   │   ├── __init__.py
│   │   ├── v3_runner.py            #   V3 pipeline orchestrator
│   │   ├── runner.py               #   Legacy V1/V2 runner
│   │   ├── best_of_k.py            #   Best-of-K generation
│   │   ├── config.py               #   Configuration
│   │   ├── models.py               #   Data models
│   │   ├── geo_learning.py         #   Geometric learning
│   │   ├── llama_cache_manager.py  #   KV-cache management
│   │   ├── v3_ablation_runner.py   #   Ablation study runner
│   │   ├── datasets/               #   Benchmark datasets (JSONL)
│   │   └── v3/                     #   V3 pipeline components
│   │       ├── plan_search.py      #     Plan search
│   │       ├── reasc.py            #     Refinement-and-Self-Check
│   │       ├── budget_forcing.py   #     Budget forcing
│   │       ├── pr_cot.py           #     PR Chain-of-Thought
│   │       ├── div_sampling.py     #     Diversity sampling
│   │       ├── constraint_refinement.py
│   │       ├── self_test_gen.py    #     Self-test generation
│   │       ├── sandbox_adapter.py  #     Code sandbox
│   │       ├── metacognitive.py    #     Metacognitive monitoring
│   │       ├── blend_asc.py        #     Blended ASC
│   │       ├── s_star.py           #     S* search
│   │       ├── ace_pipeline.py     #     ACE pipeline
│   │       ├── failure_analysis.py #     Failure analysis
│   │       ├── lens_feedback.py    #     Geometric Lens feedback
│   │       ├── replay_buffer.py    #     Experience replay
│   │       ├── ewc.py              #     Elastic Weight Consolidation
│   │       ├── derivation_chains.py#     Derivation tracking
│   │       └── timing_helpers.py   #     Timing utilities
│   │
│   ├── rag_api/                    # 📡 RAG API (FastAPI Service)
│   │   ├── __init__.py
│   │   ├── main.py                 #   FastAPI app
│   │   ├── rag.py                  #   RAG orchestration
│   │   ├── config.py               #   Configuration
│   │   ├── storage.py              #   Persistent storage
│   │   ├── provenance.py           #   Provenance tracking
│   │   ├── Dockerfile              #   Docker image
│   │   ├── requirements.txt        #   Python dependencies
│   │   ├── cache/                  #   Pattern cache
│   │   ├── geometric_lens/         #   Energy-based verification
│   │   ├── indexer/                #   Document indexing
│   │   ├── retriever/              #   Retrieval backends
│   │   └── router/                 #   Adaptive routing
│   │
│   ├── code_review_graph/          # 🔍 Code Review Graph (Static Analysis)
│   │   ├── __init__.py
│   │   ├── cli.py                  #   CLI entry point
│   │   ├── main.py                 #   Orchestrator
│   │   ├── parser.py               #   AST parser
│   │   ├── graph.py                #   Neo4j graph
│   │   ├── build.py                #   Build pipeline
│   │   ├── search.py               #   Code search
│   │   ├── flows.py                #   Data-flow analysis
│   │   ├── communities.py          #   Community detection
│   │   ├── changes.py              #   Change tracking
│   │   ├── incremental.py          #   Incremental updates
│   │   ├── wiki.py                 #   Wiki generation
│   │   ├── wiki_projection.py      #   Wiki projections
│   │   ├── prompts.py              #   LLM prompts
│   │   ├── migrations.py           #   Neo4j migrations
│   │   ├── docs/                   #   Module documentation
│   │   ├── eval/                   #   Evaluation framework
│   │   └── tools/                  #   MCP tools
│   │
│   └── migration_architect/        # 🏗️ Migration Architect
│       ├── __init__.py
│       ├── __main__.py             #   CLI entry point
│       ├── analysis/               #   Source analysis
│       ├── planning/               #   Plan generation
│       ├── core/                   #   Data models & contracts
│       ├── app/                    #   Application layer
│       └── providers/              #   LLM provider adapters
│
├── tests/                          # ─── Test Suite ───
│   ├── conftest.py
│   ├── code_review_graph/          #   CRG tests
│   ├── coding_agent/               #   Coding agent tests
│   ├── migration_architect/        #   Migration architect tests
│   └── v3/                         #   V3 pipeline tests
│
├── docs/                           # ─── Documentation ───
│   ├── API.md
│   ├── ARCHITECTURE.md
│   ├── CONFIGURATION.md
│   ├── GG-COLAB-SETUP.md
│   ├── SETUP.md
│   ├── V3_ABLATION_STUDY.md
│   └── plan/                       #   Migration/design plans
│
├── docker/                         # ─── Docker ───
│   ├── docker-compose.yml
│   └── llama-entrypoint.sh
│
├── notebook/                       # ─── Notebooks ───
│   └── gg_colab_setup.ipynb
│
└── gitbook/                        # ─── This Documentation ───
    ├── SUMMARY.md
    ├── README.md
    └── ...
```

## Key Conventions

- **`src/` layout** — All source code lives under `src/` as proper Python packages
- **Each package has `README.md`** — Module-level documentation
- **Each package has `__init__.py`** — Proper Python packaging
- **Tests mirror `src/`** — `tests/code_review_graph/` tests `src/code_review_graph/`
- **Docs mirror features** — Each module has corresponding docs in `docs/` or inline `docs/` subdirectories
- **JSONL datasets** — Benchmark datasets are stored as JSONL files in `src/coding_agent/datasets/`
