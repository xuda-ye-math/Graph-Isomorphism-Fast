---
namespace: 2_alternating/7_rounds
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../1_basics/6_primitive.md
  - ../1_basics/9_triples.md
  - 1_ports.md
  - 2_encodings.md
  - 3_axes.md
  - 5_tests.md
  - 6_packing.md
---

# Executing the rounds and restoring the full action

The synchronized tests of [HJ](../references.md#references::ref::HJ) must be maintained by comparisons shorter than the current question. We keep two tables of exact answers. The first compares one test at a time, to compute the next slices. The second compares whole ordered packs, to decide uniformity.

If an axis ceases to be uniform, the second table supplies a nonconstant coloring on that alphabet. If all tests finish with uniformity intact, the first table supplies genuine automorphisms. Their independent diagonal motions let us restrict to one continuation and still recover every solution.

---

<a id="2_alternating/7_rounds::def::prefix"></a>`def::prefix` << [2_alternating/1_ports::def::instance](1_ports.md#2_alternating/1_ports::def::instance), [2_alternating/5_tests::def::pack](5_tests.md#2_alternating/5_tests::def::pack)

**Definition (Prefix request).**
At a question with large factor degree $q$, a **prefix request** is a directed outer question on the same active $X$ with cap no greater than the old cap, using a subgroup of the parent and a subset of at most $q^{-1/2}|\Omega|$ original addresses. The old presentation is augmented by current chart data and prescribed placements and histories. The new question compares the old values on that subset.
Here the prefix is a stage of the history. Its new addresses may lie anywhere in the old list. A prefix request finishes before its answer is used in another comparison.

---

<a id="2_alternating/7_rounds::lem::round"></a>`lem::round` << [def::prefix](#2_alternating/7_rounds::def::prefix), [2_alternating/5_tests::def::visible](5_tests.md#2_alternating/5_tests::def::visible), [2_alternating/1_ports::def::literal](1_ports.md#2_alternating/1_ports::def::literal)

**Lemma (Maintaining the comparisons).**
With an absolute polynomial in $N$ many prefix requests one can either find a nonuniform axis and obtain the exact ordered pack colors on all axes, or reach a round with all axes uniform and every next slice empty. In the second case one obtains all the groups $J_D$ of [positions](5_tests.md#2_alternating/5_tests::lem::positions). All additional work is polynomial in $N$ and the current presentation length.
Each prefix adds at most an absolute polynomial in $N$ to the presentation and uses the old active set.

**Proof.**

1. **The ordered comparisons.**
   For lengths $1$ and $m$ store the directed comparison of every pair of placements, on either side or across sides. At the start these are just ordered point prescriptions on actual chart letters. Compute each coset or emptiness by successive point sifts and pointwise stabilizers using [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations).
   The chart letters are forced by the active set by [chart](3_axes.md#2_alternating/3_axes::lem::chart).

   At any later round the stored comparisons are to be exactly those of [pack](5_tests.md#2_alternating/5_tests::def::pack). Their nonemptiness gives equivalence classes on the placements of length $m$. Give the classes distinct common names across the two sides. If any axis is nonuniform, return these colors. A solution of the original question carries all of them by [invariance](5_tests.md#2_alternating/5_tests::lem::invariance).

2. **Single-test groups.**
   Otherwise every axis is uniform. From one ordering of a test $D$, take the union of its length-one comparison cosets to all orderings of that same test obtained by an even permutation. These cosets are on the same side. Their union is exactly $H_D$ by definition. One gets generators by taking the stabilizer of the original ordering and the successful representatives. Pointwise stabilization gives $K_D$.
   Use [positions](5_tests.md#2_alternating/5_tests::lem::positions) to find each next slice and to compute $J_D$ if all slices are empty. No information about $H_D$ was inferred from a group constrained at other tests.

3. **One child for an update.**
   Suppose some slice is nonempty. For each stored nonempty comparison, all its maps carry the next domains individually by [invariance](5_tests.md#2_alternating/5_tests::lem::invariance). Thus their union on the source is invariant under the source group of this comparison and is transported by its representative. Its size satisfies [slices](6_packing.md#2_alternating/6_packing::cor::slices), also for length one.
   Explicitly, let $aU$ be the stored comparison for packs with source tests $D_1,\ldots,D_s$ and target tests $D'_1,\ldots,D'_s$. Let $c,c'$ denote the pending colors. Replace that comparison with

   $$
       \{g\in aU:\ c(\omega)=c'(g\omega)
                  \text{ for all }\omega\in\bigcup_{j=1}^s V(D_j)\}.
   $$

   This is one prefix request unless the union is empty. Even for overlapping slices, a single comparison suffices, since every $g\in aU$ already carries each $V(D_j)$ to $V(D'_j)$ and the value at a shared address is the same. A previously empty comparison stays empty.
   Use the slices fixed at the start of the round for **all** updates before beginning the next round.

   To present a stored comparison use the parent data, the ordered point prescriptions as named colors, and records of the inspected domains and values from the tests in the placement. For example, on one copy of the address list add one color per test position specifying absence, or the round and value. These use [address](2_encodings.md#2_alternating/2_encodings::lem::address).
   This presentation imposes precisely the previous comparison. The prefix return supplies its new actual group and representative. Only the prescribed histories and values need to be retained for the next update, since the child was exact on those data. No internal restrictions used by the child are added.

4. **Count.**
   There are at most $2|I|q^{\kappa m}$ placements of length $m$ and at most that many of length one, where $I$ is the set of axes. Here $|I|\le\log(|X|!)$ and the lengths satisfy [sizes](1_ports.md#2_alternating/1_ports::lem::sizes). The number of updates is at most the number of tests times $|\Omega|$, summing over the two copies, since each update inspects a new address somewhere.
   Each update uses at most one prefix per ordered comparison. The new records use only old addresses with round numbers, values and test positions. They have the claimed bound after replacing equal fixed values by the same integer. The algorithms can compress the returned generators on the active $X$ and keep their forced actions on all auxiliary points. $\blacksquare$

---

<a id="2_alternating/7_rounds::lem::agreement"></a>`lem::agreement` << [2_alternating/3_axes::def::axes](3_axes.md#2_alternating/3_axes::def::axes), [2_alternating/5_tests::def::visible](5_tests.md#2_alternating/5_tests::def::visible)

**Lemma (Independent diagonal actions).**
At termination with every axis uniform and every slice empty, let $F_i$ be generated by $J_D$ for the tests on axis $i$, and $F=\langle F_i:i\in I\rangle$. On each side these are groups of true automorphisms. The alphabet action

$$
                          M=\lambda(F\cap\ker\pi)
$$

is a subdirect product of the alternating groups. It can be presented as a product of independent diagonal alternating groups using a partition of the axes into parts and actual identifications of the alphabets in each part. All true maps transport the partition and identifications between the two sides. The groups, identifications and physical lifts are computable in polynomial time in the supplied presentation and all tests.

**Proof.**

1. **On one alphabet.**
   These groups preserve the entire pending query by [positions](5_tests.md#2_alternating/5_tests::lem::positions), and $F_i$ preserves its axis. Write $F_i^+$ for the subgroup acting evenly on $A_i$. The sign on an individual test alone would not imply this condition. For a $3$-cycle $\tau$ on a test $D$, take $g\in J_D$ inducing $\tau^{-1}$ there. Then $g^2$ acts evenly on $A_i$ and induces $\tau^{-2}=\tau$ on $D$.
   Such cycles generate $\operatorname{Alt}(D)$, so $F_i^+$ realizes every even permutation of each test.
   As $\kappa\ge12$, [closure](../1_basics/6_primitive.md#1_basics/6_primitive::lem::closure) gives the full alternating group on $A_i$ as the image of $F_i^+$.

   The image of $F_i^+\cap\ker\pi$ on that alphabet is normal in the simple image. If trivial, the latter would be a section of $C$, impossible by [chart](3_axes.md#2_alternating/3_axes::lem::chart). This proves subdirectness.

2. **Identifications.**
   Use [projection](../1_basics/9_triples.md#1_basics/9_triples::lem::projection) for the diagonal partition. Two coordinates in a common part are identified by an isomorphism of their alternating groups, hence by a unique bijection of their alphabets as in [chart](3_axes.md#2_alternating/3_axes::lem::chart).
   On the product of these alphabets the graph of that bijection is an orbit of size $q$ and the complement is a single orbit of size $q(q-1)$ by two-transitivity. Coordinates in different parts have a transitive product action. Thus the actual pair orbits of $M$ recover the partition and each bijection, with no arbitrary choice within a pair. They agree on triples of identified alphabets by the diagonal description.

3. **Transport.**
   Every true map carries $J_D$ to the group at its image test by [invariance](5_tests.md#2_alternating/5_tests::lem::invariance) and the definition by pointwise fixation. It also conjugates the parent kernel of $\pi$ to itself after alignment. It therefore transports $M$ and all its pair orbits. Compute the kernel on $F$, the image, orbit lists and any needed lifts by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations).
   $\blacksquare$

---

<a id="2_alternating/7_rounds::lem::normalize"></a>`lem::normalize` << [2_alternating/1_ports::def::exits](1_ports.md#2_alternating/1_ports::def::exits), [2_alternating/3_axes::def::axes](3_axes.md#2_alternating/3_axes::def::axes), [2_alternating/5_tests::def::visible](5_tests.md#2_alternating/5_tests::def::visible)

**Lemma (One continuation after agreement).**
In the second outcome of [round](#2_alternating/7_rounds::lem::round) a directed comparison reduces to one oriented table comparison and at most one continuation on a proper literal subgroup with the same active set and query. The complete directed answer to that continuation suffices to recover the original directed answer, including the kernel invisible on the alphabets.

**Proof.**

1. **The normalized group.**
   In each part of [agreement](#2_alternating/7_rounds::lem::agreement), choose charts $z_i:\{1,\ldots,q\}\to A_i$ compatible with all identifications. Choose separately on the two sides. Let $\sigma_i$ be the sign of $z_i$ in the initial chart. The normalized maps must transport the parts and all identifications, and in the chosen charts preserve each number, except that $1,2$ form one unordered pair.
   These are literal conditions on the axis and alphabet points, using the part equivalence, the correspondence graphs and unary colors.

   On the oriented axes put

   $$
       (i,\epsilon)\sim (j,\epsilon')
       \quad\Longleftrightarrow\quad
       i,j\text{ lie in one part and }\epsilon\sigma_i=\epsilon'\sigma_j .
   $$

   A map in $C$ of signs $e_i$ transports this equivalence precisely when it transports the parts and the products $\sigma'_{g i}e_i\sigma_i$ are constant on each source part, where $\sigma'$ uses the target charts. In fact a pair of axes lies in one part just when some two orientations are equivalent. Transporting the matching signs on such pairs then gives the stated products.

2. **Constructing all lifts.**
   Use [oriented](3_axes.md#2_alternating/3_axes::lem::oriented) on this equivalence. Over each allowed image in $C$ the unique normalized tuple on the alphabets acts by the identity or $(1\,2)$ according to the common adjusted sign in the part. These tuples lift by [chart](3_axes.md#2_alternating/3_axes::lem::chart). For the representative use the source and target charts. For every source generator use the source charts at both ends, giving adjusted sign $\sigma_{g i}e_i\sigma_i$. Include generators of the full kernel of $\lambda$.
   This is the whole literal group and coset of normalized maps by uniqueness of those alphabet tuples. The group is proper since a nonidentity even motion on one alphabet violates the number names. In case of success continue once on the normalized coset with the entire original query.

3. **Restoration.**
   A true map $g$ transports the identifications. On each source part $P$ it thus has one common alphabet permutation $b_P$ in the chosen charts. Let $d_P$ be the identity or $(1\,2)$ of the same sign. The correction $b_P^{-1}d_P$ is even. By [agreement](#2_alternating/7_rounds::lem::agreement) all the corrections together are an element of $M$. Lift it to $\ell\in F\cap\ker\pi$. This is a true source automorphism and $g\ell$ acts on each part by $b_P(b_P^{-1}d_P)=d_P$, as required.
   Conversely right multiplication of any true normalized map by any such source automorphism gives a true map.

   Writing $\mathcal T$ for the original solutions and $\mathcal T_0$ for the true normalized solutions, we have

   $$
                     \mathcal T=\mathcal T_0 (F\cap\ker\pi).
   $$

   Thus an empty normalized comparison proves failure, including when the necessary oriented test fails. If $\mathcal T_0=aU_0$, keep $a$ and generate the full source group from $U_0$ and $F\cap\ker\pi$ by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). This uses just one continuation, even when the number of omitted diagonal motions is large. All costs outside the comparisons are polynomial. $\blacksquare$
