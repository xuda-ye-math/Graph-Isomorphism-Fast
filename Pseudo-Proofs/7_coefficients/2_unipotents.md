---
namespace: 7_coefficients/2_unipotents
imports:
  - ../1_basics/4_classical.md
---

# Characters on small classical subgroups

We develop the maximal-rank argument for the opposite-characteristic step of [HJ](../references.md#references::ref::HJ). For the classical group, write $\ell$ for the defining prime. For the coefficient module, write $p$ for its characteristic. Here $\ell\ne p$. This permits simultaneous diagonalization on elementary abelian $\ell$-subgroups, even if $p$ divides the order of the whole group.

A character with a large matrix rank forces many conjugate weights, and hence a large module. In the other direction, a character of **maximum** occurring rank constrains the action on the remaining coordinates. For a linear group the remaining special linear group already fixes the chosen weight space. In the form cases we first identify the small nonsingular matrix controlling that weight.

---

<a id="7_coefficients/2_unipotents::def::weight"></a>`def::weight` << [1_basics/4_classical::def::models](../1_basics/4_classical.md#1_basics/4_classical::def::models)

**Definition (Opposite characteristic and weights).**
Use a natural perfect classical group $T$ on an $n$-space over $F=\mathbb F_q$ of characteristic $\ell$. Throughout take $n$ sufficiently large for [models](../1_basics/4_classical.md#1_basics/4_classical::def::models) and at least $16$. In the form cases this leaves enough spare hyperbolic pairs for extending lists of length one or two to length three, even after reserving two further dimensions. The parameter $q$ always denotes the **matrix field size**. In the Hermitian case the fixed field has size $\sqrt q$.

Let $M\ne 0$ be a linear representation in characteristic $p\ne\ell$, of dimension $m$. It may be obtained by pullback from a central quotient. Extend its coefficient field to $E$ containing a primitive $\ell$-th root of unity. Fix a nontrivial character $\chi:\mathbb F_\ell^+\to E^\times$.
Use $\operatorname{Tr}$ for the field trace $F\to\mathbb F_\ell$ and $\operatorname{tr}$ for the matrix trace.

For an elementary abelian $\ell$-group $D$, a **weight space** is the simultaneous eigenspace for a character of $D$. An occurring weight has nonzero space. The operators of $D$ commute and are diagonalizable because $X^\ell-1$ has distinct roots in $E$. In particular an occurring weight on a subgroup extends to some occurring weight on the whole $D$.
If an element of $T$ normalizes $D$, it carries every weight space to the space of the transported character.

---

<a id="7_coefficients/2_unipotents::lem::linear"></a>`lem::linear` << [def::weight](#7_coefficients/2_unipotents::def::weight)

**Lemma (Shears in linear type).**
For $T=\operatorname{SL}_n(q)$ let $r$ be the largest occurring character rank on a group of shears for a splitting $F^n=X\oplus Y$. The shear $t:X\to Y$ sends $(x,y)$ to $(x,y+tx)$. Its character with parameter $A:Y\to X$ is $\chi(\operatorname{Tr}\operatorname{tr}(At))$ and its rank is the rank of $A$. Then

$$
 r=O\left(1+\frac{\log(2+m)}{n\log q}\right).
$$

If $r=0$ the group acts trivially. Otherwise some maximum weight occurs with $\dim X=r$. Write $Y=Y_0\oplus D$ with $D=\ker A$. Then $\dim D=n-2r$ and $\operatorname{SL}(D)$ acting identically on $X\oplus Y_0$ fixes the entire weight space, with the trivial group in dimensions zero and one.

**Proof.**

The trace pairing of rectangular matrices in the two directions is perfect, including after taking the field trace. This gives all characters. In a splitting attaining the maximum keep only the shears between the source and target axes of an invertible $r$-minor. On this common subgroup the character is specified by that minor. Reallocate the remaining axes to make the rectangle balanced, of sizes $u,v$ with $u+v=n$ and $|u-v|\le1$.
The restricted character extends to one occurring there and its rank is at least $r$, hence exactly $r$.

The full general linear groups on the two sides are transitive on the rank-$r$ matrices. There are at least

$$
 c\,q^{r(u-r)+r(v-r)+r^2}=c\,q^{r(n-r)}
$$

such matrices for an absolute $c>0$. Indeed choose image and kernel by Gaussian coefficients, each bounded below by its leading power, and an isomorphism on the quotient. The normalized order of $\operatorname{GL}_r(q)$ is at least $\prod_{j\ge1}(1-2^{-j})>0$. Passing to the two special linear groups loses at most $(q-1)^2$ in the orbit size. The two special linear groups act as block diagonal elements of $T$, so all characters in their orbit occur. Thus

$$
              c q^{r(n-r)}\le (q-1)^2m .
$$

Use $n-r\ge n/2$ and take logarithms for the estimate.

At rank zero all elementary transvections act trivially. They generate $T$. For positive rank keep exactly $r$ axes on the source side of a nonsingular minor. Move the other source axes into the target. Extending the restricted character now has rank exactly $r$. Write

$$
 Y=Y_0\oplus D,\qquad D=\ker A,\qquad A|_{Y_0}:Y_0\to X\ \text{invertible}.
$$

Split $D=Fu\oplus D_1$ for any nonzero $u$. Restrict the character to shears from $X$ into $Y_0\oplus D_1$, then enlarge the source to $X\oplus Fu$. An occurring extension now has parameter

$$
 \begin{pmatrix} A|_{Y_0}&0\\ \lambda&\mu\end{pmatrix}
       :Y_0\oplus D_1\longrightarrow X\oplus Fu .
$$

Its rank is $r+\operatorname{rank}\mu$ by the invertibility on $Y_0$. Hence $\mu=0$ by maximality. By simultaneous diagonalization every vector of the original weight space is fixed by every shear $Fu\to D_1$.
Varying the splitting gives the elementary generators of $\operatorname{SL}(D)$. The assertion is also immediate for $\dim D<2$. $\blacksquare$

---

<a id="7_coefficients/2_unipotents::def::parabolic"></a>`def::parabolic` << [def::weight](#7_coefficients/2_unipotents::def::weight)

**Definition (Unipotent coordinates in a space with a form).**
Use the unitary, symplectic or orthogonal model. Choose dual totally isotropic lists spanning $X,X'$ of equal length, totally singular in the quadratic case. Decompose the space in the order $X,W,X'$. Take $\dagger$ to mean conjugate transpose in unitary type and transpose otherwise. Write $\varepsilon=-1$ in symplectic type and $\varepsilon=1$ otherwise. The form matrix, using the polar form in quadratic type, is

$$
 J=\begin{pmatrix}0&0&I\\0&B&0\\\varepsilon I&0&0\end{pmatrix},
 \qquad B^\dagger=\varepsilon B .
$$

For an orthogonal group in characteristic two retain the quadratic form $x^{\mathsf T} y+Q_W(w)$ on vectors $(x,w,y)$ as well. For $t:X'\to W$ and $u:X'\to X$ set

$$
 n(t,u)=
 \begin{pmatrix}I&-\varepsilon t^\dagger B&u\\0&I&t\\0&0&I\end{pmatrix},
 \qquad
 u^\dagger+\varepsilon u=-t^\dagger Bt .
$$

In the orthogonal case with $\ell=2$ impose $u_{ii}=Q_W(t_i)$ for the columns $t_i$ of $t$. Denote the subgroup with $t=0$ by $Z_X$.

---

<a id="7_coefficients/2_unipotents::lem::shape"></a>`lem::shape` << [def::parabolic](#7_coefficients/2_unipotents::def::parabolic)

**Lemma (Group law and membership).**
For each $t$ there is a permitted $u$. The displayed matrices belong to $T$ and form a group with central elementary abelian subgroup $Z_X$. Their law is

$$
 n(t,u)n(s,v)=n(t+s,u+v-\varepsilon t^\dagger Bs).
$$

**Proof.**

For odd $\ell$ take $u=-(\varepsilon/2)t^\dagger Bt$. For even $\ell$ choose one entry from each off-diagonal pair, with the equation specifying the other. The diagonal equation in unitary type is the field trace onto the fixed field, which is surjective. In the remaining cases in characteristic two the polar matrix is alternating, so the diagonal equation is automatic and the additional quadratic values can be imposed.

Multiplying $n^\dagger Jn$ gives $J$ with extra bottom-right block $u^\dagger+\varepsilon u+t^\dagger Bt=0$. For the orthogonal case with $\ell=2$, preservation of the polar form reduces the quadratic test to basis vectors. The last basis block gives precisely the stated diagonal equation. Direct multiplication gives the group law.
Since the matrices form a finite multiplicatively closed set of invertibles containing the identity, they form a group. Taking $t=0$ in the law gives ordinary addition of these $u$-parameters in either order. This proves both centrality and the elementary abelian assertion.

Determinants are one. We verify membership in the derived group in both orthogonal characteristics directly. Work in the abelianization of the full isometry group. In orthogonal type a central parameter $u$ is alternating. For distinct $i,j,k$, conjugate the basic pair $E_{ij}-E_{ji}$ by the isometry acting on $X$ by $I+aE_{ki}$ and on $X'$ by its inverse transpose.
The difference of the two parameters is $a(E_{kj}-E_{jk})$. Thus every central pair has trivial class. For a list shorter than three, this calculation can be made on an extended list with spare hyperbolic pairs.

Modulo these central elements the group law is addition on the columns of $t$. A Levi element with $X$-matrix $A$ acts on them by $t\mapsto t A^{\mathsf T}$. With two indices, elementary additions therefore kill the class of every single column. If the original list has length one, choose a spare hyperbolic pair perpendicular to that column in $W$ and include it in the list.
Such a pair exists in large dimension since removing a vector and a partner costs at most two dimensions. The one-column element then has the same formula, extended by zeros. This proves membership in the derived group. $\blacksquare$

---

<a id="7_coefficients/2_unipotents::def::parameters"></a>`def::parameters` << [def::parabolic](#7_coefficients/2_unipotents::def::parabolic)

**Definition (Rank parameters on the central subgroup).**
Write a character of $Z_X$ at $n(0,u)$ as $\chi(\lambda_A(u))$. Use the following rules.

| Case | Parameter | $\lambda_A(u)$ | Rank |
| --- | --- | --- | --- |
| Odd $\ell$ | $A^\dagger=-\varepsilon A$ | $\operatorname{Tr}\operatorname{tr}(Au)$ | $\operatorname{rank}A$ |
| Even $\ell$, unitary | Hermitian $A$ | $\operatorname{Tr}_{F_0/\mathbb F_2}\operatorname{tr}(Au)$ with $F_0$ the fixed field | $\operatorname{rank}A$ |
| Even $\ell$, symplectic | $A$ modulo alternating matrices | $\operatorname{Tr}\operatorname{tr}(Au)$ | $\operatorname{rank}(A+A^{\mathsf T})$ |
| Even $\ell$, orthogonal | $A$ modulo symmetric matrices | $\operatorname{Tr}\operatorname{tr}(Au)$ | $\operatorname{rank}(A+A^{\mathsf T})$ |

The **rank matrix** is $A$ in the first two cases and the polar matrix $\Delta=A+A^{\mathsf T}$ in the last two. In particular, for symplectic groups in characteristic two the polar matrix alone can lose a character. For example a nonzero diagonal parameter on one axis gives a nontrivial character on that axis but zero polar rank. We always select the weight space by the entire character.

---

<a id="7_coefficients/2_unipotents::lem::rank"></a>`lem::rank` << [def::weight](#7_coefficients/2_unipotents::def::weight), [def::parameters](#7_coefficients/2_unipotents::def::parameters)

**Lemma (Bounded rank in the form cases).**
The rules give all characters without repetition in the indicated parameter spaces. Let $r$ be the greatest occurring rank for any choice of the isotropic lists. In large dimension

$$
 r=O\left(1+\frac{\log(2+m)}{n\log q}\right).
$$

If $r=0$, $T$ acts trivially. Otherwise there is a length-$r$ list with an occurring character whose rank matrix is invertible.

**Proof.**

1. **Character parameters.** For odd $\ell$ the full trace pairing on matrices is nondegenerate and invariant under simultaneous adjoints. The two eigenspaces of the adjoint over the prime field are orthogonal. Restriction to the $-\varepsilon$ eigenspace is therefore nondegenerate. For Hermitian matrices in characteristic two the trace of the product lies in $F_0$.
   The diagonal pairing is the field trace pairing on $F_0$ and the off-diagonal pairs use the nonsingular trace pairing $F\to F_0$. In the last two rows the annihilators of symmetric and of alternating matrices are, respectively, alternating and symmetric, by testing diagonal and paired entries. This proves the parametrization.

2. **Extending to a maximal list.** Extend any list to a maximal one of length $a\ge(n-2)/2$. For the extended list spanning $\widehat X$, one has $Z_X\le Z_{\widehat X}$ by extending $u$ by zeros in a compatible basis. Thus a character restricts by taking the corresponding principal submatrix, also for the polar. A character attaining the maximum extends to an occurring weight on this larger elementary abelian group. Its rank is at least that of the original principal submatrix and hence equals $r$ by maximality.

3. **Orbit size.** The matrices $\operatorname{diag}(g,1,(g^\dagger)^{-1})$ for $g\in\operatorname{SL}_a(q)$ act by congruence on the parameters or their polars. They lie in the natural group, by determinant in unitary type and by perfection inside the isometry group in orthogonal type. Under general linear congruence the radical of a rank-$r$ form can move to any codimension-$r$ subspace. On the quotient the order of the isometry group is at most

   $$
    q^{r+(r-1)+\cdots+1}=q^{r(r+1)/2}.
   $$

   Indeed after $i$ independent basis images have been specified, the prescribed pairings of the next vector with them impose $i$ independent equations, using the linear argument of the pairing. Forgetting the other constraints gives the upper bound.
   With the radical fixed one obtains the general linear orbit of the induced form on the $r$-dimensional quotient by lifting changes of basis there. Thus the estimates of [linear](#7_coefficients/2_unipotents::lem::linear) give a lower bound on the number of forms in the orbit,

   $$
              q^{r(a-r)}\,\frac{|\operatorname{GL}_r(q)|}{q^{r(r+1)/2}}
              \ \ge\ c q^{r(a-r)+r(r-1)/2}.
   $$

   In symplectic characteristic two this merely counts the distinct polars and is still a lower bound on the number of full characters.

   Passing to the special linear group costs a factor at most $q-1$. The exponent before that loss is at least $r(a-1)/2$. Each resulting character has its own nonzero weight space, so the dimension bound gives the estimate.

4. **The two rank cases.** If $r=0$, in symplectic type with $\ell=2$ all weights kill the alternating matrices in $Z_X$. In the other cases they kill all of $Z_X$. On a sufficiently long list the indicated subgroup contains a nonidentity unipotent. This is a noncentral element of the perfect group with simple central quotient, so its normal closure is the whole group. Indeed the normal closure surjects modulo the center, leaving an abelian perfect quotient.
   For $r>0$ choose a complement of the radical of the attaining form or polar and change basis on the maximal list. Restrict the weight to the paired list of the $r$ selected directions. The rank matrix there is invertible. $\blacksquare$
