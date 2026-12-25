---
namespace: 2_alternating/16_decoration
imports:
  - 13_partitions.md
  - 14_exchange.md
  - 15_patterns.md
---

# A partial abelian operation on pairs of sites

Even if all small trees have nearly the same data law, a pair of sites can have several possible outputs. The weighted site argument of [HJ](../references.md#references::ref::HJ) adds one shared position $R$. Each input site $X$ is now accompanied by the predicted subtotal on the two positions $R,X$.

The pair of such enlarged inputs will predict a single enlarged output with high probability. We must also check that the enlarged inputs are nearly independent given $R$, that the output is nearly independent of each input separately, and that the two bracketings of three inputs agree with high probability. The error bounds are averaged over $R$, so a single extra site can be chosen at the end.

---

<a id="2_alternating/16_decoration::def::labels"></a>`def::labels` << [2_alternating/15_patterns::def::pattern](15_patterns.md#2_alternating/15_patterns::def::pattern), [2_alternating/14_exchange::def::coarse](14_exchange.md#2_alternating/14_exchange::def::coarse)

**Definition (An extra position).**
Use a good choice of $A,j$ for all estimates in this module. In a pattern take one position with site label $R$ and up to three other positions, with labels $X_i$. In subset subscripts we use the names of positions even if their realized values coincide. Put

$$
       H_J=(P_J,P_{\{R\}\cup J}),\qquad
       p_R(X,U)=p(X)K(R,X;U),\qquad S_R=\operatorname{supp} p_R
$$

for nonempty sets $J$ of other positions. Thus $H_J$ records the predicted subtotal of $J$ and the one obtained when $R$ is also included. A pair label is valid if it belongs to $S_R$. Write $H_i$ for a singleton decoration, the pair for position $i$. All estimates with $R$ random use $R\sim p$. In particular a bound on joint laws including $R$ gives a mean conditional bound, and does not by itself give a bound for every fixed $R$.

---

<a id="2_alternating/16_decoration::lem::independent"></a>`lem::independent` << [def::labels](#2_alternating/16_decoration::def::labels)

**Lemma (Independent decorated inputs).**
For $1\le d\le3$ the joint law of $R,H_1,\ldots,H_d$ is within $\eta_4$ of the law of $R$ and $d$ independent draws from $p_R$ conditional on $R$.

**Proof.**

1. **Compare a chain of projections.**
   Draw $x_1,\ldots,x_d$ independently from $\mu$ and take $X_i=[x_i]$. Start at $W_0=R$ independent of these points. Let $W_i$ be obtained by the transition $K(W_{i-1},X_i;\cdot)$. For each $i$ let $\pi_{-i}$ denote the projection after adjoining all $x_j$ with $j\ne i$. The empty list gives the identity. Apply [chain](14_exchange.md#2_alternating/14_exchange::lem::chain) with starting site $R$. Retaining $R,x_1,\ldots,x_d$, we obtain the comparison

   $$
               (\pi_{-i} W_d)_{i=1}^d
          \quad\text{with}\quad
               (\pi_{-i} U_i)_{i=1}^d,\qquad
                  U_i\sim K(R,X_i;\cdot),
   $$

   with error at most $2(d-1)\eta_0$. On the right the $U_i$ are independent given the retained inputs.

2. **Decode the projected tuple in a pattern.**
   For the actual pattern add fresh representatives $x_i$ independently given the leaf sites, and write $W$ for its total. The law of the leaves and total differs by at most $\eta_1$ from the chain law by [trees](15_patterns.md#2_alternating/15_patterns::lem::trees), also with these representatives. For each $i$, take the list of possible outputs of $K(R,X_i;\cdot)$.
   Use the decoder of [budget](14_exchange.md#2_alternating/14_exchange::def::budget) from this list, the representatives other than $x_i$ and the projection $\pi_{-i}W$.

   In a tree beginning with $(R,X_i)$ in that order and appending all other leaves successively, its first subtotal has law $p$. That subtotal and its list are independent of the other representatives. Its projection is exactly $\pi_{-i}W$ in this tree. The decoder therefore succeeds with error at most $\eta_0$ by [recover](14_exchange.md#2_alternating/14_exchange::lem::recover).
   On this same tree $P_{\{R,i\}}$ agrees with the actual subtotal except with probability at most $\eta_2$ by [predict](15_patterns.md#2_alternating/15_patterns::lem::predict). The event that these two decoders disagree depends only on the data and appended representatives, so the bound transfers to the actual pattern at additional cost $\eta_1$.

3. **Jointly.**
   In the independent experiment of the first step the same projection decoders return $U_i$ from $\pi_{-i}U_i$ with error at most $\eta_0$ each, by the same list argument. The data for applying all decoders simultaneously consist of $R$, the representatives and their tuple of projections. Replace the pattern projections by the chain projections, then use the first step.
   The total error from these replacements and from all the decoders is at most

   $$
               \eta_1+2(d-1)\eta_0+d(2\eta_0+\eta_2+\eta_1)<\eta_4 .
   $$

   The pairs $(X_i,U_i)$ on the independent side have exactly the desired joint law. $\blacksquare$

---

<a id="2_alternating/16_decoration::def::product"></a>`def::product` << [def::labels](#2_alternating/16_decoration::def::labels)

**Definition (A partial multiplication).**
Use the three-position pattern with labels $R,X,Y$ and write

$$
      U=P_{RX},\quad V'=P_{RY},\quad O=P_{XY},\quad
      W=P_{RXY},\quad H_X=(X,U),\quad H_Y=(Y,V'),\quad H_{XY}=(O,W).
$$

For $a,b\in S_R$ define $F_R(a,b)$ by the unique most probable **valid** value of $H_{XY}$ conditional on $R,H_X=a,H_Y=b$. If the conditioning event is null, there is no valid value of positive probability, or the maximum among valid values is tied, the product is undefined. Use $\bot$ in this case and whenever an operand is invalid.
The operation is commutative, including its domain of definition, by symmetry of the pattern in $X,Y$.

---

<a id="2_alternating/16_decoration::lem::product"></a>`lem::product` << [def::product](#2_alternating/16_decoration::def::product)

**Lemma (The pattern predicts its product).**
Except on probability at most $\eta_5$ in the three-position pattern, $H_X,H_Y,H_{XY}$ are valid and $F_R(H_X,H_Y)=H_{XY}$.

**Proof.**

1. **Predicting $W$.**
   Attach fresh representatives $x,y$ independently given $X,Y$. In the tree beginning with $(R,X)$ and appending $Y$, the projection $\pi_y$ is unchanged at the last step. The decoder for $U$ agrees with the actual first subtotal except on probability $\eta_2$ by [predict](15_patterns.md#2_alternating/15_patterns::lem::predict).
   Since $U$ is computed from the data, the event $U\ne\bot,\ \pi_y U=\pi_y W$ transfers to the pattern with loss at most $\eta_1$ by [trees](15_patterns.md#2_alternating/15_patterns::lem::trees). The analogous assertion holds for $\pi_x V'$.

   In that same tree $W$ has law $p$ conditional on $x,y$, since it starts with an independent $R$ of law $p$ and uses the two stationary transitions. Thus $W$ and its $\pi_x$-fiber list are independent of $y$.
   The decoder from $\pi_x W,\pi_y W$ given $x,y$ has error at most $\eta_0$ by [recover](14_exchange.md#2_alternating/14_exchange::lem::recover), and at most $\eta_0+\eta_1$ in the pattern. Substituting $\pi_x V',\pi_y U$ gives a predictor for $W$ given $R,H_X,H_Y$ with failure at most $2\eta_2+3\eta_1+\eta_0$. The representatives can be sampled from those inputs alone, since they were appended independently given the two sites.
   From a correct $W$ the full pattern data $(R,X,Y,W)$ are available. Apply the deterministic decoder for $XY$ to get $O$. This predicts both coordinates of $H_{XY}$.

2. **Validity and ties.**
   The two decorated inputs are both valid except on probability at most $\eta_4$ by [independent](#2_alternating/16_decoration::lem::independent). For the output use the tree making $(X,Y)$ first and then applying $K(R,\cdot\,;\cdot)$. Its first subtotal has law $p$ independent of $R$, and its pair of subtotal and total has law $p_R$ conditional on $R$.
   By the decoder and data comparisons, the pattern output is invalid on probability at most $\eta_2+\eta_1$.

   Thus a randomized guess from the two inputs and $R$ succeeds with a valid output and valid inputs outside error at most $\eta_4+3\eta_2+4\eta_1+\eta_0$. Conditional on the inputs the best success probability is the highest probability among valid outputs, or zero for invalid inputs. Requiring a unique maximum costs at most a factor two in the error since at a tie each largest probability is at most $1/2$.
   This is less than $\eta_5$. $\blacksquare$

---

<a id="2_alternating/16_decoration::lem::reverse"></a>`lem::reverse` << [def::product](#2_alternating/16_decoration::def::product)

**Lemma (The two input-output pairs).**
Each of $(R,H_X,H_{XY})$ and $(R,H_Y,H_{XY})$ has law within $\eta_5$ of $R$ with two independent $p_R$-draws.

**Proof.**

1. **Reversing while keeping $U$.**
   Compare the original pattern with one having leaves $R,X,W$ and total $Y$, and labels $U'=P_{RX}$ and $O'=P_{RW}$. In both experiments use the same order of displayed data $(R,X,Y,W)$. For the marginal retaining $U$, use the actual tree with first gate $K(R,X;U)$ and last gate $K(Y,U;W)$. Its joint mass is

   $$
         p(R)p(X)K(R,X;U)\,p(Y)K(Y,U;W).
   $$

   By exact interchange of the first and last entries in [transition](13_partitions.md#2_alternating/13_partitions::lem::transition), $p(Y)K(Y,U;W)=p(W)K(W,U;Y)$. This is exactly the reversed tree with the same value at its $RX$ gate.
   Each pattern with this single decoded label differs from its corresponding tree by at most $\eta_1+\eta_2$, by [trees](15_patterns.md#2_alternating/15_patterns::lem::trees) and [predict](15_patterns.md#2_alternating/15_patterns::lem::predict).

2. **Reversing while keeping $O$.**
   With the order of inputs again chosen to use exact interchange, the mass on the old tree is

   $$
     \begin{aligned}
       &p(R)p(X)p(Y)K(Y,X;O)K(O,R;W)\\
       &\qquad =p(R)p(X)p(O)K(O,X;Y)K(O,R;W)\\
       &\qquad =p(R)p(X)p(W)K(W,R;O)K(O,X;Y).
     \end{aligned}
   $$

   The last tree has $O$ at the $RW$ gate. This gives the same marginal bound $2(\eta_1+\eta_2)$ on the data and this label.

3. **The two labels together.**
   In the new pattern write the two labels as $U'=f(d),O'=g(d)$ for $d=(R,X,Y,W)$ in the displayed order. The events $U'\ne f(d)$ and $O'\ne g(d)$ have probability zero. The two bounds on the laws with each single label therefore imply in the old experiment

   $$
        \Pr\{U\ne f(d)\text{ or }O\ne g(d)\}
                            \le 4(\eta_1+\eta_2).
   $$

   Replace them simultaneously by the new functions and compare the data, at cost at most another $2(\eta_1+\eta_2)$. This proves the joint comparison on $R,X,Y,W,U,O$.

   In the reversed experiment $(X,U')$ and $(W,O')$ are independent $p_R$-draws up to joint error $\eta_4$ with $R$, by [independent](#2_alternating/16_decoration::lem::independent). Switching $(W,O')$ to $(O',W)$ in the independent law costs at most $\epsilon_0$ in the mean. Indeed $p(R)p_R(W,O')=p(R)p(W)K(R,W;O')$, and the bound is the permutation estimate in [transition](13_partitions.md#2_alternating/13_partitions::lem::transition).
   Given $R$ the first pair is independent in this comparison. The sum $6(\eta_1+\eta_2)+\eta_4+\epsilon_0$ is less than $\eta_5$. Exchangeability of the original $X,Y$ gives the other assertion. $\blacksquare$

---

<a id="2_alternating/16_decoration::def::errors"></a>`def::errors` << [def::product](#2_alternating/16_decoration::def::product), [2_alternating/14_exchange::def::distance](14_exchange.md#2_alternating/14_exchange::def::distance)

**Definition (Errors of a partial operation).**
For a commutative partial operation $F$ on a finite set of positive law $\nu$, use independent $a,b,c\sim\nu$ and put $z=F(a,b)$, allowing $\bot$. Count the following errors.

- The probability $z=\bot$.
- The two distances of $(a,z)$ and $(b,z)$ from $\nu\otimes\nu$.
- The probability that $F(F(a,b),c)$ and $F(a,F(b,c))$ are not both defined and equal.

---

<a id="2_alternating/16_decoration::prop::orient"></a>`prop::orient` << [def::errors](#2_alternating/16_decoration::def::errors), [def::labels](#2_alternating/16_decoration::def::labels)

**Proposition (A choice of the extra site).**
For some $R$, the sum of the errors of $F_R$ on $S_R$ with law $p_R$ is at most $\eta_6$. One can mark this site by a single actual point of it. All operations after choosing the site use only rational probabilities on bounded trees and are transported by any map respecting the marks.

**Proof.**

1. **Pairs.**
   In the mean over $R$ the first error is at most $\eta_4+\eta_5$ by [independent](#2_alternating/16_decoration::lem::independent) and [product](#2_alternating/16_decoration::lem::product). Each pair distance is at most $\eta_4+2\eta_5$ by the same replacement and [reverse](#2_alternating/16_decoration::lem::reverse).

2. **Three inputs.**
   Take a pattern on $R$ and three other positions. For any two disjoint nonempty subsets $J,J'$ of the three positions, the law of

   $$
                       R,H_J,H_{J'},H_{J\cup J'}
   $$

   differs from the corresponding three-position law by at most $2\eta_3$. Indeed discard any unused position by the marginal part of [graft](15_patterns.md#2_alternating/15_patterns::lem::graft), then apply the block comparison to $\{R\},J,J'$. All needed labels are unions of these blocks. Their totals are independent with law $p$. Thus the indicated product equation, with validity, holds except on error $\eta_5+2\eta_3$.

   Apply this assertion with $(J,J')$ equal to $(1,2),(12,3),(2,3),(1,23)$, using concatenation for union of position names. On their common success event,

   $$
    \begin{aligned}
      F_R(F_R(H_1,H_2),H_3)&=F_R(H_{12},H_3)=H_{123},\\
      F_R(H_1,F_R(H_2,H_3))&=F_R(H_1,H_{23})=H_{123}.
    \end{aligned}
   $$

   The two final labels are the same because each is computed on this one pattern. Hence the fourth error on independent decorated inputs, in the mean over $R$, is at most $\eta_4+4(\eta_5+2\eta_3)$ by the union bound and [independent](#2_alternating/16_decoration::lem::independent).

3. **Choice and computation.**
   The sum of the mean bounds is less than $\eta_6$. Thus some $R$ has the required error bound. The site is nonempty, so an actual point specifies it. Every distribution used in the definitions comes from at most four leaf positions and at most three transition draws at a time. One can enumerate all assignments, average over the bounded tree families, and compare conditional probabilities by integer operations on rationals.
   The products and errors can then be read from the finite tables. These rules use no order on site names. $\blacksquare$
