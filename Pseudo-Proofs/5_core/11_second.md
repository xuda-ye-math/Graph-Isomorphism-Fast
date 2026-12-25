---
namespace: 5_core/11_second
imports:
  - ../1_basics/2_groups.md
  - ../1_basics/6_primitive.md
  - 10_exhaustion.md
  - 2_retained.md
  - 5_charts.md
  - 6_series.md
  - 7_progress.md
  - 8_above.md
  - 9_links.md
---

# Comparing two faithful simple actions

We replace the forty-tuple partition of [HJ](../references.md#references::ref::HJ) by a partition on seven entries. This allows a direct comparison of two primitive quotients, with no order estimate on either action. A candidate move has passed a test on the occurrences of a second action and their orbit partition. To extract a simple group isomorphism we find a quotient of the letters on which this move conjugates the simple groups. We can then compare the induced isomorphism with that of the original chart.

To see that the same isomorphism works on all primitive quotients we compare the graphs of two isomorphisms. To obtain the common letter actions we refine partitions by the supplied maps.

---

<a id="5_core/11_second::def::partition"></a>`def::partition` << [5_core/10_exhaustion::def::second](10_exhaustion.md#5_core/10_exhaustion::def::second)

**Definition (The partition test).**
For $j$ at the layer $r$ producing second actions, take both the equality of values on its occurrences and the relation on two ordered lists of seven occurrences saying that their value tuples are in the same $S_j$-orbit on $Z_j^{7}$. The relation on two tuples thus takes fourteen occurrences, with repetitions allowed. These are predicates on bounded tuples in $\Sigma_r$ with their specified roles. They do not assign a fixed name to an orbit part. All second-action tests may be restricted to an aligned nonempty subset of axes.

---

<a id="5_core/11_second::lem::intrinsic"></a>`lem::intrinsic` << [def::partition](#5_core/11_second::def::partition)

**Lemma (An induced isomorphism).**
Let $S,S'$ be nonabelian simple groups acting faithfully on finite sets $Z,Z'$. A bijection $f:Z\to Z'$ carrying the partition on $Z^{7}$ to that on $(Z')^{7}$ induces an isomorphism $\beta(f):S\to S'$. These isomorphisms compose and are the actual conjugation maps whenever the latter transport the given simple actions.

On a generated group of such bijections, or on a supplied table of them with the map laws, one can compute quotients $Z^*$ of the sets of letters with $|Z^*|\le |Z|$ at each object. Thus retained inputs give retained quotients. On them the simple actions are still faithful and the supplied maps implement these isomorphisms. The quotients may depend on the supplied family. The isomorphism $\beta(f)$ induced by a given bijection is independent of that family.

**Proof.**

1. **One primitive quotient.** Write $T=fSf^{-1}$ on $Z'$ and $G=\langle T,S'\rangle$. Each $T$-orbit on $(Z')^7$ is the image of a source orbit and hence an entire target orbit. Thus $T,S',G$ have the same orbits on seven entries, also on shorter tuples by repetition. In particular they have the same point orbits and on each such orbit the same invariant equivalences, since these are unions of pair orbits.

   Take a nontrivial primitive quotient $\Delta$ of any nonsingleton orbit. Both simple groups act faithfully on $\Delta$. All three induced groups are primitive and have the same six-orbits by taking representatives. Twice applying [closure](../1_basics/6_primitive.md#1_basics/6_primitive::lem::closure) gives

   $$
                T^\Delta=\operatorname{soc}(G^\Delta)=(S')^\Delta .
   $$

   Thus for each $s\in S$ there is a unique $s'\in S'$ agreeing with $fsf^{-1}$ on $\Delta$. This defines an isomorphism.

2. **Two primitive quotients.** Choose another such quotient $\Lambda$ on the same orbit or a different one. The joint images of $T$ and $S'$ in $(S')^\Delta\times(S')^\Lambda$ are both graphs of isomorphisms. They have the same orbits on $\Delta^6\times\Lambda$ by taking six representatives for the first quotient and one for the second and then projecting.

   By [diagonal](9_links.md#5_core/9_links::lem::diagonal) each graph is the stabilizer in this product of the same orbit partition. The graphs agree. Therefore $fsf^{-1}$ and $s'$ agree on $\Lambda$ as well.

   This proves independence of the choice defining $\beta(f)(s)=s'$. Composing on a primitive quotient transported by the successive maps proves the composition law by uniqueness. For actual conjugation the same uniqueness gives the conjugation map.

3. **Refining partitions.** At each object choose one such primitive quotient. Extend its block partition to all letters with the complement of the orbit as one part if nonempty. For every generating arrow and inverse refine the partition at the destination by the image of the source partition until stable. Every strict refinement increases the total number of parts, bounded by the sum of the input degrees.

   By step 1 arrows transport extended primitive partitions. Each current partition is therefore a common refinement of such partitions, preserved by the simple group at that object. Its action on the parts is faithful already on the initial coarser partition. At termination the arrows transport the refinements exactly since both directions were used.

   Take the sets of parts for $Z^*$. The permutations $fsf^{-1}$ and $\beta(f)(s)$ agree on the parts of every extended primitive partition at the destination by step 2, including the complementary part. They thus agree on the common refinement, whose parts are intersections of such parts.

   Hence each arrow induces $\beta(f)$ on these quotients. Compute it on generators by constructive membership in the faithful destination image. This and the initial primitive quotients use polynomial time by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). $\blacksquare$

---

<a id="5_core/11_second::def::equation"></a>`def::equation` << [def::partition](#5_core/11_second::def::partition)

**Definition (The two-action equation).**
After a non-strict successful partition test one has, for a nonempty invariant index set $J\subseteq I_r$, maps

$$
        \theta_j(g),\beta_j(g):S_j\longrightarrow S_{gj}
                  \qquad(g\in E,\ j\in J)
$$

with the composition laws of chart maps. The second family is implemented on the source quotients $Z_j^*$ and is trivial on $L_r$. Thus a change of the form $g\mapsto gl$ with $l\in L_r$ can change the first map by an arbitrary right inner at each axis without changing the second one. For fixed $c_j\in\operatorname{Aut}(S_j)$ the equation required at the selected indices is

$$
                     \theta_j(g)=c_{gj}\,\beta_j(g).
$$

For a source automorphism the relative equation uses $c=1$. The $c_j$ need not belong to the actual chart subgroups $F$.

---

<a id="5_core/11_second::lem::setup"></a>`lem::setup` << [def::equation](#5_core/11_second::def::equation), [5_core/10_exhaustion::def::task](10_exhaustion.md#5_core/10_exhaustion::def::task)

**Lemma (From a partition to the equation).**
Given the second actions, one can obtain failure or a strict restriction of the original comparison, or construct the data of [equation](#5_core/11_second::def::equation) with every original solution satisfying the equation. If any $\beta_j(K_j)$ misses $S_j$, a necessary proper restriction or failure can be obtained directly.

**Proof.**

1. **Alignment.** The predicates of [partition](#5_core/11_second::def::partition) can be computed by enumerating the bounded tuple sets and traversing the simple orbits. Any solution on the current string set $V$ transports them. Use [above](8_above.md#5_core/8_above::lem::above) on these bare predicates, taking the strict exit of [restart](7_progress.md#5_core/7_progress::lem::restart) when applicable. After a non-strict success every $g\in E$ transports the lists between either copy of the aligned data.

   The simple groups at corresponding indices are isomorphic by $\theta$. The eligible map tables on the sets of values are given by actual axis moves in $E$ and the occurrence action. One actual reference move per connected object, with the stabilizer action there computed on generators, supplies the tables for [intrinsic](#5_core/11_second::lem::intrinsic). The quotient values $Z_j^*$ are decoded by the same occurrences, followed by the computed quotient map. Their equivalence is equivariant under the current group.

   In the common comparison group one can use the identity map of the occurrences to identify source and target partitions. Let $c_j$ be its induced isomorphism on the two simple groups at $j$ from [intrinsic](#5_core/11_second::lem::intrinsic), in the common chart. The group maps $\beta_j(g)$ on the source are the induced isomorphisms for the source occurrence action under $g$.

   They are trivial on $L_r$ because that group fixes $\Sigma_r$ pointwise by [cut](6_series.md#5_core/6_series::lem::cut). For a solution the cross-map between the two sets of values also implements $\theta_j(g)$, by [second](10_exhaustion.md#5_core/10_exhaustion::def::second). By composition in [intrinsic](#5_core/11_second::lem::intrinsic) this gives precisely the equation.

   Equivalently if one uses an actual diagram identification $e$ and writes a candidate as $eg$, the equation follows by cancellation of $\theta_{gj}(e)$ with

   $$
                       c_b=\theta_b(e)^{-1}\beta_b(e)
   $$

   at the source index $b$, where the last $\beta_b(e)$ uses the cross identification. In the common group after a non-strict result it suffices to use the identity as above.

2. **A deficient second projection.** The status of $\beta_j(K_j)$ containing $S_j$ is invariant under $E$ by normality and the composition law. On the failing indices construct tables as follows. Use superscripts $0,1$ for source and target and put $c_j^0=1$, $c_j^1=c_j$. For a move $j\to l$ from copy $v$ to copy $w$ intersect the two cosets

   $$
   \begin{aligned}
         &\{(\pi(g),\theta_j(g)):g\in E,\ gj=l\},\\
         &\{(\pi(g),c_l^w\beta_j(g)(c_j^v)^{-1}):g\in E,\ gj=l\}.
   \end{aligned}
   $$

   These are projections of the actual axis coset, with a fixed left and right translation for the second. Before intersection they each satisfy the table laws, so the intersections do also. Compute them by [diagonal](2_retained.md#5_core/2_retained::cor::diagonal) on the disjoint parent and full automorphism charts, the latter given by [supplement](5_charts.md#5_core/5_charts::lem::supplement). Both orders and degrees are compact, with a single chart added to the parent for this test.

   The two occurrences of $g$ inside the displayed sets need not have the same lift for an arbitrary element of their intersection. We only use necessity. An actual solution supplies the very same lift in both sets. The intersections lie in $H\times F$ and their homogeneous projections over $1$ in $H$ are contained in conjugates of the deficient $\beta_j(K_j)$. Thus [deficient](9_links.md#5_core/9_links::lem::deficient) applies to the failing indices. $\blacksquare$

---

<a id="5_core/11_second::def::tags"></a>`def::tags` << [def::equation](#5_core/11_second::def::equation)

**Definition (Outer equation).**
On any nonempty invariant selection $J'\subseteq J$, take the disjoint family of tags

$$
                    (j,z),\qquad j\in J',\quad z\in\operatorname{Out}(S_j).
$$

Use the common reference charts on the axis orbits and write $[f]$ for the outer class of an isomorphism in these coordinates. The action is

$$
                 g(j,z)=\big(gj,[\theta_j(g)]z[\beta_j(g)]^{-1}\big).
$$

On each fiber mark $1$ in the source and $[c_j]$ in the target. The test is transport of these marks. This is a genuine action by the composition laws, using retained positions by [supplement](5_charts.md#5_core/5_charts::lem::supplement) and [sizes](5_charts.md#5_core/5_charts::lem::sizes).

---

<a id="5_core/11_second::lem::lift"></a>`lem::lift` << [def::tags](#5_core/11_second::def::tags), [5_core/9_links::def::diagonal](9_links.md#5_core/9_links::def::diagonal)

**Lemma (Returning from the outer equation).**
From the full transporter in $E$ for the marked tags of [tags](#5_core/11_second::def::tags) one obtains failure or a necessary proper restriction of the original comparison with literal recognition of its kernel when applicable.

**Proof.**
Tag transport is exactly the equation modulo inners. Its source group contains $L_r$. For an actual success $g$, each

$$
                        \theta_j(g)^{-1}c_{gj}\beta_j(g)
$$

is inner on the source chart. Choose a simultaneous right correction in $L_r$ inducing these inners, arbitrary at the unselected axes. The $\beta$ images of the correction are all trivial. For this correction $l\in L_r$ and $j\in J'$ we have

$$
      \theta_j(gl)=\theta_j(g)\theta_j(l)
                   =c_{gj}\beta_j(g)=c_{glj}\beta_j(gl).
$$

The same prescription corrects the source generators with all $c_j=1$.

Include $B_r$ and lifts of every unselected pure factor. This is the whole subgroup of $L_r$ satisfying the homogeneous equation. As all projected solutions lift modulo $L_r$, these generators and the corrected representative give the full equation coset. It is proper since a nonidentity pure inner at a selected axis violates the homogeneous equation.

In a literal comparison take the partition relation of [diagonal](9_links.md#5_core/9_links::def::diagonal) on $\mathcal U_j^6\times Z_j^*$ with the identity isomorphism between the two copies of $S_j$. Their actions are faithful by [cut](6_series.md#5_core/6_series::lem::cut) and [intrinsic](#5_core/11_second::lem::intrinsic). By [diagonal](9_links.md#5_core/9_links::lem::diagonal) preserving the family of these relations gives exactly the homogeneous equation on the selected axes.

Occurrences of quotient values are decoded by bounded tuples on $\Sigma_r$ and hence on $X$. The predicates use only a bounded number of these tuples, so the pullback in [state](6_series.md#5_core/6_series::def::state) supplies the required recognition. Restore the original allowed maps as in [restart](7_progress.md#5_core/7_progress::lem::restart). $\blacksquare$
