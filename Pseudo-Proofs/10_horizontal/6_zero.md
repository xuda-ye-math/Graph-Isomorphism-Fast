---
namespace: 10_horizontal/6_zero
imports:
  - ../8_chart/1_frames.md
  - ../8_chart/3_thin.md
  - ../8_chart/5_orbits.md
  - ../9_flags/17_private.md
  - ../9_flags/6_names.md
  - 5_germs.md
---

# Simultaneous zero conditions on one scalar

In the first-list argument of [HJ](../references.md#references::ref::HJ) we impose affine zero conditions from many positions simultaneously. A position has its own list of names that vanish there. The joint list can be much larger. Two facts are needed. Only a position's own list contributes to the drop in its count. Also, if no nonzero name vanishes on all members of a chosen set of positions, then after the operation their new vanishing lists must still have zero intersection.

---

<a id="10_horizontal/6_zero::def::joint"></a>`def::joint` << [9_flags/17_private::def::stationary](../9_flags/17_private.md#9_flags/17_private::def::stationary), [9_flags/6_names::def::name](../9_flags/6_names.md#9_flags/6_names::def::name), [9_flags/6_names::def::occurrence](../9_flags/6_names.md#9_flags/6_names::def::occurrence)

**Definition (Joint first readings).**
Use a finite perfect $p$-cover $\pi:F\to S=\mathrm{SL}_E(V)$ with kernel $P$ and stationary positions $I$ of count at most $j$. All scalars and ordinary restrictions have the stable room of [name](../9_flags/6_names.md#9_flags/6_names::def::name). For $y\in I$ put

$$
 P_y=P\cap F_y,\qquad L_y=(F_y)^\infty,\qquad
 A_y=\ker\big(N(F)\to N(L_y)\big).
$$

Here $F_y$ is the point stabilizer. Use one linear choice of representatives $\lambda$ on a basis of both signed name spaces and extend linearly. For a signed list $T$ write $\lambda_T$ for its joint reading in $X(T)$ and set

$$
 G_T=\{g\in F:\lambda_T(g)=0\},\qquad
 P_T=G_T\cap P,\qquad F(T)=G_T^\infty .
$$

Here $G_T$ is the entire stabilizer of the chosen zero and $P_T$ is its actual kernel over the scalar. We keep these separate from the perfect terminal $F(T)$. The origins of all these conditions are compatible. We call $A_y$ the first list of $y$. Denote the unique origin in $X(A_y)$ fixed by $L_y$ by $w_y$. It exists since all those classes vanish on $L_y$ and is unique by [translations](../9_flags/6_names.md#9_flags/6_names::lem::translations).

---

<a id="10_horizontal/6_zero::lem::readings"></a>`lem::readings` << [def::joint](#10_horizontal/6_zero::def::joint), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Lemma (Actual images and corrections).**

1. The list $A_y$ is constant on each $F$-orbit, of dimension at most the count of $y$, and is nonzero at every position of positive count. The readings satisfy

   $$
    w_{gy}=\pi(g)w_y+\lambda_{A_y}(g).
   $$

2. For every signed list $T$, $G_T$ covers $S$ and

   $$
    \lambda_T(P)=X(T),\qquad
    \lambda_T(P_y)=\{u\in X(T):u|_{T\cap A_y}=0\}.
   $$

   Within one old orbit, the $P_T$-orbits are exactly the fibers of $w_y|_{T\cap A_y}$. Every scalar fixing this restricted reading pointwise has a lift in $(G_T)_y$.

3. Put $J=T\cap A_y$. Suppose the values of $w_y|_J$ lie in the respective lists of a full frame $C$ with at least $n_*$ axes outside it. Then $y$ is stationary for $B=G_T\cap\pi^{-1}S_C$, and for old count $j_y$ its count under $B$ is
   $$
                  j_y-\dim J .
   $$

**Proof.**

1. **Fixed origins.** By [cut](../9_flags/6_names.md#9_flags/6_names::lem::cut) the terminal $L_y$ is an occurrence whose rank is its count, and a first cut exists at positive rank.
   The list $A_y$ can be imposed at the origin fixed by $L_y$. Its simultaneous terminal contains $L_y$ and has rank $\dim A_y$, giving the bound. A name lies in $A_y$ exactly when it vanishes on $P_y$ in its translation map.
   This is also part 3 of [cut](../9_flags/6_names.md#9_flags/6_names::lem::cut). Since conjugation on the translations restricted to $P$ acts by the scalar, this description makes $A_y$ invariant along the orbit.
   The displayed formula follows by applying $g$ to the fixed origin and using uniqueness at $gL_yg^{-1}$. In particular $F_y$ fixes $w_y$ in the affine action.

2. **One kernel correction.** Surjectivity of the joint translations and coverage by $G_T$ follow from [translations](../9_flags/6_names.md#9_flags/6_names::lem::translations). The image of $P_y$ is stable under all of $S$, since $F_y$ covers $S$ and normalizes $P_y$.
   In the semisimple sum $X(T)$ a submodule is determined by the scalar maps to the two signed simples vanishing on it. Indeed the quotient is semisimple and its simple projections separate points.
   These maps are precisely evaluations on the signed elements of $T$ by [signed_maps](../8_chart/3_thin.md#8_chart/3_thin::lem::signed_maps). Namely, on choosing a basis of $T^\epsilon$, each scalar map to $V^\epsilon$ is an $E$-linear combination of the corresponding coordinate projections and is zero on the other sign. The vanishing evaluations are exactly those at $T\cap A_y$ by part 1. This proves the second image formula.

   For two positions of the same old orbit and with equal restricted readings, choose $b\in P$ taking the first to the second by stationarity. Its displacement on $T$ vanishes on $T\cap A_y$.
   Right multiplication by one element of $P_y$ cancels the full displacement by the image formula. The corrected element is in $P_T$. Conversely this group preserves the readings in question.
   If $s\in S$ fixes the specified reading, take a lift $g\in F_y$ with scalar $s$. Its displacement $\lambda_T(g)$ vanishes on $T\cap A_y$ by the fixed-origin formula.
   Correct on the left by an element of $P_y$ with translation $-\lambda_T(g)$. This gives a lift in $(G_T)_y$.

3. **The count on one fiber.** Part 2 gives $\pi(B_y)=S_C$, so stationarity passes by [stationary_restriction](../9_flags/17_private.md#9_flags/17_private::lem::stationary_restriction). The image formula gives $P_J=P_T P_y$. Indeed the elements of $P_J$ have exactly the same set of translations on $T$ as those of $P_y$.
   Insert $P_J$ between $P$ and $P_y$ and use the action of $B_y$. The first quotient is $X(J)$ under the translations on $J$. Its action is linear by the scalar and each signed coordinate contributes one moving copy on the complementary scalar. By [refinement](../8_chart/5_orbits.md#8_chart/5_orbits::lem::refinement) the interval from $P_J$ to $P_y$ accounts for the remaining $j_y-\dim J$ moving copies, since restriction to this scalar preserves the old multiplicities.

   Intersect an invariant elementary series for the latter interval with $P_T$. At each step $K\ge K'$ of the series, $K=(K\cap P_T)P_y$ and $P_y\le K'$, so inclusion gives an equivariant isomorphism
   $$
                   (K\cap P_T)/(K'\cap P_T)\simeq K/K' .
   $$
   These are the multiplicities for the orbit under $B$ by the same refinement lemma, since the new endpoints are $P_T$ and $P_T\cap P_y$. $\blacksquare$

---

<a id="10_horizontal/6_zero::lem::intersection"></a>`lem::intersection` << [def::joint](#10_horizontal/6_zero::def::joint)

**Lemma (Intersecting images of names).**
Let $A_i$ be any nonempty finite family of signed sublists of one list $R\le N(F)$. All restrictions in the formula below take values in $N(F(R))$. Then

$$
 \bigcap_i\operatorname{im}\big(N(F(A_i))\to N(F(R))\big)
   =
 \operatorname{im}\left(N\big(F(\bigcap_i A_i)\big)\to N(F(R))\right).
$$

The formula holds in any finite perfect cover at the required scalar dimension.

**Proof.**

A name on $F(\bigcap_i A_i)$ gives compatible restrictions to all the $F(A_i)$, proving one inclusion. For the converse it suffices to merge two lists $A,B$. Suppose $f_A,f_B$ on $F(A),F(B)$ have equal restrictions on $F(R)$. Then

$$
       f_A|_{F(A+B)}-f_B|_{F(A+B)}
       \in \ker\big(N(F(A+B))\to N(F(R))\big).
$$

The group $F(R)$ is the simultaneous terminal in $F(A+B)$ for the residual list $R/(A+B)$.
More precisely take an arbitrary complement of $A+B$ in $R$ in each sign and restrict it. The restriction is injective on this complement by [cut](../9_flags/6_names.md#9_flags/6_names::lem::cut), and the origins use the same representatives throughout.
By the restriction-kernel formula there, the discrepancy is the restriction of a member of $R$. Subtract its restriction from the first name, without changing its image on $F(R)$.

The adjusted names now agree on $F(A+B)$. Apply [affine](../9_flags/6_names.md#9_flags/6_names::lem::affine) to paste them to $F(A\cap B)$. The resulting name restricts on $F(R)$ to the given common image. Iterating the two-list result proves the assertion. $\blacksquare$

---

<a id="10_horizontal/6_zero::lem::activation"></a>`lem::activation` << [def::joint](#10_horizontal/6_zero::def::joint), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Lemma (Actual point after a simultaneous activation).**
Take $R\le N(F)$ containing the first lists in question. Impose a full frame $C$ with at least $n_*+2$ axes outside it. Let $I_C$ consist of the positions under consideration for which all values of $w_y$ lie on the corresponding signed spaces of $C$. Take unions of old orbits before imposing this condition. Write

$$
 F^c=F[C],\qquad R^c=R|_{F^c},\qquad
 F_*=(G_R\cap\pi^{-1}S_C)^\infty .
$$

Restriction of names uses the projection off $C$. For $y\in I_C$ set $A_y^c=A_y|_{F^c}$, $L^c_y=L_y[C]$, and let

$$
 L_{*,y}=((F_*)_y)^\infty,\qquad
 A_{*,y}=\ker(N(F_*)\to N(L_{*,y})).
$$

1. The group $F_*$ is $F^c(R^c)$. It preserves $I_C$, and every retained point is stationary for it. If its old count is $j_y$, the new count is exactly $j_y-\dim A_y$.
2. One has

   $$
    A_{*,y}\subseteq
      \operatorname{im}\big(N(F^c(A_y^c))\to N(F_*)\big).
   $$

   For any nonempty finite set of retained points $y_i$ with $\bigcap_i A_{y_i}=0$, one has $\bigcap_i A_{*,y_i}=0$.

**Proof.**

1. **Exchanging the cuts.** The subgroup $G_R\cap\pi^{-1}S_C$ preserves every imposed reading in $C$ and covers $S_C$, by [readings](#10_horizontal/6_zero::lem::readings).
   Its terminal is $F^c(R^c)$ by [ordinary_restriction](../9_flags/6_names.md#9_flags/6_names::lem::ordinary_restriction) and terminal maximality. The same ordinary restriction gives $L_y^c$ as an occurrence of rank $j_y$ in $F^c$.
   The vanishing names on $L_y^c$ from $F^c$ are **all** of $A_y^c$ and no more by [predecessors](5_germs.md#10_horizontal/5_germs::lem::predecessors). Their prescribed origins there are zero because $w_y$ was supported in $C$.
   Thus $L_y^c\le F^c(A_y^c)$, with relative rank $j_y-\dim A_y$ by [cut](../9_flags/6_names.md#9_flags/6_names::lem::cut).

   Choose a signed complement $T_y$ of $A_y^c$ in $R^c$. Thus $R^c=A_y^c\oplus T_y$. The residual list $T_y$ restricts injectively to $L_y^c$ since the whole restriction kernel is $A_y^c$. Apply [exchange](../9_flags/6_names.md#9_flags/6_names::lem::exchange) in $F^c(A_y^c)$ with occurrence $L_y^c$ and this residual list. The two zero terminals after imposing the residual list are

   $$
   \begin{aligned}
    F^c(A_y^c)\big(T_y|_{F^c(A_y^c)}\big)&=F^c(R^c)=F_*,\\
    L_y^c(T_y|_{L_y^c})&=(L_y^c\cap F_*)^\infty = L_{*,y}.
   \end{aligned}
   $$

   Indeed any perfect subgroup of $F_*$ fixing $y$ lies in $L_y$ by perfection and then in $L_y^c$ by its scalar image. The reverse inclusion is immediate. The exchange shows that $L_{*,y}$ covers $S_C$ and has the unchanged relative rank $j_y-\dim A_y$ in $F_*$.
   The stationary hypotheses on the actual point pass by [stationary_restriction](../9_flags/17_private.md#9_flags/17_private::lem::stationary_restriction). Its count equals this terminal rank by the point calculation of [cut](../9_flags/6_names.md#9_flags/6_names::lem::cut).

2. **No common new line.** The restriction-kernel identity of [exchange](../9_flags/6_names.md#9_flags/6_names::lem::exchange) gives the first inclusion, in fact with lifts vanishing on $L_y^c$.
   For the family, $\bigcap_i A_{y_i}^c=0$ by ordinary injectivity. Apply [intersection](#10_horizontal/6_zero::lem::intersection) in $F^c$ using $R^c$. A common new vanishing name lifts to some $z\in N(F^c)$.

   Choose one represented position $y$. The restriction of $z$ to $L_y^c$ dies on $L_{*,y}$. The latter is the simultaneous terminal on $L_y^c$ for the residual list just used.
   The kernel formula in [cut](../9_flags/6_names.md#9_flags/6_names::lem::cut) therefore gives $r\in R^c$ whose restriction to $L_y^c$ equals that of $z$. Now $z-r\in A_y^c\le R^c$.
   Thus $z\in R^c$ and its restriction to $F_*$ is zero by [cut](../9_flags/6_names.md#9_flags/6_names::lem::cut). In particular we needed the isomorphism under ordinary restriction only on the kernel of a name map, as supplied by [predecessors](5_germs.md#10_horizontal/5_germs::lem::predecessors). $\blacksquare$
