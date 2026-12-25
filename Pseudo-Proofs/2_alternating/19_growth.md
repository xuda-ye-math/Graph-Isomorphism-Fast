---
namespace: 2_alternating/19_growth
imports:
  - 11_anchor.md
  - 12_smoothing.md
  - 13_partitions.md
  - 18_sites.md
  - 1_ports.md
  - 4_palette.md
  - 9_scalar.md
---

# Closed vertex sets and growth by marked units

We return from a weighted law to the actual vertices in [HJ](../references.md#references::ref::HJ). A reached set is first closed under the original lists of completions. The outside vertices then fall into units, each of which must enter a larger closed set as a whole. These units are the points to which the weighted site argument applies.

The distinction between two kinds of support matters. Smoothing can add many positive triples to the law on vertices. After projection to units, every such positive triple still has an original witness, because the smoothing markers are already in the reached set. We use the projected masses to choose what to reach, and only the original short lists to reach it.

---

<a id="2_alternating/19_growth::def::input"></a>`def::input` << [2_alternating/4_palette::def::local](4_palette.md#2_alternating/4_palette::def::local), [2_alternating/11_anchor::def::raw](11_anchor.md#2_alternating/11_anchor::def::raw), [2_alternating/12_smoothing::def::law](12_smoothing.md#2_alternating/12_smoothing::def::law)

**Definition (The two inputs for growth).**
Write $V$ for the $v=q-O(t)$ remaining letters. Use a raw symmetric triple relation on $V_0\subseteq V$ with at most $J$ positive completions per pair. Use also a set $L_0\subseteq V_0$ of positive probability weights $\nu$ and a symmetric measure $T$ there, satisfying the pair bounds with row deficit at most $e$ as in [law](12_smoothing.md#2_alternating/12_smoothing::def::law).

- In the exact case of [stable](4_palette.md#2_alternating/4_palette::prop::stable), take $V_0=L_0=V$, use the positive support of $w$ as raw relation with the actual weights retained, and set $\nu(i)=1/v$, $T(i,j,k)=w(i,j,k)/v^2$. This gives pair equality and $e=0$. Here one can take $J=3B$.
- In the anchored case use $V_0,\mathcal R$ from [prune](11_anchor.md#2_alternating/11_anchor::lem::prune), with the indicated anchor $z$ prescribed outside $V_0$. Use $L_0,\nu,T$ from [smooth](12_smoothing.md#2_alternating/12_smoothing::lem::smooth) with $e=2^{-504}$. The raw relation is $\mathcal R$ and the bound $J$ is the one from [thresholds](9_scalar.md#2_alternating/9_scalar::def::thresholds). Prescribe the actual ordered list of smoothing markers, including the center.

In both cases $\nu(i)\ge1/(12v)$ on $L_0$. Put $D_0=2^x$. Use $W=W_*=2^{C_W x^4}$ of [scale](1_ports.md#2_alternating/1_ports::def::scale). Choose $C_W$ large enough for the bounds in this calculation, all of which depend only on the fixed cuts and numerical constructions. In particular $W$ bounds $\log(J+2)$, the number of smoothing markers plus one, and the number of marked pairs in [cover](11_anchor.md#2_alternating/11_anchor::lem::cover) with $W_0=32 bG_0$.
These bounds follow from the formulas and [sizes](1_ports.md#2_alternating/1_ports::lem::sizes). The list bound $J$ itself may exceed $W$.

---

<a id="2_alternating/19_growth::def::units"></a>`def::units` << [def::input](#2_alternating/19_growth::def::input)

**Definition (Raw closure and units).**
The raw closure of a set of vertices in $V_0$ is obtained by repeatedly adjoining every raw completion of a pair already in the set, allowing repetitions. Start with $U$ the raw closure of the smoothing markers and one prescribed point of $L_0$, and at later steps keep $U$ closed and containing these marks.

The units at a given $U$ are $U$ and the components on $V_0\setminus U$ with an edge between distinct $i,j$ when $(u,i,j)$ is raw for some $u\in U$. For each unit $C$ let $a_C=\nu(C\cap L_0)$, where weights outside $L_0$ count as zero. Write $m_1=a_U$. The raw projected relation on unit names contains precisely the ordered triples of units having a witness in the raw relation.
Its scope includes repeated names and zero-mass units. Thus even a unit missed by $L_0$ can participate in a raw closure. We distinguish a **unit**, determined by the raw relation at this $U$, from a **site**, which may group several unit names together after applying [sites](18_sites.md#2_alternating/18_sites::thm::sites).

---

<a id="2_alternating/19_growth::lem::witness"></a>`lem::witness` << [def::units](#2_alternating/19_growth::def::units)

**Lemma (What projection preserves).**
Every closed enlargement of $U$ contains every unit it meets. A union of units containing $U$ is closed exactly when its names are closed under the raw projected relation. Every positive triple of $T$ projects to a tuple of unit names in this raw projected relation. In particular, in a positive triple with one entry in $U$ the other two are in the same unit.

**Proof.**

If a larger closed set meets an exterior unit, it contains all its vertices by following its edges with the corresponding points of $U$. If a projected tuple has its input units in a chosen union, both physical inputs of a raw witness are already present. Closure then forces its output unit. Conversely every actual raw completion is such a witness. This proves the equivalence.

A raw triple with one entry in $U$ has its other entries both in $U$ or both outside $U$, by symmetry and closedness. If outside, they are in one component. In the exact case this proves the assertion. In the anchored case start with the unsmoothed law and induct over the moves of [move](12_smoothing.md#2_alternating/12_smoothing::def::move). Suppose each present positive triple has a raw witness on its projected units.
An off-diagonal transition from $i$ to $j$ at marker $c$ requires a current positive triple $(i,c,j)$. Its projected witness has middle entry in $U$. Thus $i,j$ belong to the same unit. Each transition in each role preserves the projected tuple, and every new positive entry arises from an old positive entry by such moves. The final restrictions and clipping only delete support.
This argument works afresh at every current $U$ containing the markers. $\blacksquare$

---

<a id="2_alternating/19_growth::prop::growth"></a>`prop::growth` << [def::units](#2_alternating/19_growth::def::units), [2_alternating/18_sites::def::output](18_sites.md#2_alternating/18_sites::def::output), [2_alternating/13_partitions::def::weights](13_partitions.md#2_alternating/13_partitions::def::weights)

**Proposition (One visit to a closed set).**
At every $U$ one can choose one of the following. Every isomorphism of the selected tables respecting the pins and prescribed marks carries the result to the one reproduced with the same numerical choices.

- Stop with $m_1\ge1/4$.
- Prescribe $r\ge1$ additional unit names and obtain a set of at most $W$ units containing those names. The closure $U^+$ of their union with $U$ has mass greater than $m_1D_0^r$.
- Stop with a table choice on a set of units containing $U$. Each site contains at most $W$ units. The union $S$ of $U$ and all exterior units in visible sites has mass greater than $3(1-2e)/4$. The number of additional marks is at most $W$.

In every case an earlier unit mark is retained as an actual subset of the vertices at the visit where it was made. The number of additional unit marks along any sequence of growth steps, excluding a final table choice, is at most $\log_{D_0}(12v)$. Each visit and the corresponding target reproduction with tried images use $q^{O((1+x)^3)}$ work before computing any vertex maps.

**Proof.**

1. **Mass on the large units.**
   If $m_1\ge1/4$ stop. Otherwise use [witness](#2_alternating/19_growth::lem::witness). For a unit $C$, using symmetry and extending $T$ by zero outside $L_0$, we have

   $$
           T(C,U,V_0)=T(C,U,C)\le a_C\min(m_1,a_C)
   $$

   by the pair bounds on $(C,U)$ and on $(C,C)$. The sum over units is at least $(1-e)m_1$. Write $d$ for the combined mass of units of mass below $m_1/2$. Comparing the deficits from $a_C m_1$ gives

   $$
         d\,m_1/2\le
           \sum_C \big(a_C m_1-T(C,U,V_0)\big)
            =m_1-T(V_0,U,V_0)\le e m_1.
   $$

   Hence $d\le2e$, since $U$ contains a prescribed point of $L_0$ and $m_1>0$. Retain $U$ and all units of mass at least $m_1/2$.

2. **The two-unit test.**
   For every ordered pair of retained units, allowing equal names, compute the raw closure of the pair together with $U$. Use all units in the raw projected relation for this computation. If any such closure has mass greater than $m_1 D_0^2$, use those two names as the additional marks and take just them as the selected set. This gives the growth assertion with $r=2$.

   Otherwise delete the light units from $\nu,T$ by [delete](12_smoothing.md#2_alternating/12_smoothing::lem::delete) and project onto the retained units. The resulting probability and measure have pair domination and row deficit at most $e+2d\le5e<\epsilon_0$. Every positive completion is in the raw closure of its two input units together with $U$, by [witness](#2_alternating/19_growth::lem::witness).
   This closure has mass at most $m_1D_0^2$ and each retained unit has mass at least $m_1/2$ before normalization. The projected law therefore has at most $2D_0^2$ positive completions per pair. This bound is obtained on the retained units even when the original smoothed law has long support lists on vertices.

3. **Use the site reduction.**
   Apply [sites](18_sites.md#2_alternating/18_sites::thm::sites) with $D=4D_0$ and $L_*=2D_0^2$. A growth choice gives more than $(4D_0)^r$ retained units. Their total mass is greater than $(4D_0)^r m_1/2\ge m_1D_0^r$ for $r\ge1$. On a table choice the total mass of visible sites exceeds $3/4$ after normalization. Before normalization it is greater than $3(1-d)/4$.
   Including the global $U$ preserves this lower bound even when its site is invisible. The individual size and additional mark bounds of that theorem are absorbed by $W$. The two-unit test, site computation and reproduction satisfy the indicated time bound.

4. **Growth and correspondence.**
   A prescribed unit is a particular actual subset at the current visit, specified by its image among the target units. For a growth step the new closed set contains all selected units, so every such permanent mark is available in full there. A later change of partition does not rename these old subsets.
   True maps preserving the presupposed marks send the current closure, units, mass tables and all prescribed constructions to their counterparts. At a final table choice a marked unit outside the reached union is kept for the final vertex test.

   Initially $m_1\ge 1/(12v)$. For growth moves with numbers of marks $r_1,\ldots,r_l$, the final mass is at least $D_0^{\sum_i r_i}/(12v)$ and never exceeds one. This gives the stated mark bound. $\blacksquare$
