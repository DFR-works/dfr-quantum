# The universal price of continuous readiness

Cite: DFR, *The universal price of continuous readiness*, 2026. DFR · Independent Research.

## Result

- Binary passive quantum reporting: the sharp suprema are finite-window excess 1/2 and exponent ratio 3/2, approached along one family of i.i.d. sources; no single source attains either.
- A finite-list scheduling characterisation of the classical window price is false (explicit rational experiment, common shift at least 193/1024 > 3/16).
- Unrestricted classical window price remains open in [1+1/e, 3/2].
- Improved two- and three-message advice bounds.
- Stationary finite-state separation between known- and unknown-deadline quantum memory.

## Contents

- manuscript.tex, author.tex: LaTeX source.
- verify/: exact and numerical checks of finite instances.
- lean/: partial Lean 4 formalization (ReadinessCore.lean) and axiom report (axioms.txt).
- verification.txt: recorded output of the verification scripts.
- README.md: this file.

## Build and reproduction

    tectonic manuscript.tex
    PYTHONHASHSEED=20261225 python3 verify/verify_stage2.py
    PYTHONHASHSEED=20261225 python3 verify/check_quantum.py
    PYTHONHASHSEED=20261225 python3 verify/check_advice_memory_transfer.py
    PYTHONHASHSEED=20261225 python3 verify/game12.py
    PYTHONHASHSEED=20261225 python3 verify/check_arith.py

## Verification scope

Complete written proofs, not peer reviewed. The scripts check finite instances and do not certify asymptotic statements.

## Lean verification

- Source: lean/ReadinessCore.lean (Lean 4.36.0 with Mathlib).
- No sorry, no admit, no added axiom. #print axioms reports only propext, Classical.choice and Quot.sound; see lean/axioms.txt.
- Partial formalization. Lean checks: the deterministic endowment lemma in pairwise form and its coverage consequence (Lemma 2); the arithmetic giving finite-window excess 1/2 from the two-thirds level; the three-date list with scheduling value exactly 3/16, the pairwise three-level obstruction, and 193/1024 > 3/16; the rational and logarithmic inequalities in the proof of J_2 >= 49/200 and the rescaling arithmetic for J_3; existence of h with h e^h = 1 and 1/(e^{2h} - 1) > 1/3; the surviving-overlap norm bound.
- Not formalized: the reduction of the statistical problem to the cost game, the mesh and continuum limits, the compactness arguments, the analysis of the explicit 12-label rational experiment, and the quantum instrument constructions. The theorems of the paper are not machine verified as a whole; they rest on the written proofs.
- To check: lake env lean lean/ReadinessCore.lean in a project with Mathlib for Lean 4.36.0.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.

## License

CC BY 4.0.
