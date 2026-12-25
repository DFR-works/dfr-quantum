# A state-only test for two-qubit entanglement additivity

Author: DFR (Independent Research). Suggested citation: DFR, *A state-only test for two-qubit entanglement additivity*, 2026.

## Contents
- state-only-two-qubit-entanglement-additivity.pdf: the paper
- manuscript.tex, author.tex: source (build with tectonic manuscript.tex)
- verify.py, checks/: verification scripts and recorded data
- SHA256SUMS: digests of every package file

## Reproduce
python3 verify.py   (Python 3 with numpy, scipy, sympy, cvxpy (CLARABEL); do not use -O)

It prints one JSON line with "ok": true, or "ok": false and exit status 1.

## What is and is not checked
verify.py checks, in exact rational or symbolic arithmetic, the example states of the last section (spectra, marginals, determinants, c, d), the explicit separable competitor and its entropy drop, and further finite algebra; in floating point it checks covariance identities and solves the two-copy linear test by semidefinite programming at the Umegaki order for sampled exceptional and non-exceptional states. The floating-point checks are corroboration, not proof, and no script checks the general analytic argument or other orders \alpha,z in full. verify.py uses no proof assistant; selected steps are separately checked in Lean (below).

Internal proof reconstruction is not external peer review. Priority is not certified.

## Formal verification in Lean 4 (partial scope)

File: `lean/W19TwoQubit.lean`. Lean v4.36.0 with Mathlib v4.36.0. No `sorry`, no `admit`, no added axiom; every theorem depends only on `propext`, `Classical.choice` and `Quot.sound`.

Theorems:

- `kills_symmetric_family`
- `psi_expectation_eq_trace`
- `rank_four_linear_observation`
- `fixed_rays_force_scalar`
- `divided_difference_identity`
- `gaussian_cos_cos`
- `covariance_strictly_positive`
- `examples_partial_transpose_det`
- `examples_marginals`
- `examples_c_d`
- `examples_same_spectrum`
- `two_copy_excess_bound`
- `entropy_drop_bound`

### Lean versus analytical scope

Machine checked: the rank-four linear-algebra step, the last linear step of rank three, the spectral and covariance identities, and the exact example data and scalar certificate inequalities.

Proved analytically only: Theorems ref{thm:main} and ref{thm:pairs}, the modular gradient criterion, semidefinite duality and Rains certificates, the separability arguments and the reduction to ranks three and four, the existence and properties of the mixing variable V, the use of the covariance to obtain strictness, and the derivation of the closed form of delta and of the gain expression from the explicit competitor.

The main theorems are not machine checked as a whole.

### Lean verification command

From the unzipped package (needs elan; the first run downloads Mathlib):

    lake update && lake exe cache get
    lake env lean lean/W19TwoQubit.lean

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
