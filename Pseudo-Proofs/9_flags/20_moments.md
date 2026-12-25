---
namespace: 9_flags/20_moments
imports:
  - ../8_chart/1_frames.md
  - 10_type.md
  - 19_lifts.md
  - 1_interval.md
  - 3_gram.md
  - 4_injections.md
---

# Exactness of ordinary moment systems

This is the fixed-interval calculation for the ordinary endpoints of [HJ](../references.md#references::ref::HJ). Think of a basis letter as a placement carrying one of several fixed labels. Its moment is its evaluation on low-degree polynomial functions.<sup>[moment](4_injections.md#9_flags/4_injections::def::moment)</sup> We want to express relations between letters by relations on small paired subspaces. We also need exactness for chains of flags carrying their images under an equivariant test.

First we prove exactness for moment subspaces generated in bounded rank. The linear maps in [operators](4_injections.md#9_flags/4_injections::lem::operators) reduce a cycle to cycles in smaller ambient spaces. To compare their sum with the input we use the same integral chains for every operator. A separate rank-addition argument gives surjectivity on homology. Together these give exactness at one cutoff. We then factor an equivariant test through moments and lift the small relations back to letters.

---

<a id="9_flags/20_moments::def::cutoff"></a>`def::cutoff` << [9_flags/4_injections::def::moment](4_injections.md#9_flags/4_injections::def::moment), [9_flags/4_injections::def::block](4_injections.md#9_flags/4_injections::def::block), [9_flags/1_interval::def::chains](1_interval.md#9_flags/1_interval::def::chains), [9_flags/19_lifts::def::reserve](19_lifts.md#9_flags/19_lifts::def::reserve)

**Definition (Ordinary cutoff).**
For an ordinary paired space $V$ and a covariant system $N$ on its full frames, let $C_{\le R}(V,N)$ be the chains on paired subframes of ranks from zero through $R$, with coefficients at the first vertex and augmentation by incidence to $N(V)$. A fixed base, when present, stays outside all of $V$. Its rank is excluded from every bound here.

For a degree-$D$ moment subsystem generated through rank $u$ put

$$
 \Delta(D,u)=2y(D,u),\qquad
 T_j(D,u)=u+(j+1)\Delta(D,u)\qquad (j\ge-1).
$$

In particular $T_j(D,u)=O((j+1)(1+D+u))$ for $j\ge0$.

---

<a id="9_flags/20_moments::lem::completions"></a>`lem::completions` << [9_flags/19_lifts::def::reserve](19_lifts.md#9_flags/19_lifts::def::reserve), [9_flags/1_interval::def::chains](1_interval.md#9_flags/1_interval::def::chains)

**Lemma (Ordinary partial completions).**
In an arbitrary paired space $O$, the order of full frames containing a signed mark $P$ and of rank at most $w$ is integrally acyclic through $j\ge-1$ when $w\ge b(P)+g_j$. There is no exterior rank hypothesis here.

**Proof.**

Use the mark calculation of [partial](19_lifts.md#9_flags/19_lifts::lem::partial) with no decorations or further condition. Here is why no scalar hypothesis from that calculation is necessary.
Every unmarked ordinary cap has the zero frame as an initial vertex, and passing above a completed full frame takes the cap in its paired complement. Thus every use of the unmarked hypothesis in that proof is valid with zero exterior requirement.
The remaining argument uses only perfect pairings and integral simplicial chains.

In detail, split off the paired part of $P$ of rank equal to its cross rank, leaving mutually annihilating signed spaces. For a single sign choose a basis and take the product of full simplices of its possible dual mates.
Over a compatible flag each basis vector has a nonempty choice simplex inside the first frame. Over an $h$-cell choose one reference mate per vector. This gives a paired base of the size of the original list, with at most $h$ further differences in the opposite sign on the complement.
For $h=0$ the remaining order has an initial vertex. For $1\le h\le j+1$ apply induction on $j$ to that one opposite list in degree $j-h$, using $g_j\ge h+g_{j-h}$.
Nonemptiness at $j=-1$ is given by [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion). For two signs take the same product for the first list. On each cell the opposite list on the complement now consists of the original opposite list and at most $h$ differences.
The one-sign result through $j-h$ applies, including $h=0$. The two augmentations of [comparison](1_interval.md#9_flags/1_interval::lem::comparison) give the assertion, since the products of simplices are acyclic by [integral_tools](1_interval.md#9_flags/1_interval::lem::integral_tools). $\blacksquare$

---

<a id="9_flags/20_moments::lem::proper"></a>`lem::proper` << [def::cutoff](#9_flags/20_moments::def::cutoff), [9_flags/4_injections::def::moment](4_injections.md#9_flags/4_injections::def::moment)

**Lemma (Comparison to proper ambients).**
Let $N\le\mathcal A$ be natural and generated through $u$. Use $j\ge-1$ and $R\ge0$. If $\operatorname{rk}V>R+\Delta(D,u)$, the image of each augmented $j$-cycle from $C_{\le R}(V,N)$ in homology at $R+\Delta(D,u)$ is a sum of images of augmented cycles in proper paired subspaces at this same enlarged cutoff.

**Proof.**

**One integral map.** Write $y=y(D,u)$ and decompose $V=M\oplus O$ as in [block](4_injections.md#9_flags/4_injections::def::block). In degree $j=-1$ the conclusion follows immediately from the decomposition of each $v\in N(V)$ as a sum of $P_i v\in N(M_i\oplus O)$ by [operators](4_injections.md#9_flags/4_injections::lem::operators). Let $j\ge0$. For a frame $W\le V$ of rank $r\le R$, write $P_W$ for the two projected lists in $O$.
On ordered paired bases of $W$, the matrix of pairings after projection to $O$ is $I_r$ minus the contribution from $M$, the latter of rank at most $y$. Its rank is at least $r-y$. The projected lists have dimensions at most $r$ each, so [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion) gives

$$
 b(P_W)\le 2r-(r-y)=r+y .
$$

The lists grow under inclusion of frames. Assign to a flag $\sigma=(W_0<\cdots<W_k)$ the carrier of all full $U\le O$ containing $P_{W_0}$ and of rank at most $R+y$.
It shrinks on taking a face. Here $\operatorname{rk} W_0+k\le R$ since all $k$ inclusions are strict. Thus

$$
          b(P_{W_0})+g_{k-1}\le\operatorname{rk}W_0+y+k\le R+y.
$$

By [completions](#9_flags/20_moments::lem::completions) the carrier is acyclic through $k-1$. Choose integral chains $B(\sigma)$ of degree $k$ there for all $k\le j$, taking mass one at vertices and successively filling the already assigned boundary on higher flags.
The resulting integral chain map has the same choices for all operators below. The extra $y$ in $R+y$ allows for loss of pairing rank when projecting to $O$. The other $y$ in $\Delta(D,u)$ allows us to put the entire block $M$ back.

**The full and proper images.** Replace each $U$ of a flag in $B(\sigma)$ by $M\oplus U$. Each such frame contains $W_0$. Use its incidence to carry the input coefficient from $N(W_0)$ to the first frame.
This gives a map $F$ at ranks at most $R+2y$. The cone construction of [shift](1_interval.md#9_flags/1_interval::lem::shift) compares $F$ to inclusion by a chain homotopy through degree $j$.
Indeed all the faces of $\sigma$ also have their chosen full images above $W_0$, and coning at $W_0$ keeps the same rank bound.

For each operator $P_i$ of [operators](4_injections.md#9_flags/4_injections::lem::operators) replace $U$ instead by $M_i\oplus U$ and use the coefficient $P_i v$ for input $v\in N(W_0)$. In other words, if $B(\sigma)=\sum_\nu a_\nu (U_{\nu,0}<\cdots<U_{\nu,k})$, use

$$
 F_i(v,\sigma)=
  \sum_\nu a_\nu\big(P_i v,\, M_i\oplus U_{\nu,0}<\cdots<M_i\oplus U_{\nu,k}\big).
$$

Here $P_i v$ is computed on the global moment space.
It belongs to $N(M_i\oplus U_{\nu,0})$ by part 1 of that lemma. This gives a chain map $F_i$ into the proper ambient $M_i\oplus O$. In a face changing $W_0$, applying $P_i$ after incidence to $W_1$ gives the same element of the global moment space as applying it before.
The smaller coefficient groups inject into that space, so all the boundary identities from $B$ hold. In degree $-1$ use $P_i:N(V)\to N(M_i\oplus O)$, also given by part 1.
This proves that even in degree zero each image cycle is augmented in its own ambient.

**Comparison in the original ambient.** Include each $F_i$ into $V$. On every flag in $B(\sigma)$ take the inclusion prism from $M_i\oplus U$ to $M\oplus U$, with coefficient $P_i v$.
The formula of [prism](1_interval.md#9_flags/1_interval::lem::prism) applies to this flag, and the terms from its boundary match the prisms assigned to the faces of $\sigma$ by the common choice of $B$.
The first-face identity on coefficients is the one just proved. Thus $F_i$ is homotopic to the full-image map using coefficient $P_i v$ included into $M\oplus U$.
At each such full first vertex those coefficients sum to $v$, by the ambient identity of [operators](4_injections.md#9_flags/4_injections::lem::operators) and injectivity.
Summing the prisms compares the sum of the included $F_i$ with $F$. This gives the required proper cycles at the stated cutoff. $\blacksquare$

---

<a id="9_flags/20_moments::thm::fixed_block"></a>`thm::fixed_block` << [def::cutoff](#9_flags/20_moments::def::cutoff), [9_flags/4_injections::def::moment](4_injections.md#9_flags/4_injections::def::moment)

**Theorem (One cutoff in every ordinary ambient).**
For every natural subsystem $N\le\mathcal A$ generated through $u$, the augmented chains $C_{\le R}(V,N)$ are exact through $j\ge-1$ at every $R\ge T_j(D,u)$, uniformly over all paired spaces $V$.

**Proof.**

Generation is precisely the assertion in degree $-1$. Assume the result in degree $j-1$ in every ambient, where $j\ge0$.

**Surjectivity by rank addition.** For a rank addition from $\ell-1$ to $\ell$ the quotient of augmented complexes has zero group in degree $-1$. In degree $i\ge0$ each surviving flag ends in a unique frame $W$ of rank $\ell$.
Removing $W$ gives a flag of degree $i-1$ in $C_{\le\ell-1}(W,N)$, with the empty flag carrying $N(W)$ at $i=0$. The relative boundary has no term deleting $W$ and all other terms are exactly the lower boundary with this augmentation.
The quotient thus has homology in degree $j$ given by the direct sum over $W$ of the lower homologies in degree $j-1$. For $\ell-1\ge T_{j-1}(D,u)$ these vanish. The exact sequence now makes every transition

$$
 H_j(C_{\le R}(V,N))\longrightarrow H_j(C_{\le R'}(V,N)),\qquad
 R'\ge R\ge T_{j-1}(D,u),
$$

surjective.

**Vanishing by ambient induction.** Fix such an $R$ and take $R'=R+\Delta(D,u)$. We show the transition is zero by induction on $\operatorname{rk}V$. If $V$ itself occurs at the larger cutoff, the terminal contraction from [prism](1_interval.md#9_flags/1_interval::lem::prism) proves this.
Otherwise use [proper](#9_flags/20_moments::lem::proper). Each resulting class in a proper ambient comes from that ambient at cutoff $R$ by the surjectivity just proved.
Ambient induction kills it there at $R'$. Thus the induction on ambient rank always starts from the same $R$. All the resulting fillings include into $V$ at $R'$ itself.

Taking $R=T_{j-1}(D,u)$, the map onto homology at $T_j(D,u)$ is both zero and surjective. Surjectivity gives vanishing at all larger cutoffs. This proves the induction. $\blacksquare$

---

<a id="9_flags/20_moments::def::test"></a>`def::test` << [9_flags/4_injections::def::moment](4_injections.md#9_flags/4_injections::def::moment), [9_flags/10_type::def::field_type](10_type.md#9_flags/10_type::def::field_type), [def::cutoff](#9_flags/20_moments::def::cutoff)

**Definition (One equivariant test).**
Use the fixed indexed sources of ranks at most $s$. Let $Y$ be one paired space of rank $r$. Suppose given a $k$-linear $\mathrm{SL}_E(Y)$-equivariant map

$$
 e:\mathcal F(Y)\longrightarrow Q
$$

to a finite semisimple $k[\mathrm{SL}_E(Y)]$-module of pure degree at most $d$. The indices remain fixed. Choose a working rank $a_0\ge0$ and use

$$
 \begin{aligned}
 D&=2d+2,\qquad u=x(D,s),\qquad y=y(D,s),\\
 M&=2D+s+1,\qquad
 b_*=\max\{u,T_0(D,s)\}.
 \end{aligned}
$$

Require $r\ge a_0+M$. At each $X$ of rank at most $a_0$ let $\mathcal K(X)$ be the kernel of the map on $\mathcal F(X)$ obtained by a placement into $Y$ followed by $e$.
This kernel is independent of the placement, since two choices are related by $\mathrm{SL}_E(Y)$ by completing the paired bases and correcting the determinant on an unused axis. These kernels are natural on the working ranks.

---

<a id="9_flags/20_moments::lem::section"></a>`lem::section` << [def::test](#9_flags/20_moments::def::test), [9_flags/3_gram::def::functions](3_gram.md#9_flags/3_gram::def::functions)

**Lemma (Polynomial on a proper frame).**
On any paired $Y_0\le Y$ with $\operatorname{rk}Y-\operatorname{rk}Y_0\ge s$, the value of the test on each index is polynomial of degree at most $2d$ in the prime coordinates of its placement into $Y_0$. In particular the test on $\mathcal F(Y_0)$ factors through $L(Y_0)$.

**Proof.**

On $Q$ the entries of the action of $g\in\mathrm{SL}_E(Y)$ are polynomials of degree at most $d$ in the prime coordinates of $g,g^{-1}$. To see this, extend scalars to $\bar k$.
The module stays semisimple. Indeed for a simple over $k$ the sum of the simple submodules after extension is nonzero and invariant under Frobenius, which permutes the simple submodules since all action matrices were defined over $k$. Its unique reduced echelon basis is Frobenius fixed and hence defined over $k$, so simplicity over $k$ makes that sum the entire module.
The assertion follows by taking sums. On each absolute simple use the pure type hypothesis. Each twisted signed slot acts by entries linear in the prime coordinates of $g$ or $g^{-1}$, since Frobenius is prime-linear.
Taking tensor products gives the degree bound and a subquotient uses fixed linear sections and projections. Existence of the polynomial formulas over $k$ follows by solving the resulting linear interpolation equations over $k$.

For a source of rank $t\le s$ take a fixed paired copy $Z$ off $Y_0$ and write $Y=Z^\perp\oplus Z$ for the paired complementary decomposition. View a placement into $Y_0$ as $(A,B)$ in the complement. With $BA=I_t$, the matrix

$$
 g=
 \begin{pmatrix}I-AB&A\\-B&0\end{pmatrix},
 \qquad
 g^{-1}=
 \begin{pmatrix}I-AB&-A\\B&0\end{pmatrix}
$$

sends the primal basis of $Z$ to the specified columns and its dual basis to the specified rows. These are inverse by multiplication. In fact

$$
 g=
 \begin{pmatrix}I&A\\0&I\end{pmatrix}
 \begin{pmatrix}I&0\\-B&I\end{pmatrix}
 \begin{pmatrix}I&A\\0&I\end{pmatrix},
$$

so $g$ has determinant one. Equivariance computes the test by acting on the value at the fixed copy. Both matrices have prime-coordinate degree at most two. This gives the bound and the factorization by evaluation of the polynomial formulas. $\blacksquare$

---

<a id="9_flags/20_moments::thm::test"></a>`thm::test` << [def::test](#9_flags/20_moments::def::test), [9_flags/4_injections::def::moment](4_injections.md#9_flags/4_injections::def::moment)

**Theorem (Generation for the free test).**
Use the single test of [test](#9_flags/20_moments::def::test).

1. On ranks through $a_0$ the test factors through the moment space $L(X)$, with kernel $K(X)$ there. This kernel is generated on those ranks by its members on subframes of rank at most $u$.
   In every abstract ambient define $\overline K$ as the subsystem of $L$ generated by these same kernels of ranks at most $\min(u,a_0)$. On working ranks one has natural identifications

   $$
    \overline K(X)=K(X),\qquad
    \mathcal F(X)/\mathcal K(X)\simeq Q_0(X),\qquad Q_0=L/\overline K .
   $$

2. For every rank through $a_0$, the free kernel $\mathcal K(X)$ is the sum of the images of $\mathcal K(W)$ for $W\le X$ of ranks at most $b_*$. Both $b_*$ and the testing reserve $M$ are $O(1+d+s)$ independently of the indices, test, field and working rank.

**Proof.**

1. **The moment kernel.** The factorization follows from [section](#9_flags/20_moments::lem::section), and independence of the chosen placement for its kernel follows from that for $\mathcal K$.
   Use induction on the rank of the working frame $X$. At ranks at most $u$ take $X$ itself. Otherwise place $X$ in $Y$ and choose $Y_0\le Y$ containing $X$ with exactly $s+1$ axes off $Y_0$. In $X$ use the block $M_{\mathrm{block}}$ of rank $y=u+1$ with paired complement $O$.
   Since the rank of $O$ is at most $a_0-y$ and $D\ge2$, the testing reserve gives

   $$
     \operatorname{rk}Y_0-\operatorname{rk}O
       \ge r-(s+1)-(a_0-y)
       \ge y+2D.
   $$

   Apply [operators](4_injections.md#9_flags/4_injections::lem::operators) on $X$ with support bound $s$ and with $Y_0$ as the larger space.

   Let $v\in K(X)$. Each $P_i v$ belongs to $L$ on its proper output inside $X$, since $L$ is generated through $s$. After inclusion into $\mathcal A(Y_0)$ it is the signed sum of transforms of $v$ given by the whole-block assertion there.
   These transforms are under $\mathrm{SL}_E(Y_0)$ and extend by identity to $\mathrm{SL}_E(Y)$. Their test values are zero by equivariance. By [section](#9_flags/20_moments::lem::section) the common moment in $L(Y_0)$ has only one test value, hence the proper output has test zero as well.
   Each $P_i v$ is therefore in the kernel at its proper output. Their sum is $v$. Induction stays inside the original $Y$ and proves generation. The subsystem generated from the actual small kernels is natural under all placements by construction.
   It coincides with the actual kernel at every working rank by generation and naturality there, giving the asserted identifications.

2. **Free letters.** First take a free relation with zero moment, in any $X$. Put each letter of the relation at its own paired image frame, of rank at most $s$.
   Its evaluated moment there gives a coefficient at that vertex. With the input weights these make an augmented zero-cycle in $C_{\le T_0(D,s)}(X,L)$. It bounds by [fixed_block](#9_flags/20_moments::thm::fixed_block).
   For each edge of the filling choose a lift of its entry to free letters at the smaller vertex, and transport those very letters to the larger vertex. Subtract the boundary of the lifted edge chain from the free vertex chain.
   Its aggregate in $\mathcal F(X)$ is unchanged, since each lifted edge contributes compatible opposite terms. The new chain has zero moment separately at each vertex.
   This expresses the original relation by moment-zero relations through rank $T_0(D,s)$.

   For an arbitrary relation of the test, its moment is a sum of small kernel elements by part 1. Lift each such element to free letters on its own frame of rank at most $u$ inside $X$.
   These are test relations there. Removing them leaves a zero-moment relation to which the preceding argument applies, with all vertices still inside $X$. The formulas for $u,y,M,T_0(D,s)$ give the claimed size bounds. $\blacksquare$

---

<a id="9_flags/20_moments::cor::ordinary"></a>`cor::ordinary` << [def::test](#9_flags/20_moments::def::test), [def::cutoff](#9_flags/20_moments::def::cutoff), [9_flags/19_lifts::def::source](19_lifts.md#9_flags/19_lifts::def::source), [9_flags/19_lifts::def::reserve](19_lifts.md#9_flags/19_lifts::def::reserve)

**Corollary (Ordinary and decorated rows at one cutoff).**
Use the systems of [test](#9_flags/20_moments::thm::test). For $j\ge0$ take $T=T_j(D,u)=O((j+1)(1+d+s))$. In every abstract paired ambient $V$ the augmented ordinary chains for $L,\overline K,Q_0$ are exact through $j$ at every cutoff at least $T$.

For a genuine relative source on this ambient take $B\ge0$ and

$$
 a_0\ge\max\{B,T\}+g_j,\qquad
 \operatorname{rk}V\ge a_0+e_j .
$$

On the decorated interval of relative ranks $[B,a_0]$ the pullback of the free test quotient along the map forgetting the decoration is exact through $j$ with its augmentation to $Q_0(V)$. In particular its ordinary positive homology through $j$ vanishes on this same interval.

**Proof.**

Both $L$ and $\overline K$ are generated through $u\ge s$. Apply [fixed_block](#9_flags/20_moments::thm::fixed_block) to them. The short exact sequence of their augmented complexes and that of $Q_0$ gives exactness for $Q_0$, using degree $i$ of $L$ and degree $i-1$ of $\overline K$ for degree $i$ of the quotient.

Take as auxiliary ordinary order all frames of ranks at most $T$. Below a fixed decorated frame $X$ the auxiliary flags augment exactly through $j$ to $Q_0(X)$ by the same ordinary result inside $X$.
If $X$ itself occurs it is terminal. For a fixed auxiliary frame $W$, the decorated vertices over frames containing $W$ in the interval form a relative source at $W$ by [retention](19_lifts.md#9_flags/19_lifts::thm::retention), with relative bounds

$$
 \max\{0,B-\operatorname{rk}W\},\qquad a_0-\operatorname{rk}W .
$$

Their difference is $a_0-\max(B,\operatorname{rk}W)\ge g_j$, and the exterior spare is unchanged. Thus [interval](19_lifts.md#9_flags/19_lifts::thm::interval) gives augmented exactness through $j$ with any constant coefficients. For each $W'\le W$ take $Q_0(W')$. Thus an auxiliary flag $W_0<\cdots<W_h$ uses the interval above $W_h$ with coefficient $Q_0(W_0)$.
Apply [mixed_flags](1_interval.md#9_flags/1_interval::cor::mixed_flags) with the common augmentation to $Q_0(V)$. The identification on the working ranks from [test](#9_flags/20_moments::thm::test) proves the conclusion.
The ambient $Q_0(V)$ uses only the generated subsystem, so no test in $V$ beyond the chosen working ranks is required. $\blacksquare$
