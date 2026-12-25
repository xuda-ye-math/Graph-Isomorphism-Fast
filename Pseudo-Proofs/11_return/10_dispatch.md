---
namespace: 11_return/10_dispatch
imports:
  - ../1_basics/2_groups.md
  - ../3_interfaces/1_model.md
  - ../3_interfaces/4_products.md
  - ../3_interfaces/6_contracts.md
  - ../6_literal/8_field.md
  - 1_sizes.md
  - 4_system.md
  - 5_measured.md
  - 6_marked.md
  - 7_decorated.md
  - 8_stars.md
  - 9_ordered.md
---

# Predetermined list lengths and the field operation

The field return of [HJ](../references.md#references::ref::HJ) uses two kinds of earlier data. If a still moving list enters an equation, the length of that list contributes at the depth where it is first prescribed. We ask for a bound in terms of the increase in the original shared height up to the comparison that produced it. Earlier affine directions can occur at the same height. Their contribution is bounded by a maximum of widths.

We state the precise row estimate as an input and deduce the field operation from it. The distinction between the two bounds lets us fix every list length before starting the algorithm.

---

<a id="11_return/10_dispatch::def::budget"></a>`def::budget` << [11_return/1_sizes::def::field](1_sizes.md#11_return/1_sizes::def::field), [11_return/1_sizes::def::reserve](1_sizes.md#11_return/1_sizes::def::reserve), [3_interfaces/1_model::def::roles](../3_interfaces/1_model.md#3_interfaces/1_model::def::roles)

**Definition (Installed lengths).**
Fix the original shared height cap $H_*=O_A(\sqrt x)$, including the required stationary padding. Use a common upper bound for all original families in this invocation, on both sides and on their transported choices. For positive integers $A_0^{\rm len},A_1^{\rm len}$ to be fixed below put

$$
 \begin{aligned}
   Y_x&=\lceil\sqrt{x^7}\rceil,\\
   \ell_s&=A_0^{\rm len} x^4
          +A_1^{\rm len}(H_*-s)Y_x,\\
   B_s&=2^{\ell_s},\qquad 0\le s\le H_* .
 \end{aligned}
$$

The superscript distinguishes these constants from original kernels. The parameter $x$ is dyadic. Compute $Y_x$ as the least positive integer whose square is at least $x^7$. Choose the constants before the common floor constant $c_*$.

At original shared height $s$ use all ordered markers of [list](6_marked.md#11_return/6_marked::def::list) through **total** length $B_s$ in the moving case. In the stationary case use the original orbit test of [pin](7_decorated.md#11_return/7_decorated::def::pin). There $B_s$ will bound a width.

---

<a id="11_return/10_dispatch::lem::initial"></a>`lem::initial` << [def::budget](#11_return/10_dispatch::def::budget), [3_interfaces/1_model::def::entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry)

**Lemma (Initial numerical allowances).**
At a literal entrance the following quantities have logarithm $O_A(x^4)$, also after fixed powers, fixed products, sums of $2^{O_A(x^4)}$ such quantities and maxima.

1. The initial size coefficients of the original presentation, the number of height and factor types, the tag group orders along a retained path, and the numbers of their induced tag permutations in fixed charts.
2. Counts of all matrices with $O_A((1+M)^3)$ rows and $O_A(1+M)$ columns over the measured field.
3. A population of at most $b_\circ^{O_A(1+H_*)}$ for $\log(2+b_\circ)=O_A(x^2)$.

These bounds concern initial lists and coefficients. They do not count all members of a bare position orbit as new marks.

**Proof.**

1. **Presentation and tags.**
   The normalized data at the original entrance and the tag permutations satisfy this bound by [supply](../6_literal/8_field.md#6_literal/8_field::lem::supply). There are $O_A(\sqrt x)$ original heights and only polynomially many heavy factors by [outer](6_marked.md#11_return/6_marked::lem::outer). This suffices for their type indices as well.
2. **Small matrices.**
   Use $M=(1+H)w$ at the measured field. The number of entries is $O_A((1+M)^4)$, so the logarithm of the number of matrices is $O_A((1+M)^4\log(2q))=O_A(x^4)$ by [margins](1_sizes.md#11_return/1_sizes::lem::margins). The field in this count is the one defining the actual positions. This also holds when the measured field itself has prime order.
3. **Short paths.**
   The stated log population is $O_A(x^{5/2})$. The closure assertions follow by taking logarithms. The admission rank $D_{\rm in}$ for a fresh test is separate from these allowances. $\blacksquare$

---

<a id="11_return/10_dispatch::def::charge"></a>`def::charge` << [def::budget](#11_return/10_dispatch::def::budget), [11_return/5_measured::def::plane](5_measured.md#11_return/5_measured::def::plane), [11_return/5_measured::def::query](5_measured.md#11_return/5_measured::def::query)

**Definition (Row input for the field operation).**
A **producing comparison** $v$ is the original translation before merging its new subset equations. Write $s=s(v)$ for its original shared height. Use the system at $v$ with its then preceding comparisons. The input is required on both homogeneous sides for each of the following measurements.

* In the moving case use every required original marked measurement.
* In the stationary case include the original augmented measurement for each factor tested and every required later measurement over a compatible high field. Keep the original positions and stars.

For this measurement let $\mathcal C_v$ be the earlier producers whose nonfixed complete words have to be prescribed in this row calculation. This includes a completed suffix with its own exterior at a still open prefix of $c$. The entire raw test of $c$ need not have returned. For each such $c$ put $\Delta_c=s(c)-s(v)$ and use its original length limit $B_{s(c)}$. Require $\Delta_c\ge1$ and [query](5_measured.md#11_return/5_measured::def::query) with $D_0=D_{\rm in}$ and paired allowance $a$ satisfying

$$
 \log(2+a)\ \le\
 \max\left(\{Cx^4\}\ \cup\
   \left\{\log(2+B_{s(c)})+C(1+\Delta_c)Y_x:
            c\in\mathcal C_v\right\}\right).
$$

The allowance $a$ may depend on the measurement. One constant $C=C(A)$ must work for both sides, all producers and all indicated measurements, independently of the installed lengths and of $c_*$. Initial bounds of log size $O_A(x^4)$ enter the first term of this maximum. The second term uses the height difference for the **same producer** as the length in that term. The calculation may use the common trial floor to justify the small fractions of rank required for earlier lengths.

In particular the initial layer of the row problem includes the **complete** joint output of this measurement, even the values already fixed. Returning to the invariant dual uses these same coordinates by [measure](5_measured.md#11_return/5_measured::lem::measure). It costs no further allowance per original output. No width of an ordered affine remainder occurs on the right.

---

<a id="11_return/10_dispatch::lem::install"></a>`lem::install` << [def::budget](#11_return/10_dispatch::def::budget), [def::charge](#11_return/10_dispatch::def::charge), [11_return/1_sizes::def::reserve](1_sizes.md#11_return/1_sizes::def::reserve)

**Lemma (Room for both kinds of return).**
Under the row input, the constants in the installed lengths and then the common floor constant can be fixed so that all the following inequalities hold simultaneously.

1. Every marked sum is valid using all lists through total length $B_s$. Every stationary star quotient has width at most $B_s$ on its full measured action, including on the required fresh measurements.
2. $\log(2+B_0)=O_A(x^4)$ and every fixed polynomial needed in $x,B_0$ is at most $k^{1/10}$ after increasing $c_*$.
3. All fresh rank admissions, supported-rank fractions in the marked construction, rank conditions in the augmented estimate and changes of lift are valid. All ordered widths are at most $B_0$.

**Proof.**

1. **Lists and stationary quotients.**
   We first compare the numerical bounds, checking the rank hypotheses in part 3. The moving case needs total length at most

   $$
       C_A\sum_\nu(1+w_\nu+a_\nu)
          \ \le\ \operatorname{poly}_A(2+x)(1+\max_\nu a_\nu)
   $$

   by [marked](6_marked.md#11_return/6_marked::thm::marked), [outer](6_marked.md#11_return/6_marked::lem::outer) and [margins](1_sizes.md#11_return/1_sizes::lem::margins). Take $a_\nu$ to be the maximum allowance over all measurements for factor $\nu$. In the stationary case [augmented](8_stars.md#11_return/8_stars::thm::augmented) gives width at most $F(1+a)$, with $\log F=O_A(x^{3/2})$.

   In either case the logarithm of the required length or width, rounded up to at least one, is at most

   $$
     \max\left(\{C' x^4\}\ \cup\
        \left\{\ell_{s(c)}+C'(1+\Delta_c)Y_x:c\in\mathcal C_v\right\}\right).
   $$

   Here take the union over the measurements used in the bound at $v$. Indeed $\log(2+B_{s(c)})\le\ell_{s(c)}+2$, and the logarithms of all the extra multipliers are $O_A(x^{3/2}+\log(2+x))$. They fit in the increase from $C$ to $C'$ in **each** term. This uses the linear dependence on $1+a$ in both estimates.

   Choose $A_0^{\rm len}>C'+1$ and $A_1^{\rm len}>2C'+2$. The first term fits in $\ell_s$ at every height. For each remaining term use $\Delta_c\ge1$ to get

   $$
       \ell_s-\ell_{s(c)}
       =A_1^{\rm len}\Delta_c Y_x
       \ge C'(1+\Delta_c)Y_x .
   $$

   Starting at $s=H_*$ with no possible higher producer and descending in $s$ proves the bound for every measurement. A path in the literal system can still extend beyond the occurrence where an old list is prescribed. The input bounds the cost of that longer continuation separately from the contribution of that list.
2. **One size floor.**
   The height cap $H_*=O_A(\sqrt x)$ gives

   $$
       \ell_0=A_0^{\rm len} x^4+A_1^{\rm len} H_* Y_x
                 =O_A(x^4).
   $$

   With these constants fixed, apply part 3 of [margins](1_sizes.md#11_return/1_sizes::lem::margins) to the finitely many needed polynomials. Increase $c_*$ to work for all of them.
3. **Admissions and ordered returns.**
   Now every allowance in part 1 is $o(D_{\rm in})$ and $D_{\rm in}=o(h)$ since $h\gg_A k/x$. The marked omissions leave at least half the near-full rank. For the stationary estimate the same choice gives

   $$
        F(1+a+D_{\rm in})\ \le\ k^{1/10}(1+D_{\rm in})=o(h).
   $$

   The prime cycle and valuation inequalities needed for changing lifts hold by [width](8_stars.md#11_return/8_stars::lem::width) and [archive](9_ordered.md#11_return/9_ordered::lem::archive). This checks the rank hypotheses using only the predetermined lengths.

   Finally [ordered](9_ordered.md#11_return/9_ordered::thm::ordered) bounds each ordered return by the maximum of the applicable stationary bounds. All are at most $B_0$. This induction runs in order of formation of the comparisons. It consumes no height and contributes no term to the row input. $\blacksquare$

---

<a id="11_return/10_dispatch::lem::population"></a>`lem::population` << [def::budget](#11_return/10_dispatch::def::budget), [3_interfaces/1_model::def::entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry), [3_interfaces/4_products::def::child](../3_interfaces/4_products.md#3_interfaces/4_products::def::child)

**Lemma (Local enumeration and copy counts).**
For the field operation use the original retained alphabets and their explicitly supplied auxiliary domains. At a single marked or augmented comparison the index and prefix choices have log count $O_A(k(1+B_s))$, plus the outer log count of [outer](6_marked.md#11_return/6_marked::lem::outer) when used. If an entering auxiliary domain has size at most $2^{b'k}$, a disjoint copy product over these indices has normalized log size

$$
      O_A\bigl(b'+1+B_s\bigr)
$$

before the separately counted outer trials. The same bound holds with a fixed multiplier on the normalized logarithm for a fixed number of simultaneous operand and pair enumerations. The number of indices and the factor by which the entering data are replicated on one chain of same-grade subset calls, including serial processing of the list prefixes, are bounded in the logarithm by

$$
          \operatorname{poly}_A(2+x+B_0)\, k\log(2+k)
$$

apart from the costs of the group and comparison operations on the indicated domains.

**Proof.**

The lists of [marked](6_marked.md#11_return/6_marked::thm::marked) include all prescribed types and prefixes. In general an alphabet of size $2^{Pk}$ permits at most

$$
        (1+u)(2^{Pk}+1)^{1+u}
$$

ordered prefixes through length $u$. Here $u=B_s$ and $P$ is bounded in terms of $A$ alone, using the whole alphabet with its factor and type information. In the stationary case there are $2^{O_A(k)}$ possible bare positions by [rank](../6_literal/8_field.md#6_literal/8_field::lem::rank). Their additional whole maps are carried on their own presentations by [ranks](8_stars.md#11_return/8_stars::lem::ranks).

A disjoint product takes a union of the copied domains and the common data. Its copied part has size at most the number of choices times the largest copied size, giving normalized log size

$$
       \frac1k\log\bigl(2^{O_A(k(1+B_s))}2^{b' k}\bigr)
             =O_A(b'+1+B_s).
$$

A common projection identifies entries in this union. A fixed number of simultaneous operands raises the bound to a fixed power. Keeping the whole reference in [independence](../3_interfaces/4_products.md#3_interfaces/4_products::lem::independence) is compatible with this count.

There are $O_A(x)$ successive nontrivial subset choices by [progress](8_stars.md#11_return/8_stars::lem::progress). Their log counts add along a branch. Each outer log count is at most $\operatorname{poly}_A(x)\log(2+k)$ and each list has at most $1+B_s$ successive prefixes. Even multiplying the full log estimate by this last number leaves a fixed polynomial in $2+x+B_0$ in the final bound.

Writing out the copies also costs a factor polynomial in the explicit length of the entering data. In particular the initial degree $2^{b'k}$ contributes $b'k$ to the log degree bound. Each disjoint product multiplies the largest copied degree by at most the number of indices, with any additional domains counted separately. Calls on shorter shared heights and the solution of each child are separate charges. No auxiliary copy domain is used as a new original retained degree. $\blacksquare$

---

<a id="11_return/10_dispatch::lem::local"></a>`lem::local` << [def::budget](#11_return/10_dispatch::def::budget), [6_literal/8_field::def::entrance](../6_literal/8_field.md#6_literal/8_field::def::entrance), [6_literal/8_field::def::marked](../6_literal/8_field.md#6_literal/8_field::def::marked), [6_literal/8_field::def::augmented](../6_literal/8_field.md#6_literal/8_field::def::augmented)

**Lemma (Local computation of all the row spaces used by the algorithm).**
At one entrance, besides the required comparisons, one can execute the field operation in deterministic time at most

$$
            2^{\operatorname{poly}_A(2+x+B_0) k\log(2+k)}
$$

times a fixed polynomial in the explicit input length. This includes computing the subspaces $D,D'$ and, in a pure translation, $D_+$ at the entrance. The subspaces refer to the original addresses, with separate spaces for each outer branch when used.

**Proof.**

Obtain the top groups and charts of [detector](../6_literal/8_field.md#6_literal/8_field::lem::detector) and [structure](1_sizes.md#11_return/1_sizes::cor::structure). Compute the word or anchor subsets and the necessary representatives by [outer](6_marked.md#11_return/6_marked::lem::outer), [marked](6_marked.md#11_return/6_marked::thm::marked) and [ranks](8_stars.md#11_return/8_stars::lem::ranks). These computations use actual generator images, including the kernels of the indicated maps in the order in which they are defined. The number of choices, including prefixes and outer branches, fits the stated bound by [population](#11_return/10_dispatch::lem::population).

Compute generators of $A_0,B$ on their respective groups by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). In the coprime packet also take the kernel of $m$ on $B$. The relevant translation images are spanned over $\mathbb F_p$ by the displacements of these generators since each restricted displacement is a homomorphism. In a pure translation, for a selected sublist $J$ project the translation image of $B$ to $J$, take its annihilator and extend by zero to obtain $D'[J]$, by [public](4_system.md#11_return/4_system::lem::public).
Use the sum of these subspaces for $D_+$. These calculations require ordinary elimination on matrices with $2^{O_A(k)}$ columns by [rank](../6_literal/8_field.md#6_literal/8_field::lem::rank). One may reduce to a basis after each sum. On each preserving group use basis extension and the supplied generator maps for the action on the corresponding quotient.

Apart from construction of the residual charts, each group calculation is polynomial in the stated covers, alphabets and supplied maps. The chart cost fits the bound above. For successive prefixes use compressed generators on the same covers, the specified disjoint copies and the original matrix spaces. Their sizes satisfy [population](#11_return/10_dispatch::lem::population) for a fixed number of simultaneous operands. This proves the cost for the entire explicit input and tables. The algorithm needs the spaces and the quotient actions. It does not construct the generating terms in the hereditary row conclusion. $\blacksquare$

---

<a id="11_return/10_dispatch::thm::field_output"></a>`thm::field_output` << [def::budget](#11_return/10_dispatch::def::budget), [def::charge](#11_return/10_dispatch::def::charge), [6_literal/8_field::def::field_output](../6_literal/8_field.md#6_literal/8_field::def::field_output), [11_return/9_ordered::def::history](9_ordered.md#11_return/9_ordered::def::history), [3_interfaces/6_contracts::def::support](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::support)

**Theorem (Field operation from the hereditary row input).**
Assume the row input for the indicated producing comparisons. Use the lengths and common floor of [install](#11_return/10_dispatch::lem::install). Then all four requirements of [field_output](../6_literal/8_field.md#6_literal/8_field::def::field_output) hold on the original presentations.

1. At original shared height $s$ the moving case uses all marked lists through total length $B_s$ and the stationary case uses the original stars.
2. The subset comparisons have the required continuations, progress and local costs.
3. At height $s$ the stationary quotient has width at most $B_s$. The ordered and combined returns have support bound $B_0$.
4. These tests use common actual lifts on each required factor, including under the prescribed later affine restrictions.

**Proof.**

1. **Subsets on the original groups.**
   Use [detector](../6_literal/8_field.md#6_literal/8_field::lem::detector) on the attained projection at the coefficient prime $p$, with the compact data of [structure](1_sizes.md#11_return/1_sizes::cor::structure). The top and vertical kernels are those of [public](4_system.md#11_return/4_system::lem::public). If $R=1$, take $D_+=0$ and no field subsets. A heavy defining factor cannot reappear at this cut by [retained](1_sizes.md#11_return/1_sizes::lem::retained). The original affine comparison including the genuine $A_0$ correction still applies.

   In the moving case use [outer](6_marked.md#11_return/6_marked::lem::outer) for both homogeneous calculations and the actual pulled-back cross. In each branch [marked](6_marked.md#11_return/6_marked::thm::marked) gives $D_+=D'$ with the predetermined lists. In the stationary case use the pins of [pin](7_decorated.md#11_return/7_decorated::def::pin) and compute their original stars by [ranks](8_stars.md#11_return/8_stars::lem::ranks).

2. **Continuations and costs.**
   The common value is the entire original shared movement. Keep all private constraints of each pre-zero comparison. One selector uses a single envelope lift on its whole selected sublist. Its existence is required even for an empty sublist. By [eliminate](../3_interfaces/4_products.md#3_interfaces/4_products::lem::eliminate), a true map passes the simultaneous product exactly when its displacement vanishes against $D_+$ on the target. Return all preimages by [returned](../3_interfaces/4_products.md#3_interfaces/4_products::lem::returned).

   The number of nontrivial same-height subset continuations is $O_A(\alpha^{-2})$ by [progress](8_stars.md#11_return/8_stars::lem::progress). Their indexing is bounded in [population](#11_return/10_dispatch::lem::population) and the local space and group computations in [local](#11_return/10_dispatch::lem::local).

3. **Directions.**
   In a pure translation the remaining affine direction is dual to $D/D_+$, with $D$ computed from the original $A_0$. In a prime-to-characteristic packet the separately returned direction is dual to $D/D'$ from the packet's original translation image.

   For a stationary comparison [coverage](7_decorated.md#11_return/7_decorated::thm::coverage) and [augmented](8_stars.md#11_return/8_stars::thm::augmented) give width at most $B_s$ for $D'/D_+$ on the full measured action. This estimate holds on each required later measurement with the same original positions, stars and quotient. For a moving comparison this quotient is zero. Thus [ordered](9_ordered.md#11_return/9_ordered::thm::ordered) bounds the ordered and combined returns by the maximum of the applicable stationary widths, at most $B_0$.

4. **Common lifts.**
   At each actual later restriction choose a defining heavy factor there. Use its field block on its natural chart and the nested prime lift in the genuine preserving preimage, as in [compatible](4_system.md#11_return/4_system::lem::compatible). Each stationary source in its history uses the row input on that original source over the projected field. By [width](8_stars.md#11_return/8_stars::lem::width) and [ordered](9_ordered.md#11_return/9_ordered::thm::ordered) the submodule and quotient in the pure translation sequence

   $$
       0\longrightarrow D'/D_+\longrightarrow D/D_+
          \longrightarrow D/D'\longrightarrow0
   $$

   are tested with the same actual prime lift. For a packet the same choice of actual lift tests only the ordered quotient $D/D'$. In either case the bound on the return persists on the stated subquotients and duals. This gives [support](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::support) per factor on both sides.

   The choices of lifts in the proof place no additional conditions on the allowed maps. Return the permanent zero equations and their lifted answers before restoring and combining any outer branches. $\blacksquare$
