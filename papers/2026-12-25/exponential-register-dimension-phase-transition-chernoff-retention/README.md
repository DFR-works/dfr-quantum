# Exponential register-dimension phase transition and multiplicative staircase for multi-hypothesis quantum Chernoff retention

Cite: DFR, *Exponential register-dimension phase transition and multiplicative staircase for multi-hypothesis quantum Chernoff retention*, 2026. DFR · Independent Research.

## Result

A block of k samples from one of M >= 2 unknown distributions, or k copies of one of M quantum states, is compressed by a channel into a quantum register with N levels, and the compressed states are used to discriminate every pair of hypotheses. Let Q_M(N) be the largest fraction of every pairwise Chernoff exponent that can be retained in the worst case over all M-tuples, and Q_M^comm(N) the same quantity over commuting M-tuples.

- Q_M(N) = Q_M^comm(N) = 0 for every 1 <= N <= 2^(M-1) - 1.
- Q_M^comm(2^(M-1)) >= 1/2, achieved by a deterministic binary elimination tree with 2^(M-1) outputs.
- Q_M(m(2^(M-1) - 1)) <= Q_M^comm(m(2^(M-1) - 1)) <= 1 - 1/m for every integer m >= 1.
- Hence Q_M^comm(N) = 1/2 for every 2^(M-1) <= N <= 2^M - 2: the worst-case retention of commuting families jumps from 0 to exactly 1/2 at N = 2^(M-1) and stays at 1/2 on an interval of exponential length.
- Q_M^comm(m^binom(M,2)) >= 1 - 1/m for m >= 2.

The converses apply to every channel into the register, including coherent quantum channels. For M >= 3 the value of Q_M(2^(M-1)) for noncommuting families and the exact law above 2^M - 2 remain open; for M = 2 the companion bound 1 - 1/N (DFR, Universal Chernoff retention, 2026) gives Q_2(N) = 1 - 1/N.

## Contents

- manuscript.tex, author.tex: LaTeX source.
- verify.py: verification script (Python standard library only).
- verification.txt: recorded output of verify.py.
- lean/PhaseTransitionCore.lean: partial Lean formalization.
- lean/axioms.txt: output of #print axioms.
- README.md: this file.

## Build and reproduction

    tectonic manuscript.tex
    PYTHONHASHSEED=20261225 python3 verify.py

## Verification scope

- Track: complete written proofs, with a partial Lean formalization of the combinatorial and algebraic core. The work has not been peer reviewed.
- verify.py runs 158 checks. It checks the recursive binary-tree family (symbol counts, zero counts, the gap 2A, bridge endpoints and the right-half relabelling); the exponent sums min_w (d_M(i,w) + d_M(j,w)) = 2A^(i+1) and the witness symbols for M = 2..8; the zero-retention wall family (cardinality 2^(M-1), rank properties (P1) and (P2), pairwise conflicts of the 2^(M-1) constant types for M = 2..6 at A = 100, and normalized finite-A instances); the elimination tree on random and skewed families for M = 2..6, including Chernoff dominance; the elimination tree on 203 families of unequal coins; the staircase chain inequalities in exact rational arithmetic for m = 2..15; the clique size K(M,m) = m(2^(M-1) - 1) + 1; the staircase cliques and their conflict ratios for M = 2..7; the length of the 1/2-plateau interval; the product partition, including the two-value support coordinate for pairs whose Chernoff optimum is at s = 0 or 1; and the pinching identities in exact rational arithmetic.
- Exact checks use integers or fractions. Logarithmic quantities use double precision with explicit margins much larger than rounding error.
- Not covered: these are finite checks of finite instances. They do not certify the limits k -> infinity and A -> infinity, and they do not replace the written proofs.

## Lean verification

- Source: lean/PhaseTransitionCore.lean (Lean 4.36.0 with Mathlib).
- No sorry, no admit, no added axiom. #print axioms reports only propext, Classical.choice and Quot.sound; see lean/axioms.txt.
- Lean versus analytical scope: this is a partial formalization. Lean proves the cardinality 2^(M-1) of the subset family, the rank properties (P1) and (P2), the recurrence and closed form K(M,m) = m(2^(M-1) - 1) + 1, the weighted AM-GM inequality and its summed form 2 sum_{k=1}^{m-1} rho^k <= (m-1)(1 + rho^m), the comparison m(2^(M-1) - 1) >= 2^(M-1) + m - 2, the plateau endpoint 2(2^(M-1) - 1) = 2^M - 2, and the pigeonhole statement that N + 1 indices cannot receive pairwise distinct labels in a set of N labels, and the support-set inequality behind the endpoint case of the product partition. The lift lemma, operator monotonicity, the method of types, the estimates in the parameter A, and the asymptotic theorems rest on the written proofs.
- To check: lake env lean lean/PhaseTransitionCore.lean in a project with Mathlib for Lean 4.36.0.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
