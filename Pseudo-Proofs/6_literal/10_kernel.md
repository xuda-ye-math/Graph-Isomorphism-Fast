---
namespace: 6_literal/10_kernel
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../3_interfaces/1_model.md
  - ../3_interfaces/2_records.md
  - ../3_interfaces/3_paths.md
  - ../3_interfaces/4_products.md
  - ../3_interfaces/6_contracts.md
  - 1_prefix.md
  - 2_affine.md
  - 3_packets.md
  - 4_frames.md
  - 6_links.md
  - 7_state.md
  - 8_field.md
  - 9_physical.md
---

# Solving the literal extension problem

We assemble the literal extension algorithm of [HJ](../references.md#references::ref::HJ) with the field assertion and the coefficient comparisons as explicit inputs. To solve a pure translation, first project a family of selected zero tests to the shared movement. Then solve the remaining affine problem there and correct by a true shared-identity map. The first step can use different witnesses on different selected lists. The last correction must be one common correction on all slots.

We verify the groups passed to the comparisons, the execution order and the size of the stored preimages. Costs are deterministic bit costs.

---

<a id="6_literal/10_kernel::def::extension_oracles"></a>`def::extension_oracles` << [3_interfaces/1_model::def::entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry), [3_interfaces/1_model::def::cut](../3_interfaces/1_model.md#3_interfaces/1_model::def::cut), [6_literal/8_field::def::field_output](8_field.md#6_literal/8_field::def::field_output), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [3_interfaces/6_contracts::def::comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison)

**Definition (Inputs to the reduction).**
Take the literal input of [entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry) at a sufficiently large $x$. Fix the constants in the height and length bounds of [field_output](8_field.md#6_literal/8_field::def::field_output). We use the following two inputs.

1. The field output of that definition on the literal histories of [history](7_state.md#6_literal/7_state::def::history), including the prime-to-coefficient ambiguity case for the ordered test. The witnesses for its bounds are mathematical assertions. The algorithm needs the actual index lists, groups, kernels and row spaces specified there.
2. The prescribed-position and general affine comparisons in parts 2 and 3 of [comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison), with the stated costs and fixed polynomial admission floors of [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes). These calls have an absolute retained exponent depending on the initial retained conventions, compact order coefficient polynomial in $x$, and the parameters counted in $U$ bounded by a fixed polynomial in $2+x+B_0$.

For the physical part of the first input the presentations available are those of [placement](9_physical.md#6_literal/9_physical::thm::placement). One uses the actual observations of the initial entry or of the compatible later measurement in question. These data do not themselves assert the field bounds.

---

<a id="6_literal/10_kernel::lem::admission"></a>`lem::admission` << [def::extension_oracles](#6_literal/10_kernel::def::extension_oracles), [6_literal/7_state::def::history](7_state.md#6_literal/7_state::def::history), [6_literal/2_affine::def::return](2_affine.md#6_literal/2_affine::def::return)

**Lemma (The actual groups passed to the two comparisons).**
Suppose the preceding operations on a history have given complete answers, with the live counts of [retained](7_state.md#6_literal/7_state::lem::retained). Then the comparisons needed for the fixed-position routines, the coefficient evaluations and the two returns to the true reference meet the hypotheses of the second input in [extension_oracles](#6_literal/10_kernel::def::extension_oracles).

**Proof.**

For a fixed group of positions use the genuine whole-map domains of [fixed](1_prefix.md#6_literal/1_prefix::def::fixed). The prescribed higher action lies in a subgroup of the compact coordinate times a medium group by [vertical](7_state.md#6_literal/7_state::lem::vertical). The fixed stationary maps of decorated roles at such an alignment have the same medium bound. Each specified linear image without a separate faithful action can be used through its given whole-map preimage.

The top-identity image on any of the retained domains for [narrow](1_prefix.md#6_literal/1_prefix::lem::narrow) is low at $\rho$, so can also be used for the position operation. A diagonal with a second copy, and the disjoint action on two compact coordinates when needed, change the log-order coefficient by only a fixed factor. The legal objects of the position test have composition and inverse on these actual map tables. Restriction to a smaller permitted coset uses its full maps.

For the affine calls in [affine_return](2_affine.md#6_literal/2_affine::prop::affine_return) one uses the actual top or a whole fixed-role projection. Its kernel over the compact coordinate is low at $\rho$, hence fine since $\rho\le\gamma$. This follows from [vertical](7_state.md#6_literal/7_state::lem::vertical) by retaining that coordinate in each projection. Its second action is medium by the same lemma. In particular these bounds do not use a new faithful permutation action on the set of values of an affine shift.

For the separate update of the envelope at a returned raw affine zero in [boundary](7_state.md#6_literal/7_state::prop::boundary), take the retained joint image of $T$ on the original slot readings. With compact coordinate $1$ this entire fine image is the second coordinate and also the kernel over the compact coordinate. The original affine action, including the offsets relative to the specified origins, factors through it. Its witnesses are given in part 2 of [coefficients](7_state.md#6_literal/7_state::lem::coefficients). The support requirement is empty even on further restrictions of the trivial compact coordinate. Thus part 3 of [comparison](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::comparison) applies to this update.

For the affine return, the permutation witnesses, the decorated kernel condition and the corresponding linear readings for a common tuple are supplied by [coefficients](7_state.md#6_literal/7_state::lem::coefficients). A fixed evaluation uses a genuine subquotient on its aligned grade by [fiber](2_affine.md#6_literal/2_affine::lem::fiber). At a trivial vertical type the action descends to the true top after removal of the vertical translations.

For a pure translation the entering residual direction has dual $D/D_+$ of [entrance](8_field.md#6_literal/8_field::def::entrance) and [eliminate](../3_interfaces/4_products.md#3_interfaces/4_products::lem::eliminate). For the packet with nilpotent ambiguity of order prime to $p$ it has dual $D/D'$ using the packet definition of $D'$ in [coprime](3_packets.md#6_literal/3_packets::prop::coprime). The support requirement in each case uses parts 3 and 4 of [field_output](8_field.md#6_literal/8_field::def::field_output), at the actual restricted group on which the evaluation is made and with its common lifts as there.

In a current evaluation the tested grade can be smaller than the original direction. We use the given guarantee on its corresponding restrictions. Thus the affine call has all three requirements of second-coordinate size, witness and support. The argument uses the true group after its predecessors, without extending an affine action across an omitted point clause. $\blacksquare$

---

<a id="6_literal/10_kernel::lem::selection"></a>`lem::selection` << [def::extension_oracles](#6_literal/10_kernel::def::extension_oracles), [6_literal/8_field::def::entrance](8_field.md#6_literal/8_field::def::entrance), [6_literal/8_field::def::marked](8_field.md#6_literal/8_field::def::marked), [6_literal/8_field::def::augmented](8_field.md#6_literal/8_field::def::augmented), [6_literal/1_prefix::def::prefix](1_prefix.md#6_literal/1_prefix::def::prefix), [6_literal/2_affine::def::return](2_affine.md#6_literal/2_affine::def::return)

**Lemma (Exact return from an indexed family).**
At a pure translation of height $s$, suppose that all strictly shorter comparisons and the literal selected-sublist comparisons at this entrance can be performed. Then the pure translation is solved using these comparisons and the two inputs of [extension_oracles](#6_literal/10_kernel::def::extension_oracles). The answer is the original raw zero test in the entering system. Its temporary projections are not extra conditions required at a subsequent restart.

**Proof.**

Work before the new zeros. Use the attained true maps and their narrowed envelope as in [boundary](7_state.md#6_literal/7_state::prop::boundary). At this time compute $A_0,B$ and their full displacements. Since $m(B)=1$ the displacements are homomorphisms there and their images are the $\mathbb F_p$-spans of the displacements of generators. Form $D,D'$ at this entrance.

Use [detector](8_field.md#6_literal/8_field::lem::detector). If $R=1$ take no selections and put $D_+=0$. In the moving case perform the prescribed split of [marked](8_field.md#6_literal/8_field::def::marked). The branches are transported by their representatives and each is a full comparison for its candidate subgroup. A split at the top leaves $A_0,B$ unchanged. Use the full word family in that branch. In the stationary case use [augmented](8_field.md#6_literal/8_field::def::augmented) with all its actual anchor addresses and their original subsets. In either of the latter cases write $u$ for a selector and $J_u$ for its selected sublist. Compute

$$
          D_+=\sum_u \bigl(D'\cap\mathcal M[J_u]^*\bigr)
$$

where duals of the selected sums are included by zero extension. These spaces refer to the original family of positions. They can be computed by elimination using generators of the translation groups, independently of success at any selected zero.

For each selector alignment prescribe the indicated move on the **literal** comparison. The added data are determined by $\sigma$ by [pins](8_field.md#6_literal/8_field::lem::pins). Solve the zero condition on the entire selected sublist there with that alignment. At entrance to that child the comparison is this literal system with the stated pins.

It does not inherit a second copy of the omitted ordered equations of the true reference. Its kernel at the original shared identity is $B$ and its linear action there is trivial on the selected summands. A child with empty selection uses just its original comparison and prescriptions. An impossible alignment gives an empty entry. Include the actual homogeneous entries as well.

Use the indexed comparison of [prefix](1_prefix.md#6_literal/1_prefix::lem::prefix) on the completed tables. A marked word is read through the higher action, with its prescribed order, type and lengths. An augmented index is read through its actual original paths, including the stipulated sibling and coefficient qualifications. At a prescribed path step the actual stationary map can be taken higher.

A specified affine child and the preceding data determine the corresponding shift. The remaining qualifications are the higher or actual path readings in [pins](8_field.md#6_literal/8_field::lem::pins) and [coefficients](7_state.md#6_literal/7_state::lem::coefficients). No new independently moving local frame is used as a bare sibling. In particular any tests on moving incidence names at a fixed pair were grouped into one position comparison by [pairs](1_prefix.md#6_literal/1_prefix::cor::pairs).

The terminal comparison for each $u$ supplies a single witness including all its coupled slots. At the final merge use the designated true reference. Share all of $\sigma$, which includes the actual higher pins of the pure comparison. The common movement is a variable throughout this projection. The work of achieving it consists of the fixed operations and strictly shorter comparisons of the prefix procedure.

To see exactly what has been tested, let $a$ be a true reference map with shared value $\sigma(a)$. Denote by $J_{\sigma(a)u}$ the target sublist at the image of selector $u$. On the target side the kernel of the literal comparison at fixed $\sigma$ is $B$. Thus

$$
 \begin{aligned}
 &\text{there is a zero witness over }\sigma(a)\text{ at every }u\\
 &\quad\Longleftrightarrow\quad
     \operatorname{pr}_{J_{\sigma(a)u}} d(a)\in
         \operatorname{pr}_{J_{\sigma(a)u}} d(B)
                 \quad\text{for every }u\\
 &\quad\Longleftrightarrow\quad d(a)\in D_+^\perp
 \end{aligned}
$$

by [eliminate](../3_interfaces/4_products.md#3_interfaces/4_products::lem::eliminate), with $D_+$ taken at the target. This includes the empty selection case. All of the true $A_0$ is still available as the shared-identity image on the reference. Each of its maps has displacement in $d(B)$ and the other witnesses can use the identity above shared identity. Use the actual witnessing product for the attained comparison. Its reference affine direction is now

$$
                       D_+^\perp/d(A_0) .
$$

On its dual use the exact sequence of [eliminate](../3_interfaces/4_products.md#3_interfaces/4_products::lem::eliminate), always with the previously computed spaces. In the moving branch $D'/D_+=0$ by the field output. In every branch [admission](#6_literal/10_kernel::lem::admission) applies.

Apply the pure form of [affine_return](2_affine.md#6_literal/2_affine::prop::affine_return) with $E=D_+$. On the witnessing product each current shared-identity element has its reference in the earlier $B$. The linear invisibility hypothesis therefore persists. At this height the fixed evaluations use only the fully invisible tables. The final correction uses the original $A_0$ and all its true lifts.

Return in the original group, retaining precisely its entering predicates and the literal zeros on the original family. Where there was a split, finish this calculation separately in every branch, undo the identifications and merge by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). Branches covered the admitted higher motions and added no permanent equations beyond these zeros. This proves the claim for both homogeneous groups and the cross. $\blacksquare$

---

<a id="6_literal/10_kernel::lem::termination"></a>`lem::termination` << [def::extension_oracles](#6_literal/10_kernel::def::extension_oracles), [6_literal/7_state::def::history](7_state.md#6_literal/7_state::def::history), [6_literal/1_prefix::def::prefix](1_prefix.md#6_literal/1_prefix::def::prefix)

**Lemma (The nesting and the retained domains).**
The literal comparison has a well-founded execution under [extension_oracles](#6_literal/10_kernel::def::extension_oracles). The number of simultaneously live strictly nested comparisons is bounded by a fixed polynomial in $2+x+B_0$. The retained powers needed in [admission](#6_literal/10_kernel::lem::admission) and [retained](7_state.md#6_literal/7_state::lem::retained) are bounded independently of that polynomial. Intermediate ordered tests have the designated domains of [boundary](7_state.md#6_literal/7_state::prop::boundary).

**Proof.**

Freeze the synchronized paths on the original orbits with $u=\alpha$. There are at most $H_*=O_a(\sqrt x)$ nontrivial heights, allowing the terminal padding of [history](7_state.md#6_literal/7_state::def::history), by [cost](../3_interfaces/3_paths.md#3_interfaces/3_paths::lem::cost). At a fixed height use [order](7_state.md#6_literal/7_state::lem::order). We detail the possible recurrences.

* The pure operation of [selection](#6_literal/10_kernel::lem::selection) can require selected literal subsets at the same height. Enter those tests on their original literal systems before a new zero projection. Each nonempty continuation preserves the same raw characteristic and is itself pure.

  Part 2 of [field_output](8_field.md#6_literal/8_field::def::field_output) bounds the length of a chain by $O_a(x)$. Empty selections terminate immediately. Different selectors are separate calls, followed by the projection over their completed answers. All recursive calls during this projection or the pure fixed evaluations have strictly shorter shared height.
* The central discrepancy steps of [blind](1_prefix.md#6_literal/1_prefix::lem::blind) and [marks](1_prefix.md#6_literal/1_prefix::lem::marks) call pure translations. The prime-to-coefficient packet first uses pure translations in its pinned comparisons. The matches and second affine return can use the central steps. Its affine direction has the original packet dual of [admission](#6_literal/10_kernel::lem::admission). An active elementary packet uses these operations with its local map prescribed in the anchored test. It has the required ambiguity by [anchor](3_packets.md#6_literal/3_packets::lem::anchor).
* A general local-map task uses these operations and the anchored frame and link computations of [progress](6_links.md#6_literal/6_links::cor::progress). An unrestricted shared-linear task can now apply that local-map routine. A restart on the same domains retains its attained restriction, after finishing the work for the previous strict change. Its decreases use [progress](6_links.md#6_literal/6_links::cor::progress).

  Successive affine grades have the strict dimension descent of [affine_return](2_affine.md#6_literal/2_affine::prop::affine_return). Within an anchor or blind test, a longer central series, a further orbit, a propagating set of reached vertices or more incidences give successive steps on the same lists. They produce no recursive call to a fresh copy of their enclosing task at the same height.

There are two independent reasons an outstanding call can proceed to the same kind of task. A shorter comparison decreases the shared height. A pure selected child at the same height advances one step along a bounded chain. Together with the order of the other operations this proves termination. Equivalently one can induct upwards on the shared height, at each height first using induction backwards along the bounded chains of selected calls for the pure operation. The central, packet, local and shared-linear calculations then follow in order. At zero shared height the shorter calls are absent.

For counting live locations we may charge separately every prefix level still being processed. An ordinary index contains a bounded number of original path endpoints with their qualifying labels, so has length $O_a(1+H_*)$ when the paths are read in order. A marked prefix has length $O_a(1+B_s+\operatorname{poly}_a(x))$ including type indicators.

There are only a bounded number of nested kinds of ancillary comparisons between the transitions just listed. Parallel comparisons use their own disjoint copies. Let $b$ bound the number of successive levels for a single index, including type and terminal letters. Allowing all these levels even at each step of a selected chain gives $O_a((1+H_*)(1+x)(1+b))$ locations on a nested calculation, polynomial in $2+x+B_0$. In particular serial restrictions on the same tables are implemented iteratively. The proof depth of [depth](9_physical.md#6_literal/9_physical::lem::depth) has a different use and is not an estimate for the number of computations at a table.

At any one nested location the new stipulated positions, active slot family and active roles are on the original lists of [retained](7_state.md#6_literal/7_state::lem::retained), part 1. This bound on a single list works before bounding the number of live families, as in [rank](8_field.md#6_literal/8_field::lem::rank). During a selected chain the surviving list is a sublist of the original one. A prescribed word is a restriction through the top, and an augmented pin uses its actual original positions.

During a shorter comparison the new active roles use the original parents and the one immediate sibling. At a given raw affine operation the ordered grades use that same list and no more than its original dimension many successive grades. Each such dimension is $2^{O_a(k)}$ by [rank](8_field.md#6_literal/8_field::lem::rank). Additional lists or higher coordinates currently live are from the nested locations just bounded. Completed private computations do not contribute new active lists on this reference.

Consequently a disjoint union of all these actual retained presentations has degree $2^{O_a(k)}$ at the common floor. Indeed $\log(2+B_0)=O_a(x^4)$, so the polynomial count of nested locations costs $O_a(x^4)$ in the logarithm, absorbed in $O_a(k)$. This verifies the live conditions of [retained](7_state.md#6_literal/7_state::lem::retained) and [boundary](7_state.md#6_literal/7_state::prop::boundary).

One can apply the same count to an initial segment of a calculation, up to a proposed first excess of live locations. The single-list estimates hold there, and the subset bound applies already to these nonempty successive selections on their entering systems. The nesting count above prevents such an excess. This establishes the bounds without presupposing admission for a longer, uncontrolled sequence of calls. $\blacksquare$

---

<a id="6_literal/10_kernel::lem::complexity"></a>`lem::complexity` << [def::extension_oracles](#6_literal/10_kernel::def::extension_oracles), [6_literal/7_state::def::history](7_state.md#6_literal/7_state::def::history), [3_interfaces/1_model::def::cut](../3_interfaces/1_model.md#3_interfaces/1_model::def::cut), [1_basics/1_model::def::scale](../1_basics/1_model.md#1_basics/1_model::def::scale)

**Lemma (Auxiliary degrees, total calls and bit length).**
Let $I_0$ denote the original input length. Under [extension_oracles](#6_literal/10_kernel::def::extension_oracles), there is an implementation with auxiliary log degree at most $P(2+x+B_0)k$ and parameters counted in $U$ of [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes) at most $P(2+x+B_0)$, for a fixed polynomial $P$. With each call to part 2 of [extension_oracles](#6_literal/10_kernel::def::extension_oracles) counted as one operation after the preparation of its input, the work and number of calls are bounded by

$$
              (I_0+2)^{O(1)}
              2^{P(2+x+B_0)\,k\log(2+k)} .
$$

The descriptions kept by the literal reduction after initial compression, including prepared inputs and compressed answers but excluding workspace within the retained calls, have log length at most $P(2+x+B_0)k$, enlarging $P$ if needed. The total time including the retained operations is

$$
              (I_0+2)^{O(1)}\,2^{O_a(k^2/x)}
$$

for sufficiently large $\log k\ge c_* x^4$.

**Proof.**

1. **Explicit presentation.**
   Write $u_0=2+x+B_0$. Use [low_cover](../3_interfaces/1_model.md#3_interfaces/1_model::lem::low_cover) at entry if needed, with polynomial cost in $I_0+2$. In the initial input replace repeated colors by indices, compress the given generator lists and evaluate all specified images on a compressed list. Keep the original domain to lift the final permutations. Extra supplied color lengths, generator lengths and their input processing cost only a polynomial in $I_0+2$.

   The bounds of [entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry) on explicit auxiliary domains, incidences and table lengths give log size $\operatorname{poly}_a(u_0)k$ after this normalization, since $2^{x^4}$ fits this polynomial. This same polynomial bounds the number of successive letters in one initial index or marking word. The full table may contain exponentially many entries. A bounded input clause can use its full ordered table on its indicated operands. An addressed variable-arity entry uses its actual individual links. No new set of all tuples of that arity is formed.

   On a fixed auxiliary degree $m$ store each group by a compressed list on its actual domain. For example a generating list compressed to length at most a fixed polynomial in $m$ exists by adjoining only independent generators, since $\log |{\rm Sym}(m)|\le m\log m$. At a projection store generators on the joint domain or the lifts of compressed generators and the old kernel.

   Compute with the actual permutations and their indicated images using [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). Products of previously returned words can be evaluated there before another restriction. If programs in the initial generators are required, obtain them on the original input group by constructive membership at the end. This avoids nested expansions of program lengths.

2. **Lists and degrees.**
   An ordinary index or any of its prefixes uses at most $O_a(1+H_*)$ successive choices from retained alphabets. By [field_output](8_field.md#6_literal/8_field::def::field_output) the log counts for a field comparison, including all marked or augmented prefixes, are at most

   $$
       O_a(k(1+B_0))+\operatorname{poly}_a(x)\log(2+k)
   $$

   with the last term allowing the outer branches. All fixed tuple powers of these lists, including the required source and target pairs, have log size $\operatorname{poly}_a(u_0)k$. Even when constructing one table from its immediate child tables the copies are on disjoint domains. A product of at most $N$ such pieces of degree at most $m$, with additional coordinates of degree $m_1$, has degree at most $Nm+m_1$. The factor from a new copy family therefore **adds** $\log N$ to a bound for the log degree, apart from the separate new alphabets.

   These statements apply to all copies with their full preimages in [returned](../3_interfaces/4_products.md#3_interfaces/4_products::lem::returned). A fixed-arity tuple enumeration on an auxiliary domain can be performed as temporary data. Its tuples need not be retained as the ambient degree at every subsequent step. New permanent position lists come from the original path and role lists, prescribed projections on retained alphabets, and the stated disjoint products.

   In particular a simultaneous pair test uses a joint action induced from the two actual domains. A returned group is compressed on its entering domain before any new restart. A completed prefix item, while needed in its parent table, can retain the disjoint copies representing it, with their incidence to that item.

   More explicitly let $L$ be the largest child log degree $\log(2+m)$ at a product and $m_1$ the degree of its additional coordinates. For $N\ge1$ pieces the new log degree is bounded by

   $$
       \log(2+Nm+m_1)\le 1+\max\{\log N+L,\ \log(2+m_1)\}.
   $$

   Apply this to the largest child at every product. The exponent on $m$ in the degree update is one.

   Thus a polynomial number of live locations and intervening prefix levels by [termination](#6_literal/10_kernel::lem::termination) costs at most $\operatorname{poly}_a(u_0)k$ in the auxiliary log degree. This bound uses addition down each path in the copy construction. For example, even charging all prefix levels of a marked product the entire list count at each level costs at most a polynomial in $u_0$ times $k$. There is no additional iterated fixed power of the hidden degree.

   On one raw family, matrices and their flags use dimension $2^{O_a(k)}$ by [rank](8_field.md#6_literal/8_field::lem::rank). The primes, actual alphabets, frame lists, coefficient covers and projected maps have retained bounds by [retained](7_state.md#6_literal/7_state::lem::retained) and [coefficients](7_state.md#6_literal/7_state::lem::coefficients). The field operations use the original spaces to compute the row sums. Retain a basis after adding a subspace.

   Linear arithmetic and evaluation of the permutation and matrix homomorphisms have fixed polynomial costs in the corresponding descriptions and characteristics. Tables can be stored by one compressed coset per actual ordered pair on its indicated domain. Include the compression of a returned group on its entering domain in the retained operation. Its polynomial cost in input and output length preserves the retained time bound. Successive affine grades use a flag and matrices on their original family. A strict group restriction is recorded by its result on the same domains.

   Permanent literal predicates and their incidence can be kept once at their actual occurrence, with earlier occurrences referenced on a copy or copied along with it. A new table entry keeps the indicated image, kernel or projected condition on that domain. It need not contain nested descriptions of the computational searches producing its generators.

   It follows that internal log lengths are at most $\operatorname{poly}_a(u_0)k$. The auxiliary coefficients in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes) are polynomial in $u_0$. The inverse cuts and the compact order coefficient are polynomial in $x$ and the support parameter is at most $B_0$. The retained constants are fixed by [termination](#6_literal/10_kernel::lem::termination).

3. **Branches and iterations.**
   Apart from shorter or nested calls, the prefix algorithm uses the actual pairs of prefixes and immediate siblings, the prescribed pin trials and successive next-map stages. Their total number for a product is bounded by a polynomial in the list population and the number of heights. At a fixed table the strict decreases in [progress](6_links.md#6_literal/6_links::cor::progress) are polynomial in the degree and explicit sizes.

   This count uses the original permanent domains of that task. More specifically a strict group restriction costs at least one unit of log order and a nonempty legal entry shrinks by at least a factor two at a strict restriction. Further tests in a chief series are bounded by the corresponding log order. Linear flags and successive grades have length bounded by their original dimensions. Frame closures use the fixed lists of [frames](4_frames.md#6_literal/4_frames::lem::frames).

   In one traversal the reached set only increases. A new traversal at a strict restriction is charged to that restriction. All loops here can use one permanent continuation with its attained restrictions. In particular when a fixed set of cases for a pinned image has to be combined, complete that particular test, take the union or the projected restriction as specified, and continue on the compressed answer.

   Consequently the number of immediate nested calls and the ordinary work at one location are bounded by

   $$
                  2^{\operatorname{poly}_a(u_0)\,k\log(2+k)} .
   $$

   This includes the local field cost of [field_output](8_field.md#6_literal/8_field::def::field_output). A sequence of strict changes of one table makes at most its stated polynomial number of such batches. It does not branch into independent future restarts. The two homogeneous calculations, possible transport of a cross, and the original orbits add factors with logarithms within the same bound.

   Multiplying the call bounds down the polynomially many nested locations of [termination](#6_literal/10_kernel::lem::termination) gives the asserted ordinary estimate. Processing the prefix tables in order of decreasing prefix length allows one to count each pair once per table, even when its answer is used on many copies.

4. **Admission and total time.**
   Take one fixed polynomial majorizing these bounds. Since

   $$
               \log u_0=O_a(x^4),
   $$

   we can choose $c_*$ after the polynomials so all the required $U^{O_a(1)}$ floors hold and

   $$
           xP(u_0)\log(2+k)\le k .
   $$

   For instance bound all the needed fixed powers of $u_0$ by $k^{1/4}$ at this floor and use $\log(2+k)\le k^{1/2}$ for large $k$. Each retained call therefore costs $2^{O_a(k^2/x)}$ times a polynomial in its explicit length by hypothesis. The product of the ordinary count and the maximum such time gives the stated bound after adding their logarithms. The exponent on $I_0+2$ is fixed by the initial and final processing and the compressed calculations above. $\blacksquare$

---

<a id="6_literal/10_kernel::thm::kernel"></a>`thm::kernel` << [def::extension_oracles](#6_literal/10_kernel::def::extension_oracles), [3_interfaces/1_model::def::entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Theorem (Literal extension from field and coefficient comparisons).**
Suppose [extension_oracles](#6_literal/10_kernel::def::extension_oracles) holds. For the literal input of [entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry) at $\log k\ge c_*x^4$, with $c_*$ sufficiently large after the fixed constants, one can compute the complete string answer, including the two homogeneous groups and all preimages on the entering domains, in deterministic time

$$
                 2^{O_a(k^2/x)}(I_0+2)^{O(1)}.
$$

Here $I_0$ is the input length. The use of higher coordinates has the original compact projection, with fixed-power retained degree conventions throughout. In particular the input does not have to supply faithful retained actions for arbitrary quotients formed during the comparison.

**Proof.**

Use the synchronized paths of [paths](../3_interfaces/3_paths.md#3_interfaces/3_paths::lem::paths) on the original transitive orbits of query positions, including their transports to the other side. A comparison of terminal colors on all interpreted copies is the original string condition by the unique interpretation.

Process the original orbit families successively, retaining all previously completed raw equations. An empty family contributes no restriction. The admissible kernel at the entrance is recognized by the supplied predicates, including the indicated chart decoders and incidences as in [recognition](../3_interfaces/2_records.md#3_interfaces/2_records::lem::recognition).

At every subsequent call use [boundary](7_state.md#6_literal/7_state::prop::boundary) on the designated system. The restrictions of its two groups give the original shared actions and genuine local roles. At a pure translation [selection](#6_literal/10_kernel::lem::selection) gives the exact return in the order of [termination](#6_literal/10_kernel::lem::termination). The other affine return uses [coprime](3_packets.md#6_literal/3_packets::prop::coprime) and [affine_return](2_affine.md#6_literal/2_affine::prop::affine_return), with the original packet dual.

The anchored tests, strict restarts and nonabelian frame equations now solve the local-map and shared-linear tasks by [progress](6_links.md#6_literal/6_links::cor::progress). All the fixed-address and affine operations in this induction are admitted by [admission](#6_literal/10_kernel::lem::admission). At each smaller height the local-map procedure compares the next stationary maps and the pure translation procedure compares the next shifts by their covector evaluations. These are the two shorter comparisons required in [prefix](1_prefix.md#6_literal/1_prefix::lem::prefix), so the induction covers each height up to the full terminal tasks.

Every change to a comparison restricts its genuine solution set, or computes and lifts its specified image. Retain a successful representative with the complete homogeneous group, and on a failed cross keep the two self-comparisons. By [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer) the returned maps are exactly the required ones on the entering domains. Apply [complexity](#6_literal/10_kernel::lem::complexity) for the claimed bit time. $\blacksquare$
