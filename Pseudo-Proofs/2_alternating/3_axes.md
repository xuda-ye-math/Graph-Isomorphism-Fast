---
namespace: 2_alternating/3_axes
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../1_basics/4_classical.md
  - ../1_basics/6_primitive.md
  - ../1_basics/9_triples.md
  - 1_ports.md
  - 2_encodings.md
---

# Large alternating factors and their orientations

A large alternating chief factor gives a family of equally sized alphabets. The independent even permutations are available on those alphabets, while the parent group may couple their destinations and signs. The construction of [HJ](../references.md#references::ref::HJ) separates these two issues.

We first make each letter an actual point of the presentation. We then compute sign conditions on a much smaller action, represented by two distinguished letters per alphabet. This representation is temporary. A restriction used in a subsequent comparison has its own literal predicates.

---

<a id="2_alternating/3_axes::lem::small_index"></a>`lem::small_index` << [2_alternating/1_ports::def::scale](1_ports.md#2_alternating/1_ports::def::scale)

**Lemma (Small index in the alternating group).**
If $Q\le q\le N$ and $D<\operatorname{Alt}(q)$ has index at most $N^6$, it has a unique orbit larger than $q/2$. Its complement is nonempty and has size at most $12\log N/\log q$.

**Proof.**

We have $[\operatorname{Sym}(q):D]\le 2N^6$. By [index](../1_basics/6_primitive.md#1_basics/6_primitive::lem::index) there is an alternating support $U$ with $b=q-|U|=O(1+\log N)$. Indeed $K_g^2=o(Q)$ by [sizes](1_ports.md#2_alternating/1_ports::lem::sizes), ruling out the empty support. Take the maximal such support. It is $D$-invariant and transitive under $\operatorname{Alt}(U)\le D$. Thus it is the unique orbit larger than $q/2$.

Since $D$ is proper, $0<b<\sqrt q$ for sufficiently large $x$. The $b$-sets form one orbit of $\operatorname{Alt}(q)$ since the sign can be adjusted on the complement. The group $D$ preserves the complement of $U$, giving

$$
       N^6\ge[\operatorname{Alt}(q):D]\ge\binom qb\ge(q/b)^b\ge q^{b/2}.
$$

Taking logarithms proves the estimate. $\blacksquare$

---

<a id="2_alternating/3_axes::def::axes"></a>`def::axes` << [2_alternating/1_ports::def::instance](1_ports.md#2_alternating/1_ports::def::instance)

**Definition (Alphabets and orientation).**
In a group $G$ of an outer question, let $G_1/G_0$ be a chief factor

$$
               \prod_{i\in I}\operatorname{Alt}(A_i),
                  \qquad |A_i|=q\ge Q .
$$

We call $i$ an axis and $A_i$ its alphabet. Use disjoint alphabets, each with a chart from $\{1,\ldots,q\}$. Conjugation permutes the factors and gives bijections of the alphabets. Let $\lambda$ be this action on their disjoint union. An **oriented axis** is a pair of an axis and a sign. Write $C$ for the image of $G$ on these pairs under

$$
           (i,\epsilon)\longmapsto (g i,e_i(g)\epsilon),\qquad
            \epsilon\in\{+1,-1\},
$$

where $g i$ is the destination axis and $e_i(g)$ is the sign of the alphabet bijection in the charts of $i$ and $g i$. The identity $e_i(hg)=e_{g i}(h)e_i(g)$ gives an action. Write $\pi:G\to C$ for its homomorphism. Thus $\ker\lambda$ fixes every letter, whereas $\ker\pi$ can still move the letters evenly within each alphabet. After aligning the two copies by an allowed map, all these definitions use the same group, charts and factors on both sides.

---

<a id="2_alternating/3_axes::lem::chart"></a>`lem::chart` << [def::axes](#2_alternating/3_axes::def::axes), [2_alternating/1_ports::def::scale](1_ports.md#2_alternating/1_ports::def::scale)

**Lemma (A literal chart on active triples).**
One can find such a chief factor whenever $G$ has cap at least $Q$. For the highest such factor in a chief series, meaning the one nearest $G$, $C$ has cap less than $Q$. More generally, if a specified normal subgroup $R$ has cap at least $Q$, one can use a chief factor of $G$ within $R$, with $G_1\le R$.

For each chosen factor the action $\lambda$ and the map $\pi$ can be computed. The image $\lambda(G_1)$ consists of all independent even permutations of the alphabets. One can adjoin the alphabets and axes as forced points to the literal presentation using relations of arity at most seven. The decoder uses the active $X$ alone. All constructions are polynomial in the supplied data and $N$.

**Proof.**

1. **Chief factors.**
   Compute a chief series, through $R$ when required, and the simple coordinates of its nonabelian factors by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). In a nonabelian chief factor the simple subgroups that are minimal normal in that factor form one conjugacy class under the ambient group. Indeed the product of the distinct conjugates of a minimal normal subgroup is the entire factor.
   They commute, and the nonabelian factor has trivial center. Hence the product is direct and each member is simple. An abelian chief factor has no nonabelian section.

   An alternating section of degree at least $Q$ occurs in a simple coordinate by [cap](2_encodings.md#2_alternating/2_encodings::lem::cap). Use the faithful action on $X$. A nonalternating simple coordinate has log order $O(\log^2 N)$ by [replacement](../1_basics/4_classical.md#1_basics/4_classical::lem::replacement), including its small-order case. This is less than $\log(Q!/2)$ by [sizes](1_ports.md#2_alternating/1_ports::lem::sizes).
   An alternating coordinate containing such a section has degree at least $Q$ by the same cap bound. Thus the required factor exists. For the highest such factor $G/G_1$ has cap less than $Q$.

2. **The actions.**
   The factor degree is at most $N$ by the cap assumption. Its simple coordinates have order greater than $(N^2)^{128}$ and log order exceeding any fixed multiple of $\log^2 N$ at this scale. Thus the natural alternating representations are computed by [replacement](../1_basics/4_classical.md#1_basics/4_classical::lem::replacement).
   Each isomorphism of two such coordinates is induced by a unique bijection of the alphabets by [outer](../1_basics/4_classical.md#1_basics/4_classical::lem::outer). To compute it, send generators of each point stabilizer over by the isomorphism and find their common fixed letter. This is unique as the stabilizer is transitive on all other letters.

   Conjugation therefore gives $\lambda$ on generators. The $G_1$-action is the whole inner group of the product. In particular $G_1\le\ker\pi$, so $C$ is a quotient of $G/G_1$ and has the asserted cap for the highest choice. Over every attained oriented action one may prescribe any alphabet bijections with exactly its destinations and signs. After lifting that oriented action the discrepancy is a tuple of even permutations.
   It lifts through $G_1$ by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations).

3. **Forced points.**
   For $v\in X^3$ project $(G_1)_v$ to each simple coordinate. The index in each is at most $|X|^3\le N^6$. Mark in that alphabet the complement of the largest orbit if the projection is proper, and mark nothing if full. Use [small_index](#2_alternating/3_axes::lem::small_index) and write $M(v)$ for the union of marks. The assignment is equivariant under $G$.
   For every axis some triple gives a proper projection by [single](../1_basics/9_triples.md#1_basics/9_triples::cor::single), applied to $G_1$ and that coordinate. Indeed the least index of $\operatorname{Alt}(A_i)$ is $q>\mu_*$ as in [cap](2_encodings.md#2_alternating/2_encodings::lem::cap), and $G_1$ acts faithfully on $X$. The orbit of the triple under the kernel of this projection moves precisely when the triple stabilizer has proper image.

   Every letter can therefore be marked, by the independent even motions. For a prescribed marked letter in $M(v)$ choose a tuple of even motions fixing it and making every other mark avoid the old marks. In each coordinate this is possible since the number of marks is less than $(q-2)/2$, so there are two spare letters for parity. Apply a lift to get $w$. The intersection $M(v)\cap M(w)$ consists of the prescribed letter.

   Thus the partial map

   $$
      X^3\times X^3\rightharpoonup \bigsqcup_{i\in I}A_i,
         \qquad (v,w)\longmapsto a
           \quad\text{if }M(v)\cap M(w)=\{a\}
   $$

   is equivariant and onto. Record its graph as a relation on **six active inputs and one letter**. Add a binary link from each letter to its axis. Given the action on $X$, the graph forces every letter image, and the links force every axis image since each alphabet is nonempty. Conversely every old map preserves these relations with exactly these images.

   We can compute the projected stabilizers by applying the quotient maps to generators. Searching all pairs of triples and writing the graph and links takes polynomial time. Later charts use the same $X$, so their inputs never depend on the arities of earlier chart relations. $\blacksquare$

---

<a id="2_alternating/3_axes::lem::oriented"></a>`lem::oriented` << [def::axes](#2_alternating/3_axes::def::axes), [2_alternating/1_ports::def::exits](1_ports.md#2_alternating/1_ports::def::exits)

**Lemma (Comparing on the oriented axes).**
Use a factor with $\operatorname{cap}(C)<Q$. Comparing unary or binary tables on the oriented axes under $C$ takes one small-cap request and polynomial work on the presentation. It gives the actual coset on $C$, with preimages available in the original $G$. The intermediate presentation adds at most an absolute polynomial in $N$ to the old one.
Here and below a small-cap request uses [exits](1_ports.md#2_alternating/1_ports::def::exits) with the lengths there.

**Proof.**

1. **Keep the whole image.**
   Adjoin the chart from [chart](#2_alternating/3_axes::lem::chart) and give letters with the same number in every axis the same name, using one common name for $1,2$ together. Over each $c\in C$ there is exactly one tuple of alphabet bijections preserving these names. In the given charts its maps are the identity or $(1\,2)$ according to the sign. This tuple lifts as in the chart proof.
   The new group is generated by such lifts for generators of $C$ and the old kernel of $\lambda$. Indeed after removing the lifted word, the alphabet action is trivial. Thus it is the full literal group with the names imposed and still covers $C$. Its action on the two letters named together in each axis realizes $\pi$ literally. The group is strictly smaller since it loses the independent even motions.

2. **Remove other large factors.**
   At any stage let $G'$ be the current group mapping onto $C$. If it has cap at least $Q$, then $R=G'\cap\ker\pi$ has such cap by [cap](2_encodings.md#2_alternating/2_encodings::lem::cap). Take a chief factor in $R$ and impose the same names on its charts. Compute the group by lifting generators of its own oriented image, whether or not that image has small cap. The discrepancy corrections now belong to $R$.
   Explicitly, if $g\in G'$ and the new names require bijections $b_i$ on the new alphabets, let $a_i$ be the bijections currently induced by $g$. Choose $b_i$ with the same destinations and signs as $a_i$. Then $(a_i^{-1}b_i)_i$ is a tuple of even permutations. A lift $r$ belongs to the new chief subgroup inside $R$, so $gr$ respects the new names and $\pi(gr)=\pi(g)$.
   The new group still covers $C$. Each strict drop costs one new chart on the original $X$, and there are at most $\log(|X|!)$ drops. These charts and names are temporary.

3. **Read the answer.**
   At cap less than $Q$ use [address](2_encodings.md#2_alternating/2_encodings::lem::address) on the table, represented on the original chart's distinguished pairs. Surjectivity shows that the projected answer is precisely the requested comparison in $C$. Every lift of a successful $C$-map satisfies the table condition, so the whole original preimage can also be recovered by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer).
   This conclusion concerns the oriented table only. For instance an arbitrary original lift of a successful $C$-map may move earlier unnamed letters and change the pending query. We use the full preimage only to impose the oriented test. $\blacksquare$

---

<a id="2_alternating/3_axes::lem::join"></a>`lem::join` << [def::axes](#2_alternating/3_axes::def::axes), [2_alternating/1_ports::def::exits](1_ports.md#2_alternating/1_ports::def::exits)

**Lemma (Local tables with a joint parity restriction).**
Suppose each axis in each of the two copies carries a local structure. Between any two such structures the allowed local maps are all isomorphisms as $q$-letter structures, without a sign condition, and their exact cosets and groups are supplied. A local structure may include fixed tags, a partition or a coloring on injective tuples of length $t$ from [scale](1_ports.md#2_alternating/1_ports::def::scale).

For the highest choice of factor one can restrict the original allowed coset to maps carrying all the local structures, with one oriented comparison and polynomial work. The restricted group is literal when the local structures are adjoined using their actual relations and forced records. Whenever a source structure excludes some even permutation, the restriction is proper on the source side.

**Proof.**

1. **Tests on $C$.**
   In each isomorphism class choose a reference $r$ with group $U$ and maps $g_i:r\to i$. All maps $i\to j$ in this class are $g_j U g_i^{-1}$ by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). Give $(i,\epsilon)$ the class name and the label

   $$
                       \epsilon\,\operatorname{sgn}(g_i)
                                      \operatorname{sgn}(U).
   $$

   This is a coset in the two-element sign group. With matching class names, equality with the label of $(j,e\epsilon)$ is equivalent to

   $$
           e\in\operatorname{sgn}(g_j)\operatorname{sgn}(U)
                              \operatorname{sgn}(g_i)^{-1}
            =\operatorname{sgn}(g_j U g_i^{-1}).
   $$

   It therefore tests existence of a local map of exactly the prescribed sign. If $U$ contains an odd permutation both signs occur, and otherwise exactly one sign occurs. Read the labels on all axes at once by [oriented](#2_alternating/3_axes::lem::oriented).

2. **Lift and complete the local tests.**
   For each successful representative and each homogeneous generator in $C$, choose in each axis a map of the required sign. This takes at most a sign correction in the actual reference group. The alphabet tuple lifts in $G$ by [chart](#2_alternating/3_axes::lem::chart). Over the identity in $C$ use the product of the even parts of the local automorphism groups.
   Lift generators of this product and include the whole old kernel of $\lambda$. For any solution remove the chosen representative and the word for its $C$-image, then remove its even tuple. What remains is in that kernel. The same construction on either side gives the two groups independently on a failed cross.

3. **The permanent presentation.**
   On each axis retain the type tag. Keep unary colors by name and component partitions as equivalences. For tables of values on injective tuples take the same address list on every axis, with a common reserved blank wherever the table is absent. All parent maps transport this list. Attach the values by [address](2_encodings.md#2_alternating/2_encodings::lem::address). The resulting predicates require exactly that the induced bijections be local isomorphisms. Thus they present the computed group. The sign labels and temporary names need not be retained.
   The old group could realize every even motion on one alphabet while fixing all other alphabets pointwise, which proves the strictness assertion. $\blacksquare$
