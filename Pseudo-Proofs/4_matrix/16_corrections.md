---
namespace: 4_matrix/16_corrections
imports:
  - ../1_basics/2_groups.md
  - 1_parameters.md
  - 7_objects.md
---

# Corrections on an elementary abelian fiber

To handle the nilpotent kernel in the compact comparison of [HJ](../references.md#references::ref::HJ) we use the fiber method of [CL](../references.md#references::ref::CL). An orbit of a central elementary abelian subgroup gives an affine space of positions. Replacing a position by a direction or a frequency on this space removes the translation part of its motion. To keep track of values as well, we allow the group to add a correction at each position.

Here $q$ is the **prime** of the translations and $s$ the **prime** of the entries. When $s=q$ we will bound the polynomial degree of a correction after changing coordinates. The order of the differences needed to kill it can grow linearly in $q$. We compress a product of differences into a test on few vector arguments by repeating directions.

---

<a id="4_matrix/16_corrections::def::table"></a>`def::table` << [4_matrix/7_objects::def::setup](7_objects.md#4_matrix/7_objects::def::setup), [4_matrix/1_parameters::def::scale](1_parameters.md#4_matrix/1_parameters::def::scale)

**Definition (Corrected table).**
Let $\Gamma$ be a generated group with a surjection $\rho:\Gamma\to Q$, where $E\le Q\le P$ is in large directions. Write $N=\ker\rho$, assumed nilpotent with prime divisors in $\mathcal P$. Fix $H\ge\max(1,\lceil\log|N|\rceil)$ throughout a calculation. Use an action on positions $\Omega$ and values in $\mathbb F_s$ for $s\in\mathcal P$ with

$$
   (\gamma\cdot v)(\gamma x)=v(x)+c_\gamma(x),\qquad
   c_{\gamma\beta}(x)=c_\beta(x)+c_\gamma(\beta x).
$$

The same correction is used on both sides and is specified on generators. It gives an action on $(x,z)$ by $(\gamma x,z+c_\gamma(x))$. Adding a function $B$ to both tables replaces $c_\gamma(x)$ by $c_\gamma(x)+B(\gamma x)-B(x)$. The new coordinates give the very same transporter. A restriction to $\Gamma'\le\Gamma$ uses the actual image $\rho(\Gamma')$ and kernel $\Gamma'\cap N$, including when other actions are introduced.

---

<a id="4_matrix/16_corrections::lem::torsors"></a>`lem::torsors` << [def::table](#4_matrix/16_corrections::def::table)

**Lemma (Fiber positions).**
Suppose $\Gamma$ is transitive on $\Omega$ and $N$ acts nontrivially. For a prime $q\in\mathcal P$ there is a system of fibers $\Delta$ of common size $q^d>1$, with each a torsor over $U_\Delta\simeq\mathbb F_q^d$. The maps from one fiber to another are affine, written $x\mapsto Lx+t$ after choosing bases and origins. The subgroup of $N$ preserving the fiber induces its full translation group, already attained by the corresponding Sylow $q$-subgroup. On attached positions

$$
           (\Delta,a,u)\longmapsto(\gamma\Delta,La,L^{-\mathsf T}u)
$$

for a tuple of vectors $a$ in $U_\Delta$ and an optional linear functional $u$, every later $N'\le N$ has

$$
                |N'(\Delta,a,u)|=|N'\Delta|
                        \le |N\Delta|=|Nx|/q^d\qquad(x\in\Delta).
$$

The fibers, coordinates and translation lifts are computable in polynomial time in the explicit action sizes using the actual group.

**Proof.**
In the permutation image of $N$ choose a nontrivial Sylow $q$-subgroup. It is characteristic since this image is nilpotent. Take the last nontrivial term of its lower central series and then the last nontrivial subgroup obtained by successive $q$-th powers in that abelian term.

The result $A$ is nontrivial, elementary abelian, characteristic in the image and central there. These computations use primary powers of generators, normal closures of commutators and powers in abelian groups by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). There are at most the log order many strict changes.

Normality of $A$ under the full permutation image gives equal orbit sizes by transitivity. The orbits are the fibers. On the fiber $\Delta$ through $x$, the stabilizer $A_x$ fixes every point because $A$ is abelian. Thus $U_\Delta=A/A_x$ acts regularly there. The fiber is a torsor, meaning that any point can be the origin for this additive group. Coordinates come from choosing an additive basis of this regular group and an origin. One can traverse the orbit to get explicit coordinates and lifts from the Sylow subgroup of $N$, since its image contains $A$.

Conjugation by $\Gamma$ identifies the additive quotients and gives the linear parts of the affine maps. A kernel element stabilizing the fiber commutes with the translations there, hence acts by translation, with trivial linear part. This proves the attached-position equality. The final equality uses the full translations present when the fibers were constructed. $\blacksquare$

---

<a id="4_matrix/16_corrections::def::differences"></a>`def::differences` << [def::table](#4_matrix/16_corrections::def::table)

**Definition (Difference order).**
For an additive group write $T_a v(x)=v(x+a)$ and $\partial_a=T_a-1$. A difference of order $j$ is a product of $j$ such commuting operators, repetitions allowed. In characteristic $q$ on $\mathbb F_q^d$, for $q$ prime, define the degree of a function by its unique polynomial of individual degrees less than $q$, using total degree. Set the degree of zero to $-\infty$. For the translation prime $q$ put

$$
    d_0=(q-1)\lceil\log_q(H+1)\rceil,\qquad
    b_q=d_0+q+1,\qquad R=\lceil\log(H+1)\rceil+3 .
$$

For a difference of order $j\le b_q$ split $j$ into as many parts $q-1$ as possible and a final positive remainder if needed. The operator specified by a tuple with one vector $a_i$ for each part $r_i$ is

$$
                     D_a=\prod_i\partial_{a_i}^{r_i}.
$$

Use the empty tuple and the identity for order zero. For example $q=3$ and $j=5$ use $\partial_a^2\partial_b^2\partial_c$. The number of parts is bounded by

$$
   \left\lceil\frac{b_q}{q-1}\right\rceil
           =\lceil\log_q(H+1)\rceil+\left\lceil\frac{q+1}{q-1}\right\rceil
           \le R .
$$

At $q=2$ all parts have length one and the same bound holds.

---

<a id="4_matrix/16_corrections::lem::compression"></a>`lem::compression` << [def::differences](#4_matrix/16_corrections::def::differences)

**Lemma (Repeated directions suffice).**
On $\mathbb F_q$-valued functions on $\mathbb F_q^d$, invertible affine substitution preserves degree. For $0\le j\le b_q$, the condition that every $D_a$ of order $j$ vanish as a function is equivalent to degree less than $j$. On functions of degree at most $j$ every $D_a$ of this order is constant.

**Proof.**

1. **Ordinary differences.** Existence and uniqueness of the polynomial follow by interpolation in each variable. Substituting affine-linear forms and reducing by $X^q=X$ does not increase degree. Apply the inverse for equality. In the polynomial basis

   $$
                       B_\alpha(x)=\prod_i\binom{x_i}{\alpha_i},
                          \qquad 0\le\alpha_i<q,
   $$

   the basis difference $\partial_{e_i}$ lowers $\alpha_i$ by one, giving zero if it was zero. This identity holds as a polynomial over the prime field since the denominators are invertible. Every difference lowers degree by at least one. Conversely applying $\alpha_i$ differences in coordinate $i$ for a term of maximal degree extracts its nonzero coefficient. Thus vanishing of all ordinary differences of order $j$ is equivalent to degree less than $j$.

2. **Polarization.** If $\deg v\le j$, the order-$j$ difference is constant on the fiber and symmetric multilinear in its $j$ directions. Indeed

   $$
          \partial_{a+b}=\partial_a+\partial_b+\partial_a\partial_b
   $$

   and the extra term gives an order-$j+1$ difference, which vanishes. Additivity implies linearity over the prime field. Freeze all arguments outside a block of $r$ directions, $1\le r<q$, obtaining a form $F$. Then

   $$
        r!\,F(v_1,\ldots,v_r)=
            \sum_{J\subseteq\{1,\ldots,r\}}(-1)^{r-|J|} F(v_J,\ldots,v_J),
                    \qquad v_J=\sum_{i\in J}v_i .
   $$

   Expansion cancels terms missing a variable. As $r!$ is invertible, applying this in each block recovers every ordinary difference of order $j$ from the $D_a v$.

3. **Higher degrees.** Suppose $\deg v=e\ge j$ and every $D_a v$ of order $j$ vanishes as a function. Take $e$ ordinary differences extracting a nonzero coefficient as in step 1. Apply the first $e-j$ to $v$, giving a function of degree at most $j$. Every $D_a$ of order $j$ still kills this function since differences commute. By step 2 the last $j$ ordinary differences therefore give zero, a contradiction. Order zero just tests $v$ itself.

   The full-fiber condition matters. For $q=3$ and $v(x_1,x_2)=x_1^2 x_2$ we have $\partial_a^2v(0)=v(a)+v(-a)+v(0)=0$ for every $a$. Yet $\partial_{(1,0)}^2v(0,1)=-1$, and the degree is three. $\blacksquare$

---

<a id="4_matrix/16_corrections::lem::normalize"></a>`lem::normalize` << [def::table](#4_matrix/16_corrections::def::table), [def::differences](#4_matrix/16_corrections::def::differences)

**Lemma (Normalizing a fiber correction).**
In [torsors](#4_matrix/16_corrections::lem::torsors) there is a common change of coordinates $B$ on both tables such that on every fiber, for every $\gamma\in\Gamma$, the adjusted correction is constant if $q\ne s$ and has degree less than $b_q$ if $q=s$. The change is computable in a fixed polynomial in the explicit action sizes, $q,s$ and $H$.

**Proof.**

1. **Different characteristics.** On one fiber let $Q_q$ be the Sylow $q$-subgroup of $N$. On its pointwise fiber stabilizer the correction restricted to that fiber is an additive homomorphism to an $s$-group and vanishes. Thus the correction of a translation $a$ lifted in the fiber stabilizer in $Q_q$ is independent of the lift. Take

   $$
                       B(x)=q^{-d}\sum_{a\in U_\Delta} c_a(x).
   $$

   The relation $c_{a+t}(x)=c_t(x)+c_a(x+t)$ gives $B(x+t)-B(x)=-c_t(x)$, so adjusted corrections for these translations vanish there. Carry this out separately on every fiber. For a translation lift $\tau$ compare $\gamma\tau=(\gamma\tau\gamma^{-1})\gamma$. The conjugate is in $Q_q$ and stabilizes the image fiber. This forces the adjusted correction of $\gamma$ to be constant on the initial fiber.

2. **The pointwise image in equal characteristic.** Suppose now $s=q$. The corrections of elements of $N$ fixing $\Delta$ pointwise, restricted to $\Delta$, form a prime-linear space of dimension at most $H$ by the homomorphism property. Conjugating by translation lifts shows that it is translation invariant.

   For a nonzero member choose a largest-degree term in the binomial basis in [compression](#4_matrix/16_corrections::lem::compression), taking the lexicographically greatest index $\alpha$ among them. For $0\le\beta\le\alpha$ coordinatewise, apply $\prod_i\partial_{e_i}^{\beta_i}$. The leading term survives with index $\alpha-\beta$. Other indices either vanish or fall by the same vector, so these are distinct leading indices as $\beta$ varies. The resulting functions remain in the space and are independent. Thus

   $$
                H\ge\prod_i(1+\alpha_i)\ge q^{|\alpha|/(q-1)}
   $$

   by concavity of $\log(1+t)$ on $[0,q-1]$. This bounds the degrees in the space by $d_0$.

3. **Integrating the large terms.** Choose lifts in $N$ of the basis translations with corrections $z_i$. The $q$-th power of such a lift and the two orders of multiplying two lifts give

   $$
            \deg \partial_{e_i}^{q-1}z_i\le d_0,\qquad
            \deg(\partial_{e_i}z_j-\partial_{e_j}z_i)\le d_0 .
   $$

   Indeed $1+T+\cdots+T^{q-1}=(T-1)^{q-1}$ in this characteristic, and the two products induce the same translation, so the difference of their corrections comes from a pointwise stabilizer. In detail, for two lifts $g,h$ acting by the same translation we have $c_g(x)-c_h(x)=c_{h^{-1}g}(x)$ on the fiber. The first bound excludes index $q-1$ in coordinate $i$ of any term of $z_i$ of degree at least $d_0+q$. In the binomial basis set

   $$
           [B]_\alpha=-[z_i]_{\alpha-e_i}
                      \quad (|\alpha|\ge d_0+q+1,\ \alpha_i>0),
   $$

   using any eligible $i$ and taking all other coefficients zero. The second bound applied at $\alpha-e_i-e_j$ makes the choice independent of $i$. Thus $z_i+\partial_{e_i}B$ has degree at most $d_0+q-1$.

   The same bound now holds for every lift in $N$ of a translation on that fiber, by composition and step 2. Denote the adjusted corrections by $\widetilde c$. For a lift $\tau$ of translation by $e_i$, use $\gamma\tau=(\gamma\tau\gamma^{-1})\gamma$ to obtain

   $$
      \partial_{e_i}\widetilde c_\gamma(x)
            =\widetilde c_{\gamma\tau\gamma^{-1}}(\gamma x)
                       -\widetilde c_\tau(x).
   $$

   The conjugate acts by translation on the image fiber. Affine substitution preserves degree, so the right side has degree at most $d_0+q-1$. Applying the binomial basis rule in each coordinate shows $\deg\widetilde c_\gamma\le d_0+q<b_q$. All polynomial coefficient calculations are on the $q^d$ function entries by interpolation and linear algebra. Translation lifts were provided by [torsors](#4_matrix/16_corrections::lem::torsors). $\blacksquare$
