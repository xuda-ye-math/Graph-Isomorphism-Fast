---
namespace: 9_flags/2_matching
imports: []
---

# Signed laws on partial matchings

One step of the support reduction in [HJ](../references.md#references::ref::HJ) tries to move many input blocks into half as many output blocks. An actual matching cannot move every input. Instead we choose weights on partial matchings that make each input look matched under low-degree tests. The same integer weights will work on every abelian group, in particular at all $p$-power exponents at once.

---

<a id="9_flags/2_matching::def::law"></a>`def::law`

**Definition (Matching variables and a signed law).**
Let $R$ be a commutative ring with identity. On a finite bipartite graph let $\mathcal M$ be its partial matchings, including the empty matching. For an edge $e=(i,j)$ write $x_{ij}$ for the indicator that $e$ is in a given matching.
The degree of a polynomial function means an upper bound for the degree of some representing polynomial in these indicators.

A signed law consists of weights $w_M\in R$ with $\sum_{M\in\mathcal M}w_M=1$. For a function $f$ on the matchings let

$$
 \mathbb E f=\sum_{M\in\mathcal M}w_M f(M)
$$

using the same weights for functions taking values in any $R$-module. This notation denotes a linear combination. It requires no positivity.

---

<a id="9_flags/2_matching::lem::neighbors"></a>`lem::neighbors`

**Lemma (Many unique neighbors).**
For a nonnegative even integer $t$ there is a simple bipartite graph on $t$ inputs and $t/2$ outputs with degrees at most $8$ and $16$ respectively, such that any $s$ inputs with $1\le s\le10^{-4}t$ have at least $2s$ output neighbors each adjacent to exactly one of these inputs.

**Proof.**

If the range for $s$ is empty use a graph with no edges. Otherwise choose eight independent uniform bijections of the inputs to two slots per output. For a fixed set of $s$ inputs and $5s$ outputs, the probability that all their edges end in that output set is at most $(10s/t)^{8s}$.
Indeed each bijection samples $s$ slots without replacement, and after each successful choice the next conditional probability cannot increase. A union bound with $\binom ab\le (ea/b)^b$ gives

$$
 \binom ts\binom{t/2}{5s}(10s/t)^{8s}
    \ \le\ \big(e^6\,10^3(s/t)^2\big)^s.
$$

The sum over $s$ in the stated range is below one, since $e^6\,10^{-5}<1/100$. Thus there is a choice with more than $5s$ distinct neighbors for each such input set. Remove parallel edges. If $r$ of its neighbors are unique then the number of edges leaving this set is at least $2(5s+1)-r$ and at most $8s$. Hence $r\ge2s$. $\blacksquare$

---

<a id="9_flags/2_matching::lem::signed"></a>`lem::signed` << [def::law](#9_flags/2_matching::def::law)

**Lemma (Integral weights on partial matchings).**
Fix $D\ge1$ and take a graph of [neighbors](#9_flags/2_matching::lem::neighbors) with $10D\le10^{-4}t$. There is a signed law over $\mathbb Z$ with

$$
 \mathbb E\left[\left(1-\sum_{j\sim i}x_{ij}\right) f\right]=0
$$

for every input $i$ and every polynomial function $f$ of degree at most $D-1$, including functions with coefficients in any abelian group. The factor in parentheses indicates that $i$ is unmatched.

**Proof.**

1. **Leading matching.** First work over $R=\mathbb Z/m\mathbb Z$ for any integer $m>1$. Products $x_M=\prod_{e\in M}x_e$ for partial matchings $M$ form a basis of all functions $\mathcal M\to R$. The evaluation matrix is triangular by inclusion, with diagonal ones.
   Repetitions in monomials can be deleted, and monomials on incompatible edges vanish. Thus functions of degree at most $D$ are spanned by $x_M$ with $|M|\le D$. Order this basis by degree and then by an arbitrary fixed total order in each degree.
   A nonzero function has a greatest matching with nonzero coefficient.

   Call a function in this degree range a local relation on $I$ when $I$ has at most $10D$ inputs and the function vanishes on every matching covering $I$. Such a matching exists.
   Choose one row of $I$ with a unique neighbor, remove that row, and repeat on the remaining rows. On reinsertion, its chosen neighbor could not have been used by any remaining row.
   This also proves that a constant local relation vanishes. We must show that even a linear combination of local relations on different row sets cannot give a nonzero constant.

2. **Reducing the row set.** Let $M$ be the leading matching of a local relation on $I$. If $2|I|>9D$, there exists an output $j$ unused by $M$ that is adjacent to exactly one row $i$ of $I$, with $i$ also unused by $M$.
   In fact at most $8D$ unique neighbors come from used inputs, and at most $D$ are used outputs. Force the edge $(i,j)$ by replacing its indicator by one and every other incident indicator at these endpoints by zero.
   In other words, evaluate the function at the matching obtained by deleting all competing edges and inserting $(i,j)$.

   The resulting function is a relation on $I\setminus\{i\}$, since no covered row of that smaller set is lost. It retains the leading matching and coefficient.
   The leading monomial uses neither endpoint, and every changed monomial disappears or drops in degree. The difference from the original function is a relation on the old $I$ with strictly smaller leading matching, or zero.
   Iterating, each relation can be written as one with the same leading term on at most $9D/2$ rows plus relations with smaller leading terms.

3. **Combining two relations.** Suppose a sum of relations equals a nonzero constant. Minimize the greatest leading matching, then the number of summands with this leading matching. The matching has positive size by step 1. It occurs as leading matching at least twice since its coefficient in the sum is zero.
   Apply step 2 to two of these summands. Add their two reduced relations. Their sum is one local relation on the union of at most $9D$ rows. This leaves at most one copy of the greatest leading matching in place of two, a contradiction.

4. **Integral weights.** In the free abelian group of integer functions on $\mathcal M$ take the quotient $H$ by the subgroup generated by


   $$
     \Big(1-\sum_{j\sim i}x_{ij}\Big)x_M,\qquad |M|\le D-1,
   $$

   for every input $i$. All generators reduce to local relations at every modulus. Thus the class $e$ of the constant one has order exactly $m$ in $H/mH$ for every $m>1$, by step 3.

   Write $H$ as a direct sum of a free abelian group $\mathbb Z^r$ and a finite abelian group of exponent $b$, taking $b=1$ for trivial torsion. If the free coordinates of $e$ were all divisible by a prime $p$, then $be$ would vanish modulo $pbH$, contradicting the order for $m=pb$. Hence their greatest common divisor is one.
   An integral linear combination of the free coordinates sends $e$ to one. Applied to the point indicators this gives integer weights annihilating all displayed generators. Every monomial is zero or some $x_M$ of no greater degree. Multiplying the scalar identities by any abelian group coefficients proves the assertion. $\blacksquare$
