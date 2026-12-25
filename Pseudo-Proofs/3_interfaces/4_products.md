---
namespace: 3_interfaces/4_products
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - 1_model.md
---

# Complete exteriors and private witnesses

Two uses of an existential witness need to be distinguished. A test on several slots can ask for one map valid on all of them. A family of such tests can ask for a separate witness per test, subject to agreement on a common part of the map. Specifying exactly that part, the *exterior*, gives the product and elimination rules of [HJ](../references.md#references::ref::HJ). These are identities for finite map tables. Computing the common image is a separate comparison.

---

<a id="3_interfaces/4_products::def::exterior"></a>`def::exterior` << [3_interfaces/1_model::def::reading](1_model.md#3_interfaces/1_model::def::reading), [3_interfaces/1_model::def::system](1_model.md#3_interfaces/1_model::def::system)

**Definition (Exterior of a comparison).**
An **exterior** $e$ is the joint value of every observation of a comparison that is shared or used outside it. Include the top, the destinations of the relevant positions, every required earlier reference observation, the designated whole path and endpoint maps and any common marks. Restriction to these data respects composition and inversion on the given map table, so it is a functor to the attained image. An **interior** is the remaining choice over a fixed $e$.

Use a single actual map on every shared observation. A predicate using two children either observes their exterior data or belongs to a single joint child containing all the tied data. We may expose more data before projection, provided that the comparison over that enlarged exterior is the one actually performed. Quantification over a private variable precludes observing that variable later. A new independent copy is then allowed only with its own full witness requirement.

---

<a id="3_interfaces/4_products::def::child"></a>`def::child` << [def::exterior](#3_interfaces/4_products::def::exterior), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Definition (Product with moving attachments).**
An **attachment** is an index of a child comparison on an object, including the data distinguishing its copy. Let $a$ range over these indices. Each complete exterior map $e$ induces a bijection $a\mapsto ea$ of the attachment sets in its component. At $a$ let $\mathcal P_a(e)$ denote all allowed maps of its **entire** child to the child at $ea$, inducing the prescribed observations of $e$ there.

The child can itself be a product, but its internal constraints are part of $\mathcal P_a$. Include the corresponding reference fiber $\mathcal P_0(e)$, with a separate index $0$. All sets include their actual transport laws. If $e'$ follows $e$, the composition on child $a$ is

$$
  b'_{ea} b_a\in\mathcal P_a(e'e),\qquad
  b_a\in\mathcal P_a(e),\quad b'_{ea}\in\mathcal P_{ea}(e').
$$

Thus projection to the map at a given child is a homomorphism on its index stabilizer.

The product imposes the indicated predicates on $e$ and takes a tuple of compatible maps from these fibers. At an open comparison only some observations are common. Other values, such as the next map of each immediate child, have separate variables. If these variables are part of the current exterior of a child, they remain so when computing that child's fiber. There is no equation identifying them until it is imposed.

---

<a id="3_interfaces/4_products::lem::independence"></a>`lem::independence` << [def::exterior](#3_interfaces/4_products::def::exterior), [def::child](#3_interfaces/4_products::def::child)

**Lemma (Fiber formula and inverse images).**
Over a prescribed common map $e$ passing the exterior predicates, the product fiber is

$$
              \mathcal P_0(e)\times\prod_a\mathcal P_a(e).
$$

At exterior identity its kernel is the direct product of the kernels on the fixed children and reference. Equality of the image on the complete exterior survives a further predicate on that exterior, a composition of projections, and a further product with other children using only this exterior.

**Proof.**

Restriction maps the product injectively into the displayed set on the disjoint copies, because agreement on the common entries was prescribed. For a tuple there, combine the maps by their given action on each copy and on the common data. The specified attachments have distinct images. All internal conditions hold on their own copies and all outside conditions use exactly $e$. Thus the combined map belongs to the product, and its inverse is assembled on the transported copies in the same way.

At identity this composition is coordinatewise. For an exterior predicate one takes the inverse image of its truth set, for a further projection the image of this common set, and for another product one tests existence in precisely the displayed fibers. These operations depend only on the common exterior image of the replaced piece. In particular they preserve images cut by simultaneous kernels of exterior actions or by a decoration with a prescribed destination. $\blacksquare$

---

<a id="3_interfaces/4_products::lem::returned"></a>`lem::returned` << [def::child](#3_interfaces/4_products::def::child), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Lemma (Returning full lifts).**
Suppose the attained exterior subgroup and a cross-representative when available have been computed, with the complete maps at the reference and each used child and their exterior projections available on the entering domains. Require compatible permutation sections for the exterior images and the values after undoing a representative, or supply the projection kernels and programs for the required lifts. One can recover the entire product on these domains in polynomial time in their disjoint size and explicit descriptions. The same applies to one of its projected images together with its original preimage data.

**Proof.**

For each generator of the common image take one lift on the reference and one compatible map in every child fiber. To lift a prescribed exterior value at an entry first undo its stored representative and lift in the source automorphism group by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations).

At exterior identity adjoin generators of every child and reference kernel, each extended by identity on the other copies. By [independence](#3_interfaces/4_products::lem::independence) these are the entire kernel. They and the generator lifts generate all maps because every word lifting the required exterior differs from a given lift by a member of that kernel.

Use the same procedure on a successful cross-representative and compose with the source group. The two homogeneous constructions are independent when the cross is empty. For a projected result keep the original permutations and generators of the discarded kernel. If a further requirement uses only the projected data, lift the entire new answer in the entering comparison, as in [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). $\blacksquare$

---

<a id="3_interfaces/4_products::def::prezero"></a>`def::prezero` << [def::exterior](#3_interfaces/4_products::def::exterior), [3_interfaces/1_model::def::task](1_model.md#3_interfaces/1_model::def::task)

**Definition (The comparison preceding a zero test).**
At a specified birth of an affine condition retain the comparison $P$ **immediately before** imposing the condition, called the *pre-zero* comparison. The original coefficient space is a direct sum of spaces at specified positions, called *slots*. A **selector** $F$ specifies a sublist $J_F$ of the slots with its original incidences. The selection is transported, so an exterior value $e$ carries the sublist to $J_{eF}$. Let $M_F$ be the direct sum over $J_F$, with action

$$
            v\longmapsto m_F(b)v+d_F(b),\qquad b\in P(e)
$$

to the slots for $eF$. Here $P(e)$ denotes the full pre-zero fiber. We require $K=P(1)$ to fix the slots with linear part one. This holds, for example, for the exterior given by the whole shared map $h$ of a translation call. The affine image of $K$ consists of translations. The direction belonging to $F$ is the **joint** additive image

$$
                      U_F=d_F(K)\le M_F .
$$

A **pin** prescribes the source and target of designated data. A marked selector can require the transport of a word whose action is through the top alone. An augmented selector has a genuine bare anchor, the stipulated whole maps and the actual selected slots. The anchor is a specified bare record whose destination is part of the selector move and may vary at fixed top. We keep the indicated whole maps separately. In applying an elimination formula we specify whether a pin is already determined by the complete exterior. We never shrink a translation image by adding a new independent pin after it has been used.

---

<a id="3_interfaces/4_products::lem::eliminate"></a>`lem::eliminate` << [def::prezero](#3_interfaces/4_products::def::prezero), [def::exterior](#3_interfaces/4_products::def::exterior), [3_interfaces/1_model::def::system](1_model.md#3_interfaces/1_model::def::system)

**Lemma (Whole-fiber affine defects).**
Consider a family of zero tests over one common exterior in the attained pre-zero image. For $b\in P(e)$ put

$$
        \Delta_F(e)= d_F(b)+U_{eF}\quad\text{in }M_{eF}/U_{eF}.
$$

The following facts hold.

1. The exterior acts by the induced affine maps on the transported quotients, with these displacements. There is a zero witness in $P(e)$ for every selector if and only if all the displacements vanish. For different selectors the witnesses can be different. All slots of one selector have one witness.
2. Suppose the coefficients are over $\mathbb F_p$, the pre-zero group is the literal envelope of the current translation and the exterior is the whole $h$. Allow additional pins already determined by $h$. In the full slot dual write

   $$
     D=d(A_0)^\perp,\qquad
     D'=d(B)^\perp,\qquad
     D_+=\sum_F D'[J_F],
   $$

   where $D'[J]$ consists of elements supported on $J$. For a true input map whose $h$ satisfies all prescribed pins, the zero tests with separate lifts in the envelope hold precisely when the true displacement vanishes against $D_+$ on the target. The residual dual for comparison modulo $d(A_0)$ is $D/D_+$ and has the exact sequence

   $$
       0\longrightarrow D'/D_+
        \longrightarrow D/D_+\longrightarrow D/D'\longrightarrow 0 .
   $$

**Proof.**

1. **One quotient per selector.**
   Conjugation by $b$ identifies the source and target exterior kernels and carries a translation vector to its image under $m_F(b)$. Hence $m_F(b)U_F=U_{eF}$. Two lifts of $e$ differ by a left factor in the target kernel, which changes the displacement by exactly a member of $U_{eF}$ and leaves the linear part unchanged. This gives the following induced affine composition law.

   $$
        \Delta_F(e'e)=
          \Delta_{eF}(e')+\overline m_{eF}(e')\Delta_F(e).
   $$

   The actual set of displacements as the lift varies is

   $$
      \{d_F(kb):k\in K_{\rm target}\}
          =d_F(b)+d_{eF}(K_{\rm target})
          =d_F(b)+U_{eF}.
   $$

   When the class is zero, take a target kernel element with displacement $-d_F(b)$ on the entire selected family and multiply on the left. Conversely any successful lift has zero class. This gives both implications by [independence](#3_interfaces/4_products::lem::independence). An empty family adds no condition but still retains any required pre-zero existence.

2. **Dual calculation.**
   For a sublist $J$ let $\pi_J$ denote coordinate projection and extend its dual covectors by zero via $\iota_J$. For any subspace $U$,

   $$
       \iota_J\big((\pi_J U)^\perp\big)
       = U^\perp\cap\operatorname{im}\iota_J .
   $$

   Indeed $\iota_J(\lambda)(u)=\lambda(\pi_Ju)$ for each $u$. Use this with $U=d(B)$, since the additional specified pins do not change the kernel at $h=1$. Vanishing of all the classes in part 1 is exactly vanishing against the sum of these supported annihilators. The true lifts retain all of $A_0$ in their kernel at fixed $h$, because $A_0\le B$. Their displacements in that fiber vary by precisely $d(A_0)$.

   Thus the remaining direction is $D_+^\perp/d(A_0)$, whose dual is $D/D_+$. The sequence follows from $D_+\le D'\le D$. Use the original three subspaces throughout this return. Taking the kernel of a successful subset witness in place of the original $B$ would give a different computation. In particular $d(B)$ need not vanish modulo $d(A_0)$. $\blacksquare$

For example take six slots over $\mathbb F_2$ in two triples with sums $a(v),b(v)$. Add a bit $t$ and use translations, testing the displacement $v$ on the slots. With trivial top put

$$
 \Gamma^\circ=\mathbb F_2^6\times\mathbb F_2,
 \qquad h(v,t)=(a(v)+b(v),t),
 \qquad \Gamma=\{(v,t):a(v)=t\}.
$$

The last equality is a point condition on the bit with displacement $a(v)+t$. Both groups have full image on $h$ and at each $h$ agree on every two slots since one unspecified coordinate in each triple suffices for its parity. At shared identity $(0,0)$ the images are $d(B)=\ker(a+b)$ and $d(A_0)=\ker a\cap\ker b$. Thus $D'=\langle a+b\rangle$ and $D=\langle a,b\rangle$.

Singleton selectors give $D_+=0$. The full selector gives $D_+=D'$. At $h=(1,0)$ each singleton can be made zero, but the full selector fails even in the envelope. At $h=(0,1)$ the full selector passes in the envelope, yet in every true lift both triples have odd parity. The latter obstruction is the class of $a$ in $D/D'$.

---

<a id="3_interfaces/4_products::lem::suffix"></a>`lem::suffix` << [def::child](#3_interfaces/4_products::def::child), [def::prezero](#3_interfaces/4_products::def::prezero), [def::exterior](#3_interfaces/4_products::def::exterior)

**Lemma (Flattening completed suffixes).**
Consider a prefix tree of transported ordered selector words. Suppose that a completed prefix has imposed the **whole** designated exterior on all its immediate descendants and that the leaf for a word $F$ tests the selected zeros in its actual pre-zero system. Require that each completed child used in the substitution below has its entire exterior determined by the parent exterior and the specified word move. All clauses before projection stay on their designated operands.

For a fixed exterior $e$, the completed prefix requires its exterior predicates, the required reference and pre-zero existence conditions and, for each eligible descendant word $F$, a member of the appropriate full $P_F(e)$ satisfying the zeros on $J_F$. Common data are fixed only once. If a further value is shared just within one child, apply the statement there with that value fixed and quantify it once at the child. At an open prefix the same description applies separately below each completed immediate child, with that child's own remaining exterior. No chain of unresolved independent choices of the intermediate letters is needed.

**Proof.**

Use induction on the finite prefix tree. At a completed leaf this is its definition. At an internal node fix $e$ and use [independence](#3_interfaces/4_products::lem::independence). Every child has its actual destination and its own full fiber. Substitute the induction statement on that fiber. Immediate words ending at the current node keep their own obligations. Conditions of the reference on $e$ survive, as does any pre-zero existence at a node with no further words. This gives the stated conjunction, with each tied set of slots using its original one witness.

Before completing the node, keep the reference, separate values $e_j$ for the immediate children $j$ and just the equalities attained so far. The prefix of the index already has a prescribed destination in this comparison. Apply the same induction at $e_j$, not at the reference value unless equality has been attained. Thus only the next sibling is a new movable index. A completed word is used as a whole selector of its earlier comparison. Nothing in this argument substitutes projections on separate endpoints for the required whole $e_j$. $\blacksquare$

---

<a id="3_interfaces/4_products::lem::private"></a>`lem::private` << [def::prezero](#3_interfaces/4_products::def::prezero), [def::exterior](#3_interfaces/4_products::def::exterior), [def::child](#3_interfaces/4_products::def::child)

**Lemma (Replacing a completed marked family).**
Suppose a completed family of marked selectors acts on one and the same pre-zero system and the same exterior, including all previous dependencies. At each genuine attachment requiring a lift allow one freely varying pre-zero lift, with the joint affine defects of [eliminate](#3_interfaces/4_products::lem::eliminate) imposed for all its eligible selectors. For an earlier completed augmented family retain its literal children with the actual zero conditions. The resulting auxiliary comparison has the same joint image on all surviving observations. For a transported collection of the marked interiors its private group is

$$
  K_i=\widehat T\cap\ker(\text{all observations outside that collection}),
$$

where $\widehat T$ is the auxiliary top-identity group. It is the product of the pre-zero kernels on the genuinely independent attachments, with each coupled block kept as one whole factor. It is normal under every transport preserving the collection.

**Proof.**

By [suffix](#3_interfaces/4_products::lem::suffix) each required zero lift is a lift of the entire same exterior over its attachment. Forgetting the zero gives a pre-zero lift. Choosing any one such lift and dividing every required lift by it gives exactly the conditions in [eliminate](#3_interfaces/4_products::lem::eliminate).

Conversely each of those conditions supplies a correcting kernel element and thus a successful lift on the entire selected family. The corrections need not be simultaneous over distinct words. A family with no demanded lift adds no artificial private variable. If pre-zero existence was required, retain it. Different systems of preceding conditions have different copies.

The affine quotient law makes this a groupoid. Its map on the retained exterior is exactly the old one. Keeping the augmented children without changing them preserves their witnessed zero condition at moving anchors. By [independence](#3_interfaces/4_products::lem::independence) both operations remain valid inside further exterior restrictions, products and projections. Iterating from older to newer comparisons proves the assertion on the full joint image.

At outside identity the attachment indices and the complete exterior at each selected attachment are fixed. A pre-zero kernel element on a marked interior preserves every affine defect because it changes the displacement by its own projected translation. Thus all these elements can be used independently on the independent factors, including the full pre-zero constraints on each factor.

Conversely an element supported on the collection must restrict to such an element on each fixed attachment. This proves the formula. Conjugation transports the entire collection and its exterior identities, giving normality for an invariant collection. A single moved attachment need not have a normal kernel.

A test on the interior added after this replacement would change the argument if it observed a discarded choice. The hypothesis on the complete exterior rules out such a test. $\blacksquare$

---

<a id="3_interfaces/4_products::lem::low"></a>`lem::low` << [def::child](#3_interfaces/4_products::def::child), [def::exterior](#3_interfaces/4_products::def::exterior), [3_interfaces/1_model::def::entry](1_model.md#3_interfaces/1_model::def::entry), [3_interfaces/1_model::def::system](1_model.md#3_interfaces/1_model::def::system)

**Lemma (The kernel over the compact coordinate).**
Start with an entering system. Consider the synchronized action uniquely forced by its original letters, restrictions, projected images retaining the compact coordinate, and products as above. At open products take every new pin from an actual projection over the same compact coordinate. Keep all previous literal conditions when omitting the ordered point tests on the designated reference.

A newly exposed local map with independent freedom must come from a specified actual projection over that coordinate. Under these operations and [private](#3_interfaces/4_products::lem::private), the kernel over the original compact coordinate alone is low at the entering kernel cut. This includes the proof representation on the pre-zero systems. A compatible witness cover with additional nilpotent kernel retains the bound.

**Proof.**

The original kernel over $C$ contains $K$ with quotient isomorphic to a subgroup of $L$, hence low at the required cut. In generated mode the same argument uses the fine cut. The unique synchronized expansion has no independent motion over its original action. Section and extension closure follow by testing the intersection of a given subgroup with the extension kernel in every simple quotient.

To bound the product at compact identity we must first account for the movement $a\mapsto ea$ in [child](#3_interfaces/4_products::def::child). Project to the reference and the earlier whole projections prescribing the index movement of the first extra pins. These images are low by induction. In the kernel the indicated indices are fixed individually. The projection **there** to the maps at each of those pins is a homomorphism. Jointly they embed the remaining pin image in a product of the corresponding earlier low images. This uses the full true projection at each established position.

If there are more stages of pins, apply the same argument in exterior order, taking each kernel only after the parent movements have been accounted for. The remaining kernel fixes all attachment indices. Its action embeds in the product of their earlier low kernels, even if further predicates restrict that product. This handles the group moving the indices as well as the one fixing them. Taking quotient images or further restrictions retaining the coordinate preserves the assertion.

For an envelope use the system before the ordered affine tests, whose kernel has already been bounded. New literal constraints restrict it. Adjoining true lifts of the newly attained top remains within that earlier system. In the auxiliary representation of [private](#3_interfaces/4_products::lem::private) first project to the joint public image, then to the fixed private factors at identity of that image.

Each is contained in an earlier kernel over the same compact coordinate. Induction is on the order in which the templates were created. A further extension by a nilpotent kernel adds only abelian simple sections. $\blacksquare$
