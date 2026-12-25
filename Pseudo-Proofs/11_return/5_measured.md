---
namespace: 11_return/5_measured
imports:
  - ../1_basics/4_classical.md
  - ../3_interfaces/1_model.md
  - ../3_interfaces/4_products.md
  - ../3_interfaces/5_hall.md
  - ../6_literal/7_state.md
  - ../6_literal/8_field.md
  - ../6_literal/9_physical.md
  - ../8_chart/1_frames.md
  - ../8_chart/5_orbits.md
  - ../9_flags/14_rows.md
  - 1_sizes.md
  - 2_labels.md
  - 4_system.md
---

# The two measured actions and their original readings

The row argument of [HJ](../references.md#references::ref::HJ) needs a special linear group with a $p$-group kernel. The full literal preimage may have other primes in its kernel. A **measurement** chooses a subgroup and a quotient of that preimage, retains the corresponding orbits of positions and takes the invariant coefficients. We will identify the resulting rows inside the original space $D'$ of [side](4_system.md#11_return/4_system::def::side).

In the moving case we measure near one output at a time. In the stationary case we use a single measurement on the whole family. Neither choice imposes a restriction on the maps admitted by the comparison algorithm.

---

<a id="11_return/5_measured::lem::restriction"></a>`lem::restriction` << [11_return/4_system::def::side](4_system.md#11_return/4_system::def::side), [11_return/4_system::def::later](4_system.md#11_return/4_system::def::later), [11_return/1_sizes::def::field](1_sizes.md#11_return/1_sizes::def::field), [3_interfaces/1_model::def::reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Lemma (A scalar on a fixed path).**
Take the full preimage over $L_q^0$ as in [compatible](4_system.md#11_return/4_system::lem::compatible), possibly for the original factor itself. Use its map to $S_q$. We call the image of a map in $S_q$ its scalar and use the identity on all axes outside a supported block. One can work with the true group or the literal envelope.

1. At a fixed bare record, suppose the stabilizer covers a supported field scalar $S'$ of rank at least $h/2$. For part 1 start in the full preimage of $S'$ in this stabilizer. Impose successively the identity on any specified stationary whole maps, linear readings of characteristic different from $p$ of retained log degree, and stationary coefficient actions at the indicated roles.
   Each is taken on the actual group left by its predecessors. The joint stabilizer still covers $S'$. The image on each reading, before imposing its identity, is already the image of the vertical kernel over $S'$. A perfect lift in the bare stabilizer over $S'$ with solvable scalar kernel acts trivially on all those readings.
2. Take a perfect lift with solvable scalar kernel of the corresponding prime block inside the same bare stabilizer. It too acts trivially on the stated readings. More generally, the field test of part 1 may omit a further $O_A(M)$ axes, provided the remaining field support still contains a prime subblock of rank at least $h/2$ of the prime block being lifted. The conclusion is for the original perfect prime lift.
3. For a single current output $i$ a minimal field lift $L$ over $S_q$ has a subgroup $L_i$ fixing $i$ and acting trivially on $\mathcal M_i$, minimal over the complementary scalar to a paired frame of rank $O_A(w)$.

**Proof.**

1. **Successive kernels.**
   Let $J$ be the preimage of $S'$ in the bare stabilizer. Use $\varpi:J\to S'$ for the scalar map and $J_0=J$. After fixing the first $a$ readings, let $J_a$ be the group left and $\theta$ the next reading on this group. Use the coefficient actions at their actual fixed parents by [coefficients](../6_literal/7_state.md#6_literal/7_state::lem::coefficients).

   The image of $\theta$ has no section isomorphic to $S'/Z(S')$. Indeed use the stationary cut for the stationary actions and [valuation](1_sizes.md#11_return/1_sizes::lem::valuation) for linear readings of different characteristic, with the exclusions of [margins](1_sizes.md#11_return/1_sizes::lem::margins). Starting from $\varpi(J_0)=S'$, part 2 of [minimal](1_sizes.md#11_return/1_sizes::lem::minimal) gives

   $$
       J_{a+1}=\ker\theta,\qquad
       \varpi(J_{a+1})=S',\qquad
       \theta(J_a)=\theta(J_a\cap\ker\varpi).
   $$

   The last group is an image of a subgroup of the original top kernel extended by $p$-groups. Its sections therefore satisfy the smaller vertical cutoff by [vertical](../6_literal/7_state.md#6_literal/7_state::lem::vertical).

   A perfect lift in $J$ with solvable scalar kernel has the field simple section in every nontrivial quotient. Indeed a quotient by a normal subgroup with full scalar image is solvable and perfect, and a proper normal image in $S'$ is central. Consequently the lift acts trivially on the first reading and then on each successive reading.
2. **Finer test.**
   The vertical cutoff excludes the prime simple section at the stated rank by [margins](1_sizes.md#11_return/1_sizes::lem::margins). To realize a further omission, expand each omitted vector and form entrywise in a fixed prime basis of $\mathbb F_q$. Keeping all resulting vectors and forms costs $O_A(fM)$ prime axes by [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion). A prime matrix fixing these components fixes the original field marks.

   Let $H_p$ be the given perfect prime lift. At each step use the observation homomorphism on the full bare stabilizer fixing the earlier readings. Its restriction to the field preimage is the $\theta$ of part 1. Let $S''$ be the remaining prime scalar and $K$ its full preimage in $H_p$. Assuming the earlier readings fixed on $H_p$, we have $K\le J_a$. Thus $\theta(K)$ satisfies the vertical bound of part 1.

   By part 2 of [minimal](1_sizes.md#11_return/1_sizes::lem::minimal) the kernel on $K$ still covers $S''$. It has noncentral image in the original prime block, so it normally generates $H_p$ by part 3 of that lemma. Hence $H_p$ fixes this reading. Repeating on the successive kernels gives the conclusion, also when there was no additional omission. The argument compares the prime simple section with the vertical cutoff only.
3. **One output.**
   Let $L_i^{\rm pt}$ denote the stabilizer of $i$ in $L$ and let $\varpi$ here denote the scalar map on $L$. By [rank](../6_literal/8_field.md#6_literal/8_field::lem::rank),

   $$
       \log[S_q:\varpi(L_i^{\rm pt})]\le\log[L:L_i^{\rm pt}]
            =\log|L\cdot i|=O_A(k).
   $$

   By [support](../1_basics/4_classical.md#1_basics/4_classical::lem::support) the image contains the scalar off a frame of rank $O_A(k/(h\log q))$. This argument uses the index alone, so any $p'$-part in the kernel of $L$ causes no difficulty. Take $L_i$ minimal over this complementary scalar inside $L_i^{\rm pt}$.
   Its kernel is nilpotent by [minimal](1_sizes.md#11_return/1_sizes::lem::minimal). By part 1 the successive whole stationary maps controlling the current coefficient are fixed on this lift. In a scalar evaluation the address includes the indicated covector, so the linear and contragredient transports cancel in the pairing. In each case this gives trivial action on the current coefficient. $\blacksquare$

---

<a id="11_return/5_measured::def::plane"></a>`def::plane` << [11_return/4_system::def::side](4_system.md#11_return/4_system::def::side), [11_return/4_system::def::later](4_system.md#11_return/4_system::def::later), [11_return/1_sizes::def::field](1_sizes.md#11_return/1_sizes::def::field), [3_interfaces/5_hall::def::data](../3_interfaces/5_hall.md#3_interfaces/5_hall::def::data), [3_interfaces/4_products::def::prezero](../3_interfaces/4_products.md#3_interfaces/4_products::def::prezero), [8_chart/1_frames::def::cover](../8_chart/1_frames.md#8_chart/1_frames::def::cover)

**Definition (Measured action at a high entrance).**
Use the original envelope in [side](4_system.md#11_return/4_system::def::side), with the required private witnesses exposed by [public](4_system.md#11_return/4_system::lem::public). Work inside

$$
    \pi_b^{-1}(L_q^0)\ \twoheadrightarrow\ L_q^0\ \twoheadrightarrow\ S_q .
$$

For a later aligned test put its projected $L_q^0$ into this same preimage on the old comparison. The kernels $T,B,T^+$ still refer to the old comparison. In what follows $C$ denotes a centralizer of the Hall subgroup as in [data](../3_interfaces/5_hall.md#3_interfaces/5_hall::def::data). The compact coordinate will always be named explicitly.

Make either of the following choices.

* **Marked output.** Choose $\Pi\in\operatorname{Syl}_p(T)$ and a minimal lift $L$ of $S_q$ in the normalizer of $\Pi$. Put $R'$ equal to the Hall $p'$-subgroup of its scalar kernel. For any $i$ take $L_i$ as in [restriction](#11_return/5_measured::lem::restriction), with scalar image $S$. Put

  $$
    A=A_i=R'\cap L_i,\qquad C=C_\Pi(A),\qquad
    \widetilde G=C L_i .
  $$

* **Augmented position.** In the stationary case choose $\Pi^+\in\operatorname{Syl}_p(T^+)$ and put $\Pi=\Pi^+\cap T$. Take a minimal lift $L$ of $S=S_q$ in the normalizer of $\Pi^+$. Let $A$ be the Hall $p'$-subgroup of its scalar kernel and put

  $$
     C^+=C_{\Pi^+}(A),\qquad C=C^+\cap T,\qquad
     \widetilde G=C^+ L .
  $$

Use the following maps, groups and spaces in both cases.

$$
\begin{aligned}
   \bar G&=\widetilde G/A,\qquad \pi:\bar G\longrightarrow S,\qquad P=\ker\pi,\\
   K_0&=C\cap B,\qquad C_j=C\cap K_j,\\
   \bar I&=I/A,\qquad \mathcal N=\mathcal M^A,\qquad
   E=(d(K_0))^\perp\le\mathcal N^* .
\end{aligned}
$$

First take the intersections with $B$ and the whole private kernels $K_j$ in the original envelope. As in [private](../3_interfaces/4_products.md#3_interfaces/4_products::lem::private), $j$ designates a **transport-closed collection** of attachments at an older completed comparison. Take this collection before choosing a particular selector. Include all permuted attachments together, with each coupled set of slots in its joint family. The private kernel fixes the entire exterior of the collection.

The positions in $\bar I$ are orbits. At $[i]\in\bar I$ use the space $\mathcal N_{[i]}$ of invariant vectors supported on that orbit and its dual as row coefficient. Keep zero spaces. For a tuple of operands use its simultaneous $A$-orbit, including all required incidences. For example, if $A$ shifts two copies of $\mathbb Z/3\mathbb Z$ diagonally, the pairs $(0,0)$ and $(0,1)$ give different records even though their individual projections give the same two orbits.

---

<a id="11_return/5_measured::lem::measure"></a>`lem::measure` << [def::plane](#11_return/5_measured::def::plane), [8_chart/1_frames::def::cover](../8_chart/1_frames.md#8_chart/1_frames::def::cover), [3_interfaces/5_hall::def::data](../3_interfaces/5_hall.md#3_interfaces/5_hall::def::data)

**Lemma (Measurement).**

1. Both choices exist. They give finite $p$-covers $\bar G\to S$ of rank $h-O_A(w)$, with $C=C_\Pi(A)$ embedded normally in $\bar G$ and contained in $P$. The normalizing representatives in $\widetilde G$ act on this $C$ by genuine conjugation and the action descends to $\bar G$.
2. One has $d(K_0)=U^A$. Evaluation at one representative gives $\mathcal N_{[i]}\cong\mathcal M_i^{A_i^{\rm pt}}$ for $A_i^{\rm pt}=\operatorname{Stab}_A(i)$. Restriction identifies $(\mathcal M^*)^A$ with $\mathcal N^*$, equivariantly for $\bar G$.
3. This identification takes $D'^A$ to $E$. If $Y\subseteq I$ is $A$-invariant, it takes $D'[Y]^A$ to $E[Y/A]$. This holds on the whole invariant domain before any restriction.

**Proof.**

1. **Actual lifts.**
   Sylow conjugacy in $T$ or $T^+$ permits correction of each lift to the specified normalizer. Choose $L$ minimal there over $S_q$. Its image covers $L_q^0$ by minimality of $L_q^0$ over $S_q$. The kernel of $L\to S_q$ is nilpotent by [minimal](1_sizes.md#11_return/1_sizes::lem::minimal). Its Hall $p'$-subgroup is characteristic in it, and lies in $T$ since the layers above $T$ in the scalar kernel are $p$-groups by [compatible](4_system.md#11_return/4_system::lem::compatible).

   In the marked case $L_i\le L$ normalizes $\Pi$. Its own scalar kernel has Hall $p'$-subgroup $R'\cap L_i$. Indeed both parts of any element in a finite nilpotent group are powers of it, so the decomposition into $p$- and $p'$-parts passes to subgroups.

   In the augmented case $\Pi=\Pi^+\cap T$ is Sylow in $T$ by normality of $T$ in $T^+$. The group $L$ normalizes both Sylow subgroups. Hence $C^+\cap T=C_\Pi(A)$.

   In each case the chosen lift over $S$ normalizes $A$ and the indicated centralizers. Thus $A\triangleleft\widetilde G$. In $\widetilde G/A$ the kernel over $S$ is a product of the normal image of $C$ or $C^+$ with the image of the lift's scalar kernel. Both are $p$-groups, since dividing by $A$ removes the entire Hall $p'$-part from the second. The embedding of $C$ follows from $C\cap A=1$, and $[C,A]=1$ gives independence of lifts in the conjugation action. The rank assertion is [restriction](#11_return/5_measured::lem::restriction).
2. **Invariant values.**
   By [centralize](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::centralize), the full translation image of $\Pi\cap B$ is $U$ and its $A$-fixed image is attained on $C\cap B$. Hence $d(K_0)=U^A$. To recover a vector of $\mathcal N_{[i]}$ from its value $v$ at $i$, put $m(a)v$ at $ai$ for every $a\in A$. This gives one well-defined vector precisely when $A_i^{\rm pt}$ fixes $v$. For the dual identification use

   $$
      e_A=|A|^{-1}\sum_{a\in A}m(a).
   $$

   This is a projection onto $\mathcal N$ commuting with every normalizer action. The inverse to restriction on duals is $\lambda\mapsto\lambda e_A$.
3. **Invariant rows.**
   Invariance of $U$ gives $e_A U=U^A$. Thus extension by $e_A$ kills all of $U$ precisely when the original functional kills $d(K_0)$. Both extension and restriction respect support on unions of $A$-orbits. This is also the dual of the identity $\operatorname{pr}_Y(U^A)=(\operatorname{pr}_Y U)^A$, since an invariant vector in the projection has an invariant lift by averaging. $\blacksquare$

---

<a id="11_return/5_measured::def::query"></a>`def::query` << [def::plane](#11_return/5_measured::def::plane), [11_return/1_sizes::def::reserve](1_sizes.md#11_return/1_sizes::def::reserve), [9_flags/14_rows::def::row_condition](../9_flags/14_rows.md#9_flags/14_rows::def::row_condition), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Definition (Row problem at this entrance).**
Use the joint displacement image $d(K_0)$ on **all** of $\mathcal N$. Every initial position, including one already fixed by the group, is counted once at this initial layer. Its row space $E$ identifies with the whole $D'^A$ by [measure](#11_return/5_measured::lem::measure). A return from a smaller support still uses these same outputs.

The requested conclusion is the row condition with paired allowance $a$ and relative floor $D_0$. We will use

$$
      a\ge1,\qquad D_{\rm in}\le D_0\le k^{3/4}.
$$

For every paired block $W$ of the field scalar with $\dim W\ge D_0$, take any subgroup $H'\le\bar G$ with $\pi(H')=S(W)$. For any finite fixed set of copies $J$ and any $H'$-transported family of subgroups $\mathcal L_y\le(\mathcal N_y^*)^J$ require that

$$
       E^J\cap\bigoplus_{y\in\bar I} \mathcal L_y
$$

be generated by terms of the following kind. For each term there is **one** perfect subgroup of $H'$ over the full complementary scalar off at most $a$ paired axes in $W$. It fixes separately every occupied position and its value in the term. The subgroup can depend on the term.

This requirement also applies after transported positionwise homomorphisms or output support restrictions, as in [derived](../9_flags/14_rows.md#9_flags/14_rows::lem::derived). For instance imposing zero off an invariant subset of $\bar I$ still uses the whole original displacement image in defining $E$. The comparison algorithm need not search for the generating terms.

---

<a id="11_return/5_measured::lem::tower"></a>`lem::tower` << [def::plane](#11_return/5_measured::def::plane), [3_interfaces/1_model::def::reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame), [8_chart/1_frames::def::cover](../8_chart/1_frames.md#8_chart/1_frames::def::cover)

**Lemma (Qualified whole readings).**
Let $r=[t]$ be one simultaneous orbit of a bare record under $A$. It identifies the actual occupied path and all bare tags required for the readings below. Suppose the scalar image of $\bar G_r$ contains a pointwise stabilizer $T(U_+,U_-)$ of ordinary size $O_A(M)$. Use

$$
    D_r=(\bar G_r\cap\pi^{-1}T(U_+,U_-))^\infty .
$$

1. There is one perfect subgroup $J_*$ of the genuine stabilizer of $t$ in $\widetilde G$, determined by $t$ and $D_r$, which maps onto $D_r$ and contains the actual representatives in $C$ of $C\cap D_r$. Every whole-map reading at $t$ whose fixed-role action lacks the middle field simple section is fixed by $J_*$. This holds successively for any ordered list of such readings, using each original homomorphism only after fixing its required predecessors. The quotient action on an invariant coefficient or on an induced orbit alphabet is then trivial on $D_r$ when determined by these readings and the bare fixation.
2. The assertion applies to the fixed-parent stationary readings, to the linear readings in different characteristic, and to the low part of the original entrance top when needed. On actual $C\cap D_r$ it also gives identity of the older designated higher maps built from the compact coordinate and these readings, with the stipulated affine readings and occupied children included. For an affine linear ambiguity in the **current** characteristic one uses its original top and the small normal ambiguity group at the fixed parent.
3. A later perfect terminal in this chart acting over a supported scalar, fixing $r$ and the projections of the two signed marks, inherits these conclusions for the same readings. The qualifying marks can be chosen equivariantly. For $c,c'\in C$ in the same right-multiplication class $c(C\cap D_r)$, all the indicated readings at the original tagged source agree.

**Proof.**

1. **Work before the Hall quotient.**
   By [structure](../8_chart/1_frames.md#8_chart/1_frames::lem::structure) the pointwise stabilizer maps onto a middle special linear group with $p$-group kernel. The middle rank is at least $h/2$ by [margins](1_sizes.md#11_return/1_sizes::lem::margins). By [measure](#11_return/5_measured::lem::measure) and passage to the derived terminal, $D_r$ maps onto this middle group with a $p$-group kernel. Thus every nontrivial quotient of $D_r$ has the middle projective simple section, by the perfect quotient argument in [restriction](#11_return/5_measured::lem::restriction).

   Write $J_0$ for the stabilizer of the **joint** representative $t$ in the preimage of $D_r$ in $\widetilde G$. Then

   $$
       1\longrightarrow A_t\longrightarrow J_0
                    \xrightarrow{\ \psi\ }D_r\longrightarrow1
   $$

   is exact. Indeed one element of $A$ corrects the representative at all its operands. Here $A_t$ is a nilpotent $p'$-group since $A$ lies in the nilpotent kernel of a minimal lift in both choices of [plane](#11_return/5_measured::def::plane). Take

   $$
          J_*=J_0^\infty,\qquad \psi(J_*)=D_r,\qquad J_0=A_t J_*,
   $$

   by [minimal](1_sizes.md#11_return/1_sizes::lem::minimal) and perfection of $D_r$. In particular $J_0/J_*$ has order prime to $p$. The kernel of $J_*$ over the middle group is solvable, being an extension of $J_*\cap A_t$ by a $p$-group. The perfect quotient argument of [restriction](#11_return/5_measured::lem::restriction) therefore gives the middle simple section in every nontrivial quotient of $J_*$. Apply this argument to the readings in order. Fixing the predecessors makes the next map a homomorphism on the same $J_*$.

   Each actual representative in $C$ of $C\cap D_r$ fixes $t$ by [decode](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::decode) and is a $p$-element, so lies in $J_*$. The argument works at every representative. For an action downstairs determined by these observations, triviality on $J_*$ implies triviality on $D_r$ by surjectivity. Arbitrary normalizing lifts need not fix $t$.
2. **Which readings qualify.**
   First use the stationary or smaller actions, including displayed stationary coefficient and frame actions, at their original parents. Use [valuation](1_sizes.md#11_return/1_sizes::lem::valuation) for the prescribed linear actions of characteristic different from $p$. These exclusions use the same large-rank margins as [restriction](#11_return/5_measured::lem::restriction). They apply also when the low part of the first top is read as a separate homomorphism. Each action used at this stage is on the actual stabilizer of the original tagged data. Where a local conjugation on an affine ambiguity group $M_0$ is needed, include this action here. A generating set of size at most $\log|M_0|$ gives

   $$
       \log|\operatorname{Aut}(M_0)|\le(\log |M_0|)^2.
   $$

   The bound on $M_0$ in [old_affine](../6_literal/9_physical.md#6_literal/9_physical::lem::old_affine) excludes the large field simple section as well.

   Up to here the observations on $J_*$ use the actual parent and child addresses, the low actions and the conjugation just described. They do not use the full affine linear part in characteristic $p$.

   Now work just on the genuine $C\cap D_r$ lifts. The common compact coordinate is identity since $C\le T$. The fixed low part puts the original entrance top at identity. In a tagged affine comparison the two tag values and this top determine the local linear map by the tag transport rule.
   For an older linear ambiguity now in characteristic $p$, [old_affine](../6_literal/9_physical.md#6_literal/9_physical::lem::old_affine) puts its image in $M_0$ and gives $O_p(Z(M_0))=1$. With conjugation on $M_0$ already trivial its image belongs to that center and has $p$-power order, hence is identity. The fixed designated child then determines the shift whenever it is needed. This uses no kernel of a potentially large defining-characteristic linear action.

   Read the earlier higher maps in their actual order of construction. A pinned stationary step uses its whole map. An affine step uses the preceding data and its stipulated child. A specified endpoint or incidence uses its real tagged occurrence with the preceding maps. A composition, projection or inverse of maps so fixed is fixed. This proves the assertion about the earlier higher maps on the given operands by [placement](../6_literal/9_physical.md#6_literal/9_physical::thm::placement). A common motion specified by many independent path readings is tested at its actual positions. We need no $O_A(k)$ bound on the logarithm of the number of possible whole maps at a position.
3. **Restriction and equality.**
   A supported transformation fixes the two earlier signed spaces pointwise as soon as it fixes their two projections. The smaller group therefore lies in $\bar G_r\cap\pi^{-1}T(U_+,U_-)$, and its perfect terminal lies in $D_r$. Thus it acts trivially on the indicated quotients and we have the claims on its intersection with $C$.

   For this perfect terminal $D_1\le D_r$ take $(\psi^{-1}D_1)^\infty$ in $J_0$. It lies in $J_*$ and so fixes the same readings. As above it maps onto $D_1$ and has index prime to $p$ in $\psi^{-1}D_1$, retaining every actual $C$-representative of $C\cap D_1$.

   By [minimal_mark](../8_chart/1_frames.md#8_chart/1_frames::cor::minimal_mark) the two smallest signed spaces defining an eligible stabilizer at $r$ commute with transport. On restriction keep their projections as required columns and take the smallest eligible spaces there. Mates added only for the proof of an exclusion need not be distinguished.

   Finally $c^{-1}c'\in C\cap D_r$ fixes all the values at the source by parts 1 and 2. The composition law gives equality of the indicated readings on $c,c'$. The equality uses one source and the same genuine tagged operands. $\blacksquare$

---

<a id="11_return/5_measured::lem::raw"></a>`lem::raw` << [def::plane](#11_return/5_measured::def::plane), [def::query](#11_return/5_measured::def::query), [11_return/2_labels::def::letters](2_labels.md#11_return/2_labels::def::letters), [8_chart/5_orbits::def::grades](../8_chart/5_orbits.md#8_chart/5_orbits::def::grades), [3_interfaces/4_products::def::prezero](../3_interfaces/4_products.md#3_interfaces/4_products::def::prezero)

**Lemma (Groups and data for the row problem).**
For each request in the row problem take $H_1\le H'$ minimal over $S(W)$ and put

$$
       G_0=CH_1,\qquad P_0=C\ker(\pi|_{H_1}).
$$

1. $H_1$ is perfect and $G_0\to S(W)$ is a $p$-cover with kernel $P_0$. The needed normal groups of raw maps $C,K_0$ and the private groups $C_j$ are retained with their actual conjugation actions. The full domain can be used for the tests on $C$ even when the permitted constraints on the output are only $H'$-equivariant. The final fixing groups may all be taken inside $H_1$ if the row conclusion is proved there.
2. On any stipulated simultaneous bare record of original log orbit $O_A(L_0 k)$ with $1\le L_0\le1+H$, the high measured action gives a paired mark and a bound on the number of moving terms in the thin grades, both $O_A(L_0 w)$. They are inherited on genuine supported restrictions in this chart in the sense of [broad](2_labels.md#11_return/2_labels::lem::broad). The same holds in particular with $L_0=1$ at an original single output. The fixed-parent readings of [tower](#11_return/5_measured::lem::tower) are available at the actual orbit records.
3. $P_0$ fixes the older marked selector values. The attachments of a selector can still move. Use the complete pre-zero domain of each completed marked family. If its characteristic is $p$, use an $A$-fixed origin and a private correction from the destination $C_j$ for the entire selected family. In a different characteristic use a $\Pi$-fixed origin. In this latter case, after recognition on the pre-zero system, it suffices that the operands of each rebased equality agree jointly with those of a genuine $C$-map. The earlier augmented children instead keep their actual reference, bare anchor, decorations, incidence and tests.

**Proof.**

1. **Operating groups.**
   By [measure](#11_return/5_measured::lem::measure), $C$ is normal in $\bar G$ and centralizes $A$ before passage to that group. Taking the scalar of a product gives $P_0$ and [minimal](1_sizes.md#11_return/1_sizes::lem::minimal) gives perfection of $H_1$. Conjugation on $C$ is independent of the chosen normalizing lift. Intersect with the kernel $B$ of the whole shared motion and separately with the private kernels of [independence](../3_interfaces/4_products.md#3_interfaces/4_products::lem::independence).
   A complete transport-closed collection and its outside data are carried to themselves by the acting group. Its full kernel $K_j$ is therefore normal under the acting preimage. Since $C$ embeds and the conjugation descends, $C_j=C\cap K_j$ and $K_0$ are normal in $G_0$, including any $C_j$ not contained in $K_0$. An individual test inside this collection and its destination use those full groups. This requires no action of every element of $K_j$ on the orbit records.

   One may use the presentation of [decode](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::decode) to test the genuine $C$-moves. It uses the original diagonal orbit records and checks the corresponding whole maps at their real operands. It is faithful on $C$ by uniqueness of the induced point maps on the original faithful domain. The group $H_1$ acts on the orbit presentation.
   Its representatives for verifying these claims on original points are taken in $\widetilde G$. There is no asserted action of $H_1$ on individual unquotiented anchors. In particular the raw corrections are elements of $C$, whereas the final scalar lifts need to lie in $H'$. Any output constraints allowed for $H'$ are allowed for $H_1$. A proof under $H_1$ therefore suffices. No such constraint is used to discard part of the domain on which $C$ is recognized.
2. **Bare grades.**
   Orbit projection does not increase the original orbit size by [decode](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::decode). Apply [broad](2_labels.md#11_return/2_labels::lem::broad) with the full scalar kernel $P$, using the original record bounds of [rank](../6_literal/8_field.md#6_literal/8_field::lem::rank). This gives the bounds, including $O_A(M)$ for the whole allowed packet. Apply [tower](#11_return/5_measured::lem::tower) to the corresponding signed marks.
   For the high invariant coefficient at a single output the action of its complementary perfect terminal is trivial by that lemma. Thus the transported value of a covector is known there. For $b\in K_0$ the pairing with $d(b)$ is unchanged by simultaneous transport, since $d(gbg^{-1})=m(g)d(b)$ for $g\in\widetilde G$. On smaller genuine groups one uses the projected signed marks and compares the actual smaller orbit grades by [inheritance](../8_chart/5_orbits.md#8_chart/5_orbits::lem::inheritance). No new orbit-size division at the smaller rank is needed.
3. **Older observations.**
   The actual older letters at this pre-merge entrance have the action in the definition of old letters. They are read through the retained compact coordinate in the earlier outer branch, with any indicated type action, by [representation](../6_literal/8_field.md#6_literal/8_field::prop::representation). Their degrees are the original ones of [rank](../6_literal/8_field.md#6_literal/8_field::lem::rank). In particular $A_{\rm let}$ can be fixed before the list lengths.

   In [marked](../6_literal/8_field.md#6_literal/8_field::def::marked) each open branch already fixes its individual factors and acts by inners. Even counting transport between charts of a single original comparison, the type group has order bounded by the factorial of the number of factors times the product of their outer orders. Its log order is at most $\operatorname{poly}_A(x)\log(2+k)=o(k)$ by the factor count and [outer](../1_basics/4_classical.md#1_basics/4_classical::lem::outer). A closed split supplies no further type. This verifies the bound on $\ell_p(\Theta)$ separately at the birth of each letter.

   At a moving attachment use the actual transport of [words](../6_literal/9_physical.md#6_literal/9_physical::lem::words), with the corresponding eligible list. The vertical $C$ acts trivially on them. Apply [kernel](2_labels.md#11_return/2_labels::lem::kernel) to $P_0$. For a prescribed list use [word](2_labels.md#11_return/2_labels::lem::word) only at its complete prescription, together with the independent marks of the attachment if needed.

   For the completed marked tests use [origins](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::origins). In characteristic $p$ the displacement of a genuine parent transport normalizing $A$ lies in the invariant private image at the destination. One element of $C_j$ there clears all the selected slots together.

   In a different characteristic every $C$-map fixes the chosen origin since $C\le\Pi$. For each slot require a joint agreement with one such map, including the destination and the required local readings. The map can vary from slot to slot. The assembled rebased displacement vanishes on every slot, and the recognized pre-zero transport carries the old private directions. This proves the projected equation without changing the component. Recovery of a witness with the original zero displacement can still require an element of the full private kernel.

   These arguments require all original private choices over the full exterior. By [independence](../3_interfaces/4_products.md#3_interfaces/4_products::lem::independence) a completed augmented product can instead be kept with all its actual internal restrictions, at its original attachments. It need not offer a private translation correction of the marked kind. $\blacksquare$
