---
namespace: 7_coefficients/11_tensors
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../3_interfaces/6_contracts.md
  - ../3_interfaces/7_cover.md
  - ../5_core/2_retained.md
  - 10_centralizer.md
  - 3_frames.md
  - 6_residual.md
  - 7_heavy.md
  - 8_opposite.md
  - 9_sweeps.md
---

# Recovering a linear comparison from the tensor tags

The fourth-power test of [HJ](../references.md#references::ref::HJ) is used only on genuine linear values. For a vector $v$ in a simple direction $V$, view $v$ as an evaluation form on its dual $\mathcal A$. There are two spans in [span](8_opposite.md#7_coefficients/8_opposite::lem::span). First we compare the restrictions of the fourth tensor power of an evaluation to the fixed spaces $Y_\tau$. This determines the fourth powers on each selected weight space $B$. Then one string comparison resolves the remaining scalar choices on **all** the $B$ at once. Their sum spans the dual and recovers $v$.

---

<a id="7_coefficients/11_tensors::lem::quotient"></a>`lem::quotient` << [7_coefficients/8_opposite::def::tag](8_opposite.md#7_coefficients/8_opposite::def::tag), [7_coefficients/6_residual::def::parts](6_residual.md#7_coefficients/6_residual::def::parts), [7_coefficients/10_centralizer::def::section](10_centralizer.md#7_coefficients/10_centralizer::def::section)

**Lemma (The group at one tensor tag).**
Write $Q=J_\tau/(K_o K_{\rm h})$. Then $\widetilde M\le J_\tau$ and its image $M$ in $Q$ is perfect. Its simple product modulo its center is exactly that of $T_{\rm m}$. The quotient $Q/M$ is fine. On the dual of $Y_\tau$ in prime coordinates the centralizer comparison is applicable with acting group $J_\tau$, quotient $Q$ and subgroup $M$.

**Proof.**

1. **Stabilizing the tag.** Take first an initial tag $\tau=(B,K_o,K_{\rm h})$ as in [tag](8_opposite.md#7_coefficients/8_opposite::def::tag). Its two subgroups $K_o,K_{\rm h}$ commute. Each preserves $B$, normalizes the other and is therefore contained in $J_\tau$. Both are normal in $J_\tau$ by the literal subgroup entries of the tag. The group $\widetilde M$ is normal in $J$, since the selected medium part in defining characteristic $p$ is invariant.
   It commutes with $R_o$, preserves the selected weight space and normalizes $K_{\rm h}$ since $T_{\rm m}$ centralizes $T_{\rm h}$. This gives $\widetilde M\le J_\tau$. Transport gives these assertions on every tag, including Frobenius conjugates since the initial group matrices are over the prime field.

2. **The medium subgroup.** The intersection of $\widetilde M$ with $K_o K_{\rm h}$ contains $P_p$. Any element there is $u v$ with $u\in K_o$ and $v\in K_{\rm h}$. Then $u\in R_o\cap R_p$, central in $R_p$.
   The image of $u v$ in $T_{\rm m}$ centralizes $T_{\rm m}$ since $\pi_p(v)$ belongs to $T_{\rm h}$. The natural epimorphism

   $$
                 T_{\rm m}\cong\widetilde M/P_p
                 \longrightarrow \widetilde M/(\widetilde M\cap K_o K_{\rm h})\cong M
   $$

   therefore has central kernel. In particular $M$ is perfect and has the same product of simple quotients.
   If $t\in T_{\rm m}$ has central image in $M$, all its commutators in $T_{\rm m}$ lie in the central kernel. Thus $t Z(T_{\rm m})$ is central in a product of nonabelian simple groups, hence trivial.

3. **The remaining quotient.** The image of $J_\tau$ modulo $J_\tau\cap R$ is fine by [effective](6_residual.md#7_coefficients/6_residual::lem::effective). Since $R_o$ and $R_p$ commute, factoring an element of $J_\tau\cap R$ into its two parts gives

   $$
           J_\tau\cap R
           \ \le\ N_{R_o}(K_o)\,N_{R_p}(K_{\rm h}).
   $$

   The quotient of the right hand side by $K_o K_{\rm h}\widetilde M$ is an image of the product

   $$
      \bigl(N_{R_o}(K_o)/K_o\bigr)
          \times\bigl(N_{R_p}(K_{\rm h})/(K_{\rm h}\widetilde M)\bigr).
   $$

   For the first group use $\pi_o$ and the fact that $\pi_o(K_o)=L_o$ to map into $N_{T_o}(L_o)/L_o$. The kernel is an image of $N\cap N_{R_o}(K_o)$ since a normalizer element projecting into $L_o$ can be corrected by a lift in $K_o$. This kernel is nilpotent. The second group is an image of $N_{T_{\rm h}}(L_{\rm h})/L_{\rm h}$. Indeed first divide by $P_p$ and then write each element of $T_p$ as a product in $T_{\rm h}T_{\rm m}$, whose second part commutes with $L_{\rm h}$.

   For initial tags both natural normalizer quotients are fine by [product](3_frames.md#7_coefficients/3_frames::lem::product) with the polynomial omissions in [span](8_opposite.md#7_coefficients/8_opposite::lem::span). For the other tags their quotients are isomorphic to those already considered. The section rule for extensions, subgroups and quotients proves that $Q/M$ is fine.

4. **Actions and maps.** The linear action of $J_\tau$ on $Y_\tau$ factors through $Q$ by the fixed-space definition. The same is true for the dual and for restriction of scalars. In prime coordinates the $E$-dual is identified with the prime dual by composing forms with the field trace, since the trace pairing is nondegenerate. Its permutation witness flag is obtained from the flag on the actual preimage of $J_\tau$ by [inherit](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::inherit), using four copies of the original witness alphabet in a Cartesian product.
   A field basis gives copies without enlarging that alphabet. The cover kernel is unrestricted in the centralizer comparison.

   The log bound on $J_\tau$ follows from [effective](6_residual.md#7_coefficients/6_residual::lem::effective), and the natural widths, orders and count for the simple product follow from [profile](7_heavy.md#7_coefficients/7_heavy::lem::profile). The maps on $M$ are induced by those of $T_{\rm m}$ on the simple factors.
   On $\widetilde M K_o K_{\rm h}$ give each generator of $K_o K_{\rm h}$ the identity label in each simple factor. This extends the maps on $\widetilde M$ since $\widetilde M\cap(K_o K_{\rm h})$ maps trivially in every simple factor. It gives the required maps on $M$. Pull back the joint kernel for the center. These constructions are the normalized operations of [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). This checks all the hypotheses of the centralizer comparison. $\blacksquare$

---

<a id="7_coefficients/11_tensors::lem::readout"></a>`lem::readout` << [7_coefficients/8_opposite::def::tag](8_opposite.md#7_coefficients/8_opposite::def::tag), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Lemma (Removing the fourth powers).**
For $v\in V$ write $f_v:\mathcal A_E\to E$ for its scalar-extended evaluation form. Put

$$
            m_\tau(v)=f_v^{\otimes4}|_{Y_\tau}.
$$

Suppose the complete simultaneous transport of these values for $v,w$ is given in a subcoset of $J$. At the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes) one can recover the complete linear transport of $v,w$ there.

**Proof.**

The condition in every tensor tag is necessary for a linear transporter. If it succeeds pull back $w$ by the returned representative and work in the stabilizer $J_1$ of the list of tensor values at $v$ inside the allowed subgroup. Write $w'$ for the pulled-back vector. By [span](8_opposite.md#7_coefficients/8_opposite::lem::span),

$$
   (f_v|_B)^{\otimes4}=(f_{w'}|_B)^{\otimes4}
$$

for every first entry $B$ of a tag. The set of fourth-power tests is $J_1$-invariant with these prescribed values.

At a given $B$ use the set of linear forms with this fourth tensor power. If $f_v|_B=0$ the set consists of zero only, by evaluation at four copies of a vector. Otherwise choose $z\in B$ with $f_v(z)\ne0$. For a root form $f$, evaluation at $(z,z,z,z)$ gives $\lambda^4=1$ for $\lambda=f(z)/f_v(z)$. Evaluating at $(z,z,z,y)$ now gives

$$
             f(z)^3 f(y)=f_v(z)^3 f_v(y),\qquad
             f(y)=\lambda^{-3} f_v(y)=\lambda f_v(y).
$$

Conversely each such multiple is a root.
There are at most four possible forms at each $B$, just one in characteristic two.

Let $\mathcal B$ be the distinct first entries of all tags. Without computing roots in $E$, start with the two sets

$$
    \mathcal X=\{(B,f_v|_B):B\in\mathcal B\},\qquad
    \mathcal X'=\{(B,f_{w'}|_B):B\in\mathcal B\}.
$$

Close their union under the generators of $J_1$ acting by $j(B,f)=(jB,f\circ j^{-1})$. The second span at $B$ and at $jB$ implies that the prescribed fourth powers are carried into one another. This holds at every step. The traversal thus uses at most four pairs per distinct first entry. Write $\Omega_1=J_1(\mathcal X\cup\mathcal X')$ for the resulting closure. Compare the indicator strings of $\mathcal X$ and $\mathcal X'$ on this invariant set.

A color transporter sends the required forms to one another on every $B$.
By the first span in [span](8_opposite.md#7_coefficients/8_opposite::lem::span) it sends $v$ to $w'$. The converse follows by evaluation. In particular there is no independent scalar action on the entries.

The set $\Omega_1$ has size at most $2^{U^{O_A(1)}k}$, and its permutation image has log order at most $\log|J|$ from [effective](6_residual.md#7_coefficients/6_residual::lem::effective). Apply [ordinary](../5_core/2_retained.md#5_core/2_retained::thm::ordinary) to this image on its faithful action with $s=\lceil x\rceil$ and both degree coefficients bounded by a polynomial in $U$, as in [lists](9_sweeps.md#7_coefficients/9_sweeps::lem::lists).
Pull back the answer and restore the representative. The homogeneous computations start from their respective tensor groups, also in case of failure of the cross. $\blacksquare$

---

<a id="7_coefficients/11_tensors::thm::linear"></a>`thm::linear` << [7_coefficients/6_residual::def::aligned](6_residual.md#7_coefficients/6_residual::def::aligned), [7_coefficients/6_residual::def::parts](6_residual.md#7_coefficients/6_residual::def::parts), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Theorem (Restricted linear comparison on the selected direction).**
Keep the simple direction $V$ for the effective group $J$ fixed. Given vectors $v,w$ one can find their complete linear transporter in **any** allowed subcoset of $J$, with actual preimages, at the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes).

**Proof.**

Construct the tag set for the full $J$ and $\mathcal A$ by [span](8_opposite.md#7_coefficients/8_opposite::lem::span). Use [tagged](9_sweeps.md#7_coefficients/9_sweeps::cor::tagged) to compare the values $m_\tau$ from [readout](#7_coefficients/11_tensors::lem::readout). The action is genuine on all forms in the indicated spaces and factors through $J$.
At an aligned entry the permitted maps form a subcoset of the corresponding $J_\tau$ after choosing a representative. The linear comparison there is [terminal](10_centralizer.md#7_coefficients/10_centralizer::thm::terminal), with its hypotheses checked in [quotient](#7_coefficients/11_tensors::lem::quotient).

Finish by [readout](#7_coefficients/11_tensors::lem::readout). At each node the list preparation and traversal have log cost $U^{O_A(1)}k$ apart from an input polynomial. Branching and compact comparisons cost $O_A(k^2/x)$ in log time at each of a bounded number of nested list levels. All permitted subcosets use the same ambient irreducible direction and original tag system. Simplicity for a further subgroup is never required. $\blacksquare$
