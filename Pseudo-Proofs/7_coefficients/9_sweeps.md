---
namespace: 7_coefficients/9_sweeps
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../3_interfaces/6_contracts.md
  - ../5_core/2_retained.md
---

# Comparing auxiliary lists on their actual orbits

The occupied-label argument of [HJ](../references.md#references::ref::HJ) lets us compare lists without enumerating an entire space of possible values. A large orbit pays for prescribing one target, through the index of the resulting stabilizer. Once all occupied labels have small orbits, we compare strings on the union of those orbits. The polynomial floor in the compact string theorem lets us use the permutation image on this union as the compact group.

---

<a id="7_coefficients/9_sweeps::lem::lists"></a>`lem::lists` << [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::cover](../1_basics/1_model.md#1_basics/1_model::def::cover), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Lemma (A comparison on a bounded-order image).**
Consider a specified action of a permutation cover on labels. Suppose it factors through an image of log order at most $c k^2$ and each list has at most $2^{bk}$ occupied labels with positive multiplicities. Assume $b,c\le U^{O_A(1)}$. Labels have length at most $2^{U^{O_A(1)}k}$ times a fixed polynomial in the input, and images and equality have polynomial cost in these bounds.
For each pair of listed labels and each inherited subcoset suppose complete single-label transport is available with the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes).

Then one can compare the two lists at the same cost and a polynomial floor in $U$. This is valid through a bounded absolute number of nested applications. All kernels are retained.

**Proof.**

Apply [occupied](../1_basics/2_groups.md#1_basics/2_groups::lem::occupied) with $D=\lceil(1+b)(1+c)x\rceil$. Along a branch each prescription at an orbit of size $>2^{Dk}$ reduces the log order of the acting image by more than $Dk$. There are at most $2^{bk}$ candidate destinations at a step. The branching contribution to the logarithm is therefore bounded by

$$
             (ck^2/(Dk))\,bk=bc k^2/D\le k^2/x .
$$

The union of the occupied source orbits in the small-orbit case has size at most $2^{(b+D)k}$. Reject a target label outside it. Compute the actual permutations on this entire union.
The current acting subgroup maps into the stated bounded-order image. The kernel of this map fixes every label, including its tag. The permutation group on the union is therefore an image of a subgroup of that bounded-order group and still has log order at most $c k^2$.

The induced group on the union has its own faithful action. Use [ordinary](../5_core/2_retained.md#5_core/2_retained::thm::ordinary) on this action, comparing multiplicities including zeros. Keep the original scale $k$. In [budget](../5_core/2_retained.md#5_core/2_retained::def::budget) take the two degree coefficients both equal to $b+D$, the order coefficient $\max(1,c)$ and reciprocal accuracy $s=\lceil x\rceil$. Thus $k^2/s\le k^2/x$. All parameters of this call are polynomial in $U$, so its polynomial scale threshold is allowed. Lift the answer by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). The cost of the lists, traversals and generator operations adds $U^{O_A(1)}k$ to the log cost, absorbed by a polynomial floor.
The displayed orbit cutoff only applies to a traversed auxiliary list. It changes no width or original witness degree.

In a bounded nesting choose cutoffs in order from the outside. A bounded composition of fixed polynomials is polynomial and the number of log charges on a path is bounded. The use of [occupied](../1_basics/2_groups.md#1_basics/2_groups::lem::occupied) includes merging the branches and the two homogeneous computations. $\blacksquare$

---

<a id="7_coefficients/9_sweeps::cor::tagged"></a>`cor::tagged` << [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Corollary (A value at each tag).**
Under the same size and order assumptions, suppose a transported set of tags is explicit, with one value at each tag. The values are carried by specified bijections between value spaces, satisfying the composition law. For simultaneous comparison it suffices to have complete transport for any prescribed pair of values after aligning their tags, under every subsequent restriction to a subcoset.

**Proof.**

Use [lists](#7_coefficients/9_sweeps::lem::lists) on the pairs consisting of the tag and the value. A single tag alignment is an orbit and stabilizer computation on the explicit set by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). Pull the target value back by a successful representative. The resulting test is the stipulated one. The tag in every label forces equality at the required position. $\blacksquare$
