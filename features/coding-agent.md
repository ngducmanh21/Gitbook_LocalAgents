# Coding Agent (V3 Benchmark)

> Package: `src/coding_agent/`

The Coding Agent is the main benchmark runner that evaluates LLM code generation on **LiveCodeBench** tasks. V3 achieves **74.6% pass@1** (447/599) using test-time compute strategies on a frozen Qwen3-14B model.

## Key Modules

| Module | Description |
|--------|-------------|
| `v3_runner.py` | Main V3 pipeline orchestrator — runs the 5-phase pipeline |
| `runner.py` | Legacy V1/V2 runner (single-shot generation) |
| `best_of_k.py` | Best-of-K candidate generation and selection |
| `config.py` | Configuration dataclass (`CodingAgentConfig`) |
| `models.py` | Data models (Task, Solution, RunResult) |
| `geo_learning.py` | Geometric learning integration for solution scoring |
| `llama_cache_manager.py` | llama-server KV-cache slot management |
| `v3_ablation_runner.py` | Ablation study runner — toggle V3 features independently |

## V3 Pipeline Phases

### Phase 1: Constraint Extraction & Diversity Sampling
- Extracts structural constraints from the problem statement
- Generates diverse candidate prompts using temperature variation and diverse sampling

### Phase 2: Best-of-K Generation
- Generates K candidate solutions per task via llama-server
- Uses speculative decoding (draft model Qwen3-0.6B) for speed
- Configurable K (default: 8)

### Phase 3: Self-Test Generation & Sandbox Execution
- LLM generates test cases from the problem statement
- Each candidate is executed in a sandboxed environment
- Solutions that fail self-tests are filtered out

### Phase 4: Iterative Refinement (reASC Loop)
- Remaining candidates enter refinement-and-self-check cycles
- Failed solutions get error feedback and are re-generated
- Budget forcing controls maximum refinement attempts

### Phase 5: Energy-Based Verification & Final Selection
- Geometric Lens scores each surviving candidate
- Provenance-aware ranking selects the best solution
- Final answer is extracted and formatted

## Configuration

Key environment variables:

```bash
LLAMA_URL="http://127.0.0.1:32735"      # llama-server endpoint
RAG_API_URL="http://127.0.0.1:31144"     # RAG API endpoint
```

## Running

```bash
# Full benchmark run
python -m coding_agent.v3_runner \
  --run-id my_run \
  --dataset-file src/coding_agent/datasets/livecodebench_full.jsonl

# Ablation study (toggle features)
python -m coding_agent.v3_ablation_runner \
  --run-id ablation_no_reasc \
  --disable-reasc
```

## Output

Results are saved to `var/benchmark/results/<run_id>/`:
- `results.jsonl` — per-task results
- `summary.json` — aggregate pass rate and statistics
- `timing.json` — per-phase timing breakdown

## V3 Sub-modules

The `src/coding_agent/v3/` directory contains the individual V3 pipeline components:

| Module | Feature |
|--------|---------|
| `plan_search.py` | Plan search tree for solution strategies |
| `reasc.py` | Refinement-and-Self-Check loop |
| `budget_forcing.py` | Token budget management |
| `pr_cot.py` | Problem-Reformulation Chain-of-Thought |
| `div_sampling.py` | Diversity sampling strategies |
| `constraint_refinement.py` | Constraint extraction and refinement |
| `self_test_gen.py` | Self-test generation from problem specs |
| `sandbox_adapter.py` | Code execution sandbox |
| `metacognitive.py` | Metacognitive monitoring (confidence tracking) |
| `blend_asc.py` | Blended ascending selection |
| `s_star.py` | S* search algorithm |
| `ace_pipeline.py` | ACE (Adaptive Constraint Extraction) pipeline |
| `failure_analysis.py` | Post-failure analysis and feedback |
| `lens_feedback.py` | Geometric Lens feedback integration |
| `replay_buffer.py` | Experience replay for learning |
| `ewc.py` | Elastic Weight Consolidation |
| `derivation_chains.py` | Solution derivation chain tracking |
| `timing_helpers.py` | Phase timing utilities |
