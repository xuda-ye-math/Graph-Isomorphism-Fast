---
namespace: 9_flags/6_names
imports:
  - ../8_chart/10_parents.md
  - ../8_chart/1_frames.md
  - ../8_chart/3_thin.md
  - ../8_chart/4_extensions.md
  - ../8_chart/5_orbits.md
---

# Affine coordinates on genuine subgroups

There are two ways to restrict the lifts of a local action in [HJ](../references.md#references::ref::HJ). We can require the scalar to fix more vectors and covectors. We can also keep the scalar unchanged and require an affine action to fix a specified point. The first operation reduces the dimension of the scalar, while the second can reduce the number of moving factors of a point orbit.

We encode an affine action up to change of origin by a cohomology class. To obtain an actual subgroup one must choose the origin as well. Our aim is to reconstruct a class from compatible restrictions and to track which choices of origin give the required inclusions of subgroups.

Throughout $E=\mathbb F_q$, $q=p^f$, $k=\mathbb F_p$ and $S=\mathrm{SL}_E(V)$. We use the supported scalar of a paired complement<sup>[frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)</sup> as the new $S$ after a restriction.
Write $n_*$ for a common absolute dimension floor for scalar cohomology<sup>[hom_quotient](../8_chart/3_thin.md#8_chart/3_thin::lem::hom_quotient), [scalar_extensions](../8_chart/4_extensions.md#8_chart/4_extensions::lem::scalar_extensions)</sup>, signed simple modules<sup>[signed_maps](../8_chart/3_thin.md#8_chart/3_thin::lem::signed_maps)</sup>, equal-scalar intervals<sup>[equal_interval](../8_chart/10_parents.md#8_chart/10_parents::lem::equal_interval)</sup> and elementary frame geometry. Enlarge it to at least $64$ and leave $16$ spare axes beyond those requirements.
Endpoints of restrictions have dimension at least $n_*$ unless explicitly stated otherwise. In auxiliary comparisons a temporary smaller scalar of dimension at least $n_*-16$ may use this spare. At those dimensions the same scalar cohomology, generation and signed simple calculations remain valid.

---

<a id="9_flags/6_names::def::name"></a>`def::name` << [8_chart/1_frames::def::cover](../8_chart/1_frames.md#8_chart/1_frames::def::cover)

**Definition (Names and origins).**
Write $\pi:F\to S$ for a finite perfect cover with $p$-kernel $P_F$, and $V^+=V$, $V^-=V^\vee$ for the two signed $E$-spaces. A **name** of sign $\epsilon$ is a class in the $E$-space

$$
 N^\epsilon(F)=H^1(F,V^\epsilon).
$$

Use the additive signed space, with scalar action via $\pi$. A representative satisfies
$\lambda(gh)=\lambda(g)+\pi(g)\lambda(h)$.
We quotient by the coboundaries $\delta_b(g)=b-\pi(g)b$. The affine reading of $g$ sends $v$ to $\pi(g)v+\lambda(g)$. Thus an origin $b$ is fixed by a subgroup precisely when the restricted representative there equals $\delta_b$.

Let $N(F)$ denote the pair of name spaces. A signed list $T\le N(F)$ means a pair of $E$-subspaces $T^\epsilon\le N^\epsilon(F)$. Take sums, intersections and kernels separately in the two signs, and add dimensions when a single number is wanted. Its reading space is

$$
 X(T)=\bigoplus_{\epsilon\in\{+,-\}}
          \operatorname{Hom}_E(T^\epsilon,V^\epsilon).
$$

Choose representatives for a basis in each sign and extend linearly. They give a joint cocycle $\lambda_T:F\to X(T)$. An origin $o\in X(T)$ specifies the zero condition $\lambda_T-\delta_o=0$.
We use compatible representatives and origins on all sublists of a given list. Changing a representative by $\delta_b$ corresponds to changing the chosen origin by $b$.

For example, in $V\rtimes S$ the reading $\lambda(a,g)=a$ gives the usual affine action. For this one name, the zero condition at $0$ cuts out the subgroup $\{(0,g):g\in S\}$. At $b$ it cuts out the conjugate $\{(b-gb,g):g\in S\}$. These subgroups are distinct for $b\ne0$ since $V^S=0$.

---

<a id="9_flags/6_names::lem::translations"></a>`lem::translations` << [def::name](#9_flags/6_names::def::name)

**Lemma (Full joint translation image).**
For $\Phi(P)=P^p[P,P]$ one has

$$
 N^\epsilon(F)\simeq\operatorname{Hom}_{k[S]}(P_F/\Phi(P_F),V^\epsilon).
$$

The joint map $g\mapsto(\lambda_T(g),\pi(g))$ is onto $X(T)\rtimes S$. In particular arbitrary origins in this one list are reached by a single element of $P_F$. If a subgroup covers $S$, it can fix at most one origin on each such reading.

**Proof.**

A cocycle restricts to an additive equivariant map on the kernel, unchanged by coboundaries. If that map is zero the cocycle is inflated from $S$ and so is a coboundary by the stable first cohomology vanishing<sup>[hom_quotient](../8_chart/3_thin.md#8_chart/3_thin::lem::hom_quotient)</sup>.
Conversely take such an additive map $u$, a section $s:S\to F$ with $s(1)=1$, and the factor set
$c(g,h)=s(g)s(h)s(gh)^{-1}$. Associativity makes $u(c(g,h))$ a two-cocycle with the indicated action. By [scalar_extensions](../8_chart/4_extensions.md#8_chart/4_extensions::lem::scalar_extensions) it is of the form

$$
 v(g)+g v(h)-v(gh).
$$

For $a,b\in P_F$ the product of $a s(g)$ and $b s(h)$ has kernel coordinate

$$
 a\, \big(s(g)b s(g)^{-1}\big)c(g,h).
$$

Applying $u$ gives $u(a)+g u(b)+v(g)+g v(h)-v(gh)$. Thus $a s(g)\mapsto u(a)+v(g)$ satisfies the cocycle rule, which proves the isomorphism.

The translation image of $P_F$ is an $S$-submodule of the semisimple sum $X(T)$. If proper, a projection of the quotient to a simple gives a nonzero linear combination in one sign vanishing on $P_F$.
Indeed the signed simples have endomorphism ring $E$ and no cross maps<sup>[signed_maps](../8_chart/3_thin.md#8_chart/3_thin::lem::signed_maps)</sup>. The isomorphism just proved contradicts basis independence.
This proves surjectivity. Two fixed origins differ by a scalar-fixed vector, necessarily zero. $\blacksquare$

---

<a id="9_flags/6_names::def::occurrence"></a>`def::occurrence` << [def::name](#9_flags/6_names::def::name), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame), [8_chart/5_orbits::def::grades](../8_chart/5_orbits.md#8_chart/5_orbits::def::grades), [8_chart/3_thin::def::thin](../8_chart/3_thin.md#8_chart/3_thin::def::thin)

**Definition (Occurrences and rank).**
Write $B^\infty$ for the terminal of the derived series, the largest perfect subgroup of $B$. Under a surjection terminals map onto terminals by iteration.

- For a full paired frame $C$ and its complementary scalar $S_C$, **ordinary restriction** gives $F[C]=(\pi^{-1}S_C)^\infty$. A name restricts by restricting the cocycle and projecting to the signed complement.
- For a list $T$ with chosen origin write $F(T,o)$, or $F(T)$ when the origins are understood, for the terminal of its zero condition. A **cut** uses a single nonzero name. An **occurrence** in $F$ is the result of a finite chain of cuts, possibly empty. Over a frame $C$ we start the cuts in $F[C]$.
- For perfect $L\le F$ covering the same scalar use relative elementary grades between $P_F$ and $P_L=P_F\cap L$ with the action of $L$. When these grades are thin, $\mu_F(L)$ is the total multiplicity of moving signed simples. The number for an occurrence over $C$ is computed in $F[C]$.

We call $\mu_F(L)$ the **rank** of an occurrence $L$ in $F$. It counts moving simple summands over $k$, whereas a frame rank counts paired axes over $E$. We order occurrences over a fixed frame by reverse inclusion. A larger element of this order imposes more conditions.

---

<a id="9_flags/6_names::lem::cut"></a>`lem::cut` << [def::name](#9_flags/6_names::def::name), [def::occurrence](#9_flags/6_names::def::occurrence), [8_chart/3_thin::def::thin](../8_chart/3_thin.md#8_chart/3_thin::def::thin)

**Lemma (The exact cost of a cut).**

1. For a joint quotient $F\to X\rtimes S$ from a list with its chosen origins, let $F_Y$ be the terminal of the preimage of $Y\rtimes S$ for $Y\le X$ an $S$-submodule. Put $H=F_0$. Then $F_Y$ covers $Y\rtimes S$ in that quotient, has thin relative grades above $H$, and

   $$
   \mu_{F_Y}(H)=\operatorname{length}_{k[S]}Y,\qquad
   \ker\big(N^\epsilon(F_Y)\to N^\epsilon(H)\big)
      =\operatorname{Hom}_{k[S]}(Y,V^\epsilon).
   $$

   In particular $\ker(N(F)\to N(F(T)))=T$. Imposing the independent names of a list successively gives exactly its simultaneous terminal.

2. A perfect subgroup $L$ covering $S$ is an occurrence in $F$ exactly when its relative grades are thin. Every cut chain to it has length $\mu_F(L)$. In any such interval strict subgroup inclusion increases rank in the reverse order.

3. Suppose $F$ acts on a position $y$ with $F_y$ covering $S$ and thin grades between $P_F$ and $P_y=P_F\cap F_y$. Then $L_y=(F_y)^\infty$ is an occurrence of that same moving count.
   A name vanishes as a class on $L_y$ exactly when its translation map is zero on $P_y$. If the count is positive, there is a nonzero such name. Its affine reading can be centered at $y$, giving an equivariant map of $Fy$ onto the full corresponding affine space.

**Proof.**

1. **Joint quotients.** Center the readings by subtracting the stated coboundaries. Since $S$ is perfect and $[Y,S]=Y$, the image $Y\rtimes S$ is perfect. Surjectivity follows from [translations](#9_flags/6_names::lem::translations) and passage to terminals.
   Let $R$ be the kernel of the joint quotient. This group normalizes $H$ and each $F_Y$, by their characteristic definition in the corresponding preimages. In particular
   $[R,H]\le P_H$. The relative layers from $R\cap F_Y$ down to $P_H$ are static for $H$, and the quotient of $P_{F_Y}$ by $R\cap F_Y$ is exactly $Y$. This computes the moving count by equivariant [refinement](../8_chart/5_orbits.md#8_chart/5_orbits::lem::refinement).
   The argument works because the two endpoints and the intermediate kernel are actual subgroups.

   A name on $F_Y$ restricting to zero on $H$ has a translation map $u$ vanishing on $P_H$. For $r\in R\cap F_Y$ and $h\in H$ we have $hrh^{-1}r^{-1}\in P_H$, hence $\pi(h)u(r)=u(r)$. Since $H$ covers $S$, the restriction of $u$ to $R\cap F_Y$ vanishes.
   Conversely every scalar map from $Y$ gives the indicated cocycle by the affine quotient. This proves the kernel identity by [translations](#9_flags/6_names::lem::translations).
   In particular, on partial zero groups each still independent name has full translation image. Taking consecutive terminals is equivalent to imposing the zeros together, since every perfect subgroup satisfying all the zeros survives every step.

2. **First available cut.** Relative grades are additive over nested perfect groups covering one scalar. To see this, for $L\le J\le F$ insert $P_J$ between $P_F$ and $P_L$, use the constituent filtrations on the two intervals, and compare to the original by [refinement](../8_chart/5_orbits.md#8_chart/5_orbits::lem::refinement).
   The $J$-grades have the same scalar action after restriction to $L$. Thin elementary extensions split by [thin_split](../8_chart/3_thin.md#8_chart/3_thin::lem::thin_split). In particular when the grades are thin,

   $$
     \mu_F(L)=\mu_F(J)+\mu_J(L).
   $$

   Thus thinness on the two shorter intervals suffices and also follows from thinness on the whole. By the first part a cut consumes one moving constituent.

   Conversely suppose $L<F$ has thin relative grades. Write $P=P_F$ and
   $Q=P/(P_L\Phi(P))$. The denominator is normal in $P$ because it contains $\Phi(P)$, and $L$ normalizes it. The quotient is nonzero by the finite $p$-group Frattini property. Indeed $P_L<P$ lies in a maximal subgroup, which is normal of index $p$ and contains $\Phi(P)$. The equality $F=PL$ gives the epimorphism

   $$
     F\longrightarrow Q\rtimes S,\qquad
     a l\longmapsto (\bar a,\pi(l)).
   $$

   Its well-definedness uses $P\cap L=P_L$. The action on $Q$ is the actual conjugation action since $P$ acts trivially there. The elementary quotient $Q$ is thin by refinement and splitting.
   Perfection of $F$ excludes any nonzero trivial quotient. Projection to one signed simple therefore yields a cut retaining $L$. Repeat on its proper zero terminal.
   Finiteness ends the chain at $L$, and additivity gives the asserted strictness and count.

3. **A genuine position.** The group $F_y$ normalizes $L_y$, so $[P_y,L_y]\le P_{L_y}$ and the added grades are fixed. Also $L_y$ covers $S$. Apply part 2. If a name is zero on $L_y$, make its representative zero there by a change of origin. For $a\in P_y$ and $l\in L_y$ the cocycle identity then gives

   $$
     0=\lambda(ala^{-1})=(1-\pi(l))\lambda(a).
   $$

   Thus the translation on $P_y$ is zero. Conversely, vanishing there gives a cocycle on $S$ after restriction to $F_y$. This is a coboundary. When the count is positive the first cut from part 2 gives a nonzero such name.
   Center it so that $\lambda(F_y)=0$. Now $w(gy)=\lambda(g)$ is well defined and equivariant for the affine action. Its image is full by [translations](#9_flags/6_names::lem::translations). $\blacksquare$

---

<a id="9_flags/6_names::lem::ordinary_restriction"></a>`lem::ordinary_restriction` << [def::name](#9_flags/6_names::def::name), [def::occurrence](#9_flags/6_names::def::occurrence)

**Lemma (Ordinary restriction and actual origins).**
Nested ordinary restrictions compose. Restriction of names to $F[C]$ is injective, sends cuts to cuts with the projected origins, and preserves the rank of an occurrence. A perfect group inside $F$ with scalar $S_C$ lies in $F[C]$.

**Proof.**

Terminal maximality gives composition and the final containment. In a one-name affine quotient $V^\epsilon\rtimes S$, the preimage of $S_C$ has terminal image $V_C^\epsilon\rtimes S_C$, where $V_C$ denotes the paired complement.
Indeed the other coordinates are fixed by $S_C$ and all of $V_C^\epsilon$ is spanned by scalar differences. Hence a nonzero name remains nonzero on perfect restriction.

On $F[C]$ the other coordinates of the cocycle give a homomorphism to an additive abelian group, which is zero by perfection. The largest perfect subgroup satisfying a cut with scalar restricted to $S_C$ is consequently both the restricted cut terminal and the cut terminal on $F[C]$ using the projected origin.
Iterate through the cuts and apply [cut](#9_flags/6_names::lem::cut) for the rank. $\blacksquare$

---

<a id="9_flags/6_names::lem::affine"></a>`lem::affine` << [def::name](#9_flags/6_names::def::name), [def::occurrence](#9_flags/6_names::def::occurrence)

**Lemma (Pasting two affine restrictions).**
In a joint quotient with terminals $F_Y$ as in [cut](#9_flags/6_names::lem::cut), let $Y_1+Y_2=X$. Then

$$
 N(F)\ \longrightarrow\
 N(F_{Y_1})\times_{N(F_{Y_1\cap Y_2})} N(F_{Y_2})
$$

is an isomorphism in both signs. In particular two compatible lists of imposed names $A,B$ have the following rule. Two names on $F(A)$ and $F(B)$ agreeing on $F(A+B)$ paste uniquely to $F(A\cap B)$. This assertion costs an absolute scalar dimension floor independent of the number of names.

**Proof.**

**Generating the two sides.** Write $H=F_0$. For a decomposition of $Y$ as a sum of simple submodules $W$, the groups $F_W$ together with $H$ generate $F_Y$. Indeed they generate its full image in $Y\rtimes S$. The residual kernel in $F_Y$ normalizes every one of them, so their join is normal in $F_Y$ with $p$-group quotient. Perfection gives equality.

**Extending the common part.** Fix a sign, and suppose the two classes on $F_{Y_i}$ agree on $F_{Y_1\cap Y_2}$. To reduce to maps on $Y_i$ we need one extension of their common restriction $\lambda$ on $H$ to $F$. If it is zero use zero.
Otherwise choose one representative and one cut $H_0$ of $H$ at that representative. For each simple summand $W$ in either of the two chosen decompositions, put $U=F_W$.
On $U$ restrict the corresponding given class. Its representative can be adjusted by a coboundary to agree exactly on $H$. Cut it there with the same origin and call the result $U_0$.
We have $H_0\le U_0$ by perfection, while $H\not\le U_0$ because the chosen name on $H$ is nonzero. The two chains give

$$
 \mu_U(H_0)=\mu_U(H)+\mu_H(H_0)=2,\qquad
 \mu_{U_0}(H_0)=2-\mu_U(U_0)=1.
$$

Here relative thinness follows along the chain through $H$ and then by refinement on the other chain. The rank-one interval from $H$ to $U$ gives $\langle H,U_0\rangle=U$.
As $W$ varies, the subgroups $U=F_W$ together with $H$ generate $F$ since $Y_1+Y_2=X$. Replacing each $U$ by $U_0$ now shows that $F$ is generated by the immediate perfect overgroups $H,U_0$ of $H_0$ just constructed.
The full relative grades from $F$ to $H_0$ are thin, using first the actual quotient $X$ and the static remainder above $H$, then the single cut in $H$.

Apply the equal-scalar result [equal_interval](../8_chart/10_parents.md#8_chart/10_parents::lem::equal_interval) to this family in the common scalar $S$. The pointed elementary quotient

$$
 Q=P_F/(P_{H_0}\Phi(P_F))
$$

contains the image of $P_H$ as one simple summand. The natural surjection from $P_H/(P_{H_0}\Phi(P_H))$ to this summand is an isomorphism, since the former is nonzero, has no fixed quotient and has at most one moving constituent by the one-cut rank.
The translation of $\lambda$ thus gives a scalar map on this summand. Extend by a scalar-module complement in $Q$. The resulting name on $F$ extends $\lambda$ by [translations](#9_flags/6_names::lem::translations).
Only the equal-scalar conclusion has been used here.

**Pasting the remainders.** Subtract that extension on the two sides. By the restriction-kernel formula in [cut](#9_flags/6_names::lem::cut) the remainders are scalar maps $u_i$ on $Y_i$. They agree on the intersection. Therefore $y_1+y_2\mapsto u_1(y_1)+u_2(y_2)$ gives their unique common extension on $X$.
This proves existence. A name restricting to zero on both sides vanishes on $H$, and the corresponding scalar map on $X$ vanishes on $Y_1+Y_2$. This proves uniqueness.
With actual representatives agreeing on the common terminal, the coboundary adjustment to match the two sides uses the same vector, since the common terminal has no fixed moving vector.

For the final assertion use $X(A+B)$ and the residual directions $Y_A,Y_B$ of readings vanishing on $A,B$ respectively. Their sum consists of all readings vanishing on $A\cap B$, and their intersection vanishes on $A+B$. These equalities follow by choosing bases adapted to the two subspaces in each sign.
Work in the terminal for their sum, using its genuine joint quotient. All indicated smaller terminals are unchanged by maximality among perfect subgroups. $\blacksquare$

---

<a id="9_flags/6_names::lem::kernel_join"></a>`lem::kernel_join` << [def::name](#9_flags/6_names::def::name), [def::occurrence](#9_flags/6_names::def::occurrence), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Lemma (Generating the actual ordinary kernel).**
Assume the ambient scalar $S$ has dimension at least $n_*-16$. For disjoint mutually orthogonal full paired frames $B,C$ whose sum has complementary dimension at least three, let $P=P_F$, $P_B=P_{F[B]}$ and $P_C=P_{F[C]}$. Then

$$
 \langle F[B],F[C]\rangle=F,\qquad P=P_B P_C.
$$

**Proof.**

Both terminals are normalized by $P$. Their images generate $S$ by [join](../8_chart/1_frames.md#8_chart/1_frames::lem::join), so their join is normal with $p$-group quotient, hence all of $F$.
The two kernel subgroups are normal in $P$, and

$$
 [P,F[B]]\le P_B,\qquad [P,F[C]]\le P_C.
$$

Thus $P_B P_C$ is a subgroup normalized by both terminals. Each terminal acts trivially on $P/(P_B P_C)$. As the two terminals generate $F$, this quotient is central in the perfect group $F/(P_B P_C)$, an extension of $S$.
If the kernel is nonzero, factor out an index-$p$ subgroup of this central kernel. This gives a perfect central extension of the **ambient** $S$ by a group of order $p$. It splits by [scalar_extensions](../8_chart/4_extensions.md#8_chart/4_extensions::lem::scalar_extensions), contradicting perfection. $\blacksquare$

---

<a id="9_flags/6_names::lem::ordinary"></a>`lem::ordinary` << [def::name](#9_flags/6_names::def::name), [def::occurrence](#9_flags/6_names::def::occurrence), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Lemma (Pasting disjoint ordinary restrictions).**
For disjoint mutually orthogonal full paired frames $B,C$, the restriction map

$$
 N(F)\ \longrightarrow\
 N(F[B])\times_{N(F[B+C])}N(F[C])
$$

is an isomorphism. It suffices to retain the absolute scalar floor outside $B+C$. For two single axes we may use one axis of that floor's internal spare.

**Proof.**

Injectivity follows from [ordinary_restriction](#9_flags/6_names::lem::ordinary_restriction). We work with the two full frames at once. Let $P=P_F$. Write $V_D$ for the complementary primal space at a full frame $D$, and $P_D=P_{F[D]}$.
We prove the primal case. Interchanging the paired spaces and using the inverse transpose action gives the dual case.

1. **Extending each translation to the full kernel.** Let $f_B,f_C$ be compatible names. Any $a\in P_C$ normalizes $F[B]$ and $F[B+C]$. Conjugating $f_C$ by $a$ does not change its class because the action is inner. More explicitly, on a cocycle $z$ and an inner transporter $a$ one has

   $$
     \pi(a)z(a^{-1}ga)=z(g)+(\pi(g)-1)z(a).
   $$

   Therefore $a f_B$ agrees with $f_B$ on $F[B+C]$, and by injectivity on $F[B]$. The translation $u_B:P_B\to V_B$ is invariant under conjugation by $P_B$ since it is additive. It is also invariant under $P_C$ by the preceding argument. Thus it is invariant under all of $P$ by [kernel_join](#9_flags/6_names::lem::kernel_join).

   For $x\in P$ define a cocycle on $F[B]$ by

   $$
          c_x(a)=u_B(axa^{-1}x^{-1}).
   $$

   Its argument lies in $P_B$ by [kernel_join](#9_flags/6_names::lem::kernel_join). Indeed
   $c_x(ab)=\pi(a)c_x(b)+c_x(a)$ by equivariance of $u_B$. It vanishes on $P_B$ by the $P$-invariance just proved. Thus it descends to $S_B$. Also $c_{xy}=c_x+c_y$ by the same invariance.

   By [hom_quotient](../8_chart/3_thin.md#8_chart/3_thin::lem::hom_quotient) and $V_B^{S_B}=0$ there is a unique $\widetilde u_B(x)\in V_B$ with

   $$
           c_x(a)=(\pi(a)-1)\widetilde u_B(x)
           \qquad(a\in F[B]).
   $$

   Uniqueness gives additivity, agreement with $u_B$ on $P_B$, and equivariance for $F[B]$, since $c_{axa^{-1}}(g)=\pi(a)c_x(a^{-1}ga)$. We therefore have an $S_B$-equivariant $k$-linear map $\widetilde u_B:M=P/\Phi(P)\to V_B$.
   Construct $\widetilde u_C$ the same way. Their projections to $W=V_{B+C}$ agree on the image of $P_{B+C}$ by hypothesis, hence on $M$. Indeed the remaining quotient is $S_{B+C}$-trivial since $[P,F[B+C]]\le P_{B+C}$, and $W$ has no fixed vectors.

2. **Two commuting shears.** Use the primal decomposition $V=B\oplus C\oplus W$, denoting the primal lists by $B,C$. The common $W$ component gives a unique $k$-linear $u:M\to V$ with the two prescribed projections. On $\operatorname{Hom}_k(M,V)$ let $S$ act by $g\cdot u=g u g^{-1}$. Set $\Delta_g=g\cdot u-u$. Then

   $$
      \operatorname{im}\Delta_g\le B\quad(g\in S_B),\qquad
      \operatorname{im}\Delta_h\le C\quad(h\in S_C).
   $$

   Take paired bases and let $g=1+\lambda e_i e_j^\vee$ be an elementary shear of $S_B$, with distinct axes $i,j$ in $C\oplus W$. Take a basis vector $w$ of $W$ different from both, and any $\beta\in B^\vee$, extended by zero on $C\oplus W$. Then $h=1+w\beta$ belongs to $S_C$ and commutes with $g$. On the space of maps this gives

   $$
             (g-1)\Delta_h=(h-1)\Delta_g.
   $$

   The two images lie in $C+Ee_i$ and $B+Ew$ respectively. These subspaces are disjoint, so both sides vanish. The $W$ component on the right at $x\in M$ is $w\beta(\Delta_g(h^{-1}x))$. Varying $x$ and $\beta$ gives $\Delta_g=0$.

   These shears generate $S_B$. Interchanging $B,C$ also gives equivariance for $S_C$. Together the two groups generate $S$ by [kernel_join](#9_flags/6_names::lem::kernel_join). The isomorphism [translations](#9_flags/6_names::lem::translations) now supplies the required class on $F$. $\blacksquare$

---

<a id="9_flags/6_names::lem::mixed"></a>`lem::mixed` << [def::name](#9_flags/6_names::def::name), [def::occurrence](#9_flags/6_names::def::occurrence), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Lemma (Pasting an ordinary restriction and an occurrence).**
For an occurrence $L$ of $F$ and a full frame $B$,

$$
 N(F)\ \longrightarrow\
 N(F[B])\times_{N(L[B])}N(L)
$$

is an isomorphism. If two actual representatives agree on $L[B]$ after projecting the second to the complement, there is a representative on $F$ matching them both with these same coordinate conventions.

**Proof.**

Consider first one axis $B$ and one cut with name $t$ giving $L$. Let $f$ on $F[B]$ and $g$ on $L$ have the stated agreement. Use an element of $L$ to carry $B$ to an orthogonal disjoint axis $C$, possible since $L$ covers $S$.
The transported name $f'$ on $F[C]$ agrees with $g$ on $L[C]$ because $g$ is invariant under inner transport. Thus the restrictions of $f,f'$ differ on $F[B+C]$ by a name vanishing on $L[B+C]$.
By [ordinary_restriction](#9_flags/6_names::lem::ordinary_restriction) and [cut](#9_flags/6_names::lem::cut) this difference is zero or a multiple of the restriction of $t$ in its sign.
Adjust $f'$ by that multiple from the whole group. Only one auxiliary axis beyond $B$ is needed here, within the scalar spare.

The two adjusted names paste by [ordinary](#9_flags/6_names::lem::ordinary). The restriction of the result to $L$ agrees with $g$ on $L[B]$, so equals $g$ by ordinary injectivity.
Uniqueness follows by the same injectivity on $F$. For several ordinary axes and cuts, use the grid of consecutive restrictions and consecutive cuts. Each small square is of the type just proved by [ordinary_restriction](#9_flags/6_names::lem::ordinary_restriction).
Fill the grid from the two given edges, each time pasting two adjacent names with their common further restriction. This proves the assertion for arbitrary finite lengths.

Finally choose a representative on $F$ matching the given one exactly on $L$ by a coboundary. Its difference from the prescribed representative on $F[B]$ is a coboundary vanishing on $L[B]$.
Its defining vector is therefore fixed by the full complementary scalar and equals zero. This proves the assertion on representatives. $\blacksquare$

---

<a id="9_flags/6_names::lem::exchange"></a>`lem::exchange` << [def::name](#9_flags/6_names::def::name), [def::occurrence](#9_flags/6_names::def::occurrence), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Lemma (Commuting independent conditions).**
Let $L$ be an occurrence of $F$. Suppose $R\le N(F)$ restricts injectively to $L$. Fix common origins for this list. Write $F'=F(R)$ and $L'=L(R|_L)$. Then $L'$ is an occurrence in $F'$ of the same relative rank as $L$ in $F$, and

$$
 \begin{aligned}
 L'&=(L\cap F')^\infty,\\
 N(F)&\simeq N(L)\times_{N(L')} N(F'),\\
 \ker(N(F')\to N(L'))&=\operatorname{im}
       \big(\ker(N(F)\to N(L))\to N(F')\big).
 \end{aligned}
$$

One may also take $L$ to be an occurrence in an ordinary restriction $F[C]$ and $R$ a list on $F$ restricting injectively to $L$ after projection off $C$. In this case $L'$ is an occurrence in $F'[C]$ of rank $\mu_{F[C]}(L)$, and the displayed identities hold with ordinary projection in the maps to $N(L)$ and $N(L')$.

**Proof.**

At any parent on a cut path to $L$ the names of $R$ are still independent. The next cut name is independent of them since it vanishes on $L$. Impose these two lists together in the parent's joint quotient.
By [cut](#9_flags/6_names::lem::cut), imposing either first leaves a genuine independent list for the other. The common terminal is the terminal of the intersection, since every perfect subgroup satisfying both sets of zeros lies in both iterated terminals.
This also shows that the corresponding residual cut still has rank one.

By [affine](#9_flags/6_names::lem::affine) the square of the four name spaces is a pullback. Paste these squares down the path. Explicitly, a pair of compatible classes at the final child and the first restricted parent determines data on the last square by restricting the latter class down the whole restricted path.
Paste on that last square, then proceed backward one parent at a time. This proves existence and uniqueness. A class on $F'$ vanishing on $L'$ pastes with zero on $L$, giving the kernel identity.
When there is an initial ordinary restriction, use the two pullbacks

$$
 \begin{aligned}
 N(F)&\simeq N(F[C])\times_{N(F'[C])}N(F'),\\
 N(F[C])&\simeq N(L)\times_{N(L')}N(F'[C]).
 \end{aligned}
$$

The first is [mixed](#9_flags/6_names::lem::mixed) for the occurrence $F'$. The second is the result just proved inside $F[C]$, since [ordinary_restriction](#9_flags/6_names::lem::ordinary_restriction) identifies $F'[C]$ with the terminal for the projected list and origins. Substitution gives the desired pullback and hence the kernel identity. The rank assertion holds inside $F[C]$. Finally a perfect subgroup of $L\cap F'$ lies in $F'[C]$, so the terminal of the intersection is still $L'$. $\blacksquare$
