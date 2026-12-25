---
namespace: 8_chart/2_literature
imports: []
---

# Classical inputs to the field chart

We isolate the representation theory and the elementary group presentation used in the field calculations of [HJ](../references.md#references::ref::HJ). Let $p$ be a prime, $q=p^f$, and $n\ge 3$. A twist $M^{[s]}$ with index $s$ means precomposition by entrywise $p^s$-th power. All group actions are on the left.

---

<a id="8_chart/2_literature::prop::Steinberg_weights"></a>`prop::Steinberg_weights`

**Proposition (Steinberg weights in type A).**
Over an algebraically closed field of characteristic $p$, the simple modules of $S=\operatorname{SL}_n(q)$ are indexed without repetitions by tuples $\lambda$ of weakly decreasing integers modulo simultaneous translation, with

$$
0\le \lambda_i-\lambda_{i+1}<q\qquad(1\le i<n).
$$

Write $L(\mu)$ for the rational simple module of the algebraic special linear group with highest weight $\mu$. The simple indexed by $\lambda$ is the restriction of $L(\lambda)$. If $\lambda^{(s)}$ is specified by taking the $s$-th base-$p$ digit of each successive difference of $\lambda$, the tensor formula reads

$$
L(\lambda)\cong\bigotimes_{s=0}^{f-1} L(\lambda^{(s)})^{[s]}.
$$

The rational highest weight space is a line fixed pointwise by the upper unitriangular group. The functional $\varphi$ taking value one on a chosen highest vector and zero on all other rational weight spaces satisfies $\varphi(uw)=\varphi(w)$ for every lower unitriangular $u$ and every $w$. Both statements hold for the corresponding finite subgroups.

There is a choice of exterior powers for each $1\le h\le n$. For $a_i=\lambda_i-\lambda_{i+1}$ write $a_i=\sum_s a_{is}p^s$. Use $a_{is}$ copies at twist $s$ of $\bigwedge^i K^n$ for $i<h$ and of $\bigwedge^{n-i}(K^n)^\vee$ for $i\ge h$, over the algebraically closed coefficient field $K$. Then $L(\lambda)$ is a subquotient of their tensor product. For its highest vector $v$ and the corresponding coefficient $\varphi$ normalized by $\varphi(v)=1$ one has

$$
 \varphi(gv)=\prod_{i<h}\Delta_i(g)^{a_i}
        \prod_{h\le i<n}\nabla_{n-i}(g^{-\top})^{a_i}.
$$

Here $\Delta_i$ and $\nabla_i$ are the leading and trailing principal minors of order $i$. This formula holds on the algebraic group and on its finite subgroup.

Every permutation of any rational weight is again a weight. If $\lambda^{(s)}_i-\lambda^{(s)}_{i+1}>0$ and $\alpha_i=e_i-e_{i+1}$, then $\lambda^{(s)}-\alpha_i$ occurs in $L(\lambda^{(s)})$, hence $\lambda-p^s\alpha_i$ occurs in $L(\lambda)$.

**Proof.**

The classification and tensor formula are [Steinberg63](../references.md#references::ref::Steinberg63), specialized to the simply connected group in type A. Characters of the diagonal torus are exponent tuples modulo the all-ones vector. The simple coroot pairings are exactly their successive differences. The finite theorem there is for the group denoted $\Gamma_q$, which in this type is $\operatorname{SL}_n(q)$, including its center. The rational theorem uses an infinite perfect field. Apply both over a common algebraically closed universal coefficient field containing the field under consideration. They give the displayed range with $f$ digits.

To realize the simples over $K$, take the indicated tensor of twisted exterior powers. Let $v$ be the tensor of initial primal wedges and final dual wedges, in increasing order in each factor. It has weight $\lambda$ up to translation, since each final dual wedge differs from the complementary initial weight by a constant tuple before twisting. It is fixed by the upper unitriangular group. Every other basis monomial has weight obtained from $\lambda$ by subtracting a nonzero sum of positive roots. Hence its weight space is a line. The coefficient at $v$ is preserved by lower unitriangular matrices.

Take the $K$-span $Y$ of the $\operatorname{SL}_n(K)$-orbit of $v$, and the subspace $Z$ of $y\in Y$ such that every translate has zero coefficient at $v$. Both commute with extension of $K$.

Indeed one can test both spans and linear equations on the products of lower unitriangular, diagonal of determinant one, and upper unitriangular matrices. These products form a dense open set by elimination, since they include every matrix with nonzero leading minors. The special linear group is irreducible, for example as the image of the irreducible general linear group under scaling the first row by the inverse determinant.
Each entry of the action matrix on these products is a Laurent polynomial in the parameters with coefficients in the prime field. Since $K$ is infinite, vanishing of a linear functional on all translates of $v$ amounts to vanishing on every coefficient vector. The corresponding equations defining $Z$ are obtained in the same way.

Every proper submodule of $Y$ is contained in $Z$. Otherwise it contains a translate with nonzero highest coefficient, hence contains $v$ by projection to the torus weight space, and so equals $Y$. The projection is available by linear combinations of diagonal elements because distinct Laurent monomials are independent functions on the torus. Thus $Y/Z$ is simple with highest weight $\lambda$, and by the highest weight classification over the universal field it realizes the required module there.

The rational tensor isomorphism descends as well. Intertwining is a system of linear equations obtained by testing the same polynomial coefficients. A nonzero solution therefore exists over the smaller algebraically closed field. Its source is simple and the dimensions agree, so it is an isomorphism. The finite simple list descends because the radical of the finite group algebra stays nilpotent under extension and the split semisimple quotient stays a product of matrix algebras.

The vector and its coefficient descend to $Y/Z$, since the coefficient vanishes on $Z$. Evaluating in the separate exterior factors gives the displayed product of minors, with the digit powers combined. This proves both triangular assertions as well.

Monomial matrices of determinant one implement all permutations. For a digit module write $d>0$ for its $i$-th successive difference. At $g=(1+uE_{i,i+1})(1+tE_{i+1,i})$ the formula with $h=n$ gives $(1+ut)^d$. The coefficient of $t$ is nonzero since $d<p$. Thus the coefficient of $t$ in $(1+tE_{i+1,i})v$ is nonzero. Conjugation by diagonal matrices gives this coefficient weight equal to the highest weight minus the indicated simple root. $\blacksquare$

---

<a id="8_chart/2_literature::prop::elementary"></a>`prop::elementary`

**Proposition (Finite field presentation and central extensions).**
With $[a,b]=aba^{-1}b^{-1}$, the matrices $x_{ij}(t)=1+tE_{ij}$, for $i\ne j$ and $t\in\mathbb F_q$, present $\operatorname{SL}_n(q)$ subject to

$$
\begin{aligned}
x_{ij}(t)x_{ij}(u)&=x_{ij}(t+u),\\
[x_{ij}(t),x_{jk}(u)]&=x_{ik}(tu) && (i,j,k\text{ distinct}),\\
[x_{ij}(t),x_{kl}(u)]&=1 && (j\ne k,\ i\ne l).
\end{aligned}
$$

For $n\ge 5$ every central extension of this group has a unique splitting, even for an infinite central kernel.

**Proof.**

The presentation is the finite field example of [Steinberg68](../references.md#references::ref::Steinberg68). The right side of the three-index commutator relation commutes with both input roots by the last relation. Thus the convention using $a^{-1}b^{-1}ab$ would give the same presentation. Here is a deduction of the splitting in the range used. Let lifts in a central extension be chosen arbitrarily at first. Lifts of roots from the last displayed relation commute. In fact, write the first root as a commutator through a fifth axis avoiding $i,j,k,l$. Both factors commute with the second root modulo the center, so their commutator commutes with its lift.

Write $K_m(t,u)$ for the commutator of lifts of $x_{im}(t)$ and $x_{mj}(u)$ through $m\notin\{i,j\}$, keeping the endpoints $i,j$ implicit. It is independent of the lifts by centrality. For distinct $i,a,b,j$, use lifts $A,B,C$ of $x_{ia}(t),x_{ab}(u),x_{bj}(v)$ respectively. We have $[A,C]=[[A,B],[B,C]]=[[B,C],C]=1$, by the preceding commutation rule. Computing $[AB,C]$ first directly and then using $AB=[A,B]BA$ gives, with $X=[A,B]$ and $Y=[B,C]$,

$$
 [A,Y]Y=[AB,C]=XYCX^{-1}C^{-1}=[X,C]Y.
$$

Thus

$$
[[A,B],C]=[A,[B,C]].
$$

This gives $K_b(tu,v)=K_a(t,uv)$. Taking $u=v=1$ shows that $K_a(t,1)$ is independent of $a$. Use it as the new lift of $x_{ij}(t)$. Taking just $v=1$ then gives the middle relation for these lifts. Each commutator through $a$ commutes with both input root groups by the first paragraph. Thus $K_a(t,1)$ is additive in $t$, since a product of lifts can be used to lift a sum of parameters. This gives the first relation. The presentation gives a splitting. Two splittings differ by a homomorphism into the central kernel, necessarily zero since the middle relation proves perfection. $\blacksquare$
