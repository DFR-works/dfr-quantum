# Scalar trace laws on complex Grassmannians: exact harmonic gains, optimal powers and bounded tests

Cite: DFR, *Scalar trace laws on complex Grassmannians: exact harmonic gains, optimal powers and bounded tests*, 2026.

Verification track: **Track B** (internal independent proof reconstruction, independent Python verification, and Lean 4.36.0 + Mathlib formalization of the tractable lemmas, with an explicit scope statement).

## Contents

- `paper.pdf`: compiled manuscript (deterministic timestamp 2026-12-20 00:00 UTC; author metadata `DFR / Independent Research`).
- `tex/paper.tex`: LaTeX source.
- `src/`: independent Python verification scripts (`reduction_check.py`, `certificate_check.py`, `bounded_check.py`, `haar_check.py`).
- `lean/`: Lean 4.36.0 + Mathlib development with pinned `lean-toolchain`, `lakefile.toml`, `lake-manifest.json`:
  - `lean/AxiomCheck.lean`
  - `lean/GrassmannTrace.lean`
  - `lean/GrassmannTrace/Central.lean`
  - `lean/GrassmannTrace/Certificate.lean`
  - `lean/GrassmannTrace/Example.lean`
  - `lean/GrassmannTrace/Params.lean`
  - `lean/GrassmannTrace/RankOne.lean`
  - `lean/lakefile.toml`
  - `lean/lake-manifest.json`
  - `lean/lean-toolchain`
- `README.md`: this file.

## Reproducing

```bash
cd tex && pdflatex paper.tex && pdflatex paper.tex
# or: tectonic paper.tex
python3 src/reduction_check.py
python3 src/certificate_check.py
python3 src/bounded_check.py
python3 src/haar_check.py
cd lean && lake exe cache get   # optional: fetch prebuilt Mathlib
lake build                      # expected: no warnings in project modules
lake env lean AxiomCheck.lean   # expected: every declaration depends only on [propext, Classical.choice, Quot.sound]
```

Python dependencies: Python 3.10 or later with NumPy/SciPy/SymPy/mpmath as imported by the scripts. Lean toolchain: `leanprover/lean4:v4.36.0` with Mathlib `v4.36.0`.

## Track B Verification Scope

This manuscript is released under a Track B verification standard because Mathlib 4.36.0 lacks complex Grassmannian zonal spherical functions phi_lambda, Schur/Jack polynomial harmonic analysis, and U(d) Haar integration.

- **Lean 4.36.0 + Mathlib (machine-checked, 0 `sorry`, standard axioms only):** 59 declarations (50 theorems, 9 definitions) across 5 modules (`GrassmannTrace/Params.lean`, `GrassmannTrace/RankOne.lean`, `GrassmannTrace/Central.lean`, `GrassmannTrace/Certificate.lean`, `GrassmannTrace/Example.lean`) covering Jacobi/Grassmannian parameter identities, rank-one gain ratios and maximizers, central-limit identities, exact table certificates, and the bounded-test integral and gap.
- **Independent Python verification:** 4 Python scripts (`reduction_check.py`, `certificate_check.py`, `bounded_check.py`, `haar_check.py`) executing 15,710 checks (Jacobi norms/moments, generating determinants, 1,768 rank-one cases, simplex trace densities, and seeded Haar-random projection Gram spectra).
- **Analytically proved in manuscript:** Zonal spherical function expansions, Berezin-Karpelevich determinantal identities, Weyl multiplicity reductions, and Haar-integral harmonic decompositions are proved analytically in the manuscript and cross-checked by the Python suite.

## AI Use Disclosure

This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
