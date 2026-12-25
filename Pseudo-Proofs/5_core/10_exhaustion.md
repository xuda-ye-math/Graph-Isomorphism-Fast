---
namespace: 5_core/10_exhaustion
imports:
  - ../1_basics/2_groups.md
  - ../1_basics/9_triples.md
  - 2_retained.md
  - 3_auxiliary.md
  - 5_charts.md
  - 6_series.md
  - 7_progress.md
  - 8_above.md
  - 9_links.md
---

# Exhausting the chart possibilities at one layer

We develop the star alternatives of [HJ](../references.md#references::ref::HJ) in a form that also applies to temporary comparisons. A star comparison must first return its complete answer in the original axis stabilizer. In particular it may have promoted the chart into a larger quotient during the computation. To read the result we require identity on the **old** parent, leaving the promoted chart free.

We ask successively whether the resulting star stabilizer realizes the full inner group, whether it still does so inside the given simple layer, and whether this requires a matching action on a different axis. Losing the projection inside the layer can produce another faithful action of the same simple group. In the remaining case we obtain independent inner corrections preserving the entire source.

---

<a id="5_core/10_exhaustion::def::task"></a>`def::task` << [5_core/9_links::def::tables](9_links.md#5_core/9_links::def::tables)

**Definition (A comparison at layer $t$).**
Let the original ordinary call have group $E$, kernel $K$, parent $H$, first nonlow layer $i$ and original query on $Y$. A comparison at $t\ge i$ uses the **same** $E,K,H$ and a retained $E$-set $V$ with two strings. It is necessary in the following sense. Every solution of the original comparison must match these strings on $V$.

For each $a\in I_t$ there is a star $D_a\subseteq V$, with $g D_a=D_{ga}$ for all $g\in E$. The action of $T_a$ on $V\setminus D_a$ is low. We have the full cosets, on both sides and between them, of all maps in $E$ making a prescribed axis move $a\to b$ and matching the strings on the corresponding stars. For the ordinary case take $t=i$, $V=Y$ and use [promotion](7_progress.md#5_core/7_progress::lem::promotion). Later comparisons will verify these hypotheses separately.

Write $A_a$ for the homogeneous stabilizer of the star string inside the original $K_a$. This is obtained from the completed answer for the move $a\to a$ by taking its kernel over $H$. In particular a promoted chart value is allowed to vary here.

---

<a id="5_core/10_exhaustion::def::second"></a>`def::second` << [def::task](#5_core/10_exhaustion::def::task)

**Definition (Second actions presented by occurrences).**
On a nonempty selection of axes $j\in I_t$ there are faithful actions of $S_j$ on retained sets $Z_j$ on the two sides. Elements of $Z_j$ are values of occurrences, each occurrence specified by $j$ and a bounded tuple of names in $\Sigma_t$ with finitely many fixed roles. The lists include equality of values on occurrences at $j$. Every solution of the comparison on $V$ transports these occurrences and equalities and carries the indicated simple actions by $\theta_j$.

Initially we require only the stated properties for solutions. After comparing the bare selection, occurrences and equality predicates by [above](8_above.md#5_core/8_above::lem::above), a strict result permits the original call to restart. In the absence of such a return every element of $E$ acts between the occurrence lists and hence on the sets of values. It need not induce the indicated isomorphism of simple actions. In particular this step alone does not result in a second group homomorphism to the chart group.

---

<a id="5_core/10_exhaustion::lem::kernel"></a>`lem::kernel` << [def::task](#5_core/10_exhaustion::def::task)

**Lemma (When the inner action factors through $\Sigma_t$).**
Suppose $\theta_a(A_a)$ contains $S_a$ and $\theta_a(A_a\cap L_t)=1$. Suppose that the axes of this type form a nonempty family already aligned on the two sides. On this family the construction of [second](#5_core/10_exhaustion::def::second) is possible.

**Proof.**

1. **The invisible subgroup.** Put $Q=\ker(K\to\operatorname{Sym}(\Sigma_t))$. We have $L_t\le Q$ by [cut](6_series.md#5_core/6_series::lem::cut). The quotient $(Q\cap M_t)/L_t$ is low by [depth](6_series.md#5_core/6_series::lem::depth). Also $Q M_t/M_t$ is low. Otherwise there would be a normal step $U/N$ of a composition series above $M_t$ and inside $Q M_t$ with a high simple quotient by [sizes](5_charts.md#5_core/5_charts::lem::sizes).

   Both $U$ and $N$ contain $M_t$ and preserve each $M_t$-orbit on $X^3$, so have the same triple orbits. This contradicts [single](../1_basics/9_triples.md#1_basics/9_triples::cor::single) applied to $U\to U/N$. Thus $Q/L_t$ is low by extension closure.

2. **Pass to the attained action.** The group $\theta_a(A_a\cap Q)$ is normal in $\theta_a(A_a)$, has low image by step 1 and the hypothesis on $A_a\cap L_t$, and is therefore trivial. Indeed a normal subgroup of a group between $S_a$ and its automorphism group either contains $S_a$ or centralizes it, and this centralizer is trivial. The map on $A_a$ thus descends through the induced permutation action on $\Sigma_t$.

   Let $\overline A$ denote the induced group on $\Sigma_t$ and $\bar\theta_a$ the descended map. In this image put

   $$
           P=\bar\theta_a^{-1}(S_a),\qquad N=\ker\bar\theta_a,
                        \qquad P/N\simeq S_a .
   $$

   On $\Sigma_t^3$ take the $N$-orbits moved by $S_a$. There is at least one by [single](../1_basics/9_triples.md#1_basics/9_triples::cor::single) applied to $P\to S_a$, and their set carries a faithful action by simplicity. The occurrences are exactly the triples having such a label. All orbit, image and kernel computations use [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations).

3. **Transport.** An actual solution on $V$ conjugates the two star stabilizers into each other, since $K$ is normal and all stars are transported. It conjugates the maps to the chart actions via its own $\theta_a$, hence also the kernels and the actions used in step 2. It therefore gives the specified transport of these second actions. $\blacksquare$

---

<a id="5_core/10_exhaustion::def::diagram"></a>`def::diagram` << [def::task](#5_core/10_exhaustion::def::task)

**Definition (Pair projections).**
Suppose every $\theta_a(A_a\cap L_t)$ contains $S_a$. Write $\overline A_a$ for the image of $A_a\cap L_t$ in $L_t/B_t$. For $b\ne a$ include an arrow $a\to b$ with value $\varphi:S_a\to S_b$ if the projection of $\overline A_a$ on these two coordinates is the graph of an isomorphism $\varphi$. Include also its inverse in the other direction, recording each direction of origin, and the identity loop at every axis. This is the initial diagram. A solution on $V$ transports its endpoints and carries each value by

$$
                \varphi\longmapsto
                 \theta_b(g)\varphi\theta_a(g)^{-1}.
$$

The graph test uses the orders, kernels and images of the two coordinate projections and gives the map on generators by lifting. Thus it requires no search through all isomorphisms.

---

<a id="5_core/10_exhaustion::lem::square"></a>`lem::square` << [def::diagram](#5_core/10_exhaustion::def::diagram), [def::second](#5_core/10_exhaustion::def::second)

**Lemma (Completing the pair diagram).**
If the initial diagram has an arrow between distinct axes, one can obtain a necessary strict restriction of the original group, show that there is no solution, or construct second actions. The work uses retained group operations, compact and occupied comparisons, and above-layer tests.

**Proof.**

1. **Parallel paths.** If there are two arrows with the same endpoints, test equality of their values. An initial disagreement yields a closed walk of length two with nonidentity value. With no disagreement keep a single value per ordered pair. At each subsequent step form all two-step compositions, retaining old arrows by using the identity loops.

   Inverses are automatically present. If two proposed paths $a\to b$ have different values $f,g$, following the first and reversing the second gives a closed walk with value $g^{-1}f\ne1$. Its length is at most four in the diagram **before** this squaring. Use this preceding diagram. If no disagreement occurs, keep the extended diagram with unique values. A strict support increase adds an ordered pair, so there are at most $|I_t|^2$ such steps.

   The presence of a disagreement and the stopping round are preserved by every solution. If these tests disagree on the two sides the comparison has no solution. If support and values have stabilized without disagreement, the filled pairs give an equivalence with coherent isomorphisms by the composition rule. Compare its support by [above](8_above.md#5_core/8_above::lem::above), and then use [linked](9_links.md#5_core/9_links::lem::linked). This gives a strict restriction or failure. Even when every ordered pair was already present initially, compare the two-step values before declaring the diagram consistent.

2. **Short walks.** In the disagreement case take all closed walks of lengths one through four with nonidentity value at each base axis $j$, in the diagram specified in step 1. Their distinct values form a set $Z_j$ of automorphisms of $S_j$. At least one set is nonempty. A walk needs at most four axis names with a bounded number of direction labels at initial parallel arrows.

   At later steps the endpoints suffice since values at that step are unique. No expansion of a previously composed path is used as a new tuple. Compare occurrence membership, nonempty axes and equality of values at each base as bare predicates on $\Sigma_t$ by [above](8_above.md#5_core/8_above::lem::above). All tests are necessary since a genuine solution carries these values by conjugation by $\theta_j(g)$.

3. **Conjugation on values.** For each possible move between such axes compute the full set of maps in the common chart group $F$ conjugating their two sets of values to each other. To do this use a retained faithful permutation representation of $\operatorname{Aut}(S)$ from [supplement](5_charts.md#5_core/5_charts::lem::supplement), starting with a chart letter. Each value is an explicit permutation there, so its graph is a string on the square.

   Equality of two values after conjugation is exactly transport of their graphs under the diagonal action of $F$. Apply [ordinary](2_retained.md#5_core/2_retained::thm::ordinary) to get the pair tables with all automorphisms. Represent each conjugacy class encountered by one reference value, its stabilizer and the actual arrows to the listed values. Apply [occupied](3_auxiliary.md#5_core/3_auxiliary::lem::occupied) to the two lists of such labels with multiplicity one per distinct value. This returns the stated full sets of chart maps. No enumeration of a whole conjugacy class in $F$ is used.

   These sets have the table laws, and can be used with the unrestricted parent $H$. Compare the status that the homogeneous chart subgroup contains $S_j$ by [above](8_above.md#5_core/8_above::lem::above). If the status fails at any axis, use [deficient](9_links.md#5_core/9_links::lem::deficient) on the failing family. Otherwise each $Z_j$ carries the conjugation action of $S_j$.

   It is faithful because a nonidentity automorphism cannot centralize the whole inner group, and the inner group is simple. This gives [second](#5_core/10_exhaustion::def::second). All the tests in the proof give the original necessary restrictions, since actual solutions transport the full diagram at each step. $\blacksquare$

---

<a id="5_core/10_exhaustion::lem::pure"></a>`lem::pure` << [def::diagram](#5_core/10_exhaustion::def::diagram)

**Lemma (Correctors in the absence of links).**
If the only initial arrows are identity loops then one can compute a subgroup $P\le L_t$ preserving the entire source string on $V$ and mapping onto $L_t/B_t$. A set of generating lifts can be taken separately in the groups $T_a$.

**Proof.**

1. **Pure coordinate in the star.** Process the axes by decreasing $|S_a|$. Assume all strictly larger pure factors already have lifts preserving the source string on $V$. Write $U=\overline A_a$ and let $p_b$ denote the coordinate projections on $U$, so $p_a(U)=S_a$.

   For each $b\ne a$, the normal image $p_a(\ker p_b)$ is full. Indeed, for $|S_b|>|S_a|$ the previous lifts fix every axis and preserve the star string at $a$. Thus $U$ contains pure $S_b$ and one may clear that coordinate freely.

   For $|S_b|\le|S_a|$, if this image were trivial then $p_a$ would factor through $p_b$ on $U$. The resulting surjection $p_b(U)\to S_a$ would be an isomorphism with $p_b(U)=S_b$ by the orders. The pair projection would be the graph of the inverse, a forbidden arrow.

   The iterated commutator of the $\ker p_b$ for $b\ne a$ still projects onto $S_a$ by perfectness and lies in their intersection by normality. Thus $U$ contains pure $S_a$. With no other axes this is immediate.

2. **Off the star.** The group $A_a\cap T_a$ now maps onto $S_a$. Its kernel on $V\setminus D_a$ still maps onto $S_a$. Otherwise the normal image of this kernel is trivial, so $S_a$ would be a quotient of the off-star image, which is low by [task](#5_core/10_exhaustion::def::task). The kernel preserves the star string and acts identically elsewhere, completing the induction.

   Obtain $P$ by generating from these last kernels over all $a$. They are computed inside actual groups by taking permutation kernels and preimages under the generated coordinate maps. Their images generate the required product. $\blacksquare$

---

<a id="5_core/10_exhaustion::thm::alternatives"></a>`thm::alternatives` << [def::task](#5_core/10_exhaustion::def::task), [def::second](#5_core/10_exhaustion::def::second)

**Theorem (One layer of alternatives).**
From the completed star comparisons one obtains failure, a necessary strict restart of the original ordinary comparison, a nonempty family of second actions, or full source correctors $P$ as in [pure](#5_core/10_exhaustion::lem::pure). The procedures use a fixed polynomial number of retained tests and advanced calls. A restart is on the group of the ordinary caller even when $t>i$.

**Proof.**
Take the pair tables of the completed star comparisons and project to $(\pi,\theta_a)$, retaining the named axis move. They satisfy the table laws because successive restrictions on a star compose on that same transported star, and inverses transport in the opposite direction. The homogeneous image over parent identity at $a$ is exactly $\theta_a(A_a)$. Compare the status of containing $S_a$ by [above](8_above.md#5_core/8_above::lem::above). If there is a failure, use [deficient](9_links.md#5_core/9_links::lem::deficient) on that family.

Now $\theta_a(A_a\cap L_t)$ is a normal subgroup of $\theta_a(A_a)$ inside $S_a$, hence trivial or $S_a$. Align this status in the same way. If any is trivial use [kernel](#5_core/10_exhaustion::lem::kernel). Otherwise construct [diagram](#5_core/10_exhaustion::def::diagram) and apply [square](#5_core/10_exhaustion::lem::square) when there are nontrivial arrows.

The presence of such an arrow is itself invariant under solutions, so a discrepancy implies failure. With none use [pure](#5_core/10_exhaustion::lem::pure). Empty selections give the evident vacuous product. Every strict outcome used the entire allowed $E$ for a necessary condition. In particular no subgroup used only to compute a star stabilizer has been substituted for $E$. $\blacksquare$
