---
namespace: 5_core/2_retained
imports:
  - ../1_basics/10_residual.md
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../1_basics/6_primitive.md
  - ../1_basics/7_mixed.md
  - ../4_matrix/20_matrix.md
  - 1_residual.md
---

# Ordinary comparison in a compact group

We apply the simultaneous residual construction of [HJ](../references.md#references::ref::HJ) and the uniform matrix comparison above. There are two costs. The induced action **on** the residual orbits is handled by mixed width. A comparison **inside** one residual orbit is handled by the matrix method, even when the current allowed group has already been restricted. The polynomial threshold allows the degrees of the faithful action and of the actual string to have different bounds.

---

<a id="5_core/2_retained::def::budget"></a>`def::budget` << [1_basics/1_model::def::compact](../1_basics/1_model.md#1_basics/1_model::def::compact), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Definition (Compact comparison budget).**
Let $A,B,C,s\ge1$, with $s$ the requested reciprocal accuracy. A group $G$ is given faithfully in $\mathfrak C(k;A,C)$ and additionally acts on a position set $\Omega$ with $|\Omega|\le 2^{Bk}$. The problem is complete string transport on $\Omega$ in the given group. An allowed subcoset is included by working with its subgroup and translating once. Extra permutation covers mapping onto the given group are allowed whenever the specified position action factors through it.

Put $U=2+A+B+C+s$. The target time is $2^{k^2/s}(I+2)^{O(1)}$ for $k\ge U^d$ with $d$ and the input exponent absolute. The threshold can be increased by an absolute power when combining a bounded number of applications with parameters polynomial in $U$. We may round $A,B,C,s$ up to integers first. This multiplies $U$ by at most two and only tightens the requested time bound.

---

<a id="5_core/2_retained::lem::block"></a>`lem::block` << [def::budget](#5_core/2_retained::def::budget), [5_core/1_residual::def::residual](1_residual.md#5_core/1_residual::def::residual)

**Lemma (A whole residual orbit).**
Take the residual data at cutoff $\theta k^2$ with $\theta^{-1}$ polynomial in $U$ of fixed absolute degree. On every orbit $\Delta=R_{\mathrm{all}} z$ one can compare arbitrary strings under every subgroup of its stabilizer in time

$$
             2^{\,U^{O(1)} k^{\,2-1/256}}(I+2)^{O(1)}
$$

for $k\ge U^{d_2}$ with a sufficiently large absolute $d_2$. The estimate is uniform over the allowed subgroup and uses the residual data of the original $G$.

**Proof.**
A singleton is immediate. Otherwise the full block stabilizer $G_0$ contains $R_{\mathrm{all}}$. For an allowed subgroup $H\le G_0$ try all attained images of $z$, at most $2^{Bk}$ choices. If $u\in H$ is a representative for one such image, its whole fiber is $uJ$ with $J=H_z$. Pull the target back by $u$ to leave a comparison in $J$.

Form $J\cap G_{\mathrm{in}}$ by a normalized intersection with the group from [inner](1_residual.md#5_core/1_residual::lem::inner). Try its actual cosets in $J$, with index at most $2^{a^{O(1)}\log(2+k)}$ for $a=2+A+C+\theta^{-1}$. For a representative $v\in J$ the allowed maps in this branch are

$$
                    uv(J\cap G_{\mathrm{in}}).
$$

Pull the target back once more by $v$. No element of $R_{\mathrm{all}}$ is assumed to remain available in the current allowed group.

For $J\cap G_{\mathrm{in}}$ use the cover of [anchor](1_residual.md#5_core/1_residual::thm::anchor) with $B_0=B$. Apply [strings](../4_matrix/20_matrix.md#4_matrix/20_matrix::thm::strings) to the resulting input with $M=\lceil(a+B)^{d_1}k\rceil$. Its size is at most $2^{U^{O(1)}k}(I+2)^{O(1)}$. The strings are precisely the given strings because the action of the cover factors through the actual allowed subgroup.

Project all successful answers to that subgroup and restore the coset representatives. The success set is exactly the original transporter by surjectivity. Combine by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer), including both self-comparisons separately. The log costs just given, including all trials and preprocessing, are within the stated bound. $\blacksquare$

---

<a id="5_core/2_retained::thm::ordinary"></a>`thm::ordinary` << [def::budget](#5_core/2_retained::def::budget)

**Theorem (Polynomial parameter floor).**
The compact comparison budget is attained, with the full preimage on every specified cover.

**Proof.**

1. **Initial cutoff.** Compute the residual of the original faithful action by [residual](../1_basics/10_residual.md#1_basics/10_residual::thm::residual) at cutoff $\theta=U^{-d_3}$, for an absolute $d_3$ to be fixed. The induced group on the $R_{\mathrm{all}}$-orbits in $\Omega$ is a quotient of $G/R_{\mathrm{all}}$. Its mixed width satisfies

   $$
                    h\le c_1\big(1+\sqrt{\theta}\,k+\log(2+Ck^2)\big)
   $$

   for an absolute $c_1$. Indeed a nonalternating simple composition factor below cutoff has order at most $2^{\theta k^2}$ and an alternating one has degree $O(1+C k^2)$ by its order. Apply [heredity](../1_basics/6_primitive.md#1_basics/6_primitive::lem::heredity). This bound involves neither the number nor the dimensions of the later matrix factors.

2. **Boundary.** Use [boundary](../1_basics/7_mixed.md#1_basics/7_mixed::cor::boundary) on the supplied physical partition into these orbits. The terminal at any subgroup of a block stabilizer is exactly [block](#5_core/2_retained::lem::block). A request on a clipped set invariant under that subgroup can be padded on the original full block with the same fresh blank on both sides after the target is pulled back by its witness. This retains the full restriction kernel. If the residual is trivial all blocks are singletons.

   On any supplied cover use the actual subgroup image and lift by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). The log time, apart from a polynomial factor in the input, is bounded by

   $$
       c_2(1+B) k \big(1+\sqrt\theta\,k+\log(2+C k^2)\big)
                        + U^{O(1)} k^{2-1/256}
   $$

   where $c_2$ is absolute and independent of $d_3$. The terminal bound enters once, multiplied by the cost of the boundary calculation. The polynomial in the second term can depend on $d_3$, which is fixed before its degree is used.

3. **Numerics.** Choose $d_3$ large enough that $c_2(1+B)\sqrt\theta\le1/(4s)$ for all $U$. This fixes the degree of the polynomial in $U$ multiplying $k^{2-1/256}$ before we choose the floor exponent $d$. After raising the floor to meet the residual and matrix hypotheses, divide the remaining two terms by $k^2/s$. For some absolute $d_4$ their sum is at most

   $$
         U^{d_4}(k^{-1/2}+k^{-1/256}),
   $$

   using $\log(2+k)=O(k^{1/2})$ and $C\le U\le k$. Increasing $d$ makes this at most $3/4$ for every $k\ge U^d$. This gives the promised time with absolute input exponent. $\blacksquare$

---

<a id="5_core/2_retained::cor::diagonal"></a>`cor::diagonal` << [def::budget](#5_core/2_retained::def::budget)

**Corollary (Compact coset intersection).**
Two cosets on a common domain of log size at most $Bk$, each given by a group in $\mathfrak C(k;A,C)$ with its prescribed action there, can be intersected on that action with all original preimages in the compact comparison budget, after increasing the absolute threshold exponent. The groups need not generate a compact group together.

**Proof.**
Use their independent direct product on disjoint faithful actions, of coefficient at most $A+1$ and log-order coefficient $2C$. On the square of the common domain compare the equality relation, using the two coset representatives to pull back the required target relation. Preservation says exactly that the two induced maps are equal. This is ordinary string transport with degree coefficient $2B$ by [ordinary](#5_core/2_retained::thm::ordinary). Project to either group and use [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer) for the complete answer. $\blacksquare$
