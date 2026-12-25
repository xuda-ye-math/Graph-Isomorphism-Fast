---
namespace: 4_matrix/17_phases
imports:
  - 16_corrections.md
---

# Phase equations in the actual group

The Fourier step in the compact comparison of [HJ](../references.md#references::ref::HJ) is performed on elementary abelian fibers as in [CL](../references.md#references::ref::CL). A translation moves the entries of a table. On a Fourier coefficient it acts by a scalar, whose exponent can be compared as another corrected table. We first compare coefficients up to such scalars and then recover their exponents. Products of repeated differences keep the number of recorded vectors small when the characteristic grows.<sup>[compression](16_corrections.md#4_matrix/16_corrections::lem::compression)</sup>

---

<a id="4_matrix/17_phases::def::sequencing"></a>`def::sequencing` << [4_matrix/16_corrections::def::table](16_corrections.md#4_matrix/16_corrections::def::table)

**Definition (Sequential comparisons).**
At any stage let $\Gamma r$ be the remaining choices in a common original group. Compare the source after translation by $r$ to the target under $\Gamma$. A successful exact comparison with coset $\Gamma' r'$ updates the choices to $\Gamma' r'r$, keeping $\Gamma'$ as the full stabilizer of the target data processed so far. On failure the cross-comparison is empty. All further comparisons use the actual image of $\Gamma'$ under the same $\rho$, and kernel $\Gamma'\cap N$.

A named bit table is a corrected table with zero correction, taking $0,1$ as values in any one of the allowed prime fields. Multiple bit tables use the same encoding on both sides. A call can work on one current orbit at a time, since the processed positions remain stable under later subgroups. Only unprocessed positions are split into new current orbits.

---

<a id="4_matrix/17_phases::def::transform"></a>`def::transform` << [def::sequencing](#4_matrix/17_phases::def::sequencing), [4_matrix/16_corrections::def::differences](16_corrections.md#4_matrix/16_corrections::def::differences)

**Definition (Fourier data).**
Work with the transitive case of [torsors](16_corrections.md#4_matrix/16_corrections::lem::torsors) after [normalize](16_corrections.md#4_matrix/16_corrections::lem::normalize). For a prime $h$ use the ring

$$
        R_h=\mathbb Q[X]/(1+X+\cdots+X^{h-1}),\qquad \xi_h=[X].
$$

For $s=q$ use $R_q$ with just one generator, and put $j_0=b_q$. For $s\ne q$ use $R_s\otimes_{\mathbb Q} R_q$ with generators in their respective factors, and put $j_0=0$. Use $D_a$ of order $j_0$ from [differences](16_corrections.md#4_matrix/16_corrections::def::differences). For a functional $u$ of $U_\Delta$ set

$$
        H_v(\Delta,a,u)
               =\sum_{x\in U_\Delta}\xi_s^{D_a v(x)}\,\xi_q^{u(x)}
$$

in the chosen coordinates of each fiber. Exponents are read modulo the respective primes. Thus for $s\ne q$ the transform uses the entries themselves. For $s=q$ it uses a difference of order $b_q$ that kills every normalized correction. The rings represent the phases exactly by rational arithmetic.

---

<a id="4_matrix/17_phases::lem::phase"></a>`lem::phase` << [def::transform](#4_matrix/17_phases::def::transform)

**Lemma (Matching the Fourier data).**
The requirement that all values of $H_v$ match under the corrected action reduces exactly to a sequence of corrected table comparisons on positions $(\Delta,a,u)$ or invariant subsets of them. For different characteristics this solves the original table condition. In equal characteristic it imposes equality of all indicated differences as functions.

**Proof.**

1. **Change of variables.** Write a fiber map as $x\mapsto Lx+t$ and put $u'=L^{-\mathsf T}u$. The difference $D_a c_\gamma$ on this fiber is constant, say $C_\gamma$, and is zero for $s=q$ by [normalize](16_corrections.md#4_matrix/16_corrections::lem::normalize) and [compression](16_corrections.md#4_matrix/16_corrections::lem::compression). Since translating by a direction before the map corresponds to translating by its $L$-image after it, substitution gives

   $$
           H_{\gamma\cdot v}(\gamma\Delta,La,u')
                       =\xi_s^{C_\gamma}\xi_q^{u'(t)} H_v(\Delta,a,u).
   $$

   Both exponents obey the additive correction law on these positions. For $C_\gamma$ use the original law if $s\ne q$, while for $s=q$ this exponent vanishes. For the translation term suppose $\beta$ acts first by $x\mapsto L_\beta x+t_\beta$, followed by $\gamma$ with linear part $L_\gamma$ and shift $t_\gamma$. With $u_1=L_\beta^{-\mathsf T}u$ and $u_2=L_\gamma^{-\mathsf T}u_1$, the composite contributes

   $$
        u_2(L_\gamma t_\beta+t_\gamma)=u_1(t_\beta)+u_2(t_\gamma).
   $$

2. **Free phases.** In $R_h$, $1-\xi_h^a$ is invertible for $a\ne0$ modulo $h$, since the two polynomials have no common complex root. This remains true in a tensor product. Thus a nonzero coefficient has free phase action in the single-ring case. In the two-prime case, if a product of phases fixes a nonzero coefficient, raising that product to the $q$-th power forces the $s$-exponent to vanish, and the $s$-th power does the same for the $q$-exponent. No field property of the tensor product is needed.

   Encode each phase orbit by its least coefficient in lexicographic order of the integer coordinates of the power bases. Compare these names as bit tables, using [sequencing](#4_matrix/17_phases::def::sequencing). A completed successful comparison leaves the nonzero support matched and invariant under the remaining target group.

   On that support each coefficient has unique phase exponents relative to the named representative. For example, with two primes and name $A$, there is exactly one pair $(i,j)$ with $H_v=\xi_s^i\xi_q^j A$. Step 1 sends the exponent pair to $(i+C_\gamma,j+u'(t))$. Compare the entries as two corrected tables, translating the source again after the first. The single-prime case uses just one exponent table. Zero coefficients require no exponent comparison. This sequence tests exactly the Fourier requirement.

3. **Inversion.** Multiplying the coefficients by $\xi_q^{-u(y)}$ and summing over all functionals $u$ gives

   $$
           \sum_u H_v(\Delta,a,u)\xi_q^{-u(y)}
                             =q^d\,\xi_s^{D_a v(y)}.
   $$

   For $x\ne y$ the functional values on $x-y$ take each residue equally often and the sum of the $q$-th roots is zero. The exponent on the right is uniquely determined by the free phase property. When $j_0=0$ these are the original adjusted values. Otherwise they are exactly the specified differences as functions. $\blacksquare$

---

<a id="4_matrix/17_phases::lem::lower"></a>`lem::lower` << [def::transform](#4_matrix/17_phases::def::transform)

**Lemma (Descending degree in equal characteristic).**
After successful matching of the Fourier data for $s=q$, at most $b_q$ further corrected tables on positions $(\Delta,a)$ suffice to finish the comparison exactly. Each uses at most $R$ vector entries.

**Proof.**
Keep the common coordinate change already chosen. Translate the source by the representative so far and write

$$
        h(x)=v_{\mathrm s}(x)-v_{\mathrm t}(x),\qquad
        c'_\gamma(x)=v_{\mathrm t}(x)+c_\gamma(x)-v_{\mathrm t}(\gamma x).
$$

Here $v_{\mathrm s}$ and $v_{\mathrm t}$ denote the current source and the fixed target, respectively. Subtracting the target from both tables gives the new correction $c'_\gamma$ and the match equation $h+c'_\gamma=0$. The translated source and the target have matching transforms. The same holds for the target and every translate of the target by the remaining group. Their respective differences are $h(x)$ at $x$ and $c'_\gamma(x)$ at $\gamma x$. By [phase](#4_matrix/17_phases::lem::phase), [compression](16_corrections.md#4_matrix/16_corrections::lem::compression) and affine invariance, all these functions have degree at most $b_q-1$ on each fiber.

For $j=b_q-1,\ldots,0$ suppose all these degrees are at most $j$. Take $D_a$ of order $j$. The values of $D_a h$ and $D_a c'_\gamma$ are constants on the fiber, independent of origins by [compression](16_corrections.md#4_matrix/16_corrections::lem::compression). Use the former as source, zero as target, and the latter as correction. They obey the required law because the action sends directions by the linear part. If the comparison succeeds with representative $\tau$, update $v_{\mathrm s}$ by its current action. Then

$$
             h_{\mathrm{new}}(\tau x)=h(x)+c'_\tau(x),\qquad
             D_a(h+c'_\tau)=0,\qquad D_a c'_\eta=0
$$

for every indicated tuple and every $\eta$ of the returned stabilizer. Thus the degrees decrease to less than $j$ by [compression](16_corrections.md#4_matrix/16_corrections::lem::compression) and affine invariance. At $j=0$ the tuple is empty and the differences are the fiber constants themselves. After this step only zero functions remain. Each test was necessary, and the final equation now holds for every surviving element. This covers even $b_q>d(q-1)$, when the initial high differences all vanish and the descent does the entire comparison. $\blacksquare$

---

<a id="4_matrix/17_phases::lem::count"></a>`lem::count` << [def::transform](#4_matrix/17_phases::def::transform)

**Lemma (Number of tables per fiber).**
Suppose the initial domain in a sequence of recursive calls has size at most $2^T$ and the current fiber size is $q^d\le2^T$. The full reduction in [phase](#4_matrix/17_phases::lem::phase) and [lower](#4_matrix/17_phases::lem::lower) issues at most

$$
                      C_0\big(sq(1+T)+1+b_q\big)
$$

tables, with absolute $C_0$, before splitting into current orbits. Each receives at most $q^{d(R+1)}$ positions from this fiber. Direct arithmetic is polynomial in these counts and in the explicit action sizes, $q,s,H$.

**Proof.**
There are at most $q^{dR}$ tuples of directions at each order and at most $q^d$ functionals. A coefficient or any of its phase multiples is a sum of $q^d$ products of powers. After reducing exponents modulo the primes, only the top power needs expansion into minus the sum of all lower powers. Each summand therefore has coefficients of modulus at most one in a basis of size at most $sq$, also when using the single ring. Signed entries take $O(1+T)$ bits.

A common bound may be used for all fibers in the current transitive call. Testing the at most $sq$ possible phase multiples and comparing the names uses the asserted number of bit tables, followed by at most two exponent tables and $b_q$ further orders. Differences are computable by repeated translation and subtraction on the explicit fibers. The polynomial cost includes the factors $s,q$ themselves and is uniform in the primes. $\blacksquare$
