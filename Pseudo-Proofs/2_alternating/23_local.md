---
namespace: 2_alternating/23_local
imports:
  - 10_decoding.md
  - 11_anchor.md
  - 1_ports.md
  - 22_dense.md
  - 2_encodings.md
  - 4_palette.md
  - 8_neighborhoods.md
  - 9_scalar.md
---

# The selected-axis comparison

This assembles the local alternatives of [HJ](../references.md#references::ref::HJ). The input is a collection of selected tables on alphabets of size $q$. We first decide which structure to keep **before** any point prescriptions. A partition found at this stage can itself be kept as a necessary condition. Otherwise, after trying the possible images of pointed letters we return the full table comparison and discard the temporary choices.

The following list separates the two kinds of smaller comparison.

- A **fresh request**<sup>[local](4_palette.md#2_alternating/4_palette::def::local)</sup> is another outer question, with cap at most $q/B$. It can arise from a partition after pointing or from one of the two graph cases.
- A **small-cap request**<sup>[exits](1_ports.md#2_alternating/1_ports::def::exits)</sup> is the specified external operation with cap below $Q$. It suffices for all the comparisons inside the dense procedure. The sparse procedure recovers the map directly.

The local cosets always use unrestricted alphabet bijections. A joint sign constraint can be imposed once these cosets are known.

---

<a id="2_alternating/23_local::thm::local"></a>`thm::local` << [2_alternating/1_ports::def::exits](1_ports.md#2_alternating/1_ports::def::exits), [2_alternating/4_palette::def::local](4_palette.md#2_alternating/4_palette::def::local)

**Theorem (Local structures and all their maps).**
Consider an absolute polynomial in $N$ many size-$q$ alphabets, each with its selected table, including all source and target axes. Supply colors by their common ranks in this family. Assume the operation of [exits](1_ports.md#2_alternating/1_ports::def::exits). One can assign to each alphabet an explicit structure with fixed tags and provide the full isomorphism cosets and groups between all these structures under unrestricted alphabet bijections, with the following guarantees.

1. Every isomorphism of the original selected tables carries the assigned structures. A nonconstant table receives a structure excluding some even permutation. The types of constant and nonconstant tables are kept separate.
2. Each assigned structure is a tagged constant, a tagged partition with named or unnamed classes, or a tagged copy of the entire selected table. All have presentations by their actual data and forced records.
3. Beyond $2^{O(K^2/x)}$ work, including the small-cap requests, this requires only $N^{O(1)}$ fresh requests, each with at most $q^2$ active points and cap at most $q/B$. The exponents in the polynomial size and count bounds are absolute.

**Proof.**

1. **Choose the structures.**
   Keep the value of each constant table as a tag and leave its alphabet otherwise unrestricted. Compute the common palette of [pointed](4_palette.md#2_alternating/4_palette::lem::pointed) and use [stable](4_palette.md#2_alternating/4_palette::prop::stable) on each nonconstant table. Include the empty-tuple color and the kind of choice in its tag.
   Use the indicated unary partition or component equivalence when available, and otherwise the whole original selected table. This selection is made before any trial of a pin image. It is transported by every true isomorphism. The partition cases exclude some even map by [stable](4_palette.md#2_alternating/4_palette::prop::stable).
   A nonconstant table itself excludes some even map because $q\ge t+2$ by [sizes](1_ports.md#2_alternating/1_ports::lem::sizes), so $\operatorname{Alt}(q)$ is transitive on ordered injective $t$-tuples.

2. **Compare all pairs.**
   The assigned data have the claimed presentations by [address](2_encodings.md#2_alternating/2_encodings::lem::address). Compare equal tags only. For a constant use all bijections. Use the full partition cosets for the partition cases. For the whole-table case compute directed comparisons on every needed pair, including both self-comparisons. The following procedure gives the exact unpinned result.

   Use [stable](4_palette.md#2_alternating/4_palette::prop::stable), retaining each source prefix and its tried target image in its own trial. For this fixed prefix there are three alternatives.

   - **Classes.** If both the size and number of the pointed classes are at most $q/B$, use a fresh request on the class structure with the full table as its query.
   - **Exact weights.** When there are more than $q/B$ classes, the resulting symmetric weight on triples is the exact-weight input of [dense](22_dense.md#2_alternating/22_dense::prop::dense).
   - **Scalar comparison.** Use the small neighbor case of [anchor](8_neighborhoods.md#2_alternating/8_neighborhoods::prop::anchor) when possible. Otherwise form the columns and apply [quartets](9_scalar.md#2_alternating/9_scalar::lem::quartets). For sparse quartets use [decode](10_decoding.md#2_alternating/10_decoding::prop::decode). For dense quartets use [prune](11_anchor.md#2_alternating/11_anchor::lem::prune). Each of its two masks can lead to the other graph case of [anchor](8_neighborhoods.md#2_alternating/8_neighborhoods::prop::anchor). When neither does, the pruned relation gives the anchored input of [dense](22_dense.md#2_alternating/22_dense::prop::dense).

   The decisions using degrees and heavy quartets are invariant under every table isomorphism carrying the previous pins. The masks used for graph exits are chosen as common color rules at all centers. With a true map the corresponding data are transported by [pointed](4_palette.md#2_alternating/4_palette::lem::pointed). One may reject any trial in which the corresponding conditions or named choices fail on the target.
   Every exact case tests the entire original table before releasing the points. Each true map gives one of the tried image lists. Thus [union](2_encodings.md#2_alternating/2_encodings::lem::union) gives the full table group and coset in this case.

3. **Time and boundary of recursion.**
   All fresh requests occur in the partition-with-pins or neighbor cases. The latter includes the medium degree tests in [prune](11_anchor.md#2_alternating/11_anchor::lem::prune), which are evaluated before any smoothing or growth. The possible initial prefix trials number at most $q^t$ per comparison, and the neighbor procedures make only polynomially many fresh requests per trial.
   In the graph cases use [propagation](8_neighborhoods.md#2_alternating/8_neighborhoods::lem::propagation) and [component](8_neighborhoods.md#2_alternating/8_neighborhoods::lem::component) with the full final color on the actual vertices. These procedures use at most $q^2$ active points including any temporary occurrences. The class case uses at most $q$. No search over the longer sparse or dense lists makes any fresh request.

   By [sizes](1_ports.md#2_alternating/1_ports::lem::sizes), $q^{O(t+1)}$ is an absolute polynomial in $N$. This bounds the number of fresh requests and includes the palette and explicit structure costs per comparison. The remaining two procedures have time $2^{O(K^2/x)}$ since $k_q\le K_g$. Multiplication by the polynomial number of alphabets, pairs and initial pin trials preserves this bound. $\blacksquare$
