---
namespace: 11_return/2_labels
imports:
  - ../1_basics/4_classical.md
  - ../8_chart/1_frames.md
  - ../8_chart/2_literature.md
  - ../8_chart/3_thin.md
  - ../8_chart/5_orbits.md
  - 1_sizes.md
---

# Old matrix labels on a later field block

An earlier comparison in [HJ](../references.md#references::ref::HJ) can be indexed by an ordered list of matrix labels defined over a different field. An orbit estimate for a label only supplies some lift fixing it for each allowed scalar. We want **all** lifts in the group used for the row calculation to fix the label. We prove this by making the kernel act trivially on the old letters. The bare addresses to which the list is attached still have their own action.

---

<a id="11_return/2_labels::def::letters"></a>`def::letters` << [11_return/1_sizes::def::field](1_sizes.md#11_return/1_sizes::def::field), [11_return/1_sizes::def::reserve](1_sizes.md#11_return/1_sizes::def::reserve), [8_chart/1_frames::def::cover](../8_chart/1_frames.md#8_chart/1_frames::def::cover), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Definition (Old letters and the current scalar).**
Let $\pi:\bar G\to S_q$ be a finite $p$-cover at a heavy entrance. Thus $\pi$ is onto with a $p$-group kernel $P$. We call the image in the special linear group the **scalar** of a lift. The rank of $S_q$ may be reduced to any fixed positive fraction of $h$ with the same estimates.

Take a paired block $W$ as in [frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame), writing $W$ also for its vector space and $\dim W$ for its paired rank. The supported group $S(W)=\operatorname{SL}(W)$ acts by identity on the chosen complement. In any subgroup of $\bar G$ mapping onto exactly $S(W)$ take a minimal lift $H_1$ of $S(W)$. Use

$$
    \dim W\ge D_{\mathrm{in}},\qquad
    C\triangleleft\bar G,\quad C\le P,\qquad
    G_0=CH_1,\qquad P_0=G_0\cap P .
$$

Here $C$ is a group of vertical maps. Its name in this module is unrelated to the compact coordinate.

An **old letter** is a point of an earlier label alphabet. It has an action of $\bar G$ through a retained top coordinate on which $C$ acts trivially. Its orbit has log size $O_A(k)$. Allow an action with image $\Theta$ on types or factors provided $\ell_p(\Theta)<\binom j2\log q$ for $j=\dim W$. In particular $\ell_p(\Theta)\le2A_{\rm let}k$ suffices at every admitted rank. On the kernel of that action the letter is read through one or more of the following actual actions.

- An affine action over $\mathbb F_s$ in dimension $e$ with $(1+e)\log s\le A_{\rm let}k$.
- A projective matrix action over $\mathbb F_s$ with $e\log s\le A_{\rm let}k$ in positive dimension $e$. This includes the actions on projective points, dual points, and a refinement on which the matrix center acts trivially.

Use the joint image of the homomorphisms to these groups, retaining all relevant factors. An earlier marked list uses the actual projective and dual lines at its original split of the outer action. For an even symplectic factor it can also include the corresponding quadratic form.
Here the center of the symplectic group is trivial. Quadratic forms with a given polar form differ by the square of a linear form over the finite field, so there are at most $s^e$ choices. The letter bounds refer to that one field of origin. A complete old list need not itself have orbit bounded by $2^{O_A(k)}$.

---

<a id="11_return/2_labels::lem::kernel"></a>`lem::kernel` << [def::letters](#11_return/2_labels::def::letters)

**Lemma (Fixing all the old letters).**
The whole $P_0=C(H_1\cap P)$ fixes every old letter. This conclusion also holds on its inverse images at the same top after dividing out actions invisible on the letters.

**Proof.**

Put $j=\dim W$ and $U=H_1\cap P$. Taking scalar images in $G_0=CH_1$ gives $P_0=CU$, so it suffices to treat $U$. By [minimal](1_sizes.md#11_return/1_sizes::lem::minimal), each nontrivial quotient of $H_1$ has an $\operatorname{PSL}_j(q)$ section. By [valuation](1_sizes.md#11_return/1_sizes::lem::valuation), its Sylow $p$-subgroups therefore have log order at least

$$
    \ell_p(\operatorname{PSL}_j(q))=\binom j2\log q>2A_{\rm let} k
$$

since $j\ge D_{\rm in}$. By the hypothesis on $\Theta$ its $p$-part is smaller than that of this section. Thus $H_1$ acts trivially on the types and we can use each indicated matrix homomorphism separately.

**Linear and affine actions.** In characteristic different from $p$, the matrix action has $\ell_p\le2A_{\rm let} k$ by [valuation](1_sizes.md#11_return/1_sizes::lem::valuation), including for a projective quotient or an affine action in homogeneous coordinates. The whole image of $H_1$ is then trivial.

In characteristic $p$ a linear representation in dimension $e$ over $\mathbb F_s$ has dimension $e\log_p s$ over $\mathbb F_p$. Use $e+1$ for an affine representation. This dimension is at most $A_{\rm let} k/\log p<\binom j2$. By [minimal_kernel](../8_chart/3_thin.md#8_chart/3_thin::lem::minimal_kernel) the kernel $U$ of this minimal $p$-cover acts trivially.

**Projective actions in characteristic $p$.** Given $\varphi:H_1\to\operatorname{PGL}_e(s)$, form

$$
    \widehat H=\{(g,X)\in H_1\times\operatorname{GL}_e(s):
                                  [X]=\varphi(g)\}.
$$

The projection to $H_1$ has central kernel $Z$ of order $s-1$, prime to $p$. The preimage of $U$ is $Z\times U'$ for a Sylow $p$-subgroup $U'$ of that preimage. Indeed the product has full order and $Z$ is central. Thus $U'$ is the unique such Sylow subgroup and is normal in $\widehat H$. The central extension

$$
     1\longrightarrow Z\longrightarrow \widehat H/U'
          \longrightarrow S(W)\longrightarrow 1
$$

splits by [elementary](../8_chart/2_literature.md#8_chart/2_literature::prop::elementary). The preimage of a complement in $\widehat H$ meets $Z$ trivially and has order $|U'||S(W)|=|H_1|$. Its first projection is an isomorphism onto $H_1$, so its second projection provides a linear lift of $\varphi$. The preceding dimension argument kills $U$ on this lift.

We have proved that $U$ acts trivially on each factor, hence on their joint image and on every old letter. Pulling back by a quotient map preserves this conclusion whenever its kernel is invisible on the letters. $\blacksquare$

---

<a id="11_return/2_labels::lem::broad"></a>`lem::broad` << [11_return/1_sizes::def::field](1_sizes.md#11_return/1_sizes::def::field), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame), [8_chart/1_frames::def::cover](../8_chart/1_frames.md#8_chart/1_frames::def::cover), [8_chart/5_orbits::def::grades](../8_chart/5_orbits.md#8_chart/5_orbits::def::grades), [8_chart/3_thin::def::thin](../8_chart/3_thin.md#8_chart/3_thin::def::thin)

**Lemma (One bare orbit at a heavy entrance).**
Let a finite $p$-cover $\pi:\bar G\to S_q$ act on a point $y$ with $\log|\bar G y|\le A L k$, where $1\le L\le 1+H$. The same estimates hold at a rank bounded below by a fixed positive fraction of $h$.

1. Some full paired frame of rank $O_A(Lw)$ has its complementary special linear group in the scalar image of the stabilizer of $y$.
2. On this group the canonical grades of the scalar kernel orbit of $y$ are thin, with at most $O_A(Lw)$ moving constituents in total. If the stabilizer already covers the scalar, the assertions hold with the empty frame.
3. For any genuine subgroup over a supported scalar in the same chart, the two bounds hold relatively after projecting the frame to that scalar. Allow an additional $O_A(Lw)$ paired axes. The supported rank must exceed a sufficiently large multiple of $1+Lw$ and the fixed stable-rank floor.

**Proof.**

1. **Ordinary frame.**
   The index of the projected stabilizer in the scalar is at most $|\bar G y|$. Apply [support](../1_basics/4_classical.md#1_basics/4_classical::lem::support). A decomposition into a large space and an omitted space gives a full paired frame on the omitted space and the annihilator of the large space. The dimension omitted is $O_A(Lk/(h\log q))=O_A(Lw)$, negligible compared with $h$ by [margins](1_sizes.md#11_return/1_sizes::lem::margins). An already surjective stabilizer needs no omission.
2. **Measured grades.**
   Let $P$ be the scalar kernel, $P_i$ its lower exponent-$p$ central series starting at $P$, and $P_y=P\cap\bar G_y$. In the tower

   $$
       P_iP_y/P_{i+1}P_y
   $$

   the denominator is normal in the numerator and the sections are elementary by $[P,P_i]\le P_{i+1}$ and $P_i^p\le P_{i+1}$. The stabilizer acts through its scalar, since the same commutator inclusion kills the action of $P_y$. The total prime dimension is

   $$
       \log_p[P:P_y]\le A L k/\log p .
   $$

   Let $h_0$ be the complementary rank, a positive fraction of $h$. The dimension bound is below $\binom{h_0}2$ since $h\gg_A k/x$ and $L=O_A(\sqrt x)$. By [small_simple](../8_chart/3_thin.md#8_chart/3_thin::lem::small_simple) and [thin_split](../8_chart/3_thin.md#8_chart/3_thin::lem::thin_split), each section splits as a sum of fixed terms and additive natural or dual field modules. Each moving term uses $fh_0$ prime dimensions, so their number $u$ satisfies

   $$
       u\le \frac{A L k}{fh_0\log p}
          =\frac{A L k}{h_0\log q}=O_A(Lw).
   $$

3. **Inherit the measurement.**
   Let $J\le\bar G$ be the specified subgroup over a supported block. Project both signs of the old frame to that block and complete them at cost at most twice the old rank by [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion). The complementary scalar $S'$ fixes the old frame pointwise. Hence the original point stabilizer in $\pi^{-1}(S')$ covers $S'$. Its orbit grades restrict to $S'$ with the same moving count $u$ by [inheritance](../8_chart/5_orbits.md#8_chart/5_orbits::lem::inheritance).

   The stabilizer in $J$ need not yet have that coverage. Apply [point_mark](../8_chart/5_orbits.md#8_chart/5_orbits::lem::point_mark) in $\pi^{-1}(S')$ to $J\cap\pi^{-1}(S')$. The rank hypothesis leaves at least $u+15$ axes for $S'$. Omitting at most $u$ further axes gives a scalar covered by $J_y$.

   On this scalar [inheritance](../8_chart/5_orbits.md#8_chart/5_orbits::lem::inheritance) compares the interval from $J\cap P$ to $J\cap P_y$ with the one from $P$ to $P_y$. It yields thin grades with at most $u$ moving terms. In particular we only divided the initial log orbit by the large rank $h_0$. $\blacksquare$

---

<a id="11_return/2_labels::lem::letter"></a>`lem::letter` << [def::letters](#11_return/2_labels::def::letters), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Lemma (A relative support for one old letter).**
In $G_0$ a full paired frame of rank $O_A(w)$ in $W$ suffices to fix any given old letter by **every** lift of its complementary scalar.

**Proof.**

Apply [broad](#11_return/2_labels::lem::broad) with $L=1$ to its alphabet under $\bar G$. In $G_0$ use part 3 of that lemma, retaining the projected marks. For every scalar off the resulting frame there is a lift in $G_0$ fixing the letter. Any other lift differs by $P_0$, which fixes the letter by [kernel](#11_return/2_labels::lem::kernel). $\blacksquare$

---

<a id="11_return/2_labels::lem::word"></a>`lem::word` << [def::letters](#11_return/2_labels::def::letters), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Lemma (An entire ordered selector).**
Work in $G_0$. Let $F$ be an earlier ordered list of $u$ such letters. In $W$, for $u w$ smaller than a sufficiently small fixed fraction of $\dim W$, one can keep equivariant signed subspaces of total dimension $O_A(uw)$ so that every lift of the scalar off any full completion fixes $F$. At a later supported restriction in this chart only the projections of those two subspaces need be kept. If $u=0$ both subspaces are zero.

**Proof.**

The action on each letter factors through $S(W)$ by [kernel](#11_return/2_labels::lem::kernel). For a letter take all signed pointwise stabilizers of bounded mark size lying in its scalar stabilizer, using a common $O_A(w)$ bound on the total signed dimension large enough by [letter](#11_return/2_labels::lem::letter). Their join is the stabilizer of the pair of intersections by [join](../8_chart/1_frames.md#8_chart/1_frames::lem::join). For nonempty lists there is enough complementary dimension for this operation. Intersecting only decreases each signed dimension. This choice of the least signed mark commutes with transport.

Sum the corresponding subspaces for all letters, separately for each sign. Any scalar off a full completion fixes every letter, so all of its lifts fix the ordered list as a whole. For a later restriction use that a supported element fixes a vector or covector exactly when it fixes its projection. The two projected spans complete at cost bounded by the sum of their dimensions.

For $u$ bounded by an earlier installed list length the small-fraction requirement holds by [margins](1_sizes.md#11_return/1_sizes::lem::margins) and $\dim W\ge D_{\mathrm{in}}$. The bound here counts the list at its one complete prescription. It gives no fixation of a moving attachment at which the list is read. $\blacksquare$
