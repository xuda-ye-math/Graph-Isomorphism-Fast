---
namespace: 12_paths/11_recovery
imports:
  - ../11_return/4_system.md
  - ../3_interfaces/2_records.md
  - ../3_interfaces/4_products.md
  - ../3_interfaces/5_hall.md
  - ../6_literal/8_field.md
  - ../6_literal/9_physical.md
  - 10_addresses.md
  - 2_schedule.md
  - 9_components.md
---

# Recognizing the root output on the original domains

A test in the tree can inspect only a bounded number of principal readings. Its augmentation may be much larger. We identify which short tests suffice to reconstruct a map on the original domains in [HJ](../references.md#references::ref::HJ). First one needs a permutation respecting the actual paths and local maps. A completed private comparison also needs one lift on its whole displacement family.

The desired output is an element of the displacement image. It suffices to reconstruct a member of the original kernel with the specified invariant displacement. The fixed-lift identity then places that displacement in the smaller image used in the row calculation.

---

<a id="12_paths/11_recovery::def::length"></a>`def::length` << [12_paths/10_addresses::def::points](10_addresses.md#12_paths/10_addresses::def::points), [12_paths/2_schedule::def::lists](2_schedule.md#12_paths/2_schedule::def::lists)

**Definition (Principal length).**
Take $l\ge2$ large enough for every test of [scopes](../6_literal/9_physical.md#6_literal/9_physical::lem::scopes) and every equality joining a repeated reading to its designated value by [public](../6_literal/9_physical.md#6_literal/9_physical::lem::public). Include each required original slot, with its indicated affine displacement and linear readings, and a principal initial entry for a comparison to an output value.
Include the full designated higher reading on a reference when verifying a legal table or one projection of that higher reading. Permit a pair of such lists and a pair of arbitrary bare positions at one attachment. The bound is absolute. Each principal record uses its reading terminal. For a comparison where several readers coincide the test can use the same variable repeatedly. Use this fixed length and the terminal rank cap on the entire physical tree.

---

<a id="12_paths/11_recovery::lem::decode"></a>`lem::decode` << [def::length](#12_paths/11_recovery::def::length), [12_paths/9_components::def::actual](9_components.md#12_paths/9_components::def::actual)

**Lemma (One assignment of actual readings).**
From a witness on the uncut system one obtains complete readings on the original positions of every indicated occurrence. All repeated uses of one displayed value have consistent destinations, tags and whole maps. At each prescribed bounded list on a path they agree with the readings of one passing tuple, using its indicated components. All original bounded predicates and exterior agreements follow at these readings, with the following interpretation at a marked family. There one first obtains the pre-zero readings and the tests at the rebased origins. The projected zero requirement is dealt with separately.

**Proof.**

1. **Readings at real points.** At a reading variable in component $v$ take the representative of its singleton test. Project its $v$-coordinate in $C$ onto each real operand represented there. The result is independent of this representative by [qualify](10_addresses.md#12_paths/10_addresses::lem::qualify). In particular the actual point map on a whole $A$-orbit is uniquely determined by its destination orbit by [decode](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::decode). A child at a specified parent is read from the orbit of the tagged pair, with its genuine incidence to the parent.
   One key can serve several roles. Evaluate its class at the stipulated source and in the role of each reading separately. If the same component and node occur again on this path, the later singleton test includes the earlier occurrence by [birth](2_schedule.md#12_paths/2_schedule::def::birth), so their whole classes agree. A shared bare point alone imposes no equality of private maps at different components.

   For two readings of the same displayed point or map on the path use the corresponding pair test. If one role is a transported copy of an earlier displayed value, use the connection in [public](../6_literal/9_physical.md#6_literal/9_physical::lem::public), including both ends of the stipulated equality. Across a change of component the ratio fixes the entire outside data by [kernels](9_components.md#12_paths/9_components::lem::kernels). Thus such appearances supply the same actual reading. Two incomparable occurrences required to agree each connect to the same displayed value. They have no additional free comparison between choices made inside the two copies.
2. **Destinations.** At one reference all indicated position maps use the actual tagged points. The images of distinct points are distinct by the pair test at that reference. On a single orbit this also follows from the genuine point bijection. Repeated readings of the same point use the same image by part 1. A pair of distinct child indices has distinct images by [injection](2_schedule.md#12_paths/2_schedule::lem::injection) on the orbits and the preceding actual transport on each orbit, with all selector labels fixed.
   The uncut system is finite and includes the complete sets of positions, copies and types. Consequently these maps are bijective. More explicitly, on a whole union of a source sort the maps are injective into that sort, hence onto it. Projection to a parent or to a prescribed incident occurrence commutes with these bijections by the corresponding bounded incidence test. This gives bijections also on the fibers at matched parents.
3. **Predicates.** For any required list of [length](#12_paths/11_recovery::def::length) use its actual endpoint on the path. The test has one representative on the whole augmentation. Its values on the indicated roles are precisely the readings just obtained by part 1. At an ordinary predicate the representative on that component is an actual map satisfying it.
   External roles referred to along the path have the same values at the component where that predicate is evaluated, since changes of component fix the required outside data. For a displayed projection or equality the same argument applies to its two actual readers. The role list for the new predicate never expands to include all predicates defining these readers. This is the packet recognition of [recognition](../3_interfaces/2_records.md#3_interfaces/2_records::lem::recognition) on each list, with the equalities imposed on one assignment.
4. **Old tests.** At a completed augmented family use the literal child of [other](9_components.md#12_paths/9_components::lem::other). Its selected zero readings hold at every original slot. For a marked family use the true pre-zero system at that attachment. In characteristic $p$ a representative at an edge $e$ satisfies $d_e(t_v)=0$ on its **whole** selected family by [tree](9_components.md#12_paths/9_components::lem::tree). This is zero in the original selected sum as well, since the displacement of this particular representative belongs to its invariant summand by [affine](9_components.md#12_paths/9_components::lem::affine).
   In a different characteristic every component representative satisfies the rebased equality by [other](9_components.md#12_paths/9_components::lem::other). Use the original operands of each slot in both cases. In the second case apply the equality directly in the old characteristic, where $|A|$ need not be invertible. Thus all the assembled readings satisfy the rebased equality at each real slot. This does not place their collection of values in any Sylow subgroup. $\blacksquare$

---

<a id="12_paths/11_recovery::lem::one_selector"></a>`lem::one_selector` << [def::length](#12_paths/11_recovery::def::length), [3_interfaces/4_products::def::prezero](../3_interfaces/4_products.md#3_interfaces/4_products::def::prezero)

**Lemma (Returning a marked child over its exterior).**
Suppose an assembled choice for a whole selector $F$ has been recognized on all the preceding pre-zero comparisons over the same designated exterior. Include the real maps of its independent attachments, using one joint comparison for any coupled slots. Then the choice supplies a genuine zero witness over that exterior for this selector.

**Proof.**

Call the assembled pre-zero map $b_F$ and use its source and target selected affine spaces. Write the originally prescribed directions as $U_{\rm src},U_{\rm dst}$. The actual linear part $m_F(b_F)$ transports the first to the second, since conjugation transports the entire private kernel. This holds on the indicated independent collection by [words](../6_literal/9_physical.md#6_literal/9_physical::lem::words). Let $o_{\rm src},o_{\rm dst}$ be the original vectors of the two chosen origins. They belong to the respective directions by [origins](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::origins). The real slot equations of [decode](#12_paths/11_recovery::lem::decode) give, jointly,

$$
        m_F(b_F)o_{\rm src}+d_F^0(b_F)=o_{\rm dst}.
$$

Indeed each coordinate of this equation is a function of the readings already assembled on the single map $b_F$. It has the same value on those operands as on the true representative of their list. The linear transport here includes the entire actual permutation of the slots. It follows that

$$
                   d_F^0(b_F)\in U_{\rm dst}.
$$

The direction is the **image on that entire family**. Choose a left factor in the true target pre-zero kernel with translation $-d_F^0(b_F)$. Its product with $b_F$ has zero displacement and the very same exterior. The choice exists on a product of independent attachments by the fiber formula, and on a joint comparison by the definition of its direction. No simultaneous correction for distinct $F$ is required. $\blacksquare$

---

<a id="12_paths/11_recovery::thm::recognize"></a>`thm::recognize` << [def::length](#12_paths/11_recovery::def::length), [12_paths/2_schedule::def::recovery](2_schedule.md#12_paths/2_schedule::def::recovery)

**Theorem (Recognition of the initial joint image).**
For either measured action the path presentation satisfies the recognition condition. This also holds on a compatible later measurement of the original producing system.

**Proof.**

1. **Verify the ordinary hypotheses.** Apply [recognize](../6_literal/9_physical.md#6_literal/9_physical::lem::recognize) on the original placement. Parts 1 and 2 of [decode](#12_paths/11_recovery::lem::decode) give the connected readings and the bijections on the actual domains, including the attachments. Every shared root reading is identity since its singleton has a representative with root in $K_0$. At a reference the test for its entire top gives one genuine map with that top and attachment move by [higher](../6_literal/9_physical.md#6_literal/9_physical::lem::higher). Part 3 gives one genuine representative per defining predicate, with this same top when needed. Thus the same inverse transport to top identity works for every predicate at that reference.
2. **Verify the earlier comparisons.** At a marked step the genuine representatives here are taken before imposing its own zero. All earlier predicates and any independent pre-zero existence, also for an empty selector family, remain in the placement. Part 4 of [decode](#12_paths/11_recovery::lem::decode) gives exactly the displaced equations of the recognition lemma on the original slots.

   The origins and full private images meet its hypotheses by [one_selector](#12_paths/11_recovery::lem::one_selector) and its proof. In that induction the correction applies **after** recognition of the joint pre-zero map. Each selector returns a witness over the same exterior. Augmented children retain their literal zero tests by the same part 4. Thus the lemma supplies a genuine root map preserving all the prescribed public readings. The omitted ordered point clauses are not required.
3. **The original displacement.** This map belongs to $B$ by its shared readings. For each original orbit of output slots test its initial entry with the actual readings needed to compute a displacement coordinate there. Every such test has a representative with root in $K_0$.
   It gives the specified invariant vector at that orbit and the displacement at the indicated real coordinate. These comparisons refer to the same assembled root map by the preservation of exterior data in part 2. Its joint displacement therefore equals the whole prescribed vector in $\mathcal N$. It belongs to $d(B)^A=d(K_0)$ by [outside](9_components.md#12_paths/9_components::lem::outside). We needed no recognition of the entire assembled map in $C$.
4. **Domain of measurement.** The argument was made at the actual comparison of [actual](9_components.md#12_paths/9_components::def::actual). For a compatible later measurement take the **full old preimage** $E_q=\pi_b^{-1}(L_q^0)$ of [compatible](../11_return/4_system.md#11_return/4_system::lem::compatible). It contains $T^+\ge T\ge B$ and retains the original $d(B)$. On this preimage the two presentations have the same joint public images, with the preceding constraints, by [public](../11_return/4_system.md#11_return/4_system::lem::public) and [representation](../6_literal/8_field.md#6_literal/8_field::prop::representation). Choose $\Pi,A$ and take all actual readings afresh there. The fixed summands can change. The proof applies to those of this measurement. $\blacksquare$
