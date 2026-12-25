---
namespace: 8_chart/15_simplicial
imports:
  - 14_brackets.md
---

# Simplices and simultaneous congruences

The free-group step of [HJ](../references.md#references::ref::HJ) has a simultaneous congruence problem. Given a group $S$ with normal subgroups $M_i$, we want a common element of the cosets $x_iM_i$. Pairwise intersection alone is insufficient. In the additive group $\mathbb F_2^2$, the three equations

$$
 x=0,\qquad y=0,\qquad x+y=1
$$

give cosets of three normal subgroups. Each pair has a common solution. The first two equations force both coordinates to zero, contradicting the third.

We will obtain a common element from compatible arrays. Changing input coordinate $i$ in an array preserves its value modulo $M_i$. The additional compatibility across arrays of different dimensions will let us impose one congruence while retaining all the others. We give the simplicial notation and the lifting argument explicitly.

---

<a id="8_chart/15_simplicial::def::simplex"></a>`def::simplex`

**Definition (Simplicial notation).**
Write $[n]=\{0,\ldots,n\}$ with its usual order. A simplicial set $X$ consists of sets $X_n$ for $n\ge0$ and pullbacks $\lambda^*:X_n\to X_m$ for nondecreasing maps $\lambda:[m]\to[n]$, respecting identities and contravariant composition. A simplicial group has groups $X_n$ and homomorphic pullbacks. A map between such objects commutes with all pullbacks. For simplicial groups the map must also be a homomorphism in every degree. An epimorphism of simplicial groups here is onto in each degree.

The faces $d_i$ are pullbacks by injections omitting $i$, and degeneracies $s_i$ by surjections repeating $i$. We regard $X_n$ as the $n$-simplices. The nerve of a poset has as its $n$-simplices weakly increasing chains $z_0\le\cdots\le z_n$, with pullback selecting and possibly repeating entries. Strict chains are the nondegenerate simplices. A homotopy of maps from a poset nerve is a map from the nerve of the product with the ordered set $[1]$ restricting to the given maps at the endpoints.

For a simplicial group call $x\in X_n$ a cycle if all its faces are the identity, with no condition for $n=0$. It bounds if there is $w\in X_{n+1}$ with $d_0 w=x$ and $d_i w=1$ for all $i>0$. Call $X$ connected if all degree-zero cycles bound.

---

<a id="8_chart/15_simplicial::lem::horn"></a>`lem::horn` << [def::simplex](#8_chart/15_simplicial::def::simplex)

**Lemma (Filling and lifting).**
Let $p:X\to Y$ be an epimorphism of simplicial groups, $n\ge1$ and $y\in Y_n$. Suppose faces $x_i\in X_{n-1}$ for all $0\le i\le n$ except one index $r$ have been specified over $d_i y$, with compatibility

$$
 d_i x_j=d_{j-1}x_i\qquad(i<j,\ i,j\ne r)
$$

whenever these further faces exist. There is $w\in X_n$ above $y$ with $d_i w=x_i$ for all specified indices. Also if every cycle of degree $n-1$ in $X$ bounds, every full compatible boundary in $X$ has a filler in $X_n$.

**Proof.**

Choose a lift $w$ of $y$. At a step with target index $i$ let $e_i=x_i(d_i w)^{-1}$, an element of the simplicial kernel in degree $n-1$. For $i=0,\ldots,r-1$ in this order replace $w$ by $(s_i e_i)w$. This corrects its $i$-th face, since $d_i s_i$ is the identity. For $j<i$ already fixed, compatibility says $d_j e_i=1$, so $d_j s_i e_i=s_{i-1}d_j e_i=1$.

Next take $i=n,n-1,\ldots,r+1$ and replace $w$ by $(s_{i-1}e_i)w$. The $i$-th face is corrected. For a previously fixed $j>i$ the error has $d_{j-1}e_i=1$, and for $j<r$ it has $d_j e_i=1$. The corresponding faces of $s_{i-1}e_i$ are therefore trivial by the order maps defining them. All changes have stayed above $y$.

For a full boundary take $Y$ trivial and first fill with $r=0$. Compatibility makes $e_0=x_0(d_0 w)^{-1}$ a cycle of degree $n-1$. Left multiplication by a simplex bounding this cycle corrects the remaining face without changing any other. $\blacksquare$

---

<a id="8_chart/15_simplicial::prop::Curtis"></a>`prop::Curtis` << [def::simplex](#8_chart/15_simplicial::def::simplex), [8_chart/14_brackets::def::series](14_brackets.md#8_chart/14_brackets::def::series)

**Proposition (Connectivity used here).**
Suppose $X$ is a connected simplicial group, each $X_n$ free with a basis carried into the chosen basis in the next degree by all degeneracies. For an integer $\ell\ge2$ form the simplicial group with groups $\gamma_\ell(X_n)$. In it every cycle of degree at most $\lfloor\log_2\ell\rfloor-1$ bounds.

**Proof.**

This is the connected case of the lower central series connectivity theorem of [Curtis71](../references.md#references::ref::Curtis71). Its freeness hypothesis is the stated condition on degeneracies and bases. In the Moore complex convention of the same reference the group in degree $n$ is the intersection of the kernels of the faces $d_i$ for $i>0$ and the differential is $d_0$. Thus the cycles and boundaries for its homotopy groups are exactly those of [simplex](#8_chart/15_simplicial::def::simplex). The connected hypothesis permits the stated vanishing range. $\blacksquare$

---

<a id="8_chart/15_simplicial::lem::free_subgroup"></a>`lem::free_subgroup`

**Lemma (Subgroups of a free group).**
Each subgroup of a free group is free.

**Proof.**

For a subgroup $H$ of the free group on a basis $B$, form the graph of cosets $Hg$ with a directed edge labeled $b$ from $Hg$ to $Hgb$ for each $b\in B$. Allow traversal in reverse with label $b^{-1}$. Based at $H$, closed walks modulo insertion and deletion of immediate backtracks give exactly $H$. Indeed words determine unique labeled walks and free reduction is precisely backtrack cancellation.

Choose a spanning tree of this connected graph, for instance by choosing at each other vertex a parent one step nearer the base. Each oriented edge outside the tree gives a loop by entry and return along the tree. Choose the original orientation for each edge, with reverse representing the inverse.
These loops generate, by inserting tree paths back to and from the base between successive edges of any walk. Tree walks that close reduce to the empty walk. Reading just the non-tree edges in order gives the inverse homomorphism to the free group on those edges, since removing a backtrack preserves the reduced reading. $\blacksquare$

---

<a id="8_chart/15_simplicial::def::grid"></a>`def::grid` << [def::simplex](#8_chart/15_simplicial::def::simplex)

**Definition (Arrays of compatible entries).**
Let $S$ be a group with normal subgroups $M_i$ indexed by a finite set $I$. For $K\subseteq I$ let $C(K)_n$ be the group of arrays

$$
 x:[n]^K\longrightarrow S
$$

such that changing only the $i$-coordinate of the input leaves the value unchanged modulo $M_i$. Use pointwise multiplication. Normality makes this a subgroup. Precompose all coordinates by the same order map to obtain a simplicial group $C(K)$. For $K\subseteq L$ use the inclusions $C(K)\hookrightarrow C(L)$ making the entries independent of the new axes. In particular the degree zero groups are all $S$. A $1$-simplex of $C(\{i\})$ is a pair of elements of $S$ agreeing modulo $M_i$.

Let $\mathcal P(I)$ be the poset of intervals $[A,B]$ with $\varnothing\ne A\subseteq B\subseteq I$, ordered by inclusion of intervals. Thus

$$
 [A,B]\le[A',B']\quad\Longleftrightarrow\quad
 A'\subseteq A\subseteq B\subseteq B'.
$$

A supported assignment gives each chain $z=([A_0,B_0],\ldots,[A_n,B_n])$ a simplex $x(z)\in C(B_n)_n$, such that every pullback by $\lambda:[m]\to[n]$ agrees with $x(\lambda^*z)$ after including the latter from $C(B_{\lambda(m)})$ into $C(B_n)$. We use the same definition for other diagrams indexed by the upper sets $B$. A supported homotopy uses the product poset with $[1]$, taking the support from the interval component.

---

<a id="8_chart/15_simplicial::lem::prism"></a>`lem::prism` << [def::grid](#8_chart/15_simplicial::def::grid)

**Lemma (Lifting supported homotopies).**
For each nonempty $K\subseteq I$ let $p_K:X(K)\to Y(K)$ be an epimorphism of simplicial groups, compatible with inclusion maps along $K\subseteq L$. Given a supported homotopy with values in the $Y(K)$ and a supported lift of one endpoint to the $X(K)$, one can lift the full homotopy, keeping that endpoint.

**Proof.**

Work successively on the strict chains $z_0<\cdots<z_n$ in $\mathcal P(I)$, in increasing dimension. Write $K$ for the upper set of the final interval. All side faces of the product of this chain with $[1]$ already have lifts from proper subchains, included in $X(K)$ if necessary. The prescribed endpoint also has a lift. These match on their intersections by induction.

Suppose the prescribed endpoint has time zero. The maximal chains in this product are

$$
 T_r=\big((z_0,0),\ldots,(z_r,0),(z_r,1),\ldots,(z_n,1)\big),
 \qquad 0\le r\le n .
$$

Fill them for $r=n,n-1,\ldots,0$. All faces except the two omitting one of the occurrences of $z_r$ are side faces. The face omitting $(z_r,1)$ is the time-zero end if $r=n$, and otherwise the common face with $T_{r+1}$. Only the face omitting $(z_r,0)$ remains free. Use [horn](#8_chart/15_simplicial::lem::horn) above the specified simplex in $Y(K)$.

These choices are consistent. Any strict chain of the product projecting onto the full base chain either repeats the index of the time change, giving a $T_r$, or has one occurrence per index, giving the common face of adjacent maximal chains or an end. All other intersections lie over proper subchains. When the prescribed endpoint has time one, reverse the order of filling and the two omitted-face roles. Degenerate chains are determined by repeating entries of strict chains. Their face rules follow from the order maps and the compatibility on strict faces. This completes the simultaneous lift. $\blacksquare$

---

<a id="8_chart/15_simplicial::lem::grid_choice"></a>`lem::grid_choice` << [def::grid](#8_chart/15_simplicial::def::grid)

**Lemma (One original element from compatible arrays).**
For a supported assignment on $\mathcal P(I)$ let $x_i\in S$ be its value at the vertex $[\{i\},\{i\}]$. Then there exists $s\in S$ with $x_i^{-1}s\in M_i$ for every $i$.

**Proof.**

Use induction on $|I|$. The empty and singleton cases are immediate. Choose $i\in I$, put $J=I\setminus\{i\}$, and write $K+i=K\cup\{i\}$ for $K\subseteq J$. Let $\overline C(K)$ be the image of $C(K)$ after taking each value modulo $M_i$. This gives compatible simplicial epimorphisms

$$
 p_K:C(K)\longrightarrow \overline C(K).
$$

There is also a natural map $C(K+i)\to\overline C(K)$, because the values modulo $M_i$ are independent of the $i$-coordinate. Their array is in the indicated image by specializing the $i$-coordinate to zero before reduction. Independence modulo $M_i$ shows that this map commutes with all simplicial pullbacks, including those that move the index zero.

Consider five order maps $\mathcal P(J)\to\mathcal P(I)$. On $[A,B]$ they form the chain of comparisons

$$
 [A,B]\ \le\ [A,B+i]\ \ge\ [A+i,B+i]\ \le\
 [\{i\},B+i]\ \ge\ [\{i\},\{i\}].
$$

Each adjacent inequality gives an order map on the product with $[1]$, by using the smaller value at zero and the larger at one. Along each such map a chain of support $K$ goes to one supported in $K+i$. Evaluate the original assignment, include into $C(K+i)$ and use the preceding reduction map. This gives a sequence of supported homotopies in $\overline C(K)$ from the reduction of the restricted assignment on $J$ to the constant assignment with value $x_i M_i$. Either direction of homotopy is allowed.

Starting at the original restricted assignment, lift these homotopies in succession by [prism](#8_chart/15_simplicial::lem::prism) along the $p_K$. The endpoint is a supported assignment $y$ in the original groups $C(K)$ whose entries all belong to the coset $x_i M_i$. At each singleton $j\in J$ the endpoints in every lifted homotopy are the endpoints of a $1$-simplex of $C(\{j\})$. They therefore agree modulo $M_j$. In particular $y_j$ agrees with $x_j$ modulo $M_j$.

Left multiply all arrays in $y$ by the constant $x_i^{-1}$. They give a supported assignment in the group $M_i$ with subgroups $M_i\cap M_j$ for $j\in J$, since differences along axis $j$ remain in $M_j$. By induction obtain $u\in M_i$ with $(x_i^{-1}y_j)^{-1}u\in M_i\cap M_j$ for all $j\in J$. Then $s=x_i u$ has every required coset. $\blacksquare$
