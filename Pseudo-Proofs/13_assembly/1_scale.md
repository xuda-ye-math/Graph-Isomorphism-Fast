---
namespace: 13_assembly/1_scale
imports:
  - ../11_return/10_dispatch.md
  - ../11_return/1_sizes.md
  - ../12_paths/12_entry.md
  - ../1_basics/1_model.md
  - ../1_basics/4_classical.md
  - ../2_alternating/1_ports.md
  - ../3_interfaces/3_paths.md
  - ../3_interfaces/6_contracts.md
  - ../5_core/13_stars.md
  - ../6_literal/10_kernel.md
---

# One choice of scale for every comparison

All levels of the algorithm use parameters of the original pair. A list length can occur in a coefficient in the logarithm of a running time. For that reason we first fix the constants determining the list lengths. We then choose the constant determining the speed.

---

<a id="13_assembly/1_scale::def::parameters"></a>`def::parameters` << [1_basics/1_model::def::scale](../1_basics/1_model.md#1_basics/1_model::def::scale), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts), [2_alternating/1_ports::def::scale](../2_alternating/1_ports.md#2_alternating/1_ports::def::scale), [11_return/10_dispatch::def::budget](../11_return/10_dispatch.md#11_return/10_dispatch::def::budget)

**Definition (Parameters of the comparison).**
For two graphs with larger order $n\ge2$, let

$$
 \begin{aligned}
 K&=\lceil\log(2n+2)\rceil, & N&=4n, &
 K_g&=\lceil\log(N+2)\rceil, & k&=aK_g .
 \end{aligned}
$$

Take the fixed integer $\kappa$ and then the sufficiently large fixed integer $a$ of [scale](../2_alternating/1_ports.md#2_alternating/1_ports::def::scale). This $a$ pads the original scale. The coefficients of retained log degrees elsewhere, also sometimes denoted by $a$, are allowed to be larger fixed constants. Choose an integer $D_{\rm cut}\ge128$ as in [cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts) and an integer $C_{\rm test}>256D_{\rm cut}$.

For $x=2^j$, $j$ a positive integer, use

$$
 \rho=x^{-3},\qquad
 \eta=\delta=\tfrac12 x^{-3},\qquad
 \gamma=x^{-1},\qquad
 \alpha=2^{-\lfloor j/2\rfloor}.
$$

Keep the same parameters in all invocations. In particular a small orbit does not change the denominator in a cut.

Fix the common height comparison and list constants of [budget](../11_return/10_dispatch.md#11_return/10_dispatch::def::budget) for the retained bounds actually used. For a sufficiently large integer $C_*\ge C_{\rm out}$ fixed **after** these constants, put $J=\lfloor\log K\rfloor$. Use the largest $x=2^j$, $j\ge1$, such that

$$
                         C_* x^4\le J .
$$

If the test admits no such $j$ or the resulting $x$ lies below a fixed initial threshold, use exhaustive search on the original graphs.

---

<a id="13_assembly/1_scale::lem::arithmetic"></a>`lem::arithmetic` << [def::parameters](#13_assembly/1_scale::def::parameters)

**Lemma (Size of the common scale).**
On the unbounded range we have

$$
 \begin{gathered}
 K\le K_g\le K+1,\qquad
 C_* x^4\le \log K < 16 C_*x^4+1,\\
 k=\Theta(K),\qquad K\ge 2^{C_{\rm out} x^4},\qquad
 x=\Theta\big((\log K)^{1/4}\big).
 \end{gathered}
$$

All four cutoffs in [cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts) apply. The larger one for medium groups is below $k^2$ at sufficiently large $x$. The parameters and comparisons in [parameters](#13_assembly/1_scale::def::parameters) and the decisions at the group order cutoffs admit deterministic integer implementations.

**Proof.**

The first comparison follows from $2n+2\le4n+2\le2(2n+2)$. The test succeeds at $x$ and fails at $2x$, which gives both inequalities for $\log K$. The remaining growth bounds follow, using $C_*\ge C_{\rm out}\ge1$. The finite branch in the definition thus covers a fixed finite set of graph orders.

By [minimum](../1_basics/4_classical.md#1_basics/4_classical::lem::minimum), $128$ suffices for the nonalternating order to least-index comparison. We have $\eta\le\rho\le\gamma\le\alpha$, $1/x\le\alpha^2\le2/x$ and $\delta\le a\eta$. Thus the cuts have all their required separations for sufficiently large $x$, including $C_{\rm test}\alpha^2<1$.

Compute $J$ by bit length. For the speed test compare the integers $C_* x^4$ and $J$. For a positive integer $m$ and a rational cutoff $r/s$, $s>0$, the comparison $\log m\le r/s$ is $m^s\le 2^r$ for $r\ge0$. For $r<0$ the test fails. Our cut numerators and denominators have size polynomial in $x,k$ by value.

For example, to test $m\le 2^{\eta k}$ compare $m^{2x^3}$ with $2^k$. Find $Q$ as the least positive integer $h$ with $h^{2x^3}\ge N$ by binary search in $[1,N]$. The other ceilings of powers in the outer reduction are treated in [scale](../2_alternating/1_ports.md#2_alternating/1_ports::def::scale). The time for these tests is polynomial in the lengths of the orders and in $k,x$. $\blacksquare$

---

<a id="13_assembly/1_scale::lem::absorption"></a>`lem::absorption` << [def::parameters](#13_assembly/1_scale::def::parameters), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes)

**Lemma (Uniform polynomial floors).**
Suppose there are finitely many fixed cost and admission formulas. Let $b\ge1$ be a common bound with

$$
                      \log(2+b)\le C_b x^4
$$

where $C_b$ is independent of $C_*$. For each formula let $P$ be a fixed polynomial with nonnegative coefficients independent of $C_*$. Write $U_*=2+x+b+\log(2+k)$. Then one can choose $C_*$ so that, simultaneously for all the formulas on the unbounded range,

$$
             P(U_*)\le k^{1/10},\qquad
             xP(U_*)\log(2+k)=o(k).
$$

In particular fixed polynomial admission floors in these quantities and fixed lower bounds on $\log k/x^4$ can be met at once. Costs of log size $P(U_*)k\log(2+k)$ are $o(k^2/x)$.

**Proof.**

Take a fixed polynomial majorant for the finite list, including any powers in the floors. If it has degree $d$, its value is at most

$$
          C\big(1+x^d+(2+b)^d+\log^d(2+k)\big)
$$

for a fixed $C$. By [arithmetic](#13_assembly/1_scale::lem::arithmetic), for $C_*>20(d+1)(1+C_b)$ the third term inside the parentheses is bounded by $k^{1/20}$. The first two terms and the last are $o(k^{1/20})$. Increasing the initial threshold gives the first conclusion. The second follows from $x\le\log k$ and $\log(2+k)=O(\log k)$. Take the maximum with the separately required fixed bounds for $\log k/x^4$.

The finite list here concerns the **formulas**, including the exponents in them. The number of objects to which any one of them is applied can grow. That number enters the time estimate in each algorithm. $\blacksquare$

---

<a id="13_assembly/1_scale::cor::lengths"></a>`cor::lengths` << [def::parameters](#13_assembly/1_scale::def::parameters), [11_return/1_sizes::def::reserve](../11_return/1_sizes.md#11_return/1_sizes::def::reserve), [11_return/10_dispatch::def::budget](../11_return/10_dispatch.md#11_return/10_dispatch::def::budget)

**Corollary (Order of choice of constants).**
At every literal terminal of [terminals](../5_core/13_stars.md#5_core/13_stars::def::terminals) the list length $B_0$ and the support, auxiliary and numerical bounds polynomial in $2+x+B_0$ satisfy the hypotheses of [absorption](#13_assembly/1_scale::lem::absorption) for a common choice of constants.

**Proof.**

The outer entrance conventions are fixed first. By [driver](../5_core/13_stars.md#5_core/13_stars::thm::driver) and [terminals](../5_core/13_stars.md#5_core/13_stars::def::terminals), its literal terminals have a fixed retained degree coefficient and compact log-order coefficient $O(\rho^{-4})=O(x^{12})$. This bound is obtained in the reduction before using a terminal algorithm. The constants for retained alphabets can be chosen for that bound. Inside each literal terminal the path calculation uses $u=\alpha$ as in [termination](../6_literal/10_kernel.md#6_literal/10_kernel::lem::termination), so $1+1/u=O(\sqrt x)$. Take a common original height cap $H_*\le C_H\lceil\sqrt x\rceil$ for these terminals, as allowed by [cost](../3_interfaces/3_paths.md#3_interfaces/3_paths::lem::cost). The terminal algorithms may use the same upper cap at different entrances.

With these fixed conventions, [operation](../12_paths/12_entry.md#12_paths/12_entry::cor::operation) and [install](../11_return/10_dispatch.md#11_return/10_dispatch::lem::install) choose the two length constants independently of the subsequent admission constant $c_*$. Thus

$$
 \log(2+B_0)\le 2+
 A_0^{\rm len} x^4
       +A_1^{\rm len} C_H\lceil\sqrt x\rceil\lceil\sqrt{x^7}\rceil
 \le C_b x^4
$$

with $C_b$ independent of $C_*$. The bounds likewise hold for all smaller installed lengths within the invocation. Use [absorption](#13_assembly/1_scale::lem::absorption) with $b$ the maximum of these $B_0$ and take $C_*\ge\max(c_*,C_{\rm out})$. This installs all the stated estimates. $\blacksquare$
