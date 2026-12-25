---
namespace: 2_alternating/2_encodings
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../1_basics/9_triples.md
  - 1_ports.md
---

# Tuple records and small extensions

We spell out two ways to add points in [HJ](../references.md#references::ref::HJ). A record for an address is forced by the old permutation. A list of outputs at that address may be permuted. We first allow all those permutations and then test which occurrences denote the same actual vertex.

For example, suppose an old address $u$ has outputs $a,b$, while $u'$ has outputs $b,c$. The two lists give four occurrence points. A map may permute the two lists internally as long as the two occurrences of $b$ go to the same vertex, different output vertices remain different, and the other specified tests hold. The equality test enforces precisely the identifications needed to pass from four occurrences to three vertices.

---

<a id="2_alternating/2_encodings::lem::cap"></a>`lem::cap` << [2_alternating/1_ports::def::literal](1_ports.md#2_alternating/1_ports::def::literal)

**Lemma (Bounds on sections).**
Caps do not increase on taking sections. The cap of an extension is the maximum of the caps on the kernel and quotient. A group acting faithfully on $b$ points has cap at most $b$. A subgroup of a direct product has cap at most the maximum of the individual caps. Finally if $H\le G$ has index at most $I$ and cap less than $s$ with $s\ge5$ an integer, then

$$
                  \operatorname{cap}(G)<s(1+\log_s I).
$$

**Proof.**

Sections of sections are sections by taking preimages. If $G$ has normal subgroup $M$ and $V/U$ is a simple section of $G$, the image of $M\cap V$ in $V/U$ is trivial or full. In the first case the section occurs in $G/M$ and in the second it occurs in $M$. This proves the extension and product assertions.
The minimum index in $\operatorname{Alt}(d)$ is $d$ for $d\ge5$, by the order bound on a smaller faithful action and simplicity. Now use [projection](../1_basics/9_triples.md#1_basics/9_triples::lem::projection) for the degree assertion.

In $V/U\cong\operatorname{Alt}(d)$ the image $T$ of $H\cap V$ has index at most $I$. Indeed the cosets of $V\cap H$ in $V$ inject into the cosets of $H$ in $G$, and passage to the quotient by $U$ can only decrease their number.
Inside $\operatorname{Alt}(d)$ take the product $P$ of $\lfloor d/s\rfloor$ alternating groups on disjoint $s$-sets. The intersection $P\cap T$ projects properly on each factor, since every section of $T$ is a section of $H$. Hence

$$
          I\ge [P:P\cap T]\ge s^{\lfloor d/s\rfloor}.
$$

This gives the last bound. $\blacksquare$

---

<a id="2_alternating/2_encodings::lem::address"></a>`lem::address` << [2_alternating/1_ports::def::literal](1_ports.md#2_alternating/1_ports::def::literal), [2_alternating/1_ports::def::exits](1_ports.md#2_alternating/1_ports::def::exits)

**Lemma (One record per address).**
Let a supplied literal coset transport a list of distinct addresses, each consisting of a fixed tag and an ordered tuple of points in the presentation. The queries may have variable arity. Comparing the values on all addresses reduces to a unary comparison on the old presentation with one new point per address and additional relations of arity at most two. This does not change the group up to its action on forced points.
Once tested, the values can remain as unary predicates in the presentation.

In particular a call to the operation of [exits](1_ports.md#2_alternating/1_ports::def::exits) implements this comparison if the previous arity, resulting lengths and cap are within its limits.

**Proof.**

Use a separate sort of records. A record $r_u$ for $u=(c;x_1,\ldots,x_b)$ carries the fixed tag and length $(c,b)$ and, for each $i$, a binary link of type $i$ to $x_i$. These predicates omit the pending value. The unique possible extension of an old map $g$ is

$$
          g r_{(c;x_1,\ldots,x_b)}
                  =r_{(c;g x_1,\ldots,g x_b)} .
$$

It exists because the lists are transported, and it is unique by distinctness of the addresses, including when $b=0$. Conversely every extension restricts to a previous map. This gives the generators and the allowed coset on the enlarged set.
The unary value on $r_u$ is the desired query at $u$, with blank on the old sorts. Retaining it after a successful comparison makes the answer the full literal group of the enlarged presentation. To read a group back to the old points restrict each generator to them. The construction and both readings are polynomial in the supplied data. $\blacksquare$

---

<a id="2_alternating/2_encodings::def::outputs"></a>`def::outputs` << [2_alternating/1_ports::def::literal](1_ports.md#2_alternating/1_ports::def::literal)

**Definition (Lists of actual outputs).**
The two sides have old literal data on $Z$ with actual vertices $S\subseteq Z$ in distinguished sorts. Use a list of distinct old addresses transported by the old coset as in [address](#2_alternating/2_encodings::lem::address). For each address $u$ there are at most $J$ distinct output vertices $y$, with values $c(u,y)$. Empty lists are allowed. Outputs may repeat across addresses or belong to $S$. New vertices lie outside $Z$. Let $S'$ be $S$ together with all outputs.
The desired maps on $Z\cup S'$ preserve $Z$ and $S$, the old presentation and every list, including the values. We may also prescribe further tests on $Z\cup S'$ after this step.

---

<a id="2_alternating/2_encodings::lem::occurrences"></a>`lem::occurrences` << [def::outputs](#2_alternating/2_encodings::def::outputs), [2_alternating/1_ports::def::literal](1_ports.md#2_alternating/1_ports::def::literal)

**Lemma (Reading a layer of outputs).**
For an old group of cap at most $c$ the comparison with lists of actual outputs reduces to two literal comparisons of cap at most $\max(c,J)$. Apart from forced address records, the first acts on $Z$ and tests the list sizes, and the second acts on $Z$ with one additional point per occurrence. Its queries have arity at most two. The resulting group on $Z\cup S'$ also has this cap.
If the addresses have length at most $b$, its literal presentation can use the old relations, sort distinctions and new relations of arity at most $b+1$. Each comparison includes the original incidence constraints. Apart from the comparisons the cost is polynomial in the data.

**Proof.**

1. **Lists before coincidences.**
   Test sizes on the old addresses, using [address](#2_alternating/2_encodings::lem::address) if necessary. Keep the size table with the old predicates, on the forced records or directly on the addresses when the arity allows. The induced group on $Z$ preserves both. Create one point per occurrence in its own sort with a link to its address record. If we stored list sizes directly, give each occurrence the tag, length and ordered links of its address instead. In particular no link to $y$ as an output is used yet. An old generator or representative has a lift by arbitrary list bijections.
   Together with independent full symmetric groups on the fibers, the lifts give every map preserving these links. Indeed any two maps over the same old action differ only by list permutations. This proves fullness of the presentation and the bound by [cap](#2_alternating/2_encodings::lem::cap).

2. **The test.**
   On occurrences use the unary values, the binary equality of their outputs and the binary relation to $S$ specifying equality to old vertices. Equivalently, color pairs in the disjoint union of occurrences and $S$ according to whether they have the same actual output, where each element of $S$ denotes itself.
   Require exact preservation of this coloring, in both directions. At this stage the value and equality tests together form one unary query by [address](#2_alternating/2_encodings::lem::address), using different tags for singletons and pairs. Count these forced records in the presentation length. They need no additional active points. Every successful map induces a bijection on output vertices consistent with the one on $S$. It thus gives a bijection on $Z\cup S'$ carrying precisely the old data and all output lists.
   Conversely any such bijection extends on occurrences by

   $$
                (u,y)\longmapsto(gu,gy).
   $$

   Uniqueness uses distinct outputs at a fixed address. Empty lists were already tested and require no added points. This proves equality of the solution sets, with all lifts.

3. **Reading back.**
   Compute the induced generator and representative actions on actual vertices. This is a group image, so the cap persists. Directly on $Z\cup S'$ the output table on $(u,y)$, with a symbol for no output and the old sort distinguished, presents exactly these maps. Every extension satisfying that table also preserves the size test. This permits dropping the temporary copies and intermediate size records before the next layer.
   Any further constraint is tested in the returned whole coset. If a cross fails at the size test, perform the second comparison on the disjoint union of the two sides with different sorts, as a single self-comparison. The group is then a direct product with the same cap bound and the two projections return the homogeneous groups. $\blacksquare$

---

<a id="2_alternating/2_encodings::lem::union"></a>`lem::union` << [2_alternating/1_ports::def::literal](1_ports.md#2_alternating/1_ports::def::literal)

**Lemma (Temporary trials).**
Suppose a directed literal comparison is divided into a covering family of directed comparisons with extra marks. Each branch returns, on projection to the original points, exactly the maps carrying the original data and its prescribed marks. Then the directed answer on the original data can be computed with the sum of the branch costs and an additional polynomial in the total size of their answers.
For a complete comparison apply the same hypothesis to both self-comparisons and include their branch costs and answers in these totals. The temporary marks need no place in the returned presentation.

**Proof.**

An empty union gives an empty directed answer. Otherwise every success preserves all the permanent data and all their solutions occur. Only the projected cosets matter, so a kernel acting solely on auxiliary points causes no change. In the left-action convention, let $a$ be the first successful representative and $b$ any other one. The difference $a^{-1}b$ preserves the source. If a branch returns $bH_b$, its solutions all lie in $a\langle a^{-1}b,H_b\rangle$. Thus the successful source generators and all these differences generate the entire source group by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). Compress it by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations).
On cross failure there need not have been any successful branch. The separate coverings on the two self-comparisons yield both full homogeneous groups even in this case. During each run only the compressed source generators and one successful representative need to be kept between branches. $\blacksquare$
