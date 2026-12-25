---
namespace: 9_flags/16_avoidance
imports:
  - ../8_chart/1_frames.md
  - 10_type.md
  - 11_promotion.md
  - 15_shifts.md
  - 9_covering.md
---

# Avoidance in a relative quotient

Suppose an element has small pure degree under the pointwise stabilizer of a frame $W$. We want to reduce this support to a partial mark $D\le W$. In the projected flag argument of [HJ](../references.md#references::ref::HJ) we can avoid any one extra direction over $D$ in a presentation, but the presentation may depend on the direction.

We take one family of forms on the original frame. Each direction missed in a presentation supplies a product of differences killing the given vector. These identities express the vector using only subproducts whose forms span both quotient duals. We can then prescribe random output projections for this same family and test the whole stabilizer span. The argument also works if some directions are already controlled by smallness in the target.

Two actions are used. The plane test on an individual lift uses the full scalar. Identities in the target of the lift use only the pointwise stabilizer of $D$.

---

<a id="9_flags/16_avoidance::def::relative"></a>`def::relative` << [9_flags/10_type::def::field_type](10_type.md#9_flags/10_type::def::field_type), [9_flags/15_shifts::def::invisible](15_shifts.md#9_flags/15_shifts::def::invisible)

**Definition (Relative lift).**
Work over $E=\mathbb F_q$, $q=p^f$, in a paired ambient space of rank $n$. Use nonnegative integer bounds $r,d,R,a$. Let $\pi:G\to\mathrm{SL}_E(V)$ be a finite $p$-cover, $M$ a module of type $(r,d)$, and $D\le W$ a partial signed mark inside a full frame $W$ of rank at most $R$. Use

$$
 G_D=\pi^{-1}T_D,\qquad \rho:M\longrightarrow M'
$$

with $M'$ a $G_D$-module and $\rho$ an equivariant additive map for $G_D$. A term at $C\ge D$ is $\rho(m_C)$ for a $C$-small vector $m_C$ of degree at most $a$ in $M$<sup>[field_type](10_type.md#9_flags/10_type::def::field_type)</sup>. A presentation is a finite sum of such terms. Repetitions of a mark are allowed. Use the constants $\ell,\delta,K$ of [invisible](15_shifts.md#9_flags/15_shifts::def::invisible) at $r$, and set

$$
 t_0=K^4(1+2R+d+a),\qquad t_1=Kt_0 .
$$

A one-step enlargement of $D$ is a mark $A>D$ with $|A|=|D|+1$.

---

<a id="9_flags/16_avoidance::lem::lower"></a>`lem::lower` << [def::relative](#9_flags/16_avoidance::def::relative)

**Lemma (One family of forms).**
Suppose $n\ge100t_0$ and $D\le U\le W$. Suppose $v\in M'$ is $U$-small of degree at most $a$. For each one-step $D<A\le U$ suppose $v$ has a presentation by terms at marks $D\le C\le W$ with $A\not\le C$.

There is a list of at most $32t_0$ forms $f_j$, each on one of $W^\epsilon/D^\epsilon$, with the following property. Use disjoint standard probes with commuting coprime lifts $\sigma_j$ in $G_D$ acting on $W$ by the additions

$$
     x\longmapsto x+f_j(x+D^\epsilon)u_j
$$

on the chosen sign $\epsilon$ of the $j$th form, fixing the opposite list pointwise. Here $u_j$ is an output direction fixed by every other probe. Then $v$ belongs to the integral span of $\sigma_Iv$ with $\sigma_I=\prod_{j\in I}\sigma_j$, over those subsets $I$ whose forms span **both** duals of $W^\epsilon/D^\epsilon$, each on its own sign.

**Proof.**

1. **The lists.** For each sign take $8t_0$ independent uniform forms on $W^\epsilon/D^\epsilon$ and $8t_0$ more on $W^\epsilon/U^\epsilon$. Pull the latter back to the first quotient. Zero spaces may be omitted.

   For each sign and $y\in W^\epsilon\setminus D^\epsilon$ use the first list if $y\in U^\epsilon$, and the second otherwise. Let $J_y$ be the first $t_0$ indices of that list whose forms are nonzero on $y$. Require that they exist and that every subspace of the relevant quotient of dimension at most $\ell$ not containing the class of $y$ is killed by at least $\delta t_0$ of these forms.

   For fixed $y$, each trial succeeds with probability at least $1/2$. Conditional on the pattern of successes the selected forms are independent and uniform subject to being nonzero there. Each kills a given such subspace with probability at least $q^{-\ell}$, since the value at $y$ can be prescribed independently. Listing $\ell$ spanning vectors with padding gives at most $q^{R\ell}$ subspaces. By [tails](9_covering.md#9_flags/9_covering::lem::tails) the total probability of failure is at most

   $$
       2q^R\bigl(2^{t_0}e^{-2t_0}+
          q^{R\ell}2^{\delta t_0}e^{-t_0q^{-\ell}/2}\bigr)<1 .
   $$

   Here $\delta\le q^{-\ell}/16$ and $t_0q^{-\ell}\ge 10^4(1+R)(\ell+1)\log_2(2q)$.

2. **Identities.** We claim

   $$
        \prod_{j\in J_y}(\sigma_j-1)v=0
   $$

   for every $y$. In the second list all these probes fix $U$ pointwise, so their supports are off $U$. Use [coprime](10_type.md#9_flags/10_type::lem::coprime) in the target, since $t_0>a$.

   In the first list take the presentation avoiding $A=D+Ey$ on this sign. For each term at $C$, the image of $C^\epsilon$ in the quotient misses the class of $y$, since $D\le C$. For each $L\le C$ of size at most $\ell$, at least $\delta t_0$ of the selected forms therefore kill its list on that sign. Their probes fix $L$ pointwise. Apply [plane_test](15_shifts.md#9_flags/15_shifts::thm::plane_test) with $b=2R$ to each lift $m_C$ in $M$. Project by $\rho$ and sum.

3. **Expansion.** Start with $I$ empty. If its forms fail to span a quotient dual, there is a $y$ as above killed by all its forms on that sign. Then $I\cap J_y=\varnothing$. Multiplying the identity by $\sigma_I$ gives

   $$
      \sigma_Iv=\sum_{\varnothing\ne J\subseteq J_y}
            (-1)^{|J|+1}\sigma_{I\cup J}v .
   $$

   Each new form is nonzero on $y$ while all previous ones on that sign vanish there. Thus each branch increases the sum of the two span dimensions and has length at most $|W|-|D|$. No division in the target is required. $\blacksquare$

---

<a id="9_flags/16_avoidance::lem::promote"></a>`lem::promote` << [def::relative](#9_flags/16_avoidance::def::relative)

**Lemma (Spanning forms and pure degree).**
Assume the hypotheses of [lower](#9_flags/16_avoidance::lem::lower) and $n\ge100t_1$. Then $v$ is $D$-small of degree at most $t_1+2R-1$.

**Proof.**

1. **Output projections.** If $D=U$, the given degree suffices. Otherwise some one-step enlargement inside $U$ exists and provides a presentation. Set $m=t_1+2R$ and take any $m$ disjoint probes fixing $D$ with commuting coprime lifts in $G_D$. By [remove_planes](15_shifts.md#9_flags/15_shifts::lem::remove_planes) retain $t_1$ planes whose sum $Q_*$ meets $W$ in zero on both signs.

   For the forms of [lower](#9_flags/16_avoidance::lem::lower) prescribe the projection of each $u_j$ on each retained plane independently and uniformly on its sign. Realize these choices by [shears](15_shifts.md#9_flags/15_shifts::lem::shears), parts 2 and 3, with $W$ as input. Use one separate plane per output vector, then a single conjugation of all the auxiliary rotations. This fits since

   $$
         6(1+R+2t_1+32t_0)\le 100t_1 .
   $$

   The output vectors lie on the chosen output lists fixed by the conjugating shear, so each is fixed by the other auxiliary rotations. The conjugated probes fix $D$. Choose their commuting coprime lifts by [coprime](10_type.md#9_flags/10_type::lem::coprime).

2. **One choice for all subsets.** For any spanning $I$, the action on each list of $W$ adds

   $$
           x\longmapsto
           \sum_{j\in I\text{ on sign }\epsilon} f_j(x+D^\epsilon)u_j .
   $$

   On each retained plane the projection of this addition is a uniform map from $W^\epsilon/D^\epsilon$ to that plane's list, since the forms span. The two signs and different planes use independent projections. For $L\le W$ of size at most $\ell$, canceling its old projection is consistent on $L\cap D$ because the retained probes fix $D$. Thus the probability that a given retained probe is invisible on $\pi(\sigma_I)L$ is at least $q^{-2\ell}$.

   By [tails](9_covering.md#9_flags/9_covering::lem::tails) the probability of fewer than $\delta t_1$ successes for any spanning $I$ and any such $L$ is at most

   $$
       2^{32t_0}(\ell+1)^2 q^{2R\ell}2^{\delta t_1}
                e^{-t_1q^{-2\ell}/2}<1 .
   $$

   Indeed $t_1q^{-2\ell}=Kq^{-2\ell}t_0$ dominates $10^4t_0(\ell+1)\log_2(2q)$. Fix one successful choice of projections, realization and lifts.

3. **Using the two actions.** Fix any one of these presentations of $v$ for use with every spanning set. For each term at $C$ the vector $\sigma_I m_C$ is small at $\pi(\sigma_I)C$ of degree at most $a$ by [type_rules](10_type.md#9_flags/10_type::lem::type_rules). Each of its small submarks is the image of some $L\le C$ from part 2. Apply [plane_test](15_shifts.md#9_flags/15_shifts::thm::plane_test) in $M$ with the larger bound

   $$
       b=K(1+2R+d+a)-1-d-a\ge2R,
       \qquad K^4(1+b+d+a)=t_1 .
   $$

   With $P$ the retained product of differences, equivariance under $G_D$ gives

   $$
        P\sigma_Iv=\sum_C\rho(P\sigma_I m_C)=0 .
   $$

   Thus $Pv=0$ by [lower](#9_flags/16_avoidance::lem::lower). The omitted original factors commute with $P$, so the full product kills $v$. No commuting of original with auxiliary lifts is used.

4. **The whole span.** Take the original family off a minimum completion of $D$, of rank at most $R$ by [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion) inside $W$. There is room since $n-R\ge2m$. The argument works also on conjugating the original lifts by $g^{-1}$ for any $g\in G_D$. Thus the original product kills $gv$ for every such $g$.

   Use [rotation_degree](11_promotion.md#9_flags/11_promotion::lem::rotation_degree) on this span under the preimage of the supported complementary scalar. Its pure degree is at most $m-1$. By [Levi](10_type.md#9_flags/10_type::lem::Levi) and [type_rules](10_type.md#9_flags/10_type::lem::type_rules) this tests pure degree for the full $G_D$-action. $\blacksquare$

---

<a id="9_flags/16_avoidance::thm::avoidance"></a>`thm::avoidance` << [def::relative](#9_flags/16_avoidance::def::relative)

**Theorem (One-step avoidance).**
Let $v\in M'$. In case $D=W$ assume $v$ is $W$-small of degree at most $a$. For every one-step $D<A\le W$ suppose $v$ has a presentation by terms at $C$ with

$$
 D\le C\le W,\qquad A\not\le C .
$$

There is an absolute $C_0$ such that whenever $n\ge D_*$, the element $v$ is $D$-small of degree at most $D_*$, where

$$
 D_*=(C_0q)^{C_0(r+1)}(1+R+d+a).
$$

The bound applies also to the sum of the spans of all such elements for fixed $D$ and varying $W$ of the prescribed rank bound, as a bound on pure degree under $G_D$.

**Proof.**
The case $D=W$ uses the given degree. If $D<W$, a one-step enlargement inside $W$ exists, so at least one presentation is available. Each $m_C$ in that presentation is $W$-small by [type_rules](10_type.md#9_flags/10_type::lem::type_rules), since $C\le W$. Equivariance, sums and quotients give the same degree bound at $W$ on $v$. Take $U=W$ in [promote](#9_flags/16_avoidance::lem::promote). One absolute $C_0$ makes $D_*$ dominate $100t_1$ and $a$, since

$$
          t_1=K^5(1+2R+d+a) .
$$

The resulting degree is at most $D_*$. Finite sums of these spans have the same type by [type_rules](10_type.md#9_flags/10_type::lem::type_rules), and all groups are finite. $\blacksquare$
