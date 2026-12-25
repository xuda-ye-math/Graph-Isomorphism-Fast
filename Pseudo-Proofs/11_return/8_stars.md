---
namespace: 11_return/8_stars
imports:
  - ../1_basics/2_groups.md
  - ../3_interfaces/4_products.md
  - ../6_literal/8_field.md
  - ../9_flags/17_private.md
  - ../9_flags/18_pairs.md
  - ../9_flags/5_cycles.md
  - 1_sizes.md
  - 3_lift.md
  - 4_system.md
  - 5_measured.md
  - 6_marked.md
  - 7_decorated.md
---

# Width of the stationary return and progress of both subset operations

The stationary step of [HJ](../references.md#references::ref::HJ) leaves the quotient $D'/D_+$ after the equations supported on the stars have been tested. We bound its width first on the measured group, then on the actual lift used by a later comparison. Throughout, the star test uses the original $T^+$-orbits. A new field changes the group measuring the quotient, while its numerator and denominator stay fixed.

We also count successive subset calls. A stationary selection shrinks the vertical orbit of every surviving position. A marked selection makes the two orbit sizes used in that count agree.

---

<a id="11_return/8_stars::thm::augmented"></a>`thm::augmented` << [11_return/7_decorated::def::pin](7_decorated.md#11_return/7_decorated::def::pin), [11_return/5_measured::def::query](5_measured.md#11_return/5_measured::def::query), [9_flags/17_private::def::heredity](../9_flags/17_private.md#9_flags/17_private::def::heredity), [9_flags/5_cycles::def::width](../9_flags/5_cycles.md#9_flags/5_cycles::def::width)

**Theorem (The quotient by the original stars).**
Suppose the hereditary row conclusion holds on the augmented measured action at the requested high field, with paired allowance $a$ and floor $D_0$. With $m=O_A(M)$ as in [coverage](7_decorated.md#11_return/7_decorated::thm::coverage), there is a factor $F\ge1$ with

$$
           \log F=O_A((m+1)\log(2q(m+2)))=O_A(x^{3/2})
$$

such that the measured module

$$
               V_{\rm aug}=D'/D_+
$$

has disjoint cycle width at most $F(1+a)$ when $h\ge F(1+a+D_0)$. The rank condition holds at the common floor for installed allowances. The conclusion also holds at a later compatible measurement of this exact quotient.

**Proof.**

The original envelope preserves $D_+$ by [prefix](7_decorated.md#11_return/7_decorated::lem::prefix) and $D'$ by [public](4_system.md#11_return/4_system::lem::public). On the augmented group [coefficients](7_decorated.md#11_return/7_decorated::lem::coefficients) gives $E=D'$. Each position has a pin and all its pins give the same star. Thus the quotient tested in [star_width](../9_flags/18_pairs.md#9_flags/18_pairs::thm::star_width) is exactly

$$
     E\bigg/\sum_\xi E[J_{x(\xi)}^+]
           = D'\bigg/\sum_{x\in I} D'[J_x^+]=D'/D_+,
$$

where $x(\xi)$ is the underlying bare position.

For any supported subgroup and invariant support in [heredity](../9_flags/17_private.md#9_flags/17_private::def::heredity), impose zeros off this support in [query](5_measured.md#11_return/5_measured::def::query). The fixing subgroup for each term works at all its occupied positions. A paired frame of rank $a$ has total signed size $2a$, so we obtain the required signed allowance $2a$ with unchanged relative floor $D_0$.

The full augmented group and these pins satisfy the hypotheses on positions and pairs by [coverage](7_decorated.md#11_return/7_decorated::thm::coverage). Apply [star_width](../9_flags/18_pairs.md#9_flags/18_pairs::thm::star_width), absorbing the constant in the signed allowance in $F$. Its logarithm has the stated size by [margins](1_sizes.md#11_return/1_sizes::lem::margins). Increase the common floor constant until $F(1+a)\le k^{1/10}$. Since $D_0\le k^{3/4}$ we have $FD_0\le k^{1/10+3/4}=o(h)$, giving the rank condition.

For a later compatible calculation, take its projected $L_q^0$ in the old $Q$. Use the full earlier preimage over $L_q^0$ to make the new augmented measurement, with the row conclusion for this group. The coverage statement applies with the new field parameters and original stars. This gives the same proof even if the field of the scalar changes. $\blacksquare$

---

<a id="11_return/8_stars::lem::width"></a>`lem::width` << [11_return/4_system::def::later](4_system.md#11_return/4_system::def::later), [11_return/7_decorated::def::pin](7_decorated.md#11_return/7_decorated::def::pin), [11_return/3_lift::def::width](3_lift.md#11_return/3_lift::def::width), [11_return/3_lift::def::comparison](3_lift.md#11_return/3_lift::def::comparison), [11_return/1_sizes::def::reserve](1_sizes.md#11_return/1_sizes::def::reserve), [11_return/5_measured::def::plane](5_measured.md#11_return/5_measured::def::plane)

**Lemma (Stationary width on the actual later lift).**
Assume the conclusion of [augmented](#11_return/8_stars::thm::augmented) for the projected field block of an aligned test, with width bound $b$ of installed size. Take $m_c=\lfloor h/r\rfloor$ disjoint cycles in the chosen prime block, $r=3$ if $p\ne3$ and $r=5$ otherwise. The actual prime lift $U_*$ from [compatible](4_system.md#11_return/4_system::lem::compatible) has width at most $b$ with $p$-kernel on $V_{\rm aug}$, also when paired with its current compact cover. In the original group it suffices to assume

$$
       \log(2+\dim V_{\rm aug})=o(h^2).
$$

The original unreplicated translation spaces satisfy this bound.

**Proof.**

1. **A preferred paired image.**
   Write $S_0\le L_q^0\le Q$ for the images in the old quotient and $S_p\le S_q$ for their scalars. The field lift $L$ of [plane](5_measured.md#11_return/5_measured::def::plane) covers $L_q^0$. Take $L_p$ minimal inside $L$ over $S_0$. It is minimal over $S_p$ since $S_0$ is. On $L_p$ consider the pair of maps to

   $$
       S_0\times\operatorname{GL}(V_{\rm aug}).
   $$

   This pair factors through the image of $L_p$ in the measured group. Indeed the normal Hall subgroup $A$ lies in $T$, so it is in the kernel of $\pi_b$, and acts trivially on the current coefficients by [coefficients](7_decorated.md#11_return/7_decorated::lem::coefficients). The measured group has $p$-kernel over $S_q$, so the paired image has $p$-kernel over $S_p$.

   The cycles are the same permutation matrices in $S_p$ and $S_q$, also on the linked half. Take a Sylow $r$-subgroup over their elementary abelian group in the measured image of $L_p$. This gives a simultaneous lift there to which the field width bound applies. Its image in the pair still maps isomorphically to the cycles. All such lifts in the pair are conjugate over the cycles by [flags](3_lift.md#11_return/3_lift::lem::flags). Thus the preferred paired image has width at most $b$.

2. **Return to the original domain.**
   In the original $\Gamma^\circ$ before the new equations put $X=\pi_b^{-1}(S_0)$. With $\rho_{\rm aug}$ denoting its action on $V_{\rm aug}$, take

   $$
       \psi:X\longrightarrow S_0\times\operatorname{GL}(V_{\rm aug}),
       \qquad
       \psi(g)=(\pi_b(g),\rho_{\rm aug}(g)).
   $$

   Even when $L_p$ was chosen on a presentation exposing private witnesses, its paired image $J$ in part 1 is contained in $\psi(X)$. Indeed the two coordinates are determined together by the top, the original slot action and the transported star sum, whose joint image is preserved by [public](4_system.md#11_return/4_system::lem::public).

   Take a minimal lift of $S_0$ inside $\psi^{-1}(J)$. Its paired image is a subgroup of $J$ covering $S_0$. Hence [flags](3_lift.md#11_return/3_lift::lem::flags) gives this actual lift width at most $b$ with $p$-kernel. The lift is taken before any later affine point condition.

3. **Compare with the prescribed lift.**
   For [change](3_lift.md#11_return/3_lift::thm::change) use $X\to S_0$, the preferred lift of part 2 and the projection of the actual $U_*$. Both lifts cover $S_0$. The kernel $T^+$ excludes $\operatorname{PSL}_h(p)$ by [compatible](4_system.md#11_return/4_system::lem::compatible). Every nontrivial quotient of the projected $U_*$ has this section by [minimal](1_sizes.md#11_return/1_sizes::lem::minimal), so none is a section of $T^+$.

   To check the numerical hypotheses, $m_c>12b$ by [margins](1_sizes.md#11_return/1_sizes::lem::margins), and with $u=\lceil\log(2+\dim V_{\rm aug})\rceil$ we have

   $$
       4u=o(h^2)<\binom h2\log p.
   $$

   For the original spaces $u=O_A(k)$ by the coefficient and slot bounds in [rank](../6_literal/8_field.md#6_literal/8_field::lem::rank). Now [change](3_lift.md#11_return/3_lift::thm::change) gives width with $p$-kernel on the projection of $U_*$. Adding the current cover on $\widehat S_0$ preserves both conclusions by [flags](3_lift.md#11_return/3_lift::lem::flags), since this cover has the same map to $S_p$. $\blacksquare$

---

<a id="11_return/8_stars::lem::ranks"></a>`lem::ranks` << [11_return/7_decorated::def::pin](7_decorated.md#11_return/7_decorated::def::pin), [6_literal/8_field::def::augmented](../6_literal/8_field.md#6_literal/8_field::def::augmented), [3_interfaces/4_products::def::prezero](../3_interfaces/4_products.md#3_interfaces/4_products::def::prezero)

**Lemma (The actual stationary subsets).**
At a stationary entrance the subsets $J_x^+$ are computable in polynomial time in the original explicit group presentations and their displayed readings. There is at most one subset per bare position. At a specified anchor and its destination the augmented child can use the whole stationary maps as additional higher readings, with the required opposite linear maps determined from its data. Over the full original shared motion the resulting selections give exactly the tests of $D_+$.

**Proof.**

For each $x$ take its point stabilizer in $T^+$. Impose the kernel on each specified stationary alphabet in turn and the kernel on each fixed-parent linear action of different characteristic. The required actions are known on the actual preceding group by [pins](../6_literal/8_field.md#6_literal/8_field::lem::pins). Use [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations) for these kernels including the linear ones, and compute the two orbit sizes at each $y$. The criterion of [pin](7_decorated.md#11_return/7_decorated::def::pin) uses just these integers. There is no loop over possible values of an alphabet map.

For a prescribed bare transport keep the stationary map at each indicated fixed pair of parents as a whole higher map. The higher motion and preceding actual path determine each affine linear map there. The specified child destination then determines the translation when it is needed. Iterate along the original path. This checks the entire required decoration without adding an opposite linear group to the list of stationary groups.

For a fixed shared value the pin is already determined by [prefix](7_decorated.md#11_return/7_decorated::lem::prefix). Writing $x$ for the destination anchor, a lift with displacement $v$ passes its projected test exactly when

$$
       \operatorname{pr}_{J_x^+}v\in \operatorname{pr}_{J_x^+}d(B).
$$

Indeed this is the criterion in [eliminate](../3_interfaces/4_products.md#3_interfaces/4_products::lem::eliminate) for one correction on that whole family. By [public](4_system.md#11_return/4_system::lem::public) the condition is vanishing against $D'[J_x^+]$. The conjunction of all these projected tests is precisely vanishing against $D_+$. $\blacksquare$

---

<a id="11_return/8_stars::lem::progress"></a>`lem::progress` << [11_return/4_system::def::side](4_system.md#11_return/4_system::def::side), [11_return/6_marked::def::list](6_marked.md#11_return/6_marked::def::list), [11_return/7_decorated::def::pin](7_decorated.md#11_return/7_decorated::def::pin), [6_literal/8_field::def::entrance](../6_literal/8_field.md#6_literal/8_field::def::entrance)

**Lemma (One run of subset continuations).**
Follow a translation at a fixed height and grade through its actual subset calls. Compare the homogeneous groups **before** each new zero test. Write $R,Z,\mathcal R,T^+$ for the groups of [side](4_system.md#11_return/4_system::def::side) at any entrance, with subscript $1$ for its child. For a retained bare position put

$$
       v(y)=\log|\mathcal R y|,\qquad w_o(y)=\log|T^+y|.
$$

Here $w_o$ is an orbit logarithm, independent of the parameter $w$ of the scalar rank estimate. One has $v\ge w_o$ and $v$ is nonincreasing along these calls.

1. At a marked child, $v_1=w_{o,1}\le w_o$ on every retained position.
2. At an augmented child, $v=w_o$ at entrance and $w_{o,1}\le w_o-\epsilon k$ on every retained position.
3. Thus along a branch there are $O_A(\alpha^{-2})$ nontrivial subset continuations in this run. This count does not prescribe an extra solve for each scalar or orbit.

**Proof.**

The child retains every earlier top coordinate. Its projection to the same compact coordinate is a subgroup of the previous projection. By [retained](1_sizes.md#11_return/1_sizes::lem::retained),

$$
       R_1\le R,\qquad R_1\cap Z\le Z_1 .
$$

The child preimage $\mathcal R_1$ projects into $\mathcal R$, giving $v_1(y)\le v(y)$ on the same old addresses. The displayed inclusions alone give no bound on $w_{o,1}$, so we compare the $p$-cores separately for the two kinds of selection.

1. **Fix a top list.**
   After the split of [outer](6_marked.md#11_return/6_marked::lem::outer), the list $F$ is prescribed through the compact top. The preimage of $Z\times1$ fixes it since $Z$ is trivial in $Q$. Thus the literal child keeps this whole preimage, including $T$. The image of $R_1$ in $Q$ lies in $Q_F$ and hence in $Q_F^\infty$ by perfection. For $y\in J_F$ this image preserves the old class $T^+y$. Put

   $$
        U=\nu^{-1}((R_1\cap Z)\times1)
   $$

   in the child. This group contains $T$ and is normal in $T^+$ and $\mathcal R_1$. Indeed $R_1$ is normal in the new compact projection, which contains $Z$, and $Z$ is normal in the old projection. Thus $[R_1,Z]\le R_1\cap Z$.

   On the $U$-orbits in $T^+y$, the $T^+$-action is transitive and is a $p$-group action, since $T\le U$. The $\mathcal R_1$-action factors through $R_1$ and centralizes it by this commutator inclusion. A permutation group centralizing a transitive group acts semiregularly, since fixing one point forces fixation of all its translates. Its order therefore divides the degree, here a power of $p$. The image of the perfect $R_1$ in this group must be trivial. Consequently

   $$
          \mathcal R_1 y=Uy=T_1^+y\subseteq T^+y ,
   $$

   where $U\le T_1^+\le\mathcal R_1$ by the intersection inclusion above.

2. **Fix a decorated position.**
   Here stationarity gives $v=w_o$. Choose $\xi$ over $x$. By [pins](../6_literal/8_field.md#6_literal/8_field::lem::pins), the entering child uses the original permitted preimage over the bare transport, with the indicated stationary maps kept on top. Before imposing any of its new zeros this compact projection contains the projection $R_b$ of $(\mathcal R)_\xi$. By [prefix](7_decorated.md#11_return/7_decorated::lem::prefix), $R_b$ maps onto $Q$ with kernel in $Z$.
   Its stable derived group maps onto $Q$ with $p$-group kernel. Every nontrivial quotient of this perfect group contains an old heavy simple section. Indeed after factoring out the image of the solvable kernel one obtains a quotient of $Q$, and a solvable perfect group is trivial. Apply part 2 of [retained](1_sizes.md#11_return/1_sizes::lem::retained) inside the child's compact projection to obtain $R_b^\infty\le R_1$. Hence $R_1$ maps onto $Q$. The image of $Z_1$ is normal in $Q$ and is a $p$-group, so it is trivial since $O_p(Q)=1$. Together with $R_1\cap Z\le Z_1$ this gives

   $$
                    Z_1=R_1\cap Z .
   $$

   We check $T_1^+\le U_x$ on the original observations. First $\mathcal R_1$ fixes the bare anchor and its stationary maps, the latter because they are included on the child top outside the compact coordinate. For a required opposite linear action at a fixed parent, the linear map is determined by the top and preceding designated data as in [ranks](#11_return/8_stars::lem::ranks). Its homomorphism on $\mathcal R_1$ is trivial on the child top kernel, since there the old top is identity and the designated parent is fixed.
   It therefore factors through $R_1$. Its image cannot contain any defining heavy factor of $R_1$ by [valuation](1_sizes.md#11_return/1_sizes::lem::valuation) and [margins](1_sizes.md#11_return/1_sizes::lem::margins). Hence this linear image is trivial by [retained](1_sizes.md#11_return/1_sizes::lem::retained). Apply this in parent order. Thus $\mathcal R_1$ fixes the actual decoration, and $T_1^+$ also lies over $Z$ in the old top by the equality for $Z_1$. This proves the inclusion. The inequality for each $y\in J_x^+$ is now the defining orbit ratio.

3. **Count.**
   Follow a surviving position $y$ through any finite segment ending in a nonempty selection. Write $w_{\rm start}$ for its initial $w_o(y)$. Count the augmented and marked steps by $n_a$ and $n_m$. By parts 1 and 2 the logarithm $w_o(y)$ never increases and drops by at least $\epsilon k$ at each augmented step. A marked step gives $v_1=w_{o,1}$ on **all** retained positions, so no two marked steps are consecutive. Therefore

   $$
        n_m\le n_a+1,\qquad
        n_a+n_m\le 1+2\bigl\lfloor\frac{w_{\rm start}}{\epsilon k}\bigr\rfloor.
   $$

   This is $O_A(\alpha^{-2})$ since $w_{\rm start}=O_A(k)$ by [rank](../6_literal/8_field.md#6_literal/8_field::lem::rank) and $\epsilon\asymp_A\alpha^2$. The bound applies to every such segment, proving termination. Empty or final calls add at most a constant. $\blacksquare$
