---
namespace: 8_chart/9_nodes
imports:
  - 1_frames.md
  - 3_thin.md
  - 5_orbits.md
---

# The finite family of perfect subgroups

We construct the formal family of subgroups in [HJ](../references.md#references::ref::HJ). Keep a finite ambient [cover](1_frames.md#8_chart/1_frames::def::cover) $G\to\operatorname{SL}(V)$ with scalar projection $\pi$ and $p$-group kernel $P$. The field is $F=\mathbb F_q$, $q=p^f$, and $n=\dim_F V$. All subgroup inclusions in this file are actual inclusions in $G$.

For any point $y$ and $D\le G_y$, the coset $gD$ determines $gy$. We will use the perfect terminal inside $G_y$ over a suitable pointwise scalar. Its rank adds the dimensions of the two fixed spaces to the moving count of the relative grades of the kernel. The formal family also includes subgroups for which no point has been specified. This permits taking joins, and gives us a common subgroup for each list of sufficiently small total rank.

---

<a id="8_chart/9_nodes::def::node"></a>`def::node` << [8_chart/1_frames::def::frame](1_frames.md#8_chart/1_frames::def::frame), [8_chart/1_frames::def::cover](1_frames.md#8_chart/1_frames::def::cover), [8_chart/5_orbits::def::grades](5_orbits.md#8_chart/5_orbits::def::grades)

**Definition (Pointwise scalar and relative grades).**
A subgroup $D$ under consideration is perfect with scalar image $T_D=T(U(D),L(D))$ in the sense of [frame](1_frames.md#8_chart/1_frames::def::frame). Its ordinary size is $s(D)=\dim U(D)+\dim L(D)$. Here $U(D),L(D)$ denote the two fixed spaces of its scalar. We also write $\mathfrak m(D)=(U(D),L(D))$. Its relative grades are those from $P$ to $P_D$ in [grades](5_orbits.md#8_chart/5_orbits::def::grades), using conjugation by $D$. The kernel $P_D$ acts trivially on each grade. When testing thinness we first use a full middle of $T_D$ as in [structure](1_frames.md#8_chart/1_frames::lem::structure).

Fix a positive integer $R$ with $n\ge100(R+1)+100$. All ordinary sizes in the definition of the family are at most $R$. This reserve leaves the middle and the intersections of the short complementary supports used below of dimension at least $30$.

---

<a id="8_chart/9_nodes::lem::support"></a>`lem::support` << [def::node](#8_chart/9_nodes::def::node)

**Lemma (Choice of support).**
For $s(D)\le R$, thinness and the two total moving multiplicities of the grades are independent of the full middle used. If a paired frame $X$ contains $\mathfrak m(D)$ and the dimension of its complement is at least $15$, thinness on a full middle implies thinness on $S_X$ with the same multiplicities. Conversely, for the same range of dimensions, thinness on $S_X$ suffices.

**Proof.**

The completion choices in [completion](1_frames.md#8_chart/1_frames::lem::completion) realize full middles on complements of minimal completions. Two such completions of rank at most $R$ have a common extension of rank at most $4R$, by completing the sum in both signs. Thus [inheritance](5_orbits.md#8_chart/5_orbits::lem::inheritance) applies on their common support. For a given $X$ take a minimal completion inside it. Restriction gives the forward assertion. For the converse use [promotion](3_thin.md#8_chart/3_thin::lem::promotion) on that middle, since the supported group has at least four axes. $\blacksquare$

---

<a id="8_chart/9_nodes::def::rank"></a>`def::rank` << [def::node](#8_chart/9_nodes::def::node)

**Definition (Rank and nodes).**
When the indicated grades are thin write $u(D)$ for their moving count and set

$$
 r(D)=s(D)+u(D).
$$

A node is such a subgroup with $r(D)\le R$. The formal family $\mathcal D$ consists of all nodes, ordered by inclusion. A strict ancestor of $D$ is any $E\in\mathcal D$ with $D<E$. A parent is a strict ancestor with no intermediate node. A family is upward closed if it contains all strict ancestors of each member.

---

<a id="8_chart/9_nodes::lem::static_interval"></a>`lem::static_interval` << [8_chart/1_frames::def::cover](1_frames.md#8_chart/1_frames::def::cover), [8_chart/5_orbits::def::grades](5_orbits.md#8_chart/5_orbits::def::grades)

**Lemma (Zero relative movement).**
Let $D\le E$ be perfect subgroups over the same scalar $T=T(U,L)$ with middle dimension at least $15$. If all the grades from $P_E$ to $P_D$ are static on a full middle, then $D=E$. This assertion has no rank cap and applies in any finite $p$-cover with this scalar.

**Proof.**

Write $H=P_E$, $C=P_D$ and $H_i=H\cap P_i$. The action of $D$ on each relative grade factors through the scalar by [grade_action](5_orbits.md#8_chart/5_orbits::lem::grade_action). Since the middle normally generates the pointwise scalar by [normal_generation](1_frames.md#8_chart/1_frames::lem::normal_generation), the action of $D$ is trivial. Thus

$$
 [H_i,D]\le H_{i+1}C.
$$

We have $E=HD=H_0D$ since $D$ already covers the scalar. Suppose $E=H_iD$. Then $H_{i+1}D$ is normal in $E$ since $H_{i+1}$ is normal and $H_i$ conjugates $D$ into $H_{i+1}D$. The quotient is a $p$-group as it is an image of $H_i$, hence trivial by perfection. Thus $E=H_{i+1}D$ at every step, ending with $E=D$. $\blacksquare$

---

<a id="8_chart/9_nodes::lem::rank_drop"></a>`lem::rank_drop` << [def::rank](#8_chart/9_nodes::def::rank), [8_chart/5_orbits::def::grades](5_orbits.md#8_chart/5_orbits::def::grades)

**Lemma (Upward closure and strict rank loss).**
Let $D$ be a node and let $E\ge D$ be perfect with pointwise scalar $T_E$ whose mark has ordinary size at most $R$. Then $E$ is a node, $\mathfrak m(E)\subseteq\mathfrak m(D)$, and on any full middle $S$ of $T_D$ we have

$$
 u(D)-u(E)=m_S(P_E,P_D).
$$

A strict inclusion strictly lowers $r$. The family is stable under conjugation. The group generated by two nodes is a node, with mark given by intersection in each sign.

**Proof.**

The fixed spaces give mark containment by [structure](1_frames.md#8_chart/1_frames::lem::structure). The two subintervals cut by $P_E$ in the old relative chain are thin on $S$ and have total multiplicities adding to the old ones. Indeed use [inheritance](5_orbits.md#8_chart/5_orbits::lem::inheritance) on lower and upper endpoints and [refinement](5_orbits.md#8_chart/5_orbits::lem::refinement) on the concatenation. The chosen $S$ is the complement of a short frame containing $\mathfrak m(E)$, so [support](#8_chart/9_nodes::lem::support) gives thinness and the formula for $E$. For distinct marks the ordinary size drops. For equal marks [static_interval](#8_chart/9_nodes::lem::static_interval) shows that a proper inclusion must lose a moving copy.

Conjugation transports the fixed spaces and the characteristic series, preserving all the tests. The generated group of two perfect groups is perfect because its commutator subgroup contains each generator group. Its scalar is the pointwise stabilizer of the intersection by [join](1_frames.md#8_chart/1_frames::lem::join). The first assertion now gives its eligibility. $\blacksquare$

---

<a id="8_chart/9_nodes::lem::canonical_restriction"></a>`lem::canonical_restriction` << [def::rank](#8_chart/9_nodes::def::rank), [8_chart/1_frames::def::cover](1_frames.md#8_chart/1_frames::def::cover)

**Lemma (Canonical restriction).**
For a node $E$ and a mark $(U,L)$ containing $\mathfrak m(E)$ with $\dim U+\dim L\le R$, set $T_0=T(U,L)$ and $D=E[T_0]$. Then $D$ has thin grades and $u(D)=u(E)$.
In particular $D$ is a node when $\dim U+\dim L+u(E)\le R$. If a node $B\le E$ has this scalar $T_0$, then $B\le D$, and equality holds exactly when $u(B)=u(E)$.

**Proof.**

By [restriction](1_frames.md#8_chart/1_frames::lem::restriction) we have $[P_E,D]\le P_D$. Thus the grades from $P_E$ to $P_D$ are static on the middle of $T_0$. The old grades from $P$ to $P_E$ restrict to this middle with unchanged counts by [support](#8_chart/9_nodes::lem::support). Concatenation by [refinement](5_orbits.md#8_chart/5_orbits::lem::refinement) proves the first part. Any such $B$ is perfect in the preimage, hence is in its terminal. Since $u(E)\le u(B)$ by [rank_drop](#8_chart/9_nodes::lem::rank_drop), this terminal lies in the rank cap too. Apply [rank_drop](#8_chart/9_nodes::lem::rank_drop) at the same mark for the equality assertion. $\blacksquare$

---

<a id="8_chart/9_nodes::lem::record_terminal"></a>`lem::record_terminal` << [def::rank](#8_chart/9_nodes::def::rank), [8_chart/5_orbits::def::grades](5_orbits.md#8_chart/5_orbits::def::grades)

**Lemma (A prescribed point and the name of its subgroup).**
Let $y$ be a point of a $G$-set. Suppose $T=T(U,L)\le\pi(G_y)$ for a mark of ordinary size $s\le R$. Suppose the orbit grades of $y$ are thin of moving count $m$ on a full middle of $T$ or on $S_X$ for a completion $X$ leaving at least $15$ axes. Then $D_y=G_y[T]$ has thin relative grades of count $m$, and is a node for $s+m\le R$. We have

$$
 P_{D_y}\le P_y\le N_P(D_y).
$$

In particular the orbit of $D_y$ under $P$ by conjugation is an image of the point orbit, and on the same middle its orbit grades are thin of count at most $m$.

If the mark is the minimal one of [minimal_mark](1_frames.md#8_chart/1_frames::cor::minimal_mark) with prescribed columns transported as part of the data, the assignment $y\mapsto D_y$ is equivariant for the full action on those data.

**Proof.**

If needed, choose a minimal completion inside $X$ and promote the orbit grades on that full middle by [promotion](3_thin.md#8_chart/3_thin::lem::promotion). The kernel $P_y$ normalizes the entire scalar preimage in $G_y$, hence its terminal by [restriction](1_frames.md#8_chart/1_frames::lem::restriction). Also $[D_y,P_y]\le P_{D_y}$. Consequently the interval from $P_y$ to $P_{D_y}$ adds only static grades by [grade_action](5_orbits.md#8_chart/5_orbits::lem::grade_action). Concatenate by [refinement](5_orbits.md#8_chart/5_orbits::lem::refinement) and use [support](#8_chart/9_nodes::lem::support).

For $a\in P$ the normalizer inclusion gives the well-defined orbit map $ay\mapsto a D_y a^{-1}$. The stabilizer of $D_y$ in $P$ contains $P_y$, so the count follows from [inheritance](5_orbits.md#8_chart/5_orbits::lem::inheritance). The same scalar acts through lifts in $G_y$ over $T$ since this whole preimage normalizes its terminal. For the last assertion the transported mark and full preimage are intrinsic by [minimal_mark](1_frames.md#8_chart/1_frames::cor::minimal_mark), and taking terminals commutes with conjugation. $\blacksquare$

---

<a id="8_chart/9_nodes::lem::common_terminal"></a>`lem::common_terminal` << [def::rank](#8_chart/9_nodes::def::rank), [8_chart/1_frames::def::cover](1_frames.md#8_chart/1_frames::def::cover)

**Lemma (One subgroup for a short list).**
Let $D_1,\ldots,D_b$ be nodes with $2\sum_i r(D_i)\le R$. There is one node $Z\le D_i$ for every $i$. More precisely there is a full paired frame $X$ containing all their marks such that

$$
 \operatorname{rank} X+u(Z)\le\sum_i r(D_i),\qquad
 Z=\left(\bigcap_i D_i\right)[S_X],\qquad
 u(Z)\le\sum_i u(D_i).
$$

In particular an actual map given by a single element modulo $Z$ has well-defined restrictions modulo every listed subgroup and every one of its ancestors.

**Proof.**

For the empty list take $X$ empty and $Z=G^\infty$ by [record_terminal](#8_chart/9_nodes::lem::record_terminal) at a fixed point. Suppose now the list is nonempty. Use the actual $G$-sets of left cosets $G/D_i$ and their identity cosets $y_i$. These have exact stabilizers $D_i$ and orbit grades from $P$ to $P_{D_i}$. Complete the sum of the marks to a frame of rank at most $\sum_i s(D_i)$ by [completion](1_frames.md#8_chart/1_frames::lem::completion). Its complementary scalar is covered by each $G_{y_i}$ and the counts there equal $u(D_i)$ by [support](#8_chart/9_nodes::lem::support).

Write $X_0$ for this frame and $A=\pi^{-1}S_{X_0}$. Take the affine prefixes of [actual](5_orbits.md#8_chart/5_orbits::lem::actual) in $A$ for the individual points. Concatenate them, restricting the actions in the $i$-th prefix to the subgroups fixing the earlier points. This is a prefix at the tuple $y=(y_1,\ldots,y_b)$ with count $\sum_i u(D_i)$, since [prefix](5_orbits.md#8_chart/5_orbits::def::prefix) requires no coverage for intermediate groups.

Apply part 3 of [affine_prefix](5_orbits.md#8_chart/5_orbits::lem::affine_prefix) with $B=A$. The kernel is $P$ and at least $15$ axes remain even after allowing the entire count. We get an extension $X$ of $X_0$ with $S_X$ covered by $A_y$ and

$$
 \operatorname{rank}X-\operatorname{rank}X_0+m_{A,S_X}(y)
     \le \sum_i u(D_i).
$$

The orbit grades are those for $G$ on this support, since the kernel and the lifts here are unchanged. Use [record_terminal](#8_chart/9_nodes::lem::record_terminal) with the full mark of $X$, of ordinary size $2\operatorname{rank}X$. Thus $u(Z)=m_{A,S_X}(y)$, giving both bounds and

$$
 r(Z)=2\operatorname{rank}X+u(Z)\le2\sum_i r(D_i)\le R.
$$

Each containment follows from the joint point stabilizer. Restriction of left cosets is well-defined under subgroup inclusion. $\blacksquare$
