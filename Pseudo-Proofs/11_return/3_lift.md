---
namespace: 11_return/3_lift
imports:
  - ../1_basics/4_classical.md
  - 1_sizes.md
---

# Transferring cycle support between actual lifts

A width bound for the affine equations of [HJ](../references.md#references::ref::HJ) can first be proved on a subgroup chosen to normalize a Sylow subgroup. The current comparison can act through a different lift of the same prime block. We can transfer the bound when both lifts lie in one group whose kernel over the common prime cover has no section isomorphic to the large projective simple group.

Two features matter. The cycle generators are lifted together. On a module with an invariant flag, one then pays the maximum width of its layers. For a change of lift we will produce a flag on which the new image, paired with the scalar coordinate, is contained in the old one.

---

<a id="11_return/3_lift::def::width"></a>`def::width`

**Definition (Paired action and cycle support).**
Use finite groups and finite-dimensional modules. Fix surjections

$$
     X\xrightarrow{\ \kappa\ }S_0\xrightarrow{\ \pi\ } S=\operatorname{SL}_h(p),
     \qquad h\ge8 ,
$$

where $p$ is prime and $\ker\pi$ is a $p$-group. Let $X$ act on $V$ in characteristic $p$ by $\rho_V$. For a subgroup $Y$ covering $S_0$, the **paired image** is

$$
    \{(\kappa(y),\rho_V(y)):y\in Y\}
       \ \le\ S_0\times\operatorname{GL}(V).
$$

It maps to $S$ by $\pi$ on the first coordinate. An element acts trivially in this image exactly when it has identity $S_0$-coordinate and acts trivially on $V$.

Fix $m$ disjoint coordinate cycles in $S$ of length $r=3$ or $5$, where $r\ne p$. They have determinant one and generate a group $E\cong C_r^m$. A **simultaneous lift** in the paired image is a subgroup mapping isomorphically onto $E$. Use $e_i$ for the unique elements of this subgroup above the specified generators.

For an integer $b\ge0$ say that $Y$ has **width at most $b$ with $p$-kernel** on $V$ if the paired image has $p$-group kernel over $S$ and, for a simultaneous lift of $E$, every character occurring on $V$ is nontrivial on at most $b$ of the $e_i$. We count this support over the algebraic closure. Since $r\ne p$, simultaneous diagonalization gives the equivalent test

$$
        (e_{i_1}-1)\cdots(e_{i_{b+1}}-1)V=0
        \quad\text{for all distinct }i_1,\ldots,i_{b+1}
$$

under the same kernel condition. The test is vacuous for $b\ge m$. Take width zero on the zero module.

---

<a id="11_return/3_lift::lem::flags"></a>`lem::flags` << [def::width](#11_return/3_lift::def::width)

**Lemma (One cycle family).**

1. With the paired $p$-kernel condition, a Sylow $r$-subgroup of the preimage of $E$ in $Y$ maps to a simultaneous lift in the paired image. All simultaneous lifts there are conjugate by the paired kernel over $S$.
2. Width with $p$-kernel passes to invariant subquotients, duals and restrictions still covering the prescribed $S_0$. On a $Y$-invariant flag, if every layer has width at most $b$ with $p$-kernel, so does the original module. The maximum of the bounds suffices.
3. If an additional coordinate of $Y$ covers $S$ with $p$-group kernel and the same scalar map, adding it to the pair preserves these bounds. So does replacing $S_0$ by this coordinate.

**Proof.**

1. **Lifting.**
   A surjection takes a Sylow subgroup onto a Sylow subgroup. In the paired image, the preimage of $E$ has order $|E|$ times a power of $p$. Its Sylow $r$-subgroups therefore have order $|E|$ and project isomorphically to $E$. Given a conjugator $g$ within this preimage, take $e$ in the source Sylow subgroup with the same scalar. Then $ge^{-1}$ lies in the kernel and effects the same conjugacy of subgroups. This conjugacy respects each generator over $E$. Representatives chosen upstairs in $Y$ may still have nontrivial powers and commutators in the kernel invisible to the pair.
2. **Flags.**
   Restriction of a representation to an invariant subquotient takes the paired image to a quotient over $S_0$. Duality inverts characters without changing supports. An actual restriction of the group takes the paired image to a subgroup and part 1 applies.

   For a flag $0=V_0<\cdots<V_d=V$, map the paired image on $V$ to the simultaneous image on the layers $V_i/V_{i-1}$ with the same $S_0$-coordinate. The latter kernel over $S$ embeds into a product of $p$-groups. The kernel of the map between these images is unipotent on $V$, since its elements act trivially on the layers. Each has $p$-power order by the binomial formula. Thus the paired kernel on $V$ is also a $p$-group.

   A simultaneous lift in the paired image on $V$ now acts on every layer through a simultaneous lift there. The character projection for $\chi$ on this one lift $\widetilde E$ is

   $$
        \frac{1}{|E|}\sum_{u\in\widetilde E}\chi(u)^{-1}u_V,
   $$

   where $u_V$ denotes the matrix coordinate of $u$. This projection preserves the flag. A nonzero character space gives a nonzero space on at least one layer by taking the first $V_i$ it meets nontrivially. This proves the maximum bound.
3. **Additional coordinate.**
   The kernel in the simultaneous image embeds in the product of the two kernels, and its lifted $E$ projects isomorphically to a lift in each image. Then project away the old coordinate if desired. $\blacksquare$

---

<a id="11_return/3_lift::rem::joint"></a>`rem::joint`

**Remark (Why use one simultaneous lift).**
Even if separately chosen lifts have the right orders, their difference product can change. Over $\mathbb F_2$ let $A$ be the companion matrix of $t^2+t+1$. Use the group of upper block triangular matrices with two diagonal blocks in $\langle A\rangle$ and arbitrary upper block. Its quotient on the diagonal is $C_3^2$ with a $2$-group kernel. The two layers of the natural module have width one on the diagonal generators. Consider

$$
       g_1=\begin{pmatrix}A&I\\0&I\end{pmatrix},
       \qquad
       g_2=\begin{pmatrix}I&0\\0&A\end{pmatrix}.
$$

Both have order three, since $I+A+A^2=0$. They fail to commute and

$$
       (g_1-I)(g_2-I)=\begin{pmatrix}0&A-I\\0&0\end{pmatrix}.
$$

On the commuting diagonal lifts the product is zero, as on every simultaneous lift by conjugacy.

---

<a id="11_return/3_lift::def::comparison"></a>`def::comparison` << [def::width](#11_return/3_lift::def::width)

**Definition (Comparison of two lifts).**
In [width](#11_return/3_lift::def::width) write $T=\ker\kappa$ and $S_*=\operatorname{PSL}_h(p)$. Assume $T$ has no $S_*$ section. Within $X$ fix a minimal lift $L$ over $S$ mapping onto $S_0$. Assume $L$ has width at most $b$ with $p$-kernel on $V$.

We have $X=TL$ even if $T\cap L$ is nontrivial. Put $n=\dim V$. Require

$$
        m>12b,\qquad \binom h2\log p>4\log(2+n).
$$

In applications $S_0$ is minimal over $S$, so a minimal lift onto $S_0$ is minimal over $S$. The conditions hold for $\log(2+n)=O_A(k)$, $m=\Omega(h)$ and $b\le k^{1/10}$ at a heavy prime entrance by [margins](1_sizes.md#11_return/1_sizes::lem::margins).

---

<a id="11_return/3_lift::lem::isotypes"></a>`lem::isotypes` << [def::comparison](#11_return/3_lift::def::comparison)

**Lemma (The preferred lift preserves every isotype).**
For an absolute simple $X$-constituent $W$ of $V$ and $N\triangleleft X$ contained in $T$, the restriction $W|_N$ is semisimple. The group $L$ preserves each of its isotypic summands.

**Proof.**

The sum of all simple $N$-submodules is nonzero and $X$-invariant, hence all of $W$. The nonzero isotypic summands are permuted by $X$. Fix one of them, $D$.

**Generators moving one summand.** Let $E'$ be the simultaneous lift in the paired image of $L$ on $W$. It acts on the summands by its matrix coordinate. Its characters on $W$ have support at most $b$ by [flags](#11_return/3_lift::lem::flags). Let $B$ be the stabilizer of $D$ in $E'$ and take a nonzero $B$-eigenvector $v\in D$ of character $\lambda$. For each extension $\chi$ of $\lambda$ to $E'$ the vector

$$
           \sum_{tB\in E'/B}\chi(t)^{-1}t v
$$

is well defined and nonzero, since the terms lie in distinct summands. It has character $\chi$. Extensions exist by extending a basis in this elementary abelian group. If $d_D$ generators move $D$, the expected support of a uniform extension satisfies

$$
             (1-1/r)d_D\le b .
$$

Indeed each generator outside $B$ takes every $r$-th root equally often. Thus $d_D\le 3b/2$, also for every conjugated lift with the conjugated generators.

**From cycles to transvections.** Let $U$ be the image in $S$ of the stabilizer $L_D$. Choose a uniform conjugator in $L$ and a uniform generator. Its scalar is uniform in the conjugacy class of one cycle, since the cycles are conjugate in $S$ by basis permutations adjusted in determinant on a spare axis. Preservation of the summand implies membership of this scalar in $U$. Thus at most a fraction $3b/(2m)$ of the class lies outside $U$. The same bound holds on the inverse class since $U$ is a subgroup.

Let $c$ be one cycle and take a nonzero linear form $\lambda$ supported off its axes and a basis vector $v$ on that cycle. Then

$$
     c(1+v\lambda)c^{-1}(1-v\lambda)
                  =1+(cv-v)\lambda .
$$

This is a transvection, written as a product of a cycle and a conjugate of its inverse. All transvections are conjugate in $S$ by a change of basis with determinant adjusted on an unused axis. Conjugating this formula uniformly and using a union bound shows that at most $3b/m$ of them are outside $U$.

For each nonzero vector $a$ consider

$$
            B_a=\{1+a\mu:\mu(a)=0\}.
$$

A nonidentity transvection occurs in exactly $p-1$ of these indexed groups, once for each generator of its image line after subtracting the identity. Each $B_a$ has size $p^{h-1}$ and contains the identity of $U$, so its mean missing fraction is at most $3b/m$. When $B_a\not\le U$, its missing fraction is at least $1-1/p$. Hence

$$
       \Pr_{a\ne0}(B_a\not\le U)\le\frac{3b}{m(1-1/p)}<\frac12 .
$$

The vectors with $B_a\le U$ span the space, since a hyperplane contains fewer than half of the nonzero vectors. Choose a basis among them. Then $U$ contains all elementary transvections in these coordinates and equals $S$. Minimality implies $L_D=L$. $\blacksquare$

---

<a id="11_return/3_lift::lem::centralization"></a>`lem::centralization` << [def::comparison](#11_return/3_lift::def::comparison)

**Lemma (Centralization on one simple factor).**
On every absolute simple $X$-constituent $W$ of $V$, the images of $L$ and $T$ commute.

**Proof.**

1. **Reduce to a central extension of a minimal normal subgroup.**
   Replace $X$ by its paired image on $(S_0,W)$ and use the same letters for the images. Then $T$ acts faithfully on $W$, and minimality of $L$ over $S$ persists by taking preimages. The isotype assertion [isotypes](#11_return/3_lift::lem::isotypes) applies in this image by inflating its normal subgroups.

   We have $X=TL$. Choose a maximal $X$-normal $Z\le T$ centralized by $L$. Suppose $Z<T$ and take $N/Z$ minimal nontrivial $X/Z$-normal inside $T/Z$. We will show that $L$ centralizes $N$, contradicting maximality. Put

   $$
     D=\langle t[l,a]t^{-1}:t\in T,\ l\in L,\ a\in N\rangle,
     \qquad [l,a]=lal^{-1}a^{-1}.
   $$

   By construction $T$ normalizes $D$, and so does $L$ since $T,N$ are normal. Hence $D$ is normal in $X$. Both $l$ and $al^{-1}a^{-1}$ centralize $Z$ since $Z$ is normal. So do all $T$-conjugates of their product, giving $[D,Z]=1$.

   If $[L,N]\le Z$, then for fixed $a\in N$ the commutators $[l,a]$ lie in the center of $Z$. The map $l\mapsto[l,a]$ is then a homomorphism because $L$ centralizes $Z$ and these commutators commute. It is trivial by perfection of $L$ from [minimal](1_sizes.md#11_return/1_sizes::lem::minimal), contrary to maximality of $Z$. Hence $DZ/Z$ is a nontrivial normal subgroup inside $N/Z$, giving $DZ=N$ and

   $$
      D/(D\cap Z)\cong N/Z,\qquad D\cap Z\le Z(D).
   $$

   The group $N/Z$ is elementary abelian or a product of isomorphic nonabelian simple groups. To see this, take a minimal normal subgroup of $N/Z$. Its distinct $X/Z$-conjugates commute pairwise by minimality and generate $N/Z$. Take a maximal direct product from them. A remaining conjugate intersects this product trivially or is contained in it by minimality. This proves the direct product description, and a normal subgroup of one direct factor is normal in the product, proving simplicity of each factor.

2. **Pass to one irreducible image.**
   Take a simple $D$-summand $Y$ of $W$ and let $D_1$ be the image of $D$ in $\operatorname{GL}(Y)$. By [isotypes](#11_return/3_lift::lem::isotypes), $lY$ is equivalent to $Y$ for each $l\in L$. In particular the kernel of the action of $D$ on $Y$ is $L$-invariant.

   The resulting automorphism of $D_1$ is implemented by a linear isomorphism of $Y$. Compose $l:Y\to lY$ with a $D$-isomorphism back to $Y$.

   Schur's lemma makes $Z(D_1)$ scalar, hence fixed pointwise. As $D\cap Z$ has central image, $J=D_1/Z(D_1)$ is a quotient of $N/Z$. We show that $L$ acts trivially on $J$, which is immediate if $J=1$.

3. **Elementary quotient.**
   If $J$ is elementary abelian of prime $\ell$, the commutator of representatives is a nondegenerate alternating pairing into scalar $\ell$-th roots of unity. It is bilinear because the commutators are central, and its radical is zero by definition of $J$. For $\ell=p$ this forces $J=1$. Otherwise, one matrix representing each element of $J$ gives eigenvectors for conjugation by $J$, with distinct characters by nondegeneracy. Thus

   $$
            |J|\le(\dim Y)^2,\qquad
            \dim_{\mathbb F_\ell}J\le 2\log_\ell n .
   $$

   By [valuation](1_sizes.md#11_return/1_sizes::lem::valuation), $\ell_p(\operatorname{Aut}(J))\le4\log n<\ell_p(S_*)$. A nontrivial action of $L$ would have an $S_*$ section by [minimal](1_sizes.md#11_return/1_sizes::lem::minimal), which is impossible.

4. **Nonabelian quotient.**
   In the nonabelian case $J=Q^s$ with $Q$ nonabelian simple, since a normal subgroup of a product of nonabelian simple groups is a product of factors. In fact a nontrivial projection of a normal subgroup to one factor gives the entire factor by commutators with it. In $D_1$ take the stable derived groups of the preimages of the $s$ factors. Each covers its factor. They commute because their commutators are central and each is perfect. Together with the center they generate $D_1$.

   The simple module $Y$ is therefore a tensor product of simple modules for these groups and a scalar factor. Indeed pull back to their direct product. Restriction to the first factor is semisimple by the socle argument, with just one isotype since all other factors commute with it. Evaluation identifies the module with the tensor of that simple type and its multiplicity space, on which the remaining factors act irreducibly. Repeat. Every perfect factor acts nontrivially by the definition of $D_1$, so each such dimension is at least two. Therefore $s\le\log n$.

   The factor permutation action of $L$ is trivial since any nontrivial image would have an $S_*$ section, whereas

   $$
        \ell_p(\operatorname{Sym}(s))\le s\frac{\log p}{p-1}\le s\le\log n<\ell_p(S_*).
   $$

   On each factor the outer image is solvable by [outer](../1_basics/4_classical.md#1_basics/4_classical::lem::outer), hence trivial by perfection. The remaining image in $Q$ cannot have $S_*$ as a section, since $Q$ is a section of $T$. This again forces triviality.

5. **Restore the center.**
   Automorphisms of $D_1$ inducing identity on $J$ and on the center $Z(D_1)$ inject into the abelian group $\operatorname{Hom}(J,Z(D_1))$ by the differences $g\mapsto\sigma(g)g^{-1}$. Hence $L$ centralizes $D_1$.

   This holds on every isotype, so $[L,D]$ acts trivially on $W$. By faithfulness on $T$, $L$ centralizes $D$ and thus $N=DZ$. This contradiction proves $Z=T$. $\blacksquare$

---

<a id="11_return/3_lift::thm::change"></a>`thm::change` << [def::comparison](#11_return/3_lift::def::comparison), [def::width](#11_return/3_lift::def::width)

**Theorem (Change of lift).**
In the comparison of two lifts, let $Y\le X$ map onto $S_0$ and have no nontrivial quotient isomorphic to a section of $T$. Then $Y$ has width at most $b$ with $p$-kernel on $V$ and on each of its invariant subquotients. In particular this holds for any other minimal lift over $S$ mapping onto $S_0$.

**Proof.**

Take an $X$-composition series on $V$ over the algebraic closure, with simple layers $W_i$. Use the joint map

$$
       \psi:X\longrightarrow S_0\times\prod_i\operatorname{GL}(W_i)
$$

with first coordinate $\kappa$ and remaining coordinates the layer actions. By [centralization](#11_return/3_lift::lem::centralization), $\psi(T)$ commutes with $\psi(L)$. Since $X=TL$, the subgroup $\psi(L)$ is normal in $\psi(X)$ and $\psi(X)/\psi(L)$ is an image of $T$. The map

$$
       Y\longrightarrow\psi(X)/\psi(L)
$$

has image both a quotient of $Y$ and a section of $T$. By hypothesis it is trivial. Thus $\psi(Y)\le\psi(L)$ on **all layers together**, with the same $S_0$-coordinate.

The paired image $\psi(L)$ on the direct sum has $p$-kernel and width at most $b$ by [flags](#11_return/3_lift::lem::flags). Its subgroup $\psi(Y)$ still covers $S_0$ and has the same bounds. Apply [flags](#11_return/3_lift::lem::flags) to this flag for $Y$ and then to its invariant subquotients. Scalar extension leaves the paired kernel unchanged. Finally every nontrivial quotient of another minimal lift has $S_*$ as a section by [minimal](1_sizes.md#11_return/1_sizes::lem::minimal), so cannot be a section of $T$. $\blacksquare$
