---
namespace: 12_paths/10_addresses
imports:
  - ../11_return/1_sizes.md
  - ../11_return/2_labels.md
  - ../11_return/4_system.md
  - ../11_return/5_measured.md
  - ../3_interfaces/2_records.md
  - ../3_interfaces/5_hall.md
  - ../6_literal/7_state.md
  - ../6_literal/8_field.md
  - ../6_literal/9_physical.md
  - ../8_chart/13_tuples.md
  - ../8_chart/1_frames.md
  - 1_model.md
  - 6_visibility.md
  - 8_rates.md
  - 9_components.md
---

# The physical tree after taking orbits

We keep joint orbit data in the sense of [HJ](../references.md#references::ref::HJ). A point in this tree can be an orbit of an address together with several earlier bare entries. Even when the earlier entries individually have known destinations one still has to check all the required incidences.

---

<a id="12_paths/10_addresses::def::points"></a>`def::points` << [12_paths/9_components::def::actual](9_components.md#12_paths/9_components::def::actual), [12_paths/9_components::def::index](9_components.md#12_paths/9_components::def::index), [6_literal/9_physical::def::placement](../6_literal/9_physical.md#6_literal/9_physical::def::placement)

**Definition (Blocks and designated positions).**
Use the placement of [placement](../6_literal/9_physical.md#6_literal/9_physical::thm::placement) on the actual auxiliary representation at [actual](9_components.md#12_paths/9_components::def::actual). Put every complete old selector on entry to its own copy before any reading that needs its private choice. A completed comparison using only an exterior is represented on that entire exterior. The placements before and after a displayed value has been made common are those of [suffixes](../6_literal/9_physical.md#6_literal/9_physical::lem::suffixes).

Take the $A$-orbits of physical blocks. Write $[t]$ for the orbit of the full bare path of a block $\beta$. Use $b_\beta=[t]$, with the complete selector values and fixed types retained separately. Use the last component of [index](9_components.md#12_paths/9_components::def::index). When no new bare position is needed, use the old path, extended by a dummy point. Take as fresh points the orbits of all indicated bare readings at this attachment, each with its path. Include all the real operands of a packet jointly when a reading requires that packet. Use a designated fresh bare point also for each next address.

In interpreting these points, the underlying bare domain is the one before conditioning on the complete earlier selectors. Indicate eligibility at an address by its actual transported relation to those labels. Away from a particular eligible copy the same earlier pre-zero system can be used to transport the bare data. This is the domain of the high action on the bare points. An already prescribed earlier higher map is a reading. An actual anchor, including an old augmented anchor, is an address whenever it distinguishes attachments.

---

<a id="12_paths/10_addresses::lem::physical_action"></a>`lem::physical_action` << [def::points](#12_paths/10_addresses::def::points), [12_paths/1_model::def::blocks](1_model.md#12_paths/1_model::def::blocks)

**Lemma (Action and projections).**
These are physical blocks with the indicated actions and path projections. The action is through the last component on every fresh point, with the actual projections to all earlier addresses preserved. In particular the designated destination rule of [blocks](1_model.md#12_paths/1_model::def::blocks) holds.

**Proof.**

1. **Tree.** The $A$-action respects the path projections by [placement](../6_literal/9_physical.md#6_literal/9_physical::thm::placement). The parent orbit of any block orbit is well-defined and the depth is unchanged. The root orbit is a singleton. A block in the original tree is determined by its bare path, types and actual selector values. Since $A$ fixes these labels, its orbit is determined by the orbit of the bare path and the same labels. Taking the orbit of the full path retains the incidences which would be lost on replacing each entry separately by an orbit. The component assignment is constant on the orbit. It stays the same or advances by an edge on entering a child.
2. **Maps.** Take a passing tuple or an operating transport as in [tree](9_components.md#12_paths/9_components::lem::tree). At a physical block apply the genuine lift of its last component to the original bare records. This respects the eligible domain with its transported indices by [words](../6_literal/9_physical.md#6_literal/9_physical::lem::words). It gives well-defined maps on the orbits since the lift normalizes $A$.
   On a child with no change of component the maps agree at the address. At a component change the ratio belongs to $L_e$. The **whole group** $L_e$ fixes the entering bare address, every earlier bare projection and the common exterior readings at that entrance. This holds also at the transported entrance, since the kernel was taken on the whole transported family by [kernels](9_components.md#12_paths/9_components::lem::kernels). In particular the parent and child maps send the entering address to the same address. The labels move by the root value, independent of the left ratios. They are fixed for a passing tuple.
3. **Composition.** These rules respect composition at the indicated destinations by the component formulas of [tree](9_components.md#12_paths/9_components::lem::tree) and by the parent-child agreement. They give bijections using inverses. Conjugating the passing action by an operating transport gives the tuple action of [tuple_group](../8_chart/13_tuples.md#8_chart/13_tuples::lem::tuple_group), so they give the required action of $\mathcal A$. This construction did not use an action of the quotient $\bar G$ on individual representatives of $[t]$. $\blacksquare$

---

<a id="12_paths/10_addresses::lem::conditional"></a>`lem::conditional` << [def::points](#12_paths/10_addresses::def::points)

**Lemma (Conditional log orbit).**
At a physical block the orbit of any fresh point, including a next address, under the **high** stabilizer of the joint bare address has log size $O_A(k)$. More precisely for a bare path $t$ and additional data $u$ put $A_t=A\cap\widetilde G_t$. Then

$$
   |\bar G_{[t]}\cdot[(t,u)]|
      =\frac{|\widetilde G_t\cdot u|}{|A_t\cdot u|}.
$$

The denominator is prime to $p$. The physical and component heights are $O_A(1+H)$.

**Proof.**

The projection $\widetilde G_t\to\bar G_{[t]}$ is onto. If $gt$ lies in $At$, choose a single $a\in A$ with $agt=t$. This choice corrects the entire path.

The map $u'\mapsto[(t,u')]$ from $\widetilde G_t\cdot u$ to the displayed orbit is therefore onto. Its fibers are exactly the $A_t$-orbits. Since $A_t$ is normal in $\widetilde G_t$ by [measure](../11_return/5_measured.md#11_return/5_measured::lem::measure), each fiber has size $|A_t\cdot u|$, which divides $|A|$. This proves the equality, also for a dummy entry. Along nested paths both products telescope by orbit-stabilizer. For a path $t'$ extending $t$, the product of the successive denominators is $[A_t:A_{t'}]$, and the product of the numerators is $[\widetilde G_t:\widetilde G_{t'}]$.

The bare action on the right exists without specifying the moved complete words by [words](../6_literal/9_physical.md#6_literal/9_physical::lem::words). Its log size is $O_A(k)$ by [rank](../6_literal/8_field.md#6_literal/8_field::lem::rank) and [placement](../6_literal/9_physical.md#6_literal/9_physical::thm::placement). In that bound a newly released sibling or anchor uses its own genuine descriptor, and a carried fixed pin has just one destination once its stipulated attachment is fixed. A reference to a prior predicate uses its prior roles with the common attachment added only once. A complete table at a role adds no factor equal to the number of its possible values.

The original path has the depth bound of [depth](../6_literal/9_physical.md#6_literal/9_physical::lem::depth). Taking orbits preserves it. Component changes are only among those entries. The projection $[(t,u)]\mapsto[t]$ is equivariant under $\bar G$ on the uncut high domains, since the action on both orbits is by a common lift. Each component history is realized by at least one eligible physical path, since we included precisely the histories required for the tests. Hence its length satisfies the same bound. $\blacksquare$

---

<a id="12_paths/10_addresses::lem::qualify"></a>`lem::qualify` << [def::points](#12_paths/10_addresses::def::points), [12_paths/1_model::def::readout](1_model.md#12_paths/1_model::def::readout)

**Lemma (Whole readings at their terminals).**
In these data the qualification requirement holds for every original principal record, for each entering bare address and for every reading of the initial translation. One can use the least signed high mark of the actual joint bare point. In particular a projected whole map on a scheduled variable at its reading terminal determines the corresponding actual $C$-reading on **every** represented source operand.

**Proof.**

1. **Bare point.** The log orbit of a whole addressed point in the high cover is $O_A((1+H)k)$ by the successive stabilizer indices in [conditional](#12_paths/10_addresses::lem::conditional). Take the high point mark by [broad](../11_return/2_labels.md#11_return/2_labels::lem::broad) and [minimal_mark](../8_chart/1_frames.md#8_chart/1_frames::cor::minimal_mark). The choice is intrinsic. Two $C$-elements in the same whole map class at that terminal differ on the right by a member of $C$ fixing the orbit. Such a difference fixes the actual points by [decode](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::decode). In particular the ordinary address terminal requires no choice of extra columns for reading its bare image.
2. **Maps at the point.** The principal readings of [scopes](../6_literal/9_physical.md#6_literal/9_physical::lem::scopes) and [higher](../6_literal/9_physical.md#6_literal/9_physical::lem::higher) have their necessary tags and qualifying real operands in this same point. The low part of the original top, whole stationary and frame actions at their indicated parents, and linear actions in other characteristics are successive observations of [tower](../11_return/5_measured.md#11_return/5_measured::lem::tower).
   Apply it at the high point terminal. The compact value is already the identity on $C$. On the genuine $C$-intersection, the original affine data in the present characteristic use the tag interpretation or the small conjugation ambiguity and occupied child of [old_affine](../6_literal/9_physical.md#6_literal/9_physical::lem::old_affine). In particular an observation which was a different-characteristic matrix at its birth can be a same-characteristic one now. The latter proof still gives its actual whole reading.
3. **Prior top and packet.** Read the composite higher coordinates in the order prescribed on these real operands, as in part 2 of [tower](../11_return/5_measured.md#11_return/5_measured::lem::tower). A legal table uses that value on its indicated reference, including any inherited pins there. It must agree with each of the actual readings supplying it. A shared action on a large collection of independent paths is retained at all of their separate positions.
   A packet test uses its original marked operands and incidence maps by [recognition](../3_interfaces/2_records.md#3_interfaces/2_records::lem::recognition). The slot displacements and any specified coefficient transports are read from their real operands by [coefficients](../6_literal/7_state.md#6_literal/7_state::lem::coefficients). Thus all readings required at each point are constant on its indicated whole classes. This argument applies at each representative of its orbit. No passage to a quotient of a whole same-characteristic linear group by an arbitrary stabilizer was used.

In particular the marks can be taken on the joint bare point, before any selector-specific test of its values. If fixed observation types are used, they transport together with that bare data. The inheritance and inclusion at the projected terminal now follow by [records](1_model.md#12_paths/1_model::lem::records). $\blacksquare$

---

<a id="12_paths/10_addresses::lem::labels"></a>`lem::labels` << [def::points](#12_paths/10_addresses::def::points), [12_paths/8_rates::def::scale](8_rates.md#12_paths/8_rates::def::scale), [6_literal/9_physical::def::birth](../6_literal/9_physical.md#6_literal/9_physical::def::birth)

**Lemma (Additional labels at the depth of a child).**
At an original producer $v$, use the uncut placement. For each $d\ge1$ take $\mathcal C_d$ to consist of the earlier producers $c$ whose nonfixed complete selectors occur on an edge entering depth $d$. Set $B(c)=B_{s(c)}$ and $L_d=\max(\{0\}\cup\{B(c):c\in\mathcal C_d\})$. Under the high-rank margin for these lengths the following bounds hold, including in each compatible later measurement.

1. For every $c\in\mathcal C_d$ one has

   $$
         s(c)>s(v),\qquad d\le C_A(1+s(c)-s(v)).
   $$

2. The label condition of [blocks](1_model.md#12_paths/1_model::def::blocks) holds with

   $$
         \Lambda_d\le(2+x)^{C_A}(1+L_d).
   $$

   No earlier label in the index of this component needs to be included again.

**Proof.**

1. **Locate the actual occurrence.** Use [depth](../6_literal/9_physical.md#6_literal/9_physical::lem::depth) before taking the orbits. An edge with a complete word enters its pre-zero copy after the public readings required outside it have been displayed. This applies also to a choice inside an open prefix, with the immediate sibling kept separately. A completed word in another characteristic still has this edge even when its component does not change.

   The group $A$ preserves depths and the construction of the products. In particular taking its orbits preserves the entering edge, with the same word, even where several bare attachments give one orbit. By [physical_action](#12_paths/10_addresses::lem::physical_action) the projection to every earlier block remains defined. This proves the depth inequality for every occurrence in the union over this level.
2. **Fix the indicated labels.** By [representation](../6_literal/8_field.md#6_literal/8_field::prop::representation) the words use the original compact action. Individual letters in it satisfy [letters](../11_return/2_labels.md#11_return/2_labels::def::letters) by [rank](../6_literal/8_field.md#6_literal/8_field::lem::rank) and [raw](../11_return/5_measured.md#11_return/5_measured::lem::raw). Use [word](../11_return/2_labels.md#11_return/2_labels::lem::word) on each word newly required for the chosen child. The total ordinary dimension of its two signed spaces is $O_A(w B(c))$. Every lift off a completion fixes the word, since $P_0$ fixes all its letters. The same assertion holds at a narrower support using the projections.

   A single step uses a bounded number of new complete words. Sum their spaces separately in the two signs. The single sibling still open for comparison was included in the bare estimate of [conditional](#12_paths/10_addresses::lem::conditional). A prescribed earlier pin already has its required move at the indicated attachment. Fixed types use no new columns. Now $w=O_A(\sqrt x)$ by [margins](../11_return/1_sizes.md#11_return/1_sizes::lem::margins), proving the bound for a single child, uniformly over every child at this depth.

   More explicitly a later component index in [index](9_components.md#12_paths/9_components::def::index) can repeat the whole path of earlier selector values. When entering that component the operating group is already a subgroup of the stabilizer of the preceding path. The earlier labels are fixed by the very same compact action, since each ratio has trivial compact coordinate. The omitted columns from their selections also project to zero on every subsequent support by [child](6_visibility.md#12_paths/6_visibility::lem::child). Neither the copies of their names nor the old incidence restrictions add to $\Lambda_d$.

   At a later measurement return to the original system at $v$ by [compatible](../11_return/4_system.md#11_return/4_system::lem::compatible). Use the original placement and make the signed-space calculation afresh over the new measured group. The families $\mathcal C_d$ include syntactically variable choices even when some measured group happens to fix them. The estimate therefore does not rely on any fixation in a previous measurement. $\blacksquare$
