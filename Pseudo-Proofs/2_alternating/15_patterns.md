---
namespace: 2_alternating/15_patterns
imports:
  - 13_partitions.md
  - 14_exchange.md
---

# Compatible labels on small trees

A binary tree of transitions gives a random total for its leaf values. For three leaves $X,Y,Z$ we would like names for all three pair subtotals in one experiment. A single tree, such as $((X Y)Z)$, explicitly draws only one of them.

The joint decoding argument of [HJ](../references.md#references::ref::HJ) recovers each possible subtotal from the same leaves and total. It averages over a bounded family of labeled trees to make the rule symmetric in the leaf positions. Up to four leaves will be enough.

---

<a id="2_alternating/15_patterns::def::tree"></a>`def::tree` << [2_alternating/14_exchange::def::coarse](14_exchange.md#2_alternating/14_exchange::def::coarse), [2_alternating/13_partitions::def::transition](13_partitions.md#2_alternating/13_partitions::def::transition)

**Definition (Tree experiment).**
Use $A,j$ with $|A|\le S$, $j<j_*$ in the completed hierarchy, with their site measure $p$ and transition $K$. The probability estimates in this and the next module assume a good $A,j$. All formulas defining the experiments, decoders and partial operations are available without this extra assumption. For a set $\Lambda$ of one to four distinct positions assign independent site labels of law $p$.
Coincidences of their values are allowed. Use an ordered full binary tree with each position at one leaf, in any order. At each gate draw the output from $K$ on the two inputs in that order, with independent randomness per gate. Call the root value the total.
The children of a gate may themselves be whole subtrees. Write $Z_J$ for the actual subtotal on any nonempty subset $J\subseteq\Lambda$ occurring as the leaves of a subtree. The leaves and total together will be called the data of that tree draw.

---

<a id="2_alternating/15_patterns::lem::trees"></a>`lem::trees` << [def::tree](#2_alternating/15_patterns::def::tree), [2_alternating/14_exchange::def::distance](14_exchange.md#2_alternating/14_exchange::def::distance)

**Lemma (Changing trees).**
For a good choice the total has law $p$, and the data laws for any two trees on the same positions differ by at most $\eta_1$. For two trees containing the same subset $J$ as a subtree, the laws of the data together with $Z_J$ differ by at most $2\eta_1$.

**Proof.**

1. **Changing one gate arrangement.**
   Every subtree has total of law $p$ by [transition](13_partitions.md#2_alternating/13_partitions::lem::transition) and independent leaf sets give independent subtrees. Interchanging the inputs of one gate costs at most $\epsilon_0$ on the joint law of its inputs and output.
   For three independent inputs $X,Y,Z$, replacing $((X Y) Z)$ by $((X Z) Y)$ costs at most $6\eta_0$ by [exchange](14_exchange.md#2_alternating/14_exchange::lem::exchange), after forgetting the extra representatives. Parentheses indicate transition draws.

   These comparisons retain the actual input labels. Thus for subtrees as inputs one may append the conditional laws of their interior leaves given these labels, identical in both experiments. Independent outside subtrees and all computations above the change then use common probability rules. This preserves the bound by [calculus](14_exchange.md#2_alternating/14_exchange::lem::calculus).

2. **Reaching all trees.**
   The two moves give a rotation from $((X Y) Z)$ to $(X (Y Z))$ by swapping $X,Y$, exchanging $X,Z$ in the new expression and swapping at the last gate. Rotations can make a single chain, for instance by shortening each left subtree at the root and proceeding on the remaining right subtree. To swap adjacent leaves, rotate until they are siblings, interchange them and undo the rotations.
   Hence these moves connect all ordered labeled trees. There are at most $4!\cdot5=120$ such trees on a fixed set of at most four leaves. Thus a path of at most $119$ single moves suffices and the error is at most $119\cdot 6\eta_0<\eta_1$.

3. **A specified subtotal.**
   Change the tree within $J$ first, retaining its leaves and total. Next use $Z_J$ as one input to the upper tree and change the upper tree. Its law is $p$ and the conditional data inside $J$ can be retained as in the first step. Each change costs at most $\eta_1$. $\blacksquare$

---

<a id="2_alternating/15_patterns::def::pattern"></a>`def::pattern` << [def::tree](#2_alternating/15_patterns::def::tree)

**Definition (Pattern).**
For a nonempty proper nonsingleton subset $J$, choose uniformly among the ordered labeled trees having $J$ as a subtree, then run the tree experiment. For specified data $d$ of leaves and total, use the conditional distribution of its subtotal $Z_J$ given those data. Set $D_J(d)$ to the unique most probable value, or $\bot$ if the conditioning event is null or the maximum is tied.
In particular the mixture of trees is taken **before** conditioning on the data. For the whole set and the singletons read the total and leaves themselves.

A pattern on $\Lambda$ uses a uniformly chosen ordered labeled tree on $\Lambda$, draws its data, and assigns the deterministic labels

$$
                          P_J=D_J(\text{data})
                   \qquad (\varnothing\ne J\subseteq\Lambda).
$$

The decoder for each subset uses the specified restricted family of trees regardless of how the data were drawn. These rules are invariant under relabeling the sites by a map of the input and under any permutation of the leaf positions.

---

<a id="2_alternating/15_patterns::lem::predict"></a>`lem::predict` << [def::pattern](#2_alternating/15_patterns::def::pattern)

**Lemma (Predicting a subtree).**
For a good choice, on any actual tree containing $J$ the probability that $D_J$ differs from $Z_J$ is at most $\eta_2$.

**Proof.**

Take a tree built first on $J$ and append the remaining leaves one at a time as second inputs. Give the outside leaves independent actual representatives conditional on their sites. Their list $B$ has at most three entries and consists unconditionally of independent $\mu$-points. Given the leaves in $J$, use the list of possible values of the subtotal on the chosen subtree.
This list has size at most $M$ by [transition](13_partitions.md#2_alternating/13_partitions::lem::transition). The subtotal has marginal $p$ and both it and its list are independent of $B$. Each later gate preserves the projection $\pi_B$ on its running total. The data with $B$ therefore give the projection of the subtotal.

Concretely, if the total is $W$, then $\pi_B W=\pi_B Z_J$. The decoder in [recover](14_exchange.md#2_alternating/14_exchange::lem::recover) uses the candidate list, $B$ and $\pi_B W$, with error at most $\eta_0$. This is a randomized prediction from the data alone since the auxiliary representatives are sampled conditional only on their leaf sites, independently of the gate draws.
The prediction rule, using the same possible-value list construction, has mean error at most $\eta_0+2\eta_1$ under the mixture of trees containing $J$ by [trees](#2_alternating/15_patterns::lem::trees). A most probable value minimizes error, since conditional success of any randomized guess is at most the largest conditional atom.
On a tie the minimum error is at least $1/2$, so returning $\bot$ at ties costs at most twice that minimum. On every actual tree containing $J$ transfer the bound back by the same lemma. The result is at most $2(\eta_0+2\eta_1)+2\eta_1<\eta_2$. Singletons and the whole set are exact. $\blacksquare$

---

<a id="2_alternating/15_patterns::def::graft"></a>`def::graft` << [def::pattern](#2_alternating/15_patterns::def::pattern)

**Definition (Patterns on blocks).**
For a partition of $\Lambda$ into nonempty blocks take independent patterns on its blocks. On the block totals take another pattern, using these totals as its input leaves, with fresh tree choices and gate draws. Its inputs are independent with law $p$. The resulting data consist of the original leaves and the last total.
Labels are available within a single block from the lower patterns, and on unions of whole blocks from the upper pattern. The label of a whole block agrees under both rules.

---

<a id="2_alternating/15_patterns::lem::graft"></a>`lem::graft` << [def::graft](#2_alternating/15_patterns::def::graft)

**Lemma (Joint comparison of labels).**
For a good choice the experiment on blocks and a single pattern on all positions have joint laws within $\eta_3$ on their data and all the available labels at once. In particular dropping positions from a pattern and keeping the labels on the remaining positions gives the ordinary pattern on those positions within $\eta_3$.

**Proof.**

1. **One available label.**
   Fix $J$ inside one block. For this comparison replace the tree in that block by one containing $J$. Its data law changes by at most $\eta_1$ by [trees](#2_alternating/15_patterns::lem::trees). The decoded label within the block uses only those data, and all the other operations depend on the block only through its total.
   In this modified experiment the block label agrees with the actual subtotal with error at most $\eta_2$ by [predict](#2_alternating/15_patterns::lem::predict). Every combined tree now contains $J$ as a subtree, so the global $D_J$ from the original leaves and the last total also agrees with that same subtotal with error at most $\eta_2$.
   Consequently the available label in the original experiment on blocks differs from that global decoder with probability at most $\eta_1+2\eta_2$.

   For a union of blocks make the change to the upper tree instead. The block totals are independent $p$-inputs and the conditional laws of the block interiors given their totals can be appended without increasing the distance. The same two decoder estimates apply to the upper and the combined tree. This gives the same bound.

2. **Common data.**
   The modified tree in the preceding argument can depend on $J$. The comparison it proves is an error bound for the same original experiment on blocks in every case. There are at most $15$ nonempty subsets. Replace all the available labels in that experiment by their global deterministic decoders on the **same** data. The joint error is at most $15(\eta_1+2\eta_2)$ by the union bound. The original leaves and last total have the data law of a mixture of ordered labeled trees. It differs from the data law of a single pattern by at most $\eta_1$.
   Appending all the deterministic decoders costs nothing further. The sum is less than $\eta_3$.

   For the marginal assertion take the retained set as one of the blocks and forget all labels except those within that block. Their block experiment is an ordinary pattern there. $\blacksquare$
