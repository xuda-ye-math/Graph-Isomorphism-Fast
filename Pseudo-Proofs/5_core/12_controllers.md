---
namespace: 5_core/12_controllers
imports:
  - ../1_basics/2_groups.md
  - ../1_basics/4_classical.md
  - ../3_interfaces/2_records.md
  - 10_exhaustion.md
  - 11_second.md
  - 5_charts.md
  - 6_series.md
  - 7_progress.md
  - 9_links.md
---

# Assigning a higher simple factor to an outer equation

The second-action reduction in [HJ](../references.md#references::ref::HJ) can leave an equation on small outer groups whose indices move by a large permutation group. For each such index, we find where the second action first acquires the whole inner group. This must happen in a strictly later layer, through one specific axis. We can then group the tags by these later axes and compare a temporary string. A necessary restriction obtained in this way always refers to the original group.

---

<a id="5_core/12_controllers::def::controller"></a>`def::controller` << [5_core/11_second::def::tags](11_second.md#5_core/11_second::def::tags)

**Definition (First layer of control).**
Take the two-action equation at $r$ with $S_j\le\beta_j(K_j)$ on the selected axes. For $j$ let

$$
         t(j)=\min\{t:\beta_j(M_t\cap K_j)\supseteq S_j\}.
$$

This exists since $M_d=K$. It is invariant under the $E$-action on indices by normality of the $M_t$, normality of $K$ and the composition laws for $\beta$. For the outer equation use all indices $J'$ at one common such $t$, for example the least value present. Use the tags for $J'$ as the new string domain $V$.

---

<a id="5_core/12_controllers::lem::unique"></a>`lem::unique` << [def::controller](#5_core/12_controllers::def::controller)

**Lemma (Unique control).**
One has $t>r$ and, for $j\in J'$,

$$
              \beta_j(B_t\cap K_j)=1,\qquad
              \beta_j(L_t\cap K_j)\supseteq S_j .
$$

Write $U=L_t\cap K_j$ and let $p_a$ be the projection of $L_t$ to $S_a$. There is a unique axis $a=a(j)\in I_t$ such that $\beta_j|_U$ factors through $U\to p_a(U)$. The assignment is equivariant under $E$. With

$$
                         R_a=K_a\cap\ker\theta_a
$$

one has $\beta_j(R_a\cap K_j)=1$.

**Proof.**

1. **The first layer.** All images in the definition are normal in $\beta_j(K_j)$. They are trivial or contain $S_j$, by the trivial centralizer of $S_j$ in its automorphism group. Since $L_r$ fixes the occurrences giving $\beta$ and $M_r/L_r$ is low by [depth](6_series.md#5_core/6_series::lem::depth), the image at $r$ is trivial.

   This gives $t>r$. The images at $M_{t-1}$, then $B_t$, are trivial after intersecting with $K_j$. For the second assertion use the low quotient $B_t/M_{t-1}$ and the same normality. If the image at $L_t$ were trivial, the image at $M_t$ would come from a section of the low quotient $M_t/L_t$, a contradiction.

2. **One coordinate.** Each $U\cap\ker p_a$ has normal image in $\beta_j(U)$, so again a trivial image or one containing $S_j$. If all contained $S_j$, their iterated commutator would still have image containing it by perfection. The commutator lies in their intersection $B_t\cap K_j$, impossible by step 1. At least one coordinate therefore suffices.

   If distinct $a,b$ sufficed, there would be surjections $f_a:p_a(U)\to\beta_j(U)$ and $f_b:p_b(U)\to\beta_j(U)$. The joint projection would lie in

   $$
             \{(v,w)\in p_a(U)\times p_b(U): f_a(v)=f_b(w)\}.
   $$

   For each $v$ the fraction of $w$ satisfying this equation is $1/|\beta_j(U)|$. Therefore

   $$
        [L_t:U]\ \ge\ |\beta_j(U)|\ \ge\ |S_j|\ >\ |I_r|.
   $$

   Here the first inequality uses surjectivity of $L_t$ to $S_a\times S_b$ and the last uses [sizes](5_charts.md#5_core/5_charts::lem::sizes). On the other hand $[L_t:U]$ is the orbit size of $j$ under $L_t$. This proves uniqueness.

3. **Stabilizers.** Conjugating the factorization transports its coordinate, proving equivariance. In particular $K_j$ fixes $a$. For $g\in R_a\cap K_j$ all commutators with $U$ lie in $U$ and have trivial $p_a$ by the definition of $\theta_a$. Thus $\beta_j(g)$ centralizes $\beta_j(U)$, which contains $S_j$, so it is trivial. All tests in the proof use projections, generator images and kernels of [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). $\blacksquare$

---

<a id="5_core/12_controllers::lem::moves"></a>`lem::moves` << [def::controller](#5_core/12_controllers::def::controller), [5_core/9_links::def::links](9_links.md#5_core/9_links::def::links)

**Lemma (Motion between indices with the same control).**
If some $R_a$ moves a $j$ with $a(j)=a$, a necessary strict restriction of the original comparison or a failure follows at the earlier layer $r$. Otherwise $R_a$ fixes all the indices with this control and acts there with trivial $\beta$. In particular $B_t$ then fixes all of $J'$ with trivial $\beta$.

**Proof.**
On the indices assigned to $a$ take the orbits of $R_a$. This group is normal in $E_a$, and all such groups are transported by $E$. Thus the resulting partition is invariant under $E$. Within an orbit set $\varphi_{jl}=\beta_j(h)$ for any $h\in R_a$ carrying $j$ to $l$. By [unique](#5_core/12_controllers::lem::unique) two choices differ on the right by an element with trivial image, so the link is well-defined. The composition law gives consistency.

The source links obey $\varphi_{gj,gl}=\beta_l(g)\varphi_{jl}\beta_j(g)^{-1}$ for $g\in E$, by conjugation of the indicated moves. Define target links by $\varphi'_{jl}=c_l\varphi_{jl}c_j^{-1}$. Every solution of the full equation therefore satisfies

$$
                \theta_l(g)\varphi_{jl}
                      =\varphi'_{gj,gl}\theta_j(g).
$$

A nontrivial orbit gives a strict restriction or failure by [linked](9_links.md#5_core/9_links::lem::linked). Otherwise use [unique](#5_core/12_controllers::lem::unique) and the inclusion $B_t\le R_a$ for every $a$. $\blacksquare$

---

<a id="5_core/12_controllers::def::temporary"></a>`def::temporary` << [def::controller](#5_core/12_controllers::def::controller), [5_core/10_exhaustion::def::task](10_exhaustion.md#5_core/10_exhaustion::def::task)

**Definition (Temporary stars).**
In the case with no movement in [moves](#5_core/12_controllers::lem::moves), let $D_a$ be the set of all tags $(j,z)$ with $a(j)=a$, for every axis of $I_t$. Both homogeneous strings and the cross-comparison on these stars are in the original $E$-action on $V$ from [tags](11_second.md#5_core/11_second::def::tags). The charts for the tag fibers are at $r$, while the axes indexing the stars are at $t>r$.

---

<a id="5_core/12_controllers::lem::direct"></a>`lem::direct` << [def::temporary](#5_core/12_controllers::def::temporary)

**Lemma (Solving one prescribed temporary star).**
The stars are transported by $E$, and $T_a$ has low image off $D_a$. A prescribed star comparison reduces to one comparison with low kernel in the format of [state](6_series.md#5_core/6_series::def::state), with at most one chart added to the compact parent. The complete answer lifts to the original allowed maps for the prescribed axis move. The literal case uses only bounded-arity tests and decoders on $X$.

**Proof.**

1. **Off the star.** Equivariance is [unique](#5_core/12_controllers::lem::unique). If $b\ne a$ then $T_a\le R_b$, since its image at $b$ is trivial in $L_t/B_t$. Thus off its star $T_a$ fixes the indices and has trivial $\beta$ there by [moves](#5_core/12_controllers::lem::moves). The remaining action belongs to a direct product of outer groups by the tag formula. This is low, since the outer groups are solvable by [outer](../1_basics/4_classical.md#1_basics/4_classical::lem::outer).

2. **Promote and cut.** Require the prescribed axis move by an actual transporter in $E$, and translate the target once. An empty star requires only this test. Otherwise use $E_a$ with kernel $R_a$ and parent the attained image under $(\pi,\theta_a)$. As in [promotion](7_progress.md#5_core/7_progress::lem::promotion), this is compact with one additional chart and has the literal kernel recognition when required. Its kernel fixes the indices of the star with trivial $\beta$ by [moves](#5_core/12_controllers::lem::moves). Its action on the star is consequently low.

   To obtain the literal decoders, impose the chart cut at $r$ in this group, using the earlier fixed charts. Indeed

   $$
                         L_r\le B_t\le R_a ,
   $$

   so all chart corrections at $r$ are available. They fix the promoted parent and act trivially on the tags, as their earlier chart images are inner and $\beta$ is trivial there. Thus the full joint image on parent and star is preserved. This single cut suffices for the decoders. In the remaining kernel, decoding the axis $j$ and an ordered $W_j$-base on $\mathcal U_j$ forces the stabilizer of the decoding tuple to fix its chart and hence every tag there. Use [bases](../3_interfaces/2_records.md#3_interfaces/2_records::lem::bases), [cut](6_series.md#5_core/6_series::lem::cut) and the orbit decoders of [state](6_series.md#5_core/6_series::def::state).

3. **A low kernel.** Apply [invisible](6_series.md#5_core/6_series::lem::invisible) to the obtained state on this star. It preserves the whole joint image and obtains a low kernel. In a generated input one can use this step directly without needing the preceding chart decoder. A subgroup restriction preserves the already valid decoders.

   Compare in the low-kernel state. Take the full preimage in the prescribed-axis stabilizer $E_a$ under the joint action on the promoted parent and $D_a$, using its kernel in $E_a$ before the cuts. Then restore the axis transporter. This yields the exact star comparisons required in [task](10_exhaustion.md#5_core/10_exhaustion::def::task). $\blacksquare$

---

<a id="5_core/12_controllers::lem::normalize"></a>`lem::normalize` << [5_core/10_exhaustion::def::task](10_exhaustion.md#5_core/10_exhaustion::def::task)

**Lemma (A full comparison using correctors).**
Suppose the alternatives at layer $t$ give source correctors $P\le L_t$, preserving the source string on $V$ and mapping onto $L_t/B_t$. In the ordinary case $t=i$, or in the temporary case of [temporary](#5_core/12_controllers::def::temporary), one advanced ordinary comparison suffices to recover the exact coset for the current string on $V$ in $E$. A low-kernel state is allowed for this call.

**Proof.**

1. **Cut at $t$.** Let $E^{(0)}$ be the chart restriction at $t$. We have $E=E^{(0)}P$. Indeed correction on the right into the prescribed supplements uses arbitrary inners at $t$ and these are supplied by $P$. Thus if $\mathcal S$ is the transporter of the source string to the target,

   $$
                        \mathcal S=(\mathcal S\cap E^{(0)})P .
   $$

   The same holds for the source stabilizer. On return adjoin generators of $P$ to those of the computed source stabilizer. No normality of $P$ in $E$ is needed. This step preserves every solution up to designated source corrections and does not require $L_t$ to act trivially on the string domain.

2. **Ordinary query.** When $t=i$, the cut at $t$ makes the restriction of $M_i$ low, since $B_i$ is low by [orbit](7_progress.md#5_core/7_progress::lem::orbit), the simple product has been cut to small supplements, and $M_i/L_i$ is low. The original decoders still apply. Use the advanced call directly in $E^{(0)}$.

3. **Earlier cuts for a temporary query.** Now $t>r\ge i$. Inside $E^{(0)}$ impose the chart cuts at $s<t$ in ascending order, retaining the original layer data. All $L_s$ for $s<t$ are in $B_t$ and hence satisfy the first cut at $t$. On the tags $B_t$ fixes each index with trivial $\beta$ by [moves](#5_core/12_controllers::lem::moves), so acts through a low product of outer groups. It fixes the parent.

   Just before the cut at $s$, the intersection of the current group with $L_s$ still maps onto $L_s/B_s$. Indeed any earlier corrections at $v<s$ are available by induction and are inside $B_s$. These corrections can be applied successively to lifts from $L_s$. In this intersection take the kernel on the tags and parent. Its projection to $L_s/B_s$ is normal with low quotient, because the lost tag image is low.

   More explicitly, if $U$ denotes this intersection, $N$ its joint kernel on tags and parent, and $p:U\to L_s/B_s$ the attained projection, then

   $$
           U/N\twoheadrightarrow (L_s/B_s)/p(N).
   $$

   The left side is low. Every nontrivial quotient of the high simple product contains a high factor, so $p(N)=L_s/B_s$. Consequently the cut can be corrected using elements invisible to both tags and parent. It preserves their full joint image. The generating procedure of [cut](6_series.md#5_core/6_series::lem::cut) is applicable at each step, since the correcting product is attained.

   The final restricted kernel intersects $M_t$ in a low subgroup by the interval argument of [cut](6_series.md#5_core/6_series::lem::cut). In a literal call, for a tag $(j,z)$ use tuples decoding $a=a(j)$ and $j$ and short bases in both $\mathcal U_a$ and $\mathcal U_j$. An element of the restricted kernel fixing this tuple has $\theta_a=1$, hence belongs to $R_a$. It fixes $j$ with $\beta_j=1$. Also $\theta_j=1$ by the earlier base, so the tag is fixed. This supplies the bounded decoders.

4. **Return.** In the temporary case compare the tags by the advanced call and take the entire preimage in $E^{(0)}$ under the joint action. In both cases restore the source correctors by step 1. If complete answers for the two strings are required independently, run the same calculations on their respective sides, obtaining target correctors by the homogeneous argument of [pure](10_exhaustion.md#5_core/10_exhaustion::lem::pure) whenever needed. In particular the absence of arrows on a side is checked in [alternatives](10_exhaustion.md#5_core/10_exhaustion::thm::alternatives). $\blacksquare$
