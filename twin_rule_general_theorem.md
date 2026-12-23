# Theorem 16 (draft): the dephased twin is separable for every circuit of controlled gates

Written by Claude, 23 Dec 2026. Hand proof; needs a second human reader. Numerical check: general_twin_check_b.ipynb, H1 (not run yet).

**Setting.** n qubits, any n. The start state is a product state (or any fully separable state). Data and trainable angles enter through
single-qubit gates. The two-qubit gates are controlled gates G = |0><0| x I + |1><1| x U with any single-qubit U, any order, any wiring, any
number of layers. The twin applies full Z-dephasing to the control right before each G.

**Claim.** The twin's state is fully separable after every gate, for all inputs and all parameter values.

**Proof.** Let the state before a step be a sum over k of p_k (s_k1 x ... x s_kn), a mixture of product states.
1. A single-qubit gate changes one factor of each term. Each term stays a product.
2. Dephasing control c replaces s_kc by a |0><0| + b |1><1| with a, b >= 0, a + b = 1. Each term splits into two product terms.
3. G leaves the |0> term alone. In the |1> term it replaces the target factor s_kt by U s_kt U-dagger. Both terms stay products.
So the state is again a mixture of product states. Induction over the gates completes the proof. QED

**Corollary (any circuit).** Every two-qubit gate can be written with CNOTs and single-qubit gates (textbook result). So a twin of this kind exists
for every gate-model circuit that starts in a product state.

**What it does NOT say**
- The twin is not unique. It depends on which qubit is called the control and on how a gate is split into controlled gates. For the
  CNOT, dephasing the target instead gives a different circuit. The choice must be written down before training.
- It says nothing about accuracy or loss. How much a twin loses or gains is an empirical question for each circuit and dataset.
- It does not separate entanglement from coherence.
- A start state that is already entangled, or a joint measurement at the readout, is outside the setting.

**Novelty.** The ingredients are standard (a dephased control is a classical bit; measurement plus a conditional gate is a local
operation with classical communication). The use as a same-gate control for trained circuits is the contribution. No separate
literature search has been done for this general statement.
