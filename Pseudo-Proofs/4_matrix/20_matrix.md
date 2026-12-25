---
namespace: 4_matrix/20_matrix
imports:
  - ../1_basics/1_model.md
  - ../1_basics/2_groups.md
  - 14_cells.md
  - 15_detection.md
  - 19_reductions.md
  - 1_parameters.md
  - 2_geometry.md
  - 5_dimension.md
  - 7_objects.md
  - 8_spans.md
---

# Matrix comparison with variable characteristics

The compact reduction of [HJ](../references.md#references::ref::HJ) leads to a group with small matrix actions and a remaining kernel by characteristic. We use the two dimension charges of [CL](../references.md#references::ref::CL) on the fixed original representation.<sup>[charges](5_dimension.md#4_matrix/5_dimension::def::charges)</sup> The first pays for branching over a small layer. The second pays for the number of possible preimages of a single geometric object. It is important that we can use it even when enumerating the whole orbit of that object would be too costly.

---

<a id="4_matrix/20_matrix::thm::strings"></a>`thm::strings` << [4_matrix/1_parameters::def::inputs](1_parameters.md#4_matrix/1_parameters::def::inputs), [1_basics/1_model::def::transport](../1_basics/1_model.md#1_basics/1_model::def::transport)

**Theorem (Matrix string comparison).**
Under the paired matrix input hypotheses, two ordinary strings on $\Omega$ have a complete deterministic comparison in bit time

$$
                        2^{O(M^{\,2-1/256})}(I+2)^{O(1)}
$$

with absolute constants. The answer is on the supplied group, including all kernels. A coset of allowed maps can be used by a single initial identification.

**Proof.**

1. **Search states.** Pass to the joint faithful image on $\Omega$ and the original vector actions, retaining the quotient map and full kernel by [operations](../1_basics/2_groups.md#1_basics/2_groups::thm::operations). The bounds and kernel properties persist by [kernels](1_parameters.md#4_matrix/1_parameters::lem::kernels). It suffices to compute the exact cross-coset or report emptiness, repeating on each side for the full answer.

   A node represents $G c$ in this image and asks which $g\in G$ send the original source translated by $c$ to the original target. A child $G'd\subseteq G$ uses $G',dc$. Solve the original string condition in each child and merge successful cosets by [answer](../1_basics/1_model.md#1_basics/1_model::thm::answer). Only coverage of all solutions is needed, and children may overlap.

2. **Branching.** Use [detect](15_detection.md#4_matrix/15_detection::thm::detect). For a restriction take all right cosets of $G'$ in $G$ as children. Otherwise use the large quotient $\rho:G\twoheadrightarrow Q$ and apply [kernel](19_reductions.md#4_matrix/19_reductions::thm::kernel). An exact answer finishes the node. In the other case use the returned translation $a$ and the necessary vector tables in [target](14_cells.md#4_matrix/14_cells::thm::target). A certified mismatch finishes with emptiness. For the remaining outputs fix the single target object $O$ before considering any preimage and put

   $$
                    G'=\rho^{-1}(\operatorname{Stab}_Q O).
   $$

   For a forced quadratic correspondence take its one proposed source refinement. For an object with parameter $h$ use every proposed source object. For each such $O_{\mathrm s}$ compute

   $$
                  \{x\in Q:x O_{\mathrm s}=O\}
   $$

   by [transporter](7_objects.md#4_matrix/7_objects::thm::transporter). This is within the stated node cost since $E\le Q$. If nonempty choose one representative $x$ and lift it to $\tilde x\in G$. Take $G'\tilde x a$ as a child, including the full kernel.

   To see coverage, let $g\in G$ satisfy the string condition at this node. By [recursive](19_reductions.md#4_matrix/19_reductions::def::recursive), $y=\rho(ga^{-1})$ matches the vector tables. Thus $O_{\mathrm s}=y^{-1}O$ occurs on the list by [target](8_spans.md#4_matrix/8_spans::def::target). The representative for it satisfies $yx^{-1}\in\operatorname{Stab}_Q O$. Consequently $ga^{-1}\tilde x^{-1}\in G'$, as required. No tuple used to find $O_{\mathrm s}$ is imposed in the child. Retesting the string condition removes any extra maps.

3. **Strict descent.** In the quadratic case $E$ contains the full symplectic factor by [elementary](2_geometry.md#4_matrix/2_geometry::lem::elementary). A refinement in these large dimensions has nonzero singular and nonsingular vectors by [split](2_geometry.md#4_matrix/2_geometry::lem::split). Since the symplectic group is transitive on nonzero vectors, its refinement stabilizer is proper.

   The quadratic case has at most one continuation and needs no charge for branching. For an object with parameter $h$, the span of $G'$ lies in $B[O]$ by the target conditions, so [drop](7_objects.md#4_matrix/7_objects::lem::drop) gives a decrease of at least $Mh/(2D)$ in $\Phi$. In the restrictions from [detect](15_detection.md#4_matrix/15_detection::thm::detect) properness was proved there. Thus all nonterminal steps have proper subgroups. Depth is at most $M^3$.

4. **Total cost.** Write $b$ for the number of children actually pursued at a node with at least one child. In any charged restriction the bounds in [detect](15_detection.md#4_matrix/15_detection::thm::detect) and [target](8_spans.md#4_matrix/8_spans::def::target) give one of

   $$
   \begin{aligned}
         \log b&\le (LM/D)(\Psi(G)-\Psi(G')),\\
         \log b&\le 12LDM h/C
                    \le(24LD^2/C)(\Phi(G)-\Phi(G')) .
   \end{aligned}
   $$

   All children of the node use the same subgroup $G'$ because the target object, if any, was fixed before the preimage search. Both charges are nonincreasing even under the intervening restrictions by [decreasing](5_dimension.md#4_matrix/5_dimension::cor::decreasing). They start at most $M$ and $2M^2$, respectively. Along any path the sum of the log branching counts is at most

   $$
                    LM^2/D+48LM^2D^2/C=O(M^{2-1/256})
   $$

   by [slack](1_parameters.md#4_matrix/1_parameters::lem::slack). Give the root unit weight and split each internal node's weight equally among its children. Every leaf receives weight $\prod b^{-1}$ along its path, at least two to the negative of this bound. The leaf weights sum to one. Multiplying the resulting leaf count bound by the depth plus one bounds the number of nodes.

   The cost per node plus per issued child is $2^{O(LMw)}(I+2)^{O(1)}$ by the invoked subroutines. In the proposed-object case even discarded options are bounded by the actual explicit list construction time. Compression on the original faithful actions bounds the input of every node by a fixed polynomial in the initial sizes and $2^{O(LM)}$. The same holds after lifting and merging.

   By [slack](1_parameters.md#4_matrix/1_parameters::lem::slack) this yields the claimed bound. For the bounded range of $M$ before the numerical estimates apply, enumerate the joint faithful image, of log order at most $M^3$, at an absolute constant cost times a polynomial in the supplied sizes. Finally take the full preimage of each homogeneous group and representative on the original input. $\blacksquare$
