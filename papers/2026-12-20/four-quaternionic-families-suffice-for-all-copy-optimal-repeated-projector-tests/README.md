# Four quaternionic families suffice for all-copy optimal repeated projector tests

Cite: DFR, *Four quaternionic families suffice for all-copy optimal repeated projector tests*, 2026.

Verification track: **Track B** (internal independent proof reconstruction, independent Python verification, and Lean 4.36.0 + Mathlib formalization of the tractable lemmas, with an explicit scope statement).

## Contents

- `paper.pdf`: compiled manuscript (deterministic timestamp 2026-12-20 00:00 UTC; author metadata `DFR / Independent Research`).
- `tex/paper.tex`: LaTeX source.
- `src/`: independent Python verification scripts (`tail.py`, `direct.py`, `tensor_check.py`, `tail_numerics.py`) plus C++/GMP finite-range certificate sources (`cert.cpp`, `cert_congruence.cpp`).
- `lean/`: Lean 4.36.0 + Mathlib development with pinned `lean-toolchain`, `lakefile.toml`, `lake-manifest.json`:
  - `lean/AxiomCheck.lean`
  - `lean/FourFam.lean`
  - `lean/FourFam/Benchmark.lean`
  - `lean/FourFam/PairCost.lean`
  - `lean/FourFam/Structures.lean`
  - `lean/FourFam/Tail.lean`
  - `lean/lakefile.toml`
  - `lean/lake-manifest.json`
  - `lean/lean-toolchain`
- `README.md`: this file.

## Reproducing

```bash
cd tex && pdflatex paper.tex && pdflatex paper.tex
# or: tectonic paper.tex
python3 src/tail.py
python3 src/direct.py
python3 src/tensor_check.py
python3 src/tail_numerics.py
cd lean && lake exe cache get   # optional: fetch prebuilt Mathlib
lake build                      # expected: no warnings in project modules
lake env lean AxiomCheck.lean   # expected: every declaration depends only on [propext, Classical.choice, Quot.sound]
```

Optional C++/GMP finite-range certificates (`2 <= n <= 279`, requires `g++` and `libgmp-dev`):
```bash
g++ -std=c++17 -O3 -fopenmp src/cert.cpp -lgmpxx -lgmp -o cert && ./cert 279
g++ -std=c++17 -O3 -fopenmp src/cert_congruence.cpp -lgmpxx -lgmp -o cert_congruence && ./cert_congruence 10000000 279
```

Python dependencies: Python 3.10 or later with NumPy/SciPy/SymPy/mpmath as imported by the scripts. Lean toolchain: `leanprover/lean4:v4.36.0` with Mathlib `v4.36.0`.

## Track B Verification Scope

This manuscript is released under a Track B verification standard because Mathlib 4.36.0 lacks Borel/Haar measure theory on the complex Grassmannian Gr(2, C^4), Schur-Weyl duality on (C^4)^{otimes n}, and Hausdorff-dimension libraries.

- **Lean 4.36.0 + Mathlib (machine-checked, 0 `sorry`, standard axioms only):** 27 declarations across 4 modules (`FourFam/Structures.lean`, `FourFam/PairCost.lean`, `FourFam/Benchmark.lean`, `FourFam/Tail.lean`) covering the Clifford/quaternionic relations of `G_1..G_4`, pair-cost inequalities, `beta_n` closed forms and discard/chain-skip algebra, mass-ratio limits, and the `n >= 280` tail bounds and counterexample arithmetic.
- **Independent Python verification:** 4 Python scripts (`tail.py`, `direct.py`, `tensor_check.py`, `tail_numerics.py`) executing 8,798+ checks (exact rational tail constants, full 4^n tensor integrations up to n=6, and direct tail-inequality checks at n=280..1201 plus n=30 control), accompanied by 2 C++/GMP integer-certificate programs (`cert.cpp`, `cert_congruence.cpp`) covering the finite range 2 <= n <= 279.
- **Analytically proved in manuscript:** Schur-Weyl duality, Wick formulas, chain decomposition, fibre-kernel factorization, measure-theoretic limits, and exponential tail inequalities are proved analytically in the manuscript and cross-checked by the Python and C++/GMP suites.

## AI Use Disclosure

This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
