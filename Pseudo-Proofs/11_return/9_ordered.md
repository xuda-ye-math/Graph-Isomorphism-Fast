---
namespace: 11_return/9_ordered
imports:
  - ../3_interfaces/1_model.md
  - ../3_interfaces/4_products.md
  - ../3_interfaces/6_contracts.md
  - ../6_literal/2_affine.md
  - ../6_literal/3_packets.md
  - ../6_literal/7_state.md
  - ../6_literal/8_field.md
  - 1_sizes.md
  - 3_lift.md
  - 4_system.md
  - 6_marked.md
  - 8_stars.md
---

# Earlier affine equations on their own references

The envelope can permit more corrections than the true group. In the field argument of [HJ](../references.md#references::ref::HJ) the difference comes from earlier affine equations. We want to bound its cycle support without paying for the number of those equations.

There are two choices of group to keep apart. A Sylow normalizer at the earlier comparison gives a useful filtration. The **actual** later prime lift need not preserve that filtration. We will move the width bound from the actual lift to a lift in the normalizer on the earlier directions, take the maximum there and move back on the whole quotient. Both changes take place inside one earlier true group.

---

<a id="11_return/9_ordered::def::reference"></a>`def::reference` << [11_return/4_system::def::side](4_system.md#11_return/4_system::def::side), [3_interfaces/1_model::def::system](../3_interfaces/1_model.md#3_interfaces/1_model::def::system), [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint), [6_literal/2_affine::def::return](../6_literal/2_affine.md#6_literal/2_affine::def::return), [6_literal/3_packets::def::packet](../6_literal/3_packets.md#6_literal/3_packets::def::packet)

**Definition (Original data for an ordered return).**
At a translation comparison over $\mathbb F_p$ keep the original envelope $\Gamma^\circ$, its true subgroup $\Gamma$ and the maps $\nu,\sigma,m,d$. Write $T,V$ for the kernels of the top $\nu$ in $\Gamma^\circ,\Gamma$, respectively. Similarly $B,A_0$ are the kernels of the shared motion $\sigma$. Include also the packet entrance of [coprime](../6_literal/3_packets.md#6_literal/3_packets::prop::coprime), before the new packet tests. In both cases $m(A_0)=1$ and $m(B)$ has order prime to $p$. Define

$$
    P_B=d(B\cap\ker m),\qquad
    D=d(A_0)^\perp,\qquad D'=P_B^\perp .
$$

The affine law gives $d(gbg^{-1})=m(g)d(b)$ for $g\in\Gamma^\circ$ and $b\in B\cap\ker m$. Thus $d(A_0)\le P_B$, with $P_B$ invariant under the envelope and $d(A_0)$ under $\Gamma$. In a translation comparison $P_B=d(B)$.

The **ordered clauses** are the earlier affine point conditions retained on the one designated reference, in their original order. The $j$-th has an affine space of direction $W_j$ over $\mathbb F_{\ell_j}$ and a designated point $u_j$. Its action is defined on the subgroup satisfying the preceding clauses. Imposing the clause means fixing $u_j$.

Every element of the true homogeneous group satisfies every clause. The envelope omits only the ordered clauses on this reference. Other completed copies retain their original predicates. Keep the readings determining the earlier shared actions, their raw slots, their linear transports and their displacements on this same reference.

Let $\theta$ denote the simultaneous action on the following original observations.

* Include the current shared movement and the observations determining the current slot action and displacements. Record the shared movement by the family of individual decorated paths through its height and by its top. Include these paths even where no current coefficient is supported.
* For each ordered clause include its earlier designated shared observations, the decorated raw slots with their indicated coefficient readings and the used prefixes and qualifiers. Include required pairs as joint observations with their aligned higher coordinates.

Use each path with its genuine occupied parents and indicated endpoint maps, including a whole map when used to determine a coefficient. Include its permitted transported copies, with maps at the destination read by left composition. Derived readings already determined by these data require no extra coordinates.

Let $\Omega$ be the disjoint union of these families of observations. Thus $\theta(T)$ acts faithfully on $\Omega$. One point of $\Omega$ can be a decorated slot or a required pair. It need not prescribe the simultaneous movement at any other slots. A vector in an old affine direction is never a new atom. This use of $\theta$ in the proof requires no enumeration of $\Omega$.

---

<a id="11_return/9_ordered::lem::observations"></a>`lem::observations` << [def::reference](#11_return/9_ordered::def::reference), [3_interfaces/1_model::def::reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading), [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint)

**Lemma (The Sylow image on the original observations).**
Choose $\Pi\in\operatorname{Syl}_p(V)$ inside $\Pi^\circ\in\operatorname{Syl}_p(T)$. Use subscripts $t,e$ for true and envelope, respectively. Set

$$
      Q_e=\theta(\Pi^\circ),\qquad Q_t=\theta(\Pi),\qquad
      \mathcal N=N_\Gamma(\Pi).
$$

1. On each indicated decorated reading, including the required joint readings and their prefixes, the $\Pi$-orbit equals the $\Pi^\circ$-orbit.
2. Inside $\theta(T)$ the subgroup preserving each of these $Q_t$-orbits setwise is precisely $Q_e$. In particular $\theta(\mathcal N)$ normalizes $Q_e$.
3. The action of clause $j$ is defined on the part $Q^{(j-1)}$ of $Q_e$ that has passed its predecessors. Its direction $W_j$ is a module for this part and for $\mathcal N$. With $d_{\rm ord}$ clauses, their successive point stabilizers give a chain

   $$
      Q_e=Q^{(0)}\ge Q^{(1)}\ge\cdots\ge Q^{(d_{\rm ord})}=Q_t
   $$

   normalized by $\theta(\mathcal N)$.

**Proof.**

1. **Use the actual narrowings.**
   By part 2 of [boundary](../6_literal/7_state.md#6_literal/7_state::prop::boundary) the joint image keeps the single and paired narrowings, with their actual higher movement and the prescribed reference. At top identity the $T$- and $V$-orbits on each such decorated observation therefore coincide. In detail, use the true lift of the whole indicated reading with the same top.
   It has top identity. Its local maps give the same transport at every indicated operand of this observation, also when composed on the left at an already transported occurrence. Prefix readings follow by projection. The coefficient transports are determined by the included stationary maps or the indicated affine data by [coefficients](../6_literal/7_state.md#6_literal/7_state::lem::coefficients).

   The stabilizer of a decorated reading at top identity is subnormal in $T$ by part 3 of [coefficients](../6_literal/7_state.md#6_literal/7_state::lem::coefficients) and [kernel_order](../3_interfaces/1_model.md#3_interfaces/1_model::lem::kernel_order), including on a prescribed pair. To see why the order matters, at a stationary role fix the whole map at the fixed parent. For an affine role take the prescribed linear part first if required, and then the child displacement, a homomorphism when the linear part is identity.
   The higher coordinates of a designated earlier reference use their own indicated predecessors. A transport of the address or its label determined by these maps adds no further condition. Each designated additional map uses its own kernel in this order. Intersecting the chain with $V$ gives the same subnormality there.

   For a subnormal point stabilizer, a Sylow $p$-orbit has size the $p$-part of the full orbit. Indeed the Sylow group intersects that stabilizer in a Sylow subgroup by induction along its chain. Thus the two Sylow orbits are nested with equal size. This argument is on each actual observation, and makes no assertion about a new joint realization on their entire union.
2. **Orbit preserver.**
   Let $J$ be the subgroup of all elements of $\theta(T)$ preserving each $Q_t$-orbit setwise. Part 1 gives $Q_e\le J$. For each $\omega\in\Omega$,

   $$
       [J:J_\omega]=|J\omega|=|Q_t\omega|
   $$

   is a power of $p$. Moreover $J_\omega$ is subnormal in $J$. Take the image of the chain for $T_\omega$ from part 1 and intersect it with $J$.

   Any element of $J$ of order prime to $p$ lies in $J_\omega$. Indeed in a chain from $J_\omega$ up to $J$ with each group normal in the next, every successive index is a power of $p$. Descending from $J$, the element has trivial image in each successive quotient and thus belongs to the next smaller group.

   This holds for every $\omega$, so the element acts trivially on $\Omega$ and is the identity. By Cauchy's theorem $J$ is a $p$-group. Since $Q_e$ is Sylow in $\theta(T)$ it equals $J$.

   Finally $\mathcal N$ normalizes $T$ and $\Pi$, and transports the system of observations. It therefore permutes the $Q_t$-orbits and normalizes their setwise preserver. This proves the required normalization downstairs even though the choice of $\Pi^\circ$ upstairs was arbitrary subject to containment.
3. **Operate in order.**
   By [order](../6_literal/2_affine.md#6_literal/2_affine::rem::order) the old affine action on its predecessor group is read from its original shared movement and raw linear and affine maps. Beginning with the first clause, the kernel of $\theta$ in $T$ acts trivially on the grade and hence passes the condition. Induct to obtain an action through $\theta$ at each step and set

   $$
       Q^{(j)}=\{g\in Q^{(j-1)}:g u_j=u_j\}.
   $$

   Since $\mathcal N\le\Gamma$ fixes every $u_j$, conjugation preserves these stabilizers, with its action on each direction given by the linear part.

   The final subgroup contains $Q_t$. It lies in $\theta(V)$ by part 2 of [boundary](../6_literal/7_state.md#6_literal/7_state::prop::boundary). It is a $p$-group containing a Sylow $p$-subgroup of $\theta(V)$, so it equals $Q_t$. $\blacksquare$

---

<a id="11_return/9_ordered::lem::filtration"></a>`lem::filtration` << [def::reference](#11_return/9_ordered::def::reference)

**Lemma (A flag from only the old clauses in the same characteristic).**
With $\mathcal N=N_\Gamma(\Pi)$ as in [observations](#11_return/9_ordered::lem::observations), the ordered contribution

$$
             D/D'\ \cong\ (P_B/d(A_0))^*
$$

has a finite $\mathcal N$-invariant filtration. Its nonzero layers are subquotients of $W_j^*$ for the older clauses with $\ell_j=p$, on their genuine predecessor domains restricted to $\mathcal N$. Moreover

$$
     \dim_{\mathbb F_p}(D/D')\le\sum_{j:\,\ell_j=p}\dim_{\mathbb F_p}W_j .
$$

In particular $D/D'=0$ if there are no such clauses.

**Proof.**

Use the chain of [observations](#11_return/9_ordered::lem::observations). For the clause at step $j$ abbreviate $Q'=Q^{(j-1)}$, $W=W_j$ and $u=u_j$. We first refine each step so its drops can be read on linear spaces. Then we take the current displacement image.

1. **A different prime makes no drop.**
   Suppose $\ell_j\ne p$. The $p$-group $Q'$ has an affine fixed point $v$, the average of the translates of any point over $Q'$. Since $Q_t$ fixes the tested point $u$, it fixes $w=u-v\in W$.

   By [order](../6_literal/2_affine.md#6_literal/2_affine::rem::order), $W$ is a subquotient of the earlier raw slot module or its dual on this very predecessor group. Write $W=L/L'$ in that presentation. Lift $w$ to $w_0\in L$ and take

   $$
         \widetilde w=\frac{1}{|Q_t|}\sum_{g\in Q_t}g w_0 .
   $$

   This is a $Q_t$-fixed representative of $w$.

   Let $g\in Q'$ and let $i$ be a raw slot. Part 1 of [observations](#11_return/9_ordered::lem::observations) gives $g_i\in Q_t$ with the same destination $g i$ and the same coefficient transport there, also on duals by inverse transpose. Hence

   $$
      (g\widetilde w)_{g i}=(g_i\widetilde w)_{g i}=\widetilde w_{g i}.
   $$

   As $i$ ranges over the slots all destinations are covered. Thus $Q'$ fixes $\widetilde w$, hence $w$ and $u$. We have $Q^{(j)}=Q'$. The witnesses $g_i$ can differ from one slot to the next.

2. **The same prime gives elementary drops.**
   Suppose $\ell_j=p$. Starting with $W_0'=W$ put

   $$
       W_{i+1}'=\operatorname{span}_{\mathbb F_p}
         \{g w-w:g\in Q',\ w\in W_i'\},
   $$

   using the linear parts. Each space is $Q'$-invariant and $\mathcal N$-invariant since $\theta(\mathcal N)$ normalizes $Q'$. Whenever $W_i'\ne0$, the number of fixed points of $Q'$ on $(W_i')^*$ is divisible by $p$, since every nonsingleton orbit has size divisible by $p$. Zero is fixed, so some nonzero invariant functional annihilates $W_{i+1}'$. Thus the series decreases strictly down to zero. Put

   $$
       J_i=\{g\in Q': gu-u\in W_i'\}.
   $$

   These are stabilizers modulo $W_i'$ and run from $Q'$ to $Q^{(j)}$. Each is normalized by $\theta(\mathcal N)$ since $\mathcal N$ fixes $u$. On $J_i$ the map

   $$
        g\longmapsto gu-u\bmod W_{i+1}'
   $$

   is a homomorphism into $W_i'/W_{i+1}'$ since $Q'$ acts trivially on that quotient. Its kernel is $J_{i+1}$ and it is equivariant for conjugation by $\mathcal N$. Thus the steps of this refined chain have elementary abelian quotients before duality.

3. **Restrict the current shared motion.**
   The observations include the whole current shared motion $\sigma$. Intersect the chain with its kernel on $Q_e$. On this intersection the current linear action is trivial. Indeed it gives a $p$-group image in $m(B)$, of order prime to $p$. Thus the current displacement $d$ is a homomorphism there and is $\mathcal N$-equivariant by affine conjugation. The images at the two ends are

   $$
     d(\Pi^\circ\cap B)=P_B,\qquad d(\Pi\cap A_0)=d(A_0).
   $$

   For the first equality $\Pi^\circ\cap B$ is Sylow in $B$, lies in $\ker m$, and is Sylow also in $B\cap\ker m$. The latter's translation image is a $p$-group. The other equality follows by the same Sylow argument with $\Pi$ and $A_0$.

   Discard the repeated subgroups from part 1. For consecutive subgroups $K\ge K'$ after intersection, the old and current displacements give the two maps

   $$
        W_i'/W_{i+1}'\ \longleftarrow\ K/K'\ \longrightarrow\ d(K)/d(K').
   $$

   The first is injective by part 2, and the second is surjective. Both are $\mathcal N$-equivariant. This gives the required layers on $P_B/d(A_0)$ before duality.

   Finally restrict functionals in $D$ to $P_B$. The kernel is $D'$ and the image is $(P_B/d(A_0))^*$ since linear functionals extend. Each $W_i'/W_{i+1}'$ at a given $j$ is used at most once, so the dimensions at that step sum to at most $\dim W_j$. Dualizing the filtration gives both assertions. $\blacksquare$

---

<a id="11_return/9_ordered::rem::pair"></a>`rem::pair`

**Remark (A genuine drop with all pair projections equal).**
Take $T=\mathbb F_3^3$ and $V=\{x:\sum_i x_i=0\}$. Let $T$ shift the three rows of a three-by-three array separately by $x_i$, with column labels $j\in\mathbb F_3$. Its projection to the complete shifts of any two rows is the same as that of $V$. Over $\mathbb F_3$ the permutation module on this array has the quotient

$$
     s_i=\sum_j z_{ij},\qquad t=\sum_{i,j}j z_{ij},
     \qquad x(s,t)=\left(s,t+\sum_i x_i s_i\right).
$$

The separate masses in column zero give the $s_i$. A difference between columns one and zero supplies $t$ independently. The point $((1,1,1),0)$ has stabilizer $V$, of index three.

Every $V$-fixed vector on the original array has constant rows and is fixed by $T$. In characteristic three this property was lost on passing to the quotient. In a different characteristic it passes to every subquotient by averaging, exactly the step in [filtration](#11_return/9_ordered::lem::filtration) which requires $\ell_j\ne p$.

---

<a id="11_return/9_ordered::def::history"></a>`def::history` << [def::reference](#11_return/9_ordered::def::reference), [11_return/4_system::def::later](4_system.md#11_return/4_system::def::later), [11_return/3_lift::def::width](3_lift.md#11_return/3_lift::def::width), [6_literal/2_affine::def::return](../6_literal/2_affine.md#6_literal/2_affine::def::return), [3_interfaces/4_products::def::exterior](../3_interfaces/4_products.md#3_interfaces/4_products::def::exterior)

**Definition (One compatible history).**
In one invocation retain the actual earlier comparisons from which the ordered point predicates of the designated reference arose. Index a comparison by $a$ in order of first formation. Use subscripts $a$ for its groups and spaces before its own new equations. The following are the two possible sources of a completed grade.

* At a translation comparison put $Z^{\rm ret}_a=D_a/D_{+,a}$. Here $D_{+,a}$ is the sum for the original subset selections. It is zero when the defining residual is trivial.
* At a comparison with the prime-to-characteristic linear packet use $Z^{\rm ret}_a=D_a/D'_a$, computed before the new packet pins.

These are **dual** directions. On its predecessor group the direction of a completed affine grade is an invariant subquotient of the corresponding return or its dual. Follow each ordered clause at the entrance of $a$ back to the earlier comparison where its direction arose. Include completed grades even on a fiber still being processed. Its later unfinished grades and private witnesses of an unfinished projected product are unavailable.

For a current test of characteristic $p$ make the aligned choice of [compatible](4_system.md#11_return/4_system::lem::compatible) once, in the preserving preimage. Use its actual nested prime lift $U_*$, the scalar $S=\operatorname{SL}_h(p)$ and the $m_c=\lfloor h/r\rfloor$ cycles of [width](8_stars.md#11_return/8_stars::lem::width) on $S$, of length $r=3$ if $p\ne3$ and $r=5$ otherwise.

For each required earlier reference let $U_a$ be the image of $U_*$ in the true group $\Gamma_a$, retaining the same compact coordinate. A live reference uses the actual predecessor domain. A completed product uses the full joint preimage of its recorded exterior. Take a projection needed for a test while its action is still retained. Follow the designated reference or a role that has already been fixed. The action at one moving private child gives a group projection only on the stabilizer of its index. These comparisons and projections are the **history** for this test.

---

<a id="11_return/9_ordered::lem::archive"></a>`lem::archive` << [def::history](#11_return/9_ordered::def::history), [def::reference](#11_return/9_ordered::def::reference), [11_return/3_lift::def::comparison](3_lift.md#11_return/3_lift::def::comparison), [11_return/1_sizes::def::reserve](1_sizes.md#11_return/1_sizes::def::reserve)

**Lemma (Two changes in the same true group).**
Consider a comparison $a$ of characteristic $p$ in this history. Write $S_{0,a}$ for the compatible prime image in its old $Q_a$. At this entrance put

$$
     E_a=(\pi_{b,a}|_{\mathcal R_a\cap\Gamma_a})^{-1}(S_{0,a}),
     \qquad T_a^*=T_a^+\cap\Gamma_a .
$$

Here $\pi_{b,a}$ is the quotient by $T_a^+$ on the preimage of the old pure residual. The same top preimages apply to a packet. The group $E_a$ is taken **before** any of the new equations of $a$.

Suppose the directions $W_j$ of all earlier ordered clauses at this entrance with $\ell_j=p$ have width at most $b$ with $p$-kernel under the actual $U_a$ paired with $S_{0,a}$. Take $b$ of installed size. Then $D_a/D'_a$ has width at most $b$ with $p$-kernel under that same paired action. An empty set of relevant clauses allows $b=0$.

**Proof.**

1. **Common group for both changes.**
   By [compatible](4_system.md#11_return/4_system::lem::compatible), the two maps

   $$
       E_a\xrightarrow{\ \pi_{b,a}\ }S_{0,a}\longrightarrow S
   $$

   are onto. The first has kernel $T_a^*$, an extension of $V_a$ by the old $p$-core. The only exclusion we need on $T_a^*$ is that it has no $\operatorname{PSL}_h(p)$ section. This uses the attained top and the vertical bounds, valid also for a packet before pinning by [vertical](../6_literal/7_state.md#6_literal/7_state::lem::vertical).

   The **second** map has $p$-group kernel. The actual $U_a$ lies in $E_a$, maps onto $S_{0,a}$ and is minimal over $S$. Indeed any proper subgroup of this image mapping onto $S$ would pull back to a proper subgroup of $U_*$ with the same scalar projection.

   Choose $\Pi\in\operatorname{Syl}_p(V_a)$ and put $\mathcal N=N_{\Gamma_a}(\Pi)$ as in [observations](#11_return/9_ordered::lem::observations). Since $V_a$ is normal in $E_a$ and contained in $T_a^*$, Sylow conjugacy gives

   $$
         E_a=V_a(E_a\cap\mathcal N).
   $$

   Thus $E_a\cap\mathcal N$ still maps onto $S_{0,a}$. Choose $H_a$ there minimal over $S$. It covers $S_{0,a}$ since this image is itself minimal over $S$. This auxiliary choice at the old comparison needs only the prime preimage. The actual $U_a$ still comes from a nested choice in the later field lift.

   Every nontrivial quotient of either $H_a$ or $U_a$ has a $\operatorname{PSL}_h(p)$ section by [minimal](1_sizes.md#11_return/1_sizes::lem::minimal). No such quotient is isomorphic to a section of $T_a^*$.

   The modules below use original unreplicated slots. By [order](../6_literal/2_affine.md#6_literal/2_affine::rem::order) and [rank](../6_literal/8_field.md#6_literal/8_field::lem::rank), $\log(2+\dim W_j)$ and $\log(2+\dim(D_a/D'_a))$ are $O_A(k)=o(h^2)$. Hence the numerical inequalities for a change, including $m_c>12b$, follow as in [width](8_stars.md#11_return/8_stars::lem::width). Use the same rank, cycles and bound in both directions.

2. **First change, on the older directions.**
   Each $W_j$ is an $E_a$-module. Indeed the true $\Gamma_a$ satisfies all preceding conditions on its designated reference, so it acts on this grade and fixes its tested point. That action is still available through the old shared movement and original readings by part 4 of [boundary](../6_literal/7_state.md#6_literal/7_state::prop::boundary). The assertion uses only the domain of $j$ after its predecessors. It imposes no newer point tests on $E_a$.

   For each $W_j$ of characteristic $p$ apply [change](3_lift.md#11_return/3_lift::thm::change) with

   $$
      X=E_a,\qquad T=T_a^*,\qquad L=U_a,\qquad Y=H_a .
   $$

   By hypothesis the paired image under $U_a$ on $S_{0,a}$ and $W_j$ has $p$-kernel over $S$ and width at most $b$. We obtain both conclusions under $H_a$.

3. **One filtration and one cycle group.**
   Since $H_a\le\mathcal N$, it preserves the filtration of $D_a/D'_a$ in [filtration](#11_return/9_ordered::lem::filtration). Its layers are subquotients of the $W_j^*$ of part 2. Hence by [flags](3_lift.md#11_return/3_lift::lem::flags) each has the asserted bound paired with $S_{0,a}$.

   Apply the flag assertion of the same lemma to the whole filtration. A single simultaneous lift in the paired image projects to simultaneous lifts on every layer. The bound on the entire ordered quotient under $H_a$ is therefore $b$, independently of the number of clauses or layers.

4. **Second change, on the original ordered quotient.**
   The two original translation images defining $D_a/D'_a$ are invariant under $E_a$. Thus we can apply [change](3_lift.md#11_return/3_lift::thm::change) to **this whole quotient** with

   $$
      X=E_a,\qquad T=T_a^*,\qquad L=H_a,\qquad Y=U_a .
   $$

   This gives the conclusion. The intermediate flag only needed to be $H_a$-invariant. The proof uses no compatibility of $H_a$ with preferred lifts at any other comparison. $\blacksquare$

---

<a id="11_return/9_ordered::thm::ordered"></a>`thm::ordered` << [def::history](#11_return/9_ordered::def::history), [def::reference](#11_return/9_ordered::def::reference), [11_return/3_lift::def::width](3_lift.md#11_return/3_lift::def::width), [11_return/1_sizes::def::reserve](1_sizes.md#11_return/1_sizes::def::reserve), [3_interfaces/6_contracts::def::support](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::support)

**Theorem (The maximum over the history).**
Fix a heavy defining factor in an actual aligned test. Assume the marked sum at each required moving comparison and the augmented width estimate at each required stationary comparison $c$ over the compatible field image, with bound $b_c$ of installed size. For a source $a$ of characteristic $p$ follow the earlier clauses of that characteristic recursively. Let $\mathcal S_p(a)$ be the stationary sources thus used, including $a$ itself if stationary. Put

$$
   b(a)=\max\bigl(\{0\}\cup\{b_c:c\in\mathcal S_p(a)\}\bigr).
$$

Then $Z^{\rm ret}_a$ under $U_a$ has width at most $b(a)$ with $p$-kernel, paired with the projected prime cover. The same holds on every required later invariant subquotient and its dual and when paired back with the original current compact cover. These bounds supply the support test at the chosen factor when the uniform maximum is within its allowance. There is no condition on an increase of shared height for an ordered clause.

**Proof.**

1. **Sources and projections.**
   The actual return spaces are those of the definition. At a translation this follows from [eliminate](../3_interfaces/4_products.md#3_interfaces/4_products::lem::eliminate), which computes the image on the whole shared movement. At a prime-to-characteristic packet it follows from [coprime](../6_literal/3_packets.md#6_literal/3_packets::prop::coprime) with the original $P_B$. The active comparison uses such a packet by [anchor](../6_literal/3_packets.md#6_literal/3_packets::lem::anchor).
   Its internal translation comparisons have their own translation returns. By [order](../6_literal/2_affine.md#6_literal/2_affine::rem::order) only the completed grades on the remaining fiber add ordered clauses. The data at a comparison are frozen before the first of its own new point conditions. Thus every clause entering the filtration there comes from a strictly earlier comparison.

   The projection needed for an earlier grade is made on the original reference left by its predecessors. For a completed product the joint preimage exists over the entire recorded exterior by [independence](../3_interfaces/4_products.md#3_interfaces/4_products::lem::independence). For a live grade use the earlier actual reference by [boundary](../6_literal/7_state.md#6_literal/7_state::prop::boundary), including the already imposed point tests. This works before later forgetting of any needed projection. In particular the action induced on that grade by a current true element is the action through these original data.

2. **Induction with the actual scalar.**
   Keep the same $U_*$ throughout. For each surviving earlier comparison of characteristic $p$, [compatible](4_system.md#11_return/4_system::lem::compatible) applies before any projection to an auxiliary witness group. If the earlier defining residual is trivial there can be no such later heavy factor retained on this compact coordinate at the same cut, by [retained](1_sizes.md#11_return/1_sizes::lem::retained). If a component is read only through a vertical action excluding the prime simple section, its image of $U_*$ is trivial by [minimal](1_sizes.md#11_return/1_sizes::lem::minimal). A clause no longer in force at a restart is not part of this history.

   Induct in order of formation. The base for the ordered part is [filtration](#11_return/9_ordered::lem::filtration). With no earlier clause of characteristic $p$ we have $D_a/D'_a=0$, even if there are clauses of other characteristics.

   Suppose a clause $j$ at $a$ with $\ell_j=p$ comes from $c$. Its direction $W_j$ on the predecessor group is a subquotient of the return at $c$, using duality if necessary. The actions of $U_*$ on it through $U_c$ and through $U_a$ agree by part 1. Denote this action by $\rho_j$. Write $\lambda_c:U_*\to S_{0,c}$ and $\lambda_a:U_*\to S_{0,a}$ for the two prime projections. To change the paired coordinate, take the following images of the **same** $U_*$. The arrows forget one coordinate.

   $$
       (\lambda_c,\rho_j)
          \ \longleftarrow\
       (\lambda_c,\lambda_a,\rho_j)
          \ \longrightarrow\
       (\lambda_a,\rho_j).
   $$

   By induction and [flags](3_lift.md#11_return/3_lift::lem::flags) the left image has $p$-kernel over $S$ and width at most $b(c)$. The additional coordinate $\lambda_a$ has the same map to $S$ with $p$-kernel in its image. Thus the middle and right images retain both bounds by part 3 of that lemma. The right image is exactly the pair through $U_a$. The two original $p$-cores need not be equal.

   Now [archive](#11_return/9_ordered::lem::archive) gives width with $p$-kernel on $D_a/D'_a$, bounded by the maximum of these previous widths. Each is at most $b(a)$ since $\mathcal S_p(c)\subseteq\mathcal S_p(a)$.

3. **Combine at this comparison.**
   For a packet the ordered term is the whole required return. For a translation use on the one true $U_a$ the exact sequence

   $$
     0\longrightarrow D'_a/D_{+,a}
       \longrightarrow D_a/D_{+,a}
       \longrightarrow D_a/D'_a\longrightarrow0 .
   $$

   In the moving case the first term is zero by [marked](6_marked.md#11_return/6_marked::thm::marked). The equality $D_{+,a}=D'_a$ was established for the original subspaces, so no new pin calculation is needed. In the stationary case [width](8_stars.md#11_return/8_stars::lem::width) applies on the original star quotient. Its change of lift in the envelope gives width at most $b_a$ on this same $U_a$ for the same cycle generators. By [flags](3_lift.md#11_return/3_lift::lem::flags), the maximum suffices for the middle term. This completes the induction.

   Finally pair the action with the original current $\widehat S_0$ by exactly the simultaneous-image argument of part 2. Pass to the needed invariant subquotient or its dual by [flags](3_lift.md#11_return/3_lift::lem::flags). There are $m_c$ disjoint coprime cycles, more than the bound at the common floor.
   This gives [support](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::support) on the tested factor in the prescribed actual subgroup. Repeat separately for each defining factor and each actual later affine restriction, always beginning with its own genuine field and prime choice. The maximum used here concerns only the affine return. In particular it does not enter the length needed to span $D'$ in a moving comparison. $\blacksquare$
