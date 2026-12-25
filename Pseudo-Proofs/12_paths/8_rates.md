---
namespace: 12_paths/8_rates
imports:
  - ../10_horizontal/10_exposure.md
  - ../11_return/1_sizes.md
  - 1_model.md
  - 2_schedule.md
  - 3_scope.md
  - 4_differences.md
  - 6_visibility.md
  - 7_locality.md
---

# The logarithmic allowance for one comparison

We estimate the preceding induction before invoking any particular physical comparison. Following [HJ](../references.md#references::ref::HJ), Appendices O.6 and X.9, we charge an earlier ordered selector at its use. Each enters with its own length allowance. The cost of an earlier selector enters where the child using it is selected. Its contribution to the radius at the root passes only through the blocks above this entry. The part independent of all earlier lengths may pass through the entire tree.

---

<a id="12_paths/8_rates::def::scale"></a>`def::scale` << [12_paths/1_model::def::blocks](1_model.md#12_paths/1_model::def::blocks), [12_paths/7_locality::def::radii](7_locality.md#12_paths/7_locality::def::radii), [11_return/1_sizes::def::field](../11_return/1_sizes.md#11_return/1_sizes::def::field)

**Definition (Independent and inherited costs).**
Use a nonnegative integer initial reserve $E_0$ with $\log(2+E_0)=O_A(x^4)$ independent of the installed lengths. Use the ceiling of the lower bound in [radii](7_locality.md#12_paths/7_locality::def::radii) plus $E_0$ for $E$. The admission rank $D_{\rm in}$ of the initial caller is separate.

For each depth $1\le d\le d_*$ let $\mathcal C_d$ index the earlier comparisons whose nonfixed ordered lists require a complete prescription **on entry to that depth**. Write $B(c)$ for the length allowance of such a comparison. Take the union over the possible children at that depth, including every allowed occurrence before restricting the tree. A comparison may occur at several depths. Require the bounds of [blocks](1_model.md#12_paths/1_model::def::blocks) to satisfy

$$
 \begin{aligned}
     L_d&=\max\bigl(\{0\}\cup\{B(c):c\in\mathcal C_d\}\bigr),\\
     \Lambda_d&\le E_0+(2+x)^{C_A}(1+L_d).
 \end{aligned}
$$

The bound applies to **all** additional labels needed together for any one child. For instance a polynomial number of words at a child can be counted by adding their separate costs and using their maximum length in this formula. Different children use the maximum even if at the same depth they have the same bare address. There is no restriction on their number. For the estimates use

$$
       Y(q)=\frac{x^{7/2}}{\sqrt z},\qquad
       z=\log(2q),\qquad Y_x=\lceil\sqrt{x^7}\rceil.
$$

Only $Y_x$ is used to install lengths. We keep $Y(q)$ in the proof to track the contribution from this field.

---

<a id="12_paths/8_rates::lem::block"></a>`lem::block` << [def::scale](#12_paths/8_rates::def::scale), [12_paths/3_scope::def::stages](3_scope.md#12_paths/3_scope::def::stages)

**Lemma (A single block).**
Using uniform bounds $r,m=O_A(w)$ on the positions of all stages, the multiplier from an end radius to the entry of the block is at most $2^{C_A Y(q)}$.

**Proof.**

1. **One recurrence step.** By [margins](../11_return/1_sizes.md#11_return/1_sizes::lem::margins),

   $$
    z=O_A(x),\quad w=O_A(\sqrt{x/z}),\quad
    M=O_A(x/\sqrt z),\quad 1+H=O_A(\sqrt x).
   $$

   In [rate](../10_horizontal/10_exposure.md#10_horizontal/10_exposure::def::rate) use $\rho=2r+m$, the local degree of that calculation. It is unrelated to a group order cutoff in a comparison. Then

   $$
       \log F=O_A(1+\Gamma+\sigma)
             =O_A(w^3 z)
             =O_A(x^{3/2}/\sqrt z).
   $$

   Indeed $w\ge1$, $z\ge2$, $\rho=O_A(w)$ and $\log(2+w)=O(w)$. Thus the two contributions are bounded by $O_A(w^2(wz+w))$ and $O_A(w(z+w))$, respectively. The number of path tests is not a parameter of the one-exposure theorem. The tests determine a subgroup and cosets of current coefficients by [coset](4_differences.md#12_paths/4_differences::lem::coset), with the position bounds of [action](6_visibility.md#12_paths/6_visibility::lem::action).
2. **Number of grades and quotients.** On the original chart the cap is $R=3(l+1)R_0=O_A(M)$ for fixed $l$. Apply [correction](4_differences.md#12_paths/4_differences::lem::correction) with rank difference parameter $t=l w_0=O_A(w)$ from [bounds](2_schedule.md#12_paths/2_schedule::def::bounds). The address and pointer [chains](4_differences.md#12_paths/4_differences::lem::chains) keep the parents used at a single node in one interval of rank difference at most $t'=\max\{l w_0,w_0+2\}\le t+1$ by [step](4_differences.md#12_paths/4_differences::lem::step). The number $g$ of grades instead uses [increment](1_model.md#12_paths/1_model::lem::increment) and [separation](2_schedule.md#12_paths/2_schedule::lem::separation). We obtain

   $$
   \begin{aligned}
     c&=O_A\left((1+M)\big((1+w)z+\log(2+M+j)\big)\right)
                =O_A(x^{3/2}),\\
     g&=1+w_0+j=O_A(1+w+j)=O_A(\sqrt x)
   \end{aligned}
   $$

   with $j=O_A(1+H)$. Indeed $(1+M)(1+w)z=O_A(x^{3/2})$ and $(1+M)\log(2+M+j)=O_A(x^{3/2})$. The correction still uses the full rank bound $R$ for the number of stages in the chart. Its dependence on the height $j$ in this bound for $c$ is logarithmic. The grade in one block uses only the difference from the address bound in that component. Even an occurrence with many older prerequisites stays at this grade, since these prerequisites are occurrences in already processed blocks.
3. **How often a count is spent.** In one grade the movement has one stage and all the map quotients form one sequence. The free choice has no multiplier. The number of factors $F$ in the entire block, allowing an initial output even at the upper bound, is at most

   $$
      (1+m)+g\big((1+m)+(c+m)\big)
              =O_A\big(\sqrt x(1+\sqrt x+x^{3/2})\big)
              =O_A(x^2)
   $$

   by [radii](7_locality.md#12_paths/7_locality::def::radii). In particular the map term is $c+m$. To see the dependence explicitly, with $t'$ quotient stages left the complete-prescription call goes to $t'-1$ with no larger moving count, or leaves the sequence. The smaller-count call retains $t'$ and strictly lowers the count.

   The complete-prescription radius and the sum of the smaller-count radii are both bounded by twice the next lower power of $F$ times the radius after the sequence, by [step](7_locality.md#12_paths/7_locality::lem::step). The common bound $t'+u$ on the remaining number of factors follows from [count](6_visibility.md#12_paths/6_visibility::lem::count). Resetting the count at each successive quotient would lose this estimate. Multiplying the displayed bound by $\log F$ gives $O_A(x^{7/2}/\sqrt z)=O_A(Y(q))$. $\blacksquare$

---

<a id="12_paths/8_rates::lem::depth"></a>`lem::depth` << [def::scale](#12_paths/8_rates::def::scale), [12_paths/7_locality::def::radii](7_locality.md#12_paths/7_locality::def::radii)

**Lemma (Contributions by original entry depth).**
Use $b_{\rm root}=b_{\rm in}(0)$ and $a=2b_{\rm root}$ for the initial paired allowance.

1. There is a constant $C_A$ independent of the earlier lengths and of $c_*$ such that

   $$
       \log(2+a)
          \le \max\Bigl(
          \{ \log(2+E_0)+C_A(d_*+1)Y(q) \}
            \cup
          \{\log(2+B(c))+C_A d Y(q):
                      1\le d\le d_*,\ c\in\mathcal C_d\}
                       \Bigr).
   $$

   In particular one can replace the first entry by $C'_A x^4$ and use $Y_x$ in every other entry.

2. Suppose the current comparison $v$ and each $c$ have integer shared heights $s(v)$ and $s(c)$, with

   $$
         s(c)>s(v),\qquad d\le C_{\rm path}(1+s(c)-s(v))
                       \quad(c\in\mathcal C_d).
   $$

   Then for each such $c$ in either bound replace the coefficient $C_A d$ of $Y(q)$ or $Y_x$ by $2C_A C_{\rm path}(s(c)-s(v))$.

**Proof.**

1. **Expanding the recursion.** The quantities $r,m$, the number of grades, the stable threshold, the ranks of the ordinary marks at the original addresses, $e_{\rm short}$ and $E_{\rm site}$ are bounded by fixed polynomials in $2+x$. Thus $\log(2+E)=O_A(x^4)$. In particular this estimate is independent of every $L_d$. The additional cost at one child is used in [child](6_visibility.md#12_paths/6_visibility::lem::child) only upon entering that child.

   Put $Q=2^{C_1 Y(q)}$ with $C_1$ large enough for [block](#12_paths/8_rates::lem::block). By [end](7_locality.md#12_paths/7_locality::lem::end) and the recurrence of [radii](7_locality.md#12_paths/7_locality::def::radii),

   $$
   \begin{aligned}
       b_{\rm in}(d_*)&\le 2EQ,\\
       b_{\rm in}(d-1)&\le Q\bigl(e_d+b_{\rm in}(d)\bigr)
                    &&(1\le d\le d_*),\\
       b_{\rm root}&\le 2E Q^{d_*+1}
                          +\sum_{d=1}^{d_*} e_d Q^d .
   \end{aligned}
   $$

   Here $b_{\rm in}(d)\ge 2E$ in the second line. A depth with no actual child can still use its numerical bound. In the last line an entering cost at depth $d$ was added to the radius at that depth **after** calculating that radius. It is multiplied only at depths $d-1,\ldots,0$. Descendant restrictions reuse the omission and the resulting subgroup, by [history](6_visibility.md#12_paths/6_visibility::def::history). No label from this entry is required in the site reserve.

   With $P=(2+x)^{C_A}$ from [scale](#12_paths/8_rates::def::scale) we have $e_d\le e_{\rm short}+E_0+P+P L_d$. Consequently

   $$
     b_{\rm root}
       \le (1+2d_*)\max\Bigl(
           \{(2E+e_{\rm short}+E_0+P)Q^{d_*+1}\}
                    \cup\{P L_d Q^d:1\le d\le d_*\}
                         \Bigr).
   $$

   Since $E-E_0$, $e_{\rm short}$ and $P$ have polynomial size in $2+x$, the logarithm of the first term is at most $\log(2+E_0)+O_A(\log(2+x)+(d_*+1)Y(q))$. For each positive second term the logarithm is at most $\log(2+L_d)+O_A(\log(2+x)+dY(q))$. The factor $1+2d_*$ and the inequality $2+a\le4b_{\rm root}$ cost only $O_A(\log(2+x))$ more. Absorb these additions using $Y(q)\gg_A x^3$ by $z=O_A(x)$ and $d\ge1$ for the second terms. This proves the maximum bound, also when $d_*=0$ or all the families are empty.

   Finally $Y(q)\le Y_x$, $d_*=O_A(\sqrt x)$ and $\log(2+E_0)=O_A(x^4)$. These give the uniform bound.

2. **Height condition.** A positive integer height difference $\Delta=s(c)-s(v)$ has $1+\Delta\le 2\Delta$. Apply the stated depth hypothesis separately to each occurrence in the maximum. An occurrence with no greater height cannot be covered by this argument. $\blacksquare$

For a tree of depth two the backward expansion reads

$$
        b_{\rm root}\ \le\ 2E Q^3+e_2 Q^2+e_1 Q .
$$

A long list first used at depth one contributes to $e_1$. On this path its signed spaces have zero projection at depth two, even if the list occurs again in the child index. On another path the same list may first occur at depth two and contribute to $e_2$.

---

<a id="12_paths/8_rates::thm::allowance"></a>`thm::allowance` << [def::scale](#12_paths/8_rates::def::scale), [12_paths/1_model::def::entrance](1_model.md#12_paths/1_model::def::entrance), [12_paths/1_model::def::blocks](1_model.md#12_paths/1_model::def::blocks), [12_paths/1_model::def::readout](1_model.md#12_paths/1_model::def::readout), [12_paths/2_schedule::def::recovery](2_schedule.md#12_paths/2_schedule::def::recovery)

**Theorem (Row conclusion under the physical hypotheses).**
Fix a paired block $W$ of rank $h'\ge D_{\rm in}$ and $H'\le\bar G$ with scalar the special linear group supported on $W$. Take a perfect $H_1\le H'$ with this same scalar. Assume for this choice the data of [entrance](1_model.md#12_paths/1_model::def::entrance), [blocks](1_model.md#12_paths/1_model::def::blocks), [readout](1_model.md#12_paths/1_model::def::readout) and recognition, with the bounds in [scale](#12_paths/8_rates::def::scale) and uniform constants. Suppose $\log(2+B(c))\le C_B x^4$ for all contributing earlier lengths. 

The conclusion of [local](7_locality.md#12_paths/7_locality::thm::local) holds with the paired allowance in [depth](#12_paths/8_rates::lem::depth), provided the common constant $c_*$ is sufficiently large in terms of the fixed presentation and length constants. The length of the current producer need not be assumed to apply the result to it.

**Proof.**

Use the numerical bound in part 1 of [depth](#12_paths/8_rates::lem::depth). Since $d_*=O_A(\sqrt x)$, the new log allowance is at most $(C_B+C'_A)x^4$ for a fixed $C'_A$. Both this estimate and the bounds for the entry frames are independent of $c_*$. Take $c_*$ so large that $a$ and all the $e_d$ are at most $k^{1/10}$ under $\log k\ge c_* x^4$, and use [margins](../11_return/1_sizes.md#11_return/1_sizes::lem::margins) for the original high frames.

At $\dim W\ge D_{\rm in}=\Theta_A(\sqrt k)$ we therefore have the room of [local](7_locality.md#12_paths/7_locality::thm::local) and the original formal cap. All smaller supports use their own relative floors within this same measurement. In particular if a support is too small to make the next entry, the current locality allowance includes the full star. No fresh high-rank admission is needed for such a support. The constraints transported by $H'$ are transported by $H_1$, and every fixing subgroup obtained in $H_1$ lies in $H'$. Thus the bound is uniform over requests for which the hypotheses hold uniformly. $\blacksquare$
