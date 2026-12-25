---
namespace: 2_alternating/24_recursion
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - 1_ports.md
  - 23_local.md
  - 2_encodings.md
  - 3_axes.md
  - 4_palette.md
  - 5_tests.md
  - 7_rounds.md
---

# The alternating recursion and its size bound

We analyze the recursion of [HJ](../references.md#references::ref::HJ) with directed returns. Each node carries an active permutation domain $X$, a group $G$ given by a literal presentation and a pending list of addresses $\Omega$<sup>[instance](1_ports.md#2_alternating/1_ports::def::instance)</sup>. At a node with a large alternating factor of degree $q$, there are three ways to continue the calculation.

| Kind of transition | Active domain | Guaranteed progress | Number per node |
| --- | --- | --- | --- |
| Strict continuation | Same $X$ | Same pending list, proper subgroup of $G$ | At most one |
| Prefix request<sup>[prefix](7_rounds.md#2_alternating/7_rounds::def::prefix)</sup> | Same $X$ | At most $q^{-1/2}$ times as many addresses | Polynomial in $N$ |
| Fresh request<sup>[local](4_palette.md#2_alternating/4_palette::def::local)</sup> | New set of at most $q^2$ points | Cap at most $q/B$ | Polynomial in $N$ |

Only the last two transitions create branches. A small-cap comparison<sup>[exits](1_ports.md#2_alternating/1_ports::def::exits)</sup> is a completed operation whose cost is charged at the current node.

---

<a id="2_alternating/24_recursion::def::start"></a>`def::start` << [2_alternating/1_ports::def::instance](1_ports.md#2_alternating/1_ports::def::instance), [2_alternating/1_ports::def::scale](1_ports.md#2_alternating/1_ports::def::scale)

**Definition (Starting questions).**
Fix sufficiently large absolute bounds on the initial presentation and query lengths, measured by powers of $N$. They include the presentations of any fresh request, its active points and list of addresses. For an arbitrary starting question of [instance](1_ports.md#2_alternating/1_ports::def::instance) within these bounds we use a common $a$ in the outer scale large enough for these fixed exponents.
We will obtain fixed exponents for the graph application independently of any later group comparison parameters.

A strict continuation has the same active set and original list of positions. It is on a proper subgroup of the source group with its allowed cross in the old coset. It is used only with a proof that the exact original answer is recovered from the one continuation. A failed directed cross entails no further self-comparison within that directed run.

---

<a id="2_alternating/24_recursion::lem::step"></a>`lem::step` << [def::start](#2_alternating/24_recursion::def::start), [2_alternating/7_rounds::def::prefix](7_rounds.md#2_alternating/7_rounds::def::prefix), [2_alternating/4_palette::def::local](4_palette.md#2_alternating/4_palette::def::local), [2_alternating/1_ports::def::exits](1_ports.md#2_alternating/1_ports::def::exits)

**Lemma (One step with exact returns).**
For a current directed outer question, assuming the required small-cap operation, one can finish it or reduce it to at most one strict continuation, using also at most $N^{O(1)}$ prefix and fresh requests. These may use the answers of earlier completed directed computations. The cost beyond them, including small-cap comparisons, is $2^{O(K^2/x)}$ on the size bounds of the operation.
Every prefix request, fresh request and strict continuation has a full literal presentation as in [instance](1_ports.md#2_alternating/1_ports::def::instance).

**Proof.**

1. **Trivial and small-cap cases.**
   An empty question returns the old coset, and an absent allowed cross gives directed failure. Otherwise pull the target back by the supplied representative. Use [chart](3_axes.md#2_alternating/3_axes::lem::chart) to find the highest large alternating chief factor if one exists.
   If none exists, the cap is less than $Q$ and [address](2_encodings.md#2_alternating/2_encodings::lem::address) gives a unary question for [exits](1_ports.md#2_alternating/1_ports::def::exits). Read its answer back to the original points.

2. **The tests.**
   With the factor present, add its chart, and run [round](7_rounds.md#2_alternating/7_rounds::lem::round), obtaining all comparisons on the indicated shorter lists by prefix requests. These retain the old active set. The literal chart and the ordered histories restrict the actual parent, and the union of the next slices is invariant in that restriction.
   When all tests finish without a nonuniform axis, apply [normalize](7_rounds.md#2_alternating/7_rounds::lem::normalize). It gives one strict continuation if the normalized cross is possible. Its restoration formula returns every original map, including maps omitted by the normalization.

3. **A nonconstant pack table.**
   In the other case the colors of [pack](5_tests.md#2_alternating/5_tests::def::pack) are a selected table on the injective ordered $t$-tuples of each axis. At least one is nonconstant. Use [local](23_local.md#2_alternating/23_local::thm::local) to construct and compare the assigned structures, using its fresh requests. A true map carries every pack color by [invariance](5_tests.md#2_alternating/5_tests::lem::invariance).
   Hence it must carry the assigned structures. Use [join](3_axes.md#2_alternating/3_axes::lem::join) to impose those exact local conditions, with the full oriented comparison on $C$.

   If there is no compatible cross, the original directed answer is empty. Otherwise some source alphabet has a nonconstant selected table, since constant and nonconstant tags are separate. The assigned structure there excludes some even motion, so the restriction on the source group is proper. Retain precisely the assigned tags and local structures on the chart. This is one strict continuation on the entire original query.
   A solution there is a solution in the old group, and every original solution is retained. In particular if we imposed just a partition, we still test the entire original query in the continuation. Return with all initial identifications undone.

4. **Access to the groups.**
   All operations on the presentation before and after the requests are polynomial in the current explicit sizes by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations) and the chart construction, apart from the accounted local reductions and small-cap requests. A positive directed answer includes its full source group by construction.
   Negative answers to requests used for a table constrain only their corresponding entries. Independent homogeneous entries are obtained in the indicated catalogues and do not introduce another strict continuation of the current directed question. The counts follow from [round](7_rounds.md#2_alternating/7_rounds::lem::round) and [local](23_local.md#2_alternating/23_local::thm::local). $\blacksquare$

---

<a id="2_alternating/24_recursion::lem::lengths"></a>`lem::lengths` << [def::start](#2_alternating/24_recursion::def::start), [2_alternating/1_ports::def::exits](1_ports.md#2_alternating/1_ports::def::exits)

**Lemma (A single absolute padding exponent).**
In the computation of a starting question all active domains have size at most $N^2$. Every current presentation, including the group, auxiliary sorts, query and temporary additions at a small-cap request, can be kept within a fixed polynomial in $N$. All comparisons asked of [exits](1_ports.md#2_alternating/1_ports::def::exits) have arity at most seven, cap less than $Q$ and a unary query.
Thus a single sufficiently large absolute $a$ accommodates them. The statement applies to the individual presentations and does not bound the number of separate trials in a completed terminal calculation by a polynomial.

**Proof.**

1. **Bound the changes along a path.**
   A strict continuation lowers the order of a group acting faithfully on $X$. Prefixes restrict that same group, and fresh requests reset the active domain to at most $q^2\le N^2$ and the cap to at most $q/B$. Neither a prefix nor a strict continuation increases the cap by [cap](2_encodings.md#2_alternating/2_encodings::lem::cap). In particular $q\le N$ throughout, as the degree of an alternating section is bounded by the cap.
   Between fresh requests the active domain stays fixed. There are at most $\log((N^2)!)$ strict drops in that interval by [restart](../1_basics/1_model.md#1_basics/1_model::lem::restart). Each prefix with nonempty list strictly decreases its size and there are at most $N^{c_0}+1$ prefixes in such an interval. Thus the number of changes before the presentation is reset is polynomial.

2. **Bound the additions at each change.**
   For every fresh question the underlying sizes are $q^{O(t+1)}$ with absolute exponents by [local](23_local.md#2_alternating/23_local::thm::local). Each selected arity $t$ is recalculated from the current $q$, so this is $N^{O(1)}$ by [sizes](1_ports.md#2_alternating/1_ports::lem::sizes). We may thus fix the initial powers of $N$, including $c_0$ for the list length, large enough for these bounds before choosing $a$. Prefixes always take subsets of the existing list, so the old length bound and operand bound $L$ persist.
   A strict continuation uses precisely that list again. In particular the next chart, even at a different $q$, uses triples and pairs of triples of the **active** $X$. It never takes triples of a longer list of past records. Chart graphs have arity seven, on at most $|X|^6$ input tuples.

   A strict or prefix addition consists of one chart, relative names, prescribed ordered placements, part or correspondence data, a selected table on actual alphabets, or an inspected history on old positions. Each of these has an absolute polynomial bound independent of the existing accumulated presentation.
   The history records use only the old addresses, $m$ test positions, and actual round numbers and values by [round](7_rounds.md#2_alternating/7_rounds::lem::round). A successful prefix return imposes that history exactly. Further material used to compute the child answer is not installed. The positions of variable arity use the unary records with binary links of [address](2_encodings.md#2_alternating/2_encodings::lem::address).
   In particular a tuple is not added as an operand of a tuple in a later chart.

   Fixed tags, relation names and equality classes of literal values can be replaced by matching integers on a comparison, retaining all equality and distinction information. The sets of new points and explicit tuples therefore add by summation over the polynomially many changes, allowing a polynomial number of bits for the indices. One may store only nonblank records or write out fixed-arity tables after this count.
   Compress each group on its acting points by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations), retaining the actions on the reported sorts. The small-cap replies come compressed, with that work charged to the request. The other compressions take a fixed polynomial in $N$ and the accumulated domain and table size. No recursive presentation of a word is needed to describe the returned actions.

3. **Terminal presentations.**
   The following are all uses of the small-cap operation.

   - **A parent already below the cap.** In the first case of [step](#2_alternating/24_recursion::lem::step) use the supplied literal group. Each pending address adds one forced point and one binary link per operand. Increasing the number of operands leaves the arity of each link unchanged.
   - **An oriented comparison.** The temporary group of [oriented](3_axes.md#2_alternating/3_axes::lem::oriented) still covers the required oriented action. There are at most $\log((N^2)!)$ additional charts on the same $X$. Each graph of the partial decoder of [chart](3_axes.md#2_alternating/3_axes::lem::chart) has arity seven. The queried oriented table can be read on forced records.
   - **A dense local comparison.** The dense procedures in [local](23_local.md#2_alternating/23_local::thm::local) have arity at most four, size $q^{O(t+1)}$ per request and cap below $Q$. They keep the actual table and auxiliary points, so the full literal group is available even if its action on the vertices alone has a kernel.

   In every case we supply the whole group of the current relations on its actual points. Each new test is unary after [address](2_encodings.md#2_alternating/2_encodings::lem::address), and no step requires a comparison under a proper subgroup of the group defined by those relations. This is the common operation of [exits](1_ports.md#2_alternating/1_ports::def::exits).

   All length bounds are absolute powers of $N$ at sufficiently large $x$. The constants in the cuts affect only how large $x$ must be for the scale separations. Increasing the fixed $a$ absorbs the entire polynomial length in $2^{aK_g}$. $\blacksquare$

---

<a id="2_alternating/24_recursion::thm::outer"></a>`thm::outer` << [def::start](#2_alternating/24_recursion::def::start), [2_alternating/1_ports::def::exits](1_ports.md#2_alternating/1_ports::def::exits)

**Theorem (Conditional outer reduction).**
With the small-cap operation of [exits](1_ports.md#2_alternating/1_ports::def::exits), a starting question has a complete deterministic answer in $2^{O(K^2/x)}$ bit operations. The operation is used only at scale $k=aK_g$.

**Proof.**

1. **Contracting the strict continuations.**
   Use [step](#2_alternating/24_recursion::lem::step), with [lengths](#2_alternating/24_recursion::lem::lengths) for its domain and length conditions. Contract each consecutive chain of strict continuations into one node, attaching all its prefix and fresh requests as children.
   Since the chain has only polynomial length, the number of these children per contracted node is $N^{O(1)}$, and the cost besides the children is still $2^{O(K^2/x)}$. The children include earlier completed requests used to determine later ones. They are counted in this sum, with no branching on the individual maps inside a returned coset.

2. **Depth.**
   On a path every fresh edge lowers the cap by at least a factor $B$ when the child has positive cap. If the cap becomes zero the child is terminal. There are thus at most $1+\log N/\log B$ fresh edges. In a segment between them, strict continuations leave the address count unchanged and prefixes shorten the list by factors at least $q^{1/2}\ge N^{\delta/2}$.
   From a list of at most $N^{c_0}$ positions there are at most $1+2c_0/\delta$ such edges until an empty question, including the final possible empty list. The contracted depth is therefore

   $$
                  O\big((1+\delta^{-1})(1+K/\log B)\big).
   $$

   This proves finiteness, so induction from the children justifies the directed computations in [step](#2_alternating/24_recursion::lem::step).

3. **Total.**
   The logarithm of the number of contracted nodes is at most

   $$
        O\big(K(1+\delta^{-1})(1+K/\log B)\big)=O(K^2/x).
   $$

   Indeed $\delta\log B\ge x$, $\delta^{-1}=O(x^3)$ and $K\ge2^{C_{\rm out}x^4}$. Multiplying by the cost per node preserves the claimed bound. For a complete comparison include the two directed self-comparisons. Their constant multiplicity does not change the bound. $\blacksquare$
