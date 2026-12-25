---
namespace: 4_matrix/13_density
imports:
  - 10_growth.md
  - 12_periods.md
  - 1_parameters.md
  - 8_spans.md
---

# Intermediate cells and quadratic refinements

The compact comparison of [HJ](../references.md#references::ref::HJ) will use two more equivariant constructions in the matrix method of [CL](../references.md#references::ref::CL). One takes a cell of intermediate size to a prime-field subspace, using [periods](12_periods.md#4_matrix/12_periods::lem::periods) after shrinking the cell to control its difference set. The other extracts a single necessary quadratic refinement even when many individual phases qualify. Here it is crucial to record differences between forms across tests. The spectral marks below are made in every refinement round, independently of the progress tests.

---

<a id="4_matrix/13_density::def::spectra"></a>`def::spectra` << [4_matrix/8_spans::def::refinement](8_spans.md#4_matrix/8_spans::def::refinement)

**Definition (Spectral marks).**
For each direction $i$ write $p=p_i$, $K=K_i$, $N=p^{m_i}$. In each round and for every cell $A$ in that direction over $|b|\le t_0/5$ use the following tests on the old data.

- For every prime-field linear functional $\ell$ let $n_c=|\{x\in A:\ell(x)=c\}|$. At $(b,\ell^\sharp)$ mark for the old name of $A$ whether

  $$
                          p\sum_{c\in\mathbb F_p} n_c^2-|A|^2\ge p^{-200J}N^2 .
  $$

  Here $\ell^\sharp$ is the vector in the paired direction representing $\ell$ by trace.
- In an unrefined symplectic direction of characteristic two and for each $\lambda\in K^\times$, take all quadratic refinements $Q$ of the alternating form $B$ for which

  $$
    \left|\mathbb E_{x\in X_i}1_A(x)(-1)^{\operatorname{Tr}_{K/\mathbb F_2}(\lambda Q(x))}\right|
                        \ge 2^{-100J}.
  $$

  Mark existence at $b$ with the name of $A$ and $\lambda$.
  For two such tests in one direction, including a test paired with itself, use the ordered split of $(b,b')$ and both old cell names and multipliers. At $(b,b',v)$ mark membership in the set of differences $v$ of qualifying refinements, defined by $Q-Q'=B(v,-)^2$.

An outside cell in direction $i$ over $b$ means a cell disjoint from $S_b^i$. At stability a cell is either outside or contained in the span, by the recorded membership.

---

<a id="4_matrix/13_density::lem::spectra"></a>`lem::spectra` << [def::spectra](#4_matrix/13_density::def::spectra)

**Lemma (Supports of the tests).**
The marks are equivariant and computable within the working time. At stability every linear mark lies in the corresponding paired span over $b$. Each normalized Fourier coefficient of $1_A$ of modulus at least $p^{-100J}$ has a marked frequency. Every marked refinement difference belongs to $S_{b,b'}^i$.

**Proof.**
Write $\zeta=\exp(2\pi\mathrm i/p)$ and normalize Fourier transforms by averaging on $X_i$. By character orthogonality,

$$
        p\sum_c n_c^2-|A|^2=\sum_{d\in\mathbb F_p^\times}
                                 \left|\sum_c n_c\zeta^{dc}\right|^2 .
$$

The term $d=1$ is the squared modulus at $\ell$, multiplied by $N^2$. For each $d\ne0$ the map $\ell\mapsto d\ell$ permutes the frequencies. Thus summing over $\ell$ and applying Parseval bounds the total by $(p-1)N^2$, giving at most $(p-1)p^{200J}<p^j$ marked positions. They form a union of cells over $b$ in the paired direction and hence lie in its span.

In characteristic two put $f(x)=\sqrt{Q(x)-Q'(x)}$ for two refinements. Equality of polar forms gives additivity, and quadratic homogeneity gives $f(cx)=cf(x)$ for $c\in K$. Thus $f$ is field-linear. Nondegeneracy represents it by a unique vector using the pairing, and symplectic transport sends this vector by its linear action. For fixed nonzero $\lambda$ the identity

$$
          \operatorname{Tr}(\lambda f(x)^2)
                              =\operatorname{Tr}(\sqrt\lambda\,f(x))
$$

shows that changing a refinement runs through multiplication of a fixed phase by all prime-field linear characters. Thus each test has at most $2^{200J}$ qualifying forms by Parseval. The at most $2^{400J}<2^j$ differences for a pair of tests form a union of cells over the combined tuple and are in its span.

All tests use integer counts and comparisons, including the signs in the second test. The number of refinements is $N$ and all frequencies and tests may be scanned within a fixed power of the tuple bound of [stability](8_spans.md#4_matrix/8_spans::lem::stability). Representatives of the origin in the affine space of forms do not affect the tests. This proves equivariance and the time bound. $\blacksquare$

---

<a id="4_matrix/13_density::lem::intermediate"></a>`lem::intermediate` << [def::spectra](#4_matrix/13_density::def::spectra), [4_matrix/8_spans::def::target](8_spans.md#4_matrix/8_spans::def::target)

**Lemma (Intermediate cells).**
Assume the ordinary-span equality of [ordinary](10_growth.md#4_matrix/10_growth::thm::ordinary) on both sides, at stability with all marks. One can give a permitted target output or assume on both sides that for $|b|\le t_0/2$ every outside cell in direction $i$ satisfies

$$
                              |A|\ge N p^{-J}.
$$

**Proof.**

1. **Shrinkage.** Start from a target violation $A$. Every outside cell has size greater than $p^j$. Call a difference $v=x-y$ useful if $x,y\in A$ are independent over $K$ modulo $S_b^i$ in some such representation. If a useful $v$ satisfies

   $$
                         |A\cap(A+v)|<p^{-u}|A|,
   $$

   adjoin $v$ to $b$ and replace $A$ by the new cell of $x$ for that representation. The new ordinary span $S_b^i+K v$ does not contain $x$ by independence modulo the old span. Its new cell determines the old cell of $x-v$ by [stability](8_spans.md#4_matrix/8_spans::lem::stability), so lies in the indicated intersection. There can be at most $M/u=o(t_0)$ such steps by size decrease and [slack](1_parameters.md#4_matrix/1_parameters::lem::slack). Thus all intermediate lengths are below $t_0$ and the ordinary-span rule continues to apply.

2. **A small difference set.** At termination let $B$ be the useful differences. Each has at least $p^{-u}|A|$ representations, whence $|B|\le p^u|A|$. For each difference of $A$ fix one representation $x-y$.

   At least $|A|/2$ points $z\in A$ have both $x,z$ and $y,z$ independent modulo the span. Indeed the two forbidden enlarged spans have total size at most $2p^{D(t_0+1)}<p^j/2$. The pairs $(x-z,y-z)\in B^2$ determine $x-y$ and are distinct for different $z$ at a fixed representation. Hence

   $$
                   |A-A|\le 2p^{2u}|A|,\qquad p^j<|A|<N p^{-J}.
   $$

   Use [periods](12_periods.md#4_matrix/12_periods::lem::periods) with $s\le 2u+1$. In prime dimension we get

   $$
          j-O((1+u)^4(1+L)^4)
                 \le\dim V(A)\le m_i-J+4u+2.
   $$

   Both the lower error and $4u+2$ are $o(J)$ uniformly in the prime by [slack](1_parameters.md#4_matrix/1_parameters::lem::slack). Thus the dimension and codimension of $V(A)$ are both at least $J/2$.

3. **One terminal tuple.** Use $O=V(A)$ and $h=\lfloor J/2\rfloor$ on this final target cell. For each source tuple of the same stable color take the extension cell with the corresponding name and list its subspace from the same construction if the dimension agrees. The actual inverse image of the final tuple works for every solution by equivariance of [periods](12_periods.md#4_matrix/12_periods::lem::periods).

   The earlier steps impose no conditions on the compared tuples. Log count is at most $LMt_0=o(LDMh/C)$ by the scales. Scan tuples, pairs and differences and compute the subspaces within the working time. An initial violation only on the source excludes a solution by invariance of the test. $\blacksquare$

---

<a id="4_matrix/13_density::lem::refinement"></a>`lem::refinement` << [def::spectra](#4_matrix/13_density::def::spectra), [4_matrix/8_spans::def::target](8_spans.md#4_matrix/8_spans::def::target)

**Lemma (A single necessary refinement).**
At stability with the ordinary spans and the outside cell bound of [intermediate](#4_matrix/13_density::lem::intermediate), a successful quadratic test on either side gives a permitted target output.

**Proof.**

1. **Affine cosets.** Work in the direction of a successful target test. All refinements form an affine space over $X_i$ by $Q_0+ B(v,-)^2$. The vectors of differences in any one test are in $S_b^i$ by [spectra](#4_matrix/13_density::lem::spectra). Thus its nonempty set of qualifying forms lies in one uniquely determined coset of $S_b^i$ in this affine space. For qualifying points $q,q'$ of any two successful tests in this direction one has

   $$
         q-q'\in S_{b,b'}^i=S_b^i+S_{b'}^i
   $$

   by the difference mark and ordinary spans. Here the left side denotes the vector of the difference. Equivalently, $q+S_b^i$ and $q'+S_{b'}^i$ meet.

2. **Avoiding an old space.** For any successful tuple, its stable color can be realized with span in this direction disjoint from any prescribed $K$-space of dimension at most $3t_0$. Choose entries successively by the extension counts for the required prefix colors. In this direction, an entry in the preceding span is prescribed by its linear relation.

   An independent entry has at least $2^{m_i-J}$ choices by [intermediate](#4_matrix/13_density::lem::intermediate), so it can avoid the sum of the prescribed space and the previous span, of size at most $2^{4D t_0}$. Here $m_i>M/D$ and $J+4Dt_0=o(M/D)$. At other directions take any valid extension. Counts guarantee the required next color at every prefix. The existence mark for the indicated test persists.

3. **One point.** Use step 2 to choose two successful cosets $L_1,L_2$ with independent direction spaces $W_1,W_2$. They meet in a single point $q_*$. For any further successful coset $L_3$ with direction $W_3$ choose one auxiliary successful coset $L$ with direction $W$ disjoint from $W_1+W_2+W_3$. This is possible since each $W_i$ has dimension at most $t_0/5$.

   Take $q_i\in L\cap L_i$ for $i=1,2,3$. Subtracting a point of $L_i\cap L_j$ from both $q_i$ and $q_j$ shows

   $$
                    q_i-q_j\in W\cap(W_i+W_j)=0.
   $$

   Hence $q_1=q_2=q_3=q_*$ and $L_3$ contains $q_*$. This includes zero direction spaces.

   Intersect all such cosets by linear equations on each side. A solution matches the uniquely forced points, whether or not those points individually qualify in any test. Absence of the required source tests excludes a solution, as does a source-only success with no target match. All constructions are within the working time by [spectra](#4_matrix/13_density::lem::spectra). $\blacksquare$
