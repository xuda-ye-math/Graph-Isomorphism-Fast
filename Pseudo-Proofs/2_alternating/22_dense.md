---
namespace: 2_alternating/22_dense
imports:
  - ../1_basics/2_groups.md
  - 11_anchor.md
  - 19_growth.md
  - 1_ports.md
  - 20_closure.md
  - 21_host.md
  - 2_encodings.md
  - 4_palette.md
---

# Completing the dense comparison

We complete the two dense alternatives of [HJ](../references.md#references::ref::HJ) on the actual vertices. In the exact-weight case, having enough vertices in the reached set ensures that every other vertex occurs in a short list of completions. In the anchored case, sufficient mass implies sufficient size, and the final lists come from the full quartet relation.

After all vertices are present we impose the original selected table, keeping every auxiliary point until this last comparison has succeeded. All these comparisons use the same small-cap operation. In particular there is no additional operation for an abelian group acting on a family of local objects.

---

<a id="2_alternating/22_dense::def::state"></a>`def::state` << [2_alternating/19_growth::def::input](19_growth.md#2_alternating/19_growth::def::input), [2_alternating/1_ports::def::literal](1_ports.md#2_alternating/1_ports::def::literal)

**Definition (A trial after growth).**
Fix the source choices and a trial of their target images. If growth stops at $m_1\ge1/4$, take $S=U$ on the literal object of [stages](20_closure.md#2_alternating/20_closure::prop::stages). At a table stop take $S$ on the larger object of [host](21_host.md#2_alternating/21_host::prop::host). In both cases the actual reached vertices $S$ are distinguished. The other points of the presentation are auxiliary and are disjoint from the entire $V$.
The group has cap less than $Q$.

Keep as prescriptions the earlier pins, the anchor if present, the actual point marks and the unit marks as subsets of their actual domains. Include all additional final choices when made. Repetitions and overlaps within these data retain their equality. A successful original map in a trial must carry the full selected table and these prescriptions.

---

<a id="2_alternating/22_dense::lem::read"></a>`lem::read` << [def::state](#2_alternating/22_dense::def::state), [2_alternating/1_ports::def::exits](1_ports.md#2_alternating/1_ports::def::exits)

**Lemma (Reading actual completions with held vertices).**
At a trial one may prescribe additional vertices with their images and read actual completions of lists of pairs or triples of reached vertices. Suppose the list of addresses is transported by the current allowed maps after the point prescriptions, each address has at most $J$ completions, and the sets and completion tables are polynomial in $q$.
Each read requires at most two small-cap requests, and the resulting full presentation on the reached vertices and all old auxiliary points has arity at most four and cap less than $Q$.

**Proof.**

Impose point prescriptions on vertices already present by ordered point sifts using [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). Add new prescribed vertices as uniquely marked points. Check the equality patterns, including membership in the previous reached set, before doing this. Remember the previous set as a distinguished subset when needed.
These operations preserve literal presentations and do not increase the cap.

Apply [occurrences](2_encodings.md#2_alternating/2_encodings::lem::occurrences) on the current whole domain using [address](2_encodings.md#2_alternating/2_encodings::lem::address) and [exits](1_ports.md#2_alternating/1_ports::def::exits) for its two comparisons. In the list tests use all actual completions and their values, keeping the output equalities to all old vertices, including held vertices outside any analytic set.
The old auxiliary points are retained with their full data. The direct presentation of the readback adds at most four-operand predicates. Its cap is at most the maximum of the old cap and $J$, hence less than $Q$ by [sizes](1_ports.md#2_alternating/1_ports::lem::sizes). Each resulting map preserves precisely the old data and the prescribed read. Size and list tests on the target use the same actual scopes. $\blacksquare$

---

<a id="2_alternating/22_dense::lem::finish"></a>`lem::finish` << [def::state](#2_alternating/22_dense::def::state), [2_alternating/1_ports::def::exits](1_ports.md#2_alternating/1_ports::def::exits)

**Lemma (From the reached set to every vertex).**
In a trial on either input of [input](19_growth.md#2_alternating/19_growth::def::input), all actual vertices of $V$ can be reached in at most two more completion reads after prescribing $O(W)$ further source vertices. Try all their eligible images, with at most $q^{O(W)}$ trials. These steps and an exact final test give precisely the original maps of the trial on projection, including all earlier point and unit prescriptions.

**Proof.**

1. **Exact weights.**
   At a table stop the reached set has $|S|>3v/4$ by [growth](19_growth.md#2_alternating/19_growth::prop::growth) and $e=0$. At a mass stop $S=U$ has $|U|\ge v/4$. In this latter case only, if $U\ne V$, choose one $y\notin U$ and try its images. Read all weight lists at $(u,y)$ for $u\in U$ by [read](#2_alternating/22_dense::lem::read). Every positive completion lies outside $U\cup\{y\}$.
   A completion in $U$ would force $y$ into the raw closure of $U$ by symmetry, and a completion at $y$ would be a forbidden repetition. The total weight is $|U|$, and each output $z$ receives at most $\sum_{u\in V}w(u,y,z)=1$. Thus there are at least $|U|$ distinct new outputs and the next reached set has size at least $2|U|+1>v/2$.

   In either case a reached set $S'$ of size greater than $v/2$ suffices. If needed read all pairs from $(S')^2$. For any missing $z$, the table $w(i,j,z)/v$ on $(i,j)$ has mass one and both marginals uniform by symmetry and the pair sums. In particular

   $$
         \sum_{(i,j)\in(S')^2}w(i,j,z)/v
               \ge 1-2(v-|S'|)/v>0 .
   $$

   Thus at least one of the read lists contains $z$.

2. **Anchored relation.**
   From [growth](19_growth.md#2_alternating/19_growth::prop::growth) the reached set has $\nu$-mass at least $1/4$. The upper bound $\nu(i)\le8bG_0/v$ of the growth input gives $|S|\ge v/(32bG_0)$. Apply [cover](11_anchor.md#2_alternating/11_anchor::lem::cover) with $S_0=S$, $W_0=32bG_0$. Use its actual chosen pairs and try their ordered images. Keep the anchor $z$ with its prescribed image as a held vertex. It is outside $V_0$.
   This imposes equality to it in reads without including it in the initial analytic set. If it is one of the pair marks the prescriptions must coincide.

   The first read uses the triples $(y,a,c)$ with $y\in S_0$ and $(a,c)$ a chosen pair. Distinguish $S_0$ and the pair marks. In particular if the prescribed anchor occurs as an output, its occurrence must be linked to this same held point. The second read uses the entire cube of the resulting set of actual vertices, which contains the $S_1$ of [cover](11_anchor.md#2_alternating/11_anchor::lem::cover). Including the held anchor can only enlarge that cube.
   Both reads use the full relation $\mathcal H$ and are exact by [read](#2_alternating/22_dense::lem::read). The coverage lemma guarantees all source vertices. In either input, failure to cover all target vertices excludes a true global map in this trial, since a true map transports the same scopes and all their outputs.

3. **All the original data.**
   Now keep all auxiliary sorts. Restore the original pins as named vertices, with the chosen images. Read the complete selected table on the original alphabet including those pins. Include also every prescribed point and every prescribed unit as a unary relation on its actual vertices, including units absent from the visible sites.
   The addresses for the selected table are all the injective $t$-tuples, transported before testing the values. Use [address](2_encodings.md#2_alternating/2_encodings::lem::address) for these and the additional tests. This joint small-cap comparison is on at most $q^{O(t+1)}$ points, with the same cap because the record images are forced.

   Every solution of the enlarged comparison projects to an original solution carrying its prescribed marks. Conversely a true solution with those marks preserves the palette and both choices of raw relations when applicable. It transports every growth step by [growth](19_growth.md#2_alternating/19_growth::prop::growth), since all earlier point and unit images and numerical choices are respected.
   All its intermediate restrictions therefore belong to the full returned cosets by [stages](20_closure.md#2_alternating/20_closure::prop::stages). At a table stop it lifts to a single joint map by [host](21_host.md#2_alternating/21_host::prop::host). Its physical images carry all the final completion lists in the prescribed trials, so it extends on every addressed copy and passes the joint test.
   This proves equality on projection, regardless of whether the action on the invisible part of the table was determined by the vertices. Restrict the representative and generators to the actual alphabet, using [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). $\blacksquare$

---

<a id="2_alternating/22_dense::prop::dense"></a>`prop::dense` << [2_alternating/19_growth::def::input](19_growth.md#2_alternating/19_growth::def::input), [2_alternating/1_ports::def::exits](1_ports.md#2_alternating/1_ports::def::exits), [2_alternating/4_palette::def::local](4_palette.md#2_alternating/4_palette::def::local)

**Proposition (Cost and exactness of the dense exits).**
Assuming the small-cap operation of [exits](1_ports.md#2_alternating/1_ports::def::exits), the two growth inputs admit complete selected-table comparison under the indicated pins in $2^{O(K^2/x)}$ bit operations. These exits make no fresh requests. Every enlarged presentation submitted to the small-cap operation has at most $q^{O(t+1)}$ bits with an absolute exponent and arity at most four.

**Proof.**

1. **Directed search.**
   Use the source anchor when needed, smoothing markers and the initial prescribed point. Try the actual target images in those roles, rejecting any data incompatible with the construction. At a growth step use [growth](19_growth.md#2_alternating/19_growth::prop::growth) for the source choice. Enumerate all corresponding target unit lists and reproduce the numerical rules on those images.
   Check all size and mass requirements used to justify a successful branch, for instance matching the transported unit masses and the sizes of the selected sets. These checks hold for every genuine map. Requiring a particular ordering of the other units is unnecessary. Complete the actual vertex comparison at each stage by [stages](20_closure.md#2_alternating/20_closure::prop::stages) before resuming growth.

   At a table choice use [host](21_host.md#2_alternating/21_host::prop::host) for the indicated site action. Use [finish](#2_alternating/22_dense::lem::finish) in both stopping cases. Liftability of a true map in its trials proves coverage, and every projected success has passed the original test. Merge by [union](2_encodings.md#2_alternating/2_encodings::lem::union), including the two independent self-comparisons.

2. **Number of choices.**
   A sweep of temporary root images uses $q^{W+O(1)}$ requests and additional operations per enlargement. By [release](20_closure.md#2_alternating/20_closure::lem::release) it returns one complete coset or failure for that scope. Each later visit receives that combined result. Hence a sweep contributes to the work per visit and creates no separate history for each of its successful trials. The number of permanent growth marks along a branch is at most $\log_{D_0}(12v)=O(k_q/x)$. The initial, smoothing, site and final marks together use $O(W)$ further images on that branch.
   At each prescription there are at most $q$ possible target names or vertices. Given the answers to previous choices, the algorithm determines the next source choice by fixed rules. The possible histories, including partial ones, therefore number at most $q^{O(W+k_q/x)}$, allowing delimiters for lists. This also bounds the total number of visits times a polynomial in $q$.
   Each site stop has at most polynomially many pairwise local objects to compare. The extra computation of [growth](19_growth.md#2_alternating/19_growth::prop::growth) per visit, $q^{O((1+x)^3)}$, is within $q^{O(W)}$.

3. **Individual calls and total cost.**
   Before the final table test each presentation has size polynomial in $q$. In particular the old history has only one copy per visible site at the single table stop, and a root sweep is compressed to the direct presentation before new conditions are imposed. Every comparison uses the actual explicit data and generators on its domain, with no extra domain indexed by trials.
   The final addressed positions cost $q^{O(t+1)}$ bits, with an absolute exponent, by [address](2_encodings.md#2_alternating/2_encodings::lem::address) and the rational length bounds in the construction. Arity is at most four. By [sizes](1_ports.md#2_alternating/1_ports::lem::sizes) this is an absolute polynomial in $N$, so the common $a$ can include all these lengths. Caps are strictly below $Q$ throughout.

   The log of the number of requests and of the additional work is bounded by

   $$
                         O\big((t+1+W)k_q+k_q^2/x\big)=O(K^2/x)
   $$

   by [sizes](1_ports.md#2_alternating/1_ports::lem::sizes). Adding the log time for one small-cap request gives the same order. $\blacksquare$
