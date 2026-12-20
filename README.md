# Quantum Information and Operator Algebras

DFR · Independent Research

These thirty-five papers study finite-dimensional quantum information theory, entanglement measures, local operations and classical communication, quantum channels, coding bounds, and operator algebras. Each paper ships as a standalone PDF alongside a `-source.zip` archive containing its LaTeX source, verification scripts, and, for twenty-two papers, a pinned Lean 4 and Mathlib formalization covering core algebraic or combinatorial theorems. Archived on Zenodo under concept DOI [10.5281/zenodo.24882450](https://doi.org/10.5281/zenodo.24882450) (latest release `2026-12-20`: [10.5281/zenodo.25465321](https://doi.org/10.5281/zenodo.25465321)).

## Entanglement, PPT and Rains bounds

- **[Commutation criteria for strong additivity of the Rains bound and, for faithful states, the PPT relative entropy](papers/commutation-criteria-for-rains-bound-additivity.pdf)**: Proves that strong additivity holds for the Rains bound (and for the PPT relative entropy on faithful states) exactly when the optimizer commutes with the state.  
  Verification: [source archive](papers/commutation-criteria-for-rains-bound-additivity-source.zip) · Lean 4 + Python (`verify.py`, `numerics.py`)

- **[Finite-copy additivity separations between PPT relative entropies and the Rains bound](papers/finite-copy-additivity-separations-for-ppt-relative-entropies.pdf)**: Gives explicit finite-dimensional states, including a rank-four two-qutrit state, separating finite-copy additivity of PPT relative entropies from the Rains bound.  
  Verification: [source archive](papers/finite-copy-additivity-separations-for-ppt-relative-entropies-source.zip) · Lean 4 + Python (`verify.py`, `numerics.py`)

- **[Helper dimension and the gap between PPT fidelity and the Rains-set fidelity](papers/helper-dimension-and-the-ppt-rains-fidelity-gap.pdf)**: Determines how far a helper state of bounded local dimension can narrow the gap between PPT fidelity and Rains-set fidelity, establishing a sharp m/(m+1) bound and attainment trichotomy.  
  Verification: [source archive](papers/helper-dimension-and-the-ppt-rains-fidelity-gap-source.zip) · Lean 4 + Python (`verify.py`, `numerics.py`)

- **[A rank-three maximally entangled helper attains the Rains-set fidelity on all tensor powers of a qubit-qutrit Werner-sector state](papers/rank-three-helper-attains-rains-set-fidelity.pdf)**: Constructs a bipartite qubit-qutrit Werner-sector state on which a Schmidt-rank-3 maximally entangled helper closes the PPT-to-Rains fidelity gap across all tensor powers.  
  Verification: [source archive](papers/rank-three-helper-attains-rains-set-fidelity-source.zip) · Lean 4 + Python (`verify.py`, `numerics.py`)

- **[Sharp tensor-product bounds for PPT fidelity and PPT robustness](papers/tensor-product-bounds-for-ppt-fidelity.pdf)**: Establishes sharp tensor-product multiplicativity bounds for PPT fidelity and generalized PPT robustness, including exact attainment for odd local dimensions.  
  Verification: [source archive](papers/tensor-product-bounds-for-ppt-fidelity-source.zip) · Lean 4 + Python (`verify.py`, `numerics.py`)

- **[A partial-coloring lower bound on entanglement cost and exact distillable entanglement](papers/partial-coloring-bound-on-entanglement-cost.pdf)**: Derives lower bounds and exact values for entanglement cost and exact distillable entanglement on structured mixtures of maximally entangled states and classical noise via partial graph colorings.  
  Verification: [source archive](papers/partial-coloring-bound-on-entanglement-cost-source.zip) · Lean 4 + Python (`verify.py`, `numerics.py`)

- **[PPT entanglement of antisymmetric graph states with an appended Bell pair](papers/ppt-entanglement-of-antisymmetric-graph-states.pdf)**: Evaluates PPT entanglement for weighted mixtures of antisymmetric Bell states over graphs with an appended maximally entangled pair, linking subadditivity to odd cycles.  
  Verification: [source archive](papers/ppt-entanglement-of-antisymmetric-graph-states-source.zip) · Lean 4 + Python (`verify.py`, `numerics.py`)

- **[A two-copy entanglement distillation gap between separable operations and LOCC closure](papers/two-copy-distillation-gap-separable-vs-locc.pdf)**: Determines the optimal expected log Schmidt rank of exact heralded distillation for two copies of a two-qutrit mixed state, proving a strict separation between separable operations and the LOCC closure.  
  Verification: [source archive](papers/two-copy-distillation-gap-separable-vs-locc-source.zip) · Lean 4 + Python (`verify.py`, `numerics.py`)

- **[Exact heralded Bell extraction from flagged graph sources](papers/exact-heralded-bell-extraction.pdf)**: Characterizes optimal exact heralded extraction of a designated Bell pair from receiver-flagged graph-edge sources via linear programming and weighted Max-Cut.  
  Verification: [source archive](papers/exact-heralded-bell-extraction-source.zip) · Python (`verify.py`)

- **[Entanglement fidelity after one unlocated qubit deletion](papers/entanglement-fidelity-after-one-qubit-deletion.pdf)**: Establishes the order-of-magnitude optimal squared entanglement fidelity for K-dimensional n-qubit subspace codes after a single uniformly random unlocated qubit deletion.  
  Verification: [source archive](papers/entanglement-fidelity-after-one-qubit-deletion-source.zip) · Python (`verify.py`)

- **[Exact Schmidt ranks for hyperplane four-site rings and translation-invariant stabilizer rings](papers/exact-schmidt-ranks-for-four-site-rings.pdf)**: Determines exact alternating-cut Schmidt ranks for two families of cyclic four-site tensor networks and translation-invariant stabilizer rings.  
  Verification: [source archive](papers/exact-schmidt-ranks-for-four-site-rings-source.zip) · Lean 4 + Python (`verify.py`, `numerics.py`)

- **[Quantum max-flow for the identical-tensor four-cycle at every bond dimension](papers/quantum-max-flow-for-the-four-cycle.pdf)**: Proves maximal alternating-cut rank for identical-tensor four-cycle states at every bond dimension N, resolving the remaining residue classes of Hastings's conjecture.  
  Verification: [source archive](papers/quantum-max-flow-for-the-four-cycle-source.zip) · Lean 4 + Python (`verify.py`)

## LOCC, communication and causality

- **[Exact finite-round LOCC implementation is undecidable in constant local dimensions](papers/undecidability-of-exact-finite-round-locc.pdf)**: Proves that deciding whether a bipartite quantum instrument admits an exact finite-round LOCC implementation is undecidable at fixed finite local dimensions.  
  Verification: [source archive](papers/undecidability-of-exact-finite-round-locc-source.zip) · Lean 4 + Python (`verify.py`, `numerics.py`)

- **[Communication-round bounds for approximating LOCC instruments](papers/communication-round-bounds-for-locc.pdf)**: Gives uniform finite-round communication bounds in diamond norm for approximating instruments in the closure of LOCC at fixed finite dimensions.  
  Verification: [source archive](papers/communication-round-bounds-for-locc-source.zip) · Python (`verify.py`)

- **[Exact and approximate catalyst return for distributed quantum instruments](papers/catalyst-return-for-distributed-quantum-instruments.pdf)**: Shows when exact averaged catalyst return on product maximally mixed inputs eliminates the shared catalyst from a distributed quantum instrument, and gives approximate dimension scaling laws.  
  Verification: [source archive](papers/catalyst-return-for-distributed-quantum-instruments-source.zip) · Python (`verify.py`)

- **[The cloning threshold for entanglement costs in quantum routing](papers/cloning-threshold-for-quantum-routing.pdf)**: Proves logarithmic entanglement-of-formation growth in simultaneous-message inner-product quantum routing up to the sharp Bell-test failure threshold of 1/4.  
  Verification: [source archive](papers/cloning-threshold-for-quantum-routing-source.zip) · Python (`verify.py`)

- **[Finite-block error for remote CNOT under hard resource budgets](papers/remote-cnot-under-hard-resource-budgets.pdf)**: Determines the exact diamond-norm error for simulating parallel remote CNOT gates under fixed Bell-pair and bidirectional classical-bit budgets.  
  Verification: [source archive](papers/remote-cnot-under-hard-resource-budgets-source.zip) · Python (`verify.py`)

- **[Exact simulation of an r-branch controlled unitary with a probe by two messages of at most r symbols requires a maximally entangled tensor factor](papers/controlled-unitary-simulation-requires-maximal-entanglement.pdf)**: Proves that exact two-message simulation of an r-branch controlled unitary with orthogonal probe outputs requires the shared resource state to contain a maximally entangled tensor factor.  
  Verification: [source archive](papers/controlled-unitary-simulation-requires-maximal-entanglement-source.zip) · Lean 4 + Python (`verify.py`, `numerics.py`)

- **[Terminal classical records and the causal separability of two-laboratory processes](papers/terminal-classical-records-and-causal-separability.pdf)**: Characterizes definite causal order for arbitrary finite-dimensional two-laboratory processes, including singular processes, in terms of separability of terminal classical-record extensions.  
  Verification: [source archive](papers/terminal-classical-records-and-causal-separability-source.zip) · Lean 4 + Python (`verify.py`, `numerics.py`)

## Channels, thermodynamics and dynamics

- **[Arbitrarily delayed quantum-capacity detection in fixed dimensions](papers/delayed-quantum-capacity-in-fixed-dimensions.pdf)**: Constructs memoryless channels of fixed input, output, and environment dimensions (2, 5, 6) whose optimized coherent information vanishes through any prescribed finite block length despite positive unassisted quantum capacity.  
  Verification: [source archive](papers/delayed-quantum-capacity-in-fixed-dimensions-source.zip) · Python (`verify-seed.py`, `verify-witness.py`)

- **[Helly-type bounds for the compatibility of quantum channels independent of output dimensions](papers/helly-bounds-for-quantum-channel-compatibility.pdf)**: Proves Helly-type diamond-norm compatibility bounds for families of quantum channels sharing a common input dimension, independent of family size and output dimensions.  
  Verification: [source archive](papers/helly-bounds-for-quantum-channel-compatibility-source.zip) · Lean 4 + Python (`verify.py`, `numerics.py`)

- **[Complexity of thermal implementation of Schur channels at a single system dimension](papers/thermal-implementation-of-schur-channels.pdf)**: Establishes undecidability and arithmetic-hierarchy completeness for exact finite-Gibbs thermal realizability of Gaussian-rational Schur channels at a fixed system dimension.  
  Verification: [source archive](papers/thermal-implementation-of-schur-channels-source.zip) · Lean 4 + Python (`verify.py`, `numerics.py`)

- **[Three-band rigidity of Lindblad spectra near the maximal relaxation rate](papers/three-band-rigidity-of-lindblad-spectra.pdf)**: Proves a sharp three-band spectral splitting law near the maximal relaxation rate of finite-dimensional Lindblad generators, with exact equality cases.  
  Verification: [source archive](papers/three-band-rigidity-of-lindblad-spectra-source.zip) · Lean 4 + Python (`verify.py`, `numerics.py`)

## Operator algebras, coding and foundations

- **[Self-adjoint operator algebras are K-spaces](papers/self-adjoint-operator-algebras-are-k-spaces.pdf)**: Proves that every complex C*-algebra, including as a real Banach space, is a K-space: every scalar quasilinear map lies within a fixed multiple of its quasilinearity constant from a linear map.  
  Verification: [source archive](papers/self-adjoint-operator-algebras-are-k-spaces-source.zip) · Lean 4 + Python (`verify.py`, `numerics.py`)

- **[Expander flows and dimension-free stability of quantum probability assignments](papers/expander-flows-and-quantum-probability-stability.pdf)**: Proves a dimension-free stability theorem for nearly consistent probability assignments on two- and three-outcome POVMs on finite-dimensional complex Hilbert spaces.  
  Verification: [source archive](papers/expander-flows-and-quantum-probability-stability-source.zip) · Lean 4 + Python (`verify.py`)

- **[A dimension-free Hilbert-Schmidt de Finetti theorem for exchangeable quantum states](papers/dimension-free-hilbert-schmidt-de-finetti-theorem.pdf)**: Proves a dimension-independent finite de Finetti bound in Hilbert-Schmidt norm for arbitrary permutation-invariant density operators without assuming symmetric-subspace support.  
  Verification: [source archive](papers/dimension-free-hilbert-schmidt-de-finetti-theorem-source.zip) · Lean 4 + Python (`verify.py`)

- **[Redundancy lower bounds for exact quantum deletion correction](papers/exact-quantum-deletion-redundancy.pdf)**: Proves redundancy lower bounds for binary quantum subspace codes that exactly correct t unlocated qubit deletions, including a log2(4n) bound for a single deletion.  
  Verification: [source archive](papers/exact-quantum-deletion-redundancy-source.zip) · Python (`verify.py`)

- **[An upper bound of 25 for seven-qubit distance-two codes](papers/seven-qubit-distance-two-code-bound.pdf)**: Proves that every complex seven-qubit subspace code detecting all single-qubit errors has dimension at most 25, without assuming purity.  
  Verification: [source archive](papers/seven-qubit-distance-two-code-bound-source.zip) · Python (`verify.py`)

- **[Spectral reflection for odd-order discrete phase-point operators](papers/spectral-reflection-for-discrete-phase-point-operators.pdf)**: Proves that among odd-order finite abelian groups, the largest eigenvalue of every convex mixture of parity-based discrete phase-point operators dominates the magnitude of the smallest eigenvalue exactly in orders 3 and 5.  
  Verification: [source archive](papers/spectral-reflection-for-discrete-phase-point-operators-source.zip) · Lean 4 + Python (`verify.py`, `check.py`, `crosscheck.py`, `odd_groups.py`)

- **[Strong unextendibility of a six-parameter family of five mutually unbiased bases in dimension 12](papers/strong-unextendibility-of-five-mubs-in-dimension-12.pdf)**: Shows that a six-parameter family of five mutually unbiased bases in C^12 admits no common unbiased vector, preventing extension to a sixth mutually unbiased basis.  
  Verification: [source archive](papers/strong-unextendibility-of-five-mubs-in-dimension-12-source.zip) · Lean 4 + Python (`verify.py`, `numerics.py`)

- **[Sharp finite-precision prediction for quantum processes with finite memory](papers/finite-precision-prediction-for-finite-memory-processes.pdf)**: Bounds the adaptive operational trace-norm distance between two time-homogeneous quantum processes with bounded hidden memory dimensions across finite intervention horizons.  
  Verification: [source archive](papers/finite-precision-prediction-for-finite-memory-processes-source.zip) · Lean 4 + Python (`verify.py`)

- **[A five-variable threshold for non-Shannon constraints on pairwise entropies](papers/five-variable-entropy-threshold.pdf)**: Proves that the singleton-and-pair projections of the Shannon polymatroid cone and the closed discrete entropy cone coincide for up to four variables and separate at five or more variables.  
  Verification: [source archive](papers/five-variable-entropy-threshold-source.zip) · Python (`verify.py`)

- **[An explicit local hidden-state model for isotropic qutrits](papers/local-hidden-state-model-for-isotropic-qutrits.pdf)**: Constructs an explicit local hidden-state model for arbitrary finite measurements on one side of the two-qutrit isotropic state at visibility 16853/43008.  
  Verification: [source archive](papers/local-hidden-state-model-for-isotropic-qutrits-source.zip) · Python (`verify.py`)

- **[An analytic lower bound for projective simulation of noisy measurements](papers/projective-simulation-of-noisy-measurements.pdf)**: Derives a dimension-dependent lower bound on the visibility at which every finite quantum measurement can be simulated by randomizing over projective measurements.  
  Verification: [source archive](papers/projective-simulation-of-noisy-measurements-source.zip) · Python (`verify.py`)

- **[Pairing-dependent measurement effects for parity Fisher information](papers/pairing-dependent-measurement-effects.pdf)**: Constructs an outcome-dependent two-qubit-product measurement capturing the full symmetric logarithmic derivative Fisher information for a one-parameter qubit parity family.  
  Verification: [source archive](papers/pairing-dependent-measurement-effects-source.zip) · Python (`verify.py`)

## Release 2026-12-20

Seventeen further papers released on 2026-12-20. Each of these papers is placed in its own directory `papers/2026-12-20/<slug>/` containing the standalone PDF (`paper.pdf`), a `source-and-verification.zip` archive with its LaTeX source, verification scripts, and a pinned Lean 4.36.0 and Mathlib formalization of tractable lemmas or core theorems, together with a `README.md` describing the verification scope and a `SHA256SUMS.txt` manifest. The papers listed in the sections above are unchanged.

- **[Fixed-dimensional quantum capacity undecidability at input dimension 3 and output dimension 1775](papers/2026-12-20/fixed-dimensional-capacity-undecidability/paper.pdf)**: Proves that deciding whether a fixed-dimensional quantum channel has positive quantum capacity is undecidable already at input dimension 3 and output dimension 1775, via an explicit 175-node operator-graph compiler built on MIP* = RE.  
  Verification: [source and verification archive](papers/2026-12-20/fixed-dimensional-capacity-undecidability/source-and-verification.zip) · [README](papers/2026-12-20/fixed-dimensional-capacity-undecidability/README.md) · Lean 4 + Python

- **[Four quaternionic families suffice for all-copy optimal repeated projector tests](papers/2026-12-20/four-quaternionic-families-suffice-for-all-copy-optimal-repeated-projector-tests/paper.pdf)**: Proves that choosing uniformly among four mutually orthogonal quaternionic structures on C^4 attains the Haar optimal acceptance probability of repeated projector tests for every number of copies, and that four is the least number of families that can do so.  
  Verification: [source and verification archive](papers/2026-12-20/four-quaternionic-families-suffice-for-all-copy-optimal-repeated-projector-tests/source-and-verification.zip) · [README](papers/2026-12-20/four-quaternionic-families-suffice-for-all-copy-optimal-repeated-projector-tests/README.md) · Lean 4 + Python

- **[Experimental compatibility, mixed-time matroid rank, and the cost of an unknown question](papers/2026-12-20/experimental-compatibility-and-matroid-rank/paper.pdf)**: Characterizes when one sequential experimental design can simultaneously meet deadline-dependent learning targets, including when the question is disclosed after data collection, through mixed-time matroid-rank inequalities.  
  Verification: [source and verification archive](papers/2026-12-20/experimental-compatibility-and-matroid-rank/source-and-verification.zip) · [README](papers/2026-12-20/experimental-compatibility-and-matroid-rank/README.md) · Lean 4 + Python

- **[Universal geometry of deadline-dependent learning](papers/2026-12-20/universal-geometry-of-deadline-dependent-learning/paper.pdf)**: Establishes comparison principles and exact deadline-penalty crossover laws (with N^(1/3) and N^(1/2) scalings) for deadline-dependent statistical learning under sequential observation.  
  Verification: [source and verification archive](papers/2026-12-20/universal-geometry-of-deadline-dependent-learning/source-and-verification.zip) · [README](papers/2026-12-20/universal-geometry-of-deadline-dependent-learning/README.md) · Lean 4 + Python

- **[Quantum certainty coding and noisy fault-budget laws](papers/2026-12-20/quantum-certainty-coding-and-noisy-fault-budget/paper.pdf)**: Proves an exact adaptive trichotomy and a Kraft-type deadline-coding law for ideal quantum certainty, and a universal fault-budget law with sharp separations for certainty under unknown fault patterns.  
  Verification: [source and verification archive](papers/2026-12-20/quantum-certainty-coding-and-noisy-fault-budget/source-and-verification.zip) · [README](papers/2026-12-20/quantum-certainty-coding-and-noisy-fault-budget/README.md) · Lean 4 + Python

- **[Quaternionic design hierarchy, delayed failure, and higher-dimensional obstructions for repeated projector tests](papers/2026-12-20/quaternionic-design-hierarchy-delayed-failure-and-higher-dimensional-obstructions-for-repeated-projector-tests/paper.pdf)**: Relates full moment matching by quaternionic mixtures in C^4 to real projective designs, separates the family counts 4, 6 and 22, and analyzes delayed failure and obstructions in higher even dimensions.  
  Verification: [source and verification archive](papers/2026-12-20/quaternionic-design-hierarchy-delayed-failure-and-higher-dimensional-obstructions-for-repeated-projector-tests/source-and-verification.zip) · [README](papers/2026-12-20/quaternionic-design-hierarchy-delayed-failure-and-higher-dimensional-obstructions-for-repeated-projector-tests/README.md) · Lean 4 + Python

- **[Quantum memory advantage at identical tolerance and exact classical equivalence in sequential binary decisions](papers/2026-12-20/quantum-memory-at-identical-tolerance/paper.pdf)**: Proves that optimal quantum memory admits a dimension-preserving deterministic classical realization at exact optimality, yet constructs a fixed stationary experiment in which quantum and classical memory dimensions separate at identical near-optimal tolerance.  
  Verification: [source and verification archive](papers/2026-12-20/quantum-memory-at-identical-tolerance/source-and-verification.zip) · [README](papers/2026-12-20/quantum-memory-at-identical-tolerance/README.md) · Lean 4 + Python

- **[Memory growth hierarchies and arithmetic classification for sequential binary decisions](papers/2026-12-20/memory-growth-hierarchies-and-arithmetic-classification/paper.pdf)**: Determines the extremal memory-growth exponents of persistent storage in conditionally independent zero-error sequential binary decisions, and classifies uniform quadratic growth in a two-counter family by the continued-fraction partial quotients of its slope.  
  Verification: [source and verification archive](papers/2026-12-20/memory-growth-hierarchies-and-arithmetic-classification/source-and-verification.zip) · [README](papers/2026-12-20/memory-growth-hierarchies-and-arithmetic-classification/README.md) · Lean 4 + Python

- **[Hidden-state memory exponents, undecidability, and non-binary quantum separation in sequential decisions](papers/2026-12-20/hidden-state-memory-exponents-and-undecidability/paper.pdf)**: Constructs hidden-state embeddings realizing exponential and arbitrary rational memory-growth exponents, and proves via the DPRM theorem that distinguishing prescribed memory-growth powers can be undecidable.  
  Verification: [source and verification archive](papers/2026-12-20/hidden-state-memory-exponents-and-undecidability/source-and-verification.zip) · [README](papers/2026-12-20/hidden-state-memory-exponents-and-undecidability/README.md) · Lean 4 + Python

- **[Computability under independent noise: binary processes, hidden instructions, and entropy under corruption](papers/2026-12-20/computability-under-independent-noise/paper.pdf)**: Constructs a stationary binary process with computable finite distributions whose entropy rate remains of Turing degree 0' after independent corruption of every bit up to any prescribed computable ceiling below one half.  
  Verification: [source and verification archive](papers/2026-12-20/computability-under-independent-noise/source-and-verification.zip) · [README](papers/2026-12-20/computability-under-independent-noise/README.md) · Lean 4 + Python

- **[Constrained spectral geometry and exact golden-ratio retention](papers/2026-12-20/constrained-spectral-geometry-and-exact-golden-ratio-retention/paper.pdf)**: Proves that requiring a partial transpose to have exactly one negative eigenvalue retains more than (sqrt(5) + 1)/4 of the unrestricted negative eigenvalue for a fixed eigenvector, and that this constant is sharp.  
  Verification: [source and verification archive](papers/2026-12-20/constrained-spectral-geometry-and-exact-golden-ratio-retention/source-and-verification.zip) · [README](papers/2026-12-20/constrained-spectral-geometry-and-exact-golden-ratio-retention/README.md) · Lean 4 + Python

- **[Onset orders of PPT and Rains nonadditivity](papers/2026-12-20/onset-orders-of-ppt-and-rains-nonadditivity/paper.pdf)**: Shows that the first copy numbers n_R and n_P at which the Rains bound and the PPT relative entropy become strictly subadditive satisfy n_R <= n_P <= 2n_R, and determines exactly which pairs are realizable.  
  Verification: [source and verification archive](papers/2026-12-20/onset-orders-of-ppt-and-rains-nonadditivity/source-and-verification.zip) · [README](papers/2026-12-20/onset-orders-of-ppt-and-rains-nonadditivity/README.md) · Lean 4 + Python

- **[Direction of classical noise and entanglement irreversibility](papers/2026-12-20/direction-of-classical-noise-and-entanglement-irreversibility/paper.pdf)**: Shows that the orientation of classical noise mixed with a maximally entangled pair, invisible to partial-transpose recovery rates in the tournament case, controls the scaling of the entanglement cost.  
  Verification: [source and verification archive](papers/2026-12-20/direction-of-classical-noise-and-entanglement-irreversibility/source-and-verification.zip) · [README](papers/2026-12-20/direction-of-classical-noise-and-entanglement-irreversibility/README.md) · Lean 4 + Python

- **[Scalar trace laws on complex Grassmannians: exact harmonic gains, optimal powers and bounded tests](papers/2026-12-20/scalar-trace-laws-on-complex-grassmannians-exact-harmonic-gains-optimal-powers-and-bounded-tests/paper.pdf)**: Computes the exact harmonic-sector gains of polynomial powers of the normalized overlap and of the best bounded test on complex Grassmannians, including the power that maximizes each gain.  
  Verification: [source and verification archive](papers/2026-12-20/scalar-trace-laws-on-complex-grassmannians-exact-harmonic-gains-optimal-powers-and-bounded-tests/source-and-verification.zip) · [README](papers/2026-12-20/scalar-trace-laws-on-complex-grassmannians-exact-harmonic-gains-optimal-powers-and-bounded-tests/README.md) · Lean 4 + Python

- **[An unbounded irreducible hierarchy for quantum contraction advantage on classical channels](papers/2026-12-20/an-unbounded-irreducible-hierarchy-for-quantum-contraction-advantage-on-classical-channels/paper.pdf)**: Constructs, for every n >= 4, a classical channel whose quantum contraction advantage is invisible on every proper restriction of its inputs, so no bounded-size restriction test can certify the absence of such an advantage.  
  Verification: [source and verification archive](papers/2026-12-20/an-unbounded-irreducible-hierarchy-for-quantum-contraction-advantage-on-classical-channels/source-and-verification.zip) · [README](papers/2026-12-20/an-unbounded-irreducible-hierarchy-for-quantum-contraction-advantage-on-classical-channels/README.md) · Lean 4 + Python

- **[Identical Choi spectra with different quantum capacities](papers/2026-12-20/identical-choi-spectra-with-different-quantum-capacities/paper.pdf)**: Constructs, in every dimension d >= 3, unital channels sharing the normalized Choi spectrum of the completely dephasing channel but having different quantum capacities, including a qutrit pair with capacities log2(3) - 1 and 0.  
  Verification: [source and verification archive](papers/2026-12-20/identical-choi-spectra-with-different-quantum-capacities/source-and-verification.zip) · [README](papers/2026-12-20/identical-choi-spectra-with-different-quantum-capacities/README.md) · Lean 4 + Python

- **[Sharp contact orders for quantum state extensions and directional sensitivity](papers/2026-12-20/quantum-sensitivity-and-invisibility/paper.pdf)**: Proves a sharp universal ceiling on the rational contact order of the tangent deficit in binary quantum tests with controllable state extensions, and an exact rank-split ceiling such as order 118 for (m, l) = (2, 1).  
  Verification: [source and verification archive](papers/2026-12-20/quantum-sensitivity-and-invisibility/source-and-verification.zip) · [README](papers/2026-12-20/quantum-sensitivity-and-invisibility/README.md) · Lean 4 + Python

## Reproducing the results

Each paper in `papers/` has a PDF (`<slug>.pdf`) and a companion archive (`<slug>-source.zip`).

1. Unpack `<slug>-source.zip` into a clean directory and read its included `README.md`.
2. For packages containing a Lean 4 formalization (`lean-toolchain` and `lake-manifest.json`), run `lake build` with the pinned Lean 4 toolchain (`v4.36.0`) and Mathlib version to replay the formalized theorems and axiom checks. Each package README states explicitly which parts are formalized in Lean and which operator-level or analytical steps remain in the paper.
3. Run the supplied Python verification scripts (`python3 verify.py`, and `python3 numerics.py` where provided) using the Python packages listed in the package README.
4. Rebuild the PDF from `paper.tex` (`tectonic paper.tex`) or `manuscript.tex` (`latexmk -pdf -halt-on-error manuscript.tex`) as noted in each package README.

## AI use disclosure

Each paper includes its own AI use disclosure naming the artificial intelligence systems that assisted with mathematical reasoning, proof development, code, formalization, and manuscript preparation.

## Citation

See [CITATION.cff](CITATION.cff) or cite the Zenodo concept record [10.5281/zenodo.24882450](https://doi.org/10.5281/zenodo.24882450). Cite individual papers as: DFR. "Title." DFR · Independent Research.

## License

Licensed under [CC BY 4.0](LICENSE).
