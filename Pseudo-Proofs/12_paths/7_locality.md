---
namespace: 12_paths/7_locality
imports:
  - ../10_horizontal/10_exposure.md
  - ../10_horizontal/9_affine.md
  - ../8_chart/5_orbits.md
  - ../9_flags/14_rows.md
  - 1_model.md
  - 2_schedule.md
  - 3_scope.md
  - 4_differences.md
  - 6_visibility.md
---

# The locality induction

We combine the order of prescriptions with the one-exposure theorem derived from [HJ](../references.md#references::ref::HJ). At an abelian stage we ask whether solutions on all small stars force a solution on the current source. There are two inputs to the answer.

* Prescribe the whole current value. This lets us use the next stage with one fewer quotient to process.
* Keep the current stage and freeze a star. For a positive maximum moving count, taking one minimal lift inside the requested subgroup lowers this maximum. At zero the lift fixes every position. Here the attainable values are still those of the full problem on that star. Dualizing this smaller-count assertion will give the required generators for its row group.

These two calls determine the same update by a maximum. During one sequence of map quotients the sum of the remaining length and the moving count decreases along **either** call. We make the locality assertion for all finite families of copies so that taking duals also handles constraints coupling their values at one position.

---

<a id="12_paths/7_locality::def::problem"></a>`def::problem` << [12_paths/3_scope::def::stages](3_scope.md#12_paths/3_scope::def::stages), [12_paths/6_visibility::def::star](6_visibility.md#12_paths/6_visibility::def::star), [9_flags/14_rows::def::exposure](../9_flags/14_rows.md#9_flags/14_rows::def::exposure)

**Definition (Locality of a remaining problem).**
At the current stage, prescribe every earlier reading on the retained set. At an additive stage use any finite set $I_0$ of copies with fixed indices, with a separate prefix in each. At each current site $y$ prescribe the tuple of readings in the copies modulo

$$
      A_y^\perp\le V_y^{I_0},\qquad A_y\le(V_y^*)^{I_0}.
$$

Require the subgroups $A_y$ to transport under the present operating group. The residues and the prefixes need not transport. Here $V_y^*$ denotes the finite character dual. For a torsor use the same source origins in every star of that copy. Leave all subsequent readings free. At a free or end stage prescribe only the prefix in one copy.

Locality at allowance $b$ means that feasibility on every star of rank at most $b$ implies feasibility on the whole inherited source, with these very prescriptions. In the small-dimensional case the family includes the full source. All allowances can be increased. The converse implication always holds by restriction. In particular this definition permits prescribing the entire current reading, or placing no condition at all on it. Every additive conclusion is uniform in the finite copy set.

For instance, over $\mathbb F_2$ suppose every ordered independent $L$-tuple in the ambient space labels a different child over one fixed address. A given child can be fixed off a completion of its $L$ columns. Fixing all children would fix every nonzero vector. Even on a smaller supported block of dimension at most $L$ there are children whose columns project onto a spanning family. No nontrivial supported scalar there can be required to fix each such child.

The current source keeps all eligible labels of its future branches. An entering frame is needed when one child is selected. We therefore allow different radii at different original depths, including the cost of a new label only in the transition across its edge.

---

<a id="12_paths/7_locality::def::radii"></a>`def::radii` << [def::problem](#12_paths/7_locality::def::problem), [12_paths/1_model::def::blocks](1_model.md#12_paths/1_model::def::blocks), [10_horizontal/10_exposure::def::rate](../10_horizontal/10_exposure.md#10_horizontal/10_exposure::def::rate)

**Definition (Radii for the induction).**
Take $r,m$ to be the rounded uniform bounds $r_*,m_*$ in [mark](6_visibility.md#12_paths/6_visibility::lem::mark) and [action](6_visibility.md#12_paths/6_visibility::lem::action). Use the same bounds also when the actual counts are smaller. Fix

$$
 \begin{aligned}
 E&\ge 10(1+E_{\rm site}+e_{\rm short}+lr+m+n_*),\\
 F&=\left\lceil C_F 2^{\Gamma+\sigma}\right\rceil ,
 \end{aligned}
$$

where $e_{\rm short}$ and $e_d=e_{\rm short}+\Lambda_d$ are as in [child](6_visibility.md#12_paths/6_visibility::lem::child), $n_*$ is the fixed stable threshold of [cost](../10_horizontal/9_affine.md#10_horizontal/9_affine::def::cost), and $\Gamma,\sigma$ are from [rate](../10_horizontal/10_exposure.md#10_horizontal/10_exposure::def::rate). One may include additional initial room in $E$. Both $E$ and $F$ can be chosen independently of the $\Lambda_d$. Use $C_F\ge2$ sufficiently large for the fixed room margins. Choose all radii as integers.

Use the same upper depth bound $d_*$ and the same bounds $\Lambda_d$ at each absolute depth in the uncut tree. These remain in force after every restriction. For a block at depth $d$ write $b_{\rm in}(d)$ for its radius at the first stage, starting with the initial output only at $d=0$. Define the radii backwards, using the following rules.

1. At the end of a block use

   $$
       b_{\rm end}(d_*)=2E,\qquad
       b_{\rm end}(d-1)=\max\{2E,\ e_d+b_{\rm in}(d)\}
                       \quad(1\le d\le d_*).
   $$

   The same allowance applies even when the block has no surviving children or is an original leaf at an earlier depth. Within one block suppress its depth from the notation.
2. $b_{\rm free}=b_{\rm next}$ at a free stage.
3. Group the map quotients at one grade into one sequence of length $c$. Each movement stage is a separate sequence of length one. The initial output is another sequence of length one. Let $b_{\rm after}$ be the radius immediately after a sequence, and $t\ge1$ the number of its remaining stages, including the current one. At a current maximum moving count bounded by $u\le m$ use

   $$
        b_t(u)=F^{t+u} b_{\rm after}.
   $$

   For the entry to a new sequence of length $t_0$ use $b_{t_0}(m)$. Inside a sequence the exact next-stage invocation at $t>1$ uses $b_{t-1}(u)$, retaining the same bound $u$. For a last stage use $b_{\rm after}$.

Use the common padded grades $0,\ldots,w_0+j$ by [separation](2_schedule.md#12_paths/2_schedule::lem::separation). Thus the first entry of each block is defined after its end allowance. Every radius within that block is at least $b_{\rm end}$ for its depth. A smaller support or a deletion of some descendants never renumbers the remaining stages or depths. In small dimension use the whole star as in [star](6_visibility.md#12_paths/6_visibility::def::star). Whenever a relative floor for a locality implication is needed it may be taken equal to the corresponding radius. The resulting use of a floor gives no row condition on a scalar smaller than the floor required for that condition.

---

<a id="12_paths/7_locality::lem::end"></a>`lem::end` << [def::radii](#12_paths/7_locality::def::radii)

**Lemma (The end and the branch split).**
Fix a block $\beta$ at depth $a$. If $a<d_*$ assume locality at the first stage of each possible inherited child problem with radius $b_{\rm in}(a+1)$. Then locality holds at the end of $\beta$ with radius $b_{\rm end}(a)$. The assertion at the upper depth $d_*$ needs no successor hypothesis.

**Proof.**

1. **Completed path.** Suppose all end stars through this allowance have witnesses. If $\dim Z\le b_{\rm end}(a)$, use the full star. Otherwise every test with endpoint on the selected path at or above $\beta$ is verified by [old](6_visibility.md#12_paths/6_visibility::lem::old), since $\dim Z>2E\ge E_{\rm site}+lr$. Its maps and translations are prescribed. Their values determine the targets of the path, so repeated uses at different endpoints agree.

   Each immediate child remaining in the source has its destination prescribed by its parent, the entering map and its labels. For any two such children test their designated keys together at the parent, using a single entry when they coincide. The test is available since $l\ge2$. A true tuple there realizes the prescribed address images. It fixes the labels and takes the children to distinct children by [injection](2_schedule.md#12_paths/2_schedule::lem::injection). This test uses no frame for either set of additional labels.
2. **One child at a time.** For any retained child $\delta$ put $d=a+1$. By [radii](#12_paths/7_locality::def::radii),

   $$
       \dim Z>b_{\rm end}(a)
               \ \ge\ e_d+b_{\rm in}(d)
               \ \ge\ e_d+2E .
   $$

   Use [child](6_visibility.md#12_paths/6_visibility::lem::child) for this child. Its new support $Z'$ has dimension at least $\dim Z-e_d>b_{\rm in}(d)$, with the requisite site room. The inherited child problem is on all of $S^\delta$, with the entire earlier path retained from the parent source $S$.

   For each first-stage child star on a full $X\le Z'$ of rank at most $b_{\rm in}(d)$ use a parent end star on $X_\delta+X$. Its rank is at most $e_d+b_{\rm in}(d)$. By the test inclusion in that lemma the parent's witness restricts to the child star with the prescribed prefix. This is a separate restriction for each $X$. We have not cut the full child problem down to just one of these stars.

   Use the child hypothesis, with one copy and $A_y=0$ if the first stage is additive. This leaves the current child values free and gives a witness on all of $S^\delta$. No rank used to fix another child enters this argument.
3. **Union.** Every common variable of two child problems is on the path through $\beta$ and prescribed there. The remaining variables are separate births. Their targets in the different subtrees are separate by part 1 and preservation of ancestry. Every test below $\beta$ uses just one of these branches and the prescribed path. All other tests were verified in part 1. The union therefore gives a witness on $S$, without any requirement that a single passing tuple supply the entire union. With no retained child, including at depth $d_*$, part 1 already gives the witness. $\blacksquare$

---

<a id="12_paths/7_locality::lem::last"></a>`lem::last` << [def::radii](#12_paths/7_locality::def::radii)

**Lemma (The free stage).**
If the next stage has locality with its stated radius, so does the free stage just before it.

**Proof.**

Suppose its stars through that radius have witnesses. They cover every current member by [mark](6_visibility.md#12_paths/6_visibility::lem::mark) and [star](6_visibility.md#12_paths/6_visibility::lem::star), or include the full source. In the former case choose consistent full maps in every star by [free](4_differences.md#12_paths/4_differences::lem::free). Restrict each resulting witness to the next star at the same frame by [star](6_visibility.md#12_paths/6_visibility::lem::star). Apply next-stage locality to this extended common prefix, leaving the next values unrestricted. This gives a witness on the entire source. $\blacksquare$

---

<a id="12_paths/7_locality::lem::step"></a>`lem::step` << [def::radii](#12_paths/7_locality::def::radii), [9_flags/14_rows::def::row_condition](../9_flags/14_rows.md#9_flags/14_rows::def::row_condition)

**Lemma (The additive stage).**
Assume next-stage locality uniformly on inherited sources. At a current additive stage with $t$ remaining stages of its sequence and count bounded by $u\le m$, locality holds with radius $b_t(u)$. Moreover at this stage, on every star in the stable site range, the homogeneous row condition is available with paired cost $a_u$ and relative floor $D_u$ bounded by

$$
             a_u+D_u\le b_t(u).
$$

The row claim uses the stable site room, with the indicated floor for the chosen subblock in a row request.

**Proof.**

1. **Complete locality first.** Put $b_{\rm next}=b_{t-1}(u)$ for $t>1$, and $b_{\rm next}=b_{\rm after}$ for $t=1$. The former is sufficient by [count](6_visibility.md#12_paths/6_visibility::lem::count), part 1, since the exact next-stage invocation is on the same inherited source. Suppose exact current values have witnesses on all stars through the next radius.
   Restrict these witnesses to the next stars of the same frames using [star](6_visibility.md#12_paths/6_visibility::lem::star). The new prefix on remaining operands includes all the specified values. In particular a movement read at only some surviving members is read as prescribed there. Next-stage locality now applies in each copy, leaving the next readings unrestricted. This is [next](../10_horizontal/10_exposure.md#10_horizontal/10_exposure::lem::next). It uses no smaller-count assertion.
2. **A row statement before current locality.** Induct on $u$ at this same stage, over the whole family of inherited sources. Let $S_{s,X}$ be a star. The raw subgroup is the joint attainable $U(S_{s,X})$ with earlier identities and its rows are $D_X=U(S_{s,X})^\perp$. For any permitted row request on $D_X$ keep the entire star and choose the specified subgroup over a paired block off $X$. By [inheritance](6_visibility.md#12_paths/6_visibility::lem::inheritance) the data satisfy [inheritance](../9_flags/14_rows.md#9_flags/14_rows::def::inheritance).
   In particular the original full preimage over that block still has the original point coverages. The single minimal lift taken inside the requested subgroup loses at least one positive count at every positive-count point by [strict_drop](../8_chart/5_orbits.md#8_chart/5_orbits::lem::strict_drop). It fixes all zero-count points. By [count](6_visibility.md#12_paths/6_visibility::lem::count), parts 2 and 3, for $u>0$ the inherited maximum is therefore strictly smaller even with the new marks, including the possibility of count zero at every remaining point. Empty position sets contribute only zero groups.

   On these inherited sources use the induction hypothesis with homogeneous earlier values and arbitrary copies and transported residue subgroups. The new locality conclusion concerns the same witness problem on the frozen source. In the notation $I_0,A_y$ of [problem](#12_paths/7_locality::def::problem), annihilating that locality identity decomposes

   $$
              D_X^{I_0}\cap\bigoplus_{y\in Y_X} A_y
   $$

   into the sum of zero-extended finer groups by [dual_generation](../9_flags/14_rows.md#9_flags/14_rows::lem::dual_generation). No output restriction was imposed by first removing input positions. For $u=0$ the common lift fixes all positions and the thin-value argument applies directly. More precisely [hereditary](../9_flags/14_rows.md#9_flags/14_rows::thm::hereditary) gives the required cost and relative floor

   $$
        a_u=1+\sum_{w'<u} b_t(w'),\qquad
        D_u=C\left(E+1+a_u+\max_{w'<u} b_t(w')\right).
   $$

   Use zero for an empty maximum. The coefficient actions there are those of [action](6_visibility.md#12_paths/6_visibility::lem::action). The assertion allows local constraints and images and arbitrary genuine subgroups inside the relevant operating group. It makes no demand that a prescribed subgroup itself have had the original point coverage.
3. **Current residues.** The groups and cosets furnished by [coset](4_differences.md#12_paths/4_differences::lem::coset) and [action](4_differences.md#12_paths/4_differences::lem::action) satisfy the remaining hypotheses of [one_step](../10_horizontal/10_exposure.md#10_horizontal/10_exposure::thm::one_step), as established in [inheritance](6_visibility.md#12_paths/6_visibility::lem::inheritance). If local origins require a witnessing singleton, the stars under the claimed bound cover it.
   The origin can be fixed independently in each copy, and restrictions then use that same origin. For comparison of the hypotheses note that the residual rows of the copies on $H_X=\bigoplus_{y\in Y_X}A_y^\perp$ are the restrictions of $D_X^{I_0}$ to $H_X$. They are positionwise images. The prescriptions on these rows from comparable stars agree by restricting a genuine witness. The horizontal theorem uses only the homogeneous equivariance and the complete locality just obtained.
4. **Room.** The relative reserve in [exposure](../9_flags/14_rows.md#9_flags/14_rows::def::exposure) is covered by $E$. To see this even after repeated restrictions, all preceding selected labels remain fixed by the current subgroup. Their spaces project to zero by [history](6_visibility.md#12_paths/6_visibility::def::history). Every future label stays present above its retained address, with its original tests and targets, by [inheritance](6_visibility.md#12_paths/6_visibility::lem::inheritance).

   Thus the current stars exist on **all** frames as soon as the site room is available. This remains true on supports too small for a future entry. On those supports the applicable locality radius already includes the full star. This is an implication from one of the hypothesis stars. It does not replace the other stars by the full source for purposes of row generation.

   The call requiring a new label frame is precisely the end call of [end](#12_paths/7_locality::lem::end). The relevant $e_d$ occurs there inside the next-stage radii. At $u=0$ the independent row assertion of part 2 makes no smaller-count call and needs no such entry. For $u>0$ the floors of all smaller-count calls occur explicitly in $D_u$.

   We can sum the smaller radii in [hereditary](../9_flags/14_rows.md#9_flags/14_rows::thm::hereditary) directly. Put $B=F^{t+u-1}b_{\rm after}$. Then

   $$
      b_{\rm next}\le B,\qquad
      \sum_{w'=0}^{u-1}b_t(w')
        =B\sum_{i=0}^{u-1}F^{-i}\le 2B.
   $$

   The sums are zero for $u=0$. Since $B\ge2E$, both $a_u$ and $D_u$ are $O(B)$ uniformly in $u$. Increase the constant in $D_u$ as necessary to include the stable threshold, $a_u$ and the required extra axes. With $E_*=E$ apply [one_step](../10_horizontal/10_exposure.md#10_horizontal/10_exposure::thm::one_step) directly. Its bound for the radius and the ambient room, including the floor $b_{\rm next}$ for complete locality, is at most

   $$
         \big\lceil C 2^\Gamma
           \big(1+b_{\rm next}+r+E+2^\sigma(1+a_u+D_u)\big)\big\rceil
            \le C'2^{\Gamma+\sigma} B.
   $$

   Choose $C_F$ once so that this last bound and the sum $a_u+D_u$ are at most $FB=b_t(u)$. This includes $t=1,u=0$. In large dimension use the stated application, with the fixed relative margins absorbed by this increase. If $\dim Z\le b_t(u)$, the locality assertion follows from the full inherited source as one of the hypothesis stars. Whenever the row assertion is used separately, part 2 applies with its own relative floor and the same smaller-count induction. $\blacksquare$

---

<a id="12_paths/7_locality::thm::local"></a>`thm::local` << [def::problem](#12_paths/7_locality::def::problem), [def::radii](#12_paths/7_locality::def::radii), [12_paths/2_schedule::def::recovery](2_schedule.md#12_paths/2_schedule::def::recovery)

**Theorem (Locality on the retained tree).**
Locality holds with the stated allowances, on the uncut tree and on every inherited source constructed by the rules above. At the initial output let $b_{\rm root}$ be the resulting radius. Suppose $\dim W\ge 2b_{\rm root}$ and assume the recognition condition of [recovery](2_schedule.md#12_paths/2_schedule::def::recovery). Then for each fixed copy set $I_0$ and each family $A_i\le(N_i^*)^{I_0}$ transported by $H_1$,

$$
     (d(K_0)^\perp)^{I_0}\cap\bigoplus_{i\in I} A_i
$$

is generated by terms with one perfect subgroup of $H_1$ per term over the scalar off at most $2b_{\rm root}$ paired axes in $W$. That subgroup fixes every occupied position and its value separately. This persists under transported positionwise homomorphisms.

**Proof.**

At absolute depth $a$ induct in lexicographic order on $d_*-a$, the remaining stages of this block, and the maximum moving count at an additive stage. For each triple the assertion is simultaneous for all allowed histories of cuts, preceding choices of omitted frames and nested subgroups. No induction on the length of that history is needed.

The end case reduces the remaining upper bound on the height by [end](#12_paths/7_locality::lem::end). The free stage reduces the number of stages by [last](#12_paths/7_locality::lem::last). In [step](#12_paths/7_locality::lem::step) the complete-prescription argument reduces the number of stages and the row input uses a strictly smaller count at the same stage. The source construction, the stars and the tests were fixed independently of whether any prefix had witnesses. This proves locality in the stated generality.

Take $b_{\rm root}=b_{\rm in}(0)$. At the first stage the difference group of the whole source is $d(K_0)$ by [root](2_schedule.md#12_paths/2_schedule::lem::root). Its preceding prescription is empty. Apply [total_output](../10_horizontal/10_exposure.md#10_horizontal/10_exposure::cor::total_output) with the row cost and floor from [step](#12_paths/7_locality::lem::step). The remaining room after any initial star of rank at most $b_{\rm root}$ is at least the required $D_u$.
Each term has one perfect fixing subgroup in $\mathcal J^\infty$, with the sum of the two rank costs at most $2b_{\rm root}$. The root homomorphism maps this subgroup into $H_1$ with the same scalar. Its image is perfect and fixes the indicated positions and values because both actions are root actions. Use [derived](../9_flags/14_rows.md#9_flags/14_rows::lem::derived) for the final positionwise maps. $\blacksquare$
