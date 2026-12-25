---
namespace: 7_coefficients/17_rows
imports:
  - ../1_basics/11_implicit.md
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../1_basics/4_classical.md
  - ../1_basics/6_primitive.md
  - ../1_basics/7_mixed.md
  - ../3_interfaces/6_contracts.md
  - ../5_core/2_retained.md
  - 15_marginal.md
  - 16_medium.md
---

# Compact rows with a prescribed medium label

Here we prove the addressed version of the medium coset calculation of [HJ](../references.md#references::ref::HJ). In this module a row is a position moved by the compact permutation coordinate. Its label is a coset in the medium group, potentially one of too many cosets to enumerate. We refine the labels through a chain of subgroups, keeping only prefixes occurring at actual rows.

Two tests at a refinement serve different purposes. First align the multiset at each tag to obtain a small explicit alphabet of occupied values. Then enforce the assignment of those values to the rows. For example, with two fixed tags and no changes of values the rows $(0,0),(1,1)$ and $(0,1),(1,0)$ have identical multisets at each tag. No single row permutation matches both tags. This is why the assignment test is essential.

---

<a id="7_coefficients/17_rows::def::assignment"></a>`def::assignment` << [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts), [1_basics/11_implicit::def::refinement](../1_basics/11_implicit.md#1_basics/11_implicit::def::refinement)

**Definition (One implicit label per row).**
Use $G\le C\times L$ with $C$ compact on retained rows and $L$ medium with a given faithful retained domain. The row action may factor through an image of the first projection. For each type $i$ take a subgroup $U_i\le L$. A row carries a type $i$ and one left coset $aU_i$ in $L$. A move $(c,\ell)$ sends the row by $c$ and the assigned coset to $\ell a U_i$ with the same type.

For a fixed type use the chain of [refinement](../1_basics/11_implicit.md#1_basics/11_implicit::def::refinement) from $L$ down to $U_i$. A row labeled $aU_i$ has prefix $aW$ at chain group $W$ and child $aW'$ when $W'$ is the next group. Write $W$ for the current chain group and $\beta=a_\beta W$ for an occupied prefix, meaning one assigned to some row. At a step the previous assignments are aligned and the target pulled back.
Thus an actual subgroup $G_1$ of the original group preserves all these assignments. Its label projection $L_0$ permutes the explicit occupied prefixes. The child above each row is still given by the original coset at that row, projected to the next chain group. Representatives of elements of a chain group are stored by the original permutations.

---

<a id="7_coefficients/17_rows::lem::refine"></a>`lem::refine` << [def::assignment](#7_coefficients/17_rows::def::assignment), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Lemma (One level using transported symbols).**
Suppose each child at a prefix is identified by one symbol at each of a retained set of tags there. Symbols and tags are transported by a retained medium permutation cover $\psi:D_0\to L_0$. Their action is compatible with the child transitions for every lift. It preserves the distinction between ordinary tags and subset tags. Suppose the following operations are available at the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes).

- Tags move by an explicit action. For an occupied child we can compute the tagged symbols including the subset encodings. We can test equality at a given tag and compute the image of one value under a supplied move. For ordinary symbols at two prescribed tags we can compare the multisets of values taken by their respective rows, including multiplicities, in the actual cover. Each such pair equation includes the tag motion.
- At a subset tag, each symbol has a uniquely specified encoding as a subset of a retained set. The encoding is injective and equivariant for the explicit transported action, including moves between tags.

Then full comparison of the assigned children under $G_1$ has the same cost.

**Proof.**

1. **Testing the marginals.** Compute the pair table of all ordinary marginals under $D_0$, including both homogeneous sides. A marginal is the multiset at its tag from the rows of that prefix. Equal symbols from different rows contribute their total multiplicity. The table is a positioned map table because a genuine action transports tags and values, and the maps imposed are complete.
   Enforce it by [diagonal](16_medium.md#7_coefficients/16_medium::lem::diagonal). These are necessary conditions under the projection to $D_0$ alone. They contain no condition on individual row images.

2. **Keeping the joint cover.** Use the actual joint cover

   $$
          \widetilde G_1=\{(g,d)\in G_1\times D_0:
                                     \pi_L(g)=\psi(d)\}.
   $$

   Compute this group by lifting the generators of $G_1$ and adjoining the full kernel of $\psi$. Its projection $\rho$ onto $D_0$ is surjective since $L_0=\pi_L(G_1)$. For a nonempty marginal answer $d_*M$ take $r$ over $d_*$. The full preimage is $r\rho^{-1}(M)$ and retains the entire row kernel. Move the target by $r^{-1}$, including the inverse move on its rows, and continue in $\rho^{-1}(M)$.
   The remaining projection onto $D_0$ now permutes the explicit pairs of ordinary tags and occupied values. Their count is bounded by the number of tags times the number of rows. Compute the image of each such pair by transporting the value of any row giving that pair and looking up the resulting tagged value. The move depends only on the tag and the value. If there are only subset tags, skip this marginal comparison and keep the original joint cover.

3. **Row incidences.** Use as columns the prefix markers, these tagged values and the tagged subset domains. Their joint action factors through the actual remaining medium projection. For a row with prefix $\beta$ use the following incidences.

   - Mark its prefix $\beta$.
   - For each ordinary tag there, mark the pair consisting of the tag and the row's value.
   - For each subset tag there, mark precisely the tagged members of the subset.

   All positions for other prefixes are blank.
   Test this relation by [palette](16_medium.md#7_coefficients/16_medium::lem::palette), taking columns as medium addresses and rows as the compact palette. Use the faithful map $(g,d)\mapsto(\pi_C(g),d)$ into $C\times D_0$. It is injective since $\pi_L(g)=\psi(d)$. Retain all kernels on the row and column actions.

4. **Exactness.** A successful relation map preserves the entire symbol list of one prescribed row at its actual destination. Hence it gives the required child assignment by the hypothesis that the symbols identify the child. Conversely a map giving the required assignment works for every compatible lift, by equivariance. Project the completed answer to $G_1$.
   The necessary marginals and the final relation together therefore give the exact set. All preimages and restorations use [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations) and [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). The counts of pairs and of final relation entries are polynomial in retained degrees. $\blacksquare$

---

<a id="7_coefficients/17_rows::lem::nonabelian"></a>`lem::nonabelian` << [def::assignment](#7_coefficients/17_rows::def::assignment), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/11_implicit::def::refinement](../1_basics/11_implicit.md#1_basics/11_implicit::def::refinement)

**Lemma (Nonabelian children).**
A nonabelian chief step admits the symbols and operations of [refine](#7_coefficients/17_rows::lem::refine) with $D_0=L_0$. The cost has the bound in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes).

**Proof.**

1. **Projections and strips.** For the construction use [nonabelian](../1_basics/11_implicit.md#1_basics/11_implicit::lem::nonabelian). We give its cost at the two actual section bounds here, since using the mixed width of the entire medium group would lose the required saving. Write $S=D/E$ for the chief factor of $W$, with simple factors $T_j$.
   A strip is a set of coordinates linked by one diagonal subgroup, allowing isomorphisms between factors. Use the proper projection subgroups and the diagonals across the full-projection strips of $(U_i\cap D)E/E$ from that lemma. The refining subgroup keeps the strips. On proper coordinates it uses the individual projections, enlarged by the six-tuple closure only in the large alternating case. This is invariant under $U_i$ and still proper.

2. **Large alternating coordinates.** If $T_j$ is alternating of degree $q\ge24$, its degree satisfies $q\le 2^{\eta k}$. The enlarged subgroup for a proper projection is computed by stabilizing its orbit colors on ordered six-tuples under $T_j$. The [mixed](../1_basics/6_primitive.md#1_basics/6_primitive::def::mixed) width of this alternating group is $O(\log q)$.
   The [strings](../1_basics/7_mixed.md#1_basics/7_mixed::thm::strings) cost outside polynomial data has logarithm $O((\log q)^2)=O_A(k^2/x)$ on this tuple power. The graph domains of the proper-coordinate symbols and strip links in [nonabelian](../1_basics/11_implicit.md#1_basics/11_implicit::lem::nonabelian) have sizes polynomial in $q$.
   They use explicit transported permutations and subsets on precisely those domains. This gives the second kind of symbol in [refine](#7_coefficients/17_rows::lem::refine).

3. **Remaining coordinates.** All other $T_j$ have log order $O_A(k^2/x)$ by the medium cutoff and the fixed alternating exceptions. The ordinary symbols are one coset in a single factor for a proper coordinate, or a single element for an ordered pair in a strip.
   Their actual stabilizer action at a tag has at most $|\operatorname{Aut}(T_j)|\,|T_j|^2$ possible permutations by the transition formulas in [nonabelian](../1_basics/11_implicit.md#1_basics/11_implicit::lem::nonabelian). This has logarithm $O_A(k^2/x)$ by [outer](../1_basics/4_classical.md#1_basics/4_classical::lem::outer). The symbol alphabet itself has size at most $|T_j|$.

   For a pair of tags first align them on the explicit retained tag set. In the stabilizer of one tag traverse the image on that single symbol alphabet with actual lifts and test each of its permutations on the two marginal multisets. Take the preimage of the resulting coset by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations).
   The same computation on the two sides gives their full groups. Project back to the original label domain before proceeding to a different tag. The full local alphabet is used only for this one tag alignment. Even if it has size $2^{O_A(k^2/x)}$, the row relation needs at most one occupied value per row at that tag.

   All projections, charts and transitions are computed at the given chief layer with the original label permutations. The number of factors, ordered pairs and prefix tags is polynomial in retained sizes. Therefore the individual costs add within the claimed bound. $\blacksquare$

---

<a id="7_coefficients/17_rows::thm::rows"></a>`thm::rows` << [def::assignment](#7_coefficients/17_rows::def::assignment), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Theorem (Prescribed implicit labels).**
The assignment problem has complete transport under any supplied subcoset at the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes).

**Proof.**

Translate the target back by the initial representative. Align the types by [ordinary](../5_core/2_retained.md#5_core/2_retained::thm::ordinary) on the actual compact projection and lift. Impose the exact assignment successively on the invariant row sets of each type. For a given type start at $W=L$, where all its prefixes agree.
Each step of [refinement](../1_basics/11_implicit.md#1_basics/11_implicit::def::refinement) replaces $W$ by a proper subgroup still containing $U_i$. Use [nonabelian](#7_coefficients/17_rows::lem::nonabelian) and [refine](#7_coefficients/17_rows::lem::refine) for its nonabelian levels.

At an elementary level take the subgroup in [level](15_marginal.md#7_coefficients/15_marginal::def::level) and the retained medium cover and slots from [copies](15_marginal.md#7_coefficients/15_marginal::lem::copies). Each child is identified by its full list of slot values. The marginal of a prefix and slot contains exactly the evaluated values of its occupied rows with their actual multiplicities.
All pair equations on these lists are available by [list](15_marginal.md#7_coefficients/15_marginal::lem::list). Therefore [refine](#7_coefficients/17_rows::lem::refine) applies here as well. The cover is made on the actual label projection $L_0$. The joint cover in that lemma can still contain an unrestricted compact row action.

After each success pull back the target by the actual representative, so the current prefix assignments at all rows are common. A success at the final group $U_i$ is exactly the required coset assignment. Recompress and restore the full solutions on the original two coordinates after every level. The temporary copies at different levels never enter one another.
There are at most $\log|L|$ steps per type and at most the number of rows many used types. Both counts are polynomial in retained degrees. The calls thus add with only the stated overhead, including the independent self-comparisons. $\blacksquare$
