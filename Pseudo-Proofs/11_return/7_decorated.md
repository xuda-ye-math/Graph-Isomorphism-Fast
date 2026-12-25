---
namespace: 11_return/7_decorated
imports:
  - ../3_interfaces/1_model.md
  - ../3_interfaces/5_hall.md
  - ../6_literal/7_state.md
  - ../6_literal/8_field.md
  - ../9_flags/17_private.md
  - ../9_flags/18_pairs.md
  - 1_sizes.md
  - 2_labels.md
  - 4_system.md
  - 5_measured.md
---

# The original pin and one simultaneous correcting map

The second subset construction of [HJ](../references.md#references::ref::HJ) applies when $Q$ fixes the classes in $\Lambda$ of [side](4_system.md#11_return/4_system::def::side). Here $x$ denotes a position in $I$. At $x$ the algorithm fixes a **pin**, which records the position together with certain maps. Its **star** contains those positions $y$ whose orbits shrink substantially under this restriction.

For $y$ outside the star we must find one lift of each scalar fixing the pin and $y$ together, as required by [coverage](../9_flags/18_pairs.md#9_flags/18_pairs::def::coverage). We first compare orbits in the original group, then recover the same coverage in the measured group by simultaneous Sylow correction. A refined pin will be useful for this second step.

---

<a id="11_return/7_decorated::def::pin"></a>`def::pin` << [11_return/4_system::def::side](4_system.md#11_return/4_system::def::side), [11_return/5_measured::def::plane](5_measured.md#11_return/5_measured::def::plane), [6_literal/8_field::def::augmented](../6_literal/8_field.md#6_literal/8_field::def::augmented), [3_interfaces/1_model::def::cut](../3_interfaces/1_model.md#3_interfaces/1_model::def::cut), [3_interfaces/1_model::def::reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading)

**Definition (Actual and refined pins).**
Use the stationary case of a translation comparison with its original $\mathcal R,T^+,Q,I$ as in [side](4_system.md#11_return/4_system::def::side). A pin $\xi$ over $x\in I$ is the one of [augmented](../6_literal/8_field.md#6_literal/8_field::def::augmented). It retains the path with its designated children, the prescribed stationary whole maps and the linear part at each affine step in characteristic different from $p$. In characteristic $p$ the pin retains the child without an extra linear mark. Throughout, a stationary alphabet or whole map refers to the section bound in [cut](../3_interfaces/1_model.md#3_interfaces/1_model::def::cut).

Concretely one can take the marked maps to be transports to the indicated alphabets from specified source copies, retaining the source and its incidences as fixed names. Use all attained transports of the identity pins at all positions. Further motion acts by left composition at the destination. A map stabilizing $\xi$ fixes $x$ and has identity at each marked whole map or marked linear part at the destination. This last condition does not depend on the source identifications. For the algorithm the available maps are kept in their original groups. No enumeration of all these transports is necessary.

Write

$$
 \begin{aligned}
   U_x&=(T^+)_{\xi},\\
   J_x^+&=\{y\in I: |T^+y|/|U_xy|\ge 2^{\epsilon k}\},\\
   D_+&=\sum_{x\in I}D'[J_x^+] ,
 \end{aligned}
$$

with $\epsilon k=e_k=\lfloor c_A\alpha^2 k\rfloor$, using $c^\star_a=c_A$ sufficiently small as in [margins](1_sizes.md#11_return/1_sizes::lem::margins). This preserves the strict margin there and makes the orbit test an integer comparison after clearing the denominator. The star at $\xi$ is $J_x^+$.

A **refined pin** includes every whole stationary map needed to determine a qualifier or to read the current coefficient. Include each such map at its fixed parent with its predecessors. In the scalar evaluation case the actual covector belongs to the bare data. The pairing determines the coefficient transport. A refined stabilizer can be strictly smaller. In the star ratio use only $U_x$ for the original pin. No extra observation is imposed on $B$ or added to the literal equations.

---

<a id="11_return/7_decorated::lem::prefix"></a>`lem::prefix` << [def::pin](#11_return/7_decorated::def::pin), [3_interfaces/1_model::def::reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading), [11_return/1_sizes::def::residual](1_sizes.md#11_return/1_sizes::def::residual)

**Lemma (Original coverage and the order of marking).**

1. The stars are equivariant under the original envelope. Every original pin is fixed by $B$ and $D_+$ is invariant in $D'$.
2. The stabilizer in $\mathcal R$ of any one refined pin maps onto all of $Q$. So do the stabilizers of its prefixes in the order below.
3. Take any finite ordered tuple of refined pins whose **joint** stabilizer in $\mathcal R$ maps onto $Q$. The observations admit an order, one pin at a time, in which every prefix $t$ has $(T^+)_t$ subnormal in $T^+$. If a whole-map observation $\theta$ comes next, then $\theta(\mathcal R_t)=\theta((T^+)_t)$. If a bare point $y$ comes next, then $\mathcal R_t y=(T^+)_t y$.

**Proof.**

1. **The actual star.**
   The original joint narrowing on an addressed path gives a true image of that path with all its stated maps by [representation](../6_literal/8_field.md#6_literal/8_field::prop::representation). Before an opposite-characteristic child the linear map is determined by the higher and earlier path data. Thus the pin is carried by the shared action, which is identity on $B$, as checked in [pins](../6_literal/8_field.md#6_literal/8_field::lem::pins). Further, $gU_xg^{-1}=U_{gx}$ under a simultaneous transport $g$.
   This follows also in the model with fixed source names since left composition is free on bijections. Normality of $T^+$ in [public](4_system.md#11_return/4_system::lem::public) gives invariance of the ratio for $(gx,gy)$. The action on rows carries the corresponding supported spaces to each other, proving the sum assertion. This uses the original $T^+$ and all its original incidences.
2. **Full quotient before selecting a scalar.**
   Stationarity says $\mathcal R x=T^+x$. Thus for each $g\in\mathcal R$ a left correction in $T^+$ puts $g$ in $\mathcal R_x$ without changing its value in $Q$. In particular $\pi_b(\mathcal R_x)=Q$.

   In $\mathcal R_x$ impose the identity on the marked maps in parent order. A whole stationary map has the original stationary bound. At an opposite linear map use the retained dimension and [valuation](1_sizes.md#11_return/1_sizes::lem::valuation). Both bounds exclude every heavy factor of this original $Q$ by [margins](1_sizes.md#11_return/1_sizes::lem::margins), since each contains its field block. This exclusion persists on further stabilizers. An extra coefficient map uses a stationary action by [coefficients](../6_literal/7_state.md#6_literal/7_state::lem::coefficients).

   Every nontrivial quotient of $Q$ contains a heavy section by [retained](1_sizes.md#11_return/1_sizes::lem::retained). Thus each identity kernel still covers $Q$ by [minimal](1_sizes.md#11_return/1_sizes::lem::minimal). The bare data together with these maps give the full refined pin. Every prefix stabilizer contains this final stabilizer.
3. **Prefix order in the vertical group.**
   Concatenate the orders for the individual pins. Within each pin take parents before children, with any copied attachment and its preceding maps first. For the current pin we are already in the stabilizer of the completed pins. Every new observation restricts to this subgroup, also when the paths meet. By the original [roles](../3_interfaces/1_model.md#3_interfaces/1_model::def::roles) and part 3 of [coefficients](../6_literal/7_state.md#6_literal/7_state::lem::coefficients), the following list exhausts the steps.

   * A stationary alphabet uses the **whole** map at the fixed parent. Include the map determining a stationary qualifier before the qualifier itself. Its identity condition is a kernel. Any prescribed child or label then determined by this map has no additional condition.
   * At a top qualifier the vertical action is trivial on the prefix part of $T$ and hence is a $p$-group image of the prefix part of $T^+$. At a child of characteristic $p$ the prefix part of $T$ acts by translations. The extra quotient is still a $p$-group. The point stabilizer in either vertical image is subnormal since every subgroup of a finite $p$-group is subnormal. For the latter fact, in a finite $p$-group each proper subgroup is strictly contained in its normalizer, by counting its fixed cosets modulo $p$. Iterate the normalizer.
   * Before any other affine child fix its prescribed linear map by a kernel. The remaining action on that child is by translations. A point stabilizer is now the kernel of the displacement. This use of the linear map is essential for the subnormality assertion.

   Taking inverse images and concatenating the resulting chains gives subnormality in $T^+$. The stabilizer of every prefix contains the joint stabilizer and so maps onto $Q$. For two consecutive prefixes $t,t'$ this gives

   $$
       \pi_b(\mathcal R_{t'})=Q,\qquad
       \mathcal R_t=(T^+)_t\mathcal R_{t'} .
   $$

   At a whole-map step $\mathcal R_{t'}$ is the kernel of the new observation, giving equality of images. At a bare step it is a point stabilizer, giving equality of orbits at that point. $\blacksquare$

---

<a id="11_return/7_decorated::lem::singleton"></a>`lem::singleton` << [def::pin](#11_return/7_decorated::def::pin), [11_return/5_measured::def::plane](5_measured.md#11_return/5_measured::def::plane)

**Lemma (A Sylow correction for each prefix).**
Use the augmented choice in the measured action over any specified $L_q^0\le Q$ of [compatible](4_system.md#11_return/4_system::lem::compatible). Put $G^\sharp=\Pi^+L$ in the original preimage. Then

1. For any ordered tuple as in part 3 of [prefix](#11_return/7_decorated::lem::prefix), $G^\sharp$ preserves its simultaneous $\Pi^+$-orbit and the orbit of each prefix. This includes every single refined pin by part 2 of that lemma.
2. The Hall subgroup $A$ fixes all these pins, their original positions and their current coefficient spaces pointwise.

**Proof.**

1. **One correction at each step.**
   Take the concatenated list for the tuple. Induct from its empty prefix. For the current joint prefix $t$ put

   $$
     J=(G^\sharp)_t,\qquad P_t=J\cap\Pi^+,\qquad V_t=(T^+)_t .
   $$

   By induction each $g\in G^\sharp$ has the same effect on $t$ as some element of $\Pi^+$. Thus $G^\sharp=\Pi^+J$ and

   $$
          J/P_t\cong G^\sharp/\Pi^+\cong L/(L\cap\Pi^+).
   $$

   Every nontrivial quotient therefore contains the field simple section by [minimal](1_sizes.md#11_return/1_sizes::lem::minimal), so has order divisible by $p$. Also $P_t\in\operatorname{Syl}_p(V_t)$. Indeed $V_t$ is subnormal in $T^+$ by [prefix](#11_return/7_decorated::lem::prefix) and one can intersect a Sylow subgroup successively down the chain, using the index formula at each normal step.

   At a whole-map reading $\theta$ we have

   $$
        \theta(P_t)\triangleleft\theta(J)\le\theta(V_t)
   $$

   by normality of $\Pi^+$ in $G^\sharp$ and part 3 of [prefix](#11_return/7_decorated::lem::prefix). The image $\theta(P_t)$ is Sylow in $\theta(V_t)$. Thus $\theta(J)/\theta(P_t)$ has order prime to $p$ and is a quotient of $J/P_t$, so is trivial. This gives every needed whole-map correction in $P_t$.

   For a top qualifier or a child of characteristic $p$, the image of $V_t$ on the next operand is a $p$-group. Hence $P_t$ realizes that full image and its orbit contains the $J$-orbit by [prefix](#11_return/7_decorated::lem::prefix). For an affine child of different characteristic the preceding linear mark leaves only translations. These have order prime to $p$, so the translation image of $J$ is a $p'$-quotient of $J/P_t$ and is trivial. In every case left correction within $P_t$ fixes the next operand while keeping $t$ fixed. This proves the induction.
2. **The Hall subgroup.**
   Starting at the empty prefix of a single pin, assume $A\le J$. At a whole-map step $\theta(A)\le\theta(P_t)$, hence $\theta(A)=1$. At a top qualifier or a defining-characteristic child use $A\le T$ and the vertical $p$-image. At another child use the trivial translation image from part 1. Thus $A$ fixes every refined pin, including any additional stationary map used to read the coefficient.
   The action on the elementary local coefficient, including its designated central or isotypic subquotient, factors through that map. For an evaluation of a difference of shifts against a covector the value is fixed under the linear and contragredient transports together. These are precisely the possibilities in [coefficients](../6_literal/7_state.md#6_literal/7_state::lem::coefficients). $\blacksquare$

---

<a id="11_return/7_decorated::lem::pair"></a>`lem::pair` << [def::pin](#11_return/7_decorated::def::pin), [11_return/5_measured::def::plane](5_measured.md#11_return/5_measured::def::plane)

**Lemma (One map on a pair).**
Use $G^\sharp=\Pi^+L$ as in [singleton](#11_return/7_decorated::lem::singleton). Let $\xi$ lie over $x$. For $y\notin J_x^+$ choose actual refined pins $\widehat\xi,\widehat\eta$ extending $\xi$ and a pin at $y$, respectively.

1. The stabilizer in $\mathcal R$ of this entire pair maps onto $Q$.
2. The simultaneous $\Pi^+$-orbit of $(\widehat\xi,\widehat\eta)$ is preserved by $G^\sharp$.

**Proof.**

1. **Density on the original pair.**
   Start with $(\xi,y)$, using the original pin. The orbit ratio is

   $$
       \frac{|T^+\cdot(\xi,y)|}{|T^+\xi|\,|T^+ y|}
       =\frac{|U_xy|}{|T^+y|}
       >2^{-\epsilon k}.
   $$

   Here the equality is orbit and stabilizer counting, and the inequality is exactly $y\notin J_x^+$. The two marginal orbits are $\mathcal R$-invariant by [prefix](#11_return/7_decorated::lem::prefix) and stationarity. Since $T^+\triangleleft\mathcal R$, the translates of this orbit are equal or disjoint inside the same product. There are fewer than $2^{\epsilon k}$ distinct translates, permuted by $Q$.

   A field block of rank at least a quarter of the natural dimension in each original heavy factor acts trivially there by [margins](1_sizes.md#11_return/1_sizes::lem::margins). Its image in that perfect natural factor is noncentral, so its normal closure is the whole factor, also after central projection. These factors together generate $Q$. Thus the pair orbit is invariant and the pair stabilizer surjects onto $Q$. Add the remaining whole maps on $\xi,y$ in their actual order. The exclusions of [prefix](#11_return/7_decorated::lem::prefix) apply at each step, proving full coverage for the refined pair. The ratio used only $U_x$ of the actual pin. It was not recalculated after adding a map.
2. **Simultaneous Sylow correction.**
   By part 1 we may apply [singleton](#11_return/7_decorated::lem::singleton) to the tuple $(\widehat\xi,\widehat\eta)$. Read the first pin completely and then the second. Every correction used for the second lies in the stabilizer of the first. For $g\in G^\sharp$ this yields $u\in\Pi^+$ such that $ug$ fixes both refined pins. Thus $u^{-1}$ gives their prescribed images together. $\blacksquare$

---

<a id="11_return/7_decorated::rem::subnormal"></a>`rem::subnormal`

**Remark (Why use refined stabilizers).**
In [singleton](#11_return/7_decorated::lem::singleton) the Sylow intersection can fail for an arbitrary bare point stabilizer. In $\operatorname{Sym}(3)$ acting on three letters the Sylow $2$-subgroup $\langle(12)\rangle$ has trivial intersection with the stabilizer $\langle(23)\rangle$ of the first letter. In [pair](#11_return/7_decorated::lem::pair) one can add the necessary whole maps **after** the density calculation, since their kernels still cover $Q$ even at the pair.

---

<a id="11_return/7_decorated::lem::coefficients"></a>`lem::coefficients` << [def::pin](#11_return/7_decorated::def::pin), [11_return/5_measured::def::plane](5_measured.md#11_return/5_measured::def::plane)

**Lemma (Removing the Hall subgroup on this output).**

1. The simultaneous action of $C^+$ on the measured positions, their refined pins and their current coefficient spaces is the same as that of $\Pi^+$. All these actions descend to $\bar G=C^+L/A$ on restriction to $C^+L$. Moreover $\mathcal N=\mathcal M$, $d(K_0)=d(B)$ and $E=D'$.
2. The stabilizer of a refined pin in $\bar G$ covers $S_q$, and the stabilizer of a bare point has a $p$-group image on its coefficient. In particular its perfect terminal acts trivially there and on the dual.

**Proof.**

1. **Joint action.**
   Let $\beta$ be the joint action on the disjoint union of positions, pins and the underlying sets of the coefficient spaces, using the **linear** coefficient transports. By [singleton](#11_return/7_decorated::lem::singleton), $A$ acts trivially here. Put $N=\ker(\beta|_{\Pi^+})$. For $a\in A$ and $u\in\Pi^+$ we have

   $$
             (aua^{-1})N=uN .
   $$

   Each coset is therefore $A$-fixed. By [fixed](../3_interfaces/5_hall.md#3_interfaces/5_hall::lem::fixed) each has a representative in $C^+$, giving $\beta(\Pi^+)=\beta(C^+)$ on all these data together. The actions descend modulo $A$. Since $\mathcal M^A=\mathcal M$, [measure](5_measured.md#11_return/5_measured::lem::measure) gives $d(K_0)=d(B)$ and $E=D'$. The action of $A$ on the whole shared motion may still be nontrivial, so the intersection with $B$ was taken in the original group.
2. **Bare stabilizer.**
   An arbitrary scalar can be represented by $l\in L$. Use [singleton](#11_return/7_decorated::lem::singleton) and part 1 to take $c\in C^+$ with the same effect as $l$ on the chosen refined pin. Then $c^{-1}l$ still represents the scalar, because $C^+\le T^+$. This fixes the refined pin. Its stabilizer has trivial coefficient action by the included readings and the scalar pairing. Thus in the bare stabilizer the coefficient image comes entirely from the intersection with $P$, a $p$-group. A perfect subgroup has trivial image in a finite $p$-group. $\blacksquare$

---

<a id="11_return/7_decorated::thm::coverage"></a>`thm::coverage` << [def::pin](#11_return/7_decorated::def::pin), [11_return/5_measured::def::plane](5_measured.md#11_return/5_measured::def::plane), [9_flags/17_private::def::stationary](../9_flags/17_private.md#9_flags/17_private::def::stationary), [9_flags/18_pairs::def::coverage](../9_flags/18_pairs.md#9_flags/18_pairs::def::coverage)

**Theorem (Stationary positions and pair coverage).**
Use the stationary case and the **entire** augmented measured group over the specified $L_q^0$. Then $I$ with row coefficients $\mathcal M_y^*$ satisfies [stationary](../9_flags/17_private.md#9_flags/17_private::def::stationary) with moving count $m=O_A(M)$. The original pins and stars satisfy [coverage](../9_flags/18_pairs.md#9_flags/18_pairs::def::coverage). In particular

$$
  \pi(\bar G_\xi)=S_q,\qquad
  \pi(\bar G_\xi\cap\bar G_y)=S_q\quad(y\notin J_x^+,\ \xi\text{ over }x).
$$

This holds also when the measured action was requested at an earlier comparison over the projected image of a later field block from the same compact coordinate. Use the original comparison's stars and the requested field's rank and field size.

**Proof.**

At each $y$ the stabilizer covers by [coefficients](#11_return/7_decorated::lem::coefficients). In particular $\bar G y=Py$. The coefficient assertion there gives the fixed, hence thin, action on the perfect terminal. The moving count bound follows by [broad](2_labels.md#11_return/2_labels::lem::broad) applied at this high rank with no omission, using the original bare bounds of [rank](../6_literal/8_field.md#6_literal/8_field::lem::rank). The grades use the full kernel $P$ over $S_q$, including the scalar kernel contributed by $L$.

The pins project equivariantly onto $I$ by [prefix](#11_return/7_decorated::lem::prefix). Each stabilizer covers by the refined singleton assertion. For a prescribed pair as in the statement, represent a scalar by $l\in L$. By [pair](#11_return/7_decorated::lem::pair) choose one element of $\Pi^+$ giving the two images of $l$ on the refined pins. Use the joint image of [coefficients](#11_return/7_decorated::lem::coefficients) to replace that element by a member $c\in C^+$. The image of $c^{-1}l$ in $\bar G$ proves the second surjection.

The argument for the full old $Q$ took place before any choice of a later block. Its covering assertions restrict by inverse image to the entire original preimage over $L_q^0$, by [public](4_system.md#11_return/4_system::lem::public) and [compatible](4_system.md#11_return/4_system::lem::compatible). From there the Sylow and Hall choices can be made for this field. No assertion on an arbitrary subgroup of the measured action in place of the entire action is required. $\blacksquare$
