---
namespace: 8_chart/20_correction
imports:
  - 11_boundaries.md
  - 12_maps.md
  - 13_tuples.md
  - 17_gauge.md
  - 18_free.md
  - 19_intervals.md
  - 9_nodes.md
---

# Correction along two chains of nodes

We give a version of the simultaneous correction argument of [HJ](../references.md#references::ref::HJ) adapted to paths. At the point of a correction two chains will describe the upper nodes needed by the earlier readings. One comes from the earlier addresses and the other from the pointers in the component tree. Below this point the upper node can change with each new address.

The essential estimate is on the parents used **at one node**. They may come from many positions on the two chains. We will put them all in a single interval of small rank difference. In deeper blocks one can keep the old words on the intersection of two such intervals of nodes and extend the others independently in each branch.

---

<a id="8_chart/20_correction::def::allowance"></a>`def::allowance` << [8_chart/9_nodes::def::rank](9_nodes.md#8_chart/9_nodes::def::rank), [8_chart/13_tuples::def::tree](13_tuples.md#8_chart/13_tuples::def::tree), [8_chart/12_maps::def::whole_map](12_maps.md#8_chart/12_maps::def::whole_map)

**Definition (Blocks and their readings).**
Use a finite $p$-cover over $\operatorname{SL}_n(q)$ with its formal chart of cap $R$, where $n\ge100(R+1)+100$. Fix the component tree and its passing group $\mathcal T$ as in [tree](13_tuples.md#8_chart/13_tuples::def::tree), with height at most $j$. Take positive integers $w_0,t$ with $2w_0\le t$. The following data specify the maps to be assigned.

1. A second finite rooted tree has blocks $\delta$, root $\beta$, and one node $B_\delta$ per block. Require $r(B_\delta)+w_0\le R$. For each child $\eta$ of $\delta$ require

   $$
          B_\eta\le B_\delta,\qquad
          r(B_\eta)-r(B_\delta)\le w_0 .
   $$

2. At the root take two increasing chains of nodes starting at $B_\beta$. Call the joins of one node from each chain **centers**. Refine the two chains by inserting parent steps first, retaining all the old members. This may add centers. Only joins of pairs, one from each refined chain, are used.
3. At each block there are occurrences, each labeled by a component $u$ and a node $E$. Distinct occurrences may have the same label. For every occurrence at $\delta$ require some node $C_0$ such that

   $$
        B_\delta\le C_0,\qquad E\le C_0,\qquad
        r(E)-r(C_0)\le w_0 .
   $$

   At $\delta=\beta$ require that $C_0$ be a center. At later blocks it can be arbitrary. The reading is a whole map at $E$ in component $u$.

A test at $\eta$ may use any occurrences on the path from $\beta$ through $\eta$ for which there is a node $Z$ below all their nodes with

$$
              Z\le B_\eta,\qquad r(Z)-r(B_\eta)\le t.
$$

One passing tuple must represent all those readings. The assignment to each occurrence is made once for the entire tree. In an application the root can carry readings already made along a path leading to the correction.

---

<a id="8_chart/20_correction::def::cutoff"></a>`def::cutoff` << [def::allowance](#8_chart/20_correction::def::allowance), [8_chart/17_gauge::def::parameters](17_gauge.md#8_chart/17_gauge::def::parameters), [8_chart/17_gauge::def::stage](17_gauge.md#8_chart/17_gauge::def::stage)

**Definition (The derived cutoff).**
Put $t_+=\max\{t,2(w_0+1)\}$. Use $m,\tau,\eta,\ell,b$ from [parameters](17_gauge.md#8_chart/17_gauge::def::parameters) and [stage](17_gauge.md#8_chart/17_gauge::def::stage) for $R,j,t_+,q$. The numerical parameter $\eta$ there is unrelated to a block. Put

$$
 \begin{aligned}
      \rho&=\lceil\log(1+j(2R+1))\rceil,& c_q&=1+\rho+b,\\
      c_q&=O\left((R+1)
             \big((t+1)\log(2q)+\log(2+R+j)\big)\right).
 \end{aligned}
$$

The first step ensures zero output or passage of an incoming edge by [extend_identity](13_tuples.md#8_chart/13_tuples::lem::extend_identity). We allow $\rho$ derived steps for the entire component tree by [root_lift](13_tuples.md#8_chart/13_tuples::lem::root_lift) and $b$ for descent. The latter bound uses the absolute cap in the number of stages and the local difference $t_+\le t+2$ for the size and height of each parent list.

---

<a id="8_chart/20_correction::lem::centers"></a>`lem::centers` << [def::allowance](#8_chart/20_correction::def::allowance), [def::cutoff](#8_chart/20_correction::def::cutoff), [8_chart/18_free::def::edges](18_free.md#8_chart/18_free::def::edges)

**Lemma (Which edges suffice at the root).**
Put $\delta_X(A)=r(X)-r(X\vee A)$. Define $H_X$ as the join of $X$ with the following nodes.

- Include $B_\beta$ if $\delta_X(B_\beta)\le t$.
- Include each member $A$ of either refined chain with $\delta_X(A)\le w_0+1$.

Allow all parent edges from $X$ to nodes below or equal to $H_X$. Use $t_+$ of [cutoff](#8_chart/20_correction::def::cutoff) as the length bound in [edges](18_free.md#8_chart/18_free::def::edges).

Write

$$
            I(B)=\{X\le B:r(X)-r(B)\le t\}.
$$

1. The allowed edges on the whole chart satisfy [edges](18_free.md#8_chart/18_free::def::edges). They include all internal parent edges of $I(B_\beta)$. For any $B$, the internal parent edges of $I(B)$ form a system satisfying those same two conditions on $I(B)$.
2. For every root occurrence at $E$, each $Z\in I(B_\beta)$ with $Z\le E$ has an allowed path to $E$.

**Proof.**

1. **The upper node.** By [modular](19_intervals.md#8_chart/19_intervals::cor::modular), $\delta_X(A)$ is nonincreasing in $X$. Thus $H_X$ is increasing in $X$ in the weak sense. If no chain member is included by the second rule, the first gives a drop of at most $t$. Otherwise the two largest included chain members, one from each chain, suffice since both chains start at $B_\beta$. The total drop is at most $2(w_0+1)$ by applying the same inequality to the second join. In either case $r(X)-r(H_X)\le t_+$.

   For distinct allowed parents $Y,Y'$ of $X$ we have $Y\vee Y'\le H_X\le H_Y,H_{Y'}$. Both required edges are parent edges by [exchange](11_boundaries.md#8_chart/11_boundaries::lem::exchange) and both are allowed. On $I(B_\beta)$ the first rule includes all internal parent edges. In any $I(B)$ the constant upper node $B$ gives the same two properties since the join of two internal parents stays in $I(B)$ and $t\le t_+$.

2. **A path to each reading.** Write $C_0=A_1\vee A_2$ for the center of the occurrence with $A_i$ in chain $i$. Suppose $Z\le X<E$. We show $E\wedge H_X>X$, which gives an allowed parent below or equal to $E$. The meet exists by [meet](19_intervals.md#8_chart/19_intervals::lem::meet) since $X$ lies below both nodes.

   Otherwise $E\wedge H_X=X$. For any $A\le C_0$ with $A\le H_X$ we then have $E\wedge(X\vee A)=X$. By [modular](19_intervals.md#8_chart/19_intervals::cor::modular),

   $$
      \delta_X(A)=r(E)-r(E\vee A)\le r(E)-r(C_0)\le w_0 .
   $$

   Start at $B_\beta$, which lies in $H_X$ by the first rule since $Z\in I(B_\beta)$ and $Z\le X$. Going up either chain as far as $A_i$, each next member raises $\delta_X$ by at most one by [exchange](11_boundaries.md#8_chart/11_boundaries::lem::exchange). Hence it too lies in $H_X$ by the second rule. This gives $E\le C_0\le H_X$, a contradiction. Repeating the allowed step reaches $E$. $\blacksquare$

---

<a id="8_chart/20_correction::lem::inheritance"></a>`lem::inheritance` << [def::allowance](#8_chart/20_correction::def::allowance), [def::cutoff](#8_chart/20_correction::def::cutoff), [8_chart/13_tuples::def::subtree](13_tuples.md#8_chart/13_tuples::def::subtree), [8_chart/18_free::def::edges](18_free.md#8_chart/18_free::def::edges)

**Lemma (Continuing a table of words).**
Fix a component $v$ with its subtree group $\mathcal T_v$ and a single free surjection $\theta:\mathcal F\to\mathcal T_v$. For a word $w$ write $g(w)\in\mathcal T$ for the extension by identities of $\theta(w)$. Denote full preimages by tildes as in [descent](18_free.md#8_chart/18_free::lem::descent).

Suppose words $w_X$ on the original chart satisfy

$$
        w_Y^{-1}w_X\in\Psi_{\tau-r(X)}(\widetilde K_Y)
$$

along the allowed edges of [centers](#8_chart/20_correction::lem::centers). Use the map of $g(w_E)$ at each root occurrence labeled by $(u,E)$, in its component $u$.

These root readings extend to an assignment passing every test of [allowance](#8_chart/20_correction::def::allowance). The tuple for each test can have its entire root output zero and be the identity outside the subtree of $v$.

**Proof.**

1. **Inheritance at one child.** At block $\delta$ we keep words $w_X^\delta$ on $I(B_\delta)$ with the indicated congruences on all internal parent edges. Start with the given table restricted to $I(B_\beta)$ by [centers](#8_chart/20_correction::lem::centers). As in [descent](18_free.md#8_chart/18_free::lem::descent) the congruences hold along every upward path of internal edges. In particular if $X\le Y$ in this region, then for every component $u$,

   $$
        g(w_Y^\delta)_u^{-1}g(w_X^\delta)_u\in C\cap Y .
   $$

   Here $C$ is the normal subgroup used for whole maps. This follows by projecting $\widetilde K_Y$ and applying [extend_identity](13_tuples.md#8_chart/13_tuples::lem::extend_identity).

   At a child $\eta$ retain the parent's table on

   $$
                         I(B_\eta)\cap I(B_\delta).
   $$

   This intersection is upward closed in $I(B_\eta)$ since $B_\eta\le B_\delta$. Every internal edge there already satisfies the congruence. By [centers](#8_chart/20_correction::lem::centers) and [descent](18_free.md#8_chart/18_free::lem::descent), extend the words to all of $I(B_\eta)$, using the same free group, stages and bound $t_+$. Copying words on the intersection leaves their absolute ranks and hence their stages unchanged. Perform this construction for each child.

2. **A reading through any later block.** For an occurrence at $\gamma$ with label $(u,E)$ and a descendant block $\eta$, allowing $\eta=\gamma$, use

   $$
                            E_\eta=E\wedge B_\eta .
   $$

   The upper node $C_0$ at $\gamma$ contains $B_\eta\le B_\gamma$ and $E$. The existence and rank bound in [meet](19_intervals.md#8_chart/19_intervals::lem::meet) apply since

   $$
        r(B_\eta)+r(E)-r(C_0)\le r(B_\eta)+w_0\le R.
   $$

   Thus $r(E_\eta)-r(B_\eta)\le w_0$. For $\gamma\ne\beta$ assign the map of $g(w^\gamma_{E_\gamma})$ **at $E$** in component $u$. For $\gamma=\beta$ this rule gives the prescribed map too. Indeed there is an allowed path from $E_\beta$ to $E$ by [centers](#8_chart/20_correction::lem::centers), so multiplication of edge differences gives agreement at $E$.

   On passing from a block $\delta$ at or below $\gamma$ to its child $\eta$ we have

   $$
        E_\eta\le E_\delta,\qquad
        r(E_\eta)-r(B_\delta)\le 2w_0\le t .
   $$

   Hence the word at $E_\eta$ is inherited. In the parent table the path from $E_\eta$ to $E_\delta$ gives agreement at $E_\delta$, and therefore at $E$ by [composition](12_maps.md#8_chart/12_maps::lem::composition). It follows by induction that $g(w^\eta_{E_\eta})$ reads the originally assigned map at $E$.

3. **One tuple per test.** At endpoint $\eta$ choose the node $Z\in I(B_\eta)$ of the test. For every occurrence in it we have $Z\le E_\eta$. By the internal congruences and part 2, the single tuple $g(w_Z^\eta)$ gives all the requested whole maps. By [extend_identity](13_tuples.md#8_chart/13_tuples::lem::extend_identity) it has the required zero output and is the identity outside the subtree. The same argument applies to an empty test. $\blacksquare$

---

<a id="8_chart/20_correction::thm::correction"></a>`thm::correction` << [def::allowance](#8_chart/20_correction::def::allowance), [def::cutoff](#8_chart/20_correction::def::cutoff), [8_chart/13_tuples::def::loop](13_tuples.md#8_chart/13_tuples::def::loop)

**Theorem (Prescribing one class and protecting earlier maps).**
At the root of the block tree fix an occurrence labeled by $(v,\Delta)$. Use $U$ and an intersection $J$ at this key as in [loop](13_tuples.md#8_chart/13_tuples::def::loop). Specify any collection of protected root occurrences. Let $\mathcal Y$ be the upward closure in the full chart of their nodes from components in the subtree rooted at $v$. Suppose

$$
         E\ge\Delta,\quad E\in\mathcal Y
                     \quad\Longrightarrow\quad J\le E .
$$

For every $w\in W_\Delta(U;J)^{[c_q]}$ there is an assignment of whole maps to all occurrences with the following properties.

* At the selected occurrence it fixes the name and represents $w$.
* It is the identity at the protected occurrences and in all components outside the subtree at $v$.
* For each test of [allowance](#8_chart/20_correction::def::allowance), some passing tuple represents all its assigned maps and has entire initial output zero.

The assignment may depend on the protected collection and on $w$. The same cutoff works for all of them.

**Proof.**

If $w=1$ use identity maps. Otherwise $\Delta\notin\mathcal Y$, since $J\le\Delta$ would give a trivial quotient. Use $\mathcal T_v$ of [subtree](13_tuples.md#8_chart/13_tuples::def::subtree) with root subgroup $U^{[1]}$. Lift $w$ to $b_0\in B_\Delta(U;J)^{[c_q]}$ by surjectivity on derived groups. Since $\rho_v\le\rho$, by [root_lift](13_tuples.md#8_chart/13_tuples::lem::root_lift),

$$
          b_0\in \operatorname{pr}_v\bigl((K_J)^{[b]}\bigr).
$$

Choose a free epimorphism $\theta:\mathcal F\to\mathcal T_v$. As $\widetilde K_J$ maps onto $K_J$, choose $f\in(\widetilde K_J)^{[b]}$ whose image has component $b_0$ at $v$.

Prescribe the word $1$ on $\mathcal Y$ and $f$ on $\{D:D\ge\Delta\}\setminus\mathcal Y$. The union is upward closed. For two comparable prescribed nodes $D<E$ with different words the lower one has word $f$ and the upper one lies in the intersection $\mathcal Y\cap\{E:E\ge\Delta\}$. Thus $J\le E$. The required congruence follows from

$$
       f\in(\widetilde K_E)^{[b]}
            \le\Psi_\tau(\widetilde K_E)
            \le\Psi_{\tau-r(D)}(\widetilde K_E)
$$

by [stage](17_gauge.md#8_chart/17_gauge::lem::stage). Equal words need no check. Apply [descent](18_free.md#8_chart/18_free::lem::descent) on the edges of [centers](#8_chart/20_correction::lem::centers). The word at $\Delta$ is still $f$, and every protected root occurrence in the component subtree has word $1$. Reading the extended tuples gives the first two conclusions at the root by [extend_identity](13_tuples.md#8_chart/13_tuples::lem::extend_identity). Apply [inheritance](#8_chart/20_correction::lem::inheritance) for all later blocks and all tests. Each later individual reading is from a tuple extended by identities as well. $\blacksquare$
