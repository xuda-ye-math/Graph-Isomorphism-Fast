---
namespace: 5_core/8_above
imports:
  - ../3_interfaces/2_records.md
  - 3_auxiliary.md
  - 5_charts.md
  - 6_series.md
  - 7_progress.md
---

# Comparisons blind to an inner product

Before imposing a chart constraint in the nonalternating algorithm of [HJ](../references.md#references::ref::HJ), we may need to match the axes and the parent together with specified outer coordinates. Because $L_t$ acts trivially on the data in these tests, a chart cut can enforce progress without losing any image on the tested data. The result returns to the current group, where we will still have all inner corrections available.

---

<a id="5_core/8_above::def::calls"></a>`def::calls` << [5_core/7_progress::def::weight](7_progress.md#5_core/7_progress::def::weight), [5_core/6_series::def::charts](6_series.md#5_core/6_series::def::charts)

**Definition (Advanced call).**
At a given state with first nonlow interval $i$, an advanced call is a comparison in the same format at a strictly greater first nonlow index, at the same index with strictly smaller orbit weight parameter, or at a low kernel. An invocation is charged as a subproblem with its own exact coset returned on the calling group. We count one such call per directed comparison. When a complete answer is needed, count the two homogeneous tasks and the cross task separately, even if the latter fails at an earlier alignment.

Fix $t\ge i$. A retained set **above** $t$ is one on which $L_t$ acts trivially. For literal use, require partial decoders of bounded absolute arity on $X$ for the kernel left after a chart cut through $t$.

---

<a id="5_core/8_above::lem::above"></a>`lem::above` << [def::calls](#5_core/8_above::def::calls)

**Lemma (Advancing past a layer).**
Ordinary strings on such an above-layer set can be compared by one advanced call per direction and retained polynomial work. The complete answer in the current group is recovered. If the positions already have decoders for $K$, a necessary comparison of such strings supports a literal restart on a strict result.

**Proof.**
Take the chart cut through $t$ by [cut](6_series.md#5_core/6_series::lem::cut). The restricted group maps onto the current image modulo $L_t$, and hence onto the original joint image on positions and parent. Its kernel over the parent intersects $N_t$ in a low subgroup. The new call therefore has first nonlow index greater than $t$ or is terminal.

Compare there and take the preimage from the joint action in the original group. This gives exactly the required coset because the test factors through that image. For an equivalent computation on positions alone, any map can first be corrected on the right into the cut by an element of $L_t$, which fixes all the data. Adjoin all these corrections on return.

When the original $K$ already has decoders, preserving the prescribed colors on those positions gives literal recognition inside $K$ after a successful comparison and translation, by [state](6_series.md#5_core/6_series::def::state). Use [restart](7_progress.md#5_core/7_progress::lem::restart) for a strict restriction. In particular this applies to fixed-length tuples in $\Sigma_t$ and tests on boundedly many such tuples. A predicate on an invariant domain can be extended to a fixed product by a membership bit and a blank outside. If the domain depends on the side, compare the membership bit as well. $\blacksquare$

---

<a id="5_core/8_above::def::oriented"></a>`def::oriented` << [def::calls](#5_core/8_above::def::calls)

**Definition (Oriented occurrences).**
An occurrence $e$ uses a bounded ordered list of names in $\Sigma_t$, with fixed role names. Include every moving argument in the ordered list. It designates a bounded number of axes of $I_t$, included in its arguments. After aligning any required membership predicates, take a common invariant occurrence set of retained size, counting all fixed roles.

In transported charts write $\sigma_e(g)$ for the tuple of outer classes of the chart maps on these axes. The corresponding product of outer groups is denoted by $O_e$. One can take the full outer groups, using the reference identifications within each orbit. The product is common on each occurrence orbit. The action on oriented occurrences is

$$
                    g(e,\omega)=(ge,\sigma_e(g)\omega),
                             \qquad\omega\in O_e .
$$

In particular the listed axes are ordered roles. For $g'$ after $g$ the product rule is $\sigma_e(g'g)=\sigma_{ge}(g')\sigma_e(g)$, with no permutation of the output slots. A local map requirement is supplied, within each possible orbit and on both sides, by empty sets or cosets

$$
                         \Theta_{e,e'}\subseteq H\times O_e
$$

with identity, composition and inverse laws. The test on an actual map $g$ requires $(\pi(g),\sigma_e(g))\in\Theta_{e,ge}$ for every source occurrence. Transport of the list uses the original action on each entry in $\Sigma_t$. Take the fixed roles as separate sorts.

---

<a id="5_core/8_above::lem::outer"></a>`lem::outer` << [def::oriented](#5_core/8_above::def::oriented)

**Lemma (Outer and parent requirements).**
All tests in [oriented](#5_core/8_above::def::oriented) can be imposed together in the actual comparison by retained group operations, compact occupied comparison and one advanced call per direction. A comparison of this kind, by itself, does not require that the kernel of the resulting group be literally recognized.

**Proof.**

1. **Formal palette.** From $(e,\omega)$ to $(e',\omega')$ admit the parent elements $h$ with

   $$
                         (h,\omega'\omega^{-1})\in\Theta_{e,e'}.
   $$

   Compute these cosets by the given projection to the small outer product, taking full fibers and then projecting to $H$. The projection is traversable since $|O_e|\le2^{O_A(u^{-2})}$ by [supplement](5_charts.md#5_core/5_charts::lem::supplement) and bounded length. These sets of parent arrows satisfy composition and inverse laws.

   For a reference object in each connected class take its automorphism subgroup $U$ in $H$ and reference arrows $h_y$ to the oriented occurrences. The typed palette value there is $h_y U$. A parent element $h$ carries that value to the one at $y'$ exactly when $h_{y'}^{-1}h h_y\in U$, precisely the arrow condition.

2. **Actual assignment.** First align the occupied multiset of palette values with multiplicities by [occupied](3_auxiliary.md#5_core/3_auxiliary::lem::occupied) under the actual parent group. This is necessary because the original map permutes the oriented occurrences. Lift the full answer to $E$ and pull back the target by the actual representative, transporting both occurrences and palette.

   The remaining subgroup contains $K$ and acts on the common occupied palette. Compare the graphs of the assignments from oriented occurrences to these values, with the real joint action on both coordinates. Writing $c(e,\omega)$ for the assigned value, the comparison in the original coordinates imposes

   $$
          \pi(g)c_{\mathrm s}(e,\omega)
                =c_{\mathrm t}\big(ge,\sigma_e(g)\omega\big).
   $$

   By step 1 this means $(\pi(g),\sigma_e(g))\in\Theta_{e,ge}$ since $(\sigma_e(g)\omega)\omega^{-1}=\sigma_e(g)$. Only the occupied palette is used in this graph.

3. **Advancement and decoding.** The graph domain is above $t$, since $L_t$ fixes $\Sigma_t$, supplies only inner changes there and lies in $K$. In a chart cut through $t$, a tuple decoding the occurrence and a short $W$-base in every participating chart has stabilizer in the restricted kernel fixing that occurrence's orientation. In fact the base forces identity on the whole chart by [bases](../3_interfaces/2_records.md#3_interfaces/2_records::lem::bases).

   The kernel also fixes all palette names. Thus for each orbit of the graph domain one can choose a representative and a tuple of bounded length with stabilizer fixing that representative. Take its orbit decoder by [state](6_series.md#5_core/6_series::def::state). The retained subgroup after the palette alignment has the same kernel $K$, so the chart corrections remain available. Use [above](#5_core/8_above::lem::above) and restore the alignment and preimages.

   The oriented occurrences, occupied palette, assignment graph and decoder domains all have retained size. Charge the auxiliary domains of the occupied comparison under its own bounds. The palette multiplicities alone need not encode which value goes to which occurrence. This is why the last graph comparison uses the whole assignment. $\blacksquare$

---

<a id="5_core/8_above::rem::use"></a>`rem::use` << [def::oriented](#5_core/8_above::def::oriented)

**Remark (When a restart is justified).**
A bare comparison on tuples of $\Sigma_t$ uses the final clause of [above](#5_core/8_above::lem::above). The result of [outer](#5_core/8_above::lem::outer) serves as an intermediate subgroup for a further lift. In a literal calculation a restart then uses recognition of the lifted condition on the original kernel. This distinction avoids assuming a bounded-tuple test for arbitrary outer classes of a simple group.
