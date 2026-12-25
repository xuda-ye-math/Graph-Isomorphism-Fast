---
namespace: 9_flags/5_cycles
imports:
  - ../8_chart/1_frames.md
---

# Coprime cycles on finite coefficient groups

A natural vector module has a useful local test. Two coordinate permutations with disjoint supports have differences whose product is zero, since the first difference lands on coordinates fixed by the other permutation. The width test of [HJ](../references.md#references::ref::HJ) measures how many disjoint cycles are needed for this vanishing on more general coefficient groups. We use commuting lifts of the entire family even when the extension over the full scalar does not split.
All groups are finite. Let $E=\mathbb F_q$ of characteristic $p$ and let $\pi:G\to S=\mathrm{SL}_E(V)$ be a cover with $p$-kernel $P$<sup>[cover](../8_chart/1_frames.md#8_chart/1_frames::def::cover)</sup>.

---

<a id="9_flags/5_cycles::lem::complements"></a>`lem::complements`

**Lemma (Simultaneous coprime lifts).**
In any extension with $p$-kernel $R$ and quotient $T$ of order prime to $p$, homomorphic sections exist and any two are conjugate by $R$. If $T$ acts on a $p$-group $U$ and preserves $N\triangleleft U$, then

$$
 C_U(T)\longrightarrow C_{U/N}(T)
$$

is onto.

**Proof.**

Induct on $|R|$. When $R$ is nontrivial, take the characteristic nonzero elementary abelian subgroup $A$ of the center of $R$ killed by $p$. First split modulo $A$, and take the preimage of this complement. A section as a set map $s$ there has factor set $c(g,h)=s(g)s(h)s(gh)^{-1}\in A$, written additively. Associativity gives

$$
 c(g,h)+c(gh,x)=g c(h,x)+c(g,hx).
$$

Averaging in $x$ gives $c(g,h)=b(g)+g b(h)-b(gh)$ for $b(g)$ the average of $c(g,x)$. Left correction by $-b(g)$ gives a homomorphic section.

For conjugacy, first use induction to make the sections agree modulo $A$. Their difference on the left is then a cocycle $a(gh)=a(g)+g a(h)$ in $A$. Averaging gives $a(g)=u-gu$ for $u$ the average of $a(h)$. This is conjugation by $u$. Both averages exist since $|T|$ is invertible on $A$. The trivial-kernel case is immediate.

Finally if $vN$ is fixed, then $vTv^{-1}$ and $T$ are complements in $N\rtimes T$ inside $U\rtimes T$. Conjugate the first to the second by an element of $N$. The corrected representative normalizes $T$ and acts trivially on its projection, so centralizes $T$. $\blacksquare$

---

<a id="9_flags/5_cycles::def::width"></a>`def::width` << [8_chart/1_frames::def::cover](../8_chart/1_frames.md#8_chart/1_frames::def::cover)

**Definition (Disjoint cycle width).**
In an arbitrary basis of $V$, take disjoint coordinate cycles of length three when $p\ne3$ and of length five when $p=3$. They lie in $S$ and generate a subgroup of order prime to $p$. A **simultaneous lift** means the images of these cycles under one homomorphic section of $\pi$ over that subgroup.

A finite abelian $p$-group $M$ with $G$-action has **width at most $d$**, for an integer $d\ge0$, if every such choice of $d+1$ cycles and simultaneous lift satisfies

$$
 \prod_{i=1}^{d+1}(\widehat t_i-1)M=0 .
$$

By [complements](#9_flags/5_cycles::lem::complements) one lift for each scalar family suffices. Larger families then give zero too, by commutation. For a normal kernel $P$ use $M_P=M/\langle um-m:u\in P,\ m\in M\rangle$ for the coinvariants. Their action factors through $S$.

The simultaneous requirement matters. Over $\mathbb F_2$ in dimension at least six take $G$ to be the group of all matrices on $V\oplus V$ of the form

$$
 \begin{pmatrix}g&z\\0&g\end{pmatrix},\qquad g\in S,\quad z\in\operatorname{End}_E V,
$$

with projection to $g$. The diagonal section gives width at most one. Take $t=(123)$ and $u=(456)$ in a basis $e_i$ of $V$, writing the same letters for their diagonal lifts. Let $b$ have identity diagonal blocks and upper block $e_1 e_4^\vee$. If only the first lift is conjugated then

$$
 (btb^{-1}-1)(u-1)(0,e_4)=(e_2-e_1,0).
$$

In reverse order the same two differences give zero on $(0,e_4)$, since $(btb^{-1}-1)(0,e_4)$ has first coordinate supported on the first three axes and second coordinate zero. Thus the two order-three lifts do not commute. Conjugating the entire section would preserve the vanishing.

---

<a id="9_flags/5_cycles::lem::exact"></a>`lem::exact` << [def::width](#9_flags/5_cycles::def::width)

**Lemma (Exact width).**
Width passes to subquotients and to restrictions over supported blocks. A uniform bound on the sections of a finite invariant filtration holds for the whole group.
It is enough to test on a subgroup covering the same scalar. These assertions also hold for one specified family of simultaneous lifts on a filtration stable under those lifts.

**Proof.**

For an operator $t$ of order $b$ prime to $p$ put

$$
 E_t=1-b^{-1}\sum_{i=0}^{b-1}t^i.
$$

Division means multiplication by the inverse modulo the exponent of $M$. The operator is idempotent, zero on the fixed summand, and $t-1=(t-1)E_t$. Conversely $E_t=b^{-1}\sum_i(1-t^i)$ is a multiple of $t-1$.
Thus for commuting operators vanishing of the product of differences is equivalent to vanishing of the product of these idempotents. If the difference product vanishes on each section of a filtration $0=M_0\le\cdots\le M_s=M$, the corresponding idempotent $D=\prod_i E_{\widehat t_i}$ sends $M_j$ into $M_{j-1}$. Hence $D=D^s=0$ for a nonempty filtration. This proves the same bound on $M$ without a factor for the number of layers.
Restriction to supported blocks extends a basis by complementary axes. A lift in any subgroup over that scalar exists and is conjugate to the original lift in the full preimage, by [complements](#9_flags/5_cycles::lem::complements).
The filtration argument for the original group only requires invariance under the chosen lifts. $\blacksquare$

---

<a id="9_flags/5_cycles::lem::coinvariants"></a>`lem::coinvariants` << [def::width](#9_flags/5_cycles::def::width)

**Lemma (Generation before taking coinvariants).**
For a finite $p$-group $P$ acting on a finite abelian $p$-group $M$, a $P$-invariant sum of subgroups mapping onto $M_P$ equals $M$.

**Proof.**

Otherwise the nonzero quotient $Q$ by this sum would have zero coinvariants. Reducing modulo $p$ leaves a nonzero elementary quotient. Its $k$-dual, $k=\mathbb F_p$, has a nonzero fixed vector.
Indeed the number of fixed vectors is divisible by $p$ by orbit counting and includes zero. The resulting invariant nonzero functional on $Q$ contradicts zero coinvariants. $\blacksquare$

---

<a id="9_flags/5_cycles::lem::block_ideal"></a>`lem::block_ideal` << [def::width](#9_flags/5_cycles::def::width), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Lemma (Replacing a cycle in its block).**
Suppose the action factors through the scalar $S$ and has width at most $d$. Take $d+1$ disjoint paired blocks of dimension at least the cycle length $c_p$ ($3$ if $p\ne3$ and $5$ if $p=3$), meaning coordinate blocks in a common basis with the corresponding dual blocks. Choose an arbitrary special linear element supported on each block. The product of their differences is zero.

**Proof.**

On one such block take the indicated coordinate cycle $t$, let $\theta$ be the sum of the dual coordinates on it and put $v=e_1-e_2$ on two consecutive axes. Then $\theta(v)=0$, $\theta t=\theta$ and $tv-v\ne0$. The commutator

$$
 t(1+v\theta)t^{-1}(1+v\theta)^{-1}
     =1+(tv-v)\theta
$$

is a nontrivial transvection. Its special linear conjugates contain every nontrivial transvection by completing the prescribed vector and covector to adapted bases and correcting the determinant on a spare axis, possible already in dimension three. Transvections generate the special linear group by elimination. Hence the normal closure of $t$ is the full block group.

In its integral group ring the two-sided ideal of $t-1$ therefore contains each group difference. This follows by passing to the quotient where $t$ and all its conjugates become one.
Expand the chosen differences in these ideals. Since distinct block groups commute, each summand is a left and right multiple of the original product of cycle differences.
The result follows. Commutation here is in the scalar action. $\blacksquare$

---

<a id="9_flags/5_cycles::lem::controlled_shears"></a>`lem::controlled_shears` << [def::width](#9_flags/5_cycles::def::width), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Lemma (Clearing both signs by the same cycles).**
Write $V=J\oplus B$ in a given basis. Let $A$ be a signed mark of size at most $\dim J$ such that projection to $J$ and to its paired dual is injective on the respective lists. Write $c_p=3$ for $p\ne3$ and $c_p=5$ for $p=3$. Choose $m$ distinct axes of $B$ with $\dim B\ge c_p m$.

There are $m$ disjoint cycles as in [width](#9_flags/5_cycles::def::width), in a single possibly different basis, with the following effect in the given basis. On both lists of $A$ any subproduct sets the corresponding selected coordinates in $B$ to zero and leaves every other coordinate of $B$ unchanged. The coordinates in $J$ may change.

**Proof.**

1. **Separate readings.** Write $X$ for the projection of $A^+$ to $J$, and $L$ for the projection of $A^-$ to $J^\vee$. Choose a subspace $X'$ of the annihilator of $L$ in $J$ of dimension $\dim X$, possible by the size assumption. Take a common complement $Y$ in $J$ to $X$ and $X'$.

   Indeed, modulo their intersection, pair basis vectors of the two disjoint spaces and take the span of the sums, together with a complement to their sum. Lift a basis of this space. In $V=X\oplus B\oplus Y$ the $X$ reading of $A^+$ and the $Y^\vee$ reading of $A^-$ are injective. For the latter use $X'+Y=J$.

2. **Preparing the lists.** Use the shear

   $$
      b=\begin{pmatrix}
          1&0&0\\ H&1&0\\0&K&1
         \end{pmatrix}.
   $$

   This preserves the two readings. It adds $H$ of the first reading to the positive $B$ coordinate and subtracts $K^\vee$ of the second reading from the negative $B^\vee$ coordinate. Thus we can prescribe the two resulting lists of block coordinates as arbitrary linear functions on $A^+,A^-$, independently.

3. **Cycles.** Use separate coordinate blocks of $c_p$ axes in $B$, one per selected axis $i$, containing that axis. Choose a cycle $t_i$ on a basis of its block so that the images of $t_i-1$ in the two actions contain $e_i$ and $e_i^\vee$, respectively. Indeed for the standard cycle the images contain $e_2-e_1$ and $e_2^\vee-e_3^\vee$, which pair to one. A basis change takes this pair to the required pair.

   Prescribe the output of $b$ on each block so that applying $t_i-1$ gives minus the original coordinate of the selected axis times its basis vector, separately on both signs. This is possible by the two image conditions. These prescriptions are simultaneous by part 2. The cycles fix the two readings, so $b^{-1}$ after any subproduct subtracts the same additions on $B$ as before. The conjugates $b^{-1}t_i b$ therefore act as claimed and use one common basis. $\blacksquare$
