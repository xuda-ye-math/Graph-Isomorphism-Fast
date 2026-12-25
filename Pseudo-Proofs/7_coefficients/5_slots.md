---
namespace: 7_coefficients/5_slots
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../1_basics/4_classical.md
  - ../1_basics/6_primitive.md
  - ../1_basics/8_linear.md
  - ../3_interfaces/6_contracts.md
  - ../3_interfaces/7_cover.md
---

# Spanning tests on a simple type

For an affine equation, linear forms in the dual give a family of scalar tests. We need a short family on which the acting group permutes the tests, and a bound on the action left when one test is prescribed. We group linear forms into subspaces and retain a coset as the position of each subspace. This is the purpose of the relative line construction and the retained primitive actions of [HJ](../references.md#references::ref::HJ).

Two cosets can give the same subspace. Merging them would enlarge its stabilizer and could lose the bound on its linear action. The position records which subgroup produced the bound.

---

<a id="7_coefficients/5_slots::def::slot"></a>`def::slot` << [1_basics/1_model::def::cover](../1_basics/1_model.md#1_basics/1_model::def::cover), [3_interfaces/6_contracts::def::witness](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::witness)

**Definition (A slot and its translates).**
Let $J$ be an acting permutation section with a cover $\pi:D\to J$. Write $V$ for the direction of an affine action on which the **linear** part is an action of $J$. Let $E$ be a finite field of characteristic $p$. Take a subgroup $D'\le D$ and a subspace $Y$ of $E\otimes_{\mathbb F_p}V^*$ stable under $D'$. Let $J'=\pi(D')$.
The linear action on $Y$ factors through $J'$ since the linear action on $V$ factors through $J$.
A slot consists of the space $Y$ and a tag recording the coset of $J'$. For each $aJ'$ retain the slot $aY$, even if another coset gives the same subspace. Its value at $v$ is the $E$-linear form $f\mapsto f(v)$ on $aY$.

Use the contragredient action on forms. Write $gv=\rho(g)v+d(g)$ for the affine action, allowing $g$ to lie in a further cover with genuine offsets. In expressions for the slot label or the linear part use the projection of $g$ to $J$. The value on $aY$ goes to the form on $gaY$ given by

$$
 f\longmapsto f(gv)=(g^{-1}f)(v)+f(d(g)).
$$

Here the first term uses only the previously stored value and the given linear part. Since the offsets obey the cocycle identity these are genuine affine actions between slots, including in prime-field coordinates. If the spaces of the slots span the whole dual after scalar extension, their values determine $v$. For different groups of slots one may use different finite extensions, provided their combined evaluations separate rational points.

---

<a id="7_coefficients/5_slots::lem::prepare"></a>`lem::prepare` << [def::slot](#7_coefficients/5_slots::def::slot), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [3_interfaces/6_contracts::def::witness](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::witness), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts)

**Lemma (Preparing test spaces).**
Let $D$ have retained degree and let the direction have a permutation witness flag on $D$. Let $B\triangleleft J$, with $\widehat B=\pi^{-1}(B)$ fine. Alternatively take $B=J$ and $\widehat B=D$ medium. One can refine the direction by a $J$-invariant flag and, at each grade, produce a retained set of slots separating its values. Each slot has $[D:D']\le 2^{O_A(k)}$. The linear image of $B\cap J'$ on the tagged space has log order

$$
 \begin{cases}
 O_A(k^2/x)&\text{in the fine case},\\
 O_A(k^2)&\text{in the medium case}.
 \end{cases}
$$

A subgroup of $J$ centralizing $B$ preserves each underlying slot space, possibly permuting the tags for identical spaces. The work is polynomial in the original degree, $p$ and explicit data, at the polynomial floor of the relative line bound.

**Proof.**

1. **Grades.** Use the dual flag or its reversal to treat one witness grade at a time. Each has dimension bounded by a retained alphabet size. For the dual $Z$ of a grade let $\mathcal B$ be the algebra generated there by $B$ and $\mathfrak r$ its radical. Use the filtration

   $$
                    Z\ \ge\ \mathfrak r Z\ \ge\ \mathfrak r^2 Z\ \ge\ \cdots\ \ge\ 0 .
   $$

   Its terms are invariant under $J$ since $B$ is normal, so conjugation preserves the algebra and its radical.
   For explicit construction compute a composition flag and take in the algebra the simultaneous kernel of its actions on the simple quotients. This ideal is nilpotent since it lowers the flag. It equals the radical since the radical annihilates simple modules and every nilpotent ideal is contained in the radical. The new grades are semisimple for $B$ by the radical quotient structure in [Algebras](../references.md#references::ref::Algebras).
   Dualizing the resulting filtration gives the desired order of quotients on the direction. The procedure and all subquotients use [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations) and [inherit](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::inherit).

2. **An absolute type.** Work on one semisimple dual grade. For each orbit of rational simple types take the finite commuting field of one representative as an extension. This field splits that representative into the conjugate absolute types. Indeed its simple image algebra is a full matrix algebra over the commuting field, whose center splits into its distinct embeddings after this extension.
   Conjugates under $J$ have the same field degree. Use each such orbit separately. There is no compositum over the whole list. Within this orbit use every $J$-orbit of absolute types, even when two of them are related by Frobenius. They can all be obtained over that field from the matrix algebra coordinates or by isotypic decomposition, using [Algebras](../references.md#references::ref::Algebras) with $p$ within the retained bound.

   An absolute isotypic component is $S\otimes W$ with the simple space $S$ and its multiplicity space $W$. The group $B$ acts by $R(b)\otimes 1$. The stabilizer of the component acts by $T(a)\otimes M(a)$, with

   $$
    T(a)R(b)T(a)^{-1}=R(aba^{-1}).
   $$

   Conjugation preserves the full first matrix algebra, so an intertwiner for its simple modules gives $T(a)$ and the remaining factor commutes with that algebra. In particular the equation is exact, and the ambiguity in $T(a)$ is only a scalar, by absolute simplicity. Thus $T(ab)$ is proportional to $T(a)T(b)$ on the stabilizer and $T(b)$ is proportional to $R(b)$ for $b\in B$. These matrices are computed by linear equations. The stabilizer of a type and its translates are obtained by traversal among at most the dimension many types.

3. **Applying the line bound.** Let $D_S$ be the preimage of the stabilizer of this absolute type. It contains $\widehat B$. Use the permutation alphabet supporting $S$, afforded by the original witness and [inherit](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::inherit). If $K$ is the kernel of the $D_S$-action on this alphabet, $K\cap\widehat B$ acts trivially on $S$. For $a\in K$ and $b\in\widehat B$ the commutator belongs to $K\cap\widehat B$. The conjugation equation therefore gives

   $$
                        T(a)R(b)T(a)^{-1}=R(b).
   $$

   Here matrices at cover elements are evaluated at their images in $J$. By absolute simplicity $T(a)$ is scalar. This proves [extension](../1_basics/8_linear.md#1_basics/8_linear::def::extension) on $D_S/K$ with ordinary normal subgroup the image of $\widehat B$.

   Apply [span](../1_basics/8_linear.md#1_basics/8_linear::lem::span) to this actual alphabet image. In the fine case use its relative bound. In the medium case $\widehat B=D$ and hence $D_S=D$. The [mixed](../1_basics/6_primitive.md#1_basics/6_primitive::def::mixed) width on the alphabet of size $t$ is $O(\log(t+2))$, since every simple section has permutation degree at most $t$ by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). Thus the log-order bound here is $O(\log^2(t+2))=O_A(k^2)$.

4. **Choosing the slots.** Pull the resulting subgroup back to $D'$. Extend the coefficient field of this component if required by [span](../1_basics/8_linear.md#1_basics/8_linear::lem::span), using the resulting field throughout this orbit of tags. The degree of this extra extension is polynomial in $t$. Extend $S,W$ and the ambient dual grade by scalars. For the nonzero span $S'$ of the orbit of the resulting line in $S$ use

   $$
    Y=S'\otimes W.
   $$

   The index bound combines the index of the type and the polynomial index from the line bound. The genuine linear order bounds, including scalars, apply to $\widehat B\cap D'$. Its image in $J$ is exactly $B\cap J'$. The action on $W$ for this subgroup is the identity. The stated bounds follow.

   Taking all translates spans each absolute component by irreducibility for $B$. Their evaluations thus separate the rational points. A commuting element acts on the isotypic component by $1\otimes M$ since it commutes with the full first matrix algebra. It preserves $Y$ and every translate, as its conjugates again commute with $B$. All indices, dimensions and extension degrees in one grade have retained bounds. $\blacksquare$

---

<a id="7_coefficients/5_slots::lem::companion"></a>`lem::companion` << [def::slot](#7_coefficients/5_slots::def::slot), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts), [1_basics/1_model::def::compact](../1_basics/1_model.md#1_basics/1_model::def::compact)

**Lemma (Recording the primitive actions).**
In the fine case of [prepare](#7_coefficients/5_slots::lem::prepare) suppose $B$ is the kernel of a specified compact projection $J\to C$. Use the trivial projection when $B=J$. For the medium case $B=J$ also use the trivial projection. At each specified slot there is an actual joint image

$$
 D'\longrightarrow \Gamma\le C_*\times F_*
$$

on retained domains, with $F_*$ fine. The compact coordinate $C_*$ includes the old projection $C_1$ of $J'$ to $C$ and has log order at most $(C_0+O_A(1))k^2$. Its kernel over $C_1$ is fine in the relative fine case. In the whole medium case $C_*$ is medium. The linear slot action factors through $\Gamma$. We call $\Gamma$ with these projections the companion of the slot.

**Proof.**

1. **The recorded path.** Follow the supporting alphabet in the line construction of [span](../1_basics/8_linear.md#1_basics/8_linear::lem::span). At an intransitive step stabilize the chosen supporting orbit. At a transitive step write $P$ for the whole primitive action on $s$ blocks and $K$ for its kernel before the further restrictions of that step. The current ordinary normal group is transitive here.
   On its block kernel the chosen simple type restricts semisimply, and we pass to one isotypic component $U_0\otimes W_0$. The supporting block is fixed at this step and the recursive call follows $U_0$ on that block. Record the map to $P$, restricted to the final $D'$, including every block. This is a homomorphism because the final subgroup preserves all choices made above that step.
   Passing to the supporting block divides the size of the current alphabet by $s$. Thus over the transitive steps the product of all $s$ is at most the original supporting degree, and the sum of their logs is $O_A(k)$.

2. **Separating the two kinds of primitive actions.** On each primitive action use [dichotomy](../1_basics/6_primitive.md#1_basics/6_primitive::lem::dichotomy) with the full width $O(\log(s+2))$. Run the polynomial search for its Cartesian action. If it fails, the log order is $O(\log^2(s+2))$. Record this map together with $C_1$ in $C_*$. The sum of log orders is bounded by a constant times the square of the sum of log degrees.

   For a successful search we have

   $$
          \operatorname{Alt}(b)^j\le P\le \operatorname{Sym}(b)\wr\operatorname{Sym}(j),
          \qquad s=\binom br^j,\qquad j\log b\le\log s .
   $$

   Indeed the socle is transitive and nonregular in the indicated action. Its centralizer is normal in $P$ and cannot be transitive since a group commuting with a transitive group is semiregular if faithful. Thus this centralizer is trivial by primitivity. The wreath product inclusion follows also by conjugation on the socle, permuting its factors and using [outer](../1_basics/4_classical.md#1_basics/4_classical::lem::outer).

   The transitive normal image of the current ordinary group contains the socle. Its intersection with the socle is normal in $P$, the simple factors are permuted transitively and their product has trivial centralizer in this wreath product. A trivial intersection would therefore force a trivial image. Thus $b\le 2^{\eta k}$ by the inherited alternating bound. Also $j\le\log s\le 2^{\eta k}$ at the polynomial floor.

   Each nonabelian simple section of $P$ is a section of $\operatorname{Sym}(d)$ with $d=b$ or $d=j$. Indeed intersect a section source with the base kernel and then the individual coordinate kernels, using simplicity of the image. An alternating section of degree $m$ satisfies $m!/2\le d!$, hence $m\le d$.
   A nonalternating section has log order at most $128(\log d)^2\le 128(\eta k)^2$ by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations) and [minimum](../1_basics/4_classical.md#1_basics/4_classical::lem::minimum). This is within the fine cut. The joint image $F_*$ of the actions with successful searches is fine by the same section rule.

   In the relative case the kernel of $C_*\to C_1$ is an image of a subgroup of $\widehat B$, so is fine. In the medium case $C_*$ itself is an image of a subgroup of the medium group $D$.

3. **Exact linear factorization.** An element in the joint kernel, including the old projection $C_1$, belongs to $\widehat B$. It acts linearly as the identity on $S'$ by the recorded path assertion of [span](../1_basics/8_linear.md#1_basics/8_linear::lem::span). The original multiplicity space $W$ is already fixed by $\widehat B$. Thus the linear action on the slot factors through $\Gamma$, including all scalars. Affine offsets are still read on the original cover. $\blacksquare$

---

<a id="7_coefficients/5_slots::lem::whole_fine"></a>`lem::whole_fine` << [def::slot](#7_coefficients/5_slots::def::slot), [3_interfaces/6_contracts::def::witness](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::witness), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts)

**Lemma (One value for a fine group).**
Suppose the full acting permutation cover is fine and a tagged slot from [prepare](#7_coefficients/5_slots::lem::prepare) for the whole group has been aligned with its destination. With genuine affine offsets and any allowed subcoset of this alignment, one can compare its value in the time of [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes).

**Proof.**

Pull the target back to the same slot. On the attained subgroup remove the translations of the linear kernel by [translations](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::translations). The remaining affine problem factors through the old linear image on this tagged slot. Its order is $2^{O_A(k^2/x)}$, also on the dual and in prime coordinates. Traverse the image once by its matrices, keeping lifts.
Check every quotient value and reconstruct the full solutions by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer) and the translation correction. No further assumption on the subgroup is needed. $\blacksquare$
