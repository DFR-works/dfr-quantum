# Coherent memory for optimal sequential discrimination of two quantum states

DFR, Independent Research.

Suggested citation: DFR, *Coherent memory for optimal sequential discrimination of two quantum states*, 2026.

## Result

The parts of a system prepared in one of two known states arrive one at a time and classical storage is free. The paper gives a rank-constrained criterion for reaching the Helstrom error with a given quantum memory profile; shows that for invertible Helstrom operators all cuts can use their individual minimal dimensions at once, with worst case d^(n-1); and gives full-rank state pairs where every single cut needs no quantum memory but any one optimal protocol needs dimension 2^ceil(m/2). For m a power of two the exponential requirement persists for every excess error below 1/48. The growth exponent of the worst such separation, between 1/4 and 1/2, is open.

## Build

    tectonic manuscript.tex

## Reproduce

Python 3 with numpy.

    export PYTHONHASHSEED=20261223
    python3 verify.py

The output of one run is in verification.txt.

## Verification scope

The script checks finite instances of the constructions and lemmas in floating point, with negative controls; the transfer constant is tested only by random sampling. It does not prove the general theorems or check the cited entanglement inequalities. There is no Lean formalization and no external peer review. The proofs were checked by internal independent proof reconstruction.

## Files

manuscript.tex, author.tex, references.bib, the PDF, verify.py and verification.txt. SHA256SUMS.txt lists the package digests.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
