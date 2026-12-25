---
namespace: 4_matrix/14_cells
imports:
  - 10_growth.md
  - 13_density.md
  - 8_spans.md
  - 9_graphs.md
---

# Forcing a geometric target

The final refinement argument for the compact comparison of [HJ](../references.md#references::ref::HJ) uses correlations in finite vector spaces, following [CL](../references.md#references::ref::CL). Suppose all earlier tests fail to produce an object. We must then show that every extension outside the ordinary span is colored just by its pairings and prescribed form values. Otherwise a color of relative density at most one half could be intersected with a translate to approximately square this density. Iterating would contradict the outside cell bound. The estimates are uniform in the characteristic. Probability is used to prove existence, without generating random samples in the algorithm.

---

<a id="4_matrix/14_cells::def::slice"></a>`def::slice` << [4_matrix/13_density::def::spectra](13_density.md#4_matrix/13_density::def::spectra)

**Definition (One-variable geometry).**
Assume joint stability with all the marks of [medians](9_graphs.md#4_matrix/9_graphs::def::medians) and [spectra](13_density.md#4_matrix/13_density::def::spectra), ordinary spans through length $t_0$, the outside cell lower bound of [intermediate](13_density.md#4_matrix/13_density::lem::intermediate) on both sides, and no successful quadratic test. In a direction $X_i$ write $p=p_i$, $K=K_i$, $N=p^{m_i}$.

For $|b|\le t_0/5$ a geometry class $G\subseteq X_i$ prescribes the pairings against the tuple, as well as the quadratic value or Hermitian norm when specified. A general linear direction uses only the pairings against its dual. Include the points inside $S_b^i$ satisfying these readings.

For a nonempty union $A$ of outside cells contained in $G$ set

$$
              \delta=|A|/|G|,\qquad F=1_A-\delta\,1_G.
$$

Use normalized averages, $\zeta=\exp(2\pi\mathrm i/p)$ and $\operatorname{Tr}=\operatorname{Tr}_{K/\mathbb F_p}$. For a self-paired direction and $\lambda\in K$ use the bilinear form

$$
                  C_\lambda(a,x)=\operatorname{Tr}(\lambda B(a,x)).
$$

For a general linear direction use just $C_0=0$.

---

<a id="4_matrix/14_cells::lem::correlation"></a>`lem::correlation` << [def::slice](#4_matrix/14_cells::def::slice)

**Lemma (Correlation estimate).**
For either $(L_1,L_2)=(F,1_A)$ or $(\delta 1_G,F)$ the function

$$
         T_\lambda(a)=\mathbb E_x L_1(x)L_2(x+a)\zeta^{C_\lambda(a,x)}
$$

has root mean square over $a$ at most $p^{-80J}$.

**Proof.**

1. **Small Fourier coefficients.** We have $|G|\ge|A|\ge Np^{-J}$ by the outside cell bound, hence $\delta\ge p^{-J}$. A prime-field character represented in the paired span is constant on $G$ by ordinary spans and the specified pairings. The corresponding coefficient of $F$ vanishes since $F$ has mean zero.

   For other characters each outside cell has normalized Fourier coefficient of modulus less than $p^{-100J}$ by [spectra](13_density.md#4_matrix/13_density::lem::spectra). The class $G$ is a union of cells, of which at most $p^J$ are outside. Its points in the span have normalized mass at most $p^{Dt_0-m_i}$. Thus all coefficients of $F$ have modulus at most $p^{-90J}$.

   On an unrefined symplectic direction of characteristic two the same bound applies to $F$ multiplied by $(-1)^{\operatorname{Tr}(\lambda Q)}$ for any refinement $Q$ and $\lambda\ne0$. Indeed all linear characters multiplying this phase are realized by changing the refinement as in [spectra](13_density.md#4_matrix/13_density::lem::spectra). No cell passed the corresponding test. Summing over the same cells and bounding the inside mass gives the assertion.

2. **Symmetric twists.** If $C=C_\lambda$ is the polar form of a prime-field quadratic function $q$, put $\varphi=\zeta^q$. Since $q(x+a)-q(x)=q(a)+C(a,x)$, we obtain the ordinary correlation

   $$
           \varphi(a) T_\lambda(a)
                =\mathbb E_x(\varphi^{-1}L_1)(x)(\varphi L_2)(x+a).
   $$

   Its normalized Fourier coefficients are products of the two coefficients at opposite frequencies, by substituting $y=x+a$. By Parseval the root mean square is at most the largest Fourier modulus of $\varphi^{\pm1}F$ since the other factor has norm at most one.

   For zero twist take $q=0$, and for a specified quadratic form take $q=\operatorname{Tr}(\lambda Q)$. In a Hermitian direction with $\lambda$ in the fixed field $K_0$, use $q(x)=\operatorname{Tr}_{K_0/\mathbb F_p}(\lambda B(x,x))$. Its polar form is $C$ by transitivity of trace. These phases are constant on $G$, giving the required bound from step 1. In the unrefined symplectic case in characteristic two use any refinement and the second bound of step 1.

3. **Nonsymmetric twists.** In every remaining case $C-C^{\mathsf T}$ is nondegenerate. For an alternating form in odd characteristic the multiplier in the trace becomes $2\lambda\ne0$. For a Hermitian form it becomes $\lambda-\bar\lambda\ne0$. In each case use nondegeneracy of the field trace pairing. On the complex vector spaces of functions take the matrix and unitary operators

   $$
   \begin{aligned}
          R_{a,x}&=N^{-1}L_2(x+a)\zeta^{C(a,x)},\\
          (U_t f)(x)&=\zeta^{-C(t,x)} f(x+t),\\
          (V_t g)(a)&=\zeta^{-C(a-t,t)} g(a-t).
   \end{aligned}
   $$

   The substitution $y=x+t$ gives the intertwining relation $R U_t=V_t R$. Indeed $x+a=y+(a-t)$ and the phase exponent becomes

   $$
            C(a,x)-C(t,x)=C(a-t,y)-C(a-t,t).
   $$

   Thus $R^*R$ commutes with all $U_t$. On its top eigenspace $W$ each $U_s$ restricts to an invertible operator and

   $$
                 U_t U_s U_t^{-1}=\zeta^{C(t,s)-C(s,t)} U_s.
   $$

   These characters in $t$ are distinct by nondegeneracy. Conjugating a linear relation and averaging against each character separately shows the $N$ restrictions are linearly independent. These restrictions lie in $\operatorname{End}(W)$, so $(\dim W)^2\ge N$. Since every matrix entry of $R$ has modulus at most $1/N$,

   $$
            \sqrt N\,\|R\|_{\mathrm{op}}^2
                \le (\dim W)\|R\|_{\mathrm{op}}^2
                \le \operatorname{tr}(R^*R)\le1 .
   $$

   This bounds the operator norm by $N^{-1/4}$. The same norm bound holds with uniform probability on both function spaces. Applying $R$ to $L_1$ proves the claim since $m_i/4>80J$. $\blacksquare$

---

<a id="4_matrix/14_cells::lem::unique"></a>`lem::unique` << [def::slice](#4_matrix/14_cells::def::slice)

**Lemma (One outside color).**
For $|b|\le t_0/10$ each geometry class contains at most one outside cell.

**Proof.**

1. **Start with density at most one half.** Otherwise take the smaller of two distinct outside cells in a class as $A$. We will maintain a nonempty union of outside cells in a geometry class, with $p^{-J}\le\delta\le1/2$, adjoining one entry per step. At a shift $a$ require $x,x+a\in G$, and in the self-paired case also prescribe $B(a,x)=v$.

   Denote the resulting set by $G_{a,v}$, omitting $v$ for a general linear direction. A nonempty such set is exactly a geometry class over $b,a$. Indeed the new pairing and the previous readings determine the pairings and any specified value for $x+a$ by polarization.

2. **One dense slice with small error.** The mean over $a$ of $|G\cap(G-a)|/N$ is $(|G|/N)^2\ge p^{-2J}$. A fraction at least $p^{-2J}/2$ of shifts therefore have intersection fraction at least $p^{-2J}/2$. Discard shifts in $S_b^i$ and those with $|T_\lambda(a)|>p^{-10J}$ for either function pair and any multiplier. By [correlation](#4_matrix/14_cells::lem::correlation) the discarded fraction is at most

   $$
                p^{Dt_0-m_i}+2 p^{D-140J}=o(p^{-2J}).
   $$

   At a remaining good shift choose a largest slice. Then $|G_{a,v}|/N\ge p^{-2J-D}/2$ since $|K|\le p^D$.

   The error in replacing the intersection for $A$ by $\delta^2$ times the intersection for $G$ is controlled by

   $$
   \begin{aligned}
      1_A(x)1_A(x+a)-\delta^2 1_G(x)1_G(x+a)
           &= F(x)1_A(x+a)+\delta 1_G(x)F(x+a).
   \end{aligned}
   $$

   For the additional pairing constraint multiply by the average over $\lambda\in K$ of $\zeta^{C_\lambda(a,x)-\operatorname{Tr}(\lambda v)}$. Its value is precisely the constraint indicator. Thus the absolute normalized error is at most $2p^{-10J}$.

3. **Iteration.** Delete the span over $b,a$ from the intersection for $A$ on this slice. The remaining $A'$ is a union of outside cells over $b,a$, since the old cell of $x+a$ is determined by the linear relation and [stability](8_spans.md#4_matrix/8_spans::lem::stability). The new normalized error, for $|b|+1\le t_0/5$, is at most

   $$
       2p^{-10J}+p^{D t_0-m_i}<0.1\delta^2 p^{-2J-D}/2 .
   $$

   Thus $A'$ is nonempty and its relative density $\delta'$ in $G_{a,v}$ satisfies

   $$
                    0.9\delta^2\le\delta'\le1.1\delta^2 .
   $$

   In particular $1.1\delta$ starts at most $0.55$ and each step bounds the next value by its square. After $O(\log(2+J L))=O(\log M)$ steps this contradicts the lower bound $p^{-J}$, with all lengths still below $t_0/5$. No enumeration of unions is required. $\blacksquare$

---

<a id="4_matrix/14_cells::thm::target"></a>`thm::target` << [4_matrix/8_spans::def::target](8_spans.md#4_matrix/8_spans::def::target)

**Theorem (One geometric target).**
A permitted target output can always be obtained in deterministic bit time $2^{O(LMw)}(I+2)^{O(1)}$.

**Proof.**
Run [refinement](8_spans.md#4_matrix/8_spans::def::refinement) with [medians](9_graphs.md#4_matrix/9_graphs::def::medians) and [spectra](13_density.md#4_matrix/13_density::def::spectra). These marks are computable and equivariant by [median](9_graphs.md#4_matrix/9_graphs::lem::median) and [spectra](13_density.md#4_matrix/13_density::lem::spectra). Check joint color counts. Apply [fast](8_spans.md#4_matrix/8_spans::lem::fast), [fields](9_graphs.md#4_matrix/9_graphs::lem::fields), [ordinary](10_growth.md#4_matrix/10_growth::thm::ordinary), [intermediate](13_density.md#4_matrix/13_density::lem::intermediate) and [refinement](13_density.md#4_matrix/13_density::lem::refinement) in order, stopping at any permitted output.

The bounds on rounds and every list are those in these results. The target-side witness in each case may be chosen using only the target partition and fixed coordinate orders. A mismatch on the other side can rule out a solution, without requiring any source choice to define the target.

If no output resulted, the hypotheses of [slice](#4_matrix/14_cells::def::slice) hold. Induct on tuple lengths up to the input arity on the target side. Tuples with the same direction names, field-linear relations, pairings and specified form values have the same color. The empty tuple starts the induction. For the last entry, prefixes of the same color have identical counts of each extension color.

If the entry lies in the ordinary span its linear relations determine it. Otherwise consider the extension color over the first prefix. The matching counts guarantee an extension with this same color over the second prefix. It is outside and has the prescribed geometry since both are recorded. By [unique](#4_matrix/14_cells::lem::unique), the actual second extension must also have that color. Thus the input colors, retained throughout, are invariant under $P$ and in particular under $E$. This contradicts the hypothesis and proves termination with a permitted output. $\blacksquare$
