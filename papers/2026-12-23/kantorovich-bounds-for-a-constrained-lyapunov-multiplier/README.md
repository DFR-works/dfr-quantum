# Kantorovich-type bounds for the multiplier of a constrained Lyapunov problem

Suggested citation: DFR, *Kantorovich-type bounds for the multiplier of a constrained Lyapunov problem*, 2026.

DFR · Independent Research

For the least tr(XPX) positive operator with a lower bound on a finite-dimensional subspace, the multiplier PX+XP is bounded by the condition number of P. The package proves sharp bounds for the multiplier and its orthogonal complement, a sharp norm bound when one column of PX+XP vanishes, and rank guarantees up to condition number 2900.

## Build and reproduce

Build: `tectonic manuscript.tex` (the PDF in this package was built with `SOURCE_DATE_EPOCH=1797984000`).

Reproduce: `python3 verify.py` (Python 3 with sympy and numpy). The expected output is in `verification.txt`.

## Verification scope

Analytical proofs; no proof assistant was used.

- Exact: the three Sturm certificates and the kernel identity.
- Numerical: the three equality examples.
- Not covered by the script: the operator-theoretic arguments and any novelty question.

SHA256SUMS.txt lists the package digests.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
