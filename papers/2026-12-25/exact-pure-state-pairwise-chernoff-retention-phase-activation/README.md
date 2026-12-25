# Exact pairwise Chernoff retention for pure quantum states: forest criterion, phase-delayed activation and asymptotic full retention

Cite: DFR, *Exact pairwise Chernoff retention for pure quantum states: forest criterion, phase-delayed activation and asymptotic full retention*, 2026. DFR · Independent Research.

## Results

- A single measurement keeps every pairwise Chernoff exponent of a finite family of pure states if and only if the nonzero overlaps follow a rooted forest and multiply, with their complex phases, along ancestor chains. The minimal number of outcomes is then the rank of the Gram matrix.
- If no such forest exists and all overlaps are nonzero, the worst-pair retained fraction is strictly below one over all measurements.
- There are qubit triples for which exact retention on k copies holds exactly when k is a multiple of a prescribed integer L, and triples for which it never holds.
- Every finite family of distinct pure states retains a fraction of each exponent tending to one as the number of copies grows, with at most C(M,2)+M outcomes, while orthogonal pairs stay perfectly distinguishable.
- An explicit three-outcome measurement for trine-type families (retained fraction 0.97499... for two-copy trine states; an achievable bound, not claimed optimal).
- For mixed states with pairwise trivial support intersection and all sufficiently large k, an exact pair-sector quantum channel with output Petz coefficients (M-1) Q_s^k.

## Contents

- manuscript.tex, author.tex: LaTeX source.
- scripts/verify.py: finite exact checks (Python 3 standard library).
- verification.txt: recorded output of the script.
- PureStateRetentionCore.lean, Axioms.lean, lean-toolchain: partial Lean core and axiom report driver.
- README.md: this file.

## Build and reproduction

    tectonic manuscript.tex
    python3 scripts/verify.py

The Lean file needs Lean 4.36.0 with Mathlib v4.36.0. From a Mathlib project on that toolchain:

    lake env lean -o PureStateRetentionCore.olean PureStateRetentionCore.lean
    LEAN_PATH=".:$(lake env printenv LEAN_PATH)" lean Axioms.lean

## Verification scope

Complete written proofs, not peer reviewed. The script runs exact rational checks of finite instances of the algebraic identities and, counted separately, integer modular-arithmetic checks of activation exponents. These are sanity checks, not proofs of the theorems. Literature priority has not been established.

## Lean verification

Partial core only: 22 elementary steps (finite-alphabet Chernoff lower bound, endpoint and forest bookkeeping, determinant identities, root-of-unity activation arithmetic, edge-coordinate identities and retention limit, trine identities and two-copy bound, the quadratic inequality for the sector criterion, and a scalar affinity identity), with no sorry and no axioms beyond propext, Classical.choice and Quot.sound. The main theorems are not formalized.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.

## License

CC BY 4.0.
