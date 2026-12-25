---
namespace: references
imports: []
---

# References and conventions on sources

The first entry records the provenance of the general algorithm. The second entry identifies the principal companion results used as inputs. The third records related work. A tag in one of those projects identifies a statement together with its own hypotheses. Other literature is cited for the specific results indicated.

---

<a id="references::ref::HJ"></a>`ref::HJ`

MohammadTaghi Hajiaghayi and Mahdi JafariRaviz, *Deterministic Graph Isomorphism in $n^{o(\log n)}$ Time*, [source at revision 92320d8](https://github.com/mahdi-jfri/GraphIsomorphismSubLog2/blob/92320d89e929aa13325a055c362724855e1d1521/paper/paper.tex). The reference rate is in Thm. 1.1. The outer algorithm is in Sections 3–9 and Appendices A–M. The field construction is in Appendices N–V. The earlier analysis of inherited equations and the cost of an earlier comparison are in Appendices W–Y. References to that organization indicate where to compare arguments.

---

<a id="references::ref::GI"></a>`ref::GI`

Xuda Ye, Deming Chu and Guang Lin, *Graph Isomorphism at Bounded Maximum Degree is FPT*. We use the project version of December 24, 2026, with [source modules](https://github.com/xuda-ye-math/Graph-Isomorphism/tree/fe51ade3376d0bbd28c91dae0b2f2b1751f22b28/Pseudo-Proofs).

In particular, Chapter 2 of that outline covers presentations and group algorithms, including the outer automorphism bound in 2_groups/2_sections, item <code>lem::outer</code>. The finite field and simple module calculations are in 3_algebra/1_fields, item <code>thm::field_cost</code>.

For polynomial permutation operations see 2_groups/1_presentations, items <code>lem::sift</code>, <code>lem::maps</code>, <code>lem::blocks</code>, and 2_groups/3_services, part 1 of <code>lem::basic</code>. We also use 2_groups/1_presentations, item <code>lem::section</code>, for simple sections. The restrictions in the second and third parts of the services result are separate.

For the kernel of a linear action see the proof of Prop. 4.17 and its cited algorithm of E. M. Luks and T. Miyazaki, [Polynomial-time normalizers](https://dmtcs.episciences.org/articles/531/download#page=14), Lem. 3.16, Problem 16. For the full matrix image on an absolutely irreducible module use Prop. 5.13.

For order estimates and hyperbolic decompositions of classical groups see 3_algebra/3_models, item <code>lem::hyperbolic</code>, and 4_tables/3_chains, first part of the proof of <code>lem::large</code>.

The component dimension inequality in Lem. 22.2 is the unconditional first assertion of 5_positions/15_actions, item <code>lem::tensor</code>, applied to a faithful completely reducible action of a central product over its given finite field.

For the least degree and simultaneous quotient bounds see 2_groups/5_compact, items <code>lem::orbit_product</code> and <code>lem::small_action</code>. The latter uses the bound of three times the binary logarithm of the least proper index on the order of the outer automorphism group.

For binary string transport on an arbitrary permutation group use Prop. 4.15 with $\nu=2$, corresponding to 2_groups/1_presentations, item <code>cor::square_strings</code>. This result uses [the earlier paper by Hajiaghayi and JafariRaviz](https://arxiv.org/abs/2611.01399v2), Prop. 7.2. We take the companion result as given. Coding the tuple colors in fixed bit positions lets us use this statement directly. The more general transport result of Cor. 24.12, whose proof uses the square-root cut in Chapter 12, is unnecessary here. When importing a right action we take the inverse change of convention on groups and on witnesses.

---

<a id="references::ref::GIE"></a>`ref::GIE`

Xuda Ye, Deming Chu and Zhihan Zhang, *Graph Isomorphism with an Excluded Topological Minor*. For comparison see the project version of December 23, 2026, with [source modules](https://github.com/xuda-ye-math/Graph-Isomorphism-Exclude/tree/658f655bf50b59c0182c1b73d475dd431c2e0389/Pseudo-Proofs). In particular, Section 3 of the paper gives the transport of unordered families under restricted groups. See also 1_groups/5_moments, item <code>prop::subsets</code>, for subset families and 3_labels/7_descent, item <code>thm::descent</code>, for labeling cosets. The parameters in those statements bound composition factors or the common labeling domain, respectively.

---

<a id="references::ref::CL"></a>`ref::CL`

Minyu Chen and Guoqiang Li, *Graph Isomorphism in $2^{o(\log^2 n)}$ Time via Common Extensions of Local Bijections*, [arXiv:2612.35979v1](https://arxiv.org/pdf/2612.35979v1). The matrix comparison in Thm. 5.1 and Appendix E, especially E.1–E.8, is stated for a fixed set of primes. Any use with varying primes requires a separate argument.

---

<a id="references::ref::Guralnick_Kantor_2000"></a>`ref::Guralnick_Kantor_2000`

R. M. Guralnick and W. M. Kantor, [Probabilistic generation of finite simple groups](https://pages.uoregon.edu/kantor/PAPERS/gkfinal.pdf), *Journal of Algebra* **234** (2000), 743–792. The corollary on p. 745 gives generating pairs. See [Thm. 2.3, p. 747](https://pages.uoregon.edu/kantor/PAPERS/gkfinal.pdf#page=5) for the fixed point ratio estimate of Liebeck and Saxl.

---

<a id="references::ref::Kantor"></a>`ref::Kantor`

W. M. Kantor, [Sylow's theorem in polynomial time](https://pages.uoregon.edu/kantor/PAPERS/ptimeSylow.pdf), *Journal of Computer and System Sciences* **30** (1985), 359–394. Cor. 3.5 gives deterministic Sylow construction and conjugation. See also [Thms. 9.1–9.3, pp. 369–371](https://pages.uoregon.edu/kantor/PAPERS/ptimeSylow.pdf#page=12) for constructive replacement including the linear version and Convention 9.4.

---

<a id="references::ref::KL"></a>`ref::KL`

W. M. Kantor and E. M. Luks, [Computing in quotient groups](https://pages.uoregon.edu/kantor/PAPERS/quotient.pdf), *STOC* (1990), 524–534. In the catalogue of algorithms on permutation sections see P9(i) for homomorphisms to sections, P10(iii) for the faithful actions of composition factors, P12 for identifying the type of a simple group, P13 for Sylow operations and P14–P16 for normal subgroups. The matrix kernel operation is used through the companion project's group algorithms.

---

<a id="references::ref::Luks_1992"></a>`ref::Luks_1992`

E. M. Luks, [Computing in solvable matrix groups](https://ix.cs.uoregon.edu/~luks/solmatgrp.pdf), *FOCS* (1992), 111–120. Thm. 3.2, parts (2) and (5), and [Section 6.2](https://ix.cs.uoregon.edu/~luks/solmatgrp.pdf#page=9) give membership, stabilizer and the derivation equation with a running time polynomial also in the largest prime divisor of the group order other than the characteristic.

---

<a id="references::ref::Praeger_Saxl"></a>`ref::Praeger_Saxl`

C. E. Praeger and J. Saxl, [Closures of finite primitive permutation groups](https://doi.org/10.1112/blms/24.3.251), *Bulletin of the London Mathematical Society* **24** (1992), 251–258. We use their main result for $k=6$. A finite primitive permutation group and an overgroup preserving every orbit on ordered six-tuples have the same socle.

---

<a id="references::ref::GNS"></a>`ref::GNS`

Martin Grohe, Daniel Neuen and Pascal Schweitzer, [A faster isomorphism test for graphs of small degree](https://arxiv.org/pdf/1802.04659v3), *SIAM Journal on Computing* **52** (2023). We use the numbering of version 3 of the preprint. See Lem. 2.2 for the order bound from the alternating degree, [Thm. 3.2](https://arxiv.org/pdf/1802.04659v3#page=9) for the base-size alternatives in affine type, and [Thm. 3.6](https://arxiv.org/pdf/1802.04659v3#page=10) for the alternatives for primitive actions with simple socle and [Lem. 3.7](https://arxiv.org/pdf/1802.04659v3#page=11) for the stated type II group alternative.

---

<a id="references::ref::Collins"></a>`ref::Collins`

M. J. Collins, [Modular analogues of Jordan's theorem for finite linear groups](https://arxiv.org/abs/0709.3245). Use [Thm. A, p. 2](https://arxiv.org/pdf/0709.3245#page=2) over an algebraically closed field of prime characteristic in dimension at least 71. The uniform bound on the index is $(d+2)!$.

---

<a id="references::ref::GKKL"></a>`ref::GKKL`

R. M. Guralnick, W. M. Kantor, M. Kassabov and A. Lubotzky, [Presentations of finite simple groups: a quantitative approach](https://arxiv.org/abs/math/0602508v2), 2007. The central covers needed here are listed in [Lem. 6.3 on p. 43](https://arxiv.org/pdf/math/0602508v2#page=43), including the restriction of the spin involution in part (7).

---

<a id="references::ref::ClassicalAut"></a>`ref::ClassicalAut`

P. B. Kleidman and M. W. Liebeck, *The Subgroup Structure of the Finite Classical Groups*, London Mathematical Society Lecture Note Series **129**, Cambridge University Press, 1990. See [Section 2.1, pp. 15–16](https://api.pageplace.de/preview/DT0400.9780511892394_A23680360/preview-9780511892394_A23680360.pdf#page=28), Thm. 2.1.4 and display (2.1.14), for automorphisms in the natural models. We use the stable ranks, away from the exceptional graph automorphisms in dimension four in symplectic type and dimension eight in plus orthogonal type.

## Inputs for coefficient comparisons

The motivating problem from [HJ](#references::ref::HJ) is a vector comparison in characteristic $p$. Several groups in this problem come from matrix actions in characteristic $p$ of individually bounded order. We can list any one of them within the time allowance. We need an algorithm for their joint action, since listing all tuples can already exceed that allowance.

We use the cyclic-space and group-change arguments of [GI](#references::ref::GI). We keep the cost of each individual group search separate from its dimension. The names below give the paper locations and the corresponding source tags of [GI](#references::ref::GI). An unqualified module name in the recursion refers to the directory <code>5_positions</code>.

---

<a id="references::ref::Cyclic"></a>`ref::Cyclic`

[GI](#references::ref::GI), Def. 19.1, Lemmas 19.2–19.3 and Prop. 19.12. In <code>9_named</code> use <code>def::named</code>, <code>lem::operations</code> and <code>lem::stack</code> for cyclic-space comparison on joint labels, exact preimages, correcting units and stack conversion. In <code>10_kernels</code> use <code>thm::kernel</code> for descent when the kernel is central modulo a normal $p$-group. We also use the quotient algorithms in Prop. 4.17.

---

<a id="references::ref::Trees"></a>`ref::Trees`

[GI](#references::ref::GI), Defs. 18.1, 20.1, 20.8–20.9 and Prop. 20.12. For movement see <code>5_frames</code>, item <code>def::linear_positions</code>. For log orders and element orders see <code>11_rows</code>, item <code>def::batch</code>. In <code>12_tree</code> see <code>def::tree</code>, <code>def::gap</code> and <code>thm::frame_tree</code> for the restrictions on movement, the comparisons outside the tree and the weighted cost inside it.

---

<a id="references::ref::Changes"></a>`ref::Changes`

[GI](#references::ref::GI), Prop. 5.7, Defs. 21.6 and 22.1, Lemmas 22.4–22.5, Prop. 22.6 and Lem. 22.7. In <code>15_actions</code> see <code>lem::high</code>, <code>lem::split</code> and <code>thm::two</code>, in particular the paired groups and the individual table searches at the end of the proof. The table construction in Prop. 5.7 is <code>3_algebra/3_models</code>, item <code>prop::models</code>. In <code>16_iteration</code> see <code>lem::level</code> for the inherited width, quadratic weight and dimension after a change. Lem. 21.7, in <code>14_passive</code> as <code>lem::sections</code>, gives closure under sections and extensions, and the solvable terminal.

---

<a id="references::ref::Algebras"></a>`ref::Algebras`

[GI](#references::ref::GI), Lem. 5.10, Prop. 5.13, 5.15 and 5.16. Finite semisimple algebras, explicit composition series, absolute simple modules over their commuting fields and deterministic bit costs with the characteristic charged by value.

## Sources for the field chart

The correction problem and its use of free groups come from the field appendices of [HJ](#references::ref::HJ). These entries identify the classical inputs to our proofs. All special linear groups in these entries have their indicated matrix form.

---

<a id="references::ref::Steinberg63"></a>`ref::Steinberg63`

R. Steinberg, [Representations of Algebraic Groups](https://doi.org/10.1017/S0027763000011016), *Nagoya Mathematical Journal* **22** (1963), 33–56. See §§6.1 and 7.4 for tensor products in the rational and finite cases. The type $A_l$ paragraph following §7.6 identifies the finite group $\Gamma_q$ with $\operatorname{SL}_{l+1}(q)$.

---

<a id="references::ref::Steinberg68"></a>`ref::Steinberg68`

R. Steinberg, [Lectures on Chevalley Groups](https://www.math.utah.edu/~ptrapa/math-library/steinberg/steinberg-yale-notes.pdf), Yale University notes (1967–68). See the example following Thm. 9 at the end of §6 for the elementary presentation over a finite field, and §7, Cor. 2 after the presentation of $U_n(R)$, for central closedness when $n\ge 5$.

---

<a id="references::ref::Curtis71"></a>`ref::Curtis71`

E. B. Curtis, [Simplicial Homotopy Theory](https://math.mit.edu/~hrm/palestine/curtis-simplicial-homotopy.pdf), *Advances in Mathematics* **6** (1971), 107–209. See Def. 3.6 and Thm. 3.7 for the Moore complex with first face as differential, Def. 4.1 for the condition on free bases under degeneracies and Thm. 7.2 for connectivity of the lower central series. We only use vanishing through degree $\lfloor\log_2 r\rfloor-1$ for the $r$-th term on a connected free simplicial group.

## Further sources on modules of equations

These references locate the antecedents of arguments developed below.

---

<a id="references::ref::Conca"></a>`ref::Conca`

Aldo Conca, Emanuela De Negri and Elisa Gorla, *Cartwright–Sturmfels ideals associated to graphs and linear spaces*, [arXiv:1705.00575v2](https://arxiv.org/pdf/1705.00575v2), multidegree bound on generators of Cartwright–Sturmfels ideals (p. 7) and the multiview theorem (pp. 20–21). The application uses the bound on the multidegrees of generators for the linear multiview ideal. We give a separate proof of this bound.
