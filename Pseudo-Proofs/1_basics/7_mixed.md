---
namespace: 1_basics/7_mixed
imports:
  - 1_model.md
  - 2_groups.md
  - 6_primitive.md
---

# One comparison algorithm at mixed width

We reconstruct the algorithm of [HJ](../references.md#references::ref::HJ) for strings and ordered entries. We simplify the alternating comparison by looking directly for a large orbit on which every test is full. We separate a cut in the permutation hierarchy from the test on one alternating factor. The test uses an ordinary comparison on a polynomial domain only at a single fixed arity. We use [GI](../references.md#references::ref::GI) there.

---

<a id="1_basics/7_mixed::def::rectangle"></a>`def::rectangle` << [1_basics/1_model::def::cover](1_model.md#1_basics/1_model::def::cover), [1_basics/1_model::def::transport](1_model.md#1_basics/1_model::def::transport), [1_basics/6_primitive::def::mixed](6_primitive.md#1_basics/6_primitive::def::mixed), [1_basics/6_primitive::def::budget](6_primitive.md#1_basics/6_primitive::def::budget)

**Definition (Slots, rows and the structural action).**
Let the supplied cover be $A_0$, with a structural projection $p_0$ of mixed width $h$. It acts through $p_0$ on $n$ slots and also acts by $b_0$ on $m$ rows. On the original row set suppose

$$
             b_0(\ker p_0)=\prod_{B\in\mathcal B_0}\operatorname{Sym}(B)
$$

for a partition $\mathcal B_0$. An active rectangle is a set $C\times R'$ of slots and rows, each set invariant under the current source group $A\le A_0$. The target has been pulled back by an actual allowed map. Each recursive question retains all actions on the full cover, including off the rectangle.

In a cell $(S,x)$ there is a table on a finite set of indices at $S$, with all rows using that same index set. The permutations of these indices and the actions on tables are through $p_0$ and common to all rows at that slot. These actions are specified also for transport between different slots.
The action on tables of the subgroup fixing a slot and all its indices pointwise has solvable image on all possible table values at that slot. Assume polynomial image and kernel operations on these explicit actions, including the action on table values. Take a fixed $\kappa\ge12$ and let $a_0$ bound $a_\kappa(J_S)$ for the index permutation image $J_S$ of each slot stabilizer. The expanded input includes all indices and table entries.

For example, suppose the structural action permits the interchange of two columns, with rows permuted independently before the comparison. A fixed choice of the structural action prescribes how every row is to be read. One row permutation must match the two resulting columns simultaneously. Matching their multisets separately would accept the arrays

$$
 \begin{pmatrix}0&0\\1&1\end{pmatrix},
 \qquad
 \begin{pmatrix}0&1\\1&0\end{pmatrix},
$$

although no row and column permutations match them.

An ordinary rectangle has just one fixed-color entry per cell. An ordinary string uses a single row. In each case $a_0=0$.

---

<a id="1_basics/7_mixed::lem::rows"></a>`lem::rows` << [def::rectangle](#1_basics/7_mixed::def::rectangle)

**Lemma (The exact row kernel after restrictions).**
Start with a rectangle and the full cover, or with the same hypotheses at entry. Throughout comparisons made by structural restrictions and by imposing complete table transport on invariant subrectangles, one has

$$
 b_0(A\cap\ker p_0)=\prod_{B\in\mathcal B}\operatorname{Sym}(B).
$$

The parts are permuted under $A$, including the inactive parts. The active rows are a union of parts. Here a structural restriction is an inverse image under $p_0$ inside the current group.

**Proof.**

The stated kernel is normal, so the parts, which are its orbits, are permuted. An invariant row set is a union of its orbits. Structural restrictions leave this kernel unchanged. Imposing a full table after a successful twist replaces the current source group by its stabilizer on that subrectangle. Within the old kernel only rows can move there.
Refine each part by the whole row profile on the subrectangle, including a separate mark for absence. A permutation within the refined parts lifts within the old kernel, and any lift already preserves the imposed data. Conversely kernel elements in the new stabilizer preserve those profiles. This proves equality. On merging exact branch cosets the permanent group is again described by the permanent restrictions. $\blacksquare$

---

<a id="1_basics/7_mixed::def::test"></a>`def::test` << [def::rectangle](#1_basics/7_mixed::def::rectangle)

**Definition (One alternating comparison).**
Suppose the current group satisfies the row kernel condition of [rows](#1_basics/7_mixed::lem::rows). At a node with transitive active slots $C$, suppose the structural image gives a surjection $\pi:A\to\operatorname{Alt}(\Gamma)$, $q=|\Gamma|$, and a supplied equivariant map

$$
                        C\longrightarrow\binom{\Gamma}{r},
                      \qquad 1\le r<q/2 .
$$

Require $q$ larger than a fixed threshold, at least $2\kappa+2$ and large enough for the large-section assertion of [large_alt](6_primitive.md#1_basics/6_primitive::lem::large_alt). We give a procedure with calls to comparisons on invariant subrectangles under inherited groups.

On any active rectangle, for a slot or row $z$ write

$$
              u(J,z)=\log(|Jz|+2)+\sigma(J,z).
$$

For a cell $(S,x)$ use the sum

$$
  u(p(A),S)+u(b(A),x)+a_\kappa(J_S(A)),
$$

where $p,b$ are the active slot and row actions and $J_S(A)$ is the actual permutation action of $A_S$ on the indices of $S$. Let $\psi$ be the maximum over active cells. The value never increases on a nonempty invariant subrectangle under restrictions. This follows from [localization](6_primitive.md#1_basics/6_primitive::lem::localization) and lifting chains for $a_\kappa$.

---

<a id="1_basics/7_mixed::lem::certificates"></a>`lem::certificates` << [def::rectangle](#1_basics/7_mixed::def::rectangle), [def::test](#1_basics/7_mixed::def::test)

**Lemma (Transcripts for fixed-size subsets).**
For a source and a target on the rectangle we can produce a common coloring of their ordered $\kappa$-tuples of distinct labels of $\Gamma$, together with source and target stabilizer subgroups $F_X,F_Y$ in $A$ with the following properties.

- Every solution carries the coloring to the coloring and conjugates $F_X$ to $F_Y$.
- If all even reorderings of an ordering of a given $\kappa$-set $T$ all have the same color on one side, the test is full. Its certificate is a subgroup of the corresponding $F$ preserving $T$ and inducing its full alternating group.
- Apart from polynomial work in the expanded input and $q$, this needs at most $q^{O(1)}$ families of calls. In one family the cell sets are disjoint. Every child satisfies the row kernel condition and loses at least an absolute constant in $\psi$.

**Proof.**

**Growing a transcript.** For each $T$ work in the preimage $P_T$ of the label permutations preserving $T$ and even there. Write $\phi$ for the restriction to $T$. On each input make successive records of increments. Each increment stores its set of cells and the full restricted table. At stage $i$ let $A_i$ be the exact stabilizer of the preceding records in $P_T$, starting at $P_T$.

If $\phi(A_i)<\operatorname{Alt}(T)$ stop with a nonfull test. Otherwise put $N_i=\ker(\phi|_{A_i})$. With respect to $A_i$ the checked set is a union of products $\Delta\times\Lambda$ of a slot orbit and a row orbit, since it began empty and later orbit partitions refine the earlier ones. For every unchecked product consider two normal subgroups of $A_i$.

- The first, $E^+(\Delta)$, fixes the slots of $\Delta$ and their indices pointwise and acts as identity on all possible table values there, ignoring row permutations.
- The second fixes $\Lambda$ pointwise.

The product is eligible if at least one of these kernels has trivial image under $\phi$. Their images are normal, hence trivial or full. If no product is eligible, intersect the two kernels over all remaining products, using $A_i$ for the empty intersection. All kernels in this intersection have full image. The intersection does too, since it contains their iterated commutator and the image is perfect. The subgroup preserves all cells, using the earlier records on the checked set. Save it as the certificate of a full test.

If there are eligible products, add their union as the next increment. Try the constantly many cosets over $N_i$. In each, impose the products successively by calls on the current subcoset, pulling back the target by its current witness. All products are invariant under $A_i$, hence under the subgroups used.
Merge the exact answers by [answer](1_model.md#1_basics/1_model::thm::answer), getting the full $A_{i+1}$. The added mask is the whole eligible union and records no order on its products. Thus the construction is equivariant. At most the number of cells many increments occur. For a fixed test and one fixed coset label in $\operatorname{Alt}(T)$ all the calls across its increments have disjoint cells.

**Comparing records.** Use both inputs together. Give all orderings of full tests one reserved color. Two ordered nonfull tests have the same color exactly when there is a member of $A$ carrying their ordered tuples and all their records, including every mask, to each other. This is an equivalence relation by composition and inversion.

To test it start by prescribing the ordered labels. Their transporter is a point prescription through $p_0$. After matching a prefix the source group is precisely $A_i\cap\ker\phi$. Every prefix witness conjugates the two made-even groups and their stabilizers, and hence matches the eligibility conditions and the next masks.
Compare the products of the next increment in succession as before, or check the same halt status. For each ordered comparison this is one more disjoint family. An ordering of a nonfull test cannot be equivalent to all its even reorderings, as that would force surjectivity of its final $\phi$. Let $F_X$ and $F_Y$ be generated by the respective full certificates. Equivariance proves the asserted transport of both groups.

**Decrease.** The restrictions on labels are structural, and imposing products preserves the row condition by [rows](#1_basics/7_mixed::lem::rows). At an eligible product suppose first the pointwise kernel on the slot orbit $\Delta$ or the row orbit $\Lambda$ maps trivially to $\operatorname{Alt}(T)$.
On this orbit the image of $N_i$ is either transitive, giving a visible step of weight $\kappa$, or has at least $\kappa$ equal-size orbits. In the latter case the simple quotient acts faithfully on those orbits and has least degree $\kappa$. The logarithmic term therefore drops by at least a constant at every point. This applies to every subgroup used inside the chosen coset.

Suppose instead the pointwise kernel $D$ on $\Delta$ maps onto $\operatorname{Alt}(T)$ but $E^+(\Delta)$ maps trivially. The subgroup $E'\le D$ fixing all indices there also maps trivially. Indeed $E'/E^+(\Delta)$ embeds in a product of solvable groups by the slot hypothesis, and its image is normal in the full simple quotient.
For each $S\in\Delta$ let $L_S$ be the kernel in $D$ on the indices at $S$. These groups are normal in $D$, conjugate under $A_i$ and have intersection $E'$. None can have full $\phi$-image by the same iterated commutator argument.

If $Q_S$ is the kernel on those indices in $(A_i)_S$, then $[Q_S,D]\le L_S$. Centerlessness gives $\phi(Q_S)=1$. Hence $J_S(A_i)$ over the image of $(N_i)_S$ has a normal step with quotient $\operatorname{Alt}(T)$, losing one unit of $a_\kappa$. This applies at each $S\in\Delta$. Taking the maximum over the cells of the child preserves a uniform drop, since every cell lost this much relative to its own former value. $\blacksquare$

---

<a id="1_basics/7_mixed::lem::giant"></a>`lem::giant` << [def::rectangle](#1_basics/7_mixed::def::rectangle), [def::test](#1_basics/7_mixed::def::test)

**Lemma (Lowering the alternating bound or reducing all slot orbits).**
After the calls of [certificates](#1_basics/7_mixed::lem::certificates), one fixed-arity comparison and polynomial work suffice to reject the cross, or to continue in one of the following ways while recovering its whole coset.

1. Impose a structural restriction whose image on $\Gamma$ has no alternating section of degree greater than $\lfloor3q/4\rfloor$.
2. Use at most two cosets of a structural restriction with every slot orbit of size at most $|C|/2$.

The work in the fixed-arity comparison is $2^{O(\log^2 q)}$ times a polynomial in the expanded input.

**Proof.**

Write $F=F_X$ and $\bar F=\pi(F)$. Under $\operatorname{Alt}(\Gamma)$ compare just the ordered-tuple coloring of [certificates](#1_basics/7_mixed::lem::certificates). Let $\Omega$ be this tuple set, of size at most $q^\kappa$. Use one common enumeration of the colors on both sides. There are at most $2|\Omega|$ colors, so each has a distinct binary code of length $\ell=\lceil\log_2(2|\Omega|)\rceil$.

On $\Omega\times\{1,\dots,\ell\}$ use the action on tuples fixing the bit positions. The bit at $(u,i)$ is bit $i$ of the color of $u$. Transport of these binary strings is equivalent to equality of the prescribed colors under the tuple permutation, since the codes are injective. The action is faithful since $q\ge\kappa$ and every letter occurs in the first position of a tuple. The binary string result of [GI](../references.md#references::ref::GI), Prop. 4.15 with $\nu=2$, gives the entire coset. Indeed $\ell|\Omega|=O(q^\kappa\log q)$ for fixed $\kappa$, so the squared logarithm of this degree is $O(\log^2 q)$.

If the answer is empty return cross failure. Otherwise take the full inverse image under $\pi$ and identify the target with the source by its representative. The remaining source image $D_0$ on $\Gamma$ contains $\bar F$ since $F$ preserves the source rectangle.

1. **Certification of the smaller bound.**
   Look for a $D_0$-orbit $\Delta$ of size greater than $3q/4$ on which every $\kappa$-set has a full test. There is at most one orbit of this size and the reserved color records fullness.

   If $D_0$ has an alternating section of degree $u>3q/4$, it contains the pure alternating group on a $D_0$-orbit of size at least $u$ by [large_alt](6_primitive.md#1_basics/6_primitive::lem::large_alt). On every $\kappa$-set in that orbit an ordering and all its even reorderings have the same color. Every such test is therefore full. So if the search fails, the smaller bound holds on $D_0$. Continue with its whole preimage.

2. **Correcting a large orbit.**
   If the search succeeds, $\bar F$ preserves $\Delta$ since $\bar F\le D_0$. For every $\kappa$-set $T\subseteq\Delta$ the corresponding certificate acts through $\bar F$ and induces $\operatorname{Alt}(T)$ on $T$. Since $|\Delta|>3q/4\ge\kappa$, by [closure](6_primitive.md#1_basics/6_primitive::lem::closure) we have $\operatorname{Alt}(\Delta)\le\bar F|_\Delta$. The lifts may move letters outside $\Delta$.

   Split the allowed maps into the attained parities on $\Delta$. In each choose an actual reference $w$ after the twist, and require its precise restriction there. If $g$ is any solution of that parity, the even restriction

   $$
             (\pi(g)|_\Delta)^{-1}(\pi(w)|_\Delta)
   $$

   lifts in the subgroup $F_+$ of $F$ acting evenly on $\Delta$. For such a lift $f$ we have $fX=X$. Thus $gf$ still sends $X$ to $Y$ and $\pi(gf)$ has the prescribed restriction to $\Delta$. Conversely all solutions of the normalized problem times $F_+$ are solutions of the parity part. The homogeneous group of the normalized answer is the intersection of the source stabilizer with the kernel on $\Delta$. It is normalized by $F_+$, so adjoining generators of $F_+$ gives exactly this product. Keep all inactive actions and merge the parity parts by [answer](1_model.md#1_basics/1_model::thm::answer).

   In the group fixing $\Delta$ pointwise the intersection of the image $r$-subset with $\Delta$ is fixed. For empty intersection its fraction among all subsets is at most $(q-|\Delta|)/q$. Otherwise a prescribed letter must occur, giving a fraction at most $r/q$. All subset fibers have equal size by transitivity. This bounds every new slot orbit by $|C|/2$. $\blacksquare$

---

<a id="1_basics/7_mixed::def::hierarchy"></a>`def::hierarchy` << [def::rectangle](#1_basics/7_mixed::def::rectangle), [1_basics/6_primitive::def::mixed](6_primitive.md#1_basics/6_primitive::def::mixed)

**Definition (Inherited partitions of the slots).**
Store an invariant chain of partitions from one part down to the singleton partition. On a transitive slot domain write $b_i$ for the number of finer parts in one coarser part at interval $i$, and $c_i$ for a cap on the degrees of alternating sections of the action there of the coarser part stabilizer. Drop intervals of ratio one. Initially start on each orbit with the single interval capped by $\min\{L,|C|\}$, using $L$ from [heredity](6_primitive.md#1_basics/6_primitive::lem::heredity).

When taking a transitive suborbit after restriction, intersect the old partitions with it and clamp each cap to its new ratio. The ratio does not increase and the action in each interval is a section of the previous action there. Indeed preserving the part restricted to an orbit forces preservation of the original part meeting it. Intermediate invariant partitions may be inserted, retaining the old cap in every new interval and clamping by degree. Again the new actions are sections and the new ratios multiply to the old ratio.

Use these sums on a transitive domain

$$
 u_0=\sum_i(2\lfloor\log b_i\rfloor-1),\qquad
 v_0=\sum_i\log b_i\log\max\{2,c_i\}.
$$

Both are nonincreasing under the operations above. A refinement into $j$ nontrivial intervals decreases $u_0$ by at least $j-1$ since $\sum_i\lfloor t_i\rfloor\le\lfloor\sum_i t_i\rfloor$. Keep the bounds of the last transitive state until the chain is restricted to a transitive suborbit. No cap needs to be computed by a section search.

---

<a id="1_basics/7_mixed::thm::ordered"></a>`thm::ordered` << [def::rectangle](#1_basics/7_mixed::def::rectangle), [def::hierarchy](#1_basics/7_mixed::def::hierarchy), [1_basics/1_model::def::transport](1_model.md#1_basics/1_model::def::transport)

**Theorem (Ordered entries with a hereditary leaf algorithm).**
Suppose complete comparisons on a single slot are available in time at most $K_0$ for every inherited subgroup and active rectangle satisfying the row kernel condition. Then complete transport on the original rectangle takes deterministic bit time

$$
 (1+K_0)\operatorname{poly}(\text{expanded input length})
       \,2^{O(h(\log(n+m+2)+a_0))}.
$$

Here and below only the indicated structural image needs the width bound.

**Proof.**

**Comparison tree.** Empty rectangles require no constraints. For one slot invoke the supplied comparison. On an intransitive slot set process its orbits in succession on all current rows. Earlier successful comparisons can further split later orbits. Carry the partitions of [hierarchy](#1_basics/7_mixed::def::hierarchy) on these sets through the restrictions, using the transitive group at which an orbit was selected to obtain its ratios. Each question has the coset remaining from the previous questions. A failed cross ends the branch.

On a transitive slot set refine the first interval so its top action is primitive of degree $s$. Use a maximal proper block system on its first finer parts, or these parts themselves. Apply [dichotomy](6_primitive.md#1_basics/6_primitive::lem::dichotomy) with the threshold of [test](#1_basics/7_mixed::def::test).

- In the small-order case try the $s^{O(h)}$ cosets of the kernel on these $s$ parts. Continue in each coset with the inherited rectangle.
- In a chart of $j\ge2$ subset coordinates try all cosets over the socle. Their number is at most $2^jL^{j-1}$. The socle preserves each coordinate. Insert $j$ intervals by fixing the first coordinates in succession, with caps at most the old cap and the label degree. The socle is transitive on the $s$ top parts even if its preimage is intransitive on slots. The inserted intervals already have uniform nontrivial ratios with product $s$ on this slot set. Keep their new bounds and the old bounds below these parts until passing to a transitive suborbit.
- For one subset coordinate pass to the preimage of the alternating group with at most two cosets. If this subgroup is intransitive, all its slot orbits have equal size by normality. Otherwise invoke [giant](#1_basics/7_mixed::lem::giant) immediately. The map through the top parts lands on all the $r$-subsets in that chart. In the smaller-cap continuation decrease the cap of this interval from at least $q$ to at most $\lfloor3q/4\rfloor$. The action on the parts factors through the restricted label group. In the other continuation use the normalized cosets specified there.

All structural restrictions remain inverse images through the original projection. The additional groups used by the local comparisons satisfy [rows](#1_basics/7_mixed::lem::rows) and [certificates](#1_basics/7_mixed::lem::certificates). At a child in an eligible product take the induced hierarchy on its slot orbit in the transcript prefix group before taking any further conditional restrictions. The per-cell estimate of [test](#1_basics/7_mixed::def::test) still applies when row orbits split.

Each question returns either failure or the whole successful coset. This follows by induction from exactness at the leaves, successive restrictions, the coverage of the enumerated cosets and the recovery rule of [giant](#1_basics/7_mixed::lem::giant). Merge the answers in the cover by [answer](1_model.md#1_basics/1_model::thm::answer). The full self-comparisons on both sides need only two additional root computations when the cross fails. Negative branches need no new pair of self-comparisons. The single-input tests used to compute local certificates have already been included.

**A decreasing weight.** For a nonempty active rectangle with $t=|C||R'|$ use

$$
        W=(t+2)^3\,2^{\Psi},\qquad
        \Psi=A_*\big(h(\psi+u_0)+v_0\big)
$$

with $A_*$ a sufficiently large absolute constant, for the fixed $\kappa$. Group an immediate alternating comparison into its normalization step, so that a chart with one coordinate includes both local tests and continuations in its list of children. Inside all recursions compress subgroup generators and keep each witness in the original permutation representation. The algorithm needs no numerical value of this weight.

We verify the following two bounds on direct children.

- In an intransitive split they use disjoint sets of cells, with no exponent increase. For a split into at least two nonempty pieces the sum of their cubic factors is at most $(t+1)^3+27<(t+2)^3$ by combining two pieces at a time. Indeed for two pieces of fixed sum convexity gives the maximum at sizes one and the rest, and replacing two by their union increases the sum of cubic factors. A single proper subset also saves at least one unit. Even if only an initial segment is visited, the weight left for the node is at least one.
- At each other internal node the total weight of the children is at most half that of the node, taking $A_*$ large enough.

For the second assertion, at small-order enumeration each slot orbit shrinks by a factor at least $s$ from a transitive domain. Thus $\psi$ drops by at least $(\log s)/3$, since for $l\ge s$ we have $(l+2)/(l/s+2)\ge s^{1/3}$. This pays for $s^{O(h)}$ copies. At product refinement $u_0$ drops by $j-1$, paying for the index since $\log L=O(h)$.

At a single-coordinate normalization with intransitive outcome the same orbit estimate applies with $s=2$. For a transitive outcome there are $q^{O(1)}$ families of local children by [certificates](#1_basics/7_mixed::lem::certificates). Within each family the sums of the cubic factors are at most the original one. At every child $\psi$ loses at least an absolute constant, paying for these families since $\log q=O(h)$.
The continuation fixing the large orbit has at most two children and loses the constant for a halving. In the other continuation $v_0$ loses at least $\log q\log(4/3)$ as $s=\binom qr\ge q$. Choose $A_*$ large enough to allow the at most two normalization cosets as well. All of these decreases are taken before subsequent restrictions, which cannot increase any term. This proves the second assertion and termination.

**Total work.** At every internal node the local cost apart from recursive children is bounded by

$$
       (n+m+2)^{O(h)}\operatorname{poly}(\text{expanded input length}).
$$

For enumerations this follows from $s\le n$, $j\le\log n$ and $\log L=O(h)$. For the fixed-arity comparison use $\log^2 q=O(h\log(n+2))$. The transcript data have polynomial length. All subgroup maps are on inherited explicit domains, with temporary operations on individual groups or values included in the polynomial. In particular the cost of a leaf oracle can be counted as an additive cost per leaf.

By the child inequalities there are at most a constant times the initial weight many visits, adding over initial orbits if needed. At the root we have

$$
       \psi=O(\log(n+m+2)+a_0),\qquad
       u_0\le2\log(n+2),\qquad v_0\le\log(n+2)\log L
$$

by [budget](6_primitive.md#1_basics/6_primitive::lem::budget). These estimates prove the stated cost. $\blacksquare$

---

<a id="1_basics/7_mixed::thm::strings"></a>`thm::strings` << [1_basics/6_primitive::def::mixed](6_primitive.md#1_basics/6_primitive::def::mixed), [1_basics/1_model::def::transport](1_model.md#1_basics/1_model::def::transport)

**Theorem (Fixed-color strings).**
Transport on $n$ positions with active image of mixed width $h$ costs

$$
                        (n+2)^{O(h)}\operatorname{poly}(\text{input length})
$$

and returns a complete answer in the supplied cover.

**Proof.**

Use the active image as structural projection in [ordered](#1_basics/7_mixed::thm::ordered), with one fixed row and one fixed-color value per slot. The row kernel is trivial and the leaf checks a single color. Take full preimages, retaining the inactive kernel. $\blacksquare$

---

<a id="1_basics/7_mixed::thm::rectangle"></a>`thm::rectangle` << [def::rectangle](#1_basics/7_mixed::def::rectangle), [1_basics/1_model::def::transport](1_model.md#1_basics/1_model::def::transport)

**Theorem (Coupled actions on a rectangle).**
Complete transport of an ordinary fixed-color rectangle under the given coupled slot and row actions costs

$$
                     (n+m+2)^{O(h)}\operatorname{poly}(\text{input length}).
$$

**Proof.**

For the one-slot problem of [ordered](#1_basics/7_mixed::thm::ordered), use [rows](#1_basics/7_mixed::lem::rows). Take a row type to be the single value, with a separate inactive type. Color each current part by the histogram of its types. The part action factors through the structural projection since its kernel acts within parts. Compare the histograms by [strings](#1_basics/7_mixed::thm::strings), which is available with its own direct leaf.

Every successful representative can now be corrected on the rows within their parts to send each source row type to the corresponding target type. Do the same for every homogeneous generator. Such corrections lift in the kernel of the structural projection by [operations](2_groups.md#1_basics/2_groups::thm::operations).
Include the entire kernel preserving the types, by lifting the transpositions within refined parts and adjoining the pointwise kernel on all rows inside $A\cap\ker p_0$. The corrected maps give all actions on the structural image, and all differences with the same image are restored, giving the exact coset. The cost of this single-slot routine has the asserted form. Apply [ordered](#1_basics/7_mixed::thm::ordered) with $a_0=0$. $\blacksquare$

---

<a id="1_basics/7_mixed::cor::boundary"></a>`cor::boundary` << [def::hierarchy](#1_basics/7_mixed::def::hierarchy), [1_basics/1_model::def::transport](1_model.md#1_basics/1_model::def::transport)

**Corollary (Mixed width above individual blocks).**
Let a supplied group preserve a partition of its $n$ positions into blocks. Suppose only its image on the blocks has mixed width $h$. If complete string transport inside any one block in every subgroup of its supplied stabilizer costs $F(n)\operatorname{poly}(\text{input length})$, full string transport costs

$$
              (1+F(n))(n+2)^{O(h)}\operatorname{poly}(\text{input length}).
$$

**Proof.**

Use the string algorithm with the physical letters as slots. End the partition hierarchy at the given blocks, intersected with the current orbit. All primitive choices above that boundary use sections of the group on blocks, so the initial cap, degree and chart arguments in [ordered](#1_basics/7_mixed::thm::ordered) still apply. There is no row or internal index action. The tests of [certificates](#1_basics/7_mixed::lem::certificates) now refer to actual letters. Their decreases use [budget](6_primitive.md#1_basics/6_primitive::lem::budget) without any width hypothesis on the point action. Each alternating map in [giant](#1_basics/7_mixed::lem::giant) is constant on the bottom parts and its subset fibers still have equal size.

At a transitive orbit contained in one block the current group stabilizes that block. Pull back the target using the witness and pad unused positions in this block with a common new color, then apply the hereditary terminal and take its full preimage. All other branches use the same estimates with the product of the ratios at most $n$. This proves the bound without an independence hypothesis on different blocks. $\blacksquare$
