---
namespace: 12_paths/3_scope
imports:
  - ../8_chart/13_tuples.md
  - 2_schedule.md
---

# Restrictions and the image of a witness

The source of the local tests is allowed to shrink. Even two assignments on the same source need not have comparable target data if the wrong information is used to decide membership. We specify the permitted restrictions and prove the image statement used to take differences. We adapt the movement and derived quotients of [HJ](../references.md#references::ref::HJ).

---

<a id="12_paths/3_scope::def::stages"></a>`def::stages` << [12_paths/2_schedule::def::birth](2_schedule.md#12_paths/2_schedule::def::birth), [12_paths/2_schedule::def::lists](2_schedule.md#12_paths/2_schedule::def::lists), [12_paths/2_schedule::def::motion](2_schedule.md#12_paths/2_schedule::def::motion)

**Definition (Stages on a path).**
Select the root first. At the root process all initial outputs together. In each selected block $\beta$ use successive grades of $Z_\beta$ in increasing order. Include empty grades if convenient. At a grade use one simultaneous movement stage over all components, one simultaneous stage per quotient index over the remaining members, then one simultaneous free stage.

1. **Movement.** At a component $v$ process each $O_y$ of [motion](2_schedule.md#12_paths/2_schedule::def::motion) as one position, prescribing the induced bijection to its destination orbit. Include singleton orbits even when the reading is already determined. Use every member of the orbit at this stage.
2. **Map quotients.** At each individual remaining key process $c$ successive abelian quotients, for a common integer $c\ge 1$. Use the group $W_y$ of [motion](2_schedule.md#12_paths/2_schedule::def::motion) at the occurrence $y$ and put

   $$
          W_y^{[0]}=W_y,\qquad
          W_y^{[i+1]}=[W_y^{[i]},W_y^{[i]}].
   $$

   Prescribe the whole map successively modulo $W_y^{[i+1]}$, starting at $i=0$, by the right action at its source. This means composition on the right with a loop in the indicated derived subgroup.
3. **Free choice.** Now prescribe the entire remaining map at each member. The number $c$ will be chosen so these last choices can be made independently on witnessing stars.

For example, if $W_y$ is abelian, the first quotient already determines the whole remaining map. Additional quotients at that site then have zero coefficient group. The site stays on the list until this grade is finished. In particular no new choice of the positions to be acted on is made when passing a zero quotient.

After all grades take an end stage for the block. The continuation selects one child, with the preceding values prescribed on that child's path. The implication to be proved will use all children separately. A *prefix* consists of the prescriptions made at completed stages, restricted to the variables still present. These are prescriptions on readings of complete maps. Their consistency on any specified test is required of the witness. When a movement has been prescribed and only part of the orbit survives, require the prescribed action as read at each remaining member. No reading is required on an empty orbit.

---

<a id="12_paths/3_scope::lem::order"></a>`lem::order` << [def::stages](#12_paths/3_scope::def::stages)

**Lemma (Which destinations are known).**
The prerequisites of an orbit at a movement stage are common to its members, using the same birth occurrences. Its destination orbit is fixed by the prefix. The prescribed movement fixes the individual destinations on every retained member. At a quotient or free stage the maps at a given member, with all prerequisites and movement prescribed, differ on the right by elements of $W_y$.

These assertions compare witnesses passing the indicated tests. For single-site comparisons the two witnesses can be on different sources retaining that site with the same preceding prescription.

**Proof.**

The prerequisite list is common by [orbits](2_schedule.md#12_paths/2_schedule::lem::orbits). Each map on it is prescribed in full when the movement stage is reached by [separation](2_schedule.md#12_paths/2_schedule::lem::separation). For any retained member take a representative of its singleton test with augmentation. The target block is determined by the designated entering maps and fixed labels.

Two such representatives for this member with the same preceding prescription have right difference fixing its block and all prerequisite maps. This difference lies in $T_y$. By [orbits](2_schedule.md#12_paths/2_schedule::lem::orbits) the target orbit is the same, and the induced bijections differ on the right by a translation in $V(O_y)$. Any one whole map at this member determines the bijection once the block target is given. A pair test on two retained members therefore forces their induced bijections to agree. This applies also when only part of a previously prescribed orbit is retained.

For comparisons between witnesses using different members of the orbit, use the common list at those members. Their representatives again have right difference in $T_y$, since the block and all prerequisite maps have the same prescribed images. This gives the asserted independence of the target orbit. For a fixed individual member after movement, the destination is known. Use [loop_difference](../8_chart/13_tuples.md#8_chart/13_tuples::lem::loop_difference) with $J_y$, since the incoming pointer if present and every defining occurrence for $J_y$ are prerequisites. This gives the relative class in $W_y$. $\blacksquare$

---

<a id="12_paths/3_scope::def::source"></a>`def::source` << [def::stages](#12_paths/3_scope::def::stages), [12_paths/2_schedule::def::lists](2_schedule.md#12_paths/2_schedule::def::lists)

**Definition (Histories of source restrictions).**
Start with the uncut system. Keep the selected path ending at the current block $\beta$ and, below it, the branches not removed. Retain the earlier variables on that path. A selection of a child deletes the other branches but retains the variables on the path to its parent. Every set so obtained has the original tests of [lists](2_schedule.md#12_paths/2_schedule::def::lists) on precisely its surviving operands. No key is born again after deletion.

A cut can apply a Boolean filter at the positions of an initial, movement, map or free stage already reached. At the end there is no additional position. A filter may depend on the position name in the uncut system, including its occurrence. It may be defined just on the set present when used. For an initial output it tests $i$.
For movement it tests the orbit as a whole. For an individual map it tests the member, after its movement has been determined. A movement test applied again after a later deletion tests the orbit name on all its remaining members. In particular it does not restore a deleted member.

Within the previous source an initial position stays exactly when it passes the applied tests there. A key stays exactly when it passes the tests at its own applicable positions and all its prerequisites remain, with its birth block present. A child stays precisely when its parent and the designated address key there remain. For a future key use only the tests reached on any of these requirements.
Retain every future label above a retained address. All filters are intersected with the previous source. After selection a cut is admissible only if the selected path with all its entering requirements survives the rules above. A cut used to select a child must itself contain that child. Selecting the child separately removes the other branches. Restrictions at the same stage may be repeated before any new prescription is made.

A star will mean one more such cut by a frame, applied to this fixed inherited source. We will require the projected visibility conditions of **all** earlier stages again at a star. The requirement also applies to an earlier position that occurs in no currently active test. The filters used now need not be the same functions as those of an older cut.

---

<a id="12_paths/3_scope::lem::closure"></a>`lem::closure` << [def::source](#12_paths/3_scope::def::source)

**Lemma (Well-defined history).**
Whether a block or variable survives is determined without any of its assigned values. The retained set satisfies the closure requirements for witnesses. A movement position reached but not yet prescribed is either wholly present or absent.

**Proof.**

For each cut first decide the initial positions independently. Visit the blocks from the root down and visit their keys by grade. All address requirements are on a shorter path. All other prerequisite tests are determined by [separation](2_schedule.md#12_paths/2_schedule::lem::separation). If some prerequisite has been removed, stop at that failure. This never uses a filter where it was undefined.
The decisions imply the closure requirements. By [order](#12_paths/3_scope::lem::order) every prerequisite before a movement is common to the orbit. No individual member test has occurred and every current orbit test applies to it as a whole. The retained set at this movement is therefore saturated there. $\blacksquare$

---

<a id="12_paths/3_scope::def::names"></a>`def::names` << [def::source](#12_paths/3_scope::def::source)

**Definition (Names tested on one entry).**
Temporarily disregard the results of all filters. Work on the uncut system consisting of the selected path through $\beta$ and the full subtree below it, with the selected path marked. Use the same history of stages and cut types, disregarding the particular filter functions. Call this the comparison domain.

An entry is a block, a key occurrence or an initial position. Form its singleton test, or the empty list for a block, at its own block. If that block is at or above $\beta$, use $\beta$ as endpoint instead. Also use $\beta$ for an initial position. The following data of the augmentation form its signature.

* Keep the kind of entry, the selected path, and the sets of uncut position names in the augmentation at which a filter has been used or could be used at the reached stages. Record each set with its stage. Use the orbit at a movement stage. Use the member only at an individual map or free stage. For initial positions use their own names. When several operands use one name it suffices to list it once.
* Record only names at stages along the selected path. In particular do not test a future branch by its unprescribed address image, and do not use the individual name of an unresolved moving member as a filter. A name includes its birth occurrence when applicable. The history indicates which stages of a grade have been reached. At a repetition it also indicates which name type was used.
* Use the analogous signature on any uncut comparison domain with another selected path of the same length transported by a passing tuple. Use the transported path and the same stage types there. All grade ranges are the common padded ones.

For example an address key used along a future path contributes its tested prerequisites even before any member at its own grade can be tested. It contributes a movement name if this is the stage currently reached for it.

---

<a id="12_paths/3_scope::lem::footprint"></a>`lem::footprint` << [def::names](#12_paths/3_scope::def::names)

**Lemma (Retained classes).**
The inherited source or any star of it is a union of entire signature classes in the comparison domain. A true passing tuple takes such an uncut class bijectively to the corresponding uncut class on the image comparison domain. For any two witnesses on the same retained source with the same prefix, the target signature of an entry is the same, depending only on its source signature and the prefix.

**Proof.**

1. **Dependence of the cut.** In each augmentation the needed keys and all earlier entering keys are accompanied by their complete prerequisite and path requirements. In particular if the entry is strictly above $\beta$ the additional addresses on the selected path all have to survive anyway. They were retained at every earlier cut, since no removed block is ever restored. An entry in the comparison domain is in the surviving source exactly when every applicable test on its required names passed, in order.
   This follows by the decision procedure of [closure](#12_paths/3_scope::lem::closure). For the extra names on the selected path it follows from the preceding observation. Thus membership is constant on the class. If functions were defined only on previously surviving names, first compare the two entries up to the first failure. Before that failure all the relevant names are present.
2. **True transport.** A passing tuple and its inverse transport paths, births, grade types, prerequisites and address keys. They transport the orbit partition and all its members by [orbits](2_schedule.md#12_paths/2_schedule::lem::orbits). Therefore they transport equality of signatures in both directions. This statement ignores all filter values.
3. **Prefix.** Initial position names are fixed, even before their outputs are prescribed. Every block on the selected path has a determined destination by the prescribed entering keys and the labels. For every reached movement the image of the orbit name is determined by [order](#12_paths/3_scope::lem::order). For each reached individual map position its destination name is already determined by the same lemma. In particular this does not require that the map itself be prescribed.
   These rules use only the name in question with its prescribed prerequisites, available on every retained occurrence carrying that name. At an unresolved movement the prerequisites are independent of the member carrying the orbit name. The image of the entry's augmentation is the augmentation of its image by [injection](2_schedule.md#12_paths/2_schedule::lem::injection), using the singleton or empty test at the chosen endpoint. Hence these rules determine exactly its image signature. $\blacksquare$

---

<a id="12_paths/3_scope::lem::image"></a>`lem::image` << [def::names](#12_paths/3_scope::def::names)

**Lemma (Equal images).**
Two witnesses on the same source with the same prefix map it bijectively onto the same subsystem of the original domain. This holds at every cut including a repetition of the current stage. Within the image, block paths, prerequisites and their incidences pull back under either witness.

**Proof.**

The selected path is the same in both images by [footprint](#12_paths/3_scope::lem::footprint). Fix a nonempty retained signature class. A representative for the indicated singleton or empty test of any one member is a true tuple and hence gives a bijection from this full class to the target class by that lemma. Its target class is the one determined by the prefix, since the entire augmentation is read. By the same lemma each witness maps every member into that class.
It is injective by [injection](2_schedule.md#12_paths/2_schedule::lem::injection). The classes have the same finite cardinality, so its image is the whole class. Taking their union proves the assertion about the subsystem. Inverses respect paths by that injection lemma. On a key or an endpoint, pull back the relevant incidences using the true representative of the single-entry or empty test, which acts bijectively on the entire augmentation. Uniqueness of pullbacks follows from injectivity. $\blacksquare$
