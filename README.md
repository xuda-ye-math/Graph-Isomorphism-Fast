# A Faster Deterministic Algorithm for Graph Isomorphism

**Xuda Ye** · Purdue University, Mathematics

[Research draft (PDF)](Paper/main.pdf) · [中文](#中文)

## English

[**Theorem 1**](Paper/main.pdf#page=27). Given two simple undirected graphs, let $n$ be the larger vertex count. The deterministic algorithm decides whether the graphs are isomorphic and returns an isomorphism if they are. In either case it returns **generators of both full automorphism groups**. There is no restriction on degree or connectedness.

The worst-case number of bit operations satisfies

$$
T(n) = n^{O(\log n/(\log\log n)^{1/4})}.
$$

The power of $\log\log n$ in the denominator increases from $1/6$ in the bound of Hajiaghayi and JafariRaviz to $1/4$ here. The denominator grows by a factor of $(\log\log n)^{1/12}$.

### Time bounds for general graphs

The table compares deterministic worst-case bounds for the decision problem. Dates refer to the first arXiv submissions. The links point to the versions used here.

| Date | Work | Time bound |
| --- | --- | --- |
| 1 Nov 2026 | [Hajiaghayi and JafariRaviz](https://arxiv.org/abs/2611.01399v2) | $n^{O(\log n)}$ |
| 21 Dec 2026 | [Chen and Li](https://arxiv.org/abs/2612.35979v2) | $2^{o(\log^2 n)} = n^{o(\log n)}$ |
| 23 Dec 2026 | [Hajiaghayi and JafariRaviz](https://arxiv.org/abs/2612.39483v1) | $n^{O(\log n/(\log\log n)^{1/6})}$ |
| This draft | [Ye, Theorem 1](Paper/main.pdf#page=27) | $n^{O(\log n/(\log\log n)^{1/4})}$ |

Chen and Li obtained their result independently of Hajiaghayi and JafariRaviz. The iterated logarithm $\log^{\ast} n$ mentioned in [Hajiaghayi and JafariRaviz’s first footnote](https://arxiv.org/pdf/2612.39483v1#page=1) occurs in several estimates. For example, [Chen and Li’s analysis of large labels](https://arxiv.org/pdf/2612.35979v2#page=32) includes a term $O((\log n)^2/\log^{\ast} n)$ in the exponent. Their [proof of Theorem 1.1](https://arxiv.org/pdf/2612.35979v2#page=33) gives the little-$o$ bound in the table for the whole algorithm. The $1/6$ bound gives a stronger, explicit rate.

### Reading the proof

The [manuscript](Paper/README.md) has 11 parts, 62 chapters, two appendices and three indexes. The [LaTeX source](Paper/main.tex) and the [proof outline](Pseudo-Proofs/README.md) use different numbering.

| Where to start | What to look for |
| --- | --- |
| [Section 1.3](Paper/main.pdf#page=27) | The relation to the earlier algorithms and the results used from them. |
| [The two-point example](Paper/main.pdf#page=29) | Fixing the first point of an affine map determines its translation once the linear part is chosen. Fixing a second point constrains the linear part on one difference vector. |
| [Section 1.6](Paper/main.pdf#page=30) | The calculation that leads to the fourth root. |
| [Lemma 41.5](Paper/main.pdf#page=535) and [Theorem 41.12](Paper/main.pdf#page=542) | The rank count for several restrictions and the correction of maps along two chains of subgroups. |
| [Section 62.1](Paper/main.pdf#page=807) and [proof of Theorem 1](Paper/main.pdf#page=812) | The choice of scale and the cost of recovering the two groups on the original vertices. |

At scale $x$, the [logarithm of the multiplier per block](Paper/main.pdf#page=791) is $O(x^{7/2})$. Along a chain, the [depths charged to earlier lists](Paper/main.pdf#page=792) sum to $O(\sqrt{x})$. Thus the [logarithm of the list length](Paper/main.pdf#page=805) is $O(x^4)$, so one can take $x=\Theta((\log\log n)^{1/4})$. Section 62.6 explains why the same calculation with every immediate overgroup would give $2/9$.

The manuscript develops the reductions it uses from the December paper of Hajiaghayi and JafariRaviz. [Appendix B](Paper/main.pdf#page=818) lists the external inputs, including specific results of [Ye, Chu and Lin](https://github.com/xuda-ye-math/Graph-Isomorphism/tree/fe51ade3376d0bbd28c91dae0b2f2b1751f22b28/Paper). Their Proposition 4.15 uses the November [string isomorphism algorithm](https://arxiv.org/pdf/2611.01399v2#page=24).

The [offline reader](Pseudo-Proofs/dependencies.html) traces the dependencies of the [main theorem](Pseudo-Proofs/13_assembly/3_theorem.md) through the 13 chapters of the outline. Open the HTML file locally after downloading the repository.

### Review and Lean formalization

OpenAI Codex assisted with the arguments, writing and chapter reviews. The [verification statement](Paper/main.pdf#page=824) describes that work. Given the length of the manuscript (851 PDF pages), the author may forgo a full manual review. The draft has not undergone external peer review or formal verification. The author plans to formalize the proof in Lean.

## 中文

[**定理 1**](Paper/main.pdf#page=27)　给定两个简单无向图，令 $n$ 为两图中较大的顶点数。本研究稿给出的确定性算法判定两图是否同构，若同构则给出一份同构。无论判定结果如何，算法都为**两个图的完整自同构群各给出一组生成元**。对最大度和连通性均无限制。

最坏情形下的位运算次数满足

$$
T(n) = n^{O(\log n/(\log\log n)^{1/4})}.
$$

Hajiaghayi 和 JafariRaviz 此前给出的显式界中，指数分母是 $(\log\log n)^{1/6}$。本稿将幂次提高到 $1/4$，分母因此变为原来的 $(\log\log n)^{1/12}$ 倍。

### 一般图同构的复杂度时间线

下表比较一般图同构判定问题的确定性最坏时间上界。日期按 arXiv 首次提交时间排列，链接指向本稿引用的版本。

| 时间 | 工作 | 时间上界 |
| --- | --- | --- |
| 2026 年 11 月 1 日 | [Hajiaghayi 和 JafariRaviz](https://arxiv.org/abs/2611.01399v2) | $n^{O(\log n)}$ |
| 2026 年 12 月 21 日 | [Chen 和 Li](https://arxiv.org/abs/2612.35979v2) | $2^{o(\log^2 n)} = n^{o(\log n)}$ |
| 2026 年 12 月 23 日 | [Hajiaghayi 和 JafariRaviz](https://arxiv.org/abs/2612.39483v1) | $n^{O(\log n/(\log\log n)^{1/6})}$ |
| 本稿 | [Ye，定理 1](Paper/main.pdf#page=27) | $n^{O(\log n/(\log\log n)^{1/4})}$ |

Chen 和 Li 的工作与 Hajiaghayi 和 JafariRaviz 的 12 月论文同期独立完成。[Hajiaghayi 和 JafariRaviz 首页脚注 1](https://arxiv.org/pdf/2612.39483v1#page=1) 提到的迭代对数 $\log^{\ast} n$ 出现在多项估计中。例如，[Chen 和 Li 对大标签的分析](https://arxiv.org/pdf/2612.35979v2#page=32)在指数中给出一项 $O((\log n)^2/\log^{\ast} n)$。他们在[定理 1.1 的证明](https://arxiv.org/pdf/2612.35979v2#page=33)中对整个算法给出表中的小 $o$ 界。Hajiaghayi 和 JafariRaviz 的 $1/6$ 界给出了更强的显式速率。

### 阅读路线

[英文论文](Paper/README.md)分为 11 部、62 章，另有两个附录和三份索引。[LaTeX 源码](Paper/main.tex)和[证明提纲](Pseudo-Proofs/README.md)各自独立编号。

| 阅读入口 | 主要内容 |
| --- | --- |
| [第 1.3 节](Paper/main.pdf#page=27) | 与已有算法的关系，以及哪些结果用于本稿的证明。 |
| [两点算例](Paper/main.pdf#page=29) | 选定仿射映射的线性部分后，固定第一点就确定了平移。固定第二点只给线性部分增加一个关于差向量的约束。 |
| [第 1.6 节](Paper/main.pdf#page=30) | 四次根是如何算出来的。 |
| [引理 41.5](Paper/main.pdf#page=535) 和 [定理 41.12](Paper/main.pdf#page=542) | 同时施加多个限制时如何计秩，以及如何沿两条子群链校正映射。 |
| [第 62.1 节](Paper/main.pdf#page=807) 和 [定理 1 的证明](Paper/main.pdf#page=812) | 如何选取参数，以及如何计入在原顶点集上恢复两个群的代价。 |

在尺度 $x$ 下，[单块乘数的对数](Paper/main.pdf#page=791)为 $O(x^{7/2})$。沿一条链，[计入先前各个列表的深度](Paper/main.pdf#page=792)之和为 $O(\sqrt{x})$。因此，[列表长度的对数](Paper/main.pdf#page=805)为 $O(x^4)$，可以取 $x=\Theta((\log\log n)^{1/4})$。第 62.6 节给出了对照计算。若对所有直接上群做校正，同样的估计给出的幂次是 $2/9$。

正文重建了 Hajiaghayi 和 JafariRaviz 12 月工作中所需的归约。[附录 B](Paper/main.pdf#page=818) 列出外部输入，包括 [Ye、Chu 和 Lin 的论文](https://github.com/xuda-ye-math/Graph-Isomorphism/tree/fe51ade3376d0bbd28c91dae0b2f2b1751f22b28/Paper)中的若干结果。该文命题 4.15 使用了 Hajiaghayi 和 JafariRaviz 11 月的[字符串同构算法](https://arxiv.org/pdf/2611.01399v2#page=24)。

证明提纲分为 13 章。下载仓库后，可在本地打开[离线阅读器](Pseudo-Proofs/dependencies.html)，从[主定理](Pseudo-Proofs/13_assembly/3_theorem.md)沿依赖图逐项回查。

### 审阅与 Lean 形式化

OpenAI Codex 参与了证明推导、写作和分章复核，具体范围见[核验说明](Paper/main.pdf#page=824)。鉴于论文篇幅较长（PDF 共 851 页），作者可能不会逐页人工审读全文。本稿尚未经过外部同行评审或形式化验证。作者计划在后续工作中用 Lean 完成证明的形式化。
