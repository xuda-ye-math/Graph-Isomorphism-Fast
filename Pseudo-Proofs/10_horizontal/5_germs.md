---
namespace: 10_horizontal/5_germs
imports:
  - ../8_chart/1_frames.md
  - ../9_flags/12_chains.md
  - ../9_flags/14_rows.md
  - ../9_flags/19_lifts.md
  - ../9_flags/1_interval.md
  - ../9_flags/6_names.md
  - ../9_flags/7_witness.md
  - 1_obstruction.md
---

# Germs of actual occurrences

We prove the order and first-list comparisons used by [HJ](../references.md#references::ref::HJ). A position has a stabilizer over every eligible frame. To compare flags of these stabilizers as the frame grows, we identify two subgroups when they agree after a common ordinary restriction. A resulting class is called a germ. Distinct subgroups at one frame can have the same germ, for instance when their affine origins differ only along an axis removed by restriction.

A common subgroup covering the scalar at the original frame prevents this ambiguity. We use that fact twice. It allows chains with one initial germ to move to a single representative. It also permits an order calculation at that representative using only the first names vanishing on each position. In the latter calculation the positions kept in a denominator must still be specified by the actual subgroups.

---

<a id="10_horizontal/5_germs::def::germ"></a>`def::germ` << [9_flags/6_names::def::occurrence](../9_flags/6_names.md#9_flags/6_names::def::occurrence), [9_flags/19_lifts::def::source](../9_flags/19_lifts.md#9_flags/19_lifts::def::source)

**Definition (Bounded ordinary comparison).**
Let $G$ be a finite perfect $p$-cover of the scalar on an $E$-space $V$, and write $n=\dim_E V$. Use the absolute floor $n_*$ of [name](../9_flags/6_names.md#9_flags/6_names::def::name).
Take full frames of ranks through $w$ and occurrences $L$ of rank at most $m$ over them. We call $(X,L)$ a label. A **pointing** at $X$ is a perfect subgroup of $G[X]$ covering $S_X$.
A label $(X,L)$ is pointed by $A$ if $A$ is such a pointing and $A\le L$. Use the unrestricted decorated source with $m$ rounds, so each $A_x$ is a pointing at $X$.

Use one working $w$ over all ranks in a comparison. It suffices to have

$$
 n\ge n_*+9w+3m+2.
$$

Additional floors for coefficients and exposures are separate. Compare labels by writing $(X,L)\preceq(X',L')$ when some common full enlargement $Z$ of rank at most $3w+m$ has

$$
 L'[Z]\le L[Z].
$$

An occurrence over $X$ is restricted to $Z$ by the ordinary restriction of its own group. Calls to ordinary restriction inside the comparison may use ranks above $w$. A **germ** means a class under mutual comparison. We use the induced order and write $0$ for the germ of the whole group. The next results justify these conventions.

---

<a id="10_horizontal/5_germs::lem::predecessors"></a>`lem::predecessors` << [def::germ](#10_horizontal/5_germs::def::germ), [9_flags/6_names::def::name](../9_flags/6_names.md#9_flags/6_names::def::name)

**Lemma (The whole predecessor interval).**
Let $X\le Z$ with at least $n_*+2$ axes outside $Z$.

1. Among occurrences at $X$ with one common pointing, restriction to $Z$ reflects as well as preserves subgroup inclusion. In other words, $L_1[Z]\le L_2[Z]$ if and only if $L_1\le L_2$.
2. For an occurrence $L$ at $X$, ordinary restriction gives an order isomorphism of **all** intermediate perfect overgroups between $L$ and $G[X]$ with those between $L[Z]$ and $G[Z]$. It preserves ranks. In particular every flag in the latter interval lifts uniquely, including flags with neither endpoint specified.
3. For any occurrence $D$ in a perfect group $F$ over the scalar of $X$, restriction induces an isomorphism

   $$
    \ker(N(F)\to N(D))
      \ \xrightarrow{\ \sim\ }\
    \ker(N(F[Z])\to N(D[Z])) .
   $$

   All these maps commute with further ordinary restriction and transport.

**Proof.**

1. **Reflection.** For one added axis and a perfect group $A$ over $S_X$ contained in $L$, we have $L=\langle A,L[Z]\rangle$. Indeed a member of $A$ moves the added paired axis to a disjoint orthogonal axis, by extending paired bases and adjusting determinant.
   It conjugates $L[Z]$ to the ordinary restriction at the second axis. Thus both restrictions lie in $\langle A,L[Z]\rangle$, and they generate $L$ by [kernel_join](../9_flags/6_names.md#9_flags/6_names::lem::kernel_join). Thus two labels with this pointing compare before restriction whenever they do afterwards. Add the axes of $Z$ one by one, using at each stage the ordinary restriction of the common pointing.
   Preservation follows by inclusion of preimages and terminal maximality.

2. **All intermediate groups.** Every intermediate perfect group is an occurrence and $L$ is an occurrence inside it by [cut](../9_flags/6_names.md#9_flags/6_names::lem::cut). The same holds after ordinary restriction, which preserves all the ranks by [ordinary_restriction](../9_flags/6_names.md#9_flags/6_names::lem::ordinary_restriction).
   Use $L$ itself as common pointing in part 1. This gives injectivity and order reflection.

   To get a prescribed intermediate group at $Z$, take a cut chain from $G[Z]$ to it. At some stage let $J$ be the parent already constructed at $X$ containing $L$.
   The next cut name $t_Z$ on $J[Z]$ vanishes as a class on $L[Z]$ because that group survives the cut. By [mixed](../9_flags/6_names.md#9_flags/6_names::lem::mixed) there is a unique name $t$ on $J$ corresponding to

   $$
      (t_Z,0)\in N(J[Z])\times_{N(L[Z])}N(L).
   $$

   This name is nonzero since $t_Z$ is nonzero.
   Choose its origin fixed by $L$. This origin exists by vanishing of the class and is unique on the moving space by [translations](../9_flags/6_names.md#9_flags/6_names::lem::translations).
   Its projection is therefore the specified origin at $Z$, after matching representatives. The new terminal contains $L$ and restricts to the prescribed next group.
   Repeat through the chain. Lifting each element of a flag now gives a flag by order reflection.

3. **Vanishing lists.** Use [mixed](../9_flags/6_names.md#9_flags/6_names::lem::mixed) for $D\le F$ and pair every class in the right kernel with zero on $D$. This gives precisely the inverse map, by uniqueness in that pullback.
   The constructions are intrinsic restrictions, so composition and transport follow from the corresponding properties for perfect terminals and projected cocycles. $\blacksquare$

---

<a id="10_horizontal/5_germs::lem::compression"></a>`lem::compression` << [def::germ](#10_horizontal/5_germs::def::germ)

**Lemma (Compressing an inclusion).**
Suppose over a common full frame $Y$ one has $L'[Y]\le L[Y]$. At any common frame $Z\le Y$, there is a frame $Z'\in[Z,Y]$ with

$$
 L'[Z']\le L[Z'],\qquad
 \operatorname{rk}Z'-\operatorname{rk} Z\le\text{occurrence rank of }L.
$$

Thus one additional paired axis per cut of $L$ suffices to witness the inclusion. Require the stable scalar floor outside $Y$.

**Proof.**

Read a cut chain to $L$ at $Z$, which is possible by [ordinary_restriction](../9_flags/6_names.md#9_flags/6_names::lem::ordinary_restriction). Keep a current frame $Z'\ge Z$ within $Y$ at which $L'[Z']$ lies in the current parent.
At the next cut the restricted class on $L'[Z']$ is zero after ordinary restriction to $Y$ by the given inclusion. Ordinary injectivity gives zero already on $L'[Z']$.
For a representative of the current name there are two origins, the one fixed by $L'[Z']$ and the designated one. They agree in projection to the complement of $Y$ by uniqueness of the fixed origin there.

Their difference is therefore supported in the paired difference of $Y$ and $Z'$, in the sign of this one name. If nonzero, complete its line to one paired axis there and add that axis to $Z'$.
The two projected origins now agree on the moving space. The cocycle on the removed coordinates vanishes on the new perfect restriction, since it is a homomorphism to a fixed abelian group.
Hence the new restriction of $L'$ satisfies the prescribed zero condition and belongs to its terminal. Continue, using at most one axis per cut. $\blacksquare$

---

<a id="10_horizontal/5_germs::lem::order"></a>`lem::order` << [def::germ](#10_horizontal/5_germs::def::germ)

**Lemma (Order of germs).**

1. The relation is a preorder and its equivalence classes form a ranked order, with rank given by occurrence rank and strictly increasing along strict comparisons. The comparison is equivariant under transport. Changing the working bound within the dimension hypothesis does not change any comparison on the common range.
2. At a fixed frame, labels with a common pointing represent their germ order faithfully. Every germ preceding the germ of a label $L$ at $X$ has a unique representative in the interval of predecessors of $L$ at $X$. This identification preserves its whole order and commutes with restrictions.
3. At a decorated vertex, take the union of predecessor intervals of any labels pointed by $A_x$. This is identified with the union of their germ intervals. When two labels have a common upper label there, their join is the terminal of their intersection.
   The identification persists on upward incidence. In particular labels, also after common transport, acquire no new predecessors under incidence.

**Proof.**

1. **Comparison range.** Two full frames of ranks $r,c$ admit a common enlargement of rank at most $r+2c$. Hold the first fixed, project both lists of the second to its complement and complete them there by [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion). Thus two labels have a common full frame of rank at most $3w$.
   If the inclusion holds at any larger common frame with the stable floor, complete these spaces **inside** that frame and apply [compression](#10_horizontal/5_germs::lem::compression).
   This produces a witness of rank at most $3w+m$. It proves the independence of the working bound.

   For transitivity, take two witnesses and complete their union at rank at most $9w+3m$. Both inclusions hold there by further restriction. Compress their composite as just described.
   The dimension hypothesis covers these auxiliary ranks. Reflexivity is immediate. A comparison preserves the weak order of the two ranks by [cut](../9_flags/6_names.md#9_flags/6_names::lem::cut), and equality of ranks forces equality at the witnessing frame.
   Thus the quotient is ordered with strict rank increase. A comparison with a rank gap larger than one has intermediate labels by the successive cuts at a witnessing frame, lifted to the later label's frame by [predecessors](#10_horizontal/5_germs::lem::predecessors). These lifted labels have ranks at most $m$ and represent intermediate germs. The scalar and all restrictions transport by conjugation.

2. **Pointed labels.** A comparison of labels at the same frame with common pointing reflects down from its witnessing frame by part 1 of [predecessors](#10_horizontal/5_germs::lem::predecessors).
   For a germ preceding $L$ use a common witness. There its representative contains the restriction of $L$. By part 2 of that lemma this predecessor lifts uniquely to the interval at $X$.
   The lift represents the required germ by comparison at the witness. Any two such lifts are pointed by $L$, so reflection gives uniqueness and the exact order.

3. **Unions and joins.** Every predecessor in the union also contains the common pointing. Hence the separate order identifications agree on overlaps and on comparisons across intervals.
   For a surviving common upper label $D$, the terminal of the intersection contains $D$ by perfection and so is a predecessor of it. Every other perfect group in both given subgroups lies in that terminal.
   This proves the join assertion. Under incidence each restricted label contains the new pointing by perfection. The predecessor identifications from part 2 and the actual restriction maps in [predecessors](#10_horizontal/5_germs::lem::predecessors) give persistence, including for transported labels. $\blacksquare$

---

<a id="10_horizontal/5_germs::lem::anchor"></a>`lem::anchor` << [def::germ](#10_horizontal/5_germs::def::germ), [9_flags/1_interval::def::chains](../9_flags/1_interval.md#9_flags/1_interval::def::chains), [9_flags/19_lifts::def::reserve](../9_flags/19_lifts.md#9_flags/19_lifts::def::reserve)

**Lemma (Moving to a single representative).**
Work in the cap of ranks at most $w$, measured from the original zero base even for the relative sources used in this lemma. For a germ $\gamma$ let $\mathcal D_\gamma$ consist of vertices $x$ admitting a representative of $\gamma$ at $X$ containing $A_x$. It is an upper order. Choose a representative $H$ of occurrence rank $s$ at a frame $C$ of rank $c\le R$.
In degrees through $j\ge0$, chains in $\mathcal D_\gamma$ entering at ranks through $R$ can be moved by incidence to the relative source $\mathcal Y(H,C)$, homologously in the original source, through rank

$$
 w_0=R+2c+s\le3R+m.
$$

Take $w\ge w_0$ in [germ](#10_horizontal/5_germs::def::germ) and retain spare $e_j$ at $w_0$. The move uses the same integral chains for all covariant coefficients, also for coefficients defined on the entire source and zero off $\mathcal D_\gamma$.

**Proof.**

By [order](#10_horizontal/5_germs::lem::order), the representative containing $A_x$ is unique when it exists. It restricts to a pointed representative at every larger vertex, so $\mathcal D_\gamma$ is upward closed.
By [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention), $H$ contains an allowed terminal. Indeed one may retain a minimal subgroup of $H$ over its scalar and use the rank bound $m$ on the occurrence.
The relative source is thus genuine and lies in $\mathcal D_\gamma$.

**The carrier to fill.** Fix a $k$-flag entering through $R$, with first vertex $x\in\mathcal D_\gamma$ of rank $r$. Then $r+k\le R$. Write $L$ for its pointed representative. The desired order over $x$ consists of all vertices $y=(Y,A_y)$ through rank $w_0$ with

$$
 Y\ge X,\quad Y\ge C,\qquad A_y\le J=A_x\cap H.
$$

To apply [interval](../9_flags/19_lifts.md#9_flags/19_lifts::thm::interval), we seek one mark imposed on every such $Y$. By [compression](#10_horizontal/5_germs::lem::compression) and equality of ranks, some common enlargement $W$ of frame rank at most $b=r+2c+s\le w_0-k$ satisfies

$$
 L[W]=H[W].
$$

Indeed inside a witness we first complete $X,C$ through rank $r+2c$ as in the comparison range above. Compression then costs at most $s$. Thus $A_x[W]\le J$, and $\pi(J)$ contains $S_W$.

**One common mark.** Use [least](../9_flags/7_witness.md#9_flags/7_witness::lem::least) with the single point $J$ in the coset action on $G/J$ and size bound $2b$ since $|W|\le2b$. Its least witness mark $D$ satisfies $D\le W$ and $T_D\le\pi(J)\le S_X\cap S_C$.
Since the fixed spaces of $T_D$ are exactly $D$ by [structure](../8_chart/1_frames.md#8_chart/1_frames::lem::structure), the mark contains both $X$ and $C$. Its completion rank is at most $b$ since $W$ completes it.
Every vertex $y$ of rank at most $w_0$ with $A_y\le J$ has frame containing $D$ by leastness. The stated dimension bound permits the comparisons in that lemma, including $n-w_0\ge n_*+2b$.

At any full completion $U$ of $D$ within the cap, $J[U]$ covers $S_U$. Retain a minimal subgroup of $J[U]$ over $S_U$ in the original construction. The resulting terminal lies both in $A_x$ and in the occurrence $H$, by simultaneous [retention](../9_flags/19_lifts.md#9_flags/19_lifts::thm::retention).
Therefore $J[U]$ contains an allowed terminal at $U$. Over $U$, membership of any terminal in $J$ is precisely membership in $J[U]$ by perfection. Thus the cap with mark $D$ and extra condition $A_y\le J$ meets the additional hypothesis of part 2 of [interval](../9_flags/19_lifts.md#9_flags/19_lifts::thm::interval).
Its height $w_0\ge b+k\ge b(D)+g_{k-1}$ suffices for acyclicity through $k-1$, including nonemptiness for $k=0$.

**Transporting entries.** This cap is exactly the desired order of vertices of $\mathcal Y(H,C)$ above or equal to $x$. Use the entire cap as carrier for a flag beginning at $x$. This avoids choosing the same witnessing enlargement $W$ for different first vertices.
Carriers shrink on faces and lie above the input first vertex. Apply [shift](../9_flags/1_interval.md#9_flags/1_interval::lem::shift). Its cones stay in $\mathcal D_\gamma$, and its naturality gives the assertion for all coefficients.
In the version with coefficients zero off $\mathcal D_\gamma$, a nonzero entry at the first vertex already puts its whole flag in $\mathcal D_\gamma$. $\blacksquare$

---

<a id="10_horizontal/5_germs::def::literal"></a>`def::literal` << [def::germ](#10_horizontal/5_germs::def::germ), [10_horizontal/1_obstruction::def::active](1_obstruction.md#10_horizontal/1_obstruction::def::active), [9_flags/12_chains::def::vertical](../9_flags/12_chains.md#9_flags/12_chains::def::vertical), [9_flags/6_names::def::name](../9_flags/6_names.md#9_flags/6_names::def::name)

**Definition (Position projections and first lists).**
Take one active system as in [active](1_obstruction.md#10_horizontal/1_obstruction::def::active). Thus $Y_X$ is the set of all positions with mark contained in $X$, $D_X$ is the row subgroup of their coefficient sum, and $M(x)$ is the sum of the $A_x$-fixed entries at the active positions, with zero elsewhere.
Write $R(S)=\bigoplus_{\eta\in S} R_\eta$. For any subgroup $D$ of a coordinate sum, $\operatorname{pr}_S D$ forgets entries outside $S$, whereas $D[S]$ requires those entries to vanish.

The point group $L_\eta(X)$ is an occurrence of rank at most $m$ by [pointing](1_obstruction.md#10_horizontal/1_obstruction::lem::pointing). Its germ $\gamma_\eta$ is independent of the eligible frame by [point_terminal](../9_flags/14_rows.md#9_flags/14_rows::lem::point_terminal) and common enlargement. For a germ $\xi$ let

$$
 Y_X(\xi)=\{\eta\in Y_X:\xi\le\gamma_\eta\}.
$$

At $x$ take the union of the predecessor intervals of active point germs and the initial label $0$. For a label $\xi$ use the coefficient

$$
 F(\xi,x)=\operatorname{im}\left(
 M(x)\longrightarrow R(Y_X(\xi))/\operatorname{pr}_{Y_X(\xi)}D_X
 \right).
$$

Let $J_\gamma^\bullet(x)$ be the fixed-first cochains beginning with $\gamma$, with entry at the last label, using only the faces keeping $\gamma$ first. Use zero if $\gamma$ is absent.
Incidence uses the zero extension of old outputs and zero on new flags. Old labels and their predecessors persist by [order](#10_horizontal/5_germs::lem::order). A new last label receives zero from every old active output, since otherwise its old position germ would have had this predecessor already.

Fix one representative $H$ of $\gamma$ at $C$ and work on $\mathcal Y(H,C)$. Write $H_X=H[X]$. Define the literal set, its denominator, and the vanishing lists by

$$
 \begin{aligned}
 J_X&=\{\eta\in Y_X:L_\eta(X)\le H_X\},\\
 D'_X&=(\operatorname{pr}_{Y_X(\gamma)}D_X)[J_X],\\
 W_\eta&=\ker(N(H_X)\to N(L_\eta(X)))\qquad(\eta\in J_X).
 \end{aligned}
$$

Use the list order of all signed subspaces $T\le W_\eta$ for at least one $\eta\in J_X$, together with zero. For such $T$ set

$$
 \begin{aligned}
 Z_T&=\{\eta\in J_X:T\le W_\eta\},\\
 B_X(T)&=R(Z_T)/\operatorname{pr}_{Z_T}D'_X,\\
 B_x^\circ(T)&=\operatorname{im}\big(M(x)[Z_T]\to B_X(T)\big).
 \end{aligned}
$$

Use fixed-first cochains at zero for both list systems. Their maps on entries are the indicated projections as the last list increases.

Here are the distinct operations in the denominator. To obtain $D'_X$ one may forget entries of $D_X$ outside $Y_X(\gamma)$, but one must impose zero on $Y_X(\gamma)\setminus J_X$. Only afterwards does one project to $Z_T$. For instance, in three binary coordinates $a,b,c$ take the row space generated by $(1,1,1)$, carrying set $\{a,b\}$ and literal set $\{a\}$. The supported denominator on $\{a\}$ is zero, though direct projection there gives the full group. If the literal set grows to $\{a,b\}$, the supported denominator becomes the diagonal, as the entry at $c$ is forgotten.

---

<a id="10_horizontal/5_germs::lem::first"></a>`lem::first` << [def::literal](#10_horizontal/5_germs::def::literal)

**Lemma (The order of the first lists).**

1. For $T$ in the literal list order, imposing it with any origin on $H_X$ gives the same germ $\gamma(T)$, and $\gamma(0)=\gamma$. This assignment embeds the list order. One has

   $$
     Z_T=J_X\cap Y_X(\gamma(T)).
   $$

2. When $\gamma$ occurs in the active order at $x$, represent each active-order label $\xi\ge\gamma$ by its unique pointed group $L$ at $X$. Replacing $L$ by the simultaneous zero terminal of

   $$
     T(L)=\ker(N(H_X)\to N(L))
   $$

   at the origins fixed by $A_x$ gives an order retraction $h$ to the first-list labels in this order. It satisfies $\gamma\le h(\xi)\le\xi$ and preserves the strict upper order of $\gamma$.
3. Old literal positions and their whole lists persist under enlargement. The retraction commutes with incidence on old labels. For an old active-order label $\xi\ge\gamma$, incidence preserves and reflects first-list status.

**Proof.**

1. **Origins and carriers.** At $\eta\in J_X$ the group $L_\eta(X)$ is an occurrence in $H_X$ by [cut](../9_flags/6_names.md#9_flags/6_names::lem::cut). Each $T\le W_\eta$ can be centered at the origin fixed by $L_\eta(X)$, since the classes vanish there.
   Its terminal contains $L_\eta(X)$, hence has absolute occurrence rank at most $m$. For any other origin the rank is the same, namely the rank of $H_X$ plus $\dim T$ by the same cut calculation.
   In particular $\dim T\le m$. To remove the differences of two origins choose a basis of $T$ in each sign and complete their signed difference vectors on that basis to a paired frame in the complement of $X$.
   At most $\dim T$ additional axes suffice. Projecting off those axes makes the two restrictions equal by [ordinary_restriction](../9_flags/6_names.md#9_flags/6_names::lem::ordinary_restriction).

   Inclusion of lists gives germ order by taking compatible origins. Conversely if simultaneous terminals compare after enlargement, the kernels of restriction from the ordinary enlarged $H_X$ are ordered by inclusion in the corresponding direction.
   By [cut](../9_flags/6_names.md#9_flags/6_names::lem::cut) these kernels are exactly the restricted lists. Ordinary injectivity reflects their inclusion to $X$. This proves the order embedding.

   The centering at $L_\eta(X)$ proves one inclusion for $Z_T$. Conversely, if $\eta\in J_X$ and $\gamma(T)\le\gamma_\eta$, on a common enlargement the point terminal lies in the simultaneous terminal.
   Every name of $T$ there vanishes on that point terminal. Ordinary injectivity for $L_\eta(X)$ gives vanishing before enlargement. This holds also at inactive literal positions with no common pointing with $A_x$.

2. **The retraction.** Inside the anchored source $A_x\le H_X$. By [order](#10_horizontal/5_germs::lem::order) the pointed representative of $\gamma$ is $H_X$ itself. For $\xi\ge\gamma$ in the active order one has $A_x\le L\le H_X$.
   Also $L$ contains the terminal of some active position, except possibly at the initial label itself. Thus the list $T(L)$ occurs in the literal order, using zero at $\gamma$.
   Its origins fixed by $L$ are exactly those fixed by $A_x$ by uniqueness. The resulting simultaneous terminal contains $L$. Its germ still lies in the active interval and is $\gamma(T(L))$.
   For nested groups the vanishing lists are nested in reverse and the origins agree on overlaps. The formula is therefore monotone and below the identity. The kernel calculation in [cut](../9_flags/6_names.md#9_flags/6_names::lem::cut) gives identity on its image, and a proper occurrence in $H_X$ has a nonempty first cut, hence a nonzero vanishing list. This proves the strict-upper assertion.

   In particular the first-list labels in the active interval are exactly the lists carried by an active position there, together with zero when the interval is present. Indeed an active position carrying $\gamma$ is literal by reflection in [order](#10_horizontal/5_germs::lem::order) at the common $A_x$. Then use part 1 with that position.

3. **Persistence.** The point terminal restricts by [point_terminal](../9_flags/14_rows.md#9_flags/14_rows::lem::point_terminal), and $H_X$ by ordinary restriction.
   Thus a literal position persists and its entire $W_\eta$ restricts isomorphically by part 3 of [predecessors](#10_horizontal/5_germs::lem::predecessors). The same statement applies to $T(L)$ for every pointed representative.
   The origins project to the forced origins at the new pointing, so the simultaneous terminal is the restriction of the old one. If the restricted label equals its simultaneous terminal, it already did so before restriction by reflection in [predecessors](#10_horizontal/5_germs::lem::predecessors). $\blacksquare$

---

<a id="10_horizontal/5_germs::thm::first_lists"></a>`thm::first_lists` << [def::literal](#10_horizontal/5_germs::def::literal), [9_flags/12_chains::def::vertical](../9_flags/12_chains.md#9_flags/12_chains::def::vertical)

**Theorem (First-list comparison with the two denominators).**
On the anchored source write $J_{\gamma,\mathrm{first}}^\bullet$ for the restriction of $J_\gamma^\bullet$ to its simultaneous first-list flags. There are natural cochain maps

$$
 J_\gamma^\bullet\longrightarrow J_{\gamma,\mathrm{first}}^\bullet
 \longleftarrow (B^\circ)^\bullet
 \longrightarrow B^\bullet .
$$

1. The restriction on the left induces isomorphisms on cohomology.
2. The map from $(B^\circ)^\bullet$ to the restricted system is termwise onto. The map to $B^\bullet$ is termwise injective. At every last list the literal carrying set is $Z_T=J_X\cap Y_X(\gamma(T))$. These statements use the supported denominator $D'_X$ in the literal system.

**Proof.**

1. **Order deformation.** Work first at a vertex with the interval present. The fixed-first cochains are the augmented cochains on the strict upper order of $\gamma$, shifted one degree and with coboundary negated.
   The augmentation group is the coefficient at $\gamma$. For the retraction $h$ in [first](#10_horizontal/5_germs::lem::first), a right inverse to restriction on this strict order is

   $$
     (\iota c)(\xi_0,\ldots,\xi_v)
       = F(h\xi_v\le\xi_v,x)\,c(h\xi_0,\ldots,h\xi_v).
   $$

   Here $F(h\xi_v\le\xi_v,x)$ denotes incidence on the last coefficient. This is a cochain map by the composition rule for incidences, using zero on degenerate flags. At the augmentation use identity.

   For the ordinary coboundary signs on this strict order, compare the composite to the identity by the prism evaluating $c$ on

   $$
     \sum_{i=0}^{v-1}(-1)^i
       (h\xi_0,\ldots,h\xi_i,\xi_i,\ldots,\xi_{v-1})
   $$

   for a degree-$v$ cochain and an input flag of degree $v-1$. It is zero to the augmentation group. The displayed flags are weakly ordered because $h\le\mathrm{id}$.
   Deleting a vertex away from the switch of maps cancels against a boundary-of-input contribution. The two deletions at a switch cancel across neighboring switches, leaving identity and the negative pullback of restriction.
   When the final deletion changes the coefficient, the resulting incidence is precisely the last-label map in the pullback, by composition. Repetitions contribute zero in normalized cochains.
   The two maps agree at the augmentation. Negate this homotopy for the fixed-first signs. This proves the cohomology isomorphism at the vertex, including for quotient coefficients.

   The restriction commutes with extension by zero because first-list status persists and reflects on old labels by part 3 of [first](#10_horizontal/5_germs::lem::first). If the interval is absent, both sides are zero. Thus the isomorphisms are natural.

2. **Projection from the actual rows.** The formula for $Z_T$ is part 1 of [first](#10_horizontal/5_germs::lem::first). Every active position carrying $\gamma(T)$ carries $\gamma$ and is literal.
   Its contribution can therefore be represented inside $M(x)[Z_T]$. If $d'\in D'_X$, choose a lift $d\in D_X$. It has zero coordinates on $Y_X(\gamma)\setminus J_X$.
   Since $Y_X(\gamma(T))\subseteq Y_X(\gamma)$, the projection of $d$ to $Y_X(\gamma(T))$ is exactly the projection of $d'$ to $Z_T$ extended by zero. This implication makes the map to the original coefficient well defined and surjective on the active image.
   It requires no converse implication. If a first-list flag has no active carrier, its active image is zero. The inclusion into the literal coefficient is injective by definition.

   The maps commute with the last-list projections. Under horizontal incidence old literal positions and their whole lists persist by [first](#10_horizontal/5_germs::lem::first).
   The zero extension of a lift of $d'$ remains zero on the omitted carrying positions, so still realizes a supported denominator entry. No new last list can receive an old nonzero literal output, since every list at a persisting literal position comes from its old list space. This holds even before quotienting out the denominator.
   If a flag has an old last list, every predecessor is likewise old. If its last list is new, the only face that could be old drops this list, and its coefficient projects to zero there. Thus zero extension commutes with the differential and both maps are natural. $\blacksquare$
