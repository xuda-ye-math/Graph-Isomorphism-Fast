---
namespace: 7_coefficients/13_fine
imports:
  - ../1_basics/1_model.md
  - ../1_basics/6_primitive.md
  - ../3_interfaces/6_contracts.md
  - ../5_core/4_mixed.md
  - 12_ascent.md
---

# The affine comparison used before medium strings

The first affine operation of [HJ](../references.md#references::ref::HJ) has a fine second coordinate. Its prescribed-position calls therefore fit the mixed width estimate already available for that coordinate. This lets us solve it before we have a string comparison for arbitrary medium groups.

---

<a id="7_coefficients/13_fine::cor::fine"></a>`cor::fine` << [3_interfaces/6_contracts::def::comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts)

**Corollary (Medium compact and fine second coordinate).**
The first operation of [comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison) is available at the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes).

**Proof.**

Apply [positions](12_ascent.md#7_coefficients/12_ascent::thm::positions). Every second projection in its prescribed-position calls is fine, so its [mixed](../1_basics/6_primitive.md#1_basics/6_primitive::def::mixed) width satisfies

$$
             h=O(1+\eta k+\sqrt{D_{\rm cut}}\,k/x)=O(k/x)
$$

at the polynomial floor. The first summand involving $\eta$ accounts for alternating factors and the square-root term uses the log-order bound on the others. Apply [occupied](../5_core/4_mixed.md#5_core/4_mixed::thm::occupied) to the complete tables with reciprocal accuracy $s=x$. Their retained degree parameter $n_0$ has $\log n_0=O_A(k)$, so the log cost outside the input polynomial is

$$
                    k^2/s+O(h\log n_0)=O_A(k^2/x).
$$

The polynomial number of calls and the retained domain factors preserve the bound. The only compact projections used in a pair equation are medium with a fine kernel over the incoming compact coordinate, so no heavy support hypothesis enters. $\blacksquare$
