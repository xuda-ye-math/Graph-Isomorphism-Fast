---
namespace: 4_matrix/4_cosets
imports:
  - 2_geometry.md
  - 3_windows.md
---

# From a short orbit to vector arguments

The following reduction replaces a short orbit of the compact problem of [HJ](../references.md#references::ref::HJ) by tables on named vectors. A frame nearly specifies a point of the orbit, with a small abelian group of remaining choices. Recording the colors of these choices up to translation could hide a failure of invariance. Following [CL](../references.md#references::ref::CL), we record the colors at the point and a root translate using the same shift. This forces any hidden shifts to be homomorphisms from a perfect group.

---

<a id="4_matrix/4_cosets::def::tuples"></a>`def::tuples` << [4_matrix/2_geometry::def::factors](2_geometry.md#4_matrix/2_geometry::def::factors)

**Definition (Named table).**
Take a product $P=\prod_iP_i$ of full groups, with named directions and pairings as in [factors](2_geometry.md#4_matrix/2_geometry::def::factors). Write $E=\prod_i E_i$ for the product of their elementary subgroups. A named table assigns a color to every ordered tuple of vectors of designated direction types. Its arity is the tuple length.

A list of tables includes their names as part of the input. An element acts simultaneously on all arguments in its respective directions, fixing table names and colors. A restricted domain can be recorded by a separate membership bit and an arbitrary common entry outside that domain.

---

<a id="4_matrix/4_cosets::lem::vector_reading"></a>`lem::vector_reading` << [def::tuples](#4_matrix/4_cosets::def::tuples), [4_matrix/3_windows::def::supports](3_windows.md#4_matrix/3_windows::def::supports)

**Lemma (Vector readings of a coloring).**
Suppose $E\le Q\le P$ and an explicit $Q$-orbit $Qx$ has two colorings with the target not invariant under $E$. Write $r_i$ for the natural dimensions, $p_i^{f_i}$ for the field sizes and

$$
                a_i=\log_{p_i}|Qx|=o(f_i r_i^2)
$$

uniformly as $\min_i r_i\to\infty$. Put $h_i=O(1+a_i/(f_i r_i))$ for the deletion allowances in [support](3_windows.md#4_matrix/3_windows::thm::support).

There is a pair of named vector tables whose target is not invariant under $E$, with every original match in $Q$ still a match. Their arity is at most $2\sum_i h_i$ plus one argument for each required refinement and two additional arguments. They cost at most

$$
             2^{O(\sum_i f_i r_i(1+h_i)\log p_i)}
                       (I+2)^{O(1)}
$$

bit operations, where $I$ bounds the explicit input size.

**Proof.**

1. **A lifted action.** Applying [support](3_windows.md#4_matrix/3_windows::thm::support) to $E_i\cap Q_x$ gives a product $R$ of supported groups fixing $x$. Find the frames by increasing the number of deleted coordinates on each factor. Enumerate the indicated vectors and possible refinements, and test the actual root generators of each candidate complement at $x$. The complementary spaces come from linear equations. Test the type by [split](2_geometry.md#4_matrix/2_geometry::lem::split). This finds a suitable choice without making any assumption about compatibility of independently chosen coset representatives.

   Let $H$ stabilize the full frame data in $Q$. Then $A=H/R$ is abelian by [frame](3_windows.md#4_matrix/3_windows::lem::frame). Write $D=Q/H$ and $D'=Q/R$ for the left coset sets with the left $Q$-action.

   We have two $Q$-maps out of $D'$,

   $$
        D\longleftarrow D'\longrightarrow Qx,\qquad
        gH\longleftarrow gR\longmapsto gx .
   $$

   Pull a coloring back to $F$ on $D'$ along the second map. The fibers of the first are right $A$-torsors by $(gR)(hR)=ghR$, since $R$ is normal in $H$. This action commutes with the left $Q$-action. Only $R$ is required to fix $x$, so the coloring need not descend to $D$.

2. **Removing the abelian choices.** For $b\in D$, a short root $u$ on one factor, and a lift $d$ of $b$ to $D'$, record the following array up to a single common translation on its indices,

   $$
                 \big(F(da),F(uda)\big)_{a\in A}.
   $$

   The orbit of the array under translation is independent of $d$. The two entries use the same shift. For example, if $A$ has order two and each fiber has one red and one blue point, a single fiber up to translation always has the same record. The paired array also detects whether the root carries red to red. Transport of the original colors implies transport of these records, with conjugation on the roots.

   Suppose the records of the target were invariant under $E$. Let $A_b$ be the period subgroup of $a\mapsto F(da)$. The first entries give, in additive notation for the shift and for each $g\in E$,

   $$
         A_{gb}=A_b,\qquad
         F(gda)=F\big(d(a+\delta_g(b))\big),
                  \qquad \delta_g(b)\in A/A_b .
   $$

   The shift is unique modulo periods and, since $A$ is abelian, independent of $d$. The second entries compare the lifts $ud$ and $gud$ with the same shift, so $\delta_g(ub)=\delta_g(b)$ since $A_{ub}=A_b$. Roots generate $E$. On each $E$-orbit of $b$ the shifts are therefore constant in $b$.

   For $g,k\in E$, applying the two shift rules gives

   $$
            \delta_{gk}(b)=\delta_k(b)+\delta_g(kb)
                           =\delta_k(b)+\delta_g(b)\quad\text{in }A/A_b .
   $$

   Hence $g\mapsto\delta_g(b)$ is a homomorphism to an abelian group. It is zero by perfectness in [elementary](2_geometry.md#4_matrix/2_geometry::lem::elementary). This would make $F$ invariant under $E$, contradicting the target condition by surjectivity of $D'\to Qx$.

3. **Ordinary vectors only.** Use a bit indicating one record color whose target class is moved by $E$, with the same name on the source. Enumerate $D$ as the orbit of the frame data. For a general linear root use the vector and functional of [roots](2_geometry.md#4_matrix/2_geometry::def::roots), and for a form use the two root arguments there.

   All valid descriptions are used. Restrict to one factor name witnessing failure and set the indicator to zero on invalid descriptions and outside the orbit of the chosen frame. This enlarged domain still witnesses failure, because the descriptions are transported by every element of $Q$.

   A refinement variable on an even-characteristic symplectic direction can be converted to a vector variable by the matrix

   $$
           \left((-1)^{\operatorname{Tr}_{F/\mathbb F_2}(Q_0(v))}\right)_{Q_0,v}.
   $$

   Include every refinement as a row. There are as many rows as columns. The entrywise product of distinct rows is the sign of the absolute trace of the square of a nonzero linear functional. Since trace is invariant under squaring, its entries sum to zero by additive character orthogonality. This is an invertible matrix over the rationals and it intertwines the natural actions on refinements and vectors. Apply it in each such coordinate. The resulting integer values serve as ordinary colors and preserve both the necessary matches and the noninvariance.

4. **Cost.** The bounds in [frame](3_windows.md#4_matrix/3_windows::lem::frame) permit explicit orbit traversal, lifting the generators of the frame stabilizer and traversing its quotient by $R$. Membership in $R$ uses its generators on the natural spaces.

   Sorting over the common translations, traversing the indicated root arguments and carrying out the integer transforms all cost a fixed power of the sizes of these arrays. Transform entries need only the sum of the logarithms of the numbers of refinement choices plus a constant number of bits. These bounds give the stated time. $\blacksquare$
