# Universal Chernoff retention of 1-1/N for arbitrary finite-dimensional mixed quantum states

Cite: DFR, *Universal Chernoff retention of 1-1/N for arbitrary finite-dimensional mixed quantum states*, 2026. DFR · Independent Research.

## Result

- For every pair of finite-dimensional states with finite positive Chernoff exponent, a register with N >= 2 levels retains at least (1 - 1/N) k C - O(1) of the exponent of k copies, with the loss bounded independently of k.
- The fraction 1 - 1/N is the sharp worst-case value over all pairs. It is not an equality for each individual pair.
- The proof rests on a one-shot compression inequality for a tridiagonal-exponential register that is independent of the input dimension and has no loss in the overlap parameter; the order ((N-2)!)^2 of its constant is optimal for that register.
- Limits: the two states are known to the designer, channels are collective, and the explicit constants are far too large for finite-size use.

## Contents

- manuscript.tex, author.tex: LaTeX source.
- verify.py: verification script (NumPy, SciPy, SymPy as imported).
- lean/Core.lean, lean/axioms.txt: partial Lean formalization and axiom report.
- verification.txt: recorded output of the verification scripts.
- README.md: this file.

## Build and reproduction

    tectonic manuscript.tex
    PYTHONHASHSEED=20261225 python3 verify.py

## Verification scope

verify.py checks, on finite sampled instances and in floating-point or symbolic arithmetic: the singular case of the weighted spectral grouping lemma; the steps of the passage from the one-shot estimate to retention; and the steps of the commuting obstruction. These are finite samples. They do not certify the general statements or the limits, and they do not replace the written proofs. The work has not been peer reviewed.

## Lean verification

lean/Core.lean (Lean 4.36.0 with Mathlib) is a partial formalization with no sorry and only the standard axioms propext, Classical.choice and Quot.sound (lean/axioms.txt). It covers the polynomial identity and bound used for the commuting converse, the weighted cancellation identity, the slope identity and lower bound, the factorial-weighted count, and several scaling identities. The register geometry, operator inequalities, grouping, dilation and edge constructions, the one-shot theorem and all asymptotic statements rest on the written proofs only.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.

## License

CC BY 4.0.
