# Step 3d theory (22 Dec 2026, Claude, hand-derived): why the dephased ring has no degree-2 terms at 6 and 8 qubits

Status: Theorem 4 has a complete proof below, and its formula reproduces the support sets that the user's Fix 11 run
printed for n = 4, 6, 8 ([SUPPORT] lines in f11_checks.txt, 17 Dec). Proposition 13 is computer-assisted: a single
random-weight witness plus Gate 3 Theorem 2b. Lemma 5 is exact algebra. All three are re-checked numerically by
step3d_check.ipynb (no training) before they are used. Nothing here is a training result.

Setting and notation: as in Gate 3 Section 0 (product encoding RY(x_q)|0>, L = 2 layers of RY then RZ on every qubit,
then the CNOT ring (0,1), (1,2), ..., (n-1,0) in this order, final RY, readout <Z_q>). M3 = unitary, M3D = every control
fully Z-dephased just before its CNOT. A "degree-k term" of a function of x is a Fourier term whose set of inputs with
nonzero frequency has exactly k elements (Gate 3 Theorem 1: all frequencies are in {-1, 0, 1}).

## Theorem 4 (minimum degree of the dephased ring)
For the CNOT ring with L = 2 and any n >= 3, at ANY weights (trained or not), output q of M3D is
    <Z_q>_M3D(x) = c_q * prod_{i in A_q} cos(x_i + a_i),
with the input sets
    A_0 = {0} u {odd i <= n-1}                       if n is even,      A_0 = {even i, 2 <= i <= n-1}   if n is odd,
    A_k = P_k u {k+1, ..., n-1}  for 1 <= k <= n-1,  where P_k = {j < k : j and k have different parity}.
So deg(q) = |A_q|:  |A_k| = ceil(k/2) + (n-1-k),  |A_0| = 1 + n/2 (n even) or (n-1)/2 (n odd).
The smallest degree is ceil((n-1)/2). Hence:
  (a) every output of M3D, and every linear head on top of it (every logit), has NO Fourier term of degree
      below ceil((n-1)/2);
  (b) degree-2 terms exist only for n <= 5. At n = 6 the smallest degree is 3, at n = 8 it is 4.
Values: n = 4: degrees (3, 3, 2, 2); n = 6: (4, 5, 4, 4, 3, 3); n = 8: (5, 7, 6, 6, 5, 5, 4, 4).
These equal the Fix 11 [SUPPORT] printout for n = 4, 6, 8 exactly (input sets too).

Proof. By Theorem 3 (C* holds for the ring), <Z_q> = c_q prod_{i in A_q} cos(x_i + a_i), where A_q is the set of
layer-1 measurement bits m_i in the GF(2) sum that qubit q carries at readout (later RY are bit-flip channels and add
only weight-dependent factors to c_q; RZ do nothing). Track the data part of each bit as a subset of {0..n-1}
(XOR = symmetric difference).
Layer 1 (bits start as B_k = {k}): CNOT (k-1, k) for k = 1..n-1 gives B_k = {0, ..., k}; the closing CNOT (n-1, 0)
gives B_0 = {0} xor {0..n-1} = {1, ..., n-1}.
Layer 2 (start C_k = B_k): C_1 = B_1 xor B_0 = {0} u {2..n-1}. For k >= 2, C_k = {0..k} xor C_{k-1}.
Induction: if C_{k-1} = P_{k-1} u {k..n-1}, then {0..k} and C_{k-1} share exactly P_{k-1} u {k}, so
C_k = ({0..k-1} \ P_{k-1}) u {k+1..n-1}. P_{k-1} holds the j < k-1 whose parity equals that of k; removing them from
{0..k-1} leaves the j < k whose parity differs from k (j = k-1 included), which is P_k. Base case
C_1 = P_1 u {2..n-1} with P_1 = {0}. Closing CNOT: C_0 = B_0 xor C_{n-1} = {1..n-1} xor P_{n-1}; for n even
P_{n-1} = {even j <= n-2}, so C_0 = {0} u {odd j}; for n odd P_{n-1} = {odd j <= n-2}, so C_0 = {even j >= 2}.
Counting: |P_k| = ceil(k/2). Each factor cos(x_i + a_i) has frequencies +-1 only, so output q has exactly one Fourier
subset, A_q, of degree |A_q| (when c_q != 0). |A_k| = ceil(k/2) + n-1-k is smallest at k = n-1, giving ceil((n-1)/2),
and |A_0| >= that value. A linear head mixes outputs but cannot create new subsets. QED.

Remark. The theorem is about the function class, at every weight setting, so it also covers the TRAINED M3D. It says
nothing about whether degree-2 terms are useful for the labels; that is what the Step 3d runs test.

## Proposition 13 (the unitary ring has degree-2 terms at 6 and 8 qubits) - computer-assisted
For the unitary ring M3 at n = 6 and n = 8 (L = 2), the degree-2 Fourier coefficients of the outputs are nonzero for
almost every weight setting.
Argument. Each Fourier coefficient is a trigonometric polynomial in the weights (Gate 3 Theorem 2b). A nonzero
trigonometric polynomial vanishes only on a set of measure zero. So one weight point where some degree-2 coefficient is
clearly nonzero (far above float64 rounding) proves it for almost every weight. step3d_check.ipynb computes this witness
with the exact 3^n-point DFT (Gate 3 Theorem 2a) at random weights (3 draws per n) and at initial-scale weights.
Earlier evidence (Step 3b, exploratory): trained M3 puts 0.57-0.79 of its logit energy at degree 2 at every n.

## Lemma 5 (exact degree filter; used to REMOVE degree-2 terms from M3 in arm N-b)
Let f be any band-limited head output (Gate 3 Theorem 1), f = sum_T f_T with f_T the part on input subset T.
Shifting one input by pi flips the encoded Bloch vector, so f(x + pi e_i) flips the sign of every f_T with i in T:
    f(x + pi s) = sum_T (-1)^{|T n s|} f_T(x)   for s in {0,1}^n.
Hence the degree-k part is
    f_(k)(x) = 2^{-n} sum_{s in {0,1}^n} K_k(|s|) f(x + pi s),   K_k(w) = sum_j (-1)^j C(w, j) C(n-w, k-j)
(K_k = Krawtchouk polynomial). This is exact, differentiable in the weights and in x, and costs 2^n circuit
evaluations (64 at n = 6, 256 at n = 8). The model "M3 without degree 2" is f - f_(2).

## What these mean for the Step 3d design
- S (sufficiency): M3D cannot have degree-2 terms (Theorem 4) while M3 can (Prop 13). Give M3D the degree-2 terms as
  classical features: the 4 C(n,2) functions cos/sin x_i * cos/sin x_j span the WHOLE degree-2 Fourier space, so
  M3D+D2 can represent any degree-2 part M3 could make, and more.
- N (necessity, b): f - f_(2) is M3 with exactly its degree-2 part removed (Lemma 5); everything else is unchanged.
- C (specificity): matched number of degree-3 features (M3D+D3). M3D already has degree-3 terms at n = 6, so this is a
  conservative control; at n = 8 (lowest M3D degree 4) degree-3 features are new to M3D too.
- Caveat to state in the paper: D2 features are richer than what M3 can reach, so S shows that degree-2 terms are
  SUFFICIENT to close the gap, not that M3 uses exactly the same ones. N-b is the arm that ties the gap to M3's own
  degree-2 part.
