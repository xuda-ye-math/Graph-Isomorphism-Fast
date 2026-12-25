---
namespace: 6_literal/1_prefix
imports:
  - ../1_basics/1_model.md
  - ../3_interfaces/1_model.md
  - ../3_interfaces/4_products.md
  - ../3_interfaces/6_contracts.md
  - ../5_core/4_mixed.md
---

# Prefix products and central discrepancies

Suppose an allowed map must meet one condition at each leaf of a tree. Projecting the leaf solutions to the top would lose the requirement that all leaves use the same earlier path maps. The prefix construction of [HJ](../references.md#references::ref::HJ) first finds common top maps, forms the product of all lifts, and then enforces agreement one path level at a time.

This solves a local table directly when the table is insensitive to the whole shared-identity kernel of the envelope. When it is insensitive only to the true kernel, a subnormal intersection argument bounds the discrepancy by a nilpotent group. The central grades of this group give translation tests.

---

<a id="6_literal/1_prefix::def::fixed"></a>`def::fixed` << [3_interfaces/1_model::def::cut](../3_interfaces/1_model.md#3_interfaces/1_model::def::cut), [3_interfaces/1_model::def::reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading), [3_interfaces/6_contracts::def::comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison)

**Definition (Operations at prescribed addresses).**
Use the following fixed-address operations with a compact coordinate $C$ and actual additional retained actions.

* In the literal case use the prescribed-position operation of [comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison) with a medium second coordinate.
* In the generated case use [occupied](../5_core/4_mixed.md#5_core/4_mixed::thm::occupied) with a fine second coordinate and medium $C$.

Include intersection of two supplied cosets on one such domain. This follows from the position operation. Take two disjoint copies of the domain, allow the product of the two groups, and match corresponding letters across copies by a binary relation. Its preservation is equality of the two maps, also for two different specified cross-identifications.

The product of the compact coordinates has twice the log-order bound. The other coordinate is the disjoint product of two in the same section class. A relation of fixed arity is a two-color string on a retained set of tuples with its actual permutation action. Sequentially intersecting many cosets uses only the two copies at a time.

An alphabet of a linear reading represented by its whole-map preimage need not be a faithful alphabet of the linear quotient. In an intersection use both specified preimages on the same whole-map domain. Whenever the only extra domains at fixed addresses are stationary alphabets with their actual inherited maps, their disjoint actions are eligible as second coordinates. This includes a subgroup acting jointly on these alphabets and the previous second coordinate. The fixed addresses are prescribed before making this assertion.

---

<a id="6_literal/1_prefix::lem::narrow"></a>`lem::narrow` << [def::fixed](#6_literal/1_prefix::def::fixed), [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint), [3_interfaces/1_model::def::system](../3_interfaces/1_model.md#3_interfaces/1_model::def::system), [3_interfaces/1_model::def::roles](../3_interfaces/1_model.md#3_interfaces/1_model::def::roles)

**Lemma (Computing a narrowing).**
Let $V\le T$ be the currently computed true and envelope kernels at top identity. Take a transported family of whole observations on an active retained list. Include a specified bounded number of paths and endpoints per observation. Assume the action on their letters, positions and incidence at top identity has a common retained domain with the original whole-map interpretations.

The simultaneous conditions requiring each observation to be attained in $V$ can be imposed by the fixed-address operations and group operations. They preserve the entire true comparison. The same holds for a fixed finite tuple of observation modes and separately for each successive family.

**Proof.**

Project $T$ and $V$ to the indicated retained domain. Use the same letters for these images in the next computation. The image of $T$ is low at the kernel cut by [low](../3_interfaces/4_products.md#3_interfaces/4_products::lem::low). For observation position $i$ and prescribed destination $i'$ first require a move in $V$. If none exists, allow no maps. Otherwise use one such move $a$. In this proof write $T_{(i)},V_{(i)}$ for the subgroups fixing the position $i$ in the retained action. With $x_i$ the specified whole observation on $T_{(i)}$, put $N_i=\ker x_i$. The allowed maps for this move are precisely

$$
 \begin{aligned}
 \{t\in T:t i=i',\quad x_i(t)=x_i(av)
                \text{ for some }v\in V_{(i)}\}
   &=\{t:(av)^{-1}t\in N_i\text{ for some }v\in V_{(i)}\}\\
   &=a V_{(i)} N_i .
 \end{aligned}
$$

Here the equality uses the composition law at the transported position. This is a subgroup coset since $N_i\triangleleft T_{(i)}$. The tests compose because the observations compose. At a pair take $i$ to be the ordered pair and use the kernel on the whole pair. The same $v$ must realize both readings.

Use the position operation on the whole retained projection, with trivial compact projection if convenient. Pull the result back in full to the original $T$. At a nonidentity top use a true lift. Dividing by this lift reduces exactly to the identity-top tests since the true comparison carries the test system. Thus adjoining the true lifts over the attained top and the tested kernel gives the required maps. On the cross side use one attained true cross if present. Empty crosses need only the two self-comparisons.

The formula is also a literal test on the prescribed roles, with their own destination and whole maps. Further families can be imposed one after another without changing $V$. Only the active domains entering each call are used in the position operation. Old copies are carried by full preimages. $\blacksquare$

---

<a id="6_literal/1_prefix::def::prefix"></a>`def::prefix` << [3_interfaces/1_model::def::roles](../3_interfaces/1_model.md#3_interfaces/1_model::def::roles), [3_interfaces/1_model::def::system](../3_interfaces/1_model.md#3_interfaces/1_model::def::system), [3_interfaces/1_model::def::task](../3_interfaces/1_model.md#3_interfaces/1_model::def::task), [3_interfaces/4_products::def::child](../3_interfaces/4_products.md#3_interfaces/4_products::def::child)

**Definition (Prefix problem).**
At shared height $s$, take an index system of the following form.

* An index is read in order. A letter can be a root or higher label with given action, or the next child in one of the shared paths. When a whole earlier path must be followed, give its ancestors as earlier letters. Terminal flags distinguish completed indices from their strict extensions. At one prefix the next labels form a retained set and either move through the higher data or are children of one prescribed parent. Read each address consecutively from its root, using a sort tag before a mixed choice, and count lengths in this encoding. The list of indices itself need not be retained.
* The entering system supplies the two homogeneous sides and any cross. In that system the shared action $h$ carries the index system. For each index pair we have completed map tables of the actual corresponding child comparisons, with the stipulated exterior projections and full preimages. They use the same prescription on that index and its destination. Every dependence on another child is either through the designated common data or inside one joint child.
* The first problem asks for all reference maps whose **one** shared $h$ has a witness at every index, to the destination prescribed by $h$. The shared data consist first of the actual higher map, then of all designated paths of the reference through $s$. On the envelope these data must determine every component counted in $h$. Include prescribed extra shared coordinates in the higher map throughout the comparison wherever used. Pending local marks are outside $h$ until compared separately. These conventions apply to all uses below.
* A shorter comparison at height $a<s$ receives a reference and the actual product of available maps, with equality already imposed through $a$. Its query compares the next whole maps over each designated $a$-parent to those of the reference. The extra index is the one immediate sibling in the current prefix table. A stationary step is a local-map query. An affine step is a difference of shifts with common linear part.

The input for this reduction includes algorithms for these shorter comparisons giving exact answers. It also includes the fixed-address operations in [fixed](#6_literal/1_prefix::def::fixed). At internal prefix nodes use a literal reference. The one designated true reference carries its ordered point tests at the final node. In generated mode every entered reference is the actual group with no omission.

---

<a id="6_literal/1_prefix::lem::prefix"></a>`lem::prefix` << [def::prefix](#6_literal/1_prefix::def::prefix), [def::fixed](#6_literal/1_prefix::def::fixed), [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint), [3_interfaces/4_products::def::exterior](../3_interfaces/4_products.md#3_interfaces/4_products::def::exterior)

**Lemma (Projection of a common movement).**
The first problem of [prefix](#6_literal/1_prefix::def::prefix) reduces to its stated operations and shorter comparisons, with actual preimages. The reduction uses only immediate siblings as new moving qualifiers, including when an index is a long ordered word. At height zero no shorter comparison is needed.

**Proof.**

Process the prefix tree from the ends towards its root. At a leaf take the supplied complete maps. At each node compute the self and cross tables between the occurrences of this prefix. If a terminal is also a prefix use a distinct terminal child. A missing child is recorded by a blank distinct from all occupied types. The number of nodes is bounded by one plus the total input word length with terminal flags.

Fix a prefix pair. Prescribe its source and destination, using the actual preimage over the indicated positions. We arrange that the next sibling set is moved through the higher data.

* A label already moved by the top needs no change.
* At a prescribed stationary parent adjoin its **whole actual** map as a higher coordinate, using the original action on its alphabet. It is a stationary coordinate at this prescribed parent.
* At a prescribed affine parent the linear part is known from the top and the preceding path data. Prescribe one actual child and try its images, at most the retained alphabet size. Impose this pin on the reference and all children sharing that path before projecting. The image and the linear part determine all images by the affine formula. Use one source child, the indicated homogeneous stabilizers of that child and its candidate image, and the full coset for each successful branch. Union the completed answers by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). An empty child list needs no such choice.

At a prefix with earlier prescribed path steps, whole stationary maps used as coordinates are taken jointly. Earlier affine steps on this path already have a child image in the prefix. All these coordinates are determined by $h$. No factorial enumeration is required. When a child table returns, we retain its maps on the actual domains. A choice made only to move its immediate siblings has already been released by the union rule.

Project the completed child tables and the reference to this common higher action. Let $U_{jj'}$ be the image of the maps carrying the child at $j$ to the child at $j'$. A nonempty image is a coset in the higher maps sending $j$ to $j'$. Let $U_0$ be the corresponding higher image on the reference. The higher maps needed are precisely

$$
        \{g\in U_0:g\in U_{j,gj}\text{ for every }j\}.
$$

Intersect the entries with the reference action. The maps on the objects compose and invert by the original table laws and the common higher projection. Thus the position operation of [fixed](#6_literal/1_prefix::def::fixed) computes this set. Use [returned](../3_interfaces/4_products.md#3_interfaces/4_products::lem::returned) to form the group and cross of the product over this image. When the higher map is nonidentity on the sibling set the product carries a child to its prescribed destination. Its kernel at identity has separate fixed children.

Now suppose equality has been imposed through $a<s$. Use the actual reference ancestors, without making their auxiliary copies into new parents. At an occupied reference parent and sibling $j$, compare the next reference map with that of child $j$. For stationary alphabets this is the legal diagonal on the two whole maps at that parent. For affine alphabets the two maps have the form

$$
                v\longmapsto L v+t_0,\qquad v\longmapsto L v+t_j .
$$

The parent and the higher data are common, so $L$ is common. Their discrepancy $t_j-t_0$ transforms by the affine law with linear part $L$. It vanishes precisely when its scalar evaluations vanish on all covectors. A covector $\lambda$ at the source moves to $\lambda L^{-1}$ at the target.

More explicitly, let $\Delta(\sigma)=t_j(\sigma)-t_0(\sigma)$ at the chosen parent and sibling, with linear map $L_\sigma$. For a following map $\tau$ take the readings at their destinations. Then

$$
 \begin{aligned}
 \Delta(\tau\sigma)&=\Delta(\tau)+L_\tau\Delta(\sigma),\\
 (\lambda L_\sigma^{-1}L_\tau^{-1})\Delta(\tau\sigma)
       &=(\lambda L_\sigma^{-1}L_\tau^{-1})\Delta(\tau)+(\lambda L_\sigma^{-1})\Delta(\sigma).
 \end{aligned}
$$

Thus the scalar shift composes additively at the transported covector. The full covector alphabet has the same size as the original vector alphabet. Use the shorter queries on the attained product, for every sort of next step. They impose exactly equality through $a+1$. No particular child lift is frozen for this induction.

At $s$, every child has the same $h$. Over it the product formula of [independence](../3_interfaces/4_products.md#3_interfaces/4_products::lem::independence) gives precisely a reference lift and an independent witness for every child with that whole exterior, including all the child's earlier dependencies. The induction up the prefix tree now proves the assertion at its root. At the final merge the reference factor is the true one. Its own ordered conditions therefore act once. They were never copied to the other factors.

At a literal product retain the actual old relations on the copies and their incidence, the common higher maps and every achieved next-map equation. A prescribed affine child is imposed on the child, and equality of stationary maps on their actual alphabets. At top identity these are tests on the corresponding physical domains. The group of the product before any ordered tests is obtained with the literal reference by the same construction.

Upon imposing further local conditions, update this group's kernel by those conditions. Where the actual comparison has a smaller attained top, use its true lifts there and retain the tested identity kernel. Apply [narrow](#6_literal/1_prefix::lem::narrow) to each required new local observation. In particular we do not infer that a bare projection, after discarding its witnesses, is itself defined by bounded relations. The prescription and equations of a completed child remain conditions of its own witnessed system.

The only new movable index in each shorter query is the next sibling. The remainder of the prescribed prefix is already fixed as an ordered source and destination. Below a completed child the fiber description of [suffix](../3_interfaces/4_products.md#3_interfaces/4_products::lem::suffix) applies. At $s=0$ the product over the higher image already gives the common movement. $\blacksquare$

---

<a id="6_literal/1_prefix::cor::blind"></a>`cor::blind` << [def::prefix](#6_literal/1_prefix::def::prefix), [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint), [3_interfaces/1_model::def::reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading)

**Corollary (Lifting an invisible table).**
Call a subgroup **invisible** to a table if multiplying an entry on the left by its image at the destination leaves that entry unchanged as a set. Use $h$ as in the prefix problem, determined on the envelope by the higher movement and the indicated paths. Suppose the table on the narrowed whole readings is legal and $B=\ker h$ in the literal envelope is invisible to it. Then it can be imposed on the true comparison by [prefix](#6_literal/1_prefix::lem::prefix). The same holds at a bounded tuple of roles, with its **simultaneous** $B$-image.

**Proof.**

At a fixed index alignment intersect the actual projected envelope coset with the legal maps by [fixed](#6_literal/1_prefix::def::fixed). Use its entire preimage as the leaf answer. At common $h$ any two lifts in the envelope differ by an element of the destination $B$. Hence one successful leaf witness implies the reference passes that leaf. Conversely a true reference passing the table is itself a witness at each leaf. This proves both directions and the full preimage rule. A tuple uses the concatenation of the indicated paths as its index and one actual tuple table. $\blacksquare$

---

<a id="6_literal/1_prefix::lem::clifford"></a>`lem::clifford` << [1_basics/1_model::def::sections](../1_basics/1_model.md#1_basics/1_model::def::sections)

**Lemma (Restriction and subnormal induction).**
Let $N$ be subnormal in a finite group $H$ and use any coefficient field.

1. Restriction of a simple $H$-module to $N$ is semisimple. For one normal step its simple types are conjugate.
2. Every simple constituent of $\operatorname{Ind}_N^H 1$ has an $N$-fixed vector different from zero.

**Proof.**

1. **A normal step.**
   For $N\triangleleft H$ choose a simple $N$-submodule in the restriction. All its $H$-translates are simple for $N$, and their sum is a nonzero $H$-submodule. It is the whole module by simplicity. A sum of simple submodules is semisimple, and the types here form one orbit. Iterating the semisimplicity along a subnormal chain proves the claim.

2. **Going up a chain.**
   For $K\triangleleft H$ and a simple $K$-module $X$, the restriction of $\operatorname{Ind}_K^H X$ to $K$ is the direct sum of the conjugates of $X$, by the coset basis. Every simple $H$-constituent restricts to an $H$-invariant collection of these types. Since it is nonzero, it contains $X$.

   Induction is exact, since the group algebra is free as a right module over the subgroup algebra. Apply this argument successively to every simple constituent at the preceding step, starting with the trivial $N$-module. Restriction at the end contains an actual trivial $N$-submodule by part 1. $\blacksquare$

---

<a id="6_literal/1_prefix::lem::joint_image"></a>`lem::joint_image` << [1_basics/1_model::def::sections](../1_basics/1_model.md#1_basics/1_model::def::sections)

**Lemma (Joint images of subnormal subgroups).**
Suppose $\pi:H\to U$ is onto, with $H$ finite. If a nonempty family of subnormal $H_i\le H$ all map onto $U$, then

$$
              \pi\left(\bigcap_i H_i\right)\ \ge\ \gamma_\infty(U),
$$

where $\gamma_\infty(U)$ is the stable term of $\gamma_1=U$, $\gamma_{j+1}=[\gamma_j,U]$.

**Proof.**

Discard repetitions. Refine a subnormal chain down to each $H_i$ so that every step $N\triangleright M$ has simple quotient. All terms map onto $U$. Starting with $J=H$, process the chains in turn from top to bottom. At such a step $J$ is normal in $H$ and $J\le N$. Replace it by

$$
             J_1=J\cap\bigcap_{x\in H}xMx^{-1}.
$$

It is again normal in $H$ and lies in $M$. The final group lies in every $H_i$. Write $P=\pi(J)$ and $P_1=\pi(J_1)$. Assume $\gamma_\infty(U)\le P$. We show this persists in $P_1$. If $J\le M$ nothing changes. Otherwise $J$ maps onto $N/M$ and all its conjugates by normality and simplicity.

1. **Nonabelian quotient.** Then $J/J_1$ embeds in the product of the conjugate quotients and projects onto each factor, hence is perfect. Indeed on deleting one coordinate the kernel is normal in that simple factor by surjectivity there, so is perfect. Induct on the number of coordinates, using that an extension of perfect groups is perfect. Thus $P/P_1$ too is perfect.

   Each normal subgroup $J\cap xMx^{-1}$ of $J$ contains $[J,xMx^{-1}]$. The latter projects onto $[P,U]$, hence onto $P/P_1$ by perfectness. The iterated commutator of the intersections would still map onto $P/P_1$, but lies in $J_1$ by normality. Thus $P=P_1$.

2. **Prime index.** Identify $N/M$ with the additive group of $\mathbb F_p$. There is an $H$-module embedding

   $$
      J/J_1\longrightarrow\mathbb F_p[H/M],\qquad
      jJ_1\longmapsto\big((x^{-1}jx)M\big)_{xM\in H/M}.
   $$

   Each entry is defined since $J\le N$ is normal in $H$. The coset representative is immaterial since $M$ acts trivially on $N/M$. Each component is additive, their common kernel in $J$ is $J_1$, and conjugation permutes the entries by left multiplication.

   Thus $P/P_1$ is a subquotient of $\operatorname{Ind}_M^H 1$ with action through $U$. By [clifford](#6_literal/1_prefix::lem::clifford) each simple constituent has a nonzero $M$-fixed vector, hence is trivial since $\pi(M)=U$. Commutation with $U$ descends the module series, eventually taking $P$ inside $P_1$. Each such commutation preserves containment of $\gamma_\infty(U)$, finishing the proof. $\blacksquare$

Equality is possible for every $U$. Take $Q=U/\gamma_\infty(U)$, $q:U\to Q$ the projection and $H=U\times Q$ mapping onto $U$. The subgroups $U\times1$ and the graph of $q$ have intersection projecting to $\ker q$. The graph is subnormal as the preimage of the diagonal of $Q\times Q$. Indeed pairs agreeing modulo the successive lower central terms of the nilpotent $Q$ give a chain to the diagonal. Each step is normal because the two entries in the preceding subgroup differ by a central element modulo the next term.

---

<a id="6_literal/1_prefix::cor::difference"></a>`cor::difference` << [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint), [3_interfaces/1_model::def::roles](../3_interfaces/1_model.md#3_interfaces/1_model::def::roles), [3_interfaces/1_model::def::system](../3_interfaces/1_model.md#3_interfaces/1_model::def::system)

**Corollary (The actual nilpotent ambiguity).**
At a narrowed decorated role $i$ the group $B_i/A_i$ is nilpotent. Here all shared components other than the top are the stated paths or have subnormal kernels at top identity and have been narrowed jointly with $i$.

**Proof.**

Work inside the true top kernel $V$. At the fixed decorated position $i$, let $x_i$ denote the local reading and put

$$
 H=\{v\in V:v\text{ fixes }i\text{ with its decoration},\ x_i(v)\in B_i\}.
$$

For $b\in B_i$ take a lift in $B$. Its top and all shared paths are identity. The single narrowing at $i$ gives a true lift of this reading, still with top identity, so $x_i(H)=B_i$.

For each shared path or component $r$, let $H_r$ be its whole fixing subgroup in $H$. This is subnormal by [kernel_order](../3_interfaces/1_model.md#3_interfaces/1_model::lem::kernel_order) or by the stated kernel property. Now use the simultaneous narrowing of $i$ with $r$ on the chosen lift in $B$. This gives

$$
       x_i(H_r)=B_i\quad\text{for every }r,\qquad
       x_i\left(\bigcap_r H_r\right)=A_i .
$$

Indeed the first lift can vary with $r$. The intersection fixes the whole shared movement and contains every element of $A_0$. Thus $A_i$ contains $\gamma_\infty(B_i)$ by [joint_image](#6_literal/1_prefix::lem::joint_image). When there are no additional shared components the single projection already gives $A_i=B_i$. Normality is part of [joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint). The quotient has terminating lower central series. $\blacksquare$

---

<a id="6_literal/1_prefix::def::translation"></a>`def::translation` << [3_interfaces/1_model::def::task](../3_interfaces/1_model.md#3_interfaces/1_model::def::task), [3_interfaces/1_model::def::system](../3_interfaces/1_model.md#3_interfaces/1_model::def::system), [3_interfaces/1_model::def::reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading), [def::prefix](#6_literal/1_prefix::def::prefix)

**Definition (Translation operation needed for central descent).**
The following reduction uses a translation operation at the current height. Its input is one of the raw affine tests of [task](../3_interfaces/1_model.md#3_interfaces/1_model::def::task), with trivial linear action of the entire current $B$. Local elementary sections of true stationary images, their transported subquotients, and the indicated actual affine differences are allowed.

The operation must return the full zero answer on the actual entering system, with its literal description by the original zero tests, including any earlier true restrictions and the genuine preimages. The statement is an algorithm contract. Its calls to [prefix](#6_literal/1_prefix::lem::prefix) for invisible tables require only strictly shorter comparisons.

---

<a id="6_literal/1_prefix::lem::blind"></a>`lem::blind` << [def::translation](#6_literal/1_prefix::def::translation), [def::fixed](#6_literal/1_prefix::def::fixed), [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint), [3_interfaces/1_model::def::reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading)

**Lemma (Local equality by central descent).**
Suppose a legal table $\mathcal L$ of the actual map system has

$$
     C_i\le \mathcal L_{ii},\qquad C_i\triangleleft F_i,
     \qquad C_i\le B_i,\qquad B_i/C_i\ \text{nilpotent},
$$

with these subgroups transported by the entering maps. Here $\mathcal L_{ii}$ is the legal automorphism group and $F_i$ is the whole true fixed-position group. Assume the sections between $C_i$ and $B_i$ have the stationary whole-map presentations required for [translation](#6_literal/1_prefix::def::translation). Imposing $\mathcal L$ reduces to that operation, the fixed-address operations and [prefix](#6_literal/1_prefix::lem::prefix). In particular this applies to a table invisible to $A_i$, taking $C_i=A_i$ under [difference](#6_literal/1_prefix::cor::difference).

**Proof.**

First enlarge each nonempty entry ending at $i'$ to $B_{i'}\mathcal L_{ii'}$. This is a coset because of normality. It is computed by adjoining the actual $B_{i'}$ generators to the legal destination group. It is unchanged by $B$, so impose this enlarged table by [blind](#6_literal/1_prefix::cor::blind).

Use a chief series under $F_i$ in $B_i/C_i$. Transport a chosen series throughout the entering orbit, which is well defined by normality in $F_i$. Each grade $U_i/W_i$ is central in $B_i/W_i$. Indeed a nontrivial normal subgroup of a nilpotent group meets its center nontrivially, as seen by taking its last nontrivial successive commutator with the group. The intersection with the center is $F_i$-invariant, so minimality gives the entire grade. Being abelian and minimal as an operator group, the grade is elementary abelian for one prime $p$.

Suppose membership in $U\mathcal L$ is in force, and let $x:i\to i'$ be the candidate reading. Write $x=u y$ with $u\in U_{i'}$ and $y$ legal. Use the quotient

$$
       M_i=(U_i/W_i)\big/\big((U_i\cap\mathcal L_{ii})W_i/W_i\big).
$$

The class of $u$ in $M_{i'}$ is independent of the chosen $y$ because two choices have ratio in $U_{i'}\cap\mathcal L_{i'i'}$. The candidate transports these quotients by conjugation. Its legal part transports the denominators and its $U$-part acts trivially on the elementary grade. If $z$ follows $x$, writing $z=v w$ with $w$ legal gives

$$
            z x= v (w u w^{-1}) (w y).
$$

Thus the class for $zx$ is the class for $z$ plus the conjugated class for $x$. Vanishing means exactly membership in $W\mathcal L$. Decompositions on generators and representatives use the intersection of the legal coset with $U_{i'}x$ by [fixed](#6_literal/1_prefix::def::fixed), and linear maps use the actual section action.

Every ensuing shared-identity envelope projects into the entering $B_i$. At each grade its conjugation on $U_i/W_i$ is trivial. Apply [translation](#6_literal/1_prefix::def::translation) to this actual discrepancy, using the same shared height. Keep the attained equation literally on these roles. Descend to $C\mathcal L=\mathcal L$. If conditions are needed on more than one transported family apply them successively on the attained restrictions, with the same original series or its transported restrictions. The two homogeneous sides are always treated even at an empty cross. $\blacksquare$

---

<a id="6_literal/1_prefix::cor::pairs"></a>`cor::pairs` << [def::translation](#6_literal/1_prefix::def::translation), [def::fixed](#6_literal/1_prefix::def::fixed), [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint), [3_interfaces/1_model::def::reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading)

**Corollary (Comparing two actual marks).**
Suppose a comparison requires equality of maps on two displayed marks. Each mark is read on one actual role, including its incidence names and the top, and each $A_i$ is invisible on these data. The equalities can also use prescribed changes of frame. Assume the pair test is a legal table and that its bounded role presentations have the stationary sections of [blind](#6_literal/1_prefix::lem::blind). Then one can impose all these equalities together with the pair positions moved as prescribed by $h$.

**Proof.**

First group all the tests for a given ordered pair of underlying bare roles. This includes repeated displays at a role. In that case all of them use the same underlying map there. Incidence names moved by the local readings are positions at that fixed pair. For each position prescribe the actual coset of maps carrying the incidence and satisfying the equality. On actual letters compare by the diagonal. For a quotient reading use the specified equality coset on the preimage of the whole maps.

A preassigned change of frame transports the diagonal. Impose these prescriptions together by [fixed](#6_literal/1_prefix::def::fixed) on the simultaneous projection, keeping the full whole-map preimages. The resulting table on the pair need only be imposed at the original bare positions. In particular no new hypothesis that $B_i$ fixes each incidence name is required.

Use the simultaneous narrowed true and envelope role projection $F_{ii'}$. In its shared-identity image $B_{ii'}$ take

$$
               C=B_{ii'}\cap (A_i\times A_{i'}).
$$

It is normal in $F_{ii'}$ and invisible on the comparison. The quotient embeds in $B_i/A_i\times B_{i'}/A_{i'}$, hence is nilpotent by [difference](#6_literal/1_prefix::cor::difference) for the two single roles. Apply [blind](#6_literal/1_prefix::lem::blind) to the pair table. No assertion is made that arbitrary elements of $A_i$ and $A_{i'}$ have one joint lift. The prefix can expose the two real paths in order. Their whole fixed pair is a bounded occurrence for the translation grades. Every shorter equality still uses the original reference ancestors and one immediate sibling. $\blacksquare$

---

<a id="6_literal/1_prefix::lem::marks"></a>`lem::marks` << [def::prefix](#6_literal/1_prefix::def::prefix), [def::translation](#6_literal/1_prefix::def::translation), [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint)

**Lemma (Finishing auxiliary common maps).**
Consider a prefix merge in which, after $h$, additional marks must be common. Suppose each is a reading $m$ at an actual role $i$, with $m(A_i)=1$ for the true kernel **before** adding the mark to $h$, with both the reference and the children reading maps from the same earlier narrowed envelope. Assume the whole-map presentations of [fixed](#6_literal/1_prefix::def::fixed) for these readings and those of [translation](#6_literal/1_prefix::def::translation) for the resulting central grades of $m(B_i)$.

After sharing $h$, equality of the marks reduces to elementary translations at this height. The discrepancy is read using the displayed pair of maps at $i$ and one immediate sibling $j$. At a role with several marked entries moved among themselves, $m$ records their whole induced action.

**Proof.**

At the destination the two values $m^j,m^0$ give

$$
                 \Delta_j=m^j(m^0)^{-1}\in m(B_i)
$$

by their common $h$ and the original lifted comparison. This uses two whole lifts in that envelope. The nilpotence of $m(B_i)$ follows from [difference](#6_literal/1_prefix::cor::difference). In the composition of two product maps $a,b$ all indices at $b$ are the images under $a$. Suppressing those indices, the exact identity is

$$
 \begin{aligned}
 \Delta_j(ba)
  &=m^j(b)m^j(a)m^0(a)^{-1}m^0(b)^{-1}\\
  &=\Delta_j(b)\,m^0(b)\Delta_j(a)m^0(b)^{-1}.
 \end{aligned}
$$

Choose transported chief grades of $m(B_i)$ as in [blind](#6_literal/1_prefix::lem::blind). After the earlier congruences, projection of this identity gives an affine law on the current grade. At identity of the shared reference motion the reference map there is in $B_i$ and conjugates trivially. Thus [translation](#6_literal/1_prefix::def::translation) applies with the original common motion, the stated role and one sibling. Completing the grades gives exact equality and each congruence is a test on the actual displayed pair. $\blacksquare$
