# The sharp price of continuous readiness

DFR / Independent Research

Suggested citation: DFR, *The sharp price of continuous readiness*, 2026.

## Results
- sup E/A = 2 over finite experiments with strictly positive outcome probabilities (known-date error exponent over the exponent one causal policy sustains at all large dates); four hypotheses, three experiments and at most three outcomes approach it.
- No fixed experiment attains 2: A >= (1/2 + e^{-R}/8) E, with R the largest range of a pairwise log-likelihood ratio.
- The same family has arbitrarily small relative delay when the largest date is known.
- With K messages about the date, the worst-case excess is asymptotically (ln K)/K for indefinite use and 1/K with a known maximum.
- The supremum is also 2 for adaptive discrimination of memoryless quantum devices.

## Contents
- `sharp-price-of-continuous-readiness.pdf`: the paper, with all proofs.
- `sharp-price-of-continuous-readiness-source.zip`: `manuscript.tex`, `author.tex`, `references.bib`, `verify.py`, `verification.txt`, the PDF, this file and an inner `SHA256SUMS`.

Build: `SOURCE_DATE_EPOCH=1797984000 tectonic manuscript.tex`

Reproduce: `python3 verify.py` (Python 3.9 or later, standard library only).

## Verification Scope
- **Proved analytically:** all theorems, lemmas and corollaries in the paper. The Lean verification section lists what is also machine checked. The proofs were checked by internal independent proof reconstruction, which is not external peer review.
- **Checked in exact integer and rational arithmetic (finite instances):** cost identities of the four-label table and its outcome rules; the value 49979999/25012501 > 1.9982; the known-bound policy guarantee over all outcome sequences for small L and T; date selection over all action sequences for small n, and under sampled policies at n = 10, 25, 50; Bayes-error bounds for small tables; finite instances of the many-label schedule and two-date lemmas; three negative controls.
- **Floating-point corroboration only:** inequalities used for the strict improvement on small tables; numerical behaviour of the message bounds.
- **Not established by computation:** the supremum, any limit, or novelty. The literature search was limited and no priority is claimed.

## Lean verification

- Source: lean/SharpPrice.lean (Lean 4.36.0 with Mathlib, commit fc4f59e5). Toolchain and build files: lean-toolchain, lakefile.toml.
- No sorry, no admit, no added axiom. #print axioms reports only propext, Classical.choice and Quot.sound; see lean/axioms.txt.
- Partial formalization (Lean-verified core). Theorem 1 (sup E/A = 2), the four-label witness, the bound A >= E/2 and Theorem 3 (known upper bound on the date) are proved in Lean.
- Theorem 2 (strict improvement), Theorem 4 (advice asymptotics), the memoryless-quantum-channel corollary and the single-policy attainment of E/2 rest on the written proofs only.

To check the proofs:

    lake update
    lake exe cache get
    lake build

## AI Use Disclosure
This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.

SHA256SUMS lists the package digests (SHA256SUMS.txt beside the release files).
