---
namespace: 2_alternating/11_anchor
imports:
  - 1_ports.md
  - 4_palette.md
  - 8_neighborhoods.md
  - 9_scalar.md
---

# The relation at a marked vertex

In the dense alternative of [HJ](../references.md#references::ref::HJ) we use the same large fourth moments twice. First fix a center $z$ and prune the triples completing it. This gives a law with controlled one-point and two-point masses, on which we can grow a correspondence.

Pruning can discard vertices, and the center itself is absent from every remaining triple. To cover all original letters we use the **full** four-entry relation with every possible center. Two reads of that relation will suffice once the reached set is large enough.

---

<a id="2_alternating/11_anchor::def::raw"></a>`def::raw` << [2_alternating/9_scalar::def::thresholds](9_scalar.md#2_alternating/9_scalar::def::thresholds), [2_alternating/8_neighborhoods::def::degrees](8_neighborhoods.md#2_alternating/8_neighborhoods::def::degrees)

**Definition (Counts at an anchor).**
In the dense scalar case let $z\in V$ be a center. Write

$$
             d_z(i,j)=|\{k:\mathcal H(z,i,j,k)\}|,\qquad
             M_0=\sum_{i,j} d_z(i,j),\qquad G_0=576bb'.
$$

The value $M_0$ and the number of ordered pairs with $d_z(i,j)>0$ are independent of $z$. Indeed $\mathcal H$ is a union of common palette colors by [quartets](9_scalar.md#2_alternating/9_scalar::lem::quartets), all letters have the same prefix color, and $d_z(i,j)$ is a function of the color of $(z,i,j)$ after the prefix by [pointed](4_palette.md#2_alternating/4_palette::lem::pointed).

---

<a id="2_alternating/11_anchor::lem::prune"></a>`lem::prune` << [def::raw](#2_alternating/11_anchor::def::raw), [2_alternating/4_palette::def::local](4_palette.md#2_alternating/4_palette::def::local)

**Lemma (Pruned law with bounded pair density).**
Either a graph exit applies, or for every $z$ we have

$$
             |\{(i,j):d_z(i,j)>0\}|\ge v^2/(bb').
$$

In the latter case, prescribe a source anchor and try its possible images. At that anchor one can extract a nonempty symmetric relation $\mathcal R$ of ordered triples on some $V_0\subseteq V\setminus\{z\}$. It has at most $J$ completions per pair. Its uniform law $R$ has marginal $\pi$ on $V_0$ with

$$
           \frac1{12v}\le\pi(i)\le\frac{2b}{v},
       \qquad R(i,j,V_0)\le G_0 \pi(i)\pi(j).
$$

Here and below a set in a mass argument denotes a sum over its entries. All choices after pointing are invariant under the prescribed data. Construction costs $q^{O(t+1)}$ work apart from the graph exits.

**Proof.**

1. **The positive pairs.**
   There are $M_0=|\mathcal H|/v>v n_0^{a_0}/2$ triples at each anchor. Thus the mask $d_z>0$ has more than $v n_0^{a_0}/(2J)>vbb'$ ordered pairs, using [sizes](1_ports.md#2_alternating/1_ports::lem::sizes) and the bounds in [quartets](9_scalar.md#2_alternating/9_scalar::lem::quartets). This is a symmetric relation after the center, on distinct entries. There are fewer than $b$ endpoint cells.
   If any directed cell degree lies in $[b',v/b']$, apply [anchor](8_neighborhoods.md#2_alternating/8_neighborhoods::prop::anchor). Otherwise some degree exceeds $v/b'$, since degrees below $b'$ throughout would give total size less than $vbb'$. Its source cell has size greater than $v/b$. This proves the positive pair bound and $M_0\ge v^2/(bb')$.

2. **Deleting excessive pair counts.**
   A mask here is the symmetric relation on the last two entries of $(z,i,j)$ defined by a threshold on $d_z(i,j)$. Both thresholds are common across centers since $M_0$ is independent of $z$. The degree $\sum_j d_z(i,j)$ is constant on each endpoint cell by extension counts and at most $b M_0/v$ since the cell has size greater than $v/b$. The mask

   $$
                          d_z(i,j)>2bb'M_0/v^2
   $$

   therefore has row degrees less than $v/(2b')$. Apply the same graph exit if some directed cell degree is at least $b'$. Otherwise every row of this mask has fewer than $bb'$ entries. Delete all ordered triples having any of their three pairs in this mask. By symmetry the loss is at most $3vbb'J\le M_0/4$.
   For the last inequality use $v\ge12b^2(b')^2J$ from [sizes](1_ports.md#2_alternating/1_ports::lem::sizes) and $\log(J+2)=2^{O(x^4)}$.

3. **Deleting small vertex degrees.**
   On the remaining vertices simultaneously delete all vertices of current degree below $M_0/(12v)$ and all their incident triples. Iterate to stability. Each deleted vertex accounts for fewer than $3M_0/(12v)$ triples at its deletion step, so the additional loss is at most $M_0/4$. Let $V_0$ be the surviving vertices and $\mathcal R$ the remaining triples. At least $M_0/2$ triples survive.
   Dividing the lower and upper vertex degree bounds by $M_0$ and $M_0/2$ respectively gives the marginal inequalities. Each pair now has mass at most $4bb'/v^2$, which is at most $G_0\pi(i)\pi(j)$ by the lower marginal bounds. All support lists are sublists of the original ones. The two masks are prescribed color unions at every center, and the deletions use only the transported counts.
   Each operation can be performed by direct scans. $\blacksquare$

---

<a id="2_alternating/11_anchor::lem::cover"></a>`lem::cover` << [def::raw](#2_alternating/11_anchor::def::raw)

**Lemma (Two reads of the full relation).**
Assume the positive pair bound in [prune](#2_alternating/11_anchor::lem::prune) at every center. Suppose a set of actual letters $S_0\subseteq V$ has size at least $v/W_0$, with $1\le W_0\le2^{O(x^4)}$. One can choose $2^{O(x^4)}$ ordered pairs of letters on the source so the following two reads cover $V$.

1. Start with $S_0$ and the letters of the chosen pairs. Add every completion $i$ in $\mathcal H(y,a,c,i)$ for $y\in S_0$ and $(a,c)$ a chosen pair. Call the resulting set $S_1$.
2. Add every completion of every ordered triple in $S_1^3$ under $\mathcal H$.

The source search is polynomial in $q$, and each address in either read has at most $J$ completions. This is a statement about coverage. Computing the maps on these sets also requires the occurrence tests.

**Proof.**

1. **Mixing and the first read.**
   Define a nonnegative substochastic matrix

   $$
        P_{iy}=v^{-2}\sum_{a,c\in V}
            \frac{\mathbf 1_{\mathcal H(i,a,c,y)}}{d_i(a,c)}
   $$

   with zero summand at zero denominator. In a row one samples $a,c$ uniformly and then a uniform completion if it exists. Thus the common row sum $p$ is the fraction of positive ordered pairs at a center, at least $1/(bb')$. Each entry is a weighted sum of extension counts of the pair $(i,y)$, since both the full relation and the denominator are determined by the color on the four entries.
   Hence $P$ lies in the pair algebra and has column sums $p$ as well. It has zero diagonal and every off-diagonal color occurs more than $v/b$ times in each row, so every entry is at most $b/v$.

   The matrix $D=P-p\mathbf 1\mathbf 1^{\mathsf T}/v$ has zero row and column sums and squared Hilbert–Schmidt norm at most $\sum_{i,y}P_{iy}^2\le b$. By [rank](9_scalar.md#2_alternating/9_scalar::lem::rank), $D D^{\mathsf T}$ has largest eigenvalue at most $2b v^{-1/b}$, also if $D=0$. Thus

   $$
     \sum_i\left(\sum_{y\in S_0}P_{iy}-p|S_0|/v\right)^2
         \le 2b v^{-1/b}|S_0|.
   $$

   Let $E$ consist of the rows with $\sum_{y\in S_0}P_{iy}<p/(2W_0)$. Each has deviation at least $p/(2W_0)$ from $p|S_0|/v$. Therefore

   $$
         |E|\le 8bW_0^2p^{-2}v^{1-1/b}
                 <\epsilon,\qquad \epsilon=\frac{pv}{8(b+2)}.
   $$

   The strict inequality follows from [sizes](1_ports.md#2_alternating/1_ports::lem::sizes), because $(\log v)/b$ dominates $\log(bW_0/p)$.

2. **Choosing pairs.**
   For $i\notin E$, a fraction at least $p/(2W_0)$ of all pairs $(a,c)$ have a completion $y\in S_0$ in row $i$, since a pair contributes at most $v^{-2}$ to $\sum_{y\in S_0}P_{iy}$. By symmetry one can read $i$ at $(y,a,c)$.

   Keep the missing letters, initially $V\setminus S_0$. While more than $2\epsilon$ are missing, at least half lie outside $E$. By averaging, one pair covers at least a fraction $p/(4W_0)$ of the missing letters. Choose a pair covering the greatest number and update the list. By $(1-s)^r\le2^{-sr}$ for $0\le s\le1$, this uses $O(W_0 p^{-1}\log((b+2)/p))$ pairs. The rule only counts actual completions and uses the rational stopping threshold. It requires neither $E$ nor a spectral computation.

3. **The last read.**
   For fixed missing $i$ the summands defining its row, with the factor $v^{-2}$ included, give a mass $p$ on triples $(a,c,y)$. Its first and second marginals are bounded by $1/v$ at each letter, and its last by $b/v$ by the entry bound. The mass outside $S_1^3$ is at most

   $$
                     (b+2)\,2\epsilon/v=p/4 .
   $$

   Thus some triple inside $S_1^3$ gives $i$ as a genuine completion by symmetry. The completion bound in both steps follows from [quartets](9_scalar.md#2_alternating/9_scalar::lem::quartets). $\blacksquare$
