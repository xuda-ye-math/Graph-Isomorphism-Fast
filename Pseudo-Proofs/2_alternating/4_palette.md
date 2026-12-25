---
namespace: 2_alternating/4_palette
imports:
  - 1_ports.md
  - 2_encodings.md
---

# One palette for all choices of pointed letters

Suppose an alphabet now carries a nonconstant coloring of its ordered injective tuples. To obtain progress, a partition of the alphabet preserved by every color-preserving bijection may already suffice. If the first useful partition appears only after fixing points, it may depend on those points. In this case we try the possible images of the fixed points and recover the comparison of the entire table.

We derive the local alternatives of [HJ](../references.md#references::ref::HJ) by simultaneous refinement. All choices of pointed letters use one common palette. This permits counting at one center and using the same counts at another without assuming that an isomorphism between the pointed objects exists.

---

<a id="2_alternating/4_palette::def::local"></a>`def::local` << [2_alternating/1_ports::def::scale](1_ports.md#2_alternating/1_ports::def::scale), [2_alternating/1_ports::def::instance](1_ports.md#2_alternating/1_ports::def::instance)

**Definition (Selected table and fresh requests).**
We have a collection of alphabets of size $q$, with a fixed coloring of the injective ordered $t$-tuples on each alphabet, where $t=\kappa m$ is from the outer scale. Only a nonconstant such table needs a local restriction. A local comparison ignores all restrictions on the sign of the alphabet bijection.

A **fresh request** for this comparison is an outer question with a new active set of at most $q^2$ points and cap at most $q/B$. Its presentation, groups and query together have size $q^{O(t+1)}$ with an absolute exponent, using integer color names shared within the comparison. It has no inherited presentation or history from the enclosing question beyond these data.
Its return is the exact directed comparison on that new problem and includes the full source group on success. It must finish before another request can use its result.

The adjective “fresh” distinguishes this change of domain from restricting the list of addresses on an existing domain. In an exact local comparison, prescribing an ordered list of distinct source points means trying all their possible images, respecting the order, and keeping the prescription until the whole colored table has passed. Such points are called pins. Further prescriptions must be consistent with earlier ones.
We may use a fixed point for each prescribed pair, or keep only unpinned vertices and use fixed labels for pin occurrences in an address.

---

<a id="2_alternating/4_palette::def::stable"></a>`def::stable` << [def::local](#2_alternating/4_palette::def::local)

**Definition (Stable palette).**
Use all ordered tuples of lengths $0$ through $t+3$ on each alphabet, allowing repetitions. Start with the length and the equality pattern, and the given value for an injective $t$-tuple. Refine simultaneously by retaining the old color and adding the following two records.

- For every choice of an ordered list of coordinates, possibly with repetitions, of length at most $t+3$, record its tuple color.
- For length less than $t+3$, record the counts of the colors obtained by adjoining one more letter.

Use the same ordered color names on the whole collection, sorting distinct signatures at each round. Stop when two tuples have the same new color exactly when they had the same old color, across the entire collection. Use the final names and their order for all subsequent choices. The pins in a tuple are its indicated prefix. A pair color at that prefix means the color with the two entries appended, on the remaining letters.

---

<a id="2_alternating/4_palette::lem::pointed"></a>`lem::pointed` << [def::stable](#2_alternating/4_palette::def::stable)

**Lemma (Counts and matrices at a fixed prefix).**
After replacing input colors by their common ranks, the palette can be computed with $q^{O(t+1)}$ work times an absolute polynomial in the number of alphabets. Every isomorphism of the given colored tables carries the palette. Equal colors give equal counts of continuations of every specified longer color within the length bound. Restrictions on equality, other ordered reads within that bound and exclusion of pins may be included in these counts.

At a prefix of at most $t$ distinct pins, the real span of the indicator matrices of the pair colors on the remaining letters contains the identity and the all-ones matrix and is closed under transposition and matrix multiplication. We call it the pair algebra. Equal-colored prefixes have identical lists of nonempty colors and multiplication constants.
If the diagonal is a single color, every matrix in this algebra has constant row and column sums, equal to each other.

**Proof.**

1. **Refinement.**
   First sort the original colors jointly, charging a polynomial in the input length. The number of tuples on one alphabet is at most $(t+4)q^{t+3}$. Each signature needs at most $(t+4)^{t+4}$ coordinate lists and $q$ extensions. These bounds are $q^{O(t+1)}$ by [sizes](1_ports.md#2_alternating/1_ports::lem::sizes). Every nonterminal round increases the number of colors. Thus direct sorting and repeated scans suffice. A table isomorphism preserves every signature by induction, so it preserves the final names.

   At stability write $n(c,d)$ for the number of one-letter extensions of a tuple of color $c$ with resulting color $d$. This depends only on $c,d$. For example the number of two-letter extensions ending at color $e$ is $\sum_d n(c,d)n(d,e)$. Iteration gives the longer extension counts. The final color of the longer tuple determines all specified coordinate reads and equality tests, so one may sum just the allowed colors.

2. **Pair algebra.**
   Equality gives the diagonal as a union of colors, and the full sum is the all-ones matrix. Transposition reads a permutation of coordinates. The $(i,j)$ entry in the product of two color matrices counts the remaining $w$ for which $(i,w)$ and $(w,j)$ have the two given colors. This is a sum of extension counts from $(i,j)$ with the prefix held.
   Hence it depends only on that pair color and is the same for equally colored prefixes. The list of colors is obtained by two extensions from the prefix itself. With a single diagonal color the diagonal of $A\mathbf 1\mathbf 1^{\mathsf T}$ is constant for each matrix $A$ in the algebra. This gives the row sums. Transposition gives the column sums, and the total sum shows they agree. $\blacksquare$

---

<a id="2_alternating/4_palette::def::primitive"></a>`def::primitive` << [def::stable](#2_alternating/4_palette::def::stable)

**Definition (Primitive pair coloring).**
At a prefix of at most $t$ distinct pins with a single diagonal color, call a pair coloring primitive if for every nonempty off-diagonal color the graph of that color together with its transpose is connected. This includes a single color on all distinct pairs. Valency of a color means its row sum. An endpoint cell at a fixed letter $z$ is the set of remaining letters $y\ne z$ of a given color on $(z,y)$.

---

<a id="2_alternating/4_palette::lem::components"></a>`lem::components` << [def::primitive](#2_alternating/4_palette::def::primitive)

**Lemma (Components in the palette).**
At a prefix of at most $t$ distinct pins, for a nonempty off-diagonal color in a pair coloring with one diagonal color, the components of its symmetrization are given by a union of pair colors. They have constant size. The union of color names and the component size are identical for equal-colored prefixes. In a primitive pair coloring every nonempty union of off-diagonal colors gives a strongly connected directed graph.

**Proof.**

On $v$ remaining points use the adjacency matrix $A$ of the symmetrization. The support of $I+A+\dots+A^{v-1}$ is the component equivalence. By [pointed](#2_alternating/4_palette::lem::pointed) its set of color names depends only on the prefix color. The row sum of its indicator matrix is constant and gives the component size. For the last assertion the directed union has the same in-degree and out-degree at each point.
In the acyclic graph of its strongly connected components a source can have no outgoing edges by summing these equalities over that component. Iterating shows there are no edges between components. The symmetrization is connected, proving the claim. $\blacksquare$

---

<a id="2_alternating/4_palette::def::regimes"></a>`def::regimes` << [def::primitive](#2_alternating/4_palette::def::primitive), [def::local](#2_alternating/4_palette::def::local)

**Definition (Two cases for a scalar comparison).**
On a set $V$ of $v=q-O(t)$ remaining letters, the fixed prefix has length at most $t-2$. We use the following possibilities.

- The pair coloring is primitive, with at least two off-diagonal colors.
- The pair coloring has a single off-diagonal color. Its diagonal color is then also constant by repeating the first coordinate. At each $z\in V$ there is a prescribed equivalence $E_z$ on $V\setminus\{z\}$ given by a common union of pair colors at the extended prefix. It has $b_0\ge2$ classes of size $u>q/B$, with $b_0 u=v-1$. For every distinct $y,y'$ there are exactly $u-1$ centers $z$ away from them with $yE_z y'$.

In both cases the matrices used are those on $V$ with the current prefix. We have all the colors through five further entries beyond it. In the second case, the unpointed pair algebra on $V$ and the equivalences at the separate centers $z$ serve different purposes. The former controls averages over $V$, while the latter distinguish subsets within the alphabet.

---

<a id="2_alternating/4_palette::prop::stable"></a>`prop::stable` << [def::local](#2_alternating/4_palette::def::local), [def::regimes](#2_alternating/4_palette::def::regimes)

**Proposition (From the selected table to a partition or an exact comparison).**
For each nonconstant selected table the common palette gives one of the following.

- A necessary, unpinned unary color partition with at least two colors, or a necessary equivalence into at least two classes of size at least two.
- The problem of comparing the full table. After at most $t-2$ pins, the available data give either a fresh request for that table, a scalar comparison as above, or a symmetric nonnegative rational weight $w$ on triples of the remaining $v=q-O(t)$ letters, with

  $$
         \sum_z w(i,j,z)=1,\qquad w(i,i,i)=1 .
  $$

  The weight vanishes for repetitions other than all equal and has at most $3B$ positive completions per pair.

The first alternative has a local automorphism group excluding some even permutation. The choice between the alternatives, and all rules except the prescribed point choices, are invariant under true table isomorphism. Comparing two operands in the second alternative requires at most $q^{O(t+1)}$ pin trials before the indicated subproblems.

**Proof.**

1. **The first split.**
   Write $s<t$ for the greatest length with constant color on injective tuples. The empty tuple is unique on each side, and the selected $t$-table is nonconstant. Constancy propagates to shorter tuples by ordered reads and extension to an injective tuple. If $s=0$, take the unary colors. If $s=1$, the pair coloring has one diagonal color and at least two off-diagonal colors.
   If some nonempty off-diagonal color on this alphabet has disconnected symmetrization, take the first such color in the common order and use its component equivalence. Every class has size at least two by positive valency. In either partition case the transitivity of the alternating group on letters and on distinct ordered pairs proves the strict exclusion.
   The full partition groups and maps are immediate from matching color names or component sizes, with all within-class permutations and all permitted class swaps.

   If $s=1$ and no such split is possible, this is the first scalar case with no pin. In making comparisons one may first require equal empty-tuple colors of the two operands. These colors give the same counts at each length by [pointed](#2_alternating/4_palette::lem::pointed), and thus the same $s$ and relevant palette names.

2. **Pointing when $s\ge2$.**
   Prescribe an ordered prefix of length $s-2$ and let $V$ be the remaining set. Its distinct ordered pairs have one color. At every further point $z$ the pair coloring on $V\setminus\{z\}$ has a single diagonal color, because all injective $s$-tuples have the same color and the last letter can be repeated. There are at least two off-diagonal colors.
   Indeed every injective $(s-1)$-prefix has the same extension counts, and at least two injective $(s+1)$-colors occur.

   If these pointed pair colorings are primitive, prescribe $z$ as well and use the first scalar case on the new remainder. Otherwise take the first nonempty off-diagonal color whose symmetrization is disconnected. By [components](#2_alternating/4_palette::lem::components) the component rule gives for each $z$ an actual equivalence $E_z$ on $V\setminus\{z\}$ with $b_0\ge2$ classes of size $u\ge2$, $b_0u=v-1$, in the same colors and sizes at every $z$.
   For distinct $y,y'$ the number $\lambda_0$ of centers $z$ with $yE_z y'$ is independent of that ordered pair. This is an extension count of their single unpointed color. With $y$ fixed, counting first $y'$ and then $z$, or in reverse order, gives

   $$
          (v-1)\lambda_0
             =\sum_{z\ne y}|\{y'\notin\{y,z\}:yE_z y'\}|
             =(v-1)(u-1).
   $$

   Thus $\lambda_0=u-1$.

3. **The sizes of the classes.**
   When $u,b_0\le q/B$, prescribe one center $z$ and use the full class wreath group on $V\setminus\{z\}$ with the pins fixed. This is the literal group preserving its equivalence. Pair the classes arbitrarily across copies, then use all internal permutations and class swaps. The cap is at most $q/B$ by [cap](2_encodings.md#2_alternating/2_encodings::lem::cap). Compare the original selected table by a fresh request.

   At most one of $u,b_0$ exceeds $q/B$, since $q>B^2$ and $ub_0<q$. If $u>q/B$ keep $V$ at the current prefix, without prescribing the additional center $z$. Its equivalences give the second scalar case.

   The remaining possibility $b_0>q/B$ forces $u<B$. The many classes exclude using arbitrary class permutations in a fresh request at this stage. Instead use their small size to bound the number of completions of any pair. For distinct $i,j,z$ put

   $$
         w(i,j,z)=
          \frac{\mathbf 1_{jE_i z}+\mathbf 1_{iE_j z}
                         +\mathbf 1_{iE_z j}}{3(u-1)} .
   $$

   Set equal triples to one and all other repetitions to zero. The expression is symmetric. For distinct fixed $i,j$ each numerator term occurs for exactly $u-1$ values of $z$, by the class sizes and the center count. This gives the stated sums and support bound.

4. **Choices.**
   The same palette rules work across the collection by [pointed](#2_alternating/4_palette::lem::pointed). Every pin list is chosen on the source and all possible target images are tried. Its length is at most $s-1\le t-2$ when pins are used. A genuine map occurs in a trial, with exactly the same induced data. The number of trials is bounded by $q^t$.
   Only the partition alternative supplies a restriction without a whole table comparison. $\blacksquare$
