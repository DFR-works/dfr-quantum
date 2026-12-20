# Fixed-dimensional quantum capacity undecidability at input dimension 3 and output dimension 1775

- **Author:** DFR / Independent Research
- **Verification Tier:** Track B (complete self-contained analytic proofs checked by internal independent proof reconstruction + Lean 4.36.0 dimension/dilation lemmas + standalone deterministic Python compiler and certificate replay)
- **Pages:** 24

## Contents of `source-and-verification.zip`
- `tex/paper.tex` — Complete 24-page LaTeX manuscript (Sections 1–11 + Appendix A: seven-instruction cyclic-tape compression, explicit 175-node pure operator-graph compiler, 443-dimensional signed-response comparison, Theorem A distinguishing the $3\to 1775$ ordinary unassisted construction $C_3$ from the $2\to 1332$ symmetric-side-channel assisted construction $C_2$, complete nonhalting converse, small-environment rank boundary, and self-contained Gaussian/oscillator CPTP decoder).
- `lean/` — Lean 4.36.0 + Mathlib project (`CapacityUndecidability/Dimensions.lean`, `CapacityUndecidability/TwoScaleDilation.lean`, `AxiomCheck.lean`) formalizing 8 dimension-arithmetic and two-scale dilation theorems with zero warnings, zero `sorry`, and standard axioms only.
- `src/` — Standalone Python verification suite (`compiler.py`, `emit.py`, `interleavings.py`, `satellite.py`, `search.py`, `test.py`, `replay.py`, `verify.py`, and archived certificates `example.json`, `interleavings.json`, `satellite.json`, `test.json`).

## How to Replay
```bash
python3 src/replay.py
cd lean && lake build && lake env lean AxiomCheck.lean
```

## Verification Scope
- **Lean-proved (8 theorems):** Dimension arithmetic (`89+69+16+1=175`, `2*175+1=351`, `3`-input / `1775`-output channel dimension identities, predecessor reduction ratio) and two-scale dilation / Clifford minority union-bound inequalities. *Scope note:* The Lean dimension module verifies the dimension arithmetic and two-scale dilation identities; it does not formalize the physical quantum-channel realization or the MIP*=RE reduction end-to-end.
- **Python-verified (`src/replay.py`):** Byte-for-byte replay of `emit.py` -> `example.json` (136,831 bytes), `satellite.py` -> `satellite.json`, `interleavings.py` -> `interleavings.json`, `test.py` -> `test.json`, plus `search.py --interfaces`.
- **Analytically proved (checked by internal independent proof reconstruction):** MIP*=RE reduction, tracial extraction over finite memories, nonhalting converse, and Appendix A Gaussian/oscillator decoder.

## AI Use Disclosure
This work was conducted with substantial assistance from artificial intelligence systems, including Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, Grokbot and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
