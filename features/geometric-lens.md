# Geometric Lens

> Package: `src/rag_api/geometric_lens/`

Geometric Lens is an **energy-based neural verification** system that scores LLM-generated code solutions using geometric consistency metrics. It provides a learned scoring function that complements traditional test-based verification.

## Concept

Traditional code verification relies on running test cases. Geometric Lens adds a complementary signal by training a small neural network to recognize "geometric" properties of correct solutions — structural patterns in the code that correlate with correctness.

## How It Works

1. **Feature Extraction** — Each candidate solution is converted into a feature vector capturing:
   - Code structure (AST depth, branching patterns)
   - Token distribution statistics
   - Constraint satisfaction signals

2. **Energy Scoring** — A trained PyTorch model assigns an energy score to each candidate:
   - **Low energy** → likely correct (matches patterns of known-good solutions)
   - **High energy** → likely incorrect

3. **Ranking** — Candidates are ranked by energy score, and the lowest-energy solution is selected as the final answer.

## Training

The Geometric Lens models are trained on historical benchmark results:
- Positive examples: solutions that passed all test cases
- Negative examples: solutions that failed

Pre-trained `.pt` model files are required to enable Geometric Lens.

## Integration

Geometric Lens is integrated into the V3 pipeline at Phase 5 (final selection) and can also provide feedback during Phase 4 (refinement):

```
Phase 4 (Refinement)
  │
  ▼
Geometric Lens ──→ feedback signal ──→ re-generation
  │
  ▼
Phase 5 (Final Selection)
  │
  ▼
Energy-ranked candidates → best solution
```

## Configuration

```bash
# Enable Geometric Lens (requires trained .pt files)
export GEOMETRIC_LENS_ENABLED="true"

# Disable (default)
export GEOMETRIC_LENS_ENABLED="false"
```

## Related Modules

| Module | Description |
|--------|-------------|
| `src/coding_agent/geo_learning.py` | Geometric learning integration in Coding Agent |
| `src/coding_agent/v3/lens_feedback.py` | Lens feedback during refinement |
| `src/rag_api/geometric_lens/` | Core Geometric Lens implementation |
