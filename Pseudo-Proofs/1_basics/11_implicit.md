---
namespace: 1_basics/11_implicit
imports:
  - 1_model.md
  - 2_groups.md
  - 4_classical.md
  - 6_primitive.md
  - 7_mixed.md
  - 8_linear.md
  - 9_triples.md
---

# Transporting lists of cosets without expanding their orbits

We prove the implicit transport result of [HJ](../references.md#references::ref::HJ) with left actions. The faithful degree, the number of occupied labels and the size of an auxiliary alphabet play different roles. The expensive traversals below are used only to compute a local answer, which is compressed before the next width-dependent comparison.

---

<a id="1_basics/11_implicit::def::data"></a>`def::data` << [1_basics/1_model::def::cover](1_model.md#1_basics/1_model::def::cover), [1_basics/1_model::def::transport](1_model.md#1_basics/1_model::def::transport)

**Definition (Coset labels and positioned tables).**
Suppose $H\le\operatorname{Sym}(\Omega)$ on $b$ faithful points. Use a normal subgroup $N\triangleleft H$. Each type $i$ specifies $N\le L_i\le H$. A label is $(i,xL_i)$, acted on by $H$ by left multiplication. A list gives positive binary multiplicities on the occupied labels and zero elsewhere. Allowed maps are in a supplied coset $\tau J$ with $\tau\in H$ and $J\le H$.

A positioned table has an explicit action on tags and one object per tag on each side. For all pairs of these occurrences, on either or both sides, we have complete map cosets in $H$, possibly empty. A map in a pair coset carries the corresponding tags. Identities, inverses and composition are respected. The denominator $N$ fixes all tags and belongs to every object's automorphism group. The problem is to impose all the pair requirements simultaneously on the actual tag moves of one allowed element.

---

<a id="1_basics/11_implicit::lem::denominator"></a>`lem::denominator` << [def::data](#1_basics/11_implicit::def::data), [1_basics/6_primitive::def::mixed](6_primitive.md#1_basics/6_primitive::def::mixed)

**Lemma (Removing an invisible normal subgroup).**
Both problems reduce to the case $N=1$ with an acting group on the same faithful domain, by polynomial operations. When $H/N$ has mixed width $h$, the resulting group has that width bound. The reduction also works for an indicated class of groups closed under extensions by nilpotent kernels.

**Proof.**

Take a supplement $D\le H$ as in [supplement](2_groups.md#1_basics/2_groups::lem::supplement). Thus $DN=H$ and $D\cap N$ is nilpotent. By [heredity](6_primitive.md#1_basics/6_primitive::lem::heredity) the width assertion follows. The original $H$-actions in the problems factor through $H/N$, by normality and invisibility. For lists the cosets $xL_i$ have representatives in $D$, obtained by lifting $xN$ through $D$. The new subgroups are $D\cap L_i$, obtained by lifting the generators of $L_i/N$ and including $D\cap N$.

For tables replace each nonempty map coset by its intersection with $D$, likewise using the quotient and the full inverse image. For the allowance lift $\tau N$ and use the preimage in $D$ of $JN/N$. This need not be $D\cap J$. For example take $H=C_2\times C_2$, $N$ the second factor, $D$ the first and $J$ the diagonal. Then $JN/N=H/N$, so the new group is $D$ even though $D\cap J=1$.

After comparing in $D$, lift the homogeneous and cross answers modulo $N$ back to the corresponding subgroups and cosets on the original side, including $J\cap N$ and its target counterpart. All steps use [operations](2_groups.md#1_basics/2_groups::thm::operations) for actual quotient maps. No arbitrary coset intersections were required. $\blacksquare$

---

<a id="1_basics/11_implicit::lem::diagonal"></a>`lem::diagonal` << [def::data](#1_basics/11_implicit::def::data), [1_basics/6_primitive::def::mixed](6_primitive.md#1_basics/6_primitive::def::mixed)

**Lemma (Testing all occupied positions at once).**
Suppose the structural groups under consideration lie in a class closed under sections, direct products and extensions and containing nilpotent groups. A positioned table with $H/N$ in this class reduces to polynomially many ordinary string comparisons in the class, on domains of size polynomial in $b+m+2$ for $m$ tags, with polynomial additional work. At mixed width $h$ the time is

$$
           (b+m+2)^{O(h)}\operatorname{poly}(\text{input length}).
$$

This includes intersections of two permutation cosets on a common domain when their groups are in the class.

**Proof.**

For coset intersection take the independent product of the two groups and use the relation of equality on the two faithful copies of the common domain. Preservation by a pair of maps says precisely that their permutations are equal. Use the given offsets to pull back the target relation. Take the preimage on the product and project to one coordinate. The ambient generated group of the two cosets is not needed in this argument.

For a table apply [denominator](#1_basics/11_implicit::lem::denominator) first. Put two objects in one class when a map between them exists. In each class choose a reference object with group $U$ and maps $t_y$ from it to every occurrence. Thus the maps from $y$ to $z$ are exactly $t_z U t_y^{-1}$ by [answer](1_model.md#1_basics/1_model::thm::answer). First match the classes as colors of the tags. Pull back the target by the resulting witness, changing its reference maps by the same multiplication. The remaining group $J_0$ permutes the tags preserving their classes. Pad the faithful domain with a fixed point if empty.

Let $I$ be the set of tags. On $I\times\Omega$ consider the two groups of maps

$$
 \begin{aligned}
  (y,v)&\longmapsto (g y,g v) && (g\in J_0),\\
  (y,v)&\longmapsto (\sigma y,u_y v)
       &&(\sigma\in J_0^I,\ u_y\in U_{\operatorname{class}(y)}).
 \end{aligned}
$$

Here $J_0^I$ denotes the permutation image on tags, and the $u_y$ in the second action vary independently. Both groups are in the class by closure. For the second one use the extension by the product of the reference groups, with permutation of equal types. The charts $T_X,T_Y$ for the two sides send $(y,v)$ to $(y,t_y v)$ using their respective maps. Intersect the first group with the second twisted on the left by $T_Y$ and on the right by $T_X^{-1}$. This two-sided translate is an ordinary coset of a conjugate group.

Equality of the maps in the intersection enforces $g=t_{g y}u_y t_y^{-1}$ for every $y$, exactly the required tests. All copies must be retained even for $U=1$. Project back using the map from $J_0$ with its whole kernel, including the empty tag case, and restore the earlier witnesses and denominator. At mixed width apply [strings](7_mixed.md#1_basics/7_mixed::thm::strings) to the indicated comparisons. Generator lengths can be compressed on the displayed faithful actions by [operations](2_groups.md#1_basics/2_groups::thm::operations). $\blacksquare$

---

<a id="1_basics/11_implicit::def::refinement"></a>`def::refinement` << [def::data](#1_basics/11_implicit::def::data)

**Definition (One level in a refinement).**
Fix $L=L_i$ and $N=1$. Starting at $C=H$, keep $L\le C$. When $L<C$, choose consecutive $D>E$ in a $C$-chief series with $LD=C$ and $LE<C$. They exist by descending that series. Set

$$
             S=D/E,\qquad K=(L\cap D)E/E<S .
$$

Indeed equality in the latter inclusion would give $D\le LE$. The subgroup $K$ is invariant under $L$. Given an $L$-invariant $P$ with $K\le P<S$, let $D_P$ be its preimage in $D$ and put $C'=D_P L$. This is a subgroup and $L\le C'<C$ since $C'\cap D=D_P$.

A prefix at this level is a left coset $aC$. Choose one representative of each occupied prefix. The refining cosets above it are identified with $xP$ in $S$ by lifting $x$ to $D$ and multiplying by $a$ on the left. If $g a C=a'C$ use

$$
          (a')^{-1}g a=d l,\qquad d\in D,\ l\in L .
$$

The induced map on its children is

$$
              xP\longmapsto \bar d\,\alpha_l(x)P ,
              \qquad \alpha_l(x)=lxl^{-1}\text{ on }D/E .
$$

Two decompositions change the representative on the right by an element of $K$. Indeed if $l'=u l$, $d'=d u^{-1}$ with $u\in L\cap D$, then $\bar d'\alpha_{l'}(x)=\bar d\alpha_l(x)\bar u^{-1}$. Representatives and decompositions use only constructive membership, since $D$ is normal in $C$. The transitions compose as maps of actual cosets.

---

<a id="1_basics/11_implicit::lem::nonabelian"></a>`lem::nonabelian` << [def::refinement](#1_basics/11_implicit::def::refinement), [1_basics/6_primitive::def::mixed](6_primitive.md#1_basics/6_primitive::def::mixed)

**Lemma (Symbols at a nonabelian layer).**
Suppose $H$ has mixed width $h$ and $S$ is a product of isomorphic nonabelian simple groups $T_j$. We can choose $P$ as follows. Given representatives of a prefix and one child, we can encode that child by a list of symbols indexed by tags with explicit transported action. The list identifies the child.

- For large alternating $T_j$ each list uses graphs on polynomial-size domains with specified permutations of these domains.
- In the remaining cases a tag uses a finite set of symbols on which the action of its stabilizer has order $(b+2)^{O(h)}$. Its entire local image can be traversed at this cost times a polynomial in the descriptions.

Tag counts per prefix are polynomial in $b+2$, and all graph domain degrees are bounded by an absolute power of $b+2$. Choosing $P$ and encoding one supplied child take $(b+2)^{O(h)}$ times a polynomial in the input.

**Proof.**

**Choosing $P$.** The full projections of $K$ split off as a product of diagonals on disjoint strips of coordinates by [projection](9_triples.md#1_basics/9_triples::lem::projection). In a strip write $\varphi_{ij}:T_i\to T_j$ for the identification. On every other coordinate write $U_j<T_j$ for the projection. Keep the diagonal strips, and take the independent product of the $U_j$ on the other coordinates, with one possible enlargement described below. This subgroup contains $K$ and is proper. In the absence of proper coordinates at least one strip has size at least two since $K<S$.

For $T_j=\operatorname{Alt}(q)$ with $q\ge24$ take the natural action given by [alternating](4_classical.md#1_basics/4_classical::lem::alternating). For every proper coordinate enlarge $U_j$ to $U_j^+\le T_j$ fixing every orbit of $U_j$ on the ordered six-tuples of natural letters setwise. It is proper, since otherwise $U_j$ would be six-transitive, contrary to [closure](6_primitive.md#1_basics/6_primitive::lem::closure). It is computable by [strings](7_mixed.md#1_basics/7_mixed::thm::strings) applied to the orbit coloring under $T_j$. This group has the given width bound by inheritance, and $q\le b$ by order and [operations](2_groups.md#1_basics/2_groups::thm::operations). Isomorphisms between the natural alternating groups are transported bijections on their letters, so this enlargement is equivariant.

The choices of strips and proper factors are invariant as a system under $L$, which normalizes $K$. Thus the chosen product $P$ is $L$-invariant. Simple factors, pure projections and the strip identifications are computable by [operations](2_groups.md#1_basics/2_groups::thm::operations). For example pair projection of a subdirect pair is either full or the graph of the link isomorphism, detectable by order and recovered by lifts. For the transport of a link compute images of its generators in the actual quotient.

**The symbols.** For a proper coordinate use $x_j U_j$ or $x_j U_j^+$ as appropriate. For ordered pairs $i,j$ in a strip use

$$
                            x_j\varphi_{ij}(x_i)^{-1}.
$$

Attach the prefix and coordinate or ordered pair as the tag. Equal symbols for two child representatives mean that the right difference between the representatives lies in $P$. In a strip this follows by rearranging the pair equalities to obtain the very same diagonal value at every coordinate. Conversely right multiplication by $P$ preserves all symbols.

The transition acts on coordinate $j$ by $x'_{j'}=d_{j'}\alpha_j(x_j)$, where $\alpha_j$ is induced by $l$. On a strip symbol $v$ it acts by

$$
                v\longmapsto d_{j'}\alpha_j(v)
                              \varphi_{i'j'}(d_{i'})^{-1},
$$

using the fact that $\alpha$ transports the links. Thus in the nonalternating or bounded case at most $|\operatorname{Aut}(T_j)|\,|T_j|^2$ local permutations are possible for a fixed tag. One has $\log |T_j|=O(h\log(b+2))$ by [classical_size](6_primitive.md#1_basics/6_primitive::lem::classical_size) or bounded order. Use [outer](4_classical.md#1_basics/4_classical::lem::outer) and traverse the action on the full local alphabet of size at most $|T_j|$, by explicit permutations and actual lifts. This costs the asserted bound with an absolute exponent.

**Graphs in the alternating case.** Write $\sigma_j$ for the letter bijection giving $\alpha_j$ and put $\tau_j=d_{j'}\sigma_j$. Then $x'_{j'}=\tau_j x_j\sigma_j^{-1}$. Let $\delta_{ij}$ be the letter bijection giving $\varphi_{ij}$. The pair graph represents the bijection $x_j\delta_{ij}x_i^{-1}$. The equality $\delta_{i'j'}=\sigma_j\delta_{ij}\sigma_i^{-1}$ makes this graph transport by $\tau_i,\tau_j$ on the two arguments. The graph identifies the pair symbol by composing with $\delta_{ij}^{-1}$.

For a proper coordinate use the graph on six-tuples and their orbit names given by

$$
                 v\longmapsto \operatorname{Orb}_{U_j}(x_j^{-1}v).
$$

This identifies $x_jU_j^+$ by definition. Tuple positions move by $\tau_j$, orbit names by $\sigma_j$. Changing the decomposition by $u\in L\cap D$ fixes $\tau_j$ and changes $\sigma_j$ by a left element of the target proper projection on these names. Such an element fixes the names. The same change on strips preserves the link and does not change the transported graph domain. These formulas therefore give actual actions, with composition following from multiplication of decompositions. All domain sizes are polynomial since only fixed powers of $q$ occur. $\blacksquare$

---

<a id="1_basics/11_implicit::thm::implicit"></a>`thm::implicit` << [def::data](#1_basics/11_implicit::def::data), [1_basics/6_primitive::def::mixed](6_primitive.md#1_basics/6_primitive::def::mixed)

**Theorem (Weighted occupied cosets at mixed width).**
If $H/N$ has mixed width $h$, complete comparison of lists with at most $m$ occupied labels on each side in any stated allowed coset costs

$$
                 (b+m+2)^{O(h)}\operatorname{poly}(\text{input length}).
$$

This includes a multiset of objects with complete pair map cosets having $N$ in every object kernel, with physical positions encoded as part of these tests when required.

**Proof.**

Use [denominator](#1_basics/11_implicit::lem::denominator) so the whole $H$ now has mixed width $h$. For objects choose one reference $r$ in each connected class and reference maps $t_y:r\to y$. The label $t_y U_r$ with $U_r$ the entire reference group is carried to $t_z U_r$ exactly by maps in $t_z U_r t_y^{-1}$. Thus weights on these typed labels express precisely the object problem. Work one type at a time imposing the exact answer inside the previously attained coset.

**Static chain.** For the current type $L$ use [refinement](#1_basics/11_implicit::def::refinement) repeatedly, with the choice of $P$ in [nonabelian](#1_basics/11_implicit::lem::nonabelian) for a nonabelian layer and $P=0$ in an elementary abelian layer. In the latter case $K$ is zero. Indeed $L$ preserves $K$ and $D$ acts trivially on $S$, so $K$ is $C$-invariant and proper in the minimal normal section. Each strict descent preserves $L$. After at most $\log|H|$ levels the chain ends at $L$. Choose the chain inside the original ambient group, independently of all later restrictions of the allowed set.

At every level compute aggregate weights by membership and addition on the supplied occupied list. Begin by checking the totals. At a given level assume we have aligned all occupied prefixes $aC$ with these weights. Positivity means both occupied sets are identified by this match. Pull the target back by the actual representative. The current subgroup acts on the common prefix set, so the transitions of [refinement](#1_basics/11_implicit::def::refinement) give genuine actions above these prefixes.

**Elementary layer.** There is one vector in $S$ per child, on which a prefix move acts by an affine transformation. At any fixed prefix the conjugated tag stabilizer is a subgroup of $C$ and the linear part on $S$ is its actual chief action, since $D$ acts trivially by conjugation there. Compute the pair map cosets of the weighted lists above two prefixes as follows. First find one permitted map of these tags or return empty.
After pulling back by it apply [sparse](8_linear.md#1_basics/8_linear::lem::sparse) over the prefix stabilizer, using the whole conjugated chief action as ambient group. Restore the tag map. Compute these answers for all tag pairs on both sides and between them. Impose them by [diagonal](#1_basics/11_implicit::lem::diagonal). This aligns the weighted children since their single coordinate already identifies them.

**Nonabelian layer.** Use the symbols of [nonabelian](#1_basics/11_implicit::lem::nonabelian). In the enumerated case first align the marginals of the weighted symbols at every tag. Obtain a pair table by first trying tag transport and then enumerating the local image of the stabilizer of the tag on its symbol alphabet. For each successful permutation retain its lift and the full pointwise kernel on the alphabet.
These successes give the exact pair coset by [answer](1_model.md#1_basics/1_model::thm::answer). They act on the original permutation cover. Compress there, and apply [diagonal](#1_basics/11_implicit::lem::diagonal) to impose all the marginals. The resulting group transports the two occupied symbol sets at every tag. They have size at most $m$ per tag. In the graph case keep the tagged polynomial-size graph domains directly.

Now use one row per occupied child, giving its multiplicity as a row color. Add an explicit prefix indicator and encode each symbol either by its indicator on the occupied set at that tag or by its graph. Leave the columns of other prefixes blank. All columns are transported by the actual remaining group, and the rows may move freely within equal colors. Reject the cross if the counts per color differ, and otherwise start with an arbitrary color-preserving row bijection.
Use [rectangle](7_mixed.md#1_basics/7_mixed::thm::rectangle). Matching rows in full imposes all the symbols of one and the same child, hence identifies the child by [nonabelian](#1_basics/11_implicit::lem::nonabelian). The projected answer is exactly the weighted-list answer for this level, including the whole kernel on unused labels.

**Cost.** The number of types, levels, tags and pair computations is polynomial in $b+m+2$ apart from input reading. At every fixed level the domain of the final rectangle and those of the diagonal tests have size polynomial in $b+m+2$. The larger traversals of cost $(b+2)^{O(h)}$ are performed only for local comparisons.
Their full alphabets are removed before the width-dependent tests. Repeated levels act on the original domains with compressed generators and multiplicities no longer than the bit length of the total weight. Thus costs add over the levels, with the stated uniform bound. The empty list uses its total weight. Return both homogeneous comparisons if the cross fails. $\blacksquare$
