---
namespace: 2_alternating/18_sites
imports:
  - 13_partitions.md
  - 14_exchange.md
  - 16_decoration.md
  - 17_completion.md
---

# The weighted site reduction and its table group

We now combine the weighted site steps of [HJ](../references.md#references::ref::HJ). If a few marks determine a sufficiently large set, we can grow the reached domain. Otherwise we construct a finite abelian group table and label some of its elements by sites. Every map of the weighted input, with the prescribed marks, must act by a table isomorphism carrying those labels.

The converse is unnecessary. Later comparisons can impose the original constraints on vertices. What matters here is that we can generate **all** table maps before testing the site labels, and that the logarithm of the order of the table group is small.

---

<a id="2_alternating/18_sites::def::output"></a>`def::output` << [2_alternating/13_partitions::def::weights](13_partitions.md#2_alternating/13_partitions::def::weights)

**Definition (Table choice).**
A table choice on $I$ is a partition into sites and a finite abelian group table $E$. There is a set of occupied elements of $E$ with a surjection onto a collection of visible sites. These sites have total $\mu$-mass greater than $3/4$. A transport of such tables and sites must be a group isomorphism on $E$ sending occupied elements to occupied elements and carrying the surjection to the target one.
The unoccupied elements and possible kernel on site names remain part of this description. For example, if two distinct occupied elements carry the same site name, a table automorphism interchanging them may fix that name. We keep the two elements distinct.

---

<a id="2_alternating/18_sites::thm::sites"></a>`thm::sites` << [def::output](#2_alternating/18_sites::def::output), [2_alternating/13_partitions::def::weights](13_partitions.md#2_alternating/13_partitions::def::weights)

**Theorem (Weighted sites).**
On the input of [weights](13_partitions.md#2_alternating/13_partitions::def::weights) one can choose $O((1+\log D)^3)$ actual point marks giving either a growth choice or a table choice. The size of the growth set and of each individual site is at most

$$
                    2^{O((1+\log D)^4+\log(L_*+2))}.
$$

With $s$ sites the table has order at most $2s^2$. After specifying the marks and numerical choices on the source, the construction on the target with their tried images retains every actual map of the data compatible with those choices. In the table case each such map of the data induces a table transport. The source computation and each reproduction have cost at most

$$
                  (|I|+2)^{O((1+\log D)^3)}
$$

times a fixed polynomial in the explicit input length.

**Proof.**

1. **Existence.**
   Apply [hierarchy](13_partitions.md#2_alternating/13_partitions::lem::hierarchy). In the case of a growth choice this proves all assertions, using the indicated level, saturation round and last mark to reproduce the set. Otherwise by [coarse](14_exchange.md#2_alternating/14_exchange::lem::coarse) there are a level $j<j_*$ and a list $A$ of length at most $S$ giving a good comparison. The sites of $P_j(A)$ have size at most $D^{|A|+1}$.
   The result [orient](16_decoration.md#2_alternating/16_decoration::prop::orient) supplies one more actual mark determining $R$. The finite set supporting the partial operation $F_R$ consists of ordered pairs of sites, so has size at most $s^2$.

   Apply [table](17_completion.md#2_alternating/17_completion::thm::table) to this operation and the probability $p_R$. If $\iota:G\hookrightarrow E$ is the resulting injection of kept pairs, mark $\iota(G)$ as occupied. Use the map

   $$
              \iota(G)\longrightarrow\{\text{visible sites}\},
                        \qquad \iota(X,U)\longmapsto X ,
   $$

   with image defining the visible sites. It is well defined by injectivity. The first marginal of $p_R$ is exactly $p$, the original distribution on the sites.
   The kept letters have mass greater than $3/4$ by [keep](17_completion.md#2_alternating/17_completion::lem::keep), so the visible sites have at least this much mass. The table order bound follows from the bound on the number of pairs.

2. **Finding a choice without computing entropies.**
   In a completed hierarchy enumerate $j,A$ within the ranges just given and one further point for $R$. For each compute the patterns, the partial operation and its errors by their finite formulas. Accept a choice with the four errors summing to at most $\eta_6$. This uses only rational comparisons. Existence follows from the good choice, and the completion proof needs only these checked errors.
   In particular the accepted list itself need not satisfy a separately tested entropy bound. For every list the symmetric mixture of trees gives commutativity of the partial operation. The four rational tests therefore suffice for completion.

   The target uses the indicated list images and numerical choices. Recompute the corresponding partitions and formulas, requiring the stated tests to hold there. No target-preferred order of lists is used. All prescriptions before passing to the table are transported by every map of the original data supplying those images.
   The computation of [table](17_completion.md#2_alternating/17_completion::thm::table) then gives the required induced table map. In the growth case it suffices to compute the prescribed graph stage and ball and check the size and marks. A failure in reproducing the source construction excludes that trial.

3. **Cost.**
   The list enumeration and partition computation have the stated bound by [hierarchy](13_partitions.md#2_alternating/13_partitions::lem::hierarchy). For a given list the site and pattern calculations use at most four leaf positions and a bounded number of transitions on at most $|I|$ site values. Conditional masses are obtained by summing finite tables before division, and only a fixed number of rational arithmetic stages are needed.
   For integer bit length, a sum over a polynomial table of rationals of polynomial bit length can use the product of the denominators, still of polynomial bit length. A fixed number of stages preserves this bound. The remaining table construction is polynomial. $\blacksquare$

---

<a id="2_alternating/18_sites::lem::abelian"></a>`lem::abelian`

**Lemma (All maps on a finite abelian table).**
For an abelian group $E$ of order $m$ given by its table one can compute generators of its full automorphism group, and all isomorphisms to a second such table as a coset or the empty set, in deterministic polynomial time in the table sizes. The logarithm of the automorphism group order is at most $(\log m)^2$. The ternary graph of addition presents exactly that group.

**Proof.**

1. **Cyclic bases.**
   Use trial division of $m$ and compute element orders by iterating the table. The primary subgroups, consisting of the elements of order a power of each prime, form a direct sum. Indeed the projections to prime powers are integer multiples of each element obtained by the Chinese remainder theorem on the order, and different primary subgroups have trivial intersection with the sum of the others.

   On a nontrivial primary subgroup $B$ of exponent $p^e$ form the elementary abelian groups $W_i=p^i B/p^{i+1}B$ for $0\le i\le e$, with $W_e=0$. Compute the nested kernels of multiplication by $p^i$ from $W_0$ onto $W_i$. Choose a basis of $W_0$ adapted to this flag by extending successively. All these groups and subspaces are in the explicit table, so one can also extend a basis by listing each current span.

   For a basis vector first killed at $i$ take any lift $x\in B$. Then $p^i x=p^{i+1}y$ for a table element $y$. Use $x-py$, killed by $p^i$ and of order exactly $p^i$ by the definition of the first kernel containing that vector. The chosen lifts generate $B$ because their span $C$ satisfies $C+pB=B$ and iteration gives $C+p^eB=B$.
   Let $i_r$ be the first index killing basis vector $r$. At each $j$ the number of $r$ with $i_r>j$ equals $\dim W_j$. Thus

   $$
           \prod_r p^{i_r}
             =p^{\sum_{j=0}^{e-1}\dim W_j}=|B|.
   $$

   The lifts therefore give a direct sum of cyclic groups, and coordinates of every element can be tabulated. The multiset of cyclic orders is intrinsic by the dimensions, so it decides isomorphism and gives one matching by the chosen bases.

2. **Generating the full group.**
   In these coordinates take unit scalings of individual cyclic factors, pairwise swaps of factors of equal order and additions from one distinct factor to another by any homomorphism between them. All these maps are invertible. There are at most $\log m$ factors, each homomorphism is determined by a single image and the swaps generate all permutations of equal factors. This gives a polynomial list.
   To reduce an arbitrary automorphism of $B$, split off the factors of largest order $p^e$.
   Its diagonal block on them is invertible modulo $p$ by the action on $p^{e-1}B$. It is invertible over $\mathbb Z/p^e\mathbb Z$ by successive unit pivots, and Gaussian elimination uses only the displayed moves.

   After turning this block into the identity, write $C,F$ for the two off-diagonal blocks and $D$ for the remaining block. Use row and column operations in the following order.

   $$
       \begin{pmatrix}I&0\\-F&I\end{pmatrix}
       \begin{pmatrix}I&C\\ F&D\end{pmatrix}
       \begin{pmatrix}I&-C\\0&I\end{pmatrix}
          =\begin{pmatrix}I&0\\0&D-FC\end{pmatrix}.
   $$

   These are permitted homomorphisms between the direct summands, since $F,C$ arise from the automorphism itself. Both operations are products of the displayed generators.
   The remaining smaller block is invertible, so induction applies. Taking the product over the intrinsic primary groups proves generation. A single isomorphism and this group give the complete isomorphism coset.

3. **Bounds.**
   The cyclic basis has at most $\log m$ elements, each with at most $m$ images. The empty basis covers $m=1$. This proves the order bound. A bijection preserving the graph of addition respects the group law and hence is a group automorphism, and conversely. $\blacksquare$
