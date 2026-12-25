# Exact alternating ranks of hyperplane tensor rings

Author: DFR (Independent Research). Suggested citation: DFR, *Exact alternating ranks of hyperplane tensor rings*, 2026.

## Contents
- exact-alternating-ranks-of-hyperplane-tensor-rings.pdf: the paper
- manuscript.tex, author.tex: source (build with tectonic manuscript.tex)
- verify.py, checks/: verification scripts and recorded data
- lean/, lean-toolchain: partial formalization in Lean 4
- SHA256SUMS: digests of every package file

## Reproduce
python3 verify.py   (Python 3 with numpy, sympy; do not use -O)

It prints one JSON line with "ok": true, or "ok": false and exit status 1.

## What is and is not checked
verify.py runs exact finite checks: the count formula, a modular 241 x 241 minor, orbit and contraction checks, the reduced cyclic complex for sample twists, the singular-normal cases, and an independent direct contraction over a prime field of Theorems 1--3 at small b,d. Finite-field rank checks and finitely many instances do not prove the statements for all b,d; those rest on the written proofs. The script does not use a proof assistant; see the Lean section below.

Internal proof reconstruction is not external peer review. Priority is not certified.

## Formal verification in Lean 4 (partial scope)

File: lean/HyperplaneTensorRings.lean (Lean 4.36.0, toolchain pinned in lean-toolchain, with Mathlib commit fc4f59e577feb1a4956671bc04ac18aaaf8cd842). No sorry, admit, native_decide or added axioms. Theorems (namespace DFR.HyperplaneRings), each depending on no axioms beyond propext, Classical.choice and Quot.sound:

- gauge_reduction: Section 2: moving all B_i to the left, B_1v_1... B_Nv_N=g u_1... u_N, for every N (in any monoid).
- casimir: Trace-basis identity sum_a e_aXf_a=b (trX)I-X for complete pairs of traceless families, used in Lemma 1.
- local_inversion: sum_y yx[z,y]=b^2tau(xz)I for traceless x,z, the local inversion step of Lemma 1.
- exists_complete: Such complete pairs exist for every b invertible in the field.
- traceless_products_span: Products of two traceless matrices span M_b for b>=2 (length two of the spanning claim in the cut argument).
- v1_in_left_kernel: Ten sites, b=2: v_1 is a left kernel vector for every t over every field.
- v2_in_left_kernel: The same for v_2.
- kernel_vectors_independent: v_1,v_2 are linearly independent.
- ten_site_rank_le: The ten-site flattening has rank at most 241=3^5-2 for every t over every field.

Scope statement. Machine-checked: the reduction identity, the basis identities, the length-two spanning statement and the ten-site upper bound listed above. Proved analytically in the paper and not machine-checked: the rank law (Theorem 1), the recurrence (Theorem 2), the duality and exactness lemmas as a whole, the preservation of flattening rank under the coordinate changes, the lower bound 241 (checked by a modular 241x241 minor in verify.py), the other cuts, the singular-normal classification and the asymptotics. verify.py corroborates finite instances only. The paper as a whole is not verified in Lean.

Verify (from a Lean project with that toolchain and Mathlib commit, with the Mathlib cache built):

    lake env lean /path/to/lean/HyperplaneTensorRings.lean

The last lines of the output list the axioms of each theorem.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
