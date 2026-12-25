---
namespace: 2_alternating/17_completion
imports:
  - 13_partitions.md
  - 14_exchange.md
  - 16_decoration.md
---

# Completing a partial operation to an abelian table

The weighted site argument of [HJ](../references.md#references::ref::HJ) needs an actual abelian group table on which every transport acts. In a group, the row maps $R_a:b\mapsto ab$ satisfy $R_aR_b=R_{ab}$. More generally a product $w$ of row maps satisfies $w=R_{wb}R_b^{-1}$ for every $b$.

Here we start from a deterministic partial operation. After removing collisions and passing to comparable weights we can make its rows into permutations. Most rows obey the two identities approximately on average. For short words the second identity provides many witnesses, which will give an exact group law on classes of words.

---

<a id="2_alternating/17_completion::def::near"></a>`def::near` << [2_alternating/16_decoration::def::errors](16_decoration.md#2_alternating/16_decoration::def::errors), [2_alternating/13_partitions::def::weights](13_partitions.md#2_alternating/13_partitions::def::weights)

**Definition (Data for completion).**
Let $F$ be a commutative partial operation on a finite set $S$ with strictly positive rational probability $\nu$. Suppose the sum of the four errors of [errors](16_decoration.md#2_alternating/16_decoration::def::errors) is at most $e=\eta_6=2^{-360}$. Write $\nu_a=\nu(a)$ and $\nu_\bot=0$. A map of these data means a bijection preserving the weights and the partial operation, including its domain of definition in both directions.

---

<a id="2_alternating/17_completion::lem::core"></a>`lem::core` << [def::near](#2_alternating/17_completion::def::near)

**Lemma (Almost all the mass has comparable weights).**
Let $F$ be any deterministic partial operation on a finite probability space $(S,\nu)$ with positive weights. For independent $a,b$ of law $\nu$ put $c=F(a,b)$, with $c=\bot$ when undefined. Let $\epsilon$ be the sum of the distances of the laws of $(a,c)$ and $(b,c)$ from $\nu\otimes\nu$. For $m$ the least weight with cumulative mass at least $1/2$ from below and $0<\rho\le1$ we have

$$
              \nu\{a:|\nu_a-m|>\rho m\}\le12\epsilon/\rho.
$$

In particular under [near](#2_alternating/17_completion::def::near) the set $S_0=\{a:0.99m\le\nu_a\le1.01m\}$ has mass greater than $1-2^{-90}$.

**Proof.**

Put $h(a)=\min\{\nu_a/(2m),1\}$ with $h(\bot)=0$. If $\nu_b>\nu_c$, then $\nu_b(h(b)-h(c))\le\nu_b-\nu_c$ since $h(c)\ge(\nu_c/\nu_b)h(b)$. With $B_{ac}=\{b:F(a,b)=c\}$, including $c=\bot$, this gives

$$
     \sum_{b\in B_{ac}}\nu_a\nu_b(h(b)-h(c))_+
         \le\left(\sum_{b\in B_{ac}}\nu_a\nu_b-\nu_a\nu_c\right)_+.
$$

Here $u_+=\max\{u,0\}$. If any term is positive we have subtracted $\nu_a\nu_c$ at least once. The right side is the positive excess of the joint law of $(a,c)$ over the product law. Summing and adding the analogous estimate with the roles of the inputs exchanged gives

$$
         \mathbb E[(h(b)-h(c))_++(h(a)-h(c))_+]\le\epsilon .
$$

By [calculus](14_exchange.md#2_alternating/14_exchange::lem::calculus), projection of the closer pair law gives output distance at most $\epsilon/2$ from $\nu$. Since $0\le h\le1$, it follows that

$$
 \tfrac12\mathbb E|h(a)-h(b)|
       =\mathbb E\max\{h(a),h(b)\}-\mathbb E h(a)
       \le \mathbb E h(c)+\epsilon-\mathbb E h(a)
       \le 3\epsilon/2 .
$$

For each exceptional $a$, the weight $\nu_b$ lies in the opposite closed median half with probability at least $1/2$. Then $|h(a)-h(b)|\ge\rho/2$. Thus the left side is at least $\rho/8$ times the exceptional mass. Finally $1200e<2^{-90}$ for $\rho=0.01$ and $\epsilon\le e$. $\blacksquare$

---

<a id="2_alternating/17_completion::def::permutations"></a>`def::permutations` << [def::near](#2_alternating/17_completion::def::near)

**Definition (Deleting collisions and closing paths).**
Use $S_0$ of [core](#2_alternating/17_completion::lem::core). Keep defined triples $(a,b,c)$ of $F$ with all entries in $S_0$. Among these triples mark a pair $(a,c)$ whenever it occurs with at least two $b$'s, and likewise $(b,c)$ with at least two $a$'s. Remove all triples involving either kind of mark, simultaneously.

For fixed $a\in S_0$ the retained arrows $b\to c$ form a partial injection on $S_0$. Complete it to a permutation $R_a$ by closing each directed path from its last vertex to its first, preserving cycles and fixing isolated vertices. Use $d$ for normalized Hamming distance of permutations on $S_0$, the fraction of disagreements. In particular $d$ is a metric invariant under multiplication on either side.
Write $\sigma$ for the uniform law on $S_0$.

---

<a id="2_alternating/17_completion::lem::keep"></a>`lem::keep` << [def::permutations](#2_alternating/17_completion::def::permutations)

**Lemma (Many useful rows).**
Put $\zeta=10^{-5}$. Keep as $G$ the letters $a\in S_0$ for which each of the following four quantities is at most $\zeta$, with $b$ uniform on $S_0$.

- The probability that the pair $(a,b)$ has no retained triple.
- The probability $R_a b\ne R_b a$.
- $\mathbb E_b d(R_a R_b,R_{R_a b})$.
- $\mathbb E_b d(R_a R_b,R_b R_a)$.

Then $\sigma(G)\ge1-\zeta$ and $\nu(G)>3/4$.

**Proof.**

1. **Deleted mass.**
   For $a,b$ independent of law $\nu$, the missing mass after imposing the three core memberships is at most $3\cdot2^{-90}+e$ by [core](#2_alternating/17_completion::lem::core) and the output law. At a marked $(a,c)$ the original joint mass is at least $1.98m\nu_a$, while the comparison product mass is at most $1.01m\nu_a$. The excess therefore pays more than one third of the actual mass.
   The distance bound gives loss at most $3e$ on these marks and at most $3e$ on the others. Thus the missing probability after all deletions is at most $3\cdot 2^{-90}+7e<2^{-88}$.

2. **Changing to uniform inputs.**
   For three independent $\nu$-inputs the original two bracketings agree with all their four gates retained, except with probability at most

   $$
                        e+2\cdot2^{-88}+2(2^{-88}+e)<2^{-85}.
   $$

   Indeed the two first gates have independent input pairs of the required law in their separate marginal calculations. At each last gate the unused leaf is independent of the other input, which has law within $e$ of $\nu$. This also handles undefined products.

   For $a\in S_0$ the ratio $\sigma(a)/\nu_a$ is at most $1.01/(0.99\nu(S_0))<2$. Thus under uniform pairs the probability of a missing entry is at most $2^{-86}$. The completed products commute at retained entries. Under uniform triples the probability of failure of the two retained bracketings to agree is at most $2^{-82}$. Whenever they agree with all gates retained,

   $$
                             R_a R_b c=R_{R_a b}c .
   $$

   Averaging proves the bound $2^{-82}$ for the mean of the third quantity. The fourth has mean at most $2\cdot 2^{-82}+2^{-86}$ by the triangle inequality through $R_{R_a b}$ and $R_{R_b a}$.

3. **The kept set.**
   The sum of the four means is less than $2^{-78}$. Hence at most $2^{-78}/\zeta<\zeta$ of the letters fail a threshold. The lost $\nu$-mass within $S_0$ is at most $(1.01/0.99)\zeta$ by comparability of the weights. This gives the claim. $\blacksquare$

---

<a id="2_alternating/17_completion::thm::table"></a>`thm::table` << [def::near](#2_alternating/17_completion::def::near), [def::permutations](#2_alternating/17_completion::def::permutations)

**Theorem (Finite abelian completion).**
One can construct the full table of a finite abelian group $E$ of order at most $2|S|$ and an injection of the kept letters $G$ into $E$. Every map of the partial operation and weights induces a group isomorphism carrying those injections. The construction takes time polynomial in the explicit data.

**Proof.**

1. **Words and their witnesses.**
   Use words of length at most four in $R_a$ and $R_a^{-1}$ for $a\in G$, including the empty word. Regard each word $w$ as a permutation of $S_0$. By [keep](#2_alternating/17_completion::lem::keep),

   $$
                         \mathbb E_{b\sim\sigma} d(wR_b,R_{wb})
                                  \le |w|\zeta .
   $$

   For a positive letter this is the third condition. For its inverse substitute $b=R_a u$ in that condition and multiply on the left by $R_a^{-1}$. For products apply the triangle inequality after the rightmost suffix, whose action preserves uniform measure.

   Call $(b,wb)$ a witness if both letters belong to $G$ and

   $$
                       d(w,R_{wb}R_b^{-1})\le0.005 .
   $$

   Since $w$ preserves the uniform law, the probability that either $b$ or $wb$ lies outside $G$ is at most $2\zeta$. By right invariance of distance, $d(w,R_{wb}R_b^{-1})=d(wR_b,R_{wb})$. The fraction of witnesses is therefore at least $1-2\zeta-4\zeta/0.005>0.98$.

2. **The classes and the product.**
   On words of length at most two put $u\sim v$ if $d(u,v)\le1/2$. In this case at least half the letters are agreement points. Some such letter is a witness for both words, so both are within $0.005$ of the same two-letter word. Thus $d(u,v)\le0.01$, giving transitivity by the triangle inequality. Let $E$ be the set of classes.

   No two classes share a witness pair. Counting those of one representative per class gives $0.98|E||S_0|\le |S_0|^2$, hence $|E|\le2|S|$. For distinct $a,a'\in G$ the rows $R_a,R_{a'}$ differ at every $b$ where both entries were retained, by collision deletion at $(b,c)$. This fraction is at least $1-2\zeta>1/2$, proving injectivity of $a\mapsto[R_a]$.

   To multiply $[u],[v]$, take a witness of $uv$ and return the class of the resulting two-letter word. It is within $0.005$ of $uv$. Changing representatives changes $uv$ by at most $0.02$, so any two choices give distance at most $0.005+0.02+0.005<1/2$. This proves well-definedness.

   For three representatives $u,v,w$ compare both bracketings to the actual permutation $uvw$. Reducing $uv$ to $t$ gives $d(tw,uvw)\le0.005$. Reducing $tw$ gives a representative within $0.01$ of $uvw$. The other bracketing gives the same bound, hence the same class. We needed no witness for $uvw$. The empty word is the identity and reversal with signs changed gives inverses.

3. **Commutativity.**
   Fix $a\in G$. By the fourth condition of [keep](#2_alternating/17_completion::lem::keep), at least a fraction $1-3\zeta$ of all $b\in S_0$ belong to $G$ and satisfy $d(R_aR_b,R_bR_a)\le1/2$. Their classes commute with $[R_a]$ since the products already have length two. Injectivity and the witness count give

   $$
       |C_E([R_a])|\ge(1-3\zeta)|S_0|\ge0.98(1-3\zeta)|E|>|E|/2.
   $$

   A subgroup of index less than two is the whole group, so every generating row is central. Thus $E$ is abelian.

4. **Actual construction.**
   Core membership, simultaneous deletions, path completion, threshold tests, distances and equivalence of words are invariant under every isomorphism of the weighted operation. Taking classes is therefore compatible with all such isomorphisms, and the use of any witness to multiply classes leaves the table unchanged. The number of words and all the tests on the displayed finite sets are bounded by fixed powers of their sizes.
   Only comparisons of rational numbers and ordinary permutation operations are needed. $\blacksquare$
