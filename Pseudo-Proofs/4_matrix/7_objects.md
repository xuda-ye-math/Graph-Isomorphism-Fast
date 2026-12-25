---
namespace: 4_matrix/7_objects
imports:
  - ../1_basics/2_groups.md
  - 1_parameters.md
  - 2_geometry.md
  - 5_dimension.md
  - 6_adjoint.md
---

# Transport and cost of a single object

For the compact comparison in [HJ](../references.md#references::ref::HJ) the geometric targets of the matrix method of [CL](../references.md#references::ref::CL) can be treated in the original matrix representation. The number of proposed preimages and the cost of one transporter will be separate bounds. Here we handle a prescribed source and target. Linear conditions in the matrix algebra determine a space of possible maps. Within this space the polar isometry condition reduces to a single equation with involution in each characteristic.<sup>[adjoint](6_adjoint.md#4_matrix/6_adjoint::def::adjoint)</sup>

---

<a id="4_matrix/7_objects::def::setup"></a>`def::setup` << [4_matrix/5_dimension::def::charges](5_dimension.md#4_matrix/5_dimension::def::charges), [4_matrix/2_geometry::def::factors](2_geometry.md#4_matrix/2_geometry::def::factors), [4_matrix/1_parameters::def::scale](1_parameters.md#4_matrix/1_parameters::def::scale)

**Definition (Large directions).**
Fix the algebras in the charged representation. For each prime let the nontrivial distinct types be precisely the directions $X_i$ of a product of full classical groups $P$, with the involution induced by $\#$ on the quotient as in [quotient](6_adjoint.md#4_matrix/6_adjoint::lem::quotient). Use the field $K_i$ from the type, and $p_i$ for its characteristic.

Assume $r_i>M/D$ for every direction. In particular the number of directions and every $f_i$ are at most $D$. In characteristic two a self-paired direction has a Hermitian form for nontrivial involution on the field. For trivial involution on the field require an alternating form, possibly with a specified quadratic refinement. On two exchanged directions take the common field by the identification from the involution. Write $E$ for the elementary product.

For transport in $P$, allow point lists and subspaces in finite direct sums of directions in one characteristic per constraint. Subspaces are over the prime field. Repetitions of the same direction use the same matrix. Graphs of prime-linear maps are subspaces. On an alternating direction in characteristic two also allow transport of specified quadratic refinements with that polar form.

---

<a id="4_matrix/7_objects::thm::transporter"></a>`thm::transporter` << [def::setup](#4_matrix/7_objects::def::setup)

**Theorem (Full transporter for proposed objects).**
Given pairs of such objects and a generated $Q\le P$, one can find the complete transporter in $Q$, in deterministic bit time

$$
       2^{O(LM)}(I+2)^{O(1)} [P:Q]^{O(1)} .
$$

Here $I$ includes all supplied pairs, direction data and generators of $Q$. The index factor is absorbed in the exponential when $Q$ contains $E$.

**Proof.**

1. **Polar conditions.** First work in each characteristic separately and keep only polar conditions in place of quadratic forms. Check all dimensions and direction labels. On the sum of one line and one copy of each direction of this characteristic form

   $$
          A=\mathbb F_p\times\prod_{p_i=p}\operatorname{End}_{K_i}X_i.
   $$

   Use its adjoint $*$, identity on the extra line and the prescribed adjoints and transpose exchanges on directions. Let $\epsilon$ be projection to the line. The full polar group in this characteristic consists of $T$ with $T^*T=1$ and $\epsilon(T)=1$.

   Form the subalgebra $B$ of $a\in A$ requiring both $a$ and $a^*$ to preserve all target subspaces by containment and to act on each target point as $\epsilon(a)$. It is unital and $*$-closed. In a second linear space $X$ require $a$ to send source subspaces into target subspaces, $a^*$ to send target subspaces into source subspaces, and

   $$
                a z_s=\epsilon(a) z_t,\qquad
                a^* z_t=\epsilon(a) z_s
   $$

   for paired points. These are linear equations with $B X\subseteq X$. For any genuine polar transporter $T$, one has $X=BT$. Indeed $BT\subseteq X$ and for $a\in X$ both $aT^{-1}$ and $(aT^{-1})^*=Ta^*$ satisfy the target conditions. Thus $a=(aT^{-1})T\in BT$. Conversely a member of $X$ with the two unit conditions is a transporter by invertibility and the dimension tests.

2. **An invertible generator.** Put $\mathfrak r=\operatorname{rad}B$ by [algebra](5_dimension.md#4_matrix/5_dimension::lem::algebra). Under $X=BT$, the quotient $X/\mathfrak r X$ is a left regular module of $B/\mathfrak r$. In a component $\operatorname{Mat}_r(K)$ of this latter algebra, the image of $E_{11}$ must therefore be of dimension $r$ over $K$. Test this and choose a basis $b_t$ there.

   The sum $\sum_t E_{t1} b_t$ generates this component, since acting by $E_{1t}$ reads back $b_t$. Add these sums over components and lift to $a_0\in X$. Given a genuine $T$ the factorization $a_0=cT$ now has $c$ a unit, since it generates the regular module modulo $\mathfrak r$ and units lift. Thus one may test without loss that

   $$
              a_0\text{ is a unit},\qquad
              X=B a_0,\qquad a_0a_0^*\in B.
   $$

   Inverses of invertible elements in a finite unital matrix algebra remain in the algebra, by finite multiplicative order.

3. **Equation and scalar.** The isometries $T=u a_0$ inside $X$ now correspond exactly to

   $$
                          u^* u=(a_0 a_0^*)^{-1}\qquad (u\in B^\times).
   $$

   This follows by multiplying $a_0^*u^*u a_0=1$ on both sides by the corresponding inverse factors. Solve by [lift](6_adjoint.md#4_matrix/6_adjoint::thm::lift) and put the stabilizer on the left.

   Here $\epsilon(T)^2=1$. Apply the homomorphism $T\mapsto\epsilon(T)^{-1}T$ of the isometry group to the representative and left group generators. Scaling preserves $X$, and this normalization fixes every solution with scalar one. Thus the image is exactly the required coset. Each surviving match is genuine and for any two matches $T_1,T_2$ the element $T_1T_2^{-1}$ stabilizes the target. Conversely all target stabilizers multiply any match to another one, proving completeness. Take the product over characteristics.

4. **Refinements and index.** In odd characteristic the polar form determines the quadratic form. In characteristic two the difference of refinements with this polar form is the square of a linear functional, by additivity and taking square roots. There are as many refinements as vectors. Impose the required pairs, including preservation of refinements already in $P$, one at a time by orbit and point stabilizer computations with $g\cdot F=F\circ g^{-1}$. Translate each source by the representative already obtained.

   For the remaining coset $A_t x\subseteq P$ seek $a\in A_t$ sending $xQ$ to $Q$. Traverse this orbit of size at most $[P:Q]$ using $Q$-membership. On success return $(A_t\cap Q)ax$ with the stabilizer from this traversal. Use [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations) on paired actions throughout, compressing to the original vector actions at each stage.

   The dimensions in the algebra computation count each direction only once. Repeated occurrences just enlarge the linear systems by a polynomial in the input. Self-comparisons on both sides can be performed separately. Finally [elementary](2_geometry.md#4_matrix/2_geometry::lem::elementary) bounds $\log[P:E]$ by $O(\sum_i f_i\log p_i)=O(LM)$. $\blacksquare$

---

<a id="4_matrix/7_objects::def::paid"></a>`def::paid` << [def::setup](#4_matrix/7_objects::def::setup)

**Definition (Objects with a dimension parameter).**
For an integer $1\le h\le\lfloor M/(3D)\rfloor$ take one of the following in a single characteristic.

- An ordered list in one direction with prime-field rank at least $h$.
- A prime-field subspace of a direction with dimension and codimension at least $h$.
- The graph of a prime-linear isomorphism between distinct directions, or of a map $F$ on one direction $X_i$ for which $K_i[F]$ is a field strictly larger than $K_i$ in the endomorphism algebra over the prime field.

For such an object $O$ write $B[O]$ for the original algebras restricted in the indicated characteristic by the linear conditions for the target subalgebra in [transporter](#4_matrix/7_objects::thm::transporter), using the actions on the corresponding layers, $\epsilon_p$ and $\#$. This is unital. It contains the span of any restricted group whose induced action stabilizes $O$.

---

<a id="4_matrix/7_objects::lem::drop"></a>`lem::drop` << [def::paid](#4_matrix/7_objects::def::paid), [4_matrix/5_dimension::def::charges](5_dimension.md#4_matrix/5_dimension::def::charges)

**Lemma (Cost of imposing the object).**
For every object as just specified,

$$
                   \Phi(B)-\Phi(B[O])\ge \frac{Mh}{2D}.
$$

This remains a lower bound for the decrease to any further unital restriction.

**Proof.**
By the proof of [decreasing](5_dimension.md#4_matrix/5_dimension::cor::decreasing) we can count a loss below a single old type or omit duplicate new types. Here $m_i\ge r_i>M/D\ge3h$.

A prescribed list spans at least $h$ dimensions made of scalar copies, leaving quotient dimension at most $m_i-h$. For a subspace both it and the quotient have dimension at most $m_i-h$. Thus in either case the distinct new types $Y$ below $i$ satisfy

$$
            \sum_Y m_Y^2\le(m_i-h)\sum_Y m_Y\le(m_i-h)m_i .
$$

For a graph between distinct directions $i,j$, preservation makes the restricted modules isomorphic. Every new type below $i$ occurs below $j$, so one can omit the whole old contribution $m_i^2+r_i^2$ before bounding the new sum by the old.

For a graph within one direction, the field $K_i[F]$ commutes with the restricted algebra. Apply [restriction](5_dimension.md#4_matrix/5_dimension::lem::restriction) to that field to get

$$
         \sum_Y r_Y^2\le\Bigl(\sum_Y r_Y\Bigr)^2
          \le\bigl(\dim_{K_i[F]}X_i\bigr)^2\le r_i^2/4.
$$

The three losses $m_i h$, $m_i^2+r_i^2$ and $3r_i^2/4$ exceed $Mh/(2D)$. Further restrictions use monotonicity. $\blacksquare$
