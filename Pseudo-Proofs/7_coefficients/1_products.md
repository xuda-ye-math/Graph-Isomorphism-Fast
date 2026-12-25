---
namespace: 7_coefficients/1_products
imports:
  - ../1_basics/1_model.md
---

# Comparing a short list of classical factors

The intermediate factors in the constituent comparison of [HJ](../references.md#references::ref::HJ) share the characteristic of the coefficient space. A single further coordinate has bounded order. We refine the accounting for the comparison at named positions in [GI](../references.md#references::ref::GI). For a group acting on $\mathbb F_q^a$, its natural width $a\lceil\log q\rceil$ controls the size of vector lists. Enumerating the group costs a power of its **actual order**. Replacing that order by $q^{a^2}$ would lose the saving we need when $a\lceil\log q\rceil$ is of order $k$.

---

<a id="7_coefficients/1_products::def::labels"></a>`def::labels` << [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Definition (Listed matrix positions).**
Let $G_1,\ldots,G_s$ be individually listed subgroups of $\operatorname{GL}_{a_i}(q_i)$ with $a_i\ge 1$ and all $q_i$ powers of one prime $p$. Let $P$ be a solvable permutation group, possibly trivial. A group

$$
 H\le P\times\prod_{i=1}^s G_i
$$

is given by generators on the union of the permutation domain and the regular domains of the lists. Its elements are labels. A projective action on a vector space $V$ over a finite field $F$ of characteristic $p$ is given by invertible matrices on generators. The relations hold up to nonzero field scalars. A supplied unital $F$-algebra $B\le\operatorname{End}_F(V)$ commutes with those matrices.

For $v,w\in V$ seek all labels $g\in H$ with

$$
                   \rho(g)Bv=Bw,
$$

where $\rho(g)$ is any lift of the projective action. This is the cyclic-space problem. A correcting unit is a $c\in B^\times$ with $c\rho(g)v=w$. Changing the lift by a nonzero scalar leaves the comparison unchanged and only rescales the correcting unit.

To use the right actions of [Cyclic](../references.md#references::ref::Cyclic), transpose the vectors, matrices and algebra. Then $v^{\mathsf T}\rho(g)^{\mathsf T}c^{\mathsf T}=w^{\mathsf T}$ is the same correction on row vectors. The transposes give right actions of the opposite group, which we identify with the original group by inversion, including on the returned labels.

Write

$$
\begin{aligned}
 w_i&=a_i\lceil\log q_i\rceil,\qquad W=\sum_i w_i,\\
 r&=\max\bigl(\{3,\lceil\log(s+2)\rceil\}\cup\{w_i:1\le i\le s\}\bigr),\\
 e&=1+\max\bigl(\{0\}\cup\{\lceil\log |G_i|\rceil:1\le i\le s\}\bigr).
\end{aligned}
$$

Thus $r$ bounds an individual width and the log position count, $W$ is the total width, and $e$ bounds the log order of an individual group. Let $I$ majorize $16$, $p$ by value, the input lengths, the field degrees, permutation degrees and matrix dimensions. The prime dimension of $V$ means its dimension over $\mathbb F_p$.

---

<a id="7_coefficients/1_products::lem::maximum"></a>`lem::maximum` << [def::labels](#7_coefficients/1_products::def::labels)

**Lemma (Maximum listed order).**
The cyclic-space problem has a deterministic complete answer in bit time

$$
 I^{O(1)}\,2^{O(e+r\sqrt W+r^{7/8}W)}.
$$

One may request a correcting $B$-unit for a successful label.

**Proof.**

1. **Initial cases.** Test zero vectors directly. If $W=0$, use the solvable case of [Changes](../references.md#references::ref::Changes). When $r$ is absolutely bounded, enumerate the joint listed image, whose log order is at most $rW$. For each image use the solvable kernel after pulling the target back by the selected representative.
   Merge by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). We henceforth take $r$ sufficiently large. It satisfies $r\le W+3$.

2. **Recursion from the companion results.** We use [Trees](../references.md#references::ref::Trees) to remove batches of positions, and [Changes](../references.md#references::ref::Changes) when a comparison retains all its positions but the group has become more restricted. In these results an active position $i$ has two representations in characteristic $p$, each with central kernel,

   $$
    \psi_i:G_i\longrightarrow\operatorname{GL}_{a_i}(q_i),
    \qquad \eta_i:G_i\longrightarrow\operatorname{GL}_{n_i}(Q_i).
   $$

   The first representation gives the inherited width $w_i$. The second supplies the vectors and covectors used in frame tests. Initially both are the given inclusion. A passive position stays in every complementary comparison, with no further frame tests there. At entry only $P$ is passive. A group is small here if every nonabelian simple section has log order at most $\lceil r^{7/4}\rceil$.

   Take the constant frame parameter $t$ large enough that the contraction constant divided by $t$ in [Changes](../references.md#references::ref::Changes) is at most $1/2$. Start a tree at level $j=0$. There are three types of continuation.

   - A complementary comparison drops a batch of active positions and stays in the same tree.
   - At most one residual comparison leaves a given node with unchanged module and a restricted group. For every nontrivial perfect subgroup $Y$ of this residual group acting trivially at all passive positions the second representations satisfy the movement gap

     $$
       \sum_{i\ {\rm active}}
          \left(\dim[X_i,Y]+\operatorname{codim}_{X_i} X_i^Y\right)>4t .
     $$

     Here $X_i=\mathbb F_{Q_i}^{n_i}$ with action through $\eta_i$, and $[X_i,Y]$ is the span of the differences $yu-u$ on $X_i$. Dimensions in this sum use the respective matrix fields. This is the hypothesis allowing a change of group. Each comparison from the change starts a new tree at level $j+1$.
   - At a terminal node enumerate the remaining active image and compare on the passive part. After $J=\lceil\log r\rceil$ changes go directly to enumeration.

   In particular a sequence of residual comparisons cannot increase the depth of a single tree.

3. **Bounds at one level.** At level $j$ let $W_c$ be the total current inherited width, counting all accumulated passive matrix positions. Let $n_i,Q_i$ be the dimensions and field sizes for the active second representations. The level bounds of [Changes](../references.md#references::ref::Changes) apply at every node. In particular,

   $$
   \begin{aligned}
    W_c &\le W,\qquad \sum_{i\ {\rm active}} n_i^2\log Q_i\le 2^{-j}rW,\\
    z_c&:=\sum_{i\ {\rm active}}\log|\ker\psi_i|=O(W/\sqrt r),\\
    n_i\lceil\log Q_i\rceil &\le C_1 w_i,\qquad
    \log|G_i|\le C_1 n_i^2\log Q_i,\qquad
    \log\max_{g\in G_i}|g|\le C_1 w_i .
   \end{aligned}
   $$

   The last three inequalities hold at each **current active** position, with $w_i\le r$ and $C_1$ absolute. The total $W_c$ still counts the inherited widths of the passive matrix positions. The passive groups are small and each passive matrix position has log order $O(r^{7/8}w_i)$. These bounds apply to the full preimages during a change.
   Indeed the old passive projection is kept on its joint domains, the active labels are inflated to the paired covers in [Changes](../references.md#references::ref::Changes), and the module action is pulled back from the attained subgroup only. The hypotheses for the next step are the level bounds and, for a change, the gap obtained at the node.
   We may choose a common integer frame width bound $r_0=O(r)$ which also majorizes $t,3$ and $\lceil\log(s_c+2)\rceil$ for the current number $s_c$ of matrix positions. Indeed there are at most $W$ current matrix positions, $W\le sr$, and every second width is $O(r)$.

4. **Controlling a single list.** Each new active group is a product over a common simple quotient $T$,

   $$
    J_T\times_T\widetilde T .
   $$

   The image $J_T$ of the chosen component on an inherited simple summand has center contained in its commuting field, of log size at most the new width. The second model $\widetilde T$ has scalar kernel of log size at most $\log Q_i$. Also $T$ is a section of a preceding active group. This gives the bound

   $$
    \log |J_T\times_T\widetilde T|\le\log|T|+O(r).
   $$

   There is no accumulation of these center terms. Each nonabelian simple section of a new active group is a section of $T$, since a surjection from a subgroup to a nonabelian simple group kills its intersection with the central kernel. Inductively all such sections, including each $T$ at its introduction, are sections of single **initial** listed groups. Restrictions and deletions preserve this assertion.

   Thus $\log|T|\le e$, while every newly introduced $T$ has $\log|T|>\lceil r^{7/4}\rceil$. The displayed upper bound is $O(e)$ at every level. A new passive matrix list is an image of a subgroup at an old position, so it also satisfies the bound. This estimate is for the individual lists.

   The construction of the change of group has the same local improvement. In [Changes](../references.md#references::ref::Changes) the semisimple modules, large components, central kernels, individual and pair images and their lifts are computed on subgroups or sections of the supplied lists. Products of all active lists are kept by generators.
   For example the semisimple image is obtained by mapping the attained projection in $G_i$ to its simultaneous action on all composition factors of the first module. Even its full list has at most $|G_i|$ entries. The normal restriction at that position can be computed by testing these entries on the moving summand against the listed image of its large subgroup.
   The kernel imposing all these restrictions uses a disjoint union of local quotient actions. Testing two projections for a common simple diagonal uses at most $|G_i||G_{i'}|$ entries, including two projections from the same original position. The searches for classical models run in time polynomial in $|T|$ by the individual table theorem there, which tests only models with $Q^{n^2}\le |T|^{64}$.
   Forming a paired cover uses two individual lists. The field characteristics in all inherited and new models are $p$. Hence before the translates are enumerated this construction costs

   $$
    2^{O(e)}
   $$

   times a fixed polynomial in the current data. In particular the bound $2^{O(r^2)}$ obtained by replacing each group with the size bound for a full matrix group is unnecessary.

5. **Comparisons at a change.** Write $H_c$ for the group of the residual comparison and $m$ for the prime dimension of its module. By [Changes](../references.md#references::ref::Changes) we have a normal subgroup $H_0\triangleleft H_c$, an attained passive image $P'_0$, simple groups $T$ and maps

   $$
    H_0 \xrightarrow{\ \pi\ } P'_0\times\prod_T T
    \xleftarrow{\ \sigma\ } P'_0\times\prod_T (J_T\times_T\widetilde T)
   $$

   with both arrows onto. Each index $T$ denotes one factor occurrence in the new product, including when two factors are abstractly isomorphic. The index $[H_c:H_0]$ has log $O(W/\sqrt r)$. For some normal $p$-subgroup $D_0\le N_1=\ker\pi$ of $H_0$ one has

   $$
    N_1/D_0\le Z(H_0/D_0),\qquad
    \log|N_1/D_0|\le z_c+O(W/\sqrt r)=O(W/\sqrt r).
   $$

   The first arrow requires descent. For each translate of $H_0$ the hypotheses of [Cyclic](../references.md#references::ref::Cyclic) hold with central order $|N_1/D_0|$. Summing over the translates, the new comparisons on subgroups of the middle image have total prime dimension at most

   $$
                   [H_c:H_0]\,|N_1/D_0|^3 m
                   =2^{O(W/\sqrt r)}m .
   $$

   The overhead per translate is polynomial in that central order and the descriptions. In particular we do not enumerate $D_0$.

   The second arrow requires only inflation. Pull a comparison on a subgroup of the middle image back to its full preimage under $\sigma$. This keeps the same prime dimension and all correlations of the labels. Project the returned answer along $\sigma$ before restoring the labels through the descent.

6. **Cost in a tree.** Put $A_j$ equal to the sum of $1+\lceil\log |G_i|\rceil$ over the active positions at the tree entrance, and $e_j$ equal to their maximum. If there are none, perform the terminal passive comparison. Set $v=r_0(t+1)$ and take

   $$
    M_j=\max(1,2e_j,\lceil\sqrt{A_jv}\rceil).
   $$

   By the second representation bound, $A_j=O(2^{-j}rW)$. Consequently

   $$
    \begin{aligned}
    M_j+te_j+v&=O(e+r+2^{-j/2}r\sqrt W),\\
    v+A_jv/M_j&=O(r+2^{-j/2}r\sqrt W).
    \end{aligned}
   $$

   The first line uses $e_j=O(e)$ from part 4. It bounds the log cost outside the children and remaining comparisons, apart from a fixed polynomial in the current explicit data. At an enumeration terminal there are at most $2^{M_j}$ images. At level $J$ one can enumerate the full active image of log order $O(W)$. In either situation also enumerate the entire passive matrix image of log order $O(r^{7/8}W)$.
   Use solvable comparison on the remaining kernel and merge. No tree is started inside this enumeration.

7. **Total weight.** Give a node weight $m^2 2^{cW_c}$ with $c\ge 2C_1$, using the current prime dimension. To check [Trees](../references.md#references::ref::Trees), take active position weights $c_i=cw_i$ and take $c_0$ to be $c$ times the total passive width, constant within a tree. The required inequalities are

   $$
                   c_0\ge0,\qquad c_i\ge 2\log\max_{g\in G_i}|g|.
   $$

   These follow from the individual element-order bound. They involve the order of **one element**, even though the local enumeration uses the order of the whole group. The sum in a tree is at most its entry weight multiplied by $2^{O(v+A_jv/M_j)}$.
   At a change the sum of squared dimensions is bounded by the square of the sum. As inherited width cannot increase, the multiplier to the next level is at most $2^{O(W/\sqrt r)}$. The product of the tree and transition factors over all levels has logarithm at most

   $$
    O\left(Jr+r\sqrt W\sum_{j=0}^{J-1}2^{-j/2}+JW/\sqrt r\right)
    =O(r\sqrt W+W).
   $$

   We used $r\le W+3$ and $\log(2+r)=O(\sqrt r)$. Summing over the $J+1$ levels preserves this exponent. Thus both the node count and every current prime dimension are bounded by $m_0^2 2^{O(r\sqrt W+W)}$ for initial prime dimension $m_0>0$.

   Recompress generators on the disjoint current domains after every step. Store current fields by absolute bases and the algebra and matrices by their arrays, retaining lifts at the parent. The current regular domains have total size at most $W$ times the maximum list size. A local central splitting uses an extension of degree at most the square of the central order from the descent.
   These bounds give a direct fixed polynomial bound on the data at each node in the sizes already charged. Local polynomials are never composed along an entire recursion chain. Hence the node count times the largest local cost gives the stated time. Restore all lifts in the changes and compute the correcting unit in the original module by [Cyclic](../references.md#references::ref::Cyclic).
   Running the two homogeneous tests separately gives complete stabilizers even in case of failure. $\blacksquare$

---

<a id="7_coefficients/1_products::def::coordinates"></a>`def::coordinates` << [def::labels](#7_coefficients/1_products::def::labels), [1_basics/1_model::def::cover](../1_basics/1_model.md#1_basics/1_model::def::cover), [1_basics/1_model::def::scale](../1_basics/1_model.md#1_basics/1_model::def::scale)

**Definition (Coordinates at one affine leaf).**
Fix $A$ and a parameter $B\ge 2$. A given permutation cover $J$ has maps, with effective image a subgroup of

$$
   D\times\prod_{i=1}^s S_i .
$$

Here $s\le B$, and $D$ and each $S_i$ have log order at most $Ak^2/x$. The coordinate images can be traversed with lifts at polynomial cost per element in the description and the individual order. The $S_i$ have specified surjections $\widetilde S_i\to S_i$ from matrix groups in characteristic $p$ of natural widths $a_i\lceil\log q_i\rceil$ at most $Ak$ in the notation of [labels](#7_coefficients/1_products::def::labels).
Each $\widetilde S_i$ has log order $O_A(k^2/x)$ and is listable at polynomial cost in its order and the description. The extra factor $D$ can be arbitrary. One can omit it by taking $D=1$.

A supplied action through the joint image is genuine affine over $\mathbb F_p$ or projective linear over a finite extension. All coordinate labels, module data and action maps are specified on generators. An element acting trivially through the joint image must act trivially on the affine space or projectively as the identity in the projective problem.

---

<a id="7_coefficients/1_products::thm::product"></a>`thm::product` << [def::coordinates](#7_coefficients/1_products::def::coordinates), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Theorem (One extra factor).**
With these coordinates one can compare two affine points or two projective subspaces under an arbitrary supplied subcoset. The deterministic bit cost is

$$
 2^{O_A(k^2/x)} I^{O(1)}
$$

at a polynomial floor in $2+B+x$. Here $I$ bounds the explicit input and $p$ by value. The answer is complete on the actual permutation cover.

**Proof.**

Pull the target back by the coset representative and work in the specified subgroup of $J$. Enumerate its image in $D$ once, recording one lift per value. In each fiber pull back the target by the chosen lift. Let $H\le\prod_i S_i$ be the image of the kernel of the projection to $D$. On the regular matrix domains take the full inverse image under

$$
 \prod_i\widetilde S_i\longrightarrow\prod_i S_i .
$$

Use lifts for the generators and all individual kernels. This generates the full inverse image, since a word lifting a given joint image differs from any other lift by a tuple of kernel elements. Inflation of the action through $H$ preserves exactly the admissible maps over $H$. For example, equal projections at two factors remain constrained to be equal in the image even if their lifts have independent scalar kernels.

For an affine map $v\mapsto gv+d_g$, act on $(v,1)$ by the block matrix with top row $(g,d_g)$ and bottom row $(0,1)$. Equality of the two lines through these vectors is exact affine equality because the last coordinate stays one. For a subspace comparison check the ranks first. Stack a basis of a rank $a>0$ subspace in $a$ copies of the module and use the full matrix algebra on the copy index.
Its cyclic space is the direct sum of $a$ copies of the subspace. The rank-zero case imposes no condition. Both reductions give cyclic-space comparisons of polynomial dimension under the actual labels.

Use [maximum](#7_coefficients/1_products::lem::maximum) with $P=1$. We have $W=O_A(Bk)$ and $r=O_A(k)$ at the stated floor. The additional terms are bounded by

$$
 r\sqrt W+r^{7/8}W=O_A(\sqrt B\,k^{3/2}+B k^{15/8}).
$$

For instance $k\ge(2+B+x)^{16}$ suffices to absorb these terms. The regular domains have size $2^{O_A(k^2/x)}$ up to polynomial factors. The list and individual-kernel constructions cost a polynomial in this size. Multiplication by the number of extra-coordinate fibers keeps the same bound.
Project to the labels, pull back to the starting cover including its full joint kernel, restore the representatives and merge by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). The procedure on the two homogeneous inputs gives the requested groups in all cases. $\blacksquare$
