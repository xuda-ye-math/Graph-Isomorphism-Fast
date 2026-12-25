---
namespace: 4_matrix/10_growth
imports:
  - 1_parameters.md
  - 8_spans.md
  - 9_graphs.md
---

# From maximum increments to all short tuples

In the compact algorithm of [HJ](../references.md#references::ref::HJ) we need the spans of short tuples to be their ordinary field spans unless a target object has already been found. Use the maximum increments of [CL](../references.md#references::ref::CL). One more subspace test may give a target. Otherwise an evaluation at one point per input direction accounts for a whole maximal increment. Having already tested the graphs, we will read off that this maximum is one.

Assume stable bounded spans with the marks of [medians](9_graphs.md#4_matrix/9_graphs::def::medians) and the conclusion of [fields](9_graphs.md#4_matrix/9_graphs::lem::fields).

---

<a id="4_matrix/10_growth::def::plateau"></a>`def::plateau` << [4_matrix/9_graphs::def::medians](9_graphs.md#4_matrix/9_graphs::def::medians), [4_matrix/8_spans::def::slow](8_spans.md#4_matrix/8_spans::def::slow)

**Definition (Equal consecutive maxima).**
For input direction $i$ put

$$
                  m(t)=\max_{|b|\le t,\ x\in X_i}\nu(D_{b,x}).
$$

For $0\le t\le t_*$ these nondecreasing integers are at least one by the empty span and at most $2DC$ by [increment](8_spans.md#4_matrix/8_spans::lem::increment). Since $t_*-t_0=4DC$, choose $t_0\le t<t_*$ with $m(t)=m(t+1)=r$. Take a tuple $b$ of length at most $t$ attaining the maximum for some $x$. The point of the equality $m(t)=m(t+1)$ is that we can append a second vector after the first and still have the same upper bound on the increment. Use the notation

$$
      S=S_b,\qquad D_x=D_{b,x},\qquad
      A=\{x\in X_i:\nu(D_x)=r\},\qquad U=A-A .
$$

---

<a id="4_matrix/10_growth::lem::overlap"></a>`lem::overlap` << [def::plateau](#4_matrix/10_growth::def::plateau)

**Lemma (Many maximal increments).**
The set $A$ is a union of cells over $b$, disjoint from $S^i$. If $x,y\in A$ and $D_x\cap D_y=0$, then

$$
       S_{b,x,y}/S=D_x\oplus D_y,\qquad
       x+y\in A,\qquad D_{x+y}\subseteq D_x\oplus D_y .
$$

Put $\delta_0=2^{-j/2}$. For fixed $x\in A$ the disjointness condition fails for uniform $y\in A$ with probability at most $\delta_0$. For three independent uniform points of $A$ their increments fail to form a direct sum with probability at most $2\delta_0$. Moreover $U$ is a $K_i$-subspace containing $A$ and $S^i$, with

$$
                |A|\ge(1-2\delta_0)|U|,\qquad \dim_{\mathbb F_{p_i}} U>j .
$$

**Proof.**

1. **Equal maxima.** Membership is determined by the recorded dimensions. A member cannot lie in $S^i$ by [probability](8_spans.md#4_matrix/8_spans::lem::probability), so $|A|>p_i^j$. The same lemma gives invariance under adding $S^i$ and scaling by a nonzero field scalar, by adjoining and deleting entries.

   For disjoint increments the span after adjoining both points already has dimension at least $2r$ modulo $S$. The two consecutive maxima bound the two increments by $r$ each, proving equality. Replacing the points by $x+y,x$ gives the same span and hence each increment is still maximal. This proves the asserted inclusions.

2. **Disjointness.** Apply [probability](8_spans.md#4_matrix/8_spans::lem::probability) for $y$ to every vector in one of the directions in the span over $b,x$ outside the old span. The total failure probability is at most $D\,2^{-j+O(LDCw)}\le\delta_0$. For the third point $z$, condition on $x,y$. For each direction $a$ and each $v\in S_{b,x,y}^a\setminus S_b^a$ bound the probability that $v\in S_{b,z}^a$. The same count gives at most $\delta_0$ in total, hence $2\delta_0$ including the first pair.

3. **Differences.** For every $x\in A$ the overlap $|A\cap(A+x)|$ is at least $(1-\delta_0)|A|$. In particular every such $x$ belongs to $U$. For $v=x-x'$ with $x,x'\in A$, the symmetric difference satisfies

   $$
      |A\mathbin{\triangle}(A+v)|
         \le |A\mathbin{\triangle}(A+x)|+
             |A\mathbin{\triangle}(A+x')|\le4\delta_0 |A| .
   $$

   Thus every $v\in U$ has overlap at least $(1-2\delta_0)|A|$.

   The sum of any two such shifts still has positive overlap, so $U$ is closed under sums. It is closed under negatives and $K_i$-scalars by construction. Translation invariance of $A$ under $S^i$ puts $S^i$ in $U$. Summing overlaps over $U$ counts $|A|^2$ ordered pairs, giving the density assertion. The dimension bound follows from $|A|>p_i^j$. $\blacksquare$

---

<a id="4_matrix/10_growth::lem::evaluate"></a>`lem::evaluate` << [def::plateau](#4_matrix/10_growth::def::plateau)

**Lemma (One surjective evaluation).**
If the prime-field codimension of $U$ is at most $w$, there exists $z\in A$ such that for every direction $a$

$$
                  D_z^a=\{Fz+S^a:F\in\mathcal E_{ia}\}.
$$

**Proof.**

1. **Choice independent of the desired value.** For independent uniform $z,x,y\in U$ consider the seven points

   $$
                 z,\ x,\ y,\ z+x,\ z+y,\ x+y,\ z+x+y .
   $$

   Require all to be in $A$, their increments pairwise disjoint, and the first three increments a direct sum. Every pair of the seven forms is independent over the prime field, including in characteristic two, since their nonzero coefficient patterns are distinct. Thus any pair is uniform on $U^2$, and conditional on membership of that pair in $A^2$ it is uniform there. By [overlap](#4_matrix/10_growth::lem::overlap) and a union bound, failure has probability $O(\delta_0)$. Thus fix $z\in A$ with conditional success probability at least $1-\theta$, where $\theta=1/1000$. Only now fix a direction $a$ and $u_0\in D_z^a$.

2. **A partial addition rule.** For $x$ with $z,x,z+x\in A$ and increments pairwise disjoint, the projections of $D_{z+x}$ onto $D_z,D_x$ in their direct sum are injective by disjointness and [overlap](#4_matrix/10_growth::lem::overlap). They are isomorphisms in every direction, since their sums of dimensions are equal and no direction can gain dimension under projection. Define $g(x)$ in $X_a/S^a$ by

   $$
                     g(x)\in D_x^a,\qquad u_0+g(x)\in D_{z+x}^a .
   $$

   These conditions specify a unique value. Set $g(x)=0$ if the prerequisites fail. On the successful seven-point event, $u_0+g(x+y)$ lies in all three sums

   $$
             D_{z+x}^a+D_y^a,\qquad D_{z+y}^a+D_x^a,\qquad D_z^a+D_{x+y}^a
   $$

   by [overlap](#4_matrix/10_growth::lem::overlap) applied to the three decompositions of the last point. In the direct sum of $D_z^a,D_x^a,D_y^a$ its first component is $u_0$. The first two displayed sums therefore force the other components to be $g(x),g(y)$. Thus the additivity test on $x,y$ fails with probability at most $\theta$.

3. **Correction of all values.** For any $v\in U$ the differences $g(x+v)-g(x)$ and $g(y+v)-g(y)$ agree with probability at least $1-2\theta$ by the two additivity tests at $(x+v,y)$ and $(x,y+v)$. They are independent with the same distribution. The largest atom has probability at least this collision probability. Define $f(v)$ to be the resulting strict majority.

   For fixed shifts $v,v'$ the following three identities hold simultaneously at a uniform starting point $x$ with probability at least $1-6\theta>0$,

   $$
   \begin{aligned}
       f(v)&=g(x+v)-g(x),\\
       f(v')&=g(x+v+v')-g(x+v),\\
       f(v+v')&=g(x+v+v')-g(x).
   \end{aligned}
   $$

   Thus $f(v+v')=f(v)+f(v')$. For each fixed $v$, the majority estimate already shows that at least a fraction $1-2\theta$ of $x\in U$ have

   $$
              f(v)=g(x+v)-g(x)\in S_{b,v,x}^a/S^a .
   $$

   By definition $g(x)$ lies in $D_x^a$ even if its prerequisites fail. The inclusion follows by the same fact for $x+v$ and [probability](8_spans.md#4_matrix/8_spans::lem::probability), since adjoining $x+v$ to $b,v,x$ cannot enlarge its span.

   If a representative of $f(v)$ were outside $S_{b,v}^a$, the preceding inclusion would witness its membership in $S_{b,v,x}^a$ for at least a fraction $1-2\theta/(1-2\delta_0)$ of $x\in A$. Here we used $|A|\ge(1-2\delta_0)|U|$. This contradicts [probability](8_spans.md#4_matrix/8_spans::lem::probability) because $A$ is a union of cells over $b,v$ by projection. Thus $f(v)\in D_v^a$ for every $v$.

4. **Evaluation.** Choose $x$ satisfying the prerequisites of step 2 with $f(z)=g(x+z)-g(x)$. The two failure probabilities are at most $\theta$ and $2\theta$. Then

   $$
       f(z)-u_0=g(x+z)-(u_0+g(x))\in D_z^a\cap D_{z+x}^a=0.
   $$

   In different characteristics an additive map from $U$ to $X_a/S^a$ is zero, so $u_0=0$. In equal characteristic $f$ is prime-linear and has a global lift by [lift](9_graphs.md#4_matrix/9_graphs::lem::lift). The reverse inclusion follows by monotonicity of the spans. The random choices were only used for existence. $\blacksquare$

---

<a id="4_matrix/10_growth::thm::ordinary"></a>`thm::ordinary` << [def::plateau](#4_matrix/10_growth::def::plateau), [4_matrix/8_spans::def::target](8_spans.md#4_matrix/8_spans::def::target)

**Theorem (Ordinary spans unless a target is chosen).**
One can give a permitted target output, or use the following equality on both sides for every tuple of length at most $t_0$.

$$
                S_b^a=\operatorname{span}_{K_a}\{x\in b:x\in X_a\}.
$$

Here direction names distinguish all occurrences even on isomorphic spaces.

**Proof.**
1. **A possible subspace.** For each input direction compare the sequences of maxima in [plateau](#4_matrix/10_growth::def::plateau). If they disagree there is no solution. At the first admissible $t$ consider all tuples $b$ witnessing the maximum. If any one on the target gives $\operatorname{codim}_{\mathbb F_{p_i}}U>w$, take its subspace $U$ with $h=w$ since $\dim_{\mathbb F_{p_i}}U>j>w$ by [overlap](#4_matrix/10_growth::lem::overlap). For each source tuple of the same color form the difference set at the same direction and increment value and keep subspaces of the same dimension.

   Transport of records ensures coverage. The tuple itself is used only to prepare this list. By [slack](1_parameters.md#4_matrix/1_parameters::lem::slack) its log size, with zero replaced by one, is at most $LMt_*\le 12LDMw/C$. A source-only witness excludes a solution. These checks are within the working time by [stability](8_spans.md#4_matrix/8_spans::lem::stability).

2. **The maximum is one.** Otherwise on each side take any witnessing $b$. At the point $z$ of [evaluate](#4_matrix/10_growth::lem::evaluate) the increment is zero outside $i$ by [fields](9_graphs.md#4_matrix/9_graphs::lem::fields). In direction $i$ it is $(K_i z+S^i)/S^i$, of dimension one since $z\in A$ lies outside $S^i$. But $z$ attains the maximum. Thus $m(t)=1$ with $t\ge t_0$.

   Repeat for every input direction. For $|b'|<t_0$ and $x\in X_i$ outside $S_{b'}^i$ its line modulo $S_{b'}^i$ already accounts for one dimension, so is the entire increment. For $x\in S_{b'}^i$ the increment vanishes by [probability](8_spans.md#4_matrix/8_spans::lem::probability). Start with the empty span and adjoin entries in order. $\blacksquare$
