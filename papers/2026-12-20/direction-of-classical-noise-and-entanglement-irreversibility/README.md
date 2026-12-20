# Direction of classical noise and entanglement irreversibility

Cite: DFR, *Direction of classical noise and entanglement irreversibility*, 2026.

Verification track: **Track B** (internal independent proof reconstruction, independent Python verification, and Lean 4.36.0 + Mathlib formalization of the tractable lemmas, with an explicit scope statement).

## Contents

- `paper.pdf`: compiled manuscript (deterministic timestamp 2026-12-20 00:00 UTC; author metadata `DFR / Independent Research`).
- `tex/paper.tex`: LaTeX source.
- `src/`: independent Python verification scripts (`attainment_check.py`, `cycle_check.py`, `rates_check.py`, `scaling_check.py`, `triangular_check.py`).
- `lean/`: Lean 4.36.0 + Mathlib development with pinned `lean-toolchain`, `lakefile.toml`, `lake-manifest.json`:
  - `lean/AxiomCheck.lean`
  - `lean/DirectedNoise.lean`
  - `lean/DirectedNoise/Certificates.lean`
  - `lean/DirectedNoise/Golden.lean`
  - `lean/DirectedNoise/RankOne.lean`
  - `lean/DirectedNoise/Tournaments.lean`
  - `lean/lakefile.toml`
  - `lean/lake-manifest.json`
  - `lean/lean-toolchain`
- `README.md`: this file.

## Reproducing

```bash
cd tex && pdflatex paper.tex && pdflatex paper.tex
# or: tectonic paper.tex
python3 src/attainment_check.py
python3 src/cycle_check.py
python3 src/rates_check.py
python3 src/scaling_check.py
python3 src/triangular_check.py
cd lean && lake exe cache get   # optional: fetch prebuilt Mathlib
lake build                      # expected: no warnings in project modules
lake env lean AxiomCheck.lean   # expected: every declaration depends only on [propext, Classical.choice, Quot.sound]
```

Python dependencies: Python 3.10 or later with NumPy/SciPy/SymPy/mpmath as imported by the scripts. Lean toolchain: `leanprover/lean4:v4.36.0` with Mathlib `v4.36.0`.

## Track B Verification Scope

This manuscript is released under a Track B verification standard because Mathlib 4.36.0 lacks asymptotic entanglement cost E_C, regularized Rains bound R_infty, LOCC/D_PPT operational definitions, and tracial joint spectral measures.

- **Lean 4.36.0 + Mathlib (machine-checked, 0 `sorry`, standard axioms only):** 40 declarations (30 theorems, 10 definitions) across 4 modules (`DirectedNoise/RankOne.lean`, `DirectedNoise/Tournaments.lean`, `DirectedNoise/Certificates.lean`, `DirectedNoise/Golden.lean`) covering the rank-one directed-cycle obstruction, 3- and 4-label tournament classification and two-copy sum-protocol combinatorics, score-block certificate algebra, and the golden-ratio entropy ceiling `h_e(x) <= (1+x) ln phi`.
- **Independent Python verification:** 5 Python scripts (`triangular_check.py`, `cycle_check.py`, `rates_check.py`, `scaling_check.py`, `attainment_check.py`) executing 60 check groups (including multiple-precision interval-arithmetic box cover, exhaustive 3/4/5-label tournament certificates, and attainment convergence to `log2 phi`).
- **Analytically proved in manuscript:** Lemma 4 (fourth-moment inequality), the tangent inequality, path comparison, Hanner step, score lemma, group-attainment proposition, and all asymptotic entanglement-cost / Rains-bound statements are proved analytically in the manuscript and cross-checked by the Python suite.

## AI Use Disclosure

This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
