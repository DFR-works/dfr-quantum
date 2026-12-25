# Real and complex ranks on a projective-plane Gram face and a quartic obstruction

Author: DFR (Independent Research). Suggested citation: DFR, *Real and complex ranks on a projective-plane Gram face and a quartic obstruction*, 2026.

## Contents
- real-and-complex-ranks-on-a-projective-plane-gram-face.pdf: the paper
- manuscript.tex, author.tex: source (build with tectonic manuscript.tex)
- verify.py, checks/: verification scripts and recorded data
- SHA256SUMS: digests of every package file

## Reproduce
python3 verify.py   (Python 3 with numpy, sympy; do not use -O)

It prints one JSON line with "ok": true, or "ok": false and exit status 1.

## What is and is not checked
verify.py reconstructs the incidence system and checks, in integer and exact field arithmetic with outward rounding, the Gram-margin certificate for the real exclusion, the contraction bound for the complex solution, and the thirty moment and localizer blocks. It reads the integer certificate file; no solver is run. The reductions (Schur complement, contraction argument, moment decomposition) are analytical. No proof assistant was used.

Internal proof reconstruction is not external peer review. Priority is not certified.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
