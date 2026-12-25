---
namespace: 8_chart/7_sections
imports:
  - 1_frames.md
  - 3_thin.md
  - 6_radical.md
---

# Extending affine data between pointwise stabilizers

The ordinary-parent comparison in [HJ](../references.md#references::ref::HJ) involves a scalar $T'=T(U',L')$ and two subgroups $T_i=T(U_i,L_i)$ for $i=1,2$, with

$$
 U'=U_1\cap U_2,\qquad L'=L_1\cap L_2.
$$

Use [frame](1_frames.md#8_chart/1_frames::def::frame) on an $F$-space $V$, $F=\mathbb F_q$, $q=p^f$, $k=\mathbb F_p$. Write $X'=U'\cap\ker L'$ and $W'=\ker L'/X'$. The latter is the middle natural module of $T'$, trivial on the radical of $T'$. For $T_i$ write $X_i,W_i$ similarly.

---

<a id="8_chart/7_sections::def::common"></a>`def::common` << [8_chart/1_frames::def::frame](1_frames.md#8_chart/1_frames::def::frame)

**Definition (Common supported group).**
Fix a full frame containing both marks with complementary space $W_*$ of dimension at least $15$, and put $S_*=\operatorname{SL}(W_*)$. Choose the full middle groups $S_i$ and $S'$ through minimal completions inside that frame using [completion](1_frames.md#8_chart/1_frames::lem::completion). The space $W_*$ sits as a paired summand in each of the realized middle spaces. We also use its image in each middle quotient, identified with $W_*$.

The entire setup may be dualized, exchanging the two signed spaces and using the contragredient action. In particular the middle quotient in the dual convention is the dual of the original one, by the perfect pairing of $\ker L'/(U'\cap\ker L')$ with $\ker U'/(L'\cap\ker U')$.

---

<a id="8_chart/7_sections::lem::displacement"></a>`lem::displacement` << [def::common](#8_chart/7_sections::def::common), [8_chart/3_thin::def::cocycle](3_thin.md#8_chart/3_thin::def::cocycle)

**Lemma (All section displacements).**
For $T_0=T(U_0,L_0)\le T'$ with $U'\le U_0$, $L'\le L_0$ and an available common supported group as in [common](#8_chart/7_sections::def::common), every cocycle $T_0\to W'$ has the form

$$
 \delta_a(g)=(ga-a)\bmod X'\qquad (a\in V).
$$

The kernel of $a\mapsto\delta_a$ is $U_0$. With target the dual of $W'$ the corresponding parameters are in $V^\vee$ and the kernel is $L_0$.

**Proof.**

The displayed difference is in $\ker L'$ and satisfies the cocycle law. If $a\notin U_0$, choose $\lambda$ killing $U_0$ with $\lambda(a)=1$. Take $w$ in the common support with $w\ne0$ and $\lambda(w)=0$. Then $1+w\lambda\in T_0$ and the displacement is $w\bmod X'\ne0$. This proves the kernel assertion.

For surjectivity choose a full middle $S_0$ of $T_0$ with realized space $W_0$. On $S_0$ the target is the natural $W_0$ and a static complement. Indeed $\ker L'$ contains $W_0$, and $X'\subseteq U_0$ is in the static part of the ambient space relative to $S_0$.

By [thin_split](3_thin.md#8_chart/3_thin::lem::thin_split) the restriction to $S_0$ is $g\mapsto m-gm$ for some $m\in W'$. Lift $-m$ to $a\in\ker L'$ so that subtracting $\delta_a$ leaves a cocycle $c$ zero on $S_0$.

The residual value on a signed root family of [radical](6_radical.md#8_chart/6_radical::def::radical) is equivariant under $S_0$. On a positive column with nonzero parameter $v\in W_0$, it therefore has form $b v+z$, with $b\in F$ and $z$ in the static complement independent of $v$. This follows from transitivity on nonzero vectors and the fixed space of their stabilizer in [structure](1_frames.md#8_chart/1_frames::lem::structure). On a negative row with nonzero covector parameter, the value is constant in the static space by the same fixed-space description.

For a positive column its action changes any vector of $W'$ by an element of $W_0$. Compare the cocycle on two independent parameters and their sum. In the static projection the equation gives $z=z+z$, hence $z=0$. For a negative row the action fixes the static complement pointwise, since that complement is represented by vectors with zero $W_0$ coordinate. The same comparison kills its constant. Consequently the only remaining values are the coefficients $b$ on individual positive columns.

Choose the vector supported on the corresponding last block of [structure](1_frames.md#8_chart/1_frames::lem::structure) whose coordinate in each such column equals that $b$. Its $\delta$ is zero on $S_0$ and the negative rows and has just the prescribed positive values. These root families and $S_0$ generate $T_0$, proving the formula. Dualization gives the last assertion. $\blacksquare$

---

<a id="8_chart/7_sections::lem::affine_mark"></a>`lem::affine_mark` << [def::common](#8_chart/7_sections::def::common), [8_chart/3_thin::def::cocycle](3_thin.md#8_chart/3_thin::def::cocycle), [8_chart/6_radical::def::radical](6_radical.md#8_chart/6_radical::def::radical)

**Lemma (A mark for an affine displacement).**
Let $T=T(U,L)$ have a full middle $S$ of dimension at least $15$. Suppose an elementary $T$-module $Q$ is thin on $S$, with moving multiplicities $d_+,d_-$ and total $d$. Assume

$$
                   \dim_F V\ge \dim U+\dim L+d+3.
$$

For every cocycle $c:T\to Q$ there are at most $d_+$ additional vectors and $d_-$ additional covectors whose pointwise stabilizer in $T$ lies in the zero set of $c$.

**Proof.**

Put $M=[T,Q]$. The image of $c$ modulo $M$ is a homomorphism into an abelian group and vanishes by perfection of $T$ from [normal_generation](1_frames.md#8_chart/1_frames::lem::normal_generation). By [generated](6_radical.md#8_chart/6_radical::lem::generated), $M$ contains every moving summand, $[T,M]=M$, and $M^S$ is fixed by $T$. The radical acts trivially on $M/M^S$. Thus this quotient is a sum of $d_+$ middle naturals and $d_-$ middle duals, inflated to $T$.

Project $c$ to each summand. Apply [displacement](#8_chart/7_sections::lem::displacement) with the two marks equal, using the full middle as common support. The parameters are one vector of $V$ for each natural and one covector for each dual. On their common pointwise stabilizer inside $T$, the cocycle therefore takes values in $M^S$. This stabilizer is itself a pointwise scalar with at least three middle axes by the dimension hypothesis. It too is perfect, so the remaining homomorphism to $M^S$ is zero. $\blacksquare$

---

<a id="8_chart/7_sections::lem::extend"></a>`lem::extend` << [def::common](#8_chart/7_sections::def::common), [8_chart/3_thin::def::thin](3_thin.md#8_chart/3_thin::def::thin)

**Lemma (A common moving label).**
Let $A$ be a $kT'$-module, and $A_i\le A$ a $T_i$-invariant submodule thin on $S_i$ with at most one moving simple. Suppose there is a nonzero $kS_*$-module homomorphism

$$
 b:W_*\longrightarrow A_1\cap A_2.
$$

Then $b$ extends to an additive $T'$-equivariant map $a:\ker L'\to A$ carrying $\ker L_i$ into $A_i$ for both $i$. If $A^{T'}=0$, the extension factors through an injection $W'\to A$. The assertion also holds in the dual convention.

**Proof.**

For each $i$, the image of $b$ lies in the unique moving simple for $S_i$, necessarily of natural sign by [signed_maps](3_thin.md#8_chart/3_thin::lem::signed_maps) and supported restriction. Identify that simple with $W_i$ so that on $W_*$ the map is the given inclusion. This is possible since the intertwiners on $W_*$ are field scalars and the rest of the restriction is static.

For $0\ne v\in W_*$ the element $b(v)$ is fixed by the stabilizer $(T_i)_v$. Indeed its middle stabilizer fixes it under the identification just made. The positive columns fix the whole moving simple by [cyclic](6_radical.md#8_chart/6_radical::lem::cyclic), and each negative row killing $v$ fixes this vector by the evaluation formula there. The central rectangle acts trivially on this span because two radical differences act as zero. These are all conditions for fixing $v$ by the matrix decomposition of [structure](1_frames.md#8_chart/1_frames::lem::structure).

The two groups $(T_i)_v$ generate $(T')_v$ by [join](1_frames.md#8_chart/1_frames::lem::join) applied after adjoining $v$ on the primal side. We have $(U_1+Fv)\cap(U_2+Fv)=U'+Fv$ since $v$ is outside $U_1+U_2$. The common containing frame can be enlarged by one paired axis for this use of the join lemma. It follows that

$$
 a(gv)=g b(v)\qquad (g\in T')
$$

defines an equivariant map on the orbit and agrees there with $b$ on $W_*\setminus\{0\}$. The orbit is $\ker L'\setminus X'$ by the middle block and the free rectangle from that block into $X'$.

Use a splitting $\ker L'=X'\oplus W'$ with the chosen full middle containing $W_*$. Any two vectors in the orbit with independent middle projections are a common translate of an independent pair in $W_*$. Extend bases with one determinant axis and prescribe the two images in $X'$ by the free rectangle. Consequently $a$ is additive on these pairs, since $b$ is.

First restrict to $W'$. With $a(0)=0$ this is additive also on dependent pairs. For a nonzero dependent pair $w,w'$ take $t$ independent of their line and compare $a(w+(w'+t))$ with $a((w+w')+t)$. The equality includes the cancellation case $w+w'=0$. Next for $x\in X'$ put

$$
 d_x(w)=a(x+w)-a(w)\qquad (0\ne w\in W').
$$

For independent $w,t$, additivity on the orbit gives $d_x(w)=d_x(w+t)=d_x(t)$. Using a spare vector makes this independent of every nonzero choice. Write the common value $d_x$. Applying additivity to $x+w$ and $x'+t$ for independent $w,t$ gives $d_{x+x'}=d_x+d_{x'}$. Setting $a(x)=d_x$ now extends the map additively to the whole space. Since the orbit additively spans, the extension is still equivariant.

The $T_i$-orbit of $v$ is $\ker L_i\setminus X_i$ by the same matrix calculation. Its span is $\ker L_i$, so the images there lie in $A_i$. Finally $X'$ is pointwise fixed, hence killed when $A^{T'}=0$. The induced map on $W'$ is nonzero and injective by simplicity. Apply [common](#8_chart/7_sections::def::common) with the signs exchanged for the dual version. $\blacksquare$
