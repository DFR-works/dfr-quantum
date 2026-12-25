# Classical and quantum memory for decisions posed after storage

DFR, Independent Research.

Suggested citation: DFR, *Classical and quantum memory for decisions posed after storage*, 2026.

## Result

An i.i.d. quantum source with a known ensemble is stored in R classical bits and Q qubits per system before one of finitely many decision problems is revealed. The paper gives an exact regularized rate region, the single-letter classical boundary R_c(D), and the converse R >= R_c(D + Gamma*sqrt(Q)), so a sublinear quantum register cannot help to meet targets that no joint measurement meets. For zero excess risk with unique projective optima it gives entanglement bounds, an exact region for decision-aligned sources, a criterion for strict quantum savings over keeping the source, and a non-constructive proof that the natural one-letter formula is not optimal. For two complementary qubit decisions the one-letter quantum cost is 1 - D/D*; whether it survives regularization is open.

## Build

    tectonic manuscript.tex

## Reproduce

Python 3 with numpy, sympy and mpmath.

    export PYTHONHASHSEED=20261223
    python3 verify.py

The output of one run is in verification.txt.

## Verification scope

Exact group (rational, cyclotomic, symbolic or interval arithmetic): the 2-design reconstruction identity in dimensions 2 and 3, algebraic identities of the one-letter cost proof (the series comparison up to a finite order), the chain-rule counterexample, and finite instances of the realization lemma and the examples. Numerical group (floating point, random finite instances): corroboration only, including the tests of the open inequality. Negative controls check that false variants are rejected. The script does not prove the general theorems and does not check any asymptotic statement, Winter's compression theorem, the information-disturbance tradeoff or Hastings' counterexample. Lean covers only the steps listed under Lean verification. There is no external peer review.

## Files

lean/DecisionsAfterStorageCore.lean and lean/axioms.txt (partial Lean 4 formalization and axiom report), plus:

manuscript.tex, author.tex, the PDF, verify.py and verification.txt. SHA256SUMS.txt lists the package digests.

## Lean verification

Partial. The file lean/DecisionsAfterStorageCore.lean (Lean 4.36.0, Mathlib v4.36.0; 10 theorems, no sorry or admit, only the axioms propext, Classical.choice and Quot.sound; report in lean/axioms.txt) checks selected finite, algebraic and combinatorial steps.

Checked:

- the 2-design reconstruction identity of the frame lemma, for every dimension of the second system, the POVM property, and the relation (D_w-d)(D_w+1)=0
- for the exact one-letter quantum cost: the trace and determinant of EZ, the concavity step (v_Z+v_X)/2 <= sqrt{1-r^2/2}, the coefficient-ratio identity, the single sign change and the inequality sum_k delta_k u^k >= 0 in abstract form, the values b_1>c_1 and b_2<c_2, and the final affine identity

Not formalized: the trace-norm inequality of the frame lemma, the reduction to Kraus effects and the formula for v_Z, the two power-series expansions and their identification with b_k and c_k, attainment, the rate-region theorems and all other results. These rest on the written proofs; the paper as a whole is not machine verified.

To check: lake env lean lean/DecisionsAfterStorageCore.lean in a project with Mathlib v4.36.0.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
