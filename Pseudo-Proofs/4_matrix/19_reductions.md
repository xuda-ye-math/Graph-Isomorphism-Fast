---
namespace: 4_matrix/19_reductions
imports:
  - ../1_basics/2_groups.md
  - 15_detection.md
  - 16_corrections.md
  - 17_phases.md
  - 18_readings.md
  - 1_parameters.md
---

# Recursion through a nilpotent kernel

We assemble the corrected-table operations used for compact comparisons in [HJ](../references.md#references::ref::HJ). The orbit weight of [CL](../references.md#references::ref::CL) is adjusted to allow variable primes. We must pay separately for the number of tables and the number of arguments in each table. A factor polynomial in $q$ in the first count adds only $O(\log q)$ to the logarithm of the work per step. Allowing $q$ independent vector arguments in the second count could cost a factor $q^{dq}$ on a fiber of size $q^d$.

---

<a id="4_matrix/19_reductions::def::recursive"></a>`def::recursive` << [4_matrix/16_corrections::def::table](16_corrections.md#4_matrix/16_corrections::def::table), [4_matrix/17_phases::def::sequencing](17_phases.md#4_matrix/17_phases::def::sequencing)

**Definition (Kernel comparison).**
Use a group $\Gamma$ on the joint faithful image as in [inputs](1_parameters.md#4_matrix/1_parameters::def::inputs), with $\rho:\Gamma\twoheadrightarrow Q$ as in [detect](15_detection.md#4_matrix/15_detection::thm::detect), $E\le Q\le P$. For the two ordinary tables of one invocation, write $\Omega_0$ for their common domain with $\log(2+|\Omega_0|)\le M^{3/2}$ as in [inputs](1_parameters.md#4_matrix/1_parameters::def::inputs). Put

$$
   H=\max(1,\lceil\log|\ker\rho|\rceil),\quad
   T=1+\lceil\log(2+|\Omega_0|)\rceil,\quad
   R=\lceil\log(H+1)\rceil+3 .
$$

Use these same parameters in all the corrected-table calls derived from the invocation. The required output is either an exact cross-comparison or a necessary pair of named vector tables $V_{\mathrm s},V_{\mathrm t}$ and one actual translation $a\in\Gamma$ such that

$$
      g\text{ solves the original comparison}
                \quad\Longrightarrow\quad
                   \rho(ga^{-1}) V_{\mathrm s}=V_{\mathrm t}.
$$

In the second case $V_{\mathrm t}$ must fail invariance under $E$, and the arity is at most $t_0/10$. This implication is only a filter. Its use later will require another comparison of the original data in each surviving branch. A nonempty exact result must include its full target stabilizer, with image containing $E$.

---

<a id="4_matrix/19_reductions::lem::weight"></a>`lem::weight` << [def::recursive](#4_matrix/19_reductions::def::recursive)

**Lemma (Size of the fiber recursion).**
For one initial bit table repeatedly work on current position orbits. When the kernel moves an orbit, replace it by the comparisons of [phase](17_phases.md#4_matrix/17_phases::lem::phase) and [lower](17_phases.md#4_matrix/17_phases::lem::lower). Split the new positions into current orbits at their turn, permitting further subgroup restrictions at any step. The depth of fiber replacements is at most $T$. The total number of nonempty orbit calls and positions counted with multiplicity is at most

$$
                 2^{O(T(L+\log(2+M)))} .
$$

In particular for sufficiently large $M$ the log size $\log(2+|\Omega|)$ of each current position set is at most $M^{8/5}$.

**Proof.**
At each replacement an attached position has current kernel orbit shorter by a factor at least $q^d\ge2$ by [torsors](16_corrections.md#4_matrix/16_corrections::lem::torsors). Later restrictions only decrease that size. Thus even if the total domain grows, the product of the fiber sizes along any path of replacements is at most $|\Omega_0|$. This proves the depth bound and $q^d\le 2^T$ at each fiber.

For an integer $\sigma$ to be chosen, give a position $x$ weight $|Nx|^\sigma$ using the current kernel. In [count](17_phases.md#4_matrix/17_phases::lem::count) the number of tables per fiber is bounded by

$$
                C_0(sq(1+T)+1+b_q)\le 2^{C_1(L+\log(2+M))}
$$

for an absolute $C_1$, since $q,s\le2^L$, $H\le M^3+1$ and $T\le M^{3/2}+2$. Choose

$$
                \sigma=R+1+\lceil C_1(L+\log(2+M))\rceil.
$$

Each child table receives at most $q^{d(R+1)}$ positions. Their total weight summed over all issued tables from one fiber is bounded by

$$
        2^{C_1(L+\log(2+M))}q^{d(R+1)}
                     \left(\frac{|Nx|}{q^d}\right)^\sigma
               \le q^d |Nx|^\sigma .
$$

Indeed $\sigma-(R+1)$ absorbs the table count because $q^d\ge2$. The right side is the old fiber weight, since all $q^d$ points are in one kernel orbit.

When a table is processed in successive orbits, the remaining positions are unprocessed and invariant under the restricted group. Thus splitting never charges a position twice at this depth. At each depth the weight is bounded by the initial weight $2^{T(1+\sigma)}$, which counts all positions and bounds the number of nonempty calls there. Multiplying by $T+1$ gives the claimed bound. Finally $L\le M^{1/8192}$ implies the exponent is $o(M^{8/5})$. $\blacksquare$

---

<a id="4_matrix/19_reductions::thm::kernel"></a>`thm::kernel` << [def::recursive](#4_matrix/19_reductions::def::recursive)

**Theorem (Exact answer or necessary table).**
A kernel comparison can be performed in deterministic bit time $2^{O(L M w)}(I+2)^{O(1)}$.

**Proof.**

1. **Sequential procedure.** Number original colors by the same names on both sides. Use successive bit tables with zero correction over any one prime in $\mathcal P$. Begin with the identity translation and $\Gamma$. Follow [sequencing](17_phases.md#4_matrix/17_phases::def::sequencing) throughout. Work on one current orbit of the table to be imposed. The kernel of the current subgroup on the fixed quotient map is a subgroup of the original nilpotent kernel. The prime and order bounds persist. We check inductively that every successful exact operation retains an image containing $E$.

2. **Fixed positions.** When the current kernel fixes the positions, compute the data of [quotient](18_readings.md#4_matrix/18_readings::def::quotient). If the target cocycle vanishes on $E$ use [exact](18_readings.md#4_matrix/18_readings::lem::exact), giving the required image property on success. Otherwise use [reading](18_readings.md#4_matrix/18_readings::lem::reading), applicable by [weight](#4_matrix/19_reductions::lem::weight). A failure terminates the cross-comparison. On a necessary table return it immediately, together with the product $a$ of all source translations performed since entrance.

   Indeed any original solution still belongs to the surviving coset $\Gamma' a$ at this point. Its left factor $ga^{-1}$ must match the current data since every comparison imposed along the way was necessary for a match of its parent. The subgroup projection used in the reading is the restriction of the original $\rho$. Thus the returned table has exactly the implication of [recursive](#4_matrix/19_reductions::def::recursive), even though its construction used a possibly smaller subgroup.

3. **Moving positions.** Otherwise form the fibers and normalize the coordinates by [torsors](16_corrections.md#4_matrix/16_corrections::lem::torsors) and [normalize](16_corrections.md#4_matrix/16_corrections::lem::normalize). Invoke the procedure recursively on the tables of [phase](17_phases.md#4_matrix/17_phases::lem::phase), followed in equal characteristic by [lower](17_phases.md#4_matrix/17_phases::lem::lower). Each recursive call has a strictly smaller kernel orbit by [weight](#4_matrix/19_reductions::lem::weight). Each exact success translates the affected source tables and restricts to the full new target stabilizer.

   If a deeper call returns a necessary table, step 2 already accounts for all earlier translations, including those inside this orbit. Coordinate changes add the same function on both sides and need no group translation. When the entire sequence succeeds, the two phase lemmas prove exact agreement on the orbit, so only remaining orbits of the parent table need to be processed. Induction proves the asserted image property and exactness, including on the original names.

4. **Bit cost.** Keep the faithful entry action and the actions on current tables along the active path, using $(x,z)$ for corrected entries. Their total sizes are bounded by a polynomial in the explicit input, the count of [weight](#4_matrix/19_reductions::lem::weight), $2^L$, and the sizes of the original vector domains. Orbit and stabilizer computations use [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations) on these paired actions. After each operation prune generators on the faithful action by membership, giving at most $M^3$ generators that strictly enlarge a subgroup.

   For each individual operation use the current subgroup generators on the paired actions. Evaluate the straight-line programs obtained in this computation on every action currently needed, then retain only the resulting explicit actions. Temporary orbits and phase supports need only be invariant under the subgroup at this operation. No prior temporary data have to be treated as new input of successively raised polynomial degree.

   Each node thus costs a fixed polynomial in these bounds apart from the stated work in [reading](18_readings.md#4_matrix/18_readings::lem::reading), itself within $2^{O(LMw)}(I+2)^{O(1)}$. The number of calls per bit has logarithm $o(M^{8/5})$, less than $Mw$ for large $M$. Different original bits add at most a polynomial factor in $I+2$. This proves the deterministic time bound. $\blacksquare$
