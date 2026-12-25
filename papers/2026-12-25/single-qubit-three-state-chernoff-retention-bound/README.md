# Three quantum states retain less than two: a single-qubit bound on simultaneous Chernoff retention

Cite: DFR, *Three quantum states retain less than two: a single-qubit bound on simultaneous Chernoff retention*, 2026. DFR · Independent Research.

## Result

- Three states: worst-case retention G_3 <= (3+sqrt 2)/7 ~ 0.6306 < 2/3 = G_2, already for qubits.
- r+1 states: at most (sqrt r + 1)/(2 sqrt r + 1).
- The two-state floor 2/3 is approached by qubit pairs and attained by no pair of distinct full-rank states.
- G_3 is open in [1/3, 0.6306].

## Contents

- manuscript.tex, author.tex: LaTeX source.
- verify.py: exact and high-precision checks (also includes checks of related identities not used in the paper).
- lean/ThreeStateArithmetic.lean: Lean check of the exponent arithmetic.
- verification.txt: recorded output of the verification scripts.
- README.md: this file.

## Build and reproduction

    tectonic manuscript.tex
    PYTHONHASHSEED=20261225 python3 verify.py

## Verification scope

Complete written proofs, not peer reviewed. The script checks finite instances and identities, not the limit.

## Lean verification

lean/ThreeStateArithmetic.lean (Lean 4.36.0 with Mathlib; no sorry; standard axioms only) checks the value at r=2, its comparison with 2/3, the exponent balance and the branch-intersection inequality. The operator inequality and the theorems rest on the written proofs.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.

## License

CC BY 4.0.
