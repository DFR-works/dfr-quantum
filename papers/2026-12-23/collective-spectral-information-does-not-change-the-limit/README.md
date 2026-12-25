# Collective spectral information does not change the limit

DFR, Independent Research.

Suggested citation: DFR, *Collective spectral information does not change the limit*, 2026.

## Result

For ensembles of d-dimensional states with exactly equal averaged k-copy states, the largest difference of average von Neumann entropy has the same limit Psi(R), as d/k^2 -> R in (0, infinity), as its additive (one-eigenvalue moment matching) relaxation. No rate, closed formula for Psi, or sample-complexity consequence is claimed.

## Build

    tectonic manuscript.tex

## Reproduce

Python 3 with numpy, scipy and mpmath (verify.py needs only the standard library).

    export PYTHONHASHSEED=20261223
    python3 verify.py
    python3 verify_exact.py
    python3 certify_lower_bound.py
    python3 verify_cleanroom.py
    python3 numeric_lift.py      # about ten minutes

Recorded outputs are in verification.txt. SHA256SUMS lists the package digests.

## Verification Scope

**Analytic proofs.** All asymptotic statements (the main theorem, the limit theorem, the lemmas and the finite-realisation proposition) rest on the written proofs. The three numerical lower bounds for Psi are computer-certified. The proofs underwent internal independent proof reconstruction. This is not external peer review. Selected steps are formalised in Lean (see Lean verification); the paper as a whole is not.

**Exact computer checks.** verify.py, written separately from the other scripts, checks in exact rational arithmetic (apart from one floating-point comparison of the size-biased entropy formula): the folding identities of the degree-amplification lemma; instances of its coefficient bound; the damping polynomial and its inequalities at rational points; the exact lifting by full enumeration for small d and k, including wrong-weight controls; and the three lower bounds. verify_exact.py checks further exact identities and seven complete lifted instances, and certify_lower_bound.py certifies the lower bounds by interval arithmetic.

**Numerical corroboration only.** verify_cleanroom.py evaluates entropies and the amplification and damping inequalities in high-precision floating point. numeric_lift.py uses a floating-point linear program and Monte Carlo sampling. Neither is a certificate.

**Not checked by computer.** The limits k -> infinity, the moment estimates in the proof of the main theorem, and the statements for general k and d are not verified by any script; finite instances cannot establish them.

## Lean verification

Partial. The file lean/CollectiveSpectralCore.lean (Lean 4.36.0, Mathlib v4.36.0; 24 theorems, no sorry or admit, only the axioms propext, Classical.choice and Quot.sound; report in lean/axioms.txt) checks selected finite, algebraic and combinatorial steps.

Checked:

- parts (a) and (b) of the damping lemma: 0 <= Q_j <= 1 and tQ_j(t) <= (1-t)^{j-1}/(4(j+1)^2) on [0,1]
- the polynomial identity S^kp_lambda(X/S)=S^{k-|lambda|}prod_rp_{lambda_r}(X) used in the exact lifting theorem
- the size-biased algebra behind the size-biased formula
- for the degree-amplification lemma, the coefficient identity, the sign and size of the first bracket, and the tail bound on sum_{l>k}l^{-5}

Not formalized: part (c) of the damping lemma, the Chebyshev expansion lemma, the Fourier folding identity and the remaining estimates of the amplification lemma, the existence of the additive limit, the probabilistic lifting theorem, the main theorem and the certified values. These rest on the written proofs; the paper as a whole is not machine verified.

To check: lake env lean lean/CollectiveSpectralCore.lean in a project with Mathlib v4.36.0.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
