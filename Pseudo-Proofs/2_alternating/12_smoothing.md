---
namespace: 2_alternating/12_smoothing
imports:
  - 11_anchor.md
  - 1_ports.md
---

# A nearly full law on triples

The pruned triples<sup>[prune](11_anchor.md#2_alternating/11_anchor::lem::prune)</sup> have pair masses bounded by $G_0$ times the product of their marginals. We seek a new measure with domination factor one, in which each row has almost all its prescribed mass. The smoothing step of [HJ](../references.md#references::ref::HJ) first finds a set where most rows have similar transition probabilities. We can then enforce the exact pair bound by reducing entries and deleting a small mass of rows.

Smoothing may greatly enlarge the support of a pair. We therefore record each averaging move by an actual vertex marker. The smoothed law is used to choose sets and estimate their masses. Vertex comparisons still use the earlier short lists of completions.

---

<a id="2_alternating/12_smoothing::def::law"></a>`def::law`

**Definition (Pair bounds and row deficit).**
On a finite set $I$ with a strictly positive probability $\mu$, let $T$ be a symmetric nonnegative measure on ordered triples, including repetitions. It satisfies the pair bounds with row deficit at most $e$ if

$$
                T(i,j,I)\le\mu(i)\mu(j),\qquad
                T(i,I,I)\ge(1-e)\mu(i).
$$

The pair bound implies $T(i,I,I)\le\mu(i)$ by summing over $j$. Thus the total mass of $T$ is between $1-e$ and $1$, and it need not be one. In the algorithms these numbers are rational. A projected law on a partition sums each measure over the corresponding parts in all coordinates.

---

<a id="2_alternating/12_smoothing::lem::delete"></a>`lem::delete` << [def::law](#2_alternating/12_smoothing::def::law)

**Lemma (Projection, deletion and clipping).**
The bounds and the same deficit hold on every projected law. On deleting points of total $\mu$-mass $d<1$ and dividing both restricted measures by $1-d$, the bounds still hold with deficit at most $e+2d$.

For any nonnegative measure $U$ on triples with prescribed positive probability $\mu$, possibly without symmetry, one can enforce all three pair bounds by dividing each entry by the maximum of one and its three pair densities relative to $\mu\otimes\mu$. The lost mass is at most the sum of the positive excesses of the three pair marginals above $\mu\otimes\mu$. This operation preserves symmetry when present.

**Proof.**

Summation gives the first assertion. For a retained point $i$, deletion from the two other positions loses at most $2d\mu(i)$ by the pair bounds. After division the lower row bound follows, and on the upper pair bound there is a spare factor $1-d$. For clipping, the maximum divisor for every entry of a given pair is at least the density of that pair. Its new marginal is therefore at most the target product.
If the maximum is a density $a>1$, charge the loss to that pair. Even charging all its entries a fraction $1-1/a$ costs just its positive excess. Sum over the three pairs. $\blacksquare$

---

<a id="2_alternating/12_smoothing::def::move"></a>`def::move` << [2_alternating/11_anchor::def::raw](11_anchor.md#2_alternating/11_anchor::def::raw)

**Definition (A move at a marker).**
Start with the uniform probability on $\mathcal R$ from [prune](11_anchor.md#2_alternating/11_anchor::lem::prune). At any step let $R$ be the current symmetric probability on $V_0^3$, with marginal $\pi$ and pair density bounded by $G_0$. Use the pair transition and its row density

$$
          Q(i,j)=R(i,j,V_0)/\pi(i),\qquad r_i(j)=Q(i,j)/\pi(j).
$$

In this module $Q$ denotes the transition only. For a specified $c\in V_0$ define a transition $M_c$ by

$$
       M_c(i,j)=\frac{R(i,c,j)}{2G_0\pi(i)\pi(c)}
                       \quad(i\ne j),
       \qquad M_c(i,i)=1-\sum_{j\ne i}M_c(i,j).
$$

Apply $M_c$ independently in all three positions of the current law. In particular the new law is

$$
    R'(u_1,u_2,u_3)=\sum_{i,j,l} R(i,j,l)M_c(i,u_1)M_c(j,u_2)M_c(l,u_3).
$$

Record $c$ as an actual vertex marker. An off-diagonal change from $i$ to $u_1$ can occur only if $R(i,c,u_1)>0$. The support condition refers to the law just before this move.

---

<a id="2_alternating/12_smoothing::lem::energy"></a>`lem::energy` << [def::move](#2_alternating/12_smoothing::def::move)

**Lemma (Decrease in energy).**
Every move preserves the marginal and the bound $G_0$ on pair density. For a fixed rational $0<\epsilon<1$ one can choose at most $4G_0^2/\epsilon^3$ moves so that

$$
              \sum_{i,j}\pi(i)Q(i,j)
                  \|r_i-r_j\|_{L^2(\pi)}^2\le\epsilon^3 .
$$

**Proof.**

1. **The transition.**
   The off-diagonal row sum of $M_c$ is at most $1/2$ by pair domination with factor $G_0$. The matrix $2M_c-I$ is stochastic and reversible for $\pi$ by symmetry of $R$. It is therefore a self-adjoint contraction on $L^2(\pi)$, by averaging squares and stationarity. Hence $0\le M_c\le I$ as an operator. The move preserves symmetry and $\pi$.
   The pair transition changes from $Q$ to $M_c Q M_c$ by reversibility, and its density at $(i,j)$ is the average of $r_s(t)$ with weights $M_c(i,s)M_c(j,t)$. This preserves the upper bound.

2. **Averaging the decrease.**
   The squared Hilbert–Schmidt norm of $Q$ on $L^2(\pi)$ is

   $$
                    \sum_{i,j}\pi(i)\pi(j)r_i(j)^2\le G_0
   $$

   since the first power has average one. Put $D_{ij}=\|r_i-r_j\|_{L^2(\pi)}^2$. Right multiplication by $M_c$ is a contraction and $M_c^2\le M_c$. Thus

   $$
       \|M_c Q M_c\|_{\mathrm{HS}}^2
          \le\|M_c Q\|_{\mathrm{HS}}^2
          =\langle Q,M_c^2 Q\rangle_{\mathrm{HS}}
          \le\langle Q,M_c Q\rangle_{\mathrm{HS}}.
   $$

   The decrease in squared norm is therefore at least

   $$
    \begin{aligned}
       \langle Q,(I-M_c)Q\rangle_{\mathrm{HS}}
          &=\tfrac12\sum_{i,j}\pi(i)M_c(i,j)D_{ij}\\
          &=\frac1{4G_0\pi(c)}\sum_{i,j} R(i,c,j)D_{ij}.
    \end{aligned}
   $$

   The first equality follows by expanding the squared differences and using stationarity. The second uses $D_{ii}=0$. Averaging over $c$ with law $\pi$ gives the target sum divided by $4G_0$. Whenever the target sum exceeds $\epsilon^3$, choose a marker maximizing the displayed score. The decrease is greater than $\epsilon^3/(4G_0)$, giving the claimed count. $\blacksquare$

---

<a id="2_alternating/12_smoothing::lem::smooth"></a>`lem::smooth` << [def::law](#2_alternating/12_smoothing::def::law), [def::move](#2_alternating/12_smoothing::def::move), [2_alternating/1_ports::def::scale](1_ports.md#2_alternating/1_ports::def::scale)

**Lemma (A law with small row deficit).**
For each fixed $e>0$, we can choose $2^{O(x^4)}$ actual source markers in $V_0$, a subset $L_0\subseteq V_0$ and measures $\nu,T$ on it satisfying the pair bounds with deficit at most $e$. They satisfy

$$
              \frac1{12v}\le \nu(i)\le \frac{8b G_0}{v}
                                \qquad (i\in L_0).
$$

The support of $T$ is obtained by deleting triples from the support after the specified moves. All choices after the markers are supplied are transported by every map of the original relation respecting the ordered markers. The computations have polynomial bit cost in $q$ for a specified marker list or for finding the source list.

**Proof.**

1. **Concentrate near one row.**
   Choose fixed small positive rationals $\epsilon_1,\epsilon$ such that $\epsilon_1+26\epsilon/\epsilon_1\le\min(e,1/4)$ and $\epsilon<1/4$. Use [energy](#2_alternating/12_smoothing::lem::energy). For an edge $(i,j)$ of law $\pi(i)Q(i,j)$, the probability of $\|r_i-r_j\|_{L^1(\pi)}>\epsilon$ is at most $\epsilon$, by Cauchy–Schwarz and the energy bound. Thus there is a center $a$ with

   $$
          Q(a,I)\ge1-\epsilon,\qquad
          I=\{i:\|r_i-r_a\|_{L^1(\pi)}\le\epsilon\}.
   $$

   Record $a$ as a marker. The density bound gives $\pi(I)\ge(1-\epsilon)/G_0$. Every row in $I$ leaves $I$ with probability at most $2\epsilon$. Averaging the transition rows on $I$ with weights $\pi(i)/\pi(I)$ gives the distribution $\pi(j)Q(j,I)/\pi(I)$ by reversibility. Its distance in the sum of absolute values from $\mu=\pi(\cdot\mid I)$ is at most $4\epsilon$.
   Indeed the inside deficit equals the outside mass, at most $2\epsilon$. Each row in $I$ is within $2\epsilon$ of the average, hence within $6\epsilon$ of $\mu$.

2. **Enforce the pair bounds.**
   First restrict the current triple law in its first position to $I$ and divide by $\pi(I)$. Its first two positions now have distribution $\mu(i)Q(i,j)$ on $i\in I$, $j\in V_0$. Extend $\mu$ by zero off $I$. Restricting both remaining positions to $I$ loses at most $4\epsilon$ mass, since each lies outside with probability at most $2\epsilon$.
   Before these last two restrictions the positive excess of $\mu(i)Q(i,j)$ above $\mu(i)\mu(j)$ is at most $3\epsilon$ by the row distance bound and equality of the two total masses. Restricting more positions can only decrease this excess. By symmetry the same estimate holds for all pairs. Clip by [delete](#2_alternating/12_smoothing::lem::delete), losing at most another $9\epsilon$.

   The total missing row mass is now at most $13\epsilon$, with no row above $\mu$. Delete the vertices with row mass below $(1-\epsilon_1)\mu(i)$. Their total $\mu$-mass $d$ is at most $13\epsilon/\epsilon_1<1/2$. On each retained row the further loss is at most $2d\mu(i)$ by the deletion argument. Divide both restrictions by $1-d$ to get $L_0,\nu,T$. This gives deficit at most $\epsilon_1+2d\le e$.
   The lower bound on $\nu$ follows from $\nu(i)\ge\pi(i)$. The upper bound follows from $\pi(i)\le2b/v$, $\pi(I)\ge(1-\epsilon)/G_0$ and $1-d\ge1/2$.

3. **Transport and cost.**
   Each move is defined by the current rational data and the actual marker. The center and all transition markers are chosen on the source and their images prescribed in a comparison. The target need only reproduce the formulas and pass the indicated tests. No maximization tie is part of the object. The operation count is polynomial in $q$ since $G_0=2^{O(x^4)}$ and [sizes](1_ports.md#2_alternating/1_ports::lem::sizes) applies.

   For bit length use a common denominator of the entries of $R$. The marginals $\pi(i)$ come from integer counts of polynomial size in $q$, and the parameter $G_0=576bb'$ also has polynomial size by [sizes](1_ports.md#2_alternating/1_ports::lem::sizes). If the denominator uses $s$ bits, all entries of the move can have common denominator of bit length at most $s+q^{O(1)}$, by taking a product over the fixed divisors. The new law multiplies one old entry and three move entries before summing.
   Its denominator therefore uses at most $4s+q^{O(1)}$ bits. For $f=2^{O(x^4)}$ moves we have $4^f\le q$ at this scale. The remaining clipping and deletion involve a fixed number of arithmetic stages, each with polynomially many rational operations on polynomial supports, with polynomial bit lengths. Clipping and deletion only remove support. $\blacksquare$
