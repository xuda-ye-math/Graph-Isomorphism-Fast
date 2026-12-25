---
namespace: 11_return/6_marked
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../1_basics/4_classical.md
  - ../3_interfaces/4_products.md
  - ../6_literal/8_field.md
  - ../8_chart/1_frames.md
  - 1_sizes.md
  - 4_system.md
  - 5_measured.md
---

# Spanning by subsets selected by classical labels

In the moving case of [HJ](../references.md#references::ref::HJ) the group $Q$ permutes the classes in $\Lambda=I/T^+$. The goal is to span $D'$ by equations supported on selected unions of classes. We record a small omitted set of axes by projective labels in the compact top. Two steps justify this choice. We combine the invariant rows from measurements at different outputs. We then show that the stable derived group of a suitable label stabilizer fixes every class occupied by one resulting row.

---

<a id="11_return/6_marked::lem::outer"></a>`lem::outer` << [11_return/4_system::def::side](4_system.md#11_return/4_system::def::side), [11_return/1_sizes::def::residual](1_sizes.md#11_return/1_sizes::def::residual), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Lemma (Removing the outer actions for one comparison).**
Let $t$ be the number of simple factors of $Q/Z(Q)$. In the moving case one may split into cosets of the top subgroup acting by inner automorphisms on $Q/Z(Q)$. It fixes each factor individually. The number of cosets has logarithm

$$
 O_A(t(\log(2+t)+\log(2+k))),\qquad t=x^{O_A(1)}.
$$

1. In the subgroup the entire action on $Q$ is inner, and the top contains the same pure $R\times1$. The defining residual, $T,T^+,B,D'$ and $\Lambda$ remain unchanged.
2. The split and the resulting actions can be computed in time polynomial in the coset count and the explicit presentations. Each cross-comparison is pulled back with its chosen representative before installing the labels. After the complete return the branch answers can be merged.

**Proof.**

1. **Structure and count.**
   Write $Q/Z(Q)=\prod_{\nu=1}^t T_\nu$. The simple factors are its minimal normal subgroups, so an automorphism permutes them. After fixing the factors the outer actions belong to $\prod_\nu\operatorname{Out}(T_\nu)$. Let $\mu(T_\nu)$ denote the least index of a proper subgroup of $T_\nu$.

   Each factor is a section on the original compact domain. Thus [minimum](1_sizes.md#11_return/1_sizes::lem::minimum) gives $\log\mu(T_\nu)=O_A(k)$ and [outer](../1_basics/4_classical.md#1_basics/4_classical::lem::outer) gives $|\operatorname{Out}(T_\nu)|\le3\log\mu(T_\nu)$. This bounds the index by $t!\prod_\nu|\operatorname{Out}(T_\nu)|$.

   Since $\log|T_\nu|>\tau$ and the compact projection has log order at most $k^2\operatorname{poly}_A(x)$, we have $t\tau\le k^2\operatorname{poly}_A(x)$. This gives both stated bounds.

   The conjugating element of $Q/Z(Q)$ is unique, as this group is centerless. Lift it to $Q$ and remove its inner action. An automorphism acting trivially modulo $Z(Q)$ now has the form $u\mapsto u\,z(u)$ for a homomorphism $z:Q\to Z(Q)$. This homomorphism is trivial by perfection. Thus the action on $Q$ is determined by those same inner coordinates.

   On the compact projection the kernel of the outer action contains $R$. The new defining residual lies in $R$ by [retained](1_sizes.md#11_return/1_sizes::lem::retained). Apply part 2 there to $R$ as a subgroup of the new projection to obtain the reverse inclusion. Hence $R,Z$ and the pure $R\times1$ are unchanged. Pulling back this top restriction retains $T,T^+$ and $B$. Consequently it retains both $D'=d(B)^\perp$ and $\Lambda=I/T^+$.
2. **Real computation.**
   Read conjugation on the normal section, its factor permutation, and the individual actions when that permutation is trivial. Use [kernels](../1_basics/2_groups.md#1_basics/2_groups::lem::kernels) on each fixed simple factor for innerness with a conjugator. This tests membership in the required subgroup. Traverse the coset graph with the supplied generators, testing equality by this membership test on differences. A spanning tree supplies representatives.
   Products along a tree path, an edge and the reversed return path generate the subgroup, since inserting each return path and its inverse decomposes every closed walk into these products. Lift using [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). Each resulting generator acts on the labels by the identified natural matrices modulo scalars using [replacement](../1_basics/4_classical.md#1_basics/4_classical::lem::replacement).

   In a nonempty cross-comparison with representative $c$, write the branch as $c$ times the subgroup on the source. Pull all data back, including the target affine origins, by this very $c$. Transport of the groups and their kernels gives the same procedure on the other side. Restore $c$ only after solving the entire original system in that branch, including all remaining affine equations. The union is then exactly the permanent answer by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). The two self-comparisons are solved independently even if there is no cross-map. A temporary label system of one such branch need not be preserved by maps exchanging branches. $\blacksquare$

---

<a id="11_return/6_marked::def::list"></a>`def::list` << [11_return/4_system::def::side](4_system.md#11_return/4_system::def::side), [6_literal/8_field::def::marked](../6_literal/8_field.md#6_literal/8_field::def::marked), [1_basics/4_classical::def::models](../1_basics/4_classical.md#1_basics/4_classical::def::models), [1_basics/4_classical::def::packets](../1_basics/4_classical.md#1_basics/4_classical::def::packets)

**Definition (Ordered markers).**
Work after the split of [outer](#11_return/6_marked::lem::outer). Let

$$
    \prod_{\nu=1}^t G_\nu\longrightarrow Q
$$

be the central epimorphism from the perfect natural matrix groups. Use matrix sizes $d_\nu,q_\nu$ and the following near-full field blocks.

- In linear type take all but one axis.
- In a form space use a hyperbolic decomposition and keep one spare pair besides the bounded anisotropic part. Use the full first remaining half, with the linked dual or conjugate dual action on the second. In even symplectic type fix the split quadratic refinement $P(u,v)=u^{\mathsf T}v$ for this construction, including the spare pair.

In both cases the field block has $h_\nu\ge d_\nu/4$ axes in large dimension.

The labels of a factor are projective points of the natural space and of its dual. In even symplectic type one additional label is a quadratic refinement of the alternating form. At each factor take $r_\nu\ge0$ ordered pairs of a point and a dual point, chosen independently with repetitions allowed, and one refinement when required. Concatenate in a fixed order of the factors. All such lists $F$ of total length

$$
             2\sum_{\nu=1}^t r_\nu+e\le b
$$

are allowed, where $e$ counts the refinement factors. Lengths and types are retained. The two projective alphabets and all refinement choices carry their actual matrix actions. These actions descend modulo scalars, since the center in the even symplectic case is trivial.

For each such list $F$ use its full stabilizer $Q_F$ in $Q$. The support selected by $F$ and the resulting row space are

$$
     J_F=\{y\in I:Q_F^\infty\text{ fixes }T^+y\},\qquad
     D_+=\sum_F D'[J_F].
$$

Here $T^+y$ is a class in $\Lambda$ and $Q_F^\infty$ is the stable derived group of $Q_F$. Thus two positions in the same class are selected together. The split refinement used above is one available label among all refinements in the list construction.

---

<a id="11_return/6_marked::lem::sum"></a>`lem::sum` << [def::list](#11_return/6_marked::def::list), [11_return/5_measured::def::plane](5_measured.md#11_return/5_measured::def::plane), [11_return/5_measured::def::query](5_measured.md#11_return/5_measured::def::query), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Lemma (All rows from the different Hall subgroups).**
Fix a factor $\nu$ and its original near-full block inside $Q$. Suppose every marked measurement there satisfies [query](5_measured.md#11_return/5_measured::def::query) with allowance at most $a_\nu$. Write $w_\nu$ for $w$ at that factor. Assume $a_\nu+w_\nu=o(h_\nu)$ and $D_0=o(h_\nu)$.

Let $Y$ be a union of $T^+$-classes invariant under this factor on $\Lambda$. Then $D'[Y]$ is spanned by rows each of whose occupied classes is fixed by one common supported field scalar off at most $a_\nu+O_A(w_\nu)$ paired axes in the near-full block. The scalar may depend on the row.

**Proof.**

**One measurement.** Fix the lift $L$ and Hall subgroup $R'$ of [plane](5_measured.md#11_return/5_measured::def::plane) for this factor. For $i\in Y$ use $L_i$ and $A_i=R'\cap L_i$ there. By [restriction](5_measured.md#11_return/5_measured::lem::restriction), $L_i$ fixes $i$ and acts trivially on its coefficient. Hence $A_i$ fixes every row supported at $i$ and preserves the complementary sum.

The group $A_i$ preserves $Y$ since $A_i\le T$. The group $C L_i$ also preserves $Y$ because $C\le T$ and the image of $L_i$ in $Q$ belongs to the chosen factor. Use [measure](5_measured.md#11_return/5_measured::lem::measure) at $i$ to identify

$$
             E[Y/A_i]\ \cong\ D'[Y]^{A_i}.
$$

Apply the row requirement on the whole measured scalar with this support constraint. The rank is admissible since the initial omission is $O_A(w_\nu)$ and $D_0=o(h_\nu)$. The input is still the full original family.

For one generating term the row requirement supplies a perfect subgroup fixing each occupied $A_i$-orbit. Its lifts act on $\Lambda$ by the specified scalar because $L_i$ maps to this embedded block in $Q$ and $A_i,C$ act trivially there. Extending by the averaging map of [measure](5_measured.md#11_return/5_measured::lem::measure) only spreads the term inside each such orbit, hence inside its $T^+$-class. The omitted axes consist of the initial point frame and the new frame inside its complement. They cost at most $a_\nu+O_A(w_\nu)$ in total.

**Combining the measurements.** On $V_Y=\bigoplus_{i\in Y}\mathcal M_i^*$ choose any linear projection $\Phi_0$ onto $D'[Y]$. Since $R'\le T$ preserves this space and has order prime to $p$, the average

$$
        \Phi=|R'|^{-1}\sum_{u\in R'} u\Phi_0 u^{-1}
$$

is an $R'$-equivariant projection with the same image. For $\lambda\in D'[Y]$ write $\lambda_i$ for its $i$-component extended by zero. The group $A_i\le R'$ fixes $\lambda_i$, so $\Phi(\lambda_i)\in D'[Y]^{A_i}$. This gives

$$
     \lambda=\sum_{i\in Y}\Phi(\lambda_i),\qquad
     D'[Y]=\sum_{i\in Y}D'[Y]^{A_i}.
$$

The projection may spread a row within $Y$. Apply the individual spanning result **after** this projection to each invariant summand. No compatibility among the choices of $L_i$ is required. $\blacksquare$

---

<a id="11_return/6_marked::lem::forms"></a>`lem::forms` << [def::list](#11_return/6_marked::def::list), [1_basics/4_classical::def::packets](../1_basics/4_classical.md#1_basics/4_classical::def::packets), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Lemma (The supported natural group fixes each occupied class).**
Consider a class $\lambda=T^+y$ fixed by the field scalar on a remaining space or hyperbolic half of dimension $j\ge h_\nu/2$ as above. Then the class stabilizer in $G_\nu$ contains the full supported perfect group on that residual space. In even symplectic type take the derived orthogonal group of the indicated split refinement.

**Proof.**

In the linear case the stated group is already the given field scalar. In a form space write $K_\lambda$ for the inverse image of the class stabilizer in $G_\nu$. The index has logarithm $O_A(k)$ by [rank](../6_literal/8_field.md#6_literal/8_field::lem::rank), since its orbit size is bounded by the orbit of the single original bare position. Choose bases on the residual halves which are paired for the original form. In even symplectic type the refinement on them is still split, since changing one half by a matrix and the other by its inverse transpose preserves $u^{\mathsf T}v$.

Split the residual half into dimensions $a=\lfloor j/2\rfloor$ and $b'=j-a$. Consider one of the upper and lower groups of shears of [packets](../1_basics/4_classical.md#1_basics/4_classical::def::packets), supported on the residual pair of halves. Use the linked rectangle with additive parameter $M\in\operatorname{Mat}_{a,b'}(\mathbb F_{q_\nu})$. The partner is forced by the form, with the orthogonal choice in the even symplectic case. The shears lie in the ambient natural group, in orthogonal type by the commutator argument of [linked](../1_basics/4_classical.md#1_basics/4_classical::lem::linked).

The intersection with $K_\lambda$ is nontrivial. Otherwise the index is at least the order $q_\nu^{ab'}$ of the packet. But

$$
     ab'\log q_\nu\gg h_\nu^2\log q_\nu\gg_A k^2/x
$$

by [margins](1_sizes.md#11_return/1_sizes::lem::margins), contradicting the single-position bound.

Its additive parameter group is invariant under $M\mapsto A M B$ for arbitrary independent $A\in\operatorname{SL}_a(q_\nu)$ and $B\in\operatorname{SL}_{b'}(q_\nu)$. Indeed the block diagonal Levi acts on the upper shear by congruence, and on the lower one by inverse adjoint congruence. Transpose, inversion and field conjugation all preserve the set of special linear matrices of each size.

Take a member with $M_{ij}\ne0$. Subtracting the identity action from a transvection on each side gives, for $r\ne i$, $s\ne j$ and any $c\in\mathbb F_{q_\nu}$,

$$
          (cE_{ri}) M E_{js}=cM_{ij} E_{rs}
$$

in the intersection. Signed permutations of determinant one transport that cell anywhere. Thus the whole rectangle lies in the intersection. Both packets lie in $K_\lambda$. They and the Levi generate the claimed supported group by [linked](../1_basics/4_classical.md#1_basics/4_classical::lem::linked). $\blacksquare$

---

<a id="11_return/6_marked::thm::marked"></a>`thm::marked` << [def::list](#11_return/6_marked::def::list), [11_return/5_measured::def::query](5_measured.md#11_return/5_measured::def::query), [11_return/1_sizes::def::reserve](1_sizes.md#11_return/1_sizes::def::reserve), [3_interfaces/4_products::def::prezero](../3_interfaces/4_products.md#3_interfaces/4_products::def::prezero)

**Theorem (The marked sum).**
In the moving case suppose the row conclusions on all marked measurements hold with the bounds of [sum](#11_return/6_marked::lem::sum). A sufficient length $b$ is at most

$$
       C_A\sum_{\nu=1}^t (1+w_\nu+a_\nu)
$$

for an absolute choice of $C_A$ depending only on the original presentation constants. With this length or a larger one,

$$
                     D_+=D' .
$$

All selections are equivariant in each outer branch. For $b\ge t$ the number of ordered lists and their prefixes is at most $2^{O_A(k(1+b))}$. The subsets are computable from the original group presentations and the classical models in polynomial time per list in these sizes, the length and $2^{O_A(k)}$. The conclusion is separate on both homogeneous sides.

**Proof.**

1. **Obtain simultaneous supports.**
   Begin with all classes. After processing several factors, work with a subspace $D'[Y]$ where $Y$ is the whole union of classes satisfying their particular residual scalar fixations. This is invariant under the next factor because the factor images commute on $\Lambda$. Apply [sum](#11_return/6_marked::lem::sum) for that factor.
   For each scalar $S$ supplied for a generator let $Y_S$ be the union of classes in $Y$ fixed by $S$. We obtain

   $$
        D'[Y]=\sum_S D'[Y_S].
   $$

   Indeed each generator lies in the corresponding summand, while $Y_S\subseteq Y$ gives the reverse inclusion. The next factor preserves each $Y_S$ by commutation on $\Lambda$, with no requirement that the physical lifts commute. Iterate. Each final row has one choice of omitted paired axes per factor sufficing for all its occupied classes.

2. **Record the omissions.**
   For a linear factor take a basis of all omitted axes including the spare axis. In a form factor take both halves of every omitted pair, the spare pair and a basis of the bounded remainder. In both cases take the matching dual coordinates vanishing on the residual space. Include the chosen split refinement in even symplectic type. Thus $r_\nu\le 2a_\nu+O_A(1+w_\nu)$ in either case. The projective points and dual points give an allowed $F$ within the asserted total length.

   Each remaining rank exceeds half the corresponding near-full rank. By [forms](#11_return/6_marked::lem::forms), every occupied class has a stabilizer containing the supported perfect group of each factor.

   To check the literal criterion, take the full preimage $J$ of $Q_F$ in $\prod_\nu G_\nu$. Then $J^\infty$ maps onto $Q_F^\infty$ by [minimal](1_sizes.md#11_return/1_sizes::lem::minimal). On each specified projective line or dual line $J$ acts by a character. Thus $J^\infty$ fixes the corresponding vectors and covectors pointwise.
   In the decomposition into omitted and residual spaces, fixing the vectors and covectors forces each matrix to have the form $\operatorname{diag}(1,g)$, since these are respectively its omitted columns and rows. The residual image is perfect. It has determinant one when needed, and in orthogonal type or on the specified refinement it belongs to the derived orthogonal group. Therefore each such image lies in the supported group already shown to fix the occupied classes.

   It follows that each final row has support in $J_F$. The original space is spanned by such rows. The reverse inclusion holds by the definition of $D_+$. Zero rows require no list.

3. **Transport and enumeration.**
   Under the allowed inner action the pointwise labels are transported by the true matrices. The stabilizer and its stable derived group go to the corresponding groups of the transported list. Thus $J_F$ goes to the corresponding subset at the destination. An element of $B$ acts trivially on every marker because each is read through the compact coordinate. These are therefore eligible selections for [eliminate](../3_interfaces/4_products.md#3_interfaces/4_products::lem::eliminate), over the whole shared exterior.

   At one factor each projective alphabet has at most $q_\nu^{d_\nu}$ entries. In the refinement case two quadratic forms with the same polar form differ by an additive function $u$ with $u(cv)=c^2u(v)$. Its values on a basis determine it and can be chosen freely. Thus at most $q_\nu^{d_\nu}$ refinements occur, with explicit coordinates. The counts per letter are $2^{O_A(k)}$. One may encode factor boundaries by at most $t$ separators. Taking prefixes including partial pairs preserves the asserted count since $t\le b$ and the type and factor index use $O_A(\log(2+x))$ bits.

   On the disjoint alphabets take successive point stabilizers to compute $Q_F$ on its original cover, then its stable term by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). Compute $T^+$-orbits and use the generators of that stable term on them, by lifting to $\mathcal R$, to identify $J_F$. The actual subgroup preimages and witnesses are those of the branch being solved. Neither a special Hall lift nor an exhibited decomposition into spanning rows is used in this computation. The calculation applies at the other end with its own attained groups. $\blacksquare$
