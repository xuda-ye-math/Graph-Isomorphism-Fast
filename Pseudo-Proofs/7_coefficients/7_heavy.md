---
namespace: 7_coefficients/7_heavy
imports:
  - ../1_basics/10_residual.md
  - ../3_interfaces/6_contracts.md
  - 3_frames.md
  - 6_residual.md
---

# Fixed vectors for defining factors

Here the coefficient prime agrees with the defining prime of the factors under consideration. A support bound on cycle characters gives a different kind of support for vectors. A nonzero vector can be fixed by an entire classical group off a few axes. We use the maximal-character argument of [HJ](../references.md#references::ref::HJ) on simple modules in the attained group, where translates of one nonzero vector suffice for a span.

---

<a id="7_coefficients/7_heavy::lem::profile"></a>`lem::profile` << [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [7_coefficients/6_residual::def::aligned](6_residual.md#7_coefficients/6_residual::def::aligned), [7_coefficients/6_residual::def::parts](6_residual.md#7_coefficients/6_residual::def::parts)

**Lemma (Bounds at the two cutoffs).**
In the current alignment all simple factors of $T_p$ and $T_o$ have natural dimensions $n_i$ and matrix field sizes $q_i$ with

$$
 n_i\log q_i=O_A(k),\qquad n_i\ge c_A k/x^2,\qquad
 \log q_i=O_A(x^2).
$$

There are $O_A((1+C_0)x^2)$ such factors. For $T_{\rm h}$ one can replace $x^2$ by $x$ in the dimension and field bounds. For $T_{\rm m}$ the order of each natural perfect matrix group has logarithm $O_A(k^2/x)$. All ranks exceed any fixed polynomial in $U$ required for the frame constructions at a sufficiently large polynomial floor in $U$.

**Proof.**

Apply [large](../1_basics/10_residual.md#1_basics/10_residual::lem::large) to the retained projection with log order at most $(C_0+O_A(1))k^2$, at normalized cutoffs $\Theta_A(x^{-2})$ and $\Theta_A(x^{-1})$. In fact, put $\theta=D_{\rm cut}\gamma^2$ or $C_{\rm test}\alpha^2$ for the two normalized cutoffs. A factor above this cutoff satisfies $n_i^2\log q_i>\theta k^2$. Combining this with $n_i\log q_i=O_A(k)$ gives $n_i=\Omega_A(\theta k)$ and $\log q_i=O_A(\theta^{-1})$. Dividing the compact log-order bound by the smaller cutoff gives the count.

On a medium factor the natural group has only a scalar kernel over its simple quotient.
This kernel has size at most $q_i$, while the simple quotient has log order at most $C_{\rm test}\alpha^2 k^2$. This gives the last order bound at the polynomial floor. $\blacksquare$

---

<a id="7_coefficients/7_heavy::lem::generation"></a>`lem::generation` << [3_interfaces/6_contracts::def::support](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::support), [7_coefficients/6_residual::def::aligned](6_residual.md#7_coefficients/6_residual::def::aligned), [7_coefficients/6_residual::def::parts](6_residual.md#7_coefficients/6_residual::def::parts), [7_coefficients/3_frames::def::support](3_frames.md#7_coefficients/3_frames::def::support)

**Lemma (Spanning a simple direction).**
Use the effective group $J$ on the simple dual $\mathcal A$ and the parts of its retained compact coordinate. The images $S$ in $T_{\rm h}$ of products of full supported groups, each with the ambient type and omission at most $10 b_*$, satisfy

$$
                     \mathcal A=\sum_S \mathcal A^{\pi_p^{-1}(S)} .
$$

Here $\pi_p^{-1}(S)$ is taken in $R_p$, including $P_p$. For any four of the indicated stabilizing groups their intersection contains one with omission at most $80 b_*$ per factor.

**Proof.**

1. **Restriction to the heavy product.** By [weights](6_residual.md#7_coefficients/6_residual::lem::weights) the action descends through $P_p$ and each heavy factor has its stated support bound. The preimage of $T_{\rm h}$ is normal in $J$. Its restriction to $\mathcal A$ is semisimple. Indeed a simple submodule for this normal subgroup exists, and its $J$-translates are simple submodules whose sum is all of $\mathcal A$ by irreducibility.
   Thus it suffices to prove the conclusion for each simple $T_{\rm h}$-submodule over $\mathbb F_p$.

2. **A character of maximum support.** On such a submodule extend scalars to split the cycle families. They commute across factors in the natural central product. The product action on the module therefore admits simultaneous weights, even when different factors use different cycle lengths. These are statements on $T_{\rm h}$ itself. No commutativity of separately chosen lifts on an earlier reference is needed. Pick an occurring weight maximizing the total number of nontrivial cycle characters. In every factor at most $b_*$ entries of this weight are nontrivial.
   Remove their axes and the matching partners, at most $10 b_*$ dimensions. In the linear model use the corresponding direct complement, and in the form models the orthogonal complement of the removed pairs.

   Let $D$ be the nonzero space on which only the selected nontrivial eigenvalues are imposed. All other listed cycles act trivially on $D$. Indeed the remaining operators diagonalize there and a nontrivial eigenvalue of any one of them would increase the chosen support.

3. **The complementary groups.** For each factor the full perfect group on its remaining summand commutes with the selected cycles and therefore preserves $D$. It contains an unused cycle because the original list in that factor has more than $b_*$ cycles. The cycle has noncentral natural image, so its normal closure in the full perfect group is the whole group by simplicity modulo the center. The group fixes $D$ pointwise. This holds for each factor.

4. **Descent and span.** A nonzero common fixed space remains nonzero over the original field by linear equations. Translate a nonzero rational fixed vector by $T_{\rm h}$. These translates span the chosen simple submodule and are fixed by the corresponding conjugate supports. Only inner conjugations of the actual natural groups have been used to obtain this span.
   The final assertion is [intersection](3_frames.md#7_coefficients/3_frames::lem::intersection) on each natural space before projection. The trivial heavy product uses the identity support and $P_p$ already acts trivially. $\blacksquare$

---

<a id="7_coefficients/7_heavy::cor::coefficients"></a>`cor::coefficients` << [3_interfaces/6_contracts::def::support](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::support), [7_coefficients/6_residual::def::aligned](6_residual.md#7_coefficients/6_residual::def::aligned), [7_coefficients/6_residual::def::parts](6_residual.md#7_coefficients/6_residual::def::parts)

**Corollary (Four multiplicity vectors).**
Suppose a projection on a scalar extension of $\mathcal A$ commutes with $R_p$ and has image $H_0\otimes D_0$ over an algebraic closure, with $H_0\ne0$ and $R_p$ acting on $D_0$ alone. The fourth power $D_0^{\otimes4}$ is spanned by tensors fixed by preimages of full heavy supports omitting at most $80 b_*$ dimensions per heavy factor.

**Proof.**

Let $e$ denote the specified projection. Choose a nonzero $\lambda\in H_0^*$. The map

$$
              a\longmapsto (\lambda\otimes 1)e(a)
$$

is $R_p$-equivariant because $R_p$ acts on the second tensor factor alone. It is onto $D_0$ since for any $d\in D_0$ we may use $e(a)=h\otimes d$ with $\lambda(h)=1$. Apply this map to spanning vectors from [generation](#7_coefficients/7_heavy::lem::generation) after scalar extension. Each resulting coefficient is fixed by the same supporting group as its source.
The pure tensors of four coefficients span the fourth tensor power and the intersection assertion in [generation](#7_coefficients/7_heavy::lem::generation) supplies a common support. $\blacksquare$
