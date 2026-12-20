# Quantum certainty coding and noisy fault-budget laws

- **Author:** DFR / Independent Research
- **Verification Tier:** Track B (complete self-contained analytic proofs checked by internal independent proof reconstruction + Lean 4.36.0 Kraft/fault-budget lemmas + 14 substantive deterministic Python verification suites)
- **Pages:** 53

## Contents of `source-and-verification.zip`
- `tex/paper.tex` — Complete 53-page consolidated LaTeX manuscript under one common sequential quantum channel-discrimination model: Part I (Sections I.1–I.35: ideal quantum certainty trichotomy, Kraft deadline coding with explicit bounded-shift converse, finite-memory representations, and time-memory substitution) and Part II (Sections II.1–II.25: noisy fault-budget law, universal running controller, subfamily separations, and quantitative quantum memory converses).
- `lean/` — Lean 4.36.0 + Mathlib project (`QuantumCertainty/KraftAndFaultBudget.lean`, `AxiomCheck.lean`) formalizing 3 core theorems with zero warnings, zero `sorry`, and standard axioms only.
- `src/` — 14 substantive deterministic Python verification suites (`src/code_ideal/{exact,coding,physical,stress,saddle,independent}.py` and `src/code_noisy/{ideal,split,packing,search,filters,coherent,twins,controller}.py`), their 14 archived certificates in `src/cert_ideal/` and `src/cert_noisy/`, and `src/verify.py`.

## How to Replay
```bash
python3 src/verify.py
cd lean && lake build && lake env lean AxiomCheck.lean
```

## Verification Scope
- **Lean-proved (3 theorems):** `kraft_uniform_shift`, `kraft_geometric_sum`, and `fault_budget_monotone`.
- **Python-verified (`src/verify.py`):** Byte-for-byte replay of all 14 substantive suites (6 Part I ideal-certainty suites + 8 Part II noisy-fault-budget suites) against their archived JSON certificates.
- **Analytically proved (checked by internal independent proof reconstruction):** Full adaptive quantum-channel trichotomy, positive tensor cancellation, bounded-shift Kraft converse, noisy fault-budget transfer and packing bounds, universal controller uniformity, and quantitative quantum memory converses.

## AI Use Disclosure
This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
