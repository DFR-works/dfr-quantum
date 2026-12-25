# Which symmetries allow a common-basis reduction of hidden-information problems

Suggested citation: DFR, *Which symmetries allow a common-basis reduction of hidden-information problems*, 2026.

Build: `tectonic manuscript.tex` (or pdflatex, bibtex, pdflatex, pdflatex).

Reproduce: `python3 verify.py > out.txt && diff out.txt verification.txt` (Python 3, standard library only). The script exits with status 1 on any failed check, or on a SHA256SUMS mismatch when that file is present.

## What the script checks

The script checks in exact rational arithmetic the reducible-case witness, the two commutator identities and bounds for random reflections and spectra, instances of the block-moment identity, and the dimension inequality used in the irreducible case.

Not checked by the script: the irreducible case (a topological argument) and the general proofs. No proof assistant was used. The internal independent proof reconstruction is not external peer review.

## Relation to other work

The common-basis reduction for spectral (unitarily invariant) functionals is Theorem 2 of the companion paper *Hidden spectral geometry and exact moment reduction* and is not new here. New in this paper are the converse classification (the reduction holds for all invariant functionals only if the group contains SU(d)) and the extension to block-compression spectra.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.

SHA256SUMS lists the package digests.
