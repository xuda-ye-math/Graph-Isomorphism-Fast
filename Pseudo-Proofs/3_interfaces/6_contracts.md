---
namespace: 3_interfaces/6_contracts
imports:
  - ../1_basics/1_model.md
  - ../1_basics/10_residual.md
---

# Coefficient comparison interfaces

The single-constituent and prescribed-position problems come from [HJ](../references.md#references::ref::HJ). Consider a constraint on a group element $g$ of the form

$$
                      \rho(g)v+d(g)=w.
$$

Here $\rho$ is a linear representation and $d(gh)=d(g)+\rho(g)d(h)$, so these formulas define an affine action. We need the complete transport of one point. Even a permutation module on a retained alphabet can have too many vectors to list. We test an affine equation through smaller quotients, retaining the attained subgroup and the offset after each test.

Two inputs play different roles. A **permutation witness** locates each linear grade on an original alphabet. A **support bound** limits which characters of disjoint coordinate cycles can occur on certain large classical factors. The latter is needed only in the general affine problem. Between the two affine problems we need a comparison of objects at moving positions, where the permissible maps for each pair are already known.

We use the retained size and the section thresholds in [scale](../1_basics/1_model.md#1_basics/1_model::def::scale) and [cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts).

---

<a id="3_interfaces/6_contracts::def::sizes"></a>`def::sizes` << [1_basics/1_model::def::scale](../1_basics/1_model.md#1_basics/1_model::def::scale), [1_basics/1_model::def::compact](../1_basics/1_model.md#1_basics/1_model::def::compact), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts)

**Definition (Retained domains and numerical parameters).**
Take $x$ sufficiently large in the conventions of [cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts), so the two normalized nonalternating cutoffs satisfy

$$
             0< D_{\rm cut}\gamma^2 < C_{\rm test}\alpha^2\le 1 .
$$

A retained domain has at most $2^{Ak}$ elements, with $A$ fixed. A fixed power or a disjoint union of at most a fixed power of this many domains is allowed by increasing $A$ by a fixed amount. The compact coordinate $C$ belongs to $\mathfrak C(k;A,C_0)$. A second coordinate $L$ has a specified faithful retained action. The actual group is a subgroup $G\le C\times L$ given by joint generators. A further permutation presentation may be used for preimages.

Let $U\ge 2+x+C_0$ bound the order, threshold, support and auxiliary size parameters of the call. These include the inverse proportions in the thresholds, the support bound when required, and the coefficients $b$ of the auxiliary log sizes $bk$. The characteristic of a coefficient space is governed separately by $p\le 2^{Ak}$. For $k\ge x$ even $p^{O(1)}$ is absorbed by $2^{O_A(k^2/x)}$. The explicit length is $I$, including the group presentations and the numerical data. Assume polynomial time order comparisons at the cutoffs as in [cut](../1_basics/10_residual.md#1_basics/10_residual::def::cut). We count deterministic bit operations. The requested bound is

$$
 2^{O_A(k^2/x)}I^{O(1)}
 \qquad\text{for}\qquad k\ge U^{O_A(1)} .
$$

The exponent in the floor may depend on $A$ and is fixed before the choice of $U$. Any additional floor of a compact comparison must be specified separately. In particular $2^{bk}$ with a variable $b$ can be an auxiliary size. It cannot be used as a retained degree by absorbing $b$ into $A$. A retained count of positions is separate from the length of one value at a position.

---

<a id="3_interfaces/6_contracts::def::witness"></a>`def::witness` << [def::sizes](#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::cover](../1_basics/1_model.md#1_basics/1_model::def::cover), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts)

**Definition (Permutation witnesses of a direction).**
The direction $V$ of a genuine affine action is a vector space over $\mathbb F_p$, with $p\le 2^{Ak}$. Its linear module has an explicit invariant flag on a permutation cover $D\to G$ of retained degree with fine kernel. Each successive quotient is explicitly a subquotient of a permutation module for $D$ on a retained alphabet.
The alphabet action, the subquotient and its equivariant identification are supplied. Separate copies and direct sums are allowed by refining the flag. Thus many grades can be used without a single permutation domain enlarged by the total length of the flag.

We also allow the dual presentation, using the orthogonal complement flag and the dot product on a permutation module. The scalar extensions used in proofs are represented by field bases. They preserve the same permutation action on each copy. The linear action of $D$ on $V$ itself factors through the displayed map to $G$. No extra choice of a witness changes an affine offset.

---

<a id="3_interfaces/6_contracts::def::support"></a>`def::support` << [def::sizes](#3_interfaces/6_contracts::def::sizes), [def::witness](#3_interfaces/6_contracts::def::witness), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts), [1_basics/1_model::def::sections](../1_basics/1_model.md#1_basics/1_model::def::sections)

**Definition (Support in an actual restriction).**
Suppose $L$ is medium. In a current subgroup $H\le G$ let $C_H$ be its projection to $C$. Use the least normal subgroup of $C_H$ whose quotient has no nonalternating simple composition factor above the medium cutoff. Call it the heavy residual. 
Use its defining-$p$ part $R_p$ with $P_p=O_p(R_p)$ by [primes](../1_basics/10_residual.md#1_basics/10_residual::lem::primes). Take the natural classical charts of the perfect central product $R_p/P_p$ by [natural](../1_basics/10_residual.md#1_basics/10_residual::lem::natural).
The test is made on the pure copy $(R_p,1)\le H$. To see the inclusion put $K=\{c\in C_H:(c,1)\in H\}$. The quotient $C_H/K$ is an image of the second projection of $H$, hence a section of $L$. It has no factor above the medium cutoff among the nonalternating simple factors. Thus $K$ contains the heavy residual.

For each simple factor of this product take an ordinary or paired natural block initially having at least $d/4$ axes or pairs, where $d$ is the natural dimension of the factor. The chosen axes must accommodate the cycles below and leave the stipulated spare axis or pair. For a block of $h$ axes use the prime-field group $\operatorname{SL}_h(p)$ there, with the contragredient action on the partners when present. On a unitary block the conjugation on the prime entries is trivial.
The block and its maps are chosen on this very factor. Use the natural chart of the current test, including a chart composed with a central projection from a further compact action when this is how the test is made. Leave at least one spare axis or paired axis in the ambient natural space.

For an odd prime $\ell\in\{3,5\}$ different from $p$, take a family of disjoint $\ell$-cycles on its axes, with their partners. There must be more than $b_*$ such cycles, with the nonnegative integer bound $b_*\le U$. Use an elementary abelian group of simultaneous lifts through the $p$-kernel over the specified cycle matrices.
In the linear action on the direction or its dual extend scalars to diagonalize this group. A character has support the number of listed generators on which it is nontrivial. The required bound is $b_*$ for every occurring character. Equivalently, if the listed simultaneous lifts are $e_1,\ldots,e_m$ and $\rho$ is the linear action, then

$$
      \prod_{i\in J}\bigl(\rho(e_i)-1\bigr)=0
      \qquad (J\subseteq\{1,\ldots,m\},\ |J|=b_*+1).
$$

Indeed each character space contributes the product of its scalar differences, and the order of the cycle group is prime to $p$. A list of independently chosen, possibly noncommuting lifts would not give this test.

The block is used in the natural perfect cover before projecting to the central product. The tested permutation matrices give a faithful copy of the cycle group in that product since no nonidentity product is scalar. Use a Sylow $\ell$-subgroup of its preimage to lift simultaneously through $P_p$. A supplied paired image over these same cycle matrices in $\operatorname{SL}_h(p)$ suffices. The true linear action and the natural block action must be read on common elements over the indicated pure copy. Require a $p$-group kernel over the cycle group in this joint image.
Where physical lifts are used one first retains the actual subgroup and the old reference projections. Each test is per factor, with no simultaneous choice of physical lifts across different factors.

This requirement applies on the current affine restrictions used by a call and on the two homogeneous sides. In particular it may be supplied uniformly for all subgroups of the original $G$ on the given direction. No support input is required for factors of another defining characteristic or for a medium compact coordinate.

**Application to returned rows.** For example, let $W$ be an affine direction with offset map $d$. Suppose a normal subgroup $A_0$ acts by translations with image $M_0=d(A_0)$ and write $D_{\rm row}=M_0^\perp\le W^*$. An earlier test on an invariant set of linear forms spanning $E\le D_{\rm row}$ can leave exactly the maps $g$ satisfying $d(g)\in E^\perp$. The translations by $M_0$ are still available. Thus on the remaining group the direction after removing those translations is

$$
             E^\perp/M_0,\qquad (E^\perp/M_0)^*\cong D_{\rm row}/E .
$$

The identification restricts linear forms in $D_{\rm row}$ to $E^\perp$. At a fixed group element $g$ the returned offset is $d(g)+M_0$.

A support bound on the row quotient $D_{\rm row}/E$ suffices for the returned direction, since the characters on the dual are the inverse characters. The test must use the group still acting after the preceding point conditions. A bound on selected lifts in the group before those conditions requires a separate argument to apply here.

---

<a id="3_interfaces/6_contracts::def::comparison"></a>`def::comparison` << [def::sizes](#3_interfaces/6_contracts::def::sizes), [def::witness](#3_interfaces/6_contracts::def::witness), [def::support](#3_interfaces/6_contracts::def::support), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts)

**Definition (Required comparison operations).**
Use the actual group on the two coordinates and an arbitrary allowed subcoset. Each operation must give a complete answer with real preimages, including the two self-comparisons if the cross fails. The size requirement is [sizes](#3_interfaces/6_contracts::def::sizes).

1. **Medium compact coordinate and fine second coordinate.** Assume $C$ medium and $L$ fine. Compare two points for a genuine affine action with [witness](#3_interfaces/6_contracts::def::witness). The offsets on generators may be arbitrary subject to the cocycle law.
2. **Prescribed positions.** Assume $L$ medium, with no additional restriction on the kernel over $C$. A retained position set has an explicit action of $G$. At each position on either side there is one object. A blank may be used as an object with its own type. The complete maps between each pair of objects are supplied as cosets in the group of allowed maps, or as empty sets.
   They have identity, composition and inverse laws and send the indicated position to the indicated position. Find all maps satisfying the prescribed object maps simultaneously.
3. **General compact coordinate and medium second coordinate.** Assume $L$ medium and $\ker(G\to C)$ fine. Compare affine points as in the first operation, now with [support](#3_interfaces/6_contracts::def::support) at the heavy defining factors. No support bound is imposed on the medium factors above the fine cutoff.

In the second operation, complete maps may first be given in an ambient group of the stated form. An allowed subgroup or subcoset then requires restriction to the exact intersections. In all three operations a supplied map between copies of the input can first be used to identify their coordinates.

The order of the operations matters. The first problem uses a position comparison with a fine second coordinate. This gives the medium string calculations needed in the second problem. We use the full second operation for the affine tests in the third problem.
