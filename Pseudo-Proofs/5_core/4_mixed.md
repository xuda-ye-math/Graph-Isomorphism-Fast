---
namespace: 5_core/4_mixed
imports:
  - ../1_basics/11_implicit.md
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../1_basics/6_primitive.md
  - ../1_basics/7_mixed.md
  - 2_retained.md
  - 3_auxiliary.md
---

# Occupied labels with a compact and a second coordinate

We give the mixed list and address reduction of [HJ](../references.md#references::ref::HJ). All moves are left actions. A label has a compact coordinate and a second coordinate, with possible correlations both in the label stabilizer and in the allowed maps.

There are two useful projections. For an object whose address moves through the second coordinate, we first align its **compact name** and then recover the missing information at that address. For an arbitrary occupied list, we first align its **second-coordinate prefixes**. Each prefix then serves as an address, with the whole weighted fiber as its object. At both stages every test is imposed on the actual joint group.

---

<a id="5_core/4_mixed::def::data"></a>`def::data` << [5_core/3_auxiliary::def::marks](3_auxiliary.md#5_core/3_auxiliary::def::marks), [1_basics/1_model::def::compact](../1_basics/1_model.md#1_basics/1_model::def::compact), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Definition (Mixed data).**
Use joint generators for $G_0\le C\times L$ with projections $\pi_C,\pi_L$, a faithful action for $C\in\mathfrak C(k;A,c)$ and a faithful action of $L$ of degree at most $2^{Ak}$. A further supplied group mapping to $G_0$ is allowed for actions through this map, with all returned subgroups pulled back.

For this calculation let $n_0\ge2$ bound the retained degrees, occupied list sizes and position counts, with $\log n_0\le Ak$ after increasing $A\ge1$ if necessary. A fixed power of this bound is allowed by increasing $A$ by a fixed factor. We require a full answer in any given allowed subcoset, including separate homogeneous answers.

A **positioned map table** has one object at each explicit address on each side, including blanks when needed. The group acts on the addresses and the table gives, for every pair of occurrences, all allowed maps taking the first to the second as a coset in $G_0$ or the empty set. These maps carry the indicated addresses and satisfy identity, inverse and composition laws.

Hence a choice of reference occurrence in each connected class gives labels $t_y U$ as in [marks](3_auxiliary.md#5_core/3_auxiliary::def::marks), with $U$ the full automorphism group there. More generally the address attached to any formal $tU$ in that class is $t y_0$, well defined because $U$ fixes its reference address $y_0$. We use **second-coordinate addresses** when the address action factors through the attained $L$ projection. When comparisons identify two copies, first use the given identification to use common coordinates.

---

<a id="5_core/4_mixed::def::operations"></a>`def::operations` << [def::data](#5_core/4_mixed::def::data)

**Definition (Second-coordinate operations).**
For a class of groups closed under sections, finite direct products and extensions at fixed bounds, assume $L$ belongs to this class. Use the following operation contracts, all for actual projected groups, with real lifts.

- Ordinary string transport on explicit retained sets for groups in this class, including comparison of the equality relation on two faithful copies.
- For a joint subgroup of $C\times L$ with explicit actions on second-coordinate addresses and on a compact palette through its $C$ projection, simultaneous transport of a map from addresses to the palette. The actions need only be available on the supplied group. A retained faithful action for the projection and the actual palette action may be used together.
- Positioned map table transport on a retained permutation cover with an invisible normal subgroup $Z$ such that the quotient belongs to this class. Invisibility here means that $Z$ fixes addresses and lies in each occurrence's automorphism group.

All three operations are required under allowed subcosets, with the same class bounds and fixed powers of the retained sizes. They are used as an interface also when the class is not given by a mixed width.

---

<a id="5_core/4_mixed::lem::diagonal"></a>`lem::diagonal` << [def::operations](#5_core/4_mixed::def::operations)

**Lemma (Two successive equalities).**
One may intersect two cosets in the mixed action using one compact diagonal and one second-coordinate diagonal. This also restricts ambient pair maps to an allowed subgroup or coset.

**Proof.**
Use the product of the two given cosets. Impose equality of their $C$-parts on the actual attained projection of this product, by comparing the diagonal relation on two faithful copies as in [diagonal](2_retained.md#5_core/2_retained::cor::diagonal). Pull back the entire successful coset. Now project this restricted product to the pair of $L$-parts.

Impose equality on two faithful copies of that projection's coordinate domains by the first operation of [operations](#5_core/4_mixed::def::operations). The projection belongs to the stated class by closure. Pull back again. The resulting pairs are exactly the pairs of equal elements since both projection equalities hold. Project onto either member, retaining kernels on further covers. If a coset is empty do the self-comparisons separately. $\blacksquare$

---

<a id="5_core/4_mixed::lem::addresses"></a>`lem::addresses` << [def::data](#5_core/4_mixed::def::data), [def::operations](#5_core/4_mixed::def::operations)

**Lemma (Positioned objects over second-coordinate addresses).**
For a positioned map table on second-coordinate addresses, simultaneous comparison under any allowed subcoset reduces to the operations just specified and compact occupied comparison. Only a polynomial number of calls on retained domains are needed. Neither the whole orbit of a formal mark nor unused palette names need be carried to a second-coordinate call.

**Proof.**

1. **Names.** Work in the ambient group $G_0$ where reference maps are represented. Let $B=\ker(\pi_C|_{G_0})$. For the occurrence at address $y$ give its label $t_yU$ the name

   $$
              \big(\text{class},\,\pi_C(t_y)\pi_C(U)\big).
   $$

   Equality of names identifies precisely one $B$-orbit of formal labels in that class. Indeed the preimage inside $G_0$ of the indicated compact coset is

   $$
              t_y U B = B t_y U
   $$

   by normality. Passing to labels modulo $U$ on the right gives exactly $B(t_yU)$. This uses the ambient kernel, which may be larger than the kernel in the current allowed subgroup.

   Align the occupied names with multiplicity in the actual compact projection by [occupied](3_auxiliary.md#5_core/3_auxiliary::lem::occupied), and lift. Pull back by the successful representative to put the named sets in common coordinates. The remaining compact projection permutes the occupied palette. Compute its permutations by images and equality on these names.

   Compare their assignment to the actual addresses by the second operation of [operations](#5_core/4_mixed::def::operations), using this attained palette action and the attained second-coordinate action together. Unused names from any intermediate orbit union in the compact procedure are discarded before this comparison. A blank has its own class. Each alignment is necessary.

2. **An invisible normal subgroup.** On success pull the target marks back by the whole assignment representative, including the earlier name alignment, and write $J$ for the resulting homogeneous subgroup preserving the aligned assignment. Put $T=\ker(\pi_L|_J)$. It fixes the addresses.

   For each address $y$ its source label and the pulled-back target label are in the same $B$-orbit by the aligned name. The subgroup $T$ preserves that orbit since it fixes $y$ and preserves the assigned name. The union of these orbits is $J$-invariant because $J$ preserves the assignment and normalizes $B$.

   Inside $C\times L$, members of $T$ have second coordinate one and members of $B$ have first coordinate one. The two groups commute. Thus a member of $T$ fixing the source label at $y$ fixes its entire $B$-orbit, including the pulled-back target label there. Consequently

   $$
                   Z=T\cap\bigcap_{y}t_y U_y t_y^{-1},
   $$

   where $U_y$ is the reference automorphism group of the class at $y$, is exactly the kernel of $T$ on this entire union. It is normal in $J$ and invisible on positions and both sets of labels. To compute it, for each source automorphism group take its true kernel of $\pi_L$. That subgroup and $T$ are identified with their compact projections. Intersect in $C$ by [diagonal](2_retained.md#5_core/2_retained::cor::diagonal) and lift to the current restriction of $T$. This avoids enumerating any $B$-orbit.

3. **Class bound and last comparison.** On each indicated orbit, $T$ acts in the centralizer of a transitive $B$-action. Such a centralizer is the opposite group of $N_B(B_y)/B_y$ with $B_y$ a label stabilizer.

   Indeed a commuting bijection on $B/B_y$ is determined by the image of $B_y$, and right multiplication by a normalizer element gives precisely these bijections. Inversion identifies the opposite group with the group itself. Thus

   $$
             T/Z\hookrightarrow\prod_y N_B(B_y)/B_y,\qquad
             B\hookrightarrow L,\qquad J/T\hookrightarrow L .
   $$

   By the closure conditions $J/Z$ belongs to the specified class. The embedding is used only to justify class membership.

   Restrict all pair cosets to $J$ by [diagonal](#5_core/4_mixed::lem::diagonal) and use the third operation of [operations](#5_core/4_mixed::def::operations) with denominator $Z$. Include its entire preimage. Since the labels give exactly the original pair equations, this completes the comparison after restoring the representatives. Each homogeneous calculation uses its own assignment if there is no cross. All preparatory steps require only polynomially many retained pair computations or list operations. $\blacksquare$

---

<a id="5_core/4_mixed::lem::strings"></a>`lem::strings` << [def::data](#5_core/4_mixed::def::data), [1_basics/6_primitive::def::mixed](../1_basics/6_primitive.md#1_basics/6_primitive::def::mixed)

**Lemma (An arbitrary explicit mixed action).**
Suppose $L$ has mixed width $h$. On any explicit retained action of $G_0$ the full string comparison costs

$$
                  2^{k^2/s+O(h\log n_0)}(I+2)^{O(1)}
                 \qquad\text{for }k\ge(2+A+c+s)^d
$$

with absolute constants and $s\ge1$. In particular the assignment operation for second-coordinate addresses has this cost.

**Proof.**
Use the actual allowed subgroup $G$ after an initial translation. Partition the positions by the orbits of $T=\ker(\pi_L|_G)$. The induced block group is a quotient of $G/T$ and has width at most $h$ by [heredity](../1_basics/6_primitive.md#1_basics/6_primitive::lem::heredity). In the stabilizer of any one such block $\Delta$, the kernel of the compact projection commutes with $T$.

Its induced action on $\Delta$ is semiregular, since a commuting permutation fixing one point fixes its whole transitive $T$-orbit. The order of this kernel image is at most $|\Delta|$. Consequently the entire induced block stabilizer has log order at most

$$
                      \log|C|+\log|\Delta|\le c k^2+A k .
$$

The same estimate holds on every subgroup requested inside that stabilizer. Use the action on the block as a faithful action of the induced image and apply [auxiliary](3_auxiliary.md#5_core/3_auxiliary::thm::auxiliary) with order coefficient $c+A$. Lift back with the actual kernel. Now [boundary](../1_basics/7_mixed.md#1_basics/7_mixed::cor::boundary) gives the stated cost. An assignment is a two-color string on the product of the retained addresses and the retained occupied palette, so the same proof applies with a fixed power of the degree bound. $\blacksquare$

---

<a id="5_core/4_mixed::lem::fiber"></a>`lem::fiber` << [def::data](#5_core/4_mixed::def::data)

**Lemma (Objects above one exposed coordinate).**
Fix a label type $K\le C\times L$ and an allowed subgroup $G\le C\times L$ whose action preserves the explicit occupied set of second-coordinate prefixes on the two sides after alignment. For a mark $(z,\ell)K$ its prefix is $\ell E$ with $E=\pi_L K$. One can compute the complete positioned map table of all weighted fibers above these prefixes by compact occupied comparisons. The compact action used has faithful degree at most twice the original one and log order at most $2c k^2$. The prefix position action factors through the second coordinate.

**Proof.**

1. **Coordinates.** Write $A_0=\pi_C K$ and $U=\{b\in C:(b,1)\in K\}$, so $U\triangleleft A_0$. Choose any representative $t_\beta$ in each occupied prefix $\beta=t_\beta E$. It need not be a projection of an allowed move. For $\ell=t_\beta e$ choose $(b,e)\in K$. Then

   $$
                  (z,\ell)K=(z b^{-1},t_\beta)K.
   $$

   Hence the residue is $z b^{-1}U$. In fact $(r,t_\beta)K=(r',t_\beta)K$ is equivalent to $rU=r'U$. Thus for fixed $t_\beta$ the residue depends neither on the representative $(z,\ell)$ of the mark nor on the lift $(b,e)$. Together with the prefix it determines the mark, including any encoded address. Attach the multiplicities to these residue labels.

2. **The actual stabilizer.** To compare the fiber at $\beta$ to that at $\beta'$ first find one true $G$-move of prefixes by traversal on the explicit set, rejecting the pair if none exists. Pull the entire target fiber back along this move. The remaining group is $G_\beta$. Form

   $$
      J_\beta=\{(g,b)\in G_\beta\times A_0:
                           (b,t_\beta^{-1}\pi_L(g)t_\beta)\in K\}.
   $$

   It maps onto $G_\beta$ since the indicated second part lies in $E$. Generate $J_*\le J_\beta$ using only one lift $(g,b)$ per generator $g$ of $G_\beta$, finding $b$ through $K\to E$. This uses [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). In the coordinates of step 1 the action is

   $$
                          rU\longmapsto \pi_C(g)\,r\, b^{-1}U .
   $$

   Indeed the new second coordinate is $\pi_L(g)t_\beta=t_\beta e$ with $e=t_\beta^{-1}\pi_L(g)t_\beta$, and step 1 uses the lift $(b,e)$. The formula is well defined since $b$ normalizes $U$. The auxiliary kernel $\{1\}\times U$ in $J_\beta$ acts trivially, so the action factors through $G_\beta$. The subgroup $J_*$ still maps onto $G_\beta$.

   For example, take $L=C$ and $K=\operatorname{diag}(C)$. Both projections of $K$ are full and there is just one prefix, but $U=1$. The mark $(z,\ell)K$ has residue $z\ell^{-1}$ for $t_\beta=1$. A move $(c,d)$ acts on this residue by $r\mapsto c r d^{-1}$, so the comparison still involves both coordinates. For $C=\operatorname{Sym}(3)$ the two lists of residues $\{1,(1\,2)\}$ and $\{1,(1\,2\,3)\}$ have identical projected multiplicities in both coordinates. Yet no move matches them, since the order of $r_1^{-1}r_2$ for the two entries of each list is preserved, even under interchange.

3. **Compact comparison.** Use the attained image of $J_*$ in $C\times A_0$ under $(g,b)\mapsto(\pi_C(g),b)$. The residue $rU$ is the label represented by $(r,1)$ modulo

   $$
                       (U\times1)\operatorname{diag}(A_0)
   $$

   in that ambient product. Indeed the stabilizer of $U$ consists of pairs $(c,b)$ with $cb^{-1}\in U$, giving precisely the displayed subgroup. The product satisfies the claimed compact bounds. Apply [occupied](3_auxiliary.md#5_core/3_auxiliary::lem::occupied) with these ambient labels and the actual image as allowed subgroup. Pull back the full answer to $J_*$, including its kernel on both coordinates. This kernel consists of the pairs $(g,1)\in J_*$ with $\pi_C(g)=1$ and $(1,t_\beta^{-1}\pi_L(g)t_\beta)\in K$.

   Project to $G_\beta$. Each solution $g$ has a lift to $J_*$ and all its lifts there have the same effect on residues since their choices of $b$ differ by $U$. This gives all solutions in the original group, including the full action kernel in every stabilizer, regardless of which lifts were used for the generators.

   Restore the real prefix move. Doing this for every pair, including pairs on either side, gives a complete map table, since each pair equation is precisely transport of that fiber with the indicated position. Only polynomially many prefix pairs are used. $\blacksquare$

---

<a id="5_core/4_mixed::thm::occupied"></a>`thm::occupied` << [def::data](#5_core/4_mixed::def::data), [5_core/3_auxiliary::def::marks](3_auxiliary.md#5_core/3_auxiliary::def::marks), [1_basics/6_primitive::def::mixed](../1_basics/6_primitive.md#1_basics/6_primitive::def::mixed)

**Theorem (Mixed occupied and positioned comparison).**
Suppose $L$ has mixed width $h$. For weighted typed cosets in $C\times L$ with allowed maps in a subcoset of $G_0$, or for complete retained positioned map tables with arbitrary explicit address action, full comparison costs

$$
                 2^{k^2/s+O(h\log n_0)}(I+2)^{O(1)}
                    \qquad\text{for }k\ge(2+A+c+s)^d
$$

with absolute constants for $s\ge1$. This includes full intersections of supplied mixed cosets.

**Proof.**

1. **Operations at second-coordinate addresses.** The class with the given mixed parameters satisfies the closure conditions by [heredity](../1_basics/6_primitive.md#1_basics/6_primitive::lem::heredity). Ordinary low-width comparisons use [strings](../1_basics/7_mixed.md#1_basics/7_mixed::thm::strings). The assignment to a compact palette is an explicit mixed action as in [strings](#5_core/4_mixed::lem::strings). The final comparison with invisible denominator uses [diagonal](../1_basics/11_implicit.md#1_basics/11_implicit::lem::diagonal).

   For the last operation the width class includes nilpotent groups, and an invisible denominator is normal on its retained permutation cover, as required there. Thus [addresses](#5_core/4_mixed::lem::addresses) and [diagonal](#5_core/4_mixed::lem::diagonal) apply without calling the present theorem.

2. **Lists.** Work one type $K$ at a time. Project each occupied mark to its prefix $\ell E$ and add the multiplicities within that prefix. Align these weighted prefixes by [implicit](../1_basics/11_implicit.md#1_basics/11_implicit::thm::implicit) in $L$, with the actual projected subcoset as allowed maps, then lift.

   The labels can be represented in the ambient $L$ even when the representatives are outside the allowed projection. If first using all of $L$, intersect the resulting coset with the projected subcoset by a diagonal on two faithful copies. Since all stored multiplicities are positive, successful alignment identifies the occupied prefix sets. Pull the target back by the whole representative.

   The remaining actual group acts on this explicit set. Compute the full table of maps of the weighted fibers by [fiber](#5_core/4_mixed::lem::fiber) and enforce it by [addresses](#5_core/4_mixed::lem::addresses). The comparison is simultaneous over the original acting group and exactly equivalent to the typed list condition. Continue to the next type in the surviving coset.

3. **Positions and cost.** For an arbitrary positioned table encode occurrences by the reference labels of [data](#5_core/4_mixed::def::data). Because the reference automorphism fixes its address, every label determines its address. Thus the list comparison gives precisely the positioned equations, with no permission to reassign an object to another position independently. All translations and preimages are restored by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). Perform both self-comparisons even on cross failure.

   Every use of a low width computation is on a fixed power of the retained degree, with log cost $O(h\log n_0)$ apart from polynomial input factors. Compact calls, including the fixed nesting in [occupied](3_auxiliary.md#5_core/3_auxiliary::lem::occupied), can be taken at reciprocal accuracy $4s$ with degree and order coefficients bounded by a polynomial in $2+A+c+s$. Temporary compact orbit unions are discarded before every address or width computation.

   Each list, prefix, diagonal or map calculation returns generators on the original domains. There are polynomially many calls at fixed nesting, so their costs add, with the multiplication by the width overhead in [strings](#5_core/4_mixed::lem::strings) already included there. Increasing the absolute threshold exponent absorbs all retained polynomial enumeration factors outside the input in the stated bound. $\blacksquare$
