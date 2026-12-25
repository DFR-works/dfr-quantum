# Coherent memory for exact Bayes decisions when the deadline is unknown

DFR · Independent Research

Suggested citation: DFR, *Coherent memory for exact Bayes decisions when the deadline is unknown*, 2026.

## Results

- One pure against one faithful i.i.d. hypothesis (under the stated prior condition): a known deadline N needs X_floor(N/2) coherent dimensions; an unknown deadline needs X_k after k copies.
- Known horizon N: an upper bound for every admissible prior, attained for sufficiently small prior on the mixed hypothesis (threshold depending on N); N - sqrt(2N) + O(1) in the two-eigenvalue independent case.
- A qutrit experiment needs no coherent memory for any known deadline and one qubit for an unknown deadline; its K-fold product (loss: number of wrong bits) needs none and exactly K qubits.
- Whether one fixed experiment can have bounded known-deadline memory and unbounded unknown-deadline memory is open.

## Contents

- lean/: partial Lean 4 formalization (DeadlineUnknownCore.lean) and axiom report (axioms.txt).
- `coherent-memory-when-the-deadline-is-unknown.pdf`: the paper, with all proofs.
- `coherent-memory-when-the-deadline-is-unknown-source.zip`: LaTeX source, bibliography, PDF, verification scripts, recorded output.

## Build

    tectonic coherent-memory-when-the-deadline-is-unknown.tex

## Reproduce

Python 3 with NumPy, SymPy and mpmath.

    python3 verify.py
    python3 verify_exact.py
    python3 verify_cleanroom.py
    python3 verify_adversarial.py

## Verification Scope

- **Proved analytically:** all lemmas, propositions, theorems and corollaries, by the written proofs, checked by internal independent proof reconstruction. This is not external peer review.
- **Formal proof:** partial, in Lean. Only the steps listed under Lean verification are formalized in Lean; the paper as a whole is not.
- **Exact computation:** `verify.py` (275 of 275 exact checks) and `verify_exact.py` (185 of 185) certify finite constants and finite instances.
- **Numerical corroboration:** floating-point checks in `verify.py` (100 of 100), `verify_cleanroom.py` (138 of 138) and `verify_adversarial.py` (283 of 283). They are not proofs.
- **Not covered by any script:** the analytic arguments for general n, K and d.
- The classical-memory min-max excess is numerical: `verify.py` gives 5.07e-4; the coarser search in `verify_cleanroom.py` reports 5.08e-4.
- Novelty rests on a limited literature search; no priority claim is made.

SHA256SUMS lists the package digests.

## Lean verification

Partial. The file lean/DeadlineUnknownCore.lean (Lean 4.36.0, Mathlib v4.36.0; 8 theorems, no sorry or admit, only the axioms propext, Classical.choice and Quot.sound; report in lean/axioms.txt) checks selected finite, algebraic and combinatorial steps.

Checked:

- a Cauchy matrix with distinct positive nodes has full rank, so the coefficient matrix 1/(pi_1 x y+lambda_n), also after invertible diagonal rescaling, has rank min(X_k,X_{n-k})
- the count X_k=k+1 for two distinct positive eigenvalues, and max over k of min (X_k,X_{N-k})=X_{floor(N/2)} for monotone X
- for the qutrit witness, the eigenvectors of Gamma_1, their overlaps, and the strict positivity of the deadline-2 excess of the measurement {phi_+,phi_-,e} (its decimal value is not re-derived)

Not formalized: the protocol model, the record, pure-test and nesting lemmas, the memory formula, the reduction of the i.i.d. theorem to the coefficient matrix, the reduction of classical-memory protocols to {phi_+,phi_-,e}, the amplification theorem and all other results. These rest on the written proofs; the paper as a whole is not machine verified.

To check: lake env lean lean/DeadlineUnknownCore.lean in a project with Mathlib v4.36.0.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
