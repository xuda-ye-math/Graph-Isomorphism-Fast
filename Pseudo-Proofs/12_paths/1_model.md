---
namespace: 12_paths/1_model
imports:
  - ../11_return/1_sizes.md
  - ../11_return/2_labels.md
  - ../8_chart/12_maps.md
  - ../8_chart/13_tuples.md
  - ../8_chart/19_intervals.md
  - ../8_chart/1_frames.md
  - ../8_chart/5_orbits.md
  - ../8_chart/9_nodes.md
---

# The two trees at one field entrance

The input to the row argument is a joint action on all the positions in one comparison. A row is an additive equation satisfied by the possible displacements. We seek generators for the equations with the property that the terms of **each generator** are fixed together by one subgroup projecting onto a large scalar. The size we bound is the number of paired axes one must set aside to obtain this projection. A row can have many nonzero entries.

We keep the field construction of [HJ](../references.md#references::ref::HJ) on one cover and use two rooted trees for different tasks.

| Tree | Data at a vertex | What an edge records |
| --- | --- | --- |
| Components | One group element in a passing tuple | The allowed ratio between two elements |
| Physical blocks | An address and the readings required there | The next part of an actual path, with its additional labels |

A component may be visited at several blocks. We use a single chart for its group elements, even after restricting to a subtree. The order of processing the readings will let us use a smaller point bound conditional on the address already reached. The trees and the chart are finite objects used to prove a bound. The comparison algorithm need never enumerate them.

---

<a id="12_paths/1_model::def::entrance"></a>`def::entrance` << [11_return/1_sizes::def::field](../11_return/1_sizes.md#11_return/1_sizes::def::field), [11_return/1_sizes::def::reserve](../11_return/1_sizes.md#11_return/1_sizes::def::reserve), [8_chart/1_frames::def::cover](../8_chart/1_frames.md#8_chart/1_frames::def::cover), [8_chart/13_tuples::def::tree](../8_chart/13_tuples.md#8_chart/13_tuples::def::tree), [8_chart/13_tuples::def::transports](../8_chart/13_tuples.md#8_chart/13_tuples::def::transports)

**Definition (Ambient and acting covers).**
Use $p,q=p^f,z,k,x,h,H,w,M$ from the heavy field entrance, so that

$$
 z=\log(2q),\qquad w=1+\frac{k}{h\log q},\qquad M=(1+H)w .
$$

Constants implicit in $O_A$ are uniform in the rank of the requested support, the list lengths and the numbers of occurrences. They may depend on the fixed presentation bounds. Use the following data.

1. A high measured $p$-cover $\bar G$ over $\operatorname{SL}(\bar V)$, with $\dim\bar V=h-O_A(w)$, and $C\trianglelefteq\bar G$ contained in its scalar kernel. A paired block $W$ of $\bar V$ has dimension $h'\ge D_{\rm in}$. Inside $\bar G$ let $H_1$ be a perfect subgroup with scalar the special linear group supported on $W$. Use the original cover

   $$
   G_0=C H_1,\qquad \pi:G_0\longrightarrow \operatorname{SL}(W),\qquad P_0=\ker\pi .
   $$

   The full chart of nodes, ancestors and whole maps is always formed in $G_0$, which need not be perfect.
2. A tree of components of height $j=O_A(1+H)$ in this cover, with passing tuples $\mathcal T$, root group $K_0\le C$ and normal ratio groups $L_e\le C$. All these normalities are in $G_0$. There is a group $\mathcal J$ of operating transports of the tree with component maps in $G_0$, with root projection onto $H_1$ and $p$-group kernel.
   In particular $\mathcal J$ acts on $\mathcal T$ and gives a $p$-cover over the same scalar. Write $\mathcal A=\mathcal T\rtimes\mathcal J$. For $a\in\mathcal A$ use $a_v$ for its map at source component $v$. Thus $(t b)_v=t_{bv} b_v$ for $t\in\mathcal T,b\in\mathcal J$. The root is $0$.
3. An initial output homomorphism

   $$
   d:K_0\longrightarrow\bigoplus_{i\in I} N_i
   $$

   to finite abelian $p$-groups, equivariant for $H_1$. Each $i$ is a point of a high $\bar G$-set, with log orbit $O_A(k)$ there. The action of $\mathcal J$ on positions and values is through the root, and $\mathcal T$ fixes the positions, contributing the translations $d(t_0)$.
   At $i$ the action on $N_i$ of each supported perfect lift in the high point stabilizer off a specified intrinsic pair of signed spaces of total size $O_A(w)$ is thin through its scalar. These spaces are transported with $i$. In particular one can assume that the action is trivial on these lifts. It suffices to have this action for lifts occurring as root projections in $H_1$ in the stable range.

For an element $t$ of $\mathcal T$, the term *whole map* at $(v,D)$ always denotes $t_v(C\cap D)$, with destination $t_vDt_v^{-1}$. We use the composition and transport convention of [whole_map](../8_chart/12_maps.md#8_chart/12_maps::def::whole_map) throughout.

---

<a id="12_paths/1_model::def::blocks"></a>`def::blocks` << [def::entrance](#12_paths/1_model::def::entrance), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Definition (Physical blocks and bare records).**
Take a second rooted tree $\mathcal B$ with an action of $\mathcal A$ by rooted tree automorphisms. Use a common upper bound $d_*\le C_A(1+H)$ on its height. Physical depth is measured in this original tree, with depth zero at the root. It is preserved by all transports. A restriction to a branch keeps these same depths. A block $\beta$ has a last component $v_\beta$, equal to $0$ at the root.
The map $\beta\mapsto v_\beta$ is equivariant. At a step down the path the last component stays the same or passes to an immediate child. In the latter case the ratio group $L_e$ of that edge fixes the entering bare address in the action of $G_0$, hence every earlier address by projection. Components can serve at many blocks.

Use the following conventions.

1. **Bare path.** The block has an address $b_\beta$ in a high $\bar G$-set, with a fixed dummy point at the root. The address records the whole path of bare points, using equivariant projections. At the parent $\beta$ of $\delta$ the next address $b_\delta$ is a designated fresh record, possibly using just one repeated or dummy point. Child indices above a fixed parent are distinguished by this address and labels. The destination child is determined by the destination parent, the address image and the transported labels.
2. **Labels.** Keep types and ordered selectors separately from the bare address. The labels are fixed by $\mathcal T$. They may move under $\mathcal J$. For each $1\le d\le d_*$ take a nonnegative integer $\Lambda_d$. Each child $\delta$ at depth $d$, with parent $\beta$, admits a pair of signed spaces in $W,W^*$ of total dimension at most $\Lambda_d$ for **all additional labels at this entry**.

   Specifically, let $Z\le W$ be a paired block and $X$ a full frame there containing the projections of these spaces in both signs. Every operating transport fixing $\beta$ and the bare address of $\delta$ with scalar supported on $Z$ off $X$ fixes the required labels of $\delta$, hence fixes $\delta$. Use the zero spaces when no additional condition is needed.

   The spaces may differ between children. The bound at one depth is a maximum of the costs for the individual children. It does not bound the dimension of their joint span. A label retained as part of the parent is already prescribed on that path.
3. **Fresh records.** Each block has a transported family of bare records $r$ in high $\bar G$-sets. Each fresh record has a $\bar G$-equivariant projection to its bare address $b_\beta$ on the uncut high domains. Its underlying point can be used at several physical occurrences, including occurrences with different selectors. For $a\in\mathcal A$ the bare records at $\beta$ move by $a_{v_\beta}$ in $G_0$. In particular

   $$
     b_{a\beta}=a_{v_\beta}b_\beta,\qquad
     b_{a\delta}=a_{v_\beta}b_\delta=a_{v_\delta}b_\delta .
   $$

   This condition includes agreement across changes of component on all the earlier bare points. When $a\beta=\beta$, evaluation at $v_\beta$ gives a homomorphism on the block stabilizer. We use records in this uncut ambient action even when some occurrences have been removed.
4. **Conditional orbit.** For every fresh $r$ at $\beta$, including each next address, require

   $$
      \log |(\bar G_{b_\beta})r|\le C_A k .
   $$

   The group in this bound is taken before any selector is fixed. In particular the bound concerns the point naming the reading. A table of possible values at that point can be much larger.

An address can be the tuple of the bare points already used. If a point comes from a simultaneous orbit under an auxiliary group, use the actual orbit and its projections. Taking separate projected addresses as a tuple also works when these alone are used to determine all the respective child indices.

---

<a id="12_paths/1_model::def::readout"></a>`def::readout` << [def::blocks](#12_paths/1_model::def::blocks), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame), [8_chart/9_nodes::def::node](../8_chart/9_nodes.md#8_chart/9_nodes::def::node)

**Definition (Qualifications and readings).**
For each fresh record allow a bare reading of its destination and any required whole readings at that same point. A point can occur with more than one reading. For a bare reading prescribe no columns. For a whole reading prescribe a pair of signed spaces in $\bar V,\bar V^*$, of ordinary size $O_A(M)$, intrinsic under high transport of the bare data. By intrinsic we mean equivariant as a function of the point, with fixed role types allowed. In particular every stabilizer of that point preserves the two spaces. They need not be paired.

For a point $r$ take the least signed mark in the high scalar, containing those columns and with pointwise scalar contained in the image of $\bar G_r$. Use the common size limit $C_A' M$, large enough for all these choices. Write $\bar T_r$ for its pointwise scalar and

$$
 \bar D_r=(\bar G_r\cap\pi^{-1}\bar T_r)^\infty ,
$$

using $\pi$ here also for the high scalar map. We require the relevant readings of elements $c\in C$ to be unchanged under right multiplication by $C\cap\bar D_r$, at the stipulated source. This is automatic for bare destinations. On simultaneous data this requirement concerns the actual readings needed in a test, including all their incidence information. A whole reading can ask for more information than a bare reading at the same point. Both use the actual source point with all its required roles.

For the output in [entrance](#12_paths/1_model::def::entrance), the intrinsic spaces can always be enlarged by the least high mark with the point coverage just described. The point action on its coefficient has to be known on the specified complementary lifts.

---

<a id="12_paths/1_model::lem::records"></a>`lem::records` << [def::readout](#12_paths/1_model::def::readout), [8_chart/9_nodes::def::rank](../8_chart/9_nodes.md#8_chart/9_nodes::def::rank)

**Lemma (Record terminals in the original chart).**
For each indicated reading, project the two spaces of its least high mark to $W,W^*$. In $G_0$ take the least signed mark containing those projections and with pointwise scalar $T_r$ contained in $\pi((G_0)_r)$. Then

$$
 D_r=((G_0)_r\cap\pi^{-1}T_r)^\infty
$$

is a node of rank $O_A(M)$. These choices exist and are equivariant on each kind of record. A whole map at $D_r$ suffices for the reading. Use the same convention with empty prescribed columns at the high level for every joint bare address. Along a physical path,

$$
    D_{b_\gamma}\le D_{b_\delta}\quad
      \text{if $\gamma$ descends from $\delta$}.
$$

**Proof.**

1. **Cost before a restriction.** Every address on a path is the image of the last one by projection. By the stabilizer index formula and [blocks](#12_paths/1_model::def::blocks), part 4, the log orbit of a record at depth $l$ is at most $C_A(1+l)k$. This also holds at a child address. The estimate in [broad](../11_return/2_labels.md#11_return/2_labels::lem::broad) with $L=1+H$ and an increased constant gives a paired frame of rank $O_A(M)$ at high rank, with coverage and thin orbit grades of moving count $O_A(M)$. Complete its union with the prescribed columns by [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion). The complementary scalar only decreases. The high mark exists by [minimal_mark](../8_chart/1_frames.md#8_chart/1_frames::cor::minimal_mark).
2. **Original group.** Apply the supported-subgroup part of the same orbit lemma to $G_0$ on $W$, adding the projections of the required high columns. This gives a completed frame of rank $O_A(M)$ with the required coverage. The actual orbit grades on its complement are thin of count $O_A(M)$. Restriction to a still smaller supported scalar, if needed to include the additional projections, preserves this assertion by [inheritance](../8_chart/5_orbits.md#8_chart/5_orbits::lem::inheritance).
   Take the least mark using a common sufficiently large bound $C_A'' M$. The frame just used is a completion of that mark leaving more than half the axes. Apply [record_terminal](../8_chart/9_nodes.md#8_chart/9_nodes::lem::record_terminal). The rank margin in all these steps follows from [margins](../11_return/1_sizes.md#11_return/1_sizes::lem::margins). Intrinsic choices and stable derived subgroups commute with conjugation.
3. **Readings and addresses.** A supported scalar fixing the projections of both high signed spaces fixes the original spaces pointwise. Hence $D_r\le\bar D_r$ by perfection. This proves the reading claim by [readout](#12_paths/1_model::def::readout). For bare addresses, inclusion of point stabilizers under projection gives inclusion of their least pointwise scalars by [minimal_mark](../8_chart/1_frames.md#8_chart/1_frames::cor::minimal_mark), first at high rank and then in $G_0$, since the projected required marks are nested as well. Taking the terminal of the two nested preimages gives the subgroup inclusion. $\blacksquare$

---

<a id="12_paths/1_model::rem::roles"></a>`rem::roles` << [def::blocks](#12_paths/1_model::def::blocks)

**Remark (Occurrences and large labels).**
The path order will be used to postpone a selector until its address has been processed. Filters on the positions of an entire current exposure never impose the new selector of a future child. Every physical reading needed in a parent test already has a record at that parent or an earlier occurrence on its path. Distinguishing occurrences from components is essential for this convention.

---

<a id="12_paths/1_model::lem::increment"></a>`lem::increment` << [def::entrance](#12_paths/1_model::def::entrance), [def::blocks](#12_paths/1_model::def::blocks), [def::readout](#12_paths/1_model::def::readout), [8_chart/9_nodes::def::rank](../8_chart/9_nodes.md#8_chart/9_nodes::def::rank)

**Lemma (Rank added by one fresh reading).**
At a block $\beta$ put $b=b_\beta$. For a fresh reading at $r$, including a designated next address, let $d_r$ be the dimension of a full middle for its least high mark. The terminal of [records](#12_paths/1_model::lem::records) satisfies

$$
     D_r\le D_b,\qquad
     0\le r(D_r)-r(D_b)
        \le \frac{\log_q[\bar G_b:\bar G_r]}{d_r}=O_A(w).
$$

In this formula $r(X)$ is the rank of a chart node. For a fixed underlying point with the same stabilizer, prescribing intrinsic columns leaves its least high mark and both terminals unchanged. The same estimate holds at the dummy root address $b$, where $D_b=G_0^\infty$. In particular on a path of bare addresses $b_0,\ldots,b_l$ from the root,

$$
   \sum_{i=1}^l d_{b_i}\bigl(r(D_{b_i})-r(D_{b_{i-1}})\bigr)
       \le\log_q|\bar G b_l|.
$$

**Proof.**

Write $\bar a_b,\bar a_r$ for the least high marks, and $a_b,a_r$ for the least projected marks in the original cover $G_0$. Every column space required at $r$ is intrinsic under the point action. There are no extra columns at $b$. We have $\bar a_b\subseteq\bar a_r$ by projection of points and [minimal_mark](../8_chart/1_frames.md#8_chart/1_frames::cor::minimal_mark). Projecting those marks to $W$ gives $a_b\subseteq a_r$ by the same argument. Thus $D_r\le D_b$ by perfection.

Use $R_0=O_A(M)$ large enough for all the preceding mark and node bounds. We can increase this constant and the formal cap $R_0\le R=O_A(M)$ by fixed factors in the argument. Both the high dimension $\bar n=\dim\bar V$ and $n=\dim W$ exceed $100(R+1)+100$ at the common floor by [margins](../11_return/1_sizes.md#11_return/1_sizes::lem::margins). Increasing the mark cap does not change an existing least mark. Indeed its intersection with a candidate under the larger cap is still eligible under the old cap by [join](../8_chart/1_frames.md#8_chart/1_frames::lem::join).

1. **Scalar index.** Put $\widehat P=\ker(\pi|_{\bar G_b})$. Since $\bar G_r\le\bar G_b$, write the conditional index as a product

   $$
     [\bar G_b:\bar G_r]=I_s I_p,\qquad
     I_s=[\pi(\bar G_b):\pi(\bar G_r)],\qquad
     I_p=[\widehat P:\widehat P\cap\bar G_r].
   $$

   Here $I_p$ is the kernel index, a power of $p$. The factor $I_s$ may also be divisible by $p$. The group $T(\bar a_b)\cap\pi(\bar G_r)$ preserves $\bar a_r$ setwise by equivariance. Its index in $T(\bar a_b)$ is at most $I_s$ by coverage at $b$. By [index](../8_chart/19_intervals.md#8_chart/19_intervals::lem::index),

   $$
      d_r\bigl(s(\bar a_r)-s(\bar a_b)\bigr)\le\log_q I_s,
      \qquad d_r\ge\bar n-2R\asymp_A h .
   $$

   In particular compare two readings at the same point, one bare and one with intrinsic columns. The bare high mark is contained in the other, and the pointwise scalar of the former preserves the latter setwise. The same index estimate with $I_s=1$ forces equality of the marks, hence equality of both the high terminals and the projected terminals. This argument requires invariance of the two column spaces under the whole point stabilizer. It does not apply to a new selector.

2. **A high kernel and a smaller scalar.** Put $a_0=a_b+\operatorname{pr}_W\bar a_r$ on both signs, and take $T_0=T(a_0)$ supported on $W$. Then

   $$
     a_b\subseteq a_0\subseteq a_r,\qquad
     s(a_0)-s(a_b)\le s(\bar a_r)-s(\bar a_b).
   $$

   Consider the covers of $T_0$

   $$
       J=(G_0)_b\cap\pi^{-1}T_0,\qquad
       \widehat G=\bar G_b\cap\pi^{-1}T_0 .
   $$

   The first is onto by the mark at $b$. The second contains the first, and $\widehat G_r$ covers $T_0$ since $T_0$ fixes the high mark $\bar a_r$ pointwise. We do not assume that $J_r$ covers $T_0$.

   Choose a full middle of $T_0$. Its paired complement in $\bar V$ contains $\bar a_r$ by projection, so contains a minimum completion of $\bar a_r$ by [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion). The complementary high middle has dimension $d_r$ and contains the chosen smaller middle as a supported block.

   Use the characteristic central series of $\widehat P$ for the point $r$, first with lifts of that high middle in $\bar G_r$. The orbit grades have total prime dimension $\log_p I_p=O_A(k/\log p)<\binom{d_r}{2}$ by the conditional bound in [blocks](#12_paths/1_model::def::blocks) and $k=o(h^2)$. By [grade_action](../8_chart/5_orbits.md#8_chart/5_orbits::lem::grade_action) they are thin. Their total moving count $m$ satisfies

   $$
             d_r m\le\log_q I_p .
   $$

   On restriction to the smaller middle these are the very grades in $\widehat G$, since the kernel, point and series are unchanged. The count stays $m$ by [inheritance](../8_chart/5_orbits.md#8_chart/5_orbits::lem::inheritance).

3. **Projected mark and kernel together.** Use [observations](../8_chart/19_intervals.md#8_chart/19_intervals::lem::observations) on $r$ with these $J,\widehat G$. The final least mark in [chain](../8_chart/19_intervals.md#8_chart/19_intervals::def::chain) is $a_r$. Indeed $a_r$ contains $a_0$ and is eligible. Every candidate at the end is also a candidate at $r$ with just its projected high columns required. The terminal at $a_r$ is consequently $D_r$. Part 2 gives the thin modules for this chain, with each count at most $R$.

   Let $S$ be a full middle of $T(a_r)$. By [balance](../8_chart/19_intervals.md#8_chart/19_intervals::lem::balance),

   $$
         s(a_r)-s(a_0)+m_S(P_0\cap J,P_0\cap D_r)\le m.
   $$

   The group $P_0\cap J$ is the stabilizer of $b$ in $P_0$, containing $P_0\cap D_b$. Hence the count from $P_0\cap D_b$ to $P_0\cap D_r$ is no larger, by [inheritance](../8_chart/5_orbits.md#8_chart/5_orbits::lem::inheritance) using the lifts in $D_r$. By [rank_drop](../8_chart/9_nodes.md#8_chart/9_nodes::lem::rank_drop) this is $u(D_r)-u(D_b)$. Thus

   $$
      d_r\bigl(r(D_r)-r(D_b)\bigr)
      \le d_r\bigl(s(\bar a_r)-s(\bar a_b)+m\bigr)
      \le\log_q I_s+\log_q I_p.
   $$

   Part 1 and the conditional bound give the single step. The indices along a path multiply to $[\bar G:\bar G_{b_l}]$, since every address projects to the preceding one and the root is fixed. Summing proves the path bound. $\blacksquare$
