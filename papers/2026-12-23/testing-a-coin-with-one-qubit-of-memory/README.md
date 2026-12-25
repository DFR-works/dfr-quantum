# Testing a coin with one qubit of memory: vanishing error and a polynomial lower bound

Suggested citation: DFR, *Testing a coin with one qubit of memory: vanishing error and a polynomial lower bound*, 2026.

Build: `tectonic manuscript.tex` (or pdflatex, bibtex, pdflatex, pdflatex).

Reproduce: `python3 verify.py > out.txt && diff out.txt verification.txt` (Python 3, standard library only). The script exits with status 1 on any failed check, or on a SHA256SUMS mismatch when that file is present.

## What the script checks

The script checks that the controller is trace preserving, that its Kraus operators give the stated Bloch map, the closed formula against direct iteration, the expansion of the stationary point and the error constant at large n, the domination lemma and the window lower bound on controllers of dimension two to four. The domination lemma is tested on a rescaled quantity: the smallest beta with P^n rho <= beta A_M (A_M a truncation of A, so A_M <= A) is computed and must not exceed B; for rational controllers the script also certifies P^n rho <= 1.01 beta A_M in exact rational arithmetic and confirms that 0.99 beta is rejected. The observed beta is far below B, so this does not probe the sharpness of B. The other checks are in floating point.

Not checked by the script: the general statements, and the cited classical theorem of Hellman and Cover. No proof assistant was used. The internal independent proof reconstruction is not external peer review.

## Relation to other work

Lineage: the dyadic channel comparison, the window lower bound with exponent 2(D-1) and the one-qubit rotation-and-damping controller first appeared in earlier unpublished DFR notes. This paper consolidates them, with a more explicit treatment of general biases and of the constant; the results should be counted once.

External: Zenodo record 25136304 (https://doi.org/10.5281/zenodo.25136304) studies one-qubit-assisted estimation of an unknown coin bias in mean squared error, a different task from the binary test treated here.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.

SHA256SUMS lists the package digests.
