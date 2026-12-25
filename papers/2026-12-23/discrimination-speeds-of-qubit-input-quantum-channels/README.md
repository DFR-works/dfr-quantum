# Discrimination speeds of quantum channels with a qubit input

Suggested citation: DFR, *Discrimination speeds of quantum channels with a qubit input*, 2026.

Build: `tectonic -X compile --reruns 2 manuscript.tex`

Reproduce (Python 3 with numpy): `sha256sum -c SHA256SUMS && python3 verify.py | diff - verification.txt`

`verify.py` performs exact rational checks of an explicit pair and of instances of identities used in the proofs, and floating point runs of the testers on that pair. It exits with a nonzero status if any check fails. It checks finitely many instances and does not prove the theorems. The proofs are analytical; only selected core steps are machine formalised (below). They have had an internal independent proof reconstruction and have not been externally refereed. Floating point digits may differ between library builds.

## Relation to other work

The principal new result is the Choi-rank classification (second theorem of the paper). The three-regime speed behaviour and the disagreement with Yu and Zhou were reported in the earlier DFR paper *Quantum certainty coding and noisy fault-budget laws* (2026); the first theorem here is its qubit-input case with an elementary proof. The explicit pair is identical to the one in the companion paper *The cost of reproducing a quantum experiment* and is not a second independent counterexample.

## Formal verification in Lean 4 (partial scope)

File: `lean/W21QubitSpeeds.lean`. Lean v4.36.0 with Mathlib v4.36.0. No `sorry`, no `admit`, no added axiom; every theorem depends only on `propext`, `Classical.choice` and `Quot.sound`.

Theorems:

- `rank_one_excluded`
- `full_rank_excluded`
- `ranks_two_two_excluded`
- `ranks_three_three_excluded`
- `qubit_output_ranks`
- `explicit_pair_case_four`
- `floor_operator_identity`
- `floor_minmax`
- `floor_recursion`
- `local_probe_overlap`
- `deficit_iteration`

### Lean versus analytical scope

Machine checked: the statements listed above. Case 4 is encoded by its algebraic data with the input basis already chosen so that the common kernel is spanned by |1>, and Choi ranks are dimensions of Kraus spans.

Proved analytically only: the classification of the main theorem, the change of input basis, the lower bounds as statements about strategies, the tester constructions (including the use of Jordan's lemma), the output-cosine bound of the local-probe lemma, and the facts that the listed spans of the explicit pair are the Choi ranges of the stated channels and that restrictions to the other subspaces intersect.

The main theorems are not machine checked as a whole.

### Lean verification command

From the unzipped package (needs elan; the first run downloads Mathlib):

    lake update && lake exe cache get
    lake env lean lean/W21QubitSpeeds.lean

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
