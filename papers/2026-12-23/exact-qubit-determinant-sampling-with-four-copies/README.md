# Exact sampling of a qubit effect determinant with four copies

Author: DFR (Independent Research). Suggested citation: DFR, *Exact sampling of a qubit effect determinant with four copies*, 2026.

## Contents
- exact-qubit-determinant-sampling-with-four-copies.pdf: the paper
- manuscript.tex, author.tex: source (build with tectonic manuscript.tex)
- verify.py, checks/: verification scripts and recorded data
- SHA256SUMS: digests of every package file

## Reproduce
python3 verify.py   (Python 3 with numpy; do not use -O)

It prints one JSON line with "ok": true, or "ok": false and exit status 1.

## What is and is not checked
verify.py checks in exact rational arithmetic the symmetric-projector and partial-trace identities up to seven copies, the per-step probabilities, the telescoping identity, conservation and the endpoint laws on grids of spectra; in floating point it evolves the actual projective measurement on non-diagonal random effects. These are finite checks; the theorems rest on the written proofs and the Lean formalization below.

Internal proof reconstruction is not external peer review. Priority is not certified.

## Lean verification

- Source: lean/DeterminantFactory.lean (Lean 4.36.0 with Mathlib, commit fc4f59e5). Toolchain and build files: lean-toolchain, lakefile.toml.
- No sorry, no admit, no added axiom. #print axioms reports only propext, Classical.choice and Quot.sound; see lean/axioms.txt.
- Full formalization of the theorems: exactness, expected number of copies, termination, variance and tail bounds, and the minimax lower bound.
- The lower bound is proved over the abstract Protocol structure (effects on the first N copies); that every adaptive protocol with quantum memory defines such effects is argued in the text.

To check the proofs:

    lake update
    lake exe cache get
    lake build

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
