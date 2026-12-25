---
namespace: 7_coefficients/10_centralizer
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../1_basics/4_classical.md
  - ../3_interfaces/6_contracts.md
  - ../3_interfaces/7_cover.md
  - 1_products.md
  - 5_slots.md
  - 9_sweeps.md
---

# A central product and its centralizer

In the projective step of [HJ](../references.md#references::ref::HJ) a medium defining group acts together with a fine group. Once the conjugation action is inner, the two commuting pieces can overlap in the center. On a suitable slot a change of decomposition affects the centralizer matrix only by a scalar. We therefore keep its projective class as the one extra coordinate of [product](1_products.md#7_coefficients/1_products::thm::product).

The affine equation still has to be solved for actual vectors and actual offsets. We start with the correction needed after discarding that scalar.

---

<a id="7_coefficients/10_centralizer::lem::scalar"></a>`lem::scalar` << [7_coefficients/1_products::def::coordinates](1_products.md#7_coefficients/1_products::def::coordinates), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Lemma (Scalar kernel with real offsets).**
Keep all coordinate data, including widths, matrix covers and traversal with lifts, from [coordinates](1_products.md#7_coefficients/1_products::def::coordinates) on an actual group $J$. Write $\nu$ for their joint map. On an $E$-vector space $V$ over a finite field of characteristic $p$ let $J$ act by

$$
             v\longmapsto \rho(j)v+d(j)
$$

with $E$-linear invertible $\rho(j)$. Suppose the linear image of $K=\ker\nu$ consists of scalars. The offsets need not vanish on $K$. The complete affine transport has the cost of [product](1_products.md#7_coefficients/1_products::thm::product).

**Proof.**

For a subcoset pull back the target by its representative. Write $J$ now for the restricted group, with $K$ now the kernel of its restricted coordinates. On a section one may pull the maps back to its permutation cover.

Take the joint kernel on the disjoint union of the separate regular coordinate domains. Compute $K_0=K\cap\ker\rho$ by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). Remove $U_0=d(K_0)$ by [translations](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::translations). If the quotient space vanishes all quotient labels are allowed. If $\rho(K)=1$, the quotient affine action descends through $\nu$ in prime coordinates. Use [product](1_products.md#7_coefficients/1_products::thm::product) there.

In the remaining case take

$$
 F=\operatorname{span}_{\mathbb F_p}\{a\in E^\times:a\,1_V\in\rho(K)\}.
$$

This is closed under products and contains $1$. A nonzero member acts injectively by multiplication and thus surjectively on this finite ring. Hence $F$ is a field, computable by closure under multiplication by the scalar generators. Indeed $U_0$ is stable under every scalar in $\rho(K)$ by conjugation of translations, and hence under their prime span $F$. Thus $V/U_0$ is an $F$-space on which the induced linear parts are $F$-linear, even when $U_0$ is not an $E$-subspace.

On that quotient $K$ acts through $K/K_0$, an abelian group. Choose $j_0\in K$ of scalar $a\ne1$. Its unique fixed point is

$$
                     o=(1-a)^{-1}\overline{d(j_0)} .
$$

By commutativity $K$ fixes $o$, and normality of $K$ in $J$ makes this unique common fixed point fixed by $J$. Shift the origin to $o$. Compare zeros directly. Otherwise compare the two $F$-lines of the vectors by [product](1_products.md#7_coefficients/1_products::thm::product). The projective action on these lines factors through $\nu$. Pull the answer back to the actual group.
After one alignment write the pulled-back target as $\lambda v$ with $v$ the shifted source vector. The stabilizer of $Fv$ in the actual group acts on that line by a genuine subgroup of $F^\times$. Impose $v\mapsto\lambda v$ by [affine](../1_basics/2_groups.md#1_basics/2_groups::lem::affine) on that solvable image. Imposing the scalar on the projective labels alone could lose valid adjustments in $K$.

Finally use the correction in $K_0$ from [translations](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::translations). Restore the original representative and perform homogeneous comparisons separately if the cross fails. $\blacksquare$

---

<a id="7_coefficients/10_centralizer::def::section"></a>`def::section` << [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [3_interfaces/6_contracts::def::witness](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::witness), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts), [7_coefficients/1_products::def::coordinates](1_products.md#7_coefficients/1_products::def::coordinates)

**Definition (Section for the centralizer comparison).**
Let $J$ be a permutation section of log order at most $U^{O_A(1)}k^2$ with a retained permutation cover $D\to J$. Its supplied linear action on a direction $V$ factors through a specified quotient $Q$ of $J$. The direction has a witness flag on $D$ with retained alphabets. Here the kernel of $D\to J$ need not be fine. A genuine affine action of a subgroup of $J$ with this linear part can have arbitrary offsets.

Suppose $Q$ has a specified perfect normal subgroup $M$ such that

$$
           M/Z(M)=\prod_{i=1}^t S_i,\qquad Q/M\text{ is fine}.
$$

The $S_i$ are nonabelian simple and have the matrix covers and order bounds of [coordinates](1_products.md#7_coefficients/1_products::def::coordinates), in characteristic $p$ and with $t\le U^{O_A(1)}$. The maps and the preimages of $M$, its center and its simple coordinates are given on the cover. The case $M=1$ is allowed.

---

<a id="7_coefficients/10_centralizer::lem::inner"></a>`lem::inner` << [def::section](#7_coefficients/10_centralizer::def::section)

**Lemma (Alignment of inner actions).**
With the given section, one may pass to the normal subgroup $Q_0$ acting on $M$ by inner automorphisms. The log number of cases is at most $U^{O_A(1)}\log(2+k)$. Write $Z=C_Q(M)$. Then

$$
                   Q_0=M Z,\qquad Z\text{ is fine}.
$$

The homomorphisms $\iota_i:Q_0\to S_i$ giving conjugation on the respective factors have joint kernel $Z$. They can be computed on generators, as can a decomposition $q=m z$ for each required $q\in Q_0$.

**Proof.**

An automorphism of $M$ inducing the identity on $M/Z(M)$ differs from the identity by a homomorphism into $Z(M)$. It is the identity by perfection. Thus the automorphism action embeds in that on the product of simple groups. Its outer part has order at most

$$
                      t!\prod_i|\operatorname{Out}(S_i)| .
$$

By [outer](../1_basics/4_classical.md#1_basics/4_classical::lem::outer) each outer order is at most $3\log\mu(S_i)\le 3\log|S_i|=O_A(k^2/x)$. With $t\le U^{O_A(1)}$ the log of the displayed product satisfies the stated bound. Identify $Z$ as the kernel on $M$ by [kernels](../1_basics/2_groups.md#1_basics/2_groups::lem::kernels). The inner subgroup is $MZ$ since every inner automorphism is afforded by an element of $M$. The kernel of $Z\to Q/M$ is the abelian group $Z(M)$, so $Z$ is fine by the section rule for extensions.

For actual computation form $Q_0$ using the two generating lists and take preimages on $D$. Express an element of $Q_0$ in these lists by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations), including the denominator in the presentation. The two groups commute in $Q$, so evaluating the $M$-letters gives $m$, and the $Z$-letters give $z$.
Two decompositions differ on these factors by inverse elements of $M\cap Z=Z(M)$. The images of $m$ on the simple coordinates give the required homomorphisms. A subgroup is treated by taking the kernel of its action modulo $Q_0$, then traversing the image with lifts. $\blacksquare$

---

<a id="7_coefficients/10_centralizer::lem::geometry"></a>`lem::geometry` << [def::section](#7_coefficients/10_centralizer::def::section), [7_coefficients/5_slots::def::slot](5_slots.md#7_coefficients/5_slots::def::slot)

**Lemma (One small projective coordinate).**
Work with $Q_0=MZ$ from [inner](#7_coefficients/10_centralizer::lem::inner). Take slots for its fine normal subgroup $Z$ by [prepare](5_slots.md#7_coefficients/5_slots::lem::prepare) on a supplement over $Q_0$. For an aligned tag let $Q'\le Q_0$ be its stabilizer and $Y$ its underlying slot in the extended dual. Then the rule

$$
       \nu(q)=\left((\iota_i(q))_{i=1}^t,\;[z|_Y]\right),
                     \qquad q=m z\in Q'
$$

is a well-defined homomorphism to the listed factors and a projective group of order $2^{O_A(k^2/x)}$. Its kernel acts linearly by scalars on $Y$ and its dual.

**Proof.**

On the given absolute $Z$-isotype $S\otimes W$ the group $M$ commutes with $Z$. It acts as the identity on $S$ and acts on the multiplicity space $W$. Every slot subspace has the form $S'\otimes W$ in its corresponding component. Consequently $m$ preserves $Y$, whether or not it preserves the chosen tag.
Since $q$ preserves $Y$, so does $z=m^{-1}q$.

If $mz=m'z'$ then $z'z^{-1}=m'^{-1}m\in M\cap Z=Z(M)$. This element lies in $Z$ and commutes with $Z$. Its action on the absolute simple $S$ is scalar, so the $Z$-action on $S\otimes W$ is by that same scalar for this element. Thus $[z|_Y]$ is independent of the choice in [inner](#7_coefficients/10_centralizer::lem::inner). Since $M,Z$ commute it is multiplicative. A member in the joint kernel of the $\iota_i$ belongs to $Z$ itself, so if the last coordinate is trivial too it acts by a scalar.

A factor $z$ of $q=mz$ need not preserve the tag. It suffices to use $Z_Y$, the setwise stabilizer of $Y$ in $Z$. Indeed

$$
  [Z_Y:Z\cap Q']\le [Q_0:Q']\le 2^{O_A(k)}.
$$

By [prepare](5_slots.md#7_coefficients/5_slots::lem::prepare) the image of $Z\cap Q'$ on $Y$ has log order $O_A(k^2/x)$. Multiplying by the index bounds the whole image of $Z_Y$, hence also the projective coordinate. A generator of this last coordinate is computed using the decomposition above and a matrix on the extended slot.
It may be represented by conjugation on $\operatorname{End}(Y)$, whose kernel on $\operatorname{GL}(Y)$ consists exactly of scalars. This also allows kernel computation by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). $\blacksquare$

---

<a id="7_coefficients/10_centralizer::thm::terminal"></a>`thm::terminal` << [def::section](#7_coefficients/10_centralizer::def::section), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Theorem (Affine comparison under a central product with fine quotient).**
Under the section assumptions there is complete affine point transport in any allowed subcoset at the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes).

**Proof.**

1. **Choosing the slots.** Apply [inner](#7_coefficients/10_centralizer::lem::inner). For each resulting case twist the target by its actual representative. On the preimage in $D$ of $Q_0$ take a supplement over $Q_0$ by [supplement](../1_basics/2_groups.md#1_basics/2_groups::lem::supplement). The preimage of $Z$ in this supplement is fine because its kernel is nilpotent and $Z$ is fine. Restrict the witness flag there.
   This operation prepares the **linear** slots only. The affine comparison still takes place in the original allowed subcoset of $J$.

   Apply [prepare](5_slots.md#7_coefficients/5_slots::lem::prepare) with acting section $Q_0$ and normal subgroup $Z$. Use its invariant grades in the order of [successive](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::successive). At a grade impose the evaluation on every slot, with offsets from the attained affine action at that grade. These labels are pairs consisting of the actual quotient tag and its evaluation.
   The tag is transported through $Q_0$, and the affine value through the current subgroup of $J$. Hence the action on the whole list factors through a group of log order at most $\log|J|$, also for values used during orbit traversal.

2. **Comparing a pair.** Use [tagged](9_sweeps.md#7_coefficients/9_sweeps::cor::tagged). For a prescribed pair the current subgroup after alignment maps into $Q'$. The maps of [geometry](#7_coefficients/10_centralizer::lem::geometry) pulled back to this subgroup give the coordinate test on the slot. The evaluation lies in the dual over the field of the slot. The linear action there is inverse transpose, so the coordinate kernel is still scalar. Even when the original direction was described over $\mathbb F_p$, this test uses that whole slot field for the linear maps.
   Apply [scalar](#7_coefficients/10_centralizer::lem::scalar), including the actual affine corrections. The listed simple matrix covers can be used on their full regular domains at this leaf. The final projective image can be enumerated by its generator matrices with lifts in the same order bound. No enumeration of the product of the simple factors is required.

3. **Reassembly.** The slots separate the rational values, so these comparisons give the complete grade maps. Recompress on the initial domains between grades. The number of grades is bounded by the original dimension. The number of outer cases has the log bound from [inner](#7_coefficients/10_centralizer::lem::inner). They are merged by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer).
   This adds polynomial overhead in the stated explicit sizes and a term $U^{O_A(1)}\log(2+k)$ in the exponent. The single occupied comparison encloses completed product calls, each with the same $O_A(k^2/x)$ log charge. This proves the bound. $\blacksquare$
