---
namespace: 2_alternating/8_neighborhoods
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - 1_ports.md
  - 2_encodings.md
  - 4_palette.md
---

# Propagating through small neighbor actions

We use two local graph comparisons from [HJ](../references.md#references::ref::HJ). To extend a map from a reached set $S$, first allow independent maps of the neighbor structures at its vertices. An equality test on occurrences then assembles one action on the enlarged set. A root makes this procedure start with the trivial group.

If a neighbor set is large, it may itself have a graph of low degree and few components. We perform the same construction inside its components, including removal of the temporary roots. The cap bound after this removal is essential to using the graph as a neighbor structure in the outer propagation.

---

<a id="2_alternating/8_neighborhoods::def::data"></a>`def::data` << [2_alternating/4_palette::def::local](4_palette.md#2_alternating/4_palette::def::local)

**Definition (Neighbor structures).**
Let $V$ consist of at most $q$ vertices on each side. For each $z$ there is a subset $Y_z\subseteq V\setminus\{z\}$ carrying a vertex-colored graph, possibly with just one color and no edges. The arcs $z\to y$ for $y\in Y_z$ give a strongly connected directed graph on $V$. The desired maps must transport the neighbor structures and a specified final table on $V$, possibly with additional pins up to a total alphabet of size $q$.
We use ordinary graph and color data or a selected table for this last test.

A rooted comparison fixes a source vertex and its target image. For an unrooted comparison on nonempty vertex sets choose one source vertex and try every possible image. Pins prescribed before that choice are always respected. In particular we may use neighbor structures defined by the final table and the previous pins.

---

<a id="2_alternating/8_neighborhoods::lem::propagation"></a>`lem::propagation` << [def::data](#2_alternating/8_neighborhoods::def::data), [2_alternating/4_palette::def::local](4_palette.md#2_alternating/4_palette::def::local)

**Lemma (Propagating a root).**
Suppose the full isomorphism cosets of the individual neighbor structures, including their two automorphism groups, are supplied for all pairs of centers over both sides. Suppose all those groups have cap at most $q/B$. Complete comparison of the data reduces to polynomially many fresh requests, with additional $q^{O(t+1)}$ work. For a prescribed root, the resulting homogeneous groups have cap at most $q/B$.
The same holds with $q/B$ replaced by a smaller bound for the supplied groups in the assertion on rooted output groups.

**Proof.**

1. **One reached set.**
   If the vertex sets have different sizes the cross is empty. For two empty sets, test the prescribed pins and final table directly. In the remaining directed comparisons let $S$ consist first of the root, with its unique correspondence. At a later step keep its actual literal presentation, the subgroup on $S$ and the permitted cross if present. The group has cap at most the given bound. To grow, compare on $S$ the vertex colors specifying the isomorphism types of the neighbor structures, obtained from their supplied cosets. This is a fresh request. Keep the colors.
   In a directed run an empty cross finishes that run.

2. **The extension before testing equality.**
   For every $z\in S$ attach one occurrence $(z,y)$ for each $y\in Y_z$, with its link to $z$, the vertex color and all edges of the prescribed graph on this one fiber. The second coordinate is still a private vertex. In each type choose a reference object and maps $d_z$ from it to the fibers. For every allowed generator and representative $g$ on $S$, lift to the fiber at $z$ by $d_{g z}d_z^{-1}$.
   This respects the center links and all local data. Over the identity on $S$ take the independent full groups on the fibers. Every allowed extension differs from a chosen lift by such independent maps. Thus the described generators give the full literal group, of the stated cap by [cap](2_encodings.md#2_alternating/2_encodings::lem::cap). The domain has size at most

   $$
                    |S|+\sum_{z\in S}|Y_z|\le |V|^2 .
   $$

3. **Equality and the actual vertices.**
   Test in a fresh request the binary equality of second coordinates and their equality with members of $S$. Both can be read as a single equivalence on the disjoint union of $S$ and the occurrences. The same argument as for [occurrences](2_encodings.md#2_alternating/2_encodings::lem::occurrences) gives an exact induced group and coset on

   $$
                       S'=S\cup\bigcup_{z\in S}Y_z.
   $$

   The direct presentation there is the old one on $S$, with this set distinguished, and the actual memberships, vertex colors and adjacency predicates on $(z,y)$ and $(z,y,y')$ for $z\in S$. Indeed a bijection preserving these data extends to occurrences by the indicated two coordinates, with a valid graph isomorphism on every fiber. Conversely the equality test makes each successful map into such a bijection.
   Every new predicate has arity at most three. Keep this direct presentation for the next step. The occurrence points have served only to compute the full group and cross on $S'$. They do not become centers in another expansion.

4. **Completion.**
   Strong connectivity ensures strict enlargement until all vertices have been reached. The vertex group inherits the cap at every step by [cap](2_encodings.md#2_alternating/2_encodings::lem::cap). Test any remaining neighbor data and the whole final table on the actual vertices, including earlier fixed pins with their prescribed images. This is a fresh request. The pins may now be reinserted as distinctly named points since the occurrence points are gone and the full original alphabet has at most $q$ points.
   All genuine maps with the root correspondence preserve every reached set with its induced data by induction. Thus the test gives exactly the proper fiber of the answer. There are at most $q$ steps per root trial and at most $q$ trials. For an unrooted problem combine the finished fibers by [union](2_encodings.md#2_alternating/2_encodings::lem::union), including independent self-comparisons.
   Compress all returned lists by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). The graph tables and all reached presentations have polynomial size in $q$, with at most $q^{O(t+1)}$ entries for the final test. $\blacksquare$

---

<a id="2_alternating/8_neighborhoods::lem::component"></a>`lem::component` << [2_alternating/4_palette::def::local](4_palette.md#2_alternating/4_palette::def::local), [2_alternating/1_ports::def::scale](1_ports.md#2_alternating/1_ports::def::scale)

**Lemma (Small components without roots).**
For vertex-colored graphs on at most $q$ points of maximum degree $\Delta\le q/(32B)$ and at most $q/B$ connected components, the unrooted isomorphism cosets and full groups can be found by polynomially many fresh requests and $q^{O(t+1)}$ additional work. The full groups have cap at most $q/B$.

**Proof.**

1. **One component.**
   For a connected component use its ordinary neighbor sets with arbitrary permutations and impose its actual graph and vertex colors as the final test. The input groups on the neighbors have cap at most $\Delta$, and all maps there are immediate. Use [propagation](#2_alternating/8_neighborhoods::lem::propagation), including every image of a temporary root, to compute all component maps.
   The point stabilizer on any component has cap at most $\Delta$ by the rooted assertion.

   Take $s=\lfloor q/(4B)\rfloor$. Then $s\ge5$, $s>\Delta$ and $s^2>q$ by [sizes](1_ports.md#2_alternating/1_ports::lem::sizes). The point stabilizer has index at most $q$. By [cap](2_encodings.md#2_alternating/2_encodings::lem::cap) the full component group has cap less than $s(1+\log_s q)<3s<q/B$.

2. **All components.**
   Compute a catalogue of component types by all pair comparisons. Counts per type decide if a cross exists. Pair equal types using their actual isomorphisms. Within one type the direct product of the component groups and swaps lifted via reference maps give all maps by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer), since any two lifts of a fixed component permutation differ by the product.
   Components of different types cannot be permuted. The cap is at most $q/B$ by the component bound and the bound on the number of components. The number of pairs, trials and operations besides the fresh requests satisfies the assertion. $\blacksquare$

---

<a id="2_alternating/8_neighborhoods::def::degrees"></a>`def::degrees` << [2_alternating/4_palette::def::regimes](4_palette.md#2_alternating/4_palette::def::regimes)

**Definition (Degree parameters).**
In either scalar case of [regimes](4_palette.md#2_alternating/4_palette::def::regimes) put $b=8B$ and $b'=4b^2$. For a symmetric relation in the last two entries of $(z,i,j)$ on distinct points of $V$, specified by a union of palette colors after the fixed prefix, a directed cell degree is the number of neighbors $j$ in a prescribed endpoint cell at $z$ for one $i$ in another prescribed cell. We allow the two cells to be the same.
This number is constant for $i$ in its cell and for all centers $z$, by extension counts.

---

<a id="2_alternating/8_neighborhoods::prop::anchor"></a>`prop::anchor` << [def::degrees](#2_alternating/8_neighborhoods::def::degrees), [2_alternating/4_palette::def::local](4_palette.md#2_alternating/4_palette::def::local)

**Proposition (Two graph exits).**
The full selected comparison with its current pins can be done with $q^{O(t+1)}$ additional work and polynomially many fresh requests in either of these circumstances.

1. Some nonempty off-diagonal color has valency at most $q/B$.
2. All nonempty off-diagonal colors have valency greater than $v/b$, and an indicated symmetric relation as above has a directed cell degree in $[b',v/b']$.

When the first circumstance fails the valency hypothesis in the second holds. Use the first admissible color or pair of cells in the common order on both sides.

**Proof.**

1. **Small sets.**
   For the chosen color take the out-neighbors at each vertex, with their full symmetric groups. The arcs are strongly connected by [components](4_palette.md#2_alternating/4_palette::lem::components), since either pair coloring is primitive. The groups have cap at most $q/B$. The final test is the actual selected table with its earlier pins.
   It forces all these neighbor relations by [pointed](4_palette.md#2_alternating/4_palette::lem::pointed). Thus [propagation](#2_alternating/8_neighborhoods::lem::propagation) suffices. If no such color exists, $q/B\ge v/b$ proves the last valency claim.

2. **A graph at each center.**
   For a chosen relation and pair of cells retain their union at every $z$. Include exactly the indicated edges between them, preserving the roles of the cells. These are simple colored graphs. The directed degree $d$ between the two cells is constant by [pointed](4_palette.md#2_alternating/4_palette::lem::pointed).
   For cells $C_1,C_2$, let $d'$ denote the reverse degree. Counting ordered edges in both directions gives

   $$
         |C_1|d=|C_2|d',\qquad d/b\le d'\le bd ,
   $$

   since each cell has size between $v/b$ and $v$. This also holds when the cells coincide. Thus the minimum degree is at least $b'/b$ and the maximum degree is at most

   $$
                             bv/b'=v/(4b)\le q/(32B).
   $$

   There are at most $q/B$ components by the minimum degree. Use [component](#2_alternating/8_neighborhoods::lem::component) to compute their full combined comparison and groups, over all pairs of centers.

   The arcs from $z$ to this union of endpoint cells form a nonempty union of off-diagonal pair colors, so they are strongly connected. Apply [propagation](#2_alternating/8_neighborhoods::lem::propagation) with the obtained neighbor structures. Their data are forced by the selected table and pins. Every count and role rule is carried by a true solution, so the final table comparison is exact. $\blacksquare$
