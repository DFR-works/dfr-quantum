# Doubly exponential discrimination from two ordinary quantum experiments

Suggested citation: DFR, *Doubly exponential discrimination from two ordinary quantum experiments*, 2026.

Build: `tectonic manuscript.tex` (or pdflatex, bibtex, pdflatex, pdflatex).

Reproduce: `python3 verify.py > out.txt && diff out.txt verification.txt` (Python 3, standard library only). The script exits with status 1 on any failed check, or on a SHA256SUMS mismatch when that file is present.

## What the script checks

The script checks exactly trace preservation, the orthogonality relations, the contraction identity, the joint operator and the branch overlaps; simulates the two-experiment strategy in 150-digit arithmetic for n from 2 to 8; and tests the lower bounds on random adaptive strategies (floating point).

Not checked by the script: the statements for all n and all strategies, and the cited classification used in one remark. The script does not use a proof assistant; see the Lean section below. The internal independent proof reconstruction is not external peer review.

## Formal verification in Lean 4 (partial scope)

File: lean/DoublyExponentialDiscrimination.lean (Lean 4.36.0, toolchain pinned in lean-toolchain, with Mathlib commit fc4f59e577feb1a4956671bc04ac18aaaf8cd842). No sorry, admit, native_decide or added axioms. Theorems (namespace DFR.DoublyExponential), each depending on no axioms beyond propext, Classical.choice and Quot.sound:

- trace_preserving: All four Kraus families are trace preserving.
- contraction_identity: Identity W0^dagger (I x X) W1 = (9/41) I.
- key_programs_orthogonal: The last call: all four output pairs are orthogonal while the programs overlap.
- peeling: The peeling step for every adaptive strategy of every length.
- total_probability: Trace preservation of every adaptive strategy.
- amplifier_alone_error_lower_bound: Theorem 1, amplifier alone: error at least 1/4 (9/41)^{2n} for every adaptive strategy.
- key_alone_error_lower_bound: Theorem 1, key alone: error at least 1/2 (9/25)^{n} for every adaptive strategy.
- real_amplifier_matches: The real matrices used for Lemma 5 are the amplifier Kraus operators.
- amplification_lemma: Lemma 5: input overlap, branch probabilities, branch overlaps, disjoint supports.
- amplification_gain: Lemma 5: 1-c_1>=sqrt(delta).
- tau_bounds: 16/41<tau<1.
- first_step: Theorem 2: delta_1=32p/(25-9p)>= p.
- doubly_exponential_amplification: Theorem 2: repeated square-root gain gives delta>=1-tau.

Scope statement. Machine-checked: Theorem 1's two error lower bounds, for strategies given as an arbitrary finite memory, one isometry before each of exactly n calls and a closing two-outcome measurement, together with the algebraic steps of Theorem 2 listed above. Proved analytically in the paper and not machine-checked: the reduction of general adaptive strategies (instruments, classical feedback, at most n calls) to that purified form, the assembly of the adaptive strategy of Theorem 2 and its error 9/50 p, the impossibility of a perfect decision, Theorems 3 and 4, the corollary and the remark that cites a classification. verify.py corroborates finite instances only. The paper as a whole is not verified in Lean.

Verify (from a Lean project with that toolchain and Mathlib commit, with the Mathlib cache built):

    lake env lean /path/to/lean/DoublyExponentialDiscrimination.lean

The last lines of the output list the axioms of each theorem.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.

SHA256SUMS lists the package digests.
