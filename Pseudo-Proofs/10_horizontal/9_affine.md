---
namespace: 10_horizontal/9_affine
imports:
  - ../9_flags/12_chains.md
  - ../9_flags/14_rows.md
  - ../9_flags/19_lifts.md
  - 1_obstruction.md
  - 4_ordinary.md
  - 5_germs.md
  - 8_systems.md
---

# Activation of the two kernels and the final transition

We finish the horizontal argument of [HJ](../references.md#references::ref::HJ). At a fixed first germ $\gamma$ the comparison of complexes<sup>[first_diagrams](8_systems.md#10_horizontal/8_systems::lem::first_diagrams)</sup> has the form

$$
 J_\gamma^\bullet\longrightarrow J_{\gamma,\mathrm{first}}^\bullet
    \longleftarrow (B^\circ)^\bullet\longrightarrow B^\bullet .
$$

The first map preserves cohomology. The ordinary comparison applies to the image $I^v$ of the last map on cohomology. Two intervening kernels need control. The middle arrow can lose an active entry through a larger denominator. For the last arrow a primitive of an active cocycle in the literal array may use inactive entries.

In both cases we lift the equations expressing vanishing to actual rows and auxiliary entries. Activation makes these entries available together at a higher vertex. Equivariance then gives vanishing at **every** sufficiently high incident vertex, as needed for a shift of chains. Use $n=\dim_E V$. All incidence maps refer to the same fixed inherited formulation of the stars.

---

<a id="10_horizontal/9_affine::lem::solutions"></a>`lem::solutions` << [10_horizontal/8_systems::def::literal](8_systems.md#10_horizontal/8_systems::def::literal), [10_horizontal/1_obstruction::def::active](1_obstruction.md#10_horizontal/1_obstruction::def::active), [9_flags/14_rows::def::row_condition](../9_flags/14_rows.md#9_flags/14_rows::def::row_condition)

**Lemma (Activation for local solutions).**
Work at $x=(X,A_x)$ in the anchored source of a first germ $\gamma$. Use the row condition at $X$ with parameters $a,D_0$ and at least $D_0$ exterior axes. Take a solution group consisting of fixed copies of rows in $D_X$, auxiliary values in the thin position coefficients, and output arrays supported on active positions with entries fixed by $A_x$. The output is a positionwise homomorphic image. At each position its stabilizer in $A_x$ fixes the auxiliary and output copy indices there. All constraints and maps are homogeneous, imposed at individual positions and transported by $A_x$.

Suppose each output $z$ gives a class $c_x(z)$ in a covariant system $C(x)$, additively in $z$ and independently of the auxiliary choices. Require the class to be fixed by $A_x$ and the assignment and incidences to be $A_x$-equivariant. Suppose the output class of each solution maps to zero at any upper vertex where all occupied positions of the **entire solution** are active and all its values are fixed by the new terminal. This condition includes the full rows and the auxiliary entries, even at positions with zero output. Then

$$
       C(x\le y)c_x(z)=0
       \qquad\text{whenever }\operatorname{rk}y-\operatorname{rk}x\ge g=a .
$$

Use only the range with sufficient exterior axes at those vertices.

**Proof.**
The subgroup $A_x$ covers the full scalar off $X$. Each output has fixed values on fixed positions by hypothesis. By the fixed-output assertion of [auxiliary](../9_flags/14_rows.md#9_flags/14_rows::lem::auxiliary) the output is a sum of outputs of actual solutions in which all entries and positions are simultaneously fixed by a perfect subgroup of $A_x$ off at most $a$ additional paired axes. The projection to the static part there acts on the **whole** tuple of entries at these positions, preserving the output. By part 2 of [activation](1_obstruction.md#10_horizontal/1_obstruction::lem::activation) each resulting solution becomes active and fixed at one upper vertex of gap $g$ if such a rank is in use. This includes $a=0$, when the upper vertex is $x$ itself.

For a summand with output $z_i$ write $y_i$ for that upper vertex. Its class maps to zero there. For $t\in A_x$, equivariance and fixation give

$$
    C(x\le t y_i)c_x(z_i)
        =t\, C(x\le y_i)c_x(z_i)=0 .
$$

By part 4 of [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention) this orbit comprises all upper vertices at gap $g$. For a larger gap use an intermediate decorated vertex at gap $g$ and compose. Now sum the classes. The vertices $y_i$ chosen for individual summands need not agree. $\blacksquare$

---

<a id="10_horizontal/9_affine::lem::kernels"></a>`lem::kernels` << [10_horizontal/8_systems::def::literal](8_systems.md#10_horizontal/8_systems::def::literal), [9_flags/12_chains::def::transition](../9_flags/12_chains.md#9_flags/12_chains::def::transition), [9_flags/14_rows::def::row_condition](../9_flags/14_rows.md#9_flags/14_rows::def::row_condition)

**Lemma (Two losses on the first lists).**
For a first germ $\gamma$ in its anchored source, under the row condition and required exterior room, the following kernels vanish across gap $a$ in the sense of [transition](../9_flags/12_chains.md#9_flags/12_chains::def::transition). In particular when $a=0$ both maps are injective already at each vertex.

1. In any cochain degree, the kernel of $B^\circ\to J_{\gamma,\mathrm{first}}$.
2. In any cohomology degree $v$, the kernel of $H^v(B^\circ)\to H^v(B)$.

**Proof.**

1. **The first denominator.** Fix a flag ending at the first list $T$ at $x=(X,A_x)$. Its active entries are represented by

   $$
   z\in M(x)[Z_{X,T}] .
   $$

   By [first_diagrams](8_systems.md#10_horizontal/8_systems::lem::first_diagrams), its class maps to zero exactly when there is a row $d\in D_X$ satisfying

   $$
      d_\eta=
       \begin{cases}
          z_\eta,&\eta\in Z_{X,T},\\
          0,&\eta\in Y_X(\gamma(T))\setminus Z_{X,T}.
       \end{cases}
   $$

   This keeps the equality even at inactive and nonliteral coordinates carrying $\gamma(T)$. The other coordinates of $d$ are unrestricted. These conditions are imposed at individual positions, and $A_x\le H_X$ preserves them because it fixes the first-list flags and their germs.

   The output $z$ determines an $A_x$-fixed class in $B^\circ_x(T)$. Consider a solution that has become active with fixed values at an upper vertex $y$ over $Y'$. The old $d$ still belongs to $D_{Y'}$ by zero extension. Every occupied position of $d$ carrying $\gamma$ is now active, hence literal in $J_{Y'}$ by [first_diagrams](8_systems.md#10_horizontal/8_systems::lem::first_diagrams).

   Consequently its projection to $Y_{Y'}(\gamma)$ belongs to $D'_{Y'}$. On $Z_{Y',T'}$, where $T'$ is the restricted list at the new frame, its projection equals the extended $z$. Indeed $\gamma(T')=\gamma(T)$, so an old position in this new set already carried $\gamma(T)$, and at genuinely new positions both extensions are zero.
   Thus the class is zero in $B^\circ_y(T')$. Apply [solutions](#10_horizontal/9_affine::lem::solutions) to the original active representative as output, taking zero on other flags. This proves the gap assertion flag by flag.

2. **The cohomology kernel.** Choose representatives $z_\sigma$ in the active arrays of degree $v$, where $\sigma$ runs through the first-list flags and $T_\sigma$ denotes the last list. An active class whose image is a literal coboundary admits the equations

   $$
   z_\sigma=(\delta u)_\sigma+
      \operatorname{pr}_{Z_{X,T_\sigma}} d_\sigma,\qquad
   d_\sigma\in D_X,\qquad
   d_\sigma|_{Y_X(\gamma)\setminus J_X}=0 .
   $$

   Here $u$ consists of unquotiented literal entries in degree $v-1$, or zero for $v=0$. The coboundary on arrays uses signed incidences and last projections before quotienting. Thus for $\sigma=(0=T_0<\cdots<T_v)$ and $v>0$ its entry on $\eta\in Z_{X,T_v}$ is

   $$
       (\delta u)_{\sigma,\eta}
           =\sum_{j=1}^v(-1)^j u_{\sigma\setminus T_j,\eta}.
   $$

   For the last deletion this uses $Z_{X,T_v}\subseteq Z_{X,T_{v-1}}$. All summands refer to the same original position.

   The equations follow by lifting the literal primitive and lifting each denominator element to a whole row. Conversely, every solution gives a cocycle in $B^\circ$. Its image in $B$ is a coboundary, so its differential has zero image in $B$, and $B^\circ\to B$ is termwise injective. This applies to each summand in the solution argument and makes the class assignment additive on the outputs.

   The indices of $u$ and the $d_\sigma$ are fixed by $A_x$ since they are first-list flags. Thus these equations, including the indicated zero tests, are allowed local conditions on fixed copies of rows and on auxiliary values. The output $z$ is active with entries fixed by $A_x$, so its cohomology class is fixed too.

   At a vertex where the entire solution is active and fixed, the extended $u$ is represented by active entries. The $d_\sigma$ extend by zero and their projections on the carriers of $\gamma$ are still supported in the literal set. Under this extension no new flag receives an extra term in the differential by [first_diagrams](8_systems.md#10_horizontal/8_systems::lem::first_diagrams). Indeed a new last list cannot be carried by an old literal position, and an old last list has only old predecessors.
   The equation therefore gives a coboundary in $B^\circ$ at this vertex, including zero in degree $v=0$. Apply [solutions](#10_horizontal/9_affine::lem::solutions) to conclude. $\blacksquare$

---

<a id="10_horizontal/9_affine::def::cost"></a>`def::cost` << [10_horizontal/1_obstruction::def::active](1_obstruction.md#10_horizontal/1_obstruction::def::active), [9_flags/14_rows::def::exposure](../9_flags/14_rows.md#9_flags/14_rows::def::exposure), [10_horizontal/5_germs::def::germ](5_germs.md#10_horizontal/5_germs::def::germ), [9_flags/19_lifts::def::reserve](../9_flags/19_lifts.md#9_flags/19_lifts::def::reserve)

**Definition (Parameters of one horizontal calculation).**
Let $j\ge1$ be the highest requested positive order, $R$ the entering rank and $E_*$ the previous scalar and site reserve. Use $a,D_0$ from the row condition, $m,r$ from the point bounds, and choose the larger of $D_0$ and $n_*+a+4$ for $D_0$. With an absolute constant $C_1$ sufficiently large for [both_bounds](8_systems.md#10_horizontal/8_systems::cor::both_bounds), put

$$
\begin{aligned}
 \rho&=2r+m, \qquad h=j+m,\qquad L=2+h+\rho,\\
 L_1&=2^{C_1(m+1)\log_2(2q(m+2))}(1+a+D_0),\\
 P_0&=1+L+n_*+E_*+a+D_0+L_1,\\
 \Lambda&=C L(Cq)^{C(\rho+1)} .
\end{aligned}
$$

Here $C$ is a sufficiently large absolute integer. The scalar floor $n_*$ covers the fixed-field facts on the genuine lifts.

For a working rank $w\ge r$ in the unrestricted decorated source put

$$
 N(w)=9w+3m+2+E_*+D_0+e_{h+\rho}.
$$

This is sufficient for the comparisons of [germ](5_germs.md#10_horizontal/5_germs::def::germ) through $w$, with the spare of [reserve](../9_flags/19_lifts.md#9_flags/19_lifts::def::reserve) which already includes $n_*$. The lower frame in the second estimate of [both_bounds](8_systems.md#10_horizontal/8_systems::cor::both_bounds) gets the required $L_1$ axes from the rank difference. The comparisons use auxiliary subgroups at larger frames but no rows on those frames.

---

<a id="10_horizontal/9_affine::lem::one_germ"></a>`lem::one_germ` << [def::cost](#10_horizontal/9_affine::def::cost), [10_horizontal/8_systems::def::projected](8_systems.md#10_horizontal/8_systems::def::projected), [9_flags/12_chains::def::transition](../9_flags/12_chains.md#9_flags/12_chains::def::transition)

**Lemma (One first germ).**
For an absolute integer $C_3$ put

$$
 T_*(R')=\left\lceil \Lambda^{C_3(\rho+1)}(R'+P_0)\right\rceil.
$$

Use a working rank $w\ge T_*(R')$ and ambient dimension at least $N(w)$. Every $\mathcal H_\gamma^v=H^v(J_\gamma)$ has zero transitions from $R'$ in positive degrees through $h$ at rank $T_*(R')$. The exposure and row hypotheses are required over the original frames in use, including any extra room stipulated by the inherited source.

**Proof.**

1. **A single representative.** If there are no contributing entries through the entering rank the claim is immediate. Otherwise choose a representative $H$ at a frame $C'$ of rank at most $R'$ where the germ contributes. Indeed a nonzero coefficient implies an active carrying position. Its germ interval provides a representative containing the pointing $A_x$ by [order](5_germs.md#10_horizontal/5_germs::lem::order). All nonzero chain entries thus start in the upward closed order $\mathcal D_\gamma$ of [anchor](5_germs.md#10_horizontal/5_germs::lem::anchor).

   The anchored shift of [anchor](5_germs.md#10_horizontal/5_germs::lem::anchor) moves an entering cycle, homologously in the original source, to the relative source $\mathcal Y(H,C')$ through original rank

   $$
   R'+2c+s,\qquad c=\operatorname{rk}C',\quad s=\operatorname{rk}\gamma .
   $$

   This carrier operation respects the given incidences and therefore applies to vertical cohomology. The anchored source is a suborder of the original one. Use relative entering rank $u=R'+c+s$. At the end we restore $c$ once.

2. **The two comparisons.** On this source use [first_diagrams](8_systems.md#10_horizontal/8_systems::lem::first_diagrams). The cohomology system of the first-list restriction equals $\mathcal H_\gamma^v$. Use [transport](../9_flags/19_lifts.md#9_flags/19_lifts::cor::transport) with a rank increase of $a$ from each first vertex and top rank $S(t)=t+a$. When $a=0$ use the identity.

   The surjection of cochain systems from $(B^\circ)^\bullet$ to the first-list restriction has kernel vanishing across gap $a$ by part 1 of [kernels](#10_horizontal/9_affine::lem::kernels). Part 3 of [shift_error](../9_flags/12_chains.md#9_flags/12_chains::lem::shift_error) thus gives a single shift to lift an entering cycle to $H^v(B^\circ)$, by lifting both the representatives and the witnesses for their horizontal boundary before shifting.

   The surjection from $H^v(B^\circ)$ to $I^v$ has kernel vanishing across the same gap by part 2 of [kernels](#10_horizontal/9_affine::lem::kernels). Write $T$ for a transition bound for $I^v$. Part 2 of [shift_error](../9_flags/12_chains.md#9_flags/12_chains::lem::shift_error) uses one shift after lifting the filling. In original ranks the cutoff is

   $$
              c+S\big(T(S(u))\big)=c+T(u+a)+a .
   $$

3. **The ordinary transfer.** The hypotheses on $I^v$ are exactly [both_bounds](8_systems.md#10_horizontal/8_systems::cor::both_bounds), with $d=1$, $d_1=L_1$ and $b_0=L_1$. Thus [ordinary_transfer](4_ordinary.md#10_horizontal/4_ordinary::thm::ordinary_transfer) gives

   $$
   T(v')\le
     \left[C_2(2+h+\rho)(C_2q)^{C_2(\rho+1)}\right]^{C_2(\rho+1)}
              (1+v'+b_0+1+d_1)
   $$

   at any needed relative rank $v'$. The shifts cost two additions of $a$, and the anchoring and restoration cost $O(1+R'+m)$. These and the exterior requirement $e_{h+\rho}$ are absorbed by the stated bound. The working hypothesis $n\ge N(w)$ ensures these comparisons and exterior bounds throughout, since all the working ranks are at most $T_*(R')\le w$. $\blacksquare$

---

<a id="10_horizontal/9_affine::thm::positive_transfer"></a>`thm::positive_transfer` << [def::cost](#10_horizontal/9_affine::def::cost), [10_horizontal/1_obstruction::def::active](1_obstruction.md#10_horizontal/1_obstruction::def::active), [9_flags/12_chains::def::transition](../9_flags/12_chains.md#9_flags/12_chains::def::transition)

**Theorem (Positive transitions for active rows).**
Under the active row and point hypotheses, the system $F=M/D$ has zero transitions from rank $R$ in positive degrees through $j$ at a cutoff $w$. The cutoff and a sufficient ambient floor, including all exterior requirements, are bounded by

$$
 \Lambda^{C(m+1)(\rho+1)}(R+P_0).
$$

The hypotheses are needed only on the ranks used, with the required ambient spare. This theorem asserts a large-ambient implication.

**Proof.**
Choose in advance the integers

$$
 W_0=R,\qquad W_{i+1}=T_*(W_i)\quad(0\le i\le 2m),\qquad
 w=W_{2m+1}.
$$

Assume ambient dimension at least $N(w)$. This fixes a **single** order of germs, with all occurrences through rank $w$. By [initial](8_systems.md#10_horizontal/8_systems::lem::initial) the augmented vertical system at germs recovers $F$ as its initial coefficient. Apply [sweep](../9_flags/12_chains.md#9_flags/12_chains::lem::sweep) at size bound $m$. Its horizontal orders are at most $j+m=h$. At rank $W_i$ every first label and cohomology degree uses the common cutoff $W_{i+1}$ by [one_germ](#10_horizontal/9_affine::lem::one_germ).

In particular the working order and its incidence maps are fixed even for a first label seen only after a previous filling. There are at most $2m+1$ updates, one per weight. They satisfy

$$
 W_{i+1}+P_0\le 3\Lambda^{C_3(\rho+1)}(W_i+P_0).
$$

The maximum ambient requirement is $N(w)=O(w+P_0)$. This proves the estimate after increasing the absolute constant. No cost is summed over individual germs or positions. $\blacksquare$
