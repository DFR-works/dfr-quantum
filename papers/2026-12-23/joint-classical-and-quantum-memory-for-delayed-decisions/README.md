# Joint classical and quantum memory for delayed decisions: exact packing and hardness

Suggested citation: DFR, *Joint classical and quantum memory for delayed decisions: exact packing and hardness*, 2026.

Build: `tectonic manuscript.tex` (or pdflatex, bibtex, pdflatex, pdflatex).

Reproduce: `python3 verify.py > out.txt && diff out.txt verification.txt` (Python 3, standard library only). The script exits with status 1 on any failed check, or on a SHA256SUMS mismatch when that file is present.

## What the script checks

The script checks exactly, for small block sizes, that the witness is a projection whose coefficients span the block algebra; compares the deficit bound with exhaustive bin packing; tests the deficit, audit and edge inequalities on random instruments and random effects (floating point); and checks the hardness constant and the classical colouring attainment exactly.

Not checked by the script: the general proofs, in particular optimality over all instruments, and the cited complexity results. The script does not use a proof assistant; see the Lean section below. The internal independent proof reconstruction is not external peer review.

## Formal verification in Lean 4 (partial scope)

File: lean/JointMemoryPacking.lean (Lean 4.36.0, toolchain pinned in lean-toolchain, with Mathlib commit fc4f59e577feb1a4956671bc04ac18aaaf8cd842). No sorry, admit, native_decide or added axioms. Theorems (namespace DFR.DelayedMemory), each depending on no axioms beyond propext, Classical.choice and Quot.sound:

- exact_preservation_intertwines: Theorem 1, necessity: exact preservation forces Q_{j,h}K_{j,a}=K_{j,a}P_h.
- approximate_intertwining: Theorem 3: sum||QU-UP||_2^2\letrP(I-E)+tr(I-P)E.
- branch_selection: Theorem 3: selection of one Kraus branch per item.
- gram_rank_bound: ||G-I||_2^2>=l(l-D)/D for a Gram matrix of trace l and rank at most D.
- packing_deficit: Theorem 3: the bin estimates ||G_j-I||_2^2<=4l_jb_jT_j imply sum_jT_j>=sum_j(l_j-D)_+/(4Db_j).
- packing_iff_three_partition: The 3-Partition reduction: packing into m bins of capacity B is a 3-partition.
- two_two_two_deficit: The constant 1/3456 for blocks (2,2,2) and (C,D)=(2,3).
- independent_colouring_cuts: Theorem 4: independent colouring cuts an edge with probability at least the total variation distance.
- audit_edge_tradeoff: Theorem 4: the closing minimisation over the audit error.
- constant_precision_gap: Corollary 5: the promise gap exceeds 5*10^{-6}.

Scope statement. Machine-checked: the intertwining relations, the inequalities and the combinatorial and arithmetic steps listed above, each under the hypotheses written in its Lean statement. Proved analytically in the paper and not machine-checked: the representation-theoretic dimension count and the sufficiency direction of Theorem 1, Corollary 2, the derivation of the estimate ||G_j-I||_2^2<=4l_jb_jT_j and the splitting of the total defect into blocks, the remaining operator estimates and the upper bound in Theorem 4, the overall assembly of each theorem, and the cited NP-hardness results, which are not formalized. verify.py corroborates finite instances only. The paper as a whole is not verified in Lean.

Verify (from a Lean project with that toolchain and Mathlib commit, with the Mathlib cache built):

    lake env lean /path/to/lean/JointMemoryPacking.lean

The last lines of the output list the axioms of each theorem.

## Relation to other work

With unlimited classical labels and the single optimal Helstrom projection of an invertible Helstrom operator, the packing theorem reduces (through algebra-commutant duality) to the invertible-case theorem of the companion paper *Coherent memory for optimal sequential discrimination of two quantum states*; that special case is not new here. New in this paper are the joint classical/quantum bound, several possible future tests, the bin-packing characterisation, and the hardness and robustness results. The companion paper also treats singular Helstrom operators, which this paper does not.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.

SHA256SUMS lists the package digests.
