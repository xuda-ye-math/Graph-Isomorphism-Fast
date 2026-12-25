---
namespace: 9_flags/18_pairs
imports:
  - ../8_chart/1_frames.md
  - 17_private.md
  - 5_cycles.md
  - 7_witness.md
---

# Width modulo the original stars

This is the pair argument of [HJ](../references.md#references::ref::HJ). The measured group is the entire finite $p$-cover $\pi:G\to S=\mathrm{SL}_E(V)$, where $E=\mathbb F_q$ and $P=\ker\pi$.

The estimate [private_width](17_private.md#9_flags/17_private::thm::private_width) controls coinvariants. We need control before taking coinvariants, in a quotient where rows supported on certain sets of positions vanish. Fixing one extra datum, a pin, will let us project off one such set, its star. The crucial condition is that every remaining position still has lifts covering the scalar **jointly** with the chosen pin. All pins and stars used in the induction are part of the original data.

---

<a id="9_flags/18_pairs::def::coverage"></a>`def::coverage` << [8_chart/1_frames::def::cover](../8_chart/1_frames.md#8_chart/1_frames::def::cover), [9_flags/17_private::def::stationary](17_private.md#9_flags/17_private::def::stationary)

**Definition (Pin and pair coverage).**
Let $I$ be the measured set of positions. There is an equivariant surjection $x:\mathcal X\to I$ from the set of pins. For each pin $\xi$ a star $\mathcal B_\xi\subseteq I$ is specified, with $g\mathcal B_\xi=\mathcal B_{g\xi}$. For each pin $\xi$ require on the measured group

$$
 \pi(G_\xi)=S,\qquad
 \pi(G_\xi\cap G_y)=S\quad
       \text{for all }y\in I\setminus\mathcal B_\xi.
$$

A pin can retain a comparison with its maps and addresses. The group $G_\xi$ preserves $\mathcal B_\xi$ by equivariance. The larger stabilizer $G_{x(\xi)}$ need not preserve it. Repeated stars contribute the same supported subgroup.

---

<a id="9_flags/18_pairs::thm::star_width"></a>`thm::star_width` << [def::coverage](#9_flags/18_pairs::def::coverage), [9_flags/17_private::def::stationary](17_private.md#9_flags/17_private::def::stationary), [9_flags/17_private::def::heredity](17_private.md#9_flags/17_private::def::heredity), [9_flags/5_cycles::def::width](5_cycles.md#9_flags/5_cycles::def::width)

**Theorem (Width of the actual star quotient).**
Suppose $I$ is stationary with count at most $m$, $D\le\bigoplus_{y\in I}R_y$ satisfies the hereditary support bound $a,D_0$, and the pins satisfy coverage. Use $d_m,N_m$ from [private_width](17_private.md#9_flags/17_private::thm::private_width). With $c_p$ the cycle length put

$$
 t=\lfloor a/2\rfloor,\quad c=t+d_m,\quad W_j=1+j c,
 \qquad L_j=\max\{N_m,t+c_p(d_m+1)\}+j c .
$$

When $\dim_E V\ge L_m$, the full $G$-module

$$
  M=D\bigg/\sum_{\xi\in\mathcal X}D[\mathcal B_\xi]
$$

has width at most $W_m$. The width and sufficient ambient dimension are at most

$$
 (2q(m+2))^{O(m+1)}(1+a),\qquad
 (2q(m+2))^{O(m+1)}(1+a+D_0)
$$

respectively. The count $m$ is taken on $I$. There is no count hypothesis on the set $\mathcal X$ of pins.

**Proof.**

1. **A relative induction.** Use a subgroup $H\le G$ covering precisely the current supported scalar $S_H$ of dimension at least $L_j$. Suppose $Y\subseteq Z\subseteq I$ are $H$-invariant, and require the first surjection in $H$ for every original pin over $Y$, the second for each such pin and every position in $Z$ outside its star.
   Each $y\in Y$ is stationary under $H$ by the singleton condition and [stationary_restriction](17_private.md#9_flags/17_private::lem::stationary_restriction). Require the current counts only on $Y$ to be at most $j$. Positions in $Z\setminus Y$ remain available.

   We prove the width bound $W_j$ for every $H$-equivariant quotient $Q$ of $D[Z]$ killing $D[Z\setminus Y]$ and all $D[Z\cap\mathcal B_\xi]$ for pins over $Y$. This includes the request at $H=G$, $Y=Z=I$, $j=m$. If $Y$ is empty the quotient is zero.

2. **Selecting one orbit.** Pass to $F=H^\infty$. For any required stabilizer in $H$, its own terminal lies in $F$ and still surjects to $S_H$ by perfection of that scalar.
   Thus the hypotheses persist. It suffices to test the width in $F$ by [exact](5_cycles.md#9_flags/5_cycles::lem::exact). Write $Y$ as a union of $F$-orbits and filter $Q$ by images of rows supported on $Z\setminus Y$ together with successive initial segments of these orbits.
   At the addition of $Y_i$ let $Z_i=(Z\setminus Y)\cup\bigcup_{l\le i}Y_l$. The increment is a quotient of $D[Z_i]$ killing $D[Z_i\setminus Y_i]$ by the preceding filtration step. It still kills $D[Z_i\cap\mathcal B_\eta]$ for every pin $\eta$ above $Y_i$ by the original quotient condition. Thus it has the required properties with selected set $Y_i$ and allowed set $Z_i$.
   A uniform bound on the increments suffices by the same lemma. Rename this orbit $Y$ and its allowed set $Z$.

   If its count is zero, $F$ fixes the selected positions and acts thinly on their values. Since the quotient kills every row missing $Y$, it is an image of $\operatorname{pr}_Y D[Z]$. It therefore has width at most one. This includes the base case $j=0$.

3. **Using private width before cutting the scalar.** For positive count use [fiber](17_private.md#9_flags/17_private::lem::fiber) on $F$ and $Y$. Write $w$ for the resulting reading, $F^0$ for its origin stabilizer, and $P^0=\ker(\pi|_{F^0})$.
   Choose $y_0$ of reading zero and an original pin $\xi$ above it. The group $F_\xi$ lies in $F^0$ and covers $S_H$. Each position in

   $$
     X= Z\setminus\mathcal B_\xi
   $$

   has stabilizer in $F_\xi$ covering $S_H$ by the pair condition. These positions are stationary for $F_\xi$ with count bounded by the original $m$, by [stationary_restriction](17_private.md#9_flags/17_private::lem::stationary_restriction) applied directly from $G$.

   Put $D_X=\operatorname{pr}_X D[Z]$. The kernel of this projection on $D[Z]$ is $D[Z\cap\mathcal B_\xi]$, killed in $Q$. Hence $D_X$ maps onto $Q$ for the $F_\xi$-action, inducing the scalar surjection

   $$
      (D_X)_{F_\xi\cap P^0}\ \longrightarrow\ Q_{P^0}.
   $$

   Indeed $F_\xi$ still covers the entire current scalar. Its actual kernel is $F_\xi\cap P^0$ since $F_\xi\le F^0$. A representative $d\in D[Z]$ maps to its class in $Q_{P^0}$ independently of the choice of lift from $D_X$, and this map kills all differences under $F_\xi\cap P^0$. The source support conditions on $D_X$ lift by [projection](17_private.md#9_flags/17_private::lem::projection), leaving all entries of $D[Z]$ outside $X$ available.
   Thus [private_width](17_private.md#9_flags/17_private::thm::private_width) gives width at most $d_m$ on $Q_{P^0}$ with no loss of scalar dimension. The two kernels in the surjection can differ.

4. **Aligning the selected readings.** In $F^0$, the $w$-readings transform by the current scalar. The hereditary bound on $D[Z]$ in this subgroup gives generators whose readings on $Y$ each lie in one signed mark of size at most $t$. Only one sign occurs and at least two complementary dimensions remain.
   To any mark $A$ of size at most $t$ attach the image in $Q$ of the rows supported in $Z\setminus Y$ together with those points of $Y$ whose reading lies in the corresponding sign of $A$.
   The resulting subgroups are equivariant under $F^0$ and generate $Q$. Use [alignment](17_private.md#9_flags/17_private::lem::alignment) with size bound $t$ and the basis of the proposed cycle test.
   The rank requirement holds since the current dimension is at least $L_j$. It follows that $Q$ is generated by the images $Q_C$ of $D[Z_C]$ for coordinate frames $C$ with rank at most $c$, where

   $$
      Y_C=\{y\in Y:w(y)\in C^\epsilon\},\qquad
      Z_C=(Z\setminus Y)\cup Y_C .
   $$

   Here $\epsilon$ is the sign of the chosen reading. More explicitly, alignment first gives generation of $Q_{P^0}$ by these images. The sum of the subgroups $Q_C\le Q$ is $P^0$-invariant, so [coinvariants](5_cycles.md#9_flags/5_cycles::lem::coinvariants) gives $Q=\sum_C Q_C$. These are subgroups of the original $Q$.

5. **The same pins give the new pair surjections.** Write $S_C$ for the current scalar off $C$ and put $H_C=F^0\cap\pi^{-1}S_C$. For a pin $\eta$ above $x\in Y_C$ and $s\in S_C$, take the old lift in $F$ fixing $\eta$, or the old joint lift fixing $\eta$ and any specified $y\in Z_C\setminus\mathcal B_\eta$.
   In either case it fixes $x$. Its translation on $w$ is consequently

   $$
      w(x)-s w(x)=0.
   $$

   Both lifts belong to $H_C$, proving the required coverage there without modifying a star. By [fiber](17_private.md#9_flags/17_private::lem::fiber) every retained position of $Y_C$ now has count at most $j-1$.
   The kernel of $H_C$ is the actual $P^0$. Both new sets are $H_C$-invariant. Indeed $w$ transforms linearly in $F^0$ and $S_C$ fixes the chosen axes. The quotient $Q_C$ kills $D[Z_C\setminus Y_C]$ since $Z_C\setminus Y_C=Z\setminus Y$ and kills the rows on each required restricted star since they were killed in $Q$. We have $L_j-c=L_{j-1}$, so induction gives width $W_{j-1}$ in this subgroup.

6. **Applying one simultaneous test.** Use simultaneous lifts in $F^0$ of a family of $W_j+1$ cycles, which suffices by [complements](5_cycles.md#9_flags/5_cycles::lem::complements).
   For each coordinate frame $C$ in the generating sum at most $c$ cycles meet $C$. All the other lifts belong to the same $H_C$, so at least $W_{j-1}+1$ of the commuting differences kill $Q_C$ in product.
   Apply the omitted differences last. Their product with the others kills $Q$ by additivity, regardless of whether the omitted operators preserve the individual $Q_C$.
   This proves the relative induction and hence the theorem. The growth estimates follow by substituting the private bounds in $W_m,L_m$. $\blacksquare$

---

<a id="9_flags/18_pairs::rem::singletons"></a>`rem::singletons` << [def::coverage](#9_flags/18_pairs::def::coverage), [9_flags/17_private::def::stationary](17_private.md#9_flags/17_private::def::stationary), [9_flags/17_private::def::heredity](17_private.md#9_flags/17_private::def::heredity), [9_flags/5_cycles::def::width](5_cycles.md#9_flags/5_cycles::def::width)

**Remark (Why single pins do not suffice).**
Take $E=\mathbb F_2$, $G=V\rtimes\mathrm{SL}_E(V)$ acting on $I=V$, with $P=V$ acting by translations. Use the positions themselves as pins, each with its singleton as star. With $e_y$ denoting a formal basis vector, let

$$
              D=\left\{\sum_{y\in V} a_y e_y:\sum_{y\in V}a_y=0,\quad a_y\in E\right\}.
$$

Each position has count one and its stabilizer covers the scalar. The stabilizer of two different points can cover only scalars fixing their nonzero difference. Every star subgroup of $D$ is zero.

The hereditary support bound holds with $a=4$ and a fixed sufficiently large floor. Indeed $D[Z]$ is generated by $e_y-e_{y'}$ with $y,y'\in Z$. In any subgroup over the supported scalar on a block, choose a minimal lift. On the block this lift has a fixed point by [affine_origin](7_witness.md#9_flags/7_witness::lem::affine_origin) with zero mark. Off the block it acts by translations, which vanish by perfection. Thus it fixes some $b\in V$. In the block, complete the projections of $y-b$ and $y'-b$ to a paired frame of rank at most two. The perfect terminal over the remaining scalar in that lift fixes both points.

For any integer $h\ge1$ choose $h$ disjoint coordinate three-cycles $\tau_i$ in sufficiently large dimension and let $v$ be the sum of the first coordinate vectors in their respective supports. Then

$$
              \left(\prod_{i=1}^h(\tau_i-1)\right)(e_v-e_0)
               =\sum_{J\subseteq\{1,\ldots,h\}}
                   e_{(\prod_{j\in J}\tau_j)v}\ne0.
$$

Indeed the $2^h$ points in the sum are distinct. Thus even at count one, without pair coverage the width of the star quotient can be arbitrarily large.
