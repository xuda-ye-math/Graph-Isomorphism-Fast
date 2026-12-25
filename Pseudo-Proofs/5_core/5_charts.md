---
namespace: 5_core/5_charts
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../1_basics/4_classical.md
  - ../1_basics/6_primitive.md
  - ../4_matrix/2_geometry.md
---

# Classical charts and small outer supplements

We turn to the nonalternating recursion of [HJ](../references.md#references::ref::HJ). The group on the string may have very large order. We want to move the large simple factors out of a normal kernel while controlling the order of the quotient. In a layer containing a product of simple groups we call a single factor an **axis**. Its **chart** records the actual conjugation maps of that factor, with a classical model and a small faithful permutation action.

One comparison can remember a whole chart in the quotient. A second operation restricts the charts of an entire layer to small subgroups. We need these subgroups to meet every outer class so that restrictions can be obtained by correcting with inner maps. We also need an absolute exponent in their size bound, to keep the number of arguments in the literal tests bounded. In orthogonal type the correction will leave at most four dimensions to enumerate.

---

<a id="5_core/5_charts::def::high"></a>`def::high` << [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts), [1_basics/4_classical::def::models](../1_basics/4_classical.md#1_basics/4_classical::def::models)

**Definition (High simple sections).**
Fix a retained faithful set $X$ of size at most $2^{Ak}$, with $A$ constant, and an inherited alternating section bound $2^{\eta k}$. In the recursion use $\eta\le u\le1$ and set

$$
                         \lambda=D_{\rm cut}u^2k^2 .
$$

Call a simple group high if it is nonabelian, nonalternating and has log order greater than $\lambda$. Low groups at this cutoff have no such section and meet the alternating bound. Here $k$ is larger than a sufficiently high fixed polynomial in $2+1/u$, with constants allowed to depend on $A$. All domains called retained have size at most $2^{O_A(k)}$, with a fixed degree coefficient. A classical chart uses the parameter $q=p^f$, with matrix field of size $q^2$ in unitary type and $q$ otherwise. Write $\mu(S)$ for the least proper subgroup index of a nonabelian simple group $S$.

---

<a id="5_core/5_charts::lem::sizes"></a>`lem::sizes` << [def::high](#5_core/5_charts::def::high)

**Lemma (Hereditary test and scales).**
Under the alternating bound, lowness is equivalent to the absence of high composition factors. It is closed under sections and extensions. A high simple section $S$ of a retained action has a computable large classical chart, and

$$
 \mu(S)> 2^{uk},\qquad
 \log|S|=O_A(k^2),\qquad
 d\log q=O_A(k),\qquad d\gg_A u^2 k,\qquad
 \log q=O_A(u^{-2})
$$

for its natural dimension $d$. Its order exceeds any needed fixed power of the retained degree, and its minimum index exceeds any fixed constant. The tests, charts and lifts are obtained in polynomial time in retained sizes.

**Proof.**
Intersect a composition series with a subgroup surjecting onto a simple section and take images. Each image is subnormal in the simple group and thus trivial or full. The transition shows the section comes from one composition factor. A nonalternating factor below cutoff cannot supply a larger simple group by order.

In an alternating group on $a\le2^{\eta k}$ letters any nonabelian simple section has minimum degree at most $a$ by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). If nonalternating its log order is at most $D_{\rm cut}(\log a)^2\le\lambda$ by [cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts). This proves the test. The same argument on a kernel and quotient proves extension closure, and transitivity of sections gives section closure.

For the bounds use [minimum](../1_basics/4_classical.md#1_basics/4_classical::lem::minimum) and [replacement](../1_basics/4_classical.md#1_basics/4_classical::lem::replacement). In a high section the minimum degree bound follows from $\log|S|\le D_{\rm cut}(\log\mu(S))^2$. A faithful representation of retained degree exists by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). Thus the upper bounds on log order and $d\log q$ hold.

Since $\lambda\gg_A k$ by an arbitrarily large factor at the polynomial threshold, the enumeration alternative is excluded. Now $d^2\log q\ge\frac12\log|S|$ gives both remaining estimates. All operations are those on the retained covers and the indicated natural charts. $\blacksquare$

---

<a id="5_core/5_charts::lem::probe"></a>`lem::probe` << [1_basics/1_model::def::sections](../1_basics/1_model.md#1_basics/1_model::def::sections)

**Lemma (Six-point probe).**
Suppose $S$ is nonabelian simple with a faithful action on $Z$, and $S\le F\le\operatorname{Aut}(S)$ acts compatibly on $Z$, identifying $S$ with its inner group. If $P\le F$ has six-tuple orbits containing every $S$-orbit, then $S\le P$. In particular no proper subgroup of $S$ has its six-orbits. Even the unlabeled partition into six-orbits of a nontrivial proper subgroup of $S$ is not preserved by $S$.

**Proof.**
Take any nontrivial $S$-orbit $\Delta$. An element of $P$ matching a tuple there within $\Delta$ stabilizes $\Delta$ since it permutes the $S$-orbits. Hence every $S$-move on a six-tuple in $\Delta$ is matched by $P_\Delta$. In particular $P_\Delta$ and $D=\langle S,P_\Delta\rangle$ have the same six-orbits there. Take a nontrivial primitive quotient of $\Delta$ under $D$, using a maximal proper invariant equivalence.

Its kernel misses $S$ by transitivity, hence intersects $S$ trivially and centralizes $S$. In $\operatorname{Aut}(S)$ the centralizer of the inner group is trivial, since commuting with all conjugations means fixing all elements. Thus this quotient action is faithful and its unique minimal normal subgroup is $S$.

Equality of six-orbits passes to the primitive quotient by taking images. The induced $P_\Delta$ is primitive as well, since its invariant equivalences would be unions of the same pair orbits. Apply [closure](../1_basics/6_primitive.md#1_basics/6_primitive::lem::closure) to obtain the same socle. Therefore $P$ contains $S$. Finally, if $S$ preserved the orbit partition for a nontrivial proper subgroup, its kernel on the parts would contain that subgroup, hence all of $S$ by simplicity. This would imply equality of six-orbits, just excluded. $\blacksquare$

---

<a id="5_core/5_charts::lem::short_support"></a>`lem::short_support` << [1_basics/4_classical::def::models](../1_basics/4_classical.md#1_basics/4_classical::def::models), [4_matrix/2_geometry::def::roots](../4_matrix/2_geometry.md#4_matrix/2_geometry::def::roots)

**Lemma (Orthogonal correction off four dimensions).**
Suppose a quadratic space with nondegenerate polar form has sufficiently large dimension. Fix a hyperbolic splitting and put $V_0$ equal to the orthogonal sum of the last hyperbolic plane and the anisotropic remainder. Then $\dim V_0\le4$. Any ordered hyperbolic frame of length equal to the number of pairs outside $V_0$ can be carried to those prescribed pairs by an element of $\Omega(V)$.

**Proof.**
Use [partners](../4_matrix/2_geometry.md#4_matrix/2_geometry::lem::partners) on all but the last plane. By [natural](../4_matrix/2_geometry.md#4_matrix/2_geometry::lem::natural) the elementary group in this case is precisely $\Omega(V)$. The anisotropic remainder has dimension at most two by [split](../4_matrix/2_geometry.md#4_matrix/2_geometry::lem::split). $\blacksquare$

---

<a id="5_core/5_charts::lem::supplement"></a>`lem::supplement` << [def::high](#5_core/5_charts::def::high), [1_basics/4_classical::def::models](../1_basics/4_classical.md#1_basics/4_classical::def::models)

**Lemma (A small supplement in the actual charts).**
For a high simple section $S$ in its classical chart and a supplied $S\le F\le\operatorname{Aut}(S)$ containing all inner automorphisms there is a constructible $W\le F$ with

$$
                         SW=F,\qquad |W|\le q^{12}.
$$

One may first use the full automorphism group, then restrict to $F$. Given a nontrivial proper subgroup of $S$ of retained index, the construction uses only retained permutation actions and gives actual inner corrections to every attained outer class.

**Proof.**

1. **Ambient automorphisms.** By the classical automorphism theorem of [ClassicalAut](../references.md#references::ref::ClassicalAut), in these dimensions the automorphisms are induced by semilinear similarities, with inverse transpose adjoined in linear type. The exceptional symplectic dimension four and orthogonal dimension eight do not occur by [sizes](#5_core/5_charts::lem::sizes). We construct a subgroup of these automorphisms meeting all inner cosets.

2. **Linear, unitary and symplectic types.** In linear type use all diagonal matrices with just the first entry free and nonzero, field maps, and inverse transpose. The latter two operations normalize this diagonal group, and the determinant accounts for every coset of the special linear group in the linear group. This costs at most $2f(q-1)$ elements. In a unitary orthonormal basis use first entries of norm one, together with all field maps of the matrix field.

   A linear similarity can be divided by a scalar of its multiplier norm, leaving an isometry. Determinants of isometries have norm one. Thus this group of at most $2f(q+1)$ maps suffices. The basis and the norm assertion use [split](../4_matrix/2_geometry.md#4_matrix/2_geometry::lem::split). In symplectic type take all multipliers on one hyperbolic half and the field maps in that basis. After removing the multiplier a linear similarity is symplectic. This construction uses at most $f(q-1)$ maps.

3. **Orthogonal type.** Use $V_0$ of [short_support](#5_core/5_charts::lem::short_support). In the semilinear similarity group take all elements preserving $V_0$ and satisfying

   $$
                  e_i\mapsto e_i,\qquad h_i\mapsto \lambda_0 h_i
   $$

   on the remaining prescribed pairs, where $\lambda_0$ is the multiplier of the element. This is a subgroup by composition of semilinear similarities. Given any such similarity of the whole space, the images of those pairs with second vectors divided by its multiplier form an ordered hyperbolic frame. By [short_support](#5_core/5_charts::lem::short_support) a left correction in the natural perfect group brings it to the prescribed frame.

   The corrected similarity preserves the perpendicular complement $V_0$. This proves coverage, without needing to select a particular multiplier in advance. Fix the field automorphism and multiplier, with at most $f(q-1)$ choices. Write $d_0=\dim V_0\le4$. After $j$ independent basis images in $V_0$ have been chosen, their prescribed polar pairings with the next one impose $j$ independent linear equations by nondegeneracy. Thus before checking the quadratic values the number of possible independent lists is at most

   $$
        \prod_{j=0}^{d_0-1} q^{d_0-j}=q^{d_0(d_0+1)/2}\le q^{10}.
   $$

   Enumerate these lists by successive linear systems. Test the similarity law on the basis, quadratic values and polar pairings. These determine the form on all vectors. All three bounds in step 2 and this bound are at most $q^{12}$.

4. **Actual subgroup and computations.** Denote the full supplement just constructed by $W_0$. Its elements are given on the simple group generators via the classical model and the maps of [replacement](../1_basics/4_classical.md#1_basics/4_classical::lem::replacement). Take $W=W_0\cap F$. For any $f_0\in F$ some $w\in W_0$ differs from $f_0$ by an inner map. Since $F$ contains the inner group, this $w$ belongs to $F$. This proves $SW=F$.

   Close a supplied nontrivial proper subgroup under inner conjugation and the listed automorphisms. This orbit has size at most its subgroup index times $|W_0|$, a retained degree by [sizes](#5_core/5_charts::lem::sizes). It is faithful since a nontrivial proper subgroup of $S$ is not normal, and a normal kernel missing $S$ centralizes it. All needed automorphism maps on this action are computed on subgroup generators.

   Test equality by membership and construct the $F$-action there by its supplied generators. Enumerate the small $W_0$ and test membership in $F$ and agreement modulo inners by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). A word on inner generators supplies the actual correcting element of $S$. This uses no regular permutation action of $S$. $\blacksquare$
