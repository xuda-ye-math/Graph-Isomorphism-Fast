---
namespace: 6_literal/4_frames
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../1_basics/4_classical.md
  - ../3_interfaces/1_model.md
  - 1_prefix.md
  - 3_packets.md
---

# Simple factors on common frames

When a critical section is nonabelian, each of its simple factors admits inner automorphisms. Different occurrences may be controlled by the same inner automorphism. For instance the image

$$
             \{(s,s,t):s,t\in S\}\le S^3
$$

has two independent coordinates, although it surjects onto all three factors. The simultaneous frame construction of [HJ](../references.md#references::ref::HJ) detects these identifications, including any isomorphism between identified copies. A frame represents the actual factor maps by permutations. We never allow independent choices of arbitrary permutations on the frame.

---

<a id="6_literal/4_frames::def::incidence"></a>`def::incidence` << [3_interfaces/1_model::def::task](../3_interfaces/1_model.md#3_interfaces/1_model::def::task), [3_interfaces/1_model::def::reading](../3_interfaces/1_model.md#3_interfaces/1_model::def::reading), [3_interfaces/1_model::def::joint](../3_interfaces/1_model.md#3_interfaces/1_model::def::joint)

**Definition (Incidences and frame actions).**
Use a transitive family at the stable stage of [chief](3_packets.md#6_literal/3_packets::lem::chief). On a homogeneous side put $A=A_0=\ker(h|_\Gamma)$. At a role $i$ write $A_i$ for its image and $S_i=A_i\cap\mathcal L_{ii}$ for the legal part of this image. In the local quotient modulo $W_i$ write

$$
    \overline A_i=A_i/W_i=N_i R_i,\qquad
    N_i=U_i/W_i,\qquad R_i=W_i S_i/W_i<\overline A_i .
$$

The nonabelian chief subgroup $N_i$ is a direct product of isomorphic nonabelian simple groups, permuted transitively by the actual role group $F_i$. We call the simple direct factors **factors** in this module. An **incidence** $\beta$ is a role $i$ and an $A$-orbit of factors at it. The local tuple includes the position, the top and the whole endpoint maps. Only whole stationary endpoint maps remain free after fixing the top and shared paths in these chief comparisons.

For an incidence $\beta$ write $Q_\beta$ for its product of simple factors and use

$$
 \theta_\beta:A\longrightarrow\operatorname{Aut}(Q_\beta),\qquad
 D_\beta=\theta_\beta(A),\qquad J_\beta=\operatorname{Inn}(Q_\beta).
$$

For an original incidence $\theta_\beta$ is conjugation through $A_i/W_i$. The inner group $J_\beta$ is a product of the simple inner groups. The actual maps between roles transport the incidences and induce isomorphisms of their products. This is also the convention when the list of displays is augmented by another action having the same factor names.

Each action must compose on actual transports, have a transitive factor permutation group on each incidence under $A$, and have full product of inners on each incidence in the $A$-image. In using the simultaneous construction we require all the $D_\beta$ to have the same order.

A **frame** of a factor is a retained set on which its inner group acts faithfully and the specified isomorphisms act by their genuine transports. Products use the tagged union of their frames. A permutation of these sets will be called a frame map only when it is induced by the specified factor isomorphisms.

---

<a id="6_literal/4_frames::lem::frames"></a>`lem::frames` << [def::incidence](#6_literal/4_frames::def::incidence), [6_literal/1_prefix::def::fixed](1_prefix.md#6_literal/1_prefix::def::fixed)

**Lemma (Faithful frames of retained degree).**
In the critical sections of [incidence](#6_literal/4_frames::def::incidence) the incidence actions satisfy the given hypotheses. They admit faithful frames closed under all indicated isomorphisms and their inverses. The same construction works with further specified isomorphisms between the factors. The disjoint frames, all fixed tuple powers required below and all incidence lists have retained degree. The original frame actions at fixed roles are stationary.

**Proof.**

The nonabelian minimal normal subgroup $N_i$ is characteristically simple. The automorphic images of a minimal nontrivial normal subgroup of $N_i$ generate $N_i$. Distinct images commute since their intersection is trivial. Each has trivial center since $Z(N_i)=1$. Hence their product is direct. Each is simple since a normal subgroup of one factor is normal in $N_i$.

The factors are permuted transitively by $F_i$, since an orbit product is normal. The actual $A_i$ contains representatives of all the inners in $N_i$ simultaneously. Its action at one incidence permutes those factors transitively by definition. The role movements and $F_i$ together are transitive on the whole factor list, so the incidences and their images $D_\beta$ are transported, in particular of equal order.

Let $m$ majorize the retained fixed-role degree. A factor $Q$ is a section of that action. Take a faithful representation of degree at most $m$ by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). On a nontrivial orbit take a point stabilizer $P<Q$. If $P=1$ then $|Q|\le m$ and we can take all elements of $Q$, acted on by automorphisms. Otherwise take the conjugate subgroups of $P$ as letters. The inner action is faithful since $Q$ is simple and $P$ is nontrivial and proper.

For each connected list of specified isomorphisms choose this construction on one factor and transport it to the others. Close the resulting lists under the supplied isomorphisms, their inverses and the inner generators. After one connecting isomorphism has been chosen, every other identification differs by an automorphism. Thus in the subgroup case the number of letters on one factor is at most

$$
                      [Q:P]\ |\operatorname{Out}(Q)|\le 3m\log m
$$

by [outer](../1_basics/4_classical.md#1_basics/4_classical::lem::outer). If a previously evaluated domain must also be kept, retain the corresponding transported lists with their tags. At most a polynomial number of such lists is used. An automorphism acting trivially on the resulting frame centralizes the faithful inner action. Since $\varphi\operatorname{Int}(q)\varphi^{-1}=\operatorname{Int}(\varphi(q))$ and $Q$ is centerless, this forces $\varphi=1$.

Generator transport, orbit traversal and equality by subgroup membership construct these frames on the actual sections. Further specified isomorphisms can be included before evaluating the next test. The number of factors in one role is bounded by its log order. The total role count and fixed-role degrees are retained, so the total size and a fixed power thereof are retained.

In the original construction the normal section $U_i/W_i$ lies at shared identity, in particular at top identity. Conjugation on it by a fixed-role tuple uses just the whole stationary actions. Indeed project the tuple to the remaining stationary alphabets, writing this projection as $\sigma$. It is injective on $A_i$, since the earlier shared readings and top are already identity there. For each $b\in U_i$ and tuple $x$ at that role,

$$
        \sigma(x b x^{-1})=\sigma(x)\sigma(b)\sigma(x)^{-1}.
$$

This determines $x b x^{-1}\in U_i$ and hence its class modulo $W_i$. Thus each resulting frame action at a prescribed role is a section of a stationary action. $\blacksquare$

---

<a id="6_literal/4_frames::lem::subdirect"></a>`lem::subdirect` << [1_basics/1_model::def::sections](../1_basics/1_model.md#1_basics/1_model::def::sections)

**Lemma (Products of simple coordinates).**
A subgroup of a finite product of nonabelian simple groups surjecting onto each coordinate is a product of full diagonals on disjoint parts of the coordinate set. Two coordinates lie in the same part exactly when their kernels on this subgroup agree. The identifications are computable by true preimages on the subgroup.

**Proof.**

Induct on the number of coordinates. Drop the last coordinate. The kernel on the remaining product is normal in the last simple coordinate by surjectivity. If it is the whole coordinate it gives an independent factor. Otherwise it is trivial, so the last projection is a surjection from the product already obtained by induction.

The simple direct factors of that product have commuting normal images in the last group. Just one can be nontrivial by centerlessness and simplicity, and it maps isomorphically. This gives one more coordinate of its diagonal. On a diagonal the kernels agree, and on distinct independent factors they differ. Lift generators of one projection and evaluate at the other to compute the actual isomorphism. $\blacksquare$

---

<a id="6_literal/4_frames::lem::inner"></a>`lem::inner` << [def::incidence](#6_literal/4_frames::def::incidence)

**Lemma (The simultaneous inner image).**
Use the incidence actions $\theta_\beta$ of [incidence](#6_literal/4_frames::def::incidence). In $A$ put

$$
                A_*=\bigcap_\beta \theta_\beta^{-1}(J_\beta).
$$

The following statements hold.

1. $J_\beta$ is the unique minimal normal subgroup of $D_\beta$, with trivial centralizer there. The image of $A_*$ at each $\beta$ is $J_\beta$.
2. Partition the simple inner coordinates into the diagonals of [subdirect](#6_literal/4_frames::lem::subdirect) on the $A_*$-image. Call a part a **strip** and an $A$-orbit on strips a **vertex**. Each incidence uses exactly one vertex and each strip of that vertex exactly once. We say the incidence *displays* this vertex. On the original list two incidences of one role cannot use the same vertex.
3. After identifying the strips there is a common frame at each vertex, and its actual map is read at any displaying incidence. The image of $A_*$ is the product of all independent inner groups of the vertices. This description includes algorithms to lift simultaneous corrections and to retain their full kernel.

**Proof.**

1. **Surjection to each inner group.**
   In the automorphisms of a centerless product of nonabelian simple groups the centralizer of all inners is trivial, by the conjugation formula in [frames](#6_literal/4_frames::lem::frames). Every nontrivial normal subgroup of $D_\beta$ therefore intersects $J_\beta$ nontrivially by taking commutators. The intersection consists of whole factors and is invariant under their transitive permutations. It is $J_\beta$.

   For each $\xi$ put $L_\xi=\theta_\xi^{-1}(J_\xi)$, normal in $A$. For any $\beta$ we have

   $$
          |A/L_\xi|=|D_\xi/J_\xi|<|D_\xi|=|D_\beta|.
   $$

   Hence $\theta_\beta(L_\xi)$ is nontrivial and normal in $D_\beta$, so it contains $J_\beta$. Take a left-nested commutator of all the $L_\xi$, using the subgroup itself for one term. This lies in their intersection $A_*$ by normality, and its image at $\beta$ still contains $J_\beta$ by perfectness of that group. Since $A_*\le L_\beta$ we obtain equality.

2. **Incidence of strips.**
   By part 1 the $A_*$-image is subdirect on the simple inner factors, so [subdirect](#6_literal/4_frames::lem::subdirect) applies. The system of strips is transported by the actual maps since $A_*$ is defined equivariantly and kernel equality is preserved. Within an incidence there is no repeated strip, by surjectivity to its whole product $J_\beta$. Its factors are transitive under $A$, so its set of strips is precisely an orbit.

   In the original list, suppose two factors at one role from different incidences used a common strip. One may conjugate the first nontrivially and the second trivially by an actual $A$-lift of an element of $N_i$. The induced conjugation must preserve the diagonal between the two, since $A$ normalizes $A_*$. This contradicts centerlessness. The additional assertion here is only for the original simultaneous inner action of $N_i$.

3. **One transport per vertex.**
   Identify the coordinate factors in each strip by the true identifications of [subdirect](#6_literal/4_frames::lem::subdirect), identifying inner groups with the simple groups themselves. Complete the frames under these identifications by [frames](#6_literal/4_frames::lem::frames). At a vertex take the disjoint union of its strip frames.

   For an actual map, the action on the independent inner elements of a strip is its conjugation on $A_*$ in those charts. Every displaying incidence therefore gives the same isomorphism of the strip and hence the same transported frame map. In particular the actions of $A$ at all these displays have a common image $D$, and the independent inners of the vertex give $J$.

   The image of $A_*$ has one independent simple factor per strip by [subdirect](#6_literal/4_frames::lem::subdirect). Writing $J_v$ for the product of inner groups on the strips of $v$, the joint map

   $$
                  A_*\ \longrightarrow\ \prod_v J_v
   $$

   is therefore onto. A repeated display of $v$ receives this same coordinate. Use the actual action homomorphism on the union of frames. Group operations compute the full kernel, lift a prescribed tuple and take preimages of specified subgroups of this product. $\blacksquare$

---

<a id="6_literal/4_frames::lem::correction"></a>`lem::correction` << [def::incidence](#6_literal/4_frames::def::incidence), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Lemma (Exact correction on reached frames).**
In a current comparison suppose a transported normal correcting group $P$ maps onto the prescribed product of independent inner changes on the adjustable vertices. Suppose each candidate can be corrected by these changes to satisfy a specified system of equations on the frames, the successful maps satisfy the map laws, and the successful subgroup inside $P$ is the preimage of a known subgroup of the product. Given the changes for a candidate and the subgroup generators, one obtains the exact answer by group operations.

**Proof.**

Correct a cross-representative by the corresponding target changes. Correct each source and target generator in the same way on its own side. These maps cover the whole entering image modulo $P$. Adjoin the full preimage of the prescribed subgroup in $P$, including the kernel on all the tested frames. Any successful map differs from a generated lift of its image by just such an element. This proves completeness as well as soundness. The same group computations apply on the two sides of an empty cross. $\blacksquare$
