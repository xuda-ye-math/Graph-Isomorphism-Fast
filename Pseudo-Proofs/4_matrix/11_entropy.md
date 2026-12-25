---
namespace: 4_matrix/11_entropy
imports: []
---

# Entropy over a prime field of variable order

The compact comparison of [HJ](../references.md#references::ref::HJ) needs estimates uniform in the coefficient fields. We use the spectral subspace method of [CL](../references.md#references::ref::CL) with a different bias test. We measure the distance of a whole one-dimensional distribution from uniformity. The algorithm can test this using integer counts.

The key estimate is one-dimensional. Small entropy gain under self-difference forces either a large atom or closeness to uniformity. We prove the dichotomy by taking differences of a set of likely shifts. In the concentrated case we still need a gain **relative to the entropy**, which itself may be arbitrarily small. We then use independent copies and condition one coordinate at a time to bound the dimension lost to biased linear functionals. All logarithms are binary.

---

<a id="4_matrix/11_entropy::def::entropy"></a>`def::entropy`

**Definition (Entropy and distance).**
For a random variable $X$ on a finite set with law $\mu$, put

$$
 H(X)=-\sum_{\mu(x)>0}\mu(x)\log\mu(x).
$$

For two laws use $\|\mu-\nu\|_1=\sum_x|\mu(x)-\nu(x)|$. Conditional entropy is the average entropy of the conditional laws. Write $u_p$ for the uniform law on $\mathbb F_p$.

Factoring joint probabilities gives $H(X,Y)=H(Y)+H(X\mid Y)$. Concavity of $-t\log t$ gives the support upper bound $H(X)\le\log|\operatorname{supp}X|$ and shows that conditioning on more variables cannot increase conditional entropy. In particular, adding an independent variable in any finite group cannot decrease entropy.

---

<a id="4_matrix/11_entropy::lem::stability"></a>`lem::stability` << [def::entropy](#4_matrix/11_entropy::def::entropy)

**Lemma (A small self-difference gain).**
Let $X,X'$ be independent with the same distribution $\mu$ in the additive group of $\mathbb F_p$, and put $d=H(X-X')-H(X)$. With $c=2^{-22}$,

$$
 d\ \ge\ c\,\frac{\|\mu-u_p\|_1^2}{\log(2p)}H(X).
$$

**Proof.**

1. **Most translates.** For any laws $\alpha,\beta$ with $\alpha$ supported on the support of $\beta$, write $D(\alpha\Vert\beta)=\sum_x\alpha(x)\log(\alpha(x)/\beta(x))$, omitting zero summands. Splitting the space at $\{\alpha\ge\beta\}$ and applying convexity of $t\log t$ on each part gives the binary divergence as a lower bound. The binary divergence, as a function of its first probability with the second fixed, is minimized at the second and has second derivative at least $4/\ln 2$. Thus

   $$
     D(\alpha\Vert\beta)\ge\frac{\|\alpha-\beta\|_1^2}{2\ln 2}.
   $$

   Boundary cases follow by continuity or are trivial. Put $\widetilde\mu(v)=\mu(-v)$, $\nu=\mu*\widetilde\mu$, and $\tau_a\mu(v)=\mu(v-a)$. Expanding the average divergence gives

   $$
      \mathbb E_{x'\sim\mu}D(\tau_{-x'}\mu\Vert\nu)=d .
   $$

   If $d\ge2^{-20}$ use $H(X)\le\log p$ and $\|\mu-u_p\|_1\le2$. Otherwise put $\eta=32\sqrt{2d}$ and

   $$
           A=\{a:\|\tau_{-a}\mu-\nu\|_1\le\eta\},\qquad U=A-A.
   $$

   The squared distance bound and Markov's inequality give $\mu(A)\ge1-2^{-10}$. For $d=0$ all translates of positive weight agree with $\nu$.

2. **Differences of shifts.** For every $t\in U$ we have $\|\tau_t\mu-\mu\|_1\le2\eta$ by comparing the two corresponding translates to $\nu$. For $s,t\in U$ the distance for $s+t$ is at most $4\eta$. Since a set's probability changes by at most half the distance,

   $$
           \mu(A+s+t)\ge\mu(A)-2\eta>1/2 .
   $$

   Thus $A$ meets $A+s+t$, giving $s+t\in U$. As $U$ is closed under negatives it is a subgroup, hence either zero or the full prime field.

   If $U=\mathbb F_p$, the average of $\tau_t\mu$ over $t\in U$ is $u_p$. Thus $\|\mu-u_p\|_1^2\le4\eta^2=2^{13}d$. Use $H(X)\le\log p$.

