---
namespace: 13_assembly/2_calls
imports:
  - ../11_return/10_dispatch.md
  - ../12_paths/12_entry.md
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../1_basics/3_kernel.md
  - ../2_alternating/1_ports.md
  - ../3_interfaces/1_model.md
  - ../3_interfaces/4_products.md
  - ../3_interfaces/6_contracts.md
  - ../5_core/13_stars.md
  - ../5_core/6_series.md
  - ../6_literal/10_kernel.md
  - ../6_literal/8_field.md
  - ../7_coefficients/14_generated.md
  - ../7_coefficients/20_cost.md
  - 1_scale.md
---

# Solving the comparison required at small alternating degree

We use the same $k,x$ throughout. The order of the reductions matters because two comparisons have similar terminal descriptions.

* In the generated case the kernel is specified by generators and has the fine bound. This calculation supplies an input to the general comparison of coefficients.
* In the literal case the relations themselves recognize the kernel. This calculation can use the general comparison of coefficients and the field estimates on earlier completed systems.

The outer graph reduction needs just the second case, with trivial quotient at entry. We first check the conversion of its terminal data and then account for both kinds of calls.

---

<a id="13_assembly/2_calls::lem::terminal"></a>`lem::terminal` << [13_assembly/1_scale::def::parameters](1_scale.md#13_assembly/1_scale::def::parameters), [5_core/13_stars::def::terminals](../5_core/13_stars.md#5_core/13_stars::def::terminals), [3_interfaces/1_model::def::entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry), [5_core/6_series::def::state](../5_core/6_series.md#5_core/6_series::def::state)

**Lemma (A literal terminal as an extension input).**
Each literal terminal with a fixed entering coefficient has a literal extension input of bit length $2^{O(k)}$. It has the same solutions and allows conversion of a complete extension answer with compressed generators on $X\sqcup Y$ to the required answer on the original sets in time $2^{O(k)}$.

**Proof.**

1. **Original maps.** Use the specified faithful action of $E$ on $X$ and its kernel $K\triangleleft E$ over the supplied faithful compact action $C=E/K$. Take $L=1$. The log order of $C$ is $O(\rho^{-4}k^2)$ and $K$ is low at $\rho$. If an allowed cross-map is supplied, pull back the target along it and compare both strings on the same $E$-set $Y$. If there is no allowed cross-map, compare each string with itself in its own allowed group.
2. **Decoder relations.** Take disjoint named copies of $X$ and $Y$, with the actual joint action of $E$. Keep all the original defining predicates for $K$ on $X$. Add the graph of each partial decoder, with its actual signature. For example a decoder specified by $K_v\le K_y$ has graph $\{(g v,g y):g\in K\}$. The stabilizer condition makes the value unique. Enumerate the graph as a tuple orbit. Color the remaining tuples of that signature blank. A partial decoder already given by its graph needs only the same completion by blanks.

   Each member of $K$ preserves these predicates. Conversely any sort-preserving permutation satisfying them has restriction some $g\in K$ on $X$. At each $y\in Y$ take a decoder and an input $v$ with output $y$. Its image is forced to have value $g y$ at $g v$ by equivariance. This proves equality with the whole top-identity group. No hypothesis on how $E$ permutes the separate names of decoders is needed. On the transported tuple domains the test of equality of $K$-orbits is $E$-equivariant by [recognition](../1_basics/3_kernel.md#1_basics/3_kernel::lem::recognition).
3. **Size and return.** The arities are bounded by absolute constants including the one extra output per decoder. There are at most $2^{O(k)}$ supplied bits and we need at most one covering decoder per point of $Y$. Tuple powers of $X\sqcup Y$, the additional transported scopes and their orbit tables still use $2^{O(k)}$ bits and work.
   After normalization, the logarithm of each total size divided by $k$ is bounded by a constant. There is no preinstalled list of marks at this entrance. Each individual decoder uses a bounded number of operands, regardless of the number of separate decoder graphs. These bounds meet the initial allowance $2^{x^4}$.

   Give the points of $X$ one common blank and use the specified string on $Y$. All group maps are supplied on the disjoint union and its action restricts faithfully to $X$. Charge compression by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations) to the extension algorithm. Keeping one transporter for each attainable image at each level of a stabilizer chain gives at most $(|X|+|Y|)^2$ generators per list. Restrict a successful map and homogeneous generators to their original domains, and restore a pulled-back target using its given identification. This loses no maps since the action on $Y$ was specified, and no new choices on it have been introduced. $\blacksquare$

---

<a id="13_assembly/2_calls::lem::oracles"></a>`lem::oracles` << [13_assembly/1_scale::def::parameters](1_scale.md#13_assembly/1_scale::def::parameters), [6_literal/10_kernel::def::extension_oracles](../6_literal/10_kernel.md#6_literal/10_kernel::def::extension_oracles), [6_literal/8_field::def::field_output](../6_literal/8_field.md#6_literal/8_field::def::field_output), [3_interfaces/6_contracts::def::comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison)

**Lemma (Inputs to the literal kernel calculation).**
For the literal inputs obtained in [terminal](#13_assembly/2_calls::lem::terminal), the two inputs of [extension_oracles](../6_literal/10_kernel.md#6_literal/10_kernel::def::extension_oracles) are available with a common choice of constants. They use no recursive solution of a new literal extension at the entering scale.

**Proof.**

1. **Comparison of coefficients.** The general cost theorem [cost](../7_coefficients/20_cost.md#7_coefficients/20_cost::thm::cost) supplies the prescribed-position and the general affine comparisons under their actual hypotheses. Its use of [driver](../5_core/13_stars.md#5_core/13_stars::thm::driver) is only the generated reduction in [strings](../7_coefficients/14_generated.md#7_coefficients/14_generated::thm::strings). At $u=\gamma$ the starting group there is medium. The compact parent at its terminal stays medium, and the kernel is fine. Its terminal solver is [generated](../7_coefficients/14_generated.md#7_coefficients/14_generated::thm::generated). That solver uses the fine case before the general affine case. In particular the generated use of the reduction is already paid for in the coefficient bound.

   In a literal calculation the actual positions, preimages and linear witnesses are those checked by [admission](../6_literal/10_kernel.md#6_literal/10_kernel::lem::admission). The fine bound over the compact coordinate in the affine calls follows from $\rho\le\gamma$. The size parameter of [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes) is bounded by a fixed polynomial in $2+x+B_0$ by [complexity](../6_literal/10_kernel.md#6_literal/10_kernel::lem::complexity), leaving the support assertion to the field calculation.
   These size estimates count the work of constructing the calls separately from the charge for solving each one. By [lengths](1_scale.md#13_assembly/1_scale::cor::lengths) and [absorption](1_scale.md#13_assembly/1_scale::lem::absorption) the common floor includes every required power $U^{d_A}$. This pays for all admitted calls, with the stated fixed polynomial in their own explicit bit lengths.
2. **Field input and support.** For the histories preceding a new selection use [operation](../12_paths/12_entry.md#12_paths/12_entry::cor::operation). It supplies [field_output](../6_literal/8_field.md#6_literal/8_field::def::field_output), including the common lifts in the actual restrictions on both sides. In particular the ordered direction with prime-to-characteristic ambiguity is included. For a pure translation one uses the entire selected sublist on a single map. The remaining affine direction is $D_+^\perp/d(A_0)$ by [eliminate](../3_interfaces/4_products.md#3_interfaces/4_products::lem::eliminate). On its dual $D/D_+$ the same lift acts on the submodule $D^\prime/D_+$ and on the quotient $D/D^\prime$.

   Thus the asserted support for the direction, including on the required affine restrictions, is precisely the premise of [support](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::support). The affine procedure does not have to find a witness to the row bound. The actual subsets and their annihilators use the operations of [field_output](../11_return/10_dispatch.md#11_return/10_dispatch::thm::field_output).
3. **Induction.** The field input uses the original observations and the systems of **previously completed** comparisons on a history, before the proposed new zeros. Solving a selected comparison and merging its answer are steps of the surrounding induction in [termination](../6_literal/10_kernel.md#6_literal/10_kernel::lem::termination). At a given step, the hypotheses about previous comparisons in the admission and field statements are supplied by this induction. The retained and numerical bounds are uniform for the initial segments in that same proof. Thus the preceding use of the call count and sizes does not require any as yet unavailable answers. $\blacksquare$

---

<a id="13_assembly/2_calls::prop::directions"></a>`prop::directions` << [13_assembly/1_scale::def::parameters](1_scale.md#13_assembly/1_scale::def::parameters), [5_core/13_stars::def::terminals](../5_core/13_stars.md#5_core/13_stars::def::terminals), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Proposition (Literal comparison with alternating bound).**
At the chosen scale a literal entrance of [terminals](../5_core/13_stars.md#5_core/13_stars::def::terminals) of fixed retained coefficient $A$ has a complete deterministic solution in time $2^{O_A(k^2/x)}$.

**Proof.**

Use [driver](../5_core/13_stars.md#5_core/13_stars::thm::driver) in literal mode with $u=\rho$ and precision $s=x$. Its polynomial floor follows from [absorption](1_scale.md#13_assembly/1_scale::lem::absorption). At a terminal use [terminal](#13_assembly/2_calls::lem::terminal) followed by [kernel](../6_literal/10_kernel.md#6_literal/10_kernel::thm::kernel) with [oracles](#13_assembly/2_calls::lem::oracles). The floor $\log k\ge c_*x^4$ holds by [arithmetic](1_scale.md#13_assembly/1_scale::lem::arithmetic) and the choice in [lengths](1_scale.md#13_assembly/1_scale::cor::lengths). A terminal has cost at most

$$
                    T\le 2^{O_A(k^2/x)}(2^{O_A(k)}+2)^{O(1)}
                      =2^{O_A(k^2/x)} .
$$

Every answer includes both stabilizers and the required original preimages.

The given input length $I$ is at most $2^{Ak}$. The whole reduction therefore takes at most

$$
 \begin{aligned}
   (I+2)^{O(1)}+2^{O_A(\rho^{-4}k)}
            \big(T+2^{k^2/x}\big)
   &\le 2^{O_A(k)}+
        2^{O_A(x^{12} k)+O_A(k^2/x)}\\
   &=2^{O_A(k^2/x)} .
 \end{aligned}
$$

Here $x^{13}=o(k)$. This counts the terminal calls additively over the reduction tree. The preimage and merging rules of [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer) return the claimed complete answer. $\blacksquare$

---

<a id="13_assembly/2_calls::cor::exit"></a>`cor::exit` << [13_assembly/1_scale::def::parameters](1_scale.md#13_assembly/1_scale::def::parameters), [2_alternating/1_ports::def::exits](../2_alternating/1_ports.md#2_alternating/1_ports::def::exits), [2_alternating/1_ports::def::literal](../2_alternating/1_ports.md#2_alternating/1_ports::def::literal)

**Corollary (Discharge of the small-cap request).**
The operation of [exits](../2_alternating/1_ports.md#2_alternating/1_ports::def::exits) is available in deterministic time $2^{O(K^2/x)}$.

**Proof.**

Let $X$ be the full presentation and take $E_0=K_0$ equal to its supplied automorphism group. The defining relations have arity at most seven. The unary string is on $Y=X$ with identity decoder. The group is given on the actual set, and both the number of points and the total bit length are at most $2^k$. Its alternating sections have degrees at most

$$
                Q-1<N^\delta\le 2^{\eta k}.
$$

Thus [directions](#13_assembly/2_calls::prop::directions) applies at a fixed degree coefficient. The bound follows from $k=aK_g=O(K)$. The allowed cross-map, when supplied, is restored after comparison. This gives the required output even if only self-comparisons succeed. $\blacksquare$
