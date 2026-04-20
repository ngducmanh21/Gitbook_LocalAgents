# Testing

ATLAS has a comprehensive test suite covering all four subsystems. Tests are run with **pytest**.

## Running Tests

```bash
# Run all tests
python -m pytest tests/ -v

# Run with coverage
python -m pytest tests/ -v --cov=src --cov-report=term-missing

# Run specific subsystem tests
python -m pytest tests/code_review_graph/ -v
python -m pytest tests/coding_agent/ -v
python -m pytest tests/migration_architect/ -v
python -m pytest tests/v3/ -v
```

## Test Structure

```
tests/
├── conftest.py                    # Shared fixtures
├── test_src_layout.py             # Verify src/ package structure
├── test_docs_layout.py            # Verify docs exist
├── test_coding_agent_layout.py    # Verify coding_agent structure
├── test_colab_notebook.py         # Validate Colab notebook
├── test_containerization.py       # Docker config validation
├── test_rag_api_imports.py        # RAG API import checks
├── test_windows_temp_compat.py    # Windows compatibility
├── validate_tests.py              # Test validator
│
├── code_review_graph/
│   ├── conftest.py                # CRG-specific fixtures
│   ├── test_parser_parity.py      # AST parser tests
│   ├── test_graph_parity.py       # Graph construction tests
│   ├── test_search_parity.py      # Search tests
│   ├── test_flows_parity.py       # Data-flow analysis tests
│   ├── test_communities_parity.py # Community detection tests
│   ├── test_changes_parity.py     # Change tracking tests
│   ├── test_incremental_parity.py # Incremental update tests
│   ├── test_wiki.py               # Wiki generation tests
│   ├── test_wiki_projection.py    # Wiki projection tests
│   ├── test_prompts.py            # Prompt template tests
│   ├── test_eval.py               # Eval framework tests
│   ├── test_tools.py              # MCP tools tests
│   ├── test_mcp_server.py         # MCP server tests
│   ├── test_cli_runner.py         # CLI runner tests
│   └── fixtures/                  # Test fixture files
│
├── coding_agent/
│   ├── conftest.py                # Coding agent fixtures
│   └── ...
│
├── migration_architect/
│   ├── conftest.py                # Migration architect fixtures
│   ├── test_cli.py                # CLI tests
│   ├── test_agent_runner.py       # Agent runner tests
│   ├── test_tree_planner.py       # Tree planner tests
│   ├── test_work_planner.py       # Work planner tests
│   ├── test_prompt_builder.py     # Prompt builder tests
│   ├── test_context_builder.py    # Context builder tests
│   ├── test_contracts.py          # Contract validation tests
│   ├── test_validation.py         # Input validation tests
│   ├── test_adapter_factory.py    # Provider adapter tests
│   ├── test_openai_adapter.py     # OpenAI adapter tests
│   ├── test_runtime.py            # Runtime tests
│   └── ...
│
└── v3/
    ├── test_plan_search.py        # Plan search tests
    ├── test_reasc.py              # reASC loop tests
    ├── test_budget_forcing.py     # Budget forcing tests
    ├── test_pr_cot.py             # PR-CoT tests
    ├── test_div_sampling.py       # Diversity sampling tests
    ├── test_constraint_refinement.py
    ├── test_self_test_gen.py      # Self-test generation tests
    ├── test_sandbox_adapter.py    # Sandbox tests
    ├── test_metacognitive.py      # Metacognitive tests
    ├── test_blend_asc.py          # Blend ASC tests
    ├── test_s_star.py             # S* search tests
    ├── test_ace_pipeline.py       # ACE pipeline tests
    ├── test_failure_analysis.py   # Failure analysis tests
    ├── test_lens_feedback.py      # Lens feedback tests
    ├── test_replay_buffer.py      # Replay buffer tests
    ├── test_ewc.py                # EWC tests
    ├── test_derivation_chains.py  # Derivation chain tests
    ├── test_enhanced_retrain.py   # Enhanced retrain tests
    ├── test_refinement_loop.py    # Refinement loop tests
    ├── test_phase4_validation.py  # Phase 4 validation tests
    └── test_timing_helpers.py     # Timing utility tests
```

## Test Categories

### Unit Tests (offline, no services needed)
Most tests are unit tests that mock external dependencies:
```bash
python -m pytest tests/ -v -m "not integration"
```

### Structure/Layout Tests
Verify project structure conventions:
```bash
python -m pytest tests/test_src_layout.py tests/test_docs_layout.py -v
```

### Integration Tests (require running services)
Some tests require llama-server and/or RAG API:
```bash
export LLAMA_URL="http://127.0.0.1:32735"
export RAG_API_URL="http://127.0.0.1:31144"
python -m pytest tests/ -v -m integration
```

## Writing Tests

Follow existing patterns:
- Place tests in the matching `tests/<subsystem>/` directory
- Use `conftest.py` for shared fixtures
- Mock external HTTP calls with `unittest.mock` or `pytest-mock`
- Name test files `test_<module>.py`
