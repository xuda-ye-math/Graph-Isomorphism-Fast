---
namespace: 2_alternating/13_partitions
imports:
  - 12_smoothing.md
---

# A hierarchy of small parts for a weighted law

We start the weighted site argument of [HJ](../references.md#references::ref::HJ) on a finite set $I$. In the graph algorithm its elements will be units of vertices. We want either a large set determined by a short list of marked points, or a partition into small parts whose motion is constrained by an abelian group table. We call the parts **sites**.

A symmetric triple can be read as a choice of an output given two inputs. As a model, let $I$ be a vector space over $\mathbb F_2$ with the uniform law, and give mass $1/|I|^2$ to each triple $(x,y,x+y)$. After marking $y$, the sites can group each $x$ with $x+y$. Then projection to the sites erases the effect of adding $y$. The construction below forces this property simultaneously for all positive triples with marked second input, allowing many completions of each pair.

A chosen list of marks is ordered, may have repetitions and is transported to the target. Numerical choices, such as a level or a round, are carried unchanged.

---

<a id="2_alternating/13_partitions::def::weights"></a>`def::weights` << [2_alternating/12_smoothing::def::law](12_smoothing.md#2_alternating/12_smoothing::def::law)

**Definition (Input and tolerances).**
On a finite nonempty $I$ let $\mu$ be a strictly positive rational probability and $T$ a symmetric nonnegative rational measure on $I^3$ satisfying

$$
           T(i,j,I)\le\mu(i)\mu(j),\qquad
           T(I,I,I)\ge1-\epsilon_0,\qquad \epsilon_0=2^{-500}.
$$

Let $L_*$ bound the number of positive completions of a pair, and let $D\ge2$ be a power of two. Only the total deficit is needed here. A map of the data is a bijection preserving both measures and the indicated marks. Write

$$
              \xi=2^{-1000},\qquad
              \eta_i=2^{-480+20i}\quad(0\le i\le6).
$$

These are local error bounds, independent of the cuts used in group algorithms. The successive $\eta_i$ allow room for a bounded number of probability comparisons at each step.

A growth choice consists of $r\ge1$ marks and a set containing them, of size greater than $D^r$. The set must be recovered in each copy by a common rule from the data, numerical choices and actual marks.

---

<a id="2_alternating/13_partitions::def::hierarchy"></a>`def::hierarchy` << [def::weights](#2_alternating/13_partitions::def::weights)

**Definition (Levels, marks and saturation).**
Set

$$
 \begin{aligned}
       S&=64(1+\log D)/\xi,\quad M=D^{S+8},\quad
       \tau=\xi/(2M\log M),\\
       j_*&=\lfloor2(S+3)\log M/\xi\rfloor+1 .
 \end{aligned}
$$

The hierarchy has two ways to enlarge a part. Within a level, a newly neutral point can create edges by the triple rule. On passing to the next level, points often identified after a few additional marks are already joined without those marks.

At level $0\le j\le j_*$ take every list $A$ of length at most $S+6+3(j_*-j)$ in $I$. Use the following simple undirected graph on $I\cup\{*\}$ with one extra point. The component of $*$ is called neutral.

- Start with edges from $*$ to all entries of $A$.
- If $j>0$, include all pairs equivalent at level $j-1$ for $A$. For each $\ell\in\{1,2,3\}$ also include all pairs whose probability of equivalence at level $j-1$ for the concatenation $(A,B)$ is at least $\tau$, where $B$ consists of $\ell$ independent $\mu$-points. Here equivalence uses the completed components, including $*$.
- Starting with these initial edges, add edges between distinct $x,z$ whenever $T(x,y,z)>0$ for a currently neutral $y\in I$. Use parallel rounds, recomputing the neutral component before the next round. Continue until no edge is added.

At every stage check if a component has more than $D^{|A|+1}$ actual points, including the check just after the initial edges. In constructing the hierarchy we may stop on such a violation. Without a violation write $P_j(A)$ for the partition of $I$ given by the components, removing $*$ and deleting its part if empty.

---

<a id="2_alternating/13_partitions::lem::hierarchy"></a>`lem::hierarchy` << [def::hierarchy](#2_alternating/13_partitions::def::hierarchy)

**Lemma (Too large a component, or a monotone hierarchy).**
The construction either gives a growth choice with $r=O((1+\log D)^3)$ and set size at most

$$
              2^{O((1+\log D)^4+\log(L_*+2))}
$$

or completes the hierarchy. In a completed hierarchy the partitions coarsen as $j$ increases or marks are added, whenever the relevant lists are in range. Reordering a list does not change its partition. The corresponding claims hold before removing $*$.

The finite computation uses at most $(|I|+2)^{O((1+\log D)^3)}$ operations times a fixed polynomial in the input bit length. With the marks and numerical parameters supplied, the reproduction of each designated graph stage and growth set is invariant under maps carrying those data.

**Proof.**

1. **A growth choice.**
   Take the first violation, completing earlier levels first. The maximum degree of its graph is at most

   $$
       D^{|A|+1}
       +3(D^{|A|+4}+1)/\tau
       +|A|+L_*D^{|A|+1}.
   $$

   The previous equivalence contributes at most the first term. For each random extension the expected size of the earlier component of a specified point, including a possible $*$, is at most $D^{|A|+4}+1$. Each neighbor from the probability rule contributes at least $\tau$ to that expectation. The direct mark links contribute at most $|A|$.
   The saturation edges used so far have their middle point in one of the preceding neutral components, nested up to this round. These contribute the last term by the completion bound.

   Mark the list $A$ followed by one actual point in the offending component. Take the first ball around that point in the graph of this stage with more than $D^{|A|+1}$ actual members. It exists by connectedness. Keep its actual members and the marks. The preceding ball had at most $D^{|A|+1}+1$ members including $*$. Multiplication by one plus the degree bound and addition of the marks bound the returned size.
   Since $S=O(1+\log D)$, $\log M=O((1+\log D)^2)$ and $j_*=O((1+\log D)^3)$, these choices have the stated bounds. The last mark determines the ball by the common rule, with the indicated level and round. The target does not have to select this violation first.

2. **Monotonicity.**
   Adding anchors retains the direct edges. By induction it preserves all previous-level equivalences including those after adding the same random list. Thus it preserves probability edges as well. If one neutral component contains the other before a saturation round, each triple supplying an edge for the smaller one also supplies that edge for the larger one. Inducting over the rounds proves monotonicity for adding marks. The explicit preceding-level edges give monotonicity in $j$.
   These arguments depend only on which points the list contains, subject to the length range, and give order independence.

3. **Computation.**
   All probabilities in an edge test use at most three sampled points and can be summed exactly. If a round of saturation does not enlarge the neutral component then the next round adds no further edge. There are at most $|I|+2$ rounds. Store the completed component tables for all lists in range, using a common denominator for the input probabilities when needed. The total number of lists is bounded by the asserted expression.
   The integers in the thresholds have bit lengths polynomial in $1+\log D$. The remaining work per list is polynomial in the input bit length. The operations are transported by all maps of the data with the given choices. $\blacksquare$

---

<a id="2_alternating/13_partitions::def::transition"></a>`def::transition` << [def::hierarchy](#2_alternating/13_partitions::def::hierarchy)

**Definition (The site transition).**
Assume there was no violation. At a fixed $A,j$, call the parts of $P_j(A)$ sites. Write $[x]$ for the site of an actual point $x$, $p(X)=\mu(X)$ for site mass, and $T_A$ for the projection of $T$ to the sites. The level is implicit. Define the probability kernel $K$ by

$$
      p(X)p(Y)K(X,Y;Z)
        = T_A(X,Y,Z)
           +\mathbf 1_{Z=X}\big(p(X)p(Y)-T_A(X,Y,I)\big).
$$

Here $I$ in a projected marginal means all sites. We fill the missing pair mass by returning the first input. With this choice the total mass conditional on $X,Y$ is exactly one, and the added mass is unchanged by exchanging first input and output. The symbol $K$ in this argument denotes a transition on sites.

For a list of extra marks $B$ write $\pi_B$ for the map to the coarser sites at $(A,B)$ on the same level, when defined. A subscript $y$ alone means the one-point list. A random representative of a site $Y$ is an actual point of law $\mu$ conditioned on $Y$. For an actual point $y$ write

$$
                       M_y(X,Z)=K(X,[y];Z).
$$

The site $[y]$ determines the transition. The actual point $y$ determines the projection $\pi_y$.

---

<a id="2_alternating/13_partitions::lem::transition"></a>`lem::transition` << [def::transition](#2_alternating/13_partitions::def::transition)

**Lemma (Stationarity, exact projections and short lists).**
At $|A|\le S+2$ the following properties hold.

1. For independent site inputs $X,Y$ of law $p$ and $Z$ drawn by $K$, the law of $(X,Y,Z)$ is invariant under interchange of $X$ and $Z$, and within $\epsilon_0$ in total variation of every permutation of the three positions. For every fixed $Y$ the transition $K(\cdot,Y;\cdot)$ preserves $p$.
2. Projecting the joint law to coarser sites gives exactly the law built there by the same rule. Every transition with second input $[y]$ preserves the projection $\pi_y$ on its input and output, for every representative $y$. It preserves every further coarsening as well.
3. For $|B|\le3$ each fiber of $\pi_B$ has size at most $M$. Consider a binary tree with at most four fixed input sites and a draw by $K$ at each internal node. The list of possible output sites has size at most $M$, even taking the union over all orders and bracketings of those inputs.

**Proof.**

1. **Symmetries.**
   The added measure is nonnegative by the pair bound, is supported on $Z=X$ and has total mass at most $\epsilon_0$. The measure before that addition was fully symmetric. With total variation defined as half the sum of absolute differences of probabilities, the per-permutation discrepancy is thus at most $\epsilon_0$.
   The first two inputs have joint law $p\otimes p$. Therefore exact interchange of first and last gives

   $$
            p(X)K(X,Y;Z)=p(Z)K(Z,Y;X).
   $$

   Summing over $X$ gives stationarity for every fixed second input $Y$.

2. **Coarsening.**
   Summing the displayed law of [transition](#2_alternating/13_partitions::def::transition) over parts gives exactly the coarse formula. All missing mass placed at the first input still projects to that input. If $K(X,[y];Z)>0$, either $Z=X$ or there are representatives of $X,[y],Z$ with positive triple. In the partition for $(A,y)$ every member of $[y]$ is neutral. Saturation therefore gives $\pi_y X=\pi_y Z$.
   Use [hierarchy](#2_alternating/13_partitions::lem::hierarchy) for further coarsening. In particular, the equality of projected **joint laws** compares experiments with random site inputs. It need not say that a transition at any fixed pair of fine inputs projects to the coarse transition there.

3. **Sizes.**
   A fiber is bounded by the actual size of one coarser part, at most $D^{|A|+|B|+1}\le M$. For the tree add one representative per leaf as an extra list, of permitted length. Every input site becomes neutral, and then so does every possible output of a gate with neutral inputs by the preceding argument. The final neutral part has at most $D^{|A|+5}\le M$ actual points.
   This argument works simultaneously for all choices of tree and all possible draws of the gates. $\blacksquare$
