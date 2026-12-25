---
namespace: 10_horizontal/4_ordinary
imports:
  - ../9_flags/10_type.md
  - ../9_flags/12_chains.md
  - ../9_flags/13_arrays.md
  - ../9_flags/16_avoidance.md
  - ../9_flags/19_lifts.md
  - 2_letters.md
  - 3_pure.md
---

# Projection to ordinary signed flags

The ordinary comparison of [HJ](../references.md#references::ref::HJ) converts a bound on the number of permutation columns into a pure degree bound<sup>[field_type](../9_flags/10_type.md#9_flags/10_type::def::field_type)</sup>. One estimate applies to the entire group at a receiving vertex. The other applies to the span of an image arriving from a specific smaller vertex.

We group the incoming images by their ordinary frames. Projecting away images which miss a prescribed mark gives the coefficients of vertical flags<sup>[vertical](../9_flags/12_chains.md#9_flags/12_chains::def::vertical)</sup>. A first mark $D$ can then be kept fixed while we change cochain representatives separately for each one-step enlargement of $D$. This supplies the hypotheses of [avoidance](../9_flags/16_avoidance.md#9_flags/16_avoidance::thm::avoidance) in a quotient by actual coboundaries.

---

<a id="10_horizontal/4_ordinary::def::bounds"></a>`def::bounds` << [9_flags/10_type::def::field_type](../9_flags/10_type.md#9_flags/10_type::def::field_type), [10_horizontal/2_letters::def::pure_interval](2_letters.md#10_horizontal/2_letters::def::pure_interval), [9_flags/19_lifts::def::source](../9_flags/19_lifts.md#9_flags/19_lifts::def::source)

**Definition (Two type bounds).**
Use a relative source $\mathcal Y(H,B_0)$ with relative frames $X,Y$ in the paired complement of $B_0$, and finite abelian $p$-groups $I(x)$ with equivariant incidence. Here $I$ names the system and is unrelated to any set of independent copies. Write $\Gamma_y=N_H(A_y)$ and

$$
 \widetilde S_y=\Gamma_y\cap\pi^{-1}\mathrm{SL}(Y)
$$

for the full preimage of the scalar supported on $Y$, fixing the other axes. This is a $p$-cover by [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention). Use integer bounds $b_0,\rho,d,d_1\ge0$.

1. Each terminal $A_y$ fixes $I(y)$ pointwise. When $\operatorname{rk}y\ge b_0$, the group $I(y)$ has type $(\rho,d)$ on $\widetilde S_y$.
2. For $x\le y$ with $\operatorname{rk}y-\operatorname{rk}x\ge b_0$, the image of $I(x)$ in $I(y)$ spans a group of pure degree at most $d_1$ under the full preimage of $\mathrm{SL}(Y\ominus X)$ in $\widetilde S_y$. Explicitly, for this subgroup $U$ the bound concerns

   $$
             \sum_{g\in U}g\big(\operatorname{im}(I(x)\to I(y))\big).
   $$

   Elements of $U$ can preserve the frame $X$ while moving the decoration of $x$.

---

<a id="10_horizontal/4_ordinary::def::projection"></a>`def::projection` << [def::bounds](#10_horizontal/4_ordinary::def::bounds), [9_flags/12_chains::def::vertical](../9_flags/12_chains.md#9_flags/12_chains::def::vertical)

**Definition (Ordinary label projections).**
Fix an entering rank $R$ and put

$$
     R_0=\max(b_0,R+(d+1)(\rho+2)).
$$

1. At $y$ let $G_U(y)$ be the sum of the images of $I(x)$ for all $x\le y$ of relative frame $U$ of rank at most $R$. Put $G(y)=\sum_U G_U(y)$. For each signed mark $T\le Y$ put

   $$
   G_{\neg T}(y)=\sum_{U:\,T\not\le U}G_U(y).
   $$

   Use zero summands for missing labels. In particular $G_{\neg 0}=0$. For the vertical calculation use the whole quotient starting at rank $R_0$ and zero groups below that rank. Namely, put

   $$
     F(T,y)=
       \begin{cases}
          G(y)/G_{\neg T}(y) & \operatorname{rk}y\ge R_0,\\
          0 & \operatorname{rk}y<R_0,
       \end{cases}
       \qquad F(y)=F(0,y).
   $$

2. On the poset of all signed subspaces of $Y$ use size $|T|=\dim T^++\dim T^-$ and the last-label coefficients $F(T,y)$. For $D\le Y$ write $J_D^v(y)$ and $\mathcal H_D^v(y)$ for the fixed-first cochains and their cohomology as in [vertical](../9_flags/12_chains.md#9_flags/12_chains::def::vertical), with $J_D^{-1}=0$.

---

<a id="10_horizontal/4_ordinary::lem::threshold"></a>`lem::threshold` << [def::projection](#10_horizontal/4_ordinary::def::projection)

**Lemma (Cutting off the largest marks).**
The systems $G,F$ are equivariant subsystems of $I$. One has $G=I$ through rank $R$ and $F=G$ at ranks at least $R_0$.

The last-label systems satisfy [vertical](../9_flags/12_chains.md#9_flags/12_chains::def::vertical) with $l=\rho$ and initial coefficient $F$. Each incidence $F(T,y)\to F(T',y)$ for $T\le T'$ is onto.

**Proof.**
Old label summands map to the same labels on incidence, since smaller contributing vertices are still below the new one. The sum includes the identity through rank $R$. Setting the groups to zero strictly below $R_0$ gives a subsystem. Scalar transport preserves the label formulas.
At rank at least $R_0$, $G$ has type $(\rho,d)$ by [type_rules](../9_flags/10_type.md#9_flags/10_type::lem::type_rules). The summand labels $U$ are already full frames of rank at most $R$. By [large_mark](../9_flags/13_arrays.md#9_flags/13_arrays::lem::large_mark), $G_{\neg T}(y)=G(y)$ whenever $|T|>\rho$.
Hence $F(T,y)=0$ for every such $T$ at every rank.

For $T\le T'$ we have $G_{\neg T}\le G_{\neg T'}$, giving the stated surjection. All predecessors of an old label remain old. Projection of an old image to a new last label is zero by the avoidance of that label by all old summands. This proves the incidence and size requirements. $\blacksquare$

---

<a id="10_horizontal/4_ordinary::def::target"></a>`def::target` << [def::projection](#10_horizontal/4_ordinary::def::projection)

**Definition (Target for an individual cohomology class).**
Fix a mark $D$ of size at most $\rho$, a cochain degree $v\ge0$ and a vertex $y$ of relative frame $Y$ containing $D$. Let $\Sigma_v(Y)$ be the set of all strict signed flags $\sigma=(T_0<\cdots<T_v)$ in $Y$ with $|T_v|\le\rho$. Write $T_\sigma=T_v$ and use

$$
 \begin{aligned}
 M(y)&=\bigoplus_{\sigma\in\Sigma_v(Y)}G(y),\\
 M'_D(y)&=J_D^v(y)\big/\delta_D J_D^{v-1}(y).
 \end{aligned}
$$

The summands of $M(y)$ include all possible first labels and carry the whole $G(y)$. This gives an action of the full $\widetilde S_y$. The map $\psi:M(y)\to M'_D(y)$ discards flags with a different first label, takes the projections to $F(T_\sigma,y)$ and then reduces modulo coboundaries. The group $\mathcal H_D^v(y)$ is a subgroup of $M'_D(y)$ by restricting to the genuine cocycles and quotienting by those same coboundaries.

---

<a id="10_horizontal/4_ordinary::lem::lifts"></a>`lem::lifts` << [def::target](#10_horizontal/4_ordinary::def::target), [9_flags/10_type::def::field_type](../9_flags/10_type.md#9_flags/10_type::def::field_type)

**Lemma (Separate lifts for the one-step tests).**
Take $x\le y$ with $D\le X$, $\operatorname{rk}y\ge R+b_0$. Let $c$ be the image in $M'_D(y)$ of a class in $\mathcal H_D^v(x)$. A one-step enlargement $A$ of $D$ has $D<A$ and $|A|=|D|+1$.

1. The full module $M(y)$ has type $(2\rho,d)$ on $\widetilde S_y$. The map $\psi$ is equivariant for the full preimage of the pointwise stabilizer of $D$ there.
2. There is a presentation $c=\sum_U\psi(m_U)$ with $D\le U\le X$ and each $m_U$ small at $U$ of degree $d_1$ in $M(y)$. In particular if $D=X$ the element $c$ is $X$-small of degree $d_1$.
3. For each one-step $D<A\le X$, there is a presentation $c=\sum_U\psi(m_U)$ with $D\le U\le X$, $A\not\le U$, and $m_U$ small at $U$ of degree $d_1$ in $M(y)$.

**Proof.**

1. **Type of the full module.** A flag is described by the dimensions of its two lists at each step and a pair of ordered bases of the last lists adapted to all earlier ones. This uses at most $\rho$ signed columns in total. The map forgetting adapted bases is equivariant and onto, so the flag permutation module is a quotient of sums of submodules of these tuple modules.

   One may take coefficients modulo any $p$-power annihilating $G(y)$ by using the exponent filtration. Tensoring with $G(y)$ gives the direct sum defining $M(y)$, hence type $(2\rho,d)$ by [type_rules](../9_flags/10_type.md#9_flags/10_type::lem::type_rules). The subgroup fixing $D$ pointwise preserves the selected flags, their projections and the actual coboundaries. This gives equivariance of $\psi$.

2. **Original support.** If $\operatorname{rk}x<R_0$, both presentation claims hold by the empty sum. Otherwise choose a representative of the class at $x$. Lift each entry at a flag $\sigma$ to a sum in $G(x)$ and decompose it into terms in $G_U(x)$. Terms with $T_\sigma\not\le U$ have zero projection and may be discarded. Each remaining $U$ lies in $X$ and contains every label in the corresponding flag. Transport the terms to $y$ in that flag summand. They represent $c$ after $\psi$ by [threshold](#10_horizontal/4_ordinary::lem::threshold).

   The full pointwise stabilizer of $U$ in the supported scalar fixes that flag. The span of $G_U(y)$ under its whole preimage has pure degree at most $d_1$, by part 2 of [bounds](#10_horizontal/4_ordinary::def::bounds) summed over the contributing lower vertices. Their ranks are at most $R$. Each lifted term in $M(y)$ is therefore $U$-small of this degree. Collect terms at the same mark, preserving this bound by [type_rules](../9_flags/10_type.md#9_flags/10_type::lem::type_rules). When $D=X$ the only possible mark is $X$ and projection is equivariant for its stabilizer. The fixed-space condition here uses the lists of $U$, independently of the choice of lower decorations.

3. **Avoiding one enlargement.** For the given $A$, at $x$ project $J_D$ to the complex with last coefficients $F(T+A,x)$, where the sum of the two signed subspaces is taken in each sign. Include all flags, even those whose displayed coefficients are zero. This complex is exact by [join_contraction](../9_flags/12_chains.md#9_flags/12_chains::lem::join_contraction). Each entrywise projection is onto by [threshold](#10_horizontal/4_ordinary::lem::threshold). Lift a primitive of the projected cocycle entry by entry and subtract its actual coboundary. In degree zero the projected cocycle itself is zero and no subtraction is needed.

   Write $\tilde z_\sigma\in G(x)=F(x)$ for a lift of an entry at $\sigma$ after subtraction. Its zero projection at $T_\sigma+A$ says that

   $$
      \tilde z_\sigma\in G_{\neg(T_\sigma+A)}(x)
         =\sum_{U:\,T_\sigma+A\not\le U}G_U(x).
   $$

   In this decomposition discard the summands with $T_\sigma\not\le U$, since they vanish at $T_\sigma$. Each remaining $U$ contains $D\le T_\sigma$ and misses $A$. Transport as in part 2 and collect terms with the same $U$. Their sum is $U$-small since sums preserve the type of the stabilizer span.
   The projection of the total still represents $c$, since the subtracted coboundary transports to an actual coboundary. Individual terms of the sum need not be cocycles. We have used $\psi$ at individual vertices, with no natural projection from $G$ to $F$ needed across the threshold. $\blacksquare$

---

<a id="10_horizontal/4_ordinary::lem::defect"></a>`lem::defect` << [def::projection](#10_horizontal/4_ordinary::def::projection), [9_flags/12_chains::def::transition](../9_flags/12_chains.md#9_flags/12_chains::def::transition), [9_flags/10_type::def::field_type](../9_flags/10_type.md#9_flags/10_type::def::field_type)

**Lemma (Degree of the generated cohomology system).**
Let $R'\ge R$. The subsystem generated through $R'$ in $\mathcal H_D^v$ on vertices containing $D$ has pure degree at most

$$
 b_*=b_0+(Cq)^{C(\rho+1)}(1+R'+d+d_1)
$$

from rank $b_*$ onward, on the whole preimage in $\widetilde S_y$ of the pointwise stabilizer of $D$. The cohomology system is equivariant for the pointwise stabilizer of $D$ in the operating cover, and its terminal actions are trivial.

**Proof.**
Equivariance follows from the label construction, and $A_y$ fixes all flags in $Y$ pointwise on their lists and fixes $I(y)$ by hypothesis. It fixes all subquotients in question.

At a receiving vertex $y$ of rank at least $b_*$ use [lifts](#10_horizontal/4_ordinary::lem::lifts) for each contribution from $x$ of rank at most $R'$. Apply [avoidance](../9_flags/16_avoidance.md#9_flags/16_avoidance::thm::avoidance) with ambient paired frame $Y$, initial support $X$, rank bound $R'$, type $(2\rho,d)$ and individual degree $d_1$. The map $\psi$ is only required to be equivariant for the preimage of the pointwise stabilizer of $D$. The type is required on the entire domain $M(y)$ before selecting $D$. Both requirements hold by part 1 of [lifts](#10_horizontal/4_ordinary::lem::lifts).
The dimension threshold and degree fit in $b_*$ after increasing the absolute constant, which also ensures $b_*\ge R+b_0$. Sum the resulting orbit spans. The injection into $M'_D(y)$ and [type_rules](../9_flags/10_type.md#9_flags/10_type::lem::type_rules) give the bound on the generated group. $\blacksquare$

---

<a id="10_horizontal/4_ordinary::thm::ordinary_transfer"></a>`thm::ordinary_transfer` << [def::bounds](#10_horizontal/4_ordinary::def::bounds), [9_flags/12_chains::def::transition](../9_flags/12_chains.md#9_flags/12_chains::def::transition), [9_flags/19_lifts::def::reserve](../9_flags/19_lifts.md#9_flags/19_lifts::def::reserve)

**Theorem (The ordinary comparison).**
Under the two type bounds, the system $I$ has zero transitions from rank $R$ in positive degrees through $j\ge1$ at a cutoff at most

$$
 \left[C(2+j+\rho)(Cq)^{C(\rho+1)}\right]^{C(\rho+1)}
   (1+R+b_0+d+d_1).
$$

It suffices that the hypotheses hold through the selected cutoff and that the relative ambient dimension have an additional $e_{j+\rho}$ axes there.

**Proof.**

1. **Entry into the projection system.** A cycle entering through $R$ has entries in $G$ by [threshold](#10_horizontal/4_ordinary::lem::threshold). Apply [transport](../9_flags/19_lifts.md#9_flags/19_lifts::cor::transport) with lower bound $R_0$ to this system. Its image on $[R_0,R_0+j]$ is a cycle in $F$ because $F=G$ on that interval. It suffices to fill the new cycle in $F$ and include the result into $I$.

2. **One transfer of a cohomology class.** At one entering rank $R'\ge R$ use [defect](#10_horizontal/4_ordinary::lem::defect) for every first mark $D$ and degree $v$. On the suborder containing $D$ we have the terminal and degree assumptions of [partial_transfer](3_pure.md#10_horizontal/3_pure::cor::partial_transfer). Apply that corollary with both threshold and degree bounded by $b_*$, horizontal order $j+\rho$ and extra marking cost $\delta\le |D|\le\rho$. The resulting transitions from $R'$ vanish by rank

   $$
   \max(R'+\rho,b_*)+C_1(j+\rho+1)(1+b_*).
   $$

   The same is true on the whole order with zero coefficients outside the suborder, since all chains with nonzero first entry already stay in the suborder.

3. **All weights.** Apply [sweep](../9_flags/12_chains.md#9_flags/12_chains::lem::sweep) using the last-label system of [threshold](#10_horizontal/4_ordinary::lem::threshold). At most $2\rho+1$ rounds of part 2 suffice. If $P_0=1+b_0+d+d_1$, the updated rank plus $P_0$ at any one round is bounded above by

   $$
   C_2(2+j+\rho)(C_2q)^{C_2(\rho+1)}(R'+P_0).
   $$

   The initial shift fits one such factor as well. Indeed $R_0+j+P_0\le C_3(2+j+\rho)(R+P_0)$. Multiplying through at most $2\rho+2$ factors and increasing $C$ gives the displayed common cutoff. The exterior spare in each transfer is measured at its own top rank within the final one. The maximum prescribed spare thus suffices for all rounds. $\blacksquare$
