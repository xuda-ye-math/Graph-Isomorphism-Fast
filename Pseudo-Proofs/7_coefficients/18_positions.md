---
namespace: 7_coefficients/18_positions
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../3_interfaces/6_contracts.md
  - ../5_core/4_mixed.md
  - 16_medium.md
  - 17_rows.md
---

# Prescribed positions in a compact and a medium coordinate

We complete the simultaneous position test of [HJ](../references.md#references::ref::HJ). The order of the reductions depends on what determines the motion of a position.

- If it is the medium coordinate, the comparison is already available by [addresses](16_medium.md#7_coefficients/16_medium::cor::addresses).
- If it is the compact coordinate, assign the second-coordinate prefixes to their required rows by [rows](17_rows.md#7_coefficients/17_rows::thm::rows). The remaining fibers are addressed by those prefixes.
- For a general action, partition into orbits of the kernel of the medium coordinate. These orbits are themselves medium addresses. Inside one orbit stabilizer we can enlarge the compact coordinate to include the action on that orbit.

---

<a id="7_coefficients/18_positions::lem::compact"></a>`lem::compact` << [3_interfaces/6_contracts::def::comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [5_core/4_mixed::def::data](../5_core/4_mixed.md#5_core/4_mixed::def::data)

**Lemma (Positions moved by the first coordinate).**
In the second operation of [comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison), suppose the motion of positions factors through the compact projection. The operation has the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes).

**Proof.**

1. **Encoding the position.** Use the ambient group $G_0\le C\times L$ of the given pair maps. In each connected class choose one reference occurrence with automorphism group $K$. Choose a map $t_y=(z_y,\ell_y)$ from the reference to each occurrence $y$. Record the mark $t_y K$ with its class. The pair maps from $y$ to $z$ are exactly $t_z K t_y^{-1}$ by composition, inverse and completeness.
   A mark determines its position because $K$ fixes the reference position. Explicitly, if $g t_y K=t_z K$, then $g\in t_z K t_y^{-1}$ and the actual position of $y$ must map to the position of $z$. Conversely every allowed pair map satisfies this equality. Thus a comparison of the full marks as a list still respects the positions.

2. **Assigning the prefix.** The initial allowed representative can be undone on the marks and their positions. On each row impose the class and the assigned prefix

   $$
                      \ell_y E,\qquad E=\pi_L K ,
   $$

   using [rows](17_rows.md#7_coefficients/17_rows::thm::rows) with a type for each class. This is necessary since every true map sends the mark by left multiplication. After success and transport back by the resulting representative, the occupied prefixes of each class are common on both sides. The current group acts on this explicit set through its second projection. This is a retained set since there was one mark per row.

3. **Comparing each fiber.** For each class take the fiber over each such prefix, with its original marks including their implied positions. Compute the complete pair tables for these fibers by [fiber](../5_core/4_mixed.md#5_core/4_mixed::lem::fiber). In that lemma the original $K$ is used even when later maps are restricted. For example, if $\ell_y=t_\beta e$ for the chosen prefix representative $t_\beta$ and $(b,e)\in K$, then the residual compact coset of this mark is

   $$
                   z_y b^{-1} U,\qquad U=\{u:(u,1)\in K\}.
   $$

   Different lifts of $e$ give the same coset. The original $K$ therefore continues to describe the mark exactly, while the attained group determines which mark transports are allowed.
   All compact images for these local comparisons have at most twice the entering log-order coefficient and retained degree. Enforce the pair equations by [addresses](16_medium.md#7_coefficients/16_medium::cor::addresses) on the second-coordinate prefixes. One can take their disjoint union with class names retained, or process classes successively in the attained coset.

4. **Combining the equations.** The resulting list comparison is exactly the requirement on all rows by the position encoded in each mark. Restoring the representatives gives all allowed transports. The count of prefixes and of pair comparisons is polynomial in retained sizes, and the calculations have bounded nesting. Both self-comparisons use their respective lists and groups. $\blacksquare$

---

<a id="7_coefficients/18_positions::thm::positions"></a>`thm::positions` << [3_interfaces/6_contracts::def::comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Theorem (Arbitrary prescribed positions).**
The second operation of [comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison) has the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes). No bound on the kernel of the compact projection is required beyond that from the medium second coordinate.

**Proof.**

1. **Orbits as addresses.** Use the ambient $G_0$ for the pair tables with the given allowed subcoset. Put $H=\ker(\pi_L|_{G_0})$. The $H$-orbits of the retained position set are explicit second-coordinate addresses because $H$ is normal and fixes this orbit set pointwise. At each orbit the object is the entire list of its prescribed position objects, with each required to move by the actual position map.

   For two such orbits $\Delta,\Delta'$ align them if possible by an actual $G_0$-move $a$ using [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). Pull back the second object to $\Delta$ and take the actual stabilizer $G_\Delta$.
   If the object on side $i$ is transported to the chosen chart by $a_i^{-1}$, transform its pair coset $T_{ji}$ to $a_j^{-1}T_{ji}a_i$, for $a_i,a_j\in\{1,a\}$ as appropriate. Intersect with $G_\Delta$ using the mixed coset operation in [addresses](16_medium.md#7_coefficients/16_medium::cor::addresses). This gives complete tables in the new group and preserves the groupoid laws.

2. **The compact group on one orbit.** The new compact coordinate is the attained image

   $$
                C_\Delta=\{(\pi_C(g),g|_\Delta):g\in G_\Delta\}.
   $$

   Indeed $H\le G_\Delta$ is transitive on $\Delta$, and $\ker(\pi_C|_{G_\Delta})$ commutes with it, since the two groups lie in separate factors of the direct product. A permutation $b$ commuting with a transitive action is determined by the image of one point $i$, since $b(hi)=h(bi)$ for every $h\in H$. Hence the image of $\ker(\pi_C|_{G_\Delta})$ on $\Delta$ has order at most $|\Delta|$. Consequently

   $$
                   \log|C_\Delta|\le \log|C|+\log|\Delta| .
   $$

   The disjoint union of the original compact domain and $\Delta$ is a faithful retained action for this image. Together with the second coordinate this still represents $G_\Delta$ injectively. On $\Delta$ the position action now factors through $C_\Delta$.

3. **The final tables.** Use [compact](#7_coefficients/18_positions::lem::compact) with this coordinate. Restore the initial orbit alignment. This gives the complete coset taking one whole orbit object to another. The cosets for pairs on both sides and across them form a positioned table on the original orbit set. Composition and inverse follow by composing and inverting the maps on the individual occurrences.
   Impose it with the original allowed subcoset by [addresses](16_medium.md#7_coefficients/16_medium::cor::addresses). Empty initial or cross cosets are handled with the separate homogeneous calculations as in [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). All extra compact domains are used inside a single orbit pair and add at most a fixed amount to its order coefficient.
   There are polynomially many pairs on retained sets. This proves the assertion. $\blacksquare$
