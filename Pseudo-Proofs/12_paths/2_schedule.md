---
namespace: 12_paths/2_schedule
imports:
  - ../11_return/1_sizes.md
  - ../8_chart/12_maps.md
  - ../8_chart/13_tuples.md
  - ../8_chart/19_intervals.md
  - ../8_chart/20_correction.md
  - ../8_chart/9_nodes.md
  - 1_model.md
---

# Occurrences of maps along the address path

The groups, whole maps and passing tuples are those of the field construction of [HJ](../references.md#references::ref::HJ). We change the schedule of comparisons. Each block starts its count at the terminal of its own address. An earlier occurrence of the same map can remain necessary in a test. For this reason we keep occurrences separately and specify exactly which earlier maps accompany each one.

---

<a id="12_paths/2_schedule::def::bounds"></a>`def::bounds` << [12_paths/1_model::def::blocks](1_model.md#12_paths/1_model::def::blocks), [8_chart/13_tuples::def::pointer](../8_chart/13_tuples.md#8_chart/13_tuples::def::pointer)

**Definition (Upper nodes at an address).**
Write $\gamma\le_t\beta$ for physical ancestry, allowing equality. The path through $\beta$ always means the finite path from the root **ending at** $\beta$. Thus an entrance on this path ends at a child $\delta\le_t\beta$. Use $u\preceq v$ for component ancestry. With the terminals of [records](1_model.md#12_paths/1_model::lem::records) put

$$
      B_\beta=D_{b_\beta},\qquad
      B^\beta_u=F_{u,v_\beta}(B_\beta)\qquad (u\preceq v_\beta).
$$

The first is the upper node at the last component of $\beta$. The others are its successive pointers to the component root.

Fix an absolute test length $l\ge2$ and common positive integers $R_0=O_A(M)$ and $w_0=O_A(w)$. Take $R_0$ to bound all original record ranks. Take $w_0$ to bound $r(D_r)-r(B_\beta)$ for all fresh record terminals at their block $\beta$, possible by [increment](1_model.md#12_paths/1_model::lem::increment). Use the parameters

$$
            t=l w_0,\qquad
            R_0\ge t,\qquad R=3(l+1)R_0 .
$$

Increase $R_0$ by a fixed factor if necessary. All these ranks are in $G_0$. We retain the original formal rank cap $R$. The quantity $t$ bounds the rank differences in the augmented tests and in the intervals inherited by children. At a correction root the allowed parents at one node will fit in rank difference $\max\{t,w_0+2\}$. In particular $r(B_\gamma)+t\le R$ at every block. The dimension condition $\dim W\ge 100(R+1)+100$ holds by [margins](../11_return/1_sizes.md#11_return/1_sizes::lem::margins).

---

<a id="12_paths/2_schedule::lem::nested"></a>`lem::nested` << [def::bounds](#12_paths/2_schedule::def::bounds), [12_paths/1_model::def::entrance](1_model.md#12_paths/1_model::def::entrance)

**Lemma (Transport and nesting).**
For $a\in\mathcal A$ the upper node $B^\beta_u$ is carried to $B^{a\beta}_{au}$ by conjugation by $a_u$. For $\gamma\le_t\beta$ and $u\preceq v_\gamma$ we have

$$
               B^\beta_u\le B^\gamma_u .
$$

If $\delta$ is the child of $\gamma$ on this path, then also $B^\beta_{v_\gamma}\le B_\delta$.

**Proof.**

At the last component use the point transport of [blocks](1_model.md#12_paths/1_model::def::blocks) and equivariance of terminals. Transport of pointers is [predecessor](../8_chart/13_tuples.md#8_chart/13_tuples::lem::predecessor). For nesting, $B_\beta\le B_\gamma$ by [records](1_model.md#12_paths/1_model::lem::records). Every ratio group used on the way back to $v_\gamma$ fixes the earlier bare address by [blocks](1_model.md#12_paths/1_model::def::blocks), hence normalizes its terminal by equivariance. Thus the corresponding pointers fix $B_\gamma$. Use monotonicity first up to $v_\gamma$ and then to $u$.

The same proof with $B_\delta$ works up to $v_\gamma$ since at a change of component the ratio group fixes the entering address itself. When the component stays the same, just use nesting at $\delta$. $\blacksquare$

---

<a id="12_paths/2_schedule::def::birth"></a>`def::birth` << [def::bounds](#12_paths/2_schedule::def::bounds), [12_paths/1_model::def::readout](1_model.md#12_paths/1_model::def::readout), [8_chart/12_maps::def::whole_map](../8_chart/12_maps.md#8_chart/12_maps::def::whole_map)

**Definition (Occurrences and prerequisites).**
At $\beta$ start with all $(v_\beta,D_r)$ for fresh readings, including the designated keys for next addresses. Close this list under both steps

$$
 \begin{array}{ll}
     (v,D)\longmapsto(v,E) & D<E\le B^\beta_v,\\
     (v,D)\longmapsto(u,F_e(D)) & e:u\to v .
 \end{array}
$$

Call the resulting set $Z_\beta$. Keep one occurrence $y=(\beta,v,D)$ for each key in this set. Its birth block is $\beta$. The same pair at another block has a distinct occurrence. At a fixed occurrence use grade

$$
             r(D)-r(B^\beta_v)+\operatorname{depth}(v).
$$

The prerequisites of $y$ are the transitive closure of the following moves.

* Take either step in the displayed closure within this block.
* Include every occurrence $(\gamma,v,E)$ with $\gamma<_t\beta$ and $D\le E$, allowing equality of nodes.
* Take the designated key at the parent for any entrance on the path through $\beta$.

Prerequisites always refer to the uncut system. The variables are the whole maps at occurrences with their targets in the image blocks, the target of each block even when it has no keys, and one value in $N_i$ for each initial output position $i$ at the root. In particular on a path with two occurrences of $(v,D)$, the second has the first among its prerequisites. Their equality will follow from the test at the second.

---

<a id="12_paths/2_schedule::lem::separation"></a>`lem::separation` << [def::birth](#12_paths/2_schedule::def::birth), [def::bounds](#12_paths/2_schedule::def::bounds), [12_paths/1_model::def::entrance](1_model.md#12_paths/1_model::def::entrance)

**Lemma (Grades, containment and size).**
All occurrences and prerequisite lists are transported by $\mathcal A$. For $y=(\beta,v,D)$ we have the following properties.

1. We have $v\preceq v_\beta$, $D\le B^\beta_v$ and $0\le r(D)-r(B^\beta_v)\le w_0$. All grades lie between $0$ and $w_0+j$. Prerequisites occur in earlier blocks on the path or at strictly smaller grades of the current block.
2. Each $L_e$ on the component path from $v$ to $v_\beta$ normalizes $D$. The node of every prerequisite in component $v$ contains $D$.
3. There is a fresh terminal $D_r$ at $\beta$ contained in $D$ and in the nodes of all its prerequisites. The bound applies for each starting terminal from which this occurrence was reached. Including the occurrence itself, the list has size at most

   $$
    \begin{aligned}
       N_*&=(d_*+1)(j+1)(1+h_*),\\
       \log(2+N_*)&=O_A\big((1+M)^2 z+\log(2+j+d_*)\big),
    \end{aligned}
   $$

   where $h_*$ is the ancestor bound of [ancestor_bound](../8_chart/19_intervals.md#8_chart/19_intervals::lem::ancestor_bound).

**Proof.**

Transport follows from [records](1_model.md#12_paths/1_model::lem::records), [nested](#12_paths/2_schedule::lem::nested) and the pointer formula of [predecessor](../8_chart/13_tuples.md#8_chart/13_tuples::lem::predecessor). In particular a comparison with an older occurrence in the same component uses the same conjugating element at both blocks.

1. **Order.** Start with [increment](1_model.md#12_paths/1_model::lem::increment). Within the interval an enlargement strictly decreases the rank by [rank_drop](../8_chart/9_nodes.md#8_chart/9_nodes::lem::rank_drop). At an upward pointer apply [predecessor](../8_chart/13_tuples.md#8_chart/13_tuples::lem::predecessor) to both the node and its bound. The rank difference cannot increase and the depth falls by one. The remaining moves to prerequisites always pass to a strictly earlier block. These facts prove all the grade assertions.
2. **A fixed component.** Each pointer introduces normalization by its ratio group. This and all earlier normalizations pass to enlargements by [predecessor](../8_chart/13_tuples.md#8_chart/13_tuples::lem::predecessor). This proves the assertion about $D$.

   Follow a sequence of prerequisite moves from $y$. Whenever it reaches $(\gamma,u,E)$ with $v\preceq u$, we claim that $D\le F_{vu}(E)$. This holds initially. An enlargement within a block or at an earlier block preserves it by monotonicity. The upward pointer step preserves it by composition as long as the component remains at or below $v$.

   A move to an entering address can start again in a deeper component. For an entrance from $\alpha$ to $\delta$ its key is $(\alpha,v_\alpha,B_\delta)$. If $v\preceq v_\alpha$, then by [nested](#12_paths/2_schedule::lem::nested)

   $$
                  D\le B^\beta_v
                            \le F_{v,v_\alpha}(B_\delta).
   $$

   This establishes the claim anew at every such move. All other moves stay in the same component or go up. In particular the claim at $u=v$ gives $D\le E$.
3. **One starting terminal.** Each occurrence is constructed from a fresh terminal $D_r$. The two steps of the closure preserve containment of $D_r$. So does a move to an earlier occurrence above the current node. Any entering address on this or a shorter physical path contains $B_\beta$ on the level of nodes by [records](1_model.md#12_paths/1_model::lem::records), and $D_r\le B_\beta$. This proves the containment after any number of moves.

   There are at most $d_*+1$ older or current blocks and $j+1$ components on their paths. Each block and component uses each node at most once. The number of nodes containing $D_r$ is at most $1+h_*$. Apply [ancestor_bound](../8_chart/19_intervals.md#8_chart/19_intervals::lem::ancestor_bound) with $R=O_A(M)$ for the logarithm. $\blacksquare$

---

<a id="12_paths/2_schedule::def::motion"></a>`def::motion` << [def::birth](#12_paths/2_schedule::def::birth), [8_chart/13_tuples::def::tree](../8_chart/13_tuples.md#8_chart/13_tuples::def::tree), [8_chart/13_tuples::def::loop](../8_chart/13_tuples.md#8_chart/13_tuples::def::loop)

**Definition (Actions fixing the earlier maps).**
For $y=(\beta,v,D)$ put

$$
 \begin{aligned}
  T_y&=\{t\in\mathcal T:t\beta=\beta,\
              t\text{ has identity whole maps at every prerequisite of }y\},\\
  O_y&=T_y y .
 \end{aligned}
$$

This is a subgroup by [composition](../8_chart/12_maps.md#8_chart/12_maps::lem::composition), since it fixes the block path and each prerequisite. It does not impose a zero initial output. We use the orbit $O_y$ in the actual occurrence set. Define $V(O_y)$ to be the permutation group induced by $T_y$ on that set $O_y$.

Let $J_y$ be the intersection of the underlying nodes of **all** prerequisites in component $v$, taking $G_0$ for the empty intersection. By [separation](#12_paths/2_schedule::lem::separation), $D\le J_y$. With $U=K_0$ at the root component and $U=L_e$ at a component with incoming edge $e$, put

$$
             W_y=W_D(U;J_y)
                  =(U\cap J_y\cap N_{G_0}(D))/(U\cap D).
$$

We keep these groups from the uncut system through all restrictions of the source. The group $V(O_y)$ controls where the members move. The group $W_y$ controls differences of maps at $y$ once its destination is known.

---

<a id="12_paths/2_schedule::lem::orbits"></a>`lem::orbits` << [def::motion](#12_paths/2_schedule::def::motion), [8_chart/12_maps::def::movement](../8_chart/12_maps.md#8_chart/12_maps::def::movement), [8_chart/13_tuples::def::transports](../8_chart/13_tuples.md#8_chart/13_tuples::def::transports)

**Lemma (The movement orbits).**
The following properties hold in each block and grade.

1. The sets $O_y$ partition the occurrences. Members of a set have the same prerequisites entry by entry, the same block and component, the same ordinary mark, and the same group $T_y$. All orbits, their permutation groups and the groups $W_y$ transport under $\mathcal A$.
2. With upper node $B^\beta_v$, $O_y$ identifies on its nodes with a subset of $O_D$ in [movement](../8_chart/12_maps.md#8_chart/12_maps::def::movement). The group $V(O_y)$ embeds as a subgroup of the elementary abelian $V_D$ and acts regularly. For a true transport with specified scalar and target block and component, the whole map at any one member determines the induced bijection on $O_y$.

**Proof.**

1. **Common prerequisites.** By [separation](#12_paths/2_schedule::lem::separation) and normality of $\mathcal T$ in $\mathcal A$ we have $aT_ya^{-1}=T_{ay}$. If $y'=t y$ with $t\in T_y$, every prerequisite of $y$ is taken to itself, so $y'$ has precisely these prerequisites. It is in the same block, component and grade. Thus $T_{y'}=T_y$ and $O_{y'}=O_y$. This gives a partition, and $t_v\in C\le P_0$ leaves the mark unchanged.

   The action on permutation groups is conjugation of the induced permutations. The intersection $J_y$ is carried by the conjugation in component $v$, since all its defining occurrences are in this same component. Apply [loop_action](../8_chart/13_tuples.md#8_chart/13_tuples::lem::loop_action) for $W_y$.

2. **The interval action.** Each $t\in T_y$ has $t_v\in P_0$ normalizing $B^\beta_v$ by [nested](#12_paths/2_schedule::lem::nested). It belongs to each $D<E\le B^\beta_v$, by the same-component prerequisites in the block. Thus $t_v\in Q_D$ for this interval. By [orbit](../8_chart/12_maps.md#8_chart/12_maps::lem::orbit) the induced action is by translations. Its image in $V_D$ acts regularly on the orbit of $D$ under that image. In particular the image is identified faithfully with $V(O_y)$. This includes the singleton case $D=B^\beta_v$.

   For any specified scalar, changing the representative at $D$ with the same whole class multiplies it on the right by a member of $P_0\cap D$, which fixes all the nodes in $O_D$ by [induced_map](../8_chart/12_maps.md#8_chart/12_maps::lem::induced_map). The same holds on $O_y$. The target tags are given, so the resulting bijection of occurrences is determined. $\blacksquare$

---

<a id="12_paths/2_schedule::rem::actual"></a>`rem::actual` << [def::motion](#12_paths/2_schedule::def::motion)

**Remark (Why the orbit is taken in the tuple group).**
The whole interval action only bounds the permutations. An element of $Q_D$ need not preserve the earlier maps in the same component outside this interval. The subgroup $T_y$ fixes the earlier maps required in the comparison. Its orbit is already present since the uncut list at $\beta$ is transported by every passing tuple fixing $\beta$. There is no further addition of keys when passing from a member to its movement orbit.

---

<a id="12_paths/2_schedule::def::lists"></a>`def::lists` << [def::birth](#12_paths/2_schedule::def::birth), [12_paths/1_model::def::entrance](1_model.md#12_paths/1_model::def::entrance)

**Definition (Tests at an endpoint).**
For a physical endpoint $\gamma$ choose an ordered list of at most $l$ principal entries. An entry may be any initial output position or any variable for a key born on the path through $\gamma$. The empty list is included. Its augmentation consists of

1. the principal entries and all prerequisites of their keys, using their birth occurrences,
2. all blocks on the path to $\gamma$, the designated keys reading their entering bare addresses, and every prerequisite of those keys.

A test requires **one** $g\in\mathcal T$ realizing the assignment on the entire augmentation, including target blocks, whole maps with their targets and the selected translations $d(g_0)_i$. Take every such list at every endpoint. In particular a list having no principal variable born at the endpoint is tested there too. All appearances of one variable in all tests use its one assigned value.

A witness on the uncut system is an assignment passing these tests. A subset of blocks and variables will be used only if it contains the path of each of its blocks, the entering address keys for that path, and the prerequisites and birth block of each of its keys. There a witness uses every retained endpoint and every list of retained variables permitted there. The targets of a witness always lie in the original system. No requirement that they survive a source restriction is made.

---

<a id="12_paths/2_schedule::lem::cost"></a>`lem::cost` << [def::lists](#12_paths/2_schedule::def::lists), [8_chart/20_correction::def::allowance](../8_chart/20_correction.md#8_chart/20_correction::def::allowance)

**Lemma (One short interval per test).**
For every test at $\gamma$ there is a node $Z$ below all the nodes read on the augmentation with

$$
            Z\le B_\gamma,\qquad r(Z)-r(B_\gamma)\le l w_0\le t.
$$

In particular the readings form a permitted test of [allowance](../8_chart/20_correction.md#8_chart/20_correction::def::allowance) when placed on a block path ending at $\gamma$ with this upper bound. A tuple giving the maps at $Z$ in every component gives all the requested restrictions. For fixed block labels the entering address images give the path of block targets.

**Proof.**

For each principal key with birth block $\delta_i$ choose a fresh terminal $D_i$ at its birth contained in its node and in all its prerequisite nodes, by [separation](#12_paths/2_schedule::lem::separation). There are at most $l$ such choices. By [increment](1_model.md#12_paths/1_model::lem::increment) and [nested](#12_paths/2_schedule::lem::nested),

$$
       D_i,B_\gamma\le B_{\delta_i},\qquad
       r(D_i)-r(B_{\delta_i})\le w_0.
$$

By [meet](../8_chart/19_intervals.md#8_chart/19_intervals::lem::meet) the node $Z_i=D_i\wedge B_\gamma$ exists and $r(Z_i)-r(B_\gamma)\le w_0$, since $r(B_\gamma)+w_0\le R$. Apply the same lemma to the $Z_i$ below $B_\gamma$. Their meet $Z$ exists and satisfies the claimed bound since $r(B_\gamma)+l w_0\le R$ by [bounds](#12_paths/2_schedule::def::bounds). In the absence of principal keys take $Z=B_\gamma$.

For all the entering keys and their prerequisites use $B_\gamma$ itself. Each such key starts at its own bare address terminal, which contains $B_\gamma$ by [records](1_model.md#12_paths/1_model::lem::records). Its prerequisites contain the same starting terminal by [separation](#12_paths/2_schedule::lem::separation). Thus all the indicated nodes contain $Z$.

Whole maps restrict by [composition](../8_chart/12_maps.md#8_chart/12_maps::lem::composition). The address at its designated component is a bare reading of that restriction, and [blocks](1_model.md#12_paths/1_model::def::blocks) gives the child target at every step. The initial positions separately require the values of $d$ in the test. $\blacksquare$

---

<a id="12_paths/2_schedule::lem::injection"></a>`lem::injection` << [def::lists](#12_paths/2_schedule::def::lists)

**Lemma (Local injectivity).**
A witness on any retained system as above maps blocks injectively to a rooted subtree, preserving and reflecting ancestry. It is injective on the set of key occurrences. On any of its tests the augmentation maps onto the augmentation of the image list in the uncut system. The latter statement refers only to the named operands of that test.

**Proof.**

The empty test sends each path to an actual path. For distinct children of a retained parent, take their two designated address keys as principal entries in a test at that parent. A true tuple there sends the two children to their prescribed destinations, since the parent destination, bare images and fixed labels determine them. They are distinct. This applies to equal bare points with differing labels as well. Ancestry in both directions follows by taking the first split of two paths, with lengths preserved.
For two keys born at one block use their pair test and the bijection on these occurrences given by a true tuple. For keys with different births use the injectivity on blocks. Initial positions are fixed. Finally every augmentation has a true representative, and these representatives and their inverses preserve the prerequisite, address, birth and path rules by [separation](#12_paths/2_schedule::lem::separation). This proves the last assertion. $\blacksquare$

---

<a id="12_paths/2_schedule::def::recovery"></a>`def::recovery` << [def::lists](#12_paths/2_schedule::def::lists)

**Definition (Recognition at the root).**
The recognition condition on the physical presentation is that the joint initial output of **every witness on the uncut system** belongs to $d(K_0)$. It suffices to recognize a true original map with this output in the full shared kernel, together with membership of the output in its designated invariant summand, if that intersection is $d(K_0)$. A witness need not be induced on all its maps by a single passing tuple.

---

<a id="12_paths/2_schedule::lem::root"></a>`lem::root` << [def::recovery](#12_paths/2_schedule::def::recovery)

**Lemma (The initial image).**
Under the recognition condition the set of initial outputs of witnesses on the uncut system is $d(K_0)$. Its zero-prescription version for any later stage concerns only the earlier prescribed positions then retained.

**Proof.**

The inclusion needed in the reverse direction follows by extending any root value $g_0\in K_0$ to a passing tuple by [tuple_group](../8_chart/13_tuples.md#8_chart/13_tuples::lem::tuple_group). Its assignment is a witness. The last assertion is the definition of a test on a retained system. $\blacksquare$
