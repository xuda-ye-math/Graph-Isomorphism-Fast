---
namespace: 9_flags/15_shifts
imports:
  - ../8_chart/1_frames.md
  - 10_type.md
  - 11_promotion.md
  - 13_arrays.md
  - 14_rows.md
  - 9_covering.md
---

# Two independent signs and many invisible probes

A vector small at a mark $C$ is killed by enough disjoint probe differences off $C$<sup>[coprime](10_type.md#9_flags/10_type::lem::coprime)</sup>. The simultaneous plane test of [HJ](../references.md#references::ref::HJ) assumes only that each **small submark** misses many probes. The submarks may miss different probes.

We move $C$ by varying two arrays independently. We will show that the translates missing enough planes on the whole of $C$ already span the original vector. If they did not, a separating character would give a function on the arrays, and the one-sign presentation<sup>[presentation](13_arrays.md#9_flags/13_arrays::thm::presentation)</sup> would force that function to vanish. All shifts are constructed in the scalar. In the cover we use their full inverse images.

The ambient paired space is over $E=\mathbb F_q$, $q=p^f$, with $k=\mathbb F_p$.

---

<a id="9_flags/15_shifts::def::invisible"></a>`def::invisible` << [9_flags/11_promotion::def::probe](11_promotion.md#9_flags/11_promotion::def::probe), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Definition (Invisible plane).**
A probe is invisible on a signed mark if both projections of the mark onto its plane are zero. This is equivalent to the rotation fixing both lists pointwise. The bounds $r,b,d,a$ on columns, size and degrees are nonnegative integers. For the given $r$ fix

$$
 \ell=2r+2,\qquad \delta=q^{-2\ell}/16,\qquad K=(Cq)^{C(r+1)}.
$$

Choose the absolute integer $C$ sufficiently large that $K\ge 10^6 q^{4\ell+1}(\ell+1)^2$ and $K$ dominates four times the entire factor $K_r$ in [presentation](13_arrays.md#9_flags/13_arrays::thm::presentation) at the same $r$. In particular, for $\eta=\delta q^{-2\ell}$ we have

$$
  K\eta\ge 10^4(\ell+1)\log_2(2q) .
$$

---

<a id="9_flags/15_shifts::lem::shears"></a>`lem::shears` << [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame), [9_flags/11_promotion::def::probe](11_promotion.md#9_flags/11_promotion::def::probe)

**Lemma (Prescribing paired shifts).**
Let $W_0$ be a full frame of rank $b$.

1. With a disjoint paired copy $W_1$ and two more disjoint paired blocks $H_+,H_-$, all four mutually orthogonal, the scalar contains a copy of the additive array space

   $$
   \mathcal U=\operatorname{Hom}_E(C^+,H_+^+)
            \oplus\operatorname{Hom}_E(C^-,H_-^-)
   $$

   for every signed $C\le W_0$. Its element $S(A)$ acts on the two lists of $C$ by $x\mapsto x+A_\pm x$. The supported row scalars on the output blocks normalize this copy and act by the indicated row actions.
2. With $C=W_0$, take disjoint probe planes in the output blocks, each given one desired linear shift from its input sign to its corresponding output sign on the plane. A single simultaneous conjugation of the rotations makes every subproduct act on the two lists of $W_0$ by adding exactly the shifts selected. The supports remain disjoint. If a submark has zero shift on each plane, it is fixed by the rotations.
3. Let $Q_*$ be a paired block whose two lists individually meet the corresponding lists of $W_0$ in zero. Given arbitrary lists of $z_\pm$ projections to $Q_*^\pm$, one can choose the blocks of part 1 and independent output vectors in $H_+^+$ and $H_-^-$ realizing these projections on the respective signs. The list vectors can be made basis vectors on separate planes when needed. Room of rank $6(1+b+\operatorname{rk} Q_*+z_++z_-)$ suffices for all these choices, including the helper copy.

**Proof.**

1. **Additive embedding.** Extend the two maps to the lists of $W_0$ by fixed linear retractions. On the two primal copies write $\omega(x,x_1)=x-x_1$, with zero action on the remaining coordinates, and put $\phi(x)=(x,x)$. Extend $A_-^\vee$ by zero off $H_-^+$. On the primal ambient space take

   $$
   S(A)=1+A_+\omega-\phi A_-^\vee .
   $$

   Write $N_A=S(A)-1$. For every $A,B$ we have $N_A N_B=0$, because $\omega\phi=0$ and the input and output blocks are separated. The two copies are used precisely to make the cross term $A_+\omega\phi B_-^\vee$ vanish. Hence $S(A)S(B)=S(A+B)$ and each matrix is unipotent of determinant one.
   Since $S(A)^{-1}=1-N_A$, the dual action is $1-\omega^\vee A_+^\vee +A_-\phi^\vee$. The formulas restrict on the original $W_0$ lists to the stated shifts, so the map is injective. They fix the two chosen output lists pointwise. Conjugating by the output scalars gives exactly the natural and dual row changes.

2. **Rotations.** On the input list of one sign the conjugate of a rotation supported on the corresponding output block acts by

   $$
       S(A)^{-1}\tau S(A)x=x+(\tau-1)A_\pm x ,
   $$

   because $S(A)^{-1}$ fixes the added output. Here $\tau$ uses the action of that sign. It acts trivially on the other output block. To obtain a desired addition to one plane, take the corresponding projection of $A_\pm$ to be the desired map followed by the inverse of $\tau-1$ on that plane. This inverse exists by [probe](11_promotion.md#9_flags/11_promotion::def::probe). Replacing $\tau$ by a subproduct proves additivity over the selected planes. Conjugation preserves the direct paired decomposition.

3. **Independent projections.** The projection from the paired complement of $W_0$ onto $Q_*$ is onto on each sign. Its cokernel is dual to the opposite-sign intersection in the hypothesis. This argument already works within a full completion of $W_0+Q_*$ of rank at most $2(b+\operatorname{rk}Q_*)$ by [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion).

   Take lifts $u_i,\lambda_j$ of the prescribed projections there. On fresh axes off this completion use distinct primal vectors $e_i$ and dual vectors $e_i^\vee$, and a further independent dual list $f_j^\vee$ on another fresh block. Replace the lifts by

   $$
       u_i+e_i,\qquad
       \lambda_j-\sum_i\lambda_j(u_i)e_i^\vee+f_j^\vee .
   $$

   All cross-pairings are now zero. These changes keep the projections and give two independent lists in the complement of $W_0$.

   Complete the primal list to a paired block using mates. The dual list lies in its paired complement, so can be completed there. Enlarge these blocks by an additional axis per list vector if separate planes are required. The helper copy is taken in the remaining complement. The stated rank bound covers the initial completion, both sets of fresh coordinates, any enlargement and the copy. $\blacksquare$

---

<a id="9_flags/15_shifts::lem::remove_planes"></a>`lem::remove_planes` << [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame), [9_flags/11_promotion::def::probe](11_promotion.md#9_flags/11_promotion::def::probe)

**Lemma (Removing intersections).**
Given a full frame $W_0$ of rank at most $b$ and a family of disjoint probes, deleting at most $2b$ probes leaves a sum of planes meeting $W_0$ trivially on each sign.

**Proof.**
On the intersection on one sign the family of coordinate projections to the planes is jointly injective. Select projections successively where they decrease the dimension of the common kernel. At most $b$ are needed, and their removal makes the remaining sum disjoint on that sign. Remove also the projections chosen on the other sign. $\blacksquare$

---

<a id="9_flags/15_shifts::lem::design"></a>`lem::design` << [def::invisible](#9_flags/15_shifts::def::invisible)

**Lemma (Choosing the output blocks).**
Let $C$ be of size at most $b$ and choose nonnegative integers $d,a$. Put

$$
 N=1+b+d+a,\quad k_0=K^2N,\quad z=K k_0,\quad t=Kz .
$$

Suppose $t$ disjoint probes are given and every $L\le C$ with $|L|\le\ell$ is invisible on at least $\delta t$ of them. In ambient dimension at least $100t$, there are a full completion $W_0$ of $C$, a remaining family of probes after at most $2b$ deletions, and two rank-$z$ blocks as in [shears](#9_flags/15_shifts::lem::shears) such that the following hold.

1. On either sign the projection of its output space onto any $k_0$ of the remaining planes is onto.
2. For every such $L$ and every array $A\in\mathcal U$, the moved mark $S(A)L$ is invisible on at least $\delta q^{-2\ell}t/4$ remaining planes.

**Proof.**
Choose $W_0$ of rank at most $b$ by [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion), and apply [remove_planes](#9_flags/15_shifts::lem::remove_planes). There are still at least $\delta t/2$ invisible planes for each $L$. From each of two abstract $z$-spaces choose an independent uniform map to its list of the remaining plane sum. We bound the two failure probabilities in the same experiment.

1. **Onto projections.** For one projection, failure means some nonzero linear form on $2k_0$ coordinates annihilates all $z$ columns. The total probability is bounded by

   $$
   2\binom{t}{k_0} q^{2k_0-z}
      \le 2(eK^2)^{k_0} q^{(2-K)k_0}<1/4 .
   $$

2. **Invisibility.** For each small mark $L$ take all pairs of maps of its two lists into the two abstract spaces. There are at most $(\ell+1)^2q^{(b+z)\ell}$ such data including the choices of $L$, by listing bases and their images. For fixed data and on a plane already invisible on $L$, both projected maps vanish with probability at least $q^{-2\ell}$, independently from plane to plane. The conditional mean bound is $\mu=\delta t q^{-2\ell}/2$. Using [tails](9_covering.md#9_flags/9_covering::lem::tails) at $\mu/2$, total failure is at most

   $$
   (\ell+1)^2 q^{(b+z)\ell}
       \exp(-\delta q^{-2\ell}t/16)<1/4 .
   $$

   Indeed the logarithm of the prefactor is at most $4z(\ell+1)\log_2(2q)$ while $\delta q^{-2\ell}t=\eta Kz$. The two bounds allow one common choice. Realize the maps as actual output projections by part 3 of [shears](#9_flags/15_shifts::lem::shears), using at most $6(1+b+2t+2z)$ dimensions. When the two maps on $L$ are the restrictions of $A$, their simultaneous zeros at old invisible planes give the new invisibility. $\blacksquare$

---

<a id="9_flags/15_shifts::lem::separator"></a>`lem::separator` << [def::invisible](#9_flags/15_shifts::def::invisible), [9_flags/10_type::def::field_type](10_type.md#9_flags/10_type::def::field_type)

**Lemma (Separating by a function of two arrays).**
In the setting of [design](#9_flags/15_shifts::lem::design) let $M$ have type $(r,d)$ under a finite $p$-cover $\pi:G\to\mathrm{SL}_E(V)$ of the ambient scalar, and let $v\in M$ be $C$-small of degree $a$. For a subset $\mathcal B\subseteq\mathcal U$ suppose

$$
 v\notin \langle gv:\pi(g)=S(A),\ A\in\mathcal B\rangle .
$$

There is a nonzero $k$-valued function on the **whole** $\mathcal U$ vanishing on $\mathcal B$ which is a sum of terms

$$
 f_L(A_+|_{L^+},A_-|_{L^-})P_L(A),\qquad L\le C,\quad |L|\le\ell,
$$

with $P_L$ of total degree at most $KN$ in the underlying prime coordinates. The choices of $L$ may repeat.

**Proof.**

1. **Descent to the field.** By [characters](14_rows.md#9_flags/14_rows::lem::characters) take a character $\lambda$ of $M$ vanishing on the displayed span and nonzero on $v$. On $\widetilde{\mathcal U}=\pi^{-1}(S(\mathcal U))$ the function $g\mapsto\lambda(gv)$ is nonzero and vanishes on all fibers above $\mathcal B$.
   The same vanishing holds throughout the additive span of its left translates by $P=\ker\pi$. The subgroup of elements killed by $p$ in that span is nonzero. By the fixed-vector argument of [type_rules](10_type.md#9_flags/10_type::lem::type_rules) it has a nonzero $P$-fixed element. This descends to a $k$-valued function on $\mathcal U$ using the cyclic group of order $p$ in $\mathbb Q/\mathbb Z$.

2. **The module of functions.** Let $M_v$ be the additive span of $v$ under the preimage of the two supported row scalars. Consider the image of

   $$
   M^*\otimes_{\mathbb Z} M_v
      \longrightarrow \operatorname{Func}(\widetilde{\mathcal U},\mathbb Q/\mathbb Z),
   \qquad \lambda_0\otimes v_0\longmapsto[g\mapsto\lambda_0(gv_0)] .
   $$

   Left translations on the argument only change the character factor. Conjugation by a row lift acts on both factors, since the function at $h^{-1}gh$ is $(\lambda_0\circ h^{-1})(g h v_0)$. Thus the image is stable under both operations. Inside the image the $P$-fixed elements for left translation that are killed by $p$ remain stable, since $P$ is normal. They are functions on the arrays, with conjugation inducing exactly the two scalar row actions.

   The first factor has type $(r,d)$ on either row scalar by [type_rules](10_type.md#9_flags/10_type::lem::type_rules). Each row block is off $W_0$, so $M_v$ lies in the $C$-small span and has pure degree at most $a$ on each such scalar by [Levi](10_type.md#9_flags/10_type::lem::Levi). The tensor and subquotient rules give type $(r,d+a)$ separately on either row group. This argument uses the entire image of the tensor map to bound the function space. The vanishing on $\mathcal B$ is needed only for the particular function from part 1.

3. **Combining the two signs.** Evaluate the function space of part 2 in the negative argument at any fixed array. The image is translation-stable in the positive argument and has the same type bound there. By [presentation](13_arrays.md#9_flags/13_arrays::thm::presentation) it lies in the space $V_+$ spanned by terms with free positive mark of dimension at most $r+1$ and prime degree at most $KN/2$. Apply the same argument to the other sign to obtain $V_-$. There is enough row dimension since $z\ge KN\ge(d+a+1)(r+2)-1+q^{r+2}$.

   If $F_\pm$ are the full function spaces of each argument, the descended function lies in

   $$
   (V_+\otimes F_-)\cap(F_+\otimes V_-)=V_+\otimes V_- ,
   $$

   by extending bases in both factors. Expanding the tensors gives exactly the asserted joint bound. $\blacksquare$

---

<a id="9_flags/15_shifts::thm::plane_test"></a>`thm::plane_test` << [def::invisible](#9_flags/15_shifts::def::invisible), [9_flags/10_type::def::field_type](10_type.md#9_flags/10_type::def::field_type)

**Theorem (Plane test for small submarks).**
Let a finite $p$-cover of the scalar on $V$ act on a module $M$ of type $(r,d)$. Suppose $|C|\le b$ and $v\in M$ is $C$-small of degree $a$. Let

$$
 t=K^4(1+b+d+a),\qquad \dim_E V\ge100t .
$$

Take $t$ disjoint probes. Suppose that for each $L\le C$ of size at most $\ell$ at least $\delta t$ of the probes are invisible on $L$. Then for any commuting coprime lifts,

$$
 \prod_{j=1}^t(\widehat\tau_j-1)v=0 .
$$

**Proof.**

1. **Good shifts.** Use [design](#9_flags/15_shifts::lem::design) and its notation. Call $A$ good when $S(A)C$ is invisible on at least $a+1$ retained planes. Every lift $g$ of such a shift has $gv$ small at $S(A)C$ with degree $a$ by [type_rules](10_type.md#9_flags/10_type::lem::type_rules). By [coprime](10_type.md#9_flags/10_type::lem::coprime) those $a+1$ invisible planes kill $gv$ by their product of differences. All probe lifts commute, so the full product annihilates $gv$. It suffices to show that the translates $gv$ for lifts of good shifts span $v$.

2. **A set of planes for one argument.** If the span fails, [separator](#9_flags/15_shifts::lem::separator) gives a nonzero function $h$ vanishing at every good shift. Fix any $A$. For each small $L\le C$, at least $\delta q^{-2\ell}t/4$ retained planes are invisible on $S(A)L$. Choose a common $k_0$-subset $J$ of retained planes with at least $a+KN+1$ such planes for each $L$.

   Indeed select each of the $t'$ retained planes independently with probability $k_0/(2t')$. For each $L$ the expected count is at least $\eta k_0/8$, and the required threshold is at most $2KN\le\eta k_0/32$. By [tails](9_covering.md#9_flags/9_covering::lem::tails) the probability of any deficiency or a total above $k_0$ is at most

   $$
   (\ell+1)^2 q^{b\ell}e^{-\eta k_0/32}+2^{-k_0}e^{k_0/2}<1 .
   $$

   Here $\eta k_0=\eta K\cdot KN$ dominates $100N(\ell+1)\log_2(2q)$. Enlarge to size $k_0$ if needed. This selection is allowed to depend on the chosen whole argument $A$.

3. **Boolean interpolation.** By the first property of [design](#9_flags/15_shifts::lem::design) take linear right inverses $R_\pm$ from the two lists of the sum of the planes in $J$ to the respective output blocks. Write $\operatorname{pr}_j$ for projection to the $j$th plane and $\iota_j$ for inclusion into that sum. Define $\Delta_j\in\mathcal U$ on each input sign by

   $$
       (\Delta_j)_\pm x=-R_\pm\iota_j\operatorname{pr}_j(S(A)x),
                     \qquad x\in C^\pm .
   $$

   On the planes in $J$ this cancels the current projection at $j$ and leaves all other projections unchanged. Also $\Delta_j|_L=0$ whenever $j$ is invisible on $S(A)L$.

   On $A+\sum_{j\in J}\epsilon_j\Delta_j$ with bits $\epsilon_j\in\{0,1\}$, a term indexed by $L$ in the separator has arbitrary dependence on at most $k_0-(a+KN+1)$ bits through its free part. The polynomial part has degree at most $KN$ since the prime coordinates are affine in the bits. Reducing repeated bit powers, the whole function has multilinear degree at most $k_0-a-1$. When at least $a+1$ bits are on, the argument is good and the function is zero.

   In the omission bits $1-\epsilon_j$ this polynomial vanishes on every subset of size at most its degree bound. Each coefficient is the alternating sum of the values on subsets of its index set by inclusion-exclusion, so the polynomial is zero. In particular $h(A)=0$. This holds for arbitrary $A$, contradicting the choice of $h$. $\blacksquare$
