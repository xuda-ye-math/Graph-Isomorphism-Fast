---
namespace: 4_matrix/18_readings
imports:
  - ../1_basics/2_groups.md
  - 16_corrections.md
  - 2_geometry.md
  - 4_cosets.md
---

# Reading a quotient cocycle on one short orbit

At the end of a fiber reduction in the compact comparison of [HJ](../references.md#references::ref::HJ), the nilpotent kernel may fix all current positions and still add corrections. Following [CL](../references.md#references::ref::CL), we quotient by the resulting small linear space. Two cases remain. If the target is fixed modulo this space by the elementary product, the small index of that product suffices for an exact answer. Otherwise we need a nonconstant witness with few coordinates. We will read the quotient cocycle by a linear functional of small orbit, with no assumption on the characteristic of the representation of the large factors on this space.

---

<a id="4_matrix/18_readings::lem::product"></a>`lem::product`

**Lemma (Commuting perfect groups).**
For $l\ge1$ let $B_1,\ldots,B_l$ be perfect groups with pairwise commuting actions on a vector space $W$ of dimension less than $2^l$ over any field. For $b_i\in B_i$ one has

$$
                        (b_1-1)\cdots(b_l-1) W=0 .
$$

**Proof.**
For a $B_i$-invariant space $U$ put $D_i U=\sum_{b\in B_i}(b-1)U$. This preserves invariance under $B_i$ and the other factors preserving $U$. On spaces invariant under both factors, $D_i,D_j$ commute. Also $D_i^2 U=D_i U$. Indeed $B_i$ acts trivially on the subspace $D_i U/D_i^2 U$ of $U/D_i^2 U$ and on the corresponding quotient. On $U/D_i^2 U$ the changes $b-1$ have pairwise zero products, so the action is abelian and hence trivial by perfectness.

Prove by induction that $D_1\cdots D_l W\ne0$ implies $\dim W\ge2^l$. This holds for one group since any action on a line is abelian. Extend scalars to an algebraic closure. Put $U=D_1\cdots D_l W$ and take a nonzero simple quotient $V$ of $U$ for the joint action. By idempotence $D_i U=U$ and hence $D_i V=V$ for all $i$.

Some $b\in B_1$ acts by a nonscalar matrix on $V$ by perfectness. Choose an eigenvalue $\lambda$. The kernel and image of $b-\lambda$ are nonzero spaces invariant under $B_2,\ldots,B_l$. On either such space $Y$ we have

$$
          D_2\cdots D_l Y\ne0.
$$

Otherwise the same product would vanish on every $B_1$-translate of $Y$ by commutation. These translates span $V$ by simplicity, contrary to $D_i V=V$ for all $i$. By induction the kernel and image each have dimension at least $2^{l-1}$. Their dimensions sum to $\dim V$, as required. $\blacksquare$

---

<a id="4_matrix/18_readings::def::quotient"></a>`def::quotient` << [4_matrix/16_corrections::def::table](16_corrections.md#4_matrix/16_corrections::def::table)

**Definition (Cocycles on fixed positions).**
Suppose $N$ fixes the current positions $\Omega$ pointwise in a corrected table. Let $B_0=\mathbb F_s^\Omega$ have its ordinary linear permutation action, factoring through $Q$. For any table $v$ put

$$
           z_v(\gamma)=\gamma\cdot v-v,\qquad
           z_v(\gamma\beta)=z_v(\gamma)+\gamma z_v(\beta),
$$

where the dot uses the correction and the action on the right is linear. On $N$ this is an additive homomorphism independent of $v$, with image $W\le B_0$ of dimension at most $H$. It is invariant under $Q$ by conjugation. The target and source maps induce cocycles $z,z'$ on $Q$ in $B_0/W$, respectively. Evaluation uses any lift.

Use the dual action $(t\mu)(y)=\mu(t^{-1}y)$ on linear functionals. An actual match projecting to $t$ necessarily satisfies

$$
                         z(tat^{-1})=t z'(a) \qquad (a\in Q).
$$

Indeed, if $\gamma$ is the match and $\beta$ lifts $a$, then

$$
\begin{aligned}
  (\gamma\beta\gamma^{-1})\cdot v_{\mathrm t}-v_{\mathrm t}
       &=\gamma\cdot(\beta\cdot v_{\mathrm s})-\gamma\cdot v_{\mathrm s}\\
       &=\gamma(\beta\cdot v_{\mathrm s}-v_{\mathrm s}).
\end{aligned}
$$

The second line uses only the linear action, since both corrections from $\gamma$ cancel. Pass to the quotient by $W$.

---

<a id="4_matrix/18_readings::lem::exact"></a>`lem::exact` << [def::quotient](#4_matrix/18_readings::def::quotient)

**Lemma (Vanishing on the elementary product).**
Suppose $z|_E=0$. The corrected comparison can be solved exactly with target stabilizer mapping onto a group containing $E$. The deterministic bit cost is $2^{O(LM)}$ times a fixed polynomial in the group and corrected action descriptions.

**Proof.**
The cocycle $z$ is constant on cosets of $E$ and has values fixed by $E$, since $z(ae)=z(a)$ and $z(ea)=e z(a)$ for $e\in E$, with $E$ normal. Put $\bar h=v_{\mathrm s}-v_{\mathrm t}$ modulo $W$. The required equation in the quotient is

$$
                             z(t)+t\bar h=0.
$$

Since $z(t)$ is fixed by $E$ and $t$ normalizes $E$, the equation implies $\bar h$ is fixed by $E$. Test this first. If the test passes, both terms depend only on $tE$. It suffices to traverse $Q/E$, whose size is at most $2^{O(LM)}$ by [elementary](2_geometry.md#4_matrix/2_geometry::lem::elementary). Lift any success. Its error is in $W$ and can be canceled by multiplying on the left by a member of $N$. This uses a basis from the images of kernel generators and linear equations, realizing the additive correction by products of their powers.

For the target against itself perform the same test with $\bar h=0$. Lift and correct one element for each successful quotient coset and every generator of $E$. Together with the kernel in $N$ of the additive map, found by its action on $\Omega\times\mathbb F_s$, these generate the full target stabilizer by their images and kernel. Thus the whole cross-coset is known when nonempty. All group operations use [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). The argument also applies to an empty product of factors. $\blacksquare$

---

<a id="4_matrix/18_readings::lem::small_orbit"></a>`lem::small_orbit` << [def::quotient](#4_matrix/18_readings::def::quotient)

**Lemma (A dual vector with a short orbit).**
Assume $H\le M^3+1$ and take a nonzero $Q$-invariant subspace $Z\le B_0/W$. There is a computable nonzero $\lambda\in Z^*$ with

$$
           \log|Q\lambda|\le\log(2+|\Omega|)+O(LM(l+1)),
                         \qquad l=\lceil\log(H+1)\rceil .
$$

The time for finding it and traversing the orbit is $2^{O(LM(l+1))}$ times a polynomial in the current explicit sizes.

**Proof.**

1. **Small groups on disjoint supports.** A block in a linear factor consists of three independent vectors and three dual vectors with identity matrix of cross pairings. Use the common kernel of the dual vectors for the complement. In a form factor take three hyperbolic pairs with their orthogonal complement.

   In each case take the special linear group on the three indicated vectors, with the required inverse dual or inverse adjoint on partners, fixing the complement. It is perfect by the elementary commutator calculation and is in $E$. Every short root occurs in such a block by [elementary](2_geometry.md#4_matrix/2_geometry::lem::elementary) and completion of its defining vectors. These choices include arbitrary adapted bases in even-characteristic symplectic spaces.

   Call blocks disjoint if in different factors or each lies in the specified complement of the other, imposing the dual condition as well in the linear case. Their groups commute. Enumerate up to $l$ disjoint blocks with an element $b_i$ in each group, keeping the supporting frames in the enumeration. Each needs only a bounded number of vectors and field parameters.

2. **A nonzero coordinate.** For each length-$l$ choice put $T=\prod_i(b_i-1)$. By [product](#4_matrix/18_readings::lem::product), $TW=0$ since $2^l>H$. Thus $T$ gives a map $B_0/W\to B_0$. If it is nonzero on $Z$, choose a position $x$ giving a nonzero functional $\lambda(z)=(T\widetilde z)(x)$ there, for any lift $\widetilde z\in B_0$ of $z$. For $g\in Q$ one has

   $$
           (g\lambda)(z)=((gTg^{-1})\widetilde z)(gx).
   $$

   The translates are determined by the images of $x$ and of the chosen blocks with their elements. This gives the asserted orbit bound.

3. **A fixed complement.** Otherwise every such product on $Z$ vanishes after projecting to the quotient. Every length-$l$ product also vanishes on $Z^*$ by replacing the elements with their inverses and transposing in reverse order. Choose a longest product of this kind acting nontrivially on $Z^*$ among lengths at most $l$, allowing the empty product. Its length is less than $l$. Take any nonzero $\lambda$ in its image. Every group on a block disjoint from the chosen ones fixes $\lambda$, since otherwise one more factor would give a nonzero product.

   The complements have lost at most $6l=o(M/D)$ dimensions in each factor. Every short root there still lies in an available three-index block, so the product of the elementary groups on those complements fixes $\lambda$. The stabilizer in $Q$ of the chosen ordered frames acts in the product of the full groups on the complements.

   By [elementary](2_geometry.md#4_matrix/2_geometry::lem::elementary) its index over the elementary product there is at most $2^{O(LM)}$. Counting choices of frames proves the orbit bound also in this case. The enumeration, linear tests, and subsequent orbit traversal use polynomial work in the indicated bounds. $\blacksquare$

---

<a id="4_matrix/18_readings::lem::reading"></a>`lem::reading` << [def::quotient](#4_matrix/18_readings::def::quotient), [4_matrix/4_cosets::def::tuples](4_cosets.md#4_matrix/4_cosets::def::tuples)

**Lemma (A necessary noninvariant table).**
Suppose $z|_E\ne0$, $H\le M^3+1$ and $\log(2+|\Omega|)\le M^{8/5}$. In deterministic time $2^{O(LMw)}$ times a polynomial in the explicit sizes one can reject or obtain two named vector tables of arity at most $t_0/10$, necessarily matched by the projection of every solution, with the target not invariant under $E$.

**Proof.**

1. **Read the cocycle.** Compute

   $$
                      Z=\operatorname{span}_{\mathbb F_s} Q\,z(E)
   $$

   by linear closure of values on elementary generators under $Q$, sufficient by the cocycle identity. The corresponding source space must agree by [quotient](#4_matrix/18_readings::def::quotient) and normality of $E$. Reject if it does not. Use $\lambda$ of [small_orbit](#4_matrix/18_readings::lem::small_orbit). For each short root $u$ of one factor and $\mu\in Q\lambda$ record target and source colors

   $$
                              \mu(z(u)),\qquad\mu(z'(u)).
   $$

   A projected match $t$ moves a position $(u,\mu)$ to $(tut^{-1},t\mu)$. The set of positions is closed under this action. By [quotient](#4_matrix/18_readings::def::quotient) the color there is $(t\mu)(t z'(u))=\mu(z'(u))$, proving the necessary match.

2. **Noninvariance.** If $E$ preserved the target, compare the position with its image under $t\in E$. By

   $$
                    z(tut^{-1})=t z(u)+(1-tut^{-1}) z(t)
   $$

   we get $\mu((1-u)t^{-1} z(t))=0$. Since $t^{-1}z(t)=-z(t^{-1})$, this gives $\mu((u-1)z(t))=0$ for every $t\in E$ and every root $u$. Expanding a product minus one and translating the functional within its listed orbit gives the same identity for every $u\in E$. The cocycle law now makes $\mu\circ z|_E$ additive, hence zero by perfectness. As this holds on the whole orbit of $\lambda$, the latter annihilates $Z$, contrary to construction.

3. **Short arguments.** Choose a $Q$-orbit of these positions witnessing noninvariance. Its log size is at most $M^{8/5}+O(LM(l+1))=O(M^{8/5})$ by [small_orbit](#4_matrix/18_readings::lem::small_orbit) and the vector descriptions of roots. This is $o(f_i r_i^2)$ uniformly in the factors. In [vector_reading](4_cosets.md#4_matrix/4_cosets::lem::vector_reading) the deletion costs are therefore

   $$
         h_i=O(1+D M^{3/5}),\qquad
         \sum_i h_i=O(D+D^2 M^{3/5})=o(t_0).
   $$

   There are at most $D$ refinements. Thus the resulting arity is at most $t_0/10$ for sufficiently large $M$. The frame enumeration cost has logarithm $O(LM(1+D M^{3/5}))=O(LMw)$, apart from polynomial factors in explicit sizes. This proves the desired bounds and preserves noninvariance by [vector_reading](4_cosets.md#4_matrix/4_cosets::lem::vector_reading). $\blacksquare$
