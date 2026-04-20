# V3 Pipeline — Test-Time Compute Strategies

> Package: `src/coding_agent/v3/`

The V3 pipeline is the collection of **test-time compute strategies** that boost Qwen3-14B from 37% to 74.6% pass@1 on LiveCodeBench — without any fine-tuning.

## Strategy Overview

| Strategy | Module | Contribution |
|----------|--------|-------------|
| Plan Search | `plan_search.py` | Tree-based strategy exploration |
| reASC | `reasc.py` | Refinement-and-Self-Check loop |
| Budget Forcing | `budget_forcing.py` | Token budget management |
| PR-CoT | `pr_cot.py` | Problem-Reformulation Chain-of-Thought |
| Diversity Sampling | `div_sampling.py` | Temperature/prompt diversity |
| Constraint Refinement | `constraint_refinement.py` | Structural constraint extraction |
| Self-Test Generation | `self_test_gen.py` | LLM-generated test cases |
| Sandbox Execution | `sandbox_adapter.py` | Safe code execution |
| Metacognitive Monitoring | `metacognitive.py` | Confidence tracking |
| Blend ASC | `blend_asc.py` | Blended ascending selection |
| S* Search | `s_star.py` | S* search algorithm |
| ACE Pipeline | `ace_pipeline.py` | Adaptive Constraint Extraction |
| Failure Analysis | `failure_analysis.py` | Post-failure diagnosis |
| Lens Feedback | `lens_feedback.py` | Geometric Lens integration |
| Replay Buffer | `replay_buffer.py` | Experience replay |
| EWC | `ewc.py` | Elastic Weight Consolidation |
| Derivation Chains | `derivation_chains.py` | Solution lineage tracking |

## Key Strategies Explained

### Plan Search
Explores multiple solution strategies in a tree structure before committing to code generation. Each branch represents a different algorithmic approach to the problem.

### reASC (Refinement-and-Self-Check)
An iterative loop where:
1. Generate a candidate solution
2. Generate self-tests from the problem statement
3. Execute the candidate against self-tests
4. If any test fails → feed error back to the LLM for refinement
5. Repeat until all self-tests pass or budget exhausted

### Budget Forcing
Controls the total token budget per task to prevent runaway generation. Allocates tokens across phases and enforces hard limits.

### PR-CoT (Problem-Reformulation Chain-of-Thought)
Before generating code, the LLM reformulates the problem in its own words, identifying key constraints, edge cases, and algorithmic requirements. This improves solution accuracy.

### Diversity Sampling
Generates candidates with varied temperatures and prompt formulations to explore different solution spaces, then selects the best among them.

### Constraint Refinement
Extracts explicit constraints from the problem statement (input ranges, output format, time complexity) and injects them into the generation prompt.

### Self-Test Generation
The LLM generates test cases from the problem description, which are then used to verify candidate solutions without access to ground-truth tests.

### Metacognitive Monitoring
Tracks the LLM's confidence across generation attempts, using confidence signals to decide when to stop refining and when to try a different approach.

### ACE Pipeline (Adaptive Constraint Extraction)
Combines constraint refinement with plan search to adaptively extract and apply constraints during the generation process.

## Ablation Study

Each strategy can be independently toggled using the ablation runner:

```bash
python -m coding_agent.v3_ablation_runner \
  --run-id ablation_test \
  --disable-reasc \
  --disable-plan-search \
  --dataset-file src/coding_agent/datasets/smoke_data/livecodebench_sample10_easy.jsonl
```

See [Benchmark Results](../benchmark-results.md) for full ablation study data.
