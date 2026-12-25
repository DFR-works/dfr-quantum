# Universal Chernoff exponent retention of 1-1/N in an N-level quantum register

Cite: DFR, *Universal Chernoff exponent retention of 1-1/N in an N-level quantum register*, 2026. DFR · Independent Research.

## Result

Store k copies of one of two known finite-dimensional states in an N-level quantum register (N >= 2). Asymptotically in k, a suitable channel keeps at least the fraction 1-1/N of the quantum Chernoff exponent of the k copies, for every pair of states, and no larger fraction is guaranteed for all pairs. This is a worst-case statement: individual pairs can keep more (two pure states keep everything). The states are known to the designer, the channels are collective, and the constants are far too large for finite-size use.

## Contents

- `universal-chernoff-retention-in-an-n-level-quantum-register.pdf`: the paper.
- `manuscript.tex`, `author.tex`: LaTeX source.
- `verify_exact.py`: exact rational checks (Python standard library only).
- `verify_numeric.py`: floating-point and high-precision checks (NumPy, SciPy, mpmath).
- `verification.txt`: recorded output of both scripts.
- `SHA256SUMS.txt`: digests of the package files.

## Build and reproduction

```bash
tectonic manuscript.tex
PYTHONHASHSEED=20261223 python3 verify_exact.py
PYTHONHASHSEED=20261223 python3 verify_numeric.py
```

Tested with Python 3, NumPy 2.5.5, SciPy 1.18.1 and mpmath 1.3.0.

## Verification Scope

- **Track:** complete written proofs, with a Lean-verified core (Track B plus Lean core; see Lean verification). The work has not been peer reviewed.
- **Internal independent proof reconstruction:** every step of the two theorems and their lemmas was re-derived.
- **Exact checks** (`verify_exact.py`): the isometry and both chain inclusions of Lemma 5 on 150 sampled instances in rational arithmetic, several close to the allowed overlap limit, with 40 negative controls; the polynomial identity of Section 7 for n <= 60; the overlap bound in Lemma 3 on a parameter grid.
- **Numerical corroboration** (`verify_numeric.py`): end-to-end tests of Theorem 2 on small mixed inputs; the inequalities of Lemmas 3 and 4; Lemma 5 on complex inputs; steps of the proof of Theorem 1(b); an N = 2 consistency check.
- **Not covered:** these are finite sampled instances. They do not certify the general statements, and they cannot test the limit k -> infinity in Theorem 1(a). The end-to-end bound of Theorem 2 is very loose on the sampled inputs, so passing it is weak evidence about its constants.

## Lean verification

- Source: lean/RetentionCore.lean (Lean 4.36.0 with Mathlib, commit fc4f59e5). Toolchain and build files: lean-toolchain, lakefile.toml.
- No sorry, no admit, no added axiom. #print axioms reports only propext, Classical.choice and Quot.sound; see lean/axioms.txt.
- Partial formalization (Lean-verified core). Proved in Lean: the two-chain dilation lemma, the target-operator lemma (trace bound in spectral form), the fine-grid register lemma, and the recursion, polynomial identity and endpoint estimate of the upper bound.
- Schur-Weyl duality, operator monotonicity, the one-shot theorem, the construction of the minimal subcover and the asymptotic main theorem rest on the written proofs only.

To check the proofs:

    lake update
    lake exe cache get
    lake build

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.
