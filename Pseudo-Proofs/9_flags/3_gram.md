---
namespace: 9_flags/3_gram
imports: []
---

# Linear functionals on the paired placement locus

The moment argument of [HJ](../references.md#references::ref::HJ) requires one combination of placements for a whole space of polynomial tests. We will have some unused coordinates in the target. We can use them to repair the pairing of each individual map, and then remove their contribution to the moments by a second signed sum.

The condition below counts the pairing error as a separate variable of degree one. This stronger input is available for partial permutation matrices, whose pairing errors are diagonal matrices of unmatched indicators. We need no description of the full vanishing ideal of the placement locus.

---

<a id="9_flags/3_gram::def::functions"></a>`def::functions`

**Definition (Degree over the prime field).**
Fix $k=\mathbb F_p$ and $E=\mathbb F_{p^f}$. A polynomial function of degree at most $D$ in a tuple of $E$-entries is a $k$-valued polynomial in their $k$-coordinates of total degree at most $D$, as a function on all tuples.
Write $\mathcal P_D$ for this vector space, zero when $D<0$. For a vector target the definition holds coordinatewise. Linear changes of $k$-coordinates preserve the filtration.

An $s$-frame placement into a paired space of rank $n$ is a pair of matrices $A\in E^{n\times s}$ and $B\in E^{s\times n}$ with $BA=I_s$. Its primal basis is given by the columns of $A$, and its dual basis by the rows of $B$. Allow $s=0$.

---

<a id="9_flags/3_gram::lem::spare"></a>`lem::spare` << [def::functions](#9_flags/3_gram::def::functions)

**Lemma (Evaluation at the zero matrix).**
Let $D,s\ge0$ and put

$$
       h_D=\left\lfloor\frac{D}{f(p-1)}\right\rfloor+1.
$$

If $r\ge\max\{s,h_D\}$, evaluation at the zero $r$ by $s$ matrix on $\mathcal P_D$ is one signed combination of evaluations at matrices of column rank $s$.

**Proof.**
Identify the target with the extension of $E$ of degree $r$ and fix an $E$-linear inclusion $S_1$ of the source. For a field element $z$ put $S_z=zS_1$ by multiplication in this extension. For $z\ne0$ this matrix has column rank $s$. Its entries depend linearly over $k$ on the $fr$ prime coordinates of $z$.

For $P\in\mathcal P_D$ the sum of $P(S_z)$ over all $z$ vanishes in $k$. In each monomial at least one prime coordinate has exponent below $p-1$ since $D<fr(p-1)$. The sum in that coordinate is zero by the power sums in $\mathbb F_p$, including exponent zero. Thus $P(0)=-\sum_{z\ne0}P(S_z)$. $\blacksquare$

---


<a id="9_flags/3_gram::cor::placements"></a>`cor::placements` << [def::functions](#9_flags/3_gram::def::functions)

**Corollary (Repair of the pairing).**
Fix $s,n,D\ge0$. Take a finite weighted list over $k$ of pairs $A\in E^{n\times s}$, $B\in E^{s\times n}$, allowing any total weight. Write $\Lambda$ for summation with these weights. With $Z=I_s-BA$ suppose

$$
               \Lambda\big(z\,P(A,B,Z)\big)=0
$$

for each prime coordinate $z$ of $Z$ and every $P\in\mathcal P_{D-1}$ in the **three** matrices, counting the entries of $Z$ as separate variables. Append $r\ge\max\{s,h_D\}$ zero rows to $A$ and the same number of zero columns to $B$. On all degree-$D$ tests of these enlarged pairs, $\Lambda$ now agrees with one linear combination of evaluations at placements into rank $n+r$.

**Proof.**
Take any full column rank $S\in E^{r\times s}$ and a left inverse $R_S$. For each pair use

$$
       A'=\begin{pmatrix}A\\ S\end{pmatrix},\qquad
       B'=\begin{pmatrix}B& ZR_S\end{pmatrix}.
$$

Then $B'A'=BA+Z=I_s$. For a test $F\in\mathcal P_D$ we have

$$
 \Lambda F(A',B')=
 \Lambda F\left(\begin{pmatrix}A\\S\end{pmatrix},\begin{pmatrix}B&0\end{pmatrix}\right).
$$


Indeed $R_S$ is fixed throughout this weighted sum. Each omitted term contains a prime coordinate of $Z$ times a polynomial of degree at most $D-1$ in the three matrices. The right side is a polynomial of degree at most $D$ in the prime coordinates of $S$. Apply [spare](#9_flags/3_gram::lem::spare) to give its value at $S=0$. The same linear combination on the left involves only genuine placements and works for every $F$. $\blacksquare$
