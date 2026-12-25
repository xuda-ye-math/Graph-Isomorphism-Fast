---
namespace: 10_horizontal/1_obstruction
imports:
  - ../8_chart/1_frames.md
  - ../8_chart/3_thin.md
  - ../8_chart/5_orbits.md
  - ../9_flags/12_chains.md
  - ../9_flags/14_rows.md
  - ../9_flags/19_lifts.md
  - ../9_flags/1_interval.md
  - ../9_flags/6_names.md
  - ../9_flags/7_witness.md
---

# The obstruction to a common prescription

For the residual rows of [HJ](../references.md#references::ref::HJ), the local data are characters on row groups<sup>[residual](../9_flags/14_rows.md#9_flags/14_rows::lem::residual)</sup>. To use them together we need the sum of the character values to vanish whenever the corresponding rows sum to zero. Agreement on common restrictions by itself would not guarantee this.

For example, consider three equations on three bits, one on each pair. The prescriptions

$$
             t_1+t_2=0,\qquad t_2+t_3=0,\qquad t_1+t_3=1
$$

allow both values on every single bit. Yet the three rows sum to zero and their right sides sum to one. In character notation the inconsistent sum is $1/2$ in $\mathbb Q/\mathbb Z$. This example only illustrates the obstruction among rows.

We turn a relation into a boundary first in an ambient coefficient system. Projecting the bounding chain modulo the rows gives a cycle of degree one. If this cycle bounds after increasing the rank, the relation is already a boundary **in the rows** there. Comparable-frame agreement then suffices. To implement these steps we use decorated vertices, with an actual perfect subgroup at each frame and incidence by reverse subgroup inclusion<sup>[source](../9_flags/19_lifts.md#9_flags/19_lifts::def::source)</sup>.

All coefficients are finite abelian $p$-groups. We keep the operating group and homogeneous groups on a single inherited source. Let $n_*$ be the stable scalar floor of [name](../9_flags/6_names.md#9_flags/6_names::def::name).

---

<a id="10_horizontal/1_obstruction::lem::base_path"></a>`lem::base_path` << [9_flags/19_lifts::def::source](../9_flags/19_lifts.md#9_flags/19_lifts::def::source), [9_flags/19_lifts::def::start](../9_flags/19_lifts.md#9_flags/19_lifts::def::start)

**Lemma (Paths of relative rank one).**
In a relative source $\mathcal Y(H,W)$ any two vertices at the base frame $W$ can be joined by a sequence of base vertices in which each consecutive pair has a common upper vertex of relative rank at most one. If they are below or equal to a prescribed $v$, the entire path, including these common upper vertices, may be taken below or equal to $v$. Require $n_*+4$ axes outside $W$ and in the latter case $n_*+2$ outside the frame of $v$.

**Proof.**

1. **Tagged paths.** Lift the endpoints to tagged base starts, in the prescribed case taking starts fixed by $A_v$. Such lifts exist by [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention), since the stabilizer of a tag is the terminal. Their difference is the boundary of an integral chain of one-cells by [cells](../9_flags/19_lifts.md#9_flags/19_lifts::lem::cells).
   Each cell has a common witness at a mark of size at most one, so one axis in total suffices for its whole support. The endpoints are in the same component of the graph linking any two starts of one such support. Indeed the sum of coefficients of this boundary on each component is zero because the individual cell boundaries have augmentation zero.

2. **A joint upper vertex for a cell.** Take the intersection $J$ of the stabilizers of all starts in its support. The least mark of this joint subgroup has size at most one by [least](../9_flags/7_witness.md#9_flags/7_witness::lem::least). In the prescribed case $A_v\le J$ and this mark lies in the frame of $v$ relative to $W$. By [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion) complete the mark to a full frame $F$ over $W$ of relative rank at most one, inside that upper frame if prescribed.

   The scalar image of $J$ contains the full complementary scalar off $F$, since the latter fixes the least mark pointwise. Each start stabilizer is an allowed terminal, so the common upper source at $F$ is $\mathcal Y(J[F],F)$ by part 3 of [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention). It has a base vertex.
   In the prescribed case it contains $v$ because $A_v\le J$ and $A_v$ is perfect. Retain at $F$ a subgroup of $A_v$ minimal over the scalar of $v$. By part 2 of the same theorem the resulting base vertex lies below or at $v$. This vertex is above every contributing start after forgetting the tags. Replacing the steps of the graph path by these incidences proves the claim. $\blacksquare$

---

<a id="10_horizontal/1_obstruction::def::active"></a>`def::active` << [9_flags/14_rows::def::exposure](../9_flags/14_rows.md#9_flags/14_rows::def::exposure), [9_flags/14_rows::def::row_condition](../9_flags/14_rows.md#9_flags/14_rows::def::row_condition), [9_flags/19_lifts::def::source](../9_flags/19_lifts.md#9_flags/19_lifts::def::source), [8_chart/3_thin::def::thin](../8_chart/3_thin.md#8_chart/3_thin::def::thin)

**Definition (Active coefficient and row systems).**
Use the positions and operating cover $G$ of one [exposure](../9_flags/14_rows.md#9_flags/14_rows::def::exposure). Assume the scalar coverage of point stabilizers and the thin grade bounds of the exposure with the inherited reserve at every completion used.
In particular $r$ bounds the completion rank of each mark $\mu_y$, and $L_y(X)$ denotes the perfect point terminal at a completion $X$. Let $R_y$ be the transported thin point coefficients in which the rows take values, and use $D_X\le\bigoplus_{y\in Y_X} R_y$ for the current row groups. They are transported, extend by zero for comparable frames, and satisfy the row condition at parameters $a,D_0$ on the range used. In particular one may use the residual groups of [residual](../9_flags/14_rows.md#9_flags/14_rows::lem::residual) in place of the raw rows. We take $D_0\ge n_*+a+4$ by enlargement.

1. Use the decorated source with $K=G$, zero base, and $m$ rounds of universal starts, where $m$ bounds the moving counts of all the positions. For $x=(X,A_x)$ call $y$ active at $x$ when $y\in Y_X$ and $A_x\le L_y(X)$.
2. Write $R=\bigoplus_{y\in Y}R_y$. Use the subgroups of $R$ and their quotient

   $$
   M(x)=\bigoplus_{\substack{y\in Y_X\\ A_x\le L_y(X)}} R_y^{A_x},
   \qquad D(x)=D_X\cap M(x),\qquad F(x)=M(x)/D(x).
   $$

   The support of a tuple is the set of positions with nonzero entries. In particular a row in $D(x)$ must vanish at all inactive positions of $Y_X$. Projecting arbitrary rows of $D_X$ to the active positions could give a larger group.

---

<a id="10_horizontal/1_obstruction::lem::pointing"></a>`lem::pointing` << [def::active](#10_horizontal/1_obstruction::def::active), [9_flags/6_names::def::occurrence](../9_flags/6_names.md#9_flags/6_names::def::occurrence)

**Lemma (Point occurrences).**
For each $y\in Y_X$, the terminal $L_y(X)$ is an occurrence of rank at most $m$ in $G[X]$. It contains an allowed terminal at $X$. At an active position $R_y^{A_x}=R_y^{L_y(X)}$. Incidence gives actual inclusions on $M,D$ and induced maps on $F$, all equivariant under the operating group.

**Proof.**
The point stabilizer covers $S_X$ in $G[X]$ by [point_terminal](../9_flags/14_rows.md#9_flags/14_rows::lem::point_terminal). The relative grades for the kernel of $G[X]$ inherit thinness and the multiplicity bound by [inheritance](../8_chart/5_orbits.md#8_chart/5_orbits::lem::inheritance). Thus [cut](../9_flags/6_names.md#9_flags/6_names::lem::cut) gives the occurrence and its rank. Take a minimal subgroup of this terminal over $S_X$. Retaining it in the original universal construction puts the resulting allowed terminal inside $L_y(X)$ by [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention).

When $A_x\le L_y(X)$, both cover the same scalar and this terminal acts on $R_y$ through that scalar. They therefore have identical fixed groups. For $x\le z$ over $X\le Z$ the group $A_z$ is perfect, contained in $A_x$ and over $S_Z$. If $y$ is active at $x$, then

$$
    A_z\le (L_y(X)\cap\pi^{-1}S_Z)^\infty=L_y(Z)
$$

by [point_terminal](../9_flags/14_rows.md#9_flags/14_rows::lem::point_terminal). Thus $y$ stays active and its new fixed group contains the earlier one. The zero extensions of rows are genuine by hypothesis. These inclusions give the indicated maps on all three systems by taking intersections and quotients. Transport preserves all defining conditions. $\blacksquare$

---

<a id="10_horizontal/1_obstruction::lem::activation"></a>`lem::activation` << [def::active](#10_horizontal/1_obstruction::def::active)

**Lemma (Simultaneous activation).**

1. Let $X$ have at least $D_0$ exterior axes. Every row in $D_X$ is a sum of terms each belonging to $D(x')$ for some vertex $x'$ over a frame $X'\ge X$ with $\operatorname{rk}X'\le\operatorname{rk}X+a$.
2. More generally take $x=(X,A_x)$ and a finite tuple at positions of $Y_X$. Suppose a perfect subgroup of $A_x$ fixes all its positions and values individually, and maps onto the scalar off $X$ with at most $g$ extra paired axes protected inside the complement of $X$. At one upper vertex $x'\ge x$ with $\operatorname{rk}X'-\operatorname{rk}X=g$ all these positions are active and their entries are fixed by $A_{x'}$, provided the rank is admissible. This includes simultaneous entries on fixed copies of thin coefficients and their transported pointwise subquotients.

**Proof.**

1. **Raw terms.** Apply the row condition with the entire complementary block and $G[X]$, using the identity local maps and no additional constraints. For one term take the enlarged frame $X'$ given by its common fixing subgroup $B$. For each occupied $y$, perfection puts $B$ inside $L_y(X')$ by [point_terminal](../9_flags/14_rows.md#9_flags/14_rows::lem::point_terminal).

   Since the latter acts through the scalar, the term's values are fixed by that whole terminal. Retain one minimal subgroup of $B$ in the universal construction at $X'$. By [pointing](#10_horizontal/1_obstruction::lem::pointing) and simultaneous [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention), the resulting terminal lies in every occupied $L_y(X')$. The term is in $M(x')$. Its zero extension is a row at $X'$, proving membership in $D(x')$.

2. **Pointed terms.** Pad the protected axes to a frame $X'$ at the desired gap. Inside the given fixing group take a minimal subgroup $M'$ over $S_{X'}$. For the set $S$ of indicated positions, the same point-terminal argument gives

   $$
          M'\ \le\ A_x\cap\bigcap_{y\in S} L_y(X').
   $$

   By part 2 of [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention), the allowed terminal $A_{x'}$ retaining $M'$ lies in this entire intersection. In particular $x\le x'$. On each occupied coefficient $M'$ and $A_{x'}$ have the same action image, since both cover $S_{X'}$ inside $L_y(X')$. This also holds on the stated copies and subquotients. Thus the values are fixed there. $\blacksquare$

---

<a id="10_horizontal/1_obstruction::lem::zero_chains"></a>`lem::zero_chains` << [def::active](#10_horizontal/1_obstruction::def::active), [9_flags/1_interval::def::chains](../9_flags/1_interval.md#9_flags/1_interval::def::chains)

**Lemma (Relations in the ambient coefficients).**
If $w_0\ge r+2$ and there are $n_*+4$ axes outside that cutoff, summing entries gives an isomorphism

$$
         H_0(P_{\le w_0},M)\ \longrightarrow\ R
$$

on the decorated source $P$. In particular every zero-chain through $w_0$ with zero sum bounds through that same rank.

**Proof.**

1. **Over one completion.** Use ordinary $H_0$ through rank $w_0$. Summation kills edge boundaries because the maps of $M$ are actual inclusions. The direct sum by positions is preserved. Fix a position $y$ and a minimum full completion $C$ of $\mu_y$, of rank $c\le r$.

   At frames $X\ge C$ the vertices where $y$ is active form exactly the relative source with host $L_y(C)$ at $C$. Indeed this is an allowed host by [pointing](#10_horizontal/1_obstruction::lem::pointing), and $L_y(C)[X]=L_y(X)$ by [point_terminal](../9_flags/14_rows.md#9_flags/14_rows::lem::point_terminal). Perfection puts a terminal over $X$ contained in $L_y(C)$ inside this restriction.

   Under $L_y(C)$ split $R_y$ into a fixed group and elementary signed summands on the complementary space. At an active vertex over $X\ge C$, the available entries at $y$ are exactly the fixed group and the entries of the respective signs on $X\ominus C$. Indeed the terminal covers $S_X$ and the remaining scalar has no nonzero fixed vector of either sign.

2. **An additive class.** A fixed entry gives a single class on this relative cap by connectivity. For a nonzero vector in one signed summand impose its line on the appropriate list off $C$. All vertices there admit that entry and give the same class. Both assertions follow from [interval](../9_flags/19_lifts.md#9_flags/19_lifts::thm::interval) in degree zero, since the relative cap has height $w_0-c\ge2$ and a single line has completion rank one.

   Send zero to zero. For additivity in a signed summand take a paired frame off $C$ of rank at most two containing the span of the two vectors in that sign by [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion). Evaluate both vectors and their sum at one vertex over that extension by [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention). Additivity on the fixed group holds already at the base. Summing over summands now gives a homomorphism $f_C:R_y\to H_0(P_{\le w_0},M)$. At every active vertex over a frame containing $C$ it gives the class of each available entry.

3. **Changing the completion.** Suppose $C,C'$ are minimum completions contained in a common full $U$ of rank at most $c+1$. For each full $X\ge U$ through $w_0$, choose an active vertex over $X$. Then $f_C$ and $f_{C'}$ agree on $R_y^{L_y(X)}$ by part 2. These subgroups generate $R_y$. Indeed split at $U$ itself and add just one paired axis to $U$ to obtain each vector of a signed summand. This costs rank at most $c+2$.

   All minimum completions are linked by such steps. Use [interval](../9_flags/19_lifts.md#9_flags/19_lifts::thm::interval) in degree zero on the unrestricted source with mark $\mu_y$ through rank $c+1$. Every minimum completion occurs and the marked order is connected. Project a path to its frames. The ranks alternate between $c$ and $c+1$ on strict steps, giving the required pairs.

   Finally every full frame containing $\mu_y$ contains a minimum completion by [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion). Thus the common map gives the class of each entry at any active vertex. Summing these maps over $y$ gives an inverse to summation in both directions. $\blacksquare$

---

<a id="10_horizontal/1_obstruction::thm::compatibility"></a>`thm::compatibility` << [def::active](#10_horizontal/1_obstruction::def::active), [9_flags/12_chains::def::transition](../9_flags/12_chains.md#9_flags/12_chains::def::transition)

**Theorem (Compatibility from first homology).**
Let $b$ be a rank of interest and set

$$
 b'=\max(b+a,r+2) .
$$

Assume that the transition on $H_1(F)$ from $b'$ to $w\ge b'$ is zero. Require $\dim V\ge\max(b+D_0,w+n_*+4)$. Suppose for all frames through $w$ there are characters on $D_X$ compatible under extension by zero between comparable frames. Then the characters at frames through $b$ annihilate every relation on their zero extensions in $R$.

**Proof.**

1. **Representing and connecting a relation.** Let the sum of finitely many rows at ranks at most $b$ be zero in $R$. By [activation](#10_horizontal/1_obstruction::lem::activation) split the rows into a zero-chain $d$ in $D$ at ranks at most $b+a$. Each term in a split is still in its original $D_X$, and its value under the character agrees with the value after activation. The sum of the entries of $d$ in $R$ is zero. By [zero_chains](#10_horizontal/1_obstruction::lem::zero_chains) take a one-chain $c$ in $M$ at ranks through $b'$ with $\partial c=d$.

2. **Filling modulo rows.** The projection $\bar c$ to $F$ is a cycle. By the hypothesis fill it through $w$. Lift the filling to a two-chain $e$ of $M$ there. Each chain entry uses its first vertex, so these lifts exist separately by surjectivity at the vertices. Then

   $$
   c-\partial e\in C_1(P_{\le w},D),\qquad
   \partial(c-\partial e)=d ,
   $$

   where $P$ is the decorated source. Indeed the image of $c-\partial e$ in $F$ is zero, so its entry at every edge belongs to $D$ at the first vertex of that edge. The equality for its boundary follows from $\partial^2=0$.

3. **Evaluation.** At a decorated vertex restrict the character on its ordinary $D_X$ to $D(x)$. These restrictions annihilate all one-chain boundaries by agreement on comparable frames. Thus their sum on $d$ is zero. It equals the sum of the original character values on the proposed relation by part 1. $\blacksquare$
