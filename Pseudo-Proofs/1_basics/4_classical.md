---
namespace: 1_basics/4_classical
imports:
  - 1_model.md
  - 2_groups.md
---

# Classical groups on a specified subspace

Let a large classical group act on a set of known size. Fixing a small number of vectors, and in linear type also covectors, should force a group element to stabilize a given point. Such a list is a frame. Its cost is the number of prime-field entries in the list. The frame arguments of [HJ](../references.md#references::ref::HJ) require a bound in terms of the index of the point stabilizer.

The first calculation takes place in an additive group of rectangular matrices. We use it once in linear type and on the two isotropic halves in form type. The resulting subgroups have to generate the full group on the remaining subspace. In even characteristic a symplectic action can retain a quadratic refinement and an orientation. We include a separate linear action recording this extra information.

---

<a id="1_basics/4_classical::def::models"></a>`def::models` << [1_basics/1_model::def::sections](1_model.md#1_basics/1_model::def::sections)

**Definition (Natural groups).**
Write $Q=p^f$ for the size of the matrix field and $V$ for the natural space of dimension $d$. We use the following perfect groups $C$ in sufficiently large dimension.

| Type | Group and space |
| --- | --- |
| Linear | $\operatorname{SL}(V)$ |
| Unitary | $\operatorname{SU}(V)$ for a nonsingular Hermitian form, with $Q$ a square |
| Symplectic | $\operatorname{Sp}(V)$ for a nonsingular alternating form |
| Orthogonal | $\Omega(V)=O(V)'$ for a quadratic form with nonsingular polar form |

The image modulo scalars is the nonabelian simple group $T$ of this model. In odd orthogonal dimension and even characteristic use the symplectic model of the simple group. The unitary field parameter in an order formula is $\sqrt Q$. Elsewhere it is $Q$.

For a direct sum $V=U\oplus W$ in linear type a group on $W$ is **supported** on $W$ if extended by the identity on $U$. We specify the complement when using this term. For a form take a nonsingular $W$ and use $U=W^\perp$. In linear type the dual action is inverse transpose. In unitary type the two isotropic halves transform by inverse conjugate transpose of each other. The signed spaces in the linear case are $V$ and $V^\vee$.

---

<a id="1_basics/4_classical::lem::outer"></a>`lem::outer` << [1_basics/1_model::def::sections](1_model.md#1_basics/1_model::def::sections)

**Lemma (Outer actions).**
For a nonabelian simple group $T$, its outer automorphism group is solvable of derived length at most four, and

$$
                     |\operatorname{Out}(T)|\le3\log\mu(T).
$$

For $\operatorname{Alt}(j)$ with $j\ge7$ the automorphisms are precisely those coming from $\operatorname{Sym}(j)$.

**Proof.**

These are the outer action and least index results of [GI](../references.md#references::ref::GI). The group order estimate is a statement about $T$ alone and does not require an algorithm listing its automorphisms. $\blacksquare$

---

<a id="1_basics/4_classical::lem::replacement"></a>`lem::replacement` << [def::models](#1_basics/4_classical::def::models), [1_basics/1_model::def::cover](1_model.md#1_basics/1_model::def::cover)

**Lemma (Recovering the action on a natural space).**
For a nonabelian simple section $T$ of a permutation group of degree $m$, deterministic polynomial time suffices for one of the following outcomes.

- List $T$ when $|T|\le m^{128}$.
- Identify the natural action of an alternating group of degree greater than $24$.
- Identify a classical model with $d\ge64$ and $Q^d<m^2$, its forms, perfect matrix group, projective map and actual generator lifts.

In the last two cases the algorithm transports the given generators and permits conversion in both directions, modulo the specified kernels.

**Proof.**

Obtain a faithful permutation representation on at most $m$ points by [operations](2_groups.md#1_basics/2_groups::thm::operations). Keep the map to this faithful action and a lift in the original cover for each generator. Test the first bound by computing the order. If it holds, traverse the Cayley graph by the supplied generators.

Otherwise apply the two replacement algorithms of [Kantor](../references.md#references::ref::Kantor) to this faithful action. Its degree is at most $m$ and the order exceeds its eighth power. The alternating output has degree exceeding $24$ since $24!/2<2^{128}$. In the remaining case those algorithms supply the standard basis, form, lifts of the generating permutations and a perfect linear group inducing the projective action, with $|V|<m^2$. If $d<64$, then

$$
              |T|\le Q^{d^2}<m^{2d}\le m^{126},
$$

a contradiction. If $D$ is the full scalar preimage of that projective group and $P$ is a perfect group inducing it, then $D=P Z$ with $Z$ scalar, whence $D'=P$. This characterizes the perfect matrix group uniquely.

In particular any ambiguity in the scalar of a projective lift is harmless. Adjoin all scalar matrices to the arbitrary generator lifts, representing the result faithfully on $V$. This constructs $D$ on fewer than $m^2$ points. Take its derived group and lift the given projective generators **inside** that derived group by [operations](2_groups.md#1_basics/2_groups::thm::operations). Thus the available lifts lie in the perfect matrix group itself.

For the reverse operation evaluate a matrix on the projective points and express its image as a word in the original image generators. Evaluate that word on the original permutations. The same argument works in the alternating action. $\blacksquare$

---

<a id="1_basics/4_classical::lem::minimum"></a>`lem::minimum` << [def::models](#1_basics/4_classical::def::models), [1_basics/1_model::def::sections](1_model.md#1_basics/1_model::def::sections)

**Lemma (Orders, minimum degrees and matrix dimensions).**
For every nonalternating nonabelian simple group $T$,

$$
                       \log|T|\le128(\log\mu(T))^2 .
$$

For any of the large models, with $d\ge16$, one also has

$$
              d^2\log Q\le64\log |T|,\qquad
              \log|T|\le d^2\log Q,\qquad
              d\log Q=O(\log\mu(T)).
$$

**Proof.**

Apply [replacement](#1_basics/4_classical::lem::replacement) to a faithful action of degree $\mu(T)$. Its small-order alternative gives the first bound directly. In the remaining alternative $d\log Q\le2\log\mu(T)$ and $\log |T|\le d^2\log Q$. Since $\log Q\ge1$ this gives even $4(\log\mu(T))^2$.

For a prescribed model use the linear coordinates or at least $(d-2)/2$ hyperbolic pairs over the field of size $q_0$ equal to the field parameter. The paired coordinates admit $\operatorname{SL}_j(q_0)$ on $j$ first vectors with the dual action on their partners. In the orthogonal case this subgroup lies in the derived group by perfection. These are the hyperbolic models in [GI](../references.md#references::ref::GI). Upper unitriangular matrices inject into $T$, so $\log |T|\ge j(j-1)\log q_0/2$ for $j\ge(d-2)/2$. This proves the order claim using $Q\le q_0^2$.

In a faithful complex permutation representation the additive row $\mathbb F_{q_0}^{j-1}$ in that group has a nontrivial character. Conjugation by the remaining special linear group carries that character to all $q_0^{j-1}-1$ nonzero characters. Indeed the character parameters are the columns over this field by the trace pairing, and a determinant correction can be made off the first column. Each such character needs a dimension. This proves the asserted logarithmic degree bound. $\blacksquare$

---

<a id="1_basics/4_classical::lem::compression"></a>`lem::compression`

**Lemma (Additive bounded-rank spaces).**
Let $U,W$ be vector spaces over $\mathbb F_Q$ and $\mathcal M\le\operatorname{Hom}_{\mathbb F_Q}(U,W)$ an additive subgroup. If all its members have rank at most $r$, there exist $U_0\le U$ and $W_0\le W$ with

$$
  \operatorname{codim} U_0\le2r,\qquad \dim W_0\le2r,\qquad
       \mathcal M U_0\subseteq W_0 .
$$

Closure under the full field of scalars is unnecessary.

**Proof.**

Start with $U$ and the zero subspace of $W$. While possible, choose a member $Z_i$ whose map on the remaining domain modulo the current target subspace has positive rank $b_i$. Replace the remaining domain by the kernel of that map and adjoin its image to the target, using representatives in $W$. This removes $b_i$ domain dimensions and adds $b_i$ target dimensions.

Use successive complementary bases in the domain and target. In the submatrix on the blocks starting at $i$, $Z_i$ is zero except for its invertible block of order $b_i$ at $(i,i)$.

Work backwards, choosing at step $i$ whether to add $Z_i$ to the sum. Retain an invertible minor already obtained on later blocks.
In the matrix enlarged by the $i$-th row and column blocks, the two possible Schur complements of this minor differ by an invertible matrix of order $b_i$. Their ranks sum to at least $b_i$. Choose one of rank at least $b_i/2$ and enlarge the invertible minor using an invertible minor of this complement. At the end we have a sum in $\mathcal M$ of rank at least $\sum_i b_i/2$. This proves both dimension inequalities. Termination gives the inclusion. $\blacksquare$

---

<a id="1_basics/4_classical::lem::support"></a>`lem::support` << [def::models](#1_basics/4_classical::def::models)

**Lemma (A special linear subgroup of small index loss).**
For $J\le\operatorname{SL}_m(Q)$ of index $B$, with $m\ge6$, there is a decomposition $V=U\oplus W$ such that the full supported $\operatorname{SL}(W)$ lies in $J$ and

$$
                      \dim U=O\big(\log_Q B/m\big).
$$

Here $\operatorname{SL}(0)$ is trivial. Equivalently the simultaneous pointwise stabilizer in $\operatorname{SL}_m(Q)$ of $U$ and the covectors annihilating $W$ lies in $J$.

**Proof.**

Write $V=V_1\oplus V_2\oplus V_3$ with summand dimensions differing by at most one. For $i\ne j$, let $A_{ij}$ consist of maps $Y:V_j\to V_i$ for which the shear $I+Y$ is in $J$. This is an additive space of codimension at most $L=\log_p B$ over $\mathbb F_p$, since the cosets in the shear group inject into the ambient cosets. For distinct indices $i,a,j$ the commutator of $I+X$ and $I+Y$ in the two consecutive shear groups is $I+XY$. Thus $A_{ia} A_{aj}\subseteq A_{ij}$.

Use the perfect scalar pairing

$$
 \langle Z,Y\rangle=
   \operatorname{Tr}_{\mathbb F_Q/\mathbb F_p}
                  \operatorname{tr}_{V_j}(ZY),
 \qquad Z:V_i\to V_j,\quad Y:V_j\to V_i .
$$

For $Z\in A_{ij}^\perp$ the map $X\mapsto ZX$ sends $A_{ia}$ into $A_{aj}^\perp$. The image on all $X$ therefore has prime dimension at most $2L$. Its actual dimension is $f(\dim V_a)\operatorname{rank}_Q Z$, by choosing the columns of $X$ independently. Every element of $A_{ij}^\perp$ has rank $O(L/(fm))$.

By [compression](#1_basics/4_classical::lem::compression) all these $Z$ take a common large space $W_{ij}\le V_i$ into a small space $U_{ji}\le V_j$. Both the codimension and dimension losses are $O(L/(fm))$. Every $Y$ mapping into $W_{ij}$ and annihilating $U_{ji}$ satisfies $(ZY)^2=0$. Consequently $Y$ pairs to zero with the entire annihilator and lies in $A_{ij}$.

In each $V_i$ intersect its two large spaces and sum its two small spaces. Inside the intersection take a complement $W_i$ to its intersection with that sum. Extend the sum to a complement $U_i$ of $W_i$. We have $\dim U_i=O(L/(fm))$. When $L$ is below a sufficiently small fixed multiple of $fm^2$ all three $W_i$ are nonzero. All cross-block elementary matrices between the $W_i$ now belong to $J$ and fix the $U_i$.

Commuting two cross-block matrices through a third coordinate outside the block gives each within-block elementary matrix. The elementary matrices generate the special linear group by row elimination, including the diagonal pairs obtained from products of two determinant-one exchanges. Take $W=\bigoplus W_i$, $U=\bigoplus U_i$. For larger $L$ let $U=V$. Finally an element fixing both specified signs fixes $U$, preserves $W$ and has determinant one on $W$, proving the equivalence. $\blacksquare$

---

<a id="1_basics/4_classical::lem::alternating"></a>`lem::alternating` << [1_basics/1_model::def::cover](1_model.md#1_basics/1_model::def::cover)

**Lemma (Alternating identification).**
For an identified simple alternating section of degree $j\ge7$, given on a cover of degree $m$, we can always compute the natural action in polynomial time in $m$. We can convert an isomorphism between two such natural groups to a bijection of their letters at the same cost.

**Proof.**

If needed in the list alternative of [replacement](#1_basics/4_classical::lem::replacement), list the standard group as well. For odd $j$ take $(1\,2\,\ldots\,j)$ and $(1\,2\,3)$. For even $j$ take $(1\,2\,\ldots\,j-1)$ and $(1\,2\,j)$. In the first case conjugating gives consecutive triples, in the second it gives triples containing $j$ and two cyclic neighbors.

Starting with three letters one thereby adjoins each new letter on a triple with two old letters. Conjugating that triple and its inverse by the old alternating group gives every triple using the new letter and two old letters, since that group acts transitively on unordered pairs. Thus these two permutations generate in each case.

Try the images of the two generators in the given list and propagate the candidate on all words by generator traversal. Check well-definedness, bijectivity and products, so one valid candidate gives the action. By [outer](#1_basics/4_classical::lem::outer) an isomorphism of the natural groups comes from a bijection of letters. To find it, try the image of one letter and propagate along the generators, checking equivariance and bijectivity. Here $j\le m$ by the order bound $|\operatorname{Alt}(j)|>(j-1)!$. $\blacksquare$

---

<a id="1_basics/4_classical::lem::parity"></a>`lem::parity` << [def::models](#1_basics/4_classical::def::models)

**Lemma (Two invariants of orthogonal actions).**
Let $P$ be a nonsingular quadratic form with polar form $B$. Let $W$ be a split nonsingular subspace. Write $s_i$ for exchange of two partners in one hyperbolic pair, and $d_i(a)$ for scaling one by $a$ and its partner by $a^{-1}$.

1. In any characteristic $g\mapsto \operatorname{rank}(g-I)\bmod 2$ is a homomorphism on $O(P)$. It is unchanged by extending by the identity on an orthogonal summand. An exchange has value one.
2. In odd characteristic there is a homomorphism $O(P)\to\mathbb F_Q^\times/(\mathbb F_Q^\times)^2$ taking $d_i(a)$ to the square class of $a$, also after such an extension.

**Proof.**

1. **Rank parity.**
   In a split quadratic space of dimension $2n$, define the distance of two maximal totally singular $n$-spaces by

   $$
                       \delta(X,Y)=n-\dim(X\cap Y).
   $$

   If $X,Y$ meet in a hyperplane $D$ then for any such $Z$ their distances to $Z$ have opposite parity. Indeed $Z=Z^\perp$ and

   $$
    \dim(Z\cap D^\perp)=1+\dim(Z\cap D).
   $$

   This follows by computing the rank of the pairing between $Z$ and $D$. The image of $Z\cap D^\perp$ in the hyperbolic plane $D^\perp/D$ is a singular line. The two possible lines are exactly $X/D,Y/D$. Hence one intersection dimension is $\dim(Z\cap D)+1$ and the other is $\dim(Z\cap D)$.

   For arbitrary $X,Y$ pass to $(X\cap Y)^\perp/(X\cap Y)$. There the images of $X,Y$ are paired complementary spaces. Exchanging partners one by one gives a chain of length $\delta(X,Y)$ with successive intersections of codimension one. Lifting and applying the preceding parity test yields

   $$
                 \delta(X,Z)\equiv\delta(X,Y)+\delta(Y,Z)\pmod 2 .
   $$

   Apply this to the graphs of $1,g,gh$ in the sum of $P$ with $-P$. The first two have distance $\operatorname{rank}(g-I)$, the last two have distance $\operatorname{rank}(h-I)$. This proves additivity. The assertions about extensions and exchanges follow by taking ranks.

2. **Square class.**
   In odd characteristic a reflection in a vector $u$ of nonzero quadratic value takes $v$ to $v-B(v,u)u/P(u)$. Reflections generate the full orthogonal group. Given a nonsingular vector $v$ and its image $w$, either $v-w$ has nonzero value or $v+w$ does since the two values sum to $4P(v)$. A reflection takes $w$ to $v$ in the first case and to $-v$ in the second. In the second case reflect again in $v$. Continue on $v^\perp$.

   For completeness, in the Clifford algebra with $u^2=P(u)$ one has $uv+vu=B(u,v)$. An orthogonal basis $e_i$ gives a basis of increasing square-free monomials in the algebra. The relations give spanning. For independence let $e_i$ act on the exterior algebra by exterior multiplication plus $P(e_i)$ times contraction by the dual basis vector. These satisfy the relations, and increasing monomials applied to $1$ give distinct exterior basis elements.

   A reflection acts on vectors by $v\mapsto-uvu^{-1}$. If a product of reflections is identity, the number of factors is even by the determinant. The product of their vectors is then an even unit commuting with every vector. Such a unit is scalar. In fact conjugation by $e_i$ negates each even monomial containing $e_i$ and fixes the other even monomials.

   Multiply the product of vectors by its reverse. The result is both a scalar square and the product of the quadratic values. Thus multiplying their square classes gives a well-defined homomorphism. On a hyperbolic plane with $P(xe+yf)=xy$, the two reflections in $e+f$ and $e+af$ give $d_i(a)$ in one of their orders. Both vectors still have the same values in the ambient form. $\blacksquare$

---

<a id="1_basics/4_classical::def::packets"></a>`def::packets` << [def::models](#1_basics/4_classical::def::models)

**Definition (Paired shears on two isotropic halves).**
Use two halves of dimension $m$, with $m\ge 5$. In orthogonal type use $P(x,y)=x^{\mathsf T}y$. In symplectic type use the alternating pairing $x^{\mathsf T}y'-y^{\mathsf T}x'$. In unitary type use the Hermitian pairing $x^*y'+y^*x'$. Write $*$ for transpose, with conjugation in unitary type. The Levi maps and two sets of shears are

$$
 L(A)=\begin{pmatrix}A&0\\0&A^{-*}\end{pmatrix},\quad
 X(M)=\begin{pmatrix}I&M\\0&I\end{pmatrix},\quad
 Y(M)=\begin{pmatrix}I&0\\M&I\end{pmatrix}.
$$

Here $A^{-*}=(A^*)^{-1}$. Allowed $M$ are alternating in orthogonal type, symmetric in symplectic type and skew-Hermitian in unitary type. We use the orthogonal choice in characteristic two inside a symplectic space when a quadratic refinement has been specified. A linked rectangle specifies $M_{I,J}$ freely for a partition into two nonempty parts $I,J$, with its other block forced by the indicated rule and zero within-part blocks.

---

<a id="1_basics/4_classical::lem::linked"></a>`lem::linked` << [def::models](#1_basics/4_classical::def::models), [def::packets](#1_basics/4_classical::def::packets)

**Lemma (From one rectangle to the full supported group).**
Generate a group $J$ by all $L(A)$ for $A\in\operatorname{SL}_m(Q)$ and by the upper and lower shears for one linked rectangle. It is the full special unitary group in unitary type, the full symplectic group for odd symplectic type, and the derived orthogonal group for the orthogonal choice. This last conclusion includes the split refinement in even symplectic characteristic.

If the space is a nonsingular orthogonal summand, the subgroup of the ambient derived orthogonal group fixing the perpendicular summand pointwise is exactly this derived orthogonal group.

**Proof.**

First, permutation matrices with one sign adjusted to determinant one transport any ordered pair of distinct indices to any other. They give every allowed off-diagonal pair of entries, since the free entry runs over the full field. The upper shears add their parameters, and

$$
                L(A) X(M)L(A)^{-1}=X(AMA^*).
$$

For an odd symplectic pair with entries $1,1$ at $(i,j),(j,i)$, take $A=I+tE_{ij}$. Subtracting the original parameter isolates diagonal entry $2t$. For the skew-Hermitian pair $1,-1$ the entry is $\bar t-t$, ranging over the trace-zero space. The lower calculation uses $A^{-*}$ in place of $A$, which ranges over the same special linear group. Thus $J$ contains every allowed shear in both directions.

The group is perfect. A Levi generator is in its derived group by elementary commutators. In the abelianization of $J$, conjugating $X(M)$ by $L(I+tE_{ki})$ and dividing by $X(M)$ kills the pair at $(k,j),(j,k)$ with free entry $tM_{ij}$ when $k$ is distinct from $i,j$. This gives every off-diagonal pair. The diagonal computation then kills the allowed diagonal generators too. The lower shears obey the same relations.

For the odd symplectic and unitary groups a single-pair product

$$
        X(aE_{ii})Y(-a^{-1}E_{ii})X(aE_{ii})
           \quad\text{on pair } i\quad=\begin{pmatrix}0&a\\-a^{-1}&0\end{pmatrix}
$$

exists for any allowed nonzero diagonal $a$. Taking ratios supplies the missing Levi determinants. In the unitary group a Levi element has determinant one on the full space exactly when $\det A$ lies in the fixed field, and that field's nonzero scalars are ratios of nonzero trace-zero elements. In the symplectic case all determinants on the first half are available. A block upper triangular isometry factors into this Levi and a shear by direct substitution in the form. We have obtained the stabilizer of the first half.

Let $U$ be the image of the first half under an arbitrary isometry of the group being considered. Use the Levi to make the second projection of $U$ a coordinate space. Its annihilator in the first half is exactly the intersection with the first half, by the dimension formula and isotropy. Modulo that intersection $U$ is the graph of a map from the projected coordinates to their first partners. Isotropy gives exactly the allowed shear condition there. Extend by zero and clear this map by a shear. The exchanges just obtained send the result to the first half. This proves the two full-group assertions.

For a split quadratic space the graph condition includes zero diagonal, by singularity on the coordinate vectors. Adjoining single-pair exchanges $s_i$ and scalings $d_i(a)$ as in [parity](#1_basics/4_classical::lem::parity) therefore generates the full orthogonal group. The subgroup $J$ is normal there. Indeed its elementary generators are all linked additions of one basis vector to another from a different pair, with the opposite addition of the partners forced by the form. Exchanges permute these types and scalings change their parameters.

The quotient is abelian. Two scalings of the same parameter on different pairs have the same class by the Levi. The exchanges have the same class by conjugation with even permutations of the pairs. Distinct pairs commute, so the scaling and exchange classes commute as well. By perfection $J=O(P)'$.

For the assertion about the ambient group, a class on the summand is represented by at most one exchange and one scaling. Conjugating a scaling by the exchange inverts it, so every square scaling lies in $J$. A scaling has rank parity zero. In even characteristic every field element is a square. In either characteristic the first invariant in [parity](#1_basics/4_classical::lem::parity) excludes an odd exchange from the ambient derived group. In odd characteristic the second excludes a nonsquare scaling. Conversely all commutators on this summand extend by identity to commutators on the ambient space. This proves the assertion. $\blacksquare$

---

<a id="1_basics/4_classical::lem::orientation"></a>`lem::orientation` << [def::models](#1_basics/4_classical::def::models), [def::packets](#1_basics/4_classical::def::packets)

**Lemma (One extra vector for a split quadratic refinement).**
Let the characteristic be two and $\dim V=2m$ with $m\ge5$. For a split quadratic form $P$ on $V$ with polar form $B$, the symplectic group of $B$ has a linear action on a space of dimension $\dim V+2$ with a vector whose stabilizer is $O(P)'$. Matrices for this action are computable in polynomial time in the dimension and field size.

**Proof.**

Define $c_g\in V$ by

$$
             B(ga,c_g)^2=P(ga)+P(a)
             \quad\text{for all }a\in V .
$$

The right side has zero polar form and its square root is linear over this perfect field. Nonsingularity gives a unique $c_g$. Substituting successively gives $c_{gh}=g c_h+c_g$.

There are two solutions of $t^2+t=P(c_g)$. Indeed, writing $\chi(x)=(-1)^{\operatorname{Tr}(x)}$ with absolute trace, the sum of $\chi(P(a))$ over $V$ equals $Q^{\dim V/2}$ by summing first over the second half. Changing variables from $a$ to $ga$ and using $\chi(z^2)=\chi(z)$ shows this nonzero sum equals itself times $\chi(P(c_g))$, by completion of the square. Thus $P(c_g)$ has trace zero. The additive map $t\mapsto t^2+t$ has kernel of size two and image the trace-zero subspace.

For each of the two solutions put

$$
       T_{g,t}(a,u,w)=
       \big(ga+c_g w,\ u+B(ga,c_g)+tw,\ w\big).
$$

Substitution in $P(a)+u^2+uw$ cancels the two occurrences each of $B(ga,c_g)^2$ and $B(ga,c_g)w$, leaving the coefficient $P(c_g)+t^2+t=0$ of $w^2$. The composite of two such maps has the same shape by the identity for $c_{gh}$ and by bilinearity. Its scalar parameter is a solution because the composite preserves the form.

The two maps differ by the shear $(u,w)\mapsto(u+w,w)$ of odd rank parity relative to the identity. The even choice is a homomorphism by [parity](#1_basics/4_classical::lem::parity). Fixing $(0,0,1)$ forces $c_g=0$ and $t=0$. This means precisely that $g$ preserves $P$ and has even rank parity. In the split space this is the derived group by [linked](#1_basics/4_classical::lem::linked) and its proof with the two classes. The displayed computations use linear equations, a field search and a rank calculation. $\blacksquare$

---

<a id="1_basics/4_classical::def::frame"></a>`def::frame` << [def::models](#1_basics/4_classical::def::models), [def::packets](#1_basics/4_classical::def::packets)

**Definition (A frame with a prescribed stabilizer).**
Use groups in natural dimensions above an absolute constant. An empty frame leaves the full group. We also allow a full basis, leaving the trivial group. For other frames use a decomposition with a large supported summand $W$ and a complement $U$. A linear frame names an ordered basis of $U$ and the corresponding ordered dual basis on $U$ vanishing on $W$. For a form we take $W$ split, $U=W^\perp$, and name an ordered basis of $U$.

In the symplectic case in characteristic two choose a split quadratic refinement, split also on the two summands, and include the vector of the orientation construction<sup>[orientation](#1_basics/4_classical::lem::orientation)</sup> for this refinement. The **cost** is the sum of the prime dimensions of the named vector spaces, once per named vector or covector. Thus a single vector over the full matrix field in dimension $d$ costs $fd$. A product frame is the concatenation of the frames on its factors.

---

<a id="1_basics/4_classical::lem::single_frame"></a>`lem::single_frame` << [def::frame](#1_basics/4_classical::def::frame)

**Lemma (Frames in one natural group).**
For $H\le C$ of index $b$ one can choose a frame in the given natural group with cost $O(\log_p b)$, perfect pointwise stabilizer inside $H$, and

$$
                 \dim U=O\left(\frac{\log_Q b}{d}\right).
$$

Here the empty frame has $U=0$ and the full basis has $U=V$. If $H$ is proper then $d\log Q=O(\log b)$.

**Proof.**

A proper $H$ has proper image in $T$. Indeed if $C=H Z(C)$ then $C=C'\le H$. Use [minimum](#1_basics/4_classical::lem::minimum) to deduce $d\log Q=O(\log b)$. Write $\lambda=\log_Q b/d$. Use the empty frame for $H=C$. For $\lambda$ at least a fixed small positive multiple of $d$ the full basis suffices. For smaller $\lambda$ in linear type take the frame of [support](#1_basics/4_classical::lem::support). We may assume the remaining ranks exceed every fixed minimum in [linked](#1_basics/4_classical::lem::linked) by taking the multiple sufficiently small and the original dimension sufficiently large.

In a form choose hyperbolic halves $E,F$ with their natural pairing and an anisotropic remainder of dimension at most two. For a symplectic group in even characteristic choose the split quadratic form on these pairs for the calculation. Divide the pairs into two parts of nearly equal size, writing $E=E_1\oplus E_2$ and $F=F_1\oplus F_2$.

Use one special linear group on $E$ and one on $E_1\oplus F_2$, acting on the opposite spaces by the paired rule. For the second group use partners $F_1\oplus E_2$ with a minus on the exchanged partners for the alternating pairing. These maps preserve the respective forms and belong to the required group by perfection.

Each intersection with $H$ has index at most $b$. Apply [support](#1_basics/4_classical::lem::support) on both of these half spaces. In each of the four quarters there are two restrictions to impose, one from each application. If the quarter is in the first half of that application intersect it with the retained space. On the partner side intersect with the annihilator of the omitted part. Each restriction costs codimension $O(\lambda)$ because the half dimensions are $\Theta(d)$.

Within each original pair of quarters the restricted pairing has rank at least the quarter dimension minus the sum of the two codimension losses. Keep perfectly paired summands of that rank by choosing complements to its two radicals. Let $W$ be their total direct sum. We have $\dim W^\perp=O(1+\lambda)=O(\lambda)$. Both full special linear groups on the two smaller mixed choices of halves now lie in $H$ with support $W$. Indeed the perpendicular partners chosen in the smaller halves prescribe a complement containing each discarded space, and the corresponding determinant-one transformations act trivially on it.

The second of these groups gives the linked off-diagonal additions across the two parts, in both directions. For instance a shear from $F_2$ to $E_1$ has its other entry from $F_1$ to $E_2$, with the partner sign and conjugation forced by the form. The reverse shear gives the lower rectangle. Thus [linked](#1_basics/4_classical::lem::linked) supplies the full supported perfect group, with the split quadratic choice in even symplectic characteristic.

For the latter case the refinement on $W$ extends by the original split refinement on $W^\perp$. By [orientation](#1_basics/4_classical::lem::orientation) the additional vector and the complement basis impose exactly the supported derived orthogonal group. In orthogonal type use the summand assertion of [linked](#1_basics/4_classical::lem::linked). In unitary type the determinant condition restricts to the same condition on $W$, and in odd symplectic type there is no determinant restriction to add.

The complement entries cost $O(fd\lambda)=O(\log_p b)$. An extra orientation entry costs $f(d+2)$, absorbed by the bound for a proper $H$. This proves the claim. $\blacksquare$

---

<a id="1_basics/4_classical::lem::projections"></a>`lem::projections`

**Lemma (Two projection chains).**
Let $H$ have index $b$ in a product $\prod_{i=1}^s C_i$ of finite groups. Let $A_i$ be the projection to $C_i$ of the elements of $H$ trivial on all earlier factors, and $B_i$ the corresponding projection with the later factors trivial. Put $D_i=A_i\cap B_i$. Then

$$
    \prod_i[C_i:A_i]=\prod_i[C_i:B_i]=b,\qquad
    \prod_i[C_i:D_i]\le b^2,\qquad D_i'\le H\cap C_i .
$$

Here we identify $C_i$ with the subgroup supported at $i$. In particular any perfect subgroup of $D_i$ occurs purely at $i$ in $H$.

**Proof.**

Use the two chains from the product argument of [HJ](../references.md#references::ref::HJ). Take the kernel in $H$ on the first coordinate, then on the first two, and continue. The orders of the consecutive quotients are $|A_i|$, so $\prod_i|A_i|=|H|$. The reverse order gives the same equality with $B_i$. The map taking a coset of $D_i$ to the two cosets of $A_i,B_i$ is injective. This proves the index inequality.

For $a,a'\in D_i$, lift $a$ with all earlier components trivial and $a'$ with all later components trivial. At any other coordinate at least one lift is trivial. Their commutator thus gives $[a,a']$ supported at $i$ in $H$. This proves the last inclusion, and every perfect subgroup of $D_i$ lies in its derived group. $\blacksquare$

---

<a id="1_basics/4_classical::lem::frames"></a>`lem::frames` << [def::frame](#1_basics/4_classical::def::frame), [1_basics/1_model::def::cover](1_model.md#1_basics/1_model::def::cover)

**Lemma (Products and the map from a frame orbit).**
Let $C_i$ be natural perfect groups of dimensions $d_i$ and matrix fields $Q_i=p^{f_i}$, all in the given characteristic. For any subgroup $H\le G=\prod_i C_i$ of index $b$ there is a product frame of cost $O(\log_p b)$ with perfect stabilizer inside $H$. Moreover

$$
              \sum_{C_i\not\le H} f_i d_i=O(\log_p b).
$$

For supplied generators acting on the natural spaces and on a transitive $b$-point set $G/H$, the frame and the equivariant map $gF\mapsto gH$ on the frame orbit can be computed in time polynomial in $b$ and the actual input. These assertions also apply after pulling back the action from any central quotient.

**Proof.**

Apply [projections](#1_basics/4_classical::lem::projections) to $H$. In $D_i$ use [single_frame](#1_basics/4_classical::lem::single_frame) to find a perfect stabilizer of cost $O(\log_p[C_i:D_i])$. These stabilizers occur on their individual factors in $H$, so their product lies in $H$ and their costs sum to $O(\log_p b)$. If $C_i\not\le H$ then $D_i<C_i$, so $f_i d_i=O(\log_p[C_i:D_i])$. This proves both bounds.

For the construction one need never form the $D_i$. First obtain the pure actions on the $b$ points. If $b<5$ every factor acts trivially by perfection. Otherwise a factor acting nontrivially has a proper point stabilizer, which projects properly modulo its center. Thus $\mu(T_i)\le b$, where $T_i=C_i/Z(C_i)$. In the notation of [minimum](#1_basics/4_classical::lem::minimum), $q_0^{j-1}-1\le b$, $j\ge(d_i-2)/2$, and $Q_i\le q_0^2$. Hence

$$
             Q_i^{d_i}\le (b+1)^{2d_i/(j-1)}\le b^8
$$

for $d_i\ge16$ and $b\ge5$. Omit all larger vector domains. Each omitted pure factor acts trivially on the $b$ points.

If only mixed generators were given, represent the group on these points and the disjoint union of the remaining vector domains. For each retained factor take the pointwise kernel on the other vector domains by [operations](2_groups.md#1_basics/2_groups::thm::operations). Its action on that factor and the $b$ points is exactly the required pure action. All these domains have polynomial size. Now check which pure factors fix the base point. On the others search the frames in order of cost, separately by factor. Enumerate vectors or covectors and test the direct sum or nonsingular complement conditions.

In even symplectic type the required refinements are among the $Q_i^{d_i}$ quadratic forms with the specified polar form, since their differences are squares of linear forms. The split condition can be tested by successively finding singular pairs and taking perpendicular complements. A search through all vectors in the current natural space suffices. In even symplectic type one can instead fix the original split refinement in [single_frame](#1_basics/4_classical::lem::single_frame) throughout.

Each tried tuple of prime cost $c_i$ belongs to an explicit array with at most $p^{c_i}$ entries. Compute its orbit and stabilizer by generator traversal and Schreier generators, acting in parallel on the given $b$ points. Test whether the stabilizer fixes the base point. For a full basis this test is automatic. For the form case require a split remaining part of the stated large dimension, or use the full basis. These tests ensure perfection by [linked](#1_basics/4_classical::lem::linked), [orientation](#1_basics/4_classical::lem::orientation) and the natural group conditions.

For each factor the search stops no later than its existence bound for $D_i$. The sum of those bounds is $O(\log_p b)$, and every used nonempty factor already satisfies $Q_i^{d_i}\le b^{O(1)}$. Unused factors require no field search. The final orbit has size at most the product of the $p^{c_i}$, hence is polynomial in $b$. Propagating the base point together with the frame computes the stated map, well-defined by containment of stabilizers. For a quotient use precisely its original permutation action pulled back to the product, retaining the lifts of the generators. $\blacksquare$
