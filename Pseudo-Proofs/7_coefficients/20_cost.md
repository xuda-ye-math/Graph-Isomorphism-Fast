---
namespace: 7_coefficients/20_cost
imports:
  - ../1_basics/1_model.md
  - ../3_interfaces/6_contracts.md
  - ../5_core/2_retained.md
  - 12_ascent.md
  - 13_fine.md
  - 14_generated.md
  - 18_positions.md
  - 19_singleton.md
  - 1_products.md
  - 5_slots.md
  - 7_heavy.md
  - 8_opposite.md
  - 9_sweeps.md
---

# Uniform cost for coefficient comparisons

We gather the scale requirements for the three operations of [HJ](../references.md#references::ref::HJ). The distinction between an auxiliary list and an individual matrix group is important. We can absorb $U^{O_A(1)}k\log(2+k)$ at a polynomial floor in $U$. A contribution of order $k^2/x$ must already have a coefficient independent of $U$. In particular, a product with many medium factors cannot be charged by the sum of their log orders.

---

<a id="7_coefficients/20_cost::thm::cost"></a>`thm::cost` << [3_interfaces/6_contracts::def::comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [3_interfaces/6_contracts::def::support](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::support), [1_basics/1_model::def::scale](../1_basics/1_model.md#1_basics/1_model::def::scale), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts)

**Theorem (The three coefficient operations).**
For fixed retained degree coefficient $A$ there are constants $d_A,c_A$ and an absolute input exponent $d$ such that the three operations in [comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison) take deterministic bit time

$$
                      2^{c_A k^2/x}(I+2)^d
            \qquad\text{for}\qquad k\ge U^{d_A}.
$$

The hypotheses on the actual projections, witnesses and support in the indicated operations are retained. In particular the estimate for the third operation uses the support bound as a supplied property on the required restrictions. It does not include a procedure to prove such a bound for an arbitrary coefficient system.

**Proof.**

1. **Order of use.** The affine reduction of [positions](12_ascent.md#7_coefficients/12_ascent::thm::positions) constructs pair tables and asks for their simultaneous comparison. The supplied algorithm for those tables depends on the second coordinate. Here is the order in which the calls are discharged.

   | Operation | Inputs already available |
   | --- | --- |
   | First affine comparison by [fine](13_fine.md#7_coefficients/13_fine::cor::fine) | Affine reduction with the fine form of the position test |
   | Generated extensions by [generated](14_generated.md#7_coefficients/14_generated::thm::generated) and then [strings](14_generated.md#7_coefficients/14_generated::thm::strings) | First affine comparison, fine position tests and the reduction to generated extensions |
   | General prescribed tables by [positions](18_positions.md#7_coefficients/18_positions::thm::positions) | Medium strings and first affine comparisons |
   | General affine comparison by [singleton](19_singleton.md#7_coefficients/19_singleton::thm::singleton) | Affine reduction with the general prescribed tables |

   The support hypothesis is only used for the last row. If the affine module is obtained from a returned row quotient, the caller must supply support for the current restricted group, as in [support](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::support). The algorithm does not invoke that caller to solve another row problem.

2. **Original domains.** Every occurrence of a fine width bound uses a retained degree $2^{O_A(k)}$. Its width contribution in the log cost is

   $$
                   O_A((1+\eta k+k/x)k)=O_A(k^2/x).
   $$

   The compact order coefficient in [companion](5_slots.md#7_coefficients/5_slots::lem::companion) is $C_0+O_A(1)$. On each genuine affine quotient the fine cutoff is $\Theta_A(k^2/x^2)$ in log order.
   In particular by [profile](7_heavy.md#7_coefficients/7_heavy::lem::profile) the number $t$ of active medium defining factors is $O_A((1+C_0)x^2)$, their widths are $O_A(k)$ each, and their individual log orders, including the centers of the natural groups, are $O_A(k^2/x)$. The defining factors above the medium cutoff are treated by the separate support argument.
   Their orders are never charged by enumeration.

3. **Local matrix comparison.** In [product](1_products.md#7_coefficients/1_products::thm::product) the one additional projective coordinate costs $2^{O_A(k^2/x)}$ by enumeration. On the joint listed image the remaining log cost beyond input powers is bounded by

   $$
         O_A\left(k^2/x+\sqrt{t+1}\,k^{3/2}+(t+1)k^{15/8}\right).
   $$

   Indeed the ratios of the two additional terms to $k^2/x$ are

   $$
               x\sqrt{t+1}/\sqrt k,\qquad x(t+1)/k^{1/8}.
   $$

   These are bounded at a polynomial floor in $U$ since $t=O_A((1+C_0)x^2)$ and $C_0,x\le U$. This uses the maximum order and total width separately. The regular domains used for individual lists only occur inside this comparison.

4. **Auxiliary sets.** By [span](8_opposite.md#7_coefficients/8_opposite::lem::span), the log counts of the supports, tensor tags and their actual translates, as well as the field representation lengths measured logarithmically, are $U^{O_A(1)}k$ at most. Tensor arity is four. Every linear algebra construction outside the local matrix comparison has a fixed polynomial bound in its explicit sizes.
   In [lists](9_sweeps.md#7_coefficients/9_sweeps::lem::lists) with log list size $bk$ and log-order bound $c k^2$ use $D=\lceil(1+b)(1+c)x\rceil$. The additional exponent from its branching is at most $k^2/x$. An explicitly traversed invariant union has log size at most $(b+D)k$.
   Only an actual permutation image on this union, with its own faithful action, enters [ordinary](../5_core/2_retained.md#5_core/2_retained::thm::ordinary). Its floor is a polynomial in all the numerical coefficients, including the reciprocal accuracy chosen there. The number of nested applications is bounded, so all these coefficients remain polynomial in $U$. For example, within a simple affine comparison, one can encounter first a list of displacements, then one of tensor evaluations and then one of slots for a centralizer. This does not recurse on a new affine direction of the original problem.

5. **Combining the bit costs.** Position tests and their prescribed pairs use fixed powers of the retained degrees. A larger alphabet for a single local symbol or a transitory matrix domain is projected out before the next test at that degree.
   In the generated extension and string calculations the compact coefficients at the generated terminals are polynomial in $x$ and the ordinary traversal contributes at most $U^{O_A(1)}k\log(2+k)$ to the log cost apart from an absolute input polynomial. Each completed call keeps only its compressed answer on the original domains.
   Serial restrictions use those same domains and dimensions, so neither a trial count nor a polynomial in the new presentation is iterated along a chain of completed answers.

   The remaining overhead, including the number of positions, grades and traversal nodes, is thus an input polynomial times $2^{U^{O_A(1)}k\log(2+k)}$. Increasing the polynomial floor absorbs the last exponent into $O_A(k^2/x)$, using $\log(2+k)=O(\sqrt k)$. All factors with a quadratic charge occur at bounded nesting or as leaves summed over these node counts.
   The input exponents are absolute because every retained power is fixed and the repeated calculations use the recompressed initial domains. This proves the assertion. $\blacksquare$
