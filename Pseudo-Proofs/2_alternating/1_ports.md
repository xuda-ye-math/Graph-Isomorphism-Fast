---
namespace: 2_alternating/1_ports
imports:
  - ../1_basics/1_model.md
  - ../1_basics/9_triples.md
---

# Inputs, scales and the remaining comparison

We use the outer reduction of [HJ](../references.md#references::ref::HJ) to compare a coloring under a supplied permutation group. For graphs the addresses to be colored are ordered pairs of vertices. In the recursion the addresses may be longer tuples. The main issue is to reduce the large alternating actions without paying for all permutations of their letters.

Three kinds of progress will matter. We can keep the same question and restrict the group, ask a question on fewer addresses, or start a new comparison with a smaller upper bound on the degrees of alternating sections. In the first case there must be at most one continuation, with a way to restore the full answer. Branching is allowed in the other two cases.

At the boundary of this reduction only one kind of question remains. Its group is supplied on a finite set and is the full automorphism group of specified relations of arity at most seven. Its new colors are unary. The arity bound comes from making a letter of a large alternating action the output of a partial function on two triples of active points.
Two devices preserve this format elsewhere. A long address can be represented by one point with binary links to its entries. And a group acting on a table can stay on the entire table while we test its action on the visible parts, even when some elements act trivially on those parts.

---

<a id="2_alternating/1_ports::def::scale"></a>`def::scale` << [1_basics/1_model::def::scale](../1_basics/1_model.md#1_basics/1_model::def::scale), [1_basics/1_model::def::cuts](../1_basics/1_model.md#1_basics/1_model::def::cuts), [1_basics/9_triples::def::factor](../1_basics/9_triples.md#1_basics/9_triples::def::factor)

**Definition (Outer scale).**
For larger graph order $n\ge2$ keep the original $K=\lceil\log(2n+2)\rceil$, and put $N=4n$ and $K_g=\lceil\log(N+2)\rceil$. Fix an absolute integer $\kappa>\max(\mu_*,12)$ and an absolute integer $a\ge1$. We use the graph speed $x$, an integer power of two, and rational cuts $\delta,\eta$ of order $x^{-3}$ with $\delta\le a\eta$. Their numerators and denominators are polynomial in $x$. Put

$$
 k=aK_g,\qquad Q=\lceil N^\delta\rceil,\qquad B=2^{\lceil x/\delta\rceil}.
$$

All sufficiently large choices of $a$ work, with a threshold independent of the constant multipliers in the cuts. In this reduction first fix the constants in the cuts, the tests and the numerical constructions. Use a fixed positive integer $C_W$ large enough to dominate their finitely many requirements of order $2^{O(x^4)}$, and put $W_*=2^{C_W x^4}$. For a list bound $J$ that can be doubly exponential this requirement concerns $\log(J+2)$. We also include fixed products and powers needed in the estimates. Choose $C_{\rm out}>2C_W+2$ after fixing these constants. Take $x$ sufficiently large with

$$
                      K\ge 2^{C_{\rm out} x^4}.
$$

This lower bound is used only for scale separations. In particular the choice of $C_W$ is independent of $C_{\rm out}$. Bounds $2^{O(x^4)}$ used for such separations below refer to fixed formulas whose constants are chosen in this order. The integer $Q$ is the first alternating degree that calls for a reduction, $B$ is the factor of decrease required on a new alphabet problem, and $k$ is the common padded scale for the final comparisons. None is recalculated from the size of a child.

At a large alternating degree $Q\le q\le N$ set $k_q=\lceil\log(q+2)\rceil$. The lengths of tests and of lists of tests will use

$$
 \begin{aligned}
 r&=1+\lceil8\log N/\log q\rceil, &
 h&=6+\lceil18\log N/\log q\rceil,\\
 m&=\max(2h,h-2+4r), &
 t&=\kappa m .
 \end{aligned}
$$

Both $Q$ and the ceilings in these lengths can be evaluated by comparisons between integer powers. We write $L=\lceil1000\kappa(1+\delta^{-1})\rceil$ for a bound on the number of operands in a pending question. In a local comparison $t$ always denotes the length computed from that comparison's own $q$.

---

<a id="2_alternating/1_ports::lem::sizes"></a>`lem::sizes` << [def::scale](#2_alternating/1_ports::def::scale)

**Lemma (Fixed powers of the original size).**
Uniformly for $Q\le q\le N$ we have

$$
 \begin{gathered}
  k_q\ge\delta\log N,\qquad \log B=O(x^4),\qquad
  t+3\le L,\qquad (t+3) k_q=O(\kappa K_g),\\
  q^{O(t+1)}=N^{O(1)},\qquad
  W_*^2=o(k_q)
 \end{gathered}
$$

as $x$ tends to infinity. The degree exponent in the penultimate bound is absolute when the constant in $O(t+1)$ is absolute. For positive integers $W,J$ with $W\le W_*$ and $\log(J+2)\le W_*$ one has

$$
  (1+W\log q)(J+5)<Q,\quad
  K_g^2=o(Q),\quad W k_q=o(k_q^2/x),\quad q^{W}=2^{o(K^2/x)}.
$$

**Proof.**

The inequality on $B$ and the bound $k_q\ge\delta\log N$ follow from the definitions. We have $1\le\log N/\log q\le1/\delta$. Thus $r\le10\log N/\log q$, $h\le25\log N/\log q$, $m\le65\log N/\log q$. This gives both bounds for $t+3$, and $q^{t+1}\le N^{65\kappa+1}$.
Also $\log N\ge K-1$, so

$$
      \frac{W_*^2}{\delta\log N}
        \le O\left(x^3\,2^{(2C_W-C_{\rm out})x^4}\right)=o(1).
$$

In

$$
      \log((1+W\log q)(J+5))\le O(1)+\log K_g+\log W+\log(J+5)
$$

the right side is $o(\delta\log N)$, since $x^3\log K_g/K_g=o(1)$. The other estimates follow from the same lower bound. $\blacksquare$

---

<a id="2_alternating/1_ports::def::literal"></a>`def::literal` << [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport), [1_basics/1_model::def::sections](../1_basics/1_model.md#1_basics/1_model::def::sections)

**Definition (Literal presentation and cap).**
A **literal presentation** consists of explicit finite sets, with distinguished sorts and relations or fixed colors on tuples from them. We allow a fixed blank outside any displayed list. The allowed group must be the **full** group of all permutations preserving these data. We require its generators as part of the input. For two such presentations with a nonempty allowed coset we also supply one isomorphism of the presentations.
It identifies both sides and all subsequent comparisons can be done on the same sets, with the second query pulled back by this map. The arity of a presentation is the maximum number of operands of a single relation or color.

The **cap** of a group is the largest $d\ge5$ for which $\operatorname{Alt}(d)$ is a section, with cap zero if none occurs. A cap for a coset means the cap of its source group. Counting sections allows us to pass this bound to arbitrary subgroups, including the stabilizers of successful tests.

For a **directed** comparison it suffices to give the empty set on failure, and otherwise a representative and generators of the entire homogeneous source group of solutions. The homogeneous target group then follows by conjugation. A **complete** comparison gives both homogeneous groups even on failure. A directed algorithm gives a complete one by including two independent directed self-comparisons.

---

<a id="2_alternating/1_ports::def::instance"></a>`def::instance` << [def::scale](#2_alternating/1_ports::def::scale), [def::literal](#2_alternating/1_ports::def::literal)

**Definition (Outer question).**
For an outer question designate an **active set** $X$ of at most $N^2$ points of a literal presentation. This invariant set carries a faithful action of the allowed group $G$, of cap at most $N$. The full presentation can have auxiliary points. Every allowed map is determined by its action on $X$, and we give the actual generators and correspondences on the entire presentation. We use arity at most seven for the presentation.

The pending question is to compare fixed colors on an invariant list $\Omega$ of distinct ordered addresses. Preservation of this coloring is the new test. Earlier predicates may already constrain the same addresses or even imply some of their values. Each address consists of a fixed tag and a tuple of at most $L$ points of $X$. A moving qualifier must occur as an operand of the tuple. In particular, for a tag $c$ the address action is

$$
         g(c;x_1,\ldots,x_b)=(c;gx_1,\ldots,gx_b),
             \qquad 0\le b\le L .
$$

The order used to store the addresses has no further significance. There are at most $N^{c_0}$ addresses, for a sufficiently large fixed absolute $c_0$. The task is directed. An empty list asks for the whole current coset.
The initial and newly started questions have presentations of absolute polynomial size in $N$. In bounding later lengths we count any retained additions to those presentations explicitly.

---

<a id="2_alternating/1_ports::def::exits"></a>`def::exits` << [def::scale](#2_alternating/1_ports::def::scale), [def::literal](#2_alternating/1_ports::def::literal)

**Definition (Required comparison at small cap).**
We use the following operation at scale $k=aK_g$, for sufficiently large absolute $a$. On at most $2^k$ points a literal presentation of arity at most seven and total description length at most $2^k$ bits, including the query and generators, is given. The cap of the supplied group is less than $Q$. The query consists of ordinary unary colors on its points, with a blank allowed. Return a complete comparison in $2^{O(K^2/x)}$ bit operations.
On a domain of size $b$, return at most $b^2$ generators for each group. Include this compression in the cost of the request.

Write $G$ for the supplied group. In terms of a group with an action on a quotient, we take that quotient to be trivial. Its kernel is therefore all of $G$, exactly the group defined by the relations. The query domain is the presentation itself, so the identity map decodes its positions. The required alternating bound follows from

$$
               \operatorname{cap}(G)\le Q-1<N^\delta
                   \le 2^{a\eta K_g}=2^{\eta k}.
$$

Neither recognizing a group from arbitrary relations nor comparing queries under a separately specified subgroup is required at this boundary.
