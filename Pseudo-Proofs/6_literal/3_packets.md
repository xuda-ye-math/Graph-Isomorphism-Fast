---
namespace: 6_literal/3_packets
imports:
  - ../3_interfaces/1_model.md
  - 1_prefix.md
  - 2_affine.md
---

# Affine packets with an active kernel

The reduction of [HJ](../references.md#references::ref::HJ) handles a shared-identity kernel that can change the linear part of the affine test. It separates the action of the true kernel $A=A_0$ from the possibly larger action of the envelope kernel $B$. A **packet** here is the part of the coefficient space belonging to one rational isotypic component, across all occurrences where it is present. A local tuple at one occurrence can determine the transport of that entire component.

An **anchor** is a local tuple kept as a variable in a higher projection. The two uses in this module have different witnesses.

* When $A$ acts linearly trivially and $m(B)$ has order prime to $p$, the anchor keeps a common linear reading. The witnesses can be in the envelope.
* When $A$ acts nontrivially, the anchor asks whether its local tuple can come from a true map satisfying a packet point condition. This gives a necessary condition at a local occurrence.

---

<a id="6_literal/3_packets::def::occurrences"></a>`def::occurrences` << [3_interfaces/1_model::def::task](../3_interfaces/1_model.md#3_interfaces/1_model::def::task), [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint), [6_literal/1_prefix::def::fixed](1_prefix.md#6_literal/1_prefix::def::fixed)

**Definition (Incidences of one irreducible comparison).**
Write $A=A_0$ at the current entrance. We use a family of occurrences $(i,j)$, with the second designation absent when unnecessary. The parent and decorated path of $i$ are shared. The sibling designation $j$ moves by the higher action. The actual common local tuple is denoted by $x_i$, including the corresponding position, decorations and top.
Every linear action at $(i,j)$ is read from that tuple. A displacement at $(i,j)$ may use a further specified map there. Write $M_{ij}$ for the local summand and $M=\bigoplus_{i,j}M_{ij}$ for the full direction. A linear map $m_{ij}(x_i)$ goes from $M_{ij}$ to the summand at the transported occurrence.

Unless a reduction explicitly allows reducible summands, the coefficient summands are in one prime characteristic and are irreducible for the corresponding **true** fixed-occurrence action. They form one transported family under the attained comparison. An arbitrary invariant list can be treated successively, using one orbit of simple quotients of the current local directions at a time.

After prescribing zero on the quotient, pass to its kernel on the attained fiber. The raw condition just imposed is retained on the original occurrences. Recompute simple quotients when an intervening strict restriction changes the group. The local linear action always uses the common tuple, also on the transported subquotients.

We work with the actual whole tuples when pinning a local action. If two source copies have the same fixed-position group $F$ and are to have equal images under a homomorphism $f$, the allowed pairs on the homogeneous side form

$$
  \{(u,v)\in F^2:f(u)=f(v)\}=\operatorname{diag}(F)\,(1\times\ker f).
$$

On a fixed cross use a common occurrence transport. Thus this equality uses a permutation preimage even when $f$ is a matrix action without a specified small faithful permutation realization. Further restrictions on the pair use [fixed](1_prefix.md#6_literal/1_prefix::def::fixed).

---

<a id="6_literal/3_packets::lem::prime"></a>`lem::prime` << [def::occurrences](#6_literal/3_packets::def::occurrences), [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint)

**Lemma (Normal nilpotent ambiguity).**
Suppose $m(A)=1$ on an irreducible comparison. Then $m(B)$ is nilpotent of order prime to the coefficient characteristic $p$. More generally, if $U\triangleleft D$ and both are normal in an irreducible linear group $F$ over $\mathbb F_p$, with $D/U$ nilpotent, then $C_D(U)$ is nilpotent of order prime to $p$.

**Proof.**

In the first assertion $B$ fixes all occurrences. At an individual one the linear image of $B$ is normal in the full irreducible image and factors through $B_i/A_i$, using the actual current occurrence projection with its top. This quotient is nilpotent by [difference](1_prefix.md#6_literal/1_prefix::cor::difference). A normal nilpotent subgroup of an irreducible linear group has characteristic Sylow $p$-subgroup.

This Sylow is normal in the full group, and has a nonzero fixed vector by orbit counting on a nonzero vector space in characteristic $p$. Its fixed space is invariant under the full group and is therefore the whole space. The Sylow is trivial. The joint image of $B$ lies in the product of these nilpotent $p'$-groups, proving the claim.

For the second assertion the map of $C_D(U)$ into $D/U$ has kernel $Z(U)$, central in $C_D(U)$. A central extension of a nilpotent group is nilpotent, by one further step of the lower central series. This centralizer is normal in $F$, so the same Sylow argument applies. $\blacksquare$

---

<a id="6_literal/3_packets::def::packet"></a>`def::packet` << [def::occurrences](#6_literal/3_packets::def::occurrences), [6_literal/2_affine::def::return](2_affine.md#6_literal/2_affine::def::return), [6_literal/1_prefix::def::prefix](1_prefix.md#6_literal/1_prefix::def::prefix), [6_literal/1_prefix::def::translation](1_prefix.md#6_literal/1_prefix::def::translation)

**Definition (Operations used by the packet reductions).**
Assume the fixed-address and shorter operations of [prefix](1_prefix.md#6_literal/1_prefix::def::prefix), the pure operation of [translation](1_prefix.md#6_literal/1_prefix::def::translation), and the applicable affine operations with all their hypotheses, including the witness and support data of [return](2_affine.md#6_literal/2_affine::def::return) on the indicated remainders. Keep both true and literal actions with narrowings on the specified real projections.

Require $h$ to be determined on the envelope by the whole higher action and the prescribed paths, also in all uses with $m(B)\ne1$. A fixed anchor is taken higher when added to $h$.

At a fixed local anchor $v_i$ its whole stationary readings are higher data. Its movement is on a real projected tuple in the appropriate group, with no independent stationary permutations. When a witness comparison uses a copied reference it specifies whether the ordered point conditions belong to that reference.

For a general shared-linear input we additionally allow the local-map task on its common occurrence $i$. This additional operation is never used to implement an elementary chief condition inside that very local-map task.

---

<a id="6_literal/3_packets::prop::coprime"></a>`prop::coprime` << [def::packet](#6_literal/3_packets::def::packet), [3_interfaces/1_model::def::system](../3_interfaces/1_model.md#3_interfaces/1_model::def::system), [6_literal/2_affine::def::return](2_affine.md#6_literal/2_affine::def::return)

**Proposition (Comparing a packet with prime-to-coefficient ambiguity).**
Suppose on the tested raw direction $M$ that $m(A)=1$ and $N=m(B)$ is a nilpotent $p'$-group. The local summands need not now be irreducible. Put

$$
       P_B=d(B\cap\ker m),\qquad D=d(A)^\perp,\qquad D'=P_B^\perp.
$$

Use the operations in [packet](#6_literal/3_packets::def::packet) without its extra local-map task.

1. Anchored pure translations, prefix joins and central discrepancies give exactly the true maps satisfying $d\in P_B$, with all of $A$ available.
2. The remaining dual is $D/D'$ with its **original** translation spaces. The second form of [return](2_affine.md#6_literal/2_affine::def::return) on this dual gives the whole zero answer. If $B=A$ use the pure operation directly.

**Proof.**

1. **Linear equality before each zero.**
   The additive group $P_B$ is the translation image in the affine image of $B$. It is a submodule for $N$ and is transported by all the actual maps, by conjugating translations. On $M/P_B$ the affine action of $B$ factors through $N$. Every $\mathbb F_p N$-module is semisimple here. Indeed average a projection to any invariant subspace over $N$ to obtain an invariant complement. Thus $M$ and $P_B$ split by the rational $N$-types.

   For a type $\lambda$ occurring in one local summand its linear kernel there on that type equals its kernel on the whole $M_\lambda$. Both are kernels on sums of the same simple type. In the quotient by $P_B$ that kernel acts also with zero offset on the type. Its affine image there is a subgroup of translations and has order prime to $p$.

   At a fixed alignment $i\to i'$ choose a variable $v_i$ in the whole local table with its indicated top, shared across every incidence $j$. For each displayed $(i,j,\lambda)$ require a witness $u$ in the **literal envelope** over the indicated $h$, with

   $$
       m_{ij}(u_i)=m_{ij}(v_i),\qquad
       \operatorname{pr}_{\lambda'}d(u)=0
   $$

   on the entire destination type $\lambda'$. The first equality is on the displayed occurrence and the second includes every occurrence of the type. In particular, with $M_{ij,\lambda}=M_{ij}\cap M_\lambda$, the second equality ranges over all target positions $(r,s)$ with $M_{rs,\lambda'}\ne0$. A different displayed incidence can have its own witness.
   The local type move through $v_i$ is well defined. The type carried by an actual transport is determined at its displayed nonzero summand, since the decomposition by $N$ there is the restriction of the global isotypic decomposition. Also $N$ fixes its own rational type names. In particular all envelope lifts of a common $h$ induce the same move of these names.

   Write $g$ for the top value of $h$. Hold $(g,v_i)$ as higher data and $(h,v_i)$ as the shared movement. Prescribe the first equality by the actual map preimages of [occurrences](#6_literal/3_packets::def::occurrences). At $(h,v_i)=1$ the witness belongs to $B$ and acts linearly trivially on the displayed summand. By the kernel identity it acts linearly trivially on the entire tested isotype.

   The second requirement is therefore a pure translation on that packet. The reference of this child is the literal entering system with the first equality. There is no extra copy of the old ordered point tests. Its exact zero is returned on that entering system.

   For each fixed $i$ combine the completed packet witnesses over $(h,v_i)$ by [prefix](1_prefix.md#6_literal/1_prefix::lem::prefix). At this fixed $i$ read first $j$ through $g$, then $\lambda$ through the induced map at the indicated summand. Both moves use only $(g,v_i)$. Then combine all $i$ over $h$ using the one true reference. At this second merge keep all $v_i$ in the displayed exterior until the next test. For the true reference $x$ with local tuple $x_i$, the remaining condition at $i$ is the single legal pair table

   $$
       (m_{ij}(v_i))_j=(m_{ij}(x_i))_j .
   $$

   The components of each list use one tuple on that side.

   At shared identity of this product envelope each reference entry belongs to its original $B$-image. Each $m_{ij}(v_i)$ entry does also, separately for the displayed position, because a packet witness there was in $B$ with that linear map. A nonzero summand has a displayed type, and zero summands impose no linear condition. Hence the joint action on the two lists is contained in a product of the individual nilpotent images.

   No simultaneous old $B$-lift of the anchor list is required. Let $\widehat B_i$ be the image at this pair of the kernel of $h$ in the product envelope. Take $C_i$ to be the kernel on $\widehat B_i$ of the two list actions together. It is normal in the full role group and contained in the equality table. The quotient $\widehat B_i/C_i$ embeds in the product just described, hence is nilpotent. Apply [blind](1_prefix.md#6_literal/1_prefix::lem::blind). All required witnesses retain their equations while this match is made.

   If a true reference $x$ has $d(x)\in P_B$, take $v_i=x_i$ and choose a destination $b\in B\cap\ker m$ with $d(b)=-d(x)$. Then $bx$ supplies every packet witness. Conversely for any displayed type compare an accepted witness with the reference.

   The destination ratio $u x^{-1}$ lies in $B$ and acts linearly trivially on the displayed occurrence by the two equalities. It acts trivially on that type of $M/P_B$, including the offset. Thus the reference has zero displacement there. This holds for every type and their sum is the whole quotient. All of $A$ survives on the reference since $A\le B\cap\ker m$ and hence $d(A)\le P_B$.

2. **The original discrepancy.**
   The affine direction left on the whole shared movement is $P_B/d(A)$, whose dual is $D/D'$. Here $P_B$ was computed before making any packet tests. Keep their complete witnessing product during the return. The reference has its previous ordered tests and the actual shared kernel still projects onto all of $A$.

   Use [affine_return](2_affine.md#6_literal/2_affine::prop::affine_return) including the central discrepancies for the tables invisible to $A$. Correct in the original $A$ and return the literal zero test on the original slots. In the generated case $B=A$ makes the starting action a pure translation and no packet product is necessary. $\blacksquare$

---

<a id="6_literal/3_packets::lem::chief"></a>`lem::chief` << [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint), [3_interfaces/1_model::def::task](../3_interfaces/1_model.md#3_interfaces/1_model::def::task), [6_literal/1_prefix::def::translation](1_prefix.md#6_literal/1_prefix::def::translation)

**Lemma (Preparation of a critical local section).**
Let $\mathcal L$ be a permanent legal table of a local-map task. In the chief comparisons after fixing the top and shared paths the free endpoints are whole stationary maps. A next affine step uses the separate difference of shifts. Intersect the legal table with the current whole readings. For each entry $i\to i'$ impose $A_{i'}\mathcal L_{ii'}$ by [blind](1_prefix.md#6_literal/1_prefix::lem::blind). Repeat on the attained restriction until the group and entries are unchanged. At stability let

$$
                      S_i=A_i\cap\mathcal L_{ii}.
$$

For a transported orbit of unsolved roles there are $F_i$-normal subgroups $W_i<U_i\le A_i$ with

$$
        U_i/W_i=N_i\text{ chief},\qquad
        U_i S_i=A_i,\qquad W_i S_i<A_i .
$$

The condition $W\mathcal L$ on this orbit is necessary and strictly restricts the true homogeneous maps. If $N_i$ is elementary abelian this condition is an affine test of the kind in [occurrences](#6_literal/3_packets::def::occurrences), with zero exactly on $W\mathcal L$.

**Proof.**

The enlarged table is invisible to $A_i$ by normality and is available by [difference](1_prefix.md#6_literal/1_prefix::cor::difference). At a stable role the full local group satisfies $F_i=A_i\mathcal L_{ii}$, and every current candidate between roles has a corresponding factorization. If $S_i=A_i$ the condition is already legal.

Otherwise choose a chief series through $A_i$ under $F_i$ and descend until supplementing $S_i$ first fails. This gives the two indicated terms. Transport the normal series through the current maps. Legal maps carry $S_i$ to the corresponding destination, and each current map has a legal part up to an element of $A_{i'}$. Consequently the two supplement conditions hold throughout the orbit.

An element in $A_i\setminus W_i S_i$ has an actual $A$-lift since $A_i$ is that image. Its map fails $W\mathcal L$. This proves strictness on the homogeneous action, while every legal map passes. The enlarged cosets are computed using normality and their genuine generators.

For an elementary grade write $R_i=W_i S_i/W_i$. Then

$$
              A_i/W_i=N_i R_i,\qquad N_i\cap R_i=1 .
$$

Indeed $N_i\cap R_i$ is invariant under legal automorphisms and under $N_i$ since the latter is abelian. They generate the action of $F_i$ on this section by the factorization. Chief minimality and $W_i S_i<A_i$ give trivial intersection. Use $N_i$ to represent the left cosets of $R_i$ in $A_i/W_i$.

For a candidate $x:i\to i'$ we have

$$
       x\in A_{i'}\mathcal L_{ii'}
         =U_{i'}S_{i'}\mathcal L_{ii'}=U_{i'}\mathcal L_{ii'}.
$$

Choose a legal $y$ with $x y^{-1}\in U_{i'}$. Send the coset represented by $n$ to the coset represented by $x n y^{-1}$ on the destination, modulo $W_{i'}$. A different legal choice changes this expression by right multiplication in $R_{i'}$. The formula respects changing a representative by $R_i$ since $y$ transports the legal subgroup. Taking the product of legal choices for composable maps verifies composition. The factorization

$$
                 x n y^{-1}=(x n x^{-1})(x y^{-1})
$$

gives an affine law, with linear part conjugation by $x$ on $N_i$. Its displacement is zero precisely when $x\in W_{i'}\mathcal L_{ii'}$. Chief minimality is irreducibility for the indicated true fixed-role action. $\blacksquare$

---

<a id="6_literal/3_packets::lem::anchor"></a>`lem::anchor` << [def::packet](#6_literal/3_packets::def::packet), [def::occurrences](#6_literal/3_packets::def::occurrences), [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint)

**Lemma (A true condition on one active packet).**
Suppose $A$ acts nontrivially on the linear part in [occurrences](#6_literal/3_packets::def::occurrences). Write $M_\lambda$ for the rational isotypes under $A$. Set

$$
       A_\lambda=\ker(m|_{M_\lambda}:A\to\operatorname{GL}(M_\lambda)),
       \qquad W_\lambda=\operatorname{pr}_\lambda d(A_\lambda),
       \qquad A_*=\bigcap_\lambda A_\lambda .
$$

A displayed incidence $(i,j,\lambda)$ means that $M_{ij,\lambda}=M_{ij}\cap M_\lambda$ is nonzero. In this lemma use the types for $A$. The calculation in [coprime](#6_literal/3_packets::prop::coprime) uses the types for its own $m(B)$. At each such incidence define a table on the local map $v_i$. Require the existence of a true map with this indicated local map, transporting the point zero of $M_\lambda/W_\lambda$ to its target zero. There is no independent prescription on the offset map at $(i,j)$.

1. One can compute this table by a true reference $u$ with the two tests

   $$
     u_i v_i^{-1}\in \operatorname{pr}_{i'} A_{\lambda'},
      \qquad \operatorname{pr}_{\lambda'}d(u)=0 .
   $$

   Here $\operatorname{pr}_{i'}$ takes the true local image and $\operatorname{pr}_{\lambda'}$ takes the coefficient projection to the destination isotype. The higher pin includes the entire stipulated tuple $v_i$. The shared movement is $(h,v_i)$.
2. At this anchored zero test the true shared kernel acts linearly trivially and its envelope has nilpotent $p'$ linear image on the packet. Consequently the computation uses [coprime](#6_literal/3_packets::prop::coprime), or just the pure operation in generated mode.
3. The corrections available to $A_*$ are precisely $\bigoplus_\lambda W_\lambda$.

**Proof.**

1. **Occurrence transport and exactness.**
   At each incidence the projection of $A$ is normal in the true fixed-occurrence group. By [clifford](1_prefix.md#6_literal/1_prefix::lem::clifford) restriction to $A$ is semisimple with one orbit of simple types there. They are nontrivial, since the family is transitive and the action of $A$ is nontrivial. The types over all occurrences are conjugate under the whole true action. Their labels move through $h$, since conjugation by $A$ preserves its own rational types.

   At a displayed occurrence the move of the type is already determined by the actual projected tuple $v_i$. Indeed a lift inducing identity there acts as identity on the summand and sends its isotypic spaces to those of the transported types. On a nonzero isotypic space this forces equality of type. Thus each input label and its actual image can be used as a fixed-role incidence. The quotient affine action on $M_\lambda/W_\lambda$ is well defined along these transported packets. Each $A_\lambda$ acts trivially there by definition.

   If a witness has the exact map $v_i$ and correct quotient point, a destination element of $A_{\lambda'}$ corrects its entire $\lambda'$-offset, allowing the stated ratio at $i'$. Conversely given the two tests, multiply on the left by a lift in $A_{\lambda'}$ of the inverse of that ratio. The local map becomes $v_i$ and the quotient point remains correct. This proves the equivalence.

   For computation fix the source incidence, its candidate target and the source and target packet types. Use actual local projected maps with that incidence alignment. The displayed ratio condition is a subgroupoid condition by transport of $A_\lambda$. At fixed coordinates it is imposed by the diagonal and the actual subgroup on one side as in [occurrences](#6_literal/3_packets::def::occurrences). Intersect with the current map tables. Use one true reference $u$, including its old ordered conditions, and keep $v_i$ exterior.

   A nonzero incidence suffices to specify the transport of the entire packet. To see this in the envelope as well, use the original paired narrowings of $i$ with each other incident endpoint before pinning. A true realization of each such pair gives the same transported type from the displayed incidence, and gives the actual local map at the other endpoint. Thus it transports the corresponding summand there. Inversion gives equality of the entire packet spaces.

   Each such true realization permutes the whole local isotypic decomposition. It therefore also transports the sum of the other types to the corresponding complement. Hence $\operatorname{pr}_{\lambda'}m(u)=m(u)\operatorname{pr}_\lambda$ and the projected displacement satisfies the affine law even in the anchored envelope. This uses no simultaneous true lift for all these pairs.

2. **The linear image after pinning.**
   At $(h,v_i)=1$ a true $u$ belongs to $A$. Its local tuple $u_i$ is the projection of some member of $A_\lambda$, so $u$ is linearly trivial on $M_{ij,\lambda}$. The kernel in $A$ on this summand is exactly $A_\lambda$ because every nonzero sum of copies of the same simple $A$-type has that kernel. Hence $u\in A_\lambda$ and acts linearly trivially on the whole packet.

   Let $b$ instead be in the anchored envelope kernel. Its reference component belongs to the original $B$ and its reading at $i$ agrees with one from $A_\lambda$. For each other incident position $a$ use the paired narrowing to choose a true map $t\in V$ at top identity realizing the two entire readings at $i,a$. The map $t$ preserves the displayed type and acts linearly trivially there.

   Consequently for every $c\in A$ the commutator $[t,c]$ lies in $A_\lambda$. This follows by computing its linear action on the displayed isotypic space, which is faithful for $A/A_\lambda$. In particular $t$ preserves the $\lambda$-space at $a$ and centralizes the image of $A$ on it. The same is true of the local linear action of $b$ there.

   In the original fixed-occurrence inertia group at $a$, before the pin, take its linear image on the $\lambda$-space. It is irreducible. Otherwise, choosing a nonzero proper invariant subspace there and transporting it to the other isotypic spaces would give a proper nonzero invariant sum in the original irreducible summand. Let $D_a$ be the image there of the type stabilizer in the local $B$-image and $U_a$ the image of $A$.

   Both are normal in this inertia image, and $D_a/U_a$ is nilpotent as a section of the original local $B_a/A_a$ by [difference](1_prefix.md#6_literal/1_prefix::cor::difference). Therefore $C_{D_a}(U_a)$ is a nilpotent $p'$-group by [prime](#6_literal/3_packets::lem::prime). The anchored ambiguity lies in a product of these centralizers. Apply [coprime](#6_literal/3_packets::prop::coprime) to the resulting real packet test. With no distinction between true and envelope kernels the first paragraph already gives the pure case.

3. **One correcting image.**
   The kernels of the rational types in $A$ have equal index by conjugacy. The linear restriction is semisimple. Apply [independent](2_affine.md#6_literal/2_affine::lem::independent) on the current family. It gives $d(A_*)=\bigoplus_\lambda W_\lambda$, as asserted. $\blacksquare$

---

<a id="6_literal/3_packets::lem::unique"></a>`lem::unique` << [def::occurrences](#6_literal/3_packets::def::occurrences), [3_interfaces/1_model::def::system](../3_interfaces/1_model.md#3_interfaces/1_model::def::system)

**Lemma (The packet point at stability).**
In the setting of [anchor](#6_literal/3_packets::lem::anchor), assume every displayed prescribed local map of an $a\in A$ has a witness in the true top kernel $V$ fixing the packet point with that map. It suffices to prescribe the map up to a factor realized in $A_\lambda$. Then the zero point of every packet quotient $M_\lambda/W_\lambda$ is its unique $A$-fixed point.

**Proof.**

Fix one packet with zero point $z$. In the stabilizer of its type in $V$ take the subgroup $P$ preserving the set $Az$. Thus $A\triangleleft P$, and every element of the type stabilizer fixing $z$ belongs to $P$ by normality of $A$. This use of an orbit is only in the proof.

At any displaying incidence let $L_i\le P$ fix its decorated address and its whole local tuple. The sibling is fixed at top identity. These groups are subnormal by [kernel_order](../3_interfaces/1_model.md#3_interfaces/1_model::lem::kernel_order) and intersection. Since $A$ fixes the address and acts faithfully modulo $A_\lambda$ on the displayed isotypic space, $[A,L_i]\le A\cap L_i\le A_\lambda$. Thus $A$ and $L_i$ commute as affine transformations of the packet quotient.

For each $a\in A$ the prescribed witness $t$ fixing $z$ belongs to $P$. A correction in $A_\lambda$ makes its tuple exactly that of $a$, still fixing $z$. Thus $at^{-1}\in L_i$ and $az=at^{-1}z$. Hence $L_i z=A z$ at **every** displaying incidence.

Put $X=\operatorname{span}(Az-z)$, a linear $P$-submodule. For a subgroup $H$ write $[H,X]$ for the span of all $(m(h)-1)x$ with $h\in H$, $x\in X$. Since $X$ has only nontrivial $A$-constituents, $[A,X]=X$. For $a\in A$ and $l\in L_i$ commutation gives

$$
        (m(a)-1)(lz-z)=(m(l)-1)(az-z).
$$

Both lists of differences span $X$, so $[L_i,X]=[A,X]=X$ for every $i$. Hence $(X^*)^{L_i}=0$ for all $i$. If $X\ne0$, a simple $P$-submodule of $X^*$ contradicts [span](2_affine.md#6_literal/2_affine::lem::span), applied to the transported list of all displaying summands restricted to $P$. Indeed $X^*$ is a subquotient of their raw dual and $L_i$ is trivial on its own summand. Thus $Az=\{z\}$. Uniqueness follows since the whole packet direction has no nonzero $A$-fixed vector. $\blacksquare$


---

<a id="6_literal/3_packets::prop::active"></a>`prop::active` << [def::packet](#6_literal/3_packets::def::packet), [def::occurrences](#6_literal/3_packets::def::occurrences), [3_interfaces/1_model::def::task](../3_interfaces/1_model.md#3_interfaces/1_model::def::task)

**Proposition (Active elementary sections and common linear readings).**
With the operations of [packet](#6_literal/3_packets::def::packet), an elementary critical section of a local-map task either gives strict necessary permanent table progress or is solved exactly. A general shared-linear comparison reduces to local-map tasks on the common tuple and the same lower operations. Neither reduction needs a new unqualified local-map comparison at a chief occurrence.

**Proof.**

For a homogeneous family with linearly trivial $A$, use [prime](#6_literal/3_packets::lem::prime) and [coprime](#6_literal/3_packets::prop::coprime). This also applies after a restriction and a new choice of irreducible quotient. For an active family use [anchor](#6_literal/3_packets::lem::anchor) for every displayed occurrence and type. Each resulting requirement is necessary for a zero solution, since its true map itself witnesses the packet point.

At a fixed $i$ combine all these requirements on the one $v_i$ by the fixed-address operation. The positions of this comparison are the actual incidences $j,\lambda$ moved by the higher data and the fixed-role tuple, as established in [anchor](#6_literal/3_packets::lem::anchor). The result is a table at $i$, with the entire local-map preimages.

In the chief case of [chief](#6_literal/3_packets::lem::chief) intersect the necessary tables with the **permanent** legal tables at these roles, on both sides and between the sides. A loss of entries or a strict coset restriction calls for a restart on these smaller permanent tables.

At this step the chief computation shrinks the **permanent legal entries**. The ambient group remains available for the restart. We have yet to compute the group passing the enlarged condition $W\mathcal L$. In a shared-linear task impose the tables by the local-map task at $i$. A strict restriction gives a restart on the actual smaller candidate action. In either situation recompute the active section and irreducible quotients on the new attained system.

Suppose no such decrease occurs. In the shared-linear case every $a\in A$ therefore has all prescribed witnesses in $V$ of [unique](#6_literal/3_packets::lem::unique). In the chief case we have those witnesses on the legal maps. At the displaying role write $a_i=u_i y_i$ with $u_i\in U_i$ and $y_i$ legal by [chief](#6_literal/3_packets::lem::chief). Lift $u_i$ to $c\in A$. The linear action of $u_i$ on the elementary chief grade at the display is trivial by commutativity of that grade. It follows that $c\in A_\lambda$. Apply the table at $y_i$ and use this correction to get the hypothesis of [unique](#6_literal/3_packets::lem::unique) for $a$.

All packet points are thus the unique $A$-fixed points of their respective quotients. Every candidate transports these points, also between the two sides, by conjugacy of the $A$ actions. Its full offset therefore belongs to $\bigoplus_\lambda W_\lambda$. This is the actual joint translation image of $A_*$ by [anchor](#6_literal/3_packets::lem::anchor). Apply [correct](2_affine.md#6_literal/2_affine::lem::correct) once to that subgroup. This returns precisely the homogeneous stabilizers and the allowed cross at zero on the current direction. The same construction is done on each homogeneous side when the cross is empty.

In a chief comparison the achieved condition is $W\mathcal L$ and is strict by [chief](#6_literal/3_packets::lem::chief). In the general comparison pass to the remaining affine direction on the attained system. Each exact grade reduces the remaining dimension. Every restart has a strict group or table loss. The temporary anchors and packet witnesses are projected out only after their complete answers, leaving the original literal conditions on their actual domains. $\blacksquare$
