---
namespace: 13_assembly/3_theorem
imports:
  - ../11_return/10_dispatch.md
  - ../12_paths/12_entry.md
  - ../12_paths/1_model.md
  - ../12_paths/2_schedule.md
  - ../12_paths/4_differences.md
  - ../12_paths/8_rates.md
  - ../1_basics/1_model.md
  - ../1_basics/7_mixed.md
  - ../2_alternating/25_graph.md
  - ../6_literal/9_physical.md
  - ../7_coefficients/1_products.md
  - ../8_chart/19_intervals.md
  - ../8_chart/20_correction.md
  - 1_scale.md
  - 2_calls.md
---

# A deterministic time bound for graph isomorphism

This is the proposed conclusion of the proof. The outline takes the specified companion results of [GI](../references.md#references::ref::GI) as inputs, including binary string transport for the coded tuple colors in [giant](../1_basics/7_mixed.md#1_basics/7_mixed::lem::giant) and the algebraic and coefficient results used in [product](../7_coefficients/1_products.md#7_coefficients/1_products::thm::product). Its use of these inputs does not audit the proofs of the companion paper. The proof here reconstructs the reductions from [HJ](../references.md#references::ref::HJ) that it needs. It does not take the running time in that preprint as an algorithmic hypothesis.

---

<a id="13_assembly/3_theorem::thm::isomorphism"></a>`thm::isomorphism` << [1_basics/1_model::def::scale](../1_basics/1_model.md#1_basics/1_model::def::scale), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport), [13_assembly/1_scale::def::parameters](1_scale.md#13_assembly/1_scale::def::parameters)

**Theorem (Deterministic graph comparison).**
Given two simple undirected graphs of larger order $n$, one can decide whether they are isomorphic, return an isomorphism on success, and give generators of both full automorphism groups in either case. For

$$
                          K=\lceil\log(2n+2)\rceil
$$

the proposed deterministic bit bound is

$$
             2^{O\left(K^2/(\log(2+K))^{1/4}\right)} .
$$

For $n$ tending to infinity this is

$$
                 n^{O\left(\log n/(\log\log n)^{1/4}\right)} .
$$

**Proof.**

First deal with $n<2$ directly. The empty set and a singleton have trivial permutation groups. Equal orders in this range admit one bijection, which preserves adjacency. Unequal orders admit none. For the remaining bounded initial range in [parameters](1_scale.md#13_assembly/1_scale::def::parameters), enumerate the bijections within each input and between inputs of equal order, retaining the adjacency-preserving maps. The accepted self-maps generate the corresponding automorphism groups. All this costs a fixed constant on that range.

On the unbounded range use the original $K$, including for the homogeneous comparisons when the orders differ. The parameter hypotheses of [graph](../2_alternating/25_graph.md#2_alternating/25_graph::thm::graph) follow from [arithmetic](1_scale.md#13_assembly/1_scale::lem::arithmetic). Supply its single comparison operation by [exit](2_calls.md#13_assembly/2_calls::cor::exit). We obtain the stated graph outputs in time $2^{O(K^2/x)}$. Substituting $x=\Theta((\log K)^{1/4})$ gives the first bound. Since $K=\Theta(\log n)$ and $\log K=\Theta(\log\log n)$ for growing $n$, the second expression follows. $\blacksquare$

---

<a id="13_assembly/3_theorem::rem::gain"></a>`rem::gain` << [13_assembly/1_scale::def::parameters](1_scale.md#13_assembly/1_scale::def::parameters), [11_return/10_dispatch::def::budget](../11_return/10_dispatch.md#11_return/10_dispatch::def::budget)

**Remark (Origin of the power).**
Three estimates determine the largest logarithmic allowance.

* The rank estimate [increment](../12_paths/1_model.md#12_paths/1_model::lem::increment) charges only the change from the current address. Thus [separation](../12_paths/2_schedule.md#12_paths/2_schedule::lem::separation) needs $O(\sqrt x)$ grades per block. The addresses and pointers give two [chains](../12_paths/4_differences.md#12_paths/4_differences::lem::chains). At each node they put all required parents in a short interval. The relative rank bound in [meet](../8_chart/19_intervals.md#8_chart/19_intervals::lem::meet) lets us continue a table of words on each branch by [inheritance](../8_chart/20_correction.md#8_chart/20_correction::lem::inheritance), retaining one tuple per test. This gives the $O(x^{3/2})$ threshold in [correction](../12_paths/4_differences.md#12_paths/4_differences::lem::correction).
* By [block](../12_paths/8_rates.md#12_paths/8_rates::lem::block), one block costs $O(x^{7/2})$ in the logarithm. In the sequence of map quotients a complete prescription decreases the remaining length, and a restriction at the same stage decreases the moving count. Both decreases are measured on the same positions.
* The placement lemma [depth](../6_literal/9_physical.md#6_literal/9_physical::lem::depth) puts a word from a producer higher by $\Delta$ within $O(1+\Delta)$ blocks. The radius calculation [depth](../12_paths/8_rates.md#12_paths/8_rates::lem::depth) multiplies its contribution only up to that depth. The rest of the path can still have $O(\sqrt x)$ blocks. It enters by a separate term in [rows](../12_paths/12_entry.md#12_paths/12_entry::thm::rows).

Along a chain of words $\Delta\ge1$ and $\sum\Delta\le H_*=O(\sqrt x)$. Thus the sum of the logarithmic costs of the contributing prefixes is $O(x^4)$. An independent term at the end of the chain also has logarithm $O(x^4)$. The affine directions enter by a maximum, as used in [install](../11_return/10_dispatch.md#11_return/10_dispatch::lem::install). Hence a fixed multiple of $x^4$ suffices as the floor on $\log k$.

The gain over the reference power is $1/4-1/6=1/12$. Using all parents with the same relative grades would cost $O(x^2)$ quotients, $O(x^4)$ per block and $O(x^{9/2})$ on a chain. That calculation would use a base log length of order $x^{9/2}$ and increments of order $x^4$ per unit of height. Taking the largest power of two $x$ with $C_*^2 x^9\le J^2$ would give $x\asymp(\log K)^{2/9}$. The present calculation improves the power by a further $1/36$.
