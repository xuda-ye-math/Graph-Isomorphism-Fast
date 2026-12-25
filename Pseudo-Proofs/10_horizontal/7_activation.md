---
namespace: 10_horizontal/7_activation
imports:
  - ../9_flags/10_type.md
  - ../9_flags/11_promotion.md
  - ../9_flags/12_chains.md
  - ../9_flags/14_rows.md
  - ../9_flags/17_private.md
  - ../9_flags/5_cycles.md
  - 5_germs.md
  - 6_zero.md
---

# Width of cohomology on literal first lists

We prove the literal coefficient bound in [HJ](../references.md#references::ref::HJ). The coefficient at one flag is a quotient of an array of values at positions. Taking cohomology couples arrays on different flags. We need a bound that is uniform in the number of flags, so we will group all the equations at a given position and keep the positions as the support of the calculation.

The estimate [private_width](../9_flags/17_private.md#9_flags/17_private::thm::private_width) controls coinvariants. To use it for an actual cohomology group we exploit an additional property. In an auxiliary complex of rows, any cocycle supported where one nonzero name vanishes is a coboundary. We first study quotients with this vanishing property. It lets us reduce the moving count while keeping the same property at each smaller count.

---

<a id="10_horizontal/7_activation::def::line"></a>`def::line` << [10_horizontal/6_zero::def::joint](6_zero.md#10_horizontal/6_zero::def::joint), [9_flags/17_private::def::heredity](../9_flags/17_private.md#9_flags/17_private::def::heredity), [9_flags/5_cycles::def::width](../9_flags/5_cycles.md#9_flags/5_cycles::def::width)

**Definition (Killing a line of names).**
Use the stationary system $I$ of [joint](6_zero.md#10_horizontal/6_zero::def::joint) with the perfect group $F$ over $S$, kernel $P$, count bound $j$, and $n=\dim_E V$. Suppose $D\le\bigoplus_{y\in I}R_y$ is an invariant row group with the hereditary support bound of **signed size** $a\ge1$ and relative floor $D_0\ge n_*$.
Recall that $A_y=\ker(N(F)\to N(L_y))$ is the first list of $y$. For a signed line $\ell$ in $N(F)$, meaning a one-dimensional $E$-subspace in just one sign, put

$$
 Z_\ell=\{y\in I:\ell\le A_y\}.
$$

A quotient $M$ of $D$ used here is $F$-equivariant and sends every $D[Z_\ell]$ to zero. In particular a row with nonzero image in $M$ has zero intersection of the first lists of its occupied positions.

Use $d_j,N_j$ from [private_width](../9_flags/17_private.md#9_flags/17_private::thm::private_width) at the same $q,a,D_0$. Write $c_p$ for the cycle length. At each count $j\ge1$ define

$$
 \begin{aligned}
 b_{j,0}&=b_{j,1}=d_j,\qquad
 b_{j,l+1}=b_{j,l}+a+d_{j-l}\quad(1\le l\le j),\\
 b_j&=b_{j,j+1}=ja+\sum_{s=0}^j d_s,\\
 c'_j&=a+b_j,\qquad
 \omega_0=1,\qquad \theta_0=D_0+2,\\
 \omega_j&=\omega_{j-1}+c'_j,\\
 \theta_j&=\max\{c'_j+\theta_{j-1},\, c'_j+N_j,\,a+c_p(b_j+1)\} .
 \end{aligned}
$$

The scalar room for the induction at count $j$ will be $n\ge\theta_j$. The index $l$ bounds the number of imposed names, truncated at $j+1$. The outer index $j$ controls the width $\omega_j$ before taking coinvariants.

---

<a id="10_horizontal/7_activation::lem::partial"></a>`lem::partial` << [def::line](#10_horizontal/7_activation::def::line), [10_horizontal/6_zero::def::joint](6_zero.md#10_horizontal/6_zero::def::joint)

**Lemma (Coinvariants at partial zero conditions).**
Assume $j\ge1$ and $n\ge\theta_j$. Suppose $I$ consists of a nonempty collection of $F$-orbits $I_i$, called the old orbits, with constant first lists $A_i$ on them and $\bigcap_i A_i=0$. Let $Q$ be an equivariant quotient of $D$ killing every row missing any one of the $I_i$. Put $R=\sum_i A_i$. For every signed $T\le R$ one has

$$
 \operatorname{width}\big(Q_{P_T}\ \text{for the scalar of }G_T\big)
       \le b_{j,\min\{\dim T,j+1\}} .
$$

**Proof.**

Recall the actual zero stabilizers $G_T$ and their kernels $P_T$ from [joint](6_zero.md#10_horizontal/6_zero::def::joint). A larger list may leave a smaller kernel, hence larger coinvariants. At $T=0$ the group is $F$ and the assertion follows from [private_width](../9_flags/17_private.md#9_flags/17_private::thm::private_width), since $Q_P$ is an image of $D_P$. Use induction on $\dim T$. For nonzero $T$ choose $i$ with

$$
 J=T\cap A_i<T.
$$

It exists by the zero intersection. By [readings](6_zero.md#10_horizontal/6_zero::lem::readings) one has $\dim J\le j$, even when $\dim T$ is much larger. Put $l=\dim J$. Write $b=b_{j,l}$ for the bound already proved for $Q_{P_J}$. We will use it for generation of $Q$ and then test the larger quotient $Q_{P_T}$.

**One old orbit.** In $G_J$ all readings $w_y|_J$ for $y\in I_i$ transform by the scalar alone. For each mark $U$ of signed size at most $a$ allow the positions in $I_i$ whose indicated readings lie in $U$ in their respective signs.
Leave every other old orbit unrestricted. Write $D_U$ for the rows supported in the resulting set and $Q_U$ for their image in $Q$. This assignment is equivariant under $G_J$.
The groups $Q_U$ sum to $Q$ by the hereditary bound for this very $G_J$, since each term has a common subgroup fixing the occupied positions and therefore these readings, on a complement losing at most $a/2$ paired axes.

Fix a basis of the scalar for a cycle test on $Q_{P_T}$. If $l=0$, take only $U=C=0$. There is no restriction and $Q_U=Q$. If $l>0$, apply [alignment](../9_flags/17_private.md#9_flags/17_private::lem::alignment) with the group $G_J$ and module $Q$. In this case its hypothesis holds on $Q_{P_J}$ and $n\ge a+c_p(b+1)$.
We obtain generation of $Q$ itself by the $Q_U$ with $U$ contained in a coordinate frame $C$ of rank at most $a+b$. This step uses coinvariants for $P_J$ and then lifts generation in $Q$.
Thus the images of the resulting groups generate the quotient by $P_T$ as well.

**The scalar off the chosen axes.** For one $U$ take

$$
 B=G_T\cap\pi^{-1}S_C .
$$

Its kernel is $P_T$. It preserves $D_U$ and its projection to the allowed positions of $I_i$, since $J\le T$ and $S_C$ fixes $U$. Projection maps onto that projected group, and the kernel of projection maps to zero in $Q$ since it misses $I_i$.
Writing $I_i(U)$ for these allowed positions in $I_i$, we obtain a surjection of modules for the scalar off $C$,

$$
 \big(\operatorname{pr}_{I_i(U)}D_U\big)_{P_T}
    \longrightarrow \operatorname{im}(Q_U\to Q_{P_T}).
$$

Indeed one lifts the projection to $D_U$, maps the lift to $Q$, and passes to coinvariants. The kernel condition makes this independent of the lift.

Every retained position on this projection is stationary for $B$ with count at most $j-l$, by part 3 of [readings](6_zero.md#10_horizontal/6_zero::lem::readings) since $w_y|_{T\cap A_i}$ lies on $C$.
Heredity on the projection passes by [projection](../9_flags/17_private.md#9_flags/17_private::lem::projection), retaining all original operands outside orbit $i$ in the lifts.
The remaining scalar rank is at least $N_j\ge N_{j-l}$. Thus [private_width](../9_flags/17_private.md#9_flags/17_private::thm::private_width) bounds the width of this image on that complementary scalar by $d_{j-l}$.

Among disjoint coordinate cycles at most $\dim C$ meet $C$. On the image of $Q_U$ apply the differences of untouched cycles first. They act through the supported scalar just tested and preserve this image.
The remaining cycle differences commute with them on $Q_{P_T}$. For $l=0$ we get width at most $d_j$ on the whole scalar. For $l>0$ the bound is $a+b+d_{j-l}=b_{j,l+1}$. This proves the recurrence step, since

$$
 \dim J+1\le \min\{\dim T,j+1\}.
$$

At most one alignment and one private invocation are needed on the current scalar at each induction step, and the previous bound on $Q_{P_J}$ was on this same full scalar. $\blacksquare$

---

<a id="10_horizontal/7_activation::thm::support"></a>`thm::support` << [def::line](#10_horizontal/7_activation::def::line), [9_flags/5_cycles::def::width](../9_flags/5_cycles.md#9_flags/5_cycles::def::width)

**Theorem (Width after killing all common lines).**
For $n\ge\theta_j$, every quotient $M$ of [line](#10_horizontal/7_activation::def::line) has width at most $\omega_j$ for $F$. For one absolute constant $c$,

$$
 \omega_j\le(2q(j+2))^{c(j+1)}(1+a),\qquad
 \theta_j\le(2q(j+2))^{c(j+1)}(1+a+D_0).
$$

**Proof.**

Induct on $j$. At count zero all positions are fixed by $F$ by [stationary_restriction](../9_flags/17_private.md#9_flags/17_private::lem::stationary_restriction). Their coefficients are thin through the scalar and have width at most one, since two disjoint differences have zero product on the natural and dual spaces and single differences vanish on fixed groups.
The assertion passes to subquotients by [exact](../9_flags/5_cycles.md#9_flags/5_cycles::lem::exact). Now let $j\ge1$.

1. **A set of old orbits.** Each $P$-orbit is $F$-invariant by stationarity. Filter $M$ by sums of the images of groups of rows supported on unions of at most $v$ such orbits.
   A filtration increment is a sum of images $Q$ of the groups supported on particular choices of $v$ orbits. Each $Q$ is a quotient killing rows missing one of the chosen orbits.
   All the groups in this comparison are invariant. It suffices to prove the uniform width bound on these $Q$ by [exact](../9_flags/5_cycles.md#9_flags/5_cycles::lem::exact).

   Rename the union of chosen orbits $I$, its row subgroup $D$, and its first lists $A_i$. Heredity passes by [projection](../9_flags/17_private.md#9_flags/17_private::lem::projection).
   If $\bigcap_i A_i$ contains a line, the entire supported group dies in $M$. We may assume a nonempty collection with zero intersection. For $R=\sum_i A_i$, [partial](#10_horizontal/7_activation::lem::partial) gives width at most $b_j$ on $Q_{P_R}$ for $G_R$.

2. **Alignment across all orbits.** In $G_R$ every one of the readings $w_y$ transforms linearly by the scalar. For a signed mark of size at most $a$ impose containment of these readings on **all** occupied positions, across all orbits, using the same mark. This time we have the coinvariant bound on $Q_{P_R}$ for the subgroup $G_R$ that makes all the readings linear.
   The images of the corresponding supported row groups generate $Q$ by heredity for $G_R$. By [alignment](../9_flags/17_private.md#9_flags/17_private::lem::alignment) and $n\ge a+c_p(b_j+1)$, for any chosen basis we obtain generation of $Q$ by

   $$
    Q_C=\operatorname{im}(D[I_C]\to Q)
   $$

   with coordinate frames $C$ of rank at most $c'_j$. Here $I_C$ is precisely the position set of [activation](6_zero.md#10_horizontal/6_zero::lem::activation). Replacing the smaller mark by its entire containing coordinate frame only enlarges the available groups.

3. **Strict count reduction.** Fix one such $C$. The group $B=G_R\cap\pi^{-1}S_C$ preserves $D[I_C]$ and $Q_C$. In its perfect terminal $F_*$ every retained position is stationary with count at most $j-1$ by [activation](6_zero.md#10_horizontal/6_zero::lem::activation).
   Indeed each positive old count loses at least one by [readings](6_zero.md#10_horizontal/6_zero::lem::readings), and zero counts stay zero. The remaining dimension is at least $\theta_{j-1}\ge D_0+2\ge n_*+2$, as needed for activation.

   The quotient $D[I_C]\to Q_C$ kills the row group on each line of the **new** names. Indeed, suppose a row $z$ here has nonzero image. It must meet every old orbit, since $Q_C\le Q$ and a row missing an old orbit maps to zero in $Q$. Choose one occupied $y_i$ in each.
   Their old lists still have zero intersection, so [activation](6_zero.md#10_horizontal/6_zero::lem::activation) gives

   $$
      \bigcap_{y\in\operatorname{supp} z} A_{*,y}
       \ \le\ \bigcap_i A_{*,y_i}=0.
   $$

   Thus the row is supported on no set $Z_\ell$ for a new line $\ell$. Heredity for all further subgroups of $F_*$ follows with unchanged $a,D_0$ from the original zero constraints.
   We may apply induction to obtain width at most $\omega_{j-1}$ for $Q_C$ over $F_*$. By [exact](../9_flags/5_cycles.md#9_flags/5_cycles::lem::exact) the bound holds for $B$, testing on its subgroup $F_*$ over the same scalar.

4. **Returning to the original cover.** Take $\omega_j+1$ disjoint cycles in the chosen basis. Test them with simultaneous lifts in $G_R$, sufficient by [exact](../9_flags/5_cycles.md#9_flags/5_cycles::lem::exact).
   The basis was arbitrary. For each $C$ as above, at most $c'_j$ cycles meet $C$. The chosen lifts of all remaining cycles already lie in $B=G_R\cap\pi^{-1}S_C$, and at least $\omega_{j-1}+1$ such cycles remain. Their product of differences kills $Q_C$. Since the chosen lifts commute, the full product kills each generating $Q_C$ and thus $Q$.
   This uses the conjugacy of coprime lifts in actual preimages, without any need to split the entire cover.

5. **Size.** The recurrence for $b_{j,l}$ gives $b_j=ja+\sum_{s=0}^j d_s$. By [private_width](../9_flags/17_private.md#9_flags/17_private::thm::private_width) the private bounds $d_j,N_j$ already have the displayed form, with $D_0$ needed only in the second.
   Summing the increments of $\omega_j,\theta_j$ through $j$ adds at most a factor $j+1$ times the largest upper bound. The factors $j+2$ and $j+1$ are absorbed by increasing the absolute $c$.
   The dimension charges from successive strict count reductions are additive. $\blacksquare$

---

<a id="10_horizontal/7_activation::def::diagram"></a>`def::diagram` << [10_horizontal/6_zero::def::joint](6_zero.md#10_horizontal/6_zero::def::joint), [9_flags/12_chains::def::vertical](../9_flags/12_chains.md#9_flags/12_chains::def::vertical), [9_flags/14_rows::def::row_condition](../9_flags/14_rows.md#9_flags/14_rows::def::row_condition), [10_horizontal/5_germs::def::literal](5_germs.md#10_horizontal/5_germs::def::literal)

**Definition (The literal diagram at one frame).**
Write $I$ for a stationary family at a fixed $F$ as in [joint](6_zero.md#10_horizontal/6_zero::def::joint), using count bound $m$, and $D'\le\bigoplus_{y\in I}R_y$ for an invariant subgroup satisfying the row condition with **paired rank** $a$ and relative floor $D_0\ge n_*$. Put $R=\sum_{y\in I}A_y$. For any signed sublist $T\le R$ set

$$
 \begin{aligned}
 Z_T&=\{y\in I:T\le A_y\},\\
 \mathcal R(T)&=\bigoplus_{y\in Z_T}R_y,\qquad
 \mathcal C(T)=\operatorname{pr}_{Z_T}D',\\
 B(T)&=\mathcal R(T)/\mathcal C(T),\qquad
 \mathcal K(T)=D'[I\setminus Z_T].
 \end{aligned}
$$

Use the fixed-first cochains beginning at $0$ on this list order, with the entry at the last list. At a flag $0=T_0<\cdots<T_v=T$, $\mathcal C(T)$ records what a row can read on the carriers of $T$ and $\mathcal K(T)$ records the rows reading zero there. Passing to a larger list shrinks the carrying set. Thus the maps are projections for $\mathcal R,\mathcal C,B$ and inclusions for $\mathcal K$. Write $H^v(B)$ and similarly for their cohomologies. Inner transport by $F$ fixes the indices of all these lists. Indeed on a cocycle $\lambda$ it gives

$$
 \pi(g)\lambda(g^{-1}hg)=\lambda(h)+(\pi(h)-1)\lambda(g),
$$

so it fixes its class.

This includes the literal diagram of [literal](5_germs.md#10_horizontal/5_germs::def::literal) in the anchored source, taking $F=H_X$ and $I=J_X$. In that application $D'$ is the prescribed support restriction **after** projection.
Using all $T\le R$ here adds no nonzero $B$ entries to that diagram, since a flag with nonzero last coefficient already lies below some $A_y$. This extension of the list order is used only at the single frame.

---

<a id="10_horizontal/7_activation::lem::cocycle"></a>`lem::cocycle` << [def::diagram](#10_horizontal/7_activation::def::diagram), [def::line](#10_horizontal/7_activation::def::line)

**Lemma (A row group of actual cocycles).**
At each $v\ge0$ the cocycles of $\mathcal K$ are an invariant row group on the same positions with fixed copies of their thin coefficients. They have hereditary support bound of signed size $\max(1,2a)$ and floor $D_0$.
Their quotient $H^v(\mathcal K)$ kills every subgroup of these rows supported on $Z_\ell$ for a signed line $\ell$ in $N(F)$.

**Proof.**

Use a fixed copy of $D'$ for each degree-$v$ flag $\sigma$ and require zero on $Z_{T_\sigma}$ for its last list $T_\sigma$. These copies now describe precisely the degree-$v$ cochains of $\mathcal K$.
To impose the cocycle condition, for each flag $\tau=(0=T_0<\cdots<T_{v+1})$ and each position $y$ require

$$
 \sum_{i=1}^{v+1} (-1)^i d_{\tau\setminus T_i}(y)=0,
$$

where $d_\sigma$ is the row in the copy indexed by $\sigma$. There is no term deleting $T_0$ and no extra projection on the last deletion. All incidences here are inclusions of subgroups of $D'$. These equations thus constrain only entries at the same position.
The flag indices are fixed by $F$ and each supporting set is invariant. By [derived](../9_flags/14_rows.md#9_flags/14_rows::lem::derived), arbitrary further invariant support restrictions on the output give the hereditary support assertion. The omitted full frame costs paired rank at most $a$.
We use $\max(1,2a)$ uniformly. Thinness of the coefficient copies follows by direct sum.

When $D'$ was obtained from the anchored source, the same description is available on the unprojected rows. In the copy ending at $T$ require zero on

$$
 (Y_X(\gamma)\setminus J_X)\ \cup\ Z_T
$$

and impose the cocycle equations only at positions of $J_X$. Entries outside $Y_X(\gamma)$ are free in the lifts. Thus these constraints give the entire group of projected cocycles, keeping all hidden entries needed for lifting.

If a cocycle is supported on $Z_\ell$, it belongs to the coefficient subcomplex with groups

$$
 \mathcal K^\ell(T)=D'[Z_\ell\setminus Z_T].
$$

If $\ell$ is not contained in $R$ this is zero. Otherwise for the map $T\mapsto T+\ell$ one has $Z_{T+\ell}=Z_T\cap Z_\ell$, so $\mathcal K^\ell(T)=\mathcal K^\ell(T+\ell)$ with identity comparison.
By [join_contraction](../9_flags/12_chains.md#9_flags/12_chains::lem::join_contraction) at $0$ and $\ell$ this whole fixed-first cochain complex is exact. Equivalently it retracts to the strict upper labels containing $\ell$, where $\ell$ is initial and the augmentation and initial value are both zero.
Hence the supported cocycle dies in cohomology. $\blacksquare$

---

<a id="10_horizontal/7_activation::thm::cohomology"></a>`thm::cohomology` << [def::diagram](#10_horizontal/7_activation::def::diagram), [9_flags/10_type::def::field_type](../9_flags/10_type.md#9_flags/10_type::def::field_type), [9_flags/5_cycles::def::width](../9_flags/5_cycles.md#9_flags/5_cycles::def::width)

**Theorem (Literal cohomology has bounded pure degree).**
There is an absolute $C$ such that with

$$
 L_1=2^{C(m+1)\log_2(2q(m+2))}(1+a+D_0)
$$

and $n\ge L_1$, the entire $H^v(B)$ has pure degree at most $L_1$ for $F$ on the supported scalar, for every $v$. No pair-stabilizer property is required.

**Proof.**

Use the width bound $\omega_m$ and dimension $\theta_m$ of [support](#10_horizontal/7_activation::thm::support) at signed allowance $\max(1,2a)$. By [cocycle](#10_horizontal/7_activation::lem::cocycle) the width holds for every $H^v(\mathcal K)$ when $n\ge\theta_m$.
The positions counted here are the actual output positions of these cocycles. Their support preimages in the original rows retain all original constraints, as recorded in that lemma.

For $\mathcal R$ split the cochains by position. The component at $y$ is constant in value $R_y$ on the flags ending below or at $A_y$ and zero elsewhere, with projections out of the interval equal to zero.
For $A_y\ne0$ its augmented complex on the strict upper order through $A_y$ contracts by the terminal list $A_y$, using the constant coefficient there. This is the cochain version of coning at the last vertex.
For $A_y=0$ its only term is in degree zero. Such a position has count zero and is fixed by $F$ by [readings](6_zero.md#10_horizontal/6_zero::lem::readings) and [stationary_restriction](../9_flags/17_private.md#9_flags/17_private::lem::stationary_restriction).
Thus every $H^v(\mathcal R)$ has width at most one.

If $R=0$, the same fixed-position argument applies to $B(0)$ as a quotient, and there are no positive terms. Otherwise the constant system with value $D'$ has exact fixed-first cochains by coning at the terminal list $R$ of the strict upper order. Use the termwise exact sequences

$$
 0\longrightarrow\mathcal K\longrightarrow D'
      \longrightarrow\mathcal C\longrightarrow0,\qquad
 0\longrightarrow\mathcal C\longrightarrow\mathcal R
      \longrightarrow B\longrightarrow0 .
$$

In the first, every $H^v(\mathcal C)$ is isomorphic to $H^{v+1}(\mathcal K)$. Using this identification at $v+1$, the second gives an exact segment

$$
 H^v(\mathcal R)\longrightarrow H^v(B)
   \longrightarrow H^{v+2}(\mathcal K).
$$

All maps respect $F$. Thus $H^v(B)$ has width at most $\max(1,\omega_m)=\omega_m$ by [exact](../9_flags/5_cycles.md#9_flags/5_cycles::lem::exact).

Take $n\ge c_p(\omega_m+1)$. By [width_degree](../9_flags/11_promotion.md#9_flags/11_promotion::cor::width_degree) the whole cohomology has pure degree at most $\omega_m$. Both $\theta_m$ and $c_p(\omega_m+1)$ fit in $L_1$ after increasing the absolute $C$. $\blacksquare$
