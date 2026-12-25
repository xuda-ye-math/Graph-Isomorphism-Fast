---
namespace: 12_paths/12_entry
imports:
  - ../11_return/10_dispatch.md
  - ../11_return/1_sizes.md
  - ../11_return/5_measured.md
  - ../11_return/8_stars.md
  - ../11_return/9_ordered.md
  - ../6_literal/8_field.md
  - ../9_flags/14_rows.md
  - 10_addresses.md
  - 11_recovery.md
  - 1_model.md
  - 2_schedule.md
  - 4_differences.md
  - 5_conditional.md
  - 6_visibility.md
  - 7_locality.md
  - 8_rates.md
  - 9_components.md
---

# Returning the row bound to the field calculation

We put the physical and abstract results together. The row input for the field operation of [HJ](../references.md#references::ref::HJ) concerns a whole original displacement family, with the sense of support fixed before the row argument.

---

<a id="12_paths/12_entry::lem::reserve"></a>`lem::reserve` << [12_paths/8_rates::def::scale](8_rates.md#12_paths/8_rates::def::scale), [12_paths/7_locality::def::radii](7_locality.md#12_paths/7_locality::def::radii), [11_return/10_dispatch::def::charge](../11_return/10_dispatch.md#11_return/10_dispatch::def::charge)

**Lemma (The independent allowance actually used).**
At the physical comparisons of the row input we may use $E_0=0$ in [scale](8_rates.md#12_paths/8_rates::def::scale), taking $E$ to be the ceiling of the lower bound in [radii](7_locality.md#12_paths/7_locality::def::radii). This assertion concerns the radius of the physical row calculation. It does not decrease the size of the explicit input or the admission floor $D_{\rm in}$.

**Proof.**

At the start use each original output position on its full measured orbit with its own coefficient, by [outside](9_components.md#12_paths/9_components::lem::outside). At other stages use the actual positions of [scheduled](5_conditional.md#12_paths/5_conditional::lem::scheduled). Their marks and coefficients meet the stated bounds by [mark](6_visibility.md#12_paths/6_visibility::lem::mark) and [action](6_visibility.md#12_paths/6_visibility::lem::action). In particular the support dimensions and moving counts in [step](7_locality.md#12_paths/7_locality::lem::step) depend on one position at a time. This step already permits arbitrary numbers of positions and copies, and takes its extra room from $E$.

The other requirements at a block are as follows.

* For the scalar to act trivially on the lists of names it suffices to reserve $E_{\rm site}$ by [support](5_conditional.md#12_paths/5_conditional::def::support). This uses the logarithm of a bound on one prerequisite list.
* At a free step use [free](4_differences.md#12_paths/4_differences::lem::free) with no new rank requirement. At a completed endpoint use the absolute $l$ of [length](11_recovery.md#12_paths/11_recovery::def::length) and the rank bound $lr$ of [old](6_visibility.md#12_paths/6_visibility::lem::old) when $\dim Z\ge E_{\rm site}+(l-1)r$. Both the stable threshold and this last rank are covered in $E$. Below this dimension the locality allowance includes the full star.
* Each step to a child uses $e_{\rm short}$ and the additional label spaces by [child](6_visibility.md#12_paths/6_visibility::lem::child). The estimate for all the new labels at that particular child is exactly part 2 of [labels](10_addresses.md#12_paths/10_addresses::lem::labels), with no additive initial term.

These are all the cases of [local](7_locality.md#12_paths/7_locality::thm::local). In particular the independent numerical populations of [initial](../11_return/10_dispatch.md#11_return/10_dispatch::lem::initial) can be carried as extra room if desired. The actual radius bound above uses none of them. $\blacksquare$

---

<a id="12_paths/12_entry::rem::prime"></a>`rem::prime` << [11_return/5_measured::def::query](../11_return/5_measured.md#11_return/5_measured::def::query), [11_return/10_dispatch::def::charge](../11_return/10_dispatch.md#11_return/10_dispatch::def::charge)

**Remark (Prime support and a field measurement).**
Each row request takes place in the measured field. This also covers $q=p$. A restriction to a smaller block uses the point grades already measured in that field. In the finer test of [restriction](../11_return/5_measured.md#11_return/5_measured::lem::restriction), expansion of a given set of field columns and forms in a prime basis uses $O_A(fM)$ prime axes with $q=p^f$. It constructs a supported subgroup inside the scalar preserving those columns and forms.

The return in [width](../11_return/8_stars.md#11_return/8_stars::lem::width) uses the very same cycle matrices over the prime and the measured fields. The ordered return in [ordered](../11_return/9_ordered.md#11_return/9_ordered::thm::ordered) keeps the widths of the earlier comparisons by a maximum. These steps use no additional row request on an arbitrary prime block. The algorithm of [local](../11_return/10_dispatch.md#11_return/10_dispatch::lem::local) enumerates words and uses the actual translation generators, projections and annihilators.

This distinction matters for the exponent. If one were to include every binary matrix of $a^2$ rows and $a$ columns for $a=\lfloor x^{3/2}\rfloor$ as a separate initial rank requirement, its population would have logarithm $\Theta(x^{9/2})$. The argument in [reserve](#12_paths/12_entry::lem::reserve) avoids that requirement.

---

<a id="12_paths/12_entry::thm::rows"></a>`thm::rows` << [12_paths/9_components::def::actual](9_components.md#12_paths/9_components::def::actual), [11_return/10_dispatch::def::charge](../11_return/10_dispatch.md#11_return/10_dispatch::def::charge), [11_return/10_dispatch::def::budget](../11_return/10_dispatch.md#11_return/10_dispatch::def::budget)

**Theorem (The row estimate at a producing comparison).**
Take the earlier lengths of [budget](../11_return/10_dispatch.md#11_return/10_dispatch::def::budget), and use a sufficiently large common $c_*$ in the trial floor. Then every producing comparison $v$ satisfies the row input of [charge](../11_return/10_dispatch.md#11_return/10_dispatch::def::charge), on both homogeneous sides and in all its prescribed compatible measurements. Write $s=s(v)$ and $\Delta_c=s(c)-s$. Then $\Delta_c\ge1$ for every contributing $c$, and

$$
 \log(2+a_v)\le
 \max\left(\{C_A x^4\}\ \cup\
    \left\{\log(2+B_{s(c)})+C_A(1+\Delta_c)Y_x:
              c\in\mathcal C_v\right\}\right).
$$

For a single measurement over $\mathbb F_q$ the two terms $C_A x^4$ and $C_A(1+\Delta_c)Y_x$ may be replaced, respectively, by $C_A x^4/\sqrt z$ and $C_A(1+\Delta_c)Y(q)$ for $z=\log(2q)$ and $Y(q)=x^{7/2}/\sqrt z$. The floor in the row query is $D_0=D_{\rm in}$. The constant $C_A$ does not depend on the two length constants or on $c_*$.

**Proof.**

1. **On the whole measured system.** Take a paired block $W$ of rank at least $D_{\rm in}$ and an arbitrary subgroup $H'$ in [query](../11_return/5_measured.md#11_return/5_measured::def::query). Use the minimal $H_1$ of [actual](9_components.md#12_paths/9_components::def::actual). Fix a copy set and transported subgroups at the requested positions. They are transported under $H_1$ too. The initial system uses all the summands $\mathcal N_i$ on the orbit set, including those that might disappear after application of a local map or imposition of a local constraint. No conditions have yet been used to remove any original slot.
2. **Realization.** The group and output requirements in parts 1 and 3 of [entrance](1_model.md#12_paths/1_model::def::entrance) follow from [outside](9_components.md#12_paths/9_components::lem::outside). The tree required in part 2 is supplied by [tree](9_components.md#12_paths/9_components::lem::tree) with the older zero equations of [affine](9_components.md#12_paths/9_components::lem::affine) and the separate comparisons of [other](9_components.md#12_paths/9_components::lem::other).
   The height and actual block hypotheses are [physical_action](10_addresses.md#12_paths/10_addresses::lem::physical_action), [conditional](10_addresses.md#12_paths/10_addresses::lem::conditional) and [labels](10_addresses.md#12_paths/10_addresses::lem::labels). The full readings are [qualify](10_addresses.md#12_paths/10_addresses::lem::qualify). Use the fixed length of [length](11_recovery.md#12_paths/11_recovery::def::length) and the recognition conclusion [recognize](11_recovery.md#12_paths/11_recovery::thm::recognize). Thus [root](2_schedule.md#12_paths/2_schedule::lem::root) identifies the joint output of the witnesses with $d(K_0)$ and [outside](9_components.md#12_paths/9_components::lem::outside) identifies its annihilator with the requested measured row space.
3. **Numerical inputs.** At a later measurement keep the original pre-merge system at $v$ and use its earlier lengths. At each absolute depth $d$ take precisely the families $\mathcal C_d$ of [labels](10_addresses.md#12_paths/10_addresses::lem::labels). Their union is $\mathcal C_v$ in [charge](../11_return/10_dispatch.md#11_return/10_dispatch::def::charge). For each of their members put $B(c)=B_{s(c)}$. From the trial lengths and $H_*=O_A(\sqrt x)$ we have $\log(2+B(c))\le C_B x^4$, where $C_B$ may depend on the two trial constants and the height bound. We use this coefficient only to choose the rank floor.

   By the same label lemma, these choices satisfy [scale](8_rates.md#12_paths/8_rates::def::scale) and every occurrence satisfies $d\le C_A(1+\Delta_c)$. This bound refers to the original producer $v$, including for a stationary quotient measured on behalf of some later affine test.
   Use $E_0=0$ by [reserve](#12_paths/12_entry::lem::reserve). The common high-rank conditions required in these statements hold by [margins](../11_return/1_sizes.md#11_return/1_sizes::lem::margins), increasing $c_*$ after fixing the length constants.
4. **One term at a time.** Apply [allowance](8_rates.md#12_paths/8_rates::thm::allowance). This gives generators in the constrained copies of the whole measured row space, each with one perfect fixing subgroup inside $H_1\le H'$ as required. Local images and restrictions are permitted by [derived](../9_flags/14_rows.md#9_flags/14_rows::lem::derived).
   In [depth](8_rates.md#12_paths/8_rates::lem::depth) apply $d\le C_A(1+\Delta_c)$ to the term for this very $c$ before taking the maximum. Since $E_0=0$ and $1+d_*=O_A(\sqrt x)$, the independent term is $O_A(1+(1+d_*)Y(q))=O_A(x^4/\sqrt z)$ in the logarithm. This gives the single-field estimate. Use $z\ge1$ and $Y(q)\le Y_x$ to pass to the common estimate. The proof uses no width of the ordered return on $D/D'$ to bound this row space. Its constants are independent of the particular field, block, operating subgroup, copy count and support conditions. This establishes the uniform maximum in the claim. $\blacksquare$

---

<a id="12_paths/12_entry::cor::operation"></a>`cor::operation` << [6_literal/8_field::def::field_output](../6_literal/8_field.md#6_literal/8_field::def::field_output), [11_return/10_dispatch::def::budget](../11_return/10_dispatch.md#11_return/10_dispatch::def::budget)

**Corollary (Field operation with the installed lengths).**
At the literal entrances the field operation holds with

$$
 \ell_s=A_0^{\rm len} x^4
               +A_1^{\rm len}(H_*-s)Y_x,\qquad B_s=2^{\ell_s}
$$

for $Y_x=\lceil\sqrt{x^7}\rceil$ and suitable fixed constants. In particular $\log(2+B_0)=O_A(x^4)$.

**Proof.**

Use [rows](#12_paths/12_entry::thm::rows) to discharge the input of [field_output](../11_return/10_dispatch.md#11_return/10_dispatch::thm::field_output). The constants can be chosen in the order in [install](../11_return/10_dispatch.md#11_return/10_dispatch::lem::install). The independent term fits in $A_0^{\rm len} x^4$. On a chain

$$
        s(v_0)<s(v_1)<\cdots<s(v_j)\le H_*
$$

of complete prescriptions, summing the other increments uses

$$
  \sum_{i=1}^j(1+s(v_i)-s(v_{i-1}))
        =j+s(v_j)-s(v_0)\le2H_*.
$$

Thus a fixed $A_1^{\rm len}$ pays for those increments with $H_*Y_x=O_A(x^4)$. A term of the maximum that uses the independent estimate has no further inherited length. Fix $c_*$ after these constants for the required rank margins.

This argument supplies the field operation on a history with its preceding comparisons already made. Calls to solve the new selected equations and to merge their projections are still the literal algorithm's recursive operations. The row proof has used only their specified **earlier** completed systems. It never calls the field operation to produce a witness for the row calculation itself. $\blacksquare$
