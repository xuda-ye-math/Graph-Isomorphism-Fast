---
namespace: 4_matrix/9_graphs
imports:
  - 1_parameters.md
  - 5_dimension.md
  - 8_spans.md
---

# Recovering global maps from local constraints

The compact algorithm of [HJ](../references.md#references::ref::HJ) needs simultaneous control of the named vector directions. A linear map may send $x$ into a small extension span only on a large subspace of inputs, and only after a fixed tuple has been adjoined. We want to remove both qualifications. First, group such local maps by small rank distance. Then use the subspace median of their graphs as in [CL](../references.md#references::ref::CL). Stability forces this median to be the graph of an everywhere defined map with the desired property over the empty tuple. Distances, map ranks and codimensions of domains in this module are over the prime field.

---

<a id="4_matrix/9_graphs::def::maps"></a>`def::maps` << [4_matrix/8_spans::def::slow](8_spans.md#4_matrix/8_spans::def::slow)

**Definition (Local and global maps).**
For directions $i,a$ of the same characteristic $p$, take the following sets of $\mathbb F_p$-linear maps from $X_i$ to $X_a$, computed from the old data of a refinement round.

$$
\begin{aligned}
   \mathcal E_{ia}
     &=\{F:F x\in S_x^a\text{ for every }x\in X_i\},\\
   \mathcal L_{ia}
     &=\{T:\text{there exist }b,\ U\le X_i,\ |b|\le t_*,\
              \operatorname{codim}U\le w,\
              T x\in S_{b,x}^a\text{ for all }x\in U\}.
\end{aligned}
$$

A member of $\mathcal E_{ia}$ is called global and a member of $\mathcal L_{ia}$ local. A local map is specified on all of $X_i$, including its unrestricted values off $U$. A witness is the pair $b,U$. The empty tuple and full domain witness every global map. For directions of different characteristics set $\mathcal E_{ia}=0$.

---

<a id="4_matrix/9_graphs::lem::gap"></a>`lem::gap` << [def::maps](#4_matrix/9_graphs::def::maps)

**Lemma (Rank gap).**
At stability with bounded spans take $k\le2DC+1$ maps in $\mathcal L_{ia}$, concatenate witnessing tuples into $b_*$, and intersect witnessing domains to get $W$. For every $K_a$-linear combination $T$ of the maps one has

$$
   \operatorname{rank}T\le j/2
   \quad\Longrightarrow\quad
       T W\subseteq S_{b_*}^a\quad\text{and}\quad
       \operatorname{rank}T\le\operatorname{codim} W+ f_a C|b_*|.
$$

Maps of rank distance at most $j/2$ form equivalence classes in $\mathcal L_{ia}$ of rank diameter at most $3w$, and the number of classes is at most $p^{2D^2 C}$.

**Proof.**

1. **Gap.** For all $x\in W$ one has $Tx\in S_{b_*,x}^a$ by monotonicity. The length of $b_*$ is at most $w/8$ by [slack](1_parameters.md#4_matrix/1_parameters::lem::slack). If $v\in TW$ were outside $S_{b_*}^a$, the uniform distribution on the whole $X_i$ would satisfy

   $$
       \Pr[x\in W,\ Tx=v]\ge p^{-kw-j/2}>p^{f_a C(|b_*|+1)-j}
   $$

   for large $M$. Indeed $\operatorname{codim}W\le kw$ and the fibers of $T|_W$ have codimension at most $j/2$ in $W$. This contradicts [probability](8_spans.md#4_matrix/8_spans::lem::probability), since the whole $X_i$ is a union of cells over $b_*$. This proves the containment and then the rank bound. Two maps at distance at most $j/2$ therefore have distance at most $2w+2DCt_*<3w$. The triangle inequality and $6w<j/2$ give transitivity of this relation.

2. **Number of classes.** Select maps successively at rank distance greater than $j/2$ from every element of the $K_a$-span of those already chosen. If $k=2DC+1$ maps are reached, every nonzero combination has rank greater than $j/2$ by the last nonzero coefficient. Even restricted to $W$ and taken modulo $S_{b_*}^a$, its rank exceeds

   $$
                 j/2-kw-f_a C|b_*|> f_a k .
   $$

   The probability that such a combination vanishes there at uniform $x\in W$ is less than $p^{-f_a k}$. There are fewer than $p^{f_a k}$ nonzero combinations. Some $x$ would give $k$ independent values in $D_{b_*,x}^a$, contradicting [increment](8_spans.md#4_matrix/8_spans::lem::increment).

   A maximal selection thus has at most $2DC$ members. Each local map is within $j/2$ of a span element. By the gap applied to the difference, its distance to that element is at most $(2DC+1)w+DCw/8=o(j)$. Consequently two local maps assigned to the same span element are equivalent. The size of the span is at most $p^{2D^2 C}$, proving the bound without assuming that the span consists of local maps. $\blacksquare$

---

<a id="4_matrix/9_graphs::def::medians"></a>`def::medians` << [def::maps](#4_matrix/9_graphs::def::maps)

**Definition (Graph and subspace marks).**
Write $[T]$ for a graph in $X_i\oplus X_a$ and put

$$
                   d(H,R)=\dim H+\dim R-2\dim(H\cap R).
$$

For each ordered pair of directions of the same characteristic use these marks in every round.

- Leave the median marks blank if the bounded-span test fails, or the distance relation of [gap](#4_matrix/9_graphs::lem::gap) is not an equivalence relation with the stated count and diameter bounds. Otherwise for each class $\mathcal B$ take the greatest minimizer under inclusion of $\sum_{T\in\mathcal B}d(H,[T])$, over prime-field subspaces $H$ of the sum. Mark three unions for this ordered pair.

  For a selected subspace $H$, its vertical kernel is $\{y:(0,y)\in H\}$ and its domain is its projection to $X_i$. On $X_a$ mark the union of the vertical kernels. On the direction paired with $X_i$ mark the union of annihilators of the domains. On $X_i\times X_a$ mark the union of the selected subspaces which are graphs of maps on all of $X_i$.

- Leave the following two unary marks blank if $\dim_{\mathbb F_p}\mathcal E_{ia}>2D^2 C$. Otherwise over nonzero $F\in\mathcal E_{ia}$ mark the union of kernels of dimension at most $w$, and separately the union of annihilators of images whose annihilator has dimension at most $w$. Use the direction paired with $X_a$ in the latter case.

---

<a id="4_matrix/9_graphs::lem::median"></a>`lem::median` << [def::medians](#4_matrix/9_graphs::def::medians)

**Lemma (Existence and computation of the marks).**
The stated greatest minimizers exist, and these rules are equivariant marks within the working time of [target](8_spans.md#4_matrix/8_spans::def::target).

**Proof.**

1. **Greatest minimizer.** For fixed $R$, the function $\dim(H\cap R)$ is supermodular on subspaces, since

   $$
               (H_1\cap R)+(H_2\cap R)\subseteq(H_1+H_2)\cap R .
   $$

   Dimension itself satisfies equality in the modular identity. Thus the objective is submodular and its minimizers are closed under sum and intersection. This gives the unique greatest one. The distance satisfies the triangle inequality by intersecting $H\cap R$ and $R\cap S$ inside $R$. It is twice rank distance on graphs. When marks are made, the graph diameter is at most $6w$. Comparing with one graph bounds the optimal average by $6w$. Thus each minimizer is within $6w$ of some graph and within $12w$ of every graph of the class by the triangle inequality.

2. **Enumeration.** When the bounded-span test passes, list all eligible tuples $b$ and list the domains $U$ by common kernels of at most $w$ functionals. For each choose a basis of $U$ and extend it. Every basis vector of $U$ has at most $p^{DC(t_*+1)}$ choices of image by the span bound.

   The others have at most $p^M$ choices each. Enumerate and test the local condition on all of $U$, then deduplicate matrices. These enumerations cost at most $2^{O(LMw)}(I+2)^{O(1)}$ since $DC(t_*+1)\le w/50$ by [slack](1_parameters.md#4_matrix/1_parameters::lem::slack). The global space is also given directly by linear equations.

   Check the equivalence, number and diameter conditions by comparisons of these lists. In each eligible class take any member graph. Enumerate its subspaces of codimension at most $12w$ by linear equations and add at most $12w$ ambient vectors in all ways. The distance bound shows that every minimizer is included.

   Compute the objectives by linear algebra and take the greatest minimizing subspace. This costs a further fixed power of the same time bound. None of the choices of bases or starting graph affect the result. The intrinsic definitions, together with transport of the trace pairings, give the required equivariance. $\blacksquare$

---

<a id="4_matrix/9_graphs::lem::lift"></a>`lem::lift` << [def::medians](#4_matrix/9_graphs::def::medians)

**Lemma (Unique global lift).**
At stability with bounded spans and the stated marks, $|\mathcal E_{ia}|\le p^{2D^2 C}$ in equal characteristic, and the binary median mark is exactly the union of the graphs in $\mathcal E_{ia}$. For every $b,U$ of the sizes in [maps](#4_matrix/9_graphs::def::maps), every prime-linear map

$$
                    f:U\to X_a/S_b^a,\qquad f(x)\in D_{b,x}^a
$$

is induced on that domain and quotient by exactly one member of $\mathcal E_{ia}$.

**Proof.**
By [gap](#4_matrix/9_graphs::lem::gap) the median marks are made. The intersection of each greatest minimizer with a class graph has codimension at most $12w$ in both spaces by [median](#4_matrix/9_graphs::lem::median). That intersection projects injectively to the first coordinate.

It follows that the vertical kernel has dimension at most $12w$ and the domain has codimension at most $12w$. Each unary union thus has size at most $p^{2D^2 C+12w}<p^j$. Stable unary marks define unions of cells over the empty tuple. These two unions must lie in $S_{\varnothing}=0$. All greatest minimizers are therefore full graphs.

For each fixed $x$ the forward fiber of the binary mark has size at most $p^{2D^2 C}$. It is a union of cells over $x$ and so lies in $S_x^a$. This puts every selected graph in the global space, and by the distance bound it belongs to its original class. Two global maps in one class agree by [gap](#4_matrix/9_graphs::lem::gap) with empty witnesses and full domains. Every global map is local, proving the first assertions.

Lift $f$ linearly to $X_a$, then extend to the whole $X_i$. For $x\in U$ all representatives of $f(x)$ lie in $S_{b,x}^a$ because $S_b^a\subseteq S_{b,x}^a$. Thus this extension has witness $b,U$. Apply [gap](#4_matrix/9_graphs::lem::gap) to its difference from the unique global map in its class, using the empty witness for that global map. They agree on $U$ modulo $S_b^a$. Two global lifts have rank distance at most $w+f_a C |b|<j/2$, so must coincide. $\blacksquare$

---

<a id="4_matrix/9_graphs::lem::fields"></a>`lem::fields` << [def::medians](#4_matrix/9_graphs::def::medians), [4_matrix/8_spans::def::target](8_spans.md#4_matrix/8_spans::def::target)

**Lemma (Scalar maps or a target).**
At stability with bounded spans one can give a permitted target output or assume the following on both sides. For $a\ne i$ we have $\mathcal E_{ia}=0$, and $\mathcal E_{ii}=K_i$ acting by scalars.

**Proof.**
By [lift](#4_matrix/9_graphs::lem::lift) the last two unary marks are made. Their sizes are bounded by $p^{2D^2 C+w}<p^j$, so they contain no nonzero vectors by the empty span. Also any nonzero global map has rank greater than $j/2$ by [gap](#4_matrix/9_graphs::lem::gap). Thus any noninvertible nonzero target map has a kernel of dimension greater than $w$ or an image of codimension greater than $w$.

In either case select this subspace with $h=w$. The other dimension or codimension is the rank, greater than $j/2>w$, and $w\le M/(3D)$ by [scale](1_parameters.md#4_matrix/1_parameters::def::scale). List the corresponding subspaces of all global source maps of the same rank for this pair of directions. Transport carries global maps by $F\mapsto g_a F g_i^{-1}$, so the list covers every solution. Its log size is at most $2 L D^2 C\le12LDM w/C$. Failure of invertibility only on the source excludes a solution.

All remaining nonzero global maps are isomorphisms. The set $\mathcal E_{ii}$ contains $K_i$ since $S_x^i$ contains $x$ and is $K_i$-linear. It is closed under addition. For $F,H\in\mathcal E_{ii}$ we have

$$
               H(Fx)\in S_{Fx}^i\subseteq S_{x,Fx}^i=S_x^i
$$

by [probability](8_spans.md#4_matrix/8_spans::lem::probability). Thus it is closed under products. Each nonzero member has its inverse among its powers. The resulting finite division ring is a field by the class equation argument in [algebra](5_dimension.md#4_matrix/5_dimension::lem::algebra).

If the target has a nonzero global map between different directions, use its graph. If it has $F\in\mathcal E_{ii}\setminus K_i$, use the graph of $F$, eligible since $K_i[F]$ is a field strictly larger than $K_i$. In either case use $h=w$. List the graphs of all corresponding source maps. This covers every inverse image since transport conjugates the endomorphisms and preserves the scalar field. The same log count applies as for the subspace. A source-only occurrence rules out every solution. $\blacksquare$
