---
namespace: 2_alternating/14_exchange
imports:
  - 13_partitions.md
---

# Recovering a projected site and exchanging two inputs

Consider two successive transitions with second inputs $[y]$ and $[z]$. In the partition after adjoining $y$ the first transition has no effect on the projected input. After adjoining $z$ it is the second transition that disappears. This suggests comparing the two orders by keeping both projections of the endpoint.

Two issues arise. Given the projected site and a short candidate list we must recover the actual site. And a transition projected from specified fine inputs may differ from the transition defined directly on the coarse sites. The entropy estimates of [HJ](../references.md#references::ref::HJ) control these two errors at one common level and one list of marks.

The probabilities in this module prove existence. The algorithm enumerates bounded lists and tests the resulting finite operations directly. It need not compare real entropies.

---

<a id="2_alternating/14_exchange::def::distance"></a>`def::distance`

**Definition (Probability conventions).**
On finite sets write $d(P,Q)=\frac12\sum_i|P_i-Q_i|$ for total variation of two probabilities. Use binary entropy and relative entropy

$$
               H(P)=\sum_i P_i\log(1/P_i),\qquad
               D_{\rm KL}(P\Vert Q)=\sum_i P_i\log(P_i/Q_i).
$$

Terms at $P_i=0$ are zero and a positive mass over a zero denominator gives $+\infty$. Conditional entropy is the expectation of the entropies of the conditional laws. A coupling is a joint law with the given marginals. An error in joint law means a bound on $d$ on all the displayed variables together. A failure of a decoder means that its output differs from the specified value. A decoder can use a symbol $\bot$ for failure.

---

<a id="2_alternating/14_exchange::lem::calculus"></a>`lem::calculus` << [def::distance](#2_alternating/14_exchange::def::distance)

**Lemma (Finite probability estimates).**
The total variation bounds all event discrepancies and contracts under a randomized rule common to both laws. When a retained variable has the same law in two experiments, the distance of the joint laws equals the mean distance of the conditional laws given that variable. Replacing a variable by a prediction with error probability at most $a$ changes its joint law with any retained variables by at most $a$.

Two random variables with specified laws $P,Q$ can be coupled to disagree with probability exactly $d(P,Q)$. Given projections to a common set, one can couple the variables so that their projections disagree with probability exactly the distance of the projected laws.

Relative entropy is nonnegative, and $2d(P,Q)^2\le D_{\rm KL}(P\Vert Q)$. The entropy of a law supported on $m$ values is at most $\log m$. For a coarsening $U$ of a random variable $W$ and any $Z$,

$$
       H(Z\mid U)-H(Z\mid W)
             =\mathbb E D_{\rm KL}(\operatorname{Law}(Z\mid W)\Vert\operatorname{Law}(Z\mid U)).
$$

Here $\operatorname{Law}$ denotes conditional law evaluated at the actual conditioning value.

**Proof.**

Total variation is the sum of positive differences and also the largest absolute event difference. Applying a common transition contracts the sum of absolute differences by the triangle inequality. Factoring out a common marginal proves the conditional formula. On replacing a variable the indicator of any event can change only on a prediction error.

At each value $i$ assign agreement mass $\min(P_i,Q_i)$. This exhausts one of the two masses there. The two remaining measures have equal total mass $d(P,Q)$ and disjoint supports. If this mass is positive use independent draws from their normalizations on the remaining event. For projections couple the two projected variables first, then use the conditional laws within their fibers.

Nonnegativity of relative entropy follows from $\ln z\le z-1$ applied to $Q_i/P_i$. This proves the entropy bound on comparison with the uniform distribution. Group the positive differences of $P-Q$ and their complement into two cells. Expanding the logarithms shows that relative entropy equals the relative entropy on the two cells plus the average conditional relative entropy, hence is at least the first term.
For binary laws with fixed second parameter $b\in(0,1)$ the relative entropy as a function of the first parameter $a$ has its minimum zero at $a=b$ and second derivative $1/(a(1-a)\ln 2)\ge4$. It is at least $2(a-b)^2$, with endpoints by limits. The cell mass difference here is $d(P,Q)$. The displayed conditional identity follows by writing out the two logarithms and averaging.
In particular conditioning on more data can only reduce entropy. We also use the entropy chain rule, obtained by factoring a joint probability into a marginal and a conditional probability inside its logarithm. $\blacksquare$

---

<a id="2_alternating/14_exchange::def::budget"></a>`def::budget` << [2_alternating/13_partitions::def::transition](13_partitions.md#2_alternating/13_partitions::def::transition), [def::distance](#2_alternating/14_exchange::def::distance)

**Definition (Loss between levels).**
For $j<j_*$, $|A|\le S+2$ and a site $Z$ of law $p$ write $Z^+$ for its image at level $j+1$ with the same marks. With $A,j$ fixed set

$$
                       c_j(A)=H(Z\mid Z^+)+M\tau\log M .
$$

Given a list of sites and a coarsened image, use the unique site of highest mass $p$ in the list with that image. On a tie for the highest mass or an empty choice, output $\bot$. The list is treated as a set.

---

<a id="2_alternating/14_exchange::lem::recover"></a>`lem::recover` << [def::budget](#2_alternating/14_exchange::def::budget)

**Lemma (Recovery with fresh marks).**
Let $Z$ have law $p$, and let $\mathcal L$ be a random set of at most $M$ sites containing $Z$, with arbitrary joint law with $Z$. Take a list $B$ of at most three independent $\mu$-points, of fixed length, independent of $(Z,\mathcal L)$. Then

$$
                     H(Z\mid\mathcal L,B,\pi_B Z)\le c_j(A).
$$

The decoder of [budget](#2_alternating/14_exchange::def::budget) from the same data has failure probability at most $c_j(A)$. One level $j<j_*$ satisfies $\mathbb E_A c_j(A)\le\xi$ for every length $s=0,\ldots,S+2$ of an independent $\mu$-list $A$.

**Proof.**

1. **The ambiguity event.**
   At fixed $Z,\mathcal L$, a competitor in another $Z^+$-class has probability less than $\tau$ of having the same $\pi_B$-image. Otherwise its representatives would have been joined at level $j+1$ by the probability rule in [hierarchy](13_partitions.md#2_alternating/13_partitions::def::hierarchy). For the empty $B$ this probability is zero. The probability of ambiguity between different $Z^+$-classes is at most $M\tau$.
   The event is known from the displayed data. Indeed one forms the set of candidates in $\mathcal L$ projecting to $\pi_B Z$ and tests whether they meet more than one next-level class. Outside this event $Z^+$ is determined, and on it there are at most $M$ choices. Thus the remaining entropy of $Z^+$ is at most $M\tau\log M$. After $Z^+$ is supplied, the remaining entropy of $Z$ is at most $H(Z\mid Z^+)$ by [calculus](#2_alternating/14_exchange::lem::calculus).

   Outside that event the decoder succeeds whenever the realized $Z$ has more than half the mass of its whole $Z^+$-class. The complementary probability is at most $H(Z\mid Z^+)$ since its conditional information $-\log\Pr(Z\mid Z^+)$ is at least one. This gives the same error bound.

2. **Selecting a level.**
   At fixed $A$, take one point $z\sim\mu$ and denote its site at level $j$ by $Z_j$. Each $Z_{j+1}$ is a function of $Z_j$ by [hierarchy](13_partitions.md#2_alternating/13_partitions::lem::hierarchy). The chain rule gives

   $$
      \sum_{j<j_*}H(Z_j\mid Z_{j+1})
       =\sum_{j<j_*}\big(H(Z_j)-H(Z_{j+1})\big)
       =H(Z_0\mid Z_{j_*})\le\log M ,
   $$

   since a final part contains at most $M$ initial parts. Sum the expectations over the $S+3$ list lengths. At some level every expected entropy is at most $(S+3)\log M/j_*\le\xi/2$. Add $M\tau\log M=\xi/2$. $\blacksquare$

---

<a id="2_alternating/14_exchange::def::coarse"></a>`def::coarse` << [def::budget](#2_alternating/14_exchange::def::budget), [2_alternating/13_partitions::def::weights](13_partitions.md#2_alternating/13_partitions::def::weights)

**Definition (Coarse comparison).**
For fixed $A,j$, let $B$ consist of $\ell=1$ or $2$ independent fresh $\mu$-points. With $X,Y$ independent of $B$ and of each other, of law $p$, set

$$
     e_\ell(A)=
     \mathbb E_{B,X,Y}d\big((\pi_B)_*K(X,Y;\cdot),
                K_{A,B}(\pi_B X,\pi_B Y;\cdot)\big).
$$

Here $K_{A,B}$ is the actual coarse site transition at $(A,B)$ on this level, and $(\pi_B)_*$ projects a distribution. Call a choice of $A,j$ good if $|A|\le S$ and

$$
                       c_j(A)+e_1(A)+e_2(A)\le\eta_0 .
$$

---

<a id="2_alternating/14_exchange::lem::coarse"></a>`lem::coarse` << [def::coarse](#2_alternating/14_exchange::def::coarse)

**Lemma (Existence of a good list).**
If the hierarchy has completed without a growth choice, some $A,j$ are good.

**Proof.**

1. **Entropy budget as anchors are added.**
   Use the level of [recover](#2_alternating/14_exchange::lem::recover). For a length $s$ let $A$ consist of independent $\mu$-points. Define

   $$
       f_s=H(x\mid A,[x]_A),\qquad
       h_s=H(Z\mid A,X,Y)
   $$

   where $x$ is another independent $\mu$-point and $X,Y$ are independent $p$-sites conditional on $A$, with $Z$ drawn from $K(X,Y;\cdot)$. We have $f_s\le(s+1)\log D$ by the part sizes, and for $s\le S+2$,

   $$
                            h_s\le f_{s+1}-f_s .
   $$

   Indeed, choose an actual representative $y$ of $Y$ independently of the transition given $A,X,Y$. Then $\pi_y Z=\pi_y X$ by [transition](13_partitions.md#2_alternating/13_partitions::lem::transition). Given $A,y$, the site $Z$ has law $p$ by stationarity. Hence

   $$
       h_s=H(Z\mid A,X,Y,y)
          \le H(Z\mid A,y,\pi_y Z)=f_{s+1}-f_s.
   $$

   To see the last equality explicitly, put $Z_0=[x]_A$ for a fresh point $x$, independent of $A,y$. The pair $(Z_0,\pi_y Z_0)$ has the same conditional law as $(Z,\pi_y Z)$ given $A,y$. Also

   $$
    \begin{aligned}
      H(x\mid A,y,\pi_y Z_0)
       &=H(Z_0\mid A,y,\pi_y Z_0)+H(x\mid A,y,Z_0)\\
       &=H(Z\mid A,y,\pi_y Z)+f_s .
    \end{aligned}
   $$

   The left side is $f_{s+1}$, since the marginal list $(A,y)$ consists of $s+1$ independent $\mu$-points.

2. **A plateau for two increments.**
   There is an $s\le S$ with $h_{s+1},h_{s+2}\le h_s+\xi$. Otherwise, starting at zero, take jumps of one or two that increase $h$ by more than $\xi$ until first exceeding $S$. This makes at least $(S+1)/2$ jumps, stopping by $S+2$. The sum of the $h$'s through $S+2$ would be greater than $\xi(S+1)^2/8$.
   This exceeds $(S+4)\log D$ by the choice of $S$, contradicting the telescoping bound by $f_{S+3}$.

3. **Conditioning on coarse inputs.**
   For this $s$, use a fresh $B$ of length $\ell=1,2$. The conditional law of $\pi_B Z$ given $A,B,\pi_B X,\pi_B Y$ is exactly the coarse transition by [transition](13_partitions.md#2_alternating/13_partitions::lem::transition), of mean entropy $h_{s+\ell}$. Given instead $A,B,X,Y$ its conditional entropy is at least $h_s-\xi$.
   Indeed before projection the entropy is $h_s$ and the lost entropy is at most $\xi$ by [recover](#2_alternating/14_exchange::lem::recover) averaged over $A$, using the support of the transition from $X,Y$ as a list. This list is independent of $B$ and of size at most $M$, and $Z$ has marginal $p$ conditional on $A$.

   Write $P=(\pi_B)_*K(X,Y;\cdot)$ and $Q=K_{A,B}(\pi_B X,\pi_B Y;\cdot)$. Apply [calculus](#2_alternating/14_exchange::lem::calculus) with fine information $(A,B,X,Y)$ and coarse information $(A,B,\pi_B X,\pi_B Y)$. This gives

   $$
    \begin{aligned}
       \mathbb E D_{\rm KL}(P\Vert Q)
          &= h_{s+\ell}-H(\pi_B Z\mid A,B,X,Y)\le2\xi,\\
       (\mathbb E_A e_\ell(A))^2
          &=(\mathbb E d(P,Q))^2\le\mathbb E d(P,Q)^2\le\xi .
    \end{aligned}
   $$

   Therefore some actual list satisfies $c_j(A)+e_1(A)+e_2(A)\le\xi+2\sqrt{\xi}<\eta_0$. $\blacksquare$

---

<a id="2_alternating/14_exchange::lem::chain"></a>`lem::chain` << [def::coarse](#2_alternating/14_exchange::def::coarse), [2_alternating/13_partitions::def::transition](13_partitions.md#2_alternating/13_partitions::def::transition)

**Lemma (Simultaneous projections of a chain).**
For good $A,j$ take $1\le r\le3$, independent $\mu$-points $y_1,\ldots,y_r$ and an independent site $X$ of law $p$. Let $\pi_{-i}$ be projection after adding all $y_k$ with $k\ne i$. Given these inputs consider

$$
     W_0=X,\quad W_i\sim M_{y_i}(W_{i-1},\cdot),\qquad
     U_i\sim M_{y_i}(X,\cdot)\quad (1\le i\le r),
$$

with fresh draws in the chain and conditionally independent draws $U_i$. There is a coupling with these inputs in common such that

$$
       \Pr\big\{(\pi_{-i}W_r)_{i=1}^r\ne(\pi_{-i}U_i)_{i=1}^r\big\}
             \le 2(r-1)\eta_0.
$$

This bounds the distance of the two joint laws including all the inputs. The probability averages over these inputs.

**Proof.**

Sample the inputs first. Every move except the $i$-th preserves $\pi_{-i}$, since the mark for that move is present. Thus [transition](13_partitions.md#2_alternating/13_partitions::lem::transition) gives

$$
       \pi_{-i}W_{i-1}=\pi_{-i}X,\qquad
       \pi_{-i}W_r=\pi_{-i}W_i .
$$

Put $U_1=W_1$. At $i>1$ condition on all inputs and all earlier draws in both experiments. Use [calculus](#2_alternating/14_exchange::lem::calculus) to couple $W_i,U_i$ so their projections disagree with probability exactly the distance of the two projected transition laws. Both marginals at this step are the specified ones even given the joint past. This gives the required chain law and makes the $U_i$ independent given the inputs.

Put $B=(y_k:k\ne i)$. By the first projection identity we may compare both laws to the same coarse transition

$$
                K_{A,B}(\pi_{-i}X,\pi_{-i}[y_i];\cdot).
$$

Given the points $y_1,\ldots,y_r$, both $X$ and $W_{i-1}$ have law $p$ by stationarity. Conditional on $B$, each of $(X,[y_i])$ and $(W_{i-1},[y_i])$ therefore has law $p\otimes p$. The two distances to the coarse transition depend only on $B$, the corresponding first argument and $[y_i]$. Integrating over the whole history gives mean $e_{r-1}(A)$ for each. Thus the probability of disagreement at step $i$ is at most $2e_{r-1}(A)\le2\eta_0$. Use the second projection identity and the union bound. $\blacksquare$

---

<a id="2_alternating/14_exchange::lem::exchange"></a>`lem::exchange` << [def::coarse](#2_alternating/14_exchange::def::coarse)

**Lemma (Exchanging two successive inputs).**
Fix a good $A,j$. Let $X$ be of law $p$ and $y,z$ independent $\mu$-points, all independent. Starting with $X$, draw by $K$ with second inputs $[y]$ and then $[z]$, or with $[z]$ and then $[y]$.
The two final laws, jointly with $X,y,z$, are within $6\eta_0$ in total variation.

**Proof.**

**The projected endpoints.** Write $W,W'$ for the endpoints in the orders $y,z$ and $z,y$. Take independent draws $U,V$ from $M_y(X,\cdot),M_z(X,\cdot)$ given $X,y,z$. Retain $X,y,z$. By [chain](#2_alternating/14_exchange::lem::chain) the laws of $(\pi_y W,\pi_z W)$ and $(\pi_y W',\pi_z W')$ are each within $2\eta_0$ of that of $(\pi_y V,\pi_z U)$. Thus the two projected laws differ by at most $4\eta_0$.

**The actual endpoints.** In both experiments the endpoint has law $p$ conditional on $y,z$ by [transition](13_partitions.md#2_alternating/13_partitions::lem::transition).
Thus the endpoint and its list consisting of the whole fiber under $\pi_z$ are independent of $y$. This list, of size at most $M$, can be read from $z,\pi_z W$. Use [recover](#2_alternating/14_exchange::lem::recover) on it with the fresh mark $y$. The common decoder from the two projections fails with probability at most $\eta_0$ in either order. These two errors plus the projection comparison give $6\eta_0$. $\blacksquare$
