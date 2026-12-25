# The universal classical structure of hidden quantum information

Cite: DFR, *The universal classical structure of hidden quantum information*, 2026. DFR · Independent Research.

## Result

- Universal rank-transfer constant at all orders equals a reciprocal-grid extrapolation constant.
- a(n)/n^3 -> 4/9; retention curve sech sqrt(8/(9 gamma)).
- Exact dimension-uniform state-local compression distortion 1 - (t + sqrt t)/2, t = m/(m+1).
- Fixed-copy entropy ambiguity ln d - ln ln d - 1 - 2 ln(k-1) + o(1).

## Contents

- manuscript.tex, author.tex: LaTeX source.
- verify/: exact and numerical checks; certified finite-order optima.
- lean/: partial Lean 4 formalization (HiddenCore.lean) and axiom report (axioms.txt).
- verification.txt: recorded output of the verification scripts.
- README.md: this file.

## Build and reproduction

    tectonic manuscript.tex
    PYTHONHASHSEED=20261225 python3 verify/verify_pass2.py
    PYTHONHASHSEED=20261225 python3 verify/pass1_scripts/verify_all.py
    PYTHONHASHSEED=20261225 python3 verify/retention_curve.py

## Verification scope

Complete written proofs, not peer reviewed. The scripts check finite instances and certified finite-order optima, not the asymptotic statements.

## Lean verification

- Source: lean/HiddenCore.lean (Lean 4.36.0 with Mathlib).
- No sorry, no admit, no added axiom. #print axioms reports only propext, Classical.choice and Quot.sound; see lean/axioms.txt.
- Partial formalization. Lean checks: the Schur-complement inequality A^2/a + C^2/b <= 1 from positivity of the associated quadratic form; the optimization A <= (t + sqrt t)/2 and its attainment; the moment identities of the two-valued variable; the comparison with the affine constant and the large-rank limit 3/4 of m times the distortion, t = m/(m+1); the Lagrange extrapolation upper bound behind the reciprocal-grid constant; the elementary minimizations giving the low-order values 2 and 8.
- Not formalized: the twirling and dimension-uniformity arguments, the positive-kernel construction, the instrument obstruction, the cubic rank law and the entropy ambiguity law. The theorems of the paper are not machine verified as a whole; they rest on the written proofs.
- To check: lake env lean lean/HiddenCore.lean in a project with Mathlib for Lean 4.36.0.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.

## License

CC BY 4.0.
