---
namespace: 5_core/3_auxiliary
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - 2_retained.md
---

# Auxiliary alphabets and occupied compact labels

The distinction between a retained faithful action and a potentially much larger auxiliary domain is essential in [HJ](../references.md#references::ref::HJ). A list can be sparse in a huge space of labels. We will fully enumerate only short orbits, compare the multiplicities as an ordinary string there, and return the result on the retained group. The uniform compact theorem allows both degree coefficients in a single polynomial threshold.

---

<a id="5_core/3_auxiliary::thm::auxiliary"></a>`thm::auxiliary` << [5_core/2_retained::def::budget](2_retained.md#5_core/2_retained::def::budget)

**Theorem (Auxiliary comparison).**
For a supplied faithful $G\in\mathfrak C(k;A,C)$ acting on an auxiliary alphabet with at most $2^{Bk}$ letters, ordinary string comparison with all original preimages costs

$$
              2^{k^2/s}(I+2)^{O(1)}
           \qquad\text{at}\qquad k\ge (2+A+B+C+s)^d
$$

for an absolute $d$. Only the returned coset on the original group is required to persist. The same holds for an explicitly supplied action through an image of log order at most $Ck^2$, using the induced action itself as a faithful action of its image and taking $A=B$.

**Proof.**
The first assertion is [ordinary](2_retained.md#5_core/2_retained::thm::ordinary) with the supplied action on the alphabet. For the second, the permutation image on the alphabet is faithful on exactly that alphabet and has the specified order bound by passage to the image. Take its full preimage by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). Neither application changes any external faithful action on which later structural bounds are measured. $\blacksquare$

---

<a id="5_core/3_auxiliary::def::marks"></a>`def::marks` << [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Definition (Weighted coset labels).**
In a generated group $C_0$ with left actions a type $i$ specifies $U_i\le C_0$. Its labels are $xU_i$ in the left coset space, with left multiplication by $C_0$. A list records the positive integral multiplicity of each listed typed label and zero elsewhere. Maps are allowed in a specified subcoset of $C_0$.

With a right-action convention one obtains right cosets by inversion. A map table may likewise be encoded by taking a base object in each connected class and a reference map $t_y$ to each occurrence, with label $t_y U$ for the base automorphism group $U$. This records its physical position whenever $U$ fixes the base position and $t_y$ transports that position.

---

<a id="5_core/3_auxiliary::lem::occupied"></a>`lem::occupied` << [def::marks](#5_core/3_auxiliary::def::marks), [5_core/2_retained::def::budget](2_retained.md#5_core/2_retained::def::budget)

**Lemma (Occupied compact cosets).**
Let $C_0\in\mathfrak C(k;A,C)$ and let the two lists together have at most $2^{Bk}$ occupied labels. Then their complete comparison in any allowed subcoset has the time and polynomial threshold of [auxiliary](#5_core/3_auxiliary::thm::auxiliary), with an absolute increase of the exponent $d$. This applies also to complete positioned map tables with the stated reference property.

**Proof.**
One label equation $g x U_i=y U_i$ asks for membership in $y U_i x^{-1}$. Intersect this coset with the allowed one by [diagonal](2_retained.md#5_core/2_retained::cor::diagonal) on the faithful action. Equality and images of labels use multiplication and membership. Apply [occupied](../1_basics/2_groups.md#1_basics/2_groups::lem::occupied) with log-order coefficient $C$, list coefficient $B$ and

$$
                       D=\lceil 8s(B+1)(C+1)\rceil .
$$

Indeed a label whose orbit exceeds $2^{Dk}$ yields at most $2^{Bk}$ choices of occupied image and reduces the log order by at least $Dk$ after its image is fixed. There are at most $Ck/D$ such steps on a path. The branching term is thus at most $BCk^2/D\le k^2/(8s)$. The union of small orbits has log size at most $(B+D)k$ and carries the genuine action of the current subgroup. Compare multiplicities, including zeros, by [auxiliary](#5_core/3_auxiliary::thm::auxiliary) at reciprocal accuracy $4s$. Use the same precision for the single-label test.

The cost of the orbit traversals, membership tests and list operations has logarithm at most a fixed polynomial in $2+A+B+C+s$ times $k$, apart from a fixed polynomial input factor. Increasing the threshold exponent makes these terms and the resulting sum fit the budget.

For reference maps, a move $g$ carries the label at $y$ to the one at $z$ if and only if $t_z^{-1}g t_y\in U$, exactly the map equation. Position transport is included by the reference property. The equivalence holds simultaneously since the same $g$ acts on the entire list. When necessary first impose blanks or occupancy on a separate explicit position action. Use [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer) to restore the representative of each initial identification and the homogeneous calculations on both sides. $\blacksquare$
