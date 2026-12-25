# Quantum hypothesis testing across memory resets with a finite classical record

Suggested citation: DFR, *Quantum hypothesis testing across memory resets with a finite classical record*, 2026.

DFR · Independent Research

Many copies of one of two known states are measured in blocks, quantum memory is erased between blocks, and each block leaves a record with at most K values. The worst-case fraction of the quantum Chernoff exponent that survives is max over q >= 1 of 2qS/((1+q)(1+qS)), with S = 1 + (q-1) + ... + (q-1)^(K-2). For commuting states the corresponding value is 1 - 1/K.

## Build and reproduce

Build: `tectonic manuscript.tex` (the PDF in this package was built with `SOURCE_DATE_EPOCH=1797984000`).

Reproduce: `python3 verify.py` (Python 3 with mpmath). The expected output is in `verification.txt`.

## Verification scope

Track B: analytical proofs with independent computational checks. Lean covers only the steps listed under Lean verification.

- Proved analytically in the manuscript: the one-shot measurement lemma, the lower and upper bounds, the large-K limit, the commuting case and the outcome-exponent region.
- Checked exactly on finite grids (rational arithmetic): the covering chain identities and inequality, and the inequality used for commuting states.
- Checked in high-precision floating arithmetic on finite instances: the measurement lemma on random inputs, the Schur-Weyl block bound and resulting measurement for explicit qubit states, tilted-law identities, and the constants.
- Checked by random search only: sampled outcome families satisfying the covering condition do not exceed the stated value.
- Not covered by the script: the compactness, limiting and many-block arguments, the outcome-exponent region theorem, or any novelty question.

The statement is a worst case over pairs of faithful states with a bounded record size. It makes no claim about surviving coherent memory, rank-deficient states, finite-size constants or efficient circuits.

SHA256SUMS.txt lists the package digests.

## Lean verification

Partial. The file lean/MemoryResetsCore.lean (Lean 4.36.0, Mathlib v4.36.0; 18 theorems, no sorry or admit, only the axioms propext, Classical.choice and Quot.sound; report in lean/axioms.txt) checks selected finite, algebraic and combinatorial steps.

Checked:

- the chain lemma of the lower bound in full: the recurrence, the monotonicity of a_h and b_h, a_{K-1} <= 1, b_{K-1}=0, the weighted identity ua_h+(1-u)b_h=f_K(q), the covering argument and the inequality for all r in [1/2,1] and X,Y >= 0
- f_K(q) <= 2/(1+q), V_2=1/2, and that a root q >= 1 of q^3-q-2=0 maximises f_3

Not formalized: the ordered-budget measurement lemma, the sector decomposition, the lower and upper bounds on the error exponent, the identification Gamma_K=V_K, the large-K constant and the commuting-pair value. These rest on the written proofs; the paper as a whole is not machine verified.

To check: lake env lean lean/MemoryResetsCore.lean in a project with Mathlib v4.36.0.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
