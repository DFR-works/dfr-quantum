# Extreme contact orders for qutrit channels with small environments

Suggested citation: DFR, *Extreme contact orders for qutrit channels with small environments*, 2026.

DFR · Independent Research

A channel from 8 input levels to a qutrit, with an 8-dimensional environment, touches a line leaving a rank-two state to order 118. With a 9-dimensional environment it touches a line through the maximally mixed state to order 256. Both bounds on the fidelity loss are proved. The smallest possible environment is not determined.

## Build and reproduce

Build: `tectonic manuscript.tex` (the PDF in this package was built with `SOURCE_DATE_EPOCH=1797984000`).

Reproduce: `python3 verify.py` (Python 3 with numpy and mpmath). The expected output is in `verification.txt`; floating-point digits may differ slightly between platforms.

## Verification scope

Analytical proofs with a computer-assisted existence step. No proof assistant was used.

- Certified in exact arithmetic: existence of the isometries (Newton-Kantorovich), positive pivots, nonzero couplings.
- Checked in high-precision floating arithmetic: the leading order of the arc equations.
- Not covered by the script: the implicit-function and recursion arguments, the ceilings quoted from earlier work, and any novelty question.

SHA256SUMS.txt lists the package digests.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
