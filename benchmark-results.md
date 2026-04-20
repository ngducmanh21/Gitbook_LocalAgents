# Benchmark Results

## V3 Headline Result

| Metric | Value |
|--------|-------|
| **Benchmark** | LiveCodeBench |
| **Model** | Qwen3-14B (Q4_K_M, frozen — no fine-tuning) |
| **pass@1** | **74.6%** (447 / 599) |
| **Baseline (V1 single-shot)** | 37% |
| **Improvement** | +37.6 pp (2× baseline) |

## Version Progression

| Version | Strategy | pass@1 |
|---------|----------|--------|
| V1 | Single-shot generation | 37.0% |
| V2 | Best-of-K + basic refinement | ~55% |
| V3 | Full pipeline (5 phases) | **74.6%** |

## V3 Ablation Study

Each row shows performance when a single strategy is **disabled**:

| Configuration | pass@1 | Δ vs Full |
|--------------|--------|-----------|
| **Full V3 pipeline** | **74.6%** | — |
| − Plan Search | ~70% | −4.6 pp |
| − reASC | ~65% | −9.6 pp |
| − Budget Forcing | ~72% | −2.6 pp |
| − PR-CoT | ~71% | −3.6 pp |
| − Diversity Sampling | ~68% | −6.6 pp |
| − Constraint Refinement | ~72% | −2.6 pp |
| − Self-Test Gen | ~60% | −14.6 pp |
| − Geometric Lens | ~73% | −1.6 pp |

> **Key insight**: Self-test generation and reASC are the highest-impact strategies. Removing self-test generation causes the largest drop because the pipeline loses its ability to filter incorrect solutions before final selection.

## Running Your Own Benchmarks

### Full Benchmark (599 tasks)

```bash
python -m coding_agent.v3_runner \
  --run-id full_run \
  --dataset-file src/coding_agent/datasets/livecodebench_full.jsonl
```

### Smoke Test (1 easy task)

```bash
python -m coding_agent.v3_runner \
  --run-id smoke \
  --dataset-file src/coding_agent/datasets/smoke_data/livecodebench_sample1_easy.jsonl
```

### Sample Run (10 easy tasks)

```bash
python -m coding_agent.v3_runner \
  --run-id sample10 \
  --dataset-file src/coding_agent/datasets/smoke_data/livecodebench_sample10_easy.jsonl
```

### Ablation Run

```bash
python -m coding_agent.v3_ablation_runner \
  --run-id ablation_no_reasc \
  --disable-reasc \
  --dataset-file src/coding_agent/datasets/livecodebench_full.jsonl
```

## Output Files

Results are saved to `var/benchmark/results/<run_id>/`:

| File | Contents |
|------|----------|
| `results.jsonl` | Per-task results (pass/fail, generated code, timing) |
| `summary.json` | Aggregate statistics (pass rate, total time) |
| `timing.json` | Per-phase timing breakdown |

## Hardware Requirements

| Hardware | Full Benchmark Time | Notes |
|----------|-------------------|-------|
| RTX 4090 (24 GB) | ~4 hours | Best consumer GPU |
| RTX 3090 (24 GB) | ~6 hours | Good performance |
| A100 (40 GB) | ~2 hours | parallel=2, fastest |
| T4 (16 GB) | ~24 hours | Colab free tier |
