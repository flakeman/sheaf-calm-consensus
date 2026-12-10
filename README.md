# Sheaf–CALM Obstruction Bound

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24982288.svg)](https://doi.org/10.5281/zenodo.24982288)

A machine-checked formalization in **Lean 4** (`v4.36.0`) of an original cross-domain theorem by **Vladimir Kulanov** uniting Sheaf Theory, CALM (Consistency As Logical Monotonicity), and multi-agent consensus.

## Verification Standard
- **Zero `sorry` policy:** Complete machine-checked proof without unproven steps.
- **Minimal axiom footprint:** Depends on zero external axioms, verified via `#print axioms` in `Challenge.lean`.

## Mathematical Statement
Let $H^1_{\text{obs}} \in \mathbb{N}$ denote the cohomological cycle obstruction of locally consistent agents on a communication graph.
1. **Obstruction Barrier (`coordination_barrier_positive`):** If $H^1_{\text{obs}} > 0$, lock-free convergence is impossible and coordination latency satisfies $L \ge H^1_{\text{obs}} > 0$.
2. **Acyclic Sheaf Gluing (`sheaf_gluing_monotone_merge`):** Merging two lock-free convergent subsystems without introducing new cycle obstructions preserves lock-free convergence.

## How to Verify
```bash
lake build
```
