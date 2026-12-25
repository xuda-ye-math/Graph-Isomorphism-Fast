---
namespace: 12_paths/9_components
imports:
  - ../11_return/1_sizes.md
  - ../11_return/2_labels.md
  - ../11_return/4_system.md
  - ../11_return/5_measured.md
  - ../3_interfaces/1_model.md
  - ../3_interfaces/4_products.md
  - ../3_interfaces/5_hall.md
  - ../6_literal/8_field.md
  - ../6_literal/9_physical.md
  - ../8_chart/13_tuples.md
  - ../8_chart/1_frames.md
  - 1_model.md
---

# Genuine operating transports at a measured comparison

We now verify the abstract requirements on the marked and stationary comparisons of [HJ](../references.md#references::ref::HJ). An earlier comparison can require a private witness for a whole family of slots. Its public map is already specified. The remaining choices over this map must supply the required shifts at **all** those slots simultaneously. We use one component for the corresponding correction, with its true group of allowed ratios. The family can move to another family under an operating transport.

The construction starts before passage to orbits. It uses one actual finite group, including the earlier witnesses still required at this comparison. The action on the orbits and its shorter address bounds will come from this group.

---

<a id="12_paths/9_components::def::actual"></a>`def::actual` << [11_return/5_measured::def::plane](../11_return/5_measured.md#11_return/5_measured::def::plane), [11_return/5_measured::def::query](../11_return/5_measured.md#11_return/5_measured::def::query), [6_literal/9_physical::def::placement](../6_literal/9_physical.md#6_literal/9_physical::def::placement), [3_interfaces/4_products::def::prezero](../3_interfaces/4_products.md#3_interfaces/4_products::def::prezero)

**Definition (The representation used).**
Take one homogeneous literal envelope at a producing translation, before its selected subsets are imposed. Include also the version measured on the old pre-merge system using a later compatible subgroup. Use the entire joint representation of [representation](../6_literal/8_field.md#6_literal/8_field::prop::representation) with the earlier private witnesses exposed.
Use its top kernel $T$, shared kernel $B$, displacement $d$ on $B$, and all its actions on the original and earlier data. In particular $B\le T$ as in [system](../3_interfaces/1_model.md#3_interfaces/1_model::def::system). The ordered affine point tests omitted from the designated reference of the envelope have their own prescribed earlier domains. We will make no claim of recognizing their kernels by tests on private copies.

Use either measured choice of $\Pi,A,C,\widetilde G,\bar G$. Put $I_{\rm out}=I/A$ and $N_i=\mathcal N_i$ for $i\in I_{\rm out}$. The class $i$ denotes an orbit of slots, with the simultaneous invariant summand on that orbit. Given any prescribed supported subgroup $H'$ of the row query choose $H_1\le H'$ minimal above the same supported scalar. Use

$$
            G_0=CH_1,\quad P_0=\ker(\pi|_{G_0}),\quad
            K_0=C\cap B.
$$

Here $C$ and its subgroups are taken before dividing by $A$ and identified with their embedded images. Write $\widetilde G_0$ for the full preimage of $G_0$ in $\widetilde G$.

---

<a id="12_paths/9_components::lem::outside"></a>`lem::outside` << [def::actual](#12_paths/9_components::def::actual)

**Lemma (Groups and initial output).**
The two covers and the initial output have the properties required in parts 1 and 3 of [entrance](1_model.md#12_paths/1_model::def::entrance). Moreover

$$
    d(K_0)=d(B)^A,\qquad
    (d(K_0))^\perp=E
$$

in the measured coordinates of the row query.

**Proof.**

By [public](../11_return/4_system.md#11_return/4_system::lem::public) and [compatible](../11_return/4_system.md#11_return/4_system::lem::compatible) this is a permitted joint representation, also in a compatible later test. Use [measure](../11_return/5_measured.md#11_return/5_measured::lem::measure) and [raw](../11_return/5_measured.md#11_return/5_measured::lem::raw). In particular $C=C_\Pi(A)$ is normalized by $\widetilde G_0$, centralizes $A$ and intersects it trivially. The high rank is $h-O_A(w)$, and $H_1$ is perfect by [minimal](../11_return/1_sizes.md#11_return/1_sizes::lem::minimal).
The shared identity is invariant under conjugation on this representation, so $K_0$ is normal in $G_0$. The action of $K_0$ on the original output is by translations with all slot positions fixed. Conjugation transports a translation vector by the linear part of the affine action. On $K_0$ these vectors are $A$-fixed. Take the full image by [centralize](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::centralize) **before** the quotient. This gives the first identity and [measure](../11_return/5_measured.md#11_return/5_measured::lem::measure) gives the second.

At an initial position the original log orbit is $O_A(k)$ by [rank](../6_literal/8_field.md#6_literal/8_field::lem::rank), and passing to the $A$-orbit cannot enlarge it. Take the minimal high signed mark with point coverage furnished by [broad](../11_return/2_labels.md#11_return/2_labels::lem::broad) and [minimal_mark](../8_chart/1_frames.md#8_chart/1_frames::cor::minimal_mark). Its size is $O_A(w)$. By [tower](../11_return/5_measured.md#11_return/5_measured::lem::tower) the corresponding perfect terminal acts trivially on the invariant coefficient. Every supported perfect group in the stabilizer fixing the projections of these columns lies in that terminal, by [restriction](../8_chart/1_frames.md#8_chart/1_frames::lem::restriction). Thus the required coefficient action holds. $\blacksquare$

---

<a id="12_paths/9_components::def::index"></a>`def::index` << [def::actual](#12_paths/9_components::def::actual)

**Definition (Component indices).**
Begin with the root component. In the physical placement use the following steps.

* For a completed marked family of old characteristic $p$, make an edge $e:u\to v$ when testing the copy belonging to a selected **whole** word $F$ over its earlier exterior. Use the earlier system just before zero, with all its prior predicates. Retain all attachments of this same type over the current index. The edge test is on all the eligible selected slots of these attachments together.
* Keep the current component through a completed marked family in another characteristic and through a completed augmented family. Each keeps its own physical blocks. Keep the component through ordinary copies too. A required pre-zero existence with no selected zero needs no ratio edge.

The index of a new component retains its parent index, the history of construction types and all complete marked words used along this part of the path, including intervening marked words in other characteristics. An augmented anchor stays a bare address. The component index does not single out a moving bare attachment.
Use each independent product occurrence with its own construction type, allowing transports of the attachments of that type. If two indices would agree, use their one transported collection, with coupled constraints kept together. At a repeated construction the history specifies the occurrence in the original program, independently of the index values on its transported copies.

For an edge of type $i$, take the whole private kernel $K_i$ of [words](../6_literal/9_physical.md#6_literal/9_physical::lem::words) and use

$$
                   L_e=C\cap K_i .
$$

The collection here is closed under the full homogeneous group of the joint representation, before imposing the eligibility of any particular $F$ or the earlier selectors recorded in the index. Eligibility still determines which slots are tested. For a child retaining a smaller indicated set of the independent copies, the other copies of this type remain in the kernel definition.

Two distinct complete words requiring a new component here give different component indices, even though one index can serve many attachments. The correction for one word need not serve another.

---

<a id="12_paths/9_components::lem::kernels"></a>`lem::kernels` << [def::index](#12_paths/9_components::def::index)

**Lemma (Normality, types and outside readings).**
The private groups $L_e$ are normal in $G_0$ and the same at transported edges. All component indices transport by the action on the indicated old labels, with $P_0$ acting trivially. On each edge the private group fixes the bare data and observations required outside that collection, including all earlier entry addresses. On the eligible subfamily $K_i$ realizes the full joint direction $U_e$ and $L_e=C\cap K_i$ realizes precisely $U_e^A$.

**Proof.**

The private kernel is a kernel in the top-identity group on the entire outside action by [private](../3_interfaces/4_products.md#3_interfaces/4_products::lem::private). The construction type comprises the entire transported family by [words](../6_literal/9_physical.md#6_literal/9_physical::lem::words). In particular $K_i\trianglelefteq T$, so $\Pi\cap K_i$ is Sylow in $K_i$. The group $\widetilde G_0$ preserves both $K_i$ and $C$ by conjugation. The intersection $C\cap K_i$ therefore maps to a normal subgroup of $G_0$ and intersects $A$ trivially. This gives the asserted normality even if the underlying single attachments are permuted. In particular $L_e$ need not be contained in $K_0$.

The top coordinate acts on the labels in their original branch, including transfers between attachments, by [representation](../6_literal/8_field.md#6_literal/8_field::prop::representation). At compact identity that action is trivial. Thus $A,\Pi$ fix the labels, and the action of $\widetilde G_0$ on them descends to $G_0$. The assertion for $P_0$ follows from [kernel](../11_return/2_labels.md#11_return/2_labels::lem::kernel). As the index retains the whole history of earlier selector values, its descendant's destination is determined without a new choice of a transporter at a bare attachment.

At outside identity the independent attachments have product fibers, and the private kernel fixes everything displayed outside this collection, by [independence](../3_interfaces/4_products.md#3_interfaces/4_products::lem::independence) and [words](../6_literal/9_physical.md#6_literal/9_physical::lem::words). The positions used to enter this copy are among such outside data. A direction on the indicated slots is therefore exactly the image of $K_i$ there.
In a coupled attachment it is the image on the **joint** comparison. The $A$-fixed part of this direction is attained from $C\cap K_i$ by [centralize](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::centralize), since the slot subfamily at a fixed index is $A$-invariant. Thus enlarging the collection for normality introduces no spurious joint translation on the selected slots. $\blacksquare$

---

<a id="12_paths/9_components::lem::affine"></a>`lem::affine` << [def::actual](#12_paths/9_components::def::actual), [def::index](#12_paths/9_components::def::index)

**Lemma (Edge equations and a change of origin).**
For every edge $e$ there is a finite abelian $p$-group $M_e$ and a transported affine action on the indicated groups, with linear part $m_e(g)$ and rebased displacement $d_e(g)$ at source edge $e$, for $g\in G_0$. Its restriction to $C$ is an affine action on $M_e$ and satisfies

$$
  m_e(L_e)=1,\qquad
  d_e(C)\subseteq d_e(L_e).
$$

For every $g\in G_0$ there is $\ell\in L_{ge}=L_e$ with $d_e(\ell g)=0$.

**Proof.**

On the full pre-zero family average the old affine translates of zero by $A$, as in [origins](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::origins). For each index $e$ let $\mathcal M_e$ denote the original direct sum over its actual selected slots, $U_e$ the joint direction, and $o_e$ the projection of that average. Each $o_e$ belongs to $U_e$. It is an affine fixed point for $A$ there. With $d_e^0$ denoting original displacements put

$$
   M_e=\mathcal M_e^A,\qquad
   d_e(g)=m_e(\tilde g)o_e+d_e^0(\tilde g)-o_{ge}
$$

for any lift $\tilde g\in\widetilde G_0$. In the last formula $m_e$ denotes the original linear transport to the destination before restricting to invariants. The difference lies in $U_{ge}^A$ by [origins](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::origins), since all these genuine maps already satisfy the projected condition and normalize $A$. The linear maps take invariants to invariants. Changing the lift by a left factor in $A$ fixes the target affine origin and acts trivially on its invariant differences. Thus both maps descend. They obey

$$
     d_e(gh)=d_{he}(g)+m_{he}(g)d_e(h)
$$

by composition with the intervening origin.

The indices are fixed by $C$ by [kernels](#12_paths/9_components::lem::kernels). The restriction to $L_e$ is the original translation action. Since its image is $U_e^A$, one left factor in the target $L_{ge}$ can cancel the displacement of any $g$, as claimed. The assertion permits a different left factor at a different edge, including different selectors on overlapping slot sets. $\blacksquare$

---

<a id="12_paths/9_components::lem::tree"></a>`lem::tree` << [def::index](#12_paths/9_components::def::index), [8_chart/13_tuples::def::tree](../8_chart/13_tuples.md#8_chart/13_tuples::def::tree), [8_chart/13_tuples::def::transports](../8_chart/13_tuples.md#8_chart/13_tuples::def::transports)

**Lemma (The two true groups).**
With these indices and tests, the passing tuples and operating transports satisfy part 2 of [entrance](1_model.md#12_paths/1_model::def::entrance). Their actions on records come from actual component maps in $G_0$.

**Proof.**

Use [outside](#12_paths/9_components::lem::outside), [kernels](#12_paths/9_components::lem::kernels) and [affine](#12_paths/9_components::lem::affine). At root value in $K_0$ require all components to lie in $C$. At a child $v$ with edge $e:u\to v$ take $t_v=\ell t_u$ with $\ell\in L_e$ clearing $d_e(t_v)$. This is exactly the tree of [tree](../8_chart/13_tuples.md#8_chart/13_tuples::def::tree). Every component index is fixed by such maps. They give $\mathcal T$ by [tuple_group](../8_chart/13_tuples.md#8_chart/13_tuples::lem::tuple_group), with all root values in $K_0$ attained.

For $\mathcal J$ let $a_0\in H_1$ be arbitrary. Use its indicated action on component indices. At every child choose

$$
        a_v a_u^{-1}\in L_{ae}=L_e,\qquad d_e(a_v)=0 .
$$

These choices extend all the way down by [affine](#12_paths/9_components::lem::affine). Each component map has the same scalar and sends every index to its prescribed destination by [kernels](#12_paths/9_components::lem::kernels). Use all choices with the multiplication $(ab)_v=a_{bv}b_v$. The new ratio is

$$
     (a_{bv}a_{bu}^{-1})\,
           a_{bu}(b_v b_u^{-1})a_{bu}^{-1}\in L_{abe}
$$

by normality. The zero condition composes by the transported affine law. Inversion takes the inverse transport at the corresponding destination and also respects the ratios. These formulas give a finite group. The kernel over root identity fixes the indices, so it embeds by its component maps in a product of copies of $C$ and is a $p$-group. The scalar kernel of $\mathcal J$ is then a $p$-group by the corresponding assertion for $H_1$.

Conjugating the zero stabilizer on $M_e$ by a zero transport gives the one on $M_{ae}$. The output is equivariant by [outside](#12_paths/9_components::lem::outside). This proves the operating conditions. To interpret an element in actual observations, choose a lift of its root in $\widetilde G_0$ and then multiply on the left by the unique genuine elements of the indicated $L_e$ giving the successive ratios.
A change of that lift by a left factor in $A$ changes all component representatives by the same left factor, because $[A,C]=1$. Thus the action on the orbit records is well-defined. This last argument is not needed to make all representatives fix any one unquotiented attachment. $\blacksquare$

---

<a id="12_paths/9_components::lem::other"></a>`lem::other` << [def::index](#12_paths/9_components::def::index)

**Lemma (Earlier comparisons without a ratio edge).**
At an old marked test of characteristic different from $p$ one can use the old pre-zero comparison at the parent component and the original slot readings. At a completed augmented test one uses the actual retained comparison including its selected zero equations. Both choices are compatible with the operating action.

**Proof.**

In the first case average the old affine translates of zero over $\Pi$ by [origins](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::origins). Each projected origin is in the old joint direction and every $C$-map preserves the rebased equality there since $C\le\Pi$. The tests we take on the assignment are agreements with true $C$-maps on the real operands. These agreements transport under $\mathcal J$ since it acts by genuine normalizing maps on $C$ at the indicated components. No invariance of this particular $\Pi$-origin under $\mathcal J$ is required. The equality is used for recognition at the original operands, where it follows from the agreement.

For an augmented comparison keep the genuine child as in [suffixes](../6_literal/9_physical.md#6_literal/9_physical::lem::suffixes). Each component map is a map of the joint representation with the original anchors and tests transported together by [representation](../6_literal/8_field.md#6_literal/8_field::prop::representation). Thus its restriction already gives the actual equations of this child on its original selected slots. These slots are not selected anew after taking a subgroup. $\blacksquare$
