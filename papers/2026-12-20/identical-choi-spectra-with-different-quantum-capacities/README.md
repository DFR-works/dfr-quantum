# Identical Choi spectra with different quantum capacities

This package contains the paper, its authoritative LaTeX source, an exact verification script, a floating-point verification script, and a Lean 4.36.0 + Mathlib formalization (`IsoChoi`, 22 audited declarations).

Suggested citation: DFR, *Identical Choi spectra with different quantum capacities*, 2026.

## Contents

- `paper.pdf` — Compiled PDF (pdfTeX, deterministic timestamp 2026-12-20 00:00 UTC).
- `tex/paper.tex` — Authoritative LaTeX manuscript source.
- `src/verify.py` — Exact symbolic and rational checks with SymPy (17,866 checks).
- `src/numerics.py` — Seeded floating-point checks with NumPy (seed 20261217; 2,383 checks).
- `lean/` — Lean 4.36.0 + Mathlib development (`IsoChoi.lean` importing 7 core modules: `Choi`, `Entropy`, `QuantumInfo`, `CyclicChannel`, `FlatC3`, `FlatBlock`, `ExactPair`; plus 4 supporting modules: `Certificates`, `Concavity`, `Cyclic`, `Kraus`), `AxiomCheck.lean` (22 audited declarations), and pinned `lean-toolchain`, `lakefile.toml`, `lake-manifest.json`.
- `SHA256SUMS.txt` — SHA-256 digests of all archived files.

## Verification Scope

- **Formalized in Lean 4.36.0 + Mathlib (22 declarations in `AxiomCheck.lean`):** Lemma 1 (Choi characteristic polynomial for orthogonal Kraus operators), Lemma 2 (strict entropy monotonicity on fixed-purity triples), Theorem 1 (CPTP, unitality, dephasing spectrum, cyclic sign law, reflection anti-degradability at equal weights, and $Q(N_w) > 0 \iff w_0, w_1, w_2$ distinct), Theorem 2 (scalar $d=2$ partial-transpose sign inequality `thm_flat_d2_ppt`, $d=3$ witness $Q(\Phi_3) \ge c_3$, and $d \ge 4$ block witness $Q(\Phi_d) \ge \log_2 \lfloor\sqrt d\rfloor$), and Theorem 3 (CPTP, unitality, identical Choi characteristic polynomial of $N$ and $M$, rank-1 measure-and-prepare form of $M$, cloner identification $N \circ \iota = F$, factorization $N = F \circ T$, unconditional lower bound $Q(N) \ge I_c(\tfrac12 P, N) = \log_2 3 - 1$, and conditional equality `thm_exact_Q_N`). Zero `sorry`, zero warnings, standard axioms `[propext, Classical.choice, Quot.sound]` only.
- **Explicit analytic / cited bridges outside Lean:**
  1. `thm_exact_Q_N` takes the upper bound $Q(N) \le \log_2 3 - 1$ as a hypothesis, established in the paper via the Lean-verified factorization $N = F \circ T$, data processing, and the cited $1 \to 2$ universal qubit cloner capacity $Q(F) = \log_2 3 - 1$ (Brádler–Dutil–Hayden–Muhammad 2010, Eq. (10)).
  2. In Theorem 2 ($d=2$), Lean proves the scalar partial-transpose sign inequality $1/2 - p_i \ge 0$ (`thm_flat_d2_ppt`); the bridge to every unital qubit channel with the dephasing spectrum being entanglement breaking uses the King–Ruskai Bell-diagonal normal form, Peres–Horodecki $2 \times 2$ PPT separability, and Horodecki–Shor–Ruskai.

## Reproducing

```bash
pdflatex tex/paper.tex && pdflatex tex/paper.tex
python3 src/verify.py       # expected last line: verify.py: 17866/17866 checks passed
python3 src/numerics.py     # expected last line: numerics.py: 2383/2383 checks passed
cd lean && lake build && lake env lean AxiomCheck.lean
```

## AI Use Disclosure

This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
