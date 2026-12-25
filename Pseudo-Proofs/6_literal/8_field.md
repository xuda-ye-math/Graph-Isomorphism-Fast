---
namespace: 6_literal/8_field
imports:
  - ../1_basics/10_residual.md
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../3_interfaces/1_model.md
  - ../3_interfaces/2_records.md
  - ../3_interfaces/3_paths.md
  - ../3_interfaces/4_products.md
  - ../3_interfaces/6_contracts.md
  - 2_affine.md
  - 3_packets.md
  - 7_state.md
---

# The pre-merge field entrance

At a pure translation the selector procedure of [HJ](../references.md#references::ref::HJ) uses a large classical section of the compact coordinate. It detects how that section moves certain classes of slots and chooses sublists accordingly. A whole sublist is tested by one witness. The eventual gain depends on the span of the dual tests available in this way, so all directions and stabilizers must be taken **before** asking for the new zeros.

We give the detector and the comparisons on their actual domains. We formulate the additional width and termination conclusions as a contract for the field argument.

---

<a id="6_literal/8_field::def::entrance"></a>`def::entrance` << [6_literal/7_state::def::history](7_state.md#6_literal/7_state::def::history), [3_interfaces/1_model::def::system](../3_interfaces/1_model.md#3_interfaces/1_model::def::system), [3_interfaces/1_model::def::task](../3_interfaces/1_model.md#3_interfaces/1_model::def::task), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts)

**Definition (Original entrance to a field calculation).**
Use the literal case for sufficiently large $x$ with effective cutoffs and $\log k\ge c_* x^4$ for a sufficiently large constant $c_*$. The affine comparison on the active unreplicated list $I$ has characteristic $p$, summands $\mathcal M_y$, and actual action $(m,d)$ on $\mathcal M=\bigoplus_{y\in I}\mathcal M_y$. We write $\sigma$ for the whole shared reading $h$ when a matrix rank is also being specified. Take the original true group and its narrowed envelope, separately on the two homogeneous sides, with

$$
   G\le C_{\rm in}\times L_{\rm top},\qquad
   \nu:\Gamma^\circ\to G,\qquad
   T=\ker\nu,\quad V=\ker(\nu|_\Gamma),\quad
   B=\ker\sigma,\quad A_0=B\cap V .
$$

Here $C_{\rm in}$ is the original compact coordinate, and $G$ is the current attained joint top. By *unreplicated* we mean that each slot is counted at its original occurrence in this comparison, before copying the family for different selectors. The original shared identity fixes the positions. At a pure translation $m(B)=1$. Set

$$
               D=d(A_0)^\perp,\qquad D'=d(B)^\perp .
$$

A *row* is a linear functional on the full sum. For a sublist $Y\subseteq I$ use

$$
       D'[Y]=\{\varphi\in D':\varphi|_{\mathcal M_y}=0
                                 \text{ for every } y\notin Y\}.
$$

By [eliminate](../3_interfaces/4_products.md#3_interfaces/4_products::lem::eliminate), these are exactly the dual tests from projecting a zero requirement on $Y$ through the common shared movement. A related entrance used only for the ordered return allows $m(A_0)=1$ and $m(B)$ nilpotent of order prime to $p$, taking $D'=d(B\cap\ker m)^\perp$ as in [coprime](3_packets.md#6_literal/3_packets::prop::coprime).

Write $C$ for the actual compact projection of $G$. Use the heavy cutoff

$$
                         \tau=C_{\rm test}\alpha^2 k^2 .
$$

Let $R$ be the characteristic perfect defining-$p$ part of the heavy residual in $C$, $Z=O_p(R)$ and $Q=R/Z$, using [cut](../1_basics/10_residual.md#1_basics/10_residual::def::cut) at $\theta=C_{\rm test}\alpha^2$. Put

$$
           \mathcal R=\nu^{-1}(R\times1),\qquad
           T^+=\nu^{-1}(Z\times1)
$$

in the envelope. Intersect with $\Gamma$ when taking these preimages on the true group. All positions, groups, designated maps and the two row spaces here are those **before** merging any new selected zero conditions. The field choices below are for a pure translation.

---

<a id="6_literal/8_field::lem::detector"></a>`lem::detector` << [def::entrance](#6_literal/8_field::def::entrance), [1_basics/1_model::def::sections](../1_basics/1_model.md#1_basics/1_model::def::sections)

**Lemma (Computing the three alternatives).**
One has $R\times1\le G$ and the actual map $\mathcal R\to Q$ is onto with kernel $T^+$. These preimages are normal and their true versions are onto the same top groups. One can determine, equivariantly, which of the following holds.

* $R=1$.
* $R\ne1$ and $Q$ moves the set $I/T^+$ of orbits.
* $R\ne1$ and $Q$ fixes that set pointwise.

The third case is called stationary **on these classes**. There can still be motion within an individual class. This use of stationary is separate from the section bound on an alphabet in [cut](../3_interfaces/1_model.md#3_interfaces/1_model::def::cut). Computation of these data costs $2^{\operatorname{poly}_a(x)k}$ times a polynomial in the explicit input.

**Proof.**

The actual compact coordinate has log order at most a fixed polynomial in $x$ times $k^2$. Apply [residual](../1_basics/10_residual.md#1_basics/10_residual::thm::residual) to that projection. The second projection has no nonalternating simple section above the heavy cutoff by [vertical](7_state.md#6_literal/7_state::lem::vertical).

Put $C_0=\{c\in C:(c,1)\in G\}\triangleleft C$. The second projection maps onto $C/C_0$ by sending a value to the first-coordinate coset of any lift. Thus $C/C_0$ has permitted factors. By the definition of the heavy residual in [support](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::support), $C_0$ contains that entire residual, in particular $R$. The characteristic constructions give normal preimages. Both groups have the same attained top by [boundary](7_state.md#6_literal/7_state::prop::boundary), giving the two surjections.

Compute $T^+$-orbits on the actual list and check the induced generators of $\mathcal R$. For $g\in\mathcal R$ its class $\bar g\in Q$ acts by

$$
                  \bar g(T^+y)=T^+(g y).
$$

Normality makes the rule independent of the representative $y$, and the kernel $T^+$ of $\mathcal R\to Q$ acts trivially on the class set. The construction commutes with true transports, and when no cross is available the two sides are handled separately. The group operations after the residual construction are polynomial by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). $\blacksquare$

---

<a id="6_literal/8_field::def::marked"></a>`def::marked` << [def::entrance](#6_literal/8_field::def::entrance), [1_basics/1_model::def::sections](../1_basics/1_model.md#1_basics/1_model::def::sections)

**Definition (Ordered words in the moving case).**
Only in the moving case split into cosets fixing the individual simple factors of $Q/Z(Q)$ and acting by inners on each. Transport the comparison in a branch by its actual representative. The candidate subgroup then acts on the natural charts by the corresponding inner action. In each branch solve the complete original zero comparison before undoing its representative and merging the answers.

Take the perfect natural matrix factors mapping onto $Q$. For each factor indexed by $\nu$ here, use projective points of its natural space and projective points of its dual. Use the actual matrix field, including in the unitary case. In even symplectic type include the alphabet of quadratic refinements of the alternating form. Let $e$ count the symplectic factors in even characteristic for which a refinement is required. Fix a bound $B_s$ at the present original shared height $s$. A word $F$ specifies $r_\nu\ge0$ ordered point and dual-point pairs in each factor, and one refinement in each required factor, with

$$
                        2\sum_\nu r_\nu+e\le B_s .
$$

Use every such choice including repetitions, with retained order, lengths and types. The coordinates of a pair can be chosen independently. The words are top selectors. They are carried by the actual action of the common compact coordinate in this branch. Write $Q_F$ for the full stabilizer of the word in $Q$. The selected occurrences and row sum are

$$
    J_F=\{y\in I:Q_F^\infty\text{ fixes }T^+y\},\qquad
    D_+=\sum_F D'[J_F].
$$

The group $Q_F^\infty$ is the stable derived term. For a given word and its destination use the literal comparison over that prescribed move, before testing the selected zeros. In particular the top kernel $T$ is still available there.

---

<a id="6_literal/8_field::def::augmented"></a>`def::augmented` << [def::entrance](#6_literal/8_field::def::entrance), [3_interfaces/1_model::def::roles](../3_interfaces/1_model.md#3_interfaces/1_model::def::roles), [3_interfaces/1_model::def::reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading)

**Definition (Actual pins in the stationary case).**
In this definition $x$ indexes a bare active address in $I$. Use each such address. Its pin $x^*$ retains that address with its indicated paths, every required stationary whole path map and the linear map at each affine step of characteristic different from $p$ before its child. The bare address supplies the actual children and its original qualifiers. In characteristic $p$ retain the child. There is no additional requirement fixing the linear matrix in that characteristic.

A marking at an address can be represented by actual transports of the indicated maps from specified source copies. Motion at the destination composes on the left. Its stabilizer fixes the bare data and is identity on those marked maps. Use

$$
 \begin{aligned}
    L_x^+&=(T^+)_{x^*},\\
    e_k&=\lfloor c^\star_a\alpha^2 k\rfloor ,\\
    J_x^+&=\{y\in I: |T^+y|\ge 2^{e_k}|L_x^+ y|\},\\
    D_+&=\sum_{x\in I}D'[J_x^+] .
 \end{aligned}
$$

Choose $c^\star_a>0$ fixed rational and sufficiently small, with $e_k$ computed exactly. Thus the star $J_x^+$ consists of slots whose orbit size drops by a factor at least $2^{e_k}$ when the marked address is fixed. The calculation uses the whole $T^+$ and the original pin. A refinement used to prove a comparison of pair actions does not replace $L_x^+$ in this criterion.

At a child with prescribed bare move $x\to x'$ retain the indicated stationary whole maps as additional higher coordinates. Use the whole old $\sigma$, including the actual source and destination of the anchor, as common movement. Each linear reading in a characteristic different from $p$ is called an *opposite* linear reading. These readings are determined by the prescribed bare move and the higher coordinates. A newly selected subset is a literal call on its entering maps. It does not retain any proof-only refinement of the pin.

---

<a id="6_literal/8_field::lem::pins"></a>`lem::pins` << [def::entrance](#6_literal/8_field::def::entrance), [def::marked](#6_literal/8_field::def::marked), [def::augmented](#6_literal/8_field::def::augmented), [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint)

**Lemma (Actual actions at the subset comparisons).**
The subset prescriptions are equivariant in the given domains. At each child the added pin transports are determined by the stipulated $\sigma$, and the kernel at $\sigma=1$ is still $B$ in the literal entering comparison. In an augmented child, with the bare move fixed, the extra stationary maps and the original top suffice as higher coordinates. Both kinds of subset tests can be formed on actual generators without enumerating whole alphabet maps.

**Proof.**

An inner action uses the identified element modulo the center of $Q$. Its action on the projective points and duals is independent of central scalar choices, and the even symplectic group has trivial center in the natural action. Conjugating a word stabilizer conjugates its stable derived group. The $T^+$-classes are transported because $T^+$ is normal. Thus the word and its selected slots are equivariant inside the branch. Its prescription belongs to the top, already included in $\sigma$.

An augmented pin uses actual shared paths. At fixed source and destination, read them in ancestor order. At a stationary step the actual map is the stipulated projection on its original alphabet. At a synchronized affine step the linear part is given by the top and the preceding data. With one real child image the whole shift follows. In the original interpretation one can also recover the old linear map by

$$
                       L=(a')^{-1}\ell_{g,I_0,j}a
$$

from the displayed source and target tags $a,a'$ and the higher prescription in [paths](../3_interfaces/3_paths.md#3_interfaces/3_paths::lem::paths), writing $I_0$ for the old orbit of parents. A second role of the current slot follows the same rule on its designated path. An immediate sibling is moved through the higher action. Coefficient and incidence qualifications used here are the ones described in [coefficients](7_state.md#6_literal/7_state::lem::coefficients).

Consequently the opposite linear parts are functions of the retained higher coordinates and the prescribed bare move. At an actual fixed role they are homomorphisms after the preceding readings are fixed. We do not append free linear choices to the stationary domain.

The stabilizer of the indicated whole maps at a fixed $x$ is independent of the initial chart bijections used for the marking. A genuine transport conjugates it to the corresponding subgroup at $x'$. This gives equivariance of the ratio criterion. Both kinds of pin are determined by $\sigma$ and $B$ fixes them. The entering child uses the literal envelope without any new ordered conditions, at the prescribed move. On a homogeneous side let $P$ be its group and $\zeta$ the indicated pin. Then

$$
                  \ker(\sigma|_P)=B\cap P=B,
$$

since every element of $B$ fixes $\zeta$ with all its indicated readings. Thus $B$ is its full kernel over the old $\sigma$. This assertion is made before its own zero test.

Compute the stabilizers by orbit and kernel operations on the actual covered group. For a word take successive letter stabilizers in $\mathcal R$, giving a group onto $Q_F$. Iterate the derived subgroup operation until the order stops decreasing. Each step maps onto the corresponding derived subgroup downstairs, so the resulting group induces the action of $Q_F^\infty$ on the classes.

At an augmented anchor use the bare stabilizer and then the designated whole-map kernels at fixed positions, including linear kernels as in [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). The two orbit sizes in the criterion are computed on the original positions. There is no loop over all affine matrices or all stationary permutations. $\blacksquare$

---

<a id="6_literal/8_field::prop::representation"></a>`prop::representation` << [def::entrance](#6_literal/8_field::def::entrance), [def::marked](#6_literal/8_field::def::marked), [def::augmented](#6_literal/8_field::def::augmented), [6_literal/7_state::def::history](7_state.md#6_literal/7_state::def::history), [3_interfaces/4_products::def::prezero](../3_interfaces/4_products.md#3_interfaces/4_products::def::prezero), [3_interfaces/4_products::def::exterior](../3_interfaces/4_products.md#3_interfaces/4_products::def::exterior)

**Proposition (Actual public image before the new zeros).**
Use only the marked and augmented choices above for earlier field comparisons, with the length prescribed at their original height. At every entered comparison with the preceding operations completed, one can keep a joint representation of the public and earlier data with the following properties. It can be used on either homogeneous side and in the original system when a later comparison uses an earlier field calculation.

1. Its joint public image agrees with the literal envelope. For the true group the corresponding image agrees separately. Public data here include $\nu,\sigma$, all active occurrences with their true paths and indicated local maps, all exterior maps still used, and the actual pair $(m,d)$. The joint public images still agree on restricting to top or shared identity, to the preimages of $R\times1$ or $Z\times1$, and to the indicated pin stabilizers. The private kernels can differ.
2. At an earlier completed family of marked choices one can use an entire pre-zero system with the affine displacements modulo its whole private images. An earlier completed augmented family keeps its actual literal children with their original selected zero equations. Ordered affine conditions omitted in the envelope stay on their original true reference for their separate computation.
3. Every earlier attachment retains the common original compact value. An older marked letter is transported through that same value in the chart of the branch where it was used. A previous additional higher motion is retained as specified readings on its actual attachment. At compact identity the old marked letters are fixed, even when their physical attachments move. All necessary earlier projections use the actual earlier preimages, including each prescribed antecedent action.

**Proof.**

1. **Common restrictions.**
   Start on the original synchronized letters. Keep the actual top and all designated readings by [boundary](7_state.md#6_literal/7_state::prop::boundary). At each new product make the exterior include every observation used subsequently. In particular, before the common motion has been attained, each immediate child has its own exterior value for the as yet separate readings. Give the designated old observations on the reference to their true projection, retaining their placeholders and successively attained domains even in the presentation where the ordered point tests are omitted.

   Substitution of a completed child with identical entire exterior image is valid by [independence](../3_interfaces/4_products.md#3_interfaces/4_products::lem::independence). It survives a later test on that exterior, and then another projection or product. Iterate in creation order. Include the current raw slot operands and original action, so that the projected pair $(m,d)$ is unchanged. Every inverse image or prescribed equality in the assertion is a restriction on this one joint image.

   For example let $H_1,H_2$ be the envelope and a replacement, and write $\Phi_i:H_i\to U$ for the joint projection, with the same attained image $U$. For any subgroup $U_0\le U$ and an observation $\psi$ on $U$,

   $$
       (\psi\Phi_1)(\Phi_1^{-1}U_0)=\psi(U_0)
                        =(\psi\Phi_2)(\Phi_2^{-1}U_0).
   $$

   To measure a second orbit with a pin at the first position, take $U_0$ to be the subgroup giving identity on the first decorated reading and use the second action for $\psi$. The same reasoning applies on the true system after its predecessor conditions, without equating the true and envelope joint images.

2. **Two kinds of completion.**
   Use [suffix](../3_interfaces/4_products.md#3_interfaces/4_products::lem::suffix) at a completed prefix. At a prescribed common exterior the successful family requires its actual earlier conditions and one lift per eligible choice, each lift satisfying the whole selected zero test. The marked comparisons in [marked](#6_literal/8_field::def::marked) use the same pre-zero input with their label prescribed by the exterior. They have no other private pin.

   For a fixed comparison type and attachment, [eliminate](../3_interfaces/4_products.md#3_interfaces/4_products::lem::eliminate) and [private](../3_interfaces/4_products.md#3_interfaces/4_products::lem::private) therefore permit one arbitrary pre-zero lift with all the corresponding projected affine equations. Its private kernel is taken on all exterior data. If the attachment includes several systems tied at birth, keep the joint system. Distinct conditions before zero give distinct types. All copies in a transported family keep their actual attachment action.

   The explicit comparison of a selected subset may itself have used restricted subproblems. Only its original exact selected zero test and original preimages are returned. An uncompleted comparison carries no certificate from an unfinished subset test. For an earlier augmented family the children with their actual $J_x^+$ and the corresponding whole tests remain. The old anchors are transported across attachments. No new star is defined by applying a later subgroup to their old slots.

   Thus at a marked completion every map of the envelope already has the required earlier whole boundary, including the existence of compatible lifts. The existence follows from the retained product. It need not follow from any list of its separate single and pair projections. The ordered tests on the one true reference use [boundary](7_state.md#6_literal/7_state::prop::boundary) on their original observations. The extra pre-zero origins in this representation do not enter their ordered calculation.

3. **The transported coordinates.**
   At each prefix the attained higher action is common before the longer motions are identified. It includes $C_{\rm in}$ on all the references. A restriction, adding a projected pin, or taking an earlier preimage leaves this common coordinate unchanged.

   At an older marked comparison the controlling quotient and natural alphabet are those of the compact projection in the corresponding branch. They are read from the common compact value, including a transport of the original branch charts when needed. At identity that value gives the identity letter move. Older word choices are never fresh independent permutations on the copies.

   A temporary split on outer actions is closed only after the zero equations and true preimages on the entering comparison have been returned. It therefore introduces no new outer label on a later literal problem. Within an open split the actual branch designation is still present.

   Any projection used while the original problem is open retains its higher coordinates or the very observations giving them, as in [boundary](7_state.md#6_literal/7_state::prop::boundary). For a later compatible computation take the preimage over these projections while all required readings are present. The system of the earlier comparison before its zeros, the selection there and its actual top are thereby available on their original domains. $\blacksquare$

---

<a id="6_literal/8_field::lem::rank"></a>`lem::rank` << [def::entrance](#6_literal/8_field::def::entrance), [def::marked](#6_literal/8_field::def::marked), [def::augmented](#6_literal/8_field::def::augmented), [6_literal/7_state::def::history](7_state.md#6_literal/7_state::def::history), [3_interfaces/2_records::def::packet](../3_interfaces/2_records.md#3_interfaces/2_records::def::packet)

**Lemma (Original positions, dimensions and earlier letters).**
Let $H=O_a(\sqrt x)$ bound the height of the original frozen family. In the comparison of [entrance](#6_literal/8_field::def::entrance) the following are estimates on one family at a time. For a union of higher alphabets or a union of several families use the live-domain conditions of [retained](7_state.md#6_literal/7_state::lem::retained).

1. The number of active unreplicated positions is $2^{O_a(k)}$. In particular the log orbit of each such position under the entire entering group or a later permitted subgroup is $O_a(k)$. The log dimensions $\log(2+\dim\mathcal M)$ and those of all original affine grade subquotients are $O_a(k)$.
2. A heavy factor, at its actual entrance, has natural matrix dimension $d$ and matrix field of order $q$ with

   $$
       d\log q=O_a(k),\qquad d^2\log q>C_{\rm test}\alpha^2 k^2 .
   $$

   Thus $z=\log(2q)=O_a(x)$, $d=\Omega_a(k/x)$, and at any rank $h\ge d/4$

   $$
        w=1+\frac{k}{h\log q}=O_a(\sqrt{x/z}),\qquad
        (1+H)w=O_a(x/\sqrt z).
   $$

   Every individual earlier marker alphabet, including its transported type, has log size $O_a(k)$.
3. Conditional on the preceding actual bare attachments of a copied system, a fresh active role there has at most $2^{O_a(k)}$ destinations. This bound also applies to the bounded original operands at one local test, with all their indicated maps as readings. The unselected pre-zero system at a completed marked attachment uses these bounds before any of its word values is fixed.

**Proof.**

1. **One active family.**
   By [cost](../3_interfaces/3_paths.md#3_interfaces/3_paths::lem::cost) the frozen paths and genuine direction covectors have retained degree. The active roles, their pairs, and all displayed coefficient lists have the required bound by [retained](7_state.md#6_literal/7_state::lem::retained). A grade from a chief factor has dimension at most the log order of the actual terminal tuple group at shared identity, at most a fixed power of the endpoint degrees.

   A shift evaluation has one scalar per indicated covector. Passing to subquotients and affine fibers in [affine_return](2_affine.md#6_literal/2_affine::prop::affine_return) cannot increase dimension. A direct sum over the active retained list gives the estimate. Part 1 of [retained](7_state.md#6_literal/7_state::lem::retained) bounds one such list using the original family alone.

   Its argument involves no count of the live prescribed positions in all the higher alphabets or the number of older families still present. Thus the one-family estimates here hold already along an initial segment of subset calls before bounding that number. Orbit size is at most the original number of available positions, regardless of the number of projections of the maps at those positions.

2. **One factor.**
   Apply [large](../1_basics/10_residual.md#1_basics/10_residual::lem::large) in the compact action to obtain the degree bound, using the actual matrix field for all types. The order of the full linear group is less than $q^{d^2}$. The two inequalities give

   $$
       \log q=\frac{(d\log q)^2}{d^2\log q}=O_a(x),\qquad
       d=\frac{d^2\log q}{d\log q}=\Omega_a(k/x).
   $$

   Multiplying the lower bound on $d^2\log q$ by $\log q$ gives $h\log q=\Omega_a(k\sqrt{z/x})$. Since $z=O_a(x)$ this gives the two bounds as stated. Each individual projective or dual alphabet has size at most $q^d$. In even symplectic type two quadratic refinements differ by a form with polar form zero.

   It is the sum of its values on basis vectors times the squared coordinates. There are at most $q^d$ choices. The factor count is polynomial in $x$ by [residual](../1_basics/10_residual.md#1_basics/10_residual::thm::residual). This also proves the single-letter estimates for a stored older alphabet, using its own degree bound at birth.

3. **Actual bare data.**
   A position specifies a path endpoint with its ancestors and a bounded number of additional qualifiers or endpoints by [retained](7_state.md#6_literal/7_state::lem::retained). A stationary map uses its own alphabet. At a synchronized affine step needing a separate child the source and destination of one actual child suffice. Even if the intervening affine children on one path are listed, their direction log sizes sum to $O_a(k)$ by [commutant](../3_interfaces/3_paths.md#3_interfaces/3_paths::lem::commutant). The same estimate holds with the tag factors.

   An additional opposite linear reading at a prescribed parent adds no independently moving child. A required qualifier at a stationary action is determined after fixing its actual whole map. A qualifier through the higher action is fixed at top identity. The packet occurrences and incidence names follow [coefficients](7_state.md#6_literal/7_state::lem::coefficients). In particular no unrestricted point stabilizer in a new auxiliary permutation group is introduced as a decorated role.

   An original bounded clause is a bounded collection of such descriptors. For a long addressed input it is the actual tuple position with its individual links as in [entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry). New tests of a shared map compare its real displayed positions. A copy that still has a prescribed position has one destination for that position conditional on its attachment. An immediate released sibling has one retained label. An old whole-map reading is evaluated at its original address and is never indexed by its possible values.

   In the marked replacement of [representation](#6_literal/8_field::prop::representation) the pre-zero comparison is independent of which of its available words supplies the slot selector. After forgetting that word the bare action still exists on all the original positions of this comparison. The stipulated incidence merely selects uses of its records. Thus the preceding bounds on the bare actions hold before fixing a word. The same estimates hold on transported data or on restricting to a subgroup, by using the original lists. $\blacksquare$

---

<a id="6_literal/8_field::lem::supply"></a>`lem::supply` << [def::entrance](#6_literal/8_field::def::entrance), [3_interfaces/1_model::def::entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry), [3_interfaces/1_model::def::cut](../3_interfaces/1_model.md#3_interfaces/1_model::def::cut)

**Lemma (Numerical allowances at the initial entrance).**
The initial normalized presentation bounds and tag choices admit a common allowance $E_0$ with $\log(2+E_0)=O_a(x^4)$. The same bound accommodates the following numerical populations and fixed powers and products thereof. At $z=\log(2q)$ use $M=(1+H)w$ of [rank](#6_literal/8_field::lem::rank).

* Matrices on at most $O_a((1+M)^3)$ by $O_a(1+M)$ entries over the field of order $q$.
* A population $b_\circ^{O_a(1+H)}$ with $\log(2+b_\circ)=O_a(x^2)$.

This allowance counts initial numerical data. The positions of an orbit and long ordered lists from a previous calculation have their own bounds.

**Proof.**

The entering normalized coefficients are bounded by $O_a(2^{x^4})$ including [low_cover](../3_interfaces/1_model.md#3_interfaces/1_model::lem::low_cover). For the tag groups $M_i$ along any one path, [commutant](../3_interfaces/3_paths.md#3_interfaces/3_paths::lem::commutant) gives $\sum_i\log|M_i|=O_a(u^{-2})$. In fixed charts their actions have the form $a\mapsto\ell a L^{-1}$, a conjugation and a translation in the tag group.

A group of order $m$ can be generated by at most $\log m$ elements by successive strict extensions. Thus its automorphism group has log order at most $(\log m)^2$. Even counting all those possibilities gives a total logarithm $O_a(u^{-2}+u^{-4})$. This is $O_a(x^2)$ on the original literal path. The separate fine calculation has $u=1/x$ and a bound $O_a(x^4)$.

The field matrix count has logarithm $O_a((1+M)^4 z)=O_a(x^4)$. This includes a measurement over a prime field when $q=p$. The last population has logarithm $O_a(x^{5/2})$. Taking fixed products and powers, sums of at most $2^{O_a(x^4)}$ such quantities and maxima preserves the required log bound. The rank for starting a fresh supported calculation is a separate scale condition. $\blacksquare$

---

<a id="6_literal/8_field::def::field_output"></a>`def::field_output` << [def::entrance](#6_literal/8_field::def::entrance), [def::marked](#6_literal/8_field::def::marked), [def::augmented](#6_literal/8_field::def::augmented), [6_literal/2_affine::def::return](2_affine.md#6_literal/2_affine::def::return), [3_interfaces/6_contracts::def::support](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::support)

**Definition (Required field conclusions for the literal algorithm).**
The **field output** below is a contract on the actual histories of [history](7_state.md#6_literal/7_state::def::history), before the new zeros and for later uses of those histories. Use a fixed original height cap $H_*=O_a(\sqrt x)$ including the indicated padding. For constants $A_0^{\rm len},A_1^{\rm len}$ independent of $x,k$, use

$$
 Y_x=\lceil\sqrt{x^7}\rceil,\qquad
 \ell_s=A_0^{\rm len} x^4
              + A_1^{\rm len}(H_*-s)Y_x,\qquad B_s=2^{\ell_s}.
$$

Use both homogeneous sides and the actual transported restrictions for the cross. The assertions are required at the common floor $\log k\ge c_*x^4$ with $c_*$ chosen after the constants. We index the length allowance $B_s$ by the original shared height. A decrease of the height by one increases its log allowance by $A_1^{\rm len}Y_x$. The following outputs suffice.

1. **Subsets.** Use [detector](#6_literal/8_field::lem::detector). For $R=1$ take $D_+=0$, with no subset comparison. In the moving case the split of [marked](#6_literal/8_field::def::marked) preserves the stated pre-zero kernels, and its full lists of length through $B_s$ give $D_+=D'$ in every branch.

   In the stationary case use the actual $J_x^+$ of [augmented](#6_literal/8_field::def::augmented) and their sum $D_+$. The entire selected sublist of one selector uses one literal lift. It is enough to compute these subsets and their supported annihilators on the original groups. The analytic lifts used to prove the conclusions need not be enumerated.
2. **Continuations.** Each subset comparison is on the original literal system with the stipulated selector and its genuine pins, retaining the old shared movement and top. The same-height chain of nonempty successive selections before the new zeros has length $O_a(\alpha^{-2})$.

   The local index and prefix count has logarithm $O_a(k(1+B_s))$, with an additional outer log count $\operatorname{poly}_a(x)\log(2+k)$ in the moving case. Apart from the stated comparisons, the operations at one such entrance have cost at most $2^{\operatorname{poly}_a(2+x+B_0)k\log(2+k)}$ times a fixed polynomial in its explicit input.
3. **Ordered and stationary directions.** At a pure entrance the affine return uses the dual $D/D_+$ computed with the original $D,D'$ and the original selected sum. Its submodule $D'/D_+$ is zero in the moving case. In the stationary case require the support bound $B_s$ on this submodule in the indicated measurement and the actual compatible later measurements.

   For $R=1$ no heavy defining-$p$ factor occurs in a further compact restriction at the same cut. In all cases require the ordered support bound $B_0$ for $D/D'$, also at an entrance with prime-to-$p$ ambiguity using its original $D'$. The required conclusion on the combined direction and all its tested restrictions and subquotients is [support](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::support) with bound $B_0$.
4. **Common lifts.** The support tests are per heavy defining-$p$ factor of the compact projection of an actual tested subgroup, using a special linear block in its natural field of rank at least a quarter of the natural dimension and the nested prime block. For a pure translation use one simultaneous prime cycle lift on the whole exact sequence in [eliminate](../3_interfaces/4_products.md#3_interfaces/4_products::lem::eliminate).

   In the actual preserving preimage take a lift of $\operatorname{SL}_h(q)$ and inside it a lift of $\operatorname{SL}_h(p)$ on the same axes. Pair the latter action on the returned dual with its prime projection, requiring a $p$-group kernel in this paired image over $\operatorname{SL}_h(p)$. The coprime packet uses only its original $D/D^\prime$. At an earlier true reference use the preimage through its own predecessors. At a completed product use the whole retained exterior. No hypothesis asserts that an arbitrary prechosen lift of a prime-only chart extends to the full field.

All support statements concern directions at their original grades or on their actual restrictions. In particular the pure and coprime-packet occurrences of $D'$ cannot be interchanged. This contract is separate from the algorithm computing an affine answer using that support.
