# Memory growth hierarchies and arithmetic classification for sequential binary decisions

Cite: DFR, *Memory growth hierarchies and arithmetic classification for sequential binary decisions*, 2026.

Verification track: **Track B** (internal independent proof reconstruction, independent Python verification, and Lean 4.36.0 + Mathlib formalization of tractable core lemmas, with an explicit scope statement).

Companion series: Builds on the exact classicalization and finite curvature-profile $W(\ell)$ machinery canonically established in `quantum-memory-at-identical-tolerance`, and accompanies `hidden-state-memory-exponents-and-undecidability`.

## Contents

- `paper.pdf`: compiled full manuscript (18 pages; pdfTeX; deterministic timestamp 2026-12-20 00:00 UTC; author metadata `DFR / Independent Research`).
- `tex/paper.tex`, `tex/author.tex`, `tex/references.bib`, `tex/paper.bbl`, `tex/paper.aux`, `tex/paper.out`: LaTeX source, bibliography, and stabilized auxiliary files (warning-free two-pass `pdflatex` build).
- `src/verify.py`: independent Python verification script (58 deterministic checks).
- `lean/`: Lean 4.36.0 + Mathlib development with pinned `lean-toolchain`, `lakefile.toml`, `lake-manifest.json`:
  - `lean/AxiomCheck.lean`
  - `lean/MemoryHierarchy.lean`
  - `lean/MemoryHierarchy/ExtremalExponent.lean`
  - `lean/MemoryHierarchy/TwoCounterScale.lean`
- `README.md`: this file.

## Reproducing

```bash
cd tex && pdflatex paper.tex && pdflatex paper.tex
python3 src/verify.py
cd lean && lake exe cache get   # optional: fetch prebuilt Mathlib
lake build                      # expected: no warnings
lake env lean AxiomCheck.lean   # expected: every declaration depends only on [propext, Classical.choice, Quot.sound]
```

Python dependencies: Python 3.10 or later (`math` is standard library). Lean toolchain: `leanprover/lean4:v4.36.0` with Mathlib `v4.36.0`.

## Track B Verification Scope

This manuscript is released under a Track B verification standard because Mathlib 4.36.0 lacks unified libraries for continuous-interval Bellman curvature profiles, irrational continued-fraction scheduling, and sequential decision channel packing.

- **Lean 4.36.0 + Mathlib (machine-checked, 0 `sorry`, standard axioms only):** Two modules in `lean/MemoryHierarchy/` prove 6 exported theorems: `hockey_stick_charged_count`, `simplex_count_le_pow`, and `binary_shared_exponent_reconciliation` (`ExtremalExponent.lean`); and `bounded_quotients_quadratic_scale`, `unbounded_quotients_subquadratic`, and `distinct_prime_powers_injective` (`TwoCounterScale.lean`).
- **Independent Python verification (`src/verify.py`):** Executes 58 deterministic checks verifying the simplex/hockey-stick bounds for $(k,s) \in \{(2,2),(3,2),(2,3),(4,2)\}$, prime-logarithm distinctness for the rational construction ($m \in \{4,6\}$), and the bounded vs. unbounded continued-fraction partial-quotient scale dichotomy.
- **Analytic scope:** The exact classicalization and curvature-profile $W(\ell)$ equivalence (canonically established in `quantum-memory-at-identical-tolerance`), constructive lower-bound menus, band-scheduling proofs, explicit scale function $P(n)$, and both resonance upper and lower bounds are proved analytically in the manuscript and underwent internal independent proof reconstruction.

## AI Use Disclosure

This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
