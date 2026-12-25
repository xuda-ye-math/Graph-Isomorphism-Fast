---
namespace: 4_matrix/8_spans
imports:
  - 1_parameters.md
  - 4_cosets.md
  - 7_objects.md
---

# Short tuples and their small extension classes

This part of the compact algorithm of [HJ](../references.md#references::ref::HJ) uses the short-tuple refinement method of [CL](../references.md#references::ref::CL). A target object is useful if fixing it decreases a dimension sum by enough to cover the number of possible preimages. For example, suppose a short tuple has many linearly independent extensions in small color classes. We can propose preimages of the tuple and then of the extensions at much less cost per independent vector than a search over the whole space.

To detect this situation, take the span of all small extension classes in each direction. This span can contain vectors outside the ordinary span of the tuple. We first limit how fast it can grow if no object has yet been found. All statements about stable colors refer to the full refinement, with all additional marks included in each round.

---

<a id="4_matrix/8_spans::def::target"></a>`def::target` << [4_matrix/7_objects::def::setup](7_objects.md#4_matrix/7_objects::def::setup), [4_matrix/7_objects::def::paid](7_objects.md#4_matrix/7_objects::def::paid), [4_matrix/4_cosets::def::tuples](4_cosets.md#4_matrix/4_cosets::def::tuples)

**Definition (Permitted target output).**
Consider two lists of named vector tables of arity at most $\lfloor t_0/10\rfloor$, with the elementary product $E$ failing to preserve the target list. A solution is a simultaneous transporter in $P$. The outputs below are permitted. Only the last alternative can require more than one branch.

- Certify that there is no solution.
- Give one necessary correspondence of quadratic refinements on a single unrefined symplectic direction in characteristic two.
- Choose a target object $O$ and parameter $h$ of [paid](7_objects.md#4_matrix/7_objects::def::paid) and return a list containing $g^{-1}O$ for every solution $g$, with

  $$
                     \log\max(1,\#\text{list})\le 12LDM h/C .
  $$

In the last case the target and parameter are chosen using the target data alone. The same holds for the target refinement when requested. The working time allowed throughout the target computation is $2^{O(L M w)}(I+2)^{O(1)}$ with absolute constants.

---

<a id="4_matrix/8_spans::def::refinement"></a>`def::refinement` << [def::target](#4_matrix/8_spans::def::target)

**Definition (Refining tuple colors).**
Take all ordered tuples of up to $w$ vectors in the union of the named directions, including the empty tuple. The initial colors record the directions, all linear relations in each direction over its named field, all applicable pairings, any specified form values and all input colors on matching tuples.

A direction has a paired direction representing its full prime-field dual by taking the field trace of the pairing. This follows from the nonzero trace map, whose defining polynomial has degree less than the field size, and nondegeneracy. It includes self-pairing.

In each round keep the current color and record all colors on projections with repetitions and reorderings of length at most $w$. For length below $w$ record counts of one-vector extensions by direction and old color. The **cells over** $b$ in direction $i$ are the classes of $x\in X_i$ by the old color of $(b,x)$. Define

$$
   S_b^i=\operatorname{span}_{K_i}
        \bigcup_{\substack{A\text{ a cell over }b\text{ in }X_i\\|A|\le p_i^j}} A,
   \qquad S_b=\bigoplus_i S_b^i,\qquad
   \nu(S_b)=\sum_i\dim_{K_i} S_b^i .
$$

Use the direct sum of additive groups, and apply $\nu$ also to directionwise subspaces and quotients. Record the separate dimensions at $b$ and membership in $S_b^i$ at $(b,x)$.

Other marks are deterministic functions of the old data on one side. They must respect transport by $P$ and renaming of old colors. Any keys involving color names refer to colors occurring on that side, with absent entries read as empty. Use the same rule on both sides. Compress the records by equality on both sides together. Repeat to joint stability of the partitions.

---

<a id="4_matrix/8_spans::lem::stability"></a>`lem::stability` << [def::refinement](#4_matrix/8_spans::def::refinement)

**Lemma (Stable data).**
Every solution transports all the stable records. If any joint color has different counts on the two sides one may report failure. The target partition can be computed on the target alone. At stability, for tuples of length less than $w$, extension to another such tuple can only increase the separate spans, and reordering leaves them unchanged.

The spans contain the entries of the tuple. A prescribed linear combination of entries in a direction has its extension color determined by the tuple color whenever the needed extension fits. Basic refinement is within the working time if each additional round of marks is within that time.

**Proof.**
The initial data and all updates are preserved under any solution, including the entries of maps between color names. On either side each equality of records is tested using just the local partition and the original data. Compression jointly with the other side induces the very same equality relation there, by renaming invariance.

A stable individual partition remains stable since recomputing the data with renamed colors just renames the keys. Thus witness choices restricted to the target may use fixed orders of coordinates and the target partition independently of the source.

Extension and reordering follow by projection of colors. A small cell splits only into small cells, so spans increase. An entry of the tuple is determined by its equality, giving a singleton cell. A prescribed linear combination is the unique extension having its defining linear relation. Counts and the relations in extension colors determine its color.

Each tuple or projection list costs at most a fixed power of $(1+D\,2^{LM})^{O(w)}w^{O(w)}$, including expansion of coefficient choices if desired. The number of strict rounds is at most the number of tuples on both sides. Sorting and integer counts only require polynomial overhead. $\blacksquare$

---

<a id="4_matrix/8_spans::def::slow"></a>`def::slow` << [def::refinement](#4_matrix/8_spans::def::refinement)

**Definition (Bounded spans).**
The bounded-span test requires

$$
           \dim_{K_i} S_b^i\le C |b|\qquad (|b|\le w-10)
$$

in every direction. In particular $S_{\varnothing}=0$ whenever the test passes. At stability write

$$
       D_{b,x}=S_{b,x}/S_b,\qquad
       D_{b,x}^a=S_{b,x}^a/S_b^a
$$

for the increments under adjoining a single entry. A projection to a named direction is used in every such quotient.

---

<a id="4_matrix/8_spans::lem::fast"></a>`lem::fast` << [def::slow](#4_matrix/8_spans::def::slow)

**Lemma (Failure of the test).**
A failure of the bounded-span test at stability yields a permitted target output.

**Proof.**
Assume first the target has a violation of dimension $d$ over $b$ in direction $i$. Choose

$$
             d'=\min(d,Cw)>C|b|,\qquad h=\min(d',\lfloor M/(3D)\rfloor).
$$

Use an ordered list of $d'$ independent vectors from the generating cells. For each source tuple with the color of $b$ list independent entries having the individual extension colors of this target list. Each solution is covered by the inverse image of the witnessing tuple. The number of tuples with prescribed directions is at most $2^{LM|b|}$ and each entry costs at most $2^{Lj}$. Thus

$$
       \log\max(1,\#\text{list})
           \le L(M|b|+jd')\le 2LMd'/C\le 8LDMh/C .
$$

Here $d'\le M$ and $d'\le4Dh$ for large $M$. Listing fits the working time since $jd'\le jCw$. A violation only on the source excludes any solution by [stability](#4_matrix/8_spans::lem::stability). $\blacksquare$

---

<a id="4_matrix/8_spans::lem::probability"></a>`lem::probability` << [def::slow](#4_matrix/8_spans::def::slow)

**Lemma (Probability of a new vector).**
At stability with bounded spans, take $|b|+1\le w-10$ and $v\in X_a\setminus S_b^a$. For a uniform $x$ in any nonempty union of cells over $b$ in one direction,

$$
             \Pr[v\in S_{b,x}^a]\le p_a^{f_a C(|b|+1)-j}.
$$

Whenever $x\in S_b^i$, one has $S_{b,x}=S_b$.

**Proof.**
Take one cell $A$ of $x$ and the cell $B$ of $v$ over $b$. Count pairs $(x,y)\in A\times B$ with $y\in S_{b,x}^a$. Their number for fixed $y$ is constant on $B$. Indeed read the bit at $(b,x,y)$, project to $(b,x)$, and use reordering and extension counts at $(b,y)$.

Each fixed $x$ permits at most $p_a^{f_a C(|b|+1)}$ choices of $y$ by the span bound. Therefore

$$
     \Pr_{x\in A}[v\in S_{b,x}^a]
          \le \frac{p_a^{f_a C(|b|+1)}}{|B|}
          \le p_a^{f_a C(|b|+1)-j}.
$$

Here $|B|>p_a^j$ since $v$ is outside the old span. Average over the cells to get the assertion for unions.

If $x\in S_b^i$, its entire old cell lies there by the bit at $(b,x)$. For $y\in S_{b,x}^a$ every point of the old cell of $y$ has some witness in that cell of $x$. Thus its old cell has size at most

$$
         p_i^{f_i C |b|}p_a^{f_a C(|b|+1)}
                 \le 2^{2LDCw}<p_a^j
$$

by [slack](1_parameters.md#4_matrix/1_parameters::lem::slack). Hence $y$ was already in $S_b^a$. The reverse inclusion follows by [stability](#4_matrix/8_spans::lem::stability). In particular one may exchange lists generating the same linear spans by adjoining and deleting entries whenever the intermediate lengths satisfy the bounds. $\blacksquare$

---

<a id="4_matrix/8_spans::lem::increment"></a>`lem::increment` << [def::slow](#4_matrix/8_spans::def::slow)

**Lemma (Bounded increments).**
At stability with bounded spans and $s=|b|\le w/8$, one has

$$
                              \nu(D_{b,x})\le2DC .
$$

**Proof.**
Choose $s+1$ vectors successively from the cell of $x$ over $b$. Require the individual increments modulo $S_b$ to form a direct sum. For this it suffices to avoid every vector in a single direction of the previously combined span outside $S_b$ in that direction. Sum the bound of [probability](#4_matrix/8_spans::lem::probability) over all such vectors.

The failure probability is at most $D\,2^{-j+O(LDCw)}<1$ by [slack](1_parameters.md#4_matrix/1_parameters::lem::slack). Indeed the sum of earlier increments lies in the span over $b$ and all the earlier points, taken modulo $S_b$. It decomposes by direction, so a nonzero intersection would have a witness in one direction. Only $D$ directions and $2^{O(LDCw)}$ vectors per direction need be avoided.

The individual dimensions of each chosen increment agree with those of $D_{b,x}$ by the records. The combined span has total dimension at most $DC(2s+1)$ by the bounded-span test. Thus $(s+1)\nu(D_{b,x})\le DC(2s+1)$, as required. $\blacksquare$
