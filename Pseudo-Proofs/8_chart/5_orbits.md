---
namespace: 8_chart/5_orbits
imports:
  - 1_frames.md
  - 3_thin.md
---

# Relative grades of a point orbit

A point stabilizer in the kernel $P$ need not be normal. To measure how much a point moves, [HJ](../references.md#references::ref::HJ) use a subgroup chain from $P$ down to this stabilizer with elementary abelian successive quotients. We track the moving simple factors of those quotients. A fixed scalar support permits comparison by refining the sequences. To obtain a support inside a prescribed subgroup we use the same elementary groups as spaces of translations, choosing extra fixed vectors or covectors one step at a time.

When a point stabilizer already covers the scalar, we can recover its translation spaces for another action by finding a representative of the prescribed scalar on each pair of points. Representatives may depend on the pair. Throughout $F=\mathbb F_q$, $q=p^f$, $k=\mathbb F_p$ and logarithms without a subscript are binary. We use [cover](1_frames.md#8_chart/1_frames::def::cover) and the same-field scalar groups of [frame](1_frames.md#8_chart/1_frames::def::frame).

---

<a id="8_chart/5_orbits::def::grades"></a>`def::grades` << [8_chart/1_frames::def::cover](1_frames.md#8_chart/1_frames::def::cover), [8_chart/3_thin::def::thin](3_thin.md#8_chart/3_thin::def::thin)

**Definition (Relative grades).**
Let $\pi:G\to T$ be a finite $p$-cover with kernel $P$. Use a decreasing central elementary series $P_i$ from $P_0=P$ to $P_t=1$, invariant under $G$, so $[P,P_i]P_i^p\le P_{i+1}$. A characteristic choice is $P_{i+1}=[P,P_i]P_i^p$. For $C\le H\le P$ put

$$
 H_i=H\cap P_i,\qquad
 B_i=H_i C,\qquad
 V_i(H,C)=B_i/B_{i+1}.
$$

These are the relative grades on the interval from $H$ to $C$. For a $G$-set point $y$ put $P_y=P\cap G_y$, and take $(H,C)=(P,P_y)$ for its orbit grades. For a perfect subgroup $D$ one also uses $(P,P_D)$ with $P_D=P\cap D$.

Suppose $A\le G$ normalizes both endpoints and covers a specified supported scalar $S$ of dimension at least $15$, with $\pi(A)=S$. When all these grades are thin on $S$, the two moving multiplicities are the total numbers of simple summands of each sign, and their sum is the moving count. We use $m_S(H,C)$ for this sum and $m_{G,S}(y)=m_S(P,P_y)$ when the action is supplied by $G_y\cap\pi^{-1}S$. Fixing a different lift of each scalar within the normalizer does not affect this action.

---

<a id="8_chart/5_orbits::lem::grade_action"></a>`lem::grade_action` << [def::grades](#8_chart/5_orbits::def::grades)

**Lemma (The actual elementary quotients).**
The characteristic series in [grades](#8_chart/5_orbits::def::grades) terminates. Each $B_{i+1}$ is normal in $B_i$. The grade is elementary with action of $A$ through $S$. The dimensions satisfy

$$
 \sum_i\dim_k V_i(H,C)=\log_p[H:C].
$$

In particular for a point orbit this is $\log_p|Py|$. If $\log_p[H:C]<\binom{a}{2}$ where $a$ is the $F$-dimension of the support of $S$, all grades are thin and

$$
 m_S(H,C)\le\frac{\log[H:C]}{a\log q}.
$$

The count bound also holds whenever thinness is otherwise known.

**Proof.**

A finite $p$-group has a central series with cyclic order-$p$ factors by taking a central subgroup of order $p$ recursively in the quotient. The stated characteristic recursion descends at least as fast as this series. Each $H_i$ is normal in $H$ and $[H,H_i]H_i^p\le H_{i+1}$. Modulo $H_{i+1}$ the subgroup $H_i$ is central elementary, proving the normality and the assertion on the grade. Equivalently the latter is

$$
 H_i/\bigl(H_{i+1}(H_i\cap C)\bigr).
$$

Conjugation preserves these subquotients for each normalizer in the definition. Two choices of a scalar lift differ by an element of $P$ normalizing $H$ and $C$, trivial on the grade by $[P,P_i]\le P_{i+1}$. Summing dimensions telescopes the indices. Under the dimension bound use [small_simple](3_thin.md#8_chart/3_thin::lem::small_simple) on each simple factor and [thin_split](3_thin.md#8_chart/3_thin::lem::thin_split) on its grade. A moving simple costs exactly $fa$ prime dimensions. $\blacksquare$

---

<a id="8_chart/5_orbits::lem::refinement"></a>`lem::refinement` << [def::grades](#8_chart/5_orbits::def::grades)

**Lemma (Equivariant refinement).**
For two decreasing subnormal series between common endpoints, invariant under a group $A$ and with elementary factors, the totals of all simple $kA$-multiplicities agree. In particular the total simple multiplicities of the relative grades can be computed in any such series. One may concatenate invariant series through an intermediate subgroup. If $A$ surjects onto a supported scalar of dimension at least $15$ and the actions on both series factor through this projection on every grade, thinness of the grades of one series implies thinness of the other with the same two moving multiplicities.

**Proof.**

Write the series as $B_i,D_j$. Refine the $i$-th step through $B_{i+1}(B_i\cap D_j)$, and the $j$-th step through $D_{j+1}(D_j\cap B_i)$. The two factors at the pair $i,j$ are each the quotient of $B_i\cap D_j$ by

$$
 (B_{i+1}\cap D_j)(B_i\cap D_{j+1}).
$$

Both subgroups in the product are normal in the intersection. For the first identification map $B_i\cap D_j$ onto the refined factor. An element in the kernel is a product from $B_{i+1}$ and $B_i\cap D_{j+1}$, hence its first factor lies in $D_j$ as well. The other identification follows by interchanging series. These maps are equivariant because the series are invariant. Total multiplicities now agree by the composition series theorem for modules. The last conclusion uses [thin_split](3_thin.md#8_chart/3_thin::lem::thin_split). No normality of the bottom endpoint in the top endpoint is needed. $\blacksquare$

---

<a id="8_chart/5_orbits::lem::inheritance"></a>`lem::inheritance` << [def::grades](#8_chart/5_orbits::def::grades), [8_chart/1_frames::def::frame](1_frames.md#8_chart/1_frames::def::frame)

**Lemma (Genuine restrictions and quotients).**
In [grades](#8_chart/5_orbits::def::grades) suppose the interval is thin for $A$ over $S$. In parts (1) and (2) take $A'\le A$ over a supported subgroup $S'$ of $S$ of dimension at least $15$.

1. For an $A'$-invariant subgroup $H'\le H$, the interval $(H',H'\cap C)$ with grades from the ambient $P_i$ inherits thin grades and each moving multiplicity is at most the old one. Enlarging the lower endpoint inside $H'$ by an $A'$-invariant subgroup can only decrease these multiplicities.
2. The assertion applies to an actual subgroup $J\le G$ with $H'=J\cap P$ in a point comparison, over any such scalar already covered by $J_y$. It also applies after a scalar-preserving surjection, provided the kernels, points and actions compared are those under that surjection.
3. For the **same** interval, suppose the new scalar is obtained using another choice of support, possibly much smaller, of dimension $a'\ge15$. Assume that a subgroup of $N_G(H)\cap N_G(C)$ maps onto the new scalar. It suffices that the old and new supports have a common supported subgroup of dimension at least four. Then the interval is thin on the new support with unchanged moving multiplicities.

**Proof.**

1. **Relative series.**
   Intersect $B_i$ with $H'$. Its steps embed in the old grades and are $A'$-invariant. On restriction each old moving simple contributes exactly one signed moving simple by [thin](3_thin.md#8_chart/3_thin::def::thin). Compare this intersection series with $(H'\cap P_i)(H'\cap C)$ by [refinement](#8_chart/5_orbits::lem::refinement). The scalar factorization for the latter series is [grade_action](#8_chart/5_orbits::lem::grade_action). For a larger lower endpoint $C'$, the maps of relative grades to those for $C'$ are surjective since every class is represented in $H'\cap P_i$.

   For a characteristic central elementary series formed inside $H'$ itself, refinement still compares the simple multiplicities. To deduce thinness there one also needs scalar factorization of the $A'$-action on its grades. This holds in particular when $A'\cap P\le H'$, by centrality of the internal grades in their respective quotients.

   For example let $G=S\times P$ with $P$ the upper unitriangular $3$-by-$3$ group over $k$, and use $A'=A=G$, $H=P$, $C=1$. Put $x_{ij}=1+E_{ij}$. The ambient central grades are static, as are their restrictions to $H'=\langle x_{12},x_{13}\rangle$.
   Yet $H'$ is elementary abelian and its single internal grade admits nontrivial conjugation by $x_{23}$ since $[x_{12},x_{23}]=x_{13}$. Here the action on that grade does not factor through $S$.

2. **Points and quotients.**
   In the point case use $A=G_y\cap\pi^{-1}S$ and the supported part of $J_y$ for $A'$. Then $H'\cap P_y=J\cap P_y$. Under a surjection preserving scalar, the kernel of the scalar maps onto the kernel downstairs. Pull an invariant series downstairs back between its full preimage endpoints. The factors are unchanged. If a point is mapped equivariantly to another point, the inverse image of the latter stabilizer contains the old one, giving the preceding quotient comparison. In particular a kernel acting trivially on the retained point action creates no extra grade when one just changes to the image group.

3. **Two supports.**
   Use the same initial central series for both actions. On the common support each grade has the same action by [grade_action](#8_chart/5_orbits::lem::grade_action). The independence of lifts uses only $[P,P_i]\le P_{i+1}$, so it applies also when the common support has fewer than $15$ axes. The old restriction is thin there with the same counts by the linear part of [signed_maps](3_thin.md#8_chart/3_thin::lem::signed_maps). Use [promotion](3_thin.md#8_chart/3_thin::lem::promotion) on the new scalar and equality of multiplicities under restriction. In applications a full frame for the old marks can be projected to the new support and completed there by [completion](1_frames.md#8_chart/1_frames::lem::completion) to exhibit such a common subgroup. $\blacksquare$

---

<a id="8_chart/5_orbits::lem::joint"></a>`lem::joint` << [def::grades](#8_chart/5_orbits::def::grades)

**Lemma (Several selected records).**
Take points $y_1,\ldots,y_b$ in actual actions of one cover, with common point stabilizer covering $S$. Put $C_0=P$ and $C_i=P\cap\bigcap_{j\le i}G_{y_j}$. The grades from $P$ to $C_b$ have the total simple multiplicities of the concatenated intervals from $C_{i-1}$ to $C_i$. In particular the following bounds hold when $S$ has dimension $a\ge15$.

1. If the individual orbit grades are thin on $S$, the joint grades are thin and the moving count is at most the sum for the individual points.
2. One may instead bound a step by $\log[C_{i-1}:C_i]/(a\log q)$ whenever $\log_p[C_{i-1}:C_i]<\binom a2$. A bound already obtained for the same interval persists on a supported subgroup of the earlier scalar, with the action restricted accordingly.
3. Passing from the joint point to any of its equivariant images preserves thinness and cannot increase the count on $S$. This includes forgetting some coordinates.

**Proof.**

Let $A=(\bigcap_j G_{y_j})\cap\pi^{-1}S$. It maps onto $S$ and normalizes every $C_i$. Both the joint series and the concatenated series have actions through $S$ on their relative grades by [grade_action](#8_chart/5_orbits::lem::grade_action). Apply [refinement](#8_chart/5_orbits::lem::refinement) to obtain equality of the total simple multiplicities. When all constituents are static or signed moving simples, [thin_split](3_thin.md#8_chart/3_thin::lem::thin_split) gives thinness on each grade.

1. **Individual points.**
   We have $C_i=C_{i-1}\cap P_{y_i}$. By [inheritance](#8_chart/5_orbits::lem::inheritance), the grades for this step inherit thinness and each moving multiplicity is bounded by the corresponding one from $P$ to $P_{y_i}$. Sum these bounds and use the equality of totals.

2. **An individual index.**
   The index $[C_{i-1}:C_i]$ is the length of the orbit of $y_i$ under $C_{i-1}$. Under the prime-dimension bound, [grade_action](#8_chart/5_orbits::lem::grade_action) applies directly to this interval. To keep an earlier bound under restriction use part 1 of [inheritance](#8_chart/5_orbits::lem::inheritance). For a change of support on the same interval we may instead apply part 3 of that lemma if the common support has at least four axes.

3. **Equivariant images.**
   The stabilizer in $P$ of the new point contains $C_b$. This enlarges the lower endpoint with the same acting group $A$, so the quotient assertion of [inheritance](#8_chart/5_orbits::lem::inheritance) gives the claim. $\blacksquare$

---

<a id="8_chart/5_orbits::lem::ordered"></a>`lem::ordered` << [def::grades](#8_chart/5_orbits::def::grades), [8_chart/1_frames::def::cover](1_frames.md#8_chart/1_frames::def::cover)

**Lemma (Ordering a short invariant list).**
If $G_y$ covers $S=\operatorname{SL}_a(q)$, $a\ge15$, and preserves a set of fewer than $q^{a-1}$ objects attached to $y$, its perfect terminal over $S$ fixes each object. Adding an ordering of the set to the point preserves coverage and adds no moving multiplicity when the old grades are thin there.

**Proof.**

Put $D=G_y[S]$. It fixes all the objects by [small_permutation](1_frames.md#8_chart/1_frames::lem::small_permutation). The kernel $C$ on the ordered objects inside $P_y$ contains $[D,P_y]$, since the latter commutators act trivially on the set. Thus the grades of $(P_y,C)$ are static for $D$. Concatenate with the old orbit and apply [refinement](#8_chart/5_orbits::lem::refinement). $\blacksquare$

---

<a id="8_chart/5_orbits::def::prefix"></a>`def::prefix` << [def::grades](#8_chart/5_orbits::def::grades)

**Definition (A sequence of affine actions).**
Let $\pi:A\to S$ be a surjection of finite groups to a scalar $S$ of dimension $a\ge15$, and let $A$ act at a point $y$. An affine prefix for $y$ consists of a chain

$$
 A=A_0\ge A_1\ge\cdots\ge A_t=A_y
$$

and affine actions of $A_i$ on elementary $S$-modules $V_i$, with linear part the indicated scalar and with stabilizer of zero exactly $A_{i+1}$. A thin prefix has thin modules $V_i$. Its moving count is the sum of theirs, including any part of the module on which the affine action never attains the corresponding translations. No coverage by the later $A_i$ is assumed.

---

<a id="8_chart/5_orbits::lem::actual"></a>`lem::actual` << [def::prefix](#8_chart/5_orbits::def::prefix), [def::grades](#8_chart/5_orbits::def::grades)

**Lemma (Prefix from an old orbit).**
Let $G$ be a $p$-cover and assume $G_y$ covers $S$. Take $A=G\cap\pi^{-1}S$ with the entire kernel $P$. Then $A$ has an affine prefix on the actual orbit grades of $y$. In this prefix $A_i=P_i A_y$ is the stabilizer of the block $P_i y$ and the kernel translations attain the full grade.

**Proof.**

We have $A=P A_y$ by coverage. The partitions into $P_i$-orbits are invariant since $P_i$ is normal in $G$. Within $P_i y$, the $P_{i+1}$-blocks form a set with regular translation action by

$$
 V_i=P_i/\bigl(P_{i+1}(P_i\cap P_y)\bigr).
$$

Indeed $P_i$ acts transitively on these blocks, its stabilizer of the block of $y$ is the displayed denominator, and that subgroup is normal by [grade_action](#8_chart/5_orbits::lem::grade_action). Take the block of $y$ as zero. Then $A_y$ acts by the scalar action on the grade, and $P_i$ supplies the translations. Every element preserving the block $P_i y$ differs from an element of $P_i$ by a right factor in $A_y$, so this describes the entire prefix stabilizer. The next stabilizer is exactly the zero stabilizer. $\blacksquare$

---

<a id="8_chart/5_orbits::lem::virtual"></a>`lem::virtual` << [def::prefix](#8_chart/5_orbits::def::prefix), [def::grades](#8_chart/5_orbits::def::grades)

**Lemma (Prefix from actual representatives on pairs).**
Let $G$ be the old $p$-cover with kernel $P$, and $Y$ a retained subset of one of its sets. Suppose a finite group $A$ acts on $Y$ with scalar projection onto $S$. Fix $y\in Y$ with $G_y$ covering $S$.

Suppose for every $g\in A$ and $z\in Y$ an element of $G$ with the same scalar as $g$ realizes both images $gy,gz$, including the case $z=y$. Then $A$ has an affine prefix at $y$ on the old orbit grades.

Independently, if on every ordered pair in $Y$ the action of each scalar-identity element is realized by some element of $P$, the permutation image of $\ker(\pi|_A)$ on $Y$ is a $p$-group. This last assertion needs no point coverage. If the kernel left after fixing all points embeds in a product of $p$-groups, the scalar kernel itself is a $p$-group.

**Proof.**

Let $A_i$ consist of the elements sending $y$ into $P_i y$. The pair condition and normality of $P_i$ show that any such element sends $Y\cap P_i y$ into itself. It is a permutation there by finiteness, so $A_i$ is a subgroup. By the old point coverage $A_0=A$. At the last step $A_t=A_y$.

Write $\xi(z)$ for the old block label in $V_i$ on $P_i y$ as in [actual](#8_chart/5_orbits::lem::actual). For $g\in A_i$ choose $u\in P_i$ sending $y$ to $gy$ and $h\in G_y$ with the scalar of $g$.
A representative for the pair $(y,z)$ with $z\in Y\cap P_i y$ is $u h v$ with $v\in P_y$. On the old grade the factor $v$ acts trivially. Therefore

$$
 \xi(gz)=\xi(gy)+\pi(g)\xi(z).
$$

The formula defines an affine action on all of $V_i$, because the linear parts multiply and substitution of $z=g'y$ for $g'\in A_i$ gives the translation law. Its zero stabilizer is $A_{i+1}$. The representatives for distinct pairs need not agree on any other point.

For the second assertion apply the same construction to any subgroup of the scalar kernel, at each point of $Y$, taking $h=1$. The point index is a power of $p$ since every prefix step is the image of a translation homomorphism into an elementary group. Stabilize the points successively to obtain a $p$-power permutation order. The last statement follows by the kernel and image orders. $\blacksquare$

---

<a id="8_chart/5_orbits::lem::affine_prefix"></a>`lem::affine_prefix` << [def::prefix](#8_chart/5_orbits::def::prefix), [8_chart/1_frames::def::frame](1_frames.md#8_chart/1_frames::def::frame)

**Lemma (Marking inside a prescribed subgroup).**
Take a thin affine prefix of moving count $u$ at $y$ over $S$ of dimension $a\ge15$. Fix any $B\le A$ covering $S$ and write $K=\ker(\pi|_A)$. The first two conclusions have independent hypotheses.

1. If $a-u\ge15$, there is a full paired frame of rank at most $u$ within this support such that $B_y$ covers its complementary scalar.
2. If $K$ is a $p$-group, the actual orbit grades for $B$ are thin on any supported scalar of dimension at least $15$ already covered by $B_y$. Their moving multiplicities there are at most those of the prefix. A step with zero translation image of $K\cap B\cap A_i$ contributes nothing to this bound. This conclusion does not require $a-u\ge15$.
3. When both hypotheses hold, the frame $X$ in part 1 can be chosen with

   $$
            \operatorname{rank} X + m_{B,S_X}(y)\le u.
   $$

   Here $S_X$ acts on the remaining axes of the initial support.

**Proof.**

1. **Obtaining a covered support.**
   Start with $B_0=B$ and the empty frame. Let $S_i$ be the scalar on the current complement and take $B_i=B\cap A_i\cap\pi^{-1}S_i$. Inductively $B_i$ maps onto $S_i$. Its kernel $H_i=K\cap B\cap A_i$ acts by translations on $V_i$, with image $U_i$. This is a prime submodule for the current scalar by conjugation. On $V_i/U_i$ the action is affine through that scalar. The quotient is thin by [thin](3_thin.md#8_chart/3_thin::def::thin) and semisimplicity. By [thin_split](3_thin.md#8_chart/3_thin::lem::thin_split) and [cocycle](3_thin.md#8_chart/3_thin::def::cocycle) there is a fixed origin.

   Write the desired block, the image of zero in the old coordinates, as a displacement from that origin. In each moving simple this gives a single vector or covector. Mark these signed entries and use [completion](1_frames.md#8_chart/1_frames::lem::completion) within the current complement. If $u_i$ is the moving count of $V_i$ and $z_i$ that of $U_i$ on $S_i$, the paired rank increases by at most $u_i-z_i$.

   The complementary scalar fixes the desired block modulo $U_i$. For any element of this scalar, lift it into $B_i$. Its displacement of zero lies in $U_i$, so a member of the actual kernel of $B_i$ cancels that displacement. Thus the supported part of $B_i\cap A_{i+1}$ still covers. Iteration ends in $B_y$, with the asserted total charge.

2. **Counting on a given support.**
   Fix a supported scalar $S'$ of dimension at least $15$ already covered by $B_y$. Put $H_i=K\cap B\cap A_i$. Translation gives injections

   $$
    H_i/H_{i+1}\hookrightarrow V_i,\qquad hH_{i+1}\longmapsto h\cdot 0 .
   $$

   Indeed an element of $H_i$ has trivial linear part and fixes zero precisely when it belongs to $H_{i+1}$. The maps are equivariant for $B_y\cap\pi^{-1}S'$ with action through $S'$, since $B_y$ fixes all the zero labels.

   Compare the series $H_i$ with the orbit series in the cover $B\to S$ by [refinement](#8_chart/5_orbits::lem::refinement). Both go from $K\cap B$ to $K\cap B_y$. The action of the same group on the intrinsic orbit grades factors through $S'$ by [grade_action](#8_chart/5_orbits::lem::grade_action). Restricting each moving simple to $S'$ retains one moving copy of that sign by [thin](3_thin.md#8_chart/3_thin::def::thin). This proves the bounds, omitting all steps with zero translation image.

3. **The joint bound.** Use $S'=S_X$ from part 1. The images of the injections in part 2 are precisely $U_i$, since restricting the scalar at the successive stages never removed an element of $H_i$. Each image still has moving count $z_i$ on $S_X$. Thus the actual moving count is $\sum_i z_i$, whereas the paired rank is at most $\sum_i(u_i-z_i)$. $\blacksquare$

---

<a id="8_chart/5_orbits::lem::point_mark"></a>`lem::point_mark` << [def::grades](#8_chart/5_orbits::def::grades), [8_chart/1_frames::def::frame](1_frames.md#8_chart/1_frames::def::frame)

**Lemma (Point marks for actual subgroups).**
Suppose $G_y$ covers $S$ and the orbit grades there are thin of count $u$ with the dimension of $S$ in field axes at least $u+15$. Given any subgroup $B\le G$ covering $S$, its point stabilizer covers the complement of a further full frame of rank at most $u$ in that support. The resulting grades obey [inheritance](#8_chart/5_orbits::lem::inheritance). The same statement applies after projecting earlier signed marks onto a new supported space and completing them, provided the resulting scalar is covered by $G_y$ and its grades are thin there. Test the dimension condition with the count on this remaining support after completion.

**Proof.**

First take the full scalar preimage in $G$ over $S$, retaining all of $P$. Use [actual](#8_chart/5_orbits::lem::actual) and [affine_prefix](#8_chart/5_orbits::lem::affine_prefix) on $B\cap\pi^{-1}S$. Any needed projection of earlier columns is the one of [completion](1_frames.md#8_chart/1_frames::lem::completion). If the two projected dimensions are $r,s$ and the pairing has rank $c$, a minimal completion costs $r+s-c\le r+s$ paired axes. This charge precedes the further allowance $u$. The completed frame ensures that the later scalar fixes the original columns. $\blacksquare$

---

<a id="8_chart/5_orbits::lem::strict_drop"></a>`lem::strict_drop` << [def::prefix](#8_chart/5_orbits::def::prefix), [def::grades](#8_chart/5_orbits::def::grades), [8_chart/1_frames::def::cover](1_frames.md#8_chart/1_frames::def::cover)

**Lemma (One minimal subgroup and all point counts).**
Suppose $\pi:G\to S$ is a finite $p$-cover of a supported scalar of dimension at least $15$. Consider any family of points $y$ each with $G_y$ covering $S$ and thin orbit grades there. Fix $B\le G$ covering $S$ and choose **one** inclusion-minimal subgroup $M\le B$ mapping onto $S$. For every such $y$ with moving count $u$ the following conclusions hold.

1. If $u=0$, $M$ fixes $y$. In this case any perfect subgroup of $G$ fixes $y$.
2. If $u>0$, in the orbit prefix of [actual](#8_chart/5_orbits::lem::actual) the kernel $P_M=M\cap P$ has zero translation image at the first moving step. On any supported scalar of dimension at least $15$ already covered by $M_y$, the orbit grades of $M$ are thin of count at most $u-1$. If the dimension of $S$ in axes is at least $u+15$, such a point support is obtained by at most $u$ additional paired axes.

When working inside a larger initial group, one may take $G$ here to be its full preimage of the chosen scalar. The subgroup $B$ and the minimal choice are then made inside that preimage.

**Proof.**

1. **Static steps.**
   The group $M$ is perfect since its derived group still maps onto the perfect group $S$. In the actual prefix at $y$ all steps before the first moving one are static. A perfect subgroup stabilizing the current block has a homomorphism to the translation space of that static step, hence fixes the next block. If every step is static, iteration proves that each perfect subgroup of $G$ fixes $y$. This includes $M$.

2. **The first moving step.**
   If a moving step occurs, $M$ lies in the stabilizer of the prefix just before the first such step.

   On this grade $V_i$, write the affine action as $v\mapsto\pi(g)v+c(g)$. Adding one coordinate gives an $M$-module with action

   $$
      (v,t)\longmapsto(\pi(g)v+t c(g),t).
   $$

   Its simple factors are those of the grade and a static line. By [minimal_kernel](3_thin.md#8_chart/3_thin::lem::minimal_kernel) the subgroup $P_M$ acts trivially. In particular it translates zero by zero. This does not require $M$ itself to fix zero here.

   Apply part 2 of [affine_prefix](#8_chart/5_orbits::lem::affine_prefix) with subgroup $M$ in the actual prefix of $G$. At the first moving step $M$ still stabilizes the previous block, so the kernel subgroup tested there is all of $P_M$. Its zero translation image removes that step. The omitted step contained at least one moving copy, giving the bound $u-1$ on every indicated support.

   With the dimension margin of $u+15$, part 1 of [affine_prefix](#8_chart/5_orbits::lem::affine_prefix) gives such a support. Throughout the proof $M$ was chosen before $y$, so the same $M$ works for the whole family. $\blacksquare$
