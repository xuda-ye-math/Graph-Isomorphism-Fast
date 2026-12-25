---
namespace: 9_flags/12_chains
imports:
  - 1_interval.md
---

# Horizontal chains and the order of the two flag arguments

We give the chain calculations for the two flag arguments of [HJ](../references.md#references::ref::HJ). Horizontally, a flag of vertices carries a coefficient at its first vertex as in [chains](1_interval.md#9_flags/1_interval::def::chains). Vertically, each coefficient is resolved by cochains on a second order, using the last label of that flag. We use ordinary horizontal homology unless an augmentation is specified.

The desired conclusion is a **zero transition**. A cycle using small ranks should bound when a controlled set of larger ranks is allowed. A vertical resolution lets us test this one first label at a time, at a cost depending only on the length of vertical flags. All orders are finite and all coefficient groups are abelian.

---

<a id="9_flags/12_chains::def::transition"></a>`def::transition` << [9_flags/1_interval::def::chains](1_interval.md#9_flags/1_interval::def::chains)

**Definition (Transitions and shifts).**
Use a poset $P$ with a nonnegative integer rank, strictly increasing under strict comparison, and a covariant system $F$. Write $P_{\le R}$ for the lower truncation at $R$, and $P_{[B,R]}$ for the interval of ranks from $B$ to $R$. These ranks can be relative to a prescribed base.

1. A zero transition from $R$ to $R'$ in positive degrees through $j$ means that for $1\le i\le j$ the incidence of chain complexes induces zero

   $$
   H_i(P_{\le R},F)\longrightarrow H_i(P_{\le R'},F).
   $$

   Equivalently every such cycle in the first complex bounds in the second. We call $R'$ a sufficient cutoff. When a bound is also required on the available ambient dimension, we give this requirement separately or give a common upper bound for the cutoff and sufficient dimension.

2. A shift through degree $j$ from $R$ to the interval $[B,R']$ is a chain map in those degrees into the interval, homotopic through that degree to inclusion in $P_{\le R'}$. We require the shift to use integral chains with coefficients transported by incidence from the first input vertex to the first output vertex, naturally for all systems. Such shifts are provided by upper carriers.<sup>[shift](1_interval.md#9_flags/1_interval::lem::shift)</sup>
3. A system vanishes across gap $g$ if every incidence map across a rank increase at least $g$ is zero. The subsystem generated through $R$ in $F$ has value at $y$ given by

   $$
          \sum_{\substack{x\le y\\\operatorname{rk}x\le R}}
                    \operatorname{im}\big(F(x)\to F(y)\big).
   $$

---

<a id="9_flags/12_chains::lem::shift_error"></a>`lem::shift_error` << [def::transition](#9_flags/12_chains::def::transition)

**Lemma (Removing short-lived errors).**
Let $j\ge1$ and $g\ge0$. Suppose there are shifts through $j$ from $R$ to ranks through $S(R)$ at each relevant $R$, each term transporting from a first vertex $x$ to a first vertex $y$ with $\operatorname{rk}y-\operatorname{rk}x\ge g$. The lower output rank may depend on $x$.

For $g=0$ one can use the identity. In this statement a transition bound $T$ for a system means zero transitions from $R$ to $T(R)$ in positive degrees through $j$, at the ranks used.

1. A system vanishing across gap $g$ has zero transitions to $S(R)$ also in degree zero.
2. Let $f:F\to F'$ be a surjection with kernel vanishing across gap $g$. A transition bound $T$ for $F'$ gives $S(T(R))$ for $F$.
3. Let $f:A^\bullet\to D^\bullet$ be a termwise surjection of cochain systems with kernel vanishing across gap $g$ in each degree. A transition bound $T$ for $H^v(A^\bullet)$ gives $T(S(R))$ for $H^v(D^\bullet)$.

**Proof.**

1. **Zero chain map.** Each term of a shifted chain has crossed at least the gap, so the shift map vanishes. Its homotopy to inclusion gives the result.

2. **Filling a projection.** Project a cycle and fill its image in $F'$ at $T(R)$. Lift the filling entry by entry in $F$ and subtract its boundary. What remains is a cycle in the kernel. Part 1 removes it.

3. **Lifting before taking cohomology.** For a horizontal cycle in $H^v(D^\bullet)$ of degree $1\le i\le j$ choose a horizontal chain $z$ of vertical cocycle representatives. With $\partial$ the horizontal boundary and $\delta$ the vertical differential,

   $$
   \delta z=0,\qquad \partial z=\delta u .
   $$

   Choose $u$ entrywise in vertical degree $v-1$ and horizontal degree $i-1$, including $i=1$. For complexes starting in degree zero take $u=0$ if $v=0$. Lift both chains arbitrarily to $\tilde z,\tilde u$ in $A^\bullet$. Then $\delta\tilde z$ and $\partial\tilde z-\delta\tilde u$ have entries in the termwise kernel. A single shift $s$ kills both. Naturality gives

   $$
   \delta(s\tilde z)=0,\qquad \partial(s\tilde z)=\delta(s\tilde u).
   $$

   Thus $s\tilde z$ represents a horizontal cycle in $H^v(A^\bullet)$ whose projection represents the shift of the given cycle. Fill at $T(S(R))$ and project. The shift is homologous to inclusion on the given cycle. $\blacksquare$

---

<a id="9_flags/12_chains::def::vertical"></a>`def::vertical` << [def::transition](#9_flags/12_chains::def::transition)

**Definition (Last-label cochains).**
At each $x\in P$ let $Q_x$ be a finite label order with initial element $e$ and covariant coefficients $\mathcal A_x(T)$, $T\in Q_x$. The initial coefficient is $F(x)=\mathcal A_x(e)$.

1. At $x$ use normalized cochains

   $$
   C^v(x)=\bigoplus_{T_0<\cdots<T_v} \mathcal A_x(T_v),\qquad v\ge0.
   $$

   Repetitions evaluate to zero. For $\sigma=(T_0<\cdots<T_{v+1})$ put

   $$
     (\delta c)_\sigma
        =\sum_{i=0}^v(-1)^i c_{\sigma\setminus T_i}
             +(-1)^{v+1}\mathcal A_x(T_v\le T_{v+1})c_{\sigma\setminus T_{v+1}} .
   $$

   Only the last deletion requires a coefficient map. The augmentation from $F(x)$ sends $z$ to $(\mathcal A_x(e\le T)z)_T$ in degree zero.
2. Along $x\le y$ the old labels persist, including their predecessor orders, with incidence on their coefficients commuting with projections to larger labels. An old coefficient projects to zero upon incidence followed by projection to a new larger label. Use extension by zero on all new flags.

   With a single ambient label order one may implement these rules by zero groups outside a predecessor-closed set at each vertex. The sets must grow under incidence, with the same zero-projection requirement for newly admitted labels. All incidences compose. Labels have sizes $s(T)\ge0$ preserved by transport, increasing by at least one at each strict comparison. Assume $s(e)=0$ and $s(T)\le l$ whenever $\mathcal A_x(T)\ne0$.
3. Write $J_E^v(x)$ for the summands of $C^v(x)$ beginning at $T_0=E$, zero if absent. The differential $\delta_E$ omits the $i=0$ term of $\delta$ and otherwise uses the same signs. In particular, a degree-zero entry $z$ at $E$ has differential $-\mathcal A_x(E\le T)z$ at $(E<T)$. We take vertical cohomology, writing $\mathcal H^v_E=H^v(J_E)$. Horizontal incidence is the one on these cochains. We label first terms consistently across vertices. If only restrictions of labels are specified, use the corresponding equivalence classes of first labels whenever each vertex has at most one representative of a class.

---

<a id="9_flags/12_chains::lem::total"></a>`lem::total` << [def::vertical](#9_flags/12_chains::def::vertical), [9_flags/1_interval::def::chains](1_interval.md#9_flags/1_interval::def::chains)

**Lemma (Preserving horizontal homology).**
With the stated incidences, $C^\bullet$ is a cochain system, and the $J_E$ are cochain systems with the indicated differential. Give horizontal degree $h$ and vertical degree $v$ total index $h-v$ with differential

$$
 \partial_{\mathrm{tot}}=\partial+(-1)^h\delta .
$$

The augmentation from the horizontal chains of $F$ to this total complex induces a homology isomorphism at every cutoff, compatible with inclusion.

**Proof.**

1. **Incidence and signs.** Omitting two labels in opposite orders cancels by the signs and coefficient composition, also when the first label is held fixed. At a new flag with old last label all predecessors would already be old. At a new final label only dropping that last label could give an old contribution, whose projection there is zero. Thus the zero extensions commute with coboundaries and the same check applies to the augmentation. Horizontal boundaries commute with coboundaries, so their total signed sum squares to zero.

2. **Vertical exactness.** At one vertex the augmented vertical complex contracts by prepending $e$. In degree zero the homotopy evaluates at $e$ and returns the result in $F(x)$. On positive degrees it evaluates on the flag with $e$ prepended, using zero for a repeated initial label. The two terms of the homotopy identity cancel in pairs by deletion except for deletion of the prepended label, giving the identity. If $e$ is already first, the sole surviving term comes from dropping that initial label before prepending. The augmentation is injective by its $e$-component.

3. **Total comparison.** Quotient by the image of the augmented horizontal chains. Each vertical column is exact by part 2. In a total cycle of the quotient take the greatest horizontal degree with a nonzero component. That component is vertically closed, so subtract the signed total boundary of a vertical primitive. All remaining terms have smaller horizontal degree. This proves the quotient acyclic, using boundedness at each cutoff. The inclusion of the augmented chains is natural in that cutoff. $\blacksquare$

---

<a id="9_flags/12_chains::lem::sweep"></a>`lem::sweep` << [def::vertical](#9_flags/12_chains::def::vertical), [def::transition](#9_flags/12_chains::def::transition)

**Lemma (One weight at a time).**
Suppose that for each $E,v$ there are zero transitions for $\mathcal H^v_E$ in positive horizontal degrees through $j+l$ with a common sufficient cutoff $T(R)\ge R$. It suffices to have these bounds at the successive ranks in use. Then $F$ has zero transitions in positive degrees through $j$ with cutoff given by at most $2l+1$ successive applications of $T$ starting at $R$. At any one application a maximum over the involved first labels and cohomology degrees suffices.

**Proof.**

1. **Largest weight.** We may replace all sizes and $l$ by their integer parts, since a size increase of at least one stays at least one. Pass by [total](#9_flags/12_chains::lem::total) to a total cycle of index $1\le i\le j$. On components in $J_E^v$ put weight

   $$
   w=2s(E)+v .
   $$

   Horizontal terms preserve weight. A vertical term with the same first label raises it by one. Adding a new first label decreases it by at least one. Also $s(E)+v\le l$ for a nonzero term, so $0\le w\le2l$.

2. **A horizontal cycle of classes.** Fix a component $z$ of largest weight, with first label $E$, cochain degree $v$ and horizontal degree $h=i+v$. The total cycle identity at horizontal degree $h$ and vertical degree $v+1$ for this label gives $\delta_E z=0$. Every other possible contribution would come from higher weight.

   At bidegree $(h-1,v)$ with first label $E$ the identity is

   $$
              \partial z+(-1)^{h-1}\delta_E b=0,
   $$

   where $b$ is the component at $(h-1,v-1,E)$, taken to be zero for $v=0$. Indeed adding $E$ as a new first label requires an old first label of size at least $s(E)+1$, so a contribution of that kind would have come from weight at least $2(s(E)+1)+v-1>w$. Thus $z$ represents a horizontal cycle in $\mathcal H_E^v$ of degree $h$, with $1\le h\le j+l$.

3. **Removal.** Fill this horizontal class at the supplied cutoff. Lift the filling flag by flag to vertical cocycles of first label $E$ at bidegree $(h+1,v)$. Subtract its total boundary. The same-first vertical term is zero and the part now left at $(h,v,E)$ is a vertical boundary. If $v=0$ this part is zero. Otherwise subtract the total boundary of a primitive at $(h,v-1,E)$ with sign $(-1)^h$. All other new components are of smaller weight.

   To check the two subtractions, note that the horizontal boundary of the first lift changes only the chosen component at weight $w$. Its other nonzero terms add a first label and therefore lower weight. The vertical primitive in the second subtraction has weight $w-1$, so only its same-first vertical boundary has weight $w$. Thus components of the same original weight do not interfere with one another. Use a common maximum cutoff for their removals. The weight strictly decreases between rounds and there are at most $2l+1$ rounds. Return by the natural isomorphism of [total](#9_flags/12_chains::lem::total). $\blacksquare$

---

<a id="9_flags/12_chains::lem::join_contraction"></a>`lem::join_contraction` << [def::vertical](#9_flags/12_chains::def::vertical)

**Lemma (Projection to a join).**
Let a finite order above $D$ have joins and use last-label coefficients $A(T)$ there. In the cochain complex with first label $D$ fixed, replace the coefficient system by $T\mapsto A(T\vee B)$ with its induced incidences for a fixed $B>D$. Use these whole groups, including $A(B)$ at $D$. This projected complex is exact, without any restriction on the groups $A(T)$ that may be zero.

**Proof.**
View the fixed-first complex as the augmented cochains of the strict upper order of $D$, with augmentation group $A(B)$ and all coboundary signs negated. Put $f(T)=T\vee B$ on the upper order. This retraction is above the identity, and the projected coefficients at $T$ and $f(T)$ agree with identity incidence. Its image has initial object $B$, so the augmented complex there contracts as in [total](#9_flags/12_chains::lem::total).

For the unnegated cochain signs the homotopy comparing $f^*$ to the identity takes the value on $T_0<\cdots<T_{v-1}$ given by

$$
 \sum_{i=0}^{v-1}(-1)^i
   c(T_0,\ldots,T_i,f(T_i),\ldots,f(T_{v-1})).
$$

It is zero from degree zero to the augmentation group. The last label has the same projected coefficient as $T_{v-1}$. Deleting a vertex away from the change of maps cancels with the term applying the homotopy after a deletion. At the changes, adjacent contributions cancel except for $f^*$ and the negative identity, just as in [prism](1_interval.md#9_flags/1_interval::lem::prism). Last deletions use projection to the same join. At the augmentation both maps are identity. Negate the homotopy for the fixed-first signs. Exactness follows since the retraction factors through the contractible augmented complex. $\blacksquare$
