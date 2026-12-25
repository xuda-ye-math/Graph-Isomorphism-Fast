---
namespace: 7_coefficients/14_generated
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../3_interfaces/1_model.md
  - ../3_interfaces/6_contracts.md
  - ../5_core/13_stars.md
  - ../5_core/4_mixed.md
  - ../6_literal/7_state.md
  - 13_fine.md
---

# Generated fine kernels and medium strings

The generated case of [HJ](../references.md#references::ref::HJ) is where the first affine operation pays for ordinary string transport under a medium group. The order here is important. First handle a fine kernel when a compact action of the quotient is supplied. Only then use the reduction of medium strings to such kernels. Neither calculation assumes the general affine operation or a support estimate from a physical row problem.

---

<a id="7_coefficients/14_generated::thm::generated"></a>`thm::generated` << [3_interfaces/1_model::def::entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry), [3_interfaces/1_model::def::cut](../3_interfaces/1_model.md#3_interfaces/1_model::def::cut), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Theorem (A supplied generated kernel).**
On a faithful retained permutation domain let $K\triangleleft E$ be fine and given by generators. Suppose $E/K$ has a specified faithful retained medium compact action with order coefficient $c$ bounded by a fixed polynomial in $x$. On any supplied retained action of $E$ one can compare strings in any allowed subcoset at the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes) with a polynomial scale floor in $2+x+c$.

**Proof.**

Undo the coset representative and keep the true remaining group $E'$ with kernel $E'\cap K$ on the indicated compact projection. This intersection is found by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). The image of $E'$ in $E/K$ has the stated bounds on the same faithful domain. Its kernel is fine by heredity of the section conditions. This gives the generated input with trivial second coordinate.

Use [medium](../6_literal/7_state.md#6_literal/7_state::cor::medium). At every generated reference the comparison uses the current permitted group itself as its envelope. In the notation of [system](../3_interfaces/1_model.md#3_interfaces/1_model::def::system) this gives $\Gamma^\circ=\Gamma$, $B=A_0$ and $T=V$, with $B$ taken on the entire shared map. Here $T,V$ are the envelope and actual kernels over the top, while $B,A_0$ are their respective kernels on the shared movement. Thus there is no discrepancy of two translation images to be supplied from earlier references. The equality $B=A_0$ still allows a nontrivial linear action.
The quotient by the actual translations of $A_0$ in the cited comparison is used only at a grade on which its linear action is trivial. The other grades are compared by the stated group and incidence calculations there. In particular an earlier normalization is preserved by using the actual attained kernel on every restart.

The affine call required there is [fine](13_fine.md#7_coefficients/13_fine::cor::fine). The first projection is a subgroup of the supplied medium compact group. The additional actions at fixed positions form a fine second projection on retained alphabets.
The prescribed tables in this generated computation use [occupied](../5_core/4_mixed.md#5_core/4_mixed::thm::occupied) with that fine second projection, so the width term on each retained test is $O_A(k^2/x)$ as in [fine](13_fine.md#7_coefficients/13_fine::cor::fine). Thus the generated comparison has its required operations, with no use of ordinary medium strings or of general compact-by-medium positions.

The retained degrees and the count and auxiliary sizes of the generated calls are those of [medium](../6_literal/7_state.md#6_literal/7_state::cor::medium). A log overhead polynomial in $2+x+c$ times $k\log(2+k)$ is absorbed in $O_A(k^2/x)$ at a sufficiently large polynomial floor. The fixed costs of the completed calls add over the traversal, whose log size is included in that overhead.
The answer remains on $E'$ with the full real preimages. Restore the original representative by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer), including independent self-comparisons. $\blacksquare$

---

<a id="7_coefficients/14_generated::thm::strings"></a>`thm::strings` << [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [5_core/13_stars::def::terminals](../5_core/13_stars.md#5_core/13_stars::def::terminals), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Theorem (Ordinary medium strings).**
A medium group given on a faithful retained domain admits full string comparison on every specified retained action and, for any two such groups, full intersection of their cosets on a common retained domain, at the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes) with a polynomial scale floor in $2+x$.

**Proof.**

For string transport start [driver](../5_core/13_stars.md#5_core/13_stars::thm::driver) in generated mode with $u=\gamma=1/x$, reciprocal accuracy $s=x$ and both $E$ and $K$ equal to the given medium group. After undoing an allowed representative one can use its subgroup in the same way. The initial top is trivial. Each promoted compact action is an image of an actual subgroup of the starting group and therefore stays medium.
In every terminal the kernel is fine and the quotient is supplied on a faithful retained domain with log order $O_A(x^4 k^2)$. Hence [generated](#7_coefficients/14_generated::thm::generated) supplies exactly this terminal, including under its allowed cosets.

There are at most $2^{O_A(x^4 k)}$ such calls on inputs of polynomial retained size apart from the original data. Multiplying the cost of one by this count preserves the stated bound at the polynomial floor. The traversal itself has the same bound by [driver](../5_core/13_stars.md#5_core/13_stars::thm::driver). The dependence on the compact coefficient in [generated](#7_coefficients/14_generated::thm::generated) is applied only at the polynomial profile just given.

For an intersection of two cosets take independent copies and use the diagonal relation on the two faithful domains. The direct product of the two groups is medium by the condition on sections. Transport the diagonal to itself under the product coset. Indeed $(g_1,g_2)$ sends $(i,i)$ to $(g_1i,g_2i)$, which lies on the diagonal for every $i$ exactly when $g_1=g_2$. Projecting the successful pairs gives the required intersection.
Lift all kernels as in [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). The square of a retained degree still has the required size. $\blacksquare$
