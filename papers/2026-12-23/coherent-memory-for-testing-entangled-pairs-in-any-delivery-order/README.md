# Coherent memory for testing entangled pairs in any delivery order

DFR · Independent Research

Suggested citation: DFR, *Coherent memory for testing entangled pairs in any delivery order*, 2026.

## Results

The two halves of n independent bipartite quantum pairs arrive one at a time in an arbitrary known order; w is the largest number of pairs that are simultaneously unfinished.

- Isotropic evidence of local dimension d against the maximally mixed state: exact Bayes optimality needs coherent memory dimension exactly d^w, apart from likelihood ties (an explicit tie example shows the exception is real).
- Faithful Bell-diagonal evidence without label-shift symmetry, d = 2^m: every protocol of memory dimension D has risk at least c1 (d^w/D)^c2 times the unrestricted risk, with constants independent of n, the order and D.
- Qubit Bell-diagonal pairs: either no coherent memory is ever needed, or Theta(2^w) is needed for any fixed relative accuracy.
- Upper bound by ignoring pairs; a product law for independent block encoders; exact finite certificates.
- Not determined: the sharp exponent, asymptotic optimality of time sharing, and adaptive converses across many cuts. No claim is made for d not a power of two.

## Contents

- lean/: partial Lean 4 formalization (DeliveryOrderCore.lean) and axiom report (axioms.txt).
- `coherent-memory-for-testing-entangled-pairs-in-any-delivery-order.pdf`: the paper, with all proofs.
- `coherent-memory-for-testing-entangled-pairs-in-any-delivery-order-source.zip`: LaTeX source, bibliography, PDF, verification scripts, recorded output and certificate files.

## Build

    tectonic coherent-memory-for-testing-entangled-pairs-in-any-delivery-order.tex

## Reproduce

Python 3 with NumPy (no other dependency). Run from the unpacked source archive.

    sha256sum -c SHA256SUMS
    PYTHONHASHSEED=20261223 python3 verify.py
    python3 code/verify_exact.py
    python3 code/verify_cleanroom.py
    python3 code/verify_numeric.py
    python3 code/verify_certificate.py
    python3 code/verify_adversarial.py    # under a minute

Each script exits nonzero on a failed check. The scripts under `code/` rewrite the files in `certificates/`; floating-point digits may differ between machines.

## Verification Scope

- **Proved analytically:** all theorems, lemmas, propositions and corollaries, by the written proofs, checked by internal independent proof reconstruction. This is not external peer review.
- **Formal proof:** partial, in Lean. Only the steps listed under Lean verification are formalized in Lean; the paper as a whole is not.
- **Exact computation:** `verify.py` part A (17085/17085), `code/verify_exact.py` (28025) and `code/verify_cleanroom.py` (20) use integers, fractions and modular arithmetic on finite instances, including the certificate table.
- **Numerical corroboration (not proof):** `verify.py` part B (473/473), `code/verify_numeric.py` (821), `code/verify_certificate.py` (8) and `code/verify_adversarial.py` (52, search that can only falsify).
- **Negative controls:** a spread bound with exponent 1 is violated, and the single-bit strategy that is optimal for a shift-invariant law fails for a non-invariant law.
- **Not covered by any script:** the asymptotic steps (Berry-Esseen constants and uniformity in n, the order and D).
- Novelty rests on a limited literature search; no priority claim is made.

SHA256SUMS lists the package digests.

## Lean verification

Partial. The file lean/DeliveryOrderCore.lean (Lean 4.36.0, Mathlib v4.36.0; 7 theorems, no sorry or admit, only the axioms propext, Classical.choice and Quot.sound; report in lean/axioms.txt) checks selected finite, algebraic and combinatorial steps.

Checked:

- the Hamming-sphere difference lemma, for every nontrivial abelian label group
- the step of the exact memory theorem from orthogonality across the threshold to tr(rho_jW_g)=0 for all g != 0, hence rho_j prop. to I
- the resulting bound: a nonzero Kraus operator with that orthogonality needs memory dimension at least d^w, for any operator basis with the Weyl normalisation
- the likelihood threshold equivalence and the choice of side information

Not formalized: the protocol model, the relaxation to one cut, the perfect-discrimination step that yields the orthogonality, sufficiency, the power-law theorem, the product law for block encoders and all other results. These rest on the written proofs; the paper as a whole is not machine verified.

To check: lake env lean lean/DeliveryOrderCore.lean in a project with Mathlib v4.36.0.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
