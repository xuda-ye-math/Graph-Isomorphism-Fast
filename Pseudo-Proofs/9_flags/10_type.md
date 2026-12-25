---
namespace: 9_flags/10_type
imports:
  - ../8_chart/1_frames.md
  - 5_cycles.md
---

# Field type and induction through a cut

We work over $E=\mathbb F_q$ with $q=p^f$ and $k=\mathbb F_p$. The spaces and groups are finite. We measure two sources of complexity in the coefficient groups of [HJ](../references.md#references::ref::HJ). The first comes from positions indexed by vectors or covectors. For instance the space of functions of one vector is a permutation module with a basis indexed by all its possible values. The second comes from tensor factors where a vector or covector is used linearly.

The bounds here concern the simple constituents for a single supported scalar at a time. We will need them even for groups of high exponent and modules with nonsplit extensions. In particular, passing a vanishing identity from simple constituents to a whole group will require a separate argument.

---

<a id="9_flags/10_type::def::field_type"></a>`def::field_type` << [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame), [8_chart/1_frames::def::cover](../8_chart/1_frames.md#8_chart/1_frames::def::cover)

**Definition (Field type).**
Let $V$ be an $E$-space. Write $V^+=V$, $V^-=V^\vee$ for its $E$-dual on the negative sign, and $S=\mathrm{SL}_E(V)$. A cover $\pi:H\to S$ is surjective with kernel a $p$-group. Use finite abelian $p$-groups with an action by automorphisms, with $M^*=\operatorname{Hom}(M,\mathbb Q/\mathbb Z)$ and the contragredient action.

1. A module has type $(r,d)$ if, on the elementary layers $p^iM/p^{i+1}M$ extended to $\bar k$, every simple constituent is a subquotient of an inflated module

   $$
   \bar k\left[\prod_{j=1}^u V^{\epsilon_j}\right]
       \otimes_{\bar k}\bigotimes_{j=1}^{v}
         (V^{\eta_j}\otimes_{E}\bar k)^{[a_j]},\qquad
   u\le r,\quad v\le d.
   $$

   Here $\bar k$ is an algebraic closure of $k$, containing a fixed copy of $E$. Brackets give the permutation space, signs may vary, and $[a_j]$ twists the matrices by $x\mapsto x^{p^{a_j}}$, $0\le a_j<f$. Empty products give the trivial module. We call the permutation entries columns and the tensor entries slots. Type $(0,d)$ is **pure degree** at most $d$.

2. For a partial signed mark $C=(U,L)$ with $U\le V$, $L\le V^\vee$, set $|C|=\dim U+\dim L$ and let $T_C\le S$ fix both lists pointwise. We use the same terminology on the preimage of $T_C$, for its scalar on $L^\perp/(U\cap L^\perp)$.

3. An element $v$ is $C$-small of degree $a$ if

   $$
           \big\langle h v : h\in\pi^{-1}T_C\big\rangle_{\rm add}
   $$

   has pure degree at most $a$ under the **whole** preimage of $T_C$, using the scalar of part 2. If the coefficient group is only defined for the preimage of $T_D$, this definition applies to $C\ge D$. All preimages are taken in the specified cover.

---

<a id="9_flags/10_type::lem::Levi"></a>`lem::Levi` << [def::field_type](#9_flags/10_type::def::field_type)

**Lemma (The scalar of a partial stabilizer).**
The scalar map for $T_C$ is onto and has $p$-group kernel. A full paired completion of $C$ of minimum rank realizes this scalar on its paired complement. Every supported block of the ambient scalar fixing $C$ pointwise and of dimension at least two lies in such a complementary scalar for a suitable minimum completion.

**Proof.**
Set $B=L^\perp$. On the successive factors in

$$
0\le U\cap B\le B\le V
$$

the action of $T_C$ is trivial at both ends, so the middle determinant is one and the kernel is block unitriangular. A minimum paired completion has rank $\dim U+\dim L-c$ for $c$ the cross rank of the two lists.<sup>[completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion)</sup> Its primal complement lies in $B$, misses $U$, and has dimension $\dim B-\dim(U\cap B)$. It maps isomorphically onto the middle factor.

Thus its supported scalar gives all required elements. A supported scalar in dimension at least two fixes no nonzero vector or covector on its own block, by transvections. If it fixes $C$ pointwise, one may complete $C$ inside the complementary paired space with exactly the same minimum rank. $\blacksquare$

---

<a id="9_flags/10_type::lem::type_rules"></a>`lem::type_rules` << [def::field_type](#9_flags/10_type::def::field_type)

**Lemma (Calculus of types).**

1. Type passes to subquotients, extensions, finite sums, character duals and restriction to a subgroup whose image is exactly a supported scalar. For tensor products over $\mathbb Z$ the two bounds add. One slot can instead be counted as one column.
2. Type can be tested on any subgroup covering the same scalar. If $N\triangleleft H$ covers that scalar and the $N$-span of an element has a given type, its $H$-span has that type as well.
3. Restriction from the full scalar to the preimage of a partial pointwise stabilizer keeps the type. A $C$-small element remains small with the same degree at any larger mark. A transported element has the same degree at the transported mark.

**Proof.**

1. **Filtrations.** A finite $p$-group acting on a nonzero vector space in characteristic $p$ has a nonzero fixed vector. This holds for the trivial group. Otherwise take a central element $g$ of order $p$. Since $(g-1)^p=0$, its fixed space is nonzero. Apply induction on group order there to the quotient by $\langle g\rangle$. For a normal $p$-group the fixed space is invariant, so it acts trivially on every simple. Thus we can work with scalar simples.

   Any filtration with elementary sections computes the same simple factors, by refinement and exact extension of scalars. Finite character duality is exact. To extend a character $\chi$ over an element $t$ of order $h$ modulo the subgroup, choose its value $\alpha\in\mathbb Q/\mathbb Z$ with $h\alpha=\chi(ht)$. Dualizing an elementary section dualizes its $k$-representation through the identification $(\mathbb Q/\mathbb Z)[p]\simeq k$.

   Permutation representations are self-dual and duality exchanges the signs of slots. Restricting to a supported block splits each slot into its block slot and fixed coordinates. In a permutation entry the unused coordinates simply index identical copies.

   For tensors, filtering the first input by elementary sections and taking successive images in the product gives quotients of tensors of the sections with the second input, by right exactness. Apply this also to the second input and then use exact tensor products over fields. Concatenating columns and slots adds their costs. Finally, on an elementary signed space the map $[v]\mapsto v$ gives its underlying $k$-module from its permutation module. Extension of this additive module to $\bar k$ gives the direct sum of all twists, by the $f$ embeddings of $E$ into $\bar k$.

2. **Same scalar.** Each absolute simple remains simple on any such subgroup since it factors through the common scalar. For normal $N$, the $H$-span is a sum of $H$-translates of the $N$-span, each an $N$-module. On their simple factors conjugation acts through inner conjugation of the scalar, preserving type. Apply the first assertion of this part.

3. **Pointwise stabilizers.** By [Levi](#9_flags/10_type::lem::Levi) and part 2 the first restriction can be tested on the complement of a minimum completion. On that complement the stated bound follows from part 1. For $C'\ge C$, a minimum completion of $C'$ contains a minimum completion of $C$ by completing inside it. The smaller orbit span is invariant under the preimage of the smaller complementary block, so has the bound by part 1. Transport follows by conjugation. $\blacksquare$

---

<a id="9_flags/10_type::lem::affine_induction"></a>`lem::affine_induction` << [def::field_type](#9_flags/10_type::def::field_type)

**Lemma (Induction on actual fibers).**
Let $J\le H$ and let the inducing $J$-module have type $(r,d)$ on its indicated scalar. The following bounds hold for induction to $H$.

1. If $J$ is normal and covers the same scalar, the bound stays $(r,d)$.
2. Suppose $J$ covers the same scalar and the $H$-set $H/J$ is an affine space whose direction has the linear action of that scalar on one additive signed space or a subquotient thereof, allowing a fixed summand. The new bound is $(r+1,d)$. A fixed direction needs no extra column.
3. If $J$ is the full preimage of the complementary scalar for a paired frame of rank $b$, the new bound is $(r+2b,d)$, measured over the original scalar.
4. Suppose a family of coefficient summands is permuted by $H$. If one representative of each orbit is fixed as a summand by a subgroup obtained by such cuts, its transported sum has the type obtained by undoing the cuts in reverse order. A uniform bound over the orbits suffices.

**Proof.**

1. **Stationary passage.** Induction is exact by a right module basis of coset representatives in the group ring. Thus we may use elementary absolute simples throughout. Restriction of the induced module to $J$ is a sum of conjugates, all of the same type since conjugation is inner on the scalar. Apply [type_rules](#9_flags/10_type::lem::type_rules).

2. **Affine passage.** A simple $J$-module factors through the common scalar and extends to $H$ by inflation from that scalar. For any $H$-module $M$ over $\bar k$,

   $$
   \operatorname{Ind}_J^H\operatorname{Res}_J^H M
   \simeq\bar k[H/J]\otimes M,\qquad
   g\otimes m\longmapsto[gJ]\otimes gm .
   $$

   The inverse sends $[gJ]\otimes m$ to $g\otimes g^{-1}m$ independently of the representative. Choose an affine origin and view the permutation space as the group algebra of the additive direction. In each augmentation grade the translation part of an affine map acts trivially because multiplication by $[t]-[0]$ raises the grade. These grades therefore equal the grades for the linear action. The filtration terminates, since the additive group is elementary abelian and in a basis the differences have zero $p$th powers.

   In detail, if $I$ is the augmentation ideal and $g$ has translation part $t$ and linear part $L$, then for $u\in I^j$,

   $$
                   gu-Lu=([t]-[0])Lu\in I^{j+1}.
   $$

   The permutation module of a linear subspace embeds by its subset basis and the module of a quotient is an image by the quotient map. The type of the permutation module of the direction is consequently at most $(1,0)$, or $(0,0)$ in the fixed case. The tensor identity and [type_rules](#9_flags/10_type::lem::type_rules) give the claim.

3. **Placement.** A simple of the stipulated complementary type is a subquotient of a restricted ambient test module. Indeed the signed complement splits off on each ambient slot and its tuples form a subset in the ambient permutation basis. Exactness of induction and the tensor identity of part 2 reduce to the type of $\bar k[H/J]$. This coset set is the actual orbit of an ordered primal and dual basis of the frame, inside the tuples of $2b$ columns.

4. **Transport.** Induction along a chain equals induction from the last subgroup, by associativity of tensor products over group rings. Sending $g\otimes m$ to the transported $gm$ gives a surjection onto the sum of all translates even if the chosen subgroup is smaller than the stabilizer. Take the sum over all orbit representatives and apply [type_rules](#9_flags/10_type::lem::type_rules). $\blacksquare$

---

<a id="9_flags/10_type::lem::coprime"></a>`lem::coprime` << [def::field_type](#9_flags/10_type::def::field_type)

**Lemma (Disjoint probes).**
Let $\tau_1,\ldots,\tau_s$ be scalar elements of orders prime to $p$, each supported on its own paired block, with disjoint mutually orthogonal blocks. They admit commuting lifts of the same orders. If the blocks are off a mark $C$, every such set of lifts satisfies

$$
\prod_{j=1}^s(\widehat\tau_j-1)v=0
$$

for $v$ that is $C$-small of degree less than $s$.

**Proof.**

The generated scalar group has order prime to $p$. A section over it exists by [complements](5_cycles.md#9_flags/5_cycles::lem::complements), giving the asserted lifts. For any such commuting lifts complete $C$ minimally off all the blocks. Use the resulting complementary scalar of [Levi](#9_flags/10_type::lem::Levi). On a tensor with fewer than $s$ slots, expand each slot as a sum of the block spaces and the remaining fixed space. Each tensor summand misses a block, so the product of the differences kills it.

Thus the product vanishes on every absolute simple constituent of the orbit span defining smallness. Use the filtration argument of [exact](5_cycles.md#9_flags/5_cycles::lem::exact) for these commuting operators of order prime to $p$, first over $\bar k$ on each elementary layer and then on the exponent filtration. Its idempotent proof needs only commutation and these orders. This gives vanishing on the original span and hence on $v$. $\blacksquare$
