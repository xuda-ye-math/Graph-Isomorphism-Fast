---
namespace: 4_matrix/15_detection
imports:
  - ../1_basics/2_groups.md
  - 14_cells.md
  - 1_parameters.md
  - 2_geometry.md
  - 5_dimension.md
  - 6_adjoint.md
  - 7_objects.md
---

# Detecting a product by short tuple orbits

For the charged representation in the compact comparison of [HJ](../references.md#references::ref::HJ), use the simultaneous orbit test from [CL](../references.md#references::ref::CL). Knowing that every elementary factor occurs in projection does not determine the joint image. For instance, a diagonal subgroup has full projections onto both copies of the same group. We therefore test orbits of tuples mixing the directions. The key is to represent one element of small **total** rank change by a short tuple across all factors at once, so that matching the tuple also matches its conjugates. The auxiliary prime here may vary with the input.

---

<a id="4_matrix/15_detection::def::cycle"></a>`def::cycle` << [4_matrix/1_parameters::def::scale](1_parameters.md#4_matrix/1_parameters::def::scale)

**Definition (Cycle and frame lengths).**
Choose an odd prime $\ell\notin\mathcal P$ with $\ell\le M^{1/64}$. Put

$$
                s=\lceil\sqrt M\rceil,\qquad b=\ell+3,\qquad t=bs .
$$

The choice of $\ell$ ensures that cyclic groups of $\ell$-power order act semisimply over every input field. Its existence for large $M$ is uniform in $\mathcal P$. Indeed for $2h\le M^{1/64}$ maximal even, the central binomial coefficient is at least $2^{2h}/(2h+1)$ by summing the row. For each prime $q$ its valuation is at most $\lfloor\log_q(2h)\rfloor$, since each power of $q$ contributes at most one by the factorial valuation formula. Thus the number of primes up to $2h$ is at least $(2h-\log(2h+1))/\log(2h)$, exceeding $|\mathcal P|+1$. Trial division suffices.

We have $2M/s\le t\le t_0/10$ and $2t+2<M/D$ for sufficiently large $M$.

---

<a id="4_matrix/15_detection::lem::lift"></a>`lem::lift` << [def::cycle](#4_matrix/15_detection::def::cycle)

**Lemma (A lift of small total rank).**
Let $A\le\prod_j\operatorname{GL}(V_j)$ over finite fields $k_j$ of characteristics in $\mathcal P$, with $\sum_j\dim_{k_j}V_j\le M$. Suppose $A$ maps onto $\operatorname{SL}_t(k)$ for a finite field $k$ of characteristic in $\mathcal P$. Some $g\in A$ maps to a single $\ell$-cycle on coordinate vectors and satisfies

$$
                       \sum_j\operatorname{rank}_{k_j}(g|_{V_j}-1)\le M/s .
$$

**Proof.**

1. **A minimal preimage.** Take $D_0\le A$ minimal by inclusion still mapping onto the indicated special linear group, with kernel $N_0$. The group $D_0$ is perfect, since elementary shears generate the quotient and are commutators by [elementary](2_geometry.md#4_matrix/2_geometry::lem::elementary). For any Sylow subgroup $R$ of $N_0$ its conjugates by $D_0$ are conjugate under $N_0$, so $D_0=N_0 N_{D_0}(R)$. Minimality gives normality of $R$ in $D_0$. Thus $N_0$ is nilpotent.

   Every action of $D_0$ on at most $M^2$ points is trivial. Indeed a proper subgroup has proper image in the quotient. In a nontrivial coset action of $\operatorname{SL}_t(k)$ the additive group of shears in the first row acts nontrivially because its conjugates generate. Hence a nontrivial additive character occurs in the complex permutation module. The special linear group on the last $t-1$ vectors is transitive on these nontrivial characters by trace duality and elementary operations. Thus the index is at least $|k|^{t-1}-1>M^2$, using $t\ge6\sqrt M$.

2. **Scalar on absolute layers.** Extend each $V_j$ to the algebraic closure of its own field and take a $D_0$-composition series. On one layer $X$ let the action be $\sigma$, and write $d=\dim X$. Any abelian normal subgroup of $\sigma(D_0)$ acts by scalars.

   To see this, successive restriction to nonzero eigenspaces gives a common eigenvector even in positive characteristic. All simultaneous eigenspaces together span by normality and irreducibility. Spaces of different characters sum directly, so at most $d$ of them occur. Their permutation by $D_0$ is trivial by step 1, and irreducibility leaves one character.

   If $\sigma(N_0)$ is nonscalar take the last lower central term $F$ of $N_0$ with nonscalar image. Then $\sigma([F,F])$ is scalar. For each $x\in F$ the matrix $\sigma(x)$ is an eigenvector for conjugation by $F$ in $\operatorname{End}(X)$. The resulting set of characters has size at most $d^2$, by independence of distinct simultaneous eigenspaces, so each character is fixed by $D_0$.

   For $a\in D_0$ the element $\sigma(axa^{-1})\sigma(x)^{-1}$ thus lies in the center of $\sigma(F)$, which is abelian normal in $\sigma(D_0)$ and hence scalar. For fixed $x$ this scalar is multiplicative in $a$ by the conjugation formula, and trivial by perfectness. Thus $\sigma(x)$ commutes with the whole group. Any eigenspace of this matrix is invariant, forcing a scalar by irreducibility. This contradiction proves $\sigma(N_0)$ scalar.

3. **Removing scalar ambiguities.** Divide the quotient basis into $s$ blocks of $b$ coordinates each. On the first $\ell$ coordinates of block $i$ take a cycle $a_i$ and an involution $b_i$ inverting it by negation modulo $\ell$. If needed multiply the involution by a swap of the next two coordinates to make it even. Use the same labels in each block. Block permutations are even since $b$ is even. All these permutations are in the special linear group.

   Take any lifts $d_i,e_i$ to $D_0$ of $a_i,b_i$ and put $c_i=d_i e_i d_i^{-1}e_i^{-1}$, mapping to $a_i^2$. On an absolute layer put $A_i=\sigma(d_i)$, $B_i=\sigma(e_i)$, $C_i=\sigma(c_i)$. By step 2, $A_i^\ell$ is scalar and $B_i A_i B_i^{-1}=\lambda_i A_i^{-1}$ for a scalar $\lambda_i$. Thus

   $$
            C_i=\lambda_i^{-1} A_i^2,\qquad
            \lambda_i^\ell=A_i^{2\ell},\qquad
            C_i^\ell=1,\qquad B_i C_i B_i^{-1}=C_i^{-1}.
   $$

   The second equality follows by conjugating $A_i^\ell$. A lift of any quotient element centralizing both $a_i,b_i$ conjugates the two lifts up to scalars, which cancel in their commutator. Consequently the $C_i$ commute, each $B_j$ fixes $C_i$ for $i\ne j$, and the lifts of block permutations permute the $C_i$ exactly.

4. **Rank.** The commuting $C_i$ act semisimply as $\ell$ is different from the characteristic. A joint character with $h$ nontrivial entries forces at least $2^h\binom{s}{h}$ characters by the independent inversions and permutations, since $\ell$ is odd. For $2\le h\le s-2$ this is at least $2s(s-1)>M$, and for $s-1\le h\le s$ at least $2^{s-1}>M$. Hence each character has at most one nontrivial entry. Thus $\sum_i\operatorname{rank}(C_i-1)\le d$.

   A rank bound on the layers alone could miss motion between layers in a nonsplit module. Take a common positive integer $m$ prime to $\ell$ divisible by the prime-to-$\ell$ part of each order of $c_i$. Then $g_i=c_i^m$ has $\ell$-power order, hence acts semisimply individually on each original space. On every absolute layer $C_i$ has order dividing $\ell$, so this power preserves the rank just counted.

   The multiplicity of eigenvalue one adds along any composition series and equals the fixed dimension for these semisimple elements. Extending scalars preserves ranks. Summing the rank inequalities over all layers with multiplicity gives total rank at most $M$ over all $g_i$ and spaces. Some $g_i$ meets the desired bound, and its image is still a single $\ell$-cycle. $\blacksquare$

---

<a id="4_matrix/15_detection::lem::orbits"></a>`lem::orbits` << [def::cycle](#4_matrix/15_detection::def::cycle), [4_matrix/7_objects::def::setup](7_objects.md#4_matrix/7_objects::def::setup)

**Lemma (One joint test).**
For $Q\le P$ give every orbit on ordered tuples of up to $t$ vectors its own color, including mixed directions and all dual directions. Then $E$ preserves this table if and only if $E\le Q$.

**Proof.**

1. **Conjugating a small change.** Assume invariance. Use one natural component $V_j$ for each factor, determining a general linear dual automatically. For $g\in Q$ satisfying the total rank bound of [lift](#4_matrix/15_detection::lem::lift), write

   $$
        g_j-1=\sum_{\nu=1}^{h_j} v_{j\nu}\lambda_{j\nu},\qquad
        h_j=\operatorname{rank}(g_j-1),
   $$

   by choosing a basis of its image. In a general linear factor record each image vector and dual functional. For a form use the unique vector representing the functional by $B(w,-)$. An isometry transports this vector as required for the inverse dual action on functionals, also for the Hermitian form. One tuple of length at most $2M/s\le t$ records all components. For every $x\in E$ some $q\in Q$ agrees on this tuple. Therefore $xgx^{-1}=qgq^{-1}\in Q$.

2. **Producing a normal subgroup in one factor.** In a chosen factor $i$ use the span $W$ of $t$ coordinate vectors, in the first hyperbolic half for a form. The stabilizer of this span in $E_i$ induces at least $\operatorname{SL}(W)$ by shears. Preservation of the orbit of its ordered basis implies that the stabilizer in $Q$ also induces all of these maps. Take the subgroup inducing determinant one on $W$. By [lift](#4_matrix/15_detection::lem::lift) it has an element $g$ with the small total rank bound across all factors and inducing one cycle on $W$.

   Although this lift may act on other factors, for $x\in E_i$ supported on just this factor the commutator $[x,g]=xgx^{-1}g^{-1}$ is trivial on all the others. By step 1 and normality in the full factor we obtain $[x,g]\in Q\cap E_i$. These commutators generate a normal subgroup $N$ of $E_i$ by

   $$
                     y[x,g]y^{-1}=[yx,g][y,g]^{-1}.
   $$

   Use a shear sending a basis vector $e$ outside the cycle to $e+v$ with $v$ in the cycle and fixing the other basis vectors of $W$. Its extension $x$ gives $[x,g]e=e+v-g_iv$. This moves a line, singular in the case of a form.

3. **Recovering the factor.** An element moving a line is nonscalar. By [natural](2_geometry.md#4_matrix/2_geometry::lem::natural), $E_i$ is perfect with simple quotient by its scalar center. Thus $N Z(E_i)=E_i$, and taking commutators gives $N=E_i$. This proves $E_i\le Q$ for every $i$. The converse follows directly from the orbit definition. $\blacksquare$

---

<a id="4_matrix/15_detection::thm::detect"></a>`thm::detect` << [4_matrix/5_dimension::def::charges](5_dimension.md#4_matrix/5_dimension::def::charges), [4_matrix/1_parameters::def::inputs](1_parameters.md#4_matrix/1_parameters::def::inputs), [4_matrix/7_objects::def::setup](7_objects.md#4_matrix/7_objects::def::setup)

**Theorem (Restriction or large quotient).**
For a subgroup $G$ on the joint faithful image of a paired matrix input, either produce a proper subgroup $G'<G$ satisfying one of

$$
\begin{aligned}
  \log[G:G']&\le (LM/D)\big(\Psi(G)-\Psi(G')\big),\\
  \log[G:G']&\le 12LDM h/C,\qquad
                  \Phi(G)-\Phi(G')\ge Mh/(2D)
                      \quad(1\le h\le M/(3D)),
\end{aligned}
$$

or produce an attained quotient $\rho:G\twoheadrightarrow Q$ with $E\le Q\le P$ in large directions. In the quotient case $\rho$ factors in each characteristic through the original matrix image there by a map with $p$-group kernel. Its total kernel is nilpotent with prime divisors in $\mathcal P$. An empty product is allowed. Setup and the cost per representative of right cosets of $G'$ are at most $2^{O(LMw)}(I+2)^{O(1)}$ deterministic bit operations.

**Proof.**

1. **Small layers.** Form the algebras and simple actions by [algebra](5_dimension.md#4_matrix/5_dimension::lem::algebra). For any nontrivial type with $r_i\le M/D$ take $G'$ to be the kernel of its action. This is proper because trivial action of the group would give scalar action through $\epsilon_p$ of its entire span.

   The index is at most the full general linear order on the layer. Thus

   $$
         \log[G:G']\le L f_i r_i^2
                        \le (LM/D)m_i\le (LM/D)(\Psi(G)-\Psi(G')).
   $$

   The last inequality uses that the whole layer becomes trivial under restriction. Compute the kernel on the vectors of this layer. Right cosets can be issued by stabilizer-chain enumeration of the image with actual lifts and inversion as necessary by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations).

2. **Large layers.** Otherwise read the joint image on the nontrivial types. By [quotient](6_adjoint.md#4_matrix/6_adjoint::lem::quotient) the factors give large directions. A nonalternating symmetric self-pairing in characteristic two is impossible, since the square root of self-pairing gives a nonzero linear functional represented by a unique nonzero fixed vector.

   This would contradict simplicity of the layer in its large dimension. The trivial line is a fixed type under the involution. In odd characteristic a symmetric form is represented by its quadratic form, dividing self-pairing by two.

   A kernel element of the natural matrix image in one characteristic acts trivially on every simple layer of $Z_p$, including all repeated and trivial ones. Hence the kernel embeds in a unitriangular group over $\mathbb F_p$. Apply [kernels](1_parameters.md#4_matrix/1_parameters::lem::kernels) to get the total kernel claim. The group acts trivially on all layers when the product is empty.

3. **Orbit colors.** Use the table of [orbits](#4_matrix/15_detection::lem::orbits) for this joint image $Q$ and test invariance on elementary generators. The listed tuple lengths are within the hypothesis of [target](14_cells.md#4_matrix/14_cells::thm::target) by [cycle](#4_matrix/15_detection::def::cycle). If invariant we have the desired quotient. Otherwise apply that theorem with the orbit table on both sides.

   Here $Q$ may have large index in $P$. We will use orbit traversal inside $Q$, with the length bounded by the list of possible preimages. Indeed all of $Q$ consists of solutions to this table comparison, so failure is impossible. A forced quadratic correspondence must have identical endpoints by the identity solution and is fixed by $Q$. Replace the corresponding symplectic factor by the full orthogonal group for that refinement and repeat. The quotient map has not changed. Each direction undergoes at most one such replacement.

   For an object $O$ with parameter $h$, all of $QO$ is in the proposed preimages. Compute its orbit and stabilizer and take $G'=\rho^{-1}(\operatorname{Stab}_Q O)$. This gives the second index bound. The span of $G'$ lies in $B[O]$ because each element and its inverse meet the linear conditions. The second drop therefore follows by [drop](7_objects.md#4_matrix/7_objects::lem::drop) and proves properness. Invert orbit representatives to give right cosets and lift through $\rho$.

4. **Cost.** The orbit table size is at most $(1+D\,2^{LM})^{O(t)}$. All algebra, root and orbit computations are within the stated time by [elementary](2_geometry.md#4_matrix/2_geometry::lem::elementary) and the layer costs. The actual orbit of an object is at most the size of the explicitly constructed list from [target](14_cells.md#4_matrix/14_cells::thm::target), itself within the working time. Equality tests use ordered coordinates or reduced subspace bases. There are at most $M$ refinement changes, and no search for the existential lifts in [lift](#4_matrix/15_detection::lem::lift) is needed. $\blacksquare$
