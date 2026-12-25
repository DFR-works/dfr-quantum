# One measurement for every prior: exact minimax regret for two pure states

DFR, Independent Research.

Suggested citation: DFR, *One measurement for every prior: exact minimax regret for two pure states*, 2026.

## Result

Two pure states of overlap c must be measured before the prior is known. The paper determines exactly the least worst-case excess over the prior-dependent Helstrom error, gives an optimal measurement, shows its uniqueness among real rank-one measurements and finds both limits. The commutation criterion for zero excess is known and not claimed. Mixed states and multiple copies are not treated.

## Build

    tectonic manuscript.tex

## Reproduce

Python 3 with numpy and scipy.

    export PYTHONHASHSEED=20261223
    python3 verify.py

The output of one run is in verification.txt.

## Verification scope

The script compares the formula with the rebuilt measurement and an independent discretised linear program on sample values, in floating point, with a negative control. The quoted maximum and limiting constant are numerical values. The theorems are also formalized in Lean (next section). There has been no external peer review. The proofs were checked by internal independent proof reconstruction.

## Files

manuscript.tex, author.tex, references.bib, the PDF, verify.py and verification.txt. SHA256SUMS.txt lists the package digests.

## Lean verification

- Source: lean/MinimaxRegret.lean (Lean 4.36.0 with Mathlib, commit fc4f59e5). Toolchain and build files: lean-toolchain, lakefile.toml.
- No sorry, no admit, no added axiom. #print axioms reports only propext, Classical.choice and Quot.sound; see lean/axioms.txt.
- Full formalization of the theorems: minimax value and attainment, Helstrom error, optimal measurement, uniqueness (all complex POVMs on the span), Green identity and both limits.
- Quoted decimal values are numerical evaluations and are not certified by Lean.

To check the proofs:

    lake update
    lake exe cache get
    lake build

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
