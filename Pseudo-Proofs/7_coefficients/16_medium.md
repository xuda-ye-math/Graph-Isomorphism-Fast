---
namespace: 7_coefficients/16_medium
imports:
  - ../1_basics/10_residual.md
  - ../1_basics/11_implicit.md
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../3_interfaces/6_contracts.md
  - ../5_core/2_retained.md
  - ../5_core/4_mixed.md
  - 14_generated.md
  - 9_sweeps.md
---

# Medium addresses and a compact palette

We prove the address comparisons of [HJ](../references.md#references::ref::HJ). A map from medium addresses to a compact palette relates two permutation actions. Once we know its nonempty fibers, the two induced permutations of those fibers must agree up to a known relabeling. Only the address action is known to be medium a priori. An orbit coloring makes the remaining palette action medium too. The kernel of the action on the used palette need not be medium.

---

<a id="7_coefficients/16_medium::lem::diagonal"></a>`lem::diagonal` << [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/11_implicit::def::data](../1_basics/11_implicit.md#1_basics/11_implicit::def::data), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts)

**Lemma (Medium positions).**
On a faithful retained permutation domain with a supplied invisible normal subgroup and medium quotient, one can impose a retained positioned map table under any allowed maps at the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes).

**Proof.**

Being medium is a condition on simple sections. The section rule for extensions therefore gives closure under products and extensions, and the class contains all nilpotent groups. Use [diagonal](../1_basics/11_implicit.md#1_basics/11_implicit::lem::diagonal) with the ordinary string algorithm of [strings](14_generated.md#7_coefficients/14_generated::thm::strings).
Every faithful domain and every string position set there is a fixed power of retained sizes. The supplement over the invisible denominator $N$ is in the same class. Take preimages inside the original allowance, adjoining $J\cap N$ for an allowance $\tau J$. The number of calls is polynomial in these sizes. $\blacksquare$

---

<a id="7_coefficients/16_medium::lem::palette"></a>`lem::palette` << [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [5_core/4_mixed::def::data](../5_core/4_mixed.md#5_core/4_mixed::def::data), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts)

**Lemma (Maps to a compact palette).**
Let $G\le C\times L$ with $C$ compact and $L$ medium. Suppose a retained address set $I_0$ is acted on through the second projection and a retained palette $Z_0$ through the first, both on the supplied group. The exact transport of maps $I_0\to Z_0$ in any allowed subcoset has the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes). This also holds for binary relations in $I_0\times Z_0$.

**Proof.**

1. **Naming the parts.** Pull the target back by the initial representative. If $I_0$ is empty all permitted maps work. Otherwise align the equality relations of the two maps under the second projection by [strings](14_generated.md#7_coefficients/14_generated::thm::strings) on ordered pairs. Lift the entire answer and on success pull the target back again.

   The remaining group $G_1$ preserves the common partition into fibers of $f,f'$. Put $Z=f(I_0)$ and $Z'=f'(I_0)$. These sets can differ, but $t:Z\to Z'$ taking $f(i)$ to $f'(i)$ is a bijection. Let $p(g)$ be the permutation of parts named by $f$ and $c(g)$ the permutation of $Z_0$. Then $P=p(G_1)$ is medium by factorization through the second projection. As $f$ maps onto $Z$, transport means

   $$
      c(g)f(i)=f'(gi)=t p(g)f(i)\quad(\forall i),
                \qquad\text{or equivalently}\qquad c(g)|_Z=t p(g).
   $$

2. **Testing the compact permutation.** On $Z_0^{18}$ color tuples in $Z^{18}$ by their $P$-orbits, all others blank. Transport these colors by $t$ to $(Z')^{18}$ for the target and leave all remaining tuples blank. Use [ordinary](../5_core/2_retained.md#5_core/2_retained::thm::ordinary) under the attained compact projection with $s=\lceil x\rceil$. This is necessary by the displayed equation. On success lift the entire answer $bG_2$ in $G_1$. Constant tuples force $c(b)Z=Z'$ and $c(G_2)Z=Z$.

   Each $c(a)|_Z$ for $a\in G_2$ preserves every $P$-orbit on $Z^{18}$. Thus $P_1=\langle P,c(G_2)|_Z\rangle$ has the same $18$-tuple orbits as $P$. A nonabelian simple section violating either medium bound has order above $\mu_*!$ at the polynomial floor, since the log-order cutoff is $\Theta_A(k^2/x)$ and the alternating degree bound is $2^{\eta k}$ with $\eta\asymp x^{-3}$. Its least index exceeds $\mu_*$. By [transfer](../1_basics/10_residual.md#1_basics/10_residual::lem::transfer) this section would occur in $P$. Thus $P_1$ is medium.

   For $g=ba$ it remains to test

   $$
       c(a)|_Z=t' p(a),\qquad
       t'=(c(b)|_Z)^{-1} t p(b)\in\operatorname{Sym}(Z).
   $$

   Use [strings](14_generated.md#7_coefficients/14_generated::thm::strings) in the actual image of $G_2$ by $(p,c|_Z)$, a subgroup of $P_1\times P_1$. Compare the diagonal in $Z\times Z$ to the graph of $t'$. This imposes exactly the last equation since the images are $(p(a)z,c(a)z)$ for $z\in Z$. Both permutations come from the same $a$. The kernel on these copies need not be medium.

3. **Relations.** View a relation as a map sending each address to its subset of the palette. Align the multiset of these subsets, including empty values, in the actual compact group by [lists](9_sweeps.md#7_coefficients/9_sweeps::lem::lists). A test of one prescribed subset image is an ordinary compact string test.
   After lifting and translating, the distinct occupied subsets are a common explicit palette, permuted through the attained compact coordinate. Their number is at most the number of addresses. Use the map case on this supplied action. Equality of subsets at the required addresses is equivalent to equality of the relation. Only occupied subsets enter the new palette, even though the set of all subsets can be too large to list.

4. **Restoration and cost.** Every alignment and final comparison uses [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations) to retain the whole preimage. Restore all witnesses and run the homogeneous problems also in case of a failed cross by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). The tuple and relation domains have fixed retained powers.
   The expanded unions in an occupied compact computation only occur inside that computation. This proves the cost. $\blacksquare$

---

<a id="7_coefficients/16_medium::cor::addresses"></a>`cor::addresses` << [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [5_core/4_mixed::def::operations](../5_core/4_mixed.md#5_core/4_mixed::def::operations), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts)

**Corollary (Second-coordinate addresses).**
If $C$ is compact and $L$ medium, one can intersect mixed cosets and can impose any retained table of prescribed maps at second-coordinate addresses at the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes).

**Proof.**

The three operations for the medium class are [strings](14_generated.md#7_coefficients/14_generated::thm::strings), [palette](#7_coefficients/16_medium::lem::palette) and [diagonal](#7_coefficients/16_medium::lem::diagonal). Use [diagonal](../5_core/4_mixed.md#5_core/4_mixed::lem::diagonal) and [addresses](../5_core/4_mixed.md#5_core/4_mixed::lem::addresses) with these operations.
The compact occupied calculations in those reductions use the same retained faithful coordinate with reciprocal accuracy $x$. Only polynomially many calls on fixed retained powers occur. Every projected test takes the full inverse image. $\blacksquare$
