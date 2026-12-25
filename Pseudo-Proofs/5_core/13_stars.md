---
namespace: 5_core/13_stars
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../3_interfaces/1_model.md
  - ../3_interfaces/2_records.md
  - 10_exhaustion.md
  - 11_second.md
  - 12_controllers.md
  - 2_retained.md
  - 3_auxiliary.md
  - 5_charts.md
  - 6_series.md
  - 7_progress.md
  - 8_above.md
  - 9_links.md
---

# The nonalternating comparison reduction

We assemble the star recursion of [HJ](../references.md#references::ref::HJ). Its endpoints are comparisons with a low kernel. One format has a literal description and the other permits a group specified only on generators.

Three types of calls must be distinguished when counting the work.

- A **restart** uses a proper subgroup and the same query. It has just one continuation.
- An **advance** is a new ordinary comparison that increases the first nonlow index, decreases the orbit weight at that index, or reaches a low kernel.
- A **temporary comparison** tests tags for an outer equation. Its layers increase strictly within one attempt. Individual temporary stars go directly to low-kernel calls. Before using a full tag comparison to restart, we restore the inner corrections and obtain the recognition needed in the literal case.

---

<a id="5_core/13_stars::def::terminals"></a>`def::terminals` << [5_core/6_series::def::state](6_series.md#5_core/6_series::def::state), [3_interfaces/1_model::def::entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Definition (Entrances and terminal calls).**
Use the thresholds of [cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts) and a fixed retained coefficient $A\ge1$. The input has $E_0=K_0$ given on a faithful set $X$ of size at most $2^{Ak}$. It has the alternating bound. The string domain is a supplied $E_0$-set $Y$ of size at most $2^{Ak}$. Use the comparison convention of [transport](../1_basics/1_model.md#1_basics/1_model::def::transport), including an actual initial identification when the allowed maps are a coset. In the following two modes the terminal request is the corresponding special case of [entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry) with trivial second factor.

1. **Literal.** Set $u=\rho$. At entrance there is literal recognition of $K_0$ on $X$ by predicates of bounded absolute arity, with their incidence data. Each point of $Y$ has a bounded-arity $K_0$-equivariant decoder as in [state](6_series.md#5_core/6_series::def::state). Use an initial description of at most $2^{Ak}$ bits, increasing the fixed $A$ if needed. At a terminal $K\triangleleft E\le E_0$ is low at $\rho$, is still literally recognized on $X$, and the terminal string has such decoders for $K$.
2. **Generated.** Set $u=\gamma=1/x$. At entrance $E_0$ is medium. Arbitrary supplied retained string actions are allowed. At a terminal $K\triangleleft E\le E_0$ is fine, and the attained parent is medium. Neither predicates nor decoders are requested.

At either terminal the parent is the supplied faithful compact action $H=E/K$ with log order at most $C_A u^{-4}k^2$. The faithful degree, string degree and the bit length after normalization are bounded by $2^{A' k}$ with fixed $A',C_A$ depending only on the entering constants. The requested answer is a complete comparison in the actual allowed maps, with all preimages in those maps. Write $T$ for the maximum time of one such request at the bounds furnished by this reduction.

---

<a id="5_core/13_stars::lem::step"></a>`lem::step` << [def::terminals](#5_core/13_stars::def::terminals), [5_core/8_above::def::calls](8_above.md#5_core/8_above::def::calls), [5_core/10_exhaustion::def::task](10_exhaustion.md#5_core/10_exhaustion::def::task)

**Lemma (Reduction at a current state).**
At a current ordinary state with nonlow kernel one can compute the transporter or obtain one necessary strict restriction supporting a restart on the same ordinary query. The procedure uses advanced ordinary calls, terminal requests, compact comparisons and retained operations. No recursive call at unchanged order is needed inside a temporary comparison.

**Proof.**

1. **Start the ordinary layer.** Compute the first nonlow layer $i$ of [weight](7_progress.md#5_core/7_progress::def::weight) and take the ordinary stars of [star](7_progress.md#5_core/7_progress::def::star). The layer has nonempty socle above $B_i$ by [depth](6_series.md#5_core/6_series::lem::depth) and lowness of $M_{i-1}$. Indeed an empty socle would give $M_i=B_i$, a low extension of a low group. Compute all the star tables by [promotion](7_progress.md#5_core/7_progress::lem::promotion). In particular the kernel for reading a finished star is the one over the parent before promotion. Apply [alternatives](10_exhaustion.md#5_core/10_exhaustion::thm::alternatives).

2. **Responses to a layer.** Failure means the present transporter is empty. A necessary strict result gives the claimed restriction, using [restart](7_progress.md#5_core/7_progress::lem::restart) in the ordinary state. If we have source correctors, apply [normalize](12_controllers.md#5_core/12_controllers::lem::normalize). At $i$ this gives the desired transporter. The rule for later layers is given below.

   If a second action is obtained at a layer $r$, apply [setup](11_second.md#5_core/11_second::lem::setup). Besides failure or a strict restriction, the remaining outcome is the equation of [equation](11_second.md#5_core/11_second::def::equation) with all its $\beta_j(K_j)$ containing the corresponding inner groups. Take the invariant family in [controller](12_controllers.md#5_core/12_controllers::def::controller). By [unique](12_controllers.md#5_core/12_controllers::lem::unique) it has a common controlling layer $t>r$.

   Apply [moves](12_controllers.md#5_core/12_controllers::lem::moves). Unless this gives the strict exit or failure, construct the temporary stars of [temporary](12_controllers.md#5_core/12_controllers::def::temporary) at $t$ and solve all their pair comparisons by [direct](12_controllers.md#5_core/12_controllers::lem::direct). These meet the hypotheses of [alternatives](10_exhaustion.md#5_core/10_exhaustion::thm::alternatives). Apply that theorem to them and repeat step 2.

3. **Return from a temporary layer.** At any such layer the tag transport is necessary for the original ordinary task. Indeed a solution at the preceding layer transports all its second actions, hence satisfies the full two-action equation and in particular every selected outer equation. This proves necessity by induction over temporary layers. The direct solves only compute tables. They leave the original allowed group intact for all necessary restrictions.

   If the later layer gives source correctors, [normalize](12_controllers.md#5_core/12_controllers::lem::normalize) supplies the full tag comparison in the original $E$. By [lift](11_second.md#5_core/11_second::lem::lift) this gives failure or a strict necessary restriction in $E$ for the preceding equation. Even if every element satisfies the tag test, the lifted equation is proper because a pure inner at a selected index violates its homogeneous version. This already suffices to restart the ordinary query.

   One need not solve the other pending temporary queries. The same immediate return applies to every other strict exit. Further second actions use strictly increasing layer indices and thus cannot continue indefinitely. This proves the reduction and the asserted order of calls. $\blacksquare$

---

<a id="5_core/13_stars::lem::size"></a>`lem::size` << [def::terminals](#5_core/13_stars::def::terminals)

**Lemma (Uniform retained bounds).**
On each path of the reduction there are $O_A(u^{-4})$ ordinary advances, each adding at most $O_A(k^2)$ to the log order of the compact parent. The terminal bounds in [terminals](#5_core/13_stars::def::terminals) hold. Between two advances the number of direct operations and comparisons, of potential advanced children and of terminal requests is at most $2^{O_A(k)}$, counted before the time of the individual compact comparisons and terminal requests. After initial input normalization all direct permutation data have size at most $2^{O_A(k)}$.

**Proof.**

1. **Domains.** The frozen series has $d=O_A(u^{-1})$ intervals by [depth](6_series.md#5_core/6_series::lem::depth). The sets $\Sigma_t$ and the actual letters have decoders on at most six original points by [cut](6_series.md#5_core/6_series::lem::cut). Their sizes, and all fixed powers used in the diagram comparisons, are at most $2^{O_A(k)}$.

   The outer products use a bounded number of factors, each of order $2^{O_A(u^{-2})}$ by [supplement](5_charts.md#5_core/5_charts::lem::supplement). Their size is retained at a polynomial floor in $1/u$. The palette used with them consists only of occupied labels on the displayed occurrences by [outer](8_above.md#5_core/8_above::lem::outer). In particular it has at most their retained number of elements.

   A new ordinary domain is a subset of the preceding query, a bare predicate domain on bounded tuples of $\Sigma_t$, a graph of the oriented occurrences and their occupied palette, or the tag domain of [tags](11_second.md#5_core/11_second::def::tags). All the fresh domains in this list are built directly at the original scale from $X$.

   Their tuple lengths are independent of the preceding query. Computation of the star tests can use the old query explicitly without making it a coordinate of the new one. This gives one fixed degree coefficient for all ordinary domains, independent of the number of calls.

2. **Progress and compact orders.** By [orbit](7_progress.md#5_core/7_progress::lem::orbit) the maximum weight parameter at any first nonlow interval is $O_A(u^{-3})$ on these domains. By [monotone](7_progress.md#5_core/7_progress::lem::monotone) and [step](#5_core/13_stars::lem::step), the first index can only increase and at a fixed first index the weight parameter drops at every advance. At any one of the $O_A(u^{-1})$ possible first indices there are at most $1+O_A(u^{-3})$ advances, including the exit to a later index or terminal. Thus the total number of advances is $O_A(u^{-4})$.

   The pre-existing parent can only shrink in a restriction. An ordinary promotion adds the single faithful chart of [promotion](7_progress.md#5_core/7_progress::lem::promotion), of log order $O_A(k^2)$.

   The temporary direct solve of [direct](12_controllers.md#5_core/12_controllers::lem::direct) adds at most one further such chart before its low-kernel call. Temporary layers use the ordinary parent again for each direct solve. The resulting disjoint union of retained faithful charts still has retained degree, and gives the claimed order bound starting with the trivial parent. In generated mode each parent is an image of a subgroup of the entering medium group, so all its sections are medium.

3. **Literal records.** All added predicates are separate tests on boundedly many decoded arguments. This includes pins, the $22$-tuple colors of [cut](6_series.md#5_core/6_series::lem::cut), the tests in [deficient](9_links.md#5_core/9_links::lem::deficient) and [linked](9_links.md#5_core/9_links::lem::linked), and the two-action test of [lift](11_second.md#5_core/11_second::lem::lift). The occurrences for a second action come from a bounded tuple of the original layer names, even when the diagram generating a value has undergone many squarings.

   The extra decoders use at most a bounded number of bases of length $21$ by [bases](../3_interfaces/2_records.md#3_interfaces/2_records::lem::bases). A new decoder is formed from these original tuple roles, or by restricting an existing decoder. Earlier defining predicates are retained individually. There is no recursive substitution of predicates into the arity of a later predicate. Thus every newly written test or decoder has an absolute arity bound on $X$.

   On a branch between advances there are at most $\log(|X|!)$ strict ordinary restrictions by [restart](7_progress.md#5_core/7_progress::lem::restart). There are at most $d$ temporary layers per attempt, and all star, diagram, occurrence, group and predicate constructions take a fixed power of the retained degrees in number and direct data size, including the proper drops inside [invisible](6_series.md#5_core/6_series::lem::invisible). Their product with the number of restrictions and advances still gives $2^{O_A(k)}$ direct data on a path.

   Compress generating lists on the actual retained actions using [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). Color names can be normalized to integer identifiers by sorting the original names and retaining a dictionary. In particular the initial normalization is polynomial in the input. An old predicate or decoder is copied or restricted and its name is retained. The tests added at any one location are bounded by the original domain estimates independently of the number of old records.

4. **Terminal admission and call count.** The preceding bounds give the asserted bit length with a fixed coefficient. In the literal format this gives fixed bounds on the log degree and log table coefficients at entrance to the terminal, within the $2^{x^4}$ allowance of [entry](../3_interfaces/1_model.md#3_interfaces/1_model::def::entry) for sufficiently large $x$.

   Kernel recognition is preserved by the literal clauses of all the restrictions and promotions. The generated case needs no recognition and has fine terminal kernel by the choice of $u$. Compact computations can always be returned by their representatives and compressed generators on the invoking domains, even if their internal auxiliary computations have larger size.

   Compute a transporter on one ordered pair by a single continuation after a strict result. In particular if this transporter fails there is no request for two extra recursive self-comparisons at every previous restriction. To obtain a complete answer, run the two homogeneous tasks and the cross task separately at the beginning of a comparison.

   Any direct call that needs all three results uses this convention at its own advanced or terminal entrance. Together with the fixed-power constructions counted above, the number of such children and of direct tests between advances is $2^{O_A(k)}$. $\blacksquare$

---

<a id="5_core/13_stars::thm::driver"></a>`thm::driver` << [def::terminals](#5_core/13_stars::def::terminals)

**Theorem (Nonalternating comparison).**
In either entrance mode there is a deterministic reduction returning a complete answer using at most

$$
                           2^{O_A(u^{-4}k)}
$$

terminal requests of the corresponding kind. With a precision parameter $s\ge1$, for $x$ sufficiently large and $k\ge (2+x+s)^{d_A}$ with a fixed $d_A$, the total time on bit length $I$ is at most

$$
               (I+2)^{O(1)}
                +2^{O_A(u^{-4}k)}\big(T+2^{k^2/s}\big).
$$

In particular $s=x$ suffices to keep the nonterminal log cost within $O_A(k^2/x)$ for both $u=\rho$ and $u=\gamma$.

**Proof.**
Start with the series of [intervals](6_series.md#5_core/6_series::def::intervals). A low kernel gives exactly a terminal, and a nonlow kernel uses [step](#5_core/13_stars::lem::step). After a strict result translate the target and return the restriction's transporter after restoring the representative. This gives the full original transporter, since every original solution was required to lie in the coset imposed.

When no strict result is needed the computations return the transporter with all required preimages. Termination follows from [size](#5_core/13_stars::lem::size) and the strict subgroup bound. Perform the two self-comparisons even for a failed cross, as in [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer).

Let $m=O_A(u^{-4})$ bound the number of advances on a path and let $D=2^{O_A(k)}$ bound both the direct calculations and the number of children between advances, including the separate comparisons. By [size](#5_core/13_stars::lem::size) the total number of paid requests and direct calculations is at most

$$
                   \sum_{j=0}^{m} D^{j+1}=2^{O_A(u^{-4}k)} .
$$

Compact ordinary comparisons, coset intersections and occupied compact labels use [ordinary](2_retained.md#5_core/2_retained::thm::ordinary), [diagonal](2_retained.md#5_core/2_retained::cor::diagonal) and [occupied](3_auxiliary.md#5_core/3_auxiliary::lem::occupied).

Their retained input degree and log-order coefficients are bounded by a fixed constant and $O_A(1+u^{-4})$ respectively. They therefore cost at most $2^{k^2/s+O_A(k)}$ each at the stated polynomial floor after increasing $d_A$. The remaining arithmetic and all returned lists have the direct bounds of [size](#5_core/13_stars::lem::size). This gives the displayed estimate. Finally $u^{-4}=O(x^{12})$ in either mode and $x^{12}k\le k^2/x$ at a sufficiently high polynomial floor. $\blacksquare$
