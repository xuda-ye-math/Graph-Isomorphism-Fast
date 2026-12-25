---
namespace: 4_matrix/5_dimension
imports:
  - 1_parameters.md
---

# Two decreasing quantities in a fixed representation

The matrix comparison used for the compact groups of [HJ](../references.md#references::ref::HJ) will have two kinds of restriction. Following [CL](../references.md#references::ref::CL), we use two decreasing quantities. Making a simple layer trivial reduces the dimension of nontrivial layers counted with multiplicity. Other restrictions can split a layer, identify two types or enlarge a commuting field. We detect these changes by sums of squared dimensions on distinct types, measured both over the prime field and over endomorphism fields.

---

<a id="4_matrix/5_dimension::def::layers"></a>`def::layers`

**Definition (Simple types).**
For a unital algebra $B\subseteq\operatorname{End}_{\mathbb F_p}Z$ with $n=\dim_{\mathbb F_p}Z>0$, take one representative $X_i$ of each type of simple layer of $Z$. Write

$$
 K_i=\operatorname{End}_B X_i,\quad
 f_i=[K_i:\mathbb F_p],\quad
 r_i=\dim_{K_i}X_i,\quad
 m_i=\dim_{\mathbb F_p}X_i=f_i r_i .
$$

We use the word type for the isomorphism class as a $B$-module. Its multiplicity in a composition series of $Z$ is denoted by $e_i$. The field assertion and independence of the series are proved below.

---

<a id="4_matrix/5_dimension::lem::algebra"></a>`lem::algebra` << [def::layers](#4_matrix/5_dimension::def::layers)

**Lemma (Simultaneous image).**
Each $K_i$ is a field. The multiplicities are independent of the series. Taking the simultaneous action on the distinct types gives

$$
 B/\mathfrak r=\prod_i\operatorname{End}_{K_i} X_i,\qquad
 \mathfrak r^n=0,\qquad
 \sum_i m_i\le n .
$$

The kernel $\mathfrak r$ is the largest nilpotent two-sided ideal. Any lift of a unit in the quotient is a unit. The description, including flags, fields, projections, ideal powers and lifts of matrix units, costs $p^{O(n)}(I+2)^{O(1)}$ deterministic bit operations from linear generators or algebra generators of $B$ of bit size $I$.

**Proof.**

1. **Flags.** Two simple submodules are identical or have direct sum. In the latter case compare flags starting with the two submodules by first going to that direct sum in either order and continuing by the same flag above it. Induction on dimension in the quotients by the two first submodules gives independence for arbitrary flags. Thus counting one copy of each type gives the asserted bound on the sum.

2. **The fields.** A nonzero endomorphism of a simple module has zero kernel and full image. For completeness let a finite division ring have center of order $q$ and dimension $a$ over that center. If $a>1$, the centralizer of each noncentral element has dimension a proper divisor $b$ of $a$, by taking a basis over this division subring. The class equation of the unit group then gives

   $$
             q^a-1=q-1+\sum_{\text{noncentral classes}}\frac{q^a-1}{q^b-1}.
   $$

   The value at $q$ of the $a$-th cyclotomic polynomial divides the left side and every term of the sum, by factoring $X^a-1$ and $X^b-1$ into the monic factors for exact orders. Those factors have integer coefficients by induction and monic division. Each primitive root $\xi$ of order $a$ has $|q-\xi|>q-1$, so the cyclotomic value exceeds $q-1$. This contradicts the equation and proves commutativity.

3. **Surjectivity.** Choose a $K_i$-basis in each $X_i$. Prescribe the images of their members in succession, using a single algebra element. Assuming earlier images are arbitrary, the changes at the next member obtainable by killing the earlier members form a submodule. If this submodule is zero, the last image is a $B$-linear function of the earlier images.

   Indeed addition and left multiplication of the prescribing algebra elements give the linearity and equivariance. A nonzero map between simple modules is an isomorphism. Hence this function uses only the earlier members of the same type, with coefficients in the endomorphism field. Evaluation at the identity contradicts independence. The submodule of changes therefore fills the next simple module, proving surjectivity.

4. **Kernel and construction.** Every kernel element lowers the flag, so $n$ factors suffice for zero. A nilpotent ideal kills every simple module, since otherwise its action on that module would be surjective as a span, remaining so under all powers. Thus the kernel is maximal among nilpotent ideals, and is invariant under all anti-automorphisms. A lifted inverse modulo this ideal gives both a left and a right inverse after finite geometric series corrections.

   Close generators under products and linear combinations until the span stops growing. On each successive quotient scan nonzero vectors and take a generated submodule of least dimension. It is simple since a proper nonzero submodule contains a vector with a smaller generated submodule. Solve linear systems for homomorphisms of layers, endomorphism fields and the simultaneous projection. A field obtained this way has at most $p^n$ elements.

   Bases and identifications can be computed by independence tests and a search over the images of a multiplicative generator. The multiplicative group of a finite field is cyclic since a finite abelian group has an element of order its exponent and the number of roots of a polynomial bounds its order in this case. The remaining operations on ideals and lifts are linear algebra in dimension at most $n^2$. $\blacksquare$

---

<a id="4_matrix/5_dimension::lem::restriction"></a>`lem::restriction` << [def::layers](#4_matrix/5_dimension::def::layers)

**Lemma (Keeping a commuting field).**
Suppose $X$ is one old simple type with dimensions $m=f r$ and endomorphism field $K$. For any unital subalgebra $B'\subseteq B$, with the same identity, write $Y$ for the distinct new types occurring in $X$ on restriction to $B'$. For any commuting field $F\subseteq\operatorname{End}_{B'} X$ containing the identity,

$$
                      \sum_Y m_Y\le m,\qquad \sum_Y r_Y\le\dim_F X .
$$

In particular $\sum_Y r_Y\le r$ by taking $F=K$. For a new type of multiplicity one on $X$, every field of endomorphisms commuting with $B'$ on $X$ and containing the identity embeds in $K_Y$.

**Proof.**
The first bound counts distinct types in a composition series. For the second, a chosen flag of $B'$-submodules need not be stable under the old scalar field. Put $g=[F:\mathbb F_p]$ and take a composition series for the algebra generated by $B'$ and $F$ on $X$. On each layer take a simple $B'$-submodule. Its translates by $F^\times$ span the layer by simplicity for the larger algebra. These translates are isomorphic as $B'$-modules, and each has intersection zero with the preceding sum or is already contained there. Hence the layer has the form $Y^a$ as a $B'$-module. The action of $F$ gives a unital embedding

$$
                      F\hookrightarrow\operatorname{Mat}_a(K_Y).
$$

This proves the last assertion when $Y$ has total multiplicity one. For arbitrary multiplicity the column space $K_Y^a$ is an $F$-space, so $a f_Y/g$ is a positive integer. The dimensions of the layer satisfy

$$
      \dim_F(Y^a)=\frac{\dim_{\mathbb F_p}(Y^a)}{g}
                   =\frac{a f_Y}{g}\, r_Y\ge r_Y .
$$

Summing over these $F$-stable layers and retaining each $Y$ just once proves the second inequality. $\blacksquare$

---

<a id="4_matrix/5_dimension::def::charges"></a>`def::charges` << [def::layers](#4_matrix/5_dimension::def::layers), [4_matrix/1_parameters::def::inputs](1_parameters.md#4_matrix/1_parameters::def::inputs)

**Definition (Fixed spaces and charges).**
For the original matrix input use

$$
            Z_p=\mathbb F_p\oplus V_p\oplus V_p^*
$$

with the ordinary form on the line and the symmetric evaluation pairing between the last two summands. The action is trivial on the line and inverse dual on the last summand. The resulting adjoint involution is denoted by $\#$. For a subgroup $G$ take $B_p(G)$ to be the prime-field linear span of its represented matrices on $Z_p$. It is a unital algebra closed under $\#$ since the group elements have $g^\#=g^{-1}$. The scalar on the distinguished line gives a homomorphism $\epsilon_p$ fixed by $\#$.

For such algebras or unital subalgebras on the same spaces, define the following quantities, with separate types for different primes.

$$
       \Psi=\sum_p \sum_{i\ne\epsilon_p}e_i m_i,\qquad
       \Phi=\sum_p\sum_i(m_i^2+r_i^2).
$$

Here $\epsilon_p$ in the first sum denotes the type of the distinguished line. The distinction uses the actual line even when some former nontrivial types restrict to it. If two distinct old types restrict to the same simple module, their two contributions to $\Phi$ become one. In $\Psi$, each nontrivial copy still contributes its prime dimension.

---

<a id="4_matrix/5_dimension::cor::decreasing"></a>`cor::decreasing` << [def::charges](#4_matrix/5_dimension::def::charges)

**Corollary (Monotonicity).**
One has $\Psi\le M$ and $\Phi\le 2M^2$. Both quantities are nonincreasing along every descending chain of unital subalgebras of the indicated algebras, in particular along arbitrary subgroup restrictions in the original input.

**Proof.**
The bounds follow by summing prime dimensions. An old layer is refined by taking a new composition series on it. An old copy of the distinguished type remains such a copy, proving monotonicity of $\Psi$. For $\Phi$ apply [restriction](#4_matrix/5_dimension::lem::restriction) separately below each old type. The sum of squares of nonnegative numbers is at most the square of their sum. New types arising under different old ones are then counted only once. $\blacksquare$
