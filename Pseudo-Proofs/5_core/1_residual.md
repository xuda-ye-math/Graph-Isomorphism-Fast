---
namespace: 5_core/1_residual
imports:
  - ../1_basics/10_residual.md
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../1_basics/4_classical.md
  - ../1_basics/5_cycles.md
  - ../4_matrix/1_parameters.md
---

# The anchored prime actions of a compact group

We now apply the matrix method to groups with a bounded faithful degree and log order. The residual of [HJ](../references.md#references::ref::HJ) collects the large nonalternating factors. Its orbits will be the blocks for string comparison. On one such orbit we can afford to choose the image of a point. Once this point is fixed, a group element centralizing the residual fixes the entire orbit.

This observation lets us build the matrix actions of [inputs](../4_matrix/1_parameters.md#4_matrix/1_parameters::def::inputs) one prime at a time. The position action stays on the original orbit. For each prime $p$ the natural representation describes the large factors, and a few moved subspaces of a Frattini quotient describe the remaining automorphisms up to a $p$-group. A common cover uses a simultaneous lift for each generator.

---

<a id="5_core/1_residual::def::residual"></a>`def::residual` << [1_basics/1_model::def::compact](../1_basics/1_model.md#1_basics/1_model::def::compact), [1_basics/4_classical::def::models](../1_basics/4_classical.md#1_basics/4_classical::def::models), [1_basics/5_cycles::def::cycles](../1_basics/5_cycles.md#1_basics/5_cycles::def::cycles), [1_basics/10_residual::def::cut](../1_basics/10_residual.md#1_basics/10_residual::def::cut)

**Definition (Residual data).**
Fix a group $G\in\mathfrak C(k;A,C)$, a positive cutoff $\theta\le1$, and put $a=2+A+C+\theta^{-1}$. Use the residual subgroup $R_{\mathrm{all}}$ at nonalternating log-order cutoff $\theta k^2$ with its prime subgroups as in [residual](../1_basics/10_residual.md#1_basics/10_residual::thm::residual), including the computational convention of [cut](../1_basics/10_residual.md#1_basics/10_residual::def::cut). Take $k\ge a^{d_0}$ for a sufficiently large absolute constant, increasing it as needed for the cited results. We use the following data.

- $R_{\mathrm{all}}=\prod_p R_p$ with characteristic commuting perfect subgroups. There need not be a direct product decomposition.
- Write $P_p=O_p(R_p)$ and $T_p=R_p/P_p$. For a single prime abbreviate $R_p,P_p,T_p$ to $R,P,T$. Then $T$ is a perfect central cover of a product $S=\prod_i S_i$ of the high simple groups of this prime, covered in turn by the product $\mathcal M$ of their natural perfect matrix groups. Use the homomorphism $\varpi:\mathcal M\to T$ over $S$. The family of disjoint cycle probes of a factor has length at least $k/a^{O(1)}$ and acts with weight at most two on the invariant elementary sections of $P$.
- The number of factors and the log field sizes are at most $a^{O(1)}$. The sum of natural dimensions over the prime fields is at most $a^{O(1)}k$, by [minimum](../1_basics/4_classical.md#1_basics/4_classical::lem::minimum) and the factor count.

Take $G_0\le G$ containing $R_{\mathrm{all}}$, and let $B_p$ be the kernel of its conjugation on $T$. In the single-prime calculation write $B=B_p$ and let $C_B$ be the actual image of $B$ on $R$ by conjugation. All powers in these bounds are absolute.

---

<a id="5_core/1_residual::lem::inherited"></a>`lem::inherited` << [def::residual](#5_core/1_residual::def::residual)

**Lemma (Small moved spaces).**
Set $V=P/\Phi(P)$, with $\Phi$ here denoting the group Frattini subgroup. Then $[V,T]=V$. Choose any one cycle from each indicated family and write $s_i$ for its image in $T$. Then

$$
                Y_i=(s_i-1)V,\qquad
                Y=\bigoplus_i Y_i,\qquad
                \sum_i\log|Y_i|\le a^{O(1)}k .
$$

The sum defining $Y$ is the external direct sum. The original subspaces $Y_i$ may overlap in $V$. Their translates under $T$ span $V$. The space $Y$ carries an action of $C_B$, whose kernel $U$ is a $p$-group.

**Proof.**

1. **Frattini quotient.** In a finite $p$-group every maximal subgroup is normal of index $p$, by the normalizer condition. The latter follows by induction through the center, using a central element outside a subgroup when possible. Thus $\Phi(P)=P'P^p$, since the quotient by the right side is elementary abelian and its hyperplanes intersect in zero. A tuple whose images span $V$ generates $P$, as otherwise it lies inside a maximal subgroup. The action of $R$ on $V$ factors through $T$.

   If $[V,T]\ne V$, choose a hyperplane containing $[V,T]$. Its preimage in $P$ is normal in $R$ and gives a quotient of $R$ which is a perfect central extension of $T$ by a group of order $p$. This is also a central cover of $S$. Indeed, for any preimage of an element of $Z(T)$, its commutators upstairs belong to that central kernel and define a homomorphism from a perfect group. Hence they are trivial.

   By [covers](../1_basics/5_cycles.md#1_basics/5_cycles::lem::covers), the universal cover of $S$ surjects onto this extension over $S$. Its center, of order prime to $p$, must therefore surject onto the kernel of the extension over $S$. This contradicts the subgroup of order $p$ in that kernel.

2. **Probes.** The section $V$ of $P$ is invariant under all of $R$, in particular under the normalizer of the lifted cycles. By [residual](../1_basics/10_residual.md#1_basics/10_residual::thm::residual) for a family of length $a_i$ any choice of $s_i$ gives

   $$
       \log|Y_i|=\operatorname{codim}_V\ker(s_i-1)\log p
             \le\frac{2}{a_i}\log|V|\le\frac{2Ck^2}{a_i}\le a^{O(1)}k .
   $$

   Sum over the $a^{O(1)}$ factors. The normal closure of the $s_i$ in $T$ maps onto $S$, so the quotient by this closure is both abelian and perfect, hence trivial. On the quotient of $V$ by the span of all the $T$-translates of the $Y_i$ the cycles therefore force trivial action of $T$. By step 1 that span is all of $V$.

3. **Automorphism kernel.** The action of $C_B$ on $V$ commutes with that of $T$ since $B$ fixes $T$ and $P$ acts trivially on $V$. Each $Y_i$ is invariant, and the kernel on their direct sum fixes $V$.

   Its image on $P$ acts freely on the lifts of an ordered basis of $V$ since every such lift generates. The number of lifts is a power of $p$, so this image is a $p$-group.

   The remaining automorphisms $d$ fix $P$ and $R/P$ pointwise. For each generator $r$ of $R$ the displacement $r^{-1}d(r)$ is in $P$, and centralizes $P$ by applying $d$ to conjugation by $r$ on $P$.

   The displacements multiply coordinatewise because $P$ is fixed. They embed the remaining kernel in a product of copies of $Z(P)$, completing the proof. $\blacksquare$

---

<a id="5_core/1_residual::prop::prime"></a>`prop::prime` << [def::residual](#5_core/1_residual::def::residual)

**Proposition (Prime coordinate group).**
With the above notation consider the group

$$
        \Gamma_p=\{(r,c,m)\in(R\rtimes C_B)\times\mathcal M:rP=\varpi(m)\}.
$$

Its action by automorphisms of $R$ is $\operatorname{Inn}(r)c$, where $\operatorname{Inn}(r)$ is conjugation by $r$. Its matrix action is $(m,c|_Y)$ on a prime-field space of dimension at most $a^{O(1)}k$, and this action has $p$-group kernel. Its log order is at most $a^{O(1)}k^2$.

**Proof.**
The condition defining $\Gamma_p$ is preserved by multiplication and inversion since $C_B$ fixes $T$. In the product law

$$
       (r,c,m)(r',c',m')=(r\,c(r'),\,cc',\,mm')
$$

we have $\operatorname{Inn}(c(r'))=c\operatorname{Inn}(r')c^{-1}$. Thus both displayed actions are homomorphisms. Use the natural matrix action on the direct sum of the factor spaces by restriction of scalars, so that it is faithful on $\mathcal M$.

The matrix kernel is exactly $P\rtimes U$ with $U$ as in [inherited](#5_core/1_residual::lem::inherited). This proves the prime and dimension assertions. For the order use $|R|,|C_B|\le|G|$ and bound the order of each natural factor by its full general linear group. The total of the squared prime dimensions, multiplied by the maximal log characteristic, is at most $a^{O(1)}k^2$. $\blacksquare$

---

<a id="5_core/1_residual::lem::inner"></a>`lem::inner` << [def::residual](#5_core/1_residual::def::residual)

**Lemma (Simultaneous inner action).**
The subgroup of $G_0$ inducing inner automorphisms on every $T_p$ is

$$
                            G_{\mathrm{in}}=\bigcap_p R_p B_p .
$$

It is normal and has index of log size at most $a^{O(1)}\log(2+k)$. It and the factorizations $j=r_pb_p$ for $j\in G_{\mathrm{in}}$ can be computed in $2^{a^{O(1)}k}$ times a polynomial in the explicit input.

**Proof.**
An inner automorphism of $T$ has a lift in $R$, so the preimage is $RB$. Conversely that product acts by inner automorphisms. An automorphism of $T$ fixing $S=T/Z(T)$ is trivial, since the displacements into the center give a homomorphism from a perfect group. Hence the outer image injects into the outer group of $S$, since inner actions on $S$ lift from $T$.

Its order is at most the factorial of the number of factors times the product of their outer group orders. Apply [outer](../1_basics/4_classical.md#1_basics/4_classical::lem::outer) and $\log\mu(S_i)=O(Ak)$ for simple sections of the given degree by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). Summing over all primes gives the log index bound.

Compute $B_p$ by [kernels](../1_basics/2_groups.md#1_basics/2_groups::lem::kernels). These and the $R_p$ are normal in $G_0$, so all intersections are with normalized subgroups. For a factorization lift the image of $j$ in $G_0/B_p$ through $R_p$ by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). The residual charts and group operations fit the stated time. $\blacksquare$

---

<a id="5_core/1_residual::thm::anchor"></a>`thm::anchor` << [def::residual](#5_core/1_residual::def::residual), [4_matrix/1_parameters::def::inputs](../4_matrix/1_parameters.md#4_matrix/1_parameters::def::inputs)

**Theorem (A joint matrix input on the anchored orbit).**
Suppose $G_0$ preserves an actual orbit $\Delta=R_{\mathrm{all}} z$ in a supplied action, with $\log(2+|\Delta|)\le B_0 k+2$. For any $J\le G_{\mathrm{in}}$ fixing $z$, there is a generated cover $\widehat J$ mapping onto $J$ with the given position action on $\Delta$ and with matrix maps in each defining prime.

Modulo a subgroup invisible on $\Delta$ and on the matrices, this group embeds into $\prod_p\Gamma_p$ of [prime](#5_core/1_residual::prop::prime). The construction uses $2^{a^{O(1)}k}$ times a polynomial in the explicit input. In particular the paired matrix input hypotheses hold with

$$
                          M=\lceil (a+B_0)^{d_1} k\rceil
$$

for a sufficiently large absolute $d_1$, provided the residual is nontrivial and $B_0\ge1$.

**Proof.**

1. **The cover.** Take the auxiliary subgroup $A_0$ of $J\times\prod_p(B_p\times\mathcal M_p)$ defined by

   $$
                 r_p=jb_p^{-1}\in R_p,\qquad r_p P_p=\varpi_p(m_p).
   $$

   For two such tuples, with primes temporarily suppressed, the product has $r''=r\, b r'b^{-1}$. The second constraint multiplies since $b$ acts trivially on $T$. This is a subgroup, and it surjects onto $J$ by [inner](#5_core/1_residual::lem::inner) and surjectivity of the natural covers. Its homomorphism to the $p$-th coordinate group is

   $$
                  (j,(b_v,m_v)_v)\longmapsto
                       (jb_p^{-1},\operatorname{Inn}(b_p)|_{R_p},m_p)
   $$

   by the same calculation. Conjugation on $R_p$ in this coordinate is precisely that of $j$.

   Take a single lift in $A_0$ of each generator of $J$, with a simultaneous choice of $(b_p,m_p)$ for every prime. On the disjoint union of the faithful domains of the coordinates let $\widehat J$ be the group generated by these lifts. It maps onto $J$. The action on $\Delta$ factors through $J$, so a complete comparison in $\widehat J$ projects to every solution in $J$. The matrix actions can depend on the lift. All kernels of comparisons inside $\widehat J$ are retained.

2. **Invisibility.** In the kernel of $\widehat J\to\prod_p\Gamma_p$, the element $j$ centralizes every $R_p$, hence $R_{\mathrm{all}}$. For $r\in R_{\mathrm{all}}$ we then have $j(rz)=r(jz)=rz$. The matrices are trivial by the coordinate maps. The quotient by this simultaneous kernel is the actual subgroup of the product of the prime coordinate groups attained by the cover. This proves exactly the embedding promise. In particular overlapping centers of the $R_p$ cause no issue. We retain the original position action, without enlarging it to an independently moving product.

3. **Generators and lifts.** For each generator $j$ of $J$ find $b_p$ in the full $B_p$ by [inner](#5_core/1_residual::lem::inner), then $m_p$ by lifting $jb_p^{-1}P_p$ through $\varpi_p$. These choices need not define a homomorphism on $J$.

   For the actual map $\varpi_p$, form the fiber product of $\mathcal M_p,T_p$ over the simple product with both kernels included. Because a covering map exists over this product, the fiber product equals its graph times the central subgroup $1\times Z(T_p)$. Its derived group is the graph itself by perfectness. This supplies all required lifts even without an initial explicit choice of the map.

   Computing the Frattini quotient, its elementary coordinates, the actions and their restrictions to $Y_i$ uses [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations) and [inherited](#5_core/1_residual::lem::inherited), with no enumeration of the points of $V$. Use the natural vector actions as faithful covers of the matrix groups. All their degrees are at most $2^{a^{O(1)}k}$.

4. **Sizes.** Sum the order and dimension bounds of [prime](#5_core/1_residual::prop::prime) over at most $a^{O(1)}$ primes. Including the dual spaces and one scalar line per prime costs at most $a^{O(1)}k$ dimensions. The log of the effective group order is at most $a^{O(1)}k^2$. The log primes and their count are at most $a^{O(1)}$.

   Increasing $d_1$ ensures the dimension, $M^3$ order, $M^{1/8192}$ prime and $M^{3/2}$ position bounds simultaneously. The constructions use ordinary permutation or section algorithms with the indicated descriptions, so they fit the claimed time. $\blacksquare$
