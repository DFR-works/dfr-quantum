# Measurement outcomes as a resource in delayed Bell tests

Suggested citation: DFR, *Measurement outcomes as a resource in delayed Bell tests*, 2026.

Build: `tectonic manuscript.tex` (or pdflatex, bibtex, pdflatex, pdflatex).

Reproduce: `python3 verify.py > out.txt && diff out.txt verification.txt` (Python 3, standard library only). The script exits with status 1 on any failed check, or on a SHA256SUMS mismatch when that file is present.

## What the script checks

It rebuilds each measurement family from its defining formulas and checks in exact rational arithmetic the row sums, column sums, admissibility, the informativeness constraint and the closed forms for the quadratic defect; error values come from solving the root equation in 70-digit decimal arithmetic and are compared with the two-sided excess formula and the limiting constants. It checks the recursion for commuting projections for r up to 300, exhaustive non-existence for two small dimensions, and the identities of the two root-equation lemmas on random spectra. Four-projection families are built in floating point for small ranks (corroboration only).

Not checked by the script: the general proofs, in particular every lower bound over all measurements. No proof assistant was used. The internal independent proof reconstruction is not external peer review.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.

SHA256SUMS lists the package digests.
