---
namespace: 6_literal/9_physical
imports:
  - ../3_interfaces/1_model.md
  - ../3_interfaces/2_records.md
  - ../3_interfaces/3_paths.md
  - ../3_interfaces/4_products.md
  - ../3_interfaces/5_hall.md
  - 1_prefix.md
  - 2_affine.md
  - 3_packets.md
  - 4_frames.md
  - 5_proper.md
  - 6_links.md
  - 7_state.md
  - 8_field.md
---

# Placing the physical comparisons on a tree

A field test can be applied while older comparisons still use several copies of the same system. We describe these copies before the Hall quotient in the construction of [HJ](../references.md#references::ref::HJ). We call this presentation *physical* because it uses the original positions, maps and witnesses. The tree describes the data still required at one entrance. A returned computation contributes its equations and required witnesses, even if its search involved many more comparisons.

Two features control the use of the tree. Agreement between branches is imposed at their common exterior, so a test needs data on just one path. A completed selector can be a long word, but its slots have a bare action already defined before choosing the word. This makes it possible to bound the orbit of the next address while conditioning only on the preceding bare path.

---

<a id="6_literal/9_physical::def::placement"></a>`def::placement` << [6_literal/8_field::def::entrance](8_field.md#6_literal/8_field::def::entrance), [6_literal/7_state::def::history](7_state.md#6_literal/7_state::def::history), [3_interfaces/4_products::def::child](../3_interfaces/4_products.md#3_interfaces/4_products::def::child), [3_interfaces/4_products::def::exterior](../3_interfaces/4_products.md#3_interfaces/4_products::def::exterior), [3_interfaces/2_records::def::packet](../3_interfaces/2_records.md#3_interfaces/2_records::def::packet)

**Definition (Blocks of a literal comparison).**
Use one of the presentations of [representation](8_field.md#6_literal/8_field::prop::representation) before merging the new equations. Write $\widehat\Gamma$ for its actual homogeneous acting group, using the envelope for the literal tests. The same construction applies separately to the true group. An earlier condition means the condition in its own comparison when imposed. An earlier ordered point test omitted on the designated reference is **not** a physical predicate here.

A **block** records the data at one entered reference or one part of a product at which a new attachment is needed. It has a path of actual bare addresses $t$, consisting of its entry data and all preceding entry data with the incidence between them. The root has a dummy address. An incoming step may use a dummy address if no additional position is needed.

A fresh point at this block includes $t$ and its own bare data. It has projections to these earlier bare entries. For each child a designated fresh point at the parent gives the next address. Block types and complete ordered selectors are kept separately. The actual admissible address and selector combinations are retained.

A **reading** gives the destination at a specified position and the required value there, as in [reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading). At a stationary alphabet this value may be its whole map. At an affine alphabet it can include a prescribed linear transport and a real designated child. A reading of a whole path can use successive observations at its ancestors.

A **principal record** is a bare position for such a reading, together with the designated observation to be read there. A predicate on a bounded list of principal records uses the complete readings on that list. One equality of two whole values is one such predicate even when the alphabets are large.

Give each block its own displayed variables. A use of an earlier variable on the same path denotes that very variable. If a value is read afresh in a child, include equality with the displayed value wherever they must agree. Pass agreement between different children through the parent variables. For example, to make maps $z_j,z_k$ in two children agree on an alphabet, display $z$ at their parent and use the two tests $z_j=z$ and $z_k=z$ on the respective paths. If a joint constraint requires more information, expose that information at the parent or keep the children tied in one comparison as in [exterior](../3_interfaces/4_products.md#3_interfaces/4_products::def::exterior).

A completed earlier marked test has a pre-zero system as in [prezero](../3_interfaces/4_products.md#3_interfaces/4_products::def::prezero). Its word $F$ is a selector on that system. When a separate copy is needed for the zero condition, its attachment retains the original bare data and the word.

A **component** specifies which group element supplies the readings. The root has one such element. If the earlier test has the present characteristic, entering its copy may start a new component. Its element can differ by left multiplication by an element of the private kernel at the destination. In a different characteristic the test with the origins of [origins](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::origins) under its hypotheses uses this same component. An augmented child keeps its original literal equations and also stays on the same component.

---

<a id="6_literal/9_physical::lem::suffixes"></a>`lem::suffixes` << [def::placement](#6_literal/9_physical::def::placement), [6_literal/1_prefix::def::prefix](1_prefix.md#6_literal/1_prefix::def::prefix), [6_literal/8_field::def::marked](8_field.md#6_literal/8_field::def::marked), [6_literal/8_field::def::augmented](8_field.md#6_literal/8_field::def::augmented)

**Lemma (A single open prefix at a product).**
A completed prefix of a marked comparison at shared height $r$ can be represented, over its complete exterior $e$, by all the predicates on $e$, any original required pre-zero existence, and

$$
     \text{for each eligible full word }F\text{ a witness }
     b_F\in P_F(e)\text{ with }d_F(b_F)=0 .
$$

Here $P_F(e)$ is the original pre-zero fiber with the indicated word move. For a prefix open only through $a<r$ the same formula applies to each completed immediate child with its own exterior $e_j$. There are analogous direct presentations of completed augmented families and ordinary prefix products. In a packet with a separate $v_i$, two successive products can be needed.

**Proof.**

At a leaf retain the exact returned condition on its entering system, including every earlier test and a single lift for its selected slots. At an internal completed prefix every common map in the exterior has been imposed. Fix that exterior. Each child has its indicated destination and its own full fiber. The product formula of [independence](../3_interfaces/4_products.md#3_interfaces/4_products::lem::independence) applies.

Substituting the formula for each child gives precisely the asserted conjunction, as in [suffix](../3_interfaces/4_products.md#3_interfaces/4_products::lem::suffix). Each word ending at the prefix also keeps its test. A node without an eligible word retains any actual pre-zero existence required there. In a marked comparison the higher coordinate of a word is determined by $e$ by [pins](8_field.md#6_literal/8_field::lem::pins). It does not cut out independent choices of interior coordinates in $P_F(e)$.

In this substitution an internal reference that was only another copy of the same entering system over $e$ contributes the same pre-zero existence. It is enough to require it once over that whole $e$. A restriction computed only to implement the common movement is not an extra predicate after that movement has been imposed.

In fact the lifts over $e$ just described satisfy the higher prescriptions and all the next-map equations. Conversely a successful prefix restricts to exactly these lifts. Any genuinely different reference data or additional common variables stay in the exterior or in their own stated systems.

At an open prefix keep the reference, every separate value $e_j$ of a completed child and all equalities already imposed. In particular the next readings, still different between the sibling and the reference, are part of these variables. Substitute the completed formulas only below those exteriors. For example, suppose that appending one letter $j$ already finishes a word. The child for $j$ has a selected zero witness over its own $e_j$.
The next-map comparison at height $a<r$ reads the child's next map from $e_j$, since $a+1\le r$. It does not ask for a fresh reading of a private zero witness. Earlier ordered observations are on the designated reference. This remains true when narrowing the pair of next maps. An open comparison therefore has one immediate sibling level, with complete descendant indices below it. There is no need to reproduce the sequence of all the intermediate prefix tables as a chain of new references.

For an augmented comparison use the same argument on the full bare anchor addresses. Each whole surviving child is the original literal comparison with the test on its original $J_x^+$. No averaging or pre-zero replacement of the augmented test is made. An ordinary index is a bounded list of genuine positions and qualifiers, and its completed comparisons can likewise be kept directly at their full indices.

For [coprime](3_packets.md#6_literal/3_packets::prop::coprime) the product over incidences at $i$ has common $(\sigma,v_i)$, whereas the product over all $i$ has common $\sigma$ with each $v_i$ still present at its own attachment. Apply the rule separately at those two products. Collapsing the first exterior to $\sigma$ would lose the common local map. $\blacksquare$

---

<a id="6_literal/9_physical::lem::words"></a>`lem::words` << [def::placement](#6_literal/9_physical::def::placement), [6_literal/8_field::def::marked](8_field.md#6_literal/8_field::def::marked), [3_interfaces/4_products::def::prezero](../3_interfaces/4_products.md#3_interfaces/4_products::def::prezero)

**Lemma (Earlier types and their private kernels).**
For every earlier completed marked comparison still used one can keep the following data.

1. The same original branch and its compact coordinate action on the marked alphabet, transported on all copies. At compact identity the selector values are fixed. At any given attachment the pre-zero system and its bare action exist before specifying the eligible full words there.
2. A transport-closed collection of independent pre-zero attachments of one type, with any coupled slots kept in one joint system. Its private group $K_i$ is the kernel fixing the entire exterior and every outside observation. It is normal in the full acting group preserving the collection. Its actions on the independent attachments at outside identity form the full product of their actual pre-zero kernels.
3. A selected displacement on this collection uses the actual eligible slots with all their earlier incidences. Its permitted translations are the **joint** image of $K_i$ there. Every member of $K_i$ fixes the bare addresses and the displayed maps outside the collection, including all earlier data through which that collection was entered.

**Proof.**

1. **Keeping the original chart.**
   At birth the word is defined in a fixed branch of [marked](8_field.md#6_literal/8_field::def::marked). Choose the actual transported coordinates there once. The action on the letters is through the original compact coordinate in that branch. A copy in a prefix calculation is a copy of this same system.

   Until the enclosing comparison returns, its current smaller groups and its maps between copied occurrences are still maps of that comparison. Products first identify the higher coordinate, hence the compact value, before imposing any longer motion. At a true restriction or at a literal entrance the already specified chart conditions on these references remain in force.

   It follows inductively that one can keep the names of all old marked letters in the initial coordinates of their own branch. In particular, transferring an attachment at compact identity does not require a new inner identification of the marked alphabet.

   A temporary outer split is undone only after returning the complete original zero equations, when its internal marked product is discarded. It cannot put two differently chosen active branches of that split into the same later bare system. These facts also follow on taking the earlier joint preimages of [representation](8_field.md#6_literal/8_field::prop::representation).

   By [suffixes](#6_literal/9_physical::lem::suffixes) the complete word at this attachment selects its slots in the unaltered pre-zero system. A word condition before zero only specifies its destination through the top. An earlier proper prefix still prescribed in the present comparison remains prescribed. At the currently exposed next letter the immediate sibling is a real bare label in the surrounding product.

   All the completed suffixes below it use the same underlying pre-zero data at this indicated sibling. Thus one can take the entire unselected pre-zero domain at every attachment, prior to using a full selector. This also applies to a chain of old choices since the same construction is made before each old zero test.

2. **Whole collections.**
   Keep one pre-zero lift at each actual attachment of the same earlier comparison by [private](../3_interfaces/4_products.md#3_interfaces/4_products::lem::private). This is a lift in the comparison used just before the old zeros. For a marked choice that comparison used its literal reference. Use all its previous conditions. Take all transported copies of a given type together. Here a type includes the pre-zero system with its earlier predicates and prescribed exterior, up to the specified transports.

   At a fixed kind of attachment the distinct copies have disjoint private interiors. Group together as one system any operands which had a common lift requirement when first tested. An exterior dependency on another component is kept in the exterior of both before taking this group.

   Over identity of every outside coordinate the independent choices are now precisely the individual pre-zero kernels by [independence](../3_interfaces/4_products.md#3_interfaces/4_products::lem::independence). Each earlier projected equation survives all these choices since a private change translates the selected displacements by an element of the very denominator used there.

   More precisely, if $a$ ranges over the independent attachments of type $i$ and $P_a(1)$ is the kernel of the full pre-zero comparison at $a$ over its exterior, restriction gives

   $$
                   K_i \ \simeq\ \prod_{a}P_a(1).
   $$

   Injectivity uses identity on every outside observation. Surjectivity uses the full fibers over that identity. One can take the union of the transported attachments at a fixed occurrence of the construction in its chronological history. Conjugation transports the outside coordinates and pre-zero conditions, so preserves this kernel. The assertion would not follow by picking one arbitrary moving attachment.

   This formula is in the joint representation with its private choices still present. A further restriction by a condition on the outside data takes a full preimage, hence retains $K_i$. In a later measurement we first use this representation and only then intersect $K_i$ with the group under consideration. We do not infer that an arbitrary subgroup retains the full private image.

3. **Selection.**
   Let $t$ range over the actual bare addresses of these attachments and let $f$ be the preceding sequence of selector values. Keep the actual relation of eligibility $(t,f,F)$, including any restrictions inherited from the earlier prefixes. The action on this relation is the bare transport of $t$ and the old compact action on the labels. There is no step replacing it by a Cartesian product. For one indicated choice, form the direct sum of the actual selected slot groups over the eligible attachments and restrict the original joint slot action to them.

   An element of $K_i$ fixes the exteriors, so its action on these slots is a translation, one whole vector on each joint system. Conversely the available changes are the full image on these slots, by the product from part 2. This remains true when only some of the independent attachments have eligible occurrences. The identity on outside observations includes the earlier attachment names, their ancestors and every earlier shared reading. Thus changing by a private element at this step preserves them all. $\blacksquare$

---

<a id="6_literal/9_physical::lem::old_affine"></a>`lem::old_affine` << [3_interfaces/1_model::def::entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry), [3_interfaces/1_model::def::roles](../3_interfaces/1_model.md#3_interfaces/1_model::def::roles), [6_literal/8_field::def::entrance](8_field.md#6_literal/8_field::def::entrance)

**Lemma (Old affine linear readings at a new prime).**
At an original affine parent in characteristic $r$, use its primitive chart $V\rtimes C_1$ and kernel $V\rtimes M_0$ from [primitive](../3_interfaces/3_paths.md#3_interfaces/3_paths::lem::primitive). The following hold at its actual stabilizer with the indicated preceding data.

1. At a later field of characteristic $p\ne r$ its linear image has the valuation bound of [vertical](7_state.md#6_literal/7_state::lem::vertical).
2. If $r=p$, the action by conjugation on $M_0$ has log order $O_a(x^2)$ in the literal calculation. An element of $p$-power order fixing the original whole entrance top and acting trivially by this conjugation has trivial linear image. A real occupied child then determines its affine shift.

These assertions apply in particular to an earlier linear map retained when its characteristic was different from the then current coefficient prime.

**Proof.**

1. **Different characteristics.**
   The original direction has $d\log r=O_a(k)$ by [commutant](../3_interfaces/3_paths.md#3_interfaces/3_paths::lem::commutant). Apply the valuation calculation on the actual subgroup of $\operatorname{GL}_d(r)$.

2. **Coinciding characteristics.**
   The linear stabilizer normalizes $M_0$. By [commutant](../3_interfaces/3_paths.md#3_interfaces/3_paths::lem::commutant), $\log|M_0|=O_a(\alpha^{-2})=O_a(x)$. The generating-set bound gives

   $$
             \log|\operatorname{Aut}(M_0)|\le(\log|M_0|)^2=O_a(x^2).
   $$

   The small action is the homomorphism on the actual stabilizer of the original parent sending its linear part $L$ to $(u\mapsto LuL^{-1})$ on $M_0$. An element fixing the original full top belongs to the original normal kernel there, so its linear part lies in $M_0$. In the kernel of the conjugation action it lies in $Z(M_0)$. The characteristic $p$-subgroup $O_p(Z(M_0))$ is normal in $C_1$. It is trivial since $C_1$ is irreducible on its faithful characteristic-$p$ module. Indeed the fixed space of a normal $p$-subgroup is nonzero and $C_1$-invariant. Thus a $p$-element of that center is identity.

   The actual shift is $v'-L v$ at one occupied child $v\mapsto v'$. In the displayed interpretation the tag equation of [paths](../3_interfaces/3_paths.md#3_interfaces/3_paths::lem::paths) gives the corresponding old linear part as well. This reasoning first uses the small conjugation action and then the $p$-power order and original top identity of the specified element. It gives no exclusion by order for the full same-characteristic linear image. $\blacksquare$

---

<a id="6_literal/9_physical::lem::public"></a>`lem::public` << [def::placement](#6_literal/9_physical::def::placement), [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint), [3_interfaces/4_products::def::child](../3_interfaces/4_products.md#3_interfaces/4_products::def::child), [3_interfaces/4_products::def::exterior](../3_interfaces/4_products.md#3_interfaces/4_products::def::exterior), [3_interfaces/4_products::def::prezero](../3_interfaces/4_products.md#3_interfaces/4_products::def::prezero)

**Lemma (Public readings and their reappearances).**
At every product one can display each required exterior reading at its parent, including its true destination, with the following properties.

1. All readings used together outside a complete child are displayed jointly. Every test is local to a block and its path. For two incomparable subtrees, any equality between their readings is imposed via displayed readings at their common ancestor.
2. All connections between an exterior variable and its possibly many readers are conditions on a bounded number of principal records at a time. They preserve the whole exterior image on all the indicated uses together, before any new projected restriction.
3. A marked step may allow a new value of the acting element differing by a left factor in the transported private kernel. This new value agrees with the old one on **all** earlier displayed uses to which the step is attached. The same holds under further such steps.

**Proof.**

1. **Scope of the exterior.**
   Start at a product in [child](../3_interfaces/4_products.md#3_interfaces/4_products::def::child). Write $z$ for its common variables and all coordinates read by the exterior predicates, and $\mu_j(z)$ for the data prescribed in child $j$. In particular $\mu_j$ includes the actual move of $j$. If two children have so far attained the same action through only part of a path, $z$ has one entry for the attained part and a separate next entry for each child whose next action is used. A restriction using both next actions is on $z$. Every restriction internal to one child is on its own full comparison.

   If a condition on a pair of private operands was part of the definition of the comparison, keep the system carrying that pair as one child until its entire required exterior has been exposed. A projection after their simultaneous use returns its required image. A later requirement on this joint image is on the projected values.

   It cannot name a private representative of the projection. This follows from the construction of the actual domains in [boundary](7_state.md#6_literal/7_state::prop::boundary), where a completed witness is used only through its stipulated exterior or the original comparison with the witness requirement. In particular no choice in the unexposed origins of [representation](8_field.md#6_literal/8_field::prop::representation) supplies a new public reading.

2. **Connections.**
   Retain each value of $z$ at its indicated actual position in the product. Where read internally, connect it by equality to the reading in that child, retaining the occurrence move, type, whole map and qualifiers. For a composite map use the individual connected values and their prescribed projections. For a large array of maps indexed by parents there is one connection per parent.

   All of them use the **same** designated child and its common attachment variable. If several occurrences read one value on a path, compare each with its displayed value. To compare copies in different children, compare each with the parent value. Two distinct displayed variables stay distinct until their actual equality is imposed.

   If a reader itself belongs to an earlier product, retain the corresponding value on its designated reference and use this rule recursively. A variable at an earlier block is then read through the same path prefix, or checked by an equality to this original reading. A coincidence of the underlying points of two occurrences does not impose equality on their private maps. In particular the pair of readings in an equality includes their component designations even when their underlying alphabets coincide.

   At fixed $z$ all these connections specify precisely the entire restriction $\partial_j$ of each child to $\mu_j(z)$. The remaining set of choices is the product of the fibers of these restrictions by [independence](../3_interfaces/4_products.md#3_interfaces/4_products::lem::independence).

   This proves preservation of the joint image and gives the induction for another product, projection or exterior condition. Each connection uses a bounded list, as in [recognition](../3_interfaces/2_records.md#3_interfaces/2_records::lem::recognition). A new connection to a previous one reads its displayed endpoint. It does not substitute the system of equations defining the earlier endpoint.

3. **Prescribed agreements.**
   For an earlier marked product use [words](#6_literal/9_physical::lem::words) with the whole kernel at the attachment. A left change by that kernel fixes the destinations and values of all the earlier observations outside its interior. It fixes the common data over which the zero witness is being taken. Its definition includes every coupling to earlier exterior data from parts 1 and 2. Take the target kernel when the attachment moves. By induction down the path each later such change preserves every previously required exterior agreement. $\blacksquare$

---

<a id="6_literal/9_physical::lem::scopes"></a>`lem::scopes` << [def::placement](#6_literal/9_physical::def::placement), [6_literal/7_state::def::history](7_state.md#6_literal/7_state::def::history), [6_literal/1_prefix::def::prefix](1_prefix.md#6_literal/1_prefix::def::prefix)

**Lemma (The operands in the physical construction).**
One can apply [public](#6_literal/9_physical::lem::public) with a constant bound on the number of principal records used together in a test, independent of the height, the length of a marked word and the number of prescribed pins. The qualifications needed to read a higher map are described separately below. Each principal record uses a bounded number of original descriptors besides its preceding bare attachment. At a stipulated preceding position it may use the actual value there without adding a move of the position.

**Proof.**

We check the operations on the real comparison. A record of a whole map at an alphabet still has to be connected to each of its uses, even if only one such use determines a derived scalar.

1. **Entry and decorations.**
   Use [input_addresses](../3_interfaces/2_records.md#3_interfaces/2_records::lem::input_addresses) on the original defining tests. An already addressed long tuple has its separate ordered incidences at its actual vertex. Keep all original queries and sorts. In [paths](../3_interfaces/3_paths.md#3_interfaces/3_paths::lem::paths) each synchronized interpretation, its tag equation, and each equality on the old letters use the actual parents and children of the indicated charts.

   A stationary map is read at its parent. An affine map uses the specified linear part there and one occupied child with its actual image. The children and ancestors identified by an endpoint are positions on that path. Use the same parent value on every incident equation. The coherence of a path observation is tested one step at a time against the indicated actual maps.

   Retain the original positions also for every later return to these same domains. In particular a previous color restriction on a different orbit does not insert the computation tree for that orbit.

2. **Prefix comparisons.**
   Before a next-map comparison the common higher motion is already attained by [prefix](1_prefix.md#6_literal/1_prefix::lem::prefix). Use one displayed value for it. At shared height $a$ attained so far, each next equality uses one old parent $i$ on the original forest and the corresponding parent at sibling $j$. Read the next stationary maps in full.

   For an affine step read both shifts on the common linear chart, adding the indicated direction covector when testing that scalar. The sibling variables are displayed over $(i,j)$, one for each immediate sibling, separately until the equality is achieved. The action on $j$ is already supplied by the common higher data. The child retaining all the predicates for $j$ is attached to that very label.

   At a prescribed path prefix use the endpoint and its ancestors. The action on siblings uses the whole stationary map at the specified parent or the affine chart and a chosen actual child. On completion the temporary choice used only for that comparison is released. For a word prefix the preceding letters are already prescribed and the next letter gives $j$. A completed suffix uses [suffixes](#6_literal/9_physical::lem::suffixes). Neither its successive table variables nor a list of moves of all the preceding letters is appended to $(i,j)$.

3. **Literal restrictions and ordered predecessors.**
   A narrowing in [narrow](1_prefix.md#6_literal/1_prefix::lem::narrow) uses its designated reading or its simultaneous pair, including the higher action. Where needed include the qualifying path, frame, coefficient and local maps at the specified positions. A variable used in two projections has one reading. An earlier narrowing stays on that same list after another product. Earlier literal restrictions retain their original predicates.

   On the designated reference use the actual ordered observations of [boundary](7_state.md#6_literal/7_state::prop::boundary). A predecessor recording a large vector is carried on its original family of slots with the corresponding maps. In the envelope its affine point test is omitted.

   Its actual single and paired narrowings, and the attained legal tables, still apply at their displayed readings. The separate ordered calculation uses their **joint** observation on that same original family. It introduces no test that recognizes a point of a quotient vector space by independent membership on its coordinates.

4. **Local maps and abelian factors.**
   A fixed-role table tests the actual higher value, the ordered role and its maps. The central series tests of [blind](1_prefix.md#6_literal/1_prefix::lem::blind) use successive functions on those same readings. The simultaneous incidence comparison of [pairs](1_prefix.md#6_literal/1_prefix::cor::pairs) uses the two stipulated ends and their real maps. This includes the designated paths to their roles. By [fiber](2_affine.md#6_literal/2_affine::lem::fiber) a fixed evaluation is determined by the occurrence alignment, the top, the decorated path and the local linear reading. A previous point on the reference has the treatment in part 3.

   In [coprime](3_packets.md#6_literal/3_packets::prop::coprime) first display one map $v_i$ at $i$ for all its incident comparisons. The projection for an isotype has one witness for its whole selected family over the prescribed shared movement and $v_i$. It is retained as that comparison, with each constituent reading on the original roles. When imposing the agreement of the list of linear actions, read the two actual whole maps at $i$ and the prescribed higher data.

   The list is computed from them under the displayed transport. Its equality is on this one pair of values, regardless of the number of its entries. The two exterior levels are the ones in [suffixes](#6_literal/9_physical::lem::suffixes). In the active test [anchor](3_packets.md#6_literal/3_packets::lem::anchor) retain the actual $u_i,v_i$ with the condition on their relative map. Its comparison with another incidence uses the indicated genuine pair. Upon return the attained table again uses the original displayed projection. This also describes the action on the isotype names by [coefficients](7_state.md#6_literal/7_state::lem::coefficients).

5. **Simple factors and links.**
   The frame tests of [frames](4_frames.md#6_literal/4_frames::lem::frames) use the indicated endpoint and the action on its frames. Each additional marked endpoint uses its specified whole value. The prescribed extensions of [anchor](5_proper.md#6_literal/5_proper::lem::anchor) have this same form. A link in [link](6_links.md#6_literal/6_links::def::link) reads its two actual ends. A weak incidence of [weak](6_links.md#6_literal/6_links::def::weak) reads the required packet, frames and the actual incidence.

   On comparing two arrivals in [arrival](6_links.md#6_literal/6_links::lem::arrival), use the common target of the required maps, or the designated pair of readings giving those maps. The final imposed relations on a component are on the original roles as in [full](6_links.md#6_literal/6_links::prop::full). The walk computing their consequences is not another family of moving labels. No table uses the independently chosen private origins of two completed searches.

6. **Completed choices.**
   At a marked pre-zero system the whole word designates the selected slots of that comparison. It does not change the bare records defining those slots. If a separate reading inside a selected copy is needed, enter the copy before making this reading. The original roles are retained there with the old slot incidence.

   The selected equations are checked slot by slot on these roles in a single comparison, including all the couplings in its original predicates. A completed augmented choice uses the actual anchor and its whole original test, with its original stationary readings and any extra linear readings. See [pins](8_field.md#6_literal/8_field::lem::pins). One does not recompute eligibility under the smaller group.

Each of these steps uses a fixed list of roles, or separate applications of a fixed test on an entire family. Along a sequence of shorter queries the next active list is taken anew on the original forest, as in [retained](7_state.md#6_literal/7_state::lem::retained). Existing restrictions are kept where born. Each additional connection of [public](#6_literal/9_physical::lem::public) uses the displayed value itself. These observations give an absolute bound for all product, recognition and consistency tests. $\blacksquare$

---

<a id="6_literal/9_physical::lem::higher"></a>`lem::higher` << [def::placement](#6_literal/9_physical::def::placement), [3_interfaces/1_model::def::system](../3_interfaces/1_model.md#3_interfaces/1_model::def::system), [3_interfaces/1_model::def::reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading), [6_literal/8_field::def::entrance](8_field.md#6_literal/8_field::def::entrance)

**Lemma (Genuine earlier whole readings).**
At an earlier attachment an attained top map, with its prescribed destination, can be included as a whole reading there. It can be checked against all its actual projections by separate bounded tests. The same holds for a whole decorated reading at a specified endpoint. The following description applies at an actual fixed bare record including the preceding bare attachment, even when the value of an earlier marked selector is omitted.

1. At the stabilizer one may read the original low entrance coordinate, whole stationary actions and their genuine local images on successively fixed positions. These readings are homomorphisms there or on the successive kernels fixing the requisite preceding data.
2. For an affine position the stipulated bare children are actual points. At the original parent one can use the linear readings of [old_affine](#6_literal/9_physical::lem::old_affine), including its small conjugation action. With the original entrance top identity, a $p$-element on which those conjugation actions and the opposite-characteristic linear readings are trivial has trivial linear part on the indicated original affine alphabets. If it fixes the stipulated children, it fixes their affine readings.
3. Consequently an element fixing the common compact coordinate, the original low coordinate, the specified bare data and the successive whole observations just described has trivial higher reading there, under the hypotheses on its order and linear observations in part 2. There is no requirement to read the movement of an entire unprescribed shared forest at one low action.

**Proof.**

1. **The genuine stabilizers.**
   Keep the original compact coordinate and the low entrance coordinate from [entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry). In a product the common top precedes the next path equation. Its new data are taken at the prescribed parent or anchor, by [scopes](#6_literal/9_physical::lem::scopes). Thus one can list them by the order of their prescriptions. An index prescribed throughout the current system has one destination over the indicated attachment. An index now allowed to move is present in that attachment or in the specified additional record there.

   Original ancestors are recovered by projection. The new whole-map observation at a stationary position is a homomorphism when that position is fixed, by the composition law at that occurrence. Additional readings determined by an earlier whole action are available after the latter. An extra stationary frame is read at its genuine endpoint and incidence, and the two ends of a pair have the same preceding qualifications as the two original roles.

   At a prescribed prefix of an ordinary indexed product the path preceding the current letter is already specified. At a released anchor use its actual entry address. At a word prefix only the prescribed letter action through the original compact coordinate is needed for the word itself.

   Even before restricting to a word, all the original prescribed positions in the corresponding pre-zero comparison are available by [words](#6_literal/9_physical::lem::words). A temporary auxiliary pin in solving a selected comparison disappears on its exact return. It therefore cannot become a new independent higher value specified by which full word is used.

   If many stipulated coordinates contribute to an earlier top, take each on its actual domain. They need not be fixed as whole maps to define all their base positions. At fixed preceding data their images are taken in the genuine stationary or entrance actions. A further stipulated choice determined by an earlier low action is handled on its kernel.

   In particular, when a child of an earlier affine position is needed to specify a later place, keep that actual child in the joint bare address, with its ancestors. A pin already specified over its attachment uses its unique destination. This rule requires no restriction to the kernel of the entire earlier linear part in the present characteristic.

   This gives the asserted sequence, including the original stationary maps defining incidence and frame readings, by [vertical](7_state.md#6_literal/7_state::lem::vertical) and [coefficients](7_state.md#6_literal/7_state::lem::coefficients). Different occurrences of the same coordinate in the product retain the same value by [public](#6_literal/9_physical::lem::public).

2. **The affine coordinates.**
   Use the original parent of the interpretation, given by the endpoint and preceding data. At its stabilizer conjugation on the actual original kernel's linear stabilizer is defined through the projected linear part. This remains a homomorphism even when that linear part itself could have a large same-characteristic image. Apply [old_affine](#6_literal/9_physical::lem::old_affine) to the indicated $p$-element.

   At an opposite-characteristic parent use the specified linear reading on the actual linear action there. The remaining shift follows from the occupied child, or from the corresponding transported tagged child under the specified interpretation. If that child must be supplied separately, it is a bare part of the record of the affine reading. The affine step of a pin never requires independent shifts at other unmarked parents.

3. **The composite value.**
   Take the higher coordinates in their prescription order. The original ones agree. At each step a stationary projection has the asserted agreement by part 1. An affine prescription is on its specified earlier parent with the required child, so use part 2.

   Subsequent factor labels, frame actions and linear functions of the earlier readings agree by evaluation on those readings. The identical argument down a specified path recovers its whole decoration. The top map acts faithfully on the union defining the top projection. It is therefore determined by these values.

   When a table uses a single value of this composite projection, connect it to its defining readings one at a time. Require the whole reading itself to have a genuine representative at the specified occurrence. All the connected readings are at the same reference or use the earlier public connections of [public](#6_literal/9_physical::lem::public). For the common action through a shared height, retain each of its many unprescribed path maps separately, at its own position as in [scopes](#6_literal/9_physical::lem::scopes). This avoids treating that action as a stationary observation at a fixed point. $\blacksquare$

---

<a id="6_literal/9_physical::def::birth"></a>`def::birth` << [def::placement](#6_literal/9_physical::def::placement), [6_literal/7_state::def::history](7_state.md#6_literal/7_state::def::history), [6_literal/8_field::def::marked](8_field.md#6_literal/8_field::def::marked)

**Definition (Producer and entry of a word).**
Freeze the original shared height $H$, including any stationary padding. A **producer** $v$ is a field calculation at the entrance where a family of tests is selected. Denote its original shared height by $s(v)$. A word in a product is **nonfixed** when it is still a variable selector there, before its entire move has been prescribed.

Use the original prescription in the entered product. A word used there as a variable selector is counted even if a subgroup chosen in the measurement happens to fix it. When one enters a copy selected by this word, retain the word on the edge into that copy. The root has depth zero. The **entry depth** is the depth of this child, counting also any intervening edges on which the component did not change.

---

<a id="6_literal/9_physical::lem::layers"></a>`lem::layers` << [def::placement](#6_literal/9_physical::def::placement), [6_literal/7_state::def::history](7_state.md#6_literal/7_state::def::history), [def::birth](#6_literal/9_physical::def::birth)

**Lemma (Order of the still required products).**
In the placement at a producer $v$, each physical edge can be assigned the original shared height of the operation introducing that edge. On a path from the root these integers are nondecreasing in $[s(v),H]$ and each occurs at most $C_a$ times. Each earlier nonfixed selector has an entering edge at the height of its own producer, before every reading requiring that private choice. Each edge uses only boundedly many new selectors.

**Proof.**

Use exactly the execution order of [order](7_state.md#6_literal/7_state::lem::order). Record the shared height of the operation introducing each edge. Keep predicates at their displayed roles, with the connections of [public](#6_literal/9_physical::lem::public). The original system needs just the root by [input_addresses](../3_interfaces/2_records.md#3_interfaces/2_records::lem::input_addresses). The index words of an original addressed table have no separate pre-zero copies.

**Products that remain in the system.** For one product at height $r$, first display the exterior and the reference. A path can enter the reference or one of the attached systems. In an open prefix first keep the immediate sibling and its still separate exterior. Below this exterior use the completed description of [suffixes](#6_literal/9_physical::lem::suffixes). In particular an eligible word $F$ is one choice among the descendants, even when a long initial part of it was prescribed.

Put the edge for $F$ here, with the actual eligibility relation. A dummy bare entry is allowed. Graft the earlier pre-zero system **below** this edge and retain its original predicates and every selected equation on their indicated slots. A copy for pre-zero existence alone requires no $F$. The product over an augmented choice uses the real anchored child. For an ordinary index attach the actual terminal comparison, keeping the previously prescribed prefix.

To see that this order is possible, the word moves by the common compact coordinate, with no dependence on the private choice by [words](#6_literal/9_physical::lem::words). The separate readings of the exterior have already been displayed. Their public conditions use these variables, and each verification using the interior follows the attachment to that copy. An earlier displayed map used again inside the copy is connected along this very path. Thus an equation on the exterior does not require first traversing a path inside the copy and then returning to choose $F$.

Label all the new edges by $r$, including any needed for separate reference data. The inserted part has bounded depth. In particular the chain of completed suffixes contributes only the one choice above its pre-zero system. The copied input keeps its old edge labels. Parallel children are separate subtrees, even when they have been made to agree on a large exterior. The two successive products in [coprime](3_packets.md#6_literal/3_packets::prop::coprime), first over $(\sigma,v_i)$ and then over $\sigma$, have distinct exteriors. Use this construction twice there.

**Which products are still needed.** We check the order of insertion along every path by following any finite initial part of the procedure. At a new product use the placement just constructed outside the placement of its inputs. At an exact return use the following rules.

* A restriction, narrowing or restart uses the attained conditions on the original displayed roles. After a next-map comparison, keep its equality on the reference and the immediate sibling. Its own shorter procedure has returned. The next equality may now be computed with the same product, without any intermediate products from the previous equality. The same applies to a completed test of an extra common mark.
* A necessary table obtained at an anchor, a frame or an arrival of a link uses its full projected entry at the specified tuple. The tests in [progress](6_links.md#6_literal/6_links::cor::progress) use the attained restrictions on their original observations. An auxiliary comparison computing one of these entries does not survive as another product at the next restart.
* During an affine return retain the product witnessing its preceding projection. A completed grade on the designated reference keeps its ordered condition and its actual predecessor data by [boundary](7_state.md#6_literal/7_state::prop::boundary). The products used only to compute that grade can be removed. On return of the entire raw test, its exact original equation replaces the additional products of that test by [affine_return](2_affine.md#6_literal/2_affine::prop::affine_return). This rule also applies on returning a selected literal subset.
* While solving one selected subset at the same height, the containing producer has **not yet** joined the witnesses. The subset enters on its original system with the selector prescribed. A copy made inside this computation copies the prescription too. A further such call still uses that system restricted to its surviving slots and prescriptions by [pins](8_field.md#6_literal/8_field::lem::pins).
  A specified pin with one destination over its already specified attachment needs no moving edge. Retain all its tests in that block. At the enclosing join the released selector belongs to that join alone. Intervening products used inside a returned subset have disappeared.

Thus the edges met going from the present root towards older data are contributed in reverse order by still required products. This assertion includes a completed prefix still used as a child. Its interior was placed directly at the product using its completed exterior. It includes no temporary calculation of a shorter equality. In particular a sibling table already computed is not part of the computation of the next sibling. Each uses the original entering system.

A completed projection onto an entire shared forest can still need witnesses. In that case retain its product until the enclosing problem returns on its stated domain. More explicitly, for displayed variables $z$, exterior predicates $P$ and the complete child comparisons $R_j$ the retained requirement is

$$
             P(z)\ \text{ and }\
             \bigwedge_j \left(\exists b_j\in R_j:
                              \partial_j b_j=\mu_j(z)\right).
$$

This is [independence](../3_interfaces/4_products.md#3_interfaces/4_products::lem::independence), including the reference as one factor. The argument uses every coordinate of $\partial_j b_j$. An equation for a required movement on that forest is obtained by comparing its actual maps, with their connections, throughout this computation.

**Counting by height.** A comparison invoked for the next maps at a prefix of height $r$ has attained height $a'<r$ by [prefix](1_prefix.md#6_literal/1_prefix::lem::prefix). The equality it returns is on the entering roles, as just checked. At the same height the order of [order](7_state.md#6_literal/7_state::lem::order) allows only boundedly many nested kinds before the subset continuations. We spell out which tasks can remain nested.

* A general shared-linear task may need a local-map task. A local chief step can tighten its permanent tables or attain a restriction on the original domain. It never calls an unrestricted shared-linear problem again at this height. The tests of [anchor](5_proper.md#6_literal/5_proper::lem::anchor) and [arrival](6_links.md#6_literal/6_links::lem::arrival) use the indicated pinned roles and pair comparisons.
* An active elementary comparison uses [anchor](3_packets.md#6_literal/3_packets::lem::anchor) with the local map in the higher projection. The ensuing prime-to-coefficient calculation can use the two products described above. Its pinned translations return exact equations before their witnesses are combined. Its linear-list match and its affine return can each use central discrepancies.
* The central grades of [blind](1_prefix.md#6_literal/1_prefix::lem::blind), [pairs](1_prefix.md#6_literal/1_prefix::cor::pairs) and [marks](1_prefix.md#6_literal/1_prefix::lem::marks) use pure translations. A pure translation can keep its selected product and use a fully invisible comparison at a fixed evaluation. Its later grades still use that same selected product by [order](2_affine.md#6_literal/2_affine::rem::order). The fully invisible comparison can only call shorter next-map comparisons by [blind](1_prefix.md#6_literal/1_prefix::cor::blind).

Successive chief grades, propagation steps, fixed-role tests and restarts contribute their attained restrictions. In a chain of same-height subset calls only the innermost call currently joining its witnesses can have its new product present. The other calls have prescribed pins as above.

For example, during a central test from the packet calculation the two packet products can still be present. One pure comparison can add its selected product. Its successive affine grades all use this product. An invisible evaluation can add an ordinary prefix, after which the next-map tasks are strictly shorter. The linear-list and affine tests that called for central discrepancies use this count separately. Thus even on this branch the number of new layers at one height is bounded by a common constant.

It follows that the edge labels on a path, read from the root of the system at $v$, are nondecreasing and belong to $[s(v),H]$. The per-height bounds just proved give the required $C_a$. Use the same placement on all transported copies. The operation introducing an edge is independent of the values of its indices. Dummy steps, references and terminal flags have their own types. Thus all transports respect these heights and the positions of the selector entries. $\blacksquare$

---

<a id="6_literal/9_physical::lem::depth"></a>`lem::depth` << [def::placement](#6_literal/9_physical::def::placement), [6_literal/7_state::def::history](7_state.md#6_literal/7_state::def::history), [def::birth](#6_literal/9_physical::def::birth)

**Lemma (Depth up to the use of an earlier word).**
Consider the system at $v$ just before the new selected equations. With the root at depth zero, there is a placement satisfying the following bounds, for a constant $C_a$ independent of the lengths and of the number of products performed.

1. A path has length at most $C_a(1+H-s(v))$.
2. Insert the complete selector on the edge entering each copy for an earlier nonfixed word. This is before any reading that requires that private choice. If the word was produced at $c$ and the entered block has depth $d$, then

   $$
       \Delta_c=s(c)-s(v)\ge1,\qquad
       d\le C_a(1+\Delta_c).
   $$

   Each edge needs only a bounded number of such new selectors. For the displaced tests in the Hall construction a change of component can be required only at an earlier marked comparison in the present characteristic. The bound on $d$ applies also to selectors in a different characteristic.

These statements concern every occurrence, including copies of the same old comparison on different branches. A later compatible measurement of the system at $v$ can use its same placement.

**Proof.**

1. **Whole path.** By [layers](#6_literal/9_physical::lem::layers) there are at most $H-s(v)+1$ different edge heights, each occurring at most $C_a$ times. This gives the first assertion even for a path ending at the root.
2. **Strictness at a word.** Before the join of a pure translation the subset comparisons have their prescribed selectors. At the join, agreement on the top and the original paths already supplies every required additional common map by [order](7_state.md#6_literal/7_state::lem::order). Achieving that agreement can invoke comparisons only at shorter heights. After agreement, the new shared kernel projects into the original $B$ on the reference, with $m(B)=1$ on the entering family.

   The affine evaluations therefore use fully invisible tables. Indeed after narrowing, any two aligned local readings differing by such a kernel image admit true lifts. These agree on the decorated shared path being read and on the raw **linear** reading. Their evaluated actions agree by [fiber](2_affine.md#6_literal/2_affine::lem::fiber) even if their motions on other paths differ. No inclusion $d(B)\subseteq d(A_0)$ is needed.

   The invisible comparisons can invoke only shorter next-map comparisons. Any extra same-height central test in an enclosing problem uses the exact returned raw test, after its internal marked product has been removed. Thus another producer seeing this nonfixed word must be at a strictly smaller height.
   By construction the edge for the word has label $s(c)$. The labels through that edge all lie in $[s(v),s(c)]$, proving part 2. At a different characteristic use the same edge with unchanged component by [origins](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::origins). There the current $\Pi$ fixes a common origin for the transported family, so genuine $C=C_\Pi(A)$ maps pass the displaced equations. A subsequent occurrence of the same selector as part of a path index uses its already prescribed value.

   Finally a later compatible measurement takes the indicated earlier preimage on this original system by [representation](8_field.md#6_literal/8_field::prop::representation). The group used for this purpose can include the entire old vertical kernel even if the later true subgroup has a smaller image there. The old prescriptions, completed children and active branches remain those at $v$. There is no attachment for the calculation requesting this measurement. Thus we use the same placement with the original shared heights. $\blacksquare$

---

<a id="6_literal/9_physical::lem::conditional"></a>`lem::conditional` << [def::placement](#6_literal/9_physical::def::placement), [6_literal/8_field::def::marked](8_field.md#6_literal/8_field::def::marked), [6_literal/8_field::def::augmented](8_field.md#6_literal/8_field::def::augmented)

**Lemma (Orbits before choosing a word).**
Let $t$ be the entire bare address to a block, including its earlier bare attachments. Retain types and old selector labels separately. Let $r$ be a fresh bare reading position there, tagged by $t$, or a next attachment address. In the simultaneous action on the bare domain **before** any further restriction by the selector labels,

$$
                    \log|(\widehat\Gamma_t)r|=O_a(k).
$$

This holds also under any compatible later acting preimage on the original observations. Each initial active output position has log orbit $O_a(k)$. A whole bare path with a fresh record has log orbit $O_a((1+H)k)$.

**Proof.**

Use the complete comparison that is still present at this block. Work first on the unselected domains of [words](#6_literal/9_physical::lem::words), before copying for particular zero tests. The action at every ordinary or augmented attachment is the action on its genuine occurrences. The action on the old marked values is from the original compact coordinate. At each step keep the incidence of eligible occurrences

$$
                    \mathcal E(t,f)
$$

where $f$ is the sequence of complete selector labels in use. This is the actual relation from the previously transported comparisons. Above a given parent the entering bare address and additional labels specify a unique child, since they include the copy type and any actual index distinguishing the occurrence. The destination parent and the images of those data specify the destination child. In particular an immediate letter open for comparison is a bare index at that product, and a complete earlier word at a finished choice is a separate label.

For a fresh record at fixed $t$, use the cases in [scopes](#6_literal/9_physical::lem::scopes). An original bounded operand uses one of the alphabets of [input_addresses](../3_interfaces/2_records.md#3_interfaces/2_records::lem::input_addresses). A path endpoint carries its ancestors. Direction choices at the affine levels on that path have sum of log sizes $O_a(k)$ including their original tags by [cost](../3_interfaces/3_paths.md#3_interfaces/3_paths::lem::cost). A separately used direction or covector has this bound also.

A stationary whole map contributes the position of its reading. Its possible values are not positions. An active role, a second role at a pair test, or a current frame or coefficient label uses one of the lists of [rank](8_field.md#6_literal/8_field::lem::rank). This applies to an additional immediate sibling as well, since its earlier path or prefix is already specified.

A new anchor at release is one such original decorated address. A higher map has the stipulated positions described in [higher](#6_literal/9_physical::lem::higher). The ones already stipulated in the entering comparison have one possible destination over the fixed attachment. Agreement with its individual readings is checked on the corresponding records. There is no additional moving address listing those map values.

The same count applies to a public reading before entering the child that supplies it. At an open product it is an actual displayed next reading at $(i,j)$ or a common value of the higher movement. At the other products the additional indices are the specified original positions and their bounded qualifications in [scopes](#6_literal/9_physical::lem::scopes).

A value passed along the designated reference contributes this same actual position. Its private verifications are counted at their own attachments. Predicates internal to a child are counted upon entering it, with this child address then fixed. Every local test involves a bounded number of such positions. The product of their $2^{O_a(k)}$ bounds still has the asserted size.

In particular a complete selector $F$ might make a slot disappear. It does not change the bare action on the pre-zero system describing the slot. At $t$ the unselected positions just counted exist before taking the fiber $\{f:\mathcal E(t,f)\}$. There is one common bare comparison on these positions, even when some of them are used at several different full words.

A new independent earlier system, with different pre-zero requirements, is kept as its own original type and actual attachment. Conjugate attachments occur in that original system with their actual transports. Thus counting destinations for its bare record at fixed $t$ did not use the condition that the acting element fix $f$. This is stronger than a count in the stabilizer of $(t,f)$.

For the next bare address stop the count at its own designated entry, which proves the same conditional estimate. For the initial active output there are no previous attachments and [rank](8_field.md#6_literal/8_field::lem::rank) applies directly. The action on these original domains of any later compatible preimage is through the stipulated earlier projections by [representation](8_field.md#6_literal/8_field::prop::representation). The bound therefore persists there. Finally let $t_0,\ldots,t_\ell$ be the nested bare addresses from the root to the current block, taking $t_0$ fixed and $t_\ell=t$. Since each address contains its predecessors and $r$ contains $t$, we have

$$
     \log|\widehat\Gamma r|
        =\sum_{j=1}^{\ell}\log|(\widehat\Gamma_{t_{j-1}})t_j|
             +\log|(\widehat\Gamma_t)r|
        =O_a((1+\ell)k).
$$

Apply [depth](#6_literal/9_physical::lem::depth). $\blacksquare$

---

<a id="6_literal/9_physical::lem::recognize"></a>`lem::recognize` << [def::placement](#6_literal/9_physical::def::placement), [3_interfaces/1_model::def::reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading), [3_interfaces/1_model::def::system](../3_interfaces/1_model.md#3_interfaces/1_model::def::system), [3_interfaces/4_products::def::prezero](../3_interfaces/4_products.md#3_interfaces/4_products::def::prezero)

**Lemma (From joint readings to a genuine comparison).**
Consider a proposed assignment of the original readings on this tree. Use the unquotiented positions and actual groupoid maps. The following conditions suffice to recover a genuine map of the entering literal envelope, with the indicated joint public values.

1. It has the prescribed higher and root shared values and satisfies all the connections of [public](#6_literal/9_physical::lem::public), including the actual destinations. Each local defining predicate has the readings of one genuine map of the indicated local comparison on all its operands together. Include the whole higher reading when required, in particular when transporting a defining predicate from top identity.

   For the ordinary domains and attachment sets include the single and pair tests for actual incidence, distinctness and the stipulated moves. These tests also apply to whole alphabet maps and their tagged children. The assignments use bijections on the equally sized indicated source and target domains.
2. At every earlier marked step retain the pre-zero predicates, with the original earlier witness conditions. For each eligible word use one assignment on its joint pre-zero system. In place of its new zero equations allow

   $$
               m_F(b_F)o_F+d_F(b_F)=o_{F'}
   $$

   on the original selected slots, checked by their actual joint readings. The two origins belong to the corresponding images of the full private kernels on these slots. These images are transported by the pre-zero maps with the prescribed exteriors. Here $b_F$ denotes the displayed pre-zero assignment, whose membership will be proved in the induction. Keep any required independent pre-zero existence even at an empty family.
3. At a completed augmented step use the actual earlier zero tests without change. The earlier ordered point clauses omitted on the designated reference are not required in this assertion.

A public value in this conclusion is one retained through the projections in question. In particular this assertion preserves the prescribed output on all current raw slots together. It makes no claim that an assembled map belongs to a chosen Sylow subgroup.

**Proof.**

1. **Ordinary comparisons and products.**
   First consider an original comparison without any quantification over completed children. The proposed action on the original letters and the displayed maps gives a map on their disjoint union. Incidences and agreement with the actual tagged operands are conditions in [recognition](../3_interfaces/2_records.md#3_interfaces/2_records::lem::recognition). When needed, to infer bijectivity on a finite domain from the joint readings, include each distinct pair in one test on its parent and require it to have a distinct image.

   For attachment sets with prescribed labels the source and target sizes agree under the indicated transport, or this is itself required at the corresponding comparison. A whole letter map uses the same parent and actual target in all such tests. At a copied alphabet use the copy index together with its actual incidence. Distinct occurrences need not have distinct underlying letters. It is their displayed addresses, including the actual labels, to which injectivity applies.

   Every retained defining predicate is now an actual condition on these readings by [scopes](#6_literal/9_physical::lem::scopes). The operational test of having a genuine representative on that bounded list implies this predicate on the proposed values. In particular a table of attained projections tests the same value as its displayed local map. At top identity this gives recognition by the original predicates of [boundary](7_state.md#6_literal/7_state::prop::boundary).

   At a prescribed earlier top first use the single whole reading of [higher](#6_literal/9_physical::lem::higher) to get a genuine transport $a$ with this top and attachment move in the indicated comparison. Where the top is taken with the attained true projection, its value admits a true lift by [system](../3_interfaces/1_model.md#3_interfaces/1_model::def::system). At a pre-zero comparison take the transport **before** the zero. For a proposed assignment $b$ use $a^{-1}b$ on the source. The local conditions now hold at top identity, by composition of the indicated transports and the true projections defining the tests.

   The local representatives may be different on different tested lists. The one full proposed assignment gives one permutation to which this top-identity recognition applies. Undoing the transport gives membership at the prescribed top. This argument applies to each system with its earlier projected predicates once the latter have been recovered.

   For precision, at a product use variables $z$ of [public](#6_literal/9_physical::lem::public), and let $R_j$ denote the entire original comparison of child $j$ with restriction map $\partial_j$. The stated physical requirements before the displacement changes represent

   $$
          P(z)\quad\text{and}\quad
          \bigwedge_j\ \exists y_j\in R_j
                  \quad\partial_j(y_j)=\mu_j(z).
   $$

   Here $P$ contains the exterior predicates, and the analogous requirement on a reference is included among the factors. First recover the strictly earlier comparisons within each $R_j$. Use their own attachment destinations, determined by the readings on the path. The connections ensure exactly the required values of $\partial_j$. The local recognition just proved applies with these witnesses.

   Conversely a tuple of these witnesses over $z$ is a real map by [independence](../3_interfaces/4_products.md#3_interfaces/4_products::lem::independence). This gives induction on the product construction and on the substitution in [suffixes](#6_literal/9_physical::lem::suffixes). The same argument applies to a projected exterior condition by retaining the entire witness for its projection. Augmented zeros are literal in this induction.

2. **Marked pre-zero fibers.**
   At a marked comparison first perform this induction for its **pre-zero** system. Its own earlier comparisons use the inductive assertion, and its exterior agrees with the parent by the actual connections. We obtain a genuine $b_F$ over this exterior. In particular a slot evaluated on it uses all the original local data needed for $m_F$ and $d_F$. The displaced equations give one joint equality because all the slots read this single $b_F$. Let $U_F$ and $U_{F'}$ be the two indicated private images. Then

   $$
                  d_F(b_F)=o_{F'}-m_F(b_F)o_F\ \in\ U_{F'} .
   $$

   Use a **single** element of the full target private kernel with displacement $-d_F(b_F)$ on all the indicated slots. Such an element exists by the definition of the image. Its linear part is identity there. Writing the correcting element as $k$, we obtain

   $$
           d_F(k b_F)=d_{F'}(k)+d_F(b_F)=0 .
   $$

   Thus $k b_F$ gives the required witness over exactly the same exterior. This use of the full image is valid after membership of $b_F$ in the pre-zero system is known.

   For several attachments of the indicated type take the full product of the independent kernels as in [words](#6_literal/9_physical::lem::words). Slots coupled in one child have already used one whole pre-zero map and its whole private image. None of this step takes the product of separate marginal images of coupled slots.

   Thus every chosen word has its original required zero witness. Different words require separate witnesses over the same exterior, as in [suffixes](#6_literal/9_physical::lem::suffixes), even if one pre-zero system was used to describe the origin choices. With no words use the retained pre-zero existence. This verifies the original projected requirement.

3. **Augmented comparisons and the root.**
   In an augmented product apply the same induction to each of its actual children with the original zeros at all the selected slots. The ordinary product formula applies immediately to these witnesses. The designated reference of the envelope carries its true attained higher projection and literal tests, omitting only the ordered point clauses.

   No change to a zero condition in another child supplies an omitted point test on this reference. At each return the private adjustments preserve the entire exterior, so the resulting root map still has the prescribed public values and hence the original joint output. $\blacksquare$

---

<a id="6_literal/9_physical::thm::placement"></a>`thm::placement` << [def::placement](#6_literal/9_physical::def::placement), [6_literal/8_field::def::entrance](8_field.md#6_literal/8_field::def::entrance), [6_literal/8_field::def::marked](8_field.md#6_literal/8_field::def::marked), [6_literal/8_field::def::augmented](8_field.md#6_literal/8_field::def::augmented), [6_literal/7_state::def::history](7_state.md#6_literal/7_state::def::history)

**Theorem (The physical presentation before the Hall quotient).**
At a literal field entrance before the new selected equations, and on its prescribed original domains in a subsequent compatible field calculation, there is a placement with the following properties.

1. There is a tree of depth $O_a(1+H)$ with joint bare paths, actual incidences and separately transported labels. Each fresh bare reading and next address has conditional log orbit $O_a(k)$ at the full preceding bare stabilizer. The initial raw output has log orbit $O_a(k)$ per position. An earlier nonfixed full word from $c$ at a producer $v$ has $s(c)>s(v)$ and is prescribed at depth $O_a(1+s(c)-s(v))$ by [depth](#6_literal/9_physical::lem::depth).
2. A test uses a bounded number of principal records at one block or earlier on its path. Public reappearances on different branches go through a common displayed reading. The earlier top values and path decorations are whole observations as specified in [higher](#6_literal/9_physical::lem::higher). The original compact coordinate is common to all components.
3. In the present characteristic a change of component at an earlier marked choice is permitted by a left change from the full private kernel at the destination. It fixes all the required earlier exterior data. This kernel is taken on a transported family. The earlier word value is fixed at compact identity. At a different characteristic the displaced test under the hypotheses of [origins](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::origins) can use the original readings on this same component. An earlier augmented choice is literal.
4. If the original readings have been recovered with the joint tests and the displaced equations of [recognize](#6_literal/9_physical::lem::recognize), the prescribed root output is realized on the actual envelope. With shared identity it is in $d(B)$ on the entire specified raw family.

**Proof.**

1. **Tree and bounds.**
   Use [representation](8_field.md#6_literal/8_field::prop::representation) to keep all actual public preimages. Apply [suffixes](#6_literal/9_physical::lem::suffixes) and [words](#6_literal/9_physical::lem::words) to the earlier comparison types. The bounds are [depth](#6_literal/9_physical::lem::depth) and [conditional](#6_literal/9_physical::lem::conditional).
2. **Scopes.**
   The locations and agreement assertions follow from [public](#6_literal/9_physical::lem::public), [scopes](#6_literal/9_physical::lem::scopes) and [higher](#6_literal/9_physical::lem::higher). The compact value is shared before the longer motions at every product.
3. **Changes of component.**
   For the private changes use the whole kernels in [words](#6_literal/9_physical::lem::words), with the origins for the appropriate characteristics from [origins](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::origins) when used under those hypotheses. No change of component is made at an augmented comparison.
4. **Recovery.**
   Apply [recognize](#6_literal/9_physical::lem::recognize). The shared-identity kernel of the actual envelope is exactly $B$ by [system](../3_interfaces/1_model.md#3_interfaces/1_model::def::system). This proves the last assertion. $\blacksquare$
