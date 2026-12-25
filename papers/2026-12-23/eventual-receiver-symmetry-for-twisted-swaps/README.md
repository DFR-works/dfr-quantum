# Eventual receiver symmetry for twisted swaps and its failure at interior channel parameters

Author: DFR (Independent Research). Suggested citation: DFR, *Eventual receiver symmetry for twisted swaps and its failure at interior channel parameters*, 2026.

## Contents
- eventual-receiver-symmetry-for-twisted-swaps.pdf: the paper
- manuscript.tex, author.tex: source (build with tectonic manuscript.tex)
- verify.py, checks/: verification scripts and recorded data
- SHA256SUMS: digests of every package file

## Reproduce
python3 verify.py   (Python 3 with numpy; do not use -O)

It prints one JSON line with "ok": true, or "ok": false and exit status 1.

## What is and is not checked
verify.py checks the nine-label phase identities, the Fourier square, the compression constants at small ranks and the exact witness inequality 50Q>299; a second script builds the trial vector as an actual vector on words for small group sizes and checks the two block formulas for its energies in floating point. The spectral, representation-theoretic and limiting arguments are analytical. No proof assistant was used.

Internal proof reconstruction is not external peer review. Priority is not certified.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
