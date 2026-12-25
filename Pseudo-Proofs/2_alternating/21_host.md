---
namespace: 2_alternating/21_host
imports:
  - 18_sites.md
  - 19_growth.md
  - 1_ports.md
  - 20_closure.md
  - 2_encodings.md
---

# One common action on the visible vertices

Two visible sites in the construction of [HJ](../references.md#references::ref::HJ) can both use the same earlier closed set $U$. Even when each local comparison succeeds, their maps on $U$ may be incompatible. For example, with two old vertices one local comparison could force the identity and the other their interchange.

We copy $U$ into each local object before testing agreement. The resulting pieces admit independent maps over a chosen table transport. A single comparison of binary links then enforces agreement with one global map on $U$. Keeping the full abelian table throughout these steps avoids a separate comparison under a quotient acting only on site names.

---

<a id="2_alternating/21_host::def::copies"></a>`def::copies` << [2_alternating/18_sites::def::output](18_sites.md#2_alternating/18_sites::def::output), [2_alternating/19_growth::def::units](19_growth.md#2_alternating/19_growth::def::units), [2_alternating/20_closure::def::expansion](20_closure.md#2_alternating/20_closure::def::expansion)

**Definition (Site objects and the reached vertices).**
Use the table output of [growth](19_growth.md#2_alternating/19_growth::prop::growth). Keep a global $U$ with its entire old data. At each visible site $s$ keep a disjoint copy $U_s$ of that object, and the exterior part $X_s$ of the site, with the local data of [stages](20_closure.md#2_alternating/20_closure::prop::stages). Only $U$ is copied. In the disjoint union the actual reached vertex set is

$$
                          S=U\sqcup\bigsqcup_s X_s .
$$

Every $U_s$ is auxiliary, as are the table and the site names. If the site containing the unit $U$ is visible, its tag distinguishes it. Otherwise no site of the family has this tag. Each private point in $U_s$ has a prescribed global counterpart in $U$.

---

<a id="2_alternating/21_host::lem::top"></a>`lem::top` << [def::copies](#2_alternating/21_host::def::copies), [2_alternating/1_ports::def::exits](1_ports.md#2_alternating/1_ports::def::exits)

**Lemma (All table transports with local types).**
After all pair comparisons of the visible local objects in the two copies, the full table transports preserving the local types, including the tag about $U$, can be computed with one small-cap comparison and polynomial work. The group acts faithfully on the full table and has cap less than $Q$. Its presentation with the visible site names uses arity at most three and is polynomial in $q$.

**Proof.**

Classify the objects by the supplied isomorphisms, using one collection of names on both sides. First construct all abelian table isomorphisms by [abelian](18_sites.md#2_alternating/18_sites::lem::abelian). Each table has $m\le2q^2$ elements since the number of sites is at most $q$. Its automorphism group has log order at most $(\log m)^2=O(K_g^2)$.
Since $d!/2\ge 2^d$ for $d\ge5$, the cap is $O(K_g^2)<Q$ by [sizes](1_ports.md#2_alternating/1_ports::lem::sizes). The full graph of addition, including the output coordinate, presents this group.

On the table elements read membership in the occupied set and the type of their visible site. On ordered pairs read the relation that both are occupied and have the same site. Retain these unary and binary data directly.

If the underlying tables admit an isomorphism, use it to align them. One joint test by [address](2_encodings.md#2_alternating/2_encodings::lem::address) and [exits](1_ports.md#2_alternating/1_ports::def::exits) gives a complete comparison, including both homogeneous groups. Otherwise the cross is empty. In this case use the one request for a self-comparison of the disjoint union, using different sorts for the two tables and the same tests. The initial group is the direct product by the sort distinctions and its cap stays below $Q$ by [cap](2_encodings.md#2_alternating/2_encodings::lem::cap). The projections of this answer are the required groups.

The nonempty classes of occupied elements now define precisely the visible site names. Adjoin one point per class with the binary link from each occupied element. Write $E_s$ for the nonempty set of elements linked to $s$. If a tested table map is $h$, the only possible image of $s$ is the class $s'$ with $hE_s=E_{s'}$. Such a class exists by the pair test. The resulting action on the site points is therefore forced, including on the generators we have just computed.
Keep the entire action on the table even if two maps induce the same site permutation.
$\blacksquare$

---

<a id="2_alternating/21_host::prop::host"></a>`prop::host` << [def::copies](#2_alternating/21_host::def::copies), [2_alternating/1_ports::def::exits](1_ports.md#2_alternating/1_ports::def::exits)

**Proposition (Agreement on all copies of the old object).**
On the disjoint domain of [copies](#2_alternating/21_host::def::copies) one can compute the complete comparison imposing all of the following.

- A table transport with its visible site action.
- A whole old map on $U$ and local object maps over each indicated site image.
- Agreement of every private $U_s$-map with the same global $U$-map.

The resulting literal domain has polynomial size in $q$, arity at most three and cap less than $Q$. The comparison needs $q^{W+O(1)}$ small-cap requests and $q^{W+O(1)}$ other operations. Every true original map consistent with the earlier transport and the site construction lifts to this answer. The comparison can be continued on the resulting whole domain with $S$ as its distinguished subset of actual vertices.

**Proof.**

1. **Compare the pieces.**
   Compute the local map table by [stages](20_closure.md#2_alternating/20_closure::prop::stages) on every ordered pair of visible sites within and across the two sides. This takes only a polynomial number of such comparisons and returns actual maps, including their restrictions to the old object. It is meaningful to compare all these structures because the allowed maps on $U$ are exactly its old literal isomorphisms.
   They compose and invert in the shared family. Apply [top](#2_alternating/21_host::lem::top) using the resulting local types. An empty necessary cross excludes the directed trial but the two homogeneous computations use their own families.

2. **The full group before identification.**
   Keep the table and site predicates, a separate copy of every old relation on global $U$, and the local predicates on each attached object. Link every attached point to its visible site. Distinguish global points, private old points and actual exterior points. Use the same symbol for each corresponding predicate on all local objects, supported on tuples within a single object, and separate symbols on the global data.
   No predicate here yet links a private point to its global counterpart.

   For every local type fix a reference and isomorphisms $d_s$ from it to the corresponding objects, including both sides in one catalogue. For a table generator carrying $s$ to $s'$ take $d_{s'}d_s^{-1}$ on the attached object, independently at every site, with identity on global $U$. Use the same construction on a cross-representative, taking one allowed old cross on global $U$.
   Over the identity on the table take the independent product of the full local groups together with the old global group. A local map need not fix its private $U_s$ pointwise.

   These lifts and kernel generators present every allowed permutation of the described data. For example, on one side let $A$ be the table group computed in [top](#2_alternating/21_host::lem::top), $L_s$ the full group on $U_s\sqcup X_s$, and $L$ the full group on the global $U$. The group $P$ before the joint test satisfies

   $$
            1\longrightarrow L\times\prod_s L_s
                   \longrightarrow P\longrightarrow A
                   \longrightarrow 1 .
   $$

   Indeed a map projects to a table map transporting types, and after its chosen lift is removed it is exactly a tuple in the indicated product. Conversely all these choices preserve the displayed predicates. Only the table generators and a cross-representative need to be lifted explicitly.
   The cap is less than $Q$ by [cap](2_encodings.md#2_alternating/2_encodings::lem::cap), since the table action has that bound and each kernel factor has cap at most $C_{\rm loc}$. This argument computes a literal group before any agreement is assumed.

3. **The joint test.**
   Read the binary relation linking each point of each $U_s$ to its actual global counterpart. Use the small-cap comparison on all these links at once by [address](2_encodings.md#2_alternating/2_encodings::lem::address). In any map over $s\mapsto s'$ the link for $u_s$ forces its image to be the private copy of the global image of $u$. This is exactly the condition that all the private restriction maps agree with the one global map.
   To write this condition explicitly let $\iota_s:U\to U_s$ and $\iota'_{s'}:U'\to U'_{s'}$ be the prescribed copy bijections. For a global map $g$ and local maps $g_s$ over a site permutation $h$, we require

   $$
           g_s\iota_s=\iota'_{h s} g \qquad\text{for every visible }s .
   $$

   These equations are exactly preservation of the displayed links. In particular the full solution is tested for one $g$ common to every $s$. Retain the links in the literal presentation. If a cross failed before the joint test use a single self-comparison for these links on the disjoint union, distinguishing the sides by sorts. The group is the product and both homogeneous answers are its tested projections as in [top](#2_alternating/21_host::lem::top).

   Every true map under the given marks carries the table by [sites](18_sites.md#2_alternating/18_sites::thm::sites), including the induced site images. Its actual restrictions transport all the local objects, and all agree on the old object. This proves the asserted inclusion. No other identifications are required at this stage because the $X_s$ are disjoint and the old object was copied in its entirety.
   The analytic measures used to choose the sites do not themselves constrain the literal group here. Any remaining interaction on actual vertices, including agreement with marks outside the visible sites, remains subject to the final original tests.

4. **Size and use.**
   There are at most $q$ visible sites, with at most $q$ vertices in each local object. The old data are copied at most $q$ times at this single stop. The table has at most $2q^2$ elements. This gives the asserted polynomial size, and the time follows from the local comparison count and the two joint comparisons. The returned actions on the whole domain have cap less than $Q$ by restriction.
   We may keep all auxiliary points and predicates during subsequent vertex tests. Only at the end do we project to the requested vertices. $\blacksquare$
