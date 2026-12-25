# Bounded quantum memory advantage for mirrored rational experiments

Suggested citation: DFR, *Bounded quantum memory advantage for mirrored rational experiments*, 2026.

Build: `tectonic manuscript.tex`

Reproduce (Python 3, standard library only): `sha256sum -c SHA256SUMS && { python3 verify.py && python3 verify_pairs.py && python3 verify_lemmas.py; } | diff - verification.txt`

- `verify.py`: exact rational checks of parameters, Bellman signs, the lower-bound constructions, state counts and a perturbed instance.
- `verify_pairs.py`: brute-force search for separating words; its value-iteration comparison is floating point (numerical corroboration only).
- `verify_lemmas.py`: exhaustive finite tests of the homing lemma and random tests of the colouring lemma.

The scripts check finitely many instances. They do not prove the asymptotic theorems, and the proofs are not machine formalized. The proofs have had internal independent proof reconstruction and have not been externally refereed. The question whether some rational experiment outside the mirrored class has an unbounded quantum advantage is not settled.

SHA256SUMS lists the package digests.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
