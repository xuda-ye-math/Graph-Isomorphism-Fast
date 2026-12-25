---
namespace: 9_flags/19_lifts
imports:
  - ../8_chart/1_frames.md
  - 1_interval.md
  - 6_names.md
  - 7_witness.md
---

# Universal starts and the exact decorated interval

An ordinary frame says which coordinates are protected. In a cover of the scalar group this can leave several choices of a lift. We give the finite construction of [HJ](../references.md#references::ref::HJ) in which a **decorated vertex** records both the frame and the actual perfect subgroup that survives a sequence of choices of affine origins. An enlargement is allowed only when its subgroup lies in the old one.

There are two questions. Can one keep a prescribed upper vertex while changing the choices below it? Can one fill a cycle of choices without paying a rank cost for every affine step? We handle the first by retaining one minimal subgroup across several requirements. For the second we use chains on the choices at the base and compare them with flags of vertices.<sup>[comparison](1_interval.md#9_flags/1_interval::lem::comparison)</sup> A cell involving several choices imposes a common mark. The calculation for marked flags will consume only the dimension of that cell and the ranks needed to complete its mark.

Take a finite perfect $p$-cover $K$ of $\mathrm{SL}_E(V)$ with $E=\mathbb F_q$ of characteristic $p$. Use the stable scalar floor $n_*$ from [name](6_names.md#9_flags/6_names::def::name). All frame ranks in a relative source are measured over its fixed base and all scalar complements are paired.

---

<a id="9_flags/19_lifts::def::start"></a>`def::start` << [8_chart/1_frames::def::cover](../8_chart/1_frames.md#8_chart/1_frames::def::cover), [9_flags/6_names::def::name](6_names.md#9_flags/6_names::def::name), [9_flags/6_names::def::occurrence](6_names.md#9_flags/6_names::def::occurrence)

**Definition (Simultaneous activations and tagged starts).**
Fix an integer $m\ge0$ and use the same word of $m$ consecutive rounds $(+,-)$ at every frame. Thus there are $2m$ steps. At a full frame $X$ put $D_0=K[X]$ using ordinary restriction.<sup>[occurrence](6_names.md#9_flags/6_names::def::occurrence)</sup> In step $i$ with sign $\epsilon_i$ do the following.

- Use the entire space $N^{\epsilon_i}(D_{i-1})$ of names of that sign, with representatives chosen on a basis. Choose an origin for its joint affine reading. Let $B_i\le D_{i-1}$ be the stabilizer of the origin and $D_i=B_i^\infty$.
- If the list is empty take $B_i=D_i=D_{i-1}$.

The group $A=D_{2m}$ is an **allowed terminal** at $X$. Vary the origins at every step, always using all names of the indicated sign on the current group. For $m=0$ the sole allowed terminal is $K[X]$.

Fix one reference chain ending in $A$. We call the elements of $D_0/A$ **tagged starts**. Their successive projections are the cosets with denominators

$$
 D_0,\ B_1,\ D_1,\ B_2,\ D_2,\ \ldots,\ B_{2m},\ D_{2m}.
$$

A step from $D_{i-1}$ to $B_i$ is an affine choice. From $B_i$ to $D_i$ there is a tag with stabilizer of index a power of $p$, since $D_i$ still covers the perfect scalar and is normal in $B_i$.
The stabilizer of a final coset $gA$ is $gAg^{-1}$. Distinct cosets can give the same stabilizer when $A$ has a larger normalizer. Only the frame and this terminal will label vertices. We use the same activation construction starting in any perfect subgroup covering the indicated scalar when comparing choices.

---

<a id="9_flags/19_lifts::def::source"></a>`def::source` << [def::start](#9_flags/19_lifts::def::start), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Definition (Decorated source and incidence).**
Let $B$ be a full paired base and $H\le K[B]$ a perfect subgroup covering $S_B$, the scalar off $B$. Suppose $H$ contains at least one allowed terminal at $B$. The **relative source** $\mathcal Y(H,B)$ consists of the decorated vertices

$$
 x=(X,A_x),\qquad B\le X,\qquad A_x\le H,
$$

where $A_x$ is an allowed terminal of the original construction at $X$. Require that the complementary scalar have stable dimension. Write

$$
 x\le y \quad\Longleftrightarrow\quad X\le Y\ \text{ and }\ A_y\le A_x .
$$

The group $H$ acts on frames by the scalar and on terminals by conjugation. The unrestricted source uses $B=0$, $H=K$. For a reference terminal $A$ at $B$ contained in $H$, use the tagged base starts $O=H/A$, with the projections of [start](#9_flags/19_lifts::def::start) restricted to this orbit.
Use a reference chain ending at this $A$. At an upper vertex $v$ put

$$
 O_v=\{o\in O:A_v\le A_o\},
$$

where $A_o$ is the stabilizer of $o$ in $H$. Thus $O_v$ consists of the starts fixed by $A_v$.

A **cap** of height $w$ consists of all vertices of relative rank at most $w$. A **strict lower link** of a vertex $v$ of relative rank $w$ consists of $x<v$ in the source. A signed partial mark on the paired complement of $B$ imposes containment of both its lists in the frame of a vertex.

---

<a id="9_flags/19_lifts::lem::synchronization"></a>`lem::synchronization` << [def::start](#9_flags/19_lifts::def::start), [9_flags/6_names::def::occurrence](6_names.md#9_flags/6_names::def::occurrence)

**Lemma (Forcing the activated origins).**

1. At one scalar, all universal chains from the same starting group are conjugate under its $p$-kernel. A subgroup minimal over that scalar is contained in a unique such chain of terminals. A subgroup minimal over a smaller scalar off a full paired frame can be retained in at least one chain.
2. Suppose a chain at frame $X$ and a chain at $Y\ge X$ both retain a subgroup $M$ covering $S_Y$, with the second starting group contained in the perfect restriction to $Y$ of the first.
   At every step the second terminal lies in the perfect restriction of the corresponding first terminal. The first chain may stop earlier and may activate just a sublist of the prescribed sign at each step. It is enough that $M$ be perfect.
3. At one frame a universal terminal retaining a perfect cover $M$ of the whole current scalar lies in every occurrence of rank at most $m$ from the same starting group containing $M$. At a larger frame $Y$ take any universal chain from $K[Y]$ retaining a perfect $M$ with $\pi(M)=S_Y$. Its terminal lies in all such occurrences from $K[X]$ at frames $X\le Y$ which contain $M$ over the new scalar.

**Proof.**

1. **One scalar and smaller scalars.** Within a step all choices of origins are conjugate by the joint kernel translations of [translations](6_names.md#9_flags/6_names::lem::translations).
   After matching that step, use the kernel of the matched terminal for the next. This matches whole chains. It also shows that conjugation by an element transporting the original scalar and the frame transports the allowed terminals, since changing bases of names and representatives simply changes the coordinates of the chosen origins.

   A subgroup minimal over a perfect scalar is perfect. At each step [affine_origin](7_witness.md#9_flags/7_witness::lem::affine_origin) for the relevant full frame gives fixed origins for this subgroup on all the current affine coordinates.
   It belongs to the terminal of that stabilizer by perfection. If it covers the entire current scalar, the origin is unique on every moving coordinate, giving uniqueness by induction through the word.

2. **Two chains with one retained subgroup.** At a matched pair of prefixes, restrict each old activation to the second parent and project to the new moving coordinates.
   The remaining coordinates of its cocycle vanish there because they give a homomorphism from a perfect group into a fixed additive group. Each projected class belongs to the activated sign on the second parent.
   Consequently, on the new terminal, its representative is a coboundary at some origin. Since the same $M$ fixes that origin and the prescribed projected origin, uniqueness on $M$ makes them equal.
   This applies even if the restricted class is zero. Thus the new terminal satisfies all the old origin conditions and belongs to their terminal by perfection. This proves the assertion inductively, including the case of the same scalar for two nested starting groups.

3. **Many occurrences.** Put the successive cuts of one occurrence into different rounds of the word, one cut at its own sign in each such round. All other old activations are empty.
   The previous part compares the universal terminal to that chain, retaining the given $M$. Use the same universal terminal in the comparison for each occurrence.
   At a larger frame the same reasoning uses the projected origins, equivalently [ordinary_restriction](6_names.md#9_flags/6_names::lem::ordinary_restriction). $\blacksquare$

---

<a id="9_flags/19_lifts::thm::retention"></a>`thm::retention` << [def::start](#9_flags/19_lifts::def::start), [def::source](#9_flags/19_lifts::def::source), [9_flags/6_names::def::occurrence](6_names.md#9_flags/6_names::def::occurrence)

**Theorem (Retention inside the chosen source).**
Let $B\le X\le Y$ be full frames with the stated scalar room.

1. Every allowed terminal at $X$ contained in $H$ belongs to $H[X]$. Such terminals exist and constitute one conjugacy orbit under the kernel of $H[X]\to S_X$. At the base they are exactly the images of the tagged starts. Inclusion at equal frames implies equality.
2. A minimal subgroup $M\le H$ covering $S_Y$ is retained in an allowed terminal over each $X$ inside $H$. Over $Y$ there is a unique such terminal $A_Y(M)$. For each $X\le Y$ the group $A_Y(M)$ lies in every allowed terminal at $X$ containing $M$ and in every occurrence of rank at most $m$ from $K[X]$ containing $M$.
   A finite family of such requirements can therefore be imposed inside $H$ whenever the intersection of $H$ with all the prescribed subgroups has scalar image containing $S_Y$. Given a prescribed upper vertex, one can retain a minimal subgroup of it to obtain incidences with lower frames.
3. Over a full frame $X$ the source with frames containing $X$ is exactly $\mathcal Y(H[X],X)$. Above one vertex $x$ it is $\mathcal Y(A_x,X)$. If several terminals in this source have intersection $J$ with $\pi(J)\ge S_X$, and $X$ contains all their frames, then the common upper vertices with frames containing $X$ form $\mathcal Y(J[X],X)$.
   A prescribed common upper vertex with frame containing $X$ remains in that source. Here $J[X]=(J\cap\pi^{-1}S_X)^\infty$ even when $J$ is not perfect.
4. An incident pair admits an intermediate vertex at each intermediate full frame. The group $A_x$ is transitive on its upper vertices of any one fixed rank. The normalizer of $A_y$ in $H$ maps onto the setwise stabilizer of $Y$ in $S_B$.
   For $z\le y$, the same assertion holds in $A_z$ with its own scalar, and this normalizer in $A_z$ acts transitively on intermediate vertices of each fixed rank.

**Proof.**

1. **The orbit in a relative group.** First work at one frame $X$ in any perfect subgroup $H_0\le K[X]$ over $S_X$ containing one allowed terminal $A_0$. Choose a minimal subgroup of $A_0$ over $S_X$ and retain it in a universal chain starting in $H_0$.
   By [synchronization](#9_flags/19_lifts::lem::synchronization) its terminal lies in $A_0$. All universal terminals built inside $H_0$ are conjugate under its kernel. Thus each is contained in an original allowed terminal conjugate to $A_0$ by that kernel.
   If an original terminal $A'$ lies in $H_0$, choose a minimal subgroup $M'$ of $A'$ over $S_X$ and retain it in an internal chain. For its last group $D$ we have

   $$
      M'\le D\le h A_0 h^{-1},\qquad h\in H_0\cap\ker\pi.
   $$

   Both $A'$ and $hA_0h^{-1}$ are original terminals retaining $M'$. Their equality follows from uniqueness in the original construction.
   In particular all minimal subgroups of $H_0$ over $S_X$ are retained in original allowed terminals inside $H_0$.

   Now use a terminal $A_b\le H$ at $B$. Take a minimal subgroup in $A_b[X]$ over $S_X$. Retain it in the original chain at $X$. Part 2 of [synchronization](#9_flags/19_lifts::lem::synchronization) puts the resulting terminal inside $A_b$ and thus in $H[X]$.
   Every allowed terminal over $X$ contained in $H$ is already in $H[X]$ by perfection. This proves the orbit assertion with $H_0=H[X]$. Conjugate subgroups have equal finite order, so inclusion forces equality.
   The cosets $H/A_b$ give all the required base terminals.

2. **Both directions of retention.** Perfection puts $M$ in $H[X]$. Run an internal chain in $H[X]$ retaining it by smaller-scalar fixation. As just proved, this internal terminal lies in an original allowed terminal at $X$ inside $H[X]$.
   At $Y$ use same-scalar uniqueness. For any other terminal containing $M$, comparison of the original chains at the two frames gives the required containment by [synchronization](#9_flags/19_lifts::lem::synchronization).
   For the occurrences use part 3 of that lemma. For the joint requirements first restrict the intersection inside $H$ to the inverse image of $S_Y$ and then choose one minimal subgroup there. If a requirement is at an upper vertex already chosen over $Y$, taking $M$ inside that vertex recovers exactly its terminal by uniqueness.

3. **Identifying the restricted sources.** For any vertex with frame containing $X$, membership of its terminal in $H$ implies membership in $H[X]$ by perfection.
   For one lower vertex replace $H$ with its terminal. In the joint case choose a minimal subgroup of $J[X]$ and use part 2 to obtain an allowed base terminal contained in the entire joint subgroup.
   Perfection puts it inside $J[X]$. For any larger frame, containment of a terminal in all the lower terminals is precisely containment in $J[X]$, using again perfection. This also keeps the prescribed upper vertex.

4. **Motion within an incidence.** For an intermediate frame between $z$ and $y$, use part 2 in the source of $A_z$ retaining a minimal subgroup of $A_y$. The resulting terminal contains $A_y$ by the comparison in that part.
   For transitivity above $x$, first match the ordinary frames by the complementary scalar of $A_x$, extending bases with a determinant correction on an exterior axis.
   The kernel of the lower host at the new frame then matches the terminals by part 1.

   A scalar preserving $Y$ setwise normalizes its pointwise scalar $S_Y$. Lift it in $H$ and correct the transported upper terminal by the kernel of $H[Y]$, using part 1.
   Conversely the fixed spaces of $S_Y$ are exactly $Y^\pm$, so a normalizer must preserve them. This proves the normalizer assertion, also in the relative source of $A_z$.

   For two intermediate vertices of the same rank, first take a scalar in $A_z$ preserving $Y$ and matching their frames inside $Y$. Use the correction from part 1 inside $A_z$ at the new intermediate frame to match the intermediate terminals.
   This may move $A_y$ but keeps its frame $Y$. Correct at $Y$ inside the new intermediate terminal, again by part 1. The latter correction preserves that intermediate vertex and restores $A_y$. $\blacksquare$

---

<a id="9_flags/19_lifts::lem::tower"></a>`lem::tower` << [def::start](#9_flags/19_lifts::def::start), [def::source](#9_flags/19_lifts::def::source), [9_flags/7_witness::def::affine_step](7_witness.md#9_flags/7_witness::def::affine_step)

**Lemma (The affine fibers of the relative orbit).**
In the sequence of projections of $O$ to its intermediate coset sets, each step is an affine step as defined in [affine_step](7_witness.md#9_flags/7_witness::def::affine_step) on the full paired complement of $B$, or a stationary tag. Every perfect subgroup fixing a given lower point fixes all its stationary tags.

For $v$ an upper vertex, the projections of $O_v$ are exactly the points of the respective stages fixed by $A_v$. In particular every such point has a next lift fixed by $A_v$.

**Proof.**

Over a given lower coset, first use the full $K[B]$-orbit. Its affine fiber is the full joint reading space by [translations](6_names.md#9_flags/6_names::lem::translations).
Identify it using a representative of the lower coset, transporting its vector coordinates by that representative's scalar. The linear action of the lower stabilizer on those coordinates is then its own scalar, with fixed multiplicities.

Let $L$ be the lower stabilizer in $H$ and extend the lower point to some final start in $O$. Its terminal $A_o$ lies in $L$ and covers $S_B$, so

$$
 L=(L\cap\ker\pi) A_o.
$$

The prescribed next point of this start is fixed by $A_o$. Its orbit under $L$, which is precisely the relative fiber, is its translate by the translation image of $L\cap\ker\pi$.
This image is invariant under the **full** base scalar. Consequently it is a sum of full signed spaces with its own multiplicities, by semisimplicity and the signed endomorphism calculation used in [translations](6_names.md#9_flags/6_names::lem::translations).
Centering inside this very fiber gives the asserted affine action. A tag fiber has action through a subgroup of the conjugate of $B_i/D_i$, a $p$-group. Any perfect subgroup of the preceding stabilizer acts trivially on it.

For the last assertion, a projection from a fixed start is fixed. Conversely take a partial coset in the relative orbit fixed by $A_v$ and choose a minimal subgroup $M$ of $A_v$ over its scalar.
Extend the partial coset inside the relative orbit while retaining $M$, one step at a time. At the affine steps use [affine_origin](7_witness.md#9_flags/7_witness::lem::affine_origin) on the relative fiber just described.
At a tag step any lift is fixed by $M$. The final terminal contains $M$, hence it contains $A_v$ by [retention](#9_flags/19_lifts::thm::retention). Thus the whole extended start is fixed by $A_v$. $\blacksquare$

---

<a id="9_flags/19_lifts::def::cells"></a>`def::cells` << [def::source](#9_flags/19_lifts::def::source), [9_flags/7_witness::def::support](7_witness.md#9_flags/7_witness::def::support)

**Definition (Integral cells on a set of choices).**
On a stage of the tagged orbit, or on a subset of it, use the following augmented free integral complex. We call the basis elements cells. They are formal generators, so we specify their boundaries directly. Witnesses are always taken in the same original $H$ acting at the base, even on the subset of $A_v$-fixed points.

- In degree zero take the points with augmentation one, each supported on its singleton.
- In degree $r\ge1$ take a basis element $(A,c)$ for each finite nonempty set $A$ of points admitting a joint witness of size at most $r$ in the sense of [support](7_witness.md#9_flags/7_witness::def::support), and each integral $(r-1)$-cycle $c$ of previously defined cells supported in $A$.
  In degree zero the cycle condition uses the augmentation. Give this cell support $A$ and boundary $c$.

For instance, two starts $s,t$ admitting a joint witness of size at most one support the one-cell $(\{s,t\},t-s)$. A one-cell is also allowed to have a larger supporting set when the whole set has one witness of size at most one.

The complex on a subset consists of all cells whose supports are contained in that subset. In particular a cycle supported on one set of witness size at most $r$ can be filled there in dimension $r$ if it has dimension $r-1$.
A map of points preserving the prescribed support bounds induces a map of complexes in the indicated dimensions by sending $(A,c)$ to the cell with image support and the already mapped boundary. Zero boundaries are allowed.

---

<a id="9_flags/19_lifts::lem::cells"></a>`lem::cells` << [def::source](#9_flags/19_lifts::def::source), [def::cells](#9_flags/19_lifts::def::cells), [9_flags/7_witness::def::support](7_witness.md#9_flags/7_witness::def::support)

**Lemma (Integral fillings at the base).**
Through degree $j\ge0$ the complexes of $O$ and $O_v$ are augmented exact. It suffices to have $n_*+2(j+1)$ axes at the base and, in the second case, at least $n_*+j+1$ outside the upper frame.
Each filling through degree $j$ uses only cells of dimension at most $j+1$. In particular every zero-sum on base starts bounds by cells each supported on one set with a common witness of at most one axis in total.
All bounds are independent of the number of activation steps.

**Proof.**

1. **Maps on cells and comparison.** A vertex at every stage has a witness of size zero because its stabilizer contains an allowed base terminal. This also holds for the selected $A_v$-fixed vertices, using the original ambient group $H$.
   For point maps $f,g$ preserving the support bounds through degree $i$, suppose the union of the two image supports of every $r$-cell has a witness of size at most $r+1$ for $r\le i$.
   There is a chain homotopy between the cell maps through degree $i$. Set it to zero at the augmentation. On a cell $e$ of degree $r$, the chain

   $$
      g_*(e)-f_*(e)-h(\partial e)
   $$

   is a cycle by the induction identity on lower degrees, with zero augmentation for $r=0$. It is supported on the union of the two image supports since the boundary cells have smaller or equal supports. Take as $h(e)$ the next allowed cell with that cycle as boundary and that union as support.

2. **Fillings over the support of a lower cell.** For a single projection to the preceding stage, take a nonempty set $A$ of lower points with a witness of size at most $i$, $0\le i\le j$.
   In the fixed case restrict both stages to points fixed by $A_v$. Let $\mathcal U_A$ be the upper points projecting into $A$. The fibers are nonempty by [tower](#9_flags/19_lifts::lem::tower), giving degree $-1$ exactness.

   We need fillings in $\mathcal U_A$ of cycles of degrees $i-1$ and $i$. For an affine step use [deletions](7_witness.md#9_flags/7_witness::lem::deletions) with size limit $j+1$.
   The optional subgroup in that lemma is exactly $A_v$. Consecutive projections give the chain homotopies from the first step above. On the final image one common witness of size at most $i$ applies to all points.
   Therefore an $(i-1)$-cycle for $i\ge1$, or an $i$-cycle for $i\ge0$, bounds there by a single cell of the required next degree. For $f_0=\mathrm{id},\ldots,f_N$ the point maps, let $h_t$ have difference $f_{t+1,*}-f_{t,*}$. For the original cycle $z$, if $\partial b=f_{N,*}z$ then $\partial(b-\sum_{t=0}^{N-1} h_t(z))=z$.
   For a stationary tag take the perfect terminal over the witnessing scalar in the joint stabilizer of $A$. It fixes all lifts by [tower](#9_flags/19_lifts::lem::tower), so the final common witness is already available.

3. **Comparison across any number of steps.** Let $p$ denote the projection of one stage to the preceding one, inducing $p_*$ on cells since a witness fixes the projected points.
   Lift the lower complex by a chain map $t$ through degree $j$, taking any lift of each vertex. For a lower $i$-cell with support $A$, the lifted boundary is an $(i-1)$-cycle in $\mathcal U_A$.
   Fill it there by the second step. This makes $t$ compatible with the boundary and each lift stays over its assigned support.

   To compare $t p_*$ to the identity on the upper complex, on an upper $i$-cell take $A$ to be its projected support. The difference of the two chains minus the homotopy already defined on the boundary is now an $i$-cycle in $\mathcal U_A$. Fill by the second step. This yields a homotopy through $j$.

   For a cycle of degree $j$, its projection may require a lower filling **in degree $j+1$**. To lift such a filling, extend $t$ to that degree. For a lower $(j+1)$-cell of support $A$, only a $j$-cycle over that support needs filling.
   Repeat the second step with the least mark of $A$ of size at most $j+1$. The projection homotopies are needed only on cells through dimension $j$, so the union witnesses are still of size at most $j+1$.
   The final common witness of size at most $j+1$ fills the $j$-cycle. This uses precisely the case $i=b=j+1$ of [deletions](7_witness.md#9_flags/7_witness::lem::deletions).

   The bottom stage is a point. Its augmented complex is exact, since all its cells are supported on one point with a witness of size zero. Each projection now carries exactness through $j$ from the lower to the upper stage, using the lift of a filling and the homotopy to the identity.
   No step reduces the degree through which the next stage is exact. This proves the assertion simultaneously at the stated ranks, including in the tower of points fixed by $A_v$. $\blacksquare$

---

<a id="9_flags/19_lifts::def::reserve"></a>`def::reserve` << [def::source](#9_flags/19_lifts::def::source), [9_flags/7_witness::def::support](7_witness.md#9_flags/7_witness::def::support)

**Definition (Ranks for the interval calculation).**
For $j\ge-1$ put

$$
 g_j=j+1,\qquad e_j=n_*+2(j+1).
$$

Write $w$ for the last permitted rank, so the cap has height $w$ and in the strict case the prescribed vertex has rank $w+1$. Measure the exterior spare beyond the cap or beyond this prescribed vertex, respectively. For a partial mark $D$ in the complement of the base write

$$
 b(D)=|D|-\operatorname{rank}\big(\langle\, ,\,\rangle|_{D^+\times D^-}\big).
$$

This is its minimum completion rank by [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion). In a strict link all imposed marks must lie in the upper frame.

A witness of size at most $h$ in [support](7_witness.md#9_flags/7_witness::def::support) costs at most $h$ paired axes. Thus the identity $g_j=h+g_{j-h}$ for $0\le h\le j+1$ pays the entire completion cost of the support of an $h$-cell.

---

<a id="9_flags/19_lifts::lem::partial"></a>`lem::partial` << [def::source](#9_flags/19_lifts::def::source), [def::reserve](#9_flags/19_lifts::def::reserve), [9_flags/1_interval::def::chains](1_interval.md#9_flags/1_interval::def::chains)

**Lemma (Requiring a partial mark).**
Suppose that for all relative sources the unmarked caps and strict lower links with last permitted rank at least $g_i$ and spare $e_i$ are acyclic through $i$, for $-1\le i\le t$. In a cap or strict lower link require the partial mark $D$. With spare $e_t$ the result is acyclic through $t$ if

$$
                w\ge b(D)+g_t .
$$

One may impose a further condition on the vertices provided that over each full completion $F$ of $D$ the surviving order is exactly an unmarked genuine relative cap or strict link at $F$ with last permitted rank $w-\operatorname{rk}F$. Here the rank is measured from the old base. Use all completions of rank at most $w$, inside the prescribed upper frame in the strict case.

**Proof.**

The argument replaces the condition of containing a mark by a choice of mates for each unpaired vector or form. All possible choices over a fixed flag form a product of simplices. Varying a mate within one cell introduces a difference in the opposite list, which explains the drop in homology degree below.

1. **Reduction to annihilating lists.** For $t=-1$ take a minimum completion, of rank at most $w$. The relative nonemptiness assertion suffices even at equality, where one may use a vertex at the new base. For any $t$ split off a perfectly paired submark of rank equal to the cross rank and rebase there.
   This costs that rank and removes that many dimensions from each list. By [retention](#9_flags/19_lifts::thm::retention) all further vertices containing this submark belong to the actual relative source at that base.
   The remaining lists $U,L$ annihilate each other, and the remaining completion cost is $\dim U+\dim L$. The hypothesis concerning full completions is preserved. All rebasing subtracts the same rank from ambient dimension and last permitted rank.

2. **One sign with no further condition.** We first prove the assertion simultaneously for both pure signs through every degree up to $t$ by induction on that degree.
   Write $i\ge0$ for the current degree. For a primal list $U$ fix a basis $u_1,\ldots,u_d$. The mates are forms $f_s$ with $f_s(u_r)=\delta_{sr}$.
   Use as cells the product of full simplices on these choices, made in the prescribed upper frame in the strict case. For the dual statement interchange the signs.

   Pair each cell with the decorated flags whose first frame contains every choice in that cell, retaining $U$. Over a flag the choices form a nonempty product of full simplices by the perfect pairing at its first frame.
   Over a cell of dimension $h$, take one reference choice per basis vector. They make a full base of rank $\dim U$. The remaining $h$ choices differ from their references by forms vanishing on every $u_r$. Hence these differences lie in the dual part of the paired complement of the reference base. Thus the corresponding flags are the flags of an actual relative cap or strict link with just a pure opposite list of dimension at most $h$.

   For example, with $U=Eu$ an edge of the choice simplex gives two forms $f,f'$ with $f(u)=f'(u)=1$. After taking $(Eu,Ef)$ as base, requiring the second form amounts precisely to requiring the line $E(f'-f)$ in the dual complement. This edge uses one degree of the comparison and leaves just a one-sign condition.

   At $h=0$ the unmarked hypothesis applies through $i$. For $1\le h\le i+1$ apply the lower-degree pure assertion through $i-h$. There is enough height since

   $$
        w-\dim U\ge g_i\ge h+g_{i-h}.
   $$

   The inequality includes the case of nonemptiness at $h=i+1$. The two augmentations [comparison](1_interval.md#9_flags/1_interval::lem::comparison) now compare the desired complex to the full product of simplices, which is acyclic by [integral_tools](1_interval.md#9_flags/1_interval::lem::integral_tools).

3. **Two signs with the additional condition.** Use the product for dual mates to $U$ first. As in the one-sign case a product with no factors is one point. For an $h_1$-cell retain its full reference base of rank $\dim U$. In its complement the required negative list is $L$ together with the differences from the references, of total dimension at most $\dim L+h_1$.
   Apply a second product of simplices for primal mates to a basis of this entire negative list inside the paired complement. Over a flag these choices again form a nonempty product since its first frame is full and contains the reference base.

   At an $h_2$-cell of the second product the two reference bases together give a full completion of the original mark, of rank at most $\dim U+\dim L+h_1$ in the complement left after step 1.
   By hypothesis the additional condition there gives a genuine relative cap or strict link. Only a pure list of at most $h_2$ more axes remains. Thus step 2 gives exactness through $t-h_1-h_2$ when $h_1+h_2\le t+1$, since

   $$
      g_t\ge h_1+h_2+g_{t-h_1-h_2}.
   $$

   If $h_1=t+1$, just choose the second reference mates and use nonemptiness. All these completions have rank at most $w$. At equality the completed frame is still allowed, also in the strict case. For fixed $h_1\le t$, [comparison](1_interval.md#9_flags/1_interval::lem::comparison) with the second product gives acyclicity through $t-h_1$ on the flags compatible with that first cell. Apply the comparison again with the first product through degree $t$. This proves the assertion. $\blacksquare$

---

<a id="9_flags/19_lifts::thm::interval"></a>`thm::interval` << [def::source](#9_flags/19_lifts::def::source), [def::cells](#9_flags/19_lifts::def::cells), [def::reserve](#9_flags/19_lifts::def::reserve), [9_flags/1_interval::def::chains](1_interval.md#9_flags/1_interval::def::chains)

**Theorem (Exactness at the stated ranks).**
In any relative source and for $j\ge-1$, the following orders are acyclic through $j$ when the exterior spare of [reserve](#9_flags/19_lifts::def::reserve) is at least $e_j$.

1. An unmarked cap of height $w\ge g_j$, or the strict lower link of a vertex of rank $w+1$ with $w\ge g_j$.
2. Either order with a signed partial mark $D$ when $w\ge b(D)+g_j$, also with the extra condition permitted in [partial](#9_flags/19_lifts::lem::partial).
3. The order on all vertices in a prescribed relative rank interval $[l,a]$ with $0\le l\le a$ and $a\ge l+g_j$.

The same assertions hold with any constant abelian coefficients.

**Proof.**

1. **Induction on the degree.** For degree $-1$ choose a base start. In a strict lower link retain a minimal subgroup of the given upper terminal at the base by [retention](#9_flags/19_lifts::thm::retention).
   The prescribed vertex then has rank at least one, so this is a strict incidence. Suppose the unmarked statements proved in every smaller degree for all relative sources. We may therefore use [partial](#9_flags/19_lifts::lem::partial) in each such degree.

   For $j\ge0$ take the integral complex of cells of the base starts $O$, or $O_v$ in the strict lower link of $v$. Couple an $h$-cell with support $A$ to a decorated $k$-flag $x_0<\cdots<x_k$ precisely when

   $$
        A_{x_0}\le J_A,\qquad J_A=\bigcap_{o\in A} A_o .
   $$

   Use a free generator for each such pair. The cell boundary keeps only supports inside the old support. Deleting the first decorated vertex replaces its terminal by a subgroup, preserving the condition. The two differentials commute.

   Over a fixed decorated flag with first vertex $x$, the compatible cells are exactly the cells on $O_x$. In the strict case $x<v$ implies $O_x\subseteq O_v$. They are augmented exact through $j$ by [cells](#9_flags/19_lifts::lem::cells), as are the cells for the entire base.
   The spare $e_j$ allows the support comparisons both at the base and against any frame through the cap.

   For a fixed zero-cell the compatible decorated order has an initial vertex, the base vertex of that start, so gives a cone. For a positive $h$-cell with $1\le h\le j+1$, write $J=J_A$ for the joint stabilizer of its supporting starts.
   Take its least witness mark $D$ by [least](7_witness.md#9_flags/7_witness::lem::least), using size limit $j+1$. The mark has $|D|\le h$, since the least mark is contained in a supporting mark for the cell. In a strict link $A_v\le J$ implies that $D$ lies in the frame of $v$.
   Every compatible vertex has frame containing $D$ by the same least-mark assertion.

   The further condition on a vertex is precisely membership of its terminal in $J$. At each full completion $F$ of $D$, the group $J$ has image containing $S_F$.
   Part 3 of [retention](#9_flags/19_lifts::thm::retention) proves that the order over $F$ is the genuine source of $J[F]$ there, clipped to the cap or to the given strict lower link.
   In the latter case use only completions in the prescribed upper frame, so $A_v$ lies in $J[F]$ by perfection. For these positive cells $j-h<j$, so the induction has already supplied the unmarked hypothesis needed in [partial](#9_flags/19_lifts::lem::partial). Since $b(D)\le h$ and $g_j=h+g_{j-h}$, it gives acyclicity through $j-h$.
   The two augmentations [comparison](1_interval.md#9_flags/1_interval::lem::comparison) prove the unmarked statement through $j$. The auxiliary free cell groups can have infinitely many basis elements, since the allowed integral cycles have no coefficient bound.
   Every chain and every cancellation in that comparison uses a finite sum.

2. **Marked orders.** With part 1 established for every degree and source, [partial](#9_flags/19_lifts::lem::partial) gives the stated rank exactly.

3. **Prescribed intervals.** Form the disjoint union of the ordinary and decorated orders at ranks $[l,a]$, adding $W<x$ exactly for an ordinary $W$ contained in the frame of the decorated $x$. This order retracts to the ordinary order by forgetting the decorations. The composite back is pointwise below the identity, so [prism](1_interval.md#9_flags/1_interval::lem::prism) and [paired_interval](1_interval.md#9_flags/1_interval::lem::paired_interval) give acyclicity through $j$.

   Delete the ordinary vertices in decreasing rank order. At an ordinary vertex $W$ of rank $r$, the remaining strict lower order is the ordinary interval inside $W$ on ranks $[l,r-1]$. It is acyclic through $r-l-2$, with no requirement at $r=l$. The remaining strict upper order is the decorated cap at $W$ of height $a-r$ by [retention](#9_flags/19_lifts::thm::retention). By part 1 it is acyclic through $s=\min(j,a-r-1)$, with $e_s\le e_j$. This includes nonemptiness at $r=a$.
   The link of $W$ is the join of these orders, hence acyclic by [integral_tools](1_interval.md#9_flags/1_interval::lem::integral_tools) through

   $$
        (r-l-2)+s+2=\min(r-l+j,a-l-1)\ge j.
   $$


   The relative complex for deleting $W$ is the augmented link complex shifted up one degree. Indeed orient flags containing $W$ with $W$ placed first, and its deletion is zero in the quotient. Thus the relative homology vanishes through $j+1$. The homology sequence preserves acyclicity through $j$ at each deletion. Only the decorated order remains.

   All the decorated orders are finite, so their augmented integral complexes are finite free. Exactness for arbitrary constant coefficients follows from [integral_tools](1_interval.md#9_flags/1_interval::lem::integral_tools). $\blacksquare$

---

<a id="9_flags/19_lifts::cor::transport"></a>`cor::transport` << [def::source](#9_flags/19_lifts::def::source), [def::reserve](#9_flags/19_lifts::def::reserve), [9_flags/1_interval::def::chains](1_interval.md#9_flags/1_interval::def::chains)

**Corollary (Shifting chains in one source).**
Fix a covariant coefficient system. Chains entering through rank $b$ admit a chain map through degree $j\ge0$ to ranks

$$
 [l,a],\qquad a=\max(l+j,b) ,
$$

whose composite with inclusion is homotopic to the entering inclusion through that degree. For an additional required partial mark $D$ use $a=\max(l+j,b+|D|)$, where $|D|$ is the sum of the two list dimensions.
Require exterior spare $e_j$ at the final top rank. The homotopy uses only ranks through that top. It preserves a lower bound or mark already satisfied by the entire input.
The integral carriers can be used simultaneously for all coefficient systems and their natural maps.

Alternatively, without an extra mark, one can require an increase of at least $g\ge0$ from the first input vertex to the first vertex in each output term, with top rank only $b+g$ and the same exterior spare there.

**Proof.**

For each entering $k$-flag ($0\le k\le j$) with first vertex $x$ of rank $r$, use the upper vertices above or equal to $x$ in the destination interval. By [retention](#9_flags/19_lifts::thm::retention) this is an actual relative interval in $A_x$, with bounds $\max(0,l-r)$ and $a-r$.
The first rank satisfies $r+k\le b$. The gap is therefore $a-\max(l,r)\ge k=g_{k-1}$, exactly enough for acyclicity through $k-1$. These carriers shrink on taking faces and have the required acyclicity by [interval](#9_flags/19_lifts::thm::interval). Thus [shift](1_interval.md#9_flags/1_interval::lem::shift) applies.
The cones in its homotopy use only upper vertices and the original inputs.

For the partial mark first move the original flags by carriers above each first vertex, imposing the two projected lists of $D$ on its complement. Their completion costs at most $|D|$. The first rank of a $k$-flag through $b$ is at most $b-k$, so the available height through $b+|D|$ is at least $|D|+k$.
Use part 2 of [interval](#9_flags/19_lifts::thm::interval). Now apply the unmarked move with entering rank $b+|D|$. The mark remains in force because all new vertices are above their inputs. Both homotopies use integral chains transported by incidence, giving the asserted naturality.

For the last assertion use as carrier all vertices above or equal to $x$ at ranks from $r+g$ to $b+g$. It shrinks on taking faces, since the first vertex can only rise. In the relative order at $x$ the interval $[g,b+g-r]$ has difference $b-r\ge k$. The same interval and carrier argument therefore applies. $\blacksquare$