3. **A large atom.** If $U=\{0\}$, then $A$ consists of one point. Translate it to zero and put $a=\Pr[X\ne0]\le2^{-10}$. The case $a=0$ is immediate. Write $h$ for binary entropy and $\omega$ for the conditional law on nonzero outcomes.

   The event that exactly one of $X,X'$ is nonzero has probability $b=2a(1-a)$. It forces $X-X'\ne0$, and conditional on this event the difference has entropy at least $H(\omega)$ by concavity. Put $b'=\Pr[X-X'\ne0]$. Then $b\le b'\le 2a<1/2$, so $h(b')\ge h(b)$. The conditional law given a nonzero difference contains the preceding event with weight $b/b'$, giving

   $$
     H(X-X')\ge h(b)+bH(\omega),
     \qquad H(X)=h(a)+aH(\omega).
   $$

   We have $h(b)\ge b\log(1/b)$ and $h(a)\le a(\log(1/a)+\log e)$. Since $\log(1/a)\ge10$, the ratio is bounded below by

   $$
             2(1-a)\frac{\log(1/a)-1}{\log(1/a)+\log e}>\frac43.
   $$

   This gives $d\ge H(X)/3$ and finishes the last case. $\blacksquare$

---

<a id="4_matrix/11_entropy::lem::gain"></a>`lem::gain` << [def::entropy](#4_matrix/11_entropy::def::entropy)

**Lemma (Two independent laws).**
Let $X,Y$ be independent variables in $\mathbb F_p$ and let $\mu$ be the law of $X$. Then

$$
 H(X+Y)-\frac{H(X)+H(Y)}{2}
 \ \ge\ c'\frac{\|\mu-u_p\|_1^2}{\log(2p)} H(Y)
$$

with an absolute $c'>0$.

**Proof.**
If $H(Y)>2H(X)$ the left side is at least $H(Y)/4$. Otherwise take an independent copy $X'$ of $X$, independent also of $Y$. The pair $X+Y,X'+Y$ determines $X-X'$ and has conditional entropy given that difference at least $H(Y)$, as one sees by further conditioning on $X,X'$. Therefore

$$
             H(X-X')+H(Y)\le 2H(X+Y).
$$

Apply [stability](#4_matrix/11_entropy::lem::stability) and $H(X)\ge H(Y)/2$. $\blacksquare$

---

<a id="4_matrix/11_entropy::def::spectrum"></a>`def::spectrum` << [def::entropy](#4_matrix/11_entropy::def::entropy)

**Definition (Biased functionals).**
For a nonempty $B$ in $G=\mathbb F_p^n$, write $q_\ell$ for the law of $\ell(\xi)$ with $\xi$ uniform on $B$ and $\ell\in G^*$. Define

$$
    \Sigma(B)=\{\ell:\|q_\ell-u_p\|_1\ge1/2\},
    \qquad W(B)=\bigcap_{\ell\in\Sigma(B)}\ker\ell .
$$

---

<a id="4_matrix/11_entropy::prop::spectrum_size"></a>`prop::spectrum_size` << [def::spectrum](#4_matrix/11_entropy::def::spectrum)

**Proposition (Size of the common kernel).**
For all primes with an absolute implicit constant,

$$
        \log |W(B)|\ge \log|B|
           - O\!\left(\log(2p)\log\frac{|B+B|}{|B|}\right).
$$

**Proof.**
Take a maximal linearly independent list $\ell_1,\ldots,\ell_t$ of biased functionals and complete it to a basis of $G^*$. Let $\xi,\xi'$ be independent uniform samples on $B$. Put $X_i=\ell_i(\xi)$ and $Y_i=\ell_i(\xi')$.

Write $X_{<i}$ for the first $i-1$ values, and likewise for $Y$. Let $\mu_i$ be the conditional law of $X_i$ given $X_{<i}$ and $\nu_i$ the conditional law of $Y_i$ given $Y_{<i}$. These are independent random laws because their prefixes are independent. Their averages equal the marginal law $q_{\ell_i}$. Conditional on both prefixes, the sum of the two entries has law $\mu_i*\nu_i$.

Knowing both prefixes determines the prefix of the sum. Thus the $i$-th term of the chain rule for the sum satisfies

$$
 H(X_i+Y_i\mid X_{<i}+Y_{<i})\ge\mathbb E H(\mu_i*\nu_i).
$$

Subtract the average of the two original chain rules and use [gain](#4_matrix/11_entropy::lem::gain) for each conditional pair. All gains are nonnegative, so use just the first $t$. Independence separates the expected squared bias from the expected entropy, giving

$$
\begin{aligned}
   H(\xi+\xi')-\log|B|
     &\ge \frac{c'}{\log(2p)}
             \sum_{i\le t}\mathbb E\|\mu_i-u_p\|_1^2\,\mathbb E H(\nu_i)\\
     &\ge \frac{c'}{4\log(2p)}\,H(Y_1,\ldots,Y_t).
\end{aligned}
$$

For the second inequality, convexity bounds the expected squared bias from below by the squared marginal bias. Fixing the first $t$ values locates $\xi'$ in a single coset of $W(B)$. Thus $H(Y_1,\ldots,Y_t)\ge\log |B|-\log |W(B)|$. The upper bound $H(\xi+\xi')\le \log|B+B|$ gives the assertion.

The logarithmic loss for this spectrum is necessary. Take $G=\mathbb F_p$ for odd $p$ and any set $B$ of size $(p-1)/2$. The law of every nonzero functional has distance $2(1-|B|/p)>1$ from $u_p$. Hence $W(B)=0$, whereas $|B+B|/|B|\le 2p/(p-1)\le3$. Also a uniform variable on $B$ has entropy of order $\log p$ and gain under self-difference at most $\log 3$, showing the same necessity in [stability](#4_matrix/11_entropy::lem::stability). $\blacksquare$
