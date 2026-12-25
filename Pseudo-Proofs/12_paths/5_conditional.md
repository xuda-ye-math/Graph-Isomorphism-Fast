---
namespace: 12_paths/5_conditional
imports:
  - ../11_return/1_sizes.md
  - ../11_return/2_labels.md
  - ../8_chart/13_tuples.md
  - ../8_chart/1_frames.md
  - ../8_chart/5_orbits.md
  - 1_model.md
  - 2_schedule.md
---

# Conditional cost of a fresh record

A fresh record $r$ at the end of a long path can have a large orbit. To name its chart node once and for all, we allow rank of order $M=(1+H)w$ for that orbit. To prescribe its map we first fix the path so far. The next record then costs only order $w$. We use the orbit calculus of [HJ](../references.md#references::ref::HJ) in these two different groups.

The second estimate is needed also on subspaces much smaller than the original ambient space. For this reason we take the conditional orbit estimate first in the high group, then restrict the resulting scalar and point grades. We also need the same estimate at occurrence and orbit positions, even though their prerequisite sets can be large.

---

<a id="12_paths/5_conditional::def::support"></a>`def::support` << [12_paths/1_model::def::entrance](1_model.md#12_paths/1_model::def::entrance), [12_paths/1_model::def::blocks](1_model.md#12_paths/1_model::def::blocks), [8_chart/5_orbits::def::grades](../8_chart/5_orbits.md#8_chart/5_orbits::def::grades)

**Definition (Supported action at a block).**
For an omitted paired frame in the high space we say that a block $Z$ avoids it if $Z$ is in its paired complement. In either sign the projection of the omitted frame to $Z$ is then zero. We will work with paired blocks $Z$ inside $W$ and perfect subgroups $G\le\mathcal J$ fixing a selected block $\beta$, with scalar precisely $\operatorname{SL}(Z)$ supported there. Its kernel is denoted by $P$. The group acts on all the original data, including the uncut records at $\beta$.

An orbit bound at a point $y$ for $G$ consists of a frame $B$ inside $Z$ with

$$
  S_B\le\pi(G_y)
$$

and a bound on the moving count of the actual grades from $P$ to $P_y=P\cap G_y$, thin on $S_B$. Here $S_B$ denotes the scalar on $Z$ off $B$ acting trivially elsewhere. The action on grades is through the scalar by [grade_action](../8_chart/5_orbits.md#8_chart/5_orbits::lem::grade_action). For operating groups use $\pi$ also for the common scalar of the component maps.

Throughout the large-ambient argument use enough scalar room, for instance

$$
  \dim Z\ge E_{\rm site}=C_A\bigl(1+(1+M)^2 z+\log(2+j+d_*)\bigr)
$$

with a sufficiently large constant. In particular after $O_A(w)$ further omissions the dimension $a$ is at least $30$, larger than the individual signed spaces in the tests on positions, and

$$
                    N_*<q^{a-1}-1
$$

by [separation](2_schedule.md#12_paths/2_schedule::lem::separation). These dimensions concern original record marks, coefficient columns and short marks from preceding tests. The additional spaces for entry to a child in [blocks](1_model.md#12_paths/1_model::def::blocks) are separate. None is needed for a point bound at the parent, even for the point naming that child's bare address. Earlier entries are already fixed by $G$. The final locality proof separately includes the whole star for small dimensions.

---

<a id="12_paths/5_conditional::lem::original"></a>`lem::original` << [def::support](#12_paths/5_conditional::def::support), [12_paths/1_model::def::readout](1_model.md#12_paths/1_model::def::readout)

**Lemma (Choosing high frames for analysis).**
There are paired frames $B_\beta^0$ in $\bar V$ of rank $O_A(\operatorname{depth}(\beta)w)$, increasing along paths by $O_A(w)$ paired axes per step and empty at the root, such that

$$
      A_\beta=\bar G_{b_\beta}\cap\pi^{-1} S_{B_\beta^0}
               \longrightarrow S_{B_\beta^0}
$$

is onto. For every fresh bare point $r$ at $\beta$, in this cover of the high complement, both the rank of an orbit frame and the moving count there are $O_A(w)$. These frames for analysis do not enter the permanent point names or the tests of the current source.

**Proof.**

Use induction down the physical path. It starts with the fixed root address and the measured cover. The complement of $B_\beta^0$ still has a fixed positive fraction of the high dimension by [margins](../11_return/1_sizes.md#11_return/1_sizes::lem::margins), since the total number of steps is $O_A(1+H)$ and the sum of the ranks to be omitted is $O_A(M)$. At a fixed such frame, $A_\beta$ has $p$-group kernel and

$$
            \log|A_\beta r|\le C_A k
$$

by the **conditional** estimate of [blocks](1_model.md#12_paths/1_model::def::blocks). Apply [broad](../11_return/2_labels.md#11_return/2_labels::lem::broad) at this high dimension with $L=1$. For a child $\delta$ use its address as $r$ and append the frame just obtained inside the preceding complement. The stabilizer of the child address then covers the new complementary scalar. Its projection to the old address is genuine, so this gives the required $A_\delta$. At other fresh records use the assertion without changing the block frame. $\blacksquare$

---

<a id="12_paths/5_conditional::lem::fresh"></a>`lem::fresh` << [def::support](#12_paths/5_conditional::def::support)

**Lemma (The same bound inside an arbitrary operating subgroup).**
Suppose $Z$ avoids $B_\beta^0$ of [original](#12_paths/5_conditional::lem::original). At every fresh point of $\beta$ the orbit bound for $G$ has paired rank and moving count $O_A(w)$. The same holds at each initial position, in any supported group at the root. At such a position include the projections of its specified coefficient columns in the frame at cost $O_A(w)$.

**Proof.**

The map at $v_\beta$ on $G$ is a homomorphism over the scalar into $A_\beta$. It lands there by the avoidance assumption and the true address equality in [blocks](1_model.md#12_paths/1_model::def::blocks). Its image could have a much smaller scalar than that of $A_\beta$. Apply the supported-subgroup assertion of [broad](../11_return/2_labels.md#11_return/2_labels::lem::broad) in $A_\beta$ to this image. Concretely project the short high frame inside the high complement to $Z$ in both signs and complete the projections.
For the ambient high stabilizer, the new complementary scalar is still covered. Its point grades restrict with unchanged moving counts. Use [point_mark](../8_chart/5_orbits.md#8_chart/5_orbits::lem::point_mark) to fix the point in the indicated image group. This may use another axis per moving copy. The grades there have at most the old multiplicities by [inheritance](../8_chart/5_orbits.md#8_chart/5_orbits::lem::inheritance). This procedure does not divide the original log orbit by the dimension of $Z$.

Pull back this estimate to $G$. The homomorphism kernel fixes the point since the record action is that of the indicated component. Thus preimages of the image orbit series have the prescribed endpoints $P,P_r$ and exactly the same factors. Apply [refinement](../8_chart/5_orbits.md#8_chart/5_orbits::lem::refinement) for the intrinsic series. For initial positions use the root homomorphism and the original orbit bound $O_A(k)$, adding also the specified columns by [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion). $\blacksquare$

---

<a id="12_paths/5_conditional::lem::spans"></a>`lem::spans` << [def::support](#12_paths/5_conditional::def::support)

**Lemma (Projecting invariant signed spaces).**
Suppose $R'\le G$ projects onto the full scalar on a paired subblock $Z'\le Z$, with identity outside it. If $R'$ preserves a signed subspace of either sign over a larger block containing $Z'$ and that subspace has dimension less than $\dim Z'$, then its projection onto $Z'$ in that sign is zero.

In particular let $a$ be a signed mark in $Z$ with a completion $B$ leaving a complement $Z'$ of dimension at least three. If $T(a)$ preserves a signed space in $Z$ of dimension less than $\dim Z'$, then this space is contained in the corresponding space of $a$.

**Proof.**

If $\dim Z'\le1$, the strict dimension inequality forces the given space to be zero. Otherwise the projection is invariant since $R'$ respects the paired decomposition. The special linear group on $Z'$ acts irreducibly on both signed spaces, as follows already by transitivity on nonzero vectors of either sign. Dimensions exclude the whole space.

In the second assertion use the first one on the supported scalar on $Z'$, or just use irreducibility there. The given space projects to zero on $Z'$, so this scalar fixes it pointwise. Its pointwise kernel inside $T(a)$ is normal since $T(a)$ preserves the space. By [normal_generation](../8_chart/1_frames.md#8_chart/1_frames::lem::normal_generation) the kernel is all of $T(a)$. Use the two fixed spaces in [structure](../8_chart/1_frames.md#8_chart/1_frames::lem::structure). $\blacksquare$

---

<a id="12_paths/5_conditional::lem::origin"></a>`lem::origin` << [def::support](#12_paths/5_conditional::def::support), [12_paths/2_schedule::def::birth](2_schedule.md#12_paths/2_schedule::def::birth), [12_paths/2_schedule::def::motion](2_schedule.md#12_paths/2_schedule::def::motion)

**Lemma (Fixing a member and its movement orbit).**
Fix $G,Z$ as in [fresh](#12_paths/5_conditional::lem::fresh) and a fresh point $r$ in the uncut system. Let $B$ be the short frame from that lemma. Define

$$
       R'=(G_r\cap\pi^{-1}S_B)^\infty.
$$

For every occurrence $y$ obtained by the within-block closure from $(v_\beta,D_r)$, $R'$ fixes both $y$ and its orbit name $O_y$.

**Proof.**

The group $R'$ is perfect and covers $S_B$. The entire stabilizer $G_r$ fixes the starting key in the original chart by the true point action and [records](1_model.md#12_paths/1_model::lem::records), including equivariance of its qualification. The set of occurrences obtained by just the two within-block steps from that key is invariant under $G_r$ by [nested](2_schedule.md#12_paths/2_schedule::lem::nested) and [predecessor](../8_chart/13_tuples.md#8_chart/13_tuples::lem::predecessor). It has size at most $N_*$, since every resulting node contains $D_r$, with one occurrence per component in the block for each such node. Use the count of [separation](2_schedule.md#12_paths/2_schedule::lem::separation).

Hence $R'$ fixes each of those occurrences by [small_permutation](../8_chart/1_frames.md#8_chart/1_frames::lem::small_permutation) and the room of [support](#12_paths/5_conditional::def::support). The orbit name is then fixed by [orbits](2_schedule.md#12_paths/2_schedule::lem::orbits). This does not require a bound on the number of members of a movement orbit. $\blacksquare$

---

<a id="12_paths/5_conditional::lem::scheduled"></a>`lem::scheduled` << [def::support](#12_paths/5_conditional::def::support), [12_paths/2_schedule::def::birth](2_schedule.md#12_paths/2_schedule::def::birth), [12_paths/2_schedule::def::motion](2_schedule.md#12_paths/2_schedule::def::motion)

**Lemma (Orbit cost at the actual positions of a block).**
Under the hypotheses of [fresh](#12_paths/5_conditional::lem::fresh), each movement-orbit position and each individual map position in $Z_\beta$ has a frame and moving count $O_A(w)$. For a member from a record $r$ as in [origin](#12_paths/5_conditional::lem::origin), its frame and that of its movement position can be the very frame for $r$, with no more moving copies than $r$ on the complementary scalar. In fact this one bound holds for an ordered tuple of all the members obtained from that starting key within the block, together with their movement orbit names. It holds even if the record's own key is absent from an inherited source.

**Proof.**

For a member take a starting record $r$ by [birth](2_schedule.md#12_paths/2_schedule::def::birth). For a movement position first choose any of its members. Use the set of occurrences in [origin](#12_paths/5_conditional::lem::origin). It is invariant under $G_r$ and has size at most $N_*<q^{a-1}$ where $S_B=\operatorname{SL}_a(q)$.

Adjoin to $r$ an arbitrary ordering of this entire set. By [ordered](../8_chart/5_orbits.md#8_chart/5_orbits::lem::ordered) this preserves coverage of $S_B$ and adds no moving copies. Each occurrence determines its movement orbit by [orbits](2_schedule.md#12_paths/2_schedule::lem::orbits). The ordered tuple in the assertion, and any specified entries of that tuple, are thus equivariant images on the orbit of this enlarged point. Their stabilizers in $P$ contain its stabilizer. Apply [inheritance](../8_chart/5_orbits.md#8_chart/5_orbits::lem::inheritance) with this enlarged lower endpoint.

Transport the chosen ordering on the orbit of the enlarged point. Different points above the same record may carry different orderings. No invariant rule for ordering a whole family is required. The action throughout is on the original uncut records. $\blacksquare$

---

<a id="12_paths/5_conditional::cor::repeat"></a>`cor::repeat` << [def::support](#12_paths/5_conditional::def::support)

**Corollary (Choosing another completion).**
At any one of these positions, let a signed mark admit an $O_A(w)$ completion and ensure point coverage off each such completion. On any such complement the point grades are thin with the same counts as in the orbit bound. This persists on every supported subblock of that complement in the stable range. When bounds are used within a further subgroup with the point still covered there, the counts can only decrease.

**Proof.**

Complete the two frames together in both signs. The common supported dimension is at least half the dimension of the second support by the room in [support](#12_paths/5_conditional::def::support), enlarging its constant if needed. For the same grade series the two actions agree on that common scalar, since point lifts of a scalar have the same action by [grade_action](../8_chart/5_orbits.md#8_chart/5_orbits::lem::grade_action). Use part 3 and then parts 1 and 2 of [inheritance](../8_chart/5_orbits.md#8_chart/5_orbits::lem::inheritance). $\blacksquare$
