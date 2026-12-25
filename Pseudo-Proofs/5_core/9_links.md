---
namespace: 5_core/9_links
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../1_basics/4_classical.md
  - 2_retained.md
  - 5_charts.md
  - 6_series.md
  - 7_progress.md
  - 8_above.md
---

# Deficient projections and linked coordinates

This module proves two restrictions in the star algorithm of [HJ](../references.md#references::ref::HJ). An axis may lack some inner automorphisms, or two axes may have to act together through a specified isomorphism. In each case we find a necessary restriction and give bounded-arity recognition of its kernel.

The two tests use orbit data differently. When some inner maps are missing, we give each orbit on six letters its own color. To impose a link we require equality of parts of an orbit partition to be preserved. The parts themselves may then move.

---

<a id="5_core/9_links::def::tables"></a>`def::tables` << [5_core/8_above::def::calls](8_above.md#5_core/8_above::def::calls), [5_core/8_above::def::oriented](8_above.md#5_core/8_above::def::oriented)

**Definition (Chart tables).**
At a layer $t\ge i$ let $B=B_t$ and $L=L_t$. We may select a subset of the axes by comparing its membership bit on the bare domain $\Sigma_t$. We may also align a relation on a bounded number of axes. A necessary strict answer is handled immediately by [restart](7_progress.md#5_core/7_progress::lem::restart) and [above](8_above.md#5_core/8_above::lem::above). Thus in the absence of such a return the selected sets and bare relations agree and are invariant under the current $E$. This uses that a nonempty coset of $E$ in $E$ is all of $E$.

Consider source and target copies of the selected axes. For two such objects $a,b$ in one possible orbit of underlying axes let

$$
                      \mathcal T_{a,b}\subseteq H\times F
$$

be empty or a supplied coset, in the common charts of [charts](6_series.md#5_core/6_series::def::charts). These tables have identity, composition and inverse laws. The component in $F$ is read as a map of simple groups, and acts from $\mathcal U_a$ to $\mathcal U_b$. A requirement specified by such a table asks that

$$
                 (\pi(g),\theta_a(g))\in\mathcal T_{a,ga}
$$

at every selected axis, using the appropriate source and target copies. It will suffice for the requirement to be necessary for every original solution.

---

<a id="5_core/9_links::lem::deficient"></a>`lem::deficient` << [def::tables](#5_core/9_links::def::tables)

**Lemma (A missing inner projection).**
Suppose every original solution satisfies the supplied tables. Assume the selection is nonempty and every

$$
                        J_a=\{f:(1,f)\in\mathcal T_{a,a}\}
$$

misses the inner group, that is, $S_a\nleq J_a$. In either mode one can impose a necessary, possibly enlarged, condition that gives an empty answer or a proper coset in $E$. It supports a literal restart when required. The calculation uses compact comparisons on retained actions, retained group operations and an advanced comparison.

**Proof.**

1. **An enlargement by colors.** Replace $J_a$ by the subgroup $J_a^+$ of $F$ fixing every individual $J_a$-orbit on $\mathcal U_a^6$. This is a compact ordinary comparison by [ordinary](2_retained.md#5_core/2_retained::thm::ordinary), since the chart group has log order $O_A(k^2)$ by [sizes](5_charts.md#5_core/5_charts::lem::sizes) and [outer](../1_basics/4_classical.md#1_basics/4_classical::lem::outer), and is faithful on $\mathcal U_a$ by [cut](6_series.md#5_core/6_series::lem::cut). It still misses $S_a$. Otherwise every $S_a$-orbit on this power is contained in a $J_a$-orbit, contradicting [probe](5_charts.md#5_core/5_charts::lem::probe).

   For every $(h,f)\in\mathcal T_{a,b}$ one has

   $$
                     fJ_af^{-1}=J_b,\qquad fJ_a^+f^{-1}=J_b^+.
   $$

   The first equality follows by composition and inversion with this arrow, and the second by transportation of orbit colors. Thus replacing each table by

   $$
        \mathcal T_{a,b}^+=\mathcal T_{a,b}(\{1\}\times J_a^+)
   $$

   gives tables with the same laws. The automorphisms over parent identity at $a$ are exactly $J_a^+$. The new subgroup lists follow by adjoining the indicated generators.

2. **Lifting through inners.** Project these tables to the parent and outer chart. Apply [outer](8_above.md#5_core/8_above::lem::outer) at the single-axis occurrences. All of $L$ is in the resulting homogeneous group since $L$ fixes the axes, has trivial parent and supplies only inners. For an actual representative satisfying the projected requirements, take at each axis an arrow of the enlarged table with the same parent and outer class.

   This is a fiber of a supplied homomorphism. If $g$ is the actual representative and $f_a$ the chosen chart to $ga$, then $\theta_a(g)^{-1} f_a$ is inner on the source. Lift the entire tuple of these inners at once to $l\in L$ using the full product $L/B$. We obtain

   $$
          \pi(gl)=\pi(g),\qquad
          \theta_a(gl)=\theta_a(g)\theta_a(l)=f_a
   $$

   on the selected axes, so $gl$ satisfies the enlarged requirements.

   Correct the projected homogeneous generators in the same way on the source side. Include $B$, lifts of the pure $J_a^+\cap S_a$ on selected axes, and lifts of all other pure factors. This is exactly the part of $L$ satisfying the homogeneous tests. The generated group maps onto the full projected answer modulo $L$ and contains its required kernel there. It therefore gives the full homogeneous answer to the enlarged tests. Apply [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations) and [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer) for all the lifts.

3. **Strictness and recognition.** A pure inner at a selected source axis outside $J_a^+$ violates its own requirement. To recognize the restriction inside $K$, take the original arrows with parent $1$ between source axes. Color each axis by its class under these arrows, and each point of the disjoint union of their sixth powers by its own class under the same arrows. Preserve the individual colors.

   If the axis class allows a move from $a$ to $b$, fix one original arrow $(1,f)$ making that move. On the single source fiber the other colors are precisely the $J_a$-orbits. An actual chart $f'$ moving $a$ to $b$ preserves all the colors exactly when $f^{-1}f'$ fixes these individual orbits, or $f^{-1}f'\in J_a^+$.

   This is precisely the enlarged kernel test, since multiplication by $J_a^+$ cannot create a parent-$1$ arrow where none existed. The axis colors exclude those missing moves. The classes are computable from table representatives and subgroup generators by orbit search. Pull back by [cut](6_series.md#5_core/6_series::lem::cut) and [state](6_series.md#5_core/6_series::def::state). Thus the strict restriction can be used in [restart](7_progress.md#5_core/7_progress::lem::restart). $\blacksquare$

---

<a id="5_core/9_links::def::diagonal"></a>`def::diagonal` << [5_core/6_series::def::charts](6_series.md#5_core/6_series::def::charts)

**Definition (A graph of simple groups).**
Let $S$ be a nonabelian simple group acting faithfully on a finite set $\mathcal U$. Let $S'$ act faithfully on a finite set $Z$, and let $\varphi:S\to S'$ be a supplied isomorphism. On $\mathcal U^6\times Z$ take the equivalence relation of lying in the same orbit of

$$
                      D_\varphi=\{(s,\varphi(s)):s\in S\}.
$$

This uses equality of parts of a partition. There is no fixed name for an individual part. For two charts use their actual sets of letters in the indicated order.

---

<a id="5_core/9_links::lem::diagonal"></a>`lem::diagonal` << [def::diagonal](#5_core/9_links::def::diagonal)

**Lemma (Recognition of the graph).**
The setwise stabilizer of the partition of [diagonal](#5_core/9_links::def::diagonal) in $S\times S'$ is $D_\varphi$. If two genuine maps of the letter sets transport the two simple actions by isomorphisms $\tau,\tau'$, they transport this partition to the partition for $\widetilde\varphi$ exactly when

$$
                         \tau'\varphi=\widetilde\varphi\tau.
$$

**Proof.**
Any subgroup properly containing the graph contains a nonidentity pure element, by removing a graph element with the same first coordinate. Conjugating by the graph generates the whole second factor there by simplicity, and then one has the entire product. Suppose this product preserves the partition. Its kernel on the parts contains $D_\varphi$ and is normal, so is the whole product. Indeed the graph is not normal, since conjugation on just the second factor by a nonidentity element changes it. Thus each graph orbit is a product orbit.

Choose a $z\in Z$ moved by $S'$. For a tuple $v\in\mathcal U^6$ we have

$$
    D_\varphi(v,z)\cap(\mathcal U^6\times\{z\})
                     =(\varphi^{-1}(S'_z)v)\times\{z\}.
$$

If each graph orbit is a product orbit, the right side equals $(Sv)\times\{z\}$. The proper subgroup $\varphi^{-1}(S'_z)$ would have the same orbits on $\mathcal U^6$ as $S$. This contradicts [probe](5_charts.md#5_core/5_charts::lem::probe). Hence the stabilizer is the graph. Transporting partitions transports their stabilizers within the two simple actions and gives the equation. Conversely the equation carries one graph to the other and hence carries their orbits. $\blacksquare$

---

<a id="5_core/9_links::def::links"></a>`def::links` << [def::tables](#5_core/9_links::def::tables)

**Definition (Consistent links).**
Take an aligned equivalence on selected axes. On the source, for every related pair $a,b$ supply a map $\varphi_{ab}:S_a\to S_b$ which is an isomorphism, with

$$
              \varphi_{aa}=1,\qquad
              \varphi_{bc}\varphi_{ab}=\varphi_{ac}.
$$

Give the same data $\varphi'$ on the target. The link condition on an actual map $g$ is

$$
                 \theta_b(g)\varphi_{ab}
                  =\varphi'_{ga,gb}\theta_a(g).
$$

A link between distinct axes is called nontrivial. No choice of a common reference between unrelated chart groups is required.

---

<a id="5_core/9_links::lem::linked"></a>`lem::linked` << [def::links](#5_core/9_links::def::links), [def::diagonal](#5_core/9_links::def::diagonal)

**Lemma (A linked restriction).**
A necessary system of consistent links with at least one nontrivial source link gives an empty answer or a proper coset in $E$, with literal recognition of the kernel when required. The computation uses retained operations and above-layer tests.

**Proof.**

1. **Outer classes.** Use ordered related pairs as occurrences. At each pair move allow all parents and precisely those pairs of outer classes that satisfy the link equation modulo inners. The test of two maps modulo inners is well-defined because an isomorphism carries the inner group to the inner group. Composition and inverses respect the equation.

   One can list all outer pairs by [supplement](5_charts.md#5_core/5_charts::lem::supplement), using the full automorphism models in the two charts. To compare maps differing by an automorphism of one simple group, compute the difference there on generators and test membership in the inner group. The list is retained by [sizes](5_charts.md#5_core/5_charts::lem::sizes). Apply [outer](8_above.md#5_core/8_above::lem::outer). Again $L$ is contained in the resulting homogeneous group.

2. **Inner correction.** For a projected representative keep its chart on one chosen root $a$ in each class. Prescribe at the other members $b$ the charts

   $$
                   \varphi'_{ga,gb}\theta_a(g)\varphi_{ab}^{-1}.
   $$

   These differ from $\theta_b(g)$ by right inners by step 1. Correct by a single lift in $L$. To see consistency, write $f_b$ for the prescribed chart and let $b,c$ be in the same class. Then

   $$
      f_c\varphi_{bc}
       =\varphi'_{ga,gc}\theta_a(g)\varphi_{ac}^{-1}\varphi_{bc}
       =\varphi'_{gb,gc}f_b .
   $$

   Correct each homogeneous generator in the same way. In $L/B$ the allowed source kernel is the product of the diagonals in the classes, parametrized by an arbitrary inner $s$ at a root and $\varphi_{ab}(s)$ at each related $b$.

   Unselected axes remain arbitrary. Lift these generators and include $B$. This gives the whole solution since all possible images modulo $L$ and the exact kernel in $L$ have been obtained. A pure inner at just one endpoint of a nontrivial link need not satisfy that link. In fact any nonidentity one fails it.

3. **Kernel recognition.** For each ordered pair of distinct related axes use the partition in [diagonal](#5_core/9_links::def::diagonal) on $\mathcal U_a^6\times\mathcal U_b$. Impose its transport by equality of parts on two ordered tuples with those axis roles, together with the bare equivalence. By [diagonal](#5_core/9_links::lem::diagonal) this imposes precisely the link equation, including for maps inducing arbitrary allowed outer automorphisms. The predicates have bounded arity on $X$ via [cut](6_series.md#5_core/6_series::lem::cut). Use the source predicates for the kernel in [restart](7_progress.md#5_core/7_progress::lem::restart). $\blacksquare$
