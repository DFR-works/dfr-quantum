# Exact universal limits of simultaneous quantum observation

Cite: DFR, *Exact universal limits of simultaneous quantum observation*, 2026. DFR · Independent Research.

## Result

The two-state floor 2/3 is a sharp infimum that no pair of distinct full-rank states attains.

Worst-case fraction of every pairwise Petz Chernoff information retained by one (possibly collective) measurement:

- strictly equidistant full-rank families: exactly 3/5;
- unrestricted families: 0, already for qubits;
- scale ratio L = max/min pairwise information: 1/L for L >= 2, 3/(4+L) for 1 <= L <= 3/2, bracketed in between;
- K commuting groups: exactly 1/K;
- M hypotheses: between 1/M and 1/floor(M/2).

## Contents

- manuscript.tex, author.tex: LaTeX source.
- verify/: numerical and exact checks of finite instances.
- lean/: partial Lean 4 formalization (ObservationCore.lean) and axiom report (axioms.txt).
- verification.txt: recorded output of the verification scripts.
- README.md: this file.

## Build and reproduction

    tectonic manuscript.tex
    PYTHONHASHSEED=20261225 python3 verify/v_o1_edge_povm.py
    PYTHONHASHSEED=20261225 python3 verify/v_zero_floor.py
    PYTHONHASHSEED=20261225 python3 verify/v_zero_floor_hp.py
    PYTHONHASHSEED=20261225 python3 verify/v_extra_extra.py
    PYTHONHASHSEED=20261225 python3 verify/v_envelopes.py

## Verification scope

Complete written proofs, not peer reviewed. The scripts check finite instances only. The selective arrow splitting construction, the aligned-cluster sharpness construction and the full corner-family converse have not been implemented numerically. verify/v_stage2_combinatorics.py (one incidence-arrangement instance; needs several GB of memory and a long run) is included with its recorded log but is not part of the replayed commands. A geometry search script is omitted: 4 of its 6 finite-size searches of a quadratic-form tradeoff were inconclusive (the search minimum lay below the predicted exponent by 0.02 to 0.22, consistent with an unspecified constant prefactor; neither a check nor a counterexample).

## Lean verification

- Source: lean/ObservationCore.lean (Lean 4.36.0 with Mathlib).
- No sorry, no admit, no added axiom. #print axioms reports only propext, Classical.choice and Quot.sound; see lean/axioms.txt.
- Partial formalization. Lean checks: the tournament selection step; the branch-intersection bound and its attainment; the finite ratio (3r+1)/(5r+1) and its limit 3/5; the root-of-unity filter and a weighted norm estimate of the phase-orbit argument; the constants of the explicit finite zero-floor witness, the limit 2/B of the witness bound and its arbitrary smallness; elementary scalar, AM-GM and Cauchy-Schwarz steps; envelope ordering and endpoint agreement.
- Not formalized: the operator inequalities, the measurements (POVMs) and their constructions, the compression and pinching arguments, and the regularized limits. The theorems of the paper are not machine verified as a whole; they rest on the written proofs.
- To check: lake env lean lean/ObservationCore.lean in a project with Mathlib for Lean 4.36.0.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.

## License

CC BY 4.0.
