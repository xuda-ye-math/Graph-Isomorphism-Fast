---
namespace: 9_flags/1_interval
imports:
  - ../8_chart/1_frames.md
---

# Flag chains and paired subspaces

A local comparison singles out a few vectors and covectors. Pairing them perfectly gives a frame, and enlarging the frame narrows the group still allowed to act. A flag records a sequence of such enlargements. There can be many compatible choices of a subgroup over any one frame. We first study flags of frames alone.

In this chapter and in the horizontal argument, citations to HJ indicate the source of the method. We give the arguments here, including the case of integral coefficients.

We use the two augmentations of [HJ](../references.md#references::ref::HJ) to compare these ordinary flags with flags carrying additional choices. The useful feature is that one can fix either flag and vary the other. We prove the required integral result for ordinary frames by resolving the choices of a complementary subspace one vector at a time.

All orders are finite. Chains have integer coefficients unless another system is specified.

---

<a id="9_flags/1_interval::def::chains"></a>`def::chains`

**Definition (Chains on a poset).**
A covariant system $M$ on a poset $P$ assigns an abelian group $M(x)$ to each $x$ and composable homomorphisms $M(x\le y)$ to comparable pairs, including identity maps for equalities. The normalized chain group in degree $r\ge 0$ is

$$
 C_r(P,M)=
 \bigoplus_{x_0<\cdots<x_r} M(x_0).
$$

Face $i$ deletes $x_i$ with sign $(-1)^i$. Face zero applies the incidence from $x_0$ to $x_1$ when $r>0$, and all other faces leave the entry unchanged. When maps $M(x)\to B$ commute with incidences, we may place $B$ in degree $-1$ and use those maps for the augmentation.
For constant $M=B$ we use the identity augmentation. We write $C_r(P)$ for the case $M=\mathbb Z$.

For example, with $m\in M(x)$ the two endpoints of an oriented edge enter in different summands,

$$
 \partial(m,x<y)=(M(x\le y)m,y)-(m,x).
$$

Thus a boundary of edges identifies the class of a local entry with the class of its transport to any larger vertex.

Exactness through $j$ means vanishing of homology in each degree through $j$, including $-1$ in an augmented complex. An order is acyclic through $j$ if its augmented integral chains are exact through $j$.
Acyclicity through $-1$ means nonemptiness. Degrees below $-1$ impose no condition. We use the same conventions for abstract simplicial complexes, with the empty simplex in degree $-1$.
Repeating a vertex of an ordered flag gives zero in normalized chains.

---

<a id="9_flags/1_interval::lem::prism"></a>`lem::prism` << [def::chains](#9_flags/1_interval::def::chains)

**Lemma (Order homotopy).**
Suppose two order maps $f,g:P\to Q$ satisfy $f(x)\le g(x)$ at each $x$. For integral chains the induced maps are chain homotopic by a homotopy preserving the augmentations.
For covariant coefficients the formula holds if the entry at $x$ is mapped naturally to the coefficient at $f(x)$ and then by incidence to that at $g(x)$. In particular a terminal object $t$ gives exactness with the augmentation to $M(t)$.
An initial or a terminal object gives acyclicity in all degrees for constant coefficients.

**Proof.**

On a flag $x_0<\cdots<x_r$, use the signed sum

$$
 \sum_{i=0}^r(-1)^i
 (f(x_0),\ldots,f(x_i),g(x_i),\ldots,g(x_r)).
$$

Take the coefficient at the displayed first vertex and set the homotopy to zero in degree $-1$. In the boundary, faces away from the repeated index cancel against the terms from the boundary of the input.
The two deletions at a change of maps cancel with those from the adjacent changes, leaving $g-f$. For a face deleting the first vertex, naturality and composition of incidence give these same cancellations.
The formula descends past repeated vertices because their two exceptional faces cancel. For a terminal object use $f$ equal to the identity and $g$ constant at $t$.
The latter map factors through the exact augmented one-point complex. With constant coefficients a constant map at an initial object is comparable in the other direction. $\blacksquare$

---

<a id="9_flags/1_interval::lem::comparison"></a>`lem::comparison` << [def::chains](#9_flags/1_interval::def::chains)

**Lemma (Two augmentations).**
Let $D_{h,k}$, $h,k\ge 0$, have commuting horizontal and vertical boundaries $\partial_h,\partial_k$, each squaring to zero. Use total degree $h+k$ and total boundary $\partial_h+(-1)^h\partial_k$. Suppose the horizontal rows augment to a complex $U_k$ by maps $D_{0,k}\to U_k$ commuting with the vertical differential. Fix $j\ge-1$.

1. If every augmented row at $k$ is exact in degrees $-1\le h\le j-k$, the total augmentation induces an isomorphism on ordinary homology through $j$. In particular it is surjective in degree zero if $j\ge -1$.
2. Suppose also that the vertical columns augment to a complex $W_h$ by maps commuting with the horizontal differential and that each augmented column at $h$ is exact in degrees $-1\le k\le j-h$. Then $U$ and $W$ have isomorphic homology through $j$. If both augment further to one group and the maps there agree on $D_{0,0}$, their augmented homologies agree through $j$ as well, including degree $-1$.

**Proof.**

1. **One augmentation.** Put $U_k$ at $h=-1$, where the vertical boundary in the total complex has the minus sign. In a cycle of total degree $n\le j$, take the greatest $k$ with a nonzero component.
   Its horizontal boundary is zero, including by convention at $h=-1$. Since $h=n-k$, row exactness supplies a primitive at $(h+1,k)$. In the last possible row $k=j+1$ only surjectivity at $h=-1$ is needed. Subtracting its total boundary removes the component and introduces terms only with smaller $k$.
   Repetition fills the cycle. The enlarged total complex thus has zero homology through $j$. Its subcomplex in column $-1$ is $U$ shifted down by one, and the quotient is the original total complex.
   The connecting map in the homology sequence is the total augmentation. Exactness gives the assertion, including surjectivity one degree higher.

2. **Comparison.** Multiplication of bidegree $(h,k)$ by $(-1)^{hk}$ exchanges the two total sign conventions. Apply the first part in both directions. At degree zero the two maps commute with the further augmentations.
   Their images in the common target agree by surjectivity even when $j=-1$. For $j\ge 0$ the ordinary degree-zero isomorphisms identify the kernels of these further maps too. $\blacksquare$

---

<a id="9_flags/1_interval::cor::mixed_flags"></a>`cor::mixed_flags` << [def::chains](#9_flags/1_interval::def::chains)

**Corollary (Flags below flags).**
Let $X:\mathcal D\to P$ be order preserving, $\mathcal O\subseteq P$ an induced suborder and $Q$ a covariant system on $P$. Assume the following exactness conditions for $j\ge -1$.

- At each $x\in\mathcal D$, the $Q$-chains on $\{W\in\mathcal O:W\le X(x)\}$ augmented to $Q(X(x))$ are exact through $j$.
- For each $W'\le W$ in $\mathcal O$, the chains on $\{x\in\mathcal D:W\le X(x)\}$ with constant coefficient $Q(W')$ are augmented exact through $j$.

Then the $Q$-chains on $\mathcal O$ and the $Q\circ X$-chains on $\mathcal D$ have the same homology through $j$, including the augmented version for any common augmentation of $Q$ on $P$.

**Proof.**

Call the flags in $\mathcal O$ ordinary and those in $\mathcal D$ decorated. Couple them using the double complex

$$
 D_{h,k}=
 \bigoplus_{\substack{W_0<\cdots<W_h,\ x_0<\cdots<x_k\\ W_h\le X(x_0)}} Q(W_0).
$$

The two face operations commute and preserve the inequality. Deleting $W_0$ acts by incidence on the entry, and deleting $x_0$ leaves the entry unchanged.
For a fixed decorated flag the first augmentation is incidence to $Q(X(x_0))$. For a fixed ordinary flag the vertical column is the complex on $\{x:W_h\le X(x)\}$ with constant coefficient $Q(W_0)$ and the identity augmentation. Apply the second hypothesis with $W'=W_0$ and $W=W_h$.
Their complexes satisfy [comparison](#9_flags/1_interval::lem::comparison), with the same further augmentation by functoriality. $\blacksquare$

---

<a id="9_flags/1_interval::lem::integral_tools"></a>`lem::integral_tools` << [def::chains](#9_flags/1_interval::def::chains)

**Lemma (Integral products and joins).**
For augmented finite free integral complexes, exactness through $r$ at the bottom passes to tensoring with any constant abelian group. If simplicial complexes are acyclic through $r,s$ respectively, their join is acyclic through $r+s+2$.
Here $r$ or $s$ may be $-2$. A product of nonempty simplices, using the usual tensor product of their nonnegative chain complexes with the product augmentation, is acyclic in all degrees.

**Proof.**

Each boundary image is free as a subgroup of a finite free abelian group. When the complex is exact at the bottom term, split the surjection onto that term. Remove this two-term identity summand.
Repeat at every exact degree through $r$. Only a chain complex starting in degree $r+1$ and contractible summands remain. The splittings survive tensoring. With vertices of the first factor ordered first, the augmented chains of a join are the tensor of the two augmented complexes shifted up one degree, using the usual boundary sign on the second factor for the number of vertices in the first.
The residual complex starts in degree $(r+1)+(s+1)+1$. This argument treats the complex consisting of the empty face as the unit for joins. For simplices use the same splitting for the augmented chains, which are contractible by coning to a vertex.
In the nonnegative tensor product each factor leaves one copy of $\mathbb Z$ in degree zero and contractible summands. Its surviving copy maps isomorphically under the product augmentation. The empty product is a point. $\blacksquare$

---

<a id="9_flags/1_interval::def::splittings"></a>`def::splittings` << [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Definition (Relative splitting order).**
Let $V$ be finite dimensional over the finite field $E$. For $A\le V$ let

$$
 \mathcal S(V,A)=\{(U,K): 0<U\le A,\ U\oplus K=V\}
$$

ordered by increasing $U$ and decreasing $K$. The rank is $\dim_E U$. A full paired frame $(U,L)$<sup>[frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)</sup> with first space $0<U\le A$ corresponds to the splitting with $K=L^\perp$. Indeed the evaluation pairing is perfect exactly when $U$ is complementary to $L^\perp$, and the inverse takes $L=K^\perp$.
Taking annihilators reverses the order in the second entry. In the proper splitting order both summands are nonzero.

---

<a id="9_flags/1_interval::lem::relative_splitting"></a>`lem::relative_splitting` << [def::chains](#9_flags/1_interval::def::chains), [def::splittings](#9_flags/1_interval::def::splittings)

**Lemma (Choosing complement vectors).**
For $a=\dim_E A\ge 1$ the order $\mathcal S(V,A)$ is integrally acyclic through $a-2$.

**Proof.**

Induct on $a$. At $a=1$ any complement gives a vertex. Write $V=A\oplus B$ and fix a basis $\mathcal B$ of $B$. A maximal splitting with first space $A$ is specified by a graph over $B$, equivalently a choice of $w_b\in A$ for each $b\in\mathcal B$ giving a basis $(b+w_b)$ of the complement.
Form the product of full simplices on the choices for the individual basis vectors. A cell is a family of nonempty subsets $W_b\subseteq A$ of these choices. Its dimension is

$$
 h=\sum_{b\in\mathcal B} (|W_b|-1).
$$

Pair it with a flag of splittings if $b+w$ lies in the last, hence smallest, second summand for every $b$ and every $w\in W_b$. Both boundaries preserve the condition.
At a fixed flag the compatible cells are a product of full simplices. Each factor is nonempty since $K+A=V$ for that last splitting. The rows augment exactly by [integral_tools](#9_flags/1_interval::lem::integral_tools).

For a cell choose $w_b^0\in W_b$ and put

$$
 B_0=\langle b+w_b^0:b\in\mathcal B\rangle,\qquad
 M=\langle w-w_b^0:b\in\mathcal B,\ w\in W_b\rangle\le A.
$$

A compatible splitting is exactly $A=U\oplus D$ with $0<U$, $M\le D$ and $K=B_0\oplus D$. Indeed $B_0\le K$ forces this decomposition with $D=K\cap A$. At $h=0$ the last choice $(A,B_0)$ gives a cone. At $h>0$ one has $1\le\dim M\le h$. The map

$$
 (U,K)\longmapsto(D^\perp,U^\perp)
$$

in the dual of $A$ identifies the compatible order with $\mathcal S(A^*,M^\perp)$. Indeed $M\le D$ becomes $D^\perp\le M^\perp$, and $D^\perp$ is nonzero since $U\ne0$. Taking annihilators again recovers both summands. For $1\le h\le a-1$ the dimension $a-\dim M$ is positive and strictly below $a$. Induction gives acyclicity through $a-\dim M-2\ge a-2-h$.
These are exactly the column ranges in [comparison](#9_flags/1_interval::lem::comparison) with $j=a-2$. The global product of simplices is acyclic, giving the same conclusion in that range for the splittings. $\blacksquare$

---

<a id="9_flags/1_interval::lem::building"></a>`lem::building` << [def::chains](#9_flags/1_interval::def::chains), [def::splittings](#9_flags/1_interval::def::splittings)

**Lemma (Proper splitting order).**
The proper splitting order in dimension $n$ is acyclic through $n-3$.

**Proof.**

The statement is vacuous for $n\le1$. First consider the order of nonzero proper ordinary subspaces. On the set of lines form the simplicial complex of nonempty sets spanning a proper subspace, with the empty face included.
For every flag of proper nonzero spaces the compatible sets of lines in its smallest space form a nonempty simplex. For every nonempty face the compatible flags above its span form a cone.
Resolving by faces and flags, [comparison](#9_flags/1_interval::lem::comparison) identifies the augmented homologies. All sets of at most $n-1$ lines span a proper subspace.
Through dimension $n-2$ the simplicial chains thus agree with those of the whole simplex, proving acyclicity through $n-3$.

Map the proper splitting order to the ordinary order by forgetting $K$. In the disjoint union keep both orders and put $(U,K)\le A$ precisely for $U\le A$, with no reverse comparisons.
Sending each splitting to $U$ and fixing the ordinary vertices retracts the union onto the ordinary order. The retraction followed by inclusion is above the identity, so [prism](#9_flags/1_interval::lem::prism) gives the same homology.

Start with the splitting order and add the ordinary vertices in descending dimension. At the addition of $A$ of dimension $a$, the lower order already present is $\mathcal S(V,A)$, and the upper order is the ordinary proper nonzero subspace order of $V/A$.
The link of $A$ is their join. By [relative_splitting](#9_flags/1_interval::lem::relative_splitting), the ordinary calculation and [integral_tools](#9_flags/1_interval::lem::integral_tools) it is acyclic through

$$
 (a-2)+(n-a-3)+2=n-3.
$$

When $a=n-1$ the upper link consists of the empty face and the same bound holds. Relative chains at each addition are the augmented link chains shifted up by one, seen by deleting $A$ with its orientation sign.
Their homology vanishes through $n-2$. Thus all additions preserve augmented homology through $n-3$, proving the result. $\blacksquare$

---

<a id="9_flags/1_interval::lem::paired_interval"></a>`lem::paired_interval` << [def::chains](#9_flags/1_interval::def::chains), [def::splittings](#9_flags/1_interval::def::splittings)

**Lemma (Selecting paired ranks).**
In the full paired frame order choose any $s$ distinct nonempty proper ranks. Their induced order is integrally acyclic through $s-2$. The assertion holds in any interval between full paired frames with relative ranks. Including either endpoint gives a cone.

**Proof.**

If $s=0$ there is nothing to prove. For comparable splittings $(U,K)\le(U',K')$, the variable summand is $G=U'\cap K$. One has $U'=U\oplus G$ and $K=G\oplus K'$. Each intermediate splitting is uniquely a splitting of $G$ with the forced $U,K'$ added to its respective parts.
In particular on a flag of $r$ proper vertices the link is the join of the proper splitting orders of the $r+1$ successive gaps, counting the zero and ambient endpoints.
A gap of dimension one contributes the empty face. If the dimensions are $n_i$ with sum $n$, the link is acyclic through

$$
 \sum_i(n_i-3)+2r=n-r-3
$$

by [building](#9_flags/1_interval::lem::building) and [integral_tools](#9_flags/1_interval::lem::integral_tools). This is one below the dimension of the link. Every flag extends to one meeting all ranks by choosing bases in the gaps.

Delete one rank. The removed vertices are incomparable, so relative chains for restoring this rank are the direct sum of the augmented chains of their links shifted up one degree.
If the old dimension is $d$, these relative homologies vanish below $d$, and the long exact sequence gives acyclicity below $d-1$ for the remaining complex. The same argument in the link of each retained simplex works because every flag extends over the missing rank.
Thus the dimension drops by one and acyclicity below dimension persists for every link, including that of the empty face. Iterate to $s$ ranks. Their dimension is $s-1$.
The gap formula gives the relative version. An included endpoint cones off the whole order. $\blacksquare$

---

<a id="9_flags/1_interval::lem::shift"></a>`lem::shift` << [def::chains](#9_flags/1_interval::def::chains)

**Lemma (Transport in upper carriers).**
Suppose $P$ and $Q$ are suborders of one order with a covariant coefficient system. To every flag $\sigma$ of $P$ of dimension at most $j$ assign a suborder $U(\sigma)$ of $Q$ whose elements are above or equal to the first vertex of $\sigma$.
Assume that for every nonempty face $\tau$ of $\sigma$ one has $U(\tau)\subseteq U(\sigma)$ and that $U(\sigma)$ is acyclic through $\dim\sigma-1$.

There is a chain map through degree $j$ with values on each flag in its assigned carrier, given by an integral combination of flags with entries transported by incidence from the input's first vertex.
It preserves any common augmentation. In a larger suborder containing the old flags and their carriers it agrees with inclusion up to chain homotopy through degree $j$ whenever that suborder contains their cones from the first vertices.

**Proof.**

Choose an integral zero-chain of augmentation one in each vertex carrier. At the induction step the image already assigned to the oriented boundary of $\sigma$ is a cycle of degree $\dim\sigma-1$ in $U(\sigma)$, augmented when this degree is zero. Fill it there. This gives a chain map $t$ on integral chains.

For $\sigma$ beginning at $x$ write $t(\sigma)=\sum_\nu a_\nu \nu$ and let $y_\nu$ be the first vertex of $\nu$. Define

$$
 t_M(m,\sigma)=\sum_\nu a_\nu \big(M(x\le y_\nu)m,\nu\big).
$$

All incident routes from $x$ to any resulting first vertex agree, including one through the first vertex of an input face. Thus the integral identity gives the chain identity with coefficients. Any common augmentation is preserved by the degree-zero choice.

For the homotopy $H$ start with $H=0$ on the augmentation. Construct $H(\sigma)$ by coning the integral chain

$$
 \sigma-t(\sigma)-H(\partial\sigma)
$$

at $x$, declaring repetitions zero. Indeed this is a cycle by induction, of augmentation zero in degree zero, and all its vertices are above or equal to $x$. The construction stays in the indicated larger suborder, since earlier homotopies use only faces of the input and their cones.
Transport coefficients as before. Both constructions use the same integral chains for all coefficient systems and commute with natural transformations. $\blacksquare$
