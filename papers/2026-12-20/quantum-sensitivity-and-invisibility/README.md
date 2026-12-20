# Sharp contact orders for quantum state extensions and directional sensitivity

Cite: DFR, *Sharp contact orders for quantum state extensions and directional sensitivity*, 2026.

Verification track: **Track B** (internal independent proof reconstruction, exact rational + arbitrary-precision + numerical Python verification, and Lean 4.36.0 + Mathlib formalization of tractable core lemmas, with an explicit scope statement).

## Contents

- `paper.pdf`: compiled full manuscript (26 pages; pdfTeX; deterministic timestamp 2026-12-20 00:00 UTC; author metadata `DFR / Independent Research`).
- `tex/paper.tex`, `tex/author.tex`, `tex/references.bib`, `tex/paper.bbl`, `tex/paper.aux`, `tex/paper.out`: LaTeX source, bibliography, and stabilized auxiliary files (warning-free two-pass `pdflatex` build).
- `src/verify.py`: independent Python verification script (45 deterministic checks: 19 exact rational/combinatorial, 22 360-digit Decimal, 4 floating-point numerical).
- `lean/`: Lean 4.36.0 + Mathlib development with pinned `lean-toolchain`, `lakefile.toml`, `lake-manifest.json`:
  - `lean/AxiomCheck.lean`
  - `lean/QuantumSensitivity.lean`
  - `lean/QuantumSensitivity/DimensionCeiling.lean`
  - `lean/QuantumSensitivity/RankSplitCeiling.lean`
  - `lean/QuantumSensitivity/SuffixPenalty.lean`
- `README.md`: this file.

## Reproducing

```bash
cd tex && pdflatex paper.tex && pdflatex paper.tex
python3 src/verify.py
cd lean && lake exe cache get   # optional: fetch prebuilt Mathlib
lake build                      # expected: no warnings
lake env lean AxiomCheck.lean   # expected: every declaration depends only on [propext, Classical.choice, Quot.sound]
```

Python dependencies: Python 3.10 or later with NumPy (`math`, `fractions`, and `decimal` are standard library). Lean toolchain: `leanprover/lean4:v4.36.0` with Mathlib `v4.36.0`.

## Track B Verification Scope

This manuscript is released under a Track B verification standard because Mathlib 4.36.0 lacks unified libraries for semidefinite facial reduction, real-algebraic Puiseux expansions, and Stinespring-dilation Choi positivity bounds.

- **Lean 4.36.0 + Mathlib (machine-checked, 0 `sorry`, standard axioms only):** Three modules in `lean/QuantumSensitivity/` prove 15 exported theorems: `three_dvd_four_pow_sub_one`, `slow_cross_penalty_sum`, `alphaMax_1_1`, `alphaMax_2_1`, `alphaMax_1_2`, `alphaMax_3_1`, `alphaMax_2_2`, `separation_2_1`, and `alphaMax_le_total_ceiling` (`RankSplitCeiling.lean`); `sum_two_pow_eq_suffix_counts` and `suffix_constrained_fast_weight_le` (`SuffixPenalty.lean`); and `total_dimension_exponent_bound`, `squaringOrder_eq_pow`, `fidelity_contact_order`, and `aligned_hierarchy_orders` (`DimensionCeiling.lean`).
- **Independent Python verification (`src/verify.py`, 45 checks strictly partitioned by certification level):**
  - *Exact rational and combinatorial certification (19 checks, zero floating point):* verifies all Theorem 4B exact ceiling values and exhaustive suffix-penalty bounds for $M \in \{1,2,3,4\}$; constructs the $24 \times 24$ Choi matrix $C$ of the Order-118 $(m=2,\ell=1)$ channel exactly over $\mathbb{Q}[i]$ using `fractions.Fraction`, certifying exact Hermitian symmetry, exact trace preservation $\operatorname{Tr}_{\mathrm{out}}(C) = I_8$, exact nullity of coordinate $(0,2)$, exact complex rank $23$ via exact Gaussian elimination over $\mathbb{Q}$ on the $48 \times 48$ real block matrix (real rank $46$), and exact positive definiteness on the $23$-dimensional complement via exact rational $LDL^*$ pivots (all 23 pivots strictly positive rationals).
  - *High-precision arbitrary-precision Decimal corroboration (22 checks):* 360-digit `Decimal` verification of the Order-118 pure witness arc ($d_1 \sim c\,t^{59}$, squared fidelity loss $\sim t^{118}$).
  - *Floating-point numerical corroboration (4 checks):* double-precision eigenvalue checks (`np.linalg.eigvalsh`, threshold $10^{-12}$) on the Order-118 Choi matrix and root-equation checks for the Theorem 3 extremizers at $d \in \{2,3\}$.
- **Analytic scope:** The metric fidelity identity, finite-slope facial reduction, complex-space flag transition to suffix constraints, general attainment constructions, reciprocal experiments, and power-cone marginal lifts are proved analytically in Sections 1–10 and underwent internal independent proof reconstruction.

## AI Use Disclosure

This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
