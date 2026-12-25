---
namespace: 10_horizontal/10_exposure
imports:
  - ../9_flags/14_rows.md
  - 1_obstruction.md
  - 9_affine.md
---

# One abelian exposure

We apply the horizontal argument of [HJ](../references.md#references::ref::HJ) to one [exposure](../9_flags/14_rows.md#9_flags/14_rows::def::exposure). The input consists of actual attainable differences on each star. There are two induction hypotheses of different kinds.

- Locality after fixing the exact current values supplies complete locality on this same source.
- Locality at the same step with a strictly smaller moving count supplies generators for the homogeneous rows<sup>[hereditary](../9_flags/14_rows.md#9_flags/14_rows::thm::hereditary)</sup> on the inherited sources.

The horizontal calculation combines these inputs to handle arbitrary current residues, including relations between fixed copies at one position. The verification that a particular family of sources admits these two reductions is separate.

---

<a id="10_horizontal/10_exposure::def::rate"></a>`def::rate` << [9_flags/14_rows::def::exposure](../9_flags/14_rows.md#9_flags/14_rows::def::exposure)

**Definition (Cost of one exposure).**
For point completion bound $r$, moving bound $m$ and field size $q$, use

$$
 \rho=2r+m,\qquad z=\log_2(2q),
$$

and the logarithmic allowances

$$
 \begin{aligned}
 \Gamma &= C(m+1)(\rho+1)
       \big((\rho+1)z+\log_2(2+\rho+m)\big),\\
 \sigma &= C(m+1)\log_2(2q(m+2)).
 \end{aligned}
$$

The absolute constant $C$ may be increased uniformly. In base-two logarithms $\Gamma$ accounts for the successive horizontal transitions, and $\sigma$ for the degree and floor used on literal positions. An already imposed reserve is denoted by $E_*$. It is measured relative to all frames kept fixed before this exposure.
It includes the stable scalar threshold, all current basis and site requirements, and any lower range where the smaller stars themselves are unavailable. One can still have a locality radius much larger than $E_*$. In that case, between $E_*$ and that radius the small stars remain available. The conclusion about feasibility follows from the full star, and any separate request on a smaller star keeps its own group and relative floor.

---

<a id="10_horizontal/10_exposure::lem::next"></a>`lem::next` << [9_flags/14_rows::def::exposure](../9_flags/14_rows.md#9_flags/14_rows::def::exposure)

**Lemma (How the next step supplies complete locality).**
Suppose that after the exact current values of an abelian exposure are specified, the resulting witness problem on the same inherited source has locality at rank $b$ for its preceding prescription. Suppose also that a witness with these exact current values on any current star restricts to a witness on the next star of the same frame with the induced prescription. Then complete locality holds at $b$ at this exposure.

**Proof.**
Take the given witnesses on the current stars of ranks through $b$ and restrict each of them. This supplies the hypotheses of next-step locality with one common prescribed prefix. The resulting whole-source witness is a witness at the present step with all the exact prescribed values. This argument applies separately to each fixed copy. $\blacksquare$

---

<a id="10_horizontal/10_exposure::thm::one_step"></a>`thm::one_step` << [def::rate](#10_horizontal/10_exposure::def::rate), [9_flags/14_rows::def::exposure](../9_flags/14_rows.md#9_flags/14_rows::def::exposure), [9_flags/14_rows::def::row_condition](../9_flags/14_rows.md#9_flags/14_rows::def::row_condition)

**Theorem (Locality with transported residue conditions).**
Take one abelian exposure. Suppose complete locality holds at rank $b$ and the row condition holds with paired cost $a$ and relative floor $D_0$ on the required stars. Then locality holds for every finite set of independent fixed copies with transported positionwise residue subgroups, permitting separate earlier prescriptions and arbitrary prescribed translates. One sufficient rank $b'$ and the sufficient ambient dimension for the proof are both bounded by

$$
 \left\lceil C2^\Gamma
    \bigl(1+b+r+E_*+2^\sigma(1+a+D_0)\bigr)\right\rceil .
$$

The group, point and row hypotheses are used in the large-ambient case only. There they are required through the ranks of the argument with their stated room, including the support restrictions in the row condition. One may use the displayed common bound and require the hypotheses for all ranks through that bound with sufficient exterior room. Below the large-ambient threshold the full inherited source is itself a star within the allowance.

**Proof.**

1. **Working ranks.** Increase $b$ to at least $r$ if needed, which preserves the complete-locality implication. Increase $D_0$ to at least $n_*+a+4$ as in [cost](9_affine.md#10_horizontal/9_affine::def::cost). For the first-homology input take

   $$
   R=\max(b+a,r+2),\qquad j=1.
   $$

   With these choices [positive_transfer](9_affine.md#10_horizontal/9_affine::thm::positive_transfer) needs a cutoff and ambient dimension at most

   $$
   \big[C_2(3+m+\rho)(C_2q)^{C_2(\rho+1)}\big]^{C_2(m+1)(\rho+1)}
                 (R+P_0),
   $$

   using $P_0$ from [cost](9_affine.md#10_horizontal/9_affine::def::cost). The base-two logarithm of the first factor is

   $$
    C_2(m+1)(\rho+1)
       \left(\log_2\big(C_2(3+m+\rho)\big)
             +C_2(\rho+1)\log_2(C_2q)\right)
       \le \Gamma
   $$

   after increasing the absolute constant. Also

   $$
   R+P_0\le C_3\bigl(1+b+r+E_*+2^\sigma(1+a+D_0)\bigr).
   $$

   Here the right side may use the original $b,D_0$ because the increases were additive and $\sigma$ covers the separate degree and floor for the first-list system. The same estimate permits all exterior room for [compatibility](1_obstruction.md#10_horizontal/1_obstruction::thm::compatibility). Choose $b'$ at the common bound, increasing $C$ once to include this room.

2. **Small ambient.** If $\dim_E V\le b'$, the full frame lies among the hypothesis stars. By the definition of an exposure this is the whole inherited source with every earlier constraint and its original witness test. Its witness gives the conclusion directly. This case gives no row generation assertion at a small scalar.

3. **Residual rows.** Otherwise fix the prescriptions and suppose every star through $b'$ has a witness. Choose the common references in the specified translates. Each position has a star of rank through $b$, so a reference requiring a local earlier origin can use such a witness. Use [residual](../9_flags/14_rows.md#9_flags/14_rows::lem::residual) to obtain $R_\eta=(A_\eta^\perp)^*$ and the restricted groups $D_X^{\mathrm{res}}$ for the copies. They inherit all the homogeneous row conditions and point actions. The group $G$ and the position grades stay unchanged. These are precisely the data of [active](1_obstruction.md#10_horizontal/1_obstruction::def::active).

   The given witnesses determine compatible characters $\chi_X$ on the residual rows. Apply [positive_transfer](9_affine.md#10_horizontal/9_affine::thm::positive_transfer) to the homogeneous data and [compatibility](1_obstruction.md#10_horizontal/1_obstruction::thm::compatibility) to the characters. For any rows $d_X\in D_X^{\mathrm{res}}$ through rank $b$ this gives

   $$
        \sum_X\operatorname{ext}_{Y_X}d_X=0
                    \quad\Longrightarrow\quad
        \sum_X\chi_X(d_X)=0 .
   $$

   By part 3 of [residual](../9_flags/14_rows.md#9_flags/14_rows::lem::residual), one exact current prescription at the given residues has witnesses through $b$. Complete locality independently in each copy gives the desired whole-source witnesses. Necessity follows by restriction. $\blacksquare$

---

<a id="10_horizontal/10_exposure::cor::update"></a>`cor::update` << [def::rate](#10_horizontal/10_exposure::def::rate), [9_flags/14_rows::def::inheritance](../9_flags/14_rows.md#9_flags/14_rows::def::inheritance), [9_flags/14_rows::def::exposure](../9_flags/14_rows.md#9_flags/14_rows::def::exposure)

**Corollary (A recurrence with linear dependence on earlier allowances).**
On a family with the stated inheritance, let $u\le m$ bound the current maximum moving count. Suppose complete locality is available at rank $b$ with ambient floor $L_{\rm comp}$. At every strictly smaller count $w<u$ on this same exposure suppose fixed-copy locality is available on the inherited sources at rank $b_w$ with floor $L_w$. Define

$$
 B=\max\left(1+E_*+r,\ 1+b+L_{\rm comp},\
            \max_{0\le w<u}(1+b_w+L_w)\right),
$$

with the last maximum zero if empty. Then one can take the current rank and floor both at most

$$
 C_4\,2^{\Gamma+\sigma}(1+u)B ,
$$

where $C_4$ includes the fixed relative room margins. All large-ambient hypotheses need hold only over these working ranks. The same conclusion is valid using the complete-locality input supplied by [next](#10_horizontal/10_exposure::lem::next).

**Proof.**
Use [hereditary](../9_flags/14_rows.md#9_flags/14_rows::thm::hereditary) first. Its paired cost and relative floor satisfy

$$
 a_u=1+\sum_{w<u} b_w,\qquad
 D_u=C_5(1+E_*+a_u+\max_{w<u}L_w),
 \qquad 1+a_u+D_u\le C_6(1+u)B .
$$

Here $u$ counts the possible smaller moving counts, and each $b_w$ is at most $B$. These quantities were obtained without using locality at the current count. Apply [one_step](#10_horizontal/10_exposure::thm::one_step) with $a_u,D_u$ and absorb $L_{\rm comp}$ in the same bound. Below the combined floor the full star again suffices for locality. $\blacksquare$

---

<a id="10_horizontal/10_exposure::cor::total_output"></a>`cor::total_output` << [9_flags/14_rows::def::exposure](../9_flags/14_rows.md#9_flags/14_rows::def::exposure), [9_flags/14_rows::def::row_condition](../9_flags/14_rows.md#9_flags/14_rows::def::row_condition)

**Corollary (Returning to the total row group).**
Let locality hold at rank $b'$ for the homogeneous earlier prescription and every allowed current prescription. Let $U$ be the actual total homogeneous group. If the raw rows on stars through $b'$ satisfy the row condition with $a,D_0$ and $\dim V\ge b'+D_0$, then for every current fixed copy set $I$ and transported $A_y\le (V_y^*)^I$ the group

$$
 (U^\perp)^I\cap\bigoplus_{y\in Y} A_y
$$

is generated by terms fixed individually in all positions and values by one perfect subgroup per term over the scalar off a paired frame of rank at most $b'+a$. The result passes through the allowed positionwise operations. For an assertion inside a prescribed smaller operating group, the hypotheses must be supplied in that group on its own inherited source.

**Proof.**
By [dual_generation](../9_flags/14_rows.md#9_flags/14_rows::lem::dual_generation) the displayed group is the sum of the extended constrained row groups on the small stars. At each such star the full complementary scalar has at least $D_0$ axes. Use the row condition there with $B=\pi^{-1}S_X$, the full preimage of the complementary scalar. It gives at most $a$ additional axes in the complement of $X$ for each term. Extending by zero does not add occupied positions. 

For successive local operations first concatenate the copies and pull back all constraints to inputs at each position on the whole source as in [derived](../9_flags/14_rows.md#9_flags/14_rows::lem::derived). Apply the argument to these transported subgroups before mapping the resulting generators to the outputs. Support restriction need not distribute over a sum of groups. $\blacksquare$
