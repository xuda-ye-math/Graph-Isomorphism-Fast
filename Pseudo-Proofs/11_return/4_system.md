---
namespace: 11_return/4_system
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../3_interfaces/1_model.md
  - ../6_literal/7_state.md
  - ../6_literal/8_field.md
  - 1_sizes.md
---

# The actual groups at a field comparison

In the field step of [HJ](../references.md#references::ref::HJ), two maps with the same shared motion can have different displacements on the coefficient spaces. Their possible differences depend on which affine point conditions are already enforced. We first describe this ambiguity on the original comparison. We then explain how to use a newer field group on that same comparison without discarding any of its old kernel.

---

<a id="11_return/4_system::def::side"></a>`def::side` << [3_interfaces/1_model::def::system](../3_interfaces/1_model.md#3_interfaces/1_model::def::system), [3_interfaces/1_model::def::task](../3_interfaces/1_model.md#3_interfaces/1_model::def::task), [6_literal/8_field::def::entrance](../6_literal/8_field.md#6_literal/8_field::def::entrance), [11_return/1_sizes::def::residual](1_sizes.md#11_return/1_sizes::def::residual)

**Definition (One homogeneous comparison before the new equations).**
Use one homogeneous side of a literal translation comparison. Let $\Gamma$ be its true group and $\Gamma^\circ$ its literal envelope as in [system](../3_interfaces/1_model.md#3_interfaces/1_model::def::system). They have the same attained top image in $C_{\mathrm{in}}\times L_{\mathrm{top}}$. Write $C$ for the attained projection to the original compact coordinate $C_{\mathrm{in}}$. We write $\sigma$ for the shared motion and reserve $h$ for the rank of a field block.

The top map $\nu$ factors through $\sigma$. At top identity we have the groups $T,V$ below. At identity of the whole shared motion we have $B,A_0$, respectively.

$$
\begin{aligned}
 T&=\ker(\nu|_{\Gamma^\circ}), & V&=\ker(\nu|_\Gamma),\\
 B&=\ker(\sigma|_{\Gamma^\circ}), & A_0&=\ker(\sigma|_\Gamma)=B\cap V .
\end{aligned}
$$

Write $\mathcal M=\bigoplus_{i\in I}\mathcal M_i$ for the original direct sum of coefficient spaces over $\mathbb F_p$. Retain its genuine affine action $(m,d)$, including the permutations of positions in $m$. In a translation comparison $B$ acts trivially on the positions and $m(B)=1$. Put

$$
       U=d(B),\qquad D'=U^\perp,\qquad D=d(A_0)^\perp .
$$

All annihilators here are in the ordinary linear dual, identified with the additive character dual by a nonzero character of $\mathbb F_p$. For $E\le\mathcal M^*$ write $E[Y]$ for the subspace of rows vanishing outside $Y\subseteq I$.

For example, if a true map $g$ realizes the specified motion, its lifts with that motion in the two groups are $Bg$ and $A_0g$. Their respective displacements range over

$$
        d(g)+U,\qquad d(g)+d(A_0).
$$

Indeed $d(bg)=d(b)+d(g)$ for $b\in B$. Thus $D'\le D$ gives the equations common to both correction problems. The additional equations for correcting by true maps are represented by $D/D'$ once those in $D'$ hold.

For $C$ take the residual part $R=R_p$, its $p$-core $Z=O_p(R)$ and the quotient $Q=R/Z$ of [residual](1_sizes.md#11_return/1_sizes::def::residual). In the original envelope put

$$
  \mathcal R=\nu^{-1}(R\times1),\qquad
  T^+=\nu^{-1}(Z\times1),\qquad
  \pi_b:\mathcal R\longrightarrow Q,\qquad
  \Lambda=I/T^+ .
$$

The map $\pi_b$ sends $g$ with $\nu(g)=(r,1)$ to $rZ$. For the true group take the same map on the intersections of these preimages with $\Gamma$. The set $\Lambda$ consists of the $T^+$-orbits on $I$. For $R\ne1$ the alternatives of [detector](../6_literal/8_field.md#6_literal/8_field::lem::detector) are the **moving case** when $Q$ acts nontrivially on $\Lambda$ and the **stationary case** when $Q$ fixes every class. In the latter case individual positions within a class can still move.

---

<a id="11_return/4_system::lem::public"></a>`lem::public` << [def::side](#11_return/4_system::def::side)

**Lemma (Joint images).**

1. $\pi_b$ is surjective with kernel $T^+$. The groups $\mathcal R,T^+$ are normal in $\Gamma^\circ$ and $T^+/T$ is a $p$-group. The same assertions on $\Gamma$ hold with $V$ in place of $T$.
2. The space $U$ is invariant under the linear action $m(\Gamma^\circ)$. The spaces $D'$ and $D$ are invariant under the dual actions of $m(\Gamma^\circ)$ and $m(\Gamma)$, respectively. For $Y\subseteq I$, the annihilator of $\operatorname{pr}_Y U$, extended by zero outside $Y$, is exactly $D'[Y]$.
3. In the representation with earlier private witnesses exposed, one obtains the same joint public images for these preimages, kernels, and the stabilizers of specified original readings. One can use this representation to prove statements about the spaces in part 2. One cannot thereby replace the prescribed domain of an older affine point condition.

**Proof.**

1. **Top.**
   By [detector](../6_literal/8_field.md#6_literal/8_field::lem::detector), the joint top contains $R\times1$ for both $\Gamma^\circ$ and $\Gamma$. The two preimages are normal since $R,Z$ are characteristic in $C$. Thus $\pi_b$ induces $\mathcal R/T^+\cong Q$, and $\nu$ induces $T^+/T\cong Z$. The same maps on the true intersections give the corresponding isomorphisms.
2. **Linear images.**
   The affine law gives

   $$
      d(gbg^{-1})=m(g)d(b)\qquad (b\in B,\ g\in\Gamma^\circ)
   $$

   since $m(b)=1$. The map $d|_B$ is a homomorphism, so $U$ is a subspace. Apply the same formula on $A_0$ for $g\in\Gamma$. Dualize, and use $(\operatorname{pr}_Y^*\varphi)(u)=\varphi(\operatorname{pr}_Y u)$ for the support identity.
3. **Public data.**
   By [representation](../6_literal/8_field.md#6_literal/8_field::prop::representation), the joint image includes $\nu,\sigma$, all active positions, their true indicated paths and local maps, and the pair $(m,d)$. It is unchanged for the envelope and, separately, for the true reference.
   The conditions selecting the subgroups in part 1, the shared identity and the indicated fixed readings all take inverse images of conditions on this one joint image. Thus their further projections are also unchanged. In particular the orbit of a second position after one such fixing condition is the same orbit. The argument makes no identification of the extra hidden choices in the two presentations. $\blacksquare$

---

<a id="11_return/4_system::def::later"></a>`def::later` << [def::side](#11_return/4_system::def::side), [11_return/1_sizes::def::field](1_sizes.md#11_return/1_sizes::def::field), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts)

**Definition (An aligned later test).**
Allow either [side](#11_return/4_system::def::side) or the packet entrance of [entrance](../6_literal/8_field.md#6_literal/8_field::def::entrance). Both use the same definitions of $\nu,\Gamma^\circ,\Gamma,T,V,\mathcal R,T^+$ and $\pi_b$. The packet case uses these groups here only for the top argument.

In an **aligned test** the current group of allowed maps retains the original compact coordinate and access to the required earlier references. At a completed product take the preimage over its **entire** recorded exterior. At a live affine condition take its group after the predecessors and before this new point condition. Take the full preimage of a restriction while the projections needed by the test are still present.

Let $C_1\le C$ be the current compact projection and use the residual at the same cut. The current joint top contains $R_{1,p}\times1$, as it does for a medium second coordinate by part 4 of [retained](1_sizes.md#11_return/1_sizes::lem::retained). Choose a heavy defining-$p$ factor in $Q_{1,p}$ and nested field and prime blocks as in [field](1_sizes.md#11_return/1_sizes::def::field). On the compact coordinate take nested minimal lifts under $R_{1,p}\to Q_{1,p}$,

$$
 \widehat S_0\le\widehat L_q\le R_{1,p},\qquad
 \widehat L_q\twoheadrightarrow S_q,\qquad
 \widehat S_0\twoheadrightarrow S_p\le S_q .
$$

Here $\widehat L_q$ is chosen first, then $\widehat S_0$ inside it. The current test is allowed to be the one at the original comparison.

The projection of a current map to an earlier reference keeps its actual compact value. The other earlier top readings satisfy the original stationary bound on sections, or are prescribed linear readings in a different characteristic at fixed parents. Read each on the kernel fixing its predecessors. For an affine step in characteristic $p$, the top and preceding data determine the linear part. At a prescribed child its image then fixes the displacement, as in [vertical](../6_literal/7_state.md#6_literal/7_state::lem::vertical). This gives no extra independent whole-map coordinate.

The projections in this definition use the joint data of [representation](../6_literal/8_field.md#6_literal/8_field::prop::representation). In particular all the readings on an earlier reference use one projection to that reference. A later use of an earlier affine direction concerns its designated reference. A private copy indexed by a moving word need not be fixed by the current group. Its test stays in the transported family of copies.

---

<a id="11_return/4_system::lem::compatible"></a>`lem::compatible` << [def::later](#11_return/4_system::def::later), [def::side](#11_return/4_system::def::side), [11_return/1_sizes::def::field](1_sizes.md#11_return/1_sizes::def::field)

**Lemma (One nested choice before projecting).**
Make an aligned later test. There is a genuine minimal field lift $F$ in the actual preserving group over $\widehat L_q\times1$ and a minimal prime lift $U_*$ over $\widehat S_0\times1$ inside $F$. They can be taken in the normalizer of a Sylow subgroup of a designated normal vertical group when this group is retained in the top kernel.

1. They are minimal over $S_q,S_p$ respectively. In a compatible old reference with the same compact coordinate they project into the preimages of the pure components. In its $Q$ the respective images $L_q^0,S_0$ are minimal lifts of the **same** $S_q,S_p$, with $p$-group kernels.
2. In the old original group the full preimage over $L_q^0$ maps onto $S_q$ with vertical kernel extended by $p$-groups. The corresponding preimage over $S_0$ has kernel over $S_0$ excluding $\operatorname{PSL}_h(p)$. This holds both for the envelope and the true reference. Here the preimage retains the entire old top with the second component at identity.
3. The current nested choice can be constructed on the actual supplied permutation covers in polynomial time in their explicit sizes and the supplied chart sizes. No recovery of a chosen earlier proof lift is required.

**Proof.**

1. **Choose the field first.**
   Work in the full preimage of $\widehat L_q\times1$. If the normal vertical group $N$ is retained, fix $\Pi\in\operatorname{Syl}_p(N)$. Each map sends $\Pi$ to another Sylow subgroup of $N$, so left correction by an element of $N$ puts it in the normalizer without changing its top.

   Inside this normalizer, or the given preimage when no such choice is needed, take the first minimal lift $F$. Take the second lift $U_*$ in $F$ over $\widehat S_0\times1$. Suppressing the identity top components, the two rows of surjections agree on the lower groups,

   $$
       \begin{aligned}
         F    &\twoheadrightarrow \widehat L_q &&\twoheadrightarrow S_q,\\
         U_*  &\twoheadrightarrow \widehat S_0 &&\twoheadrightarrow S_p .
       \end{aligned}
   $$

   A subgroup covering the last group in either row already covers the middle group by its minimality. The first group is therefore minimal over the last one.

   Under an earlier retained projection the whole compact value is unchanged. By [retained](1_sizes.md#11_return/1_sizes::lem::retained), $R_{1,p}$ lies in the old $R_p$ and the old $p$-core intersects it only inside $Z_{1,p}$. This last statement is made **before** restricting to either block. It ensures that the maps to $S_q,S_p$ are still defined after projection to $Q$. Part 3 of [retained](1_sizes.md#11_return/1_sizes::lem::retained) gives minimality and the two kernel assertions.

   For the other earlier top coordinates first consider a stationary projection on this same $F$. The image of a nontrivial action would have the field simple section by [minimal](1_sizes.md#11_return/1_sizes::lem::minimal), impossible at the stationary bound by [margins](1_sizes.md#11_return/1_sizes::lem::margins). At an original fixed parent, use this test on each designated whole map after its predecessors have been fixed.
   For the prescribed opposite-characteristic linear maps use [valuation](1_sizes.md#11_return/1_sizes::lem::valuation). The same exclusions apply to any subgroup or image of these stationary actions. Since $U_*\le F$, it inherits all the resulting identities. This uses no comparison of the prime block order with the stationary cutoff.

2. **Separate original domains.**
   Take the **full old** preimage $E_q=\pi_b^{-1}(L_q^0)$. It maps onto $L_q^0$ by part 1 of [public](#11_return/4_system::lem::public), which uses only the attained top and vertical bounds and applies to the packet entrance too. The kernel $N_q$ of $E_q\to S_q$ satisfies

   $$
       T\le T^+\le N_q,\qquad
       T^+/T\cong Z,\qquad
       N_q/T^+\cong\ker(L_q^0\to S_q).
   $$

   Both displayed quotients are $p$-groups. Over $S_0\le L_q^0$ the kernel of $\pi_b$ is $T^+$, also an extension of $T$ by a $p$-group. The vertical bound in [vertical](../6_literal/7_state.md#6_literal/7_state::lem::vertical) and the prime margin in [margins](1_sizes.md#11_return/1_sizes::lem::margins) exclude $\operatorname{PSL}_h(p)$ from these kernels.

   In the true preimage the same proof starts with $V$. In either presentation the image of $F$ in the old preimage over $L_q^0$ can be proper. Keeping the whole preimage preserves every original map at top identity.

3. **Actual computations.**
   After taking the pure preimages, use [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations) for the Sylow normalizer if needed and [minimal](../1_basics/2_groups.md#1_basics/2_groups::lem::minimal) for the successive minimal choices. Each minimalization uses its actual projection. In particular a normalizer in an earlier preimage can be chosen separately for a proof there. It is never imposed on the later group as an extra condition. $\blacksquare$
