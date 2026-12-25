---
namespace: 4_matrix/12_periods
imports:
  - 11_entropy.md
---

# A subspace from one color class

We use an approximate period argument from [CL](../references.md#references::ref::CL) in the scalar comparison setting of [HJ](../references.md#references::ref::HJ). The loss below is polynomial in the bit length of the characteristic. For a set with few differences we want a subspace of nearly the same size, chosen equivariantly. The algorithm forms a set of approximate periods and takes the common kernel of its biased functionals. A counting argument with random samples gives the lower bound on dimension. A smoothing argument gives the opposite inequality. The algorithm enumerates neither samples nor subspaces.

---

<a id="4_matrix/12_periods::lem::periods"></a>`lem::periods` << [4_matrix/11_entropy::def::spectrum](11_entropy.md#4_matrix/11_entropy::def::spectrum)

**Lemma (Equivariant subspace).**
Let $\varnothing\ne A\subseteq G=\mathbb F_p^n$. Let $s\ge0$ be the least integer for which $|A-A|\le p^s |A|$. There is a deterministic construction of a subspace $V(A)$ satisfying

$$
\begin{aligned}
 V(TA+b)&=T V(A) && (T\in\operatorname{GL}_{\mathbb F_p}(G),\ b\in G),\\
 \log_p|A|-O\!\left((1+s)^4(\log(2p))^4\right)
        &\le \dim V(A) \le \log_p|A|+2s.
\end{aligned}
$$

Moreover $V(A)\subseteq 2A-2A$, where $2A=A+A$. The implicit constant is absolute. The construction costs $p^{O(n+1)}$ bit operations on a membership table.

**Proof.**
Put $K=p^s$. If $s=0$, then $A-a=A-A$ for every $a\in A$. In particular $A-A$ contains zero and is closed under differences. Return this subspace. Assume $s\ge1$ and set

$$
      \tau=(s+1)\lceil\log p\rceil,\quad
      R=8\tau,\quad l=4\tau+4,\quad m=2^{16}Rl^2 .
$$

1. **Choice of periods.** Define

   $$
   \begin{aligned}
      F(x)&=|A|^{-1}\sum_{a\in A}1_{A-A}(x-a),
       & P(v)&=|A|^{-1}\sum_{x\in A}F(x+v),\\
      \|g\|_{R,A}^R&=|A|^{-1}\sum_{x\in G}|g(x)|^R,
       & B&=\{h:\|F(\cdot+h)-F\|_{R,A}\le(16l)^{-1}\}.
   \end{aligned}
   $$

   The norm uses all of $G$. It is translation invariant. Since $0\le F\le1$, $F|_A=1$ and $\sum_vP(v)=\sum_x F(x)=|A-A|$, we have $P(0)=1$. For any sum $h$ of at most $l$ elements of $B$, translation invariance and the triangle inequality bound the norm of the change in $F$ by $1/16$. Hölder's inequality on $A+v$ gives

   $$
             |P(v+h)-P(v)|\le1/16 .
   $$

   In particular $P(h)\ge15/16$ on $B+B$, giving $|B+B|\le2K|A|$ by summing $P$.

2. **Counting periods.** Average the same indicator as in $F$ over $m$ uniform independent samples $a_i\in A$ to get $F_a$. For fixed $x$ take a second independent sequence $a_i'$ and write

   $$
        Z_i=1_{A-A}(x-a_i)-1_{A-A}(x-a_i').
   $$

   Jensen's inequality using the second sequence and an expansion give

   $$
     \mathbb E |F_a(x)-F(x)|^R
        \le m^{-R}\mathbb E\left(\sum_{i=1}^m Z_i\right)^R
        \le 2F(x)(R/m)^{R/2}.
   $$

   Indeed, the $Z_i$ are independent and symmetric about zero, so only even multiplicities survive. Assigning a common index to each pair of a pairing of the $R$ positions gives at most $(Rm)^{R/2}$ possible terms. Each expectation is at most $2F(x)$ since the factors have modulus at most one and an index in the term must have a nonzero difference.

   Sum over $x$ and use Markov's inequality. The probability that $\|F_a-F\|_{R,A}>1/(32l)$ is at most

   $$
       2K(32l)^R(R/m)^{R/2}\le2K\,8^{-R}<1/2 .
   $$

   Partition the successful sequences by their differences $a_i-a_1$ for $i>1$. There are at most $(K|A|)^{m-1}$ classes, hence one class has at least $|A|/(2K^{m-1})$ members. Fix a member $a$. Every member is $a+h$, adding one common shift to each entry, and $F_{a+h}(x+h)=F_a(x)$. Thus

   $$
       \|F(\cdot+h)-F\|_{R,A}
         \le \|F-F_{a+h}\|_{R,A}+\|F_a-F\|_{R,A}\le1/(16l).
   $$

   The shifts are distinct members of $B$, so

   $$
                  |B|\ge |A|/(2K^{m-1}).
   $$

3. **Lower bound and construction.** Return $V(A)=W(B)$ from [spectrum](11_entropy.md#4_matrix/11_entropy::def::spectrum). By [spectrum_size](11_entropy.md#4_matrix/11_entropy::prop::spectrum_size),

   $$
   \begin{aligned}
       \log_p|W(B)|&\ge \log_p|B|
             -O\!\left(\log(2p)\log_p\frac{|B+B|}{|B|}\right)\\
            &\ge \log_p|A|-O\!\left(\log(2p)(1+ms)\right).
   \end{aligned}
   $$

   Indeed $|B+B|/|B|\le4K^m$ and $m=O((1+s)^3(\log(2p))^3)$. Multiplying the loss $O(1+ms)$ by the single logarithmic loss of [spectrum_size](11_entropy.md#4_matrix/11_entropy::prop::spectrum_size) gives the claimed fourth power.

   For $A'=TA+b$ one has $F_{A'}(Tx+b)=F_A(x)$, writing the set as a subscript here. Its periods form $TB$, so the histograms for $\ell$ on $TB$ are those for $\ell T$ on $B$. This gives the required transport of the common kernel. To compute it, enumerate the points and the linear forms, test membership in $B$ and in the spectrum, then use elimination. The tests are rational comparisons on counts after raising the norm bound to the $R$-th power. The integers have bit length polynomial in $n+\log(2p)$ since $s\le n$.

4. **Upper bound.** For independent uniform $b_i\in B$, let $P_*(v)=\mathbb E P(v+b_1+\cdots+b_l)$. This differs from $P(v)$ by at most $1/16$. Use the characters $\chi_\ell(x)=\exp(2\pi\mathrm i\ell(x)/p)$ for $\ell\in G^*$. They form an orthonormal basis for uniform probability on $G$, by orthogonality in each coordinate.

   Write $\widehat F(\ell)=\mathbb E_x F(x)\overline{\chi_\ell(x)}$ and $\alpha_S(\ell)=\mathbb E_{x\in S}\chi_\ell(x)$ for nonempty $S$. Then

   $$
         P_*(v)=\sum_\ell \widehat F(\ell)\,\chi_\ell(v)\,
                            \alpha_A(\ell)\,\alpha_B(\ell)^l .
   $$

   Outside $\Sigma(B)$ the character average on $B$ has modulus at most $\|q_\ell-u_p\|_1<1/2$. For $v\in W(B)$ the terms from $\Sigma(B)$ cancel in $P_*(v)-P_*(0)$. Applying Cauchy–Schwarz and Parseval to the remaining sum yields

   $$
     |P_*(v)-P_*(0)|
       \le 2^{1-l}\|F\|_2\,\|(|G|/|A|)1_A\|_2
       \le 2^{1-l}\sqrt K<1/8 .
   $$

   Here $F^2\le F$ and $\sum_x F(x)\le K|A|$. It follows that $P(v)>1/2$ for every $v\in W(B)$. Positivity gives $x,a\in A$ with $x+v-a\in A-A$, whence $v\in 2A-2A$. Summing $P$ gives $|W(B)|\le 2K|A|\le p^{2s}|A|$. $\blacksquare$
