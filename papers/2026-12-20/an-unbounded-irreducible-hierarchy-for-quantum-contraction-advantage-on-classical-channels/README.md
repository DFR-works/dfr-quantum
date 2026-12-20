# An unbounded irreducible hierarchy for quantum contraction advantage on classical channels

Suggested citation: DFR, *An unbounded irreducible hierarchy for quantum contraction advantage on classical channels*, 2026.

## Contents

- `paper.pdf` — Compiled PDF (pdfTeX, deterministic timestamp 2026-12-20 00:00 UTC).
- `tex/paper.tex` — LaTeX manuscript source.
- `src/hierarchy_check.py` — Deterministic Python verification script (346,360 checks): symbolic block and score identities, exact rational gap certificate (n = 4..200, every split), numerical witness reconstruction (n = 4..22, every split, doubled family, state positivity), exact centre certificates for every proper restriction (n = 4..9), and seeded random restriction tests.
- `lean/` — Lean 4.36.0 + Mathlib formalization (`ContractHier`, 8 modules, 14 audited principal declarations in `AxiomCheck.lean`, 0 sorry, 0 compiler warnings, standard axioms `[propext, Classical.choice, Quot.sound]` only):
  - `ContractHier/CentreBound.lean`
  - `ContractHier/BlockAlgebra.lean`
  - `ContractHier/GapCertificate.lean`
  - `ContractHier/Channel.lean`
  - `ContractHier/SubsetQuery.lean`
  - `ContractHier/TraceNorm.lean`
  - `ContractHier/Helmert.lean`
  - `ContractHier/SimplexWitness.lean`
  - `ContractHier.lean`
  - `AxiomCheck.lean`
- `SHA256SUMS.txt` — SHA-256 digests of all archived files.

## Verification Scope

- **Formalized in Lean 4.36.0 + Mathlib:** Lemma 1 and Corollary 2 (centre inequality in arbitrary real normed spaces and real matrix trace-norm spaces), Proposition 3 and Theorem 4 (every proper restriction of $Q_n$ has $\eta = \delta$), Lemma 5 (two-dimensional real symmetric block trace-norm identity), Theorem 6 (explicit Helmert regular-simplex witness, strict gap $> 1/(64n^4)$, and traceless both-marginal lift in real symmetric trace-norm spaces), and Corollary 7 (no bounded-size restriction witness for any $k$).
- **Analytic bridges (proved in the paper, not formalized in Lean):** Identifying real symmetric zero-sum matrix families $X_i$ with physical complex-Hermitian cq-state pairs $I/(|\mathcal X|d) \pm h \sum_i |i\rangle\langle i| \otimes X_i$ (and noting that complex and real symmetric trace norms agree on real symmetric matrices).

## Reproducing

```bash
pdflatex tex/paper.tex && pdflatex tex/paper.tex
python3 src/hierarchy_check.py
cd lean && lake build && lake env lean AxiomCheck.lean
```

## AI Use Disclosure

This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
