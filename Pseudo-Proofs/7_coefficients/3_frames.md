---
namespace: 7_coefficients/3_frames
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../1_basics/4_classical.md
  - 2_unipotents.md
---

# Normalizers of supported groups

A test vector fixed by a large subgroup $L$ can be used in a comparison at the position labeled by $L$. This raises two questions. How many positions can occur under transport, and which groups still act on the test at a fixed position? The index of $L$ controls the first count for conjugates. The second question concerns the quotient of the normalizer by $L$. This is the supported-normalizer argument in [HJ](../references.md#references::ref::HJ). We include the cases where a subgroup preserves a quadratic refinement of a symplectic form.

---

<a id="7_coefficients/3_frames::def::support"></a>`def::support` << [1_basics/4_classical::def::models](../1_basics/4_classical.md#1_basics/4_classical::def::models)

**Definition (Full supported groups).**
Let $C$ be a natural perfect matrix group in large dimension $n$ over $\mathbb F_q$. Use a splitting $V=W\oplus U$ with $\dim U=u$ and $\dim W$ still large. For a form require $W$ nonsingular and $U=W^\perp$. Let $L$ act identically on $U$ and as the full natural perfect group of the same type on $W$.
For a symplectic group in characteristic two also allow the derived orthogonal group of any specified quadratic refinement on $W$. We call $u$ the omission. In linear type the specification includes both subspaces. In the other types it includes the actual forms.

---

<a id="7_coefficients/3_frames::lem::enumerate"></a>`lem::enumerate` << [def::support](#7_coefficients/3_frames::def::support), [1_basics/1_model::def::cover](../1_basics/1_model.md#1_basics/1_model::def::cover)

**Lemma (Listing and index).**
A full supported group $L$ has

$$
                     [C:L]\le q^{O(n(u+1))}.
$$

Given the natural model and its generators, one can construct all such groups of omission at most $u$ in $q^{O(n(u+1))}$ times polynomial work in the input. A full supported group on a further summand of $W$ is still of this form in $C$, with the two omissions added when using the inherited type and form.

**Proof.**

List bases of $U$ and, in linear type, functionals on $V$ restricting to the dual basis on $U$ and with common kernel $W$. In a space with a form test nonsingularity by rank and take the perpendicular complement. For symplectic groups in characteristic two list the $q^{\dim W}$ quadratic refinements with given polar form. Their differences have zero polar form and are squares of linear functionals because the field is perfect.
Here and below the number of such lists has log at most $O(n(u+1)\log q)$.

Take the pointwise stabilizer in $C$ of the displayed vectors and the indicated covectors. It preserves $W$. The index is at most $q^{2nu}$ by the numbers of possible images. For the linear, unitary and symplectic choices this stabilizer is the desired group on $W$. For a refinement also stabilize its quadratic form at an additional index at most $q^{\dim W}$.
The resulting restriction to $W$ is the full orthogonal group. In orthogonal type the restriction of the pointwise stabilizer lies between the derived and full orthogonal groups on $W$. Indeed commutators on $W$ extend by the identity to commutators on the ambient space. Taking the derived group of either restriction recovers the required group since the latter is perfect.

For completeness the abelianization of the full orthogonal group in dimension $w$ has order at most $q^{2w}\,2(q-1)$ here. Remove a nonsingular anisotropic summand of dimension at most two to obtain a split quadratic space. Its full group is the stabilizer of the ordered basis of the removed summand, of index at most $q^{2w}$.
On the split space, the exchange and scaling calculation in [linked](../1_basics/4_classical.md#1_basics/4_classical::lem::linked) gives at most one exchange and one scaling parameter modulo the derived group. Its image in the abelianization is therefore bounded by $2(q-1)$. This proves the index estimate without requiring a split form on $W$.

All these subgroups are computed on vector sets, their duals or the indicated orbit of refinements, using [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). A refinement orbit can be traversed by evaluating forms on a basis. Nested splittings give the last assertion by adding the removed spaces and extending by the identity. $\blacksquare$

---

<a id="7_coefficients/3_frames::lem::normalizer"></a>`lem::normalizer` << [def::support](#7_coefficients/3_frames::def::support), [1_basics/1_model::def::sections](../1_basics/1_model.md#1_basics/1_model::def::sections)

**Lemma (The quotient in the natural group).**
Every nonabelian simple section of $N_C(L)/L$ is a section of a subgroup of $\operatorname{GL}_u(q)$, using the trivial group for $u=0$.

**Proof.**

Both spaces of the specified splitting can be read off from the group alone. We claim

$$
              V^L=U,\qquad \sum_{l\in L}(l-I)V=W .
$$

In linear type both assertions follow from elementary additions. In a form space the special linear group on a large isotropic half, with the matching partner action, rules out fixed components on the paired lists.
If a vector in the remaining anisotropic summand is nonzero, choose a column $t$ pairing nontrivially with it. The matrix of [shape](2_unipotents.md#7_coefficients/2_unipotents::lem::shape) moves the vector. This proves that $W$ has no nonzero fixed vector. Nonsingularity gives the same fact for covectors, using conjugate duality where necessary.
The annihilator of the moving span in the dual of $W$ is the fixed space there, so the span is all of $W$.

Conjugation transports both spaces in these formulas, so the normalizer preserves the actual splitting. Its restriction on $W$ modulo $L|_W$ is solvable, by the determinant in the linear and unitary cases and by the definition of the derived orthogonal group in orthogonal type. There is no quotient on $W$ for the full symplectic group.
For an orthogonal choice inside a symplectic group in characteristic two, a normalizer element preserves the quadratic refinement. Its pullback is another invariant refinement and the difference is the square of a fixed linear functional, necessarily zero. This reduces the quotient on $W$ to an abelian one again.

The kernel of the restriction to $U$ in $N_C(L)/L$ therefore embeds in a solvable group. A simple nonabelian image of any subgroup kills its intersection with that kernel, which proves the result. $\blacksquare$

---

<a id="7_coefficients/3_frames::lem::product"></a>`lem::product` << [def::support](#7_coefficients/3_frames::def::support), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts)

**Lemma (A product and its central quotients).**
Let $T$ be a central quotient of $\prod_i C_i$ and $L$ the image of a product of full supported groups $L_i$. Assume the number of factors, the omissions and the field logarithms are at most $P$, and each $n_i\log q_i\le Pk$. The following hold.

1. The quotient $N_T(L)/L$ has all nonabelian simple sections of log order at most $P^{O(1)}$. It is fine at a polynomial floor in $P+x$.
2. The index $[T:L]$, the number of these supports and their number of images under automorphisms of $T$ are at most $2^{P^{O(1)}k}$ for $P\ge2$.

**Proof.**

1. **Quotient.** The full preimage of $L$ is $\prod_i L_i$ times the central kernel. Its derived group is precisely $\prod_i L_i$. Thus every lift of a normalizer element normalizes this product. Writing $Z$ for the central kernel and $N_i=N_{C_i}(L_i)$, we therefore have

   $$
         N_T(L)/L\ \cong\ \bigl(\prod_i N_i\bigr)\big/\bigl(Z\prod_i L_i\bigr).
   $$

   Indeed the reverse inclusion on normalizers follows by mapping the product to $T$. The displayed quotient is an image of $\prod_i (N_i/L_i)$.
   Intersecting a section source successively with the coordinate kernels reduces any nonabelian simple section to one coordinate. By [normalizer](#7_coefficients/3_frames::lem::normalizer) its log order is at most $u_i^2\log q_i$. The degree $a$ of a simple alternating section satisfies $a\le 2+\log|\operatorname{Alt}(a)|$. Both requirements of the fine cutoff follow for $k$ above a polynomial in $P+x$.

2. **Lists.** Multiply the index and list bounds of [enumerate](#7_coefficients/3_frames::lem::enumerate). Inner conjugacy contributes at most $[T:L]$ copies. An automorphism $\sigma$ of the perfect central quotient $T$ trivial on its product of simple quotients induces a homomorphism $t\mapsto\sigma(t)t^{-1}$ to $Z(T)$. This vanishes by perfection. Thus the action of the automorphism group on $T/Z(T)$ is faithful. Modulo inner automorphisms the possible permutations and outer actions have order at most

   $$
        a!\prod_i|\operatorname{Out}(C_i/Z(C_i))|
   $$

   for $a$ factors. Use [outer](../1_basics/4_classical.md#1_basics/4_classical::lem::outer) and the permutation actions on projective points to bound the log of this number by $P^{O(1)}\log(2+k)$. Multiplication gives the stated estimates. $\blacksquare$

---

<a id="7_coefficients/3_frames::lem::intersection"></a>`lem::intersection` << [def::support](#7_coefficients/3_frames::def::support)

**Lemma (Four supports).**
Suppose four full supported groups in the same natural group each omit at most $u$ dimensions and have the ambient type, with no additional quadratic refinement in symplectic type. Their intersection contains a full supported group omitting at most $8u$ dimensions when the remaining dimension is large.

**Proof.**

Write their splittings as $V=W_i\oplus U_i$ and $U_0=\sum_i U_i$. In linear type $D=\bigcap_i W_i$ has codimension at most $4u$. Choose a complement $W$ of $D\cap U_0$ in $D$. Its codimension is at most $8u$. It has a complement in $V$ containing $U_0$.
An element supported on this $W$ fixes each $U_i$ and has moving span in $W\le W_i$. Its restriction to $W_i$ has determinant one.

In a space with a form, enlarge $U_0$ to a nonsingular subspace by at most $\dim U_0$ vectors paired with its radical. The orthogonal complement is contained in each $W_i$. Its natural perfect group lies in each specified group by extension by identity, using commutators in orthogonal type. $\blacksquare$
