---
namespace: 8_chart/17_gauge
imports:
  - 11_boundaries.md
  - 14_brackets.md
  - 16_finite.md
  - 9_nodes.md
---

# A common commutator bound at each stage

The estimate of [finite_supply](16_finite.md#8_chart/16_finite::thm::finite_supply) controls each small subfamily of parents separately. To extend words down the node order we need one bound that works simultaneously for all parents being used at this node. The bound will depend on the rank difference up to a node containing those parents. We prove the commutator estimate of [HJ](../references.md#references::ref::HJ) in a group mapping onto the **entire** passing tuple group.

The families below are organized by which parents they span. At one rank step we use all families spanning a prescribed nonempty set of labels. In particular we can treat the join of a pair directly. To control the cost of repeating these steps we count leaves in bracket trees of a fixed height. All logarithms in this file are binary.

---

<a id="8_chart/17_gauge::def::flat"></a>`def::flat` << [8_chart/9_nodes::def::rank](9_nodes.md#8_chart/9_nodes::def::rank)

**Definition (The closure at a boundary).**
Fix a node $D$ and a nonempty list of distinct parents $(E_i)_{i\in I}$. Require a node $B$ containing them with $r(D)-r(B)\le t$, for some positive integer $t$. The list need not exhaust the parents below $B$. For nonempty $A\subseteq I$ put $J_A=\bigvee_{i\in A}E_i$ and

$$
 \operatorname{cl}(A)=\{i\in I:E_i\le J_A\},\qquad
 \operatorname{cl}(\varnothing)=\varnothing.
$$

A flat is a closed set. The height of the nonempty flats is the largest number of strict inclusions in a chain of such flats. A sublist spans a label $i$ if $i$ lies in its closure. The following statements also use $M=|I|$ and $m=R+1$.

---

<a id="8_chart/17_gauge::lem::flat"></a>`lem::flat` << [def::flat](#8_chart/17_gauge::def::flat)

**Lemma (Size and height).**
The operation $\operatorname{cl}$ is extensive, monotone and idempotent. Singletons are flats. Every nonempty set has a subset of at most $m$ elements with the same closure, and the height is at most $t-1$. Furthermore $M<q^t$.

**Proof.**

Joining all parents contained in $J_A$ leaves that join unchanged, giving idempotence. Extensivity and monotonicity are immediate. Distinct parents cannot contain one another. For a nonempty list take one parent and then add another only if the join strictly increases. Each such step, including the first one from $D$, decreases rank by at least one by [rank_drop](9_nodes.md#8_chart/9_nodes::lem::rank_drop), so at most $R$ parents suffice. A strict inclusion of nonempty flats implies strict enlargement of the join. Every such join lies in $(D,B]$, proving the height bound. Finally [parent_count](11_boundaries.md#8_chart/11_boundaries::lem::parent_count) gives $M\le[t]_q<q^t$. $\blacksquare$

---

<a id="8_chart/17_gauge::def::tree"></a>`def::tree` << [8_chart/14_brackets::def::series](14_brackets.md#8_chart/14_brackets::def::series)

**Definition (Bracket groups).**
A finite full binary tree has one leaf or two full binary subtrees at its root. Its height counts edges on the longest root-to-leaf path. For any group $X$ assign $X$ at each leaf, and at each other vertex the commutator subgroup of the two child groups. Denote the group at the root by $T(X)$ for the tree $T$. For positive integers $b,N$ let

$$
 D_N^b(X)=
 \left\langle T(X):
  T\text{ has height at most }b\text{ and at least }N\text{ leaves}
 \right\rangle .
$$

This is the trivial group if there is no such tree. The full binary tree with all leaves at depth $b$ gives $X^{[b]}$ and has $2^b$ leaves. The left-nested bracket for $\gamma_N(X)$ has $N$ leaves and height $N-1$. We will need the operation $W_\eta(X)=\gamma_\eta(X^{[2]})$ appearing in [finite_supply](16_finite.md#8_chart/16_finite::thm::finite_supply).

---

<a id="8_chart/17_gauge::lem::commutator_tree"></a>`lem::commutator_tree` << [def::tree](#8_chart/17_gauge::def::tree)

**Lemma (Packing and expanding bracket groups).**
The operations $D_N^b$ are characteristic, monotone for subgroup inclusions, decreasing in $N$, and commute with epimorphisms. The following estimates hold.

1. A tree on $X$ with height at most $b$ and at least $(b+2)u s$ leaves contains at least $s$ disjoint rooted subtrees with at least $u$ leaves each, for $u,s\ge1$. Its group is contained in the group on the compressed upper tree of these $s$ subtrees with their bracket groups substituted at the leaves.
2. Put $u_0=\eta(b+2)^2$. Then $D_{u_0}^b(X)\le W_\eta(X)$.
3. If $A_1,\ldots,A_a$ are normal in a common group with $a\ge1$, then

   $$
   D_{aN}^b(A_1\cdots A_a)\ \le\ \prod_{i=1}^a D_N^b(A_i).
   $$

**Proof.**

The formal properties follow by induction on trees and taking generated groups. Discarding a branch and suppressing its unary vertex gives a containing bracket group, because the group on the surviving branch is characteristic in $X$ and $[H,X]\le H$ for $H\triangleleft X$. With both branches retained use monotonicity. Thus pruning to any nonempty subset of leaves enlarges the bounding group.

1. **Packing subtrees.**
   Take the inclusion-minimal rooted subtrees of weight at least $u$, where weight counts leaves. They are disjoint and each has fewer than $2u$ leaves. For $u=1$ they are the individual leaves. If there are $t>0$ such subtrees, every remaining leaf lies in a branch off the union of their paths to the root. There are at most $tb$ such branches, each of weight less than $u$ since otherwise it would contain a further minimal subtree. The total is at most $t(b+2)u$. This proves the first count, and the containing group is obtained by pruning to all leaves of the selected subtrees and then compressing them.

2. **Forcing two derived steps in each subtree.**
   A tree of height at most $b$ with at least $b+2$ leaves has a vertex with both children nonleaves. Otherwise all nonleaves form a single path, giving at most $b+1$ leaves. At such a vertex the group is contained in $X^{[2]}$, and it stays there up to the root by normality. Pack $\eta$ of these subtrees using the first count with $u=b+2$. Their compressed upper tree gives a group in $\gamma_\eta(X^{[2]})$ by [normals](14_brackets.md#8_chart/14_brackets::lem::normals). This proves the second assertion. All pruning here took place inside $X$ before any substitution in another group.

3. **Expansion over normal factors.**
   Expand the tree on the product using [normals](14_brackets.md#8_chart/14_brackets::lem::normals) at every fork. Each mixed bracket has leaves labeled by the $A_i$. Some label occurs at least $N$ times. Keep just that label. Its bracket groups are normal in the common group, so the same pruning argument bounds the mixed bracket by the pruned group on that one factor. The product of the resulting $D_N^b(A_i)$ is a subgroup by normality, giving the inclusion. $\blacksquare$

---

<a id="8_chart/17_gauge::def::stage"></a>`def::stage` << [def::tree](#8_chart/17_gauge::def::tree)

**Definition (Uniform stage parameters).**
Take integers $m\ge2$, $\eta,\tau\ge1$ and a power of two $\ell\ge2$. Let

$$
 \begin{aligned}
 A_*&=1+\lceil\log(\ell m\eta)\rceil+\lceil\log(\tau+2)\rceil,
 & b&=64\tau A_*,\\
 u_0&=\eta(b+2)^2,
 & N_0&=1,\\
 N'_s&=(b+2)m u_0 N_s,
 & N_{s+1}&=((b+2)\ell)^2 N'_s.
 \end{aligned}
$$

For $0\le s\le\tau$ put $\Psi_s(X)=D_{N_s}^b(X)$, and for $0\le s<\tau$ put $Y_s(X)=D_{N'_s}^b(X)$. The intermediate threshold $N'_s$ is for factoring a product of at most $m$ normal subgroups. The threshold $N_{s+1}$ allows two successive applications of $\gamma_\ell$.

---

<a id="8_chart/17_gauge::lem::stage"></a>`lem::stage` << [def::stage](#8_chart/17_gauge::def::stage)

**Lemma (Two estimates for one stage).**
The groups $\Psi_s(X)$ decrease in $s$ from $\Psi_0(X)=X$, and $X^{[b]}\le\Psi_\tau(X)$. For $0\le s<\tau$ we have

$$
 \Psi_{s+1}(X)\le\gamma_\ell\bigl(\gamma_\ell(Y_s(X))\bigr).
$$

Suppose $W_\eta(X)\le A_1\cdots A_a$ for $1\le a\le m$, where the $A_i$ are normal subgroups of one group. All groups are compared in an ambient group, and $X$ need not normalize the group containing the $A_i$. Then

$$
 Y_s(X)\le \prod_{i=1}^a \Psi_s(A_i).
$$

**Proof.**

Use [commutator_tree](#8_chart/17_gauge::lem::commutator_tree). For any $N\ge1$ we have

$$
 D_{(b+2)\ell N}^b(X)\le\gamma_\ell(D_N^b(X)).
$$

Indeed pack $\ell$ subtrees of threshold $N$. Substituting their groups into the upper tree gives the inclusion by [normals](14_brackets.md#8_chart/14_brackets::lem::normals). Apply the inclusion twice, first with $N=(b+2)\ell N'_s$ and then with $N=N'_s$.

For the product estimate pack $mN_s$ subtrees of threshold $u_0$. Each group lies in $W_\eta(X)$, thus in the given product. Substitute that product in the upper tree after pruning in $X$. The upper tree still has height at most $b$ and has at least $aN_s$ leaves, so the third part of [commutator_tree](#8_chart/17_gauge::lem::commutator_tree) gives the desired product.

The thresholds increase, and $N_0=1$ allows a single leaf. We have

$$
 N_\tau=\bigl(\ell^2 m\eta (b+2)^5\bigr)^\tau,\qquad
 \log(b+2)\le 7+\log\tau+\log A_*\le7+2A_*.
$$

Consequently $\log N_\tau\le\tau(12A_*+35)\le b$. The full binary tree with all leaves at depth $b$ has $2^b$ leaves and bracket group $X^{[b]}$, proving the remaining claim. $\blacksquare$

---

<a id="8_chart/17_gauge::def::sectors"></a>`def::sectors` << [def::flat](#8_chart/17_gauge::def::flat)

**Definition (Normal subgroups indexed by flats).**
Given a group $S$ with normal subgroups $M_i$ for $i\in I$, define for each proper flat $F$ including the empty flat

$$
 R_F=\bigcap_{i\notin F}M_i,\qquad
 V_i=\prod_{F:\,i\notin F}R_F,\qquad
 L_C=\prod_{F:\,C\not\subseteq F}R_F
$$

for nonempty flats $C$. These products are of normal subgroups in $S$. In particular $V_i\le M_i$ and for nonempty $J\subseteq I$,

$$
 L_{\operatorname{cl}(J)}=\prod_{i\in J}V_i.
$$

Indeed $J\subseteq F$ is equivalent to $\operatorname{cl}(J)\subseteq F$ for a flat $F$. We will use the individual normal subgroups $R_F$ as well as the displayed product identity.

---

<a id="8_chart/17_gauge::lem::all_spans"></a>`lem::all_spans` << [def::sectors](#8_chart/17_gauge::def::sectors), [def::flat](#8_chart/17_gauge::def::flat)

**Lemma (Using all spanning sets at once).**
Fix $\varnothing\ne H\subseteq I$. Suppose $Y\le S$ satisfies $Y\le\prod_{i\in A}M_i$ whenever $|A|\le m$ and $H\subseteq\operatorname{cl}(A)$. Then

$$
 \gamma_{M+1}(Y)\le L_{\operatorname{cl}(H)}=\prod_{i\in H}V_i .
$$

**Proof.**

Replace $Y$ by its normal closure in $S$. This preserves all assumed inclusions. Put $Z_U=\bigcap_{i\in U}M_i$, with $Z_\varnothing=S$. Begin with the bound $Y\le Z_\varnothing$. When bounding a further commutator with $Y$, treat each current normal factor $Z_U$ separately using [normals](14_brackets.md#8_chart/14_brackets::lem::normals).

If $H\not\subseteq\operatorname{cl}(I\setminus U)$, the flat $F=\operatorname{cl}(I\setminus U)$ omits some member of $H$ and contains $I\setminus U$. Thus $Z_U\le R_F\le L_{\operatorname{cl}(H)}$, which remains a bound after any further brackets. Otherwise choose $A\subseteq I\setminus U$ of size at most $m$ with $H\subseteq\operatorname{cl}(A)$ by [flat](#8_chart/17_gauge::lem::flat). Then

$$
 [Z_U,Y]\le \prod_{i\in A}[Z_U,M_i]\le\prod_{i\in A}Z_{U\cup\{i\}}.
$$

Each unfinished factor therefore increases $|U|$ at every step. After $M$ brackets even $U=I$ belongs to the finished case since the empty set is closed. This proves the assertion. $\blacksquare$

---

<a id="8_chart/17_gauge::def::parameters"></a>`def::parameters` << [def::stage](#8_chart/17_gauge::def::stage), [def::flat](#8_chart/17_gauge::def::flat), [8_chart/16_finite::def::restriction](16_finite.md#8_chart/16_finite::def::restriction)

**Definition (Parameters for the cone).**
For the whole formal rank cap $R$, tree height bound $j$, and parameter $t$ of [flat](#8_chart/17_gauge::def::flat), take

$$
 \begin{aligned}
 m&=R+1,& \tau&=R,\\
 \eta&=j+2 + m(2R+1)j(j+1)/2,
 & \ell&=2^{\lceil t\log q\rceil}.
 \end{aligned}
$$

Use these same numbers in [stage](#8_chart/17_gauge::def::stage) at every node. They give $\ell\ge M+1$ and $\log\ell\ge h+1$ for the height $h$ of the nonempty flats of each chosen list satisfying [flat](#8_chart/17_gauge::def::flat) with this $t$, by [flat](#8_chart/17_gauge::lem::flat). The resulting integer $b$ satisfies

$$
 b=O\left((R+1)\big((t+1)\log(2q)+\log(2+R+j)\big)\right)
$$

by direct substitution.

---

<a id="8_chart/17_gauge::thm::gauge"></a>`thm::gauge` << [def::parameters](#8_chart/17_gauge::def::parameters), [def::sectors](#8_chart/17_gauge::def::sectors), [8_chart/16_finite::def::restriction](16_finite.md#8_chart/16_finite::def::restriction)

**Theorem (Simultaneous bound for a join).**
Take any surjection $\theta:\mathcal F\to\mathcal T^A$ onto the passing group of [restriction](16_finite.md#8_chart/16_finite::def::restriction). For any subgroup in the latter group use a tilde for its full preimage under this same map. Take a list as in [flat](#8_chart/17_gauge::def::flat) with [parameters](#8_chart/17_gauge::def::parameters). Use $S_D^0,B_i,K_E$ of [finite_supply](16_finite.md#8_chart/16_finite::thm::finite_supply) from the full list at $D$, retaining just the indicated $B_i$. For $0\le s<\tau$ take

$$
 S=\widetilde S_D^0,\qquad M_i=\Psi_s(\widetilde B_i)
$$

and [sectors](#8_chart/17_gauge::def::sectors) inside $S$. Then $M_i\triangleleft S$ and $M_i\le\Psi_s(\widetilde K_{E_i})$. For every $\varnothing\ne H\subseteq I$,

$$
 \Psi_{s+1}(\widetilde K_{J_H})
       \le\gamma_\ell(L_{\operatorname{cl}(H)})
       =\gamma_\ell\left(\prod_{i\in H}V_i\right).
$$

**Proof.**

The finite bound holds for every nonempty sublist of at most $m$ chosen parents, since it held for every such sublist of the full boundary. Its join in the chart is unchanged. We use closures, flats and products indexed only by the chosen parents. Normality follows from normality of the original $B_i$ in $S_D^0$, full preimages and the characteristic operations of [commutator_tree](#8_chart/17_gauge::lem::commutator_tree). Monotonicity gives the containment in $\Psi_s(\widetilde K_{E_i})$.

For every nonempty $A_0\subseteq I$ of size at most $m$, the finite supply gives

$$
 W_\eta(\widetilde K_{J_{A_0}})\le\prod_{i\in A_0}\widetilde B_i.
$$

Indeed its image is in the finite product by [finite_supply](16_finite.md#8_chart/16_finite::thm::finite_supply), and the kernel of $\theta$ belongs to each displayed factor. This uses only the image of the lower central and derived operations, without identifying them with full preimages.

Fix $H$ as in the assertion. For every such $A_0$ spanning all of $H$ we have $J_H\le J_{A_0}$. By [stage](#8_chart/17_gauge::lem::stage),

$$
 Y=Y_s(\widetilde K_{J_H})\le Y_s(\widetilde K_{J_{A_0}})
          \le\prod_{i\in A_0} M_i.
$$

There is at least one such $A_0$ by [flat](#8_chart/17_gauge::lem::flat), so $Y\le S$. All these inclusions hold for the same $Y$. Apply [all_spans](#8_chart/17_gauge::lem::all_spans) and $\ell\ge M+1$ to obtain $\gamma_\ell(Y)\le L_{\operatorname{cl}(H)}$. The two lower central operations in [stage](#8_chart/17_gauge::lem::stage) now give

$$
 \Psi_{s+1}(\widetilde K_{J_H})
 \le\gamma_\ell(\gamma_\ell(Y))
 \le\gamma_\ell(L_{\operatorname{cl}(H)}).
$$

The final equality is the product identity of [sectors](#8_chart/17_gauge::def::sectors). $\blacksquare$
