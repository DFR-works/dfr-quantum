# The cost of reproducing a quantum experiment

DFR, *The cost of reproducing a quantum experiment*, 2026. Independent Research.

An experiment is a known pair of quantum channels with a fixed hidden bit. The paper determines the number of source calls needed to reproduce a target pair exactly, as final states or as a live device, for sources whose discrimination error decays doubly exponentially, and gives two qubit-input devices whose live and terminal rates differ.

## Files

- `the-cost-of-reproducing-a-quantum-experiment.pdf`: the paper.
- `manuscript.tex`, `author.tex`: LaTeX source, with the bibliography included in `manuscript.tex`.
- `verify.py`: exact checks of the finite devices and identities.
- `numerics.py`: floating-point corroboration.
- `verification.txt`: output of the two scripts.

## Build

    tectonic manuscript.tex

## Reproduce the checks

Python 3 with numpy, sympy, cvxpy and the Clarabel solver (tested with Python 3.13.5, numpy 2.5.5, sympy 1.14.0, cvxpy 1.9.3, clarabel 0.11.1).

    PYTHONHASHSEED=20261223 python3 verify.py
    PYTHONHASHSEED=20261223 python3 numerics.py

The solver may print accuracy warnings for the smallest error values. The numerical script takes about a minute.

## Verification Scope

All theorems are proved analytically in the paper. Selected core steps are also checked in Lean (below); the main theorems themselves are not Lean-verified. The proofs have undergone an internal independent proof reconstruction, which is not external peer review.

`verify.py` checks in exact arithmetic the finite devices of Sections 3 and 8 (effects, ranks, depths, cross spans, the two-call circuit, the probe identities and recursion), finite sizes of the triangular construction and the counting identities used in the proofs.

`numerics.py` is floating-point corroboration only: optimal errors of the qubit pair for n at most 5 by semidefinite programming (compared only with the analytic upper bound; positivity of p_n is proved analytically and is not inferred from solver values), a simulation of the nested tester, sampled values of f(t)/t^k, random tests of the splitting lemma and of the chain construction, and solver evidence for one-query substitution.

Neither script establishes a statement for all dimensions, all strategies or all numbers of uses. No claim is made for approximate or noisy simulation, composite or parallel simulation beyond the statement in Section 8, algorithmic decidability of the two live integers, or sources that are not accelerators.

## Relation to other work

The speed classification (Theorem M), the restriction-before-intersection test and the disagreement with Yu and Zhou were reported in the earlier DFR paper *Quantum certainty coding and noisy fault-budget laws* (2026), which uses a different explicit pair. The explicit qubit pair here is identical to the one in the companion paper *Discrimination speeds of quantum channels with a qubit input*; it is one example used in two papers. The additions of this paper are the exact reproduction results (Theorems L, C, O and S).

## Formal verification in Lean 4 (partial scope)

File: `lean/W3Reproducing.lean`. Lean v4.36.0 with Mathlib v4.36.0. No `sorry`, no `admit`, no added axiom; every theorem depends only on `propext`, `Classical.choice` and `Quot.sound`.

Theorems:

- `finite_depth_iff_common_restrictions`
- `one_call_obstruction`
- `crossSpanT_not_posDef`
- `identity_not_in_crossSpans`
- `two_call_effects`
- `nested_tester_deficit`
- `deficit_doubly_exponential`
- `exponent_superlinear`
- `growth_law`
- `triangular_identity_not_in_crossSpan`

### Lean versus analytical scope

Machine checked: the finite-dimensional linear algebra, explicit matrix identities and real-sequence estimates listed above.

Proved analytically only: Theorems M, L, C, O and S as statements about channels and strategies, the local law, the programming lemma, the error lower bounds, the derivation of the support conditions used in the one-call argument, and all asymptotic coding and simulation arguments.

The main theorems are not machine checked as a whole.

### Lean verification command

From the unzipped package (needs elan; the first run downloads Mathlib):

    lake update && lake exe cache get
    lake env lean lean/W3Reproducing.lean

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.

SHA256SUMS lists the package digests.
