---
namespace: 8_chart/19_intervals
imports:
  - 10_parents.md
  - 11_boundaries.md
  - 1_frames.md
  - 3_thin.md
  - 5_orbits.md
  - 7_sections.md
  - 9_nodes.md
---

# The rank of a common descendant

The rank of a node has two parts. One counts scalar columns, the other counts moving factors of the kernel. In a refinement of a point, a moving factor can pay for a new column or for movement in the kernel. To obtain an estimate with leading constant one we have to separate these two uses.

Write $T(a)$ for the pointwise scalar of a signed mark $a$ in $V$ as in [frame](1_frames.md#8_chart/1_frames::def::frame), and $s(a)$ for its ordinary size. The field is $F=\mathbb F_q$ of characteristic $p$, and $n=\dim_F V$. We use the usual dimension bound $n\ge100(R+1)+100$. The rank cap $R\ge1$ and the order by inclusion are as in [rank](9_nodes.md#8_chart/9_nodes::def::rank).

---

<a id="8_chart/19_intervals::lem::index"></a>`lem::index` << [8_chart/1_frames::def::frame](1_frames.md#8_chart/1_frames::def::frame)

**Lemma (Increasing a scalar mark).**
For signed marks $a\subseteq a'$ of ordinary size at most $2R$, let $H\le T(a)$ preserve the two spaces of $a'$ setwise. For the minimum paired rank $r'$ of a completion of $a'$ we have

$$
 (n-r')\bigl(s(a')-s(a)\bigr)\le\log_q[T(a):H].
$$

**Proof.**

Write $a=(U,L)$ and $a'=(U',L')$. By [completion](1_frames.md#8_chart/1_frames::lem::completion) use a minimal paired completion of $a'$, giving $V=B\oplus W$ with $U'\le B$, $L'\le B^\vee$ and $\dim W=n-r'$. Consider products

$$
 \begin{pmatrix}1&Y\\0&1\end{pmatrix}
 \begin{pmatrix}1&0\\X&1\end{pmatrix}
$$

with $X:B\to W$ killing $U$ and $Y:W\to B$ annihilated by $L$. Both factors belong to $T(a)$. Choose $X$ once for each map $U'/U\to W$ and $Y$ once for each map $L'/L\to W^\vee$ given by $\lambda\mapsto\lambda Y$, possible by extension of linear maps.

The image of $L'$ under the dual action is the graph of $\lambda\mapsto-\lambda Y$, so determines the chosen $Y$. Undo the first factor. The image of $U'$ now records the graph of $X|_{U'}$ and determines the chosen $X$. Thus all $q^{(n-r')(s(a')-s(a))}$ resulting pairs are distinct. Each coset of $H$ gives only one pair. $\blacksquare$

---

<a id="8_chart/19_intervals::def::chain"></a>`def::chain` << [8_chart/1_frames::def::cover](1_frames.md#8_chart/1_frames::def::cover), [8_chart/5_orbits::def::grades](5_orbits.md#8_chart/5_orbits::def::grades), [8_chart/3_thin::def::thin](3_thin.md#8_chart/3_thin::def::thin)

**Definition (Observations over a pointwise scalar).**
Use a finite $p$-cover $G\to\operatorname{SL}(V)$ with kernel $P$ and scalar projection $\pi$. For $Y\le G$ write $P_Y=P\cap Y$. Start with $J\le G$ with $\pi J=T(a_0)$, $s(a_0)\le2R$. Take a chain

$$
            J=J_0\ge J_1\ge\cdots\ge J_b
$$

in which $J_i$ acts affinely on an elementary module $Q_i$ with zero stabilizer $J_{i+1}$, for $0\le i<b$. The linear part must be the restriction via $\pi$ of a $T(a_0)$-action. Require $Q_i$ thin on a full middle of $T(a_0)$, with moving count $m_i\le R$. We assume either

$$
               s(a_0)+\sum_{i<b}m_i\le 2R
$$

or that there is a mark of size at most $2R$ containing $a_0$ with pointwise scalar in $\pi J_b$.

For $J_i$ use the least mark $a_i$ of size at most $2R$ containing $a_0$ with pointwise scalar in $\pi J_i$. Whenever a candidate exists the least one is given by [minimal_mark](1_frames.md#8_chart/1_frames::cor::minimal_mark). The initial mark remains $a_0$ and the marks increase by inclusion. The proof below establishes existence through the chain also under the numerical hypothesis alone.

---

<a id="8_chart/19_intervals::lem::observations"></a>`lem::observations` << [def::chain](#8_chart/19_intervals::def::chain), [8_chart/5_orbits::def::grades](5_orbits.md#8_chart/5_orbits::def::grades)

**Lemma (Obtaining the affine actions from points).**
Let $\widehat G$ be a finite $p$-cover of $T(a_0)$ with kernel $\widehat P$, containing $J$ with the same projection on $J$. For each of a list of points $y$ in $\widehat G$-sets assume that $\widehat G_y$ covers $T(a_0)$. Use the orbit grades of each point with the characteristic series of $\widehat P$.

There is a chain from $J$ to its joint point stabilizer with affine actions and linear parts as in [chain](#8_chart/19_intervals::def::chain), using these very orbit grades as modules, one point after another. The assertion about actions is independent of the thinness and final mark conditions.

**Proof.**

At a point $y$ use its partial observations $\widehat P_i y$ in the order of the central series $\widehat P_i$ of [grades](5_orbits.md#8_chart/5_orbits::def::grades). The first is fixed by all of $\widehat G$ by scalar coverage, and the last is the point. Retain all preceding observations. Over $\widehat P_i y$ take $\widehat P_{i+1}y$ as origin. The set of finer observations is a torsor for

$$
 Q_i=\widehat P_i/
       \bigl(\widehat P_{i+1}(\widehat P_i\cap\widehat G_y)\bigr)
$$

by transitivity and centrality. An element preserving the old observation is $u h$ with $u\in\widehat P_i$ and $h\in\widehat G_y$. It acts by the image of $u$ and the linear action of $h$, which depends only on the scalar by centrality. This gives the stated action of the current subgroup. These are the orbit grades by [grade_action](5_orbits.md#8_chart/5_orbits::lem::grade_action). $\blacksquare$

---

<a id="8_chart/19_intervals::lem::balance"></a>`lem::balance` << [def::chain](#8_chart/19_intervals::def::chain), [8_chart/9_nodes::def::rank](9_nodes.md#8_chart/9_nodes::def::rank)

**Lemma (Sharing each moving factor).**
For a chain as in [chain](#8_chart/19_intervals::def::chain), every least mark exists. Put $Z=J_b[T(a_b)]$ and use any full middle $S$ of $T(a_b)$. The relative grades from $P_J$ to $P_Z$ are thin on $S$ using the lifts in $Z$, and

$$
          s(a_b)-s(a_0)+m_S(P_J,P_Z)\le \sum_{i<b}m_i .
$$

**Proof.**

1. **Translations in one step.** Suppose $a_i$ has been obtained. Write $T_i=T(a_i)$. On any full middle of $T_i$, the module $Q_i$ is still thin with moving count $m_i$. Indeed a minimal completion of $a_0$ can be taken inside the completion defining that middle by [completion](1_frames.md#8_chart/1_frames::lem::completion). To change the full middle of $T(a_0)$, complete the sum of the two minimal frames in both signs, losing at most $8R$ axes overall. Restrict first to that common support and apply [promotion](3_thin.md#8_chart/3_thin::lem::promotion) on the second middle. Restrict each moving simple from that larger middle by [thin](3_thin.md#8_chart/3_thin::def::thin).

   Let $L_i$ be the image of $P_{J_i}$ acting by translations on $Q_i$. Normality makes it a $T_i$-submodule. Write $z_i$ for its moving count on the full middle. The quotient $Q_i/L_i$ is thin there with count $m_i-z_i$. The action of $J_i\cap\pi^{-1}T_i$ on this quotient factors through $T_i$ since all kernel translations have been removed.

2. **Paying for scalar motion.** Apply [affine_mark](7_sections.md#8_chart/7_sections::lem::affine_mark) to the displacement of zero in this quotient. We have $s(a_i)+m_i+3\le3R+3\le n$. Adding at most $m_i-z_i$ signed columns to $a_i$ gives a mark $a^*$ with

   $$
             T(a^*)\le\pi J_{i+1}.
   $$

   Indeed each such scalar has a lift in $J_i$ moving zero into $L_i$. Multiplication on the left by a member of $P_{J_i}$ cancels that displacement and fixes the scalar.

   Under the numerical hypothesis in [chain](#8_chart/19_intervals::def::chain), induction gives $s(a^*)\le s(a_0)+\sum_{j\le i}m_j\le2R$. In this case $a^*$ is a candidate. Under the alternative hypothesis a candidate at every step is supplied by the final mark. Even if $s(a^*)>2R$, intersect $a^*$ with that candidate in both signs. The intersection is eligible by [join](1_frames.md#8_chart/1_frames::lem::join), since the sum of sizes is at most $5R$.

   Thus $a_{i+1}$ exists and in both cases $a_{i+1}\subseteq a^*$. We obtain

   $$
           s(a_{i+1})-s(a_i)\le m_i-z_i.
   $$

3. **Paying for the kernel.** The translation map gives an isomorphism

   $$
          P_{J_i}/P_{J_{i+1}}\longrightarrow L_i .
   $$

   It is equivariant for $Z$ since the latter fixes the origin in every earlier step. On $S$ the action on $L_i$ is through the scalar with moving count $z_i$, by the same completion and restriction argument as in part 1. The interval from $P_{J_b}$ to $P_Z$ is static since $[P_{J_b},Z]\le P_Z$ by [restriction](1_frames.md#8_chart/1_frames::lem::restriction). All these series are invariant under the preimage of $S$ in $Z$, and the actions on their grades and on the ambient relative grades factor through $S$. By [refinement](5_orbits.md#8_chart/5_orbits::lem::refinement) we obtain thinness and

   $$
           m_S(P_J,P_Z)=\sum_{i<b}z_i .
   $$

   Adding the inequalities of part 2 gives the result. $\blacksquare$

---

<a id="8_chart/19_intervals::lem::meet"></a>`lem::meet` << [8_chart/9_nodes::def::rank](9_nodes.md#8_chart/9_nodes::def::rank), [8_chart/1_frames::def::cover](1_frames.md#8_chart/1_frames::def::cover)

**Lemma (A relative common descendant).**
For nodes $D_i\le B$ in a finite nonempty list, suppose that

$$
              r(B)+\sum_i\bigl(r(D_i)-r(B)\bigr)\le R
$$

or that a common descendant exists. There is a greatest common descendant $Z=\bigwedge_i D_i$ and

$$
          r(Z)-r(B)\le\sum_i\bigl(r(D_i)-r(B)\bigr).
$$

For the empty list inside the interval below $B$ take $Z=B$.

**Proof.**

Write $a_D=\mathfrak m(D)$ and $P_D=P\cap D$ as in [node](9_nodes.md#8_chart/9_nodes::def::node). Put $a_0=\sum_i a_{D_i}$, separately on each sign. Since every summand contains $a_B$,

$$
        s(a_0)-s(B)\le\sum_i\bigl(s(D_i)-s(B)\bigr).
$$

Use the identity coset points $y_i$ of the $B$-sets $B/D_i$. On a full middle of $T_{D_i}$ the interval from $P_B$ to $P_{D_i}$ is thin with count $u(D_i)-u(B)$ by [rank_drop](9_nodes.md#8_chart/9_nodes::lem::rank_drop). We can use the characteristic central series of $P_B$ here. Indeed compare it with the series induced from $P$ by [refinement](5_orbits.md#8_chart/5_orbits::lem::refinement). The acting lifts are in $D_i$, so their kernel lies in $P_B$ and the action on the internal grades factors through the scalar. The same counts hold off any short paired frame containing $a_{D_i}$ by completing minimally inside that frame and restricting.

1. **The chain at the joint stabilizer.** If there is a common descendant, its mark contains $a_0$, so $s(a_0)\le R$. Under the rank inequality instead we have

   $$
    s(a_0)+\sum_i(u(D_i)-u(B))
    \le s(B)+\sum_i(r(D_i)-r(B))\le R.
   $$

   In either case take

   $$
           J=\widehat G=B\cap\pi^{-1}T(a_0).
   $$

   The scalar is covered since $T(a_0)\le T_B$, and $P_J=P_B$. Use [observations](#8_chart/19_intervals::lem::observations) at all $y_i$. Every stabilizer in $\widehat G$ of an individual point covers $T(a_0)$. On a full middle of this scalar the modules for $y_i$ have total moving count $u(D_i)-u(B)$ by the interval calculation above. Thus each count is at most $R$. The mark of a given common descendant supplies a candidate at the final step. Under the rank inequality the sum just bounded gives the numerical hypothesis in [chain](#8_chart/19_intervals::def::chain).

2. **The terminal at the least final mark.**
   For the terminal $Z$ at the least final mark $a_b$, [balance](#8_chart/19_intervals::lem::balance) gives

   $$
         s(a_b)-s(a_0)+m_S(P_B,P_Z)
                      \le\sum_i (u(D_i)-u(B)).
   $$

   Here $S$ is a full middle of $T(a_b)$. The grades from $P$ to $P_B$ remain thin on $S$ with count $u(B)$ by [support](9_nodes.md#8_chart/9_nodes::lem::support). Concatenation by [refinement](5_orbits.md#8_chart/5_orbits::lem::refinement) now gives thinness for $Z$, with $u(Z)=u(B)+m_S(P_B,P_Z)$. Together with the estimate for $s(a_0)$ this proves the required rank inequality.

3. **Eligibility and maximality.** The terminal lies in every $D_i$. Any node below all the $D_i$ has mark containing $a_0$ and a scalar covered by the final joint stabilizer. Hence its mark contains $a_b$ and perfection puts it in $Z$ by [restriction](1_frames.md#8_chart/1_frames::lem::restriction).

   Under the rank cap on the sum, part 2 gives $r(Z)\le R$. Under the other hypothesis, apply the preceding containment to the known common descendant. Then $s(a_b)\le R$ and [rank_drop](9_nodes.md#8_chart/9_nodes::lem::rank_drop) proves that $Z$ is a node as well. $\blacksquare$

---

<a id="8_chart/19_intervals::cor::modular"></a>`cor::modular` << [8_chart/9_nodes::def::rank](9_nodes.md#8_chart/9_nodes::def::rank)

**Corollary (Rank on intervals).**
For $X\le Y$ and any $C$,

$$
      r(Y)-r(Y\vee C)\le r(X)-r(X\vee C).
$$

If $D,E$ have any common descendant, then

$$
       r(D\wedge E)+r(D\vee E)=r(D)+r(E).
$$

In particular the node intervals are modular lattices.

**Proof.**

Take a parent chain from $X$ to $Y$ and join it with $C$. Each original step has rank difference one by [immediate](10_parents.md#8_chart/10_parents::lem::immediate). It becomes equality or a single parent step by [exchange](11_boundaries.md#8_chart/11_boundaries::lem::exchange), applied to the join of the lower endpoint with $C$. Thus $r(X\vee C)-r(Y\vee C)\le r(X)-r(Y)$, as required.

Take $X=D\wedge E$, $Y=D$, $C=E$ for one direction of the equality. For the other use [meet](#8_chart/19_intervals::lem::meet) under $B=D\vee E$. In an interval all meets exist by its lower endpoint and the same lemma. If $A\le C$ in that interval and $B$ is also in it, then

$$
        A\vee(B\wedge C)\le(A\vee B)\wedge C.
$$

Using the equality twice on each side and $A\wedge(B\wedge C)=A\wedge B$, $(A\vee B)\vee C=B\vee C$, gives identical ranks. By [rank_drop](9_nodes.md#8_chart/9_nodes::lem::rank_drop) the two nodes are equal. $\blacksquare$

---

<a id="8_chart/19_intervals::lem::ancestor_bound"></a>`lem::ancestor_bound` << [8_chart/9_nodes::def::rank](9_nodes.md#8_chart/9_nodes::def::rank)

**Lemma (Counting all ancestors).**
In an interval $[D,B]$ of length $d=r(D)-r(B)$ the number of nodes $X$ at height $k=r(D)-r(X)$ is at most the number $G_q(d,k)$ of $k$-subspaces of $F^d$. Equality at every height is possible. Write $h_*$ for the maximum number of strict ancestors of one node, with zero allowed. Then

$$
             1+h_*\le 16q^{\lfloor R^2/4\rfloor}.
$$

**Proof.**

Use height in the interval, increasing from zero to $d$. It satisfies the valuation identity by [modular](#8_chart/19_intervals::cor::modular). Call elements at heights $1$ and $d-1$ atoms and coatoms respectively.

1. **Coatoms missing an atom.** For $d\ge1$ fix an atom $E$. At most $q^{d-1}$ coatoms fail to contain $E$. This is immediate for $d=1$. For $d\ge2$ take $Z\ge E$ of height two. For a coatom $Y$ missing $E$ we have $Z\vee Y=B$.
   Thus $Z\wedge Y$ is an atom different from $E$, with at most $q$ choices by [line](11_boundaries.md#8_chart/11_boundaries::lem::line). Above each choice $Z\wedge Y$, in the interval ending at $B$, the element $Y$ is a coatom missing its atom $Z$. Induction gives at most $q^{d-2}$ choices per case.

2. **Counting a level.** Use induction on $d$ with the endpoints clear. Fix an atom $E$. Among nodes at height $0<k<d$, those containing $E$ number at most $G_q(d-1,k-1)$ by induction in $[E,B]$. Every other node $X$ gives a join $X\vee E$ of height $k+1$, by [modular](#8_chart/19_intervals::cor::modular). There are at most $G_q(d-1,k)$ possible joins. For a given join, $X$ is a coatom missing $E$ below it, giving at most $q^k$ choices. The same decomposition for subspaces at a fixed line gives

   $$
        G_q(d,k)=G_q(d-1,k-1)+q^k G_q(d-1,k).
   $$

   Indeed complements of the fixed line in a given $(k+1)$-space are graphs of maps from one complement to the line. This proves the bound. With trivial kernel and $D=T(U,0)$, $\dim U=d\le R$, the interval up to $\operatorname{SL}(V)$ consists exactly of the $T(U',0)$ for $U'\le U$, giving equality by annihilators.

3. **Summing.** Counting ordered independent lists and dividing by the number of ordered bases gives

   $$
      G_q(d,k)=q^{k(d-k)}
            \prod_{i=1}^{k}\frac{1-q^{-(d-k+i)}}{1-q^{-i}}
            \le4 q^{k(d-k)}.
   $$

   Indeed the product of denominator factors after the first is at least $1-\sum_{i\ge2}2^{-i}=1/2$. For $k=\lfloor d/2\rfloor-a$, $a\ge0$, the loss from $\lfloor d^2/4\rfloor$ in the exponent is at least $a$. Sum the geometric series on the two halves by symmetry, and use $B=G^\infty$ of rank zero by [record_terminal](9_nodes.md#8_chart/9_nodes::lem::record_terminal). $\blacksquare$
