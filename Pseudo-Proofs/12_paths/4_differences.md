---
namespace: 12_paths/4_differences
imports:
  - ../8_chart/11_boundaries.md
  - ../8_chart/12_maps.md
  - ../8_chart/13_tuples.md
  - ../8_chart/19_intervals.md
  - ../8_chart/20_correction.md
  - ../8_chart/9_nodes.md
  - 1_model.md
  - 2_schedule.md
  - 3_scope.md
---

# The attainable differences on one source

The horizontal comparison needs an additive group of differences at every stage. Two witnesses with a prescribed prefix agree only up to the current stage, and the representatives passing different tests can be different tuples. We first take a difference of the two assignments and show that it passes **every** test. Only then do we pass to the abelian coefficients of [HJ](../references.md#references::ref::HJ).

For our left actions the right difference of $e,f$ is $e^{-1}f$. At an entry $y$ with $f(y)=z$ the inverse must use the $e$-map from $e^{-1}(z)$ to $z$. The source $e^{-1}(z)$ can differ from $y$ until the movement is prescribed. The image calculation in the preceding module makes this inverse available on the same restricted source.

---

<a id="12_paths/4_differences::def::homogeneous"></a>`def::homogeneous` << [12_paths/3_scope::def::stages](3_scope.md#12_paths/3_scope::def::stages), [12_paths/3_scope::def::source](3_scope.md#12_paths/3_scope::def::source)

**Definition (Homogeneous witnesses).**
Fix a history through some stage and use either its inherited source $S$ or a star of it. Call a witness homogeneous at this stage if all its prefix prescriptions are the identity readings. These are the zero translations, identity movements and identity whole maps or their specified classes from the identity tuple. Denote their set by $\mathcal H_S$. No prescription on a current residue or future value has yet been imposed.

At the additive stages take the current coefficient $V_y$ to be

$$
 \begin{aligned}
    N_i &&&\text{at an initial output},\\
    V(O_y) &&&\text{at a movement orbit},\\
    W_y^{[i]}/W_y^{[i+1]} &&&\text{at quotient step $i$ at a key}.
 \end{aligned}
$$

Use the groups from [motion](2_schedule.md#12_paths/2_schedule::def::motion). These are finite abelian $p$-groups at the stated stages. The group $V(O_y)$ is a single permutation group common to all members by [orbits](2_schedule.md#12_paths/2_schedule::lem::orbits). The coefficient for a singleton orbit is zero.

---

<a id="12_paths/4_differences::lem::composition"></a>`lem::composition` << [def::homogeneous](#12_paths/4_differences::def::homogeneous), [12_paths/2_schedule::def::lists](2_schedule.md#12_paths/2_schedule::def::lists)

**Lemma (Composition on a restricted domain).**
For any prefix, the witnesses on $S$ form either the empty set or a set $e\mathcal H_S$ for any one of them $e$. Here $\mathcal H_S$ is a group of bijections with their assigned whole maps and translations, acting by composition.

**Proof.**

1. **Right difference.** Take $e,f$ on $S$ with that prefix. By [image](3_scope.md#12_paths/3_scope::lem::image) their images agree. For a source key $y$ put $y'=e^{-1}(f(y))$ on occurrences. Thus $e_{y'}$ and $f_y$ have the same destination name and can be compared, even if $e_y$ and $f_y$ end at different names. Use

   $$
                  (e^{-1}f)_y=(e_{y'})^{-1} f_y
   $$

   on maps, and subtract the initial translations. This formula is defined by [composition](../8_chart/12_maps.md#8_chart/12_maps::lem::composition). For a list at $\gamma$ pull its image under $f$ back by $e$. This is a permitted list at the retained endpoint $e^{-1}f(\gamma)$. The test is required even when none of its principal entries was born at that endpoint. Its augmentation has as image under $e$ exactly the image of the original augmentation under $f$, by [injection](2_schedule.md#12_paths/2_schedule::lem::injection). Choose the two true representatives on the respective augmentations. Their right difference is a single true representative for the assigned difference on the full original test. Thus all tests hold.
2. **Prefix.** At every completed movement the prescribed images coincide on retained members, and the right difference reads identity there. At every previously processed individual map position the matched source is that same occurrence by [order](3_scope.md#12_paths/3_scope::lem::order). The resulting loop is identity or belongs to the last prescribed derived subgroup. Initial translations cancel where prescribed. So the difference lies in $\mathcal H_S$. No equality $y'=y$ was used for an unresolved movement.
3. **Products.** A homogeneous witness has image $S$ by comparison with the identity in [image](3_scope.md#12_paths/3_scope::lem::image). The right-difference argument now gives a group because it contains the identity and is closed under right differences. For $n\in\mathcal H_S$ and an arbitrary witness $e$ with the given prefix, use $n$ on the original test and $e$ on its image test, composing their two true representatives.
   This gives the tests of $en$. A previously prescribed movement is unchanged by the identity action, and right multiplication by an element of the indicated derived subgroup preserves the prescribed map class. This gives the whole set of witnesses, since $f=e(e^{-1}f)$. $\blacksquare$

---

<a id="12_paths/4_differences::lem::coset"></a>`lem::coset` << [def::homogeneous](#12_paths/4_differences::def::homogeneous)

**Lemma (Abelian current coordinates).**
At each additive stage there is a homomorphism

$$
         \Delta_S:\mathcal H_S\longrightarrow\bigoplus_{y\in Y(S)}V_y ,
$$

where $Y(S)$ is the set of retained current positions. For a fixed prefix the joint tuples of current readings, expressed relative to local origins, are empty or one coset of $U(S)=\operatorname{im}\Delta_S$. Origins at a single position work across all sources retaining that position and the same preceding prescription. For nested stars of one exposure, witnesses restrict and the coordinate projection takes the bigger difference group into the smaller one.

**Proof.**

For initial positions use translations, since each position is fixed. At a current movement all of $O_y$ is retained by [closure](3_scope.md#12_paths/3_scope::lem::closure). A homogeneous witness acts by one translation there. Indeed the representative on a singleton with its prerequisites belongs to $T_y$, since the block and the prerequisite maps are fixed. The pair tests force its induced action to give the assigned movements on the entire orbit by [order](3_scope.md#12_paths/3_scope::lem::order).

Translations compose additively. For an arbitrary prefix two witnessing choices give bijections to the same orbit, and the inverse of the first composed with the second acts by a translation, by [order](3_scope.md#12_paths/3_scope::lem::order). This is the reading of their right difference, including the change to the matched source member in [composition](#12_paths/4_differences::lem::composition).

At a map position an identity movement fixes the member for a homogeneous witness. Its map represents a loop in $W_y$ by [order](3_scope.md#12_paths/3_scope::lem::order). It lies in $W_y^{[i]}$ by the prefix. Products at that member therefore give addition in the indicated quotient. More generally two witnessing choices, one at a time on the singleton test, have a relative loop in $W_y^{[i]}$.
For a movement this comparison needs the common earlier maps at all its prerequisites, including the entering maps. At a member at step $i$ it also uses the prescribed movement there and all earlier quotient readings at that member, through step $i-1$ if $i>0$. Hence one reference reading from any witnessing star containing the site serves on every such star, with coordinates obtained by composing its inverse on the left. If no such choice exists the corresponding local problem is already infeasible.

It follows from [composition](#12_paths/4_differences::lem::composition) that the coordinate sets are the claimed cosets, regardless of the choices of origins. On a smaller star every test is an old test at precisely that endpoint. Its prefix readings are inherited, including a specified movement on any remaining members. Restriction therefore gives the last assertion. $\blacksquare$

---

<a id="12_paths/4_differences::lem::action"></a>`lem::action` << [def::homogeneous](#12_paths/4_differences::def::homogeneous), [12_paths/1_model::def::entrance](1_model.md#12_paths/1_model::def::entrance)

**Lemma (Transport of the homogeneous groups).**
Let a subgroup of $\mathcal J$ preserve the history of selected blocks and stage types. For $a$ in it and a source $S$ carried to $aS$, conjugation induces a group isomorphism

$$
             \mathcal H_S\longrightarrow\mathcal H_{aS}
$$

equivariant under composition of transports. At an additive stage the homomorphisms $\Delta$ intertwine this isomorphism with the coefficient transports. The assertion requires no invariance of a nonidentity prefix.

**Proof.**

For each test of $aS$ take its inverse image by the true operating transport. A representative $t$ on that augmentation gives the representative $a\cdot t$ by [tuple_group](../8_chart/13_tuples.md#8_chart/13_tuples::lem::tuple_group). On maps the rule for $n\in\mathcal H_S$ is

$$
                 (a n a^{-1})_{a y}=a_{n(y)}\, n_y\,a_y^{-1},
$$

where $a_y$ is the transport class of the appropriate component at the indicated occurrence. The composition law and representative independence follow from [composition](../8_chart/12_maps.md#8_chart/12_maps::lem::composition). On initial outputs use the specified root action. This carries identity prefixes to identity prefixes. For movement use conjugation of $V(O_y)$ by the bijection of occurrences in [orbits](2_schedule.md#12_paths/2_schedule::lem::orbits). For loops use [loop_action](../8_chart/13_tuples.md#8_chart/13_tuples::lem::loop_action) and functoriality of derived subgroups. Thus the transports on the coefficients depend only on the true operating action. The inverse assertion follows on using $a^{-1}$. $\blacksquare$

---

<a id="12_paths/4_differences::lem::chains"></a>`lem::chains` << [12_paths/2_schedule::def::bounds](2_schedule.md#12_paths/2_schedule::def::bounds), [12_paths/2_schedule::def::birth](2_schedule.md#12_paths/2_schedule::def::birth), [12_paths/2_schedule::def::lists](2_schedule.md#12_paths/2_schedule::def::lists), [8_chart/20_correction::def::allowance](../8_chart/20_correction.md#8_chart/20_correction::def::allowance)

**Lemma (The two chains at a correction block).**
Fix a physical block $\beta$ before restrictions. In the physical subtree rooted at $\beta$ put all the occurrences born along the path through $\beta$ at its root, retaining the original labels $(u,E)$ and keeping distinct occurrences separate. Leave all occurrences at strict descendants in their own birth blocks. This gives data of [allowance](../8_chart/20_correction.md#8_chart/20_correction::def::allowance), with the parameters $R,w_0,t$ of [bounds](2_schedule.md#12_paths/2_schedule::def::bounds). Every test at or below $\beta$ uses a permitted set of readings in that description.

**Proof.**

Take the chains starting at $B_\beta$ formed respectively by

$$
        B_\gamma\quad (\gamma\le_t\beta),\qquad
        P_u=B^\beta_u\quad (u\preceq v_\beta),
$$

in order back up the two paths, deleting repetitions. These are increasing by [nested](2_schedule.md#12_paths/2_schedule::lem::nested) and [predecessor](../8_chart/13_tuples.md#8_chart/13_tuples::lem::predecessor). For $\gamma\le_t\beta$ and $u\preceq v_\gamma$ we have

$$
 \begin{aligned}
    P_{v_\gamma}&\le B_\gamma,\\
    B^\gamma_u&=F_{u,v_\gamma}(B_\gamma)
             =B_\gamma\vee F_{u,v_\gamma}(P_{v_\gamma})
             =B_\gamma\vee P_u .
 \end{aligned}
$$

The first line is nesting at component $v_\gamma$. The second is the relative pointer formula. Thus every such $B^\gamma_u$ is a center, also after refining the chains. It contains $B_\beta$, and by [separation](2_schedule.md#12_paths/2_schedule::lem::separation) any occurrence $(\gamma,u,E)$ satisfies $E\le B^\gamma_u$ and $r(E)-r(B^\gamma_u)\le w_0$.

For each of these occurrences the center can also be recovered from the reading and its birth address. In fact,

$$
     B_\gamma\vee E=B^\gamma_u=B_\gamma\vee P_u.
$$

To see this, start with a fresh terminal $D_r\le B_\gamma$ giving the occurrence. By [birth](2_schedule.md#12_paths/2_schedule::def::birth), enlargements and monotonicity of each pointer give $F_{u,v_\gamma}(D_r)\le E$. Joining this lower bound with $B_\gamma$ already gives $B^\gamma_u$ by [predecessor](../8_chart/13_tuples.md#8_chart/13_tuples::lem::predecessor).

At a strict descendant $\gamma$ use the corresponding $B^\gamma_u$, which contains $B_\gamma$ and obeys the same estimate. Each child address is a fresh reading at its parent, so the change of its rank is at most $w_0$ by [increment](1_model.md#12_paths/1_model::lem::increment). All the cap and dimension requirements hold by [bounds](2_schedule.md#12_paths/2_schedule::def::bounds).

Moving the earlier occurrences to the root of this auxiliary tree only places them together for applying the correction theorem. Every test ending in this subtree still uses one path and has the required node $Z$ for its augmentation by [cost](2_schedule.md#12_paths/2_schedule::lem::cost). It retains the original endpoint, order and identifications of the readings. $\blacksquare$

---

<a id="12_paths/4_differences::lem::step"></a>`lem::step` << [12_paths/2_schedule::def::bounds](2_schedule.md#12_paths/2_schedule::def::bounds), [8_chart/20_correction::def::allowance](../8_chart/20_correction.md#8_chart/20_correction::def::allowance)

**Lemma (One extra pointer suffices).**
For the data of [chains](#12_paths/4_differences::lem::chains) there is a choice of allowed edges satisfying both conclusions of [centers](../8_chart/20_correction.md#8_chart/20_correction::lem::centers) with parent length bound

$$
                 t'=\max\{t,w_0+2\}.
$$

This bound equals $t=l w_0$ unless $l=2$ and $w_0=1$.

**Proof.**

Put $B=B_\beta$ and $\delta_X(A)=r(X)-r(X\vee A)$. Form $D_X$ by the rules in [centers](../8_chart/20_correction.md#8_chart/20_correction::lem::centers) using only the address chain. Thus join $X$ with $B$ if $\delta_X(B)\le t$ and with each refined address $A$ with $\delta_X(A)\le w_0+1$.

If $\delta_X(B)\le w_0$, adjoin also the first member of the refined pointer chain not contained in $D_X$, if any, to give $H_X$. In all other cases take $H_X=D_X$. The extra join costs one by [exchange](../8_chart/11_boundaries.md#8_chart/11_boundaries::lem::exchange), since the preceding member lies in $D_X$. When this rule applies, $r(X)-r(D_X)\le w_0+1$. Thus $r(X)-r(H_X)\le t'$.

As $X$ increases, $D_X$ increases and eligibility persists by [modular](../8_chart/19_intervals.md#8_chart/19_intervals::cor::modular). The first missing member either enters the larger node or is still the first missing member. Thus $H_X$ increases. Allow all parent edges from $X$ up to $H_X$. The diamond and internal edge arguments in [centers](../8_chart/20_correction.md#8_chart/20_correction::lem::centers) apply unchanged.

For a root reading $E$ let $A=B_\gamma$ and $P=P_u$ as in [chains](#12_paths/4_differences::lem::chains). Take $Z\in I(B)$ with $Z\le X<E$. Suppose $E\wedge D_X=X$. As $B\le D_X$, the induction up the address chain in [centers](../8_chart/20_correction.md#8_chart/20_correction::lem::centers) gives $\delta_X(B)\le w_0$ and $A\le D_X$. Indeed each already included member up to $A$ has drop at most $r(E)-r(A\vee P)\le w_0$, so its successor up to $A$ qualifies.

Now $D_X\vee P=D_X\vee E>D_X$. The first missing pointer lies below or equal to $P$, so $D_X<H_X\le D_X\vee E$. In the interval above $X$ we have by [modular](../8_chart/19_intervals.md#8_chart/19_intervals::cor::modular)

$$
         D_X\vee(H_X\wedge E)=H_X\wedge(D_X\vee E)=H_X.
$$

Thus $H_X\wedge E>X$. This also holds when $D_X\wedge E>X$. Taking a parent towards that meet at each step gives the required path. $\blacksquare$

---

<a id="12_paths/4_differences::lem::protected"></a>`lem::protected` << [12_paths/2_schedule::def::birth](2_schedule.md#12_paths/2_schedule::def::birth), [12_paths/2_schedule::def::motion](2_schedule.md#12_paths/2_schedule::def::motion), [8_chart/13_tuples::def::pointer](../8_chart/13_tuples.md#8_chart/13_tuples::def::pointer)

**Lemma (Earlier maps at the correction step).**
Fix $y=(\beta,v,D)$ in the uncut system. Protect every occurrence at a strict ancestor block of $\beta$, every occurrence at an earlier grade of $\beta$, and all other occurrences at this same grade in $\beta$. Let $\mathcal Y$ be the upward closure in the full formal chart of the nodes of the protected occurrences in components at or below $v$. Then

$$
                 Z\ge D,\quad Z\in\mathcal Y
                         \quad\Longrightarrow\quad J_y\le Z .
$$

In particular $W_y$ is trivial if $D\in\mathcal Y$.

**Proof.**

For a protected occurrence $(\gamma,u,E)$ with $v\preceq u$, we have $u\preceq v_\gamma\preceq v_\beta$. All the ratio groups from $v$ to $u$ normalize $D$ by [separation](2_schedule.md#12_paths/2_schedule::lem::separation), hence also its ancestors by [predecessor](../8_chart/13_tuples.md#8_chart/13_tuples::lem::predecessor). In particular they normalize $D\vee E$, a node by [rank_drop](../8_chart/9_nodes.md#8_chart/9_nodes::lem::rank_drop). Consequently

$$
           D\vee E=D\vee F_{vu}(E)=:D'.
$$

Indeed the left side contains $E$ and each successive pointer, and the reverse containment uses $E\le F_{vu}(E)$.

The pointer steps place $F_{vu}(E)$ in component $v$ at block $\gamma$. The bound $B^\gamma_v$ there contains both this node and $D$ by [nested](2_schedule.md#12_paths/2_schedule::lem::nested). Thus $D'$ itself occurs there by interval closure in [birth](2_schedule.md#12_paths/2_schedule::def::birth). For a strict ancestor block it is a prerequisite of $y$, even if $D'=D$.

Suppose $\gamma=\beta$. For $u=v$ we have $E\ne D$ and $r(E)\le r(D)$ by the grade comparison. Thus $E\not\le D$. If $u\ne v$, the pointer inequality of [predecessor](../8_chart/13_tuples.md#8_chart/13_tuples::lem::predecessor) and the grade comparison give

$$
 \begin{aligned}
     r(F_{vu}(E))-r(B^\beta_v)
         &\le r(E)-r(B^\beta_u)\\
         &\le r(D)-r(B^\beta_v)
                           +\operatorname{depth}(v)-\operatorname{depth}(u)\\
         &<r(D)-r(B^\beta_v).
 \end{aligned}
$$

Then $F_{vu}(E)\not\le D$. In both cases $D'$ is a strict ancestor of $D$ within its interval at $\beta$, hence a prerequisite in component $v$.

This proves $J_y\le D'=D\vee E$ for every indicated occurrence. Every $Z$ in the assertion contains at least one such join. The final claim follows from $J_y\le D$ and the formula for $W_y$. $\blacksquare$

---

<a id="12_paths/4_differences::lem::correction"></a>`lem::correction` << [12_paths/2_schedule::def::motion](2_schedule.md#12_paths/2_schedule::def::motion), [def::homogeneous](#12_paths/4_differences::def::homogeneous), [8_chart/20_correction::def::cutoff](../8_chart/20_correction.md#8_chart/20_correction::def::cutoff)

**Lemma (Correcting a final choice at a single occurrence).**
For the original chart and the padded $R$ of [bounds](2_schedule.md#12_paths/2_schedule::def::bounds) one can take a common positive integer

$$
 c=O_A\!\left((R+1)\big((t+1)z+\log(2+R+j)\big)\right)
$$

in all map stages. At a free step fix a retained occurrence $y=(\beta,v,D)$. For any $w\in W_y^{[c]}$ there is a homogeneous witness on the retained system with loop $w$ there, with identity at all other keys at this same step and zero initial output. It may change later maps.

**Proof.**

Choose the common integer of [cutoff](../8_chart/20_correction.md#8_chart/20_correction::def::cutoff), using $t'$ from [step](#12_paths/4_differences::lem::step) in place of $t_+$. The proof of the correction theorem uses this length only for descent on the permitted parent edges, including the descent on each child in [inheritance](../8_chart/20_correction.md#8_chart/20_correction::lem::inheritance). The new edges supply both the paths to the root readings and all internal edges. The child intervals have length at most $t\le t'$. Recalculate the descent parameters with $t'$ throughout, keeping all absolute stages unchanged.

For $w=1$ the identity suffices. Otherwise take the two chains and the auxiliary tree of [chains](#12_paths/4_differences::lem::chains). Apply [correction](../8_chart/20_correction.md#8_chart/20_correction::thm::correction) at $(v,D)$ with $J=J_y$ and the protected set of [protected](#12_paths/4_differences::lem::protected). In the physical subtree at $\beta$ use the resulting component maps at every occurrence. Use identity at every other block and zero at every initial output.

The maps given by the theorem agree with the identities assigned on the physical path strictly above $\beta$, since a component either lies outside the component subtree at $v$ or its protected node lies in $\mathcal Y$. The same argument preserves all preceding grades and all other occurrences of this grade at $\beta$. The map at $y$ itself fixes the name and lies in the prescribed derived subgroup.
For the movement use a representative $b_0\in U\cap J_y\cap N_{G_0}(D)$ of $w$ as in the correction theorem. If $D<B^\beta_v$, then every $D<E\le B^\beta_v$ occurs among the prerequisites, so $b_0$ belongs to $U_D$ of [movement](../8_chart/12_maps.md#8_chart/12_maps::def::movement). Thus it fixes the entire interval orbit by [orbit](../8_chart/12_maps.md#8_chart/12_maps::lem::orbit). If $D=B^\beta_v$ the orbit is a singleton. In either case the chosen loop has trivial class in every previously prescribed quotient since $w\in W_y^{[c]}$.

To define target blocks follow the assigned entering maps, using the fixed labels. For any endpoint in this physical subtree, [cost](2_schedule.md#12_paths/2_schedule::lem::cost) places the augmentation of each test within the required rank difference $t$. The correction theorem gives **one passing tuple** on the readings of that augmentation, with entire original output zero. This includes the unchanged keys on the path above $\beta$. Consequently the assigned maps at addresses give a valid target path, and the assigned keys have their required targets at the corresponding births.
Singleton and empty tests suffice for these assertions. For a test with any allowed principal list use the corresponding representative on that augmentation. At every other endpoint the identity tuple suffices. This proves all tests in the uncut domain, and restriction proves them on the retained source. The unchanged prefix makes this a homogeneous witness, which maps the retained source onto itself by [composition](#12_paths/4_differences::lem::composition). $\blacksquare$

---

<a id="12_paths/4_differences::lem::free"></a>`lem::free` << [def::homogeneous](#12_paths/4_differences::def::homogeneous), [12_paths/3_scope::def::stages](3_scope.md#12_paths/3_scope::def::stages)

**Lemma (Simultaneous choices).**
At a free step assume the same prefix has witnesses on a family of stars covering every current site. At each site choose the full map from any one of those witnesses. Every star of the family then has a witness with all its current maps equal to the chosen ones.

**Proof.**

In one star compare each of its present maps with the chosen map for that member. Both have a true representative on their singleton augmentations. By [order](3_scope.md#12_paths/3_scope::lem::order) the relative value is a loop, and by the common prescribed quotient it lies in $W_y^{[c]}$. Explicitly, write $g_y$ for the present class in the star and $h_y$ for the chosen class. They have the same destination. Apply [correction](#12_paths/4_differences::lem::correction) with $w=g_y^{-1}h_y$ and compose the witness in this star on the right by that homogeneous witness. At $y$ the new class is $g_y w=h_y$ since the correction fixes the name.
This preserves the prefix by [composition](#12_paths/4_differences::lem::composition), changes the map as required and leaves each of the other current maps unchanged. Repeat over its finite set of current members. No commutation on later keys is needed. Use the same chosen values in every star. $\blacksquare$
