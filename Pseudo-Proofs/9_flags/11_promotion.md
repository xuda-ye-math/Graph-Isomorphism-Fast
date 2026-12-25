---
namespace: 9_flags/11_promotion
imports:
  - ../8_chart/2_literature.md
  - 10_type.md
  - 5_cycles.md
---

# Disjoint rotations and pure degree

This is the rotation test for the supported scalar in [HJ](../references.md#references::ref::HJ). We give the degree and dimension bounds over the actual field $E=\mathbb F_q$ with $q=p^f$, and use $k=\mathbb F_p$. The classification of simple modules is the input recorded in [Steinberg_weights](../8_chart/2_literature.md#8_chart/2_literature::prop::Steinberg_weights).

A product of differences on disjoint planes detects how many tensor slots are needed. The easy direction is [coprime](10_type.md#9_flags/10_type::lem::coprime). For the converse, plane interchanges first bound the number of exceptional entries of a highest weight. Bounding their base-$p$ digits requires information on a matrix coefficient as a function on the finite field.

---

<a id="9_flags/11_promotion::def::probe"></a>`def::probe`

**Definition (Plane probe).**
On a paired plane in the primal space a standard rotation has matrix, in an ordered basis,

$$
 \tau=
 \begin{cases}
 \begin{pmatrix}0&-1\\1&0\end{pmatrix} & p\ne2,\\[4pt]
 \begin{pmatrix}0&1\\1&1\end{pmatrix} & p=2 .
 \end{cases}
$$

It acts dually on the negative sign and fixes the paired complement. It has determinant one and order $4$ or $3$, respectively. On the paired plane it has no nonzero fixed vector in either sign. A family of disjoint probes uses mutually orthogonal paired planes.

Any two ordered families of the same positive size are conjugate under the special linear group. Map their adapted bases. To correct the determinant, on one plane use a commuting matrix of any prescribed determinant $c\ne0$. In even characteristic take a scalar with square $c$. In odd characteristic take $aI+b\tau$, of determinant $a^2+b^2=c$. Such a choice exists since the sets of squares and of $c$ minus squares each have more than $q/2$ elements.

---

<a id="9_flags/11_promotion::lem::minor_degree"></a>`lem::minor_degree`

**Lemma (Prime degree of a product of leading minors).**
Let $0\le a_i<q$ be integers for $1\le i\le b$, and write $s_p(a)$ for the sum of the base-$p$ digits of $a$. The reduced polynomial in prime coordinates uses exponent less than $p$ on each coordinate. On $b$ by $b$ matrices over $E$ consider

$$
 F(X)=\prod_{i=1}^b\det(X_{[i],[i]})^{a_i},
 \qquad [i]=\{1,\ldots,i\}.
$$

The degree of the reduced polynomial of $F$ in $k$-coordinates, with coefficients in $\bar k$, is

$$
 D=\sum_{i=1}^b i\,s_p(a_i).
$$

If $D\ge m\ge1$, some $m$ successive additive differences in rank-one directions are nonzero at some matrix $X_0$. When $a_b>0$ and $m\ge b$, the steps $u_jv_j^\top$ can be chosen so that both the $u_j$ and the $v_j$ span $E^b$.

**Proof.**

1. **The filtered basis.** For one entry $x\in E$, the additive functions $x,x^p,\ldots,x^{p^{f-1}}$ form a $\bar k$-basis of the $k$-linear coordinate functions. They are independent since a nonzero polynomial of degree below $q$ cannot vanish on all of $E$. Their $p$th powers advance cyclically.

   Hence a product of at most $h$ prime coordinates expands into powers $x^a$ with $0\le a<q$ and $s_p(a)\le h$. Replace any $p$ copies of $x^{p^i}$ by one copy of $x^{p^{i+1}}$, returning to $x$ for $i=f-1$. The number of factors decreases at every replacement. The converse follows from the digit expansion. The powers below $q$ form a basis by interpolation. Tensoring over entries gives a filtered basis with weight the sum of the digit sums.

2. **The top term.** Digit expansion of the determinant powers gives degree at most $D$, since each Frobenius power of a matrix entry is an additive linear form. For the reverse bound order raw variables lexicographically by earlier rows and then later columns. The leading monomial of each determinant is its antidiagonal.

   The antidiagonals of the successive leading squares are disjoint. The leading product therefore uses exponent $a_i$ on each of $i$ separate sites for that square. Its exponents are already below $q$. In reducing by $x^q=x$ any altered monomial loses raw total degree. Since the product was homogeneous in raw degree, no altered monomial can cancel the leading one. Its basis weight is $D$.

3. **Extracting differences.** In reduced prime coordinates take a monomial of total degree $D$ with nonzero coefficient. Apply one unit difference for each of its factors, counting repetition. The result is that coefficient times the product of the exponent factorials, nonzero because every reduced exponent is below $p$. A different monomial of at most that degree falls short in at least one coordinate and disappears. Thus the first $m$ differences already give a nonzero function. Each step changes one prime coordinate of one field entry, hence has rank one over $E$.

   If $a_b>0$, the selected degree-$D$ monomial comes from some term of the digit expansion before prime reduction, since any reduction decreases total degree. In this expansion there is a Frobenius power of the full determinant. Each of its terms uses one entry in every row and every column in permutation order. Each entry contributes one prime coordinate at that site. Order these $b$ differences first. Their row and column directions already give two bases. $\blacksquare$

---

<a id="9_flags/11_promotion::lem::rotation_degree"></a>`lem::rotation_degree` << [def::probe](#9_flags/11_promotion::def::probe), [9_flags/10_type::def::field_type](10_type.md#9_flags/10_type::def::field_type)

**Lemma (Promotion to pure degree).**
Let $n\ge2m$, $m\ge1$. If a finite abelian $p$-group module for a finite $p$-cover of $\mathrm{SL}_n(E)$ is killed by the product of the differences of lifts of $m$ disjoint standard rotations, it has pure degree at most $m-1$. It suffices that this product vanish on every absolute simple constituent, with the rotations acting on the scalar. Conversely pure degree at most $d$ gives vanishing for $d+1$ such probes with commuting coprime lifts.

In particular for $n\ge3$ an absolute scalar simple of restricted highest weight $\lambda$ has pure degree at most $m-1$ if and only if

$$
      \sum_{i=1}^{n-1}\min(i,n-i)\, s_p(\lambda_i-\lambda_{i+1}) < m .
$$

Here pure degree for an absolute simple means the slot condition in [field_type](10_type.md#9_flags/10_type::def::field_type).

**Proof.**

1. **Matching weights.** The converse is [coprime](10_type.md#9_flags/10_type::lem::coprime). On an absolute simple given as a subquotient of a tensor it follows directly by expanding slots according to the probe planes. For the forward implication pass to one absolute simple, using [type_rules](10_type.md#9_flags/10_type::lem::type_rules) to discard the normal $p$-kernel. By [probe](#9_flags/11_promotion::def::probe) the product vanishes on every family of $m$ disjoint rotations.

   For $n=2$ we have $m=1$, so the rotation acts trivially. In odd characteristic the signed interchange therefore acts trivially, and in characteristic two the interchange acts as an upper elementary matrix, since the rotation is the interchange times such a matrix. In either case conjugation by the signed interchange fixes the image of the upper elementary group. Thus the lower elementary group has the same image as the upper one. They generate $\mathrm{SL}_2(E)$, so its image is a $p$-group and the simple is trivial.

   Assume $n\ge3$. Take the rational highest weight $\lambda=(\lambda_1,\ldots,\lambda_n)$ in decreasing order, modulo simultaneous translation, with successive differences in $[0,q-1]$. Use a highest vector $v$ and its weight projection $\varphi$ normalized by $\varphi(v)=1$.<sup>[Steinberg_weights](../8_chart/2_literature.md#8_chart/2_literature::prop::Steinberg_weights)</sup>

   If there were $m$ disjoint pairs of axes with unequal entries, use those axes for the probes, with the smaller index first on each plane. In odd characteristic each probe is a signed interchange. In characteristic two it is the interchange times an upper elementary matrix on the right. These upper factors fix $v$ and commute with the other pairs. Expanding the product on $v$ gives nonzero terms in distinct **algebraic** weight spaces indexed by subsets of the interchanges. No two permutations here differ by a common translation of all exponents. This contradicts vanishing.

   The pairs of indices $j,n-m+j$ for $1\le j\le m$ are disjoint. Some such pair therefore has equal entries. By monotonicity at least $n-m+1$ consecutive entries are equal. Subtract the common value. The weight now consists of $b_+$ positive entries, zeros and $b_-$ negative entries, with $b_++b_-\le m-1$.

2. **Using both signs at once.** Put $a_i^+=\lambda_i-\lambda_{i+1}$ for $i\le b_+$ and $a_i^-=\lambda_{n-i}-\lambda_{n+1-i}$ for $i\le b_-$. Write

   $$
   F_\epsilon(X)=\prod_{i=1}^{b_\epsilon}\det(X_{[i],[i]})^{a_i^\epsilon},
   \qquad D_\epsilon=\sum_{i=1}^{b_\epsilon}i\,s_p(a_i^\epsilon).
   $$

   Empty products are one. Since $b_++b_-<m\le n/2$, the numerical sum in the statement is $D_++D_-$. If it is at least $m$, choose integers $m_\epsilon$ of sum $m$ with

   $$
      b_\epsilon\le m_\epsilon\le D_\epsilon .
   $$

   This is possible since $a_{b_\epsilon}^\epsilon>0$ for a nonempty sign. Use $h_\epsilon=2m_\epsilon$ axes in each sign, the first $h_+$ and last $h_-$ axes respectively. In reversed order on the last block, take

   $$
       g=\operatorname{diag}(g_+,1,g_-^{-\top}),
       \qquad g_\epsilon\in\mathrm{SL}_{h_\epsilon}(E),
   $$

   with identity on unused axes and empty blocks omitted.
   The inverse transpose is a group automorphism. The minors formula of [Steinberg_weights](../8_chart/2_literature.md#8_chart/2_literature::prop::Steinberg_weights), split at any zero entry of $\lambda$, gives

   $$
        \varphi(gv)=F_+(g_+)\,F_-(g_-),
   $$

   where $F_\epsilon$ uses only the leading $b_\epsilon$ square. Reversal of both axes of a minor preserves its determinant.

3. **Realizing one block.** Suppress the sign. In a nonempty block write $r=m_\epsilon$, $b=b_\epsilon$, $h=2r$. Use [minor_degree](#9_flags/11_promotion::lem::minor_degree) to choose $X_0$ and $r$ steps $u_jv_j^\top$ with nonzero joint difference of $F_\epsilon$, with both lists spanning. Write $X_0=\sum_j z_j v_j^\top$, possible since the forms span.

   In the $j$th plane let $w_j$ be the first basis vector, so $w_j,(\tau_j-1)w_j$ are a basis. Define $B:E^b\to E^h$ and $A:E^h\to E^b$ by

   $$
      B=\sum_j w_j v_j^\top,\qquad
      A w_j=z_j,\qquad A((\tau_j-1)w_j)=u_j .
   $$

   The two spanning properties make $B$ injective and $A$ onto. Since $b\le r<h$, extend $A$ to the first rows of $g_0$ and $B$ to the first columns of $g_1$ in $\mathrm{SL}_h(E)$, correcting determinants on the added rows and columns. For each subset $I$,

   $$
   \left(g_0\Bigl(\prod_{j\in I}\tau_j\Bigr)g_1\right)_{[b],[b]}
      = A\left(\prod_{j\in I}\tau_j\right)B
      = X_0+\sum_{j\in I}u_jv_j^\top .
   $$

   Hence the alternating sum over $I$ of the values of $F_\epsilon$ is nonzero. An empty block contributes one.

4. **Combining the differences.** Embed the two pairs of matrices from part 3 by part 2 to obtain $G_0,G_1$ on the whole space. Embed the plane rotations by the same rule to obtain $m$ disjoint rotations $\rho_j$. On negative planes the inverse transpose is still a standard rotation in a suitable basis. It is the same matrix for odd $p$ and is conjugate by interchanging the two axes for $p=2$. The family is simultaneously conjugate to the original one even if it uses all axes, by [probe](#9_flags/11_promotion::def::probe).

   Expand

   $$
         \varphi\left(G_0\Bigl(\prod_{j=1}^m(\rho_j-1)\Bigr)G_1v\right).
   $$

   A subset of the full family amounts to an independent subset on each block, and its expansion sign is the product of the two signs. Part 2 therefore makes the result the product of the two nonzero alternating sums from part 3. This contradicts vanishing.

   We have proved $D_++D_-\le m-1$. Use the signed exterior powers of [Steinberg_weights](../8_chart/2_literature.md#8_chart/2_literature::prop::Steinberg_weights) with the same zero entry as cut. Each $i$-th exterior power is a quotient of an $i$-fold tensor power with the same sign and twist. This realizes the simple as a subquotient with $D_++D_-$ slots. For the reverse numerical implication, for any restricted weight take the cut at $\lfloor n/2\rfloor+1$. The same exterior powers then use exactly the numerical sum in the statement, so a sum below $m$ suffices. $\blacksquare$

---

<a id="9_flags/11_promotion::cor::width_degree"></a>`cor::width_degree` << [9_flags/5_cycles::def::width](5_cycles.md#9_flags/5_cycles::def::width), [9_flags/10_type::def::field_type](10_type.md#9_flags/10_type::def::field_type)

**Corollary (Width and pure degree).**
Let $d\ge0$ be an integer and let $c_p$ be the cycle length, $3$ if $p\ne3$ and $5$ otherwise. If $n\ge c_p(d+1)$, a finite abelian $p$-group module under a finite $p$-cover of the scalar has width at most $d$ if and only if it has pure degree at most $d$.

**Proof.**

Pure degree implies the width bound by [coprime](10_type.md#9_flags/10_type::lem::coprime). Conversely take a composition series of each elementary layer over the prime field. Each simple factor has the same width bound by [exact](5_cycles.md#9_flags/5_cycles::lem::exact) and the kernel acts trivially by [type_rules](10_type.md#9_flags/10_type::lem::type_rules). It is thus a finite scalar module.


Take $d+1$ disjoint probe planes and extend them to disjoint blocks of rank $c_p$. Each rotation has determinant one on its block, so [block_ideal](5_cycles.md#9_flags/5_cycles::lem::block_ideal) kills this factor by the product of their differences. By [rotation_degree](#9_flags/11_promotion::lem::rotation_degree) its pure degree is at most $d$. Apply the extension rule through both filtrations. $\blacksquare$
