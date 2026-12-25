---
namespace: 7_coefficients/19_singleton
imports:
  - ../3_interfaces/6_contracts.md
  - 12_ascent.md
  - 18_positions.md
---

# A single affine comparison with heavy factors

We can now solve the general affine problem of [HJ](../references.md#references::ref::HJ). The pair calculations take place on actual affine restrictions and use the heavy support hypothesis there. The resulting table comparison takes place on the original permutation coordinates.

---

<a id="7_coefficients/19_singleton::thm::singleton"></a>`thm::singleton` << [3_interfaces/6_contracts::def::comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [3_interfaces/6_contracts::def::support](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::support)

**Theorem (General compact and medium second coordinate).**
Under the stated witness, fine-kernel and heavy support hypotheses the third operation of [comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison) has the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes).

**Proof.**

Use the affine reduction of [positions](12_ascent.md#7_coefficients/12_ascent::thm::positions). The fine kernel supplies the relative line bound used there. The support bound on the heavy factors supplies the fixed-space tests in each pair comparison. The resulting tables have genuine complete pair sets at their actual positions. Their second projections are subgroups of the original medium group. The compact projections act on the original faithful domains.
Thus the prescribed-position algorithm of [positions](18_positions.md#7_coefficients/18_positions::thm::positions) enforces every table in the required allowed group and returns full preimages. Any inner affine comparisons used by the table algorithm have only a medium compact coordinate and a fine second coordinate. This closes the reduction without another call to the present theorem.
The polynomial factors in counts and domain lengths preserve the bound. $\blacksquare$
