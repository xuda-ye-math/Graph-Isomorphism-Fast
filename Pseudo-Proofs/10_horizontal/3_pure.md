---
namespace: 10_horizontal/3_pure
imports:
  - ../8_chart/1_frames.md
  - ../9_flags/10_type.md
  - ../9_flags/12_chains.md
  - ../9_flags/19_lifts.md
  - ../9_flags/20_moments.md
  - ../9_flags/21_normalizer.md
  - 2_letters.md
---

# Positive transitions for pure degree

The bound here must be independent of the number of simple factors and of the exponent of a coefficient group. In the fixed-interval descent of [HJ](../references.md#references::ref::HJ) we move a cycle once to a working interval. A simple quotient at a higher vertex lets us replace it by a cycle in a smaller system **on that same interval**. At the end one further shift kills the remaining cycle.

We use ranks in a single relative source and exterior room as in [reserve](../9_flags/19_lifts.md#9_flags/19_lifts::def::reserve). Stability in [pure_interval](2_letters.md#10_horizontal/2_letters::def::pure_interval) is the strong stability of [stability](../9_flags/21_normalizer.md#9_flags/21_normalizer::def::stability), throughout the whole upper range used here.

---

<a id="10_horizontal/3_pure::thm::pure_transfer"></a>`thm::pure_transfer` << [10_horizontal/2_letters::def::pure_interval](2_letters.md#10_horizontal/2_letters::def::pure_interval), [10_horizontal/2_letters::def::letter](2_letters.md#10_horizontal/2_letters::def::letter), [10_horizontal/2_letters::def::simple_test](2_letters.md#10_horizontal/2_letters::def::simple_test), [9_flags/12_chains::def::transition](../9_flags/12_chains.md#9_flags/12_chains::def::transition), [9_flags/19_lifts::def::reserve](../9_flags/19_lifts.md#9_flags/19_lifts::def::reserve)

**Theorem (Pure systems).**
For an equivariant system $F$ on a relative source as in [pure_interval](2_letters.md#10_horizontal/2_letters::def::pure_interval), assume terminal fixation everywhere and pure degree at most $d$ from rank $b_0$ onward. For every $b\ge0$ and $j\ge1$ there are zero transitions from $b$ in positive horizontal degrees through $j$, at cutoff

$$
 w=\max(b,b_0)+C(j+1)(1+d)
$$

with $C$ absolute. It suffices that the hypotheses hold through $w$ and that the relative ambient dimension be at least $w+e_j$. All ranks are relative to the fixed base.

**Proof.**

1. **Uniform constants.** Take $d$ integral as in the degree definition and let $t=100000(16d+2)$, $s_0=2t$ and $c_0=2t+2$. At a vertex $x$ of rank $B\ge b_0$, [fixed_vertex](../9_flags/21_normalizer.md#9_flags/21_normalizer::lem::fixed_vertex) expresses any element stable at $z\le x$ as a sum of elements stable at vertices of rank at most $s_0$ when $B-\operatorname{rk}z\ge c_0$. Each summand stays in the orbit span under the supported scalar preimage at the same $x$. Thus an invariant subgroup at $x$ containing the element contains all summands.

   Use the ordinary moment bounds of [test](../9_flags/20_moments.md#9_flags/20_moments::thm::test) and [ordinary](../9_flags/20_moments.md#9_flags/20_moments::cor::ordinary) with source rank bound $s_0$ and pure degree $d$. Denote by $T_0$ a bound on the rank $b_*$ generating the free ordinary test kernel, enlarged to at least $s_0$. Write $M\ge1$ for the required extra testing rank. Both can be chosen of order $O(1+d+s_0)$. The cutoff in the ordinary homology calculation is $T=O((j+1)(1+d+s_0))$. All bounds are uniform in the number of indices and the chosen simple.

   Choose the anchor rank, working interval and one testing rank by

   $$
   \begin{aligned}
      B&=\max(b,b_0,T_0+1)+c_0,\\
      a_0&=\max(B,T)+g_j,\\
      \mathcal W&=[B,a_0],\qquad
      r=a_0+M.
   \end{aligned}
   $$

   By the linear bounds we can require $r+j\le w$. Fix one vertex $y_*$ of rank $r$ throughout. The exterior spare $e_j$ includes at least $n_*+4$ axes since $j\ge1$. In particular the extra room for the second application of [fixed_vertex](../9_flags/21_normalizer.md#9_flags/21_normalizer::lem::fixed_vertex) at support rank $T_0+1$ was included in $B$.

2. **Starting in the working interval.** Take a cycle of degree $1\le i\le j$ entering at ranks through $b$. Apply [transport](../9_flags/19_lifts.md#9_flags/19_lifts::cor::transport) with lower bound $B$ to get a homologous cycle on $[B,a_0]$. Its entries are sums of images from input vertices $x_0$. For each of these contributions to a vertex $y$, choose an intermediate $x$ of rank $B$ between $x_0$ and $y$, by [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention).

   The entry mapped to $x$ is stable at $x_0$. Part 1 gives a sum of elements at $x$ stable at lower vertices of rank at most $s_0$. Use these as indices for actual letters, or simply use all such triples in the original system. They form a finite set. The new cycle has coefficients in the system $P_F$ of [simple_test](2_letters.md#10_horizontal/2_letters::def::simple_test), since each of the values is available by the identity coset. This is a subsystem, so the cycle is already closed in it.

3. **One comparison.** Continue with the current family of actual letters, writing $P_F$ for its generated system. If $P_F(y_*)\ne0$, a nonzero simple quotient under the full stabilizer exists by finiteness. Use it for a simple test with actual kernel $K$. By [tested](2_letters.md#10_horizontal/2_letters::lem::tested) the test on the common rank-$r$ upper frame is an equivariant map on ordinary ordered endpoints, with semisimple elementary target of pure degree at most $d$ for the supported scalar.

   Since $r=a_0+M$, [test](../9_flags/20_moments.md#9_flags/20_moments::thm::test) applies on every ordinary subframe $U$ through rank $a_0$, including ranks below $B$. Its free kernels are generated through rank $T_0$. In its notation, $L$ consists of moments through degree $2d+2$ and $\overline K$ is generated by the small kernels on moments. We have

   $$
      L_{\mathrm{free}}(U)/K_{\mathrm{free}}(U)
                    \ \simeq\ L(U)/\overline K(U).
   $$

   By [tested](2_letters.md#10_horizontal/2_letters::lem::tested) the left quotient is independent of the paired embedding into the testing frame. The source indices remain fixed.

   By [ordinary](../9_flags/20_moments.md#9_flags/20_moments::cor::ordinary) the pullback of that quotient to the actual interval $[B,a_0]$ has zero positive homology through degree $j$. It is the quotient $P_F/K$ there. Project the current cycle to this quotient, fill on the same interval and lift the filling entry by entry to $P_F$. Subtracting the boundary leaves a cycle in $K$ on that interval, homologous to the previous cycle in $F$. The ordinary moment description was required only through rank $a_0$.

4. **Regeneration at the same anchors.** The free kernel conclusion gives the hypothesis of [regeneration](2_letters.md#10_horizontal/2_letters::lem::regeneration). It expresses $K$ on $[B,a_0]$ by actual kernel elements at anchors of rank $B$, stable at vertices of rank at most $T_0+1$. Stability holds throughout the original range. Each $K(x)$ is invariant under $\Gamma_x$ by the transport assertion of [tested](2_letters.md#10_horizontal/2_letters::lem::tested). Apply [fixed_vertex](../9_flags/21_normalizer.md#9_flags/21_normalizer::lem::fixed_vertex) again at the same anchors. All resulting elements remain in $K(x)$.

   Take the next family of letters to consist of all triples with $x$ of rank $B$, $v\in K(x)$ and $v$ stable at $z\le x$ of rank at most $s_0$. Their actual values form a subsystem of the preceding $P_F$ at every rank by [evaluation](2_letters.md#10_horizontal/2_letters::lem::evaluation), since all their anchors belong to that system and it is equivariant. Through rank $r$ they lie in the actual test kernel by incidence and equivariance. On $[B,a_0]$ their values generate exactly $K$ by the preceding compression and the identity placements. Thus the residual cycle uses this new family.

5. **Finite descent at one vertex.** At $y_*$ the new group lies in the kernel of a nonzero quotient, so $|P_F(y_*)|$ strictly decreases. Repeat parts 3 and 4 until this group is zero. Each modification of the cycle used only $\mathcal W$.

   By transitivity all groups of this subsystem at rank $r$ are now zero. Every actual letter evaluated at any higher vertex factors through rank $r$. Indeed choose a representative taking its anchor below the receiving vertex and insert an intermediate vertex of rank $r$ by [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention). Thus the whole subsystem vanishes at and above $r$.

   Finally shift from $a_0$ into $[r,r+j]$ by [transport](../9_flags/19_lifts.md#9_flags/19_lifts::cor::transport). This is a zero chain map on the residual cycle because its subsystem vanishes there. The shift is homologous to inclusion in $F$ by the same integral carriers. Together with the starting shift and the successive boundaries this fills the input within $w$. $\blacksquare$

---

<a id="10_horizontal/3_pure::cor::partial_transfer"></a>`cor::partial_transfer` << [10_horizontal/2_letters::def::pure_interval](2_letters.md#10_horizontal/2_letters::def::pure_interval), [9_flags/12_chains::def::transition](../9_flags/12_chains.md#9_flags/12_chains::def::transition), [9_flags/10_type::def::field_type](../9_flags/10_type.md#9_flags/10_type::def::field_type), [9_flags/19_lifts::def::reserve](../9_flags/19_lifts.md#9_flags/19_lifts::def::reserve)

**Corollary (One prescribed partial mark).**
In a relative source $\mathcal Y(H,B_0)$ impose a signed mark $D$ on the complement of the base. Use a covariant system $F$ on the vertices containing $D$, with transport for the full preimage in $H$ of its pointwise stabilizer and trivial terminal actions. At $x$ of relative frame $X\ge D$, write $T_D^X$ for the pointwise stabilizer of $D$ in $\mathrm{SL}(X)$.

Put $c=b(D)$ for the minimum completion rank of the mark and $\delta=2c-|D|$. Fix an entering rank $b$. Suppose the subsystem generated through $b$ has pure degree at most $d$ at every rank from $b_0$ onward for the full preimage of $T_D^X$ in $\Gamma_x$. Then transitions from $b$ vanish in positive degrees through $j$ at cutoff

$$
 \max(b+\delta,b_0)+C(j+1)(1+d)
$$

for $j\ge1$. Require the same exterior spare $e_j$ there. The degree hypothesis is needed only through this cutoff.

**Proof.**

1. **Completion.** Work in the subsystem generated through $b$, which contains the entering chains and is equivariant because the generation rank is invariant. Extend it by zero off the upper order defined by $D$. This gives a covariant system whose nonzero chains already have all their vertices in that upper order. Choose a minimum paired completion $C$ of $D$ of rank $c$ by [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion). 
   If $b<c$, the entering complex is zero. Otherwise choose complements of $D^\pm$ in $C^\pm$ as a new partial mark of size $\delta\le c$. Through degree $\min(j,b)$ use [transport](../9_flags/19_lifts.md#9_flags/19_lifts::cor::transport) with lower bound zero to impose this mark. The top rank is $b+\delta$. No entering flags have degree greater than $b$. The homotopy preserves $D$, and the image contains both lists of $C$.

2. **Restriction and return.** The resulting source over $C$ has host $H[C]$ by [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention). It acts on the system since its scalar fixes $D$ pointwise. At each such $x$ the new supported scalar is on $X\ominus C$ and its preimage in the new normalizer covers that scalar. The block realizes the middle scalar of $T_D^X$ by [Levi](../9_flags/10_type.md#9_flags/10_type::lem::Levi). Its full preimage in the new normalizer is contained in the old preimage and tests the same degree by [type_rules](../9_flags/10_type.md#9_flags/10_type::lem::type_rules). Terminal fixation is inherited.

   Use [pure_transfer](#10_horizontal/3_pure::thm::pure_transfer) in the new relative ranks with entering rank $b+\delta-c$ and lower threshold $\max(0,b_0-c)$. Restoring $c$ gives the claimed bound since $b+\delta\ge c$. The number of exterior axes at a given frame is unchanged by this change of base. The filling in the generated subsystem is also a filling in $F$. $\blacksquare$
