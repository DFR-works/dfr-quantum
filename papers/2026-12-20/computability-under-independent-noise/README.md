# Computability under independent noise: binary processes, hidden instructions, and entropy under corruption

- **Author:** DFR / Independent Research
- **Verification Tier:** Track B (complete self-contained analytic proofs checked by internal independent proof reconstruction + Lean 4.36.0 core algebraic/analytic lemmas + deterministic Python exact certificate replay)
- **Pages:** 21

## Contents of `source-and-verification.zip`
- `tex/paper.tex` — Complete 21-page LaTeX manuscript (Sections 1–13: hidden instruction walk, binary source and parameter schedule, adaptive predictor, stage allocation, decoding-error summability, physical-time conversion, vanishing conditional entropy rate, two-sided tail recovery, effective uniformity of the analytic continuation, and universal memoryless channel characterization).
- `lean/` — Lean 4.36.0 + Mathlib project (`IndependentNoise/DegreeAndSeparation.lean`, `IndependentNoise/PackingContraction.lean`, `AxiomCheck.lean`) formalizing 9 core inequalities with zero warnings, zero `sorry`, and standard axioms only.
- `src/` — Deterministic Python verification suite (`check.py`, `process.py`, `certificate.json`, `verify.py`) in which `src/check.py` executes 545,710 exact checks and `src/verify.py` confirms that its output reproduces, byte-for-byte, the bundled 1,645-byte summary `src/certificate.json` (36 check-category counts summing to 545,710, three stage-zero examples, and a SHA-256 digest of a toy stream).

## How to Replay
```bash
python3 src/verify.py
cd lean && lake build && lake env lean AxiomCheck.lean
```

## Verification Scope
- **Lean-proved (9 theorems):** Degree-band bounds, dyadic tail separation, BSC composition monotonicity, packing-contradiction bound, contraction-squared bound, and ball invariance/contraction.
- **Python-verified:** 545,710 exact checks executed by `src/check.py` and summarized across 36 check categories in `src/certificate.json`; `src/verify.py` confirms the summary is reproduced byte-for-byte.
- **Analytically proved (checked by internal independent proof reconstruction):** Infinite-product measure construction, stationary ergodic limits, Turing-degree 0' reductions, two-sided tail recovery, and effective real-analytic continuation.

## AI Use Disclosure
This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
