---
namespace: 7_coefficients/8_opposite
imports:
  - ../1_basics/10_residual.md
  - ../1_basics/2_groups.md
  - ../1_basics/4_classical.md
  - ../3_interfaces/6_contracts.md
  - ../3_interfaces/7_cover.md
  - 3_frames.md
  - 4_symbols.md
  - 6_residual.md
  - 7_heavy.md
---

# A full weight from a letter of the witness

We adapt the opposite-characteristic argument of [HJ](../references.md#references::ref::HJ) to the effective image of a single simple quotient. To use the natural groups in $T_o=R_o/N$, we first need a nonzero space on which the relevant kernel acts trivially. Taking the fixed space of all of $N$ could give zero. Instead we take the image of a letter stabilizer on the original permutation witness. Its intersection with $N$ fixes a nonzero vector, and the index bound from the letter leaves large supported groups in $T_o$.

---

<a id="7_coefficients/8_opposite::lem::point"></a>`lem::point` << [7_coefficients/6_residual::def::aligned](6_residual.md#7_coefficients/6_residual::def::aligned), [7_coefficients/6_residual::def::parts](6_residual.md#7_coefficients/6_residual::def::parts), [3_interfaces/6_contracts::def::witness](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::witness)

**Lemma (Finding a letter).**
On the simple dual $\mathcal A$ and effective group $J$ there exist a subgroup $J_a$ of index at most $2^{O_A(k)}$ and subgroups

$$
              H_a=J_a\cap R_o,\qquad N_a=J_a\cap N
$$

with $\mathcal A^{N_a}\ne0$. They can be found in polynomial time given the effective image and residual. The group $H_a$ acts on the fixed space through $\pi_o H_a\le T_o$.

**Proof.**

1. **A nilpotent preimage.** Use the map $\varphi:\widehat H\to J$ of [effective](6_residual.md#7_coefficients/6_residual::lem::effective). The group $N$ is nilpotent of order prime to $p$, being the product of commuting groups of distinct prime-power orders. It is normal in $J$. We first find $D_0\le\widehat H$ still mapping onto $J$, with $W=D_0\cap\varphi^{-1}(N)$ nilpotent.

   Take $D_0$ minimal among subgroups mapping onto $J$, by [minimal](../1_basics/2_groups.md#1_basics/2_groups::lem::minimal). Let $P$ be a Sylow subgroup of $W$. Its image is Sylow in $N$ and hence normal in $J$. Therefore $V=P\ker(\varphi|_{D_0})$ is normal in $D_0$.
   Since $P$ is Sylow in $V\le W$, Sylow conjugacy in $V$ gives

   $$
        D_0=N_{D_0}(P)V=N_{D_0}(P)\ker(\varphi|_{D_0}).
   $$

   Thus the normalizer still maps onto $J$, so equals $D_0$ by minimality. All Sylow subgroups of $W$ are normal, as required.

2. **A nonzero image of a letter.** By [inherit](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::inherit) the module $\mathcal A$ comes from a specific original permutation alphabet $\Omega$ as a subquotient, since it is simple. Restrict that witness to the product $W_{p'}$ of the Sylow subgroups of $W$ away from $p$. The permutation module is completely reducible for this group by averaging projections.
   Thus the quotient map from the specified submodule onto $\mathcal A$ extends equivariantly to the whole permutation module, by taking it to be zero on a $W_{p'}$-invariant complement. Some basis letter $a$ has nonzero image, fixed by $(W_{p'})_a$.

3. **The stabilizer image.** Set $J_a=\varphi((D_0)_a)$. This denotes the **image** of a stabilizer. We need no action of the quotient $J$ on $\Omega$. The index is bounded by the size of $\Omega$. We have

   $$
                    N_a=\varphi(W_a)=\varphi((W_{p'})_a).
   $$

   The first equality follows by taking preimages. For the second, the $p$-part of a member of $W_a$ maps trivially to $N$, while its prime-to-$p$ part is a power of that member and also fixes $a$. Thus $\mathcal A^{N_a}\ne0$. Find such a letter by testing the fixed spaces for the letters successively, using [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). Both $H_a$ and $N_a$ are normal in $J_a$ and $H_a\cap\ker\pi_o=N_a$.
   This proves the action assertion. $\blacksquare$

---

<a id="7_coefficients/8_opposite::lem::supported"></a>`lem::supported` << [7_coefficients/6_residual::def::aligned](6_residual.md#7_coefficients/6_residual::def::aligned), [7_coefficients/6_residual::def::parts](6_residual.md#7_coefficients/6_residual::def::parts), [7_coefficients/3_frames::def::support](3_frames.md#7_coefficients/3_frames::def::support), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes)

**Lemma (Subgroups at the letter).**
There is a product of full supported groups in the natural factors of $T_o$ whose image $T_0$ lies in $\pi_o H_a$. The omissions are $U^{O_A(1)}$ per factor. One can construct it and evaluate its elements on $\mathcal A^{N_a}$ in $2^{U^{O_A(1)}k}$ times polynomial work in the original data.

**Proof.**

Use [point](#7_coefficients/8_opposite::lem::point) and

$$
       [T_o:\pi_o H_a]\le [R_o:H_a]\le [J:J_a]\le 2^{O_A(k)} .
$$

The natural product maps onto $T_o$ with central kernel by [residual](../1_basics/10_residual.md#1_basics/10_residual::thm::residual). In more detail, the product of the prime parts maps onto $R_o$ with central kernel since they commute with one another. Factoring out their prime cores in the source and $N$ in the target leaves a central kernel, since a tuple mapping into $N$ can be multiplied by a tuple of prime-core elements to enter the old kernel.

For each natural factor pull $\pi_o H_a$ back to that factor. The index is at most the same bound. Apply [single_frame](../1_basics/4_classical.md#1_basics/4_classical::lem::single_frame). In dimension $n_i$ over the field of size $q_i$ the omission is at most

$$
                   O_A\bigl(k/(n_i\log q_i)\bigr)=U^{O_A(1)}
$$

by [profile](7_heavy.md#7_coefficients/7_heavy::lem::profile). The perfect groups supported on the resulting summands are of the indicated kind, allowing the orthogonal choice in an even symplectic group. The floor excludes the full-basis option with zero remaining dimension. The images of the individual supports all belong to $\pi_o H_a$, hence so does their product.

For construction use [enumerate](3_frames.md#7_coefficients/3_frames::lem::enumerate), testing the generators of each candidate by membership in the specified image. The natural maps from [residual](../1_basics/10_residual.md#1_basics/10_residual::thm::residual) are used on their actual matrix groups.
Lift an image element through $H_a\to\pi_o H_a$ by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations), and use that lift on the fixed space. Two lifts differ by $N_a$ and agree there. This uses no intersection algorithm for arbitrary subgroups. The bound follows by the field, degree and count estimates of [profile](7_heavy.md#7_coefficients/7_heavy::lem::profile). $\blacksquare$

---

<a id="7_coefficients/8_opposite::def::tag"></a>`def::tag` << [7_coefficients/6_residual::def::aligned](6_residual.md#7_coefficients/6_residual::def::aligned), [7_coefficients/6_residual::def::parts](6_residual.md#7_coefficients/6_residual::def::parts), [7_coefficients/3_frames::def::support](3_frames.md#7_coefficients/3_frames::def::support), [3_interfaces/6_contracts::def::support](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::support)

**Definition (Paired tensor tags).**
Pull the action of $T_0$ on $\mathcal A^{N_a}$ back to the natural product giving $T_0$ in [supported](#7_coefficients/8_opposite::lem::supported). Apply [symbol](4_symbols.md#7_coefficients/4_symbols::thm::symbol) to this product on that full fixed space. The result is a field $E$ and a nonzero full weight subspace $B\le \mathcal A_E=E\otimes_{\mathbb F_p}\mathcal A$. Let $L_o\le T_0$ run over the images of the further supported groups in that theorem.
These lie in the product of the complementary groups preserving $B$. Let $L_{\rm h}\le T_{\rm h}$ run over the images of the products of full supports of the ambient type omitting at most $80 b_*$ dimensions in each heavy factor. Put

$$
   K_o=(\pi_o|_{H_a})^{-1}(L_o),\qquad
   K_{\rm h}=\pi_p^{-1}(L_{\rm h})\le R_p,\qquad
   \widetilde M=\pi_p^{-1}(T_{\rm m})\le R_p.
$$

The group $K_o$ preserves $B$ through its supported action and $K_{\rm h}$ preserves $B$ by commutation with the opposite part. The groups commute. The initial tags are the actual triples $\tau=(B,K_o,K_{\rm h})$. Close these triples under $J$ by transport of subspaces and conjugation of subgroups, and under the $p$-power Frobenius on $E$ by conjugating the subspace. Use equality of subspaces and of the specified subgroups, with no extra choices of lifts or bases. For a transported tag use the same letters for its entries. Write

$$
       J_\tau=\operatorname{Stab}_J(\tau),\qquad
       Y_\tau=(B^{\otimes4})^{K_oK_{\rm h}} .
$$

An empty product on either side uses the trivial supported image. The associated preimage still includes the specified kernel.

---

<a id="7_coefficients/8_opposite::lem::span"></a>`lem::span` << [def::tag](#7_coefficients/8_opposite::def::tag), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes)

**Lemma (Span and enumeration).**
Write $\sum_B$ for the sum over first entries in the tag set, counting a given subspace just once. The tag set has cardinality at most $2^{U^{O_A(1)}k}$ and can be constructed within that bound times a polynomial in the original input. It has the following properties.

$$
       \mathcal A_E=\sum_B B,\qquad
       B^{\otimes4}=\sum_{\tau\text{ with first entry }B}Y_\tau .
$$

Each $Y_\tau$ is carried to $Y_{j\tau}$ by $j\in J$. The second identity holds separately for each $B$. We require no claim that the fourth powers of the individual subspaces span the fourth power of their sum.

**Proof.**

1. **Existence and the first span.** The dimension of $\mathcal A$ is at most the size of its retained witness alphabet by [point](#7_coefficients/8_opposite::lem::point). The field and natural parameters meet [symbol](4_symbols.md#7_coefficients/4_symbols::thm::symbol) with $P=U^{O_A(1)}$ by [profile](7_heavy.md#7_coefficients/7_heavy::lem::profile) and the bounded omissions.
   In particular the extension degree is at most $2^{U^{O_A(1)}}$. The sum of the $J$-translates and Frobenius conjugates of the chosen $B$ is a nonzero $J$-submodule defined over $\mathbb F_p$. Indeed its reduced row echelon basis is unchanged by Frobenius. It therefore equals $\mathcal A_E$ by simplicity.

2. **Fixed tensors.** The group $R_p$ commutes with $R_o$. It preserves $\mathcal A^{N_a}$ and its projection by averaging over $N_a$, whose order is prime to $p$. It also commutes with the projections selecting $B$ there. The composition is a projection commuting with $R_p$. This averaging is used only for the existence of the projection. The fixed space itself is obtained from generators.

   Use the decomposition $B=H_0\otimes D_0$ of [symbol](4_symbols.md#7_coefficients/4_symbols::thm::symbol) over the algebraic closure. The groups $K_o$ act through the indicated supported groups on $H_0$ alone. As $R_p$ commutes with the entire action of the natural product on the fixed space, it acts on $D_0$ alone.
   Thus $H_0^{\otimes4}$ is spanned by vectors fixed by the indicated choices of $K_o$, and $D_0^{\otimes4}$ is spanned by vectors fixed by the choices of $K_{\rm h}$ by [coefficients](7_heavy.md#7_coefficients/7_heavy::cor::coefficients). Taking their tensor products and reordering the four pairs proves the second span over the algebraic closure for the original $B$.
   Fixed spaces and the rank of their sum commute with field extension by linear equations. This proves the same assertion over $E$. Transport and Frobenius give it for every $B$. The formula for $Y_\tau$ gives the stated equivariance.

3. **Orbit bounds.** Before closure the product of the two list sizes is $2^{U^{O_A(1)}k}$ by [product](3_frames.md#7_coefficients/3_frames::lem::product). For one initial triple restrict first to $J_a$, of index at most $2^{O_A(k)}$. Its members preserve $H_a$ and $N_a$. The subgroup acting on $T_o$ by conjugation by some element of $L_o$ has index in $J_a$ at most

   $$
                    |\operatorname{Out}(T_o)|\,[T_o:L_o] .
   $$

   Any such member $j$ preserves both $K_o$ and $B$. Indeed the assertion for the subgroup follows from the preimage definition. For the subspace, lift the inducing element of $L_o$ to $u\in K_o$. On $\mathcal A^{N_a}$ the element $u^{-1}j$ commutes with the action of every $h\in H_a$, since the commutator belongs to $N_a$. Hence it preserves the full selected weight space.
   The element $u$ preserves it by the supporting choice itself. In this argument keeping the entire weight space matters. A map centralizing the operators defining a weight preserves the simultaneous eigenspace but could move a chosen line inside that space.

   The displayed index has logarithm $U^{O_A(1)}k$ by the index and outer bounds in [product](3_frames.md#7_coefficients/3_frames::lem::product). The number of conjugates of $K_{\rm h}$ is bounded by the number of automorphic images of $L_{\rm h}$ there, since $P_p$ and the heavy subproduct are invariant. Multiply these bounds and the field degree. Traverse each resulting orbit on the actual triples.
   Subgroup equality is mutual membership of generators in the supplied section by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). All powers of vector spaces used in a triple have fixed arity. This proves the construction bound. $\blacksquare$
