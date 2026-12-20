# Quantum memory advantage at identical tolerance and exact classical equivalence in sequential binary decisions

Cite: DFR, *Quantum memory advantage at identical tolerance and exact classical equivalence in sequential binary decisions*, 2026.

Verification track: **Track B** (internal independent proof reconstruction, independent Python verification, and Lean 4.36.0 + Mathlib formalization of tractable core lemmas, with an explicit scope statement).

Companion series: Canonical source for the exact classicalization and finite curvature-profile $W(\ell)$ machinery referenced by `memory-growth-hierarchies-and-arithmetic-classification` and `hidden-state-memory-exponents-and-undecidability`.

## Contents

- `paper.pdf`: compiled full manuscript (14 pages; pdfTeX; deterministic timestamp 2026-12-20 00:00 UTC; author metadata `DFR / Independent Research`).
- `tex/paper.tex`, `tex/author.tex`, `tex/references.bib`, `tex/paper.bbl`, `tex/paper.aux`, `tex/paper.out`: LaTeX source, bibliography, and stabilized auxiliary files (warning-free two-pass `pdflatex` build).
- `src/verify.py`: independent Python verification script (3,021 deterministic checks).
- `lean/`: Lean 4.36.0 + Mathlib development with pinned `lean-toolchain`, `lakefile.toml`, `lake-manifest.json`:
  - `lean/AxiomCheck.lean`
  - `lean/MemoryAdvantage.lean`
  - `lean/MemoryAdvantage/DiophantineScale.lean`
  - `lean/MemoryAdvantage/TracePacking.lean`
  - `lean/MemoryAdvantage/TriangularRank.lean`
  - `lean/MemoryAdvantage/TwoCopyMartingale.lean`
- `README.md`: this file.

## Reproducing

```bash
cd tex && pdflatex paper.tex && pdflatex paper.tex
python3 src/verify.py
cd lean && lake exe cache get   # optional: fetch prebuilt Mathlib
lake build                      # expected: no warnings
lake env lean AxiomCheck.lean   # expected: every declaration depends only on [propext, Classical.choice, Quot.sound]
```

Python dependencies: Python 3.10 or later with NumPy (`math` and `fractions` are standard library). Lean toolchain: `leanprover/lean4:v4.36.0` with Mathlib `v4.36.0`.

## Track B Verification Scope

This manuscript is released under a Track B verification standard because Mathlib 4.36.0 lacks unified libraries for continuous-interval Bellman iteration, infinite-horizon stopping-time martingales, and completely positive instrument root-fidelity data processing.

- **Lean 4.36.0 + Mathlib (machine-checked, 0 `sorry`, standard axioms only):** Four modules in `lean/MemoryAdvantage/` prove 11 exported theorems: `diophantine_bezout_identity`, `coprime_qc_twoN`, `coprime_r_R`, `scale_parity`, and `coordinate_drift_bound` (`DiophantineScale.lean`); `two_copy_holder_cube` and `classical_node_count_lower_bound` (`TwoCopyMartingale.lean`); `triangular_linearIndependent` and `triangular_card_le_finrank` (`TriangularRank.lean`); `trace_packing_card_le_dim` and `collision_volume_bound` (`TracePacking.lean`).
- **Independent Python verification (`src/verify.py`):** Executes 3,021 deterministic checks covering the fixed-environment Bellman parameters, the invariant interval `[-0.61, 0.61]`, Bellman value iteration and root localization, the Diophantine CRT stage construction, the identical-tolerance window slack, and the auxiliary `N=16` finite mechanism test. The modular bridge Fourier bound and its conditional-moment comparisons are evaluated in floating-point arithmetic for three parameter pairs `(q,N) ∈ {(3,60),(9,400),(9,600)}` and are finite numerical cross-checks only; they are not exact certificates. The script does not establish the general Hölder or trace-packing inequalities: these are proved analytically in Sections 1–20, and the corresponding tractable lemmas (`two_copy_holder_cube`, `classical_node_count_lower_bound`, `trace_packing_card_le_dim`, `collision_volume_bound`) are machine-checked in Lean.
- **Analytic scope:** The full fixed-environment recursive parameter selection, Bellman optimality accounting, exact change-of-law loss calculations, $100H$ time-color separation, suffix separation, packing, approximation, quantum lower bounds, finite curvature profile $W(\ell)$, and exact classicalization theorems are proved analytically in Sections 1–20 and underwent internal independent proof reconstruction.

## AI Use Disclosure

This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
