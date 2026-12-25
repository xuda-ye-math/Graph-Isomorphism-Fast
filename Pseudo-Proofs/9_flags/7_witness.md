---
namespace: 9_flags/7_witness
imports:
  - ../8_chart/1_frames.md
  - ../8_chart/3_thin.md
  - ../8_chart/7_sections.md
  - 6_names.md
---

# Joint affine witnesses on partial marks

We develop the partial-frame argument for initial lifts in [HJ](../references.md#references::ref::HJ). Several lifts can admit a common stabilizer even if the coordinates written down for them occupy many axes. A single motion in the kernel of the scalar can cancel part of the displacement at every entry. We identify exactly what remains after allowing this motion.

The application requires a sequence of maps on points which also works on every face of a chain. A projection chosen separately for each tuple would give no such guarantee.
We keep one finite cover $\pi:H\to\mathrm{SL}_E(V)$ with $p$-kernel, $E=\mathbb F_q$ of characteristic $p$. Write $V^+=V$ and $V^-=V^\vee$. Use the scalar floor $n_*$ of [name](6_names.md#9_flags/6_names::def::name).

---

<a id="9_flags/7_witness::def::support"></a>`def::support` << [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame), [8_chart/1_frames::def::cover](../8_chart/1_frames.md#8_chart/1_frames::def::cover)

**Definition (A partial witness).**
For a signed mark $D=(D^+,D^-)$ let $T_D$ be its pointwise scalar stabilizer and put $|D|=\dim_E D^++\dim_E D^-$. A witness at $D$ for a tuple in an $H$-set means that the **joint** pointwise stabilizer of that tuple maps onto a group containing $T_D$. We use this also for a set by listing its members.

In particular, if the entries are $z_i$, the test is

$$
 T_D\le\pi\left(\bigcap_i H_{z_i}\right).
$$

The intersection is taken before projection. A witness of size at most $b$ uses a mark with $|D|\le b$. This charge dominates the minimum completion rank and can be strictly larger. For a vector line and a form line the size is two. The minimum rank is two when the form annihilates the vector and one otherwise.<sup>[completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion)</sup>

Use a size limit $b$ with $\dim V\ge n_*+2b$. When comparing to a full frame $X$, require at least $n_*+b$ axes off $X$. The full frame itself need not have size at most $b$.

---

<a id="9_flags/7_witness::lem::least"></a>`lem::least` << [def::support](#9_flags/7_witness::def::support)

**Lemma (Least witness mark).**
If a tuple has a witness on a mark of size at most $b$, it has a least such mark, contained sign by sign in every qualifying mark of size at most $b$. This least mark is also contained in every full frame $X$ with the specified spare at which the tuple has a witness. A subtuple has a weakly smaller least mark.

**Proof.**

For two small marks the sum of the signed dimensions is at most $2b$. By [join](../8_chart/1_frames.md#8_chart/1_frames::lem::join) their pointwise stabilizers generate the pointwise stabilizer of the intersection.
Both are contained in the image of the same joint stabilizer. Intersect the finitely many qualifying marks. For comparison against $X$, first complete the small mark in projection off $X$ at cost at most $b$ by [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion).
Thus [join](../8_chart/1_frames.md#8_chart/1_frames::lem::join) applies also to these two marks. Their intersection is small, so the claimed containment follows from minimality.
The last assertion follows by enlarging the joint stabilizer. $\blacksquare$

---

<a id="9_flags/7_witness::lem::affine_origin"></a>`lem::affine_origin` << [def::support](#9_flags/7_witness::def::support), [9_flags/6_names::def::name](6_names.md#9_flags/6_names::def::name)

**Lemma (Fixed origins over a partial stabilizer).**
Suppose the middle dimension of $T_D$ is in the stable range. Then

$$
 (V^\epsilon/D^\epsilon)^{T_D}=0,\qquad
 H^1(T_D,V^\epsilon/D^\epsilon)=0.
$$

Let $M$ be a subgroup minimal among subgroups covering $T_D$ inside a fixed preimage. On every affine space acted on by $M$ with linear part the pullback of a sum of the full signed modules, $M$ has a fixed point.
The same subgroup works simultaneously on any number of such spaces. For a full paired $D$ the fixed origin on the complementary quotient is unique.

**Proof.**

**The quotient action.** Write $X=D^+\cap\ker D^-$ and $W=\ker D^-/X$. We view $W$ inside $V/D^+$ via the natural injection. For $g\in T_D$ and $a\in V$, the displacement $ga-a$ lies in $\ker D^-$. Its class in $W$ vanishes for every $g$ exactly when $a\in D^+$, by [displacement](../8_chart/7_sections.md#8_chart/7_sections::lem::displacement) with the two marks equal. This proves the zero fixed space.

The action modulo $W$ is trivial. Every cocycle into $V/D^+$ therefore lands in $W$ by perfection of $T_D$<sup>[normal_generation](../8_chart/1_frames.md#8_chart/1_frames::lem::normal_generation)</sup>. By the same displacement formula the cocycle has values $ga-a\bmod X$ for one $a\in V$. Inside $V/D^+$ it is the coboundary of $-a\bmod D^+$. Dualizing gives both conclusions for the other sign.

**Lifting an origin.** The chosen $M$ is perfect, since its terminal still covers $T_D$. Consider one primal affine coordinate. In $V/D^+$ all displacements lie in $W$ by perfection.
The translations of the kernel over $T_D$ thus form a submodule of $W$ for the middle special linear group. If nonzero they fill $W$ by [signed_maps](../8_chart/3_thin.md#8_chart/3_thin::lem::signed_maps). Then the stabilizer in $M$ of any point of this quotient coordinate still covers $T_D$, since kernel translations correct the entire displacement.
It is proper, contradicting minimality. Thus the action on the quotient factors through $T_D$, where the cocycle calculation supplies a fixed point. Its full fiber has linear action trivial along $D^+$, so its translations are a homomorphism from the perfect group $M$.
Every point in the fiber is fixed. The same argument in each signed coordinate of each space uses this very $M$. Uniqueness in the quotient follows from the zero fixed space. $\blacksquare$

---

<a id="9_flags/7_witness::def::affine_step"></a>`def::affine_step` << [def::support](#9_flags/7_witness::def::support)

**Definition (An affine step over a set).**
Let $\mathcal U\to\mathcal B$ be a surjective map of finite $H$-sets. For each $z\in\mathcal B$ suppose the fiber is an affine space with direction

$$
 \bigoplus_{\epsilon} V^\epsilon\otimes_E I_z^\epsilon,
$$

where $I_z^\epsilon$ are finite-dimensional multiplicity spaces. The stabilizer $H_z$ acts by affine maps with linear part $\pi$ on the signed factor and identity on multiplicities.
We allow one or both directions to be zero. For a tuple $(z_i)$ use the direct sums $I^\epsilon=\bigoplus_i I_{z_i}^\epsilon$. Repetitions are allowed in the tuple.
A joint group always acts on all its entries at once.

---

<a id="9_flags/7_witness::lem::witness"></a>`lem::witness` << [def::support](#9_flags/7_witness::def::support), [def::affine_step](#9_flags/7_witness::def::affine_step)

**Lemma (Which tuples of lifts have a joint witness).**
Let a tuple $(z_i)$ have least witness mark $D$. Then there are a tuple $b$ of lifts with a witness at $D$ and subspaces $J^\epsilon\le I^\epsilon$ with the following property. For any mark $C\ge D$ in the stable range of its middle scalar, a tuple $a$ of lifts has a witness at $C$ exactly when

$$
 (a-b)^\epsilon\ \in\
 V^\epsilon\otimes_E J^\epsilon+C^\epsilon\otimes_E I^\epsilon
 \qquad(\epsilon=+,-).
$$

One may add arbitrary terms in $V^\epsilon\otimes_E J^\epsilon$ to $b^\epsilon$ without changing the criterion. To test the displayed membership, project the multiplicity space to $I^\epsilon/J^\epsilon$. All the residual vectors or covectors of the difference must lie on $C^\epsilon$.

**Proof.**

**Finding the common translation space.** Take the joint stabilizer $B$ of the lower tuple and put $L=(B\cap\pi^{-1}T_D)^\infty$, $R=L\cap\ker\pi$. Choose one minimal subgroup of $L$ over $T_D$. It fixes a tuple $b$ by [affine_origin](#9_flags/7_witness::lem::affine_origin). Thus $L$ is the product of $R$ and this chosen subgroup.

Write

$$
 C_D^\epsilon=V^\epsilon/D^\epsilon,\qquad
 W_D^\epsilon=((D^{-\epsilon})^\perp+D^\epsilon)/D^\epsilon .
$$

The latter is the copy of the signed middle module used in [affine_origin](#9_flags/7_witness::lem::affine_origin). The action on $C_D^\epsilon/W_D^\epsilon$ is trivial, so the displacement of $b$ there is a homomorphism from $L$ and vanishes by perfection. Hence the joint translation image of $R$ modulo $D$ lies in the two $W_D^\epsilon$ isotypes.
It is invariant under their full middle special linear group. They are nonisomorphic simple additive modules with endomorphism field $E$ by [signed_maps](../8_chart/3_thin.md#8_chart/3_thin::lem::signed_maps). The joint image is therefore

$$
 \bigoplus_\epsilon W_D^\epsilon\otimes_E J^\epsilon .
$$

Indeed this sum of simple ambient modules is semisimple, and every embedding of a simple summand is a tuple of $E$-scalar maps into the corresponding sign. Any correlations within a sign are retained by $J^\epsilon$.

**Necessity.** A witness for $a$ at $C$ yields a perfect subgroup covering $T_C$ inside $L$, by taking the terminal of the appropriate preimage in the joint stabilizer of $a$.
In projection modulo $C^\epsilon$ and then modulo $J^\epsilon$ in the multiplicity space, all displacements of $b$ vanish. Thus the projected $a-b$ is invariant under $T_C$.
It vanishes by [affine_origin](#9_flags/7_witness::lem::affine_origin), proving necessity.

**Sufficiency.** Suppose the stated membership holds. For $s\in T_C$ lift $s$ first to an element $h$ of the subgroup fixing $b$. For $r\in R$ the remaining displacement satisfies

$$
 (a-rha)^\epsilon=(1-s)(a-b)^\epsilon-(rb-b)^\epsilon.
$$

We first make this zero modulo $C^\epsilon\otimes_E I^\epsilon$ in each sign.
The $C^\epsilon$-supported term is fixed, and the image of $1-s$ on $V^\epsilon$ annihilates the opposite list of $C$. This annihilator lies in that of the opposite list of $D$.
Thus modulo $C^\epsilon$ the required displacement lies in the projection of $W_D^\epsilon\otimes_E J^\epsilon$. One element of $R$ corrects both signs at all entries modulo $C$.
Consequently the group fixing the projected tuple in the preimage of $T_C$ covers $T_C$. Its terminal still covers $T_C$. On the remaining fibers the translations along $C^\epsilon$ are homomorphisms since $T_C$ fixes those axes.
They vanish on the terminal. This gives a witness at $C$ for the actual tuple. The assertion about changing $b$ follows from the displayed criterion, also using it at $D$. $\blacksquare$

---

<a id="9_flags/7_witness::lem::deletions"></a>`lem::deletions` << [def::support](#9_flags/7_witness::def::support), [def::affine_step](#9_flags/7_witness::def::affine_step)

**Lemma (One sequence of projections for all faces).**
Let $A\subseteq\mathcal B$ have a witness of size at most $i$ and let $D$ be its least mark. Use the spare in [support](#9_flags/7_witness::def::support) with $b\ge \max(1,i)$.
Let $\mathcal U_A$ be all lifts over $A$. Optionally restrict to the lifts fixed by a specified subgroup $Q\le H$ with $\pi(Q)=S_X$ for a full frame $X$ with the stated spare, assuming at least one such lift over every point of $A$.

There is a sequence of set maps of $\mathcal U_A$ over $A$, beginning at the identity, with these properties.

1. Every tuple with a witness of size at most $r\le \min(i,b-1)$ has an image under each map with a witness of size at most $r$.
2. Its images under two consecutive maps together have one witness of size at most $r+1$.
3. The final image of all $\mathcal U_A$ has a common witness at $D$.

**Proof.**

1. **Centers and projections.** Choose by [witness](#9_flags/7_witness::lem::witness) one center $a^0$ for the tuple of all distinct points of $A$, with a witness at $D$.
   In the optional case take first a tuple of $Q$-fixed lifts. It has a witness at $X$, so $D\le X$ by [least](#9_flags/7_witness::lem::least). Its difference from the center is the sum of a term in the flexible spaces $V^\epsilon\otimes_E J^\epsilon$ and a term on $X^\epsilon$.
   Add only the former to the center. The new center still has a witness at $D$ and is fixed by $Q$, since the omitted term is fixed by the scalar $S_X$.

   In each sign choose coordinates extending $D^\epsilon$ and, in the optional case, adapted also to $X^\epsilon$. Center every lift at the chosen point over its own lower vertex.
   Successively delete one coordinate axis outside $D^\epsilon$ in one sign, on all fibers at once. Each map is the cumulative projection $P_0$ obtained up to that deletion.
   The optional fixed fibers are preserved, since the differences of $Q$-fixed lifts lie on $X^\epsilon$ and the projection preserves this list.

   For a tuple of lifts with a witness on $C$ of size at most $r$, let $D'$ be the least mark of its lower tuple. Repeated lower vertices use the same center entry. By [least](#9_flags/7_witness::lem::least) we have $D'\le C$ and $D'\le D$.
   Apply [witness](#9_flags/7_witness::lem::witness) to this lower tuple with its own multiplicities. The restricted center has a witness on $D$, so we can adjust the tuple's own baseline $b'$ by its own flexible terms to differ from the restricted center only on $D$.
   Write $a^0$ also for this restricted center. The point map uses $a^0$ throughout. Only the check of the witness uses $b'$. Because $P_0$ is the identity on $D$ we obtain in the signed coordinates

   $$
    a^0+P_0(a-a^0)-b'
      =P_0(a-b')+(1-P_0)(a^0-b')
      =P_0(a-b').
   $$

   The projection preserves the whole flexible spaces and sends the other term into $P_0(C^\epsilon)\otimes_E I^\epsilon$.
   Those projected lists still contain $D'$ and have size at most $r$. The independent projections in the two signs need not preserve a pairing, which is why the witness test uses partial marks. The criterion proves the required witness at every projection.

2. **Consecutive maps.** Enlarge the witness mark of the first image by the one axis about to be deleted. Restrict its joint stabilizer to the pointwise scalar of this enlargement.
   The second image differs from the first only on that axis. The restricted group fixes this difference, hence fixes both images. Only one list grew, and by at most one dimension.

3. **Final map.** Every final lift differs from its center only on the fixed lists of $D$. The joint stabilizer chosen for the center over $T_D$ therefore fixes them all. $\blacksquare$
