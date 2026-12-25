# Conversion laws for controlled and quantum experiments: adaptive Rényi envelopes, exact filter costs and monotone duality

Cite: DFR, *Conversion laws for controlled and quantum experiments: adaptive Rényi envelopes, exact filter costs and monotone duality*, 2026. DFR · Independent Research.

## Results

- Adaptive Rényi-envelope law: the exact asymptotic number of source calls per target call for finite controlled classical experiments, attained by one adaptive policy at all Rényi orders.
- Finite-horizon overhead bounds, a batch-adaptivity lower bound and an exact invariant for advance classical resources.
- Exact costs for a universal heralded filter source and for a family of filter targets.
- Additive-monotone duality with operational catalyst removal, classical-quantum extensions and quantitative entanglement necessity.

## Contents

- manuscript.tex, author.tex: LaTeX source.
- scripts/verify.py: checks of explicit examples and constants (Python 3, NumPy).
- verification.txt: recorded output of the script.
- ConversionLawsCore.lean, Axioms.lean, lean-toolchain: partial Lean core and axiom report driver.
- README.md: this file.

## Build and reproduction

    tectonic manuscript.tex
    python3 scripts/verify.py

The Lean file needs Lean 4.36.0 with Mathlib. From a Mathlib project on that toolchain:

    lake env lean -o ConversionLawsCore.olean ConversionLawsCore.lean
    LEAN_PATH=".:$(lake env printenv LEAN_PATH)" lean Axioms.lean

## Verification scope

Complete written proofs, not peer reviewed. The script checks explicit examples and finite instances, not the theorems. Literature priority has not been established.

## Lean verification

Partial core only: 30 elementary algebraic, order-theoretic and numerical steps, with no sorry and no axioms beyond propext, Classical.choice and Quot.sound. The main theorems are not formalized.

## AI use disclosure

This work was conducted with substantial assistance from artificial intelligence systems, and the broader research effort has drawn on models such as Mistral 5 Flash, Gemini Neon, GPT-6.3 Astra, GPT-6.2 Sol, and Claude Opus 5.5. These systems contributed collectively to mathematical reasoning, proof development, computational verification, literature investigation, and manuscript preparation. Individual system contributions are not separately attributed. The mathematical results and accompanying verification materials are provided for independent assessment.

## License

CC BY 4.0.
