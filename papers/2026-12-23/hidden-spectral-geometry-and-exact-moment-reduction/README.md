# Hidden spectral geometry and exact moment reduction

Suggested citation: DFR, *Hidden spectral geometry and exact moment reduction*, 2026.

Build: `tectonic manuscript.tex` (or pdflatex, bibtex, pdflatex, pdflatex).

Reproduce: `python3 verify.py > out.txt && diff out.txt verification.txt` (Python 3, standard library only). The script exits with status 1 on any failed check, or on a SHA256SUMS mismatch when that file is present.

## What the script checks

Exact rational or quadratic-surd arithmetic: the flat-spectrum identities and weights (instances); the residuals used for the four-dimensional strict extension; the fourth-power theorem for every dimension 3 to 23 and for dimensions 24, 25, 30, 50, 100 and 1000, with the matching laws; the sign certificate and series expansion for dimensions 24 and above; the four-state witness at the level of the three-copy diagonal tensor; the power-sum interpolants and five-point witness; instances of the entropy splitting construction and the Fourier identities; the Schur-to-count matrices for small numbers of copies.

Floating point, corroboration only: entropy grouping and remainder bounds, Chebyshev-node moment laws, qubit polygon moments.

Not checked by the script: the general proofs, the limits and asymptotic orders, the noninteger power theorem, the rank and norm bounds, and the robust duality. Lean covers only the steps listed under Lean verification. The internal independent proof reconstruction is not external peer review.

## Lean verification

Partial. The file lean/HiddenSpectralCore.lean (Lean 4.36.0, Mathlib v4.36.0; 13 theorems, no sorry or admit, only the axioms propext, Classical.choice and Quot.sound; report in lean/axioms.txt) checks selected finite, algebraic and combinatorial steps.

Checked:

- the dimension-four witness: equal first three power sums and equal permutation averages of all degree-three monomials, with fourth power sums differing by exactly 121/2744
- polynomial identities of the theorem on the fourth power sum at three copies: the factorisation of h(x)-h(1), R(u_j)=h(1/j), the formula for R(v(z)) and its derivative
- the two-entry reduction, the identities at a two-value critical point, and the factorisation of L(v(z)) used for d >= 24

Not formalized: the reduction of k-copy averages to V_k, the global maximum and minimum of R over the simplex, the choice of B and z in each dimension range, the duality giving Delta_3(p_4) and all other results. These rest on the written proofs; the paper as a whole is not machine verified.

To check: lake env lean lean/HiddenSpectralCore.lean in a project with Mathlib v4.36.0.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.

SHA256SUMS lists the package digests.
