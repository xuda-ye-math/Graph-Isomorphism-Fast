---
namespace: 3_interfaces/1_model
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
---

# Literal kernels, readings and the comparison state

The shared-path reduction of [HJ](../references.md#references::ref::HJ) addresses a lifting problem. Suppose the permitted maps have a quotient on which comparisons are available. A map in that quotient may have many lifts, with different effects on the string. We want the quotient maps admitting successful lifts and the whole set of successful lifts over each of them.

Organize the positions in a forest. The quotient moves the roots. Comparing two subtrees can require their maps to agree on several earlier levels of the forest. We therefore distinguish the **top** map, the **shared** map through those levels, and a **local** map at a particular occurrence. The first two are projections of a single permitted map. Local maps at moving occurrences compose at the transported occurrence.

We work with both self-comparisons (the *homogeneous* sides) and maps from one side to the other (the *cross*). Composition and complete answers follow [transport](../1_basics/1_model.md#1_basics/1_model::def::transport). In particular, $ba$ means first $a$, then $b$.

---

<a id="3_interfaces/1_model::def::cut"></a>`def::cut` << [1_basics/1_model::def::scale](../1_basics/1_model.md#1_basics/1_model::def::scale), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts), [1_basics/1_model::def::compact](../1_basics/1_model.md#1_basics/1_model::def::compact)

**Definition (Three uses of a local group).**
Fix the scale $k$, speed $x$, constants $D_{\rm cut},C_{\rm test}$ and cut parameters of [cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts). For algorithms assume polynomial time comparison of the log orders with each cutoff. In the graph application the cutoffs have dyadic coefficients.

In this chapter $a$ in a degree bound denotes an absolute retained degree coefficient. A **retained** permutation domain has size at most $2^{ak}$ with an allowed absolute change in $a$ at a bounded number of constructions. A compact coordinate is a supplied faithful action from $\mathfrak C(k;a,c)$, where $c$ is at most a fixed polynomial in $x$. Here and below the inherited alternating bound is understood in each low class.

We use the following two sets of thresholds.

| Task | Low kernel over the compact coordinate | Stationary alphabet at a fixed parent | Admissible local comparisons |
| --- | --- | --- | --- |
| Literal | low at $\rho$ | low at $\alpha$ | medium |
| Generated | fine | fine | fine, with medium compact coordinate |

The local path threshold is $u=\alpha$ in the first row and $u=\gamma$ in the second. The word *stationary* refers to a bound on sections. When an action fixes a set pointwise we say so explicitly. The section bounds on the fixed-parent alphabets apply to each specified alphabet in its original charts. They do not give a faithful retained permutation representation of every quotient of its map group.

The **auxiliary degree** counts the explicit permutation domain on which actual preimages are kept. It can be much larger. If this domain has size $m$, its log size coefficient is $\log(2+m)/k$. A table index in this domain is used in a retained comparison only when its retained alphabet has been specified separately.

---

<a id="3_interfaces/1_model::def::entry"></a>`def::entry` << [def::cut](#3_interfaces/1_model::def::cut), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport), [1_basics/1_model::def::cover](../1_basics/1_model.md#1_basics/1_model::def::cover)

**Definition (Original extension inputs).**
There are permitted map groups $E$ on the two original sides and possibly an allowed coset between them. On a side one has a retained faithful action, a normal subgroup $K\triangleleft E$ given on it, and a specified quotient map

$$
   E\longrightarrow G\le C\times L,\qquad \ker(E\longrightarrow G)=K .
$$

Both projected domains are supplied faithfully. The factor $C$ is compact. The query is a string on retained positions in a specified action. We keep the actual incidence data defining these positions. An initial cross-map transports the specified domains, actions and kernels. All restrictions of a quotient are pulled back in full.

In the **literal** input $K$ and $L$ are low at $\rho$. The stipulated local relations on the faithful domain **recognize** the kernel. More precisely, on that domain we require

$$
 K=\{a:\ a\text{ is a permutation preserving all designated sorts, incidences and defining tests}\}.
$$

This includes any earlier defining tests of the ambient allowed domain. The top at entry is the quotient $G$. Over each admitted top $g$ a single genuine lift $\widetilde g$ of $g$ therefore gives the entire fiber $\widetilde g K$.

The recognition may equivalently use the individual orbit colors of the kernel on all transported defining scopes. A map preserving each such color preserves every original predicate, since each predicate is constant on these orbits. Normality makes equality of orbit colors equivariant under the whole input group. The defining tests can distinguish the kernel even when arbitrary maps of $E$ do not preserve their colors. We use the following padded format.

Every defining predicate has an absolute bounded list of actual operands on retained sorts. Decoded letters, admissible maps and chart tests keep their original incidence with these operands. A tuple on which a decoder is verified need not itself be a new retained alphabet. Added query positions are actual output sorts with their given $E$-action. The decoder graph in the kernel is equivariant there and forces their action.

A selected table can have variable arity when each complete input is already an addressed retained entry with its separate ordered coordinate links. Raw enumeration slots keep their actual input addresses. Blank values, private and global copies, their incidence and pending identifications keep their own roles. A pending output equality does not identify two operands in the entering domain.

Separate predicates can be numerous. At large $x$ assume that the initial auxiliary log degree coefficient and the logarithm of the total table length divided by $k$ are at most $2^{x^4}$. If any ordered index or marking words are supplied at entry, each such word has length at most $2^{x^4}$, counting its successive letters. The number of distinct entries is counted in the table length. For instance a family of bounded-arity predicates can have many entries and use no such words. These requirements are in addition to the retained degree and compact order bounds.

Words supplied with the input are data of these addressed predicates. Each moving entry must already have its stipulated retained address and links. There is no pending comparison with a separate private witness for each such word at this entrance. In the application all original defining arities and decoder arities are bounded.

In the **generated** input $C$ is medium, $K$ is fine and the second factor can be trivial. A fine second coordinate can also be absorbed in the fine kernel by projecting onto $C$. A subgroup restriction replaces $K$ by its intersection with the subgroup, namely the kernel of its restricted projection. This case permits an arbitrary supplied retained string action and requires no literal recognition. Its normal kernel is specified by generators only.

The objective in either case is the complete answer in the entering permitted maps, with every required preimage on the original letters.

---

<a id="3_interfaces/1_model::lem::low_cover"></a>`lem::low_cover` << [def::entry](#3_interfaces/1_model::def::entry)

**Lemma (A retained second projection).**
In the literal case we can give the second coordinate a faithful retained action by polynomial preprocessing, without changing the compact coordinate. The two initial log size coefficients may increase by $O_a(1)$. The lengths of the supplied words do not increase. Use this normalization at entry whenever necessary. The complete answer projects to the original complete answer.

**Proof.**
Write $X$ for the faithful set of $E$ and $\pi,\lambda$ for its maps to $C,L$. By [supplement](../1_basics/2_groups.md#1_basics/2_groups::lem::supplement) applied to $\ker\lambda$ in $E$ choose $S\le E$ with $\lambda(S)=\lambda(E)$ and $S\cap\ker\lambda$ nilpotent.
Then $S$ is low at $\rho$. A simple nonabelian quotient of a subgroup kills its intersection with this nilpotent kernel, so is a section of $L$.

On two disjoint copies of $X$ use

$$
   \widehat E=\{(g,s)\in E\times S:\lambda(g)=\lambda(s)\},
   \qquad (g,s)\longmapsto (\pi(g),s)\in C\times S.
$$

This map has kernel $K\times 1$. Keep the old predicates, decoders and query on the first action, distinguish the copies and give the second copy distinct unary colors. These tests recognize the new kernel. The extra points and singleton colors have retained size and require no new words. The initial log size coefficients increase by at most $O_a(1)$, absorbed in $O_a(2^{x^4})$.

For each generator of $E$ choose a matching element in $S$ and include generators of $1\times(S\cap\ker\lambda)$. These generate the full preimage by surjectivity on the first coordinate. Use [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations) on the supplied domains. For a cross-comparison first identify the two sides by the given map and transport the copy by the same identification. Every first map lifts and the string condition depends only on it. Project both self-comparisons and the cross answer and restore the identification. $\blacksquare$

---

<a id="3_interfaces/1_model::def::roles"></a>`def::roles` << [def::cut](#3_interfaces/1_model::def::cut)

**Definition (Original paths and occupied positions).**
An original family of positions has a rooted forest of height $H$. At height zero the root names move by the higher action, called the **top**. Children at a level over an occupied parent are of one of two kinds.

* A stationary alphabet carries the whole bijection of its letters. Its automorphism group at a fixed parent is stationary at the chosen cut.
* An affine alphabet is a prime-field vector space. Its transport is $v\mapsto Lv+t$. The transported linear part is specified by the top and the indicated parent data. At top identity and a fixed parent the linear part is identity, so the remaining action is by translations. Once source and destination of one actual child are prescribed, $t$ is determined by $L$.

Each occurrence of a position designates its ancestor path with the ordered incidences. A **decorated path** retains the actual whole maps down the path. For stationary alphabets this specifies all child images. For affine alphabets it specifies the prescribed linear part and the image of the indicated child. All isomorphic copies have actual interpretation maps on the original letters.

A **role** specifies an occurrence and what is to be read there. For example, at one parent we can ask for the image of a given child or for the whole action on the child alphabet. An **address** consists of an occupied path endpoint and the required qualifiers, including its original sort. A fixed number of additional retained descriptors can occur. They are genuine endpoints, incidences, sibling indices, or coefficient and frame labels. A bare address does not list the possible values of an alphabet map. Different addressed occurrences have different slots even when their queried colors are identical.

Through height $s$ the shared data are the full action on the designated reference forest down to that height, including ancestors. A prefix ending at an earlier parent carries the corresponding restriction. We count these parent sets on the original forest. An auxiliary copy of a comparison does not enlarge this set of active parents.

---

<a id="3_interfaces/1_model::def::system"></a>`def::system` << [def::roles](#3_interfaces/1_model::def::roles), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Definition (True and literal systems).**
Use $\Gamma$ for the actual permitted maps after the restrictions already imposed. Its shared map and top have the form

$$
  \Gamma \xrightarrow{\ h\ } \Lambda \longrightarrow G,\qquad
  \nu:\Gamma\longrightarrow G .
$$

Use the same letters for maps on each side and between the sides, writing the kernels on a homogeneous side. The top at a particular call can include stipulated projected maps at fixed positions. It always retains the original compact coordinate, denoted by $c$ when taking a value there.

Here $\nu$ is the composition of the two displayed arrows. The shared map includes the entire top, all shared paths through $s$, and every additional map already required to be common.

In a literal computation keep a second group of maps $\Gamma^\circ$ on the same actual comparison, called its **literal envelope**. It contains $\Gamma$ and has the same attained top image. Its shared image may be larger. At top identity it is recognized by the actual relations with their interpretations and any already completed witness conditions. At any admitted top it uses a true lift and this entire top-identity kernel. In particular it is equivariant under true transports. In a generated computation take $\Gamma^\circ=\Gamma$.

We also write $h$ and $\nu$ for the shared and top maps on $\Gamma^\circ$. Their restrictions to $\Gamma$ are the maps above. We compare shared values in the same ambient space. On a homogeneous side write

$$
 \begin{aligned}
 V&=\ker(\nu|_\Gamma),& T&=\ker(\nu|_{\Gamma^\circ}),\\
 A_0&=\ker(h|_\Gamma),& B&=\ker(h|_{\Gamma^\circ}).
 \end{aligned}
$$

Thus $A_0\le V\le T$, $A_0\le B\le T$, and $V\cap B=A_0$. For $a\in\Gamma$ the four fibers are

$$
\begin{array}{c|cc}
 & \nu=\nu(a) & h=h(a)\\ \hline
 \Gamma & aV & aA_0\\
 \Gamma^\circ & aT & aB .
\end{array}
$$

For example, witnesses in the envelope agreeing just on their top can differ by an arbitrary element of $T$. After agreement of the whole shared map their difference belongs to $B$. The same notation is used with auxiliary copies, always on the actual group at the stated moment.

We use the term *pure translation* when $B$ acts by translations on the coefficients being tested. At such an entrance we also require every additional common value to be determined by the whole top and the original shared paths. A further mark pending a comparison in an enclosing problem stays outside this shared map.

A literal computation can keep an ordered list of affine point conditions on **one designated reference**, the copy used to supply the common values. Each condition requires a specified affine action to carry one prescribed point to another. The domain of a condition is the group left by its predecessors, with its own recorded projections. The envelope omits those point conditions only.

Earlier literal predicates, actual incidences, completed projections with their witness conditions, attained top and all stipulated narrowings remain. Imposing this ordered list on the envelope recovers the true comparison. This last statement is on the designated joint observations of the comparison. It does not identify the two shared images before imposing the conditions.

---

<a id="3_interfaces/1_model::def::reading"></a>`def::reading` << [def::roles](#3_interfaces/1_model::def::roles), [def::system](#3_interfaces/1_model::def::system)

**Definition (Whole and joint readings).**
A reading records a source occurrence, its actual destination, the relevant top, the specified paths with decorations, and the required local maps $x_i$. A pair reading takes the two occurrences together in the same map. We include all roles and their types. A reading used as an action is compatible with composition. Writing $x_i(a)$ for the induced map between the indicated alphabets, we have

$$
 x_i(ba)=x_{ai}(b)x_i(a).
$$

In particular $x_i$ gives a homomorphism on the stabilizer of $i$. A scalar read from an affine map can instead be a value of a function of these observations.

At a fixed source and destination, identify the corresponding alphabets using one actual transport when available. A **fixed-role table** carries the complete maps at this reading, together with the projected subgroup and coset of higher maps. On a stationary alphabet keep its actual permutation action.

For a prescribed affine child and its image use the common linear part. Extra linear readings use their specified generating maps and preimage kernels, with a separate faithful representation when required for a cost bound. We do not index a permutation domain by all possible values of a whole map.

A **legal table** is a subgroupoid of the actual map table on occurrences. Thus it contains the identity at each occurrence, is closed under inverses and composition, and between two occurrences with legal maps it specifies a full coset between the two legal automorphism groups. The table may separate previously connected classes. In computing a restriction, every new entry is intersected with its old permitted entry.

---

<a id="3_interfaces/1_model::def::joint"></a>`def::joint` << [def::reading](#3_interfaces/1_model::def::reading), [def::system](#3_interfaces/1_model::def::system)

**Definition (Attained narrowings).**
At a role that will be used, retain the true projected action on its whole reading. At a pair that will be used, retain the simultaneous true projection on its two readings. In particular retain the pair of one local endpoint with each designated shared path and with every extra shared reading. In the active coefficient test this includes the qualifying endpoint paired with the other indicated coefficient endpoint, before putting on its new pin.

A **narrowing** on one such observation requires the envelope reading to be attained by the true maps there. Always include the same higher map in that projection and specify the occurrence move. A bounded observation may have several operands. If it is narrowed as a whole, that projection uses one common true lift. Individual projections do not certify the projection on a larger observation. To restrict the entire group use the table on all transported sources. For one prescribed move work in its stabilizer coset.

For a fixed decorated role $i$, let $F_i$ be the true automorphism image there including the specified top. After narrowing the envelope image there is the same. Write $A_i,B_i$ for the images of $A_0,B$ on that role. We use this notation where shared identity fixes the role and its higher path. It follows that

$$
       A_i\le B_i,\qquad A_i\triangleleft F_i,\qquad B_i\triangleleft F_i .
$$

Indeed the stabilizers at $i$ in the two groups both project onto $F_i$, and each image is normal using its own source group. No normality of $A_0$ in $\Gamma^\circ$ is required. In forming $A_i$, first take the kernel of the **entire** shared map in $\Gamma$, then project. A local image with trivial displayed part of the shared map may still require a lift moving a path outside that display.

For example let $\Gamma$ act on two disjoint pairs by flipping both together, let the top be trivial, and let $h$ be the action on the first pair. At a role displaying just the second pair the nontrivial flip occurs at top identity. Yet $A_i=1$, since fixing the first pair pointwise forces both pairs fixed.

---

<a id="3_interfaces/1_model::def::task"></a>`def::task` << [def::roles](#3_interfaces/1_model::def::roles), [def::system](#3_interfaces/1_model::def::system), [def::reading](#3_interfaces/1_model::def::reading), [def::joint](#3_interfaces/1_model::def::joint)

**Definition (Three operations at one height).**
An active list $I$ uses the designated positions at this height, retaining all its indicated roles even if a later group restriction splits the list into orbits. Include blanks explicitly when needed. Each operation asks for both homogeneous answers and every allowed comparison between the two sides.

1. **Local maps.** At each occurrence require its actual tuple $(g,i\mapsto i',x_i)$ to be legal. Here $g$ is the top value. A comparison of colors is included by requiring the transported terminal colors to agree. An extra one-letter stationary step is allowed for this convention.
2. **Affine point conditions.** On transported coefficient spaces over one prime field $\mathbb F_p$, the action is

   $$
       v\longmapsto m(a)v+d(a),\qquad
       d(ba)=d(b)+m(b)d(a).
   $$

   In this formula $a$ denotes the full map being tested and $m$ includes permutation of the summands. Require $d=0$ for the specified origins. In a **translation** (or **pure translation**) call $m(B)=1$ on this actual grade. Thus $d|_B$ is additive. Its image can be larger than $d(A_0)$. In a general affine call the true kernel can act nontrivially. Multiple primes are processed successively on the attained restrictions.
3. **Shared linear maps.** For occurrences $(i,j)$ with a displayed immediate sibling $j$, the linear part for all $j$ at $i$ is read from one common tuple $(g,i\mapsto i',x_i)$. The offset may additionally use the indicated map at $(i,j)$. The tuple at $i$ is shared across all its incidences. A test specifying the common map is not a prescription of an independent offset witness.

Only the affine actions arising from actual path comparisons, stationary normal sections and their retained coefficient operations are needed. In particular an arbitrary new unbounded-support linear functional is not an extra literal operand.

---

<a id="3_interfaces/1_model::lem::kernel_order"></a>`lem::kernel_order` << [def::roles](#3_interfaces/1_model::def::roles), [def::system](#3_interfaces/1_model::def::system), [def::reading](#3_interfaces/1_model::def::reading)

**Lemma (Decorated kernels are subnormal).**
In the kernel of the top, the subgroup fixing a decorated path is subnormal, meaning that it is reached by a chain of subgroups each normal in the preceding one. The same holds if one next takes the kernel on a designated stationary reading or its indicated linear image at that path. This conclusion persists for intersections of such fixed lists, restrictions to subgroups, and images under homomorphisms.

**Proof.**

Order the requirements along the path. Once the parent and its preceding readings are fixed, identity on its stationary alphabet is a kernel of a permutation action. At an affine parent the remaining action is by translations. These act freely unless trivial, so fixing one child is the translation kernel. At a fixed decorated endpoint a further map requirement of the stated kind is another kernel. Each subgroup is therefore normal in its predecessor.

Intersection with a subgroup preserves this chain of normalities. If $U,W$ are subnormal in $H$, intersect a chain from $H$ to $U$ with $W$ and concatenate with a chain from $H$ to $W$. This proves the finite intersection claim. A homomorphism sends each normal step to a normal step on its image. This argument does not apply to an arbitrary point stabilizer on a stationary alphabet. $\blacksquare$
