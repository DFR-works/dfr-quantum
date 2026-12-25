# Covering a Gaussian from below with blurred spherical shells

Suggested citation: DFR, *Covering a Gaussian from below with blurred spherical shells*, 2026.

Build: `tectonic -X compile --reruns 2 manuscript.tex`

Reproduce (Python 3 with numpy and scipy): `sha256sum -c SHA256SUMS && python3 verify.py | diff - verification.txt`

`verify.py` performs floating point tests of the periodic Gaussian bound, the concavity inequality, the two asymptotic expansions and the construction on a grid. It exits with a nonzero status if any check fails. It checks finitely many instances and does not prove the theorems. The proofs are not machine formalised. They have had an internal independent proof reconstruction and have not been externally refereed. Floating point digits may differ between library builds.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
