---
namespace: 4_matrix/1_parameters
imports:
  - ../1_basics/1_model.md
---

# Scale for the matrix comparison

In the compact algorithm of [HJ](../references.md#references::ref::HJ), the same group acts on a string and on several vector spaces. Large composition factors can live in different characteristics. The goal here is to compare the strings in time with exponent strictly subquadratic in a common dimension bound $M$, up to a polynomial in the input length.

The search follows [CL](../references.md#references::ref::CL). For a small simple layer, branch on its action and pass to the kernel. On large layers, test whether the group realizes a product of elementary classical groups.

We will need one geometric argument twice. Given a short vector table breaking the product symmetry, it may certify failure or force one correspondence of quadratic refinements. Otherwise it gives a target object and a short list containing its preimage under every match. First, an orbit table can witness a missing part of the product. Second, even when the product is present, comparing the strings through the remaining nilpotent kernel can reveal such a table. In both uses, whenever there is branching, fixing the object decreases a dimension sum on the original matrix spaces enough to pay for it.

Uniformity in the primes enters in two different counts. The geometric argument needs a subspace estimate losing only a polynomial in the **bit length** of the prime. The kernel argument can enumerate field elements, but must record high differences using few vector arguments even when the **value** of the prime is large.

---

<a id="4_matrix/1_parameters::def::scale"></a>`def::scale`

**Definition (Matrix scale).**
Take an integer $M$ tending to infinity and a finite nonempty set $\mathcal P$ of primes. Let

$$
   L=\max(2,\max_{p\in\mathcal P}\log p),\qquad
   |\mathcal P|,\ L\le M^{1/8192}.
$$

We call dimension over the prime field the prime dimension. The parameter $M$ bounds the sum of these dimensions in the representation being used, including a dual and a trivial line for each prime. The same upper bound may be used if the representation is much smaller. Define

$$
\begin{aligned}
 D&=\lfloor M^{1/128}\rfloor,
 & C&=\lfloor M^{3/128}\rfloor,
 & w&=\lfloor M^{119/128}\rfloor,\\
 j&=\lfloor M/(100C)\rfloor,
 & J&=\lfloor j/1000\rfloor,
 & u&=\lfloor M^{1/6}\rfloor,\\
 t_0&=\lfloor w/(100DC)\rfloor,
 & t_*&=t_0+4DC .
\end{aligned}
$$

These letters are local to the matrix calculation. Their roles are as follows.

- $M/D$ separates small and large dimensions over endomorphism fields. The number of large directions is at most $D$.
- $w$ is the maximum tuple length for color refinement. The short tables supplied to refinement have arity at most $t_0/10$. The larger $t_*$ leaves room to extend the tuples.
- $p^j$ is the cutoff for small classes of one-vector extensions in characteristic $p$. The factor $C$ bounds how fast their span is allowed to grow. $J$ controls the later density estimates, and a shrinkage by a factor greater than $p^u$ makes it economical to adjoin another vector to the tuple.

All logs are binary except those marked by a base. A sharper supplied bound can be rounded up. All parameter choices involving integer powers can be implemented by integer comparisons.

---

<a id="4_matrix/1_parameters::lem::slack"></a>`lem::slack` << [def::scale](#4_matrix/1_parameters::def::scale)

**Lemma (Numerical margins).**
Uniformly in the primes, the following bounds hold for sufficiently large $M$.

$$
\begin{aligned}
 LD^2 Cw&=o(j),& \qquad D^2C&=o(w),&\qquad j&=o(M/D),\\
 (2DC+1)t_*&\le w/8,& DC(t_*+1)&\le w/50,& M/u&=o(t_0),\\
 (1+u)^4(1+L)^6&=o(J),&
 M^{7/4}&=o(Mw),&
 L M w&=o(M^{2-1/256}).
\end{aligned}
$$

Moreover $LM^2/D$ and $LM^2D^2/C$ are $O(M^{2-1/256})$.

**Proof.**
The exponents of $j,w,t_0$ are $125/128,119/128,115/128$. In the first estimate $D^2 Cw$ has exponent $124/128$, leaving more than $1/8192$. In the two estimates with fixed fractions of $w$, the ratios tend to $2/100$ and $1/100$.

The exponents $5/6$ and $2/3+6/8192$ are smaller than those of $t_0$ and $J$, respectively. The local cost uses $LMw$, of exponent at most $1+119/128+1/8192$. For the two cumulative branching costs use $D^{-1},D^2/C=O(M^{-1/128})$. The loss from two in each is at least $1/128-1/8192>1/256$. $\blacksquare$

---

<a id="4_matrix/1_parameters::def::inputs"></a>`def::inputs` << [def::scale](#4_matrix/1_parameters::def::scale), [1_basics/1_model::def::cover](../1_basics/1_model.md#1_basics/1_model::def::cover)

**Definition (Paired matrix input).**
A generated group $\Gamma$ on a faithful permutation domain is given with matrices on $V_p$ over $\mathbb F_p$ for each $p\in\mathcal P$. The matrices form homomorphisms and the spaces satisfy

$$
                     \sum_p(2\dim V_p+1)\le M.
$$

Another given action is on a set $\Omega$ with $\log(2+|\Omega|)\le M^{3/2}$. An invisible normal subgroup $K$ fixes $\Omega$ and is killed by all the matrix maps. The effective group $\Gamma/K$ embeds in a product $\prod_p\Gamma_p$ so that each matrix map is induced by $\Gamma_p\to\operatorname{GL}(V_p)$ with a $p$-group kernel. Assume $\log|\Gamma/K|\le M^3$.

The actions on $\Omega$ and on the $V_p$ are given on the same generators. The action on $\Omega$ need not factor through the matrices. The embedding and the individual $\Gamma_p$ serve only as promises. In fact one may use as $K$ the actual joint kernel on $\Omega$ and the matrices whenever there is a possibly smaller invisible kernel with the stated embedding property. We explain this replacement below.

All computations use actual generators on the cover, or the paired faithful action of the resulting image on $\Omega$ and the vector domains. The bit length $I$ counts the supplied actions, the matrices and the explicit input colors. If a domain is empty its action condition is void.

---

<a id="4_matrix/1_parameters::lem::kernels"></a>`lem::kernels` << [def::inputs](#4_matrix/1_parameters::def::inputs)

**Lemma (Kernel after further matrix quotients).**
Restrict to any subgroup of the input group. In each characteristic compose the matrix projection with an arbitrary homomorphism of its current image having a $p$-group kernel. On the joint faithful image on $\Omega$ and the original matrices the resulting kernel is nilpotent, has all prime divisors in $\mathcal P$, and has log order at most $M^3$.

**Proof.**
Work first with the image of the current subgroup $G$ in $\Gamma/K$. For a prime $p$ let $G_p$ be its projection to $\Gamma_p$ and write the coordinate maps as

$$
       G_p\xrightarrow{\;\pi_p\;}\pi_p(G_p)\le\operatorname{GL}(V_p),
       \qquad \tau_p:\pi_p(G_p)\longrightarrow Q_p
$$

where $\tau_p$ is the further homomorphism. Both $\ker\pi_p$ and $\ker\tau_p$ are $p$-groups, so $\pi_p^{-1}(\ker\tau_p)$ is a $p$-group. The simultaneous kernel embeds into the product of these groups.

Its individual primary components are recovered by powers, using the Chinese remainder theorem, so it is a direct product of its Sylow groups. A quotient retains this property. Passing to the joint faithful image only divides by elements already killed by the resulting matrix projection. The size bound follows by restriction and quotient.

For the promised replacement of $K$, a normal subgroup inside the joint matrix kernel splits as the product of its primary components by the same powering. Each component is supported in only its own factor and is normal in that factor's attained projection. Quotient the attained factors by these images. Inside the effective group the kernel of the resulting product action is precisely the product removed. $\blacksquare$
