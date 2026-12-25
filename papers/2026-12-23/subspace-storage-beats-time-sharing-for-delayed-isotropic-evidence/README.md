# Subspace storage beats time-sharing for delayed isotropic evidence

Suggested citation: DFR, *Subspace storage beats time-sharing for delayed isotropic evidence*, 2026.

Build: `tectonic manuscript.tex` (or pdflatex, bibtex, pdflatex, pdflatex).

Reproduce: `python3 verify.py > out.txt && diff out.txt verification.txt` (Python 3, standard library only). The script exits with status 1 on any failed check, or on a SHA256SUMS mismatch when that file is present.

## What the script checks

The script builds the Weyl instrument for (d,D) = (3,2), (4,2), (4,3), (5,3) and checks completeness and branch states (floating point). It evaluates the tabulated instances in 60-digit decimal arithmetic, using a tangent-line upper bound for the time-sharing maximum, and checks the sign of the gap at the time-sharing maximiser for d up to 8 at 1-r = 1e-60.

Not checked by the script: the uniform asymptotic argument behind the theorem. No proof assistant was used. The internal independent proof reconstruction is not external peer review.

## Relation to other work

The companion paper *Finite-block quantum memory beats measure-and-record time-sharing for delayed isotropic evidence* treats the same task for qubits at finite block length. This paper concerns local dimension at least three and the asymptotic exponent; neither result implies the other. The theorem is for sufficiently pure states and makes no statement about other strategies at weak signal.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.

SHA256SUMS lists the package digests.
