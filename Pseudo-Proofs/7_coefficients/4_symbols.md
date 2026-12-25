---
namespace: 7_coefficients/4_symbols
imports:
  - ../1_basics/4_classical.md
  - 2_unipotents.md
---

# Fourth powers of opposite-characteristic weights

In the linear case a special linear group on the remaining summand fixes the whole selected weight space by [linear](2_unipotents.md#7_coefficients/2_unipotents::lem::linear). In the form cases a nontrivial action can remain. We show how to isolate that action on one tensor factor and find a fixed line in its fourth tensor power. The translates of the line by suitable operators span the power, and each translate is fixed by a group omitting only a few extra dimensions.

This is the four-place argument of [HJ](../references.md#references::ref::HJ). All actual transport uses the diagonal action on the four tensor places. Independent operators in those places serve only to prove a span.

---

<a id="7_coefficients/4_symbols::def::space"></a>`def::space` << [7_coefficients/2_unipotents::def::weight](2_unipotents.md#7_coefficients/2_unipotents::def::weight), [7_coefficients/2_unipotents::def::parabolic](2_unipotents.md#7_coefficients/2_unipotents::def::parabolic), [7_coefficients/2_unipotents::def::parameters](2_unipotents.md#7_coefficients/2_unipotents::def::parameters)

**Definition (Operators on a maximal weight).**
Use a group with a form and a positive rank $r$ as in [rank](2_unipotents.md#7_coefficients/2_unipotents::lem::rank). Fix its length-$r$ choice with rank matrix invertible and write $B_A$ for the full weight space with parameter $A$. Let

$$
   D=\operatorname{Hom}_F(X',W)
$$

viewed over $\mathbb F_\ell$. For each $t\in D$ choose $u_t$ satisfying the unipotent equations. Take $u_0=0$, and for odd $\ell$ use $u_t=-(\varepsilon/2)t^\dagger Bt$. In even characteristic take $u_t=0$ whenever the columns of $t$ span a totally isotropic space, totally singular in the quadratic case.
Write $L_t$ for the operator of $n(t,u_t)$ on $B_A$, called the symbol of $t$ here. This is defined since $Z_X$ is central in the unipotent group. Changing $u_t$ to another allowed choice multiplies $L_t$ by the scalar prescribed by the weight on their central difference.

---

<a id="7_coefficients/4_symbols::lem::algebra"></a>`lem::algebra` << [def::space](#7_coefficients/4_symbols::def::space)

**Lemma (Matrix algebra on a weight space).**
There is an alternating nonsingular prime-field pairing $b$ on $D$ with

$$
 L_tL_s=\alpha(t,s)L_{t+s},\qquad
 L_tL_sL_t^{-1}L_s^{-1}=\chi(b(t,s))\,I.
$$

For odd $\ell$ one has $\alpha(t,s)=\chi(b(t,s)/2)$. For $\ell=2$ the multipliers are signs. Over an algebraic closure of the coefficient field,

$$
            B_A=H\otimes D_0,\qquad
            \operatorname{span}\{L_t:t\in D\}=\operatorname{End}(H)\otimes 1,
            \qquad (\dim H)^2=|D|.
$$

On a subgroup of $D$ on which the symbols multiply genuinely, meaning $\alpha(t,s)=1$ there, every character occurs on $H$ with the same positive multiplicity.

**Proof.**

1. **Multiplication and pairing.** By [shape](2_unipotents.md#7_coefficients/2_unipotents::lem::shape) the arguments of $\chi$ in the product and commutator are respectively

   $$
    \lambda_A(u_t+u_s-u_{t+s}-\varepsilon t^\dagger Bs),\qquad
    \lambda_A(\varepsilon(s^\dagger Bt-t^\dagger Bs)).
   $$

   The second defines $b(t,s)$. For odd $\ell$ the first is $b(t,s)/2$. Taking adjoints in the trace uses $B^\dagger=\varepsilon B$ and $A^\dagger=-\varepsilon A$, so the two cross terms have opposite traces before subtraction. Thus

   $$
    b(t,s)=2\varepsilon\operatorname{Tr}\operatorname{tr}(A s^\dagger Bt).
   $$

   In even characteristic the two formulas are

   $$
    b(t,s)=
    \begin{cases}
    \operatorname{Tr}\operatorname{tr}(A t^\dagger Bs)&\text{unitary},\\
    \operatorname{Tr}\operatorname{tr}(\Delta t^t Bs)&\text{symplectic or orthogonal}.
    \end{cases}
   $$

   In unitary type the two terms of the commutator supply a trace from $F$ to its fixed field, followed by the trace to $\mathbb F_2$. For the other two types transposing one term replaces $A$ by $A^t$. The formula before simplification gives alternation. Nondegeneracy follows from the invertible rank matrix, the nonsingular $B$ and nondegeneracy of the field trace pairing on matrix entries.

2. **Simplicity.** Let $\mathcal R$ be the span of the $L_t$ over the algebraic closure. It is an algebra by the multiplication rule. The $L_t$ are linearly independent, since conjugation by the $L_s$ assigns them distinct simultaneous characters by nondegeneracy. Any nonzero two-sided ideal is invariant under these conjugations.
   In fact conjugation by $L_s$ multiplies $L_t$ by $\chi(b(s,t))$. For a nonzero element $Z=\sum_t z_t L_t$ of the ideal and $z_a\ne0$, the average

   $$
           |D|^{-1}\sum_{s\in D} \chi(-b(s,a))L_s Z L_s^{-1}=z_a L_a
   $$

   lies in the ideal. Here $|D|$ is invertible in characteristic $p$. The inverse of $z_a L_a$ is in $\mathcal R$ by the multiplication rule, so $\mathcal R$ is simple.

3. **Matrix units.** Take a minimal nonzero invariant subspace $H$. The restriction $\mathcal R\to\operatorname{End}(H)$ is injective by simplicity. It is onto as follows. Every endomorphism commuting with $\mathcal R$ on $H$ is scalar since one eigenspace is nonzero and invariant. For independent $h_1,\ldots,h_d$ of $H$ one can prescribe their images simultaneously by an element of $\mathcal R$.
   For $d=1$ this is irreducibility. Given surjectivity for the first $d-1$, look at the possible images of $h_d$ while killing the earlier vectors. They are an invariant subspace. If zero, the image of $h_d$ would be an $\mathcal R$-linear function of the first $d-1$ images, hence their linear combination with scalar coefficients. Applying this at the identity contradicts independence.
   Thus the final image can be adjusted arbitrarily. Taking a basis proves surjectivity.

   Consequently $(\dim H)^2=|D|$. On $B_A$ take $D_0=e_{11} B_A$ for matrix units $e_{ij}$ of $\mathcal R$. The maps $e_{i1}$ identify this space with the summands $e_{ii}B_A$, giving the displayed tensor identification with $\mathcal R$ acting on the first place.

4. **Character counts.** For an additive subgroup on which the operators multiply genuinely, if $h$ has weight $\theta$ then $L_sh$ has weight $u\mapsto\theta(u)\chi(b(u,s))$. All characters occur as such twists since every linear functional on a subspace extends and $b$ is nonsingular. Thus the character dimensions on $H$ are all equal. $\blacksquare$

---

<a id="7_coefficients/4_symbols::lem::complement"></a>`lem::complement` << [def::space](#7_coefficients/4_symbols::def::space), [1_basics/4_classical::def::models](../1_basics/4_classical.md#1_basics/4_classical::def::models)

**Lemma (The action on the complementary summand).**
Suppose $W$ has sufficiently large dimension. The natural perfect group $T'$ on $W$, acting identically on $X,X'$, preserves $B_A$ and acts there on $H$ alone in the decomposition of [algebra](#7_coefficients/4_symbols::lem::algebra). Every other group commuting with the operators of $T$ acts on $D_0$ alone.

**Proof.**

1. **The first algebra.** The group $T'$ centralizes $Z_X$. Write $G_g$ for the action of $g\in T'$ on $B_A$.
   Conjugation by $g$ sends $n(t,u_t)$ to $n(gt,u_t)$, hence sends $L_t$ to $L_{gt}$ for odd $\ell$ and to a sign times $L_{gt}$ for even $\ell$. Thus $G_g$ normalizes $\mathcal R=\operatorname{End}(H)\otimes 1$.

   If $G_g e=e$ for some nonzero $e\in\mathcal R$, then $G_g\in\mathcal R$. Indeed $\mathcal R e\mathcal R=\mathcal R$ by simplicity, and for $a,b\in\mathcal R$ we have

   $$
            G_g a e b=(G_g a G_g^{-1})e b\in\mathcal R.
   $$

   Apply this to a sum representing the identity.

2. **The enlarged central subgroup.** Choose a two-dimensional totally isotropic $Y\le W$, totally singular in quadratic type, with partners. Use $D_Y=\operatorname{Hom}(X',Y)$. The matrices $n(t,0)$ for $t\in D_Y$ give the cross entries of the enlarged central subgroup $Z_{X+Y}$. They form an additive subgroup on which the operators multiply genuinely. Hence $H^{D_Y}\ne0$ by [algebra](#7_coefficients/4_symbols::lem::algebra).
   The subspace $H^{D_Y}\otimes D_0$ has the prescribed weight on $Z_X$ and trivial character on all these cross entries.

   The parameters on $X+Y$ have a block on $X$, a block on $Y$ and cross entries. The operators just imposed kill the cross entries of the character on the indicated fixed space. Now restrict to the part $Z_Y$ in the enlarged central subgroup. In symplectic type with $\ell=2$ take only the alternating matrices there. This subgroup acts trivially on $H^{D_Y}\otimes D_0$. Indeed any nontrivial weight on it extends on the commuting enlarged central subgroup, with the cross entries still zero.
   The rank matrix in the enlarged list would then be block diagonal, invertible of rank $r$ on $X$ with a nonzero block on $Y$. In the polar cases the cross entries test exactly the off-diagonal polar block. For a symplectic group with $\ell=2$, nontriviality on the alternating subgroup ensures that the new polar block is nonzero. In every case the rank would exceed $r$, contradicting maximality.

3. **Normal generation.** Take $e=|D_Y|^{-1}\sum_{t\in D_Y}L_t$. It is the nonzero projector onto $H^{D_Y}\otimes D_0$. The subgroup tested in part 2 contains a nonidentity unipotent $g$ of $T'$. Then $G_g e=e$. By part 1, $G_g\in\mathcal R$. The elements whose operators lie in $\mathcal R$ form a normal subgroup since $T'$ normalizes this algebra. They are all of $T'$ by perfection, simplicity modulo the center and noncentrality of $g$.

   Finally a commuting action preserves $B_A$ and commutes with the matrix units in $\mathcal R$, hence acts on $D_0$ alone. $\blacksquare$

---

<a id="7_coefficients/4_symbols::lem::four"></a>`lem::four` << [def::space](#7_coefficients/4_symbols::def::space), [1_basics/4_classical::def::models](../1_basics/4_classical.md#1_basics/4_classical::def::models)

**Lemma (A line in the fourth tensor power).**
Under [complement](#7_coefficients/4_symbols::lem::complement), suppose $\dim W\ge 4r+n_0$ where $n_0$ is a sufficiently large absolute floor for the natural perfect groups. Then $H^{\otimes4}$ has a basis of vectors each fixed by a full supported perfect subgroup of $T'$ obtained by removing a nonsingular space of dimension at most $4r$.

**Proof.**

For $\mathbf t=(t_1,t_2,t_3,t_4)\in D^4$ take the operator $\bigotimes_{i=1}^4 L_{t_i}$ on $H^{\otimes4}$, using the first factor action from [algebra](#7_coefficients/4_symbols::lem::algebra). The commutator form on $D^4$ is the orthogonal sum of four copies of $b$. Its nondegeneracy gives the same character count as in [algebra](#7_coefficients/4_symbols::lem::algebra).

For odd $\ell$ choose $a,c\in\mathbb F_\ell$ with $a^2+c^2=-1$. The sets of squares and of $-1$ minus squares each have size $(\ell+1)/2$, so they intersect. In $\mathbb F_\ell^4$ the vectors

$$
     (1,0,a,c),\qquad (0,1,-c,a)
$$

are orthogonal and isotropic for the dot product. Their span tensored with $D$ has dimension half that of $D^4$ and the summed pairing vanishes on it. The formula for $\alpha$ gives genuine multiplication there. For $\ell=2$ use $(t,s,t,s)$ for arbitrary $s,t$ in $D$. Pairwise cancellation of signs gives genuine multiplication again.

In either case the chosen additive subgroup has order $|D|^2=\dim H^{\otimes4}$. Since all its characters occur with equal multiplicity, each occurs exactly once. Its fixed space is a line. The diagonal $T'$ action preserves this line because it normalizes the subgroup of tensor symbols, with all possible signs in the even case canceled in pairs. Perfection makes its action on the line trivial.

Write $\Lambda$ for this additive subgroup of $D^4$. In either construction its first two coordinates $(u,v)$ range freely over $D^2$. For a nonzero fixed vector $w$ take

$$
             w_{s,t}=(L_s\otimes L_t\otimes 1\otimes1)w,\qquad s,t\in D .
$$

By the commutator rule these vectors have characters $\chi(b(u,s)+b(v,t))$ of $\Lambda$. These are distinct by nonsingularity, giving a basis by the dimension count. An element of $T'$ fixing all columns of $s,t$ commutes with the two symbols, since conjugation then leaves the chosen upper-right parameters unchanged too. Thus it fixes $w_{s,t}$.

The columns span at most $2r$ dimensions. Enlarge this span to a nonsingular subspace by adjoining dual partners to a basis of its radical. Such partners exist since the ambient form is nonsingular. To see that adding them suffices, take a nonsingular complement of the radical in the span and choose the partners perpendicular to that complement.
Pairing first with the radical and then with the partners proves nonsingularity of their joint space. This costs at most $2r$ further dimensions and the perfect group on the orthogonal complement fixes the vector. $\blacksquare$


---

<a id="7_coefficients/4_symbols::thm::symbol"></a>`thm::symbol` << [7_coefficients/2_unipotents::def::weight](2_unipotents.md#7_coefficients/2_unipotents::def::weight), [1_basics/4_classical::def::models](../1_basics/4_classical.md#1_basics/4_classical::def::models)

**Theorem (A computable weight for the product).**
Let $T_0$ be a product of at most $P$ natural perfect groups in characteristics different from $p$, with parameters satisfying

$$
 P\ge 2,\qquad n_i\ge k/P,\qquad n_i\log q_i\le Pk,\qquad
 \log q_i\le P,\qquad \log p\le Pk.
$$

Let $M\ne0$ be a supplied $\mathbb F_p T_0$-module of dimension at most $2^{Pk}$. Suppose natural generators and elements of the indicated unipotent subgroups can be evaluated in the module. At a polynomial floor in $P$ one can find a field extension $E$ and a nonzero subspace $B_0\le E\otimes M$ selected by commuting weight projections, with the following properties.

1. One supported perfect group in each factor, omitting $P^{O(1)}$ dimensions there, preserves $B_0$.
2. Over the algebraic closure there is a decomposition $B_0=H_0\otimes D_0$. These supported groups act on $H_0$ alone. Operators of the group algebra preserving $B_0$ induce $\operatorname{End}(H_0)\otimes 1$ as a subalgebra. Every group commuting with the whole given action therefore acts on $D_0$ alone.
3. The fourth power $H_0^{\otimes4}$ is spanned by vectors fixed by further full supported perfect groups. The total omissions per factor stay $P^{O(1)}$. If an entire factor acts trivially at entry to its weight test, one may retain that factor in full.
4. The construction costs $2^{P^{O(1)} k}$ times a polynomial in the input and the costs of the given evaluations. It computes the full weight subspace and allows enumeration of the supporting frames. It does not require the tensor decomposition over the algebraic closure.

**Proof.**

1. **Existence of the supported groups.** Process the factors in order on the whole space left by the previous weight tests. Other factors commute with every weight projection. The estimates in [linear](2_unipotents.md#7_coefficients/2_unipotents::lem::linear) and [rank](2_unipotents.md#7_coefficients/2_unipotents::lem::rank) give a common search bound

   $$
    r_0=\lceil 32(1+P^2)\rceil .
   $$

   Indeed the general linear order factor in those estimates is at least $1/4$, by keeping $1-1/2$ and using $\prod_{j\ge2}(1-2^{-j})\ge 1-\sum_{j\ge2}2^{-j}$. For $n_i\ge8$ the exponent before passing to special linear groups is at least $r n_i/8$ in both estimates. The loss in orbit size is at most $q_i^2$. Thus

   $$
                   r n_i/8\le Pk/\log q_i+4 ,
   $$

   which suffices since $n_i\ge k/P$.
   In linear type the supporting group fixes the whole selected space, so its $H$ factor is one-dimensional. The same conclusion with the whole natural group holds in rank zero. In the remaining cases apply [algebra](#7_coefficients/4_symbols::lem::algebra), [complement](#7_coefficients/4_symbols::lem::complement) and [four](#7_coefficients/4_symbols::lem::four).
   Take the floor large enough that the remaining natural summands have all the indicated spare pairs and large dimensions.

2. **The matrix factors.** After each step the following factors act only on the multiplicity space for the preceding operators. Thus the next projection has the form $1\otimes e$ on this decomposition and the existence and rank of a weight are exactly those for the multiplicity action. The new full matrix algebra acts on another tensor factor. At the end take their tensor product to obtain $H_0$.

3. **Fourth powers.** If the successive first spaces are $H_i$, the equivariant reordering

   $$
                   H_0^{\otimes4}
                     =\left(\bigotimes_i H_i\right)^{\otimes4}
                     \ \cong\ \bigotimes_i H_i^{\otimes4}
   $$

   lets us take tensor products of the individual spanning vectors. Each product is fixed by the product of its associated supported groups. This uses four tensor places in total, independently of the number of factors. The projection to $B_0$ is the product of the character projections, with the identity for trivial actions.

4. **Field and weight search.** Adjoin an $\ell$-th root different from one for each required prime $\ell$ by taking a field factor of $E_1[X]/(X^\ell-1)$ over the current field $E_1$, starting at $\mathbb F_p$. This algebra is a product of fields since $\ell\ne p$. Its $p$-power fixed algebra is a product of copies of $\mathbb F_p$. Compute a basis of this algebra from the linear equations $z^p=z$ over $\mathbb F_p$. The basis separates the factors, since two projections agreeing on the basis would agree on the coordinate idempotents.
   Successive simultaneous eigenspaces for multiplication by these basis elements on the entire quotient algebra, trying the $p$ prime values, give precisely the nonzero field summands. Use one where $X\ne1$. The absolute degree of the resulting field is at most the product of the required primes, at most $2^{P^2}$. These are polynomial operations in $p$ and the explicit degrees.

   For a linear factor enumerate bases of spaces $X$ of dimension at most $r_0$ and left inverses specifying their complementary spaces $Y$. Try all characters $A:Y\to X$. For a group with a form enumerate isotropic or singular lists of length at most $r_0$ with their dual partners.
   Compute the whole character spaces for $Z_X$ of each list using [parameters](2_unipotents.md#7_coefficients/2_unipotents::def::parameters). The rank lemmas show these bounded lists attain the maximum. Use a weight with full rank matrix on a list of that rank, taking the identity projection if the maximum is zero.
   For character $\theta$ on the chosen elementary abelian group and a prime-field generating set $D_1$, the test takes the full intersection

   $$
                   \bigcap_{u\in D_1}\ker\bigl(\rho(u)-\theta(u)I\bigr)
   $$

   in the space left by the previous projections, with $\rho$ the supplied action extended to $E$. The projection itself can also be computed from the simultaneous eigenspaces.

   In dimension $n$ and field size $q$ this uses $q^{O(nr_0+r_0^2)}$ trials. The same bound covers enumerating the extra lists of column spaces and partners of [four](#7_coefficients/4_symbols::lem::four). The products over the at most $P$ factors, the field work and the stated linear algebra meet the claimed cost. The enumerated subgroup lists need contain a group fixing each required spanning vector.
   The spanning vectors themselves are used only in the proof. $\blacksquare$
