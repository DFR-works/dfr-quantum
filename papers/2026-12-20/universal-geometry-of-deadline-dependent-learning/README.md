# Universal geometry of deadline-dependent learning

- **Author:** DFR / Independent Research
- **Verification Tier:** Track B (complete self-contained analytic proofs checked by internal independent proof reconstruction + 3 auxiliary scalar inequalities in Lean 4.36.0 + 12 deterministic Python verification suites)
- **Pages:** 35

## Contents of `source-and-verification.zip`
- `tex/paper.tex` and `tex/Resolution.pdf` — Complete 35-page LaTeX manuscript (Sections 1–27: operational contract, likelihood coordinates, explicit definitions of resolution prices and regularity assumptions, velocity graph, nonlinear comparison principles, uniform-grid operational crossover, heat endpoint, countable-menu interior power spectrum, moving interface, and compact single-tilt boundary audit).
- `lean/` — Lean 4.36.0 + Mathlib project (`DeadlineGeometry/CrossoverAndVoronoi.lean`, `AxiomCheck.lean`) formalizing 3 auxiliary scalar inequalities (elementary division reassociation, a pointwise integrand bound, and $x^2 < e^x$ for $x\ge 3$) with zero warnings, zero `sorry`, and standard axioms only.
- `src/` — 12 deterministic Python verification suites in `src/code/` (`arms`, `exactgrid`, `bellman`, `spectrum`, `interval`, `weak`, `geometric`, `grid`, `longmove`, `flow`, `brownian`, `attenuate`), their 12 archived certificates in `src/cert/`, and `src/verify.py`.

## How to Replay
```bash
python3 src/verify.py
cd lean && lake build && lake env lean AxiomCheck.lean
```

## Verification Scope
- **Lean-proved (3 auxiliary scalar inequalities):** `crossover_scaling_exact` (elementary division reassociation), `voronoi_integrand_bounds` (pointwise integrand comparison), and `super_exponential_dominates` ($x^2 < e^x$ for $x\ge 3$). The substantive operational uniform-grid crossover (Theorem B: $N^{1/3}$, $(N/h^2)^{1/3}$, and $N^{1/2}$ scalings) is proved analytically, not in Lean.
- **Python-verified (`src/verify.py`):** Byte-for-byte replay of all 12 suites against `src/cert/*.json`.
- **Analytically proved (checked by internal independent proof reconstruction):** Full nonlinear spatial/temporal comparison principles, operational uniform-grid crossover, heat-endpoint limits, countable-menu interior power spectrum, and moving-interface spatial bridges.

## AI Use Disclosure
This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
