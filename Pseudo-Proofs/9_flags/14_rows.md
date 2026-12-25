---
namespace: 9_flags/14_rows
imports:
  - ../8_chart/1_frames.md
  - ../8_chart/3_thin.md
  - ../8_chart/5_orbits.md
---

# Homogeneous rows of a single exposure

At one step of a comparison in [HJ](../references.md#references::ref::HJ), some readings are prescribed and the next ones have abelian differences. A *star* is a restricted instance obtained by choosing a paired frame. We want witnesses on all small stars to force a witness on the entire instance. When exact current values are prescribed, the next induction step can supply this implication by restriction. With only residues prescribed the stars can make incompatible choices of representatives.

The rows below are additive equations on the current values. We use them twice. First, locality in problems of smaller moving count gives row generators, each fixed by a single large subgroup. Second, a common choice of representatives is reduced to checking relations among rows. Both arguments keep the original witness problem on each star, even when the group used to prove the bounds is replaced by a smaller subgroup.

Throughout, $E=\mathbb F_q$, $q=p^f$, and $k=\mathbb F_p$. We pair a finite abelian group $M$ with its additive character group $M^*=\operatorname{Hom}(M,\mathbb Q/\mathbb Z)$ by evaluation. Thus a row $(d_y)_y$ takes the value $\sum_y d_y(t_y)$ at a tuple $(t_y)_y$.

---

<a id="9_flags/14_rows::lem::characters"></a>`lem::characters`

**Lemma (Finite duality).**
Finite character duality is exact, the bidual map is an isomorphism, and the annihilator of a finite intersection of subgroups is the sum of their annihilators. Coordinate restriction is dual to extension by zero.

**Proof.**
To extend a character of $B\le M$ over one additional element $t$ let $h$ be the order of $t+B$. Choose a value whose $h$-fold multiple is the value at $ht$. It gives a well-defined extension, and repetition proves exactness. A nonzero element is detected on its cyclic group and hence in $M$.

Cyclic groups have equally large duals, so exactness and induction by cyclic factors give $|M^*|=|M|$. The evaluation map is therefore an isomorphism. Taking annihilators twice recovers the original subgroup by exactness and separation. The intersection formula now follows by dualizing the annihilator formula for a sum. The coordinate assertion follows by evaluation. $\blacksquare$

---

<a id="9_flags/14_rows::def::exposure"></a>`def::exposure` << [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame), [8_chart/1_frames::def::cover](../8_chart/1_frames.md#8_chart/1_frames::def::cover), [8_chart/3_thin::def::thin](../8_chart/3_thin.md#8_chart/3_thin::def::thin), [8_chart/5_orbits::def::grades](../8_chart/5_orbits.md#8_chart/5_orbits::def::grades)

**Definition (Abelian exposure).**
A source here is a finite witness problem with its inherited restrictions. Its readings are divided into earlier, current and later ones. An exposure singles out the current readings and retains all three sorts in the witness tests. Only the following properties of the source and its stars are used. The group used for transport may differ from the group supplying witnesses.

1. **Operating action.** A finite perfect group $G$ maps by $\pi$ onto $\mathrm{SL}_E(V)$ with kernel $P$ a $p$-group. For a full paired frame $X$ let $S_X$ be the scalar supported on its paired complement. Write $J^\infty$ for the stable derived subgroup of $J$ and put

   $$
   G[X]=(\pi^{-1}S_X)^\infty,\qquad
   L_y(X)=(G[X]\cap G_y)^\infty,
   $$

   where $G_y$ is the stabilizer of $y$ in the finite set $Y$ of current positions. At each $y$ there is a transported finite abelian $p$-group $V_y$ of current differences. This means that transport gives isomorphisms $V_y\to V_{gy}$ compatible with multiplication.

2. **Marks and point actions.** Each position has an equivariant signed mark $\mu_y$ admitting a full completion of paired rank at most $r$. Put $Y_X=\{y:\mu_y\le X\}$. At every relevant completion $X$ with sufficient complementary dimension, $G_y\cap\pi^{-1}S_X$ covers $S_X$ and the action on $V_y$ of $L_y(X)$ is thin through $S_X$. Thus the kernel acts trivially there.

   In a characteristic central elementary series $(P_i)$ of $P$, the point grades

   $$
   P_iP_y/P_{i+1}P_y,\qquad P_y=P\cap G_y ,
   $$

   are thin for this same scalar, with total moving multiplicity at most $m$. These bounds include all positions in $Y_X$ irrespective of later support restrictions. They are required for all small completions and their enlargements used within the scalar room, including further restrictions to supported blocks. Stable dimension, marks and previously required room are included in a floor $E_*$.

3. **Stars.** There is a star of the source at each full paired $X$. Its current positions are exactly $Y_X$. The full frame gives the whole source, with its original tests. A witness on a larger star restricts to a witness on each smaller one, preserving prescribed earlier readings. With those readings set to the homogeneous identities, the joint attainable tuples of current differences form a subgroup

   $$
   U_X\le\bigoplus_{y\in Y_X} V_y,\qquad
   \operatorname{pr}_{Y_X}U_{X'}\le U_X\quad(X\le X').
   $$

   These subgroups transport under $G$. With any permitted earlier prescription, the current tuples attained are empty or a single coset of $U_X$ in the current coordinates. Coordinates for a fixed prescription are compatible under restriction. They may be torsor coordinates with any common origin at each position. Neither the origins nor the prescribed values need be equivariant.

   The **raw rows** are

   $$
    D_X=U_X^\perp
       =\left\{d\in\bigoplus_{y\in Y_X}V_y^*:
                      \sum_{y\in Y_X}d_y(t_y)=0
                      \text{ for all } t\in U_X\right\}.
   $$

   They extend by zero under inclusion of frames because differences restrict. No surjectivity of the restriction $U_{X'}\to U_X$ is assumed.

4. **Locality.** Take any finite set $I$ of independent copies with fixed indices. In each copy prescribe the earlier readings. At $y$ prescribe the current $I$-tuple modulo $A_y^\perp$ with $A_y\le(V_y^*)^I$ a transported family of subgroups for the current operating group. All later readings remain free. Locality at rank $b$ means that witnesses on all stars of rank at most $b$ imply witnesses on the whole source for these same prescriptions. **Complete locality** uses only exact current values and a single copy. Its implication applies separately to any finite number of copies.

   For example, $A_y=0$ places no condition at $y$, and $A_y=(V_y^*)^I$ fixes all entries there. With two copies one may take $A_y=\{(d,-d):d\in V_y^*\}$ to prescribe their difference at $y$. The copies have independent witnesses, and this last condition couples their readings.

The action and thinness hypotheses are needed only in the large-ambient case of a locality implication. At an ambient dimension below its allowance, the full original star must still belong to the family.

---

<a id="9_flags/14_rows::lem::point_terminal"></a>`lem::point_terminal` << [def::exposure](#9_flags/14_rows::def::exposure)

**Lemma (Restriction of a point terminal).**
For $C\le X$ full completions of the mark of $y$ in one operating group, both in the stable range,

$$
L_y(X)=(G_y\cap\pi^{-1}S_X)^\infty
      =(L_y(C)\cap\pi^{-1}S_X)^\infty .
$$

This group covers $S_X$. If $J\le G_y$ is perfect and $\pi(J)\le S_X$, then $J\le L_y(X)$ and the action of $J$ on $V_y$ is the restriction along $\pi:J\to S_X$.

**Proof.**
Every perfect subgroup lies in every term of the derived series of any containing group. The first equality follows by applying this fact to the right-hand stable subgroup and $G[X]$. The second follows by first inserting $L_y(C)$ by the same fact and then using the reverse inclusion of the defining groups. Surjectivity follows by taking the derived series in the scalar, which is perfect in the indicated dimensions. The remaining statements follow from the first equality and the stipulated action. $\blacksquare$

---

<a id="9_flags/14_rows::def::row_condition"></a>`def::row_condition` << [def::exposure](#9_flags/14_rows::def::exposure)

**Definition (Generation with a common fixing subgroup).**
Fix a frame $X$, and let $D$ denote the raw rows there, or more generally a transported group in $\bigoplus_{y\in Y_X}R_y$ for specified coefficient groups $R_y$. Use the following condition with paired rank $a$ and relative floor $D_0$.

1. Take **any** paired block $Z$ in the complement of $X$ with $\dim Z\ge D_0$, and **any** subgroup $B\le G$ mapping onto exactly the scalar supported on $Z$. Here and below a paired block has dimension equal to its paired rank. Use any finite **fixed** set $I$ and any family $A_y\le R_y^I$ transported by $B$.
2. The group

   $$
   D^I\cap\bigoplus_{y\in Y_X} A_y
   $$

   is generated by terms with the following property. For each term there are a full paired frame $C$ of rank at most $a$ in $Z$ and one perfect subgroup of $B$ over the full scalar supported on $Z\ominus C$, fixing individually every position and every value in that term's support. Here $\ominus$ denotes the paired complement inside the indicated block. The same assertion applies after homomorphisms at individual positions transported by $B$.

The floor is relative to $Z$ even if $Z$ is much smaller than the original complement. The subgroup may depend on a term. A term can have arbitrarily many occupied positions. All its positions and their values must be fixed by the **same** subgroup, at a cost measured in protected axes. A single subgroup for the entire generating set is not required.

---

<a id="9_flags/14_rows::lem::derived"></a>`lem::derived` << [def::row_condition](#9_flags/14_rows::def::row_condition)

**Lemma (Allowed operations).**
The row condition passes, with the same parameters, through finite products of groups obtained from the same $D$ with fixed copy indices, imposition of subgroup constraints at individual positions, and positionwise images. Any of these operations may be repeated and may include output support restrictions. All operations for a given request must be equivariant under its subgroup $B$. One may also retain only a $B$-invariant set of output positions while keeping the full input domain.

**Proof.**
Concatenate the fixed index sets when taking products. At one position let $f_y$ be the current output homomorphism on the allowed inputs $A_y$. Imposing $f_y(t)\in B_y$ replaces $A_y$ by

$$
                  \{t\in A_y:f_y(t)\in B_y\}.
$$

Compose successive local maps. Requiring zero on an output therefore imposes the corresponding local kernel. Forgetting an output uses the zero map with no constraint.

This gives one expression of the original form followed by local maps. The fixing subgroup of an input term fixes all its surviving positions and their images by equivariance. Equations involving different positions and permutations of the copy indices are outside this argument. $\blacksquare$

---

<a id="9_flags/14_rows::lem::thin_terms"></a>`lem::thin_terms` << [8_chart/3_thin::def::thin](../8_chart/3_thin.md#8_chart/3_thin::def::thin)

**Lemma (One axis in thin coefficients).**
Let a group covering $\mathrm{SL}_E(Z)$ fix all positions of a direct sum of thin coefficient groups and act on the coefficients through that scalar, with $\dim Z$ in the stable range. Character duals, invariant subgroups and quotients are thin. Every invariant subgroup is generated by terms whose entries are all fixed by the scalar off at most one paired axis. The group over that complement may be taken perfect.

**Proof.**

Character duality exchanges the additive signs by the trace pairing $\operatorname{Tr}_{E/k}(\ell(v))$, identifying $k$ with the subgroup of order $p$ in $\mathbb Q/\mathbb Z$. The trace form is nondegenerate by separability. The direct sum is one thin abelian coefficient since the positions are fixed. By [fixed_terms](../8_chart/3_thin.md#8_chart/3_thin::lem::fixed_terms) an invariant subgroup splits into its static and moving parts and has the asserted generators. Quotients split as well, with moving part a quotient of a semisimple module.

Taking the stable derived subgroup in the preimage over the retained scalar gives a perfect lift, since that scalar is perfect. $\blacksquare$

---

<a id="9_flags/14_rows::lem::auxiliary"></a>`lem::auxiliary` << [def::exposure](#9_flags/14_rows::def::exposure), [def::row_condition](#9_flags/14_rows::def::row_condition)

**Lemma (Auxiliary unknowns at the same position).**
Suppose the rows at $X$ satisfy the row condition and their coefficient groups have the thin point actions of the exposure, allowing thin subquotients of fixed copies or duals. For one supported subgroup $B$ therein, consider a solution group consisting of fixed copies of these rows together with auxiliary entries at each position.

Impose arbitrary homogeneous subgroup conditions locally on all entries at that position. The auxiliaries are in copies of the thin point coefficients or their duals, or in transported subquotients of such copies. The stabilizer of each position in $B$ fixes the copy indices there. Use a positionwise homomorphic image of these solutions supported only at positions fixed by $B$. Assume all local operations are $B$-equivariant and that the scalar room survives the loss of $a+1$ axes.

The output is generated by outputs of actual solutions in which the rows and all auxiliary entries together have one fixing subgroup as in the row condition with paired cost $a+1$. If $B$ fixes the output group pointwise, cost $a$ suffices.

**Proof.**

1. **Projection to rows.** At one position write the allowed subgroup as $C_y$ with coordinates $(t_y,z_y)$ for the rows and the auxiliaries. Eliminate the auxiliaries at each position by taking the image of its subgroup under the row projection. This gives necessary and sufficient conditions on the copies of the given rows, because a preimage can be chosen separately at each position. Decompose the row projection into generating terms by the row condition and lift each term, taking all entries zero off its support.

   The kernel of the projection is the direct sum over positions of $\{(0,z_y):(0,z_y)\in C_y\}$. Keep its single-position generators only where they can contribute to the output. Each such position is fixed by $B$.

2. **Fixing the values.** For each lifted term take its common perfect subgroup on the remaining block, or for a term of the kernel take $B^\infty$. Its orbit span lies in the solution group and uses no further positions. Indeed the action preserves the local equations and fixes each occupied position. The auxiliary values at these positions can still move.

   The subgroup acts on their values through the remaining scalar by [point_terminal](#9_flags/14_rows::lem::point_terminal). The restricted signed modules split into the new signed modules and fixed coordinates. The same thinness holds on the auxiliary groups by [thin_terms](#9_flags/14_rows::lem::thin_terms). Applying that lemma again to the orbit span gives solution generators fixed in all values at a cost of at most one additional paired axis. Taking outputs proves the general bound.

   Suppose now that $B$ fixes every output value. In each orbit span take just the static component of the chosen lift. It is still an actual solution, by the splitting of invariant subgroups in [thin_terms](#9_flags/14_rows::lem::thin_terms). Its output is unchanged since the moving component is spanned by scalar differences, all killed by the equivariant output map. The static component is fixed in all positions and values by the same perfect subgroup already used in part 1, so no further axis is needed. $\blacksquare$

---

<a id="9_flags/14_rows::lem::dual_generation"></a>`lem::dual_generation` << [def::exposure](#9_flags/14_rows::def::exposure)

**Lemma (Dualizing locality).**
Suppose the homogeneous locality implication at rank $b$ holds for a fixed copy set $I$ and transported subgroups $A_y$, for every prescription of the current residues. Let $U$ be the entire source's homogeneous group and $D=U^\perp$. Then

$$
D^I\cap\bigoplus_y A_y
  =\sum_{\operatorname{rk} X\le b}
      \operatorname{ext}_{Y_X}
         \left(D_X^I\cap\bigoplus_{y\in Y_X} A_y\right),
$$

where $\operatorname{ext}$ appends zero entries outside the indicated positions.

**Proof.**
Set $H_y=A_y^\perp\le V_y^I$. A tuple $t$ prescribes the residues $t_y+H_y$. It has a whole-source witness precisely when $t$ belongs to $U^I+\bigoplus_y H_y$. Test the residues of an arbitrary tuple in the full product of the $V_y^I$. By the locality hypothesis and restriction, the subgroup of feasible prescriptions before taking residues satisfies

$$
 U^I+\bigoplus_y H_y
 =
 \bigcap_{\operatorname{rk} X\le b}
      \operatorname{pr}_{Y_X}^{-1}
        \left(U_X^I+\bigoplus_{y\in Y_X} H_y\right).
$$

Take annihilators using [characters](#9_flags/14_rows::lem::characters). The dual of projection extends by zero, so every summand in the assertion lies in the required group. $\blacksquare$

---

<a id="9_flags/14_rows::def::inheritance"></a>`def::inheritance` << [def::exposure](#9_flags/14_rows::def::exposure), [def::row_condition](#9_flags/14_rows::def::row_condition)

**Definition (Sources for a decrease in moving count).**
Use a family of exposures at the same step with the following closure on the admitted range of ranks.

1. For a star $X$, a block $Z$ and a subgroup $B$ as in the row condition, keep the whole source of the star. In particular all $Y_X$, the transported differences and the group $U_X$ stay unchanged at this point. Take any inclusion-minimal subgroup of $B$ covering the supported scalar.
   With this subgroup acting on the retained source, allow a new exposure over $Z$. In passing to the new stars keep the old restrictions frozen and use the actual marks and relative point grades of the new action. Project any old signed lists that remain required to the new block. All the data of an exposure must be supplied on this inherited source.
2. This operation is available also at the next restriction, retaining all old frames. After the initial choice of $Z$ it suffices to allow the **entire** complement of each newly protected frame inside the current block. This last simplification concerns successive restrictions of one fixed row request. A separate application of the locality theorem at smaller count makes new row requests and can again use arbitrary supported blocks.

   The relative room for inheritance, including any dimension needed for the admitted stars and stable scalar facts, is covered by $E_*$ and the locality floors in use. We allow a fixed positive fractional margin by increasing the absolute room constant.

The definition concerns sources, groups, equivariant local data and their restrictions. It imposes no witness extension from a star.

---

<a id="9_flags/14_rows::thm::hereditary"></a>`thm::hereditary` << [def::exposure](#9_flags/14_rows::def::exposure), [def::row_condition](#9_flags/14_rows::def::row_condition), [def::inheritance](#9_flags/14_rows::def::inheritance)

**Theorem (Hereditary row generation from smaller counts).**
Use a family with the stated inheritance. At a given exposure let $u$ bound the maximum moving count. For each $0\le w<u$ assume locality for the homogeneous earlier prescription at rank $b_w$ and supported ambient floor $L_w$ on all inherited exposures of moving count at most $w$, including all allowed copies and residues. At each such use of locality the admitted range in the inherited block includes all ranks through $b_w$. On every admitted star the raw rows then satisfy the row condition with

$$
 a_u=1+\sum_{0\le w<u} b_w,\qquad
 D_u=C\left(E_*+1+a_u+\max_{0\le w<u}L_w\right),
$$

where an empty maximum is zero. The constant $C$ depends only on the chosen fixed room margin.

**Proof.**

1. **A common decrease.** Fix $X,Z,B$ and the local request. In the original group retain for comparison the full preimage of the supported scalar on $Z$, with its original kernel $P$. Each point in $Y_X$ has a stabilizer covering that scalar there, by restriction of the point terminal over $X$. This need not hold inside $B$. Choose a single minimal lift $M\le B$ covering the scalar. It is perfect, since $M^\infty$ still covers the same perfect scalar.

   The simultaneous decrease lemma<sup>[strict_drop](../8_chart/5_orbits.md#8_chart/5_orbits::lem::strict_drop)</sup> applies on the relative point grades of the original preimage, including positions that may disappear after a local map. On the new supports covered by the point stabilizers in $M$, every positive count drops by at least one. A position of count zero is fixed by $M$.
   Hence if $u>0$ the new maximum is $w<u$, with $w=0$ allowed. Empty sets of positions require only the zero row. In both cases the inherited **whole** difference group is still $U_X$. This equality is needed when dualizing locality on the new stars. Replacing the witnesses by witnesses in $M$ could change the group being dualized.

2. **Decomposition at a positive count.** The local subgroups are transported also under $M$. At $u>0$ apply the locality hypothesis at $w$ to this inherited source with homogeneous earlier readings. By [dual_generation](#9_flags/14_rows::lem::dual_generation), the constrained group on $D_X^I$ is a sum of the constrained groups of its finer stars extended by zero. This is an assertion on the entire prescribed tuple. The original group need never provide independent witnesses for separate positions.

   For each summand keep its actual frame $X'$ in the current block $Z$. It is a full paired frame there, of paired rank at most $b_w$, by the star definition in the inherited exposure over $Z$. All projected requirements on the retained positions have already been tested in this frame. The next block is $Z\ominus X'$, so exactly $\operatorname{rk} X'$ axes are lost.

   Use the preimage of the remaining complementary scalar in $M$ as the next operating subgroup for the row request. This subgroup fixes the new frame and preserves all the earlier ones. The new local subgroups are its restrictions of the original ones. Inheritance gives the same procedure at the new star.

3. **The last step and room.** Along any branch the counts at which locality is invoked are strictly decreasing. The sum of paired ranks used is at most $\sum_{w<u} b_w$ by additivity of paired rank in these successive orthogonal complements. After the first chosen block all subsequent comparisons use its whole remaining complement. Hence the displayed initial floor leaves all required $L_w$, the room $E_*$ and the stipulated fixed margin even at the last step. Different summands use different branches.

   At zero count the minimal lift fixes every remaining position. It is perfect and lies in each relevant point terminal by [point_terminal](#9_flags/14_rows::lem::point_terminal). Thus it acts on all the coefficients through one scalar, with thin restrictions. Apply [thin_terms](#9_flags/14_rows::lem::thin_terms) to the invariant subgroup of all constrained row copies. It costs at most one more axis per final term. After the zero extensions, its fixing subgroup is still contained in the original $B$ and fixes the whole term. The image assertion follows from [derived](#9_flags/14_rows::lem::derived). No positive-count branch used locality at $u$. $\blacksquare$

---

<a id="9_flags/14_rows::lem::residual"></a>`lem::residual` << [def::exposure](#9_flags/14_rows::def::exposure), [def::row_condition](#9_flags/14_rows::def::row_condition)

**Lemma (Rows for prescribed translates).**
Fix the prescriptions at an exposure, with copies $I$ and $H_y=A_y^\perp$. Choose a representative of the prescribed translate in each $V_y^I$ using the common coordinates. Set

$$
R_y=H_y^*,\qquad H_X=\bigoplus_{y\in Y_X}H_y,\qquad
D_X^{\mathrm{res}}=\operatorname{res}_{H_X}(D_X^I)\le H_X^* .
$$

1. At every star with witnesses there is one character on $D_X^{\mathrm{res}}$ such that an unknown in $H_X$ added to the chosen references is attainable precisely when it gives that character by evaluation. These characters agree under extension by zero between comparable stars with witnesses.
2. The homogeneous groups $D_X^{\mathrm{res}}$ are transported and extend by zero. The $R_y$ have the thin point action, and the row condition on the raw rows passes to these groups.
3. Suppose all stars through rank $b$ have witnesses and every relation among the zero extensions of their residual rows is annihilated by the specified characters. Then there is a single exact current prescription satisfying the residues, attainable on all those stars. Under complete locality at $b$, full witnesses exist.

**Proof.**

1. **Character.** Let $t^0$ be the chosen reference tuple. If $t^0|_{Y_X}+h_X$ is attained with $h_X\in H_X$, then the feasible corrections to $t^0|_{Y_X}$ are

   $$
               h_X+(U_X^I\cap H_X).
   $$

   The annihilator of the difference group in $H_X^*$ is exactly $D_X^{\mathrm{res}}$. Indeed a character trivial on the intersection extends to $U_X^I+H_X$ by zero on $U_X^I$, then to the whole ambient group by [characters](#9_flags/14_rows::lem::characters). Conversely any such restriction vanishes on the intersection. Thus the specified character is $\chi_X(d)=d(h_X)$. It is independent of the attained $h_X$ chosen here, and biduality characterizes the whole coset by

   $$
                d(h)=\chi_X(d)\qquad(d\in D_X^{\mathrm{res}}).
   $$

   Restricting a witness from the larger star proves compatibility.

2. **Transport.** The restrictions to the $H_y$ are transported positionwise maps and commute with zero extensions. Apply [derived](#9_flags/14_rows::lem::derived) to them and [thin_terms](#9_flags/14_rows::lem::thin_terms) to the coefficient actions. This uses only equivariance of the subgroups, without imposing equivariance of the prescriptions.

3. **Exact values.** Summing the character values defines a character on the sum of the extended residual rows by the relation hypothesis. Extend it to $\bigoplus_y R_y$ by [characters](#9_flags/14_rows::lem::characters). By biduality it is evaluation at one tuple in $\bigoplus_y H_y$. Adding that tuple to the references works on every indicated star by part 1. Apply complete locality separately in each copy. $\blacksquare$
