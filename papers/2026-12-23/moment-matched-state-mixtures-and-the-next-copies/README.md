# Moment-matched state mixtures: when can the next copies tell them apart?

Author: DFR (Independent Research). Suggested citation: DFR, *Moment-matched state mixtures: when can the next copies tell them apart?*, 2026.

## Contents
- moment-matched-state-mixtures-and-the-next-copies.pdf: the paper
- manuscript.tex, author.tex: source (build with tectonic manuscript.tex)
- verify.py, checks/: verification scripts and recorded data
- SHA256SUMS: digests of every package file

## Reproduce
python3 verify.py   (Python 3 with numpy, sympy; do not use -O)

It prints one JSON line with "ok": true, or "ok": false and exit status 1.

## What is and is not checked
verify.py checks finite instances in exact or interval arithmetic: count fibres on extremal charge triples, trace distances, Chebyshev expansions, kernel degrees and trace enclosures, and the table of the final section; a further script checks the averaging-kernel degree and mean-angle bound numerically. These finite checks do not establish the universal statements. No proof assistant was used.

Internal proof reconstruction is not external peer review. Priority is not certified.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
