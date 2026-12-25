---
namespace: 3_interfaces/2_records
imports:
  - 1_model.md
---

# Literal tests on retained operands

The chart and packet constructions of [HJ](../references.md#references::ref::HJ) keep tests on specified operands, even when the set of possible maps on them is large. Two ways of doing this will be useful. One forces membership in a small chart group by colors of short tuples. The other keeps a joint reading of a bounded set of operands, with whole permutations when required.

---

<a id="3_interfaces/2_records::lem::bases"></a>`lem::bases` << [3_interfaces/1_model::def::cut](1_model.md#3_interfaces/1_model::def::cut)

**Lemma (Short bases on decoded charts).**
Let $S$ be a nonabelian simple classical group, with form parameter $q$ (matrix field of order $q^2$ in the unitary case). Exclude the alternating simple groups, the two-dimensional linear groups and $\operatorname{PSp}_4(3)$. Let

$$
    S\le F\le\operatorname{Aut}(S),\qquad W\le F,\qquad |W|\le q^{12}.
$$

A base for $W$ is an ordered tuple with trivial pointwise stabilizer in $W$. On a supplied $F$-invariant list of subgroups of $S$ containing the inner orbit of a proper nonidentity subgroup, $W$ has a base of length at most $21$ in this orbit. Membership of a permutation of the entire list in the induced $W$-action is equivalent to preserving each $W$-orbit color on ordered tuples of length $22$. The base and the orbit colors are computable in polynomial time in the size of the supplied list and the permutation data.

**Proof.**

Let $\Delta$ be that inner orbit. If $w\in W$ does not preserve it setwise, it has no fixed point on $\Delta$, since $w$ carries inner orbits to inner orbits. If it does preserve it, then $D=\langle S,w\rangle$ acts transitively there. The $S$-action is nontrivial since a proper nonidentity subgroup of $S$ is not normal, and is faithful by simplicity. The kernel for $D$ therefore centralizes $S$ and is trivial, since an automorphism of $S$ centralizing all inner automorphisms fixes every element.

Let $P$ be a point stabilizer in $D$ and $R$ a maximal proper subgroup containing $P$. As $SP=D$, $R$ does not contain $S$. The action on $D/R$ is again faithful by the same argument, and is primitive. Its maximal stabilizer $R$ is self-normalizing since it is not normal. Thus $D/R$ is the action on the conjugates of $R$. The projection $D/P\to D/R$ has equal fibers. Every fixed point upstairs maps to a fixed point downstairs, so

$$
 \frac{|\operatorname{Fix}_{D/P}(w)|}{[D:P]}
 \ \le\ \frac{[R:P]\,|\operatorname{Fix}_{D/R}(w)|}{[D:P]}
 \ =\ \frac{|\operatorname{Fix}_{D/R}(w)|}{[D:R]} .
$$

The fixed-point ratio estimate of Liebeck and Saxl as recorded by [Guralnick_Kantor_2000](../references.md#references::ref::Guralnick_Kantor_2000) applies to this almost simple group with socle $S$. Thus for $w\ne1$ the fraction fixed on $\Delta$ is at most $4/(3q)$. For $21$ independent uniform choices with repetition, the probability that any nonidentity $w$ fixes them all is at most

$$
         (|W|-1)\bigg(\frac{4}{3q}\bigg)^{21}
          \le q^{12}\bigg(\frac{4}{3q}\bigg)^{21}
          \le\frac{2^{33}}{3^{21}}<1.
$$

A base therefore exists and can be found by deterministic tuple enumeration and stabilizer tests. When $W=1$ any single point suffices.

Let $B$ be a base padded by repetitions if needed. A color-preserving permutation agrees with some member of $W$ on $(B,y)$ for every $y$, and the member agreeing on $B$ is unique. Thus it agrees with one member on the whole list. The converse is immediate. Compute all colors by orbit traversal on the fixed tuple power. $\blacksquare$

---

<a id="3_interfaces/2_records::def::packet"></a>`def::packet` << [3_interfaces/1_model::def::entry](1_model.md#3_interfaces/1_model::def::entry), [3_interfaces/1_model::def::roles](1_model.md#3_interfaces/1_model::def::roles), [3_interfaces/1_model::def::reading](1_model.md#3_interfaces/1_model::def::reading)

**Definition (Clauses and genuine observations).**
A clause is one specified condition on a bounded list of addressed operands and their indicated readings. Instances are transported, including their occurrence and copy labels. An operand can carry a whole permutation between designated alphabets. A **packet** for a clause is the ordered list of its operands with the actual incidences and the kind of reading (the *mode*) at each one.

Its bare destination is determined by the destinations of the operands. Its alphabet is the disjoint union of the indicated old alphabets, tagged by ordinal and mode. An occurrence of an already addressed relation can retain all its ordered links by separate incidences to its operands.

When an address is transported, a packet asks for the indicated joint images at that address. An alternative reading of the same output uses its own actual packet, with equality on the specified overlap. The carrier of a whole permutation is its original tagged alphabet. For instance a packet reading maps on $X$ and $Y$ carries the two maps on

$$
       (\{1\}\times X)\ \sqcup\ (\{2\}\times Y).
$$

Testing equality after an identification of $X$ with $Y$ uses these two tagged sets, even if the two operands happen to use the same alphabet. A requirement of identity on one operand concerns just its part of the packet.

---

<a id="3_interfaces/2_records::lem::recognition"></a>`lem::recognition` << [def::packet](#3_interfaces/2_records::def::packet), [3_interfaces/1_model::def::joint](1_model.md#3_interfaces/1_model::def::joint)

**Lemma (Exact packet recognition).**
On either homogeneous side, replacing each clause by its packet test and the individual incidences with the old operands gives exactly the original action on those operands, with a unique compatible extension. The construction commutes with transport, including the transport of simultaneous projections. An optional test for equality of two readings needs just their ordered union with the overlap specified.

**Proof.**

Adjoin one record for each occurrence of the clause in its transported family. For an old solution the ordered operand images determine the record image. They also give the map on the tagged disjoint union. Require each incidence to agree on both its endpoint and its entire specified map. The packet test on this map is exactly the old predicate, so every old solution extends.

Conversely, the incidences force the record image and its map from the proposed old images. The packet test therefore enforces the original clause. Occurrences with identical operand values but different addresses or modes retain their distinguishing labels. This proves uniqueness. The same proof with two lists uses a single candidate for the ordered union and hence preserves joint projections. A simultaneous projection cannot in general be replaced by a product of its separate images. $\blacksquare$

---

<a id="3_interfaces/2_records::lem::input_addresses"></a>`lem::input_addresses` << [def::packet](#3_interfaces/2_records::def::packet), [3_interfaces/1_model::def::entry](1_model.md#3_interfaces/1_model::def::entry)

**Lemma (Cost of original scopes).**
In the padded input, a packet for an original defining clause, its ordered incidences or an original comparison of two readings has a bounded list of retained address descriptors. Its bare orbit has log size $O_a(k)$, also before any pending output comparison is imposed. This statement includes an entry of a variable-arity selected table supplied with its separate ordered links.

**Proof.**

An ordinary predicate has bounded arity by the input condition. This condition is preserved by a fixed number of bounded-length chart decoders. For instance a tuple-color test from [bases](#3_interfaces/2_records::lem::bases) on letters given by six-coordinate decoders uses at most $6\cdot22$ old coordinates in that one test. Tests at different stages are separate predicates. One does not recursively substitute every earlier defining clause into a later predicate.

For a selected entry, the entry itself is already a retained position. Its $j$-th link uses this one entry and the indicated $j$-th endpoint. Every link uses the same entry in a proposed map. A separate slot or output position is counted as another operand, even if eventually identified with an earlier one.

This counts all the raw records before any deletion of inactive outputs. The number of descriptors in one scope or in two such scopes is bounded absolutely. Each has at most $2^{O_a(k)}$ possible destinations, so successive stabilizers give the claimed log bound. $\blacksquare$
