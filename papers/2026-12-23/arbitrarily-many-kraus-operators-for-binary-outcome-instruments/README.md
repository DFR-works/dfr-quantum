# Arbitrarily many Kraus operators for optimal binary-outcome instruments with free effects

Suggested citation: DFR, *Arbitrarily many Kraus operators for optimal binary-outcome instruments with free effects*, 2026.

Build: `tectonic manuscript.tex` (or pdflatex, bibtex, pdflatex, pdflatex).

Reproduce: `python3 verify.py > out.txt && diff out.txt verification.txt` (Python 3, standard library only). The script exits with status 1 on any failed check, or on a SHA256SUMS mismatch when that file is present.

## What the script checks

For r = 2, 3, 4 the script rebuilds the states in exact rational arithmetic, checks unit trace, positive definiteness and the block form of the discrimination operator, computes the error term of the rank-gap lemma coefficient by coefficient (floating point for square roots of priors) and checks that the upper bound for r-1 Kraus operators lies below the lower bound without restriction.

Not checked by the script: the limiting argument for large penalty and the general theorem. No proof assistant was used. The internal independent proof reconstruction is not external peer review.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.

SHA256SUMS lists the package digests.
