---
namespace: 6_literal/6_links
imports:
  - ../3_interfaces/1_model.md
  - 1_prefix.md
  - 3_packets.md
  - 4_frames.md
  - 5_proper.md
---

# Full projections and equations between simple factors

We treat the remaining nonabelian case of [HJ](../references.md#references::ref::HJ), in which each legal projection separately gives the whole frame group of the shared kernel. The restriction then comes from the way two frames must agree. We encode the agreements by a graph of isomorphisms. If every closed walk gives identity, a map at one root determines the maps throughout its component. A nonidentity composition provides a way to shrink a permanent table, while keeping all solutions.

---

<a id="6_literal/6_links::def::link"></a>`def::link` << [6_literal/4_frames::def::incidence](4_frames.md#6_literal/4_frames::def::incidence), [6_literal/5_proper::def::proper](5_proper.md#6_literal/5_proper::def::proper)

**Definition (Equations on frames).**
Consider the full case $H_\beta=D_\beta$ of [proper](5_proper.md#6_literal/5_proper::def::proper). Use the common vertices and frames of [inner](4_frames.md#6_literal/4_frames::lem::inner), allowing more than one action on the same factor list. An oriented edge $e:v\to w$ has a displaying role and a specified isomorphism between the products of simple groups at $v,w$, with induced frame bijection $F_e$. Include the reverse edge with the inverse bijection. The movement of the edge names is that of their incidence packets, carried by the actual displayed tuples. The equation is

$$
                  \theta_w(x) F_e=F_{xe}\theta_v(x),
$$

where $\theta_v(x)$ is the actual frame map from $v$ to $xv$. Both sides go from the frame at $v$ to the frame at $xw$. These equations have the identity, inverse and composition laws. For a walk $P$ write $F_P$ for the composition along its successive edges. The composition on a closed walk is an automorphism of the starting product.

---

<a id="6_literal/6_links::lem::construction"></a>`lem::construction` << [def::link](#6_literal/6_links::def::link), [3_interfaces/1_model::def::reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading)

**Lemma (Constructing the equations).**
In the full case the condition $W\mathcal L$ of [chief](3_packets.md#6_literal/3_packets::lem::chief) is equivalent to a transported family of equations of [link](#6_literal/6_links::def::link). At least one of them joins distinct vertices. Each edge separately satisfies the equation up to a destination inner change for every candidate. The edge and incidence packet names are fixed by $A$, and their moves are readable on their displaying tuples. All the required actions have retained frames and the fixed-role frame actions are stationary.

**Proof.**

At a role use the quotient by $W_i$ as in [incidence](4_frames.md#6_literal/4_frames::def::incidence). Put $K_i=R_i\cap N_i$. Its projection to the inner group at an incidence $\beta$ is normal under the image of $R_i$ there, which is $D_\beta$. It is therefore either $1$ or $J_\beta$ by [inner](4_frames.md#6_literal/4_frames::lem::inner). This alternative is the same throughout the transitive family. Indeed legal maps carry the $R_i$ and the $N_i$, while the correction in the factorization by $U_{i'}$ is inner and does not change the incidence names.

**Full projection of $K_i$.** The subgroup $K_i$ is subdirect and is a product of diagonals by [subdirect](4_frames.md#6_literal/4_frames::lem::subdirect). At a fixed incidence its projections onto the whole simple product are full, so two coordinates of that incidence never belong to a common diagonal. The factor matches between two distinct incidences are either empty or full bijections. In fact $R_i$ normalizes $K_i$ and acts transitively on the factors of each of these two incidences. A nonempty partial matching is invariant under this action, hence has full domain and range.

The normalizer of $K_i$ inside $N_i$ is just $K_i$. On a diagonal block an element normalizing the diagonal must conjugate by the same inner in the identified simple groups. The centers are trivial, so the element belongs to the diagonal. This works independently on each block.

Transport of all the matched isomorphisms is precisely transport of $K_i$, by the product description. In the factorization $x_i=b y_i$ with $b\in U_{i'}$ a legal $y_i$ already transports $K_i$.
Thus $x_i$ transports $K_i$ exactly when the image of $b$ modulo $W_{i'}$ lies in its destination normalizer inside $N_{i'}$, namely $K_{i'}$ itself. This is equivalent to $x_i\in W_{i'}\mathcal L_{ii'}$ since $K_{i'}$ is the image of $U_{i'}\cap W_{i'}S_{i'}$.

Use the matching between each indicated pair as a product isomorphism and its inverse, in the common strip identifications. The resulting edges join distinct vertices by [inner](4_frames.md#6_literal/4_frames::lem::inner) for two incidences of one original role. There must be a match, since otherwise $K_i=N_i$ and $R_i=\overline A_i$. Legal maps transport the product isomorphisms, and the inner corrections fix the factor names. Hence every candidate satisfies each individual equation modulo inners.

**Trivial projection of $K_i$.** Now $K_i=1$. In a factorization $x_i=b y_i$ with $b\in U_{i'}$ the legal part $y_i$ is unique modulo $W_{i'}$, since any two legal parts have ratio in $U_{i'}\cap S_{i'}$ and hence trivial image in $N_{i'}\cap R_{i'}$. Thus $d_x=b W_{i'}\in N_{i'}$ is also unique. Use two actions on the simple groups, by the actual map and by its legal part,

$$
         \theta^L(x)=\theta(x),\qquad
         \theta^R(x)=\theta(y_i)=\operatorname{Int}(d_x^{-1})\theta(x).
$$

Conjugation on the chief product is unchanged on changing a lift by $W_{i'}$. The right action composes since the product of two legal parts is a legal part of the product. Indeed the later legal map conjugates the earlier correcting group to the later one.

Both actions have the same induced permutations on factors and packets. They coincide exactly when the inner difference is trivial, by centerlessness. This is exactly $W\mathcal L$ on the role.

Take both actions as displays. At each incidence the left action of $A$ has image $D_\beta$, and the right action there has image equal to the image of $R_i$, also $D_\beta$. The corresponding pair can vary independently by inner changes. In the pair of actions the image of $N_i$ gives all left inners with right identity. Every right inner is available from the action of $S_i=A_i\cap\mathcal L_{ii}$, and its left change can then be canceled. Apply [inner](4_frames.md#6_literal/4_frames::lem::inner) to the doubled list.

No corresponding left and right factors can share a strip. For precision, at a corresponding pair the image of $A$ contains the whole product of the two inner groups. Its conjugation normalizes the paired $A_*$-image. A diagonal joining the two sides would fail invariance under a nontrivial inner in just one of its coordinates. Thus the two incidences use distinct vertices. This argument makes no independence assertion between different right actions at the same role.

The identity from the left product to the right product in the original factor coordinates is the required edge. Use its transported isomorphism after the common strip identifications. Since $d_x$ is inner the individual equation holds modulo inners. As in the first case the edge names are transported by the packets and are fixed by $A$.

**Implementation.** Compute all factor maps on actual generators, using subgroup kernels and lifts for the diagonals, and actual legal factorizations from [fixed](1_prefix.md#6_literal/1_prefix::def::fixed) for the right action. Choose $y_i\in\mathcal L_{ii'}\cap U_{i'}x_i$ to compute $\theta^R(x)$. In the doubled case the additional action at a prescribed role lies in the extension of the original stationary frame action modulo inners by the product of the actual inner groups.

This product is stationary, so the new action is stationary too. Complete the frames under all the edge maps using [frames](4_frames.md#6_literal/4_frames::lem::frames). Counts of edges, roles and frames are bounded by fixed powers of the corresponding retained sizes. $\blacksquare$

---

<a id="6_literal/6_links::def::weak"></a>`def::weak` << [def::link](#6_literal/6_links::def::link), [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint)

**Definition (A partial anchor).**
Fix a source and possible destination of an oriented edge. Keep the top, the actual alignment of its decorated address, the induced action on its incidence and edge packet names at that role, and the actual tail frame map. Keep the whole induced map on the list of those names, so at a fixed decorated address requesting identity on them is a kernel condition.

This list is fixed pointwise by $A$. In the anchored comparison include the retained maps in the higher data and in the shared movement, retaining the old $h$. The anchor fixes only the specified projections of the terminal action at that role. In particular a movement among individual factors need only obey the retained frame prescriptions and packet names.

The **partial anchor test** asks which such retained maps extend to a true map satisfying every equation of the indicated component. The projected answer is a table on the retained data. This projection forgets the other components of $h$, so a witness at top identity can have nonidentity shared movement.

For a pair of roles pull back the entries for their indicated edge moves. Impose them on the permanent legal table by [fixed](1_prefix.md#6_literal/1_prefix::def::fixed) on the edge names. The same tuple $x_i$ must pass the entry for $e\mapsto x_i e$ at each displayed edge, with possibly different extension witnesses. The entries compose and invert by composition and inversion of the component witnesses.

---

<a id="6_literal/6_links::lem::arrival"></a>`lem::arrival` << [def::weak](#6_literal/6_links::def::weak), [6_literal/3_packets::def::packet](3_packets.md#6_literal/3_packets::def::packet)

**Lemma (Solving the partial anchor).**
The test of [weak](#6_literal/6_links::def::weak) reduces to fixed-address comparisons, the blind pair comparison of [pairs](1_prefix.md#6_literal/1_prefix::cor::pairs) and actual inner corrections. It returns exactly the projected maps with full witnesses.

**Proof.**

Prescribe the actual edge alignment, retaining its full preimages. All candidate maps already carry incidence and edge names with their endpoints. Use the entering true group at this pin. Start the reached set at the tail. At each round keep all the link equations attained in earlier rounds.

The current shared kernel acts trivially on the frames at reached vertices. This holds at the start because the tail map is retained, and afterwards by the equations along the reached paths. The kernel also fixes all edge and incidence packet names since it is contained in the original $A$.

From every reached vertex $v$ take all outgoing edges. For an edge $e:v\to w$ its proposed arrival at $w$ is

$$
                   a_e(x)=F_{xe}\theta_v(x)F_e^{-1}.
$$

At each reached $w$ include the actual map $\theta_w(x)$ as a further arrival, with all its displays. These formulas use only frame maps at reached vertices. In particular for the displaying role of $e$, $\theta_v(x)$ is its actual tail map and the names determining $F_{xe}$ are read there. For a transport $y$ following $x$,

$$
 \begin{aligned}
 a_{xe}(y)a_e(x)
   &=F_{yxe}\theta_{xv}(y)F_{xe}^{-1}F_{xe}\theta_v(x)F_e^{-1}\\
   &=F_{yxe}\theta_v(yx)F_e^{-1}=a_e(yx).
 \end{aligned}
$$

The proposed maps and their incidence designations are therefore transported readings, invisible to the current true shared kernel.

Impose equality of all arrivals at a vertex by [pairs](1_prefix.md#6_literal/1_prefix::cor::pairs). For a fixed pair of underlying roles group the designated arrivals by the actual induced name action. If a role displays several right actions, read them all through the same actual tuple at that role. The simultaneous target at which the arrivals must agree is transported because every candidate transports the graph.

At the prescribed anchor the two homogeneous sides and any cross carry their reached sets by the current alignment. The position sets at each pair are therefore transported on the actual projected table. This step asks for agreement of proposed maps. No actual map of a new vertex occurred in computing them.

When the arrivals agree at a new vertex $w$, the forced map differs from the present $\theta_w(x)$ by a destination inner by [construction](#6_literal/6_links::lem::construction). Use the subgroup of $A_*$ giving identity inners at all previously reached vertices. It still gives all independent inners at the new vertices by [inner](4_frames.md#6_literal/4_frames::lem::inner). Its generators preserve the partial anchor, since they fix the packet names, the shared movement and the initial tail frame.

They preserve the earlier links and all the arrival equalities just imposed. Thus this is a correcting group in the current domain. It is transported since the reached sets are transported. Correct all new vertices together, using [correction](4_frames.md#6_literal/4_frames::lem::correction). The successful subgroup inside the correcting group gives identity at each new vertex, with full kernel elsewhere.

The attained equations imply the tested arrival equalities. Keep the actual equations on their displays, enlarge the reached set and continue. The last round includes outgoing edges between already reached vertices, so it also enforces any still untested internal equations. Every round with new vertices increases the reached set, and every imposed condition was necessary for the original component equations. After the last round the full component satisfies them. Project this complete comparison to the partial anchor with its original preimages. $\blacksquare$

---

<a id="6_literal/6_links::lem::walk"></a>`lem::walk` << [def::weak](#6_literal/6_links::def::weak), [3_interfaces/1_model::def::task](../3_interfaces/1_model.md#3_interfaces/1_model::def::task)

**Lemma (When nonidentity closed walks force progress).**
If every intersection with the permanent legal tables in [weak](#6_literal/6_links::def::weak) leaves those tables unchanged, every closed-walk composition is the identity on each side.

**Proof.**

Work on one homogeneous side and one component. Let $P$ consist of the maps in the true top kernel $V=\ker\nu$ that preserve the component and satisfy all its equations. Their shared movement may be nonidentity. For each oriented edge $e:v\to w$ take $P_e\le P$ fixing its decorated address and the indicated packet names at its role. This subgroup is subnormal in $P$. The decorated address has a chain of successive kernels by [kernel_order](../3_interfaces/1_model.md#3_interfaces/1_model::lem::kernel_order), and the whole induced permutation of the names is another kernel at that address. The edge and both endpoint vertices are fixed by $P_e$.

For any prescribed inner at the tail choose a tuple in $S_i=A_i\cap\mathcal L_{ii}$ inducing it there. This is possible by $H_\beta=D_\beta$, and on a doubled edge the two actions agree on legal maps. The tuple has identity decorated address and packet names since it comes from the image of $A$. Unchanged permanent tables mean its retained partial anchor is achieved by a map in $P_e$, including the indicated tail inner. Thus $P_e$ induces all inners at the tail and also at the head by the equation.

Intersect these subgroups along a connected list of edges. At a common vertex $v$, both the preceding intersection and the new subgroup are subnormal in $P$ and fix $v$. Work in

$$
         P(v)=\{x\in P:xv=v,\ \theta_v(x)\in J_v\}.
$$

Intersect each of the two subgroups with $P(v)$. The intersections are subnormal there, and both still cover $J_v$ because the restriction retains every lift of an inner.

By [joint_image](1_prefix.md#6_literal/1_prefix::lem::joint_image) their intersection covers $J_v$, since this group is perfect. The equations on the fixed edges transport all these inners to each previously reached vertex and to the new one. Induction proves that the intersection for the ordered edges of a closed walk fixes those edges and realizes every inner at its start.

The closed-walk automorphism $\phi$ consequently commutes with every inner of the initial simple product. Thus $\operatorname{Int}(\phi(a))=\operatorname{Int}(a)$ for every element $a$ of that product. Its center is trivial, so $\phi=1$. The reasoning uses only the stated projections on the respective homogeneous side. $\blacksquare$

---

<a id="6_literal/6_links::prop::full"></a>`prop::full` << [def::link](#6_literal/6_links::def::link), [def::weak](#6_literal/6_links::def::weak), [6_literal/3_packets::def::packet](3_packets.md#6_literal/3_packets::def::packet)

**Proposition (Exact progress in the full case).**
In the case of full incidence projections there is a strict necessary permanent table refinement or an exact strict solution of $W\mathcal L$. The operations have polynomially many rounds and tables on the retained frames, besides the fixed, blind and shorter operations and the original group calculations.

**Proof.**

Construct the graph by [construction](#6_literal/6_links::lem::construction). Test closed-walk compositions on both sides using one spanning forest. At a vertex $w$ the tree path $P_w$ from its root gives an identification $F_{P_w}$. If for every oriented edge $e:v\to w$ one has $F_e F_{P_v}=F_{P_w}$, then compositions along all paths telescope and every closed walk has identity composition. A failure gives a nonidentity closed walk. The chosen forest is used only for this check and for computing corrections.

If a closed walk is nonidentity apply [arrival](#6_literal/6_links::lem::arrival) on the partial anchors and intersect the returned tables with the permanent legal tables. Every solution projects into them. By [walk](#6_literal/6_links::lem::walk) at least one intersection is strict. Restart there. This implication makes no rejection based solely on the closed walk.

Otherwise, for an actual candidate $x$, in every component keep its given root frame map and prescribe at $w$ the map

$$
                F_{xP_w}\theta_{\mathrm{root}}(x) F_{P_w}^{-1}.
$$

This prescription is independent of the chosen path by the closed-walk condition on the two sides. In particular one can use the path $P_v$ followed by $e:v\to w$ as the path to $w$. This gives exactly the edge equation. The image of the chosen root need not be the chosen root of the target component. The difference from $\theta_w(x)$ is a destination inner by induction along the path and the individual-edge assertion of [construction](#6_literal/6_links::lem::construction). Correct simultaneously by $A_*$ using [correction](4_frames.md#6_literal/4_frames::lem::correction).

For the homogeneous correcting group retain the preimage of the group of one arbitrary inner per component at its root and its forced transports at the other vertices. This is exactly its successful subgroup by the path formula. Its generators lift through the independent inner image of [inner](4_frames.md#6_literal/4_frames::lem::inner).

The equations now give $W\mathcal L$ exactly. The homogeneous equations exclude an independent nonidentity inner on one endpoint of an edge between distinct vertices, so the restriction is strict. The alignments are ordered pairs of oriented edges. The decorated maps, name action and tail frame map remain variable coordinates. Each growth calculation visits at most the number of vertices plus one rounds, using pairs of arrivals on the actual frame data. This proves the stated count with the stipulated operations. $\blacksquare$

---

<a id="6_literal/6_links::cor::progress"></a>`cor::progress` << [6_literal/3_packets::def::packet](3_packets.md#6_literal/3_packets::def::packet), [3_interfaces/1_model::def::task](../3_interfaces/1_model.md#3_interfaces/1_model::def::task)

**Corollary (Local-map progress at one height).**
Given the fixed-address operations, pure translations, shorter comparisons and the affine operations and data in [packet](3_packets.md#6_literal/3_packets::def::packet), the local-map comparison is solved on its original domain with no call to an unrestricted shared-linear task at this height. With this result the general shared-linear task is also solved at the same height. The number of successive strict transitions on a fixed domain is polynomial in its description.

**Proof.**

Intersect the current table with actual projected maps, impose its $A$-saturation and update it on the attained group as in [chief](3_packets.md#6_literal/3_packets::lem::chief). If not solved, take one critical orbit. For an elementary section use [active](3_packets.md#6_literal/3_packets::prop::active) in its chief version.

For a nonabelian section use [proper](5_proper.md#6_literal/5_proper::prop::proper) or [full](#6_literal/6_links::prop::full) according to its actual incidence images. In each case a strict transition is obtained, with every solution preserved. On a cross loss retain the two self-comparisons. Every tested role is kept in the list even if the group becomes intransitive. Recompute the current orbits at each restart.

Write $\Gamma_0,\Gamma_1$ for the two current homogeneous groups. Use as a decreasing integer bound

$$
 \lfloor\log|\Gamma_0|\rfloor+\lfloor\log|\Gamma_1|\rfloor
      +\sum_{\mathcal L_{ij}\ne\varnothing}
                   (1+\lfloor\log|\mathcal L_{ij}|\rfloor)
$$

over all nonempty permanent entries on both sides and between them. A strict subgroup or nonempty coset reduction divides the previous size by at least two. An emptied entry loses at least one. A lost cross may be charged once separately. All entries live on the same retained projections, or equivalently their original preimages there.

Thus the initial bound is polynomial in the explicit description. Temporary tableaux, tests and frame identifications are not new permanent role domains. At the end every role is solved, so the full current maps are exactly the required maps. Finally [active](3_packets.md#6_literal/3_packets::prop::active) with this local-map operation solves the shared-linear task, with the additional strict decreases of its remaining dimension. $\blacksquare$
