---
namespace: 7_coefficients/15_marginal
imports:
  - ../1_basics/11_implicit.md
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - ../3_interfaces/6_contracts.md
  - ../3_interfaces/7_cover.md
  - 13_fine.md
  - 5_slots.md
  - 9_sweeps.md
---

# Elementary layers at retained prefixes

In the affine marginal step of [HJ](../references.md#references::ref::HJ), several rows can carry labels with the same prefix. A refinement of the prefix through an elementary abelian chief layer assigns each such row a child vector. We want to expose just the values taken by these vectors at each slot. The **marginal** at a prefix and a slot is the multiset of those values, counted over the rows there.

Each prefix has its own permutation witness copy for the linear maps of its child coordinates. The affine offsets continue to come from the original prefix changes. This distinction lets a single marginal be compared before we impose the assignments to individual rows.

---

<a id="7_coefficients/15_marginal::def::level"></a>`def::level` << [1_basics/11_implicit::def::refinement](../1_basics/11_implicit.md#1_basics/11_implicit::def::refinement), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts)

**Definition (Elementary prefix transition).**
Use an ambient medium permutation group $L$ on a faithful retained set and a subgroup $U_0$ defining coset labels $aU_0$. At a level of [refinement](../1_basics/11_implicit.md#1_basics/11_implicit::def::refinement) write $W$ for the current group between $L$ and $U_0$, and $D/E$ for the indicated $W$-chief factor. Assume $S=D/E$ is elementary abelian of characteristic $p$.
Thus $W=D U_0$ and $E U_0<W$. The subgroup $(U_0\cap D)E/E$ is proper and is invariant under $U_0$ and $D$. It is therefore normal in $W/E$ and zero by minimal normality of $S$. Thus one may take the zero subgroup as the refining subgroup in $S$. The next group in the chain is $E U_0$ and $D\cap E U_0=E(D\cap U_0)=E$.

Use a retained set of occupied prefixes $\beta=a_\beta W$ with chosen representatives. An attained subgroup $L_0\le L$ permutes this set. For $g\in L_0$ set

$$
                 w_\beta(g)=a_{g\beta}^{-1}g a_\beta\in W .
$$

The child coset $a_\beta h E U_0$ with $h\in D$ has vector $v=hE\in S$. Write $r$ for the conjugation action of $W$ on $S$. Decompose $w_\beta(g)=d u$ with $d\in D$ and $u\in U_0$. Since

$$
             g a_\beta h E U_0
             =a_{g\beta}d(uhu^{-1}) E U_0,
$$

the transition on child vectors in additive notation is

$$
                     v\longmapsto r(w_\beta(g))v+\bar d .
$$

The displacement $\bar d$ is independent of the decomposition because $(U_0\cap D)E/E=0$. The linear part is correct since $D$ acts trivially on $S$. These maps compose as the actual transitions on the cosets.

---

<a id="7_coefficients/15_marginal::lem::copies"></a>`lem::copies` << [def::level](#7_coefficients/15_marginal::def::level), [3_interfaces/6_contracts::def::witness](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::witness), [7_coefficients/5_slots::def::slot](5_slots.md#7_coefficients/5_slots::def::slot)

**Lemma (Independent linear copies over the true moves).**
There is a medium permutation cover $\widetilde L_0\to L_0$ on a retained domain. It acts on a retained set of tags consisting of a prefix and a slot for $S$. Its affine value maps are compatible with all the child transitions. The values of a child at all slots determine its vector.
After aligning one tag, the linear action there factors through a supplied joint image with a medium compact coordinate and a fine coordinate. Its linear image has log order $O_A(k^2)$ and it has the original permutation witness on the preimage.

**Proof.**

Use [cover](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::cover) on the actual permutation group $W$ and chief factor $S$. This gives $X_0\le W$ with $r(X_0)=r(W)$ and a kernel $N_0$ on $S$ which is nilpotent. In particular $S$ is simple for $X_0$ and has an explicit witness on the same alphabet. A prime divisor of $|W|$ is at most the faithful degree, so $p$ is within the retained bound.

At every prefix put an identified copy of this alphabet. Take a generator $g$ of $L_0$ on its original action, and use between $\beta$ and $g\beta$ any $x_\beta\in X_0$ with matrix $r(w_\beta(g))$. Include also the independent groups $N_0$ at the copies. The product of lifts $\tilde g,\tilde h$ over $g,h$ has entry $x_\beta(\tilde g\tilde h)=x_{h\beta}(\tilde g)x_\beta(\tilde h)$ at $\beta$. It has the required matrix since $w_{h\beta}(g)w_\beta(h)=w_\beta(gh)$. Two tuples over the same $g$ differ by a member of the indicated kernel product.
As in [lifts](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::lifts), all compatible lifts are therefore obtained. The kernel over the original projection is the product of the $N_0$ and the resulting permutation cover is medium. The disjoint copies and original projection have total retained degree.

Apply [prepare](5_slots.md#7_coefficients/5_slots::lem::prepare) once with whole group $X_0$ in the medium case, using the identity covering map. No further grades occur since $S$ is simple. Put its slots at each prefix. A lift $\tilde g$ of $g$ moves the slots by its component $x_\beta(\tilde g)$, with linear part agreeing exactly with $r(w_\beta(g))$. Evaluate the actual displacement $\bar d$ on the destination slot. In particular two lifts of the same move may send a tag to distinct tags for the same subspace. They still give the same vector transition because the offset is computed from $w_\beta(g)$.
By the formula in [slot](5_slots.md#7_coefficients/5_slots::def::slot) this defines the genuine affine value maps, and separation follows from the spanning slots.

For an aligned tag the component at that prefix is a homomorphism to the stabilizer of the indicated slot. Use [companion](5_slots.md#7_coefficients/5_slots::lem::companion) on that component, conjugating by the slot representative for a translate. Thus the linear factorization, degree and order bounds hold on this actual stabilizer.
Restrict the original permutation witness of $S$ to the component at the fixed prefix. The value is a quotient of scalar-extended $S$ by the annihilator of the slot. Hence its flag is available by [inherit](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::inherit), with prime coordinates for extension-field entries. $\blacksquare$

---

<a id="7_coefficients/15_marginal::lem::point"></a>`lem::point` << [def::level](#7_coefficients/15_marginal::def::level), [3_interfaces/6_contracts::def::witness](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::witness), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Lemma (One affine value).**
In any subcoset of the cover taking a tag to a prescribed tag, complete transport of one value is available at the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes). This includes allowed subgroups with additional retained coordinates acting through the cover on these tags and maps.

**Proof.**

Align tags and pull back by the attained representative. Project to the attained cover subgroup, retaining all preimages for extra coordinates. By [copies](#7_coefficients/15_marginal::lem::copies) its linear action factors through $\nu$ onto a subgroup of $C_*\times F_*$ with $C_*$ medium compact and $F_*$ fine.
Remove the translations of $\ker\nu$ by [translations](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::translations). The quotient affine action is now an action of the joint image. For its linear witness take a supplement to $\ker\nu$ in the current covering group by [supplement](../1_basics/2_groups.md#1_basics/2_groups::lem::supplement). The supplement still covers this joint image and has nilpotent kernel.
Restriction to this supplement and passage to the quotient direction preserve the original witness by [inherit](../3_interfaces/7_cover.md#3_interfaces/7_cover::lem::inherit).

Use [fine](13_fine.md#7_coefficients/13_fine::cor::fine) on the joint image and this flag. Restore all affine solutions by the translation correction in the original subgroup. All lifts, including any additional coordinates and the tag alignment, are restored by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). The same procedure allows zero offsets, as needed for differences. $\blacksquare$

---

<a id="7_coefficients/15_marginal::lem::list"></a>`lem::list` << [def::level](#7_coefficients/15_marginal::def::level), [3_interfaces/6_contracts::def::sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Lemma (Occupied values at one tag).**
At a prescribed pair of tags compare two retained lists of affine values with positive multiplicities under the cover. This calculation gives complete answers with the cost in [sizes](../3_interfaces/6_contracts.md#3_interfaces/6_contracts::def::sizes). The number of occupied values controls the list length, independently of the length of a single value.

**Proof.**

First align the tags. Combine equal values by adding multiplicities. Empty lists require only the emptiness and tag checks. Otherwise choose a source value and try each occupied target value of the same multiplicity. Use [point](#7_coefficients/15_marginal::lem::point) to impose its image. After a success pull the target list back by the representative and subtract the aligned value from each list.
The attained group fixes that value, say $v_0$. Its action on the two new lists is linear since for every element $g$ in it,

$$
                   g(v_0+v)-v_0=r_g v,
$$

with $r_g$ its actual linear part. Thus only the anchor comparison requires control of the translations of the full cover.

By [copies](#7_coefficients/15_marginal::lem::copies) the linear image has log order $O_A(k^2)$. Apply [lists](9_sweeps.md#7_coefficients/9_sweeps::lem::lists) on this image with the full cover retained. It uses [point](#7_coefficients/15_marginal::lem::point) with zero offsets for each required single difference. The enlarged orbit unions in a compact calculation of that lemma are discarded on projection.
The current action on occupied values and the compressed answer use only the original cover. Restore the representatives and merge the successes, including both homogeneous computations, by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). The number of initial choices is at most the retained list length. This gives the stated bound. $\blacksquare$
