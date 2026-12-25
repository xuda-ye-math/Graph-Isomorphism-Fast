---
namespace: 9_flags/13_arrays
imports:
  - ../8_chart/1_frames.md
  - 10_type.md
  - 9_covering.md
---

# Flag operators and one unrestricted array

We prove two tests of [HJ](../references.md#references::ref::HJ) from one idempotent. On subgroups indexed by signed marks it lets us omit all indices containing a given large mark. On functions of a matrix it kills sums over certain rectangular arrays of entries. Combined with the simultaneous difference bound<sup>[cover](9_covering.md#9_flags/9_covering::lem::cover)</sup>, the second test separates dependence on a few unrestricted columns from polynomial dependence on all the entries. We will choose a translation in each row sum, so the required row dimension will be independent of the number of columns.

Work over $E=\mathbb F_q$, $q=p^f$, with $k=\mathbb F_p$. A bound $K_r$ in this module denotes $(Cq)^{C(r+1)}$ with an absolute constant $C$ which may be increased a fixed number of times.

---

<a id="9_flags/13_arrays::def::flag_operator"></a>`def::flag_operator`

**Definition (Alternating flag operator).**
For $s\ge1$, in $\mathrm{SL}_s(E)$ let $U$ be the upper unitriangular subgroup, $T$ the diagonal subgroup and $B=TU$. Choose determinant-one monomial representatives $\dot\sigma$ of permutations. In the group algebra over $k$ put

$$
 X=\sum_{b\in B} b,\qquad
 W=\sum_{\sigma\in\mathfrak S_s}\operatorname{sgn}(\sigma)\dot\sigma,
 \qquad e=|T|^{-1}XW .
$$

Here $|T|=(q-1)^{s-1}$ is invertible in $k$. Multiplying a monomial representative by an element of $T$ on either side does not change its left or right Borel coset. Thus the products $XW$ and $WX$ are independent of the representatives.

---

<a id="9_flags/13_arrays::lem::idempotent"></a>`lem::idempotent` << [def::flag_operator](#9_flags/13_arrays::def::flag_operator), [9_flags/10_type::def::field_type](10_type.md#9_flags/10_type::def::field_type)

**Lemma (The flag test).**

1. The element $e$ is idempotent.
2. Let $s\ge r+2$. On $d+1$ mutually orthogonal paired blocks of rank $s$, use the corresponding operators $e_i$. Their product kills every $k$-module of the ambient scalar of type $(r,d)$.

**Proof.**

1. **Alternating flags.** Identify $gX$ with the flag whose $j$-space is spanned by the first $j$ columns of $g$. Distinct coset sums are independent. Write $w_0$ for the reversing permutation. In $XWX$ all terms except $X\dot w_0X$ with its sign vanish. Indeed for any other permutation there is a pair of increasing positions with increasing images, so the intersection of the two Borel subgroups contains an upper root subgroup of order $q$. Each corresponding orbit coefficient is divisible by $p$. For $w_0$ the stabilizer is $T$, giving

   $$
   XWX=|T|\operatorname{sgn}(w_0)\sum_{u\in U}u\dot w_0 X .
   $$

   A flag of a matrix $F$ occurs in the displayed sum exactly when the square on the bottom $j$ rows and first $j$ columns is nonsingular for every $j$. This follows by eliminating in reversed row order, scaling the successive pivots and using earlier columns to clear the other entries in the pivot rows. The resulting unitriangular coordinates give the unique $u$.

   In $WXWX/|T|$ the coefficient of $F$ is thus the signed sum over row orders $\sigma w_0$ whose first $j$ rows against the first $j$ columns have nonzero determinant for every $j$. Row scalings do not affect the test. If the first column has at least two nonzero entries, swap the first row in each admissible order with the earliest later row having such an entry. Before that later index, expansion along the first column leaves the same minor multiplied by a nonzero scalar. From that index onward the row sets coincide. This is a sign-reversing involution.

   If the first column has only one nonzero entry the corresponding row is forced first. Delete it and the column and continue. Only coordinate flags survive, each with its permutation sign, since a full sequence of forced pivots means the reordered matrix is upper triangular. This proves $(WX)^2=|T|WX$. Inversion of group elements gives $(XW)^2=|T|XW$, since inverse representatives give the same coset sums.

2. **Killing a tuple.** On a block with $a'$ primal and $b'$ dual tuple entries and $a'+b'\le r$, choose a nonzero vector $v$ on the first $b'+1$ axes annihilated by the covectors, and a nonzero covector $\lambda$ on the last $a'+1$ axes vanishing on all the vectors. The two axis sets are disjoint since $s\ge a'+b'+2$.
   The upper transvections $1+c v\lambda$ for $c\in E$ form a subgroup of order $q$ fixing the tuple. The sum over $B$ therefore counts each image of that tuple with multiplicity divisible by $p$. Thus $X$ kills every tuple, and so does $e$.

   Split each tensor slot according to the paired blocks and their complement. Any resulting summand of a test module misses at least one block in its slots, and the other operators preserve this assignment. Thus the product kills that summand by the tuple calculation. It kills every simple factor of a module of the indicated type after scalar extension. The product is idempotent because the blocks commute, so lowering a finite filtration forces it to be zero on the entire module. $\blacksquare$

---

<a id="9_flags/13_arrays::lem::large_mark"></a>`lem::large_mark` << [9_flags/10_type::def::field_type](10_type.md#9_flags/10_type::def::field_type), [8_chart/1_frames::def::frame](../8_chart/1_frames.md#8_chart/1_frames::def::frame)

**Lemma (Avoiding a large signed mark).**
Let a $p$-cover of the full scalar on $V$ act on a finite abelian $p$-group $M$ of type $(r,d)$. Suppose $M=\sum_C M_C$ is a transported sum of subgroups indexed by signed marks $C$ admitting a full paired completion of rank at most $b$. If

$$
 \dim_E V\ge b+(d+1)(r+2),
$$

then for every signed mark $D$ of size at least $r+1$,

$$
 M=\sum_{C:\,D\not\le C} M_C .
$$

**Proof.**

1. **Coordinates with one spare axis per block.** It suffices to take $|D|=r+1$ and to treat a summand with $C\ge D$. Complete $C$ to a full paired frame $W_0$ of rank at most $b$ by [completion](../8_chart/1_frames.md#8_chart/1_frames::lem::completion). Use a core of that rank and $d+1$ disjoint auxiliary blocks $H_i$ of size $s=r+2$. Represent the primal and dual lists of $W_0$ in paired coordinates by

   $$
   x\longmapsto(x,(C_i x)_i),\qquad
   \ell\longmapsto(\ell,(\ell D_i)_i).
   $$

   Choose $C_i$ with image on the last $\dim D^+$ axes and inducing an isomorphism there on $D^+$. Choose $D_i$ supported on the first $\dim D^-$ input axes so the dual maps have the analogous property on $D^-$. These choices use extensions of linear maps on the two core lists. They give $D_i C_i=0$ and so preserve the pairing on the graphs. Extending paired bases realizes this description of the given $W_0$.

   Let $L_i$ be the full pointwise stabilizer in $\mathrm{SL}(H_i)$ of the projections of the two lists of $D$. Its first $\dim D^-$ rows and last $\dim D^+$ columns coincide with those of the identity. Only one diagonal entry is left since $|D|=s-1$. The determinant forces that entry to be one, so $L_i$ lies in the lower unitriangular group. The support of $e_i$ lies in $\bigcup_\sigma B\dot\sigma$. An upper triangular matrix times a monomial can have every diagonal entry nonzero only if $\sigma(j)\ge j$ for all $j$, hence only for the identity permutation. Thus that support meets $L_i$ just at the identity, with a nonzero coefficient.

2. **Lifting the identity.** Take coefficient precision $\mathbb Z/p^u$ annihilating $M$. In the group algebra of the inverse image of the block product lift $\prod_i e_i$ arbitrarily and then take an idempotent power. Such a power exists in a finite multiplicative monoid by eventual periodicity. Its reduction to the scalar algebra over $k$ remains $\prod_i e_i$. This lift acts as zero on $M$. Indeed on each absolute simple factor the kernel acts trivially, and the operator is zero by [idempotent](#9_flags/13_arrays::lem::idempotent). Idempotence removes the elementary filtrations and then the exponent filtration.

   Split this lifted element as $A+B'$ according to membership of the group elements in the inverse image $L$ of $\prod_i L_i$, with $A$ the part supported in $L$. The augmentation of $A$ modulo $p$ is exactly the sum of the coefficients of $\prod_i e_i$ on $\prod_i L_i$. By part 1 only the identity contributes, with nonzero coefficient. Since $L$ is a $p$-group, $A$ is a unit of $(\mathbb Z/p^u)[L]$.

   In fact the augmentation ideal in $k[L]$ kills every simple by the fixed-vector argument in [type_rules](10_type.md#9_flags/10_type::lem::type_rules), hence is nilpotent by the regular representation. An inverse modulo $p$ lifts by the finite geometric series for the nilpotent ideal generated by $p$.

3. **Transport of summands.** On $M$ we have $1=-A^{-1}B'$. All group elements on the right have scalar outside $\prod_i L_i$ since left multiplication by $L$ preserves its complement. If the scalar $g$ of such an element had $D\le gW_0$, the unchanged core coordinates in the two graphs would force it to fix the auxiliary projections of every vector of both lists of $D$. Thus $D\not\le gW_0$ and $D\not\le gC$. Applying the identity to $M_C$ proves the claim. $\blacksquare$

---

<a id="9_flags/13_arrays::def::measures"></a>`def::measures`

**Definition (Array measures).**
Let $H,Z$ be $E$-spaces with $\dim Z=R$. Identify $A=\operatorname{Hom}_E(Z,H)=H\otimes_E Z^\vee$, with the scalar acting on the rows $H$. We allow the dual row action as well. Use the measures in the group algebra $k[(A,+)]$, with

$$
    [x][y]=[x+y],\qquad \langle[x],f\rangle=f(x),\qquad
    \Delta(x)=[x]-[0].
$$

Thus a translated difference $[y]\Delta(x)$ pairs with $f$ to give $f(y+x)-f(y)$. A translation-stable function space has an annihilator ideal $\mathcal I$. For an additive subspace $L\le A$ write $N(L)=\sum_{x\in L}[x]$.

---

<a id="9_flags/13_arrays::lem::rectangle"></a>`lem::rectangle` << [def::measures](#9_flags/13_arrays::def::measures), [9_flags/10_type::def::field_type](10_type.md#9_flags/10_type::def::field_type)

**Lemma (Rectangle norms).**
Suppose a translation- and scalar-stable space of $k$-valued functions on $A$ has type $(r,d)$ on the row scalar. Let $s\ge r+2$. Choose $d+1$ independent row subspaces $H_i$ of dimension $s$ forming a direct sum, and any $s$-spaces $V_i\le Z^\vee$. Then

$$
 \prod_i N(H_i\otimes_E V_i)\in\mathcal I .
$$

**Proof.**
The quotient of measures by $\mathcal I$ is the dual function module, of the same type by [type_rules](10_type.md#9_flags/10_type::lem::type_rules). Pair the $H_i$ with their coordinate duals in a basis extending their direct sum. Use the product of flag operators on these blocks. It kills the quotient by [idempotent](#9_flags/13_arrays::lem::idempotent). In the dual row case parametrize by $h=g^{-\mathsf T}$ acting on the rows. This exchanges the two signs in the type test. Form $XW$ using the upper triangular group in $h$, so the lower triangle below is taken in the actual row coordinates.

On each block take bases $e_1,\ldots,e_s$ of the rows and $a_1,\ldots,a_s$ of its column space. Apply the block operator to the letter at $\sum_j e_j\otimes a_j$. Convolve the result with the norm of the entries at $(i,j)$ with $i\ge j$. On all blocks together the input is the letter at the sum of the indicated arrays. The product of operators acts separately on these summands, and convolution by the norms preserves $\mathcal I$.

Convolution with the lower-triangular norm sums the full fiber of the projection to the strictly upper entries. In one block, at a fixed diagonal scaling and permutation, this projection is affine in the free upper unitriangular coordinates. For the identity permutation it is bijective, so the convolution gives the full rectangle once. Otherwise some column $j$ goes to a row $\sigma(j)<j$.

Its projected entries have at most $\sigma(j)-1$ free coordinates, fewer than $j-1$. The projection has deficient rank and all nonempty fibers have size divisible by $p$. These terms vanish. The normalization by $|T|$ cancels the number of diagonal scalings. This proves the stated product identity in the quotient. $\blacksquare$

---

<a id="9_flags/13_arrays::lem::norm"></a>`lem::norm` << [def::measures](#9_flags/13_arrays::def::measures)

**Lemma (From line differences to rectangles).**
For a nonzero column space $V'\le Z^\vee$ let $I_\ell$ be the ideal generated by $\Delta(w\otimes a)$ for $w\in H$ and a fixed nonzero $a$ on the line $\ell\le V'$. It is independent of that choice of $a$.

1. The product $\prod_{0\ne a\in V'} I_{Ea}$ lies in the ideal generated by the row sums $\sum_{b\in V'}[w\otimes b]$.
2. If $\dim_E V'=s$, the product $\prod_{\ell\in\mathbb P_E(V')} I_\ell^{s(q-1)}$ lies in the ideal generated by $N(H'\otimes_E V')$ for $s$-spaces $H'\le H$. For a specified product of generators the subspaces $H'$ may be taken in the span of its row vectors.
3. Alternatively, for $P\le H$ with $\operatorname{codim}_H P\ge s-1+q^s$, the generating norms in part 2 can be required to have $H'\cap P=0$, dropping the row span requirement.

**Proof.**

1. **A single sum.** Nonzero scalings of $a$ can be moved into $w$. For any chosen $w_a$ and any $z\in H$ consider

   $$
   \sum_{b\in V'}[z\otimes b]\prod_{0\ne a\in V'}\bigl([w_a\otimes b]-[w_a\otimes a]\bigr).
   $$

   Only $b=0$ can contribute, giving the required product up to sign. Expanding before summation instead expresses the result as a sum of multiples of row sums, with each $w$ equal to $z$ plus a sum of some $w_a$. For $w=0$ the sum is counted with multiplicity and is zero.

2. **Several sums.** Take $z=0$ in part 1. Partition the factors into $s$ copies of the product of part 1 by giving each line its $q-1$ nonzero representatives in each copy. A product of the resulting $s$ row sums is zero for linearly dependent rows, since the map from $(V')^s$ to the array space has nontrivial kernel and the fibers have size divisible by $p$. Otherwise it is exactly the rectangle norm in the assertion.

3. **Avoiding a row space.** Apply the identity of part 1 one copy at a time. In each term enlarge $P$ to $P_*$ by adjoining the rows of the sums already obtained. Before the next choice, at most $s-1$ rows have been adjoined. Choose $z$ outside the space

   $$
      P_*+\langle w_a:0\ne a\in V'\rangle_E .
   $$

   Indeed $H/P_*$ has dimension at least $q^s$, and there are only $q^s-1$ vectors $w_a$. Every row $w=z+\sum_{a\in J}w_a$ in this expansion therefore lies outside $P_*$. The final $s$ rows are independent modulo $P$, giving the required rectangle. The vector $z$ does not change the product at $b=0$. $\blacksquare$

---

<a id="9_flags/13_arrays::thm::presentation"></a>`thm::presentation` << [def::measures](#9_flags/13_arrays::def::measures), [9_flags/10_type::def::field_type](10_type.md#9_flags/10_type::def::field_type), [9_flags/9_covering::def::differences](9_covering.md#9_flags/9_covering::def::differences)

**Theorem (One-sign presentation).**
Suppose a space of $k$-valued functions on $A$ is stable under translations and scalar row changes and has type $(r,d)$ for that scalar. Set $s=r+2$. If

$$
 \dim_E H\ge (d+1)s-1+q^s,
$$

each of its functions is a sum of terms

$$
 f_U(x|_U)\,P_U(x),\qquad \dim_E U\le r+1,
$$

where $U\le Z$, $f_U$ is arbitrary and the total degree of $P_U$ in the underlying $k$-coordinates is at most $K_r(1+R+d)$. Repetitions of the same $U$ are allowed.

**Proof.**

1. **A family of column spaces.** When $R<s$ use $U=Z$. Otherwise choose a list of $T_0\le C2^s(1+Rs\log_2(2q))$ column $s$-spaces such that every codimension-$s$ subspace of $Z^\vee$ is complementary to some list member. A uniform $s$-space has probability at least $\prod_{j=1}^s(1-q^{-j})\ge2^{-s}$ of being complementary to a fixed target. Indeed one may draw $s$ independent uniform vectors, require independent images modulo the target, and then condition on their own independence. The union bound over at most $q^{Rs}$ target subspaces gives the list.

   For one listed space ask for $s(q-1)$ actual designated factors on each of its lines, giving capacity $c=s(q^s-1)$. Set the demand $a_0=(T_0+d+1)c$. In the row coordinates of a basis of $H$, use $I_U$ for the ideal of the restriction to $U\le Z$ as in [differences](9_covering.md#9_flags/9_covering::def::differences). This is distinct from the line ideal indexed by $\ell\le Z^\vee$ in [norm](#9_flags/13_arrays::lem::norm).
   Apply [cover](9_covering.md#9_flags/9_covering::lem::cover) through rank $s-1$ with demand $a_0$. We obtain a threshold $D$ at most $K_r(1+R+d)$ after increasing the absolute constant. We will show

   $$
   \bigcap_{\dim_E U\le s-1} I_U^D\ \subseteq\ \mathcal I .
   $$

2. **Filling the requests.** Consider one product supplied by that cover. Maintain one current set of requests per listed space. Once a set is filled, keep the corresponding factors apart and begin a fresh set there. Pick a deficient line in each current set. Their span has codimension less than $s$, since otherwise it extends to a codimension-$s$ space complementary to one of the listed spaces despite containing its chosen line.

   Write $L'$ for this span in $Z^\vee$. Its annihilator $U$ in $Z$ has rank at most $s-1$. While fewer than $a_0$ factors have been used, some unused original designation hits $U$. Its column belongs to $U^\perp=L'$. Express that column as an $E$-linear combination of the deficient lines and telescope. In each term a new occurrence can be assigned to one request, moving any nonzero scalar into its row. Earlier assignments are unchanged. The same row may occur many times.

   After at most $a_0$ steps at least $d+1$ sets have been completed, since unfinished sets take at most $T_0 c$ factors.

3. **Independent rectangles.** Use $d+1$ complete sets in turn. In each term put $P$ equal to the span of the row spaces of the rectangle norms already obtained. Since $\dim_E P\le ds$, the row dimension assumption gives $\operatorname{codim}_H P\ge s-1+q^s$. By part 3 of [norm](#9_flags/13_arrays::lem::norm) the next set is a sum of multiples of rectangle norms with row space disjoint from $P$.

   This gives $d+1$ row spaces forming a direct sum, so [rectangle](#9_flags/13_arrays::lem::rectangle) puts the product, including the remaining multipliers, in $\mathcal I$. This proves the desired containment.

4. **Taking annihilators.** The orthogonal space to a finite intersection of subspaces is the sum of their orthogonal spaces by vector-space duality. For fixed $U$ split $Z$ into $U$ and a complement. Then $I_U$ is the augmentation ideal in the complementary array variables extended by the full group algebra of the restricted entries. Indeed it is the kernel of the joint restriction homomorphism, as the separate row kernels generate that kernel by the tensor product description.

   On one $k$-coordinate the functions $\binom{x}{j}$ for $0\le j<p$ are polynomials of degree $j$ dual to the basis $\Delta(1)^j$. Applying a difference lowers the binomial index by one, and evaluating at zero gives the asserted duality. Tensoring across the complementary coordinates shows that $(I_U^D)^\perp$ consists of sums of arbitrary functions on the restricted entries times polynomials of total degree below $D$ on the remaining coordinates. Linear coordinate changes preserve the degree bound. Taking the sum over the marks proves the assertion. $\blacksquare$
