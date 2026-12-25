---
namespace: 4_matrix/6_adjoint
imports:
  - ../1_basics/2_groups.md
  - 2_geometry.md
  - 5_dimension.md
---

# Exact lifting for algebras with an involution

To compare candidate subspaces in the compact algorithm of [HJ](../references.md#references::ref::HJ) we give the isometry computation from the matrix approach of [CL](../references.md#references::ref::CL). The algorithm may traverse $p^{O(n)}$ vectors for a space of prime dimension $n$. A radical layer of the algebra can have dimension near $n^2$, so enumerating all defects there could exhaust the budget. We remove the part correctable by a linear equation, then decompose the remaining obstruction into modules of dimension at most $n$.

---

<a id="4_matrix/6_adjoint::def::adjoint"></a>`def::adjoint` << [4_matrix/5_dimension::def::layers](5_dimension.md#4_matrix/5_dimension::def::layers)

**Definition (Equation in an algebra).**
Take a unital algebra $B\subseteq\operatorname{End}_{\mathbb F_p} Z$ of prime dimension at most $n^2$, where $n=\dim_{\mathbb F_p}Z\ge1$. It has an involutive anti-automorphism $a\mapsto a^*$ given on a basis. For a unit $b=b^*$ set

$$
              \mathcal U(b)=\{u\in B^\times:u^* u=b\}.
$$

Only in the equations for lifting we use the right action $c\cdot v=v^*cv$. Its corresponding left action uses $v^{-1}$. A nonempty answer is $u_* P$ where $P$ stabilizes $b$ under this right action, equivalently $(u_* P u_*^{-1})u_*$.

---

<a id="4_matrix/6_adjoint::lem::quotient"></a>`lem::quotient` << [def::adjoint](#4_matrix/6_adjoint::def::adjoint), [4_matrix/2_geometry::def::factors](2_geometry.md#4_matrix/2_geometry::def::factors)

**Lemma (Forms on the simple factors).**
In the simultaneous quotient of [algebra](5_dimension.md#4_matrix/5_dimension::lem::algebra), the involution either interchanges two simple factors by transposes or acts on one by the adjoint of a nondegenerate bilinear or Hermitian form, after compatible field and basis choices.

On the quotient, the equation for $\mathcal U(b)$, a representative and homogeneous generators on success can be computed in $p^{O(n)}(I+2)^{O(1)}$ deterministic bit operations for bit size $I$. The full homogeneous group at $1$ consists of independent general linear groups with inverse dual on their paired directions and independent form groups on the self-paired directions.

**Proof.**

1. **Involution.** The radical $\mathfrak r$ of [algebra](5_dimension.md#4_matrix/5_dimension::lem::algebra) is invariant, so the involution descends. It permutes the minimal central idempotents, identifying the fields in each interchange. After accounting for the action on centers, an anti-isomorphism followed by transpose is a linear matrix algebra isomorphism.

   Such an isomorphism is conjugation by a basis change. Indeed, for a nonzero vector in the image of the first diagonal matrix unit, the images of the matrix units $E_{i1}$ applied to it give independent basis vectors with the prescribed action, as multiplication by $E_{1i}$ shows. This puts an exchanged pair into transpose form in the two bases.

   On a fixed factor the formula and its square give

   $$
         a^*=D^{-1}\bar a^{\mathsf T} D,\qquad
         \bar D^{\mathsf T}=cD,\qquad c\bar c=1 .
   $$

   The bar has order dividing two. For a nonidentity bar choose $d/\bar d=c$ by cyclicity of field units and counting the norm-one subgroup. Replacing $D$ by $dD$ then gives a Hermitian matrix. With trivial bar the matrix is symmetric or, in odd characteristic, skew-symmetric. These choices use linear equations and field scans.

2. **Matching forms.** On an exchanged pair take one component of the candidate to be the identity, then solve for the other. The two equations agree by self-adjointness. The homogeneous group at $1$ has the asserted inverse dual action. On a fixed factor solve

   $$
                         \bar a^{\mathsf T}D a=Db .
   $$

   The right side is a nondegenerate form with the same symmetry. For symmetric forms in characteristic two first distinguish alternating and nonalternating. Reject a mismatch. Use [split](2_geometry.md#4_matrix/2_geometry::lem::split) when both are alternating, or for Hermitian and odd-characteristic symmetric forms. In characteristic two every nondegenerate nonalternating symmetric bilinear form is isometric to the identity form of its dimension.

   Split off lines of nonzero self-pairing, normalizing by square roots. An alternating plane together with one such line is isometric to three identity lines, since in the identity form in dimension three the perpendicular complement of $(1,1,1)$ is an alternating plane. Repeating converts any residual alternating summand.

3. **Generators.** Elimination gives generators for a general linear group. For a form treated in [split](2_geometry.md#4_matrix/2_geometry::lem::split), choose one hyperbolic pair if possible. Enumerate its candidate images and extend each valid match by splitting and cancellation. Recurse on the single complement for the pointwise stabilizer. By the orbit formula these generators and one representative for each image suffice. On an anisotropic remainder of dimension at most two enumerate the group.

   For the identity form $B_0$ in characteristic two put

   $$
         v=(1,\ldots,1),\qquad
         \lambda(x)=\sqrt{B_0(x,x)}=B_0(v,x).
   $$

   Every isometry fixes $v$. In odd dimension its perpendicular is nondegenerate alternating, and each symplectic transformation there extends by the identity on $v$. In even dimension put $A(x,y)=B_0(x,y)+\lambda(x)\lambda(y)$. This is alternating and satisfies $A(v,x)=\lambda(x)$. A radical vector has $\lambda(x)=0$ and hence vanishes by nondegeneracy of $B_0$. The isometries of $B_0$ are exactly the stabilizer of $v$ in the symplectic group of $A$. Compute this stabilizer on vectors by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations).

   Each matrix factor has natural vector space of prime dimension at most $n$, with all these dimensions summing to at most $n$. There is one recursive complement at each step, with the vector scans charged additively. This gives the time bound. For a representative $u_*$ with $u_*^*u_*=b$, the homogeneous group at $b$ is $u_*^{-1}\mathcal U(1)u_*$. $\blacksquare$

---

<a id="4_matrix/6_adjoint::thm::lift"></a>`thm::lift` << [def::adjoint](#4_matrix/6_adjoint::def::adjoint)

**Theorem (Exact equation).**
An empty answer or the full coset $\mathcal U(b)$ can be found in $p^{O(n)}(I+2)^{O(1)}$ deterministic bit operations with absolute exponents.

**Proof.**

1. **Initial approximation.** Put $\mathfrak r=\operatorname{rad}B$. For $1\le i\le n$ write

   $$
   \begin{aligned}
       P_i&=\{v\in B^\times:v^*bv-b\in\mathfrak r^i\},\\
       U_i&=\{u\in B^\times:u^*u-b\in\mathfrak r^i\}.
   \end{aligned}
   $$

   A nonempty $U_i$ equals $u_iP_i$. The case $i=1$ follows from [quotient](#4_matrix/6_adjoint::lem::quotient) by lifting all matrices involved and including $1+\mathfrak r$ in the stabilizer. This group is generated by adding one to lifts of additive bases in $\mathfrak r^a/\mathfrak r^{a+1}$ for all $a\ge1$, since multiplication becomes addition on adjacent layers. The quotient lifts are units by [algebra](5_dimension.md#4_matrix/5_dimension::lem::algebra).

2. **An obstruction module.** Given $U_i=u_i P_i$ with $i<n$, work modulo $\mathfrak r^{i+1}$. Put

   $$
        V=\mathfrak r^i/\mathfrak r^{i+1},\qquad
        D=\{z\in V:z=z^*\}\big/\{y+y^*:y\in V\}.
   $$

   The square of $V$ vanishes and the radical annihilates it on both sides. Changing an approximate solution by a right factor $1+y$ with $y\in V$ changes its error by $by+(by)^*$. These are exactly the traces we divide out in $D$, since $b$ is a unit. Thus $D$ records the part still requiring a group action.

   There is a unital right module structure over $S=B/\mathfrak r$ given by

   $$
                       [z]\bar a=[a^*za] .
   $$

   Here the bar denotes the quotient. The expression is independent of the lift of $a$. A trace $y+y^*$ is sent to the trace of $a^*ya$. The cross term for $a+a'$ equals $a^*za'+(a^*za')^*$ and thus vanishes in the quotient. This proves additivity in the acting scalar, and multiplication gives the module law. In odd characteristic $D=0$. In characteristic two this construction includes any squaring of extension-field scalars.

   Decompose $D=\bigoplus_{\nu=1}^l D_\nu$ into right $S$-modules each of prime dimension at most $n$, with $l\le n^2$. Use the central idempotents and on each matrix component $\operatorname{Mat}_r(K)$ take a basis of $D E_{11}$ over $K$ for this right action. For each basis vector $z$ take the $K$-span of the $z E_{1t}$.

   Multiplication by $E_{t1}$ reads the corresponding coefficient, proving independence. Their sum exhausts the component because $\sum_t E_{t1}E_{1t}$ is its identity. These subspaces are right submodules by matrix multiplication. Their prime dimensions are $r[K:\mathbb F_p]\le n$ by [algebra](5_dimension.md#4_matrix/5_dimension::lem::algebra).

3. **One ordered list.** For $v\in P_i$ the right affine action on $D$ is

   $$
        z\cdot v=c(v)+z\bar v,\qquad c(v)=[v^*bv-b].
   $$

   Indeed $c(vv')=c(v')+c(v)\bar v'$. For $z_i=[u_i^*u_i-b]$ the obstruction of $u_i v$ is $z_i\cdot v$. Projection $\pi_\nu$ onto $D_\nu$ commutes with right multiplication. Hence the action on this coordinate is

   $$
        \pi_\nu(z\cdot v)=\pi_\nu c(v)+(\pi_\nu z)\bar v .
   $$

   Use the disjoint union of these coordinate actions to transport the ordered list of $\pi_\nu z_i$ to the zeros by a single element, fixing images successively by orbits and stabilizers. With left actions use $v^{-1}$ and invert the returned representative. The answer is empty or $v_*P_i^0$ where $P_i^0$ stabilizes zero in $D$. If $D=0$ use all of $P_i$.

4. **Correction and completeness.** For $u'=u_i v_*$ the error $e=(u')^*u'-b$ is a trace in $V$. In the current quotient,

   $$
          (1+y)^*(b+e)(1+y)=b+e+by+(by)^*
                           \qquad (y\in V).
   $$

   Since $bV=V$, solve a linear equation for $y$ canceling $e$. Lift $y$ into $\mathfrak r^i$ and use $u'(1+y)$ as $u_{i+1}$. Correct each generator $v$ of $P_i^0$ in the same way with $e=v^*bv-b$.

   The corrected generators lie in $P_{i+1}$ and have the full image of $P_i^0$ modulo $\mathfrak r^i$. Since $P_{i+1}\le P_i^0$, it remains precisely to add the kernel

   $$
        \{1+y:y\in\mathfrak r^i,\ by+(by)^*\in\mathfrak r^{i+1}\}.
   $$

   This uses a basis modulo the next ideal power and generators of $1+\mathfrak r^{i+1}$. Conversely a solution at level $i+1$ had to have zero obstruction at step 3. This proves both failure detection and exactness of the new coset.

5. **Cost.** At level $n$ the ideal power is zero. There are at most $n$ lifting steps. All group operations are on the faithful $p^n$ vectors of $Z$ paired as needed with the disjoint union of degree at most $n^2 p^n$. Use [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations) and compress generators to matrices after every operation. A generating list can be pruned by membership since the log order is at most $n^2\log p$. The ideals and decompositions use linear algebra in polynomially many coordinates. Thus the cost is as claimed. $\blacksquare$
