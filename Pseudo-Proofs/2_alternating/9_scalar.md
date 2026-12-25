---
namespace: 2_alternating/9_scalar
imports:
  - 1_ports.md
  - 4_palette.md
  - 8_neighborhoods.md
---

# Scalar rows with entries bounded away from zero

The two scalar cases<sup>[regimes](4_palette.md#2_alternating/4_palette::def::regimes)</sup> have a common description by a matrix of bits. A column records either the neighbors of a letter or an individual class specified by a center and a representative. Every row corresponds to an actual letter. After centering, every entry has a deterministic lower bound in absolute value.

We use the fourth-moment alternative of [HJ](../references.md#references::ref::HJ). The second moments separate rows and give a short list of completions of any three entries to a quartet with large fourth moment. If few such quartets occur, sampling columns will identify the rows. If many occur, the lists themselves give a relation from which a partial correspondence can grow.

---

<a id="2_alternating/9_scalar::def::columns"></a>`def::columns` << [2_alternating/4_palette::def::regimes](4_palette.md#2_alternating/4_palette::def::regimes), [2_alternating/8_neighborhoods::def::degrees](8_neighborhoods.md#2_alternating/8_neighborhoods::def::degrees)

**Definition (Columns and degrees).**
Use a scalar case with the prescribed prefix and $v=|V|$. Suppose the first graph alternative of [anchor](8_neighborhoods.md#2_alternating/8_neighborhoods::prop::anchor) is unavailable. Thus every nonempty off-diagonal color has valency greater than $v/b$. Define a finite domain $\mathcal C$ with its uniform probability and a matrix of bits $A_i(c)$, $i\in V$, $c\in\mathcal C$.

- In the primitive case with at least two off-diagonal colors choose the first of valency $d\le v/2$. Such a color exists since the sum of their valencies is $v-1$. Set $\mathcal C=V$ and $A_i(c)=1$ just when $(i,c)$ has this color. Put $\theta=d/v$.
- In the case with pointed classes of size $u>q/B$ take $\mathcal C=\{(z,y)\in V^2:z\ne y\}$ and $A_i(z,y)=1$ just when $i\ne z$ and $iE_z y$. Put $\theta=u/v$.

In both cases set $Z_i(c)=A_i(c)-\theta$, with normalized inner product of rows given by uniform expectation over $\mathcal C$. In the class case all $u$ representatives of a given class yield equal bit columns. We keep their separate addresses, so that an image of the two operands always determines the image column.

---

<a id="2_alternating/9_scalar::lem::moments"></a>`lem::moments` << [def::columns](#2_alternating/9_scalar::def::columns)

**Lemma (A common column calculation).**
The bits and columns are transported by all true maps of the selected table and prefix. The domain has at most $v^2$ elements, and each operand of a uniform column is uniform on $V$. The proportion of ones in each row and each column equals $\theta$, with $1/b<\theta\le1/2$. Hence

$$
 \frac1b\le |Z_i(c)|\le1,\qquad
 \sum_{i\in V} Z_i(c)=0,\qquad
 \mathbb E Z_i^2=\theta(1-\theta)\ge 1/(2b).
$$

For $j=2,4$ the moment $\mathbb E\prod_{a=1}^j Z_{i_a}$, with repetitions allowed, is a function of the palette color of the indicated ordered tuple after the prefix. Its exact computation uses $O(\log q)$-bit numerators and denominators.

**Proof.**

1. **Densities.**
   In the first case the row and column sums agree by [pointed](4_palette.md#2_alternating/4_palette::lem::pointed). In the second case each class has $u$ representatives. A row indexed by $i$ can take $v-1$ centers $z\ne i$, with $u$ successful second operands per center. Its density is $u/v$, the same as in each column. The bounds on $\theta$ follow from the degrees or $q/B<u\le(v-1)/2$.
   The operand assertions follow by uniformity and the definitions. All the data used are given by the common palette.

2. **Moments.**
   In the first case one extension by $c$ gives all the bits on the specified rows, hence the sum of products by extension counts. In the second case extend just by $z$. This extension determines the entries equal to $z$ and the partition of the other entries according to their $E_z$-classes.
   Each class meeting the tuple produces one bit pattern with multiplicity $u$, and each remaining class gives only zeros, also with multiplicity $u$. Thus the sum over $y$ is determined without a further extension. At most five positions after the prefix are used. Multiplying the factors by $v$ makes them integers of magnitude at most $v$. There are at most $v^2$ summands, giving the bit bound. $\blacksquare$

---

<a id="2_alternating/9_scalar::lem::rank"></a>`lem::rank` << [def::columns](#2_alternating/9_scalar::def::columns)

**Lemma (A rank bound for the pair algebra).**
Let $D$ be a real matrix in the pair algebra on $V$, with zero row and column sums. Every spectral projection of $D D^{\mathsf T}$ for a positive eigenvalue has rank at least $v^{1/b}/2$. The same conclusion holds for a positive semidefinite matrix $D$ itself with these hypotheses.

**Proof.**

A spectral projection $P$ in question is a polynomial in the relevant matrix by interpolation on its distinct eigenvalues, including the zero eigenvalue. Hence it belongs to the pair algebra by [pointed](4_palette.md#2_alternating/4_palette::lem::pointed). It annihilates $\mathbf 1$ and has positive constant diagonal. The rows have common squared norm $P_{ii}$ and pairwise inner products $P_{ij}$ since $P^2=P=P^{\mathsf T}$.

Row equality is a union of pair colors, by the squared norm of a difference. If two distinct rows agree, the graph of their off-diagonal color and its transpose would force equality along every path. Both cases in [regimes](4_palette.md#2_alternating/4_palette::def::regimes) are primitive, including the one with a single off-diagonal color. Hence every row would agree, impossible since $\mathbf 1^{\mathsf T}P=0$ and $P\ne0$. Thus the rows are distinct.
Their possible inner products on distinct rows form a set $\Theta$ of fewer than $b$ values, by the lower bound on each valency. No such inner product is the squared norm.

Identify the row space isometrically with $\mathbb R^d$, $d=\operatorname{rank} P$. For each row $w$ the polynomial

$$
                  \prod_{\xi\in\Theta}(\langle w,X\rangle-\xi)
$$

vanishes on the other rows and is nonzero on $w$. The evaluation matrix of these polynomials on the $v$ rows is diagonal and nonsingular. Counting monomials of degree at most $b$ in $d$ variables therefore gives

$$
                 v\le\binom{d+b}{b}\le(d+b+1)^b .
$$

Since $v=q-O(t)$, $b\le W_*$ and $W_*^2=o(k_q)$ by [sizes](1_ports.md#2_alternating/1_ports::lem::sizes), we have $b+1\le v^{1/b}/2$. This gives the rank bound. $\blacksquare$

---

<a id="2_alternating/9_scalar::def::thresholds"></a>`def::thresholds` << [def::columns](#2_alternating/9_scalar::def::columns), [2_alternating/1_ports::def::scale](1_ports.md#2_alternating/1_ports::def::scale)

**Definition (Thresholds for sampling columns).**
Use the following rational numbers and integers.

$$
 \begin{aligned}
    h_0&=6 k_q,                   & n_0&=2^{h_0},\\
    \beta&=1/(4b),                & r_0&=\beta/x,\qquad a_0=r_0/8,\\
    \zeta&=\frac{r_0}{128 x\log b}, & \ell&=\lceil\zeta h_0\rceil,\\
    \tau&=2^{-\lceil 4/\zeta\rceil}, & J&=2/\tau^2 .
 \end{aligned}
$$

Here $b$ is a power of two. A heavy quartet is an ordered $(i,j,k,l)$ with $i\ne j$, $k\ne l$ and

$$
                        |\mathbb E Z_i Z_j Z_k Z_l|>\tau .
$$

The **sparse case** has at most $v^2 n_0^{a_0}$ heavy quartets, counting the permitted repetitions as well. Otherwise we are in the **dense case**. The **dense relation** $\mathcal H$ consists of the heavy quartets with all four entries distinct. The distinction matters when expanding a square, where the two ordered pairs of different indices can overlap.

---

<a id="2_alternating/9_scalar::lem::quartets"></a>`lem::quartets` << [def::thresholds](#2_alternating/9_scalar::def::thresholds)

**Lemma (Sparse lists of completions).**
Any two distinct rows differ in their bits on a fraction at least $\beta$ of the columns. For fixed entries in three roles there are at most $J$ heavy completions in the fourth. In the dense case $\mathcal H$ is symmetric, specified by palette colors, and

$$
                          |\mathcal H|>v^2 n_0^{a_0}/2 .
$$

All tests on the given columns, moments and thresholds can be performed in $q^{O(t+1)}$ bit operations.

**Proof.**

1. **Separation.**
   Let $M_{ij}=\mathbb E Z_i Z_j$. This positive semidefinite matrix lies in the pair algebra and has zero row sums by [moments](#2_alternating/9_scalar::lem::moments). Its trace is at most $v$. By [rank](#2_alternating/9_scalar::lem::rank) its largest eigenvalue is at most $2v^{1-1/b}$. Since $M^2\le\|M\|M$ in the positive semidefinite order, each row has sum of squares at most $2v^{1-1/b}$.
   Each off-diagonal entry occurs more than $v/b$ times in its row since its pair color has this valency bound. Thus, for $i\ne j$,

   $$
       \frac vb M_{ij}^2\le\sum_l M_{il}^2
                 =(M^2)_{ii}\le\|M\|M_{ii}\le 2v^{1-1/b} .
   $$

   Hence

   $$
              |M_{ij}|\le (2b)^{1/2} v^{-1/(2b)}\le\tau^2/4
                      \qquad(i\ne j).
   $$

   For the last inequality, $\zeta^{-1}$ and $b$ are $2^{O(x^4)}$. By [sizes](1_ports.md#2_alternating/1_ports::lem::sizes), $\log v/(2b)$ exceeds $2\log(1/\tau)+2+\frac12\log(2b)$ for all sufficiently large $x$. In particular $\tau^2/4\le1/(4b)$. The bit disagreement fraction is $M_{ii}+M_{jj}-2M_{ij}\ge1/(2b)\ge\beta$.

2. **List sizes.**
   A product $f$ of three specified rows has norm at most one. Suppose $a>0$ rows have $|\langle f,Z_i\rangle|>\tau$. Choose their signs to make these correlations positive. The signed sum has squared norm greater than $a^2\tau^2$ by Cauchy–Schwarz and at most $a+a^2\tau^2/4$ by the preceding estimate. Thus $a<2/\tau^2$. This calculation is independent of the order of the roles and allows coincidences in $f$.

3. **Distinct entries and exact arithmetic.**
   For each equality between two positions, the number of heavy quartets is at most $v^2J$. Fix the repeated value and one other value and use the completion bound. Thus the dense case loses at most $6v^2J$ on requiring distinctness. We have $\log(J+2)=O(\zeta^{-1})$ and both $1/a_0$ and $\log(J+2)$ are at most $W_*$. Hence $a_0 h_0/\log(J+2)\to\infty$ by $W_*^2=o(k_q)$ in [sizes](1_ports.md#2_alternating/1_ports::lem::sizes). This proves the stated strict lower bound.
   The remaining condition is symmetric by the product and is determined by [moments](#2_alternating/9_scalar::lem::moments).

   All moments have the bit bounds there. The powers $n_0^{a_0}$ and other powers with rational exponent can be compared by raising to the denominator. The denominators in the parameters except for $\tau$ have size $2^{O(x^4)}$ or smaller, and $\tau$ has $2^{O(x^4)}$ bits. These and a polynomial number of operations per tuple are within the stated bound. $\blacksquare$
