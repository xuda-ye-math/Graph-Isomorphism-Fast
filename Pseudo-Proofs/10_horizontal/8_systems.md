---
namespace: 10_horizontal/8_systems
imports:
  - ../8_chart/1_frames.md
  - ../8_chart/5_orbits.md
  - ../9_flags/10_type.md
  - ../9_flags/12_chains.md
  - ../9_flags/14_rows.md
  - ../9_flags/19_lifts.md
  - ../9_flags/6_names.md
  - 1_obstruction.md
  - 4_ordinary.md
  - 5_germs.md
  - 7_activation.md
---

# The literal and active first-list systems

The quotient $F(x)=M(x)/D(x)$ of the active coefficients is the target of the first-homology test<sup>[compatibility](1_obstruction.md#10_horizontal/1_obstruction::thm::compatibility)</sup>. In the affine comparison of [HJ](../references.md#references::ref::HJ), a vertical flag records successive occurrences of point terminals. At a fixed first occurrence, its first lists of names suffice for cohomology<sup>[first_lists](5_germs.md#10_horizontal/5_germs::thm::first_lists)</sup>.

There are two ways to use these lists. Keeping **literal** positions gives an array depending on the ordinary frame alone. Keeping **active** values involves the chosen terminal as well. We will use the image of the active cohomology in the literal cohomology. This image has the two types of control required in [bounds](4_ordinary.md#10_horizontal/4_ordinary::def::bounds), one on its entire group at a receiving frame and the other on each arriving span.

Work in the setting of [active](1_obstruction.md#10_horizontal/1_obstruction::def::active) with scalar field $E=\mathbb F_q$ and characteristic $p$. We write $\eta$ for a position and $x=(X,A_x)$ for a decorated vertex. Assume the rank and exterior conditions of the germ calculus<sup>[germ](5_germs.md#10_horizontal/5_germs::def::germ)</sup> over the entire range in use. The rank bound for the completion of one position mark is $r$, and the maximum moving count is $m$.

---

<a id="10_horizontal/8_systems::def::projected"></a>`def::projected` << [10_horizontal/1_obstruction::def::active](1_obstruction.md#10_horizontal/1_obstruction::def::active), [10_horizontal/5_germs::def::germ](5_germs.md#10_horizontal/5_germs::def::germ), [10_horizontal/5_germs::def::literal](5_germs.md#10_horizontal/5_germs::def::literal), [9_flags/12_chains::def::vertical](../9_flags/12_chains.md#9_flags/12_chains::def::vertical)

**Definition (Germ projections on the whole star).**
Use the coefficient system of [literal](5_germs.md#10_horizontal/5_germs::def::literal), with working rank at least $r$. We recall the projections to specify all positions in a denominator. An occurrence at a frame and its perfect restrictions to larger frames represent the same germ<sup>[germ](5_germs.md#10_horizontal/5_germs::def::germ)</sup>. Write $\gamma_\eta$ for the germ of the point occurrence $L_\eta(X)$ whenever $\eta\in Y_X$. This is independent of the eligible frame by [point_terminal](../9_flags/14_rows.md#9_flags/14_rows::lem::point_terminal) and a common enlargement. Use the order of germs by reverse inclusion after enlargement, with initial germ $0$ given by the whole cover.

The auxiliary common frames above the working rank compare subgroups alone. The equality of the two restricted point terminals there follows from maximality of the perfect subgroup fixing the given point, as in [point_terminal](../9_flags/14_rows.md#9_flags/14_rows::lem::point_terminal). This uses no row at any auxiliary frame.

At $x$ take the predecessors of all active position germs, including the germs themselves and $0$. For a germ $\gamma$ put

$$
 \widehat J_\gamma=\{\eta:\gamma\le\gamma_\eta\},\qquad
 Y_X(\gamma)=Y_X\cap\widehat J_\gamma,\qquad
 R(S)=\bigoplus_{\eta\in S}R_\eta .
$$

Define

$$
 F(\gamma,x)=\operatorname{im}\left[
 M(x)\longrightarrow
 R(Y_X(\gamma))/\operatorname{pr}_{Y_X(\gamma)}D_X\right].
$$

All projections here start from the whole indicated group and forget the other coordinates. In particular all inactive positions of $Y_X(\gamma)$ remain in this denominator. Put $J_\gamma^\bullet$ for the fixed-first complex at $\gamma$ in the last-label cochain system of these coefficients. The complex is zero where no such flag contributes. Thus a flag $\gamma=\xi_0<\cdots<\xi_v$ has entry in $F(\xi_v,x)$. Holding the first label fixed means omitting the face that drops $\xi_0$.

---

<a id="10_horizontal/8_systems::lem::initial"></a>`lem::initial` << [def::projected](#10_horizontal/8_systems::def::projected)

**Lemma (Horizontal incidence on germs).**
The germ projections form a last-label system with initial coefficient $F(x)=M(x)/D(x)$, of size bound $m$ in [vertical](../9_flags/12_chains.md#9_flags/12_chains::def::vertical).

**Proof.**
By [pointing](1_obstruction.md#10_horizontal/1_obstruction::lem::pointing) all point terminals are occurrences of rank at most $m$. Their predecessor intervals are preserved by restriction as in [order](5_germs.md#10_horizontal/5_germs::lem::order), and their ranks increase under strict comparison by [cut](../9_flags/6_names.md#9_flags/6_names::lem::cut). The chosen position germs and all predecessors of an old active position persist, since activity persists. In particular a flag with nonzero last coefficient lies entirely in the predecessor interval of a point germ of rank at most $m$.

Increasing the germ shrinks the projected set and gives the indicated coefficient map by projection of the same denominator. Along ordinary incidence the projections of old rows extend by zero and the active sums include into the new ones. These operations commute. A new final germ cannot be carried by any old active position, so its projection of an old active array is zero. Finally $Y_X(0)=Y_X$ and the kernel of the defining map on $M(x)$ at $0$ is exactly $D(x)$. $\blacksquare$

---

<a id="10_horizontal/8_systems::def::literal"></a>`def::literal` << [def::projected](#10_horizontal/8_systems::def::projected), [9_flags/19_lifts::def::source](../9_flags/19_lifts.md#9_flags/19_lifts::def::source), [9_flags/6_names::def::name](../9_flags/6_names.md#9_flags/6_names::def::name)

**Definition (One representative and its literal positions).**
We continue with [literal](5_germs.md#10_horizontal/5_germs::def::literal), making the frame in each subscript explicit. Fix a first germ $\gamma$ with representative $H$ at a full frame $C$ and work in the relative source $\mathcal Y(H,C)$. Here $H$ is an occurrence of rank at most $m$ in $G[C]$. It contains an allowed terminal by [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention). At each $x$ in this source write $H_X=H[X]$. Thus $C\le X$ and $A_x\le H_X$.

1. Use the positions and signed first lists

   $$
   J_X=\{\eta\in Y_X:L_\eta(X)\le H_X\},\qquad
   W_\eta(X)=\ker\big(N(H_X)\to N(L_\eta(X))\big)
     \quad(\eta\in J_X).
   $$

   Here $N$ denotes the two name spaces. A position in $J_X$ has an actual subgroup inclusion at $X$. This implies membership in $Y_X(\gamma)$, where inclusion need only hold after enlargement.
   For a signed list $T\le N(H_X)$ put $Z_{X,T}=\{\eta\in J_X:T\le W_\eta(X)\}$. Use the order of all $T$ contained in at least one such list $W_\eta(X)$, together with $0$. Imposing the simultaneous zeros for $T$ gives a first-list germ $\gamma(T)$ above $\gamma$. The germ is independent of the origins, and $\gamma(0)=\gamma$, by [first](5_germs.md#10_horizontal/5_germs::lem::first).
2. For a subgroup of a coordinate product write $D[J]$ for the subgroup supported on $J$. Define

   $$
   D'_X=(\operatorname{pr}_{Y_X(\gamma)}D_X)[J_X],\qquad
   B_X(T)=R(Z_{X,T})/\operatorname{pr}_{Z_{X,T}}D'_X,\qquad
   B^\circ_x(T)=\operatorname{im}\big(M(x)[Z_{X,T}]\to B_X(T)\big).
   $$

   The order of operations in $D'_X$ matters. A lift to $D_X$ must be zero on $Y_X(\gamma)\setminus J_X$. Entries outside $Y_X(\gamma)$ remain free.
   For example, take one coordinate in each of $J_X$, $Y_X(\gamma)\setminus J_X$ and $Y_X\setminus Y_X(\gamma)$, in this order. A row $(1,0,1)$ gives the entry $1$ in the first coordinate after these operations. A row $(1,1,0)$ fails the zero requirement. Simply forgetting both other coordinates would admit both rows.
3. Use the fixed-first cochains at $0$ with these coefficients and with last projections. Write $B_X^\bullet,(B^\circ_x)^\bullet$ for the complexes. Write $J_{\gamma,\mathrm{first}}^\bullet(x)$ for the restriction of the germ complex to the corresponding simultaneous first-list flags beginning at $\gamma$. Use zero groups at noncontributing flags. For each $v$ put

   $$
   I^v(x)=\operatorname{im}\big(H^v(B^\circ_x)\longrightarrow H^v(B_X)\big).
   $$

---

<a id="10_horizontal/8_systems::lem::first_diagrams"></a>`lem::first_diagrams` << [def::literal](#10_horizontal/8_systems::def::literal)

**Lemma (Maps with the actual denominator).**

1. On the anchored source there are natural cochain maps

   $$
   J_\gamma^\bullet\longrightarrow J_{\gamma,\mathrm{first}}^\bullet
   \longleftarrow (B^\circ)^\bullet
   \longrightarrow B^\bullet .
   $$

   The first gives a cohomology isomorphism, the second is termwise onto and the third termwise injective.
2. The literal diagram $B_X^\bullet$ and its incidence maps depend only on the ordinary frame and the fixed anchor. All diagrams are equivariant for $H$. At a fixed frame $H_X$ fixes every first-list flag as an index. The whole terminal $A_x$ acts trivially on $I^v(x)$.

**Proof.**

1. **Comparison.** By [first_lists](5_germs.md#10_horizontal/5_germs::thm::first_lists), restriction to first lists gives the indicated cohomology isomorphism. Its comparison also gives

   $$
   Z_{X,T}=J_X\cap Y_X(\gamma(T)).
   $$

   Every active position carrying $\gamma$ belongs to $J_X$ by reflection of order for the common pointing $A_x$<sup>[order](5_germs.md#10_horizontal/5_germs::lem::order)</sup>. Hence the image of the active sum at $\gamma(T)$ can be represented entirely by $M(x)[Z_{X,T}]$. In particular if no active position carries the last list then the corresponding active array and target coefficient are both zero.

   For $d'\in D'_X$, take a lift $d\in D_X$. Since $d$ vanishes on $Y_X(\gamma)\setminus J_X$ and $Y_X(\gamma(T))\subseteq Y_X(\gamma)$,

   $$
        \operatorname{pr}_{Y_X(\gamma(T))}d
                =\operatorname{ext}_{Z_{X,T}}
                    \operatorname{pr}_{Z_{X,T}} d',
   $$

   where the extension appends zeros inside $Y_X(\gamma(T))$. This implication makes the second arrow well defined and onto. In the reverse direction an arbitrary row representing zero at $\gamma(T)$ need only pass tests on $Y_X(\gamma(T))$. Its entries on the rest of $Y_X(\gamma)$ may obstruct the choice of $d'$. The last arrow is the inclusion of the image defining $B^\circ$.

2. **Persistence and transport.** Under ordinary enlargement the old $J_X$ remains literal by [point_terminal](../9_flags/14_rows.md#9_flags/14_rows::lem::point_terminal). Old lists on those positions restrict isomorphically to their new lists by [first_lists](5_germs.md#10_horizontal/5_germs::thm::first_lists), so no new last flag sees an old nonzero output. The same zero extension of a lift still realizes an old element of $D'_X$. This gives the literal incidences, independently of the decoration. All the maps commute with the transported cover action because the anchor group normalizes its own germ and transports its restrictions.

   For a name represented by a derivation $\lambda$ of $H_X$, write $\pi$ for the induced scalar action on its chosen sign, natural or dual. For $h,g\in H_X$ the identity

   $$
   \pi(h)\lambda(h^{-1}gh)=\lambda(g)+(\pi(g)-1)\lambda(h)
   $$

   follows by applying the derivation rule twice. The extra term is a coboundary, so inner transport fixes the name class and all first lists as indices. In particular $A_x\le H_X$ fixes the flags. It also fixes each active array entry and position by definition of $M(x)$, hence acts trivially on the cohomology image. $\blacksquare$

---

<a id="10_horizontal/8_systems::lem::whole_type"></a>`lem::whole_type` << [def::literal](#10_horizontal/8_systems::def::literal), [10_horizontal/4_ordinary::def::bounds](4_ordinary.md#10_horizontal/4_ordinary::def::bounds), [9_flags/10_type::def::field_type](../9_flags/10_type.md#9_flags/10_type::def::field_type)

**Lemma (Whole type of the first-list arrays).**
At every $x$ in the admitted range, the system $I^v(x)$ has type $(2r+m,1)$ under the full preimage of $\mathrm{SL}(X\ominus C)$ inside $H\cap N_G(A_x)$, where $N_G$ denotes the group normalizer. No number of flags enters the column bound.

**Proof.**

1. **An array before choosing the receiving frame.** Over the original group $G$ form a direct sum of values $R_\eta$ indexed as follows. Use all positions $\eta$, every full completion $U$ of $\mu_\eta$ of rank at most $r$, and all strict flags of $v+1$ occurrences in the predecessor interval of $L_\eta(U)$ in $G[U]$. Endpoints of the interval are allowed. This is a finite transported array. The genuine terminal $L_\eta(U)$ fixes $\eta$, both lists of $U$ and each occurrence in any such flag, since it is contained in every one of those subgroups.

   On this terminal the value has type $(0,1)$ by the thin point action, with the additive signed simples giving the Frobenius twists on scalar extension. By [pointing](1_obstruction.md#10_horizontal/1_obstruction::lem::pointing) the terminal is reached by at most $m$ cuts from $G[U]$. One cut has the subgroup chain

   $$
      F\ \ge\ B\ \ge\ B^\infty ,
   $$

   where $B$ stabilizes the chosen origin. The coset space $F/B$ is the entire signed affine space by [translations](../9_flags/6_names.md#9_flags/6_names::lem::translations), with natural or dual linear action. The group $B^\infty$ is normal in $B$ and still covers that scalar.

   Undo the cuts and the stationary passage to $G[U]$ from the full preimage off $U$, then undo the paired placement. By [affine_induction](../9_flags/10_type.md#9_flags/10_type::lem::affine_induction), this costs at most $m$ columns for the cuts and $2r$ for the placement. Induction from this terminal maps onto the sum on each orbit of indices, so the entire original array has type $(2r+m,1)$.

2. **Passing to the upper frame.** Restrict to

   $$
     H\cap N_G(A_x)\cap\pi^{-1}\mathrm{SL}(X\ominus C).
   $$

   This group covers the indicated scalar by part 4 of [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention), so [type_rules](../9_flags/10_type.md#9_flags/10_type::lem::type_rules) applies. It preserves $X$ and normalizes $H_X$. Keep the subarray with $U\le X$. Map each flag to its restriction at $X$ and each value identically to the corresponding $R_\eta$, summing over repeated images. This gives an equivariant surjection onto the array on all $\eta\in Y_X$ with all predecessor flags of $L_\eta(X)$ in $G[X]$.

   Indeed there is a completion $U\le X$ of rank at most $r$ by [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion), and $L_\eta(U)[X]=L_\eta(X)$ by [point_terminal](../9_flags/14_rows.md#9_flags/14_rows::lem::point_terminal). Restriction identifies the full predecessor intervals by [predecessors](5_germs.md#10_horizontal/5_germs::lem::predecessors). This use of all small completions avoids choosing an equivariant system of mates and incurs no cost for the rank of $X$.

3. **Identifying the literal entries.** At $\eta\in J_X$ every flag $0=T_0<\cdots<T_v\le W_\eta(X)$ determines a flag of genuine predecessor occurrences of $L_\eta(X)$. Use the simultaneous origin for each $T_i$ fixed by $L_\eta(X)$. Such an origin exists by the vanishing of the classes on that terminal, and is unique because the linear action has no invariant vector. These choices restrict consistently. Their zero terminals contain $L_\eta(X)$ and are nested. They are occurrences in $G[X]$ since $H_X$ is an ordinary restriction of the anchor occurrence.<sup>[ordinary_restriction](../9_flags/6_names.md#9_flags/6_names::lem::ordinary_restriction)</sup>

   The kernel of restriction of the names of $H_X$ to each zero terminal is exactly $T_i$ by [cut](../9_flags/6_names.md#9_flags/6_names::lem::cut), so the flag assignment is injective. It is equivariant since the origins were forced by the **literal position**, even at an inactive position. Thus the unquotiented literal array for degree $v$ embeds in the array of part 2. Quotienting to $B_X^v$, taking cocycles modulo coboundaries, and taking the image $I^v(x)$ preserve the type by [type_rules](../9_flags/10_type.md#9_flags/10_type::lem::type_rules). $\blacksquare$

---

<a id="10_horizontal/8_systems::lem::whole_span"></a>`lem::whole_span` << [def::literal](#10_horizontal/8_systems::def::literal), [10_horizontal/4_ordinary::def::bounds](4_ordinary.md#10_horizontal/4_ordinary::def::bounds), [9_flags/10_type::def::field_type](../9_flags/10_type.md#9_flags/10_type::def::field_type)

**Lemma (The full preimage on an arriving span).**
Suppose $H^v(B_X)$ has pure degree at most $d_1$ under $H_X$ on its full complementary scalar. For $x\le y$ with frames $X\le Y'$ in the anchored source, the image of $I^v(x)$ in $I^v(y)$ spans a group of pure degree at most $d_1$ under

$$
 U=H\cap N_G(A_y)\cap \pi^{-1}\mathrm{SL}(Y'\ominus X).
$$

This is the full preimage used by part 2 of [bounds](4_ordinary.md#10_horizontal/4_ordinary::def::bounds).

**Proof.**

1. **An intersection covering the same scalar.** Set $N=U\cap H_X$. Since $U$ is in the preimage of $S_X$ inside $H$, the characteristic stable derived subgroup $H_X$ of that preimage is normalized by $U$. Thus $N$ is normal in $U$.

   By part 4 of [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention) applied to $x\le y$, the normalizer of $A_y$ in $A_x$ covers the setwise stabilizer of $Y'$ in $S_X$. Its preimage of $\mathrm{SL}(Y'\ominus X)$ lies in $N$, since $A_x\le H_X$. Hence $N$ covers the required scalar.

2. **The literal image.** By [first_diagrams](#10_horizontal/8_systems::lem::first_diagrams) the following square commutes.

   $$
     \begin{matrix}
       I^v(x)&\longrightarrow&I^v(y)\\
       \big\downarrow &&\big\downarrow\\
       H^v(B_X)&\longrightarrow&H^v(B_{Y'})
     \end{matrix}
   $$

   The vertical maps are inclusions. The bottom arrow is $N$-equivariant because it depends only on the ordinary frames and the fixed representative. This suffices even when an element of $N$ moves $A_x$. The bottom image has the required degree on $N$ by restriction from $H_X$, and it contains the $N$-span of the top image. Since $N$ is normal and covers the same scalar as $U$, part 2 of [type_rules](../9_flags/10_type.md#9_flags/10_type::lem::type_rules) gives the bound on the full $U$-span. $\blacksquare$

---

<a id="10_horizontal/8_systems::cor::both_bounds"></a>`cor::both_bounds` << [def::literal](#10_horizontal/8_systems::def::literal), [10_horizontal/4_ordinary::def::bounds](4_ordinary.md#10_horizontal/4_ordinary::def::bounds), [9_flags/14_rows::def::row_condition](../9_flags/14_rows.md#9_flags/14_rows::def::row_condition)

**Corollary (Parameters of the ordinary comparison).**
Let the row condition hold with paired rank $a$ and relative floor $D_0$. There is an absolute $C_1$ such that in the admitted range the systems $I^v$ satisfy the two bounds with

$$
 \begin{aligned}
 \rho&=2r+m,\qquad d=1,\\
 L_1&=2^{C_1(m+1)\log_2(2q(m+2))}(1+a+D_0),\\
 b_0&=d_1=L_1 .
 \end{aligned}
$$

No exterior allowance of $L_1$ at the upper vertex is needed for these estimates. Keep the requirements on the point actions, row condition and germ comparison.

**Proof.**
The terminal action and whole type follow from [first_diagrams](#10_horizontal/8_systems::lem::first_diagrams) and [whole_type](#10_horizontal/8_systems::lem::whole_type). The whole type uses restriction to a supported scalar, which needs no lower bound on its dimension.

For the arriving image consider $x\le y$ with frame ranks differing by at least $b_0$. At the lower frame $X$ there are at least $b_0$ complementary axes, since these include the added axes. The group $H_X$ is perfect and covers $S_X$. For $\eta\in J_X$ its point terminal in $H_X$ is $L_\eta(X)$ because this terminal lies inside $H_X$ by definition and is the largest perfect subgroup in the original point stabilizer over that scalar. Its point grades inherit thinness and count at most $m$ by [inheritance](../8_chart/5_orbits.md#8_chart/5_orbits::lem::inheritance). The coefficients retain their original thin point actions.

All local equations on fixed copies of $D'_X$ lift to fixed copies of $D_X$ with the zero requirements on $Y_X(\gamma)\setminus J_X$. Any further supported subgroup request in $H_X$ is a request on the same block in the complement of $X$ for the original $G$. Thus [derived](../9_flags/14_rows.md#9_flags/14_rows::lem::derived) gives the full row condition on $D'_X$ with paired cost $a$ and floor $D_0$.

In the notation of [diagram](7_activation.md#10_horizontal/7_activation::def::diagram) take $F=H_X$, $I=J_X$, $A_\eta=W_\eta(X)$ and $D'=D'_X$. Using all sublists of $\sum_{\eta\in J_X}W_\eta(X)$ at this frame adds only flags with zero last coefficient to $B_X^\bullet$. The cocycles in the support kernel of that diagram therefore have the signed support bound $\max(1,2a)$ of [cocycle](7_activation.md#10_horizontal/7_activation::lem::cocycle). The hidden coordinates in $D_X$ remain available throughout the lifts.

Apply [cohomology](7_activation.md#10_horizontal/7_activation::thm::cohomology) at this lower frame to the literal lists. Its sufficient exterior dimension and pure degree for the **whole** $H^v(B_X)$ are bounded by $L_1$ after increasing $C_1$. Now [whole_span](#10_horizontal/8_systems::lem::whole_span) supplies the second bound for the active images. $\blacksquare$
