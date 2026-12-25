---
namespace: 11_return/1_sizes
imports:
  - ../1_basics/10_residual.md
  - ../1_basics/1_model.md
---

# Which classical groups survive a restriction

The field calculation of [HJ](../references.md#references::ref::HJ) controls affine equations left over from a comparison. Its input can contain many copies of earlier comparisons. The degree governing the large simple factors throughout this chapter is the degree of the retained compact coordinate in [compact](../1_basics/1_model.md#1_basics/1_model::def::compact).

There are two reasons to keep this coordinate. First we use a large special linear group over the matrix field to bound the support of equations on the original positions. Later a subgroup can have a different large factor. We must then test the earlier equations in the coordinates of this new factor. We prove here that its field group and its prime-field subgroup can both be seen in the earlier compact quotient. The actions on the positions themselves still need to be taken on the original comparison.

---

<a id="11_return/1_sizes::def::field"></a>`def::field` << [1_basics/1_model::def::scale](../1_basics/1_model.md#1_basics/1_model::def::scale), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts)

**Definition (Heavy factor and field block).**
Use binary logarithms. Let $k$ be the original comparison scale and $H=O_A(\sqrt x)$ the height bound on its paths. Take $x$ large, $\alpha\asymp x^{-1/2}$ and $\rho\asymp x^{-3}$. The subscript $A$ allows dependence on the fixed degree constants of the original presentations. Use the comparison cutoff

$$
 \tau=C_{\mathrm{test}}\alpha^2 k^2,\qquad
 C_{\mathrm{test}}>256D_{\mathrm{cut}},\qquad
 \log k\ge c_*x^4.
$$

The constant $D_{\mathrm{cut}}$ is from [cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts). Rounding the cuts to integers preserves the strict margins below. The constant $c_*$ can be increased after fixing the rank estimates.

A **heavy factor** here is a nonalternating simple classical group $T$ of log order $>\tau$, presented by a perfect natural matrix group of dimension $d$ over $\mathbb F_q$, $q=p^f$. Use the actual matrix field also for a unitary group. We require

$$
 d\log q\le A k,\qquad d^2\log q>\tau .
$$

The second inequality follows from $|T|\le|\operatorname{GL}_d(q)|<q^{d^2}$.

A **field block** is a copy $S_q=\operatorname{SL}_h(q)$ with $h\ge d/4$. Here rank refers to the number $h$ of axes. In linear type use ordinary axes. In a form space use part of one hyperbolic half and act on its partner by the contragredient, with field conjugation in unitary type. Leave an unused axis or pair. This makes the intersection with the scalar matrices trivial, so the same block embeds in $T$. The **prime block** $S_p=\operatorname{SL}_h(p)$ uses the very same axes.

For orbit estimates put

$$
 z=\log(2q),\qquad
 w=1+\frac{k}{h\log q},\qquad M=(1+H)w .
$$

The factor $w$ compares the logarithm of a single position count to $h\log q$. A path can require $O_A(1+H)$ such counts, giving the scale $M$ for a joint record.

---

<a id="11_return/1_sizes::def::reserve"></a>`def::reserve` << [def::field](#11_return/1_sizes::def::field)

**Definition (Rank reserves).**
An installed bound $b$ for widths, list lengths and ranks has $\log(2+b)\le C_b x^4$, where $C_b$ is chosen before $c_*$. Fix a positive integer $A_{\rm let}$ depending only on the original degree constants, large enough to bound the log sizes of the spaces on which the earlier matrices act by $A_{\rm let} k$ (including the extra coordinate in an affine action). The admission rank for a fresh test of previously specified labels is

$$
 D_{\mathrm{in}}=\min\{j\ge15:\tbinom j2>2A_{\rm let}k\}.
$$

Thus $D_{\mathrm{in}}=\Theta_A(\sqrt k)$ and it can exceed the installed widths. A fresh test uses this much room to analyze the original action on the labels. A restriction within that test inherits the action already analyzed, even when its new rank is smaller.

---

<a id="11_return/1_sizes::lem::minimal"></a>`lem::minimal` << [1_basics/1_model::def::sections](../1_basics/1_model.md#1_basics/1_model::def::sections)

**Lemma (Minimal lifts and observation kernels).**
Write $G^\infty$ for the stable term of the derived series of a finite group $G$. A minimal lift onto a group $S$ means a subgroup mapping onto $S$ with no proper subgroup doing so.

1. A minimal lift $L$ has nilpotent kernel. If $S$ is perfect, so is $L$. If $S$ is perfect and $S/Z(S)$ is nonabelian simple, every nontrivial quotient of $L$ has $S/Z(S)$ as a section.
2. If $D$ is perfect and each nontrivial quotient has a section from a list $\mathcal L$, a surjection $\pi:G\to D$ remains onto on the kernel of any observation homomorphism $\theta:G\to Y$ whose image lacks those sections. In this case $\theta(G)=\theta(\ker\pi)$.
3. For any surjection $\pi:G\to D$, one has $\pi(G^\infty)=D^\infty$. If $D$ is perfect with simple central quotient and $\ker\pi$ is solvable, a subgroup of $G^\infty$ whose image is noncentral normally generates $G^\infty$.

**Proof.**

1. **Minimality.**
   Let $N=\ker(L\to S)$. For a Sylow subgroup $U$ of $N$, conjugacy inside $N$ gives $L=N N_L(U)$. Thus the normalizer maps onto $S$ and equals $L$. This holds at every prime, so $N$ is the direct product of its Sylow subgroups.

   If $S$ is perfect, $L'$ maps onto $S$ and equals $L$. Suppose also that $S/Z(S)$ is nonabelian simple. For a normal subgroup $J$ of $L$ with noncentral image $\bar J$ in $S$, simplicity gives $\bar J Z(S)=S$. Hence

   $$
      \bar J\ge [\bar J Z(S),\bar J Z(S)]=S'=S.
   $$

   By minimality $J=L$. Every proper normal $J$ therefore has central image, so $L/J$ still maps onto $S/Z(S)$.
2. **Kernels.**
   Since $\ker\theta$ is normal, the map $G\to D/\pi(\ker\theta)$ factors through $\theta(G)$. The resulting quotient of $D$ must be trivial. Thus $\pi(\ker\theta)=D$. For each $g\in G$ choose $u\in\ker\theta$ with $\pi(u)=\pi(g)$. Then $gu^{-1}\in\ker\pi$ realizes $\theta(g)$. This reasoning repeats on the subgroup left by the preceding observations.
3. **Stable term.**
   A surjection takes a commutator subgroup onto the commutator subgroup. Iterate to stabilization on both sides. Under the extra hypotheses let $N$ be the indicated normal closure in $G^\infty$. Its noncentral image is all of $D$ by the argument in part 1. Therefore $G^\infty=N(G^\infty\cap\ker\pi)$. The quotient by $N$ is solvable and perfect, hence trivial. $\blacksquare$

---

<a id="11_return/1_sizes::lem::valuation"></a>`lem::valuation`

**Lemma (A different characteristic).**
For a prime $p$ put $\ell_p(G)=v_p(|G|)\log p$, the log of the order of a Sylow $p$-subgroup. Uniformly for prime powers $u$ with $p\nmid u$ and $e\ge1$,

$$
 \ell_p(\operatorname{GL}_e(u))\le 2e\log u .
$$

For $j\ge 2$ and $q$ a power of $p$,

$$
 \ell_p(\operatorname{PSL}_j(q))=\binom j2\log q.
$$

**Proof.**

In the first assertion only $\prod_{i=1}^e(u^i-1)$ contributes. For odd $p$, let $t$ be the order of $u$ modulo $p$. Only $i=ta$ contributes and

$$
 v_p(u^{ta}-1)=v_p(u^t-1)+v_p(a).
$$

Indeed raising $1+p^v b$ with $v\ge1$ and $p\nmid b$ to a power prime to $p$ preserves the valuation of the difference from one. Raising it to the power $p$ increases that valuation by one by the binomial expansion. With $n=\lfloor e/t\rfloor$, the total is at most

$$
 n t\log u+(\log p)\sum_{r\ge1}\lfloor n/p^r\rfloor
 \le e\log u+n\frac{\log p}{p-1}\le 2e\log u .
$$

For $p=2$, the odd indices each cost at most $\log u$. At $i=2a$ the same expansion applies to $u^2\equiv 1\bmod 8$, giving $v_2(u^{2a}-1)=v_2(u^2-1)+v_2(a)$. With $n=\lfloor e/2\rfloor$ the even indices cost at most $2n\log u+n$. Adding both costs gives at most $(e+n)\log u+n\le 2e\log u$.

In defining characteristic the linear group contributes $q^{\binom j2}$. Taking the determinant kernel and then its central quotient divides only by numbers prime to $p$. $\blacksquare$

---

<a id="11_return/1_sizes::lem::minimum"></a>`lem::minimum`

**Lemma (A permutation separating a shear).**
Every nontrivial permutation action of $\operatorname{SL}_j(q)$ for $j\ge3$ has degree at least $q^{j-1}$. A nonabelian simple section of a subgroup of $\operatorname{Sym}(n)$ has a proper subgroup of index at most $n$.

**Proof.**

With $e_1$ the first basis vector, take the elementary abelian group $\{1+e_1\lambda:\lambda(e_1)=0\}$ of first-row shears. Its conjugates generate the special linear group by elementary row reduction. In a nontrivial action the complex permutation module therefore has a nontrivial character of this abelian group. The lower $\operatorname{SL}_{j-1}(q)$ is transitive on all the nonzero characters. Indeed the trace pairing identifies the additive characters with vectors over $\mathbb F_q$, and any two nonzero vectors extend to bases of equal determinant. These $q^{j-1}-1$ distinct weights together with the constant vector give the lower bound.

For an epimorphism of a subgroup of $\operatorname{Sym}(n)$ onto a nontrivial simple group, fix points one at a time. On the first drop of the image the index of the new image is bounded by the orbit size of that point. The final pointwise stabilizer is trivial, so a drop occurs. $\blacksquare$

---

<a id="11_return/1_sizes::lem::margins"></a>`lem::margins` << [def::field](#11_return/1_sizes::def::field), [def::reserve](#11_return/1_sizes::def::reserve)

**Lemma (Two exclusions and room at entry).**
At a heavy factor the following bounds hold for large $x$.

1. The scales satisfy

   $$
   z=O_A(x),\qquad h\gg_A k/\sqrt{xz},\qquad
   w=O_A(\sqrt{x/z}),\qquad M=O_A(x/\sqrt z).
   $$

2. For $h/2\le j\le h$,

   $$
   \begin{aligned}
    \log|\operatorname{PSL}_j(q)|&>D_{\mathrm{cut}}\alpha^2 k^2,\\
    \log|\operatorname{PSL}_j(p)|&\gg_A \alpha^4 k^2>D_{\mathrm{cut}}\rho^2 k^2 .
   \end{aligned}
   $$

   Both groups have $\ell_p$ exceeding every fixed multiple of $k\log(2+k)$. In a heavy simple group and in these blocks, the least proper subgroup index exceeds $2^{2\epsilon k}$ for $\epsilon=c_A\alpha^2$ with $c_A>0$ sufficiently small.
3. For a nonnegative integer $m=O_A(M)$ a factor $F\ge 1$ satisfying

   $$
      \log F=O_A((1+m)\log(2q(m+2)))
   $$

   has $\log F=O_A(x^{3/2})$. For any fixed polynomial $P$ we can choose $c_*$ so large that $|P(x,b)|F\le k^{1/10}$. Then in particular $F(D_{\mathrm{in}}+1+b)=o(h)$ for that choice with $P$ dominating $1+b$.

**Proof.**

1. **Entry rank.**
   The order inequality and the degree bound give

   $$
     \log q=\frac{(d\log q)^2}{d^2\log q}
             \le \frac{A^2}{C_{\mathrm{test}}\alpha^2},
     \qquad
     h\ge d/4\gg_A k/\sqrt{xz}.
   $$

   Here $\log q\le z\le 2\log q$. Thus $h\log q\gg_A k\sqrt{z/x}$. The definitions of $w,M$ now give the stated bounds.
2. **Order, valuation and index.**
   The order formula gives $\log|\operatorname{PSL}_j(u)|\ge j^2\log u/2$ for all sufficiently large $j$ uniformly in $u$. For example $\prod_{i=2}^j(1-u^{-i})\ge1-\sum_{i=2}^j2^{-i}\ge1/2$ and the central divisor is at most $u-1$. Now $j\ge d/8$, so the field bound is at least $d^2\log q/128$.

   For the prime bound use $d\gg_A\alpha^2 k$, from $d^2\log q>C_{\mathrm{test}}\alpha^2k^2$ and $d\log q\le Ak$. Apply [valuation](#11_return/1_sizes::lem::valuation) to both blocks. For the index use [minimum](#11_return/1_sizes::lem::minimum). A nontrivial action of the heavy simple group restricts nontrivially to its embedded field block by simplicity. This proves the stated index bound with one choice of $\epsilon$ at every such entrance.
   The projective groups in these tests are nonalternating. Indeed the same lower bound on degree for actions of the special linear group applies to its nontrivial projective quotient. An isomorphic alternating group would have a natural degree at most $O(1+\log|\operatorname{PSL}_j(q)|)=O_A(1+k^2)$, too small. The argument is identical with $p$ in place of $q$.
3. **Admission.**
   The displayed logarithm is

   $$
     O_A\left(x\sqrt z+\frac{x}{\sqrt z}\log(2+x)\right)=O_A(x^{3/2}).
   $$

   The logarithm of $2+|P(x,b)|$ is bounded by a fixed multiple of $x^4$ independently of $c_*$. For the last assertion use $h\gg_A k/x$ and $k^{1/10}(1+\sqrt k)=o(k/x)$. $\blacksquare$

---

<a id="11_return/1_sizes::def::residual"></a>`def::residual` << [1_basics/1_model::def::compact](../1_basics/1_model.md#1_basics/1_model::def::compact), [1_basics/1_model::def::sections](../1_basics/1_model.md#1_basics/1_model::def::sections), [def::field](#11_return/1_sizes::def::field)

**Definition (Structure used at the same cut).**
Suppose a compact coordinate $C$ has log order at most $k^2\operatorname{poly}_A(x)$. We use the following structural data at $\tau$.

- A normal subgroup $R_{\mathrm{all}}$ leaves a quotient whose nonalternating nonabelian composition factors have log order at most $\tau$. It is a product of pairwise commuting perfect characteristic subgroups $R_p$, indexed by defining prime.
- For $Z_p=O_p(R_p)$, the quotient $Q_p=R_p/Z_p$ is a central image of a direct product of perfect natural matrix groups with heavy simple central quotients in characteristic $p$. Its center has order prime to $p$. The empty part is trivial.

Here $O_p$ denotes the largest normal $p$-subgroup. The first condition is on composition factors of the quotient. For a restriction of $C$ we will need to exclude the heavy defining-$p$ simple groups with our degree bound even as **sections** of this quotient.

---

<a id="11_return/1_sizes::cor::structure"></a>`cor::structure` << [def::residual](#11_return/1_sizes::def::residual), [1_basics/10_residual::def::cut](../1_basics/10_residual.md#1_basics/10_residual::def::cut)

**Corollary (Availability at each attained coordinate).**
For a supplied compact group with the stated log-order bound, the structure just defined is available, with the same degree estimates also for any subgroup in its given action. The construction costs $2^{\operatorname{poly}_A(x)k}$ times a polynomial in the actual input size, including the charts and the natural epimorphisms.

**Proof.**

Set $\theta=C_{\rm test}\alpha^2$. For sufficiently large $x$ this is at most one and $\theta^{-1}=O_A(x)$. The original degree coefficient is fixed and the log-order coefficient is polynomial in $x$. Thus the polynomial floor in [residual](../1_basics/10_residual.md#1_basics/10_residual::thm::residual) holds at the common trial floor. Its first two parts give the asserted subgroups and its last part the construction.
The matrix dimensions and matrix field sizes satisfy [large](../1_basics/10_residual.md#1_basics/10_residual::lem::large), allowing a fixed enlargement of the original degree constant $A$ to write $d\log q\le Ak$. A subgroup of the compact group in the same presentation retains both size bounds, so one can run the construction on it as well. $\blacksquare$

---

<a id="11_return/1_sizes::lem::retained"></a>`lem::retained` << [def::residual](#11_return/1_sizes::def::residual)

**Lemma (The same compact coordinate).**
Suppose the structural data hold for $C$ and a restriction $C_1\le C$, with the same cut and bounds. Write $R_{1,p},Z_{1,p},Q_{1,p}$ for the restricted data.

1. Each nontrivial quotient of $R_p$ or $Q_p$ has one of its heavy simple factors as a section. One has $O_p(Q_p)=1$.
2. $R_{1,p}\le R_p$ and $R_{1,p}\cap Z_p\le Z_{1,p}$. More generally any perfect subgroup of $C$ for which each nontrivial quotient has a heavy defining-$p$ simple section satisfying the same degree bound lies in $R_p$.
3. Let $S$ be a supported special linear block in $Q_{1,p}$. Choose a minimal lift of $S$ to $R_{1,p}$, and inside it a minimal lift of its prescribed prime block. Each projects to $Q_p$ with its map to its own block still defined, its minimality unchanged and a $p$-group kernel over that block.
4. If a joint top is a subgroup of $C\times L$ projecting onto $C$ and $L$ has no section isomorphic to a heavy simple factor of $R_p$, then this joint top contains $R_p\times1$.

**Proof.**

1. **Quotients.**
   The map $R_p\to Q_p/Z(Q_p)$ has solvable kernel. In a quotient, modulo the image of this kernel, one gets a quotient of a product of nonabelian simple groups. A nontrivial such quotient contains one of the factors. Otherwise the original quotient is solvable and perfect. The assertion on $O_p$ follows either by lifting across $Z_p$ or from the description of $Q_p$.
2. **Sections at the cut.**
   For a normal subgroup $N$ of a group $G$, any simple section of $G$ is a section of $N$ or $G/N$. Indeed, on a subgroup mapping onto the simple group, its intersection with $N$ maps onto that group or maps trivially. Apply this along a composition series. In $C/R_{\mathrm{all}}$ the nonalternating factors are excluded by order. Alternating composition factors have degree polynomial in $k$, by the order bound, whereas the simple groups in question have least index superpolynomial in $k$ by [margins](#11_return/1_sizes::lem::margins). Use [minimum](#11_return/1_sizes::lem::minimum) here also for sections of those alternating groups.

   Thus the indicated subgroup lies in $R_{\mathrm{all}}$. Modulo $R_p$ the remaining commuting factors contribute only sections of groups of other defining characteristics, with their solvable kernels. Their nonabelian factors have $\ell_p=O_A(k)$ by [valuation](#11_return/1_sizes::lem::valuation) on the original natural groups. An indicated heavy defining-$p$ simple section has much greater $\ell_p$ already on its field block. The subgroup therefore lies in $R_p$. Apply this to $R_{1,p}$ by part 1. Its intersection with $Z_p$ is a normal $p$-subgroup, proving the second inclusion.
3. **The two blocks.**
   Let $X$ denote either lift, with prescribed scalar $S_*$ equal to $S$ or its prime block. The map $X\to S_*$ is the restriction of the quotient map to $Q_{1,p}$ with its image identified. In particular

   $$
       \ker(X\to Q_p)=X\cap Z_p
         \ \le\ X\cap Z_{1,p}=\ker(X\to S_*).
   $$

   Hence $XZ_p/Z_p$ still maps onto $S_*$, with kernel an image of the $p$-group $X\cap Z_{1,p}$. The inverse image in $X$ of a proper subgroup still covering $S_*$ would contradict minimality. Both descents use the same projection, so the two lifted groups remain nested.
4. **Pure top.**
   Set $C_0=\{c:(c,1)\text{ belongs to the joint top}\}$. Sending a second component to its first component modulo $C_0$ gives a well-defined surjection from the second projection onto $C/C_0$. The image of $R_p$ there is trivial by part 1. $\blacksquare$
