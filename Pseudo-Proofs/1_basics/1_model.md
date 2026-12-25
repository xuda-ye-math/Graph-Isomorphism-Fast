---
namespace: 1_basics/1_model
imports: []
---

# Actions, exact answers and the input scale

We give the conventions for the graph algorithm and its subproblems. They implement the comparison rules in [HJ](../references.md#references::ref::HJ). All groups in the algorithm are finite. Maps act on the left, so $ba$ applies $a$ first. For a change from a right action $x^g$ take $g\cdot x=x^{g^{-1}}$. All logarithms are binary.

On the original graphs we only compare a pair of adjacency tables. Later we will compare many restrictions, often in a quotient action. We need to carry a successful map back to the original domain. We also need the group of all choices remaining after that map has been chosen. The conventions below specify what a comparison returns and when a restriction can be undone.

---

<a id="1_basics/1_model::def::cover"></a>`def::cover`

**Definition (Covers and specified actions).**
A permutation group is supplied by a generating list on a finite set. A section is represented as $U/N$ with $N\triangleleft U$ and both groups supplied on the same set. We allow equality in $N\triangleleft U$. Its subgroups are represented by their full preimages in $U$.
A map to a second permutation action, a quotient or a module is given on the generators with the promise that it induces the indicated map. If its input is already a quotient, the map must be trivial on the denominator. A lift is an element in the declared domain giving the specified image. It can be stored as a permutation or by a straight-line program in original generators and their inverses.

A permutation action need not be faithful. Its **image** is the group of permutations that are actually induced. A tuple of prescriptions is **attained** if one permitted element has the entire tuple as its image. A collection of individual images does not specify this joint image.

For example, let $U$ be generated on four letters by $(1\,2)(3\,4)$. Each of the two pairs admits both permutations under $U$. The joint image on the two pairs has order two. In particular the prescription to interchange the first pair and fix the second pointwise is unattainable.

---

<a id="1_basics/1_model::def::transport"></a>`def::transport` << [def::cover](#1_basics/1_model::def::cover)

**Definition (Transport of data).**
Consider two objects on identified sets, with a group $G$ of allowed automorphisms of the underlying source sets. Fix an identification $\tau$ from the source to the target. Allowed maps belong to $\tau G$. The objects include all data that must be transported, such as colors of tuples, tags of their arguments and any marked points. The source and target groups on these identified sets are $G$ and $\tau G\tau^{-1}$, respectively. Write

$$
 \mathcal T(X,Y)=\{a\in\tau G:aX=Y\}.
$$

A complete answer gives a decision, generating lists for the stabilizers of $X$ and $Y$ in $G$ and $\tau G\tau^{-1}$, and an element of $\mathcal T(X,Y)$ if this set is nonempty. If allowed maps are already empty we keep whatever separate source and target groups the problem supplies and still perform the requested self-comparisons.

The **permanent** requirements at a search step are the conditions on the returned maps. They are transports of data, so the maps satisfying them respect identities, inverses and composition among the objects. A trial image on a branch can be temporary.

A string on $\Omega$ is a function on $\Omega$ with explicit colors. In its ordinary action $(aX)(a i)=X(i)$. The colors may themselves have a specified action in other comparisons. A map table consists of object classes with all allowed maps, closed under identity, inversion and composition. When there is a multiplicity at a position it must be carried together with the position.

---

<a id="1_basics/1_model::thm::answer"></a>`thm::answer` << [def::transport](#1_basics/1_model::def::transport)

**Theorem (Returning complete answers).**
The following operations preserve complete answers.

1. Impose further requirements on a successful comparison, or take the full preimage of a solution under a specified action.
2. Combine branch answers whose union is the set of all maps satisfying the permanent requirements. This coverage is required separately on the cross and on the two self-comparisons whenever they are needed.
3. Identify all maps in a class from maps at one reference object and impose a specified boundary value there.
4. Pass to the group of maps preserving all copies of a specified common datum, using the actual joint restriction to that datum.

**Proof.**

1. **Restriction and lifting.**
   If $a$ is one success, every other success $b$ satisfies $a^{-1}b\in G_X$. Conversely all $ag$ for $g\in G_X$ succeed. Thus the answer is $aG_X=G_Ya$. Impose the next comparison inside this coset. On a projection lift its representative and generators, then include the full kernel of that projection in the current allowed group. Dividing any two lifts of the same projected map shows why this returns all solutions. The self-comparisons are restricted on their respective sides even if the cross-comparison fails.

2. **Union.**
   Suppose a nonempty union has branches $a_jH_j$, and choose one successful representative $a$. The whole set is a coset by the first argument. Its source group is

   $$
    \langle H_j,\ a^{-1}a_j:\ j\text{ successful}\rangle.
   $$

   Each displayed generator preserves the permanent data. Every successful map belongs to the coset generated in this way. Apply the same argument to the two homogeneous calculations if a cross-comparison gave no success. In particular, trying pins must cover the unpinned solutions.

3. **References.**
   For maps $f_i:r\to i$ in one class and $U=\operatorname{Aut}(r)$ the maps $i\to j$ are precisely $f_jUf_i^{-1}$. For a designated invariant subset $D$ of the reference let $d_i=f_i|_D$. A prescription $b:f_iD\to f_jD$ is attained exactly when $d_j^{-1}b d_i$ lies in the image of $U$ on $D$. Lift once and take the kernel of this action. Thus the entire fiber is retained.

4. **Common data.**
   Suppose completed pieces have maps $f_i$ and specified transported boundary restrictions $\partial_i f_i$. If the only further conditions are agreement on a common datum, a map on the union is exactly a tuple with all $\partial_i f_i$ equal. Indeed it descends through the identifications on the common datum, as does its inverse. The map on a piece must satisfy all its own conditions. After a value of the entire common datum has been fixed, the remaining choices are independent.

   With other incidences, keep the further tests on the corresponding tuple as well. This is an equality of solution sets. Computing the equality constraint requires an algorithm in each application. $\blacksquare$

---

<a id="1_basics/1_model::lem::pins"></a>`lem::pins` << [def::transport](#1_basics/1_model::def::transport)

**Lemma (Searching an orbit of possible images).**
Let $J$ be a known subgroup of the target automorphism group for the permanent data. In trying images of one ordered tuple it suffices to test one image per $J$-orbit, provided the tested images cover the candidates up to this action. After the first successful fiber $F a$ is known, with $F$ the full target stabilizer of that image within its permanent automorphism group, enlarge $J$ by $F$ and by $ba^{-1}$ for all further successful representatives $b$. When all images have been covered the answer is $Ja$ with this enlarged $J$.

**Proof.**

Left composition carries an entire fiber bijectively to the fiber of the transported image. After an enlargement every generator used is still a permanent automorphism.
If $b$ is any solution whose image is $j$ times the image of $a$, then $j^{-1}b\in F a$. This also accounts for new orbits after the enlargements. For a list of prescribed entries, compare prefixes in turn by the stabilizer of the prefix already chosen. Each prefix can first be moved to its representative, and the remaining freedom is exactly its stabilizer. Induction on prefix length gives coverage when the eligible extensions are invariant under that stabilizer. If there is no successful fiber return the empty cross-comparison. $\blacksquare$

---

<a id="1_basics/1_model::lem::restart"></a>`lem::restart` << [def::transport](#1_basics/1_model::def::transport)

**Lemma (Attained image and strict restrictions).**
Suppose a comparison gives a source group $A$ on a base set, and a further condition is imposed on lifts. Suppose we know the full new kernel $N$ on that base and can test a specified old base map for the existence of an admissible lift, returning a lift on success.

1. Successful lifts for a generating list of $A$ suffice to recover the new source group. In this case a single old cross-representative suffices to decide the cross.
2. If a known subgroup of the new source group contains $N$ and has projected image $P$ in $A$, at most $[A:P]$ trials are necessary for the cross.
3. Along a sequence of permanent proper subgroup replacements within a fixed group $G$ there are at most $\lfloor\log |G|\rfloor$ replacements.

**Proof.**

1. **All generators lift.**
   A word in the lifts has the required base image. All other admissible lifts differ by $N$. If a cross-map over $ca$ with $a\in A$ succeeds, precomposition by a lift of $a^{-1}$ gives one over $c$.
2. **One trial per coset.**
   Cover the old allowed set by the $caP$. All elements in a single such set differ on the right by maps with admissible lifts. Test one representative, keeping its entire fiber on success. Recover each full successful branch by the known subgroup, then use [answer](#1_basics/1_model::thm::answer).
3. **Count.**
   Every replacement divides the order by at least two and no group has order less than one. This counts a chain with a single continuation after each replacement. If a search branches before making its replacement, those branches must be charged separately. $\blacksquare$

---

<a id="1_basics/1_model::def::scale"></a>`def::scale`

**Definition (Original and working sizes).**
The input consists of two simple undirected graphs, with $n$ the larger order. The graph question asks for a complete answer with arbitrary vertex bijections initially allowed when the orders agree. Even at different orders one must compute both automorphism groups. Put

$$
 K=\lceil\log(2n+2)\rceil .
$$

We count deterministic bit operations. Use a common dyadic parameter $x\ge2$ at every recursive call from one input. The intended bound on the logarithm of the total work is $O(K^2/x)$. At a comparison entrance $k$ denotes its original logarithmic scale. In the graph application the entrances have

$$
 c K/x^3-O(1)\le k\le C K
$$

for absolute $c,C>0$. Padding can replace $K$ by $\lceil\log(4n+2)\rceil\le K+1$ inside an entrance estimate.

An input length or a polynomial cost refers to the entire explicit description. This includes the underlying permutation domains, all alphabets and all stored incidence, table and coefficient data. We count a field represented by a prime $p$ and a defining polynomial of degree $f$ with arithmetic polynomial in $f$ and $\log p$. Where a routine costs a polynomial in $p$ itself this is charged separately. Coefficient comparisons on prime fields use the prime of the indicated grade.

---

<a id="1_basics/1_model::def::compact"></a>`def::compact` << [def::cover](#1_basics/1_model::def::cover), [def::scale](#1_basics/1_model::def::scale)

**Definition (Groups of bounded degree and log order).**
For $A,C\ge1$ write $\mathfrak C(k;A,C)$ for groups supplied faithfully on at most $2^{Ak}$ points and of order at most $2^{Ck^2}$. A projection to such a group specifies this faithful action and its quotient map. One may enlarge the covering domain to retain other actions. We continue to measure the projected group on the specified faithful action. Both subgroup and conjugate actions retain these bounds. A further quotient requires its own degree justification.

---

<a id="1_basics/1_model::def::sections"></a>`def::sections`

**Definition (Sections, series and residual groups).**
A section of a group is a quotient of a subgroup. For a perfect group $L$ one has $[L,L]=L$, where brackets denote the group generated by commutators. We write $G^{[0]}=G$, $G^{[i+1]}=[G^{[i]},G^{[i]}]$ and $G^\infty$ for the stable member of this series. Every perfect subgroup of $G$ lies in $G^\infty$. A surjection carries $G^\infty$ onto the stable member for its image, by compatibility of commutators with homomorphisms.

For a prime $p$, $O_p(G)$ is the largest normal $p$-subgroup, obtained as the product of all such subgroups. A nonabelian simple group $S$ has least proper subgroup index $\mu(S)$, also its least faithful permutation degree. Indeed every nontrivial orbit of $S$ is faithful and the action on the cosets of a proper subgroup has this property.

---

<a id="1_basics/1_model::def::cuts"></a>`def::cuts` << [def::scale](#1_basics/1_model::def::scale), [def::sections](#1_basics/1_model::def::sections)

**Definition (Comparison thresholds).**
Take $D_{\rm cut}$ to be a sufficiently large absolute constant such that

$$
                 \log |S|\le D_{\rm cut}(\log\mu(S))^2
$$

for nonalternating nonabelian simple $S$. The convention on simple alternating groups includes the isomorphisms with small classical groups. Increase $D_{\rm cut}$ to absorb fixed factors in the fine cutoff when necessary. Use a further absolute constant $C_{\rm test}>256 D_{\rm cut}$. Choose positive parameters with

$$
 \rho\asymp\eta\asymp\delta\asymp x^{-3},\qquad
 \gamma=1/x,\qquad \alpha\asymp x^{-1/2},
 \qquad \eta\le\rho,\qquad \delta\le a\eta .
$$

Here $a$ is a fixed positive constant and $\asymp$ allows fixed positive multipliers on either side. For growing $x$ one has $\rho\le\gamma\le\alpha$. The constant choices are made before the final choice of $x$ as a function of $K$.

A group has the alternating bound if each simple alternating section has degree at most $2^{\eta k}$. With this bound in force, at $u\ge\eta$ we call it **low** if each nonalternating nonabelian simple section has log order at most $D_{\rm cut}u^2 k^2$. A nonalternating simple factor above the indicated log-order cutoff is **high** at this cutoff. When only a bound on composition factors is available the corresponding bound on sections must be justified.

| Use | Nonalternating log-order cutoff |
| --- | --- |
| Original vertical kernel | $D_{\rm cut}\rho^2 k^2$ |
| Fine | $D_{\rm cut}\gamma^2 k^2$ |
| Retained paths | $D_{\rm cut}\alpha^2 k^2$ |
| Medium | $C_{\rm test}\alpha^2 k^2$ |

The terms fine and medium include the alternating bound. We allow the explicitly stated constant changes of the cutoffs in an application, preserving the indicated strict separations. These are bounds on the individual sections. A group with many small sections can have large total order.

---

<a id="1_basics/1_model::rem::uniform"></a>`rem::uniform` << [def::scale](#1_basics/1_model::def::scale), [def::cuts](#1_basics/1_model::def::cuts)

**Remark (Dependence on the speed parameter).**
In the graph application the retained $A$ is an absolute constant. The order coefficient $C$ and inverse cutoffs may be bounded by fixed polynomials in $x$. An estimate with a constant depending arbitrarily on those values cannot be substituted into the graph cost. The dependence needed at each actual entrance is specified separately. We use $O_A$ when the implicit constants may depend on the retained fixed degree conventions. The empty input, fixed small sizes and bounded parameters that fall below a stated floor are handled separately in a global choice of scale.
