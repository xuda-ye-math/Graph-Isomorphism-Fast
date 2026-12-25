---
namespace: 2_alternating/20_closure
imports:
  - ../1_basics/2_groups.md
  - 19_growth.md
  - 1_ports.md
  - 2_encodings.md
---

# Executing closure on actual vertices

A selected unit can contain many vertices, but one vertex of it suffices to reach the rest using the old closed set. We use the fixed-root comparisons of [HJ](../references.md#references::ref::HJ) with one such temporary root per selected exterior unit.

Include in each small-cap request the cost of compressing the returned groups on their domain of size $b$ to at most $b^2$ generators each by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). This costs a fixed polynomial in the original request time and gives a reply of polynomial length in $b$.

The roots are released together after each enlargement. Releasing them could enlarge the group substantially. We bound the new alternating sections inside the kernel fixing the old vertices, which lets us reuse the same cap at every enlargement.

---

<a id="2_alternating/20_closure::def::expansion"></a>`def::expansion` << [2_alternating/19_growth::def::input](19_growth.md#2_alternating/19_growth::def::input), [2_alternating/1_ports::def::literal](1_ports.md#2_alternating/1_ports::def::literal)

**Definition (An enlargement of a literal object).**
Use the bounds $q,J,W$ of the growth input and set

$$
                    C_{\rm loc}=(J+5)(1+W\log q)<Q ,
$$

where the inequality holds by [sizes](1_ports.md#2_alternating/1_ports::lem::sizes). This is a local cap for all enlargements in the same comparison. The old data are a literal presentation on a distinguished $U$ with supplied complete group and cross information of cap at most $C_{\rm loc}$. We allow an empty $U$ with the trivial group. In this module the old arity is at most three.

Suppose we are given an enlargement on $V^+\supseteq U$ with $|V^+|\le q$. It includes all old data on $U$, the distinction of $U$, a symmetric raw triple relation of list bound $J$, and additional explicit relations of arity at most three. Raw entries can carry weights as values. Here the raw relation is precisely the one on $V^+$, possibly a restriction of a relation on a larger set.
A specified list of at most $W$ distinct new source points together with $U$ generates $V^+$ by raw completion of pairs. These points are the **roots**. The list is a witness of generation. Only explicitly marked roots have to be carried after the temporary prescriptions are removed. For a complete comparison each side has such a generating list, and these two lists need not have the same length. Old and enlarged structures use the same signatures in a comparison. All explicit lengths in this module are polynomial in $q$.

---

<a id="2_alternating/20_closure::lem::fixed"></a>`lem::fixed` << [def::expansion](#2_alternating/20_closure::def::expansion), [2_alternating/1_ports::def::exits](1_ports.md#2_alternating/1_ports::def::exits)

**Lemma (An ordered root trial).**
For prescribed images of the roots the directed comparison of enlarged structures reduces to polynomially many small-cap requests on presentations of polynomial size in $q$. All group caps in these requests are at most $C_{\rm loc}$. A target list not generating the target enlargement can be rejected. At each nonempty step one gets the whole group and coset of the data imposed so far. An empty cross ends that directed trial.

**Proof.**

1. **Start and grow.**
   Check distinctness, membership in the new vertices, generation on the target and the old allowed cross. In a successful trial give the additional roots separate matching names. On their disjoint union with $U$, the full allowed group is the old one fixing the roots individually. Denote the actual reached set by $S$. For every ordered pair of $S$ take its raw completion list inside $V^+$, including all actual weight values.
   All such input addresses are present and transported. Use [occurrences](2_encodings.md#2_alternating/2_encodings::lem::occurrences) to reach the union of $S$ and the outputs.

   Its comparisons use the list lengths and the actual output weights and equalities. The entry over each pair before the equalities has the full permutation action on the finite list. The occurrence comparisons have cap at most $\max(C_{\rm loc},J)=C_{\rm loc}$. Implement their tests by [address](2_encodings.md#2_alternating/2_encodings::lem::address) and [exits](1_ports.md#2_alternating/1_ports::def::exits).
   There are at most $q^2$ input addresses and at most $q$ outputs per address since these are actual vertices. The occurrence presentation therefore has polynomial size. The direct presentation returned on the enlarged reached set uses arity at most three.

2. **Finish the data on $V^+$.**
   A map preserving the last data of the trial, including the prescribed roots, must carry every intermediate reached set and list because they are computed by the raw rule within this same scope. Thus an unequal stopping stage or size mismatch excludes the trial. Each nonfinal round strictly enlarges $S$ until all of $V^+$ has been reached, by the generation hypothesis.
   At the end impose the entire raw relation and all other required relations of the enlargement, including the old data and any marked subsets. Read full tuples with distinct symbols for absence, using [address](2_encodings.md#2_alternating/2_encodings::lem::address) on invariant domains, for instance all triples. These tests again use [exits](1_ports.md#2_alternating/1_ports::def::exits).

   This gives precisely the coset of isomorphisms of the enlarged structures with prescribed root images. The intermediate reached sets and list records are forced by these structures and roots, so they need not be retained in the output presentation. Use [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations) to return generators on $V^+$ itself. $\blacksquare$

---

<a id="2_alternating/20_closure::lem::release"></a>`lem::release` << [def::expansion](#2_alternating/20_closure::def::expansion), [2_alternating/1_ports::def::exits](1_ports.md#2_alternating/1_ports::def::exits)

**Lemma (Releasing all temporary roots).**
The full comparison of the enlarged objects with no additional root conditions can be computed with at most $q^{W+O(1)}$ small-cap requests and $q^{W+O(1)}$ further bit operations. Its two automorphism groups have cap at most $C_{\rm loc}$. This last assertion applies to each object having such a generating list and the stated old group bound. The output presentation is just the prescribed literal enlargement.

**Proof.**

1. **Exact union.**
   Use every target image list for the chosen source list, with the directed procedure of [fixed](#2_alternating/20_closure::lem::fixed). Every map of the enlarged objects transports the root-generated closure to the entire target and occurs in its trial. Conversely each success has passed all the specified data.
   After forgetting only temporary root prescriptions, [union](2_encodings.md#2_alternating/2_encodings::lem::union) gives the full answer. Keep permanent predicates, including any given permanent names. Compute the two independent self-comparisons as well, with lists generating their respective objects. There are at most $q^W$ trials per sweep.
   Updating and compressing the cumulative list of generators on $V^+$ after each success is polynomial in $q$ per trial.

2. **Cap of the new kernel.**
   Let $G^+$ be the full group on one enlargement and $N_U$ its kernel on $U$. The quotient is a subgroup of the old group. Inside $N_U$ let $H$ fix all the roots pointwise. Then $[N_U:H]\le q^W$. The cap of $H$ is at most $J$. Indeed successively fix each reached set pointwise, starting with $U$ and the roots. The current pointwise stabilizer acts on the lists of completions from pairs in that set.
   More explicitly, write $S_i$ for the reached sets after $i$ rounds from $U$ and the roots, $H_i$ for their pointwise stabilizers in $H$, and $L(u)$ for the completion list at $u\in S_i^2$. Then $H_0=H$ and

   $$
              H_i/H_{i+1}\ \hookrightarrow\
                    \prod_{u\in S_i^2}\operatorname{Sym}(L(u)).
   $$

   Indeed an element of $H_i$ fixes every list entry if and only if it fixes $S_{i+1}$ pointwise, so the kernel is $H_{i+1}$. Each list has degree at most $J$, and the final kernel is trivial. Use [cap](2_encodings.md#2_alternating/2_encodings::lem::cap) for all these extensions.

   Apply the index bound of the same lemma **inside $N_U$** with $s=J+5$. We get

   $$
              \operatorname{cap}(N_U)<(J+5)(1+\log_{J+5}(q^W))
                                      \le C_{\rm loc}.
   $$

   The full group $G^+$ has cap at most the maximum of this bound and the old cap. An index estimate made on the entire group instead would insert the old cap into the new bound. Taking the index inside the kernel avoids a growing bound under successive releases. $\blacksquare$

---

<a id="2_alternating/20_closure::prop::stages"></a>`prop::stages` << [2_alternating/19_growth::def::units](19_growth.md#2_alternating/19_growth::def::units), [def::expansion](#2_alternating/20_closure::def::expansion), [2_alternating/1_ports::def::exits](1_ports.md#2_alternating/1_ports::def::exits)

**Proposition (Three uses of the same enlargement).**
The following comparisons meet the hypotheses and conclusion of [release](#2_alternating/20_closure::lem::release). In each case retain the entire new literal data indicated below.

1. Form the initial closed set $U$ with the actual marked points and the raw relation on $U$.
2. At a growth step, compare the new closure $U^+$ with all old data on $U$, the raw relation on $U^+$, the selected unit union, the partition of its exterior portion into units and every prescribed unit mark as an actual subset.
3. At a site choice, let $X_s$ be the union of the exterior units in a site $s$. Compare the local objects on $U\sqcup X_s$, with the old data on $U$, the raw relation induced on $U\sqcup X_s$, the distinction of the two parts, and the unit partition of $X_s$. Use as a type tag whether $s$ contains the unit $U$. This applies between any two such sites in either object, including when $X_s$ is empty.

The cost bound is per comparison. A previous directed failure in the old data excludes the whole corresponding directed run.

**Proof.**

1. **Initial set.**
   Take the empty old set. Use the smoothing markers and the chosen point of $L_0$ as roots, merging repeated positions only after checking their exact equality pattern. The previous pins and the anchor when present lie outside $V_0$. The smoothing markers and the chosen point of $L_0$ generate $U$ by definition, with the same closure inside $U$ since it is closed. Give the prescribed positions permanent names. There are at most $W$ distinct roots since $W$ bounds the number of smoothing markers plus one.

2. **Growth.**
   Take one temporary root in each selected exterior unit, at most $W$ by [growth](19_growth.md#2_alternating/19_growth::prop::growth). Within $U^+$ the roots and $U$ reach every selected unit along its paths using pairs $(u,x)$ with $u\in U$. Their closure therefore gives all of $U^+$. The repeatable procedure of [release](#2_alternating/20_closure::lem::release) applies. Only the completed comparison on $U^+$ is used at the next visit.
   The old distinguished subset, unary marks and unit relations are preserved. The new group need not induce the entire previous group on $U$.

3. **A site.**
   Use the same temporary root choice for the exterior units in the site, again at most $W$. Their anchored paths lie wholly in $U\sqcup X_s$. They therefore generate that entire domain even under the induced relation. A true global transport of the sites and old data induces an isomorphism of these local objects. On the copies of $U$ use the full old comparison for the relevant pair of sides.
   In particular for two sites on one side use the old homogeneous group on that side. The comparison of the induced raw data is exact by the preceding lemmas including when there is no exterior root. Attach the tag about $U$ by respecting its value when comparing types.

   In all three uses the permanent data have arity at most three. Each growth step keeps the old data once and adds a constant number of raw tables, unit relations and at most $W$ unary marks. There are at most $O(\log q)$ growth steps. All bounds on $W$ imply $W\le q$ at the standing scale. Replacing temporary records by the completed presentation at each step keeps the explicit size polynomial in $q$. $\blacksquare$
