# Constrained spectral geometry and exact golden-ratio retention

Cite: DFR, *Constrained spectral geometry and exact golden-ratio retention*, 2026.

Verification track: **Track B** (blind referee proof reconstruction, independent Python verification, and Lean 4.36.0 + Mathlib formalization of the tractable lemmas, with an explicit scope statement).

## Contents

- `paper.pdf`: compiled manuscript (deterministic timestamp 2026-12-20 00:00 UTC; author metadata `DFR / Independent Research`).
- `tex/paper.tex`: LaTeX source.
- `src/`: independent Python verification scripts (`bounds_check.py`, `compression_check.py`, `degree_check.py`, `equality_check.py`, `lower_family.py`, `retention_cover.py`).
- `lean/`: Lean 4.36.0 + Mathlib development with pinned `lean-toolchain`, `lakefile.toml`, `lake-manifest.json`:
  - `lean/AxiomCheck.lean`
  - `lean/SpectralGeometry.lean`
  - `lean/SpectralGeometry/Duals.lean`
  - `lean/SpectralGeometry/Family.lean`
  - `lean/SpectralGeometry/Patch.lean`
  - `lean/lakefile.toml`
  - `lean/lake-manifest.json`
  - `lean/lean-toolchain`
- `README.md`: this file.

## Reproducing

```bash
cd tex && pdflatex paper.tex && pdflatex paper.tex
# or: tectonic paper.tex
python3 src/bounds_check.py
python3 src/compression_check.py
python3 src/degree_check.py
python3 src/equality_check.py
python3 src/lower_family.py
python3 src/retention_cover.py
cd lean && lake exe cache get   # optional: fetch prebuilt Mathlib
lake build                      # expected: no warnings in project modules
lake env lean AxiomCheck.lean   # expected: every declaration depends only on [propext, Classical.choice, Quot.sound]
```

Python dependencies: Python 3.10 or later with NumPy, SymPy and mpmath, plus CVXPY (`cvxpy`) and the HiGHS and Clarabel solvers (`highspy`, `clarabel`), which are required by the numerical optimization checks (`pip install numpy sympy mpmath cvxpy highspy clarabel`). `retention_cover.py` uses exact rational arithmetic and SymPy only. Lean toolchain: `leanprover/lean4:v4.36.0` with Mathlib `v4.36.0`.

## Track B Verification Scope

This manuscript is released under a Track B verification standard because Mathlib 4.36.0 lacks integrated semidefinite-programming duality, a 7,085-box exact rational branch-and-bound cover, and S_6/S_24 Galois-group certification for degree-6 and degree-24 minimal polynomials.

- **Lean 4.36.0 + Mathlib (machine-checked, 0 `sorry`, standard axioms only):** 57 declarations (54 theorems, 3 definitions) across 3 modules (`SpectralGeometry/Patch.lean`, `SpectralGeometry/Duals.lean`, `SpectralGeometry/Family.lean`) covering golden-ratio identities, the patch positivity identity, pivot/cover constants, clipping-profile and dual inequalities, star costs, and the limiting quadratic form threshold `sqrt(5) - 1`.
- **Independent Python verification:** 6 Python scripts executing 195 checks, of two kinds.
  - **Numerical optimization checks** (`bounds_check.py`, `lower_family.py`, `compression_check.py`, `equality_check.py`, and the solver-based comparisons in `degree_check.py`) use CVXPY with the HiGHS and Clarabel solvers. They compare floating-point optima of the reduced and full programs with the stated bounds and constructions, and are numerical cross-checks, not proof dependencies.
  - **Exact certificates:** `retention_cover.py` runs the 7,085-box branch-and-bound cover of the retention proposition in exact rational arithmetic (`fractions.Fraction`), with symbolic checks modulo g^2 + g - 1, and `degree_check.py` derives and verifies the degree-6 and degree-24 minimal-polynomial certificates in exact arithmetic and certifies the S_6/S_24 Galois groups.
- **Analytically proved in manuscript:** The full state-to-profile semidefinite reduction, matrix/Gram lift constructions, rational cover convergence, and algebraic degree/Galois proofs are proved analytically in the manuscript and cross-checked by the Python suite.

## AI Use Disclosure

This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
