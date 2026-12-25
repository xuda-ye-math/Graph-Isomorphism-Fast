---
namespace: 3_interfaces/7_cover
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../1_basics/8_linear.md
  - 6_contracts.md
---

# Actual witnesses and affine restrictions

We use the coefficient construction in [HJ](../references.md#references::ref::HJ) at a representative role. One difficulty is that a permutation action witnessing a chief factor can be available on a subgroup of the role group only. We retain the physical permutation and append a second permutation inducing the required matrix. This gives one cover whose restrictions continue to witness the later affine quotients. Throughout, a program means a straight-line program in supplied generators, inverses and multiplication.

---

<a id="3_interfaces/7_cover::lem::cover"></a>`lem::cover` << [1_basics/1_model::def::cover](../1_basics/1_model.md#1_basics/1_model::def::cover), [3_interfaces/6_contracts::def::witness](6_contracts.md#3_interfaces/6_contracts::def::witness)

**Lemma (Corrected lifts on the alphabet).**
Suppose $A$ acts faithfully on $\Omega$ and $E/F$ is an elementary abelian $p$-chief factor. Write $r:A\to\operatorname{GL}(E/F)$ for conjugation. In polynomial time one can construct $X_0\le A$ satisfying

$$
 r(X_0)=r(A),\qquad X_0\cap\ker r\text{ is nilpotent}.
$$

Each $a\in A$ given as a permutation has a computable $x_0\in X_0$ with $r(x_0)=r(a)$. The module $E/F$ and its dual for $X_0$ have explicit subquotient witnesses on $\Omega$.

**Proof.**

Use [witness](../1_basics/8_linear.md#1_basics/8_linear::lem::witness) with a Sylow $p$-subgroup of $E$. It gives $X$ on $\Omega$ and, for every generator $a_i$ of $A$, a corrected generator $x_i=e_i a_i\in X$ with $e_i\in E$. Thus $r(x_i)=r(a_i)$ since $E$ centralizes $E/F$.
Express $a$ by constructive membership in the $a_i$ and evaluate the same program in the $x_i$. The resulting $x$ has matrix $r(a)$.

Compute $D_X=\ker(r|_X)$ by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). Take $X_0$ with $X=X_0D_X$ and nilpotent intersection by [supplement](../1_basics/2_groups.md#1_basics/2_groups::lem::supplement). Express $x$ in the joint generating list of $X_0,D_X$. In the program replace the generators of $D_X$ by the identity. In the image of $r$ this substitution changes none of the inputs to the program. Evaluation therefore yields $x_0$ with the required matrix. No homomorphic choice of $x_0$ as a function of $a$ is needed.
The original witnesses restrict to $X_0$. All membership calculations have been on permutation groups. $\blacksquare$

---

<a id="3_interfaces/7_cover::lem::lifts"></a>`lem::lifts` << [1_basics/1_model::def::cover](../1_basics/1_model.md#1_basics/1_model::def::cover), [3_interfaces/6_contracts::def::witness](6_contracts.md#3_interfaces/6_contracts::def::witness)

**Lemma (Transported copies).**
Let a supplied permutation group $G$ permute roles with genuine maps of their alphabets transporting the specified elementary abelian chief factors. For each orbit choose a representative $o$ and actual maps $t_i:o\to i$ identifying the corresponding chief factors. Assume that at $o$ all resulting self-maps belong to the given group $A$ there. One can compute a permutation cover $D\to G$ retaining $G$ as its first action, with one witness copy per role and nilpotent kernel.
Take the witness coordinates from the groups $X_0$ of [cover](#3_interfaces/7_cover::lem::cover). Within these coordinates the cover consists exactly of the lifts whose witness matrices agree with the physical maps on each transported chief factor. The same conclusion applies to an allowed representative between two systems after a supplied genuine identification.

**Proof.**

Use [cover](#3_interfaces/7_cover::lem::cover) once per orbit. For a generator $g$ with component $g_i:i\to gi$ the self-map to be lifted at the representative is

$$
 a_i(g)=t_{gi}^{-1}g_i t_i .
$$

Choose $x_i(g)\in X_0$ with $r(x_i(g))=r(a_i(g))$. Let the resulting lift act on the first domain by $g$ and between the copies indexed by $i,gi$ by $x_i(g)$. Include the independent kernels $X_0\cap\ker r$ at the roles.

The identity $a_i(hg)=a_{gi}(h)a_i(g)$ gives compatibility of products. In fact, in the product of two lifts the matrix of $x_{gi}(h)x_i(g)$ is $r(a_i(hg))$, even if the product differs from another representative over $hg$. Every legal first action has a word in the generators, hence a lift by this construction. Two lifts over the same element differ by a tuple of the listed independent kernels. This proves both claims about the cover. The same lift procedure for the given representative and subsequent composition supply the entire permitted coset.

The subquotient maps in the transported charts identify the direct sum of the coefficient modules equivariantly. The witness alphabet is the disjoint union of the indicated copies. The construction takes polynomial time in the list of roles, the permutation domains and the supplied coefficient data. For an elementary abelian normal section of an image one can first refine the preimage with a chief series, use its elementary factors and the resulting flag. The lifts just constructed only assert compatibility of the linear actions.
All offsets are retained on the original coordinates. $\blacksquare$

---

<a id="3_interfaces/7_cover::lem::inherit"></a>`lem::inherit` << [3_interfaces/6_contracts::def::witness](6_contracts.md#3_interfaces/6_contracts::def::witness), [1_basics/1_model::def::cover](../1_basics/1_model.md#1_basics/1_model::def::cover)

**Lemma (Induced witnesses).**
A permutation witness flag for a linear module pulls back to subgroups on the same cover. It induces a flag on invariant subquotients, duals, finite scalar extensions and any fixed tensor power. A constituent of a restriction can always be sourced on a specific original alphabet, or, for tensor powers, on a Cartesian product of the corresponding original alphabets. The linear flag assertions are independent of the kernel size of the cover.
The fine-kernel condition for a witness is used separately where needed. All operations have fixed polynomial cost for fixed tensor arity, measured in the data and the displayed field degrees.

**Proof.**

Pull back generators and their actual actions. Let $V_i$ be the original flag and $R\le S$ invariant for the current subgroup. Use the flag

$$
 \bigl((S\cap V_i)+R\bigr)/R\quad\text{on }S/R .
$$

The map from $S\cap V_i$ to a new grade kills $S\cap V_{i-1}$. It therefore exhibits that grade as a quotient of the image in $V_i/V_{i-1}$. The witness subquotient follows by ordinary inverse images and quotients on the supplied permutation module. The identification with the original matrices is preserved at each step.

Take annihilators in reverse order for duality. A field basis for scalar extension uses copies of the old alphabet. Filter tensor products in one coordinate at a time and use exactness over a field. The tensor of permutation modules is the permutation module on the Cartesian product of the alphabets. Each factor of an invariant tensor subquotient thus has a source on one such product.
If a simple submodule is given, its first nonzero intersection with the flag injects it into the corresponding grade. General simple sections follow by applying the subquotient construction first.

In particular a new simple quotient selected after imposing an affine condition uses the preimage of the **new** group on the original witnesses. Each word still projects to the same first action, and the transported equations for its matrices from [lifts](#3_interfaces/7_cover::lem::lifts) restrict and pass to the quotient. Recomputing a Sylow correction on a newly chosen group is unnecessary.
All maps are obtained by linear algebra on the supplied flags. $\blacksquare$

---

<a id="3_interfaces/7_cover::lem::translations"></a>`lem::translations` << [1_basics/1_model::def::cover](../1_basics/1_model.md#1_basics/1_model::def::cover), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Lemma (Removing a linear kernel).**
Let $J$ act on a prime-field affine space by $jv=\rho(j)v+d(j)$. Suppose $N\triangleleft J$ and $\rho(N)=1$. Write $U_N=d(N)$. An affine transport of $v$ to $w$ can be solved by quotient transport modulo $U_N$ through $J/N$ followed by polynomial work with the original permutations. In particular one may use any supplement of $N$ for the quotient.
If the direction is simple for $J$, then either $U_N=0$ or $N$ is transitive on the affine space.

**Proof.**

The map $d|_N$ is additive and

$$
 d(jnj^{-1})=\rho(j)d(n).
$$

Thus $U_N$ is an invariant prime subspace. To store lifts of a basis, express its vectors as combinations of generator displacements and use the same coefficients as exponents in products of generators of $N$. Their order in the product does not affect the displacement. On the quotient the action factors through $J/N$. Lift a successful element $a$, choose $n\in N$ with $d(n)=w-av$, and use $na$. For the source-group generators correct instead to $v$ and for the target-group generators to $w$. Include the full kernel of $d|_N$ in each group.
It is computed as the kernel of the homogenized action on $N$ by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations).

Every corrected map satisfies the equation. Every solution maps to a quotient solution. Two solutions with the same quotient label differ by the kernel just adjoined. If a supplement is used, take the image of its completed answer in $J/N$ and lift back to all of $J$ before the correction. Simplicity gives the last claim by invariance. $\blacksquare$

---

<a id="3_interfaces/7_cover::lem::successive"></a>`lem::successive` << [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport), [3_interfaces/6_contracts::def::witness](6_contracts.md#3_interfaces/6_contracts::def::witness)

**Lemma (Successive affine quotients).**
A complete affine transport can be computed by at most the original prime dimension many quotient comparisons on each of the source, target and cross runs. Each comparison can use a simple direction for its current group. Alternatively it can use a specified invariant flag of the initial group throughout, one whole grade at a time.

**Proof.**

If the direction is zero, return the entire permitted set. Otherwise after pulling the target back along an allowed representative, choose an invariant proper subspace $W$ of the current direction. In the simple option take it maximal by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). Compare the images of the current points $v,w$ modulo $W$. On success let $a$ be the returned map and $J_1$ the source stabilizer of $v+W$.
On the affine space $v+W$ compare $v$ to $a^{-1}w$ under $J_1$. In the coordinates $v+u\leftrightarrow u$ the action is

$$
 u\longmapsto \rho(j)u+(jv-v),\qquad j\in J_1 .
$$

The term in parentheses belongs to $W$. Thus the remaining operation is genuine affine transport, even if the previous action was linear. For instance, for the linear shear $(x,y)\mapsto (x+y,y)$ over $\mathbb F_p$, the fixed quotient value $y=1$ leaves the translation $x\mapsto x+1$ on the fiber.

A map $b\in J_1$ succeeds on that fiber exactly when $ab$ sends $v$ to $w$. Every solution $g$ of the original comparison gives such a $b=a^{-1}g$ since $g(v+W)=a(v+W)=w+W$. Restore $a$ on the left. For the flag option use each next lower space of the flag. Strict dimension decrease proves termination, also for the zero space.

Every step returns the full group on the entrance domains. Recompress generators and restrict the old flag by [inherit](#3_interfaces/7_cover::lem::inherit). There is no product of search trees across completed quotients. The two homogeneous computations are carried out from their own initial groups, independently of a failure of the cross. $\blacksquare$
