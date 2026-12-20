# Quaternionic design hierarchy, delayed failure, and higher-dimensional obstructions for repeated projector tests

Cite: DFR, *Quaternionic design hierarchy, delayed failure, and higher-dimensional obstructions for repeated projector tests*, 2026.

Verification track: **Track B** (internal independent proof reconstruction, independent Python verification, and Lean 4.36.0 + Mathlib formalization of the tractable lemmas, with an explicit scope statement).

## Contents

- `paper.pdf`: compiled manuscript (deterministic timestamp 2026-12-20 00:00 UTC; author metadata `DFR / Independent Research`).
- `tex/paper.tex`: LaTeX source.
- `src/`: independent Python verification scripts (`design_hierarchy_check.py`).
- `lean/`: Lean 4.36.0 + Mathlib development with pinned `lean-toolchain`, `lakefile.toml`, `lake-manifest.json`:
  - `lean/AxiomCheck.lean`
  - `lean/QuatDesign.lean`
  - `lean/QuatDesign/DelayedFailure.lean`
  - `lean/QuatDesign/DesignHierarchy.lean`
  - `lean/QuatDesign/HigherDimObstruction.lean`
  - `lean/lakefile.toml`
  - `lean/lake-manifest.json`
  - `lean/lean-toolchain`
- `README.md`: this file.

## Reproducing

```bash
cd tex && pdflatex paper.tex && pdflatex paper.tex
# or: tectonic paper.tex
python3 src/design_hierarchy_check.py
cd lean && lake exe cache get   # optional: fetch prebuilt Mathlib
lake build                      # expected: no warnings in project modules
lake env lean AxiomCheck.lean   # expected: every declaration depends only on [propext, Classical.choice, Quot.sound]
```

Python dependencies: Python 3.10 or later with NumPy/SciPy/SymPy/mpmath as imported by the scripts. Lean toolchain: `leanprover/lean4:v4.36.0` with Mathlib `v4.36.0`.

## Track B Verification Scope

This manuscript is released under a Track B verification standard because Mathlib 4.36.0 lacks spherical t-design theory on S^5, SU(d)/SO(6) harmonic integration on complex 2-planes, and compact-symmetric-space cubature libraries.

- **Lean 4.36.0 + Mathlib (machine-checked, 0 `sorry`, standard axioms only):** 22 declarations across 3 modules (`QuatDesign/DesignHierarchy.lean`, `QuatDesign/DelayedFailure.lean`, `QuatDesign/HigherDimObstruction.lean`) covering positivity and recurrence of `c_j`, the irrational Seidel determinant, 22-family moment identities, `Beta(2,2)` delayed-failure excess ratios, the 4-axis order-8 witness `131/126`, the `Lambda^2(C^{2k})` Haar threshold, the `d=6` separation, and the universal Clifford obstruction `2 v_2(2k) + 2 < 2^{2k-2}` for all `k >= 3`.
- **Independent Python verification:** 1 deterministic Python script (`design_hierarchy_check.py`) executing 2,839 checks (exact rational/Gaussian-integer Clifford generators, inverse coefficients c_j for 0 <= j <= 40, 6- and 22-family RP^5 moment equations, Seidel obstruction, delayed-failure ratios, K_{2k} x DFT_k bases for d in {4..12}, all 105 pair spectra in d=6, and 1,200 seeded geometry diagnostics).
- **Analytically proved in manuscript:** Harmonic analysis on S^5 and RP^5, spherical-design moment equivalence on complex 2-planes, and continuous Haar-integration identities are proved analytically in the manuscript and cross-checked by the Python suite.

## AI Use Disclosure

This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
