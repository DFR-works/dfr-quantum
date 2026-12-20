# Onset orders of PPT and Rains nonadditivity

Cite: DFR, *Onset orders of PPT and Rains nonadditivity*, 2026.

Verification track: **Track B** (internal independent proof reconstruction, independent Python verification, and Lean 4.36.0 + Mathlib formalization of the tractable lemmas, with an explicit scope statement).

## Contents

- `paper.pdf`: compiled manuscript (deterministic timestamp 2026-12-20 00:00 UTC; author metadata `DFR / Independent Research`).
- `tex/paper.tex`: LaTeX source.
- `src/`: independent Python verification scripts (`clock_check.py`, `doubling_check.py`, `sector_numeric_check.py`).
- `lean/`: Lean 4.36.0 + Mathlib development with pinned `lean-toolchain`, `lakefile.toml`, `lake-manifest.json`:
  - `lean/AxiomCheck.lean`
  - `lean/OnsetOrders.lean`
  - `lean/OnsetOrders/CentralBinomial.lean`
  - `lean/OnsetOrders/Certificates.lean`
  - `lean/OnsetOrders/Jensen.lean`
  - `lean/OnsetOrders/Onset.lean`
  - `lean/lakefile.toml`
  - `lean/lake-manifest.json`
  - `lean/lean-toolchain`
- `README.md`: this file.

## Reproducing

```bash
cd tex && pdflatex paper.tex && pdflatex paper.tex
# or: tectonic paper.tex
python3 src/clock_check.py
python3 src/doubling_check.py
python3 src/sector_numeric_check.py
cd lean && lake exe cache get   # optional: fetch prebuilt Mathlib
lake build                      # expected: no warnings in project modules
lake env lean AxiomCheck.lean   # expected: every declaration depends only on [propext, Classical.choice, Quot.sound]
```

Python dependencies: Python 3.10 or later with NumPy/SciPy/SymPy/mpmath as imported by the scripts. Lean toolchain: `leanprover/lean4:v4.36.0` with Mathlib `v4.36.0`.

## Track B Verification Scope

This manuscript is released under a Track B verification standard because Mathlib 4.36.0 lacks matrix-logarithm Frechet derivatives for quantum relative entropy D(rho||S), Petz-Rains convex duality, and n-fold tensor operator-norm libraries.

- **Lean 4.36.0 + Mathlib (machine-checked, 0 `sorry`, standard axioms only):** 47 declarations (39 theorems, 8 definitions) across 4 modules (`OnsetOrders/Onset.lean`, `OnsetOrders/Jensen.lean`, `OnsetOrders/CentralBinomial.lean`, `OnsetOrders/Certificates.lean`) covering the abstract factor-two law `n_R <= n_P <= 2 n_R`, finite Jensen inequality, central-binomial root monotonicity and positive-clock windows, and exact rational certificates.
- **Independent Python verification:** 3 Python scripts (`clock_check.py`, `sector_numeric_check.py`, `doubling_check.py`) executing 21,459 checks (exact rational clock windows up to k=64, explicit multi-copy logarithmic divided-difference gradients and sector spectra, and 1,140 random-pair doubling checks).
- **Analytically proved in manuscript:** The quantum relative-entropy gradient criteria, sector reduction, and signed-clock occupation analysis are proved analytically in the manuscript and cross-checked by the Python suite.

## AI Use Disclosure

This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
