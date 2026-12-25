---
namespace: 8_chart/13_tuples
imports:
  - 10_parents.md
  - 11_boundaries.md
  - 12_maps.md
  - 1_frames.md
  - 9_nodes.md
---

# Passing tuples and the predecessor relation

We use the component tree of [HJ](../references.md#references::ref::HJ) with the full normal kernels of transported edge families. There are two orders to keep separate. Subgroup inclusion compares how much a whole map records in one component. The rooted tree compares different components, with an edge test relating their values. A tuple uses one element at each component for all its node readings.
The [whole_map](12_maps.md#8_chart/12_maps::def::whole_map) classes belong to the original finite cover, even when the action is later restricted to a smaller subgroup. Use the notation $G,P,C,\pi,\mathcal D$ of [movement](12_maps.md#8_chart/12_maps::def::movement) and $R$ of [rank](9_nodes.md#8_chart/9_nodes::def::rank). The normal subgroup used at the root here is independent of the normal subgroup in [boundary_chart](11_boundaries.md#8_chart/11_boundaries::thm::boundary_chart).

---

<a id="8_chart/13_tuples::def::tree"></a>`def::tree` << [8_chart/12_maps::def::whole_map](12_maps.md#8_chart/12_maps::def::whole_map)

**Definition (Passing tuples on a finite tree).**
Take a finite rooted tree of components with root $0$, height $j$ in edges, and edges $e:u\to v$ directed away from the root. Take subgroups

$$
 K_0\le C,\qquad L_e\le C,
$$

each normal in $G$. The root output is a homomorphism $d:K_0\to M$ to a finite abelian $p$-group, possibly a direct sum indexed by output positions. For each edge take an affine action of $C$ on a finite abelian $p$-group $M_e$ with linear part $m_e$ and displacement $d_e$. It must satisfy

$$
 \begin{aligned}
 d_e(ab)&=d_e(a)+m_e(a)d_e(b),\\
 m_e(L_e)&=1,\qquad d_e(C)\subseteq d_e(L_e).
 \end{aligned}
$$

The child value must agree with its parent modulo $L_e$ and fix zero in this affine action. The inclusion $d_e(C)\subseteq d_e(L_e)$ means that any displacement of zero can be cancelled by left multiplication from $L_e$. All coordinates of one edge test, including any permutation in its linear part, belong to this one action. The subgroup $L_e$ is attached to the whole transported family. Different selections of tested coordinates in the same family may give different displacements.

The passing tuples are

$$
 \mathcal T=\{(g_v)_v\in C^{\{\text{components}\}}:
    g_0\in K_0,\quad
    g_vg_u^{-1}\in L_e,\quad d_e(g_v)=0
           \text{ for every }e:u\to v\}.
$$

They do not permute the components. The output is $d(g_0)$. A key $(v,D)$ has whole map $g_v(C\cap D)$ with the indicated component. We will also take subtrees with an arbitrary specified normal root group $A\le C$ and the inherited edge tests.

---

<a id="8_chart/13_tuples::def::transports"></a>`def::transports` << [def::tree](#8_chart/13_tuples::def::tree), [8_chart/1_frames::def::cover](1_frames.md#8_chart/1_frames::def::cover)

**Definition (Operating transports).**
A group $\mathcal J$ acting on the rooted tree has maps $a_v\in G$ for $a\in\mathcal J$ at each source component. We require

$$
 (ab)_v=a_{bv} b_v,\qquad
 \pi(a_v)=\sigma(a),\qquad
 a_v a_u^{-1}\in L_{ae}=L_e
 \quad(e:u\to v)
$$

with the same scalar homomorphism $\sigma$ in every component. The transported tests must satisfy, for $g\in C$,

$$
 d_{ae}(a_v g a_v^{-1})=0
       \quad\Longleftrightarrow\quad d_e(g)=0.
$$

The root action transports $d$ through a given action on the output, so that $d(a_0 g a_0^{-1})=a\cdot d(g)$ for $g\in K_0$. When scalar and kernel bounds are used we assume $\mathcal J$ is a finite $p$-cover of the indicated supported scalar. Its component maps need only be homomorphisms on subgroups fixing that component, as follows from the first formula.

---

<a id="8_chart/13_tuples::lem::tuple_group"></a>`lem::tuple_group` << [def::tree](#8_chart/13_tuples::def::tree), [def::transports](#8_chart/13_tuples::def::transports)

**Lemma (The true tuple group).**
The set $\mathcal T$ is a group, surjecting by its root onto $K_0$. The same holds with another indicated root group on a subtree. Operating transports normalize the group by

$$
 (a\cdot g)_{av}=a_v g_v a_v^{-1}.
$$

If the operating group is a $p$-cover, so is the semidirect product $\mathcal T\rtimes\mathcal J$ under the common scalar map.

**Proof.**

The zero set of $d_e$ is a point stabilizer, hence a subgroup. The ratio condition equates two coordinates modulo a normal subgroup, also a group condition. The restriction of $d_e$ to $L_e$ is a homomorphism. For each parent value $g\in C$ choose $\ell\in L_e$ with $d_e(\ell)=-d_e(g)$. Then $d_e(\ell g)=0$ since the linear part of $\ell$ is trivial. Repeat down the tree, proving surjectivity. These arguments use all slots on each edge at once.

The formula for operating transports is a group action by the composition rule in [transports](#8_chart/13_tuples::def::transports). It preserves the root and zero tests by the hypotheses. Since $a_v,a_u$ agree modulo $L_e$, conjugating the adjacent values preserves agreement modulo that subgroup. Thus $\mathcal T$ is normalized. It is a $p$-group as a subgroup of a product of copies of $C$. The scalar kernel of the semidirect product is therefore a $p$-group as well. $\blacksquare$

---

<a id="8_chart/13_tuples::def::pointer"></a>`def::pointer` << [def::tree](#8_chart/13_tuples::def::tree), [8_chart/9_nodes::def::rank](9_nodes.md#8_chart/9_nodes::def::rank)

**Definition (Pointers between components).**
Write $u\preceq v$ for component ancestry, allowing equality. For an incoming edge $e:u\to v$ put

$$
 F_e(D)=\langle\ell D\ell^{-1}:\ell\in L_e\rangle.
$$

This is the smallest subgroup containing $D$ normalized by $L_e$. The key $(u,F_e(D))$ is called the pointer of $(v,D)$. Write $F_{uv}$ for the composite in order up the path from $v$ to $u$, including the identity when $u=v$.

---

<a id="8_chart/13_tuples::lem::predecessor"></a>`lem::predecessor` << [def::pointer](#8_chart/13_tuples::def::pointer), [def::transports](#8_chart/13_tuples::def::transports), [8_chart/9_nodes::def::rank](9_nodes.md#8_chart/9_nodes::def::rank)

**Lemma (Propagation and transport).**
The following properties hold in the full chart.

1. The subgroup $F_e(D)$ is a node with the same scalar as $D$ and satisfies $D\le F_e(D)\le L_e D$. The map $F_e$ is monotone under inclusion. If $L_e$ normalizes $D$, then it normalizes every ancestor.
2. For $D\le B$ and $u\preceq v$,

   $$
   \begin{aligned}
        F_{uv}(B)&=B\vee F_{uv}(D),\\
        r(F_{uv}(D))-r(F_{uv}(B))&\le r(D)-r(B).
   \end{aligned}
   $$

3. Pointers transport under passing tuples and operating transports.

**Proof.**

1. **The full chart.**
   Each conjugate $\ell D\ell^{-1}$ is a node, and their join $F_e(D)$ is a node by [rank_drop](9_nodes.md#8_chart/9_nodes::lem::rank_drop). The join is normalized by $L_e$ by construction and lies between $D$ and $L_e D$ since $L_e$ is normal in $G$. It keeps the scalar because $L_e\le P$. Monotonicity follows from the generating sets.

   For $D\le E$ the conjugates of $D$ by $E$ generate $E$. Indeed take a minimal paired completion of the mark of $D$. It contains the mark of $E$, so its complementary scalar lies in $T_D$ and normally generates $T_E$ by [normal_generation](1_frames.md#8_chart/1_frames::lem::normal_generation). The same lemma applies to the perfect cover $E$. If $L_e$ normalizes $D$, its normality in $G$ implies that it normalizes every such conjugate and hence their join.

2. **Relative rank.**
   In the case of one edge, $L_e$ normalizes $F_e(D)$ and hence $B\vee F_e(D)$ by part 1. This gives $F_e(B)\le B\vee F_e(D)$. Monotonicity gives the reverse inclusion. If two successive operations $F,H$ have this property, then

   $$
       HF(B)=F(B)\vee HF(D)=B\vee HF(D)
   $$

   since $HF(D)\ge F(D)$. Thus the join formula holds along a path. Take a parent chain from $D$ to $B$ and join each node with $F_{uv}(D)$. Each step stays put or remains a parent step by [exchange](11_boundaries.md#8_chart/11_boundaries::lem::exchange). Counting the unit drops by [immediate](10_parents.md#8_chart/10_parents::lem::immediate) gives the inequality.

3. **Transport.**
   For an edge $e:u\to v$ let $g_u,g_v$ be the component representatives of either action and $e'$ the transported edge. By [tree](#8_chart/13_tuples::def::tree) and [transports](#8_chart/13_tuples::def::transports) we have $L_{e'}=L_e$ and $g_vg_u^{-1}\in L_e$. Thus

   $$
    F_{e'}(g_v D g_v^{-1})
      = g_v F_e(D) g_v^{-1}
      = g_u F_e(D) g_u^{-1}.
   $$

   Normality of $L_e$ gives the first equality, and its normalization of the transported pointer gives the second. $\blacksquare$

---

<a id="8_chart/13_tuples::def::loop"></a>`def::loop` << [def::tree](#8_chart/13_tuples::def::tree), [8_chart/9_nodes::def::node](9_nodes.md#8_chart/9_nodes::def::node)

**Definition (The group at a fixed name).**
At a key $(v,D)$ let $J$ be an intersection of nodes containing $D$, allowing the empty intersection $G$. Take $U=K_0$ if $v=0$ and $U=L_e$ at an incoming edge otherwise. Set

$$
 B_D(U;J)=U\cap J\cap N_G(D),\qquad
 W_D(U;J)=B_D(U;J)/(U\cap D).
$$

The denominator is normal in the numerator. The natural map to $(C\cap N_G(D))/(C\cap D)$ is injective. We take the derived series of $W_D(U;J)$ with the convention of [cover](1_frames.md#8_chart/1_frames::def::cover). The intersection $J$ will express requirements from several occurrences of maps in one component. It is separate from the group $J_D$ of [movement](12_maps.md#8_chart/12_maps::def::movement).

---

<a id="8_chart/13_tuples::lem::loop_difference"></a>`lem::loop_difference` << [def::loop](#8_chart/13_tuples::def::loop), [def::pointer](#8_chart/13_tuples::def::pointer), [8_chart/12_maps::def::whole_map](12_maps.md#8_chart/12_maps::def::whole_map)

**Lemma (Differences read at one key).**
Suppose two passing tuples $g,h$ agree in whole maps at $(v,E)$ for each $E$ in the defining list of $J$, and at the incoming pointer of $(v,D)$ if present. If the destination name at $(v,D)$ is also the same, the relative whole map is a well-defined element of $W_D(U;J)$.

It suffices that each prescription have one passing tuple realizing its whole maps simultaneously at $(v,D)$, at the indicated $(v,E)$ and at the incoming pointer if present. The relative class depends only on the prescribed maps.

**Proof.**

Write $x=h^{-1}g$. The hypotheses give $x_v\in C\cap J\cap N_G(D)$. At the root $x_v\in K_0$, giving the assertion. At a child with edge $e:u\to v$, equality of the **whole** pointer maps gives $x_u\in F_e(D)\le L_eD$ by [predecessor](#8_chart/13_tuples::lem::predecessor). Since $x_v x_u^{-1}\in L_e$, we can write $x_v=\ell d_0$ with $\ell\in L_e$ and $d_0\in C\cap D$. As $D\le J$, removing $d_0$ leaves $\ell\in B_D(L_e;J)$.

In either case the class of $x_v$ comes from $W_D(U;J)$. It is independent of the representatives of $g_v,h_v$ by [composition](12_maps.md#8_chart/12_maps::lem::composition) and normality of $C\cap D$ in $C\cap N_G(D)$. Injectivity in [loop](#8_chart/13_tuples::def::loop) gives the asserted independence in the smaller group. $\blacksquare$

---

<a id="8_chart/13_tuples::lem::loop_action"></a>`lem::loop_action` << [def::loop](#8_chart/13_tuples::def::loop), [8_chart/12_maps::def::local_action](12_maps.md#8_chart/12_maps::def::local_action)

**Lemma (Transport of the group at a name).**
Under a transport at a key, carrying $U,J$ to the corresponding subgroups at its destination by conjugation, the whole class induces an isomorphism on $W_D(U;J)$ and all its derived quotients. For a perfect group with local transport classes fixing the name $D$ at the component and with scalar in $T_D$, this action is trivial whenever defined on the fixed group. In particular it is trivial on all its abelian derived sections.

**Proof.**

Conjugation carries the intersection, normalizer and denominator to the corresponding groups. Changing the representative by right multiplication in $D$ leaves the induced map unchanged. Indeed $D$ normalizes $J$ by containment. If $d_0\in D$ and $b\in B_D(U;J)$, then $[d_0,b]$ belongs to $D$ since $b$ normalizes $D$, and to $U$ by normality in $G$. This proves independence and compatibility with composition. By [coefficient](12_maps.md#8_chart/12_maps::lem::coefficient) representatives for the perfect group belong to $D$, so the same calculation proves triviality. $\blacksquare$

---

<a id="8_chart/13_tuples::def::subtree"></a>`def::subtree` << [def::tree](#8_chart/13_tuples::def::tree), [def::loop](#8_chart/13_tuples::def::loop)

**Definition (Subtree for a correction).**
Fix a component $v$. Retain its entire subtree with $v$ as root and height $j_v$. Use the edge tests inside it and the root subgroup $A=U^{[1]}$, where $U$ is as in [loop](#8_chart/13_tuples::def::loop) at $v$. Since $U$ is normal in $G$, so is $A$. Write $\mathcal T_v$ for the resulting group of passing tuples. For any subgroup $E\le G$ put

$$
 K_E=\{g\in\mathcal T_v:g_w\in E\ \text{at every retained component }w\}.
$$

For example $K_J$ imposes identity whole maps at the defining list of $J$ simultaneously in every retained component. The condition at $v$ alone would only require the root coordinate to lie in $J$. We continue to use $K_0$ for the original root condition in [tree](#8_chart/13_tuples::def::tree).

---

<a id="8_chart/13_tuples::lem::extend_identity"></a>`lem::extend_identity` << [def::subtree](#8_chart/13_tuples::def::subtree)

**Lemma (Embedding into the original tuple group).**
Extending a tuple of $\mathcal T_v$ by identities outside the subtree gives an element of $\mathcal T$ whose **entire** initial output is zero.

**Proof.**

At the original root this follows because $d$ is a homomorphism, hence kills $K_0^{[1]}$. At a proper subtree the only boundary edge entering it has parent value one. The new root value lies in $L_e^{[1]}$, which satisfies the ratio and lies in the kernel of $d_e$ since $d_e|_{L_e}$ is additive. All other outside tests are at the identity and the original root is unchanged. $\blacksquare$

---

<a id="8_chart/13_tuples::lem::root_lift"></a>`lem::root_lift` << [def::subtree](#8_chart/13_tuples::def::subtree), [def::loop](#8_chart/13_tuples::def::loop), [8_chart/1_frames::def::cover](1_frames.md#8_chart/1_frames::def::cover)

**Lemma (A bound on lifting a prescribed root).**
For $D,J$ of [loop](#8_chart/13_tuples::def::loop) put $V_0=C\cap J$ and $a=2R+1$. Write $\gamma_1(X)=X$, $\gamma_{i+1}(X)=[X,\gamma_i(X)]$. Set $\rho_v=\lceil\log(1+j_v a)\rceil$. Then

$$
 \operatorname{pr}_v K_J
   \ \supseteq\ A\cap\gamma_{1+j_v a}(V_0)
   \ \supseteq\ (A\cap J)^{[\rho_v]}.
$$

Consequently, for every integer $b\ge0$,

$$
 \operatorname{pr}_v\bigl(K_J^{[b]}\bigr)
    \ \supseteq\ (A\cap J)^{[\rho_v+b]}
    \ \supseteq\ B_D(U;J)^{[1+\rho_v+b]}.
$$

**Proof.**

By [defect](10_parents.md#8_chart/10_parents::lem::defect) we have a chain

$$
 C=N_0\trianglerighteq N_1\trianglerighteq\cdots
                \trianglerighteq N_a=V_0
$$

of successive normal inclusions, using repetitions if necessary. Continue it by $N_{a+i}=\gamma_{i+1}(V_0)$ for $i\ge0$. Thus $[V_0,N_i]\le N_{i+1}$ for all $i\ge0$.

**One edge.** Fix an edge $e$ in the subtree. Put $Z_i=d_e(L_e\cap N_i)$, an additive subgroup since $L_e$ acts by translations. For $g\in V_0$ and $x\in L_e\cap N_i$, conjugating a translation gives


$$
 (m_e(g)-1)d_e(x)=d_e([g,x])\in Z_{i+1}.
$$

Here $[g,x]\in L_e\cap N_{i+1}$. Also $d_e(V_0)\subseteq Z_0$ by [tree](#8_chart/13_tuples::def::tree). Linearize the action on $Z_0\oplus\mathbb Z$ by

$$
     g(z,t)=(m_e(g)z+t d_e(g),t).
$$

Filter this group by the full group in degree zero and $Z_{i-1}\oplus0$ in degree $i\ge1$. Each $g-1$ raises degree by at least one. Hence for $g\in\gamma_m(V_0)$ it raises degree by at least $m$. Indeed for operators $x,y$ preserving the filtration in both directions,

$$
 [x,y]-1=\big((x-1)(y-1)-(y-1)(x-1)\big)x^{-1}y^{-1}.
$$

The degree gains add for commutators, and a fixed lower bound on the gain is preserved by products and inverses. Apply $g-1$ to $(0,1)$ to get $d_e(g)\in Z_{m-1}$.

Thus if $m>a$, choose $\ell\in L_e\cap N_{m-1}=L_e\cap\gamma_{m-a}(V_0)$ with $d_e(\ell)=-d_e(g)$. The child $\ell g$ lies in $\gamma_{m-a}(V_0)$ and passes the whole edge.

**All levels.** Starting from the prescribed root in $A\cap\gamma_{1+j_v a}(V_0)$, choose children by this rule down to relative depth $s$ with values in $\gamma_{1+(j_v-s)a}(V_0)$. All children of the same parent use its same attained value. This proves the first inclusion, also when $j_v=0$.


**Derived groups.** For any $X$, write $D_i=X^{[i]}$. Then $[D_i,\gamma_t(X)]\le\gamma_{t+2^i}(X)$ for every $t\ge1$. The base case is the definition.

For the step put $h=2^i$, take $x,y\in D_i$ and $z\in\gamma_t(X)$. Write $xzx^{-1}=uz$ and $yzy^{-1}=vz$, with $u,v\in D_i\cap\gamma_{t+h}(X)$ by normality and induction. Modulo $\gamma_{t+2h}(X)$, the elements $u,v$ commute with $D_i$, hence also with each other. Thus $xy$ and $yx$ conjugate $z$ to the same element there, proving the step.

Now $D_i\le\gamma_{2^i}(X)$ by induction, since $[D_i,D_i]\le[D_i,\gamma_{2^i}(X)]$ whenever the inclusion holds for $i$.

Apply this with $X=A\cap J\le V_0$ to prove the second inclusion. Projection commutes with taking derived subgroups of the image. Finally $B_D(U;J)^{[1]}\le U^{[1]}\cap J=A\cap J$, giving both remaining inclusions. $\blacksquare$
