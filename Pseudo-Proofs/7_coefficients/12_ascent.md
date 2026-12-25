---
namespace: 7_coefficients/12_ascent
imports:
  - ../1_basics/10_residual.md
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../3_interfaces/6_contracts.md
  - ../3_interfaces/7_cover.md
  - 10_centralizer.md
  - 11_tensors.md
  - 5_slots.md
  - 6_residual.md
  - 9_sweeps.md
---

# Successive affine comparisons at an aligned slot

To pass from the linear comparisons to affine transport we use the residual displacements of [HJ](../references.md#references::ref::HJ). Applying the fourth-power tests directly to affine points would require transporting terms involving the offsets. A displacement between two points instead transforms by the linear part.

There are two successive restrictions to distinguish. When we pass to the next affine fiber we select a new simple linear quotient for the actual subgroup left by the completed answer. Within a comparison on this one quotient we may restrict the allowed coset many times while keeping its ambient simple direction and its tags.

---

<a id="7_coefficients/12_ascent::lem::simple"></a>`lem::simple` << [7_coefficients/6_residual::def::aligned](6_residual.md#7_coefficients/6_residual::def::aligned), [7_coefficients/6_residual::def::parts](6_residual.md#7_coefficients/6_residual::def::parts), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Lemma (An affine action on the simple direction).**
Let $H$ be the full current allowed subgroup in the alignment. Take the simple quotient $V$ for this subgroup, with any induced affine offsets. Its affine point comparison is available with full preimages at the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes).

**Proof.**

1. **Reduction to the fixed space.** Use [effective](6_residual.md#7_coefficients/6_residual::lem::effective). If the translation kernel is transitive, [translations](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::translations) completes the calculation by a zero-dimensional quotient. Otherwise use the descended affine action of $J$ on $V$, writing its linear part as $\rho$. Its normal subgroup $R$ has invariant space $V^R$ stable under $\rho(J)$. By simplicity this is $V$ or zero.

2. **All fixed.** If $V^R=V$, the linear action factors through $Q=J/R$, which is fine. On the affine space $R$ acts by translations and hence trivially by perfection. In particular [terminal](10_centralizer.md#7_coefficients/10_centralizer::thm::terminal) applies with $M=1$, the retained cover $\widehat H$ and the inherited linear witness. This branch can use the given affine offsets as they stand.

3. **Zero fixed space.** On the companion compact projection $\widehat C$ take the conjugacy lists generating $R$ from [residual](../1_basics/10_residual.md#1_basics/10_residual::thm::residual). Denote their union by $\mathcal S$. Use each member of this union as a tag in $J$ via the normal copy of $R$ coming from $R\times1\le\Gamma_H$. This is $J$-invariant because conjugation on that copy is exactly through $\widehat C$. We have

   $$
                       |\mathcal S|\le 2^{U^{O_A(1)} k}.
   $$

   For $v\in V$ take the displacement label at $s\in\mathcal S$ to be $\partial_s(v)=s v-v$, using the genuine affine action. For any $j\in J$,

   $$
    \partial_{j s j^{-1}}(j v)=\rho(j)\,\partial_s(v),\qquad
    \partial_s(v)-\partial_s(w)=(\rho(s)-1)(v-w).
   $$

   The first identity follows by subtracting $jv$ from $j(sv)$, so the offset of $j$ cancels. The second follows by subtracting the two displacements, so the offset of $s$ cancels. Consequently the comparison is linear on each displacement and is exact. In fact if $j$ transports all displacements then $\partial_t(jv)=\partial_t(w)$ for every $t\in\mathcal S$. Thus $jv-w\in V^R=0$ since $\mathcal S$ generates $R$. The converse is the first identity.

   Apply [tagged](9_sweeps.md#7_coefficients/9_sweeps::cor::tagged) on the full effective image of bounded log order. The pair comparisons are [linear](11_tensors.md#7_coefficients/11_tensors::thm::linear) with the **same** ambient group $J$ and the restricted subcosets aligning the tags. This uses simplicity of $V$ for $J$ only. The log charge of each list calculation is $O_A(k^2/x)$ and the nesting is bounded.

4. **Restoring the groups.** In all cases lift the full solution groups through the maps of [effective](6_residual.md#7_coefficients/6_residual::lem::effective) and project to $H$ by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). The projected sets are exact since every actual affine action came from $H$, and every member of $H$ had a genuine lift. The same argument applies to the two self-comparisons. $\blacksquare$

---

<a id="7_coefficients/12_ascent::lem::aligned"></a>`lem::aligned` << [7_coefficients/6_residual::def::aligned](6_residual.md#7_coefficients/6_residual::def::aligned), [3_interfaces/6_contracts::def::support](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::support), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Lemma (One complete pair equation).**
Use a slot from [prepare](5_slots.md#7_coefficients/5_slots::lem::prepare) for $B=\ker(G\to C)$. In either affine task of [comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison) the complete transport of a value at this slot to a value at another specified slot is computable in any allowed subcoset, at the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes).

**Proof.**

1. **Identifying the slots.** Use the explicit action on tags to find the permitted tag maps. On success use a permitted representative to pull the target back, including its translation from [slot](5_slots.md#7_coefficients/5_slots::def::slot). At a source tag $tG'$ with space $tY$ take any lift $\hat t$ to $D$. Transport [companion](5_slots.md#7_coefficients/5_slots::lem::companion) to

   $$
       D'_t=\hat tD'\hat t^{-1}\ \longrightarrow\ G'_t=tG't^{-1}.
   $$

   Use the original companion maps at $\hat t^{-1}d\hat t$ for $d\in D'_t$. To recover the original compact projection of $d$, conjugate the corresponding output by the projection of $t$ to $C$. This preserves the kernel and order bounds up to conjugation. For the linear action $\rho_t$ on $(tY)^*$ and $\rho_0$ on $Y^*$ we have

   $$
      (\theta_t v)(f)=v(tf),\qquad
      \theta_t\rho_t(h)=\rho_0(t^{-1}ht)\theta_t
          \quad(h\in G'_t).
   $$

   This verifies the transported linear factorization. Keep the offsets and support tests at the actual source subgroup. The element $t$ need not preserve the affine fiber.

2. **Current simple quotients.** Pass to prime coordinates and apply the simple option of [successive](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::successive). At every quotient use the attained subgroup $H$ and its full preimage in $D'_t$. By [inherit](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::inherit) the linear module at that step is a subquotient of the original module with the indicated duals and scalar changes. In particular, if that module came from a quotient of row spaces, we can use the support bound on that quotient or its dual for this subgroup. The new offsets do not enter the linear support test.
   If the original compact projection is medium then so is every companion compact projection, since its kernel over the original projection is fine. In this case there are no heavy factors. Otherwise the support input is used on this actual $H$, by [weights](6_residual.md#7_coefficients/6_residual::lem::weights).
   Thus [simple](#7_coefficients/12_ascent::lem::simple) is applicable with all the offsets on this new affine fiber.

3. **Lifting the answers.** After each completed simple comparison restrict the real subgroup, restoring the representative as in [successive](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::successive). The compact projection and the simple module may change. Keep the same slot and original witnesses throughout. At the end restore the permitted map of tags. There are at most the initial prime dimension many such steps on either homogeneous side and on the cross.
   The number of calls therefore multiplies the cost by at most a polynomial in the explicit dimensions. Each subgroup is recompressed on the starting domain. Kernels and matrices are obtained from those domains and the original maps, and all coordinates of current subspaces can be kept as bases in the original slot. This avoids any increase in the polynomial exponent with the number of quotients. $\blacksquare$

---

<a id="7_coefficients/12_ascent::thm::positions"></a>`thm::positions` << [3_interfaces/6_contracts::def::comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Theorem (Affine transport via prescribed positions).**
Each affine operation of [comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison) reduces to prescribed-position operations using the same bounds on the two coordinates as in that affine operation. This takes polynomially many position calls on retained domains of fixed power and additional work within [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes).

**Proof.**

Twist the allowed coset to its subgroup and use this initial group $G$ with its actual projections. The subgroup $B=\ker(G\to C)$ is fine by the second-coordinate bound in the first task and by hypothesis in the third task. Its preimage on the supplied witness cover is fine by the section rule for extensions. Apply [prepare](5_slots.md#7_coefficients/5_slots::lem::prepare).
Use the resulting grades as a fixed flag in [successive](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::successive). The group which remains at a grade can be a proper subgroup of $G$.

At this grade the position set consists of the retained tags. Its values are the source and target evaluations as linear forms at those tags. The affine offsets act by the genuine formula of [slot](5_slots.md#7_coefficients/5_slots::def::slot) with the offsets induced by the previous fiber. Compute every pair table entry by [aligned](#7_coefficients/12_ascent::lem::aligned) in this attained group.
Use both sets of values in making the table, including the entries between values on the same side. All pair maps come from the acting group and are the full transporters, so the identity, inverse and composition laws hold. A move between different initial slot orbits is disallowed.

The prescribed-position test requires **one** element of the attained group to satisfy the appropriate table entry at every tag. This enforces precisely the entire grade equation, because the evaluations separate rational points even when the chart fields of different components differ. The position set for one grade is bounded by $2^{O_A(k)}$. The number of grades and pairs is polynomial in the original description and the retained degree.
Recompress after each grade on the original domains and pull back all answers, as in [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). Table entries place no further copies of the group on the retained domains. Their generators can be stored on the same initial domains throughout. Failures of a cross constraint do not suppress either initial homogeneous run.
This proves the reduction and its cost. $\blacksquare$
