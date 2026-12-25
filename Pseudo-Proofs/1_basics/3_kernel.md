---
namespace: 1_basics/3_kernel
imports:
  - 1_model.md
---

# Recognition of the normal subgroup on actual operands

We give the kernel test used for the literal input in [HJ](../references.md#references::ref::HJ). The ambient group may transport one defining predicate to a different predicate. We need a test transported by the ambient action which still recognizes individual elements of the kernel.

For example, take the two parts of a partition into pairs on four letters, give the two parts distinct colors and let $K$ permute letters within each part. Let $E$ also interchange the two parts. The statement that two letters lie in the same part is preserved by $E$. For a candidate $g$ we ask whether $a$ and $ga$ lie in the same part for **each** $a$. This test singles out $K$.

---

<a id="1_basics/3_kernel::def::scope"></a>`def::scope` << [1_basics/1_model::def::cover](1_model.md#1_basics/1_model::def::cover)

**Definition (Predicates on a retained domain).**
Let $E$ act on a retained set of $d$ letters, with types, and let $K\triangleleft E$ be given by generators. In a specified ambient domain of candidate bijections, assume that $K$ is exactly the group preserving given color predicates on actual operands. For each fixed signature take tuples of bounded arity $r$, including any position or sort needed to interpret the predicate. 
For a moving palette use the graph of the coloring and include the color itself as a typed operand, counted in the arity. Use a blank color on the complement of a partial relation. Keep the tests that define the ambient domain if the candidates to be tested are taken in a larger domain.

A relation on an explicitly addressed long tuple can instead use that tuple's own retained vertex and the individual ordered incidence relations for each coordinate. This requires the vertex to be present, with its actual correspondence to the unique stored tuple or distinguished occurrence. A separate designation of an entire permutation means an action on its given alphabet. It is not a point test on an alphabet listing all permutations.

---

<a id="1_basics/3_kernel::lem::recognition"></a>`lem::recognition` << [def::scope](#1_basics/3_kernel::def::scope)

**Lemma (Orbit equality on transported scopes).**
Suppose the predicates above have been included on all the required original tuple domains. In each signature extend the tuple domain by the $E$-translates and let $a\sim b$ mean that $a,b$ are in one $K$-orbit. The relation $\sim$ is $E$-equivariant. On the stated candidate bijections the conditions

$$
                                a\sim g a
$$

on all the original tuples recognize exactly $K$, with failure if an image lies outside its indicated domain. The same holds if the conditions are imposed on all transported tuples. The degrees and work are $d^{O(r)}$ times a polynomial in the supplied data per signature.

**Proof.**

Conjugating a witnessing member of $K$ by $e\in E$ gives $a\sim b$ if and only if $e a\sim e b$. Each $K$-map passes all tests. Conversely on an original predicate domain, the image of each argument is its image under some member of $K$. In particular it is still in that predicate domain and has its original color. The same holds for each other original predicate. A candidate is a bijection, so these equalities give preservation and hence membership in $K$ by the defining hypothesis.

The member realizing the image can depend on the tuple. The conclusion uses the original recognition hypothesis. Equivariance of the relation alone would permit permutation of entire orbit classes. The requirement above fixes the class of each tuple. A map carrying the defining data and the candidate domain to the other side conjugates the kernels. Test on the identified set in this case, and separately on the two sides otherwise.

Traverse the closure of the tuple domain under generators of $E$, and the orbits under generators of $K$ there. There are at most $d^r$ tuples per signature, and one may use an orbit number or the square table of equality. In the addressed version the individual ordered links all share the image of the single entry vertex. Preservation of the links forces the same tuple of images as the long predicate. No separate variable-arity Cartesian power is built. $\blacksquare$
