# Hidden-state memory exponents, undecidability, and non-binary quantum separation in sequential decisions

Cite: DFR, *Hidden-state memory exponents, undecidability, and non-binary quantum separation in sequential decisions*, 2026.

Verification track: **Track B** (internal independent proof reconstruction, independent Python verification, and Lean 4.36.0 + Mathlib formalization of tractable core lemmas, with an explicit scope statement).

Companion series: Accompanies `quantum-memory-at-identical-tolerance` (canonical source for exact classicalization and finite curvature-profile $W(\ell)$ machinery) and `memory-growth-hierarchies-and-arithmetic-classification`.

## Contents

- `paper.pdf`: compiled full manuscript (21 pages; pdfTeX; deterministic timestamp 2026-12-20 00:00 UTC; author metadata `DFR / Independent Research`).
- `tex/paper.tex`, `tex/author.tex`, `tex/references.bib`, `tex/paper.bbl`, `tex/paper.aux`, `tex/paper.out`: LaTeX source, bibliography, and stabilized auxiliary files (warning-free two-pass `pdflatex` build).
- `src/verify.py`: independent Python verification script (82 deterministic checks).
- `lean/`: Lean 4.36.0 + Mathlib development with pinned `lean-toolchain`, `lakefile.toml`, `lake-manifest.json`:
  - `lean/AxiomCheck.lean`
  - `lean/HiddenStateMemory.lean`
  - `lean/HiddenStateMemory/StochasticEmbedding.lean`
  - `lean/HiddenStateMemory/WordTestParity.lean`
- `README.md`: this file.

## Reproducing

```bash
cd tex && pdflatex paper.tex && pdflatex paper.tex
python3 src/verify.py
cd lean && lake exe cache get   # optional: fetch prebuilt Mathlib
lake build                      # expected: no warnings
lake env lean AxiomCheck.lean   # expected: every declaration depends only on [propext, Classical.choice, Quot.sound]
```

Python dependencies: Python 3.10 or later (standard library only: `math` and `fractions`). Lean toolchain: `leanprover/lean4:v4.36.0` with Mathlib `v4.36.0`.

## Track B Verification Scope

This manuscript is released under a Track B verification standard because Mathlib 4.36.0 lacks unified libraries for hidden-Markov sequential decision Bellman bounds, DPRM Diophantine undecidability reductions, and Frankl–Rödl polynomial-method coloring bounds.

- **Lean 4.36.0 + Mathlib (machine-checked, 0 `sorry`, standard axioms only):** Two modules in `lean/HiddenStateMemory/` prove 5 exported theorems: `stochastic_embedding_word_prod` (`StochasticEmbedding.lean`); and `wordScore_odd`, `wordScore_ne_zero`, `wordScore_pos_iff`, and `frontier_weight_conservation` (`WordTestParity.lean`).
- **Independent Python verification (`src/verify.py`):** Executes 82 deterministic checks. The doubly stochastic embedding $T_i$ and the word identity $\mu T_w r = F(w)/(U V_0 K^{|w|})$ across all 63 binary words of length at most 5 are checked by exact rational arithmetic (`fractions.Fraction`), with exact equality and no floating-point tolerance. The frontier weight conservation and $A_N = \Theta(N^\rho)$ growth comparisons for prices $(2,3)$ ($\rho \approx 0.78788$) are evaluated in floating point at three finite values $N \in \{500, 2000, 8000\}$; these three checks are finite numerical illustrations of the analytical asymptotic growth theorem, not a proof of it. The polynomial-method coloring bound is checked by exact integer counts for $p \in \{3,5,7\}$.
- **Analytic scope:** The exact simulation and finite-suffix width equivalences (with exact classicalization and curvature-profile $W(\ell)$ machinery canonically established in `quantum-memory-at-identical-tolerance`), non-integer volume-law realizations, DPRM undecidability reduction (including certificate-field memory accounting and the no-solution branch), and stationary sequential realization of the Buhrman–Cleve–Wigderson (1998) / Frankl–Rödl (1987) separation are proved analytically in Sections 1–13 and underwent internal independent proof reconstruction.

## AI Use Disclosure

This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
