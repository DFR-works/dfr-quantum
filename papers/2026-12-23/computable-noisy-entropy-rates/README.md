# When is a noisy entropy rate computable? Two-sided mixing and effective return times

DFR / Independent Research

Suggested citation: DFR, *When is a noisy entropy rate computable? Two-sided mixing and effective return times*, 2026.

## Results
- A finite-alphabet stationary process with computable word probabilities whose blocks have maximal correlation at most u(g) with their two-sided exterior, with u computable and sum_k 2^-k log(1/u(2^k)) = infinity, has computable entropy rate, with an explicit cutoff, also after memoryless noise. Consequently the source in the DFR paper *Computability under independent noise* has no such two-sided bound.
- Under past-future correlation decay C gamma^g alone: an explicit finite-block interval for the noisy rate of asymptotic width at most kappa/(1+kappa) (1 - h2(z)), kappa = ln(1+theta^2)/(2 ln(1/gamma)).
- For irreducible positive recurrent countable-state chains with computable transitions, computability over all computable readouts is equivalent to computability of the mean return time.
- A chain with finite mean return time and finite stationary state entropy whose noisy entropy rate (phase-noise quantum capacity 1 - h) is Turing equivalent to the halting problem at every computable z < 1/2; a variant keeps every r consecutive observations exactly fair.

Limits: the noncomputable chains have noncomputable stationary statistics, so they do not strengthen the earlier result for computably given observed processes. The capacity formula and the Birch-bound sufficiency argument are classical in substance.

## Contents
- `computable-noisy-entropy-rates.pdf`: the paper, with all proofs.
- `computable-noisy-entropy-rates-source.zip`: `manuscript.tex`, `author.tex`, `references.bib`, `verify.py`, `verification.txt`, the PDF, this file and an inner `SHA256SUMS`.

Build: `SOURCE_DATE_EPOCH=1797984000 tectonic manuscript.tex`

Reproduce: `python3 verify.py` (Python 3.9 or later, standard library only).

## Verification Scope
- **Proved analytically:** all theorems, propositions, lemmas and corollaries in the paper. No proof is formalized in a proof assistant. The proofs were checked by internal independent proof reconstruction, which is not external peer review.
- **Checked in exact integer and rational arithmetic (finite instances):** the block layout and separations of the two-sided mixing theorem; balance equations and total mass of the threshold chain on finite halting tables; cylinder laws of periodic components; error-constant inequalities; window uniformity.
- **Floating-point corroboration only:** total-variation and entropy-interval inequalities on small chains; finite insertion and faint-readout inequalities; a simulation of the recovery rule with worst-case perturbations.
- **Not established by computation:** any limit, computability or noncomputability statement, or novelty. No halting problem is decided. The literature search was limited and no priority is claimed.

## AI Use Disclosure
This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
