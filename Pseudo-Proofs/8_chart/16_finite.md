---
namespace: 8_chart/16_finite
imports:
  - 10_parents.md
  - 11_boundaries.md
  - 13_tuples.md
  - 14_brackets.md
  - 9_nodes.md
---

# Finite corrections on a tree

We pass from the group factorization of [boundary_chart](11_boundaries.md#8_chart/11_boundaries::thm::boundary_chart) to the finite tuple estimate of [HJ](../references.md#references::ref::HJ). A factorization of each coordinate separately might violate the edge equations. We need a product in which each factor is a passing tuple, and each factor uses one specified subgroup at **every** component.

Filter by the first level at which values may differ from the identity. At that level the test at each vertex is a normal subgroup condition. Once a value there has been factored sufficiently deep in the individual groups, extend each factor independently down the rest of the tree. This leaves an error trivial through the current level and avoids decomposing any of the actual edge ratios.

---

<a id="8_chart/16_finite::lem::colour"></a>`lem::colour` << [8_chart/14_brackets::def::series](14_brackets.md#8_chart/14_brackets::def::series)

**Lemma (Repeated factors in a bracket).**
Suppose $Q=Q_1\cdots Q_a$ with $a\ge1$ and each $Q_i$ normal in $Q$. For $N\triangleleft Q$ and $v\ge1$ put

$$
 b(v)=a(v-1)+1,\qquad
 N_v=\prod_{i=1}^a\left(N\cap\gamma_v(Q_i)\right).
$$

Then $[N,{}_{b(v)}Q]\le N_v$.

**Proof.**

Each $\gamma_t(Q_i)$ is characteristic in $Q_i$ and therefore normal in $Q$. Expand the repeated bracket of $N$ with $Q$ using [normals](14_brackets.md#8_chart/14_brackets::lem::normals) at each step. In each resulting left-nested bracket at least one index $i$ occurs at least $v$ times. At the first occurrence the bracket enters $Q_i$, at subsequent occurrences it advances by one lower central step there, and the intervening brackets preserve the current step by normality. It stays in $N$ throughout. The product of all terms is therefore inside $N_v$. $\blacksquare$

---

<a id="8_chart/16_finite::lem::edge"></a>`lem::edge` << [8_chart/13_tuples::def::tree](13_tuples.md#8_chart/13_tuples::def::tree), [8_chart/14_brackets::def::series](14_brackets.md#8_chart/14_brackets::def::series)

**Lemma (One edge correction).**
Use an edge $e$ of [tree](13_tuples.md#8_chart/13_tuples::def::tree). Let $H\le C$ have subnormal defect at most $d$ in $C$, meaning there is a chain of at most $d$ successive normal inclusions. For $v\ge1$ and $g\in\gamma_{d+v}(H)$ there is $\ell\in L_e\cap\gamma_v(H)$ such that $d_e(\ell g)=0$.

**Proof.**

The one-edge filtration in [root_lift](13_tuples.md#8_chart/13_tuples::lem::root_lift) uses only a subnormal chain for its last group. Use $H$ and $d$ there in place of $V_0$ and $a$, and take $m=d+v$. With $C=N_0\trianglerighteq\cdots\trianglerighteq N_d=H$ and $N_{d+i}=\gamma_{1+i}(H)$, the same argument gives

$$
 d_e(g)\in d_e(L_e\cap N_{m-1})=d_e(L_e\cap\gamma_v(H)).
$$

Choose a preimage $\ell$ of $-d_e(g)$ there. It acts by translation and the corrected value $\ell g$ still lies in $\gamma_v(H)$. $\blacksquare$

---

<a id="8_chart/16_finite::def::restriction"></a>`def::restriction` << [8_chart/13_tuples::def::tree](13_tuples.md#8_chart/13_tuples::def::tree), [8_chart/14_brackets::def::series](14_brackets.md#8_chart/14_brackets::def::series)

**Definition (Tuple restrictions).**
Let $\mathcal T^A$ denote the passing group of a tree of height $j$ as in [tree](13_tuples.md#8_chart/13_tuples::def::tree), with root normal group $A\le C$ and the stated edges. For any subgroup $H\le C$ denote by $T(H)$ its subgroup of tuples with every coordinate in $H$.

---

<a id="8_chart/16_finite::lem::prefix"></a>`lem::prefix` << [def::restriction](#8_chart/16_finite::def::restriction)

**Lemma (Factoring a sufficiently deep term).**
Suppose $Q=Q_1\cdots Q_a\le C$ with $a\ge1$, each $Q_i\triangleleft Q$, and each $Q_i$ is subnormal in $C$ of defect at most $d$. Set $T=T(Q)$, $Y=\prod_i T(Q_i)$ and $F_s=\{g\in T:g_w=1\text{ at all depths less than }s\}$. Then, for $0\le s\le j$,

$$
 [F_s,{}_{b(v_s)}T]\le YF_{s+1},
 \qquad v_s=1+(j-s)d,\qquad b(v)=a(v-1)+1.
$$

In particular

$$
 \gamma_{h_j}(T)\ \le\ Y,\qquad
 h_j=1+\sum_{s=0}^j b(v_s).
$$

**Proof.**

Each $F_s$ is normal in $T$ by projection. Each $T(Q_i)$ is normal in $T$ by coordinatewise conjugation, so $Y$ is a normal subgroup as well. At a vertex $w$ of depth $s$ the projection of $F_s$ lies in

$$
 N_w=\begin{cases}
 A\cap Q & \text{at the root},\\
 L_e\cap Q\cap\ker d_e & \text{at an incoming edge }e.
 \end{cases}
$$

In the second case the parent value is one. These groups are normal in $Q$ since $A,L_e$ are normal in $C$ and $d_e(x\ell x^{-1})=m_e(x)d_e(\ell)$ for $x\in C$, $\ell\in L_e$. There may be further restrictions from the levels below $w$.

For $g\in[F_s,{}_{b(v_s)}T]$ apply [colour](#8_chart/16_finite::lem::colour) to each projection to obtain

$$
 g_w=g_{w,1}\cdots g_{w,a},\qquad
 g_{w,i}\in N_w\cap\gamma_{v_s}(Q_i).
$$

For a fixed $i$ use all these values at depth $s$, with identity at every smaller depth. The tests through level $s$ hold by the definition of $N_w$. At depth $r\ge s$ each value in $\gamma_{v_r}(Q_i)$ can be extended over every outgoing edge with child in $\gamma_{v_{r+1}}(Q_i)$ by [edge](#8_chart/16_finite::lem::edge), since $v_r=d+v_{r+1}$ for $r<j$. This gives a full passing tuple in $T(Q_i)$.

Multiplying the tuples in order gives a member of $Y$ agreeing with $g$ through depth $s$. Their difference belongs to $F_{s+1}$. This proves the first inclusion using only full tuples. In $T/Y$ it lowers the image of $F_s$ to that of $F_{s+1}$ after $b(v_s)$ brackets. Since $F_0=T$ and $F_{j+1}=1$, the conclusion follows. $\blacksquare$

---

<a id="8_chart/16_finite::thm::finite_supply"></a>`thm::finite_supply` << [def::restriction](#8_chart/16_finite::def::restriction), [8_chart/9_nodes::def::rank](9_nodes.md#8_chart/9_nodes::def::rank), [8_chart/13_tuples::def::subtree](13_tuples.md#8_chart/13_tuples::def::subtree)

**Theorem (Uniform finite supply).**
Use the passing tree of [restriction](#8_chart/16_finite::def::restriction), including the choice in [subtree](13_tuples.md#8_chart/13_tuples::def::subtree) as a special case. For every $E\le G$ write $K_E=T(C\cap E)$. Fix a node $D$ with nonempty full parent list $(E_i)_{i\in I}$. There is one subgroup $S_D^0\le\mathcal T^A$ and, for all $i\in I$, subgroups $B_i\triangleleft S_D^0$ with $B_i\le K_{E_i}$ such that the following holds. For every nonempty $I_0\subseteq I$ of size at most $m=R+1$, put $J_{I_0}=\bigvee_{i\in I_0}E_i$. Then

$$
 \gamma_\eta\left((K_{J_{I_0}})^{[2]}\right)
       \ \le\ \prod_{i\in I_0} B_i,\qquad
 \eta= j+2 + m(2R+1)j(j+1)/2.
$$

In particular the same integer works for every boundary and every smaller height, and is polynomial in $R+j+1$.

**Proof.**

Apply [boundary_chart](11_boundaries.md#8_chart/11_boundaries::thm::boundary_chart) to the join $J$ of the entire parent list. Denote its normal subgroup by $K^\circ$ to distinguish it from tuple restrictions. Put

$$
 N=C\cap K^\circ,\qquad Q_i=N\cap E_i,\qquad
 S_D^0=T(N),\qquad B_i=T(Q_i).
$$

The groups $Q_i$ are normal in $N$ since $K^\circ$ normalizes each $E_i$. Thus $B_i$ is normal in $S_D^0$ by coordinatewise conjugation and satisfies the required containment. Also

$$
 Q_i\triangleleft N\triangleleft C\cap P_J
$$

and $C\cap P_J$ has defect at most $2r(J)+1$ in $C$ by the proof of [defect](10_parents.md#8_chart/10_parents::lem::defect). Indeed a saturated chain from $J$ to $G^\infty$ has $r(J)$ parent edges, each costing at most two normal steps, with one final normal step to $C$ after intersection. Since $D<J$ we have $r(J)\le R-1$ by [rank_drop](9_nodes.md#8_chart/9_nodes::lem::rank_drop). Thus $Q_i$ has defect at most $d=2R+1$ in $C$.

For the indicated sublist put $Q=\prod_{i\in I_0}Q_i$. Each factor is normal in $Q$. Every coordinate of the second derived subgroup of $K_{J_{I_0}}$ lies in $(C\cap J_{I_0})^{[2]}$, which is contained in $Q$ by [boundary_chart](11_boundaries.md#8_chart/11_boundaries::thm::boundary_chart) with $A=C$ there. The entire subgroup therefore lies in $T(Q)$, with all its original tuple tests. Apply [prefix](#8_chart/16_finite::lem::prefix) with $a=|I_0|$ and the preceding $d$. Its final $h_j$ is at most the stated $\eta$, since $\sum_{s=0}^j(j-s)=j(j+1)/2$. The lower central series is decreasing, so this uniform choice proves the theorem. $\blacksquare$
