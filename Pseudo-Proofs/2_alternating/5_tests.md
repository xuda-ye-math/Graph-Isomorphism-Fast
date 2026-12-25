---
namespace: 2_alternating/5_tests
imports:
  - ../1_basics/2_groups.md
  - 1_ports.md
  - 3_axes.md
---

# Histories on disjoint tests

This is an ordered version of the simultaneous tests of [HJ](../references.md#references::ref::HJ). Think of a test as reserving a small set of letters whose even permutations we want to lift while preserving the pending colors. We inspect those colors in stages. An inspected value must be preserved. An uninspected address can eventually be left alone if the required permutations lift while fixing it.

For a collection of tests we compare all pairs of ordered placements. Each allowed map must satisfy the requirements of every one of the placed tests. Separate maps for the different tests would not ensure a common lift.

---

<a id="2_alternating/5_tests::def::pack"></a>`def::pack` << [2_alternating/1_ports::def::scale](1_ports.md#2_alternating/1_ports::def::scale), [2_alternating/1_ports::def::instance](1_ports.md#2_alternating/1_ports::def::instance), [2_alternating/3_axes::def::axes](3_axes.md#2_alternating/3_axes::def::axes)

**Definition (Tests, packs and histories).**
Use the highest alternating chief factor at a current outer question and align the two copies as in the definition of [axes](3_axes.md#2_alternating/3_axes::def::axes). A test is an unordered $\kappa$-subset $D$ of a single alphabet. We run a common sequence of rounds for all tests on all axes on both sides.
The **history** of one test at a round records, separately for each preceding round, an inspected subset of the original $\Omega$ and the original values on it. On any one test the inspected subsets are disjoint. Histories start empty.

An ordered pack of length $s$ consists of $s$ disjoint tests on one axis in a specified sequence, with an ordering of the letters in each test. It is an injective tuple of length $\kappa s$. Here a parent map means an allowed map of the current outer question before testing the pending colors. A map between two packs of the same length must be a parent map, carry the ordered tuple as specified and transport each test's history to that of the corresponding test, with every domain, round and value.
We use the same definition between two placements on one side. Composition and inversion preserve all these requirements, so the existence of a map defines an equivalence on the placements. Its classes are their colors. An axis is **uniform** at the round if all its ordered packs of length $m$ have the same color on that side. We do not require different axes to have the same color.

For a test $D$ write $H_D$ for the subgroup of the parent group preserving $D$ setwise, acting evenly on $D$ and preserving its current history. Let $K_D$ be the pointwise stabilizer of $D$ in $H_D$. There is no sign condition elsewhere. In particular the sign tested on $D$ need not equal the sign on its entire alphabet.

---

<a id="2_alternating/5_tests::lem::transport"></a>`lem::transport` << [def::pack](#2_alternating/5_tests::def::pack)

**Lemma (Consequences of uniformity).**
On a uniform axis any two ordered placements of the same length at most $m$ are related by an actual parent element carrying the indicated histories. In particular $H_D/K_D=\operatorname{Alt}(D)$ for every test there. For any $s\le m$ disjoint tests with chosen orders one can permute those tests arbitrarily and prescribe, independently on each, any even bijection in those orders.
There is a simultaneous lift preserving all the indicated histories with their destinations.

**Proof.**

The bound [sizes](1_ports.md#2_alternating/1_ports::lem::sizes) ensures $q\ge \kappa m+2$. Pad each placement to length $m$ by disjoint tests, possibly with different padding. Equal colors give the desired map on the full placements, hence on the specified ones. Use an ordered placement and its prescribed rearrangement to obtain the last two conclusions. $\blacksquare$

---

<a id="2_alternating/5_tests::def::visible"></a>`def::visible` << [def::pack](#2_alternating/5_tests::def::pack)

**Definition (A visible orbit and the next slice).**
At a round with all axes uniform, fix $D$ and write $\theta_D:H_D\to\operatorname{Alt}(D)$ for the restriction. On any $H_D$-set a whole orbit $Y$ is **visible** if

$$
       \theta_D\!\left(\bigcap_{y\in Y}(H_D)_y\right)
                        \ne\operatorname{Alt}(D).
$$

Thus some even permutation of $D$ cannot be realized while fixing every point of $Y$. A different lift for each individual point would not settle this question. The next slice $V(D)$ is the union of all visible orbits on $\Omega$ not yet inspected by this test. It is well defined because every earlier inspected domain is $H_D$-invariant.
If some slice is nonempty, append one slice, with its actual values, to every test's history. Empty slices at individual tests are permitted. If all are empty, stop.

---

<a id="2_alternating/5_tests::lem::invariance"></a>`lem::invariance` << [def::visible](#2_alternating/5_tests::def::visible)

**Lemma (The same new domains under every old map).**
Any parent map carrying a test to another and preserving its previous history conjugates the two test groups and transports the next slice. Thus any map of packs transports their next slices individually, including overlaps. Every true solution on the whole original $\Omega$ transports the entire history construction, hence all the pack colors.
All the groups and slices in the assertion refer to the individual test even inside a pack.

**Proof.**

The definition of $H_D$ uses only the given test and history within the same parent. Evenness is invariant under change of coordinates, so those groups and their pointwise subgroups are conjugated. This conjugacy transports the action on $\Omega$, its orbits and the images of their kernels. It also transports the earlier inspected domains. This proves the assertion about slices.
Induction starting at the empty histories shows the assertion for every true solution since it carries the new values as well. $\blacksquare$

---

<a id="2_alternating/5_tests::lem::positions"></a>`lem::positions` << [def::visible](#2_alternating/5_tests::def::visible)

**Lemma (Visible positions and the final kernel).**
A position is visible exactly when some operand of its ordered tuple is in a visible orbit on $X$. When $V(D)$ is empty the subgroup

$$
          J_D=\{g\in H_D:\ g\omega=\omega
              \text{ for each uninspected }\omega\in\Omega\}
$$

maps onto $\operatorname{Alt}(D)$ and consists of true automorphisms of the full query on that side. Given $H_D$, these tests and the subgroup computation are polynomial in the presentation and list lengths.

**Proof.**

Write $M(Y)$ for the pointwise kernel on an $H_D$-orbit $Y$. For $\omega=(c;x_1,\ldots,x_b)$ one has

$$
             M(H_D\omega)=\bigcap_{j=1}^b M(H_D x_j).
$$

Indeed the tuple orbit projects onto each operand orbit, and all moving parts occur as operands. For normal subgroups mapping onto the perfect group $\operatorname{Alt}(D)$, an iterated commutator is in their intersection and still maps onto the whole group. This includes any nonempty number of such subgroups, taking the subgroup itself for one.
The empty intersection means $H_D$. Thus visibility on tuples is exactly as stated.

On stopping at test $D$ each uninspected orbit has pointwise kernel mapping onto $\operatorname{Alt}(D)$. Their intersection has the same property. Its elements preserve every inspected value by the history requirement and all other values by pointwise fixation. Compute orbits, kernel generators and restrictions by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). $\blacksquare$
