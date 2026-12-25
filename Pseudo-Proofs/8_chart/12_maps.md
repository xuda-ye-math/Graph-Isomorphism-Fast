---
namespace: 8_chart/12_maps
imports:
  - 10_parents.md
  - 1_frames.md
  - 3_thin.md
  - 9_nodes.md
---

# Whole maps, names and movement

This is the single-component part of the field presentation of [HJ](../references.md#references::ref::HJ). Write $G\to\operatorname{SL}(V)$ for the finite $p$-cover of [node](9_nodes.md#8_chart/9_nodes::def::node), $P$ for its kernel, $n=\dim_F V$, $F=\mathbb F_q$, $q=p^f$. Work on the formal family $\mathcal D$ of [rank](9_nodes.md#8_chart/9_nodes::def::rank). Fix a normal subgroup $C\triangleleft G$ contained in $P$.
We call maps represented by elements of $C$ homogeneous. A name is a node regarded as a label for readings. The coset $cD$ of a representative $c\in C$ determines the destination name $cDc^{-1}$. A representative in $N_C(D)\setminus D$, if one exists, fixes the name while changing the coset.

---

<a id="8_chart/12_maps::def::whole_map"></a>`def::whole_map` << [8_chart/9_nodes::def::rank](9_nodes.md#8_chart/9_nodes::def::rank)

**Definition (A complete map at a node).**
For $D\in\mathcal D$, a whole map represented by $c\in C$ is the left coset $c(C\cap D)$ with source $D$ and destination $cDc^{-1}$. It may equivalently be recorded by the class $cD$ in $G/D$.
A reading at $D$ is a function of $c$ invariant under right multiplication by $C\cap D$. For example if $D$ fixes a point $y$, all representatives give the same image of $y$. Restricting the map to an ancestor $E\ge D$ gives the class $c(C\cap E)$ there.

For a transport by $g\in G$ with specified scalar, we likewise use $gD$ together with $\pi g$. Representatives of this class with the same scalar differ on the right by $P_D=P\cap D$. For a map $gD$ ending at $D'=g D g^{-1}$ and a map $hD'$ there, the composite is $hgD$. This convention also applies to homogeneous maps.

---

<a id="8_chart/12_maps::lem::composition"></a>`lem::composition` << [def::whole_map](#8_chart/12_maps::def::whole_map)

**Lemma (Composition and restriction).**
Destinations, inverses, composites and restrictions are well-defined. Composite maps restrict to the composites of their restrictions at the corresponding transported ancestors.

**Proof.**

A second representative of $gD$ is $gd$ with $d\in D$. It gives the same destination and the same left coset at each $E\ge D$. The inverse class is $g^{-1}D'$, unaffected since $d^{-1}g^{-1}=g^{-1}(gd^{-1}g^{-1})$. For the composite, every change $hd'$ in the second factor gives $hd' gD=hgD$. The same identities hold at the transported ancestors $gEg^{-1}$. In the homogeneous case intersect the ambiguities with $C$, which is normal in $G$. $\blacksquare$

---

<a id="8_chart/12_maps::def::movement"></a>`def::movement` << [8_chart/9_nodes::def::rank](9_nodes.md#8_chart/9_nodes::def::rank), [def::whole_map](#8_chart/12_maps::def::whole_map)

**Definition (Movement and the group of differences).**
Fix an upper node $B\in\mathcal D$ and work among nodes $D\le B$. At a fixed source and target for $B$, two representatives in $C$ giving the same cosets at all $D<E\le B$ differ on the right by an element normalizing $B$ and belonging to every such $E$. Allow all differences in $P$ with these properties. Set

$$
 \begin{aligned}
  J_D&=N_G(B)\cap\bigcap_{D<E\le B} E,& Q_D&=P\cap J_D,\\
  U_D&=Q_D\cap N_G(D),&
  O_D&=\{xDx^{-1}:x\in Q_D\}.
 \end{aligned}
$$

The dependence on $B$ is understood. For $D<B$ the normalizer condition is redundant since $B$ occurs in the intersection. For $D=B$ the intersection is empty, $J_D=N_G(B)$, and the orbit is a singleton. We call $O_D$ the movement orbit in this interval. Write $V_D=Q_D/U_D$ when the quotient is defined. These groups will also bound smaller actions on parts of the orbit.

---

<a id="8_chart/12_maps::lem::orbit"></a>`lem::orbit` << [def::movement](#8_chart/12_maps::def::movement)

**Lemma (The movement orbit).**
For a fixed $B$ the sets $O_D$ partition the nodes below or equal to $B$. Within an orbit the rank, both fixed spaces and the entire list of strict ancestors through $B$ are constant. We have

$$
 P_D\le U_D\triangleleft Q_D,\qquad
 \Phi(Q_D)\le U_D.
$$

The action of $Q_D$ on $O_D$ induces a regular action by the elementary abelian group $V_D$. In particular $P_D$ fixes every member. The group $D$ acts linearly on $V_D$ through $T_D$.

We have $V_D\ne0$ exactly when $D<B$ has just one parent in the interval and this parent has unchanged scalar. In this case $V_D$ is a single moving simple for the full middle of $T_D$ with trivial action of its radical. In particular $|O_D|\le q^n$. All these data transport by conjugation in $G$ with the upper node transported too.

**Proof.**

Every $x\in Q_D$ normalizes $B$ and belongs to each strict ancestor inside the interval, so it conjugates each such ancestor to itself. Conjugation is a bijection of the formal family by [rank_drop](9_nodes.md#8_chart/9_nodes::lem::rank_drop), giving exactly the same ancestor list at $xDx^{-1}$. It preserves rank and fixed spaces since $x\in P$. Thus $Q_{xDx^{-1}}=Q_D$, and the orbits partition the nodes. Also $D\le J_D$ and $D$ normalizes $Q_D$, whence $P_D\le U_D$.

At $D=B$ the assertion holds by definition. Otherwise every strict ancestor through $B$ contains a parent in this interval. If one such parent $E$ is ordinary, $Q_D\le P_E$ normalizes $D$ by [immediate](10_parents.md#8_chart/10_parents::lem::immediate). If two distinct parents $E_1,E_2$ both have unchanged scalar, then

$$
                (E_1\cap E_2)^\infty=D .
$$

Indeed the intersection contains $D$ and is proper in $E_1$. Thus its terminal equals $D$ by the atom condition of [immediate](10_parents.md#8_chart/10_parents::lem::immediate). Again $Q_D$ normalizes $D$ since it lies in the intersection.

In the remaining case there is just one parent $E$ in the interval and $Q_D=P_E$. By [atom](10_parents.md#8_chart/10_parents::lem::atom) the translation homomorphism maps $P_E$ onto a single moving simple and has kernel $P_E\cap N_E(D)=U_D$. It is equivariant for $D$ with the indicated scalar action. This gives the claimed alternative and size bound. In every case $U_D$ is normal with elementary quotient. The quotient acts regularly on the orbit, since $U_D$ is the point stabilizer. In particular $P_D\le U_D$ fixes the entire orbit. Conjugation in $G$ transports the whole definition since $P$ is normal. $\blacksquare$

---

<a id="8_chart/12_maps::lem::induced_map"></a>`lem::induced_map` << [def::movement](#8_chart/12_maps::def::movement), [def::whole_map](#8_chart/12_maps::def::whole_map)

**Lemma (One representative on all names in an orbit).**
A whole map $gD$ with specified scalar induces a bijection of $O_D$ onto $O_{g D g^{-1}}$ with upper node $gBg^{-1}$. This bijection is independent of the representative with that scalar. Two homogeneous maps with the same target for $B$ and agreeing on all strict ancestor maps through $B$ differ on the right by an element of $C\cap J_D\le Q_D$, and give the same destination orbit. They have the same destination name exactly when this element belongs to $U_D$.

Consequently if whole maps are prescribed separately on the orbit, and for each pair $D,D'$ on it there is a common representative with the prescribed scalar and those whole maps, any representative at $D$ with that scalar gives all prescribed destination names on $O_D$.

**Proof.**

The bijection is conjugation. By [orbit](#8_chart/12_maps::lem::orbit) the ambiguity $P_D$ fixes the entire orbit. The right difference of representatives with equal restrictions lies in every strict ancestor by [whole_map](#8_chart/12_maps::def::whole_map), hence in the indicated intersection. Its action on the orbit is translation by its image in $V_D$, and the kernel is $U_D$. For the last assertion compare any chosen representative with the pair representative at $D$. They differ there by $P_D$, so agree on the name of $D'$. $\blacksquare$

---

<a id="8_chart/12_maps::def::local_action"></a>`def::local_action` << [def::whole_map](#8_chart/12_maps::def::whole_map), [def::movement](#8_chart/12_maps::def::movement)

**Definition (Local transport classes).**
Consider a group $\mathcal H$ acting on node names, with a scalar homomorphism $\sigma:\mathcal H\to\operatorname{SL}(V)$. On the names under consideration suppose each $b\in \mathcal H$ has whole classes $g_{b,Y}Y$ with $\pi(g_{b,Y})=\sigma(b)$, giving the indicated destinations. They compose by [composition](#8_chart/12_maps::lem::composition) and restrict along all indicated inclusions. At a movement orbit require a common representative of that scalar for the maps at $D$ and each other member, one pair at a time. This condition holds in particular for the action by a single homomorphism $\mathcal H\to G$ over the scalar.

---

<a id="8_chart/12_maps::lem::coefficient"></a>`lem::coefficient` << [def::local_action](#8_chart/12_maps::def::local_action), [def::movement](#8_chart/12_maps::def::movement), [8_chart/1_frames::def::cover](1_frames.md#8_chart/1_frames::def::cover)

**Lemma (Perfect lifts and the movement coefficient).**
Suppose $\mathcal H$ is perfect with local transport classes, $\sigma(\mathcal H)\le T_D$, and $\mathcal H$ fixes the name of $Y\ge D$. Then every representative of the class at $Y$ lies in $Y$.

If $\mathcal H$ preserves $O_D$ and fixes every strict ancestor name up to the given upper node, it acts on that orbit as affine maps with linear part the action of $\sigma(b)$ on $V_D$ from [orbit](#8_chart/12_maps::lem::orbit). In particular on a supported scalar of a full frame containing the mark of $D$, of complementary dimension at least $15$, the difference module is thin with at most one moving copy.

For the hypothesis on the strict ancestors it suffices that $\mathcal H$ preserve their set of size less than $q^{a-1}-1$, provided it is a perfect $p$-cover of a scalar normally generated by a supported $\operatorname{SL}_a(q)$ with $a\ge3$. Once the individual fixations hold they persist under restrictions inside this group.

**Proof.**

When the name $Y$ is fixed the class at $Y$ belongs to

$$
 (N_G(Y)\cap\pi^{-1}(\pi Y))/Y
$$

because $T_D\le\pi Y$. By composition at this same name the classes form a homomorphism to that quotient. The quotient is an image of $N_G(Y)\cap P$, as one sees by dividing by an element of $Y$ above the same scalar. Perfection therefore forces the trivial class.

At $D=B$ the orbit is a singleton, so assume $D<B$. Now let $g$ represent the whole map of $b$ at $D$. By restriction and the first assertion $g\in J_D$. Choose $d\in D$ with $\pi d=\sigma(b)$ and write $g=x d$ with $x\in Q_D$. The whole action on orbit names is obtained from $g$ by [induced_map](#8_chart/12_maps::lem::induced_map).
With origin $D$ this is the linear action of $d$ followed by translation by $xU_D$. The linear part depends only on the prescribed scalar by [orbit](#8_chart/12_maps::lem::orbit). Each moving simple keeps its sign and multiplicity on the supported complement by [thin](3_thin.md#8_chart/3_thin::def::thin) and [completion](1_frames.md#8_chart/1_frames::lem::completion).

Finally [small_permutation](1_frames.md#8_chart/1_frames::lem::small_permutation) gives the individual fixations from the size hypothesis. Subgroups inherit those fixations directly. $\blacksquare$
