---
namespace: 6_literal/5_proper
imports:
  - ../3_interfaces/1_model.md
  - ../5_core/5_charts.md
  - 1_prefix.md
  - 3_packets.md
  - 4_frames.md
---

# Proper images at a nonabelian chief section

Several local roles may display one vertex. Their legal parts can induce different proper subgroups of its frame action. Even if every one of these subgroups is proper, their join could fill the group. The anchor argument of [HJ](../references.md#references::ref::HJ) shows that in that event at least one local legal table must shrink. Its proof uses a product of coset sets, but the algorithm only tests one displayed coset at a time on the original maps.

---

<a id="6_literal/5_proper::def::proper"></a>`def::proper` << [6_literal/4_frames::def::incidence](4_frames.md#6_literal/4_frames::def::incidence), [6_literal/3_packets::def::packet](3_packets.md#6_literal/3_packets::def::packet)

**Definition (Partial projections on a vertex).**
Use the original common frames of [inner](4_frames.md#6_literal/4_frames::lem::inner). For each incidence $\beta$ at $i$ let $H_\beta$ be the image of $R_i$ in $D_\beta$. Equivalently, take the action on its frame of $S_i=A_i\cap\mathcal L_{ii}$. Since $\overline A_i=N_i R_i$ and $N_i$ induces all inner changes on that frame, $J_\beta H_\beta=D_\beta$. At a vertex $v$ identify its groups $D,J$ using the common frame, and put

$$
                        P_v=\langle H_\beta:\beta\text{ displays }v\rangle .
$$

An actual tuple factors as $x_i=b y_i$ with $b\in U_{i'}$ and $y_i$ legal. Hence its destination incidence is the one given by the legal part, and the frame map differs from that of the legal part by an inner. Legal transports carry the corresponding $H_\beta$ by conjugation. The incidence list is transitive. It follows that either all $H_\beta$ are proper in $D_\beta$ or all are full. This module treats the proper case.

Under the hypotheses of [packet](3_packets.md#6_literal/3_packets::def::packet) use its fixed-address operations and the comparisons of [blind](1_prefix.md#6_literal/1_prefix::lem::blind) and [pairs](1_prefix.md#6_literal/1_prefix::cor::pairs) on the true whole positions with their permanent legal tables. Necessary tests on those tables are imposed on both sides and the crosses. After a strict loss restart with these smaller tables. The current group of candidates is kept until an actual group restriction is imposed.

---

<a id="6_literal/5_proper::lem::anchor"></a>`lem::anchor` << [def::proper](#6_literal/5_proper::def::proper), [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint)

**Lemma (The proper-image anchor).**
There are necessary tests on each permanent local table using only a pinned actual role, fixed-address operations and the comparisons of [blind](1_prefix.md#6_literal/1_prefix::lem::blind). If they give no table loss, then $P_v<D$ at every vertex.

**Proof.**

Fix a vertex $v$. Use, for the argument only, the product

$$
          X_v=\prod_{\beta\text{ at }v}D/H_\beta,\qquad
          b_v=(H_\beta)_\beta .
$$

For a map $x$ and incidence $\beta$ write its local map as $x_i=b y_i$ with $b\in A_{i'}$ and $y_i$ legal. Denote by $d$ the image of $b$ in the destination group and by $\phi_y$ the frame isomorphism on the source group induced by $y_i$. Send a coset in this coordinate by

$$
               a H_\beta\longmapsto d\,\phi_y(a) H_{x\beta}.
$$

The denominator is transported by the legal part. In another factorization the legal part has the form $s y_i$ with $s\in S_{i'}$. Let $\bar s\in H_{x\beta}$ be its frame image at this display. The new formula gives

$$
  d\bar s^{-1}\big(\bar s\phi_y(a)\bar s^{-1}\big)H_{x\beta}
       =d\,\phi_y(a)H_{x\beta}.
$$

Thus it is well defined. For composition use the product of the two legal parts and conjugate the earlier correction by the later legal part. This is exactly the composition of the displayed maps. In particular the action of $A$ on $X_v$ is the common diagonal left $D$-action.

If $x$ is a vertex stabilizer its action satisfies

$$
                  x (a b)=\phi_x(a)\,(x b)
                  \qquad (a\in D,\ b\in X_v),
$$

where $\phi_x$ is the actual conjugation by its common frame transport. This follows in every coordinate from $\phi_x=\operatorname{Int}(d)\phi_y$. A stabilizer trivial on the frame commutes with the $D$-action, even if it permutes displays.

At each displaying incidence prescribe the alignment. Take the actual local tuple $x_i$ as a higher coordinate, with $(h,x_i)$ as shared motion. It varies over its projected coset without enumeration. Ask for an actual lift carrying $b_v$ to $b_{xv}$. Every solution supplies such a lift. Compute its table without using $X_v$. At another display $\xi$ at $r$, for an indicated move $\xi\mapsto\xi'$ over $r\mapsto r'$ let $H^+_{\xi'}$ be the preimage of $H_{\xi'}$ under the frame map of $A_{r'}$ at its destination. Impose the coset condition

$$
                       x_r\in H^+_{\xi'}\mathcal L_{rr'}(\xi\mapsto\xi') .
$$

This is a test on one displayed map and its prescribed move.

Indeed at this coordinate $x b_v=b_{xv}$ asks exactly that the correction $d$ belong to $H_{x\xi}$. These entries form a subgroupoid because legal transports carry the $H$ groups. Compute it using their preimages and the legal generators. Use the real vertex alignment and all its displays as transported positions. A role has at most one display at this vertex by [inner](4_frames.md#6_literal/4_frames::lem::inner). Hence after the pin a move $r\mapsto r'$ of displaying roles already prescribes $\xi\mapsto\xi'$ on that vertex. Use the narrowed tuple at $r$ with the pin included in its top.

At identity of the new shared motion the true kernel fixes the common frame of $v$ by the anchor. Its maps are invisible in the displayed coset conditions by the diagonal action just proved. Thus [blind](1_prefix.md#6_literal/1_prefix::lem::blind) applies after the true narrowings. This uses a genuine vertex stabilizer, leaving the other displays movable. Project to the anchored tuple and intersect its preimages with the permanent legal tables. Several incidence requirements at one role are joined by [fixed](1_prefix.md#6_literal/1_prefix::def::fixed) through the same tuple.

Suppose there is no loss. On a homogeneous side write $N\le V$ for the true maps at top identity fixing the vertex $v$ and its frame pointwise. For $d\in H_\beta$ take a tuple in $S_i=A_i\cap\mathcal L_{ii}$ at that display inducing $d$. It is the local image of some $a\in A$. The anchor supplies a true $t$ at the same local tuple sending $b_v$ to itself. Its top is identity, and $a,t$ have the same frame map there. Consequently $n=a t^{-1}\in N$ fixes that decorated role with its whole map and satisfies

$$
                             n b_v=d b_v.
$$

Here the anchor at the given tuple prescribes its top, but it can choose the other shared data of $t$. We use $n\in V$ and do not need $n\in A$. As $n$ commutes with $D$, the point stabilizer in $D$ satisfies

$$
         D_{b_v}=D_{n b_v}=D_{d b_v}=d D_{b_v}d^{-1}.
$$

If $P_v=D$ this makes $D_{b_v}$ normal in $D$, since the $H_\beta$ generate $D$. The stabilizer lies in each proper supplement $H_\beta$. A nontrivial normal subgroup would contain $J$ by [inner](4_frames.md#6_literal/4_frames::lem::inner), forcing $H_\beta=D$. Thus $D_{b_v}=1$.

Identify $D b_v$ with $D$. The subgroup $N_1\le N$ preserving this orbit acts by right translations, since it commutes with the regular left action. Each $n$ just constructed belongs to $N_1$, since $n(a b_v)=a d b_v$ for every $a\in D$. These right translations by the members of all $H_\beta$ generate the entire right regular group.

Inside $N_1$ fix the decorated address and entire local map at one incidence $\beta$. This subgroup is subnormal by [kernel_order](../3_interfaces/1_model.md#3_interfaces/1_model::lem::kernel_order). For a right translation by $d$, its image of $b_v$ has coordinate $dH_\beta$. Fixing the displayed map makes this coordinate $H_\beta$, so the right-translation image is contained in $H_\beta$. The preceding $n=a t^{-1}$ shows that every member of $H_\beta$ occurs.

Hence $H_\beta$ is subnormal in $D$, identifying the right regular group by inversion. A proper subnormal supplement of $J$ is trivial. Indeed it lies in a proper normal subgroup in a subnormal chain, and this normal subgroup still supplements $J$. If nontrivial it would contain $J$ and be all of $D$. Thus all the $H_\beta$ are trivial, contradicting $P_v=D$. $\blacksquare$

---

<a id="6_literal/5_proper::lem::partition"></a>`lem::partition` << [def::proper](#6_literal/5_proper::def::proper)

**Lemma (A proper partition stabilizer).**
Suppose $P=P_v<D$ and $K=P\cap J\ne1$. On the tagged frame of the vertex let $\mathcal P$ be the partition of ordered six-tuples into $K$-orbits. Completing the frames under any diagonal identifications needed for $K$, we have

$$
                         \operatorname{Stab}_J(\mathcal P)<J .
$$

**Proof.**

The factor names are transitive under $P$ since $PJ=D$ and $J$ fixes them. As $K\triangleleft P$ is nontrivial, it projects nontrivially on every simple factor. Its normal closure in $J$ is therefore $J$.

First the orbit partitions of $K$ and $J$ differ. If some coordinate projection is proper, use [probe](../5_core/5_charts.md#5_core/5_charts::lem::probe) on that faithful factor frame and take tuples there. If all are full, $K<J$ is subdirect and [subdirect](4_frames.md#6_literal/4_frames::lem::subdirect) gives a nontrivial diagonal between two factors.

Include the corresponding isomorphism in the frame construction of [frames](4_frames.md#6_literal/4_frames::lem::frames). A pair of corresponding letters on a nontrivial inner orbit remains matched under $K$, whereas one independent inner can move just the second letter under $J$. Repetition gives ordered six-tuples witnessing the difference.

If $J$ preserved the partition, its permutation kernel on the parts would contain $K$ and hence all of $J$ by normal closure. It would follow that its orbits equal the $K$-orbits, contrary to the difference just shown. $\blacksquare$

---

<a id="6_literal/5_proper::prop::proper"></a>`prop::proper` << [def::proper](#6_literal/5_proper::def::proper), [6_literal/1_prefix::def::translation](1_prefix.md#6_literal/1_prefix::def::translation)

**Proposition (Restriction in the proper case).**
There is a strict necessary restriction of the candidate group or a strict necessary refinement of the permanent legal tables in the proper case. It uses only the fixed-address operations, blind and pair comparisons, and actual inner corrections.

**Proof.**

Apply [anchor](#6_literal/5_proper::lem::anchor). If there is no loss, distinguish at each vertex the cases $P=1$, $P\ne1$ with $P\cap J=1$, and $P\cap J\ne1$. Every solution transports the case, because all its displays are legal and hence carry the generating subgroups of $P$. Require this transport at each permanent legal table. It is a comparison of colors on incidence names under their true action. After a strict loss restart. Otherwise every candidate carries the case by its legal factorization, since the difference there is an inner fixing the incidence names.

**A nontrivial complement.** Suppose $P\cap J=1$ and $P\ne1$. Each $H_\beta$ equals $P$, since it lies in $P$ and surjects onto $D/J$. Therefore every legal display transports the marker $P$. The inner changes preserving it are $N_J(P)=C_J(P)$. Indeed commutators of a normalizing inner with $P$ lie in $P\cap J$.

The centralizer is proper by [inner](4_frames.md#6_literal/4_frames::lem::inner). Compute it by preserving the graph of every supplied generator of $P$ on the frame, by [fixed](1_prefix.md#6_literal/1_prefix::def::fixed) in $J$. A legal part of any candidate gives one marker-preserving transport differing from its frame by an inner.

**A nontrivial inner intersection.** Use the marker of [partition](#6_literal/5_proper::lem::partition). A solution transports the partition, including its unnamed parts. Impose this first on the permanent legal tables, as the equivalence relation on pairs of six-tuples. Its domain is a fixed power of the retained frame. Use the actual maps at each role with incidence names, and restart on a loss. Otherwise a legal part of each candidate gives one transporting frame differing by an inner. The stabilizer among inner changes is computed on the same relation and is proper by [partition](#6_literal/5_proper::lem::partition).

**Trivial $P$.** Here $D=J$ and all $H_\beta=1$. At a display define the mark of a candidate to be the actual frame map of a legal part. A change of legal part is invisible since the difference belongs to $S_i$ with trivial frame image here. These marks compose by using products of legal parts. They are invisible to $A$ by choosing the identity legal part for a map at shared identity.

On actual generators compute a legal part by intersecting the legal table with $A_{i'} x_i$ for a map $x_i$ into role $i'$. Test equality of the marks over all pairs of displays of a vertex via [pairs](1_prefix.md#6_literal/1_prefix::cor::pairs). This retains every valid solution. A strict candidate restriction allows a restart. At agreement there is one common prescribed map differing from the candidate map by an inner. The only inner preserving this prescription is identity.

In all cases correct the representative and generators to the transported markers or the common prescription, using [correction](4_frames.md#6_literal/4_frames::lem::correction) and the independent inner image of $A_*$ in [inner](4_frames.md#6_literal/4_frames::lem::inner).

At either of the first two kinds of vertices choose $y_i\in\mathcal L_{ii'}\cap U_{i'}x_i$ at any display by [fixed](1_prefix.md#6_literal/1_prefix::def::fixed). The intersection is nonempty by the original chief factorization. This choice makes the difference inner. The larger coset $A_{i'}x_i$ in the third case suffices there since $D=J$. At a vertex of the last kind the common map specifies it.

In the correcting subgroup retain the exact preimage of the product of the indicated stabilizers. The conditions are necessary for every solution and are literal on the actual displayed maps. At least one nontrivial inner change is excluded at a vertex by these proper stabilizers, so the attained restriction is strict. $\blacksquare$
