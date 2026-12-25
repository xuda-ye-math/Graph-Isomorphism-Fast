# A Faster Deterministic Algorithm for Graph Isomorphism

**Xuda Ye** · Department of Mathematics, Purdue University

[Manuscript (PDF)](main.pdf) · [Project overview](../README.md)

[Theorem 1](main.pdf#page=27) gives a deterministic isomorphism algorithm for two simple undirected graphs. Let $n$ be the larger of their orders and let $K=\lceil\log_2(2n+2)\rceil$. The algorithm returns generators of **both full automorphism groups** on every input. If the graphs are isomorphic it also returns an isomorphism. Its worst-case bit cost satisfies

$$
T(n)\le 2^{C K^2/(\log_2(2+K))^{1/4}}
     = n^{O(\log n/(\log\log n)^{1/4})}
$$

for an absolute constant $C$, with the last expression understood asymptotically. The [proof of Theorem 1](main.pdf#page=812) includes the cost of obtaining the answer on the original vertices.

## Where the fourth root comes from

The [two-point example](main.pdf#page=29) illustrates the rank calculation. For an affine map $y\mapsto gy+t$, fixing $a$ determines $t=(1-g)a$. Fixing $b$ then asks that $g$ fix $b-a$. There is one condition on the translation and one on the linear map. Counting a second loss of translation freedom would charge the same restriction twice.

[Lemma 41.5](main.pdf#page=535) extends this accounting to several restrictions over a common group. [Theorem 41.12](main.pdf#page=542) corrects maps along two chains of subgroups. The same tuple must supply all readings required by a test. A bound for the rank difference inside each interval allows the correction to use fewer successive abelian quotients.

| Step | Bound | Argument |
| --- | --- | --- |
| Logarithm of the multiplier in one block | $O_A(x^{7/2})$ | [Lemma 60.8](main.pdf#page=791) |
| Depth charged to an earlier word with height difference $\Delta$ | $O_A(1+\Delta)$ | [Lemma 29.10](main.pdf#page=384) and [Lemma 60.9](main.pdf#page=792) |
| Logarithm of the length allowance | $O_A(x^4)$ | [Theorem 61.19](main.pdf#page=805) and [Corollary 61.20](main.pdf#page=806) |
| Choice of scale for large $K$ | $x\asymp(\log K)^{1/4}$ | [Section 62.1](main.pdf#page=807) |

The positive height differences along one chain sum to $O_A(\sqrt x)$. This accounts for the extra half power of $x$ between the first and third rows. [Section 62.6](main.pdf#page=812) compares the calculation with the one using every immediate overgroup, which would give $2/9$.

## External inputs

[Appendix B](main.pdf#page=818) specifies the results used from [Ye, Chu and Lin](https://github.com/xuda-ye-math/Graph-Isomorphism/tree/fe51ade3376d0bbd28c91dae0b2f2b1751f22b28/Paper) and the other group-theoretic inputs, including results that depend on the classification of finite simple groups. For tuple colors, [Section B.1](main.pdf#page=818) gives the two inputs a common binary encoding. Proposition 4.15 of Ye, Chu and Lin uses the earlier string algorithm of Hajiaghayi and JafariRaviz, [version 2, Proposition 7.2](https://arxiv.org/pdf/2611.01399v2#page=24).

[Section 1.3](main.pdf#page=27) compares the [explicit $1/6$ bound](https://arxiv.org/abs/2612.39483v1) of Hajiaghayi and JafariRaviz with the independent [result of Chen and Li](https://arxiv.org/abs/2612.35979v2). In the latter paper, [equation (6.3)](https://arxiv.org/pdf/2612.35979v2#page=17) defines the iterated logarithm parameter used in [Section 9.5](https://arxiv.org/pdf/2612.35979v2#page=32). The [proof in Section 10](https://arxiv.org/pdf/2612.35979v2#page=33) gives $2^{o(\log^2 n)}$ for the total cost.

We develop the reductions needed from the [23 December manuscript](https://github.com/mahdi-jfri/GraphIsomorphismSubLog2/blob/92320d89e929aa13325a055c362724855e1d1521/paper/paper.pdf) of Hajiaghayi and JafariRaviz. [Sources and verification](main.pdf#page=824) records the versions and the role of AI in the work. The manuscript has had internal AI reviews. External peer review and formal verification remain open. The author plans a Lean formalization.

## Reading guide

The PDF opens with an example on [seven binary vectors](main.pdf#page=2). The [proof outline](../Pseudo-Proofs/README.md) and its [offline reader](../Pseudo-Proofs/dependencies.html) give a shorter route through the argument. Page ranges below use the printed numbers. The links count the title page as page 1.

| Part | Chapters | Printed pages |
| --- | --- | --- |
| [I · The graph problem and permutation groups](main.pdf#page=26) | 1–6 | 1–75 |
| [II · Large alternating sections](main.pdf#page=101) | 7–13 | 76–151 |
| [III · The comparison on a prescribed action](main.pdf#page=177) | 14–20 | 152–243 |
| [IV · Lifting permutation actions](main.pdf#page=269) | 21–26 | 244–324 |
| [V · Keeping the original permutations](main.pdf#page=350) | 27–30 | 325–372 |
| [VI · The linear comparisons](main.pdf#page=398) | 31–35 | 373–428 |
| [VII · Restrictions of a special linear action](main.pdf#page=454) | 36–41 | 429–517 |
| [VIII · Linear relations on subspaces](main.pdf#page=543) | 42–47 | 518–605 |
| [IX · Extending local prescriptions](main.pdf#page=631) | 48–53 | 606–674 |
| [X · Returning to the action on the equations](main.pdf#page=700) | 54–57 | 675–727 |
| [XI · The order of the comparisons](main.pdf#page=753) | 58–62 | 728–788 |
| [Two calculations of the rank](main.pdf#page=814) · [External theorems](main.pdf#page=818) | A–B | 789–798 |
| [Sources and verification](main.pdf#page=824) · [References](main.pdf#page=825) | | 799–801 |
| [Notation](main.pdf#page=827) · [Algorithms](main.pdf#page=837) · [Subject index](main.pdf#page=845) | | 802–826 |

## Building the paper

The [source](main.tex) is self-contained for typesetting. With pdfLaTeX, BibTeX, TikZ and `latexmk` installed, run the following command in this directory.

```sh
latexmk -pdf -synctex=1 -file-line-error -interaction=nonstopmode -halt-on-error main.tex
```

By default this builds the complete manuscript. In a separate copy of the directory, change `\outlinefalse` to `\outlinetrue` for a compact outline. To read through a chosen chapter, keep `\outlinefalse` and set the value in `\providecommand{\LastChapter}{62}` to a number from 1 to 61. References to later results then give their numbers in the full manuscript.

The [figures](figures) are drawn in TikZ and the [indexes](indexes) are LaTeX files. Comments beginning with `% PP` identify arguments in the accompanying proof outline. That outline uses its own numbering. The title page takes its date from the system clock.
