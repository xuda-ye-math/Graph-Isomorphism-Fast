---
namespace: 8_chart/11_boundaries
imports:
  - 10_parents.md
  - 1_frames.md
  - 3_thin.md
  - 4_extensions.md
  - 5_orbits.md
  - 6_radical.md
  - 7_sections.md
  - 8_lie.md
  - 9_nodes.md
---

# Joins of parents and a common normal subgroup

Call the family of parents of a node $D$ its boundary. In the calculation of [HJ](../references.md#references::ref::HJ) we need one subgroup normalizing every parent, with a factorization valid for every subfamily. The main point in obtaining it is that the join of two distinct parents drops rank by exactly two. We know this for unchanged scalars from [equal_interval](10_parents.md#8_chart/10_parents::lem::equal_interval).

For a mixed pair we separate the few axes near an ordinary release from a large common support. For two ordinary releases we detect any extra moving drop by a split affine quotient. Different released marks exclude that quotient. If the marks coincide, adjoining one column to the scalar space turns the two releases into distinct ones. We work in a local interval so that we can change the ambient cover in this last step.

---

<a id="8_chart/11_boundaries::def::local"></a>`def::local` << [8_chart/1_frames::def::cover](1_frames.md#8_chart/1_frames::def::cover), [8_chart/9_nodes::def::rank](9_nodes.md#8_chart/9_nodes::def::rank)

**Definition (Local interval).**
Let $F=\mathbb F_q$, $q=p^f$, $k=\mathbb F_p$, and $n=\dim_F V$. Use a perfect finite $p$-cover $B\to T_B$ of a pointwise scalar in $\operatorname{SL}(V)$, with kernel $P_B$.

Fix a perfect $D\le B$ over another pointwise scalar $T_D\le T_B$. Assume the marks are nested, with the mark of $B$ inside that of $D$, and the grades from $P_B$ to $P_D$ are thin on a full middle of $T_D$. For an integer $r\ge1$ suppose

$$
 s(D)+m(P_B,P_D)\le r,\qquad n\ge 30(r+1)+60,
$$

where $s$ denotes ordinary mark size and $m$ is the moving count on this middle. Consider the perfect intermediates with pointwise scalar and mark between the two indicated marks. Use the local rank

$$
 r_B(E)=s(E)+m(P_B,P_E)
$$

computed at the middle of $T_E$. Call a cover in this interval a parent edge. Write $E\vee F_0=\langle E,F_0\rangle$ for joins. In these local statements $F_0$ is a group, distinct from the field $F$.

---

<a id="8_chart/11_boundaries::lem::local"></a>`lem::local` << [def::local](#8_chart/11_boundaries::def::local)

**Lemma (Local rank rules).**
The local ranks are defined. Joins, strict rank loss, canonical restriction and the two kinds of parent edge obey the rules of [rank_drop](9_nodes.md#8_chart/9_nodes::lem::rank_drop), [canonical_restriction](9_nodes.md#8_chart/9_nodes::lem::canonical_restriction) and [immediate](10_parents.md#8_chart/10_parents::lem::immediate). All perfect intermediates over a common scalar are present when their scalar mark is in the interval. For nested endpoints over possibly different scalars the moving difference is the count between their kernel intersections on a common short complementary support. In particular if both endpoints are restricted canonically to such a support, their kernel difference has that same count.

Any interval between nodes of the formal family with nested endpoints satisfies these local hypotheses by taking the top node as $B$ and $r=R$ from [rank](9_nodes.md#8_chart/9_nodes::def::rank). Parent relations there agree.

**Proof.**

All marks considered have size at most $r$. Any two minimal completions of the same mark have a common extension of rank at most $4r$, with complementary dimension at least $n/2$. Thus [inheritance](5_orbits.md#8_chart/5_orbits::lem::inheritance) and [promotion](3_thin.md#8_chart/3_thin::lem::promotion) compare the full middles exactly as in [support](9_nodes.md#8_chart/9_nodes::lem::support). Under enlargement, cut the interval of kernel grades at the enlarged kernel. Both parts are thin and their counts add by [refinement](5_orbits.md#8_chart/5_orbits::lem::refinement). The grades on top promote to the larger middle since the old completion has rank at most $r$. At the same scalar [static_interval](9_nodes.md#8_chart/9_nodes::lem::static_interval) gives strict drop for a proper enlargement.

For canonical restriction to a mark between the endpoints, the terminal contains the lower endpoint when its scalar lies in the proposed scalar. Its kernel interval to the old kernel is static by [restriction](1_frames.md#8_chart/1_frames::lem::restriction). This proves the rank rule and gives the ordinary edge classification by inserting intermediate marks. Joins remain in the interval by [join](1_frames.md#8_chart/1_frames::lem::join). At an unchanged scalar use [atom](10_parents.md#8_chart/10_parents::lem::atom). All arguments apply to any subinterval with the induced count using its top group.

For a common support smaller than the endpoints' middles, first restrict the old counts on a minimal completion contained in the given frame. This retains multiplicities by [thin](3_thin.md#8_chart/3_thin::def::thin). The two extra kernel intervals of the restrictions are static by [restriction](1_frames.md#8_chart/1_frames::lem::restriction). Concatenating through the nested kernels in either order gives the asserted equality. We use this for common frames of rank at most $4r+20$, so the support has dimension at least $15$.

In the formal family use [rank_drop](9_nodes.md#8_chart/9_nodes::lem::rank_drop) between the two endpoints to verify the hypothesis on the relative count and to include all intervening perfect groups with indicated scalar. The larger reserve of that family implies the local dimension bound. $\blacksquare$

---

<a id="8_chart/11_boundaries::lem::product"></a>`lem::product` << [def::local](#8_chart/11_boundaries::def::local)

**Lemma (Product of canonical kernels).**
Let $J$ be a perfect cover in the local interval and let $D_i=J[T_i]$ for two pointwise subgroups $T_i$ generating $\pi J$. Suppose their middle dimensions and that of $\pi J$ are at least $15$. Then

$$
 J=\langle D_1,D_2\rangle,\qquad P_J=P_{D_1}P_{D_2}.
$$

In particular for an ordinary edge $D<F_0$, if a scalar in $T_{F_0}$ moves the released vector outside the old primal mark while fixing the retained mark, and $g$ is a lift in $F_0$, then $P_{F_0}=P_D(gP_Dg^{-1})$. The same holds in the dual convention.

**Proof.**

The kernel $H=P_J$ normalizes both $D_i$ by [restriction](1_frames.md#8_chart/1_frames::lem::restriction). Their generated group covers the scalar, so is normal in $J$ with a $p$-group quotient. Perfection gives the first assertion. Put $C_i=P_{D_i}$, normal in $H$. Then $[H,D_i]\le C_i$, so each $D_i$ normalizes $C_1 C_2$ and acts trivially on $H/(C_1 C_2)$. The remaining quotient of $J$ is thus a perfect central $p$-cover. By [ordinary_extensions](4_extensions.md#8_chart/4_extensions::thm::ordinary_extensions) its kernel is trivial, proving the product formula.

For the ordinary edge use $D=F_0[T_D]$ and its conjugate $gDg^{-1}=F_0[\pi(g)T_D\pi(g)^{-1}]$. Their marks intersect in exactly the retained mark. Apply [join](1_frames.md#8_chart/1_frames::lem::join). $\blacksquare$

---

<a id="8_chart/11_boundaries::lem::nested_middle"></a>`lem::nested_middle` << [def::local](#8_chart/11_boundaries::def::local)

**Lemma (A local block around a release).**
For an ordinary edge $D<F_0$ one can choose full middles on $W$ and $W'$ with $W\subseteq W'$ of codimension at most one, as paired summands with the analogous dual inclusion. Set $a=r+16$. One can further choose $W'=W_g\oplus U_0$ with $\dim U_0=a$, $W_g\le W$ a common supported summand. Inside $T_{F_0}$ there is a pointwise stabilizer $T_{\mathrm{loc}}$ supported on the paired complement of $W_g$ with middle $\operatorname{SL}(U_0)$. It commutes with $S_g=\operatorname{SL}(W_g)$ and contains a shear moving the released vector outside the old mark, or the corresponding dual shear.

**Proof.**

Choose a minimal paired completion of the old mark. Inside it choose a minimal one of the retained mark by [completion](1_frames.md#8_chart/1_frames::lem::completion). Their ranks differ by at most one, since the ordinary size drops by one and the pairing rank drops by zero or one. Their complementary spaces give the asserted full middles $W\subseteq W'$ in both signs.

Take $U_0$ to include the possible exceptional axis of $W'$ and otherwise enough common middle axes for size $a$. There are at least $15$ axes left in $W_g$ by [local](#8_chart/11_boundaries::def::local). The stabilizer of the retained marks on the complementary block, extended by the identity on $W_g$, has the stated properties by its block description.
In the primal convention write the old space as $U'\oplus Fv$ with $U'$ retained. Take $w\in U_0\cap W$ nonzero and choose a form supported off $W_g$, killing $U'$ and $w$, with value one on $v$. This is possible since $v$ lies outside $U'+W$. Then $1+w\lambda_0$ for that form $\lambda_0$ is the required shear. The dual construction is identical after exchanging signs. $\blacksquare$

---

<a id="8_chart/11_boundaries::lem::mixed"></a>`lem::mixed` << [def::local](#8_chart/11_boundaries::def::local), [8_chart/10_parents::def::interval](10_parents.md#8_chart/10_parents::def::interval)

**Lemma (A moving edge and an ordinary release).**
Suppose $D<E,F_0$ are two parent edges in [local](#8_chart/11_boundaries::def::local), with $T_E=T_D$ and $F_0$ an ordinary release. Then $J=E\vee F_0$ has one ordinary and one moving drop above $D$, and covers both parents.

**Proof.**

Use [nested_middle](#8_chart/11_boundaries::lem::nested_middle). Take the true restrictions

$$
 D_g=D[S_g]=F_0[S_g],\quad E_g=E[S_g],\quad
 F_{\mathrm{loc}}=F_0[T_{\mathrm{loc}}].
$$

The equality is nested restriction. By [local](#8_chart/11_boundaries::lem::local) the kernel difference between $D_g$ and $E_g$ is one moving copy, so this is an atom over $S_g$. Indeed a strict fixed-scalar inclusion must lose a moving copy by [static_interval](9_nodes.md#8_chart/9_nodes::lem::static_interval). All grades above $D_g$ inside $J[S_g]$ are thin on $S_g$ with total moving count at most $r$, by the same comparison and restriction.

**The local group fixes this atom.** The group $F_{\mathrm{loc}}$ normalizes $D_g$ as the restriction of $F_0$ and normalizes $J[S_g]$, since its scalar commutes with $S_g$. It preserves the family of all atoms over $D_g$ in this fixed-scalar interval.

By [equal_interval](10_parents.md#8_chart/10_parents::lem::equal_interval) applied to their join, the atoms give distinct signed lines in multiplicity spaces of total dimension at most $r$. Thus there are at most $(q^r-1)/(q-1)<q^{a-1}$ of them. The local middle $\operatorname{SL}(U_0)$ normally generates $T_{\mathrm{loc}}$ by [normal_generation](1_frames.md#8_chart/1_frames::lem::normal_generation). Hence [small_permutation](1_frames.md#8_chart/1_frames::lem::small_permutation) makes the action of its perfect $p$-cover $F_{\mathrm{loc}}$ trivial. In particular this group normalizes $E_g$.

**The actual kernel is generated locally.** Write $H=P_J$, $A=P_E$, $B_0=P_{F_0}$ and $C=P_D$. Since $J=\langle A,F_0\rangle$, $H$ is generated by $B_0$ and all $F_0$-conjugates of $A$. We claim that just the $F_{\mathrm{loc}}$-conjugates suffice together with $B_0$. By [frattini](8_lie.md#8_chart/8_lie::lem::frattini) it suffices to check the spanning assertion on

$$
 Q=H/(B_0\Phi(H)).
$$

This is a $T_{F_0}$-module thin on $\operatorname{SL}(W')$ by [quotient](10_parents.md#8_chart/10_parents::lem::quotient) and [local](#8_chart/11_boundaries::lem::local). It is generated by the scalar translates of the image of $A$. That image as a $T_D$-module is a quotient of $A/(C\Phi(A))$, by the action of $D\le F_0$. If nonzero it is generated by a single moving simple on $W$, by [atom](10_parents.md#8_chart/10_parents::lem::atom) and [generated](6_radical.md#8_chart/6_radical::lem::generated). If zero there is nothing to prove.

In the restriction of $Q$ to $\operatorname{SL}(W)$ this simple sits inside a single moving copy on $W'$ with fixed field multiplicity column. Indeed each $W'$ copy restricts to one copy on $W$ plus static coordinates, and the intertwining statement is [signed_maps](3_thin.md#8_chart/3_thin::lem::signed_maps). The group $\operatorname{SL}(U_0)$ recovers all missing axes of this copy, since at most one axis was missing and $U_0\cap W$ has positive dimension. The same reasoning uses the dual subspaces in the dual case.

By [cyclic](6_radical.md#8_chart/6_radical::lem::cyclic) the full scalar span of this copy adds only static root evaluations. Each value is obtained already with an opposite root supported on the $U_0$ axes and the corresponding vector in the recovered copy, by realizing any prescribed field pairing. These roots are in $T_{\mathrm{loc}}$. Thus its span is all of $Q$, proving the claim.

**The join.** The group $A$ normalizes $E_g$, as the latter is a canonical restriction inside $E$. All its local conjugates do too, by the first part. The shear of [nested_middle](#8_chart/11_boundaries::lem::nested_middle) lifts in $F_{\mathrm{loc}}$. By [product](#8_chart/11_boundaries::lem::product), $B_0$ is the product of $C\le A$ and its conjugate by that lift.

Hence the whole $H$ normalizes $E_g$. The preimage of $S_g$ in $J$ is $H E_g$ with terminal $E_g$, since the quotient by $E_g$ is a $p$-group. The common-support computation of [local](#8_chart/11_boundaries::lem::local) now gives moving drop one. The scalar drop is the single release since $\pi J=T_{F_0}$. The total drop two proves both covering assertions. $\blacksquare$

---

<a id="8_chart/11_boundaries::lem::obstruction"></a>`lem::obstruction` << [def::local](#8_chart/11_boundaries::def::local), [8_chart/7_sections::def::common](7_sections.md#8_chart/7_sections::def::common)

**Lemma (A last moving quotient for two ordinary parents).**
Suppose two distinct ordinary parents $E_1,E_2$ of $D$ generate $J$ in the local interval. Write $T_i=\pi E_i$, $T'=\pi J$, $H=P_J$ and use the notation for the two marks in [common](7_sections.md#8_chart/7_sections::def::common). The two released marks may coincide. Assume there is a positive moving drop between $D$ and $J$. Then, up to exchanging the signs, there is an epimorphism

$$
 J\longrightarrow W'\rtimes T',\qquad
 W'=\ker L'/(U'\cap\ker L'),
$$

over $T'$ with the following properties.

1. Its restriction $h':H\to W'$ is onto.
2. Each $E_i$ maps to the graph of $\delta_{a_i}|_{T_i}$ for some $a_i\in V$, with $\delta$ as in [displacement](7_sections.md#8_chart/7_sections::lem::displacement).
3. We have $a_1-a_2\in U(D)$, the primal space in the mark of $D$.

**Proof.**

The canonical restriction $J[T_D]$ is strictly above $D$ by [local](#8_chart/11_boundaries::lem::local). Take a saturated fixed-scalar chain

$$
 D=D_0<D_1<\cdots<D_b=J[T_D].
$$

For each $i$ propagate the ordinary parent along this chain by taking $E_i\vee D_j$. By [mixed](#8_chart/11_boundaries::lem::mixed) each resulting group is an ordinary parent above $D_j$ and each step in $j$ changes just one moving copy at the unchanged scalar $T_i$. The last group is $J[T_i]$, since it is contained there and has moving drop zero to $J$, as does $D_b$. Put

$$
 D^-=D_{b-1},\qquad E_i^-=E_i\vee D^-,\qquad B_i=P_{J[T_i]}.
$$

Then $E_i^-<J[T_i]$ and $D^-<J[T_D]$ are fixed-scalar atoms. The two $E_i^-$ still generate $J$ because they contain the original generators $E_i$. We have $H=B_1 B_2$ by [product](#8_chart/11_boundaries::lem::product), and each $B_i$ is normal in $H$.

1. **A quotient of the kernel.**
   Choose $S_*$ off a minimal paired completion of the mark of $D$, with full middles as in [common](7_sections.md#8_chart/7_sections::def::common). Put $P_*=P_{J[S_*]}$, normal in $H$. By [atom](10_parents.md#8_chart/10_parents::lem::atom) the edge from $E_i^-$ to $J[T_i]$ has a split image with translation space one signed middle simple $W_i^{\epsilon_i}$, where the radical acts trivially. It maps $E_i^-$ to the origin stabilizer. On $B_i$ the translation homomorphism is equivariant for the scalar $T_i$, since conjugation there induces the linear part in the split image. Project its values to the signed supported summand to get

   $$
    b_i:B_i\to W_*^{\epsilon_i}
   $$

   equivariant under $S_*$.

   These maps are onto on $P_*$. Indeed the terminal of the preimage of $S_*$ maps onto the terminal in $W_i^{\epsilon_i}\rtimes S_*$. The latter is exactly $W_*^{\epsilon_i}\rtimes S_*$, since restriction splits the module into that moving summand and static coordinates. Nested restriction gives $J[S_*]$ for the source terminal, and taking scalar identity yields the assertion. Both maps kill the kernel of $D^-[S_*]$.

   By [local](#8_chart/11_boundaries::lem::local) the inclusion $D^-[S_*]<J[S_*]$ is an atom of relative moving count one at the same scalar. Both restrictions on $P_*$ factor through the elementary quotient by $\Phi(P_*)P_{D^-[S_*]}$. This quotient is one moving simple by [atom](10_parents.md#8_chart/10_parents::lem::atom) with exact scalar $S_*$. Thus the signs agree, say $\epsilon$, and one map can be multiplied by a nonzero field scalar to make their restrictions identical by [signed_maps](3_thin.md#8_chart/3_thin::lem::signed_maps). Throughout these comparisons the $S_*$-action can be taken using the same lifts inside $D^-[S_*]$.

   **One map on the kernel.** Write $b$ for the common restriction to $P_*$. It is invariant under conjugation by $B_i$ because it extends to the homomorphism $b_i$ and $P_*$ is normal in $H$. Hence $b$ is invariant under $H=B_1 B_2$.

   Choose $s\in S_*$ with $s-1$ invertible on $W_*^\epsilon$, for instance multiplication by a nonidentity element of norm one in the degree $\dim W_*$ field extension of $F$, using the dual action for the other sign. Its determinant is one, and the norm kernel has order $(q^{\dim W_*}-1)/(q-1)$. Take a lift $z\in D^-[S_*]$. Since $[z,H]\le P_*$ by [restriction](1_frames.md#8_chart/1_frames::lem::restriction), we may set

   $$
    h:H\longrightarrow W_*^\epsilon,\qquad h(x)=(s-1)^{-1}b([z,x]).
   $$

   The identity $[z,xy]=[z,x]x[z,y]x^{-1}$ and invariance give additivity. On each $B_i$ we have $b([z,x])=b_i([z,x])=(s-1)b_i(x)$, so $h$ extends both maps. In particular it is equivariant under the common lifts of $S_*$ since the two invariant domains generate $H$, and kills both $P_{E_i^-}$.

   **Extending the dual map.** Set $A=(H/\Phi(H))^\vee_k$ with the contragredient action induced by conjugation, which factors through $T'$. Its subspace $A_i$ annihilating $P_{E_i^-}$ is $T_i$-invariant, using lifts in $E_i^-$. It is thin on the full middle $S_i$ with at most one moving constituent. Indeed its dual is $H/(\Phi(H)P_{E_i^-})$, an elementary factor of the interval from $H$ to $P_{E_i^-}$. The upper part to $B_i$ is static by canonical restriction, and the remaining part is the one atom above $E_i^-$. Apply [refinement](5_orbits.md#8_chart/5_orbits::lem::refinement), [thin_split](3_thin.md#8_chart/3_thin::lem::thin_split) and prime duality.

   The dual of $h$ gives a nonzero $S_*$-map from the signed prime dual of $W_*^\epsilon$ into $A_1\cap A_2$. Use trace to identify it with the opposite field sign. Also $A^{T'}=0$. Otherwise an invariant nonzero character of $H$ would give a nontrivial perfect central $p$-cover of $T'$ by factoring $J$ by its kernel, contrary to [ordinary_extensions](4_extensions.md#8_chart/4_extensions::thm::ordinary_extensions).

   Apply [extend](7_sections.md#8_chart/7_sections::lem::extend) with the sign of this dual input. We obtain a $T'$-equivariant embedding of the corresponding signed middle into $A$. Dualizing gives a $T'$-equivariant epimorphism $h':H\to (W')^\epsilon$. The image of $P_{E_i^-}$ is fixed pointwise by $T_i$.
   To see this, use the convention in which the dual input is primal. Under the embedding, the image of $\ker L_i$ lies in $A_i$, so all elements of $P_{E_i^-}$ annihilate it. For $t\in T_i$ and $z\in\ker L'$ the difference $tz-z$ lies in $\ker L_i$, proving invariance of those functionals on the middle quotient. The same argument applies after exchanging signs.

2. **A split extension and the two sections.**
   In $J/\ker h'$ the image of $E_i^-$ is a perfect central $p$-cover of $T_i$, so its kernel is trivial by [ordinary_extensions](4_extensions.md#8_chart/4_extensions::thm::ordinary_extensions). The same image is already obtained from $E_i$, which covers that scalar. The whole quotient is an extension of $T'$ by one moving simple inflated from its middle. It splits by the same theorem.

   Take the convention in which the translation target is primal, so the split group is $W'\rtimes T'$. The images of the $E_i$ are graphs of cocycles. By [displacement](7_sections.md#8_chart/7_sections::lem::displacement) they have the form

   $$
    \{(\delta_{a_i}(t),t):t\in T_i\},\qquad a_i\in V.
   $$

3. **Agreement on the common scalar.**
   The two graphs contain the image of the same $D$ over $T_D$. Hence $\delta_{a_1-a_2}(t)=0$ for every $t\in T_D$. The kernel formula in [displacement](7_sections.md#8_chart/7_sections::lem::displacement) now gives $a_1-a_2\in U(D)$. $\blacksquare$

---

<a id="8_chart/11_boundaries::lem::distinct"></a>`lem::distinct` << [def::local](#8_chart/11_boundaries::def::local)

**Lemma (Distinct ordinary releases).**
If the two ordinary parents have different released marks, their join has two ordinary drops and no moving drop above $D$, hence covers each parent. The local dimension bound of [local](#8_chart/11_boundaries::def::local) suffices here.

**Proof.**

The mark of the scalar join is the componentwise intersection of the marks by [join](1_frames.md#8_chart/1_frames::lem::join). The scalar size drops by two, since the two distinct equations either come from different signs or from distinct hyperplanes in the same space. In either sign the sum of the two corresponding mark spaces is the old space of that sign.

Suppose there were a positive moving drop and use [obstruction](#8_chart/11_boundaries::lem::obstruction) with its convention for the target sign. Then $a_1-a_2\in U(D)=U_1+U_2$. Choose $a$ congruent to $a_i$ modulo $U_i$ for both $i$. The two graphs lie in the single graph of $\delta_a$ on $T'$ by [displacement](7_sections.md#8_chart/7_sections::lem::displacement). They cannot generate the affine image with its nonzero translation group, contradicting generation of $J$. The rank assertion and the two covering assertions follow by [local](#8_chart/11_boundaries::lem::local). $\blacksquare$

---

<a id="8_chart/11_boundaries::lem::ordinary_pair"></a>`lem::ordinary_pair` << [def::local](#8_chart/11_boundaries::def::local), [8_chart/9_nodes::def::rank](9_nodes.md#8_chart/9_nodes::def::rank)

**Lemma (The join of two ordinary parents).**
Suppose the hypotheses of [local](#8_chart/11_boundaries::def::local) hold with the stronger bound $n\ge30(r+4)+60$, as in the formal family. The join of any two distinct ordinary parents of $D$ covers both. If their released marks coincide the drop above $D$ is one ordinary and one moving. If the marks are different the drop is two ordinary.

**Proof.**

By [distinct](#8_chart/11_boundaries::lem::distinct) it remains to treat coincident marks. Write $E_1,E_2$ for the parents, $J$ for their join, $T'=T(U',L')$ for their common scalar and $H=P_J$. Each parent is strictly below $J$ at that scalar. Thus there is a positive moving drop. Apply [obstruction](#8_chart/11_boundaries::lem::obstruction), exchanging signs so its target is primal. The two graphs cannot coincide because together they generate the full affine quotient. With $v=a_1-a_2$ we have

$$
 v\in U(D)\setminus U',\qquad U(D)=U'+Fv,\qquad L(D)=L'.
$$

Indeed the difference is in $U(D)$ and cannot be in $U'$ by [displacement](7_sections.md#8_chart/7_sections::lem::displacement). Hence the actual single release was in this sign.

**One extra column.** Put $V''=V\oplus Fe$ with last covector $e^\vee$. Extend forms on $V$ by zero on $e$. In $\operatorname{SL}(V'')$ put

$$
 T''=T(U',L'+Fe^\vee).
$$

Its elements act by $g\in T'$ on $V$ and send $e$ to $e+t$ with $t\in\ker L'$. With $X'=U'\cap\ker L'$ the homomorphism

$$
 T''\to W'\rtimes T',\qquad (t,g)\longmapsto (t\bmod X',g)
$$

is onto with central kernel $X'$. The pointwise stabilizers $T_i''$ in $T''$ of $e-a_i$ are defined by $t=ga_i-a_i$ and map isomorphically to the two graphs. The common stabilizer $T_0''$ of both vectors projects to exactly $T_D$, since it requires $gv=v$ as vectors in $V$.
The two vectors are independent modulo $U'$ because $v\notin U'$. Thus $T_i''$ give two distinct ordinary releases from $T_0''$ and generate $T''$ by [join](1_frames.md#8_chart/1_frames::lem::join).

**The pullback retaining the old kernels.** Take pairs in $J\times T''$ with the same image in $W'\rtimes T'$. Inside this group embed each $E_i$ via its first coordinate and the unique lift of its graph to $T_i''$. The embeddings agree on $D$ since $\pi D$ fixes $v$ exactly. Denote the three copies by $\widetilde E_i,\widetilde D$ and their generated group by $\widetilde J$. It is perfect and projects onto both $J$ and $T''$.

Its kernel over $T''$ identifies via the first projection with a subgroup $\widetilde H\le\ker h'\le H$. Under this identification the kernels of $\widetilde E_i,\widetilde D$ are exactly the original $P_{E_i},P_D$. Each element of $\ker h'$ lifts in $\widetilde J$ to a pair with second entry in the central subgroup $X'$. Thus $\widetilde H$ is normal in $J$ and

$$
 [J,\ker h']\le\widetilde H.
$$

Indeed for $x\in J$ and $y\in\ker h'$ choose lifts $(x,t_x),(y,t_y)$ in $\widetilde J$. Since $t_y\in X'$ is central, their commutator is $([x,y],1)$. The new scalar kernel is a $p$-group, and the interval from $\ker h'$ to $\widetilde H$ contributes only static grades.

**Applying the distinct-release case.** The new marks have bottom ordinary size $s(D)+2$, with one extra vector and one extra covector. The subgroup of $T_0''$ corresponding to a full middle of $T_D$ is a full middle of $T_0''$ up to the choice of paired coordinates.
Indeed change the last axis from $e$ to $e-a_1$. The last covector is still $e^\vee$. Extending forms in $L'$ to kill $e-a_1$ instead of $e$ changes them only by multiples of $e^\vee$, leaving the enlarged covector space unchanged. Thus $T_0''$ fixes the new axis and its dual and acts on $V$ through exactly $T_D$.

Hence the relative grades from $\widetilde H$ to $P_D$ are thin with counts bounded by the old ones. Intersect the old chain with $\widetilde H$ and compare by [inheritance](5_orbits.md#8_chart/5_orbits::lem::inheritance) and [refinement](5_orbits.md#8_chart/5_orbits::lem::refinement), using the same lifts in the copy of $D$. The local hypotheses are valid with $r+2$ in place of $r$ by the stronger dimension bound. Each $\widetilde E_i$ is still an ordinary parent, since in that copy the full scalar restriction to $T_0''$ corresponds to the original one to $T_D$ and has terminal $\widetilde D$.

By [distinct](#8_chart/11_boundaries::lem::distinct) there is zero moving difference between $\widetilde H$ and $P_D$. In $H$ the part from $\ker h'$ to $\widetilde H$ is static as proved above, and the part from $H$ to $\ker h'$ contributes exactly one moving simple after restriction. Use [refinement](5_orbits.md#8_chart/5_orbits::lem::refinement) to add the counts. Thus the original join drops one ordinary and one moving unit, proving the claim. $\blacksquare$

---

<a id="8_chart/11_boundaries::lem::exchange"></a>`lem::exchange` << [8_chart/9_nodes::def::rank](9_nodes.md#8_chart/9_nodes::def::rank)

**Lemma (Propagation of a parent).**
In the formal family any two distinct parents of the same node have a join covering both. For any one parent $E>D$ and any ancestor $X\ge D$, the join $E\vee X$ is $X$ or covers $X$. In particular adjoining $b$ parents above $D$ can drop rank by at most $b$.

**Proof.**

For two fixed-scalar edges use [equal_interval](10_parents.md#8_chart/10_parents::lem::equal_interval) on their join. For the other cases use [mixed](#8_chart/11_boundaries::lem::mixed) or [ordinary_pair](#8_chart/11_boundaries::lem::ordinary_pair) with the join as top group, as allowed by [local](#8_chart/11_boundaries::lem::local). This proves the pair assertion with drop two. For the second assertion take a saturated chain from $D$ to $X$. At each step the propagated parent is already absorbed, is the next member of the chain, or is distinct from that next parent and therefore propagates as a cover by the first assertion. This gives the claim by induction, and [immediate](10_parents.md#8_chart/10_parents::lem::immediate) gives the rank bound. $\blacksquare$

---

<a id="8_chart/11_boundaries::thm::boundary_chart"></a>`thm::boundary_chart` << [8_chart/9_nodes::def::rank](9_nodes.md#8_chart/9_nodes::def::rank), [8_chart/1_frames::def::cover](1_frames.md#8_chart/1_frames::def::cover)

**Theorem (One normal subgroup for a whole boundary).**
Let $E_i$ be any nonempty family of parents of $D$ in the formal family, $J$ their join, $H=P_J$ and $T'=\pi J$. There is a perfect intermediate $D\le J_0\le J$ over $T'$ with only ordinary rank drop above $D$. Set

$$
 B_0=P_{J_0},\qquad K_0=B_0\Phi(H).
$$

There is an epimorphism $J\to(H/K_0)\rtimes T'$ with kernel $K_0$, trivial translation on $J_0$. The subgroup $K_0$ is normal in $J$, contains $P_D$ and normalizes every perfect intermediate $D\le X\le J$ with pointwise scalar. All moving multiplicities between $H$ and $P_D$ are realized on $H/K_0$ on a common supported middle, and

$$
 P_X\trianglelefteq K_0P_X\trianglelefteq H.
$$

For any $A\le P$ normalized by $J$ and every nonempty subfamily with join $J_I$ we have

$$
 (A\cap J_I)^{[2]}
 \ \le\ [A\cap K_0,J_I]\
 \le\ \prod_{i\in I}(A\cap K_0\cap E_i).
$$

Here $(A\cap J_I)^{[2]}$ denotes the second derived subgroup of $A\cap J_I$. The same $K_0$ is used for all subfamilies.

**Proof.**

Choose from the ordinary parents a basis of the released hyperplane equations on each sign of the mark of $D$. Their join $J_0$, or $D$ for an empty choice, has scalar $T'$ by [join](1_frames.md#8_chart/1_frames::lem::join). The number selected equals the drop in ordinary size. Thus by [exchange](#8_chart/11_boundaries::lem::exchange) there is no moving drop between $D$ and $J_0$. In particular $J_0[T_D]=D$ by [canonical_restriction](9_nodes.md#8_chart/9_nodes::lem::canonical_restriction).

For every original parent $E_i$, [exchange](#8_chart/11_boundaries::lem::exchange) shows that $J_0\vee E_i$ equals $J_0$ or is a parent above $J_0$. All have scalar $T'$, and they generate $J$. Apply [equal_interval](10_parents.md#8_chart/10_parents::lem::equal_interval) with bottom $J_0$ to the strict ones. This gives the epimorphism, kernel and full moving multiplicities between $H$ and $B_0$.

When there are no strict ones, take the scalar map $J=J_0\to T'$ with $K_0=H$. In both cases the grades from $K_0$ to $B_0$ are static on the middle of $T'$ by [refinement](5_orbits.md#8_chart/5_orbits::lem::refinement). Those from $B_0$ to $P_D$ are static on the middle of $T_D$ by the first paragraph.

It follows that all grades from $K_0$ to $P_D$ are static on a full middle of $T_D$, by [local](#8_chart/11_boundaries::lem::local) for the change of support and [refinement](5_orbits.md#8_chart/5_orbits::lem::refinement). Thus $(K_0D)^\infty=D$ by [inheritance](5_orbits.md#8_chart/5_orbits::lem::inheritance) and [static_interval](9_nodes.md#8_chart/9_nodes::lem::static_interval). In particular $K_0$ normalizes $D$.

For any indicated intermediate $X$, a middle of $T_D$ contains a supported group normally generating $\pi X$, by [completion](1_frames.md#8_chart/1_frames::lem::completion) and [normal_generation](1_frames.md#8_chart/1_frames::lem::normal_generation). Hence $X$ is generated by the $X$-conjugates of $D$. Since $K_0$ is normal in $J$, it normalizes every such conjugate. Thus $K_0$ normalizes $X$ and $P_X$. The second normality follows since $H/K_0$ is abelian.

Finally $A\cap J_I\le H$ has abelian image modulo $K_0$, so its first derived subgroup lies in $A\cap K_0$, proving the first inclusion. Put $N=A\cap K_0$. It is normalized by $J$, and $N$ normalizes every $E_i$. Hence $N\cap E_i$ is normal in $N$ and $[N,E_i]\le N\cap E_i$.

Their product is normal in $N$. Each $E_i$ with $i\in I$ acts trivially on $N$ modulo its own factor, so preserves the product and acts trivially modulo the product. The same is true of the generated group $J_I$, proving the second inclusion. $\blacksquare$

---

<a id="8_chart/11_boundaries::lem::line"></a>`lem::line` << [8_chart/9_nodes::def::rank](9_nodes.md#8_chart/9_nodes::def::rank), [8_chart/7_sections::def::common](7_sections.md#8_chart/7_sections::def::common)

**Lemma (Intervals of length two).**
Suppose $D\le B$ are nodes and $r(D)-r(B)=2$. There are at most $q+1$ parents of $D$ below $B$.

**Proof.**

Two distinct such parents generate $B$ by [exchange](#8_chart/11_boundaries::lem::exchange) and strict rank loss in [rank_drop](9_nodes.md#8_chart/9_nodes::lem::rank_drop). We may assume there are at least two. Use [immediate](10_parents.md#8_chart/10_parents::lem::immediate) and split according to $s=s(D)-s(B)$.

1. **No ordinary drop.** If $s=0$, the parents correspond to lines in one or the other of two multiplicity spaces of total dimension two by [equal_interval](10_parents.md#8_chart/10_parents::lem::equal_interval). There are at most $q+1$.

2. **Two ordinary drops.** If $s=2$, then $u(D)=u(B)$, so every parent is ordinary by monotonicity of the moving count. Their retained marks are distinct by [ordinary_pair](#8_chart/11_boundaries::lem::ordinary_pair). A retained hyperplane contains the corresponding space of the mark of $B$. The two quotient dimensions sum to two, so there are at most $q+1$ hyperplanes in the two signs together.

3. **One ordinary drop.** If $s=1$, at most one parent has unchanged scalar since any two parents generate $B$. All ordinary parents have scalar $T'=\pi B$. If there are at least two, fix such a pair and a single epimorphism

   $$
        \chi:B\longrightarrow W'\rtimes T'
   $$

   from [obstruction](#8_chart/11_boundaries::lem::obstruction), taking its target sign as primal. The moving drop is one. The pair maps to graphs, and $\chi(P_D)=1$.

   Consider **any** ordinary parent $E$ in the interval. Since $E[T_D]=D$, we have $[P_E,D]\le P_D$ by [restriction](1_frames.md#8_chart/1_frames::lem::restriction). Hence $\chi(P_E)$ is a translation subgroup fixed pointwise by $T_D$. It is $T'$-invariant since $E$ covers $T'$. On a full middle of $T'$, the module $W'$ is the irreducible natural, and $T_D$ acts nontrivially on the common support. Therefore $\chi(P_E)=1$.

   Thus $\chi(E)$ is the graph of a cocycle on $T'$. It is $\delta_a$ for some $a\in V$, unique modulo $U(B)$, by [displacement](7_sections.md#8_chart/7_sections::lem::displacement). All the graphs agree on $T_D$ since they contain $\chi(D)$. Their parameters therefore differ by elements of $U(D)$, by the same lemma. There are at most $|U(D)/U(B)|\le q$ choices. No two parents give the same graph since they generate $B$ and $\chi$ is onto. Including the possible parent with unchanged scalar gives the bound. $\blacksquare$

---

<a id="8_chart/11_boundaries::lem::parent_count"></a>`lem::parent_count` << [8_chart/9_nodes::def::rank](9_nodes.md#8_chart/9_nodes::def::rank)

**Lemma (Counting immediate parents).**
For $D\le B$ of rank difference $d=r(D)-r(B)$ the number of parents of $D$ in the interval is at most

$$
                  [d]_q=\frac{q^d-1}{q-1}.
$$

**Proof.**

The case $d=0$ is immediate. Choose a parent $E$ in the interval for $d>0$. Every other parent $E'$ gives a parent $E\vee E'$ of $E$ by [exchange](#8_chart/11_boundaries::lem::exchange). By [line](#8_chart/11_boundaries::lem::line) each image has at most $q$ preimages, since the interval from $D$ to that image already contains $E$ as a parent of $D$. By [immediate](10_parents.md#8_chart/10_parents::lem::immediate) the remaining rank difference at $E$ is $d-1$. Induction bounds the number by $1+q[d-1]_q=[d]_q$. $\blacksquare$
