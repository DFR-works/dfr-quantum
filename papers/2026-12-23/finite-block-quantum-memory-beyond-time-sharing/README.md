# Finite-block quantum memory beats measure-and-record time-sharing for delayed isotropic evidence

DFR · Independent Research

n isotropic two-qubit pairs of signal strength r, or white noise, with all first halves arriving before any second half and only k qubits of coherent memory.

## Results

- For every n >= 3 there is a signal strength at which a non-stabilizer encoder with k = n-1 has a strictly larger success probability than keeping k qubits and measuring the rest one at a time. At n = 3, r = 17/20 the gain exceeds 0.0027.
- The three-pair witness does not improve the Chernoff exponent.
- Low-signal limits on the block Chernoff exponent: every encoder loses at least ln 2 times what time-sharing loses; product-basis encoders other than time-sharing are strictly worse at small r.
- At r = 1 time-sharing is Chernoff optimal.
- A natural entropy inequality that would settle the block question is false, with certified counterexamples.

Not resolved: whether time-sharing gives the optimal Chernoff exponent for all r.

## Build

    tectonic manuscript.tex

## Reproduce

Python 3 with numpy, scipy, sympy and mpmath.

    python3 verify.py

verification.txt holds the output of one run. The script exits with a nonzero status if any check fails. `python3 verify.py --self-test` corrupts one input on purpose and must exit with a nonzero status.

## Verification scope

The exact group uses rational, symbolic or interval arithmetic. The numerical group (floating point or high precision) is corroboration only. The script does not prove the general theorems. There is no Lean formalization and no external peer review; the proof audits were internal independent proof audits.

## Files

manuscript.tex, author.tex, references.bib, the PDF, verify.py and verification.txt. SHA256SUMS lists the package digests.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
