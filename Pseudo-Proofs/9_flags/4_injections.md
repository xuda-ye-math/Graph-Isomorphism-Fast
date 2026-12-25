---
namespace: 9_flags/4_injections
imports:
  - ../8_chart/1_frames.md
  - 3_gram.md
---

# Operators on prime-coordinate moments

The moment argument of [HJ](../references.md#references::ref::HJ) needs to write the identity on a block of coordinates as a sum of maps each omitting one axis. No injective map of the entire block could do this. The key is that a monomial of degree $D$ sees at most $D$ input axes. We begin with compatible arrays of partial injections on these small subsets.

Each resulting operator must have two uses. On a small prescribed support it must be realized by actual placements into the smaller block. On the entire input block it must also be realized by placements, now after inclusion in a larger space. We leave some output axes unused to obtain both descriptions by [placements](3_gram.md#9_flags/3_gram::cor::placements).

---

<a id="9_flags/4_injections::def::array"></a>`def::array`

**Definition (Partial injection arrays).**
For a set of slots $I$ and a finite alphabet $B$, an array over a field $k$ is a vector in the free space on injections $I\to B$. Deletion of a subset of slots is the linear map induced by restriction. For example, the coefficient of an injection on the remaining slots is the sum of the old coefficients over its extensions.
The empty-slot value is called the mass. A cycle on $I$ has every one-slot deletion zero, with no condition if $I$ is empty. An order-$D$ law on finite input and output sets $A$ and $B$ assigns an array to each subset $I\subseteq A$ of size at most $D$, agreeing under all deletions. The weights are elements of $k$, with no normalization of the mass. For $B=A$ the identity law assigns to $I$ the single inclusion $I\hookrightarrow A$ with coefficient one.

---

<a id="9_flags/4_injections::lem::deletions"></a>`lem::deletions` << [def::array](#9_flags/4_injections::def::array)

**Lemma (Alphabet size).**

1. A cycle on $j$ slots is a sum of cycles each using at most $2j$ output letters.
2. For $j\ge1$ an array can be prescribed on every one-slot deletion, provided they agree after any two deletions and $|B|\ge2j-1$. That is, the prescriptions have a simultaneous lift to $j$ slots.
3. If $x\ge2D$ and $|A|=x+1$, the law of the identity on $A$ is a sum of order-$D$ laws each with output in a subset $B_i\subset A$ of size $2D$.

**Proof.**

1. **Splitting cycles.** Induct first on $j$, then on $|B|$. The empty-slot case uses no letters, and there is nothing to prove if $|B|\le2j$. Otherwise distinguish $b\in B$.
   For one specified slot retain only injections sending that slot to $b$ and then drop the slot. The slice is a cycle on the other slots in $B\setminus\{b\}$, since each required deletion can first be done on the original array.
   For each summand of the slice split by induction, take its extension in the specified slot by $b$ minus its extension by one letter outside both its support and $\{b\}$.
   This is a cycle using at most $2(j-1)+2$ letters. Subtract all these differences over all specified slots. No use of $b$ remains, because the extension by the other letter contains no $b$ and any injection uses $b$ at most once. Finish by induction on the alphabet.

2. **Filling a boundary.** Start with the zero array and correct the prescribed deletions in order $1,\ldots,j$. At step $i$, the error at deletion $i$ vanishes under deletion of any earlier slot by compatibility with the prescriptions already met.
   Fixing the letters of the last $j-i$ slots therefore gives a cycle on $i-1$ slots. Split it by part 1 in the alphabet remaining after those fixed letters are excluded.
   Each summand uses, including the fixed letters, at most

   $$
    2(i-1)+(j-i)=i+j-2\le 2j-2
   $$

   letters. Use a spare letter in slot $i$ for that entire summand. The added array corrects the required slice and has zero deletion at every earlier slot. This proves simultaneous lifting.

3. **Resolving the identity.** Subtract proper-output laws while making the residual arrays zero in order of increasing input-set size. Once every smaller array vanishes, the residual on a chosen set is a cycle.
   Split by part 1, padding the output alphabet of each summand to $2D$ letters. On that alphabet prescribe this summand at the chosen input set, zero at the other sets of this size and zero at every smaller set.
   The prescriptions are compatible, also for size zero. Use part 2 on each larger size up to $D$. Subtracting the resulting laws removes the indicated residual without changing any prescriptions already achieved.
   This process terminates after all sets of size at most $D$. $\blacksquare$

---

<a id="9_flags/4_injections::lem::weights"></a>`lem::weights` << [def::array](#9_flags/4_injections::def::array)

**Lemma (From arrays to partial matchings).**
An order-$D$ law from $A$ to $B$ gives weights over $k$ on partial matchings between the two sets. For every injection $\sigma:I\to B$ with $|I|\le D$ the total weight of matchings containing $\sigma$ is its prescribed array coefficient. Write $\Lambda$ for the weighted sum and $x_{ai}$ for the indicator that input $i$ is sent to output $a$. Then

$$
          \Lambda\big((1-\sum_{a\in B} x_{ai})P\big)=0
$$

for each input $i$ and every polynomial of degree at most $D-1$ in these indicators. For a sum of laws equal to the identity law after including their alphabets back in $A$, the sum of their functionals on polynomials of degree at most $D$ in the indicators is evaluation at the identity.

**Proof.**
Use partial matchings of size at most $D$. In decreasing size give each matching the prescribed coefficient of its injection minus the total already assigned to its strict extensions. This works also at size zero.

An indicator monomial is zero or, after removing repetitions, the indicator of containing a particular injection. For at most $D$ slots its sum is the array coefficient just prescribed. If the injection uses $i$ the displayed identity holds pointwise. Otherwise the coefficient is the sum of those of all extensions to $i$ by one-slot deletion. This gives the identity, including for constants when $D\ge1$. The assertion about sums follows on the same monomials, with zero coefficient for any injection using an output outside the given alphabet. $\blacksquare$

---

<a id="9_flags/4_injections::def::moment"></a>`def::moment` << [9_flags/3_gram::def::functions](3_gram.md#9_flags/3_gram::def::functions), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Definition (Ordinary moments).**
Use $k=\mathbb F_p$ and $E=\mathbb F_{p^f}$. A paired space $V$ consists of its primal space and its dual, with the perfect pairing understood. A placement $U\to V$ has primal matrix $A$ and dual map given on rows by multiplication by $B$, with $BA=I$.
For an arbitrary pair $(A,B)$ of the same shapes drop this last requirement. If $(A',B')$ acts next, the composite pair is $(A'A,BB')$.

Fix a finite family of indices $\alpha$, with one ordered source of rank $s_\alpha\le s$ per index, and a degree bound $D$. Let $\mathcal A(V)$ be the direct sum over $\alpha$ of the duals of $\mathcal P_D$ on **all** pairs from that source to $V$.
Let $\mathcal F(V)$ be the free $k$-space on all its indexed placements. Sending each placement to evaluation in its summand gives

$$
 \mu_V:\mathcal F(V)\longrightarrow\mathcal A(V),\qquad L(V)=\operatorname{im}\mu_V .
$$

For a pair $g:V\to W$ and $\nu\in\mathcal A(V)$ the induced functional $g_*\nu\in\mathcal A(W)$ on each summand is

$$
 (g_*\nu)(f)=\nu\big((A,B)\mapsto f(g\circ(A,B))\big).
$$

This is well defined since composition with a fixed pair is linear on prime coordinates. Placements act also on $\mathcal F,L$. The family $L$ is natural, meaning preserved by every placement, and its inclusions are injective.
In fact a placement $V\to W$ admits a linear retraction in each sign, giving a left inverse on $\mathcal A$.

A natural subsystem $N\le\mathcal A$ is a choice of subspace at each paired space preserved by placements. It is generated through rank $u$ if $N(V)$ is the sum of the images of $N(U)$ for paired subframes $U\le V$ of rank at most $u$, in every $V$. In particular $L$ is generated through $s$. The index family is fixed throughout all changes of frames.

---

<a id="9_flags/4_injections::def::block"></a>`def::block` << [def::moment](#9_flags/4_injections::def::moment)

**Definition (Block size).**
With $h_D$ of [spare](3_gram.md#9_flags/3_gram::lem::spare), a support bound $u\ge0$ and degree bound $D\ge0$, define

$$
 x(D,u)=2D+\max\{u,h_D\},\qquad
 y(D,u)=x(D,u)+1.
$$

Take a paired space $V=M\oplus O$ with $\operatorname{rk}M=y(D,u)$ and fix paired bases of $M$. We use $M_i$ for coordinate subframes of $M$ of rank $x(D,u)$, allowing repetitions.

---

<a id="9_flags/4_injections::lem::operators"></a>`lem::operators` << [def::moment](#9_flags/4_injections::def::moment), [def::block](#9_flags/4_injections::def::block)

**Lemma (Two simultaneous interpretations of the operators).**
In this block there exist maps

$$
 P_i:\mathcal A(V)\longrightarrow \mathcal A(M_i\oplus O)
$$

whose sum after inclusion in $\mathcal A(V)$ is the identity. The same maps have the two properties below.

1. For any natural subsystem $N$ generated through $u$, let $W\le V$ be any full frame and $U\le O$ any full frame containing both signed projections of $W$. Then

   $$
    P_i N(W)\ \subseteq\ N(M_i\oplus U)
   $$

   inside $\mathcal A(M_i\oplus O)$.
2. Suppose $V$ is contained in $Y=O\oplus Y_1$ with $M\le Y_1$ and

   $$
    \operatorname{rk}Y_1\ge y(D,u)+\max\{2D,1\} .
   $$

   After inclusion into $\mathcal A(Y)$, each $P_i$ agrees on all of $\mathcal A(V)$ with one signed combination of the restrictions of elements of $\mathrm{SL}_E(Y)$ preserving both lists of $O$ pointwise.

**Proof.**

**The common maps.** Each matrix coefficient of the substitution operator on $\mathcal A$ for a pair $(A,B)$ has prime-coordinate degree at most $D$ in this pair. Indeed a monomial pulls back to a product of at most $D$ linear functions of the input with coefficients linear in the pair. Expressing these input polynomials in a fixed basis of polynomial functions is linear. An unchanged summand in a direct sum merely supplies constants.


Apply part 3 of [deletions](#9_flags/4_injections::lem::deletions) to the identity law on the axes of $M$. Each component $i$ uses output axes spanning a frame $C_i$ of rank $2D$. Choose $M_i$ of rank $x(D,u)$ containing $C_i$. Use the weights of [weights](#9_flags/4_injections::lem::weights) for this component. Each partial matching gives a matrix $A:M\to C_i$ of zeros and ones, with the one in row $a$ and column $j$ if $j$ goes to $a$. Use $B=A^{\mathsf T}$.

Take $P_i$ to be the weighted sum of the pair operators extended by identity on $O$ and included into $M_i\oplus O$. The operators sum to the identity after inclusion into $\mathcal A(V)$ by the degree bound and [weights](#9_flags/4_injections::lem::weights). On each partial matching,

$$
          I-BA=\operatorname{diag}\Big(1-\sum_a x_{aj}\Big)_j.
$$

In particular the errors are linear in the indicators up to a constant. Every prime coordinate of such an error times any polynomial of degree at most $D-1$ in the indicators has weighted sum zero, again by [weights](#9_flags/4_injections::lem::weights).

1. **One bounded support.** Take a generator at $W_0\le W$ of rank $s_0\le u$. Since $W_0\le M\oplus U$, let $(A_0,B_0)$ be its inclusion there. Restrict the pairs with the identity on $U$ to $W_0$. Into $C_i\oplus U$ the new pair and its error are

   $$
       A'=(A\oplus I)A_0,\qquad B'=B_0(B\oplus I),\qquad
       Z'=B_0\big((I-BA)\oplus 0\big)A_0.
   $$


   All three matrices have prime coordinates affine in the indicators. Each coordinate of $Z'$ is a linear combination of the unmatched indicators. Thus [placements](3_gram.md#9_flags/3_gram::cor::placements) applies with the $x(D,u)-2D\ge\max\{s_0,h_D\}$ unused coordinates of $M_i$. On the whole of $\mathcal A(W_0)$ the restriction of $P_i$ agrees with a signed sum of placements $W_0\to M_i\oplus U$, by the operator degree bound. Each carries $N(W_0)$ into $N(M_i\oplus U)$ by naturality. Sum over the generators of $N(W)$.

2. **The whole block.** Apply [placements](3_gram.md#9_flags/3_gram::cor::placements) directly to the original pairs from $M$ to $C_i$, using the paired complement of $C_i$ in $Y_1$ for the extra axes. It has rank at least $y(D,u)>h_D$. One combination of placements $M\to Y_1$ now works on all the tests.
   Extend each placement to an automorphism of $Y_1$ by choosing bases of the paired complements at source and target. There is an unused axis on which to correct the determinant since $\operatorname{rk}Y_1>y(D,u)$. Append the identity on $O$. The same operator degree bound gives agreement on all of $\mathcal A(V)$, independently of any small support. $\blacksquare$
