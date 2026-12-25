---
namespace: 9_flags/21_normalizer
imports:
  - ../8_chart/1_frames.md
  - ../8_chart/4_extensions.md
  - 10_type.md
  - 19_lifts.md
  - 1_interval.md
  - 2_matching.md
  - 5_cycles.md
  - 6_names.md
---

# Normalizers and stable coefficients at a fixed vertex

A coefficient in the compression step of [HJ](../references.md#references::ref::HJ) has two vertices attached to it. Its **anchor** is where it lives. A **support** below it prescribes invariance of its images at all upper vertices. We will write it as a sum at the same anchor with smaller supports.

For this one needs to remove auxiliary blocks from a support. We first show that three ways of enlarging a support suffice to generate the relevant normalizer at each upper vertex. The scalar calculation alone misses a $p$-kernel, which we recover in two stages. We then use the signed matching law<sup>[signed](2_matching.md#9_flags/2_matching::lem::signed)</sup> to express an average using only matchings covering any two specified inputs. Generation will remove the selected inputs from its support, first two at a time and then all at once.

Throughout, $E=\mathbb F_q$ has characteristic $p$ and $k=\mathbb F_p$. Use a finite relative source $\mathcal Y(H,B)$<sup>[source](19_lifts.md#9_flags/19_lifts::def::source)</sup>.
An upper frame has the stable exterior spare of [name](6_names.md#9_flags/6_names::def::name). For any subgroup $D$ write $P_D$ for its scalar kernel. We write $N(D)$ for the pair of name spaces<sup>[name](6_names.md#9_flags/6_names::def::name)</sup> when $D$ is a perfect cover, and $N_H(D)$ for its group normalizer in $H$. A frame denoted $U+F$ is a sum of mutually orthogonal full paired frames, so each of the new lists lies in the paired complement of $U$.

---

<a id="9_flags/21_normalizer::lem::persistence"></a>`lem::persistence` << [9_flags/19_lifts::def::source](19_lifts.md#9_flags/19_lifts::def::source), [9_flags/6_names::def::name](6_names.md#9_flags/6_names::def::name), [9_flags/6_names::def::occurrence](6_names.md#9_flags/6_names::def::occurrence)

**Lemma (Names on incident vertices).**
If $z=(U,A_z)\le y=(Y,A_y)$, the terminal $A_y$ is an occurrence in $A_z[Y]$ and the restriction

$$
 N(A_z)\to N(A_y)
$$

is injective, using the complementary projection for the change of scalar.

**Proof.**

Follow the two universal chains in parallel. At the initial prefixes the assertion is [ordinary_restriction](6_names.md#9_flags/6_names::lem::ordinary_restriction). The prefixes are nested over the two scalars by [synchronization](19_lifts.md#9_flags/19_lifts::lem::synchronization), using their common upper terminal.
Suppose the assertion holds for a lower prefix $D$ and upper prefix $L$. In the current sign let $R$ be the entire list activated in $D$. Its restriction to $L$ is independent by induction.
In $L$ first impose this sublist with the projected origins. These agree with the origins of its own activation since $A_y$ fixes both, and covers the upper scalar.

Put $D'=D(R)$ and $L'=L(R|_L)$. By [exchange](6_names.md#9_flags/6_names::lem::exchange), $L'$ is obtained from $D'[Y]$ by the remaining occurrence cuts and

$$
 N(D)\simeq N(L)\times_{N(L')} N(D').
$$

In particular $N(D')\to N(L')$ is injective. A class $w$ in its kernel would supply a pair $(0,w)$ in the pullback. This pair comes from a class on $D$ vanishing on $L$, hence zero by induction.

Next impose the rest of the upper activation, a complement of the common list in the current sign. It remains independent by [cut](6_names.md#9_flags/6_names::lem::cut).
Suppose $w\in N(D')$ vanishes after this last restriction. In the opposite sign its image on $L'$ must already vanish, so $w$ is zero in that sign. In the current sign its image on $L'$ lies in the span of the remaining names by the kernel formula of [cut](6_names.md#9_flags/6_names::lem::cut).
In particular it is the image of some $u\in N(L)$ of that sign. The pair $(u,w)$ lifts to a name on $D$. Every name of this sign on $D$ vanishes on $D'$ by the choice of $R$, so again $w=0$.
The upper child is obtained by the indicated additional cuts, completing the induction. $\blacksquare$

---

<a id="9_flags/21_normalizer::def::intermediate"></a>`def::intermediate` << [9_flags/19_lifts::def::source](19_lifts.md#9_flags/19_lifts::def::source), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Definition (Compatible intermediate frames).**
Between $z=(U,A_z)$ and $y=(Y,A_y)$ take three pairwise orthogonal full paired blocks $F_1,F_2,F_3$ in $Y$ off $U$. Use intermediate vertices $z_i$ over $U+F_i$ and $z_{ij}=z_{ji}$ over $U+F_i+F_j$ satisfying

$$
 z\le z_i\le z_{ij}\le y,\qquad
 z\le z_j\le z_{ij}\le y\qquad(1\le i<j\le3).
$$

Write

$$
 L_z(y)=A_z\cap N_H(A_y)
$$

and similarly at each intermediate vertex. This is the stabilizer of $y$ in $A_z$ since the scalar fixed spaces determine its frame. The $L_{z_i}(y)$ lie inside $L_z(y)$ because incidence reverses inclusion of terminals. For a perfect group $D$ over one supported scalar and an occurrence $L$ in it put

$$
 \mathcal V_D(L)=\ker\big(N(D)\to N(L)\big)
$$

for its signed vanishing spaces.

---

<a id="9_flags/21_normalizer::lem::two_blocks"></a>`lem::two_blocks` << [def::intermediate](#9_flags/21_normalizer::def::intermediate), [9_flags/6_names::def::occurrence](6_names.md#9_flags/6_names::def::occurrence)

**Lemma (Two restrictions at the upper scalar).**
Let $D=A_z[Y]$ and $D_i=A_{z_i}[Y]$. For distinct $i,l$ one has $\langle D_i,D_l\rangle=D$. The same assertion holds between $z_i$ and $y$ with the two further blocks $F_l,F_h$ and their vertices $z_{il},z_{ih}$ for $\{i,l,h\}=\{1,2,3\}$. The three signed spaces $\mathcal V_D(D_i)$ have direct sum in $N(D)$.

**Proof.**

By [persistence](#9_flags/21_normalizer::lem::persistence) and [ordinary_restriction](6_names.md#9_flags/6_names::lem::ordinary_restriction) the two smaller groups are occurrences in $D$. Their join covers the same scalar and is an occurrence, since the relative grades to either smaller group are thin.
If proper, there is a nonzero name $w$ on $D$ vanishing on the join by [cut](6_names.md#9_flags/6_names::lem::cut). For each $a\in\{i,l\}$ put $E_a=A_z[U+F_a]$. The group $A_{z_a}$ is an occurrence in $E_a$, so [mixed](6_names.md#9_flags/6_names::lem::mixed) gives

$$
 N(E_a)\simeq N(D)\times_{N(D_a)} N(A_{z_a}).
$$

The pairs $(w,0)$ give names on $E_i$ and $E_l$. They agree on the restriction off the sum of the two blocks by ordinary injectivity, since they agree after restriction at $Y$.
Paste by [ordinary](6_names.md#9_flags/6_names::lem::ordinary). The resulting nonzero name on $A_z$ vanishes on $A_{z_i}$, contradicting [persistence](#9_flags/21_normalizer::lem::persistence).
The proof uses only the two individual intermediate vertices, so it applies also with $z_i$ as the lower vertex.

It follows that $\mathcal V_D(D_i)\cap\mathcal V_D(D_l)=0$. Indeed, a representative of a common class can be made zero on both groups since $D_i,D_l$ contain $A_y$ with full upper scalar, forcing the same origin.
The join then makes it zero on $D$. For a relation among three vanishing classes restrict to $D_1$. The two remaining terms there are negatives of one another and vanish respectively on $A_{z_{12}}[Y]$ and $A_{z_{13}}[Y]$.
The same join argument in $D_1$ makes both restrictions zero. Pairwise independence now makes the original terms zero. $\blacksquare$

---

<a id="9_flags/21_normalizer::lem::lower_kernel"></a>`lem::lower_kernel` << [def::intermediate](#9_flags/21_normalizer::def::intermediate), [9_flags/6_names::def::name](6_names.md#9_flags/6_names::def::name)

**Lemma (Full lower kernel).**
For the indicated intermediate vertices,

$$
   P_{A_z}=\langle P_{A_{z_i}}:1\le i\le3\rangle .
$$

**Proof.**

Write $P=P_{A_z}$ and $P_i=P_{A_{z_i}}$. It suffices to show that every homomorphism $\alpha:P\to k$ killing the three $P_i$ is zero, since any proper subgroup of a finite $p$-group lies in a normal subgroup of index $p$. Put

$$
 E_i=A_z[U+F_i],\qquad M_i=P_{E_i},\qquad
 E_{il}=A_z[U+F_i+F_l].
$$

On $M_i$ the map $\alpha$ factors through $M_i/(P_i\Phi(M_i))$, where $\Phi$ denotes the Frattini subgroup. This quotient is the one in part 2 of the proof of [cut](6_names.md#9_flags/6_names::lem::cut) with $F=E_i$ and $L=A_{z_i}$, an occurrence by [persistence](#9_flags/21_normalizer::lem::persistence). It is a semisimple sum of signed moving modules.
Its scalar maps to signed simples are exactly the translations of names in $\mathcal V_{E_i}(A_{z_i})$ by [translations](6_names.md#9_flags/6_names::lem::translations). Choose an $E$-basis $w_{i,b}$ of those names in each sign and write

$$
 \alpha(a)=\sum_b \ell_{i,b}\big(w_{i,b}(a)\big),\qquad a\in M_i .
$$

Here $w_{i,b}(a)$ denotes the translation and each $\ell_{i,b}$ is just an additive functional on the corresponding signed complement of $U+F_i$. No scalar equivariance of $\alpha$ is needed.

Compare these expressions on $P_{E_{il}}$ for $i\ne l$. The restriction of each basis list is independent, and the two restricted spans have zero intersection. Indeed agreeing classes on $E_{il}$ paste to a class on $A_z$ by [ordinary](6_names.md#9_flags/6_names::lem::ordinary), which must vanish by [persistence](#9_flags/21_normalizer::lem::persistence) because the class on $E_i$ vanishes on $A_{z_i}$.
Thus the two restricted lists give a full joint translation image by [translations](6_names.md#9_flags/6_names::lem::translations). The old coordinates on the omitted axes are zero on $E_{il}$ by perfection.

Set every restricted translation on side $l$ to zero and vary just one on side $i$. Equality of the two expressions for $\alpha$ forces the corresponding $\ell_{i,b}$ to vanish on the signed complement of $U+F_i+F_l$.
There are two possible $l\ne i$, and their blocks are disjoint. The two complementary spaces span the whole signed space for $E_i$. Hence $\alpha|_{M_i}=0$ for every $i$.
Two ordinary kernels already generate $P$ by [kernel_join](6_names.md#9_flags/6_names::lem::kernel_join), proving the result. $\blacksquare$

---

<a id="9_flags/21_normalizer::lem::centralizers"></a>`lem::centralizers` << [def::intermediate](#9_flags/21_normalizer::def::intermediate), [9_flags/6_names::def::occurrence](6_names.md#9_flags/6_names::def::occurrence)

**Lemma (Three centralizers).**
Let $D$ be a perfect $p$-cover with kernel $R$ over one supported scalar $S$. Let $T\le D$ be of order prime to $p$, with no common nonzero fixed vector in either moving sign. Suppose three occurrences $D_i$ over $S$ contain $T$ and the three vanishing spaces $\mathcal V_D(D_i)$ have direct sum. Then

$$
 C_R(T)=\langle C_{R\cap D_i}(T):1\le i\le3\rangle .
$$

**Proof.**

Induct on the total cut length. An empty path gives the assertion at once. We first prove it when all three lengths are one.

1. **Lifting one functional.** Suppose a homomorphism $\alpha:C_R(T)\to k$ vanishes on the three indicated subgroups. Center each defining cocycle at the origin fixed by its occurrence.
   Write $\lambda_i$ for that centered cocycle, $K_i$ for the kernel of its translation on $R$ and $R_i=P_{D_i}$. We have $C_R(T)\le K_i$ because the translation of an element centralizing $T$ is $T$-fixed. The group $K_i$ normalizes $D_i$ since $D_i$ is the terminal of the zero stabilizer.
   In particular $R_i\triangleleft K_i$ and $[K_i,D_i]\le R_i$. Thus $T\le D_i$ acts trivially on $K_i/R_i$. By [complements](5_cycles.md#9_flags/5_cycles::lem::complements) we have

   $$
     K_i/R_i=(K_i/R_i)^T\simeq C_{K_i}(T)/C_{R_i}(T)
                           =C_R(T)/C_{R_i}(T).
   $$

   Hence $\alpha$ gives a homomorphism $\alpha_i:K_i\to k$ through $K_i/R_i$. It is invariant under $D_i$.

   On $K_i\cap K_l$ the two maps agree. Their difference is $T$-invariant and kills the whole $T$-centralizer, so any nonzero image would contradict the surjection of centralizers onto the fixed points of that image, again by [complements](5_cycles.md#9_flags/5_cycles::lem::complements).

2. **Accounting for mixed commutators.** The joint translation image of the three defining names is full by independence and [translations](6_names.md#9_flags/6_names::lem::translations).
   In particular $K_1K_2=R$. Let $K_0=K_1\cap K_2$ and denote the common restriction to it by $\alpha_0$. It is invariant under $R$, because its two extensions are homomorphisms on $K_1$ and $K_2$. The function

   $$
      (a,b)\longmapsto\alpha_0([a,b]),\qquad a\in K_1,\quad b\in K_2
   $$

   is additive in each argument by the commutator identities and this invariance. It vanishes if one argument belongs to $K_0$, since the corresponding commutator belongs to the derived group of $K_2$ or $K_1$.
   This is where we use a third group. The map $\lambda_3$ on $K_0$ has full image, because we may prescribe zero translations for the first two names and any translation for the third. Multiply $a$ and $b$ separately by elements of $K_0$ to make both new arguments lie in $K_3$. Their commutator lies in $K_0\cap K_3$, where $\alpha_0$ agrees with $\alpha_3$. Its evaluation under this homomorphism on $K_3$ is zero.

   Consequently $\alpha_1,\alpha_2$ paste to a homomorphism on $R$. Explicitly assign $\alpha_1(a)+\alpha_2(b)$ to $ab$. Agreement on $K_0$ gives independence of the expression, and commuting a factor across the other costs a commutator of zero evaluation.
   For $i=1,2$ the restriction to the normal subgroup $K_i$ is $\alpha_i$, invariant under $D_i$. Inner conjugation by $R$ preserves the homomorphism. Hence $D=R D_i$ preserves this restriction. Since $K_1K_2=R$, the homomorphism is $D$-invariant.

   Such an invariant homomorphism on $R$ is zero. A nonzero one gives, after quotienting by its kernel, a central elementary extension of the scalar splitting by [scalar_extensions](../8_chart/4_extensions.md#8_chart/4_extensions::lem::scalar_extensions), contradicting perfection.
   Thus $\alpha=0$. Testing homomorphisms to $k$ suffices by the same maximal-subgroup property used in [lower_kernel](#9_flags/21_normalizer::lem::lower_kernel).

3. **Longer cut paths.** If one path, say the first, has length greater than one, let $D'$ be its first cut at a name $t$. The name stays nonzero on $D_2,D_3$ by directness.
   For $i=2,3$ put $D_i'=(D_i\cap D')^\infty$. By [exchange](6_names.md#9_flags/6_names::lem::exchange), this is an occurrence of $D'$ of the original $i$th length, and its vanishing space there is the restriction of $\mathcal V_D(D_i)$.
   Each $D_i'$ contains $T$ because the corresponding intersection covers $S$, contains $T$ and has $p$-group quotient by its terminal.

   In $D'$ the three groups $D_1,D_2',D_3'$ again have vanishing spaces in direct sum. Indeed restrict a putative relation further to $D_1$. The sum of the two old terms from $D_2,D_3$ must belong to $\mathcal V_D(D_1)$, so both old terms are zero by the original directness.
   Induction inside $D'$ proves that $C_{P_{D'}}(T)$ is generated by subgroups of the required three centralizers. Now apply induction inside $D$ with the first path shortened to $D'$ and the other two unchanged.
   The first vanishing space only shrinks. Both calls reduce the total cut length. In $D'$ the first path has lost one step, while for the second call in $D$ it has been reduced to one step. This proves the claim. $\blacksquare$

---

<a id="9_flags/21_normalizer::lem::torus"></a>`lem::torus` << [9_flags/19_lifts::def::source](19_lifts.md#9_flags/19_lifts::def::source), [9_flags/19_lifts::def::start](19_lifts.md#9_flags/19_lifts::def::start)

**Lemma (A coprime subgroup determines a terminal).**
On a full complement of dimension at least two there is a scalar subgroup of order prime to $p$ having no nonzero fixed vector on either signed space. Let $X\ge B$ be a full frame with the stated exterior spare. If $T\le H$ of order prime to $p$ projects into $S_X$ and has this property off $X$, there is a unique allowed terminal in the relative source at $X$ containing $T$.
For $X\le Y$ and two such subgroups $T_Y\le T_X$, the terminals are incident.

**Proof.**

Partition the complement into blocks of dimension two, using one three-dimensional block if needed. On each block of dimension $e$ take multiplication by the norm-one elements of $\mathbb F_{q^e}$.
This is a determinant-one action of order $(q^e-1)/(q-1)$ prime to $p$. Every nonidentity multiplication has invertible difference from one, as does its dual. The product of the block groups works.

The quotient of $H\cap\pi^{-1}S_X$ by its perfect terminal $H[X]$ is a $p$-group, so $T\le H[X]$. Take any allowed terminal inside $H[X]$ by [retention](19_lifts.md#9_flags/19_lifts::thm::retention).
Lift $\pi(T)$ in it and then use conjugacy by the kernel of $H[X]$ from [complements](5_cycles.md#9_flags/5_cycles::lem::complements) to put the actual $T$ into a conjugate terminal.

At every activation of a chain ending in a terminal containing $T$, each chosen moving origin is $T$-fixed. Two fixed origins would differ by a vector fixed for the linear action of $T$, which is zero. Thus the choice, when possible, is forced at each step. Induction through the word proves uniqueness.
For nested frames compare the prefixes in the proof of [synchronization](19_lifts.md#9_flags/19_lifts::lem::synchronization). Both the restricted old and the new origin at each step are fixed by $T_Y$, so they agree on the new moving quotient.
The remaining coordinates vanish on the new prefix by perfection of that prefix. This proves the nested terminal assertion without requiring $T_Y$ itself to be perfect. $\blacksquare$

---

<a id="9_flags/21_normalizer::thm::generation"></a>`thm::generation` << [def::intermediate](#9_flags/21_normalizer::def::intermediate)

**Theorem (Generation in the actual normalizer).**
For the three compatible intermediate blocks between $z$ and $y$ one has

$$
        L_z(y)=\langle L_{z_1}(y), L_{z_2}(y), L_{z_3}(y)\rangle.
$$

**Proof.**

1. **Scalar images.** By [retention](19_lifts.md#9_flags/19_lifts::thm::retention), each image is the full setwise stabilizer of $Y$ inside the scalar off its own lower frame.
   In paired coordinates the image for $z$ consists of arbitrary invertible blocks on $Y$ off $U$ and outside $Y$, with product of determinants one. Choose bases adapted to all three $F_i$.
   Every elementary addition inside the first block misses at least one of the three $F_i$. Elementary additions in the second miss them all. Diagonal determinant corrections on a single axis of each part also miss a block.
   These elements generate the required image by elimination. If the inner block is empty the exterior scalar suffices.

2. **The kernel modulo the ordinary restriction.** Put

   $$
     \begin{aligned}
       D&=A_z[Y], & D_i&=A_{z_i}[Y],\\
       P&=P_{A_z}, & P_i&=P_{A_{z_i}},\\
       R&=P_D, & R_i&=P_{D_i},\\
       J&=P\cap N_H(A_y), & J_i&=P_i\cap N_H(A_y).
     \end{aligned}
   $$

   The group $R$ is normal in $P$ by [restriction](../8_chart/1_frames.md#8_chart/1_frames::lem::restriction). An element of $P$ transports $A_y$ to another allowed terminal over $Y$ in $A_z$.
   Its motion can be corrected by $R$ using [retention](19_lifts.md#9_flags/19_lifts::thm::retention) at $Y$ within the relative source of $A_z$. Thus $P=R J$. Likewise $P_i=R_i J_i$ with $R_i\le R$.
   The map $J\to P/R$ now gives

   $$
     J/(J\cap R)\simeq P/R=\langle P_i R/R:1\le i\le3\rangle
                          =\langle J_i R/R:1\le i\le3\rangle ,
   $$

   using [lower_kernel](#9_flags/21_normalizer::lem::lower_kernel). We still have to generate $J\cap R$ inside $J$.

3. **The remaining kernel.** Choose $T\le A_y$ lifting a coprime subgroup with no fixed moving vector on the complement of $Y$, by [torus](#9_flags/21_normalizer::lem::torus) and [complements](5_cycles.md#9_flags/5_cycles::lem::complements). We have

   $$
       R\cap J=P_{A_y} C_R(T).
   $$

   Indeed for $a\in R\cap J$, the conjugate $aTa^{-1}$ lies in $A_y$ and projects isomorphically to the same subgroup as $T$. Correct by $P_{A_y}$ to normalize $T$ by coprime conjugacy.
   The corrected element has trivial scalar, hence centralizes $T$. Conversely any element centralizing $T$ in $R$ preserves the unique allowed terminal at $Y$ containing $T$. The same identity holds at each $D_i$.

   All $D_i$ contain $A_y$ and are occurrences in $D$ by [persistence](#9_flags/21_normalizer::lem::persistence) and [ordinary_restriction](6_names.md#9_flags/6_names::lem::ordinary_restriction).
   The direct sum in [two_blocks](#9_flags/21_normalizer::lem::two_blocks) gives the hypotheses of [centralizers](#9_flags/21_normalizer::lem::centralizers). Thus $C_R(T)$ is generated by the $C_{R_i}(T)\le J_i$.
   Since $P_{A_y}$ belongs to every $J_i$, the remaining kernel is generated as well. Combining with the scalar images gives the desired equality. $\blacksquare$

---

<a id="9_flags/21_normalizer::def::stability"></a>`def::stability` << [9_flags/1_interval::def::chains](1_interval.md#9_flags/1_interval::def::chains), [def::intermediate](#9_flags/21_normalizer::def::intermediate), [9_flags/10_type::def::field_type](10_type.md#9_flags/10_type::def::field_type)

**Definition (Strong stability at an anchor).**
Use an $H$-equivariant covariant system of finite abelian $p$-groups on an invariant range of vertices containing $x=(X,A_x)$. Equivariance means that transports commute with incidences and compose as the group action.
For $z\le x$ a coefficient $v\in M(x)$ is **strongly stable at $z$** if, writing $i_{xy}$ for incidence, we have

$$
   g\,i_{xy}(v)=i_{xy}(v)
    \qquad\text{for every } y\ge x\text{ in the range and every }g\in L_z(y).
$$

This includes $y=x$. At a larger $y$ the tested element $g$ need only fix $y$ and lie in $A_z$. It may move $x$. The supporting vertex $z$ may lie below the range. Put

$$
 \Gamma_x=N_H(A_x),\qquad
 G_x=\Gamma_x\cap \pi^{-1}\mathrm{SL}_E(X\ominus B),
$$

using the scalar supported on the paired part of $X$ off the base. By [retention](19_lifts.md#9_flags/19_lifts::thm::retention) this is a full preimage surjecting to that supported group.

---

<a id="9_flags/21_normalizer::lem::stability_rules"></a>`lem::stability_rules` << [def::stability](#9_flags/21_normalizer::def::stability)

**Lemma (Transport and enlargement of supports).**
When $z$ is in the range, the image at $x$ of a coefficient at $z$ fixed by $A_z$ is strongly stable at $z$. Strong stability passes from $z$ to any intermediate support $z\le z'\le x$. Transport by $g\in\Gamma_x$ carries stability at $z$ to stability at $gz$. Stability at all three compatible intermediate vertices $z_i$ inside $x$ implies stability at $z$.

**Proof.**

In the first case an element of $L_z(y)$ fixes $z$ and $y$ and acts trivially on the indicated source entry, so fixes its incidence at $y$. The second assertion follows by inclusion $A_{z'}\le A_z$.
For transport use $g L_z(y)g^{-1}=L_{gz}(gy)$ and invariance of the permitted range. For the last assertion apply [generation](#9_flags/21_normalizer::thm::generation) at every $y\ge x$, since the compatible intermediate vertices up to $x$ also lie below such $y$. $\blacksquare$

---

<a id="9_flags/21_normalizer::lem::fixed_vertex"></a>`lem::fixed_vertex` << [def::stability](#9_flags/21_normalizer::def::stability), [9_flags/10_type::def::field_type](10_type.md#9_flags/10_type::def::field_type)

**Lemma (Compression at one fixed anchor).**
Suppose $M(x)$ has pure type $(0,d)$ under $G_x$. Take $d$ integral, as we may by rounding down. Write

$$
          D=16d+2,\qquad t=100000D .
$$

If $v\in M(x)$ is strongly stable at $z\le x$ and

$$
      \operatorname{rk}X-\operatorname{rk}Z\ge 2t+2 ,
$$

where $Z$ is the frame of $z$, then $v$ is a sum of coefficients at the same $x$, each strongly stable at a vertex below $x$ of relative rank less than $2t$. All summands lie in the additive $G_x$-span of $v$. In particular an invariant subgroup containing $v$ retains the decomposition.

**Proof.**

1. **Frames for one reduction.** Suppose the current support has relative rank $u\ge2t$. Choose a full core $W_0$ in $Z$ containing $B$ and split the rest of $Z$ into $t$ paired input blocks of rank two.
   Write $I_i$ for input $i$. In $X$ off $Z$ reserve $t/2$ output blocks $O_j$ and $t/2$ auxiliary blocks $U_j$, all of rank two. This uses $2t$ axes. The remaining part of $X$ off these blocks and $Z$ has rank at least two. Split it into pairs with at most one triple. Do the same outside $X$.

   Use the graph constructed in [neighbors](2_matching.md#9_flags/2_matching::lem::neighbors) from the inputs to the outputs. Its edges can be colored with sixteen colors so that each color is a matching. In the construction use as color the bijection and the slot at the output, retaining one color for each surviving edge after removing parallel edges.
   Choose a common coordinate identification on the rank-two blocks. To the edge $(i,j)$ assign the block cycle $(I_i,O_j,U_j)$ if $p\ne3$ and the interchange $(I_i,O_j)$ if $p=3$. These have determinant one since the blocks have even rank. Each has order prime to $p$ and sends its input to its output. All edges of a matching give disjoint permutations, since the auxiliary block belongs to the output.

2. **A compatible family of actual terminals.** Put one norm-one torus on each block off $W_0$ as in [torus](#9_flags/21_normalizer::lem::torus), using identical tori in the matched coordinates.
   Lift the subproduct off $Z$ inside $L_z(x)$, possible by [retention](19_lifts.md#9_flags/19_lifts::thm::retention) and [complements](5_cycles.md#9_flags/5_cycles::lem::complements).
   Its part off $X$ lies in $A_x$ because the quotient of $\Gamma_x\cap\pi^{-1}S_X$ by $A_x$ is a $p$-group. Indeed $A_x$ is normal there and covers $S_X$. The full scalar torus product preserves $X$ setwise, so lift it in $\Gamma_x$, correcting by the kernel there to agree with the first lift on the prescribed subproduct.

   For each union $C$ of $W_0$ with any collection of the blocks in $X$ use the terminal containing the corresponding lifted torus off $C$. Existence, uniqueness and nesting are given by [torus](#9_flags/21_normalizer::lem::torus). These choices include the specified $z$ and $x$ and give all compatible intermediate vertices needed below.

3. **Actual permutations and their degrees.** Fix an order of colors. Within a color the disjoint block cycles commute and normalize the scalar torus product. The group generated by that product and these cycles is of order prime to $p$, since the torus is normal and the quotient is an image of the product of cycle groups.
   Lift this group in $\Gamma_x$, matching the actual full torus lift by kernel conjugacy using [complements](5_cycles.md#9_flags/5_cycles::lem::complements). Each lifted cycle $g_e$ belongs to $G_x$ and normalizes the designated torus, permuting its factors as prescribed.
   Every resulting product transports the designated actual terminals according to its scalar block permutation, by uniqueness in [torus](#9_flags/21_normalizer::lem::torus).

   Within each single color, the operator

   $$
      \prod_{e\text{ of that color}}\big(1+b_e(g_e-1)\big)
   $$

   on $M(x)$ is a polynomial of degree at most $d$ in the activation bits $b_e$. Indeed products of $d+1$ such differences vanish by the disjoint-block test [coprime](10_type.md#9_flags/10_type::lem::coprime), using the empty mark in the supported scalar and pure type $(0,d)$.
   This holds at the full group exponent. Multiplication in the fixed color order now gives degree at most $16d=D-2$. No commutation across colors is needed.

4. **Covering two specified inputs.** Let $b_i$ be the indicator of selection of input $i$ and $A$ the set of selected inputs. On a matching with indicators $x_{ij}$ put $b_e=b_i x_{ij}$ for $e=(i,j)$. Apply the ordered product from part 3 to $v$, obtaining a value $F(b,\xi)$ of degree at most $D-2$ in the matching indicators and also of degree at most $D-2$ in the selection bits. Here $\xi=(x_{ij})$ denotes the indicator array.

   Take the integer weights of [signed](2_matching.md#9_flags/2_matching::lem::signed), available since $10^{-4}t=10D$. Write $f(b)=\mathbb E F(b,\xi)$ and $m_i=\sum_{j\sim i}x_{ij}$. For any $R\subseteq A$ of size at most two,

   $$
        f(b)=\mathbb E\bigg[\bigg(\prod_{i\in R}m_i\bigg)F(b,\xi)\bigg].
   $$

   Indeed insert the factors successively. Before each insertion the degree in matching indicators is at most $D-1$. Each $m_i$ is the indicator that $i$ is matched. Thus the same $f(b)$ is a sum with integer weights of actual translates using only matchings covering $R$. This works in the given abelian group, and $f(0)=v$ by total mass one.

5. **Removing more inputs.** For $R\subseteq A$ put

   $$
         C(R)=W_0+\sum_j O_j+\sum_{i\notin R}I_i .
   $$

   We claim strong stability of $f(b)$ at the designated vertex over $C(R)$. For $|R|\le2$, use part 4. In each contributing translate the selected matched inputs go to their outputs, and all other inputs stay put. The scalar image of $Z$ is therefore in $C(R)$. The transported terminal is the designated one there at the image frame. By transport and enlargement in [stability_rules](#9_flags/21_normalizer::lem::stability_rules) each such translate has the required stability.

   For $|R|\ge3$ choose any three different $i$ in $R$. By induction each of the three vertices over $C(R\setminus\{i\})=C(R)+I_i$ gives stability. These vertices are compatible by the construction of part 2, including their two-block unions. Apply [generation](#9_flags/21_normalizer::thm::generation) at every required upper vertex. This proves the claim, in particular for $C=C(A)$.

6. **Rank decrease.** Reduce the polynomial $f$ on the bits by $b_i^2=b_i$ and expand in the complementary bits $1-b_i$. Every coefficient of this expansion is an integral combination of values with at most $D-2$ zero bits. More explicitly, with $\mathbf 1_J$ the indicator of $J$, subset inversion gives

   $$
      v=f(0)
       =\sum_{\substack{T\subseteq\{1,\ldots,t\}\\ |T|\le D-2}}
          \ \sum_{J\subseteq T}(-1)^{|T|-|J|}
                     f(\mathbf 1-\mathbf 1_J).
   $$

   This holds over every abelian coefficient group by cancellation of the subset sums. For the indicated values, $C$ consists of a core of relative rank $u-2t$, at most $D-2$ input pairs and all $t/2$ output pairs. Thus its relative rank is at most

   $$
       (u-2t)+2(D-2)+t=u-t+2(D-2)<u.
   $$

   Apply the construction again to each term whose support rank is at least $2t$. The anchor does not change, the spare increases, and the orbit span stays inside the original one. Induction on the rank proves the assertion. $\blacksquare$
