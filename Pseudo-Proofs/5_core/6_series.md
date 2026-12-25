---
namespace: 5_core/6_series
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../1_basics/4_classical.md
  - ../1_basics/9_triples.md
  - ../3_interfaces/1_model.md
  - ../3_interfaces/2_records.md
  - ../3_interfaces/3_paths.md
  - 5_charts.md
---

# A fixed series for the nonalternating recursion

In the star method of [HJ](../references.md#references::ref::HJ) the group shrinks repeatedly. Recomputing a new series from scratch could change the meaning of a layer number. We fix a characteristic series of the entering kernel once, intersect it with each current kernel, and recompute the simple factors **within** these fixed intervals. A packing estimate bounds the number of intervals, and a separate estimate bounds a chief product inside one interval. We also construct the small faithful actions needed to impose the chart cuts.

---

<a id="5_core/6_series::def::state"></a>`def::state` << [5_core/5_charts::def::high](5_charts.md#5_core/5_charts::def::high), [1_basics/1_model::def::compact](../1_basics/1_model.md#1_basics/1_model::def::compact), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport), [3_interfaces/1_model::def::entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry)

**Definition (Current group and literal scopes).**
At entrance $E_0=K_0\le\operatorname{Sym}(X)$ satisfies the alternating bound. In a current call $E\le E_0$, $K\triangleleft E$, and $\pi:E\twoheadrightarrow H=E/K$ has a supplied faithful compact action. The query is on an explicit retained $E$-set $Y$. Keep the original $X$ and $k$. Cross-comparisons use a given identification and actual subgroup cosets. Equivalently use the two strings on a common $E$-set and the allowed group $E$, translating a target once. Both homogeneous sides are computed even if the cross fails.

In the literal case $K$ is recognized on $X$ by predicates of bounded absolute arity with their original sorts and incidence, as for the literal input of [entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry), but lowness is only required at a terminal. For every $y\in Y$ there is a decoder, a partial $K$-equivariant map from tuples on $X$ to $Y$ having $y$ in its image.

Different decoders can have separate role names. A tuple $v$ such that $K_v\le K_y$ suffices, by defining $g v\mapsto g y$ on its orbit. All fresh decoder lengths below are bounded absolutely. A decoder whose domain and values are restricted to an invariant subfamily still works there.

If a restriction of $K$ requires preservation of predicates on decoded values, add the pulled-back predicates on all tuples where the decoders are defined. For example, for a relation $R$ on pairs and two decoders $d_1,d_2$, the test on tuples $v_1,v_2$ is $R(d_1(v_1),d_2(v_2))$ on their product domain. This gives exactly the restriction because the old $K$ is recognized, its members respect the decoders, and the required values have representatives.

Multiple arguments use separate tuple copies. Only a bounded number of such arguments will occur per predicate. Recognition is needed for the kernel of the **current** parent. The other case of the recursion uses generated groups without any literal or decoder requirement.

---

<a id="5_core/6_series::lem::packing"></a>`lem::packing` << [5_core/5_charts::def::high](5_charts.md#5_core/5_charts::def::high), [1_basics/1_model::def::sections](../1_basics/1_model.md#1_basics/1_model::def::sections)

**Lemma (High factors in a quotient).**
Let $P\le\operatorname{Sym}(\ell)$ map onto a product $T=\prod_{a\in I}S_a$ of nonabelian nonalternating simple groups. For transitive $P$ with $\ell\ge1$,

$$
       \sum_{a\in I}\log\mu(S_a)\le2\log\ell,\qquad
       \log|T|\le4D_{\rm cut}(\log\ell)^2 .
$$

For arbitrary $P$ of retained degree and with all factors high, $|I|\le\ell\,2^{-uk/2}$.

**Proof.**
For a transitive permutation group the product of the least degrees of simultaneous nonabelian simple quotients is at most the square of the degree by the simultaneous quotient bound of [GI](../references.md#references::ref::GI). This proves the first inequality without any condition on the kernel. The second follows from [minimum](../1_basics/4_classical.md#1_basics/4_classical::lem::minimum) by bounding the sum of squares by the square of the sum.

In general assign each factor to one $P$-orbit through which its projection factors. Such an orbit exists since the pointwise kernels of all orbits are normal with trivial intersection. If they all projected onto $S_a$, their iterated commutator would still project onto it by perfectness but lie in the intersection. For a single orbit use the kernel itself.

The projections assigned to a given orbit descend jointly to its induced group, still mapping onto their product. Every $\log\mu(S_a)$ exceeds $uk$ by [sizes](5_charts.md#5_core/5_charts::lem::sizes), so by the first inequality at most $O_A(1/u)$ factors are assigned to each orbit.

A used orbit has size at least $\mu(S_a)>2^{uk}$ by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations), so at most $\ell\,2^{-uk}$ orbits are used. Absorb $O_A(1/u)$ into $2^{uk/2}$ at the polynomial threshold. $\blacksquare$

---

<a id="5_core/6_series::lem::radical"></a>`lem::radical` << [5_core/5_charts::def::high](5_charts.md#5_core/5_charts::def::high)

**Lemma (Low radical and socle).**
In a permutation section satisfying the alternating bound the largest normal low subgroup is characteristic and computable in polynomial time. Above it the quotient acts faithfully by conjugation on its socle, a product of high simple groups. The kernel of the permutation of these factors is solvable modulo the socle.

**Proof.**
The product of two normal low subgroups is low by extension closure in [sizes](5_charts.md#5_core/5_charts::lem::sizes). In the current quotient add a low minimal normal subgroup whenever one exists. If the solvable radical is nontrivial one can add that entire low characteristic subgroup. Otherwise list all minimal normal subgroups and test them. Use [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). When this stops there is no nontrivial low normal subgroup, since it would contain a low minimal one. The preimage accumulated is therefore the unique largest one and is characteristic.

Each remaining minimal normal subgroup is a product of isomorphic high simple groups. Their product is direct, since distinct minimal normal subgroups commute and have trivial centers. Its centralizer is trivial, since otherwise it contains a minimal normal subgroup, impossible by the trivial center of the socle.

The kernel of the action on the list of simple factors is consequently a subgroup of the product of automorphism groups containing the inner product. Its quotient by the socle is solvable by [outer](../1_basics/4_classical.md#1_basics/4_classical::lem::outer). All required actions are obtained by conjugating the computed factors and testing equality. $\blacksquare$

---

<a id="5_core/6_series::def::intervals"></a>`def::intervals` << [def::state](#5_core/6_series::def::state)

**Definition (Frozen series and current layers).**
At entrance use a characteristic series

$$
                          1=N_0\le N_1\le\cdots\le N_d=K_0
$$

as follows. Starting in $K_0$, take the low radical, then the socle modulo that radical, then the additional kernel on the simple factors modulo this socle. Repeat in the permutation group on these factors, pulling the series back. Omit redundant terms. Write $M_0=1$. In the current call put

$$
\begin{aligned}
       M_t&=K\cap N_t,\\
       B_t/M_{t-1}&=\text{low radical of }M_t/M_{t-1},\\
       L_t/B_t&=\operatorname{Soc}(M_t/B_t)
                           =\prod_{a\in I_t} S_a .
\end{aligned}
$$

An empty product gives $L_t=B_t=M_t$. For $a\in I_t$ let $T_a\le L_t$ be the preimage of the pure $S_a$. Use subscripts such as $E_a,K_a$ for setwise stabilizers of this factor name. Write $\theta_a(g):S_a\to S_{ga}$ for the actual isomorphism induced by conjugation. Thus $L_t$ fixes the names and acts on the simple groups as their independent inner product, with kernel $B_t$ on this product.

---

<a id="5_core/6_series::lem::depth"></a>`lem::depth` << [def::intervals](#5_core/6_series::def::intervals)

**Lemma (Number and type of intervals).**
One has $d=O_A(1/u)$. All current $M_t,B_t,L_t$ are normal in $E$. The intervals $N_t/N_{t-1}$ are low or products of fixed simple coordinates of log order $O_A(k^2)$ each. In every current interval each $M_t$-orbit $C$ of simple factors in $I_t$ satisfies $\sum_{a\in C}\log|S_a|=O_A(k^2)$ and $|C|=O_A(u^{-2})$, and $M_t/L_t$ is low.

**Proof.**
The constructions of [radical](#5_core/6_series::lem::radical) are characteristic, including the kernel of the action on the simple factors of the socle. The simple coordinates themselves can be permuted by the ambient group. Elements of the product interval keep their individual coordinates.

At an iteration in a permutation group of degree $\ell$, the preimage of the socle maps onto its product of high factors. By [packing](#5_core/6_series::lem::packing) the next degree is at most $\ell\,2^{-uk/2}$. Starting at $2^{Ak}$ gives the length bound. Each individual order bound follows from [sizes](5_charts.md#5_core/5_charts::lem::sizes). Characteristic constructions and intersections with $K$ imply the required normalities.

A current interval is a subgroup of its frozen interval. In a nonlow interval consider any high chief factor of this subgroup or a quotient of it. Pull its numerator and denominator back to the subgroup. Intersect the numerator successively with the kernels of individual fixed coordinate projections and take the images in the chief factor.

Those images are normal under the acting subgroup, so the drop from the entire chief factor to triviality occurs at one coordinate. More explicitly, let $D$ be the preceding intersection, let $\psi$ map it onto the chief factor and let $p_a$ be the next coordinate projection. The drop means $D\cap\ker p_a\le\ker\psi$. Thus the chief factor is a quotient of $p_a(D)$ and its log order is $O_A(k^2)$. This also applies with an additional low normal base, since the image of that base in a high chief factor must be trivial.

For a current minimal normal product in $M_t/B_t$, the $M_t$-orbit of its simple factors consists of the entire product's factors, by minimality. Their number is $O_A(k^2/\lambda)=O_A(u^{-2})$ by the preceding bound. The factor action of $M_t$ thus embeds, after taking its image, into a product of symmetric groups of degree $O_A(u^{-2})$.

Each has log order smaller than $\lambda$ at the polynomial threshold. Use the inherited alternating bound, [radical](#5_core/6_series::lem::radical) for the additional outer actions and extension closure to conclude that $M_t/L_t$ is low. $\blacksquare$

---

<a id="5_core/6_series::def::charts"></a>`def::charts` << [def::intervals](#5_core/6_series::def::intervals)

**Definition (Actual chart letters).**
At $t$ use the $E$-set

$$
                     \Sigma_t=(X^3/M_t)\sqcup I_t .
$$

For $a\in I_t$ let $N(a)$ be the kernel of the projection $L_t\to S_a$. Use the list $\mathcal U_a$ of distinct stabilizers in $S_a$ of nonfixed labels in $X^3/N(a)$. A name in this list includes its axis $a$. A label here is the $N(a)$-orbit of one triple. It is nonfixed when some member of $S_a=L_t/N(a)$ moves that orbit. On each $E$-orbit of axes use one common chart transported by actual maps from one reference axis.

Thus each $\theta_a(g)$ is read in an actual group $F$ at the reference, the image of the reference-axis stabilizer in $\operatorname{Aut}(S)$, containing $S$. Use the same small supplement $W\le F$ of [supplement](5_charts.md#5_core/5_charts::lem::supplement) at all these axes. Reference identifications compose by cancellation at intermediate charts.

A **chart cut** at $t$ is the requirement $\theta_a(g)\in W$ in these coordinates for each axis, with the indicated supplement for its orbit. A cut through $t$ imposes the cuts for all intervals at most $t$ with their current data fixed before the cuts.

---

<a id="5_core/6_series::lem::cut"></a>`lem::cut` << [def::charts](#5_core/6_series::def::charts)

**Lemma (Decoding and imposing cuts).**
The lists $\mathcal U_a$ are nonempty sets of nontrivial proper subgroups. Their disjoint union and the axes admit equivariant partial decoders on $X^6$. The action on each list is faithful for its actual chart group. The set $\Sigma_t$ is fixed pointwise by $L_t$. A chart cut is computable, is literal on the kernel in the literal case, preserves the full image modulo $L_t$ and is proper when $I_t\ne\varnothing$. After a cut through $t$, writing $E'$ for the restricted group and $K'=K\cap E'$, one has

$$
                  E'L_t=E,\qquad K'\cap M_t\text{ low}.
$$

All these operations and their visible new domains cost a fixed power of the retained sizes.

**Proof.**

1. **Letters.** By [single](../1_basics/9_triples.md#1_basics/9_triples::cor::single) the simple quotient $L_t\to S_a$ moves a triple orbit of $N(a)$, since $\mu(S_a)$ exceeds the absolute threshold by [sizes](5_charts.md#5_core/5_charts::lem::sizes). Every nonfixed label has proper stabilizer and its index is at most $|X|^3<|S_a|$, so the stabilizer is nontrivial. For a triple $x$ form the list $(N(b)x)_{b\in I_t}$. From a pair of triples $x,x'$ read $(a,U)$ when the two lists differ in just the coordinate $a$ **and** $N(a)x$ is nonfixed by $S_a$. Take $U$ to be the stabilizer in $S_a$ of $N(a)x$.

   Every such letter is read, because a pure inner move at $a$ moving the first label has a lift in $L_t$ fixing all other labels. Conjugation transports this description. Forgetting $U$ decodes the axis. The other summand of $\Sigma_t$ has the ordinary triple decoder. Both summands of $\Sigma_t$ are fixed pointwise by $L_t$. The chart letters themselves may move.

   The inner action on $\mathcal U_a$ is nontrivial, since a proper nontrivial subgroup is not normal in a simple group. It is faithful by simplicity. Any kernel for $F$ centralizes this inner group and is trivial in $\operatorname{Aut}(S)$. Use [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations) for the triple stabilizers, subgroup equality and actual chart moves. The lists and their transported charts have retained sizes by the decoders and [supplement](5_charts.md#5_core/5_charts::lem::supplement).

2. **One cut.** Apply [transport](../3_interfaces/3_paths.md#3_interfaces/3_paths::lem::transport) to $L_t/B_t$ with these common charts and $W$. In detail an allowed generator can be corrected on the right by one lift of its entire tuple of required inner corrections. Add $B_t$ and lifts of the pure subgroups $W\cap S_a$ to the corrected generators.

   This gives exactly the new subgroup and covers every coset modulo $L_t$. In a comparison with separate sides the same correction is applied to the actual crossing representative in the prescribed reference coordinates. Properness for a nonempty layer follows from $|S_a|>|W|$ and independent inner actions.

   For literal recognition color all ordered tuples of length $22$ in each $\mathcal U_a$ by their individual $W$-orbits in the common reference chart, using the same rule across each axis orbit. By [bases](../3_interfaces/2_records.md#3_interfaces/2_records::lem::bases) there is a base of length at most $21$ and these colors force exactly one allowed $W$-map on a whole chart. Pull back using the six-coordinate decoders. The arity increase for this test is bounded by $6\cdot22$ original coordinates. Existing predicates are retained separately.

3. **A sequence of cuts.** Work in increasing interval order. Suppose the group $E_*$ after earlier cuts satisfies $E_*L_j=E$ for the last earlier layer $j<t$. Then $L_j\le M_{t-1}\le B_t$. For every $l\in L_t$ write $l=e_* l_j$ with $e_*\in E_*$ and $l_j\in L_j$. It follows that $e_*\in E_*\cap L_t$ and $e_*B_t=l B_t$.

   Thus $E_*\cap L_t$ still supplies all inner tuples at $t$, with kernel $E_*\cap B_t$. By step 2 the new group $E'$ satisfies $E'(E_*\cap L_t)=E_*$. Hence $E'L_t=E$. Starting with one cut proves the assertion by induction.

   On each layer the restricted kernel image inside $L_j/B_j$ lies in a product of the small $W$-groups. These have log order $O_A(u^{-2})<\lambda$, and the alternating bound is inherited on the restricted action. The layers below and above the socle part in that interval are low by definition and [depth](#5_core/6_series::lem::depth). Induction using extension closure proves that $K'\cap M_t$ is low. $\blacksquare$

---

<a id="5_core/6_series::lem::invisible"></a>`lem::invisible` << [def::state](#5_core/6_series::def::state)

**Lemma (Removing high factors invisible to an action).**
Suppose the image of $K$ on a supplied $E$-set $Y$ is low. One can restrict to $E'\le E$ with $K\cap E'$ low while preserving the entire joint image on $Y$ and $H$. In the literal case the restricted kernel is again recognized by predicates of bounded arity. Restoring the kernel of the original joint action gives the full original preimage.

**Proof.**
Let $N$ be the kernel of the two actions together. It lies in $K$. If $K$ is not low, $N$ cannot be low by extension closure. Refine an $E$-chief series through $N$ and take a high chief product inside $N$. For this product the two-triple decoder and one chart cut of [cut](#5_core/6_series::lem::cut) use just the normal numerator and denominator and independent inner images, so apply unchanged.

The correcting subgroup is in $N$, whence both actions have the same joint image. The restriction is proper and is literally recognized in the stated sense. Repeat inside the attained group. There are at most $\log(|X|!)$ strict drops. Compute the original kernel directly from the two action maps by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations) and lift the projected answers with this kernel, by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). $\blacksquare$
