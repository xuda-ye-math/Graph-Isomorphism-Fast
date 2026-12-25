---
namespace: 5_core/7_progress
imports:
  - ../1_basics/4_classical.md
  - 5_charts.md
  - 6_series.md
---

# Progress on the current permutation action

In the star recursion of [HJ](../references.md#references::ref::HJ), a simple factor can be visible on some orbits of the query and absent on others. Its **star** collects the orbits on which the full factor can be recovered. Moving the chart of this factor to the parent quotient then removes weight from every orbit used in the star comparison.

At the first interval whose kernel is still nonlow, we therefore measure the maximum weight in a single orbit action. As long as the first interval stays fixed, restriction of the same query cannot increase this maximum. A fresh query could have larger weight, so we require such a call to pass to a strictly later interval or a low kernel.

---

<a id="5_core/7_progress::def::weight"></a>`def::weight` << [5_core/6_series::def::intervals](6_series.md#5_core/6_series::def::intervals)

**Definition (Weights and order of progress).**
Use $\lambda=D_{\rm cut}u^2 k^2$. Put

$$
                   w(P)=\sum_{S\text{ high in }P}\log|S|,
$$

where composition factors are counted with multiplicity. In a current state take $i$ to be the first index with $M_i$ not low. If there is none, the kernel is low. Otherwise let $Y/M_i$ denote the set of $M_i$-orbits on the string domain and put

$$
          b_i=\max_{O\in Y/M_i}\left\lfloor w(M_i^O)/\lambda\right\rfloor ,
$$

with value zero for an empty family. Here $M_i^O$ is the induced permutation group on the orbit $O$. Progress means increasing $i$ or, at the same $i$, decreasing $b_i$. A low kernel is terminal.

---

<a id="5_core/7_progress::lem::monotone"></a>`lem::monotone` << [def::weight](#5_core/7_progress::def::weight)

**Lemma (Hereditary bound).**
The weight is additive in normal series and nonincreasing on sections. For a subgroup restriction on the same query with the new kernel contained in the old one, the order of progress never goes backwards. This also holds when the new query is a union of orbits of the restricted group on the old domain.

**Proof.**
A composition series of the kernel concatenates with the lifted series of a quotient. Intersect a series with the chosen subgroup and refine. The part coming from a low simple factor contributes zero by [sizes](5_charts.md#5_core/5_charts::lem::sizes). The contribution coming from a high simple is at most its entire log order by the product of the sizes of the new layers.

This proves the weight statements, including quotient monotonicity by additivity. A restricted $M_t$ lies inside the old one, so no earlier low interval becomes nonlow. If the first index is unchanged, each new orbit lies inside an old orbit and its image is a section of the corresponding old image. This gives the last assertion. $\blacksquare$

---

<a id="5_core/7_progress::lem::orbit"></a>`lem::orbit` << [def::weight](#5_core/7_progress::def::weight)

**Lemma (Weight in one transitive image).**
At the first nonlow interval, $B_i$ is low. For every $M_i$-orbit $O$ of retained size,

$$
                  w(M_i^O)=O_A(u^{-1}k^2),\qquad b_i=O_A(u^{-3}).
$$

**Proof.**

Write $M=M_i$ and $L=L_i$. Then $B_i$ is low by extension since $M_{i-1}$ is low. Also $M/L$ is low by [depth](6_series.md#5_core/6_series::lem::depth).

For an $L$-invariant $D\subseteq O$ write $R_D$ for the pointwise kernel in $L$ and $J_D$ for the axes to which $R_D$ projects trivially. Its normal image in $L/B_i$ is the product outside $J_D$. Indeed each nontrivial projection is full and commuting with $T_a$ then gives the whole pure factor in the image. Removing the low image of $B_i$ from $L^O$ thus gives exactly the product on $J_O$. By [monotone](#5_core/7_progress::lem::monotone),

$$
                   w(M^O)=\sum_{a\in J_O}\log|S_a|.
$$

Fix **one** $L$-orbit $\Delta$ in $O$. The set $J_O$ is $M$-invariant and $J_\Delta\subseteq J_O$ since $R_O\le R_\Delta$.

Every $M$-orbit $C$ in $J_O$ meets $J_\Delta$. Otherwise the image of $R_\Delta$ contains the product on $C$. The same holds for every translate by $M$, hence for every $L$-orbit in $O$. The iterated commutator of these kernels maps onto the product on $C$ by perfectness. But the kernels are normal in $L$ and their intersection is $R_O$, a contradiction.

Choose $a(C)\in C\cap J_\Delta$ for each $C$. The transitive group $L^\Delta$ maps onto the product of the $S_{a(C)}$. By [packing](6_series.md#5_core/6_series::lem::packing),

$$
                  \sum_C\log\mu(S_{a(C)})\le2\log|\Delta|=O_A(k).
$$

Each term exceeds $uk$, so there are $O_A(1/u)$ classes $C$. The product on each $C$ is one minimal normal subgroup of $M/B_i$, since a normal subgroup within it is a subproduct invariant under the transitive action on $C$. By [depth](6_series.md#5_core/6_series::lem::depth) this entire product has log order $O_A(k^2)$. Sum over $C$ for the weight bound, then divide by $\lambda$ for the bound on $b_i$. $\blacksquare$

---

<a id="5_core/7_progress::def::star"></a>`def::star` << [def::weight](#5_core/7_progress::def::weight), [5_core/6_series::def::charts](6_series.md#5_core/6_series::def::charts)

**Definition (Star of an ordinary query).**
At the first nonlow layer $i$, say the action on an $M_i$-orbit $O$ sees axis $a\in I_i$ if the pointwise kernel of $L_i$ on $O$ projects trivially to $S_a$. This kernel maps to a normal subproduct in $L_i/B_i$.

Equivalently, the projection $L_i\to S_a$ descends through the induced action $L_i^O$. Define the star $D_a$ to be the union of the orbits seeing $a$. The stars are determined by the group and the query action, before considering colors. The star at $a$ is preserved by $E_a$ and is carried to the star at $ga$ by $g$. Empty stars are allowed.

---

<a id="5_core/7_progress::lem::promotion"></a>`lem::promotion` << [def::star](#5_core/7_progress::def::star)

**Lemma (Comparing a star).**
The action of $T_a$ on the complement of $D_a$ is low. To compare the colored star at $a$ to another prescribed star, first require an actual axis move. After pulling the target back by it, a nonempty star can be compared in an ordinary state with group $E_a$, kernel $K_a\cap\ker\theta_a$ and parent the attained image in $H\times F_a$.

This advances the order of progress, adds only one retained chart to the parent domain and at most $O_A(k^2)$ to its log order. In the literal case the new kernel is again literally recognized and the star has the old decoders on its restricted domain.

**Proof.**
For an orbit $O$ outside the star the pointwise kernel of $L_i$ on $O$ has image containing pure $S_a$. Given $g\in T_a$ choose $v$ in this kernel with $v B_i=g B_i$. Then $v^{-1}g\in B_i$ acts as $g$ on $O$. The choice of $v$ can depend on $O$. The entire off-star action embeds in a product of such low images of $B_i$ by [orbit](#5_core/7_progress::lem::orbit). It is low by closure.

Compute the axis transporter and stabilizer on the retained set of axes. There is no condition on an empty star beyond the move itself. The kernel for a nonempty comparison is exactly the indicated kernel of the parent map on $E_a$. The parent acts faithfully on the disjoint union of the old parent domain and $\mathcal U_a$.

Its order bound follows from $|F_a|\le |S_a|\,|\operatorname{Out}(S_a)|$ by [sizes](5_charts.md#5_core/5_charts::lem::sizes) and [outer](../1_basics/4_classical.md#1_basics/4_classical::lem::outer). Pinning the axis and each of the decoded chart letters individually recognizes the new kernel inside the old one by [cut](6_series.md#5_core/6_series::lem::cut). The star is invariant under the new group, so the old decoders may be restricted.

For $O$ in the star the map $\theta_a$ on $(M_i)_a$ factors through its action on $O$. Indeed if $g$ in this stabilizer fixes $O$ pointwise, then $[g,L_i]$ lies in the pointwise kernel of $L_i$ there. Its projection to $S_a$ is trivial, so $\theta_a(g)$ fixes every element of $S_a$. The descended image contains the inner group supplied by $T_a$.

Let $P_O$ be the image of $(M_i)_a$ on $O$ and $N_O$ the kernel there of the descended chart map. By additivity and [monotone](#5_core/7_progress::lem::monotone),

$$
           w(N_O)\le w(P_O)-\log|S_a|
                          < w(M_i^O)-\lambda.
$$

Every new $M_i$-orbit in the star lies in such an $O$ and its group is a section of $N_O$. Thus at fixed $i$ the integer $b_i$ drops by at least one. Alternatively the first nonlow index increases or there is no such index. $\blacksquare$

---

<a id="5_core/7_progress::lem::restart"></a>`lem::restart` << [def::weight](#5_core/7_progress::def::weight)

**Lemma (One necessary restriction).**
Suppose a condition necessary for the current solution gives a coset $eE'$ in the current group $E$. If $E'<E$ and $K'=K\cap E'$ has the requisite literal recognition when applicable, the same query can be restarted in $E'$ after translating the target by $e^{-1}$. The new kernel is low or its first nonlow index is at least $i$. If the index remains $i$, then $b_i$ cannot increase. Between advances there are at most $\log(|X|!)$ such restarts on a path.

**Proof.**
A solution belongs to $eE'$ and its left translation by $e^{-1}$ satisfies the translated query. Conversely every solution there gives an actual solution on restoring $e$. The new parent is the image of $E'$ on the old parent domain. No intersection of two independently acting groups is being assumed. The new decoder requirement follows by restricting equivariance to $K'$.

Apply [monotone](#5_core/7_progress::lem::monotone) on the unchanged query and count proper subgroup drops on the faithful domain. If the coset is empty the cross fails. For full answers run the original homogeneous comparisons separately, since the stabilizer of a necessary condition alone need not be the required stabilizer. $\blacksquare$
