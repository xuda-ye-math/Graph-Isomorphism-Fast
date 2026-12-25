---
namespace: 4_matrix/3_windows
imports:
  - ../1_basics/4_classical.md
  - 2_geometry.md
---

# Small-index subgroups and short actions

This quantitative form of the frame calculation is used inside the compact comparison of [HJ](../references.md#references::ref::HJ). We obtain the frame used by [CL](../references.md#references::ref::CL) from the earlier construction, with constants uniform in $p$. Write $F$ for a field of size $p^f$. The input index bounds a codimension over $\mathbb F_p$. We want to delete few dimensions over $F$ and keep every elementary transformation on a complement. The factor $f$ in this conversion comes from a rank calculation on rectangular matrix spaces.

---

<a id="4_matrix/3_windows::lem::rectangle"></a>`lem::rectangle`

**Lemma (Common zero rectangle).**
Let $\mathcal M$ be an additive subgroup of $\operatorname{Hom}_F(X,Z)$ whose elements all have $F$-rank at most $b$. There are subspaces $X_0\le X$ and $D_0\le Z^*$ of codimension at most $2b$ each such that $\varphi(m x)=0$ for all $\varphi\in D_0$, $x\in X_0$, and $m\in\mathcal M$.

**Proof.**
By [compression](../1_basics/4_classical.md#1_basics/4_classical::lem::compression) there is such an $X_0$ with all $mX_0$ in a common space $Z_0$ of dimension at most $2b$. Take $D_0$ to be its annihilator. $\blacksquare$

---

<a id="4_matrix/3_windows::def::supports"></a>`def::supports` << [4_matrix/2_geometry::def::factors](2_geometry.md#4_matrix/2_geometry::def::factors), [4_matrix/2_geometry::def::roots](2_geometry.md#4_matrix/2_geometry::def::roots)

**Definition (Supported group and frame).**
Write $E\le P$ for the elementary and full groups. In the linear case split the space as a direct sum of two spaces and use the dual splitting on its dual. With a form, take a nondegenerate orthogonal decomposition with the retained part fully hyperbolic. A frame specifies ordered bases of the deleted space, and in the linear case also of its dual summand.

In the even-characteristic alternating case specify in addition a quadratic refinement with the given polar pairing, hyperbolic on the retained space. Such refinements differ by squares of linear forms, because their difference is additive and homogeneous of degree two.

The supported group is the elementary group on the retained space, fixing the deleted space pointwise. For the even-characteristic alternating space take the elementary orthogonal group of the retained refinement. We call the dimension of the deleted space $h$.

---

<a id="4_matrix/3_windows::thm::support"></a>`thm::support` << [def::supports](#4_matrix/3_windows::def::supports)

**Theorem (Small index implies a large supported subgroup).**
Let $H\le E$ and $a=\log_p[E:H]$. If $r=\dim_F X$ is large and $a=o(fr^2)$, then $H$ contains a supported group with

$$
                         h=O(1+a/(fr)).
$$

All constants are absolute, including for varying fields. The conclusion is the stated subgroup containment.

**Proof.**
If $H=E$ keep the full space in linear type and all hyperbolic pairs for a form, using a split refinement for the alternating case in characteristic two. At most two dimensions are lost by [split](2_geometry.md#4_matrix/2_geometry::lem::split).

Otherwise use [natural](2_geometry.md#4_matrix/2_geometry::lem::natural) and [single_frame](../1_basics/4_classical.md#1_basics/4_classical::lem::single_frame). The deleted dimension is $O(\log_{p^f}[E:H]/r)=O(a/(fr))=o(r)$. Thus the frame cannot be a full basis and since $H$ is proper it cannot be empty.

The supported group fixes that frame, including the orientation vector in the exceptional symplectic case by [orientation](../1_basics/4_classical.md#1_basics/4_classical::lem::orientation). Hence it lies in $H$. Keep the refinement there and omit the orientation entry. $\blacksquare$

---

<a id="4_matrix/3_windows::lem::frame"></a>`lem::frame` << [def::supports](#4_matrix/3_windows::def::supports)

**Lemma (Frame stabilizer).**
For a frame with $h=o(r)$, let $R$ be its supported group and let $H$ be the stabilizer of the frame data in any intermediate group $E\le Q\le P$. Then

$$
 R\triangleleft H,\qquad H/R\text{ is abelian},\qquad
 |H/R|\le p^{O(f)},\qquad [Q:R]\le p^{O(fr(1+h))}.
$$

One may use a product of such frames and the simultaneous stabilizer in an intermediate subgroup between the products of the elementary and full groups, multiplying the indicated upper bounds.

**Proof.**
A frame stabilizer acts faithfully on the retained part in its full group and contains its elementary group. This last inclusion also holds for a quadratic refinement inside a symplectic factor because its short roots are symplectic short roots. Apply [elementary](2_geometry.md#4_matrix/2_geometry::lem::elementary) on each retained part. Counting the ordered vectors and dual vectors costs at most $p^{2frh}$ choices, and any refinement argument costs at most $p^{fr}$ more. The simultaneous quotient embeds in the product of the individual abelian quotients. $\blacksquare$
