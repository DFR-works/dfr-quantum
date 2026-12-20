# Experimental compatibility, mixed-time matroid rank, and the cost of an unknown question

- **Author:** DFR / Independent Research
- **Verification Tier:** Track B (complete self-contained analytic proofs checked by internal independent proof reconstruction + Lean 4.36.0 matroid-rank/compatibility lemmas + 12 deterministic Python verification suites)
- **Pages:** 30

## Contents of `source-and-verification.zip`
- `tex/paper.tex` — Complete 30-page LaTeX manuscript (Sections 1–26: operational contracts, mixed-time matroid-rank necessity, Rado independent-representative integral-schedule sufficiency for the selective product-source model in §§16b–16d, infinite-horizon extension, common-law rate regions, and delayed-question quantum entropy bounds; §§12a–12d explicitly conditional on the restated interfaces of companion paper *Quantum certainty coding and noisy fault-budget laws*).
- `lean/` — Lean 4.36.0 + Mathlib project (`ExperimentalCompatibility/MatroidRank.lean`, `AxiomCheck.lean`) formalizing 7 declarations (5 theorems + 2 definitions) with zero warnings, zero `sorry`, and standard axioms only.
- `src/` — 12 deterministic Python verification suites in `src/code/` (`deadline`, `profile`, `cutoff`, `calibration`, `strata`, `questions`, `schedule`, `neutral`, `symplectic`, `seed`, `twirl`, `challenge`), their 12 archived certificates in `src/cert/`, and `src/verify.py`.

## How to Replay
```bash
python3 src/verify.py
cd lean && lake build && lake env lean AxiomCheck.lean
```

## Verification Scope
- **Lean-proved (7 declarations):** `u23Rank`, `witnessProfile`, `witness_passes_all_single_time`, `witness_fails_mixed_time`, `mixed_time_implies_single_time`, `barycentric_divergence_pos`, and `memory_gap_lower_bound`.
- **Python-verified (`src/verify.py`):** Byte-for-byte replay of all 12 suites against `src/cert/*.json`. In particular, `schedule.py` exhaustively checks 32,216 rank-vs-exhaustive profile instances (2,883 feasible, 2,078 mixed-time-only false positives passing all single-time checks, 880 ceilings, 23 integrated risk curves), and `verify.py` additionally checks the minimal `U_{2,3}, H=2` sub-universe (125 profiles, 89 single-time passes, 3 false positives).
- **Analytically proved (checked by internal independent proof reconstruction):** Rado independent-representative integral-schedule sufficiency for the selective product-source model (§§16b–16d), infinite-horizon extension, tilted-variance rate regions, and quantum delayed-question bounds.

## AI Use Disclosure
This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
