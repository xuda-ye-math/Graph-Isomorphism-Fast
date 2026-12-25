---
namespace: 2_alternating/25_graph
imports:
  - ../1_basics/1_model.md
  - 1_ports.md
  - 24_recursion.md
---

# The original graph comparison

We apply the reduction of [HJ](../references.md#references::ref::HJ) to the two original graphs. The starting group is the full symmetric group on a vertex set. The edge relation is the pending query, so the input requires no generators of the unknown graph automorphism groups.

By [lengths](24_recursion.md#2_alternating/24_recursion::lem::lengths) all auxiliary comparisons eventually require just one kind of external operation. Even in the dense case the operation always starts with a full group given by its relations and generators. The theorem below is conditional on that one operation.

---

<a id="2_alternating/25_graph::thm::graph"></a>`thm::graph` << [1_basics/1_model::def::scale](../1_basics/1_model.md#1_basics/1_model::def::scale), [2_alternating/1_ports::def::scale](1_ports.md#2_alternating/1_ports::def::scale), [2_alternating/1_ports::def::exits](1_ports.md#2_alternating/1_ports::def::exits)

**Theorem (Graph comparison conditional on a single small-cap entrance).**
For two simple graphs with larger order $n\ge2$, take

$$
      K=\lceil\log(2n+2)\rceil,\qquad N=4n,\qquad
      K_g=\lceil\log(N+2)\rceil,\qquad k=aK_g .
$$

Here $a$ is a sufficiently large fixed absolute integer. For sufficiently large dyadic $x$ satisfying $K\ge2^{C_{\rm out} x^4}$ with $C_{\rm out}$ fixed as in [scale](1_ports.md#2_alternating/1_ports::def::scale), use $\eta,\delta\asymp x^{-3}$ as in the outer scale with $\delta\le a\eta$. Assume [exits](1_ports.md#2_alternating/1_ports::def::exits) at this $k$ and $x$.
Then deterministic time $2^{O(K^2/x)}$ suffices to decide isomorphism, return a vertex bijection on success and give generators of both full automorphism groups on either outcome.

The only requests outside the outer reduction, apart from the stated polynomial group operations, have full literal group equal to the relation kernel, trivial quotient, cap below $\lceil N^\delta\rceil$, at most $2^k$ points and bits, arity at most seven and ordinary unary query. In particular the alternating cut at $2^{\eta k}$ holds at every such request.

**Proof.**

For equal orders take the vertices as active points. The literal presentation has no restrictions beyond the vertex sort, and its group is the whole symmetric group, given for example by adjacent transpositions after numbering the vertices. Identify the two sets by any bijection. For a graph $A$ use the list of all ordered vertex pairs with value

$$
       c_A(u,v)=
          \big(\mathbf 1_{u=v},\mathbf 1_{\{u,v\}\in E(A)}\big).
$$

The list is invariant under the allowed group and uses just two coordinates.
The group has cap at most $n$ by the order bound, the active size is at most $N^2$, and the entire question has fixed polynomial size. It satisfies the starting conditions of [outer](24_recursion.md#2_alternating/24_recursion::thm::outer).

For equal orders a vertex bijection $g$ solves the question for graphs $A,A'$ exactly when $c_A(u,v)=c_{A'}(gu,gv)$ for all pairs, so precisely when it is a graph isomorphism. With $A'=A$ the same test defines the entire automorphism group. Apply [outer](24_recursion.md#2_alternating/24_recursion::thm::outer) to get the complete answer. For unequal orders the cross is empty and the homogeneous questions alone use the same original scale and bounds, including the case of a graph with zero vertices. Its automorphism group is trivial.

The size and entrance assertions are [lengths](24_recursion.md#2_alternating/24_recursion::lem::lengths) and [exits](1_ports.md#2_alternating/1_ports::def::exits). For integral degrees, being strictly below $\lceil N^\delta\rceil$ gives degree less than $N^\delta\le 2^{\eta k}$. Finally $K\le K_g\le K+1$, so this common padding is by a fixed factor. $\blacksquare$
