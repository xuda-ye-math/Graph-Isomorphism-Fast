---
namespace: 2_alternating/6_packing
imports:
  - ../1_basics/9_triples.md
  - 1_ports.md
  - 5_tests.md
---

# Why a simultaneous round reads few positions

We prove the size bound behind the alternating tests of [HJ](../references.md#references::ref::HJ). For a single point, failure to lift a quotient action while fixing that point is detected by a counting argument with orthogonal functions. Visibility<sup>[visible](5_tests.md#2_alternating/5_tests::def::visible)</sup> asks for simultaneous fixation of a whole orbit. For example, let $T$ be nonabelian simple and let $T\times T$ act on $T$ by $(a,b)y=ayb^{-1}$. Every point stabilizer projects onto the first factor, since one may take $b=y^{-1}ay$. The pointwise kernel of the entire orbit is trivial since the center is trivial.

The additional argument puts the test in a family of $h$ disjoint tests. We include interchanges so that this family has one transitive action on its factors. A visible orbit with too few exceptional points would support a nonzero centered function on triples, and moving the family would then give more orthogonal functions than there are triples.

---

<a id="2_alternating/6_packing::lem::index"></a>`lem::index`

**Lemma (Packing quotient actions).**
Let $G$ act on a finite set $X$, and let $M,r$ be positive integers. For $j=1,\ldots,M$ let $H_j\le G$ have a finite quotient $T_j$ with kernel $K_j$. A point $z$ is affected for $j$ if its stabilizer in $H_j$ does not map onto $T_j$.

Suppose that for any at most $2r$ indices the intersection of their $H_j$ maps onto the product of the corresponding $T_j$. Write $s(z)$ for the number of indices affecting $z$. Then

$$
                      s(z)\le r|X|^{1/r}\qquad (z\in X).
$$

In particular, if the affected sets all have mass $\epsilon$ in any probability on $X$, then $M\epsilon\le r|X|^{1/r}$.

**Proof.**

1. **Functions.**
   An affected $H_j$-orbit is precisely one with more than one $K_j$-orbit. Indeed $H_j=K_j(H_j)_z$ is equivalent to $H_j z=K_j z$. Within such an orbit choose a nonzero value on each $K_j$-orbit, with sum zero over those orbits. This is possible by using ones and one negative value. Use zero on the other $H_j$-orbits.
   The resulting real function $f_j$ is kernel-invariant and its average under the quotient vanishes at every point, since the quotient permutes each family of kernel-orbits transitively. In particular the support of $f_j$ is exactly the affected set for $j$.

2. **Products.**
   For each $r$-subset $A$ put $F_A=\prod_{j\in A}f_j$. For $A\ne B$ take $i\in A\setminus B$. For each $u\in T_i$ choose a lift $g_u$ in the common intersection for $A\cup B$ with image $u$ at $i$ and identity on the other coordinates there. These lifts exist since $|A\cup B|\le 2r$. They fix every $f_j$ in the two products except possibly $f_i$. Thus

   $$
   \begin{aligned}
     \sum_z F_A(z)F_B(z)
       &=\frac{1}{|T_i|}\sum_{u\in T_i}\sum_z F_A(g_u z)F_B(g_u z)\\
       &=\sum_z\left(\prod_{j\in A\setminus\{i\}}f_j(z)\right)
               F_B(z)\,\frac{1}{|T_i|}\sum_{u\in T_i}f_i(g_u z)=0 .
   \end{aligned}
   $$

   This uses counting measure for the inner product. The probability in the statement need not be invariant.
   Thus at most $|X|$ products are nonzero. Each nonzero product is supported on precisely the intersection of its affected sets.

3. **Counting.**
   Each $r$-subset of the indices affecting $z$ gives a product nonzero at $z$. Thus $\binom{s(z)}r\le|X|$. For $s(z)\ge r$, comparing each factor $(s(z)-i)/(r-i)$ with $s(z)/r$ gives $\binom{s(z)}r\ge(s(z)/r)^r$. For $s(z)<r$ the inequality is immediate. Finally average over the given probability, using $\mathbb E s=M\epsilon$. $\blacksquare$

---

<a id="2_alternating/6_packing::def::joint"></a>`def::joint` << [2_alternating/5_tests::def::pack](5_tests.md#2_alternating/5_tests::def::pack)

**Definition (The joint action).**
At a uniform axis take a set $I$ of $h$ disjoint tests and choose orders on them. The group $P_I$ consists of parent maps permuting the tests, preserving their histories with their destinations and acting by even maps in the indicated orders. Let $H_I$ fix each test setwise and let $K_I$ fix all their letters pointwise within $P_I$. By [transport](5_tests.md#2_alternating/5_tests::lem::transport),

$$
 \begin{aligned}
    P_I/K_I&=\operatorname{Alt}(\kappa)^I\rtimes\operatorname{Sym}(I),\\
    H_I/K_I&=\operatorname{Alt}(\kappa)^I .
 \end{aligned}
$$

Call a point $x\in X$ **bad for $I$** when $K_I x\ne P_I x$, and good otherwise. Equivalently, a good point can be fixed while realizing any element of $P_I/K_I$, including the permutations interchanging tests.

---

<a id="2_alternating/6_packing::lem::affected"></a>`lem::affected` << [def::joint](#2_alternating/6_packing::def::joint), [2_alternating/1_ports::def::scale](1_ports.md#2_alternating/1_ports::def::scale)

**Lemma (A single test and a joint configuration).**
For every parent-invariant probability on $X$, the mass affected by the individual quotient $H_D/K_D$ is $O(rq^{-3/4})$. For any $I$ the mass of bad points is $O(h^2 r q^{-3/4})$.

**Proof.**

1. **Individual actions.**
   Use $\lfloor q/\kappa\rfloor$ disjoint tests including $D$. They have the same affected mass by [transport](5_tests.md#2_alternating/5_tests::lem::transport), which conjugates their actions. Up to $2r$ lift jointly by the same result since $2r\le m$. The bound follows from [index](#2_alternating/6_packing::lem::index) since $|X|^{1/r}\le N^{2/r}\le q^{1/4}$.

2. **Pairs with a fixed context.**
   For two tests $D,E\in I$ take in $P_I$ the subgroup fixing all other test letters pointwise. Its quotient by $K_I$ is

   $$
                 (\operatorname{Alt}(\kappa)^2)\rtimes C_2 ,
   $$

   supported on the pair. Fix the other $h-2$ tests as context and choose $\lfloor(q-(h-2)\kappa)/(2\kappa)\rfloor$ disjoint fresh pairs, including $D,E$. For each use this same context and the corresponding pair group. There are $\Omega(q)$ pairs, since $\kappa$ is absolute and $q\gg h\kappa$ by [sizes](1_ports.md#2_alternating/1_ports::lem::sizes).

   The affected masses agree, by placing pairs with the context fixed and their orders transported. Up to $2r$ pairs lift independently on their entire quotients. This needs $h-2+4r\le m$ tests and follows from [transport](5_tests.md#2_alternating/5_tests::lem::transport), including the prescribed pair swaps. Thus the affected mass for this pair is $O(rq^{-3/4})$.

3. **All interchanges.**
   A point unaffected by every such pair for $I$ has stabilizer image in $P_I/K_I$ containing each full pair group. These generate the whole quotient, because they give all individual factors and all transpositions of tests. The point is therefore not bad. Summing the bound for the $\binom h2$ pairs proves the assertion. $\blacksquare$

---

<a id="2_alternating/6_packing::lem::support"></a>`lem::support` << [2_alternating/5_tests::def::visible](5_tests.md#2_alternating/5_tests::def::visible)

**Lemma (Support on a transitive kernel orbit).**
Let $Y\subseteq X$ be a visible $H_D$-orbit on which $K_D$ is transitive. Every $g\in H_D\setminus K_D$ moves at least $|Y|/3$ points of $Y$.

**Proof.**

The kernel on $Y$ has normal proper image in $\operatorname{Alt}(D)$ and hence trivial image. Take $g$ outside $K_D$ of smallest support size $u$ on $Y$, so $u>0$. Choose a conjugate $g'$ with noncommuting quotient image. Otherwise the image of $g$ commutes with all its conjugates, which generate the simple group, contradicting its trivial center.
A uniformly random $K_D$-conjugate $v$ of $g'$ still has that image and has mean support intersection with $g$ equal to $u^2/|Y|$, by transitivity.

Write $A$ for a realized intersection of the supports. Outside $A\cup g^{-1}A\cup v^{-1}A$ the two products $gv$ and $vg$ agree. For example, a point moved by $g$ alone stays outside the support of $v$ after applying $g$, since its image remains in the support of $g$ and is outside $A$ by the exclusion of $g^{-1}A$. The commutator thus moves at most $3|A|$ points. It is outside $K_D$, so $u\le 3u^2/|Y|$ on averaging.
$\blacksquare$

---

<a id="2_alternating/6_packing::lem::visibility"></a>`lem::visibility` << [def::joint](#2_alternating/6_packing::def::joint), [2_alternating/5_tests::def::visible](5_tests.md#2_alternating/5_tests::def::visible), [2_alternating/1_ports::def::scale](1_ports.md#2_alternating/1_ports::def::scale)

**Lemma (Visible letters).**
At an all-uniform round, for any test $D$ and any parent-invariant probability on $X$, visible $H_D$-orbits have total mass $O(h^2 r q^{-3/4})$.

**Proof.**

1. **A common good orbit.**
   The visible orbits with intransitive $K_D$ are counted by [affected](#2_alternating/6_packing::lem::affected). Take a remaining visible orbit $Y$. Fix $I$ of size $h$ containing $D$. This is possible by [sizes](1_ports.md#2_alternating/1_ports::lem::sizes). Suppose fewer than $|Y|/3$ of its points are bad for $I$. For a good point $y\in Y$,

   $$
          K_I y=H_I y=P_I y,\qquad H_I y\subseteq H_D y=Y .
   $$

   The equalities follow from $K_I\le H_I\le P_I$, and the inclusion from $H_I\le H_D$. The whole displayed orbit is good since $K_I$ is normal in $P_I$. This does not require $P_I$ to preserve $Y$.

   Some such good orbit $Z$ has pointwise kernel in $H_I$ with trivial projection on the $D$ factor. Indeed each such kernel is normal in $H_I$, so the projection is trivial or full. If all were full, an iterated commutator would still have full projection and fix all good points of $Y$.
   This would give an element of $H_D\setminus K_D$ moving fewer than $|Y|/3$ points there, contrary to [support](#2_alternating/6_packing::lem::support).

2. **A function on triples.**
   The pointwise kernel on $Z$ in $H_I$ is normal under $P_I$ as well, since $Z$ is a $P_I$-orbit and $H_I$ is normal there. Its projection is therefore trivial on every factor, by transitivity on $I$. In particular it is contained in $K_I$. Denoting induced permutation groups by a superscript $Z$, we obtain

   $$
           H_I^Z/K_I^Z\simeq H_I/K_I
                         =\operatorname{Alt}(\kappa)^I .
   $$

   Both groups in the quotient are normal in $P_I^Z$, which still permutes the factors transitively. The $H_I$-action here is transitive and $\kappa>\mu_*$.
   By [centered](../1_basics/9_triples.md#1_basics/9_triples::cor::centered) there is a nonzero $K_I$-invariant function on $Z^3$ centered under each pure factor. Extend it by zero to $X^3$.

3. **Too many orthogonal functions.**
   Extend the tests in $I$ to a disjoint family of $M=\lfloor q/\kappa\rfloor$ tests on this axis. For every $h$-subset $I'$ of the family use [transport](5_tests.md#2_alternating/5_tests::lem::transport) to move the function to one for $I'$, using the chosen orders. The groups are conjugated as required by preservation of the test histories.
   For two different $h$-subsets, vary a factor exclusive to the first, with identity on the other tests of the union. This is possible on at most $2h\le m$ tests. Such lifts preserve the second function and average the first to zero. Averaging the counting inner product proves orthogonality.

   For sufficiently large $x$ we have $M/h\ge q^{1/2}$ since $h=O(x^3)$ and $\kappa$ is absolute. Thus

   $$
             \binom Mh\ge(M/h)^h\ge q^{h/2}\ge N^9>|X|^3 ,
   $$

   impossible for nonzero orthogonal functions. This proves that at least a third of each remaining visible orbit is bad for the same $I$. The probability is constant per point on each $H_D$-orbit. Summing and using the joint estimate in [affected](#2_alternating/6_packing::lem::affected) proves the bound. $\blacksquare$

---

<a id="2_alternating/6_packing::cor::slices"></a>`cor::slices` << [2_alternating/5_tests::def::visible](5_tests.md#2_alternating/5_tests::def::visible), [2_alternating/1_ports::def::scale](1_ports.md#2_alternating/1_ports::def::scale)

**Corollary (Size of a new question).**
At an all-uniform round the union of the next slices at up to $m$ tests on one side has size at most $q^{-1/2}|\Omega|$.

**Proof.**

Partition the list by length and fixed tag. For each nonempty part each coordinate of its uniform distribution has a parent-invariant marginal on $X$. Use [positions](5_tests.md#2_alternating/5_tests::lem::positions) and [visibility](#2_alternating/6_packing::lem::visibility), summing over at most $L$ coordinates and at most $m$ tests. Zero-operand addresses are invisible.
The resulting fraction on each part is at most $O(m L h^2 r q^{-3/4})\le q^{-1/2}$ by [sizes](1_ports.md#2_alternating/1_ports::lem::sizes), since the prefactor is polynomial in $x$. Summing the parts proves the result. $\blacksquare$
