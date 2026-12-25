---
namespace: 1_basics/9_triples
imports: []
---

# Detecting a product of simple quotients on triples

The local coloring argument of [HJ](../references.md#references::ref::HJ) uses a simple quotient of a permutation group to distinguish tuples. A quotient need not act on the points themselves. It does act on the kernel orbits of triples. We show how a **single** triple detects every coordinate of a product of large simple groups under a transitivity hypothesis. Taking a separate triple for each coordinate would lose the constant number of operands needed for a joint test.

The one-factor consequence will supply marked letters on individual alphabets. The simultaneous consequence supplies a real function on triples with a separate zero-average property for each factor. Group actions are on the left. Logarithms are binary.

---

<a id="1_basics/9_triples::def::factor"></a>`def::factor`

**Definition (Factor test).**
Let $X$ be a finite faithful permutation domain for $P$. Suppose $H\trianglelefteq P$ and

$$
   \pi:H\twoheadrightarrow T_1\times\cdots\times T_s,\qquad
   K=\ker\pi\trianglelefteq P,
$$

where $s\ge1$ and the $T_i$ are isomorphic nonabelian finite simple groups. A pure factor is a full $T_i$ supported just in coordinate $i$. We ask that $P$ permute the factors transitively by conjugation on $H/K$. Write $\mu$ for the least index of a proper subgroup of $T_1$. Throughout this module the threshold $\mu_*=2^{2048}$ suffices. To detect the product on a tuple $v$ means that $\pi(H_v)$ contains no pure factor.
A tuple may have repeated entries. Detection concerns containment of a subgroup. Full projections alone do not prevent it. For example, in $T\times T$ the diagonal has both projections full and contains neither pure factor. A stabilizer image equal to this diagonal would detect the product.

---

<a id="1_basics/9_triples::lem::projection"></a>`lem::projection`

**Lemma (Kernels and full projections).**
Every nonabelian simple quotient of a subgroup of a finite direct product factors through a coordinate projection. A quotient of a permutation group on $a$ points onto a simple group of minimum index $\mu$ requires $a\ge\mu$. For $D\le S^I$ with $I$ finite and $S$ finite nonabelian simple, the part of $D$ on its full coordinate projections splits off as a direct factor.
It is a product of diagonal groups on disjoint sets of coordinates, with the coordinates in each set identified by isomorphisms.

**Proof.**

If every projection kernel maps onto the simple quotient, the commutator of two such kernels still does, by perfection. Iteration gives a subgroup of their intersection mapping onto the quotient. Their intersection is trivial. For the degree bound, fix the points one by one. At the first decrease in the quotient image the smaller image has index at least $\mu$ and at most $a$.
The upper bound follows from the size of the orbit of the next point.

For the description of $D$, each normal subgroup of a product of nonabelian simple groups is a subproduct. Indeed a nonzero projection gives that whole pure coordinate by commutation with it. Add the full projections successively. The kernel over the previous projections is normal in the new simple coordinate, so is the whole coordinate or trivial.
In the latter case the new coordinate is obtained by a homomorphism from the previous product and is an isomorphic copy of a single independent coordinate. This proves the diagonal description on the full projections.

Call this projection $A$ and the complementary projection $B$. In the subgroup of $A\times B$, the quotient of $A$ by the elements paired with identity is isomorphic to the analogous quotient of $B$, by following pairs. If nontrivial it maps onto $S$. This cannot happen on the $B$ side by the projection assertion, since every coordinate there has order less than $|S|$. This proves the splitting. $\blacksquare$

---

<a id="1_basics/9_triples::lem::pieces"></a>`lem::pieces` << [def::factor](#1_basics/9_triples::def::factor)

**Lemma (Reading a quotient on permuted pieces).**
Use $P,H,\pi,K$ of the factor test. Let $P$ act on a family of pieces with names in $I$, transitively on the names. Each piece has a set of contents, transported with it. Assume the common kernel in $H$ on names and contents is contained in $K$. The quotient $H/K$ need not act on the pieces. Write $P_i,H_i$ for the stabilizers of the name $i$, and $B$ for the kernel in $H$ on names. Its image $\pi(B)$ is either trivial or the whole product.

In the latter case one can assign to each $i\in I$ a nonempty set $A_i$ of factors, equivariantly for $P$, on which $P_i$ acts transitively. The $H$-stabilizer of the name $i$ maps onto the product on $A_i$, through its action on the contents of that piece. One piece per $H$-orbit of names suffices to cover all factors.

**Proof.**

The first assertion follows from normality in $P$ and transitivity on factors, using the normal subgroup description in [projection](#1_basics/9_triples::lem::projection). In the full case each coordinate of $\pi|_B$ factors through some piece, by the same kernel argument after quotienting the common kernel. Choose one available coordinate on one piece and its orbit under the name stabilizer.
Conjugating the choice defines $A_i$ on every piece. The union is all coordinates, and $A_i$ is constant along $H$-orbits because $H$ acts by inner automorphisms.

The descent from $B$ to the larger group $H_i$ uses normality. Let $D_i$ be the kernel in $H_i$ on the contents of piece $i$, and write $\pi_{A_i}$ for the selected projection of $\pi$. We know $\pi_{A_i}(D_i\cap B)=1$. As both $D_i$ and $B$ are normal in $H_i$,

$$
          [D_i,B]\le D_i\cap B,\qquad
          [\pi_{A_i}(D_i),\pi_{A_i}(B)]=1 .
$$

Now $\pi_{A_i}(B)$ is the whole centerless product on $A_i$, so $\pi_{A_i}(D_i)=1$. This gives a surjection of the **induced** action of $H_i$ onto that product. Its kernel is normal under the induced $P_i$ by invariance of the coordinate set. Any element of $P_i$ trivial on the contents has commutator with $H_i$ inside $D_i$, so the action on factors descends as well. $\blacksquare$

---

<a id="1_basics/9_triples::lem::affine"></a>`lem::affine` << [def::factor](#1_basics/9_triples::def::factor)

**Lemma (An irreducible action without permuted summands).**
Let $L$ act faithfully and irreducibly on a finite vector space $V$ over a prime field, preserving no nontrivial direct sum decomposition as a set of summands. Let $J\trianglelefteq L$ map onto a product of simple groups as in the factor test<sup>[factor](#1_basics/9_triples::def::factor)</sup>, with kernel normal in $L$ and $L$ transitive on the factors.
If $\mu>\mu_*$ there is a vector whose stabilizer in $J$ has quotient image containing no pure factor.

**Proof.**

We write $\pi$ for this quotient. The proof uses two inputs from [GI](../references.md#references::ref::GI). The outer automorphism group of a finite nonabelian simple group is solvable. On a simple module over a finite field the commuting ring is a field and the image algebra consists of all linear maps over that field.

Our aim is a vector of rank one in a matrix realization of $V$. We isolate a normal subgroup $D$ so that the simple quotient information is entirely on the left matrix factor. A line there determines the column space of the vector. The two possible structures of $D/Z(D)$ require different arguments for finding this line.

1. **Finding the normal subgroup.** For any normal subgroup of $L$, the translates of a simple submodule span $V$. Thus the restriction is semisimple, and its isotypic summands are permuted. There is only one type, and each copy is faithful on the subgroup. In particular every abelian normal subgroup is cyclic, since on a simple copy it acts in the multiplicative group of a finite field.

   Choose a maximal abelian normal subgroup $Z$ and put $C=C_L(Z)$. Since the action on $Z$ has abelian image, $\pi(J\cap C)$ is the full product. At each step $C$ is normal in $L$, contains $Z$ centrally and has this same surjectivity. Choose $D/Z$ minimal nontrivial normal in $L/Z$ inside $C/Z$. Such a choice exists since $C>Z$.
   Then $D$ is nonabelian and $Z(D)=Z$ by maximality. If $\pi(J\cap C_C(D))$ is full, replace $C$ by $C_C(D)$ and continue. This strictly decreases $|C|$. All images tested are normal and invariant under the transitive factor action. Hence we end with

   $$
      \pi(J\cap C)=\prod_i T_i,\qquad
      \pi(J\cap C_C(D))=1.
   $$

2. **Removing the multiplicity space.** As a $D$-module let $V=U^m$, with $U$ simple. Put $E=\operatorname{End}_D(U)$, $Q=|E|$ and $d=\dim_E U$. By [GI](../references.md#references::ref::GI) the image algebra of $D$ acts as the full left matrix algebra on $d$-by-$m$ matrices over $E$.
   Conjugation by $L$ preserves this image algebra since $D$ is normal. Its action on the center $E$ is by field automorphisms, so the kernel $L_0$ of that action has cyclic quotient in $L$. Any $g\in L_0$ acts by a left and a right matrix. Indeed an $E$-automorphism of the full matrix algebra is inner, since twisting its natural simple module gives another copy of the same module. After removing the left matrix, a map commuting with the matrix units is right multiplication. Thus, writing $\operatorname{Mat}_{d\times m}(E)$ for $V$, the actions have the form

   $$
             gM=A_g M B_g^{-1},\qquad
             \sigma(g)=[A_g]\in\operatorname{PGL}_d(E).
   $$

   The scalar ambiguity in $A_g$ disappears in its projective class. Then

   $$
        \ker\sigma=C_{L_0}(D),\qquad J_0=J\cap L_0,\qquad
        \pi(J_0)=\prod_i T_i.
   $$

   The last assertion uses perfection and $J/J_0$ cyclic. The commutator of $J_0\cap C_L(D)$ with $J\cap C$ lies in $J\cap C_C(D)$. Consequently its first argument has central, hence trivial, quotient image. Thus $\pi|_{J_0}$ factors through $\sigma$. It suffices to find a line in $E^d$ whose stabilizer in $\sigma(J_0)$ excludes every pure factor in the quotient. Use a rank-one matrix $v$ with that column space. For each $g\in (J_0)_v$, $A_g$ preserves this line, since right multiplication by $B_g^{-1}$ preserves column space.

   To pass back to $J$, the quotient $J_v/(J_0)_v$ embeds in $J/J_0$, so $\pi(J_v)/\pi((J_0)_v)$ is cyclic. Each pure factor in $\pi(J_v)$ is perfect and would have to lie in $\pi((J_0)_v)$. This proves the claimed reduction to a line.

3. **The elementary abelian case.** A minimal normal subgroup of a finite group is elementary abelian or a direct product of isomorphic nonabelian simple groups. To see this, take a minimal nontrivial normal subgroup of the minimal normal subgroup itself. Its ambient conjugates commute when distinct and generate the whole subgroup. If they are abelian, minimality gives prime exponent.
   Otherwise each is centerless, the product is direct, and a proper nontrivial normal subgroup in any factor would violate its own minimality.

   Suppose $D/Z$ is elementary abelian. Its commutator pairing into the cyclic scalars $Z$ is nondegenerate since $Z(D)=Z$. Representatives of distinct cosets give simultaneous eigenvectors for conjugation by $D$ with distinct eigencharacters, so they are linearly independent in $\operatorname{End}_E(U)$. In particular $|D/Z|\le d^2$. Since $L_0$ fixes $Z$ pointwise, its image by conjugation on $D$ is $\sigma(L_0)$.
   The kernel on $D/Z$ injects into $\operatorname{Hom}(D/Z,Z)$ by central differences, of size at most $|D/Z|$. Counting images of generators gives

   $$
        \log|\sigma(L_0)|\le 4\log^2 d+2\log d.
   $$

   A noncentral element of $D$ is conjugate in $D$ to a nontrivial scalar multiple of itself, so every eigenspace has dimension at most $d/2$. If $g$ represents a nonidentity element of $\sigma(L_0)$ it fails to commute with some $a\in D$. The nonidentity commutator is scalar or has the preceding eigenspace bound. For any scalar $\lambda$,

   $$
      d/2\le \operatorname{rk}(gag^{-1}-a)
          =\operatorname{rk}((g-\lambda I)a-a(g-\lambda I))
          \le 2\operatorname{rk}(g-\lambda I).
   $$

   Thus every eigenspace of $g$ has dimension at most $3d/4$. More generally for a matrix with all eigenspaces of dimension at most $5d/6$, the fraction of lines fixed is at most

   $$
         \frac{(Q-1)(Q^{5d/6}-1)}{Q^d-1}\le 2 Q^{1-d/6},
   $$

   by counting nonzero eigenvectors for each of at most $Q-1$ possible eigenvalues. Here $d>2^{16}$, since otherwise the displayed order bound would give $|\sigma(L_0)|\le 2^{1056}<\mu$. For $d\ge 2^{16}$,

   $$
       4\log^2 d+2\log d+2<d/6
   $$

   by checking the endpoint and differentiating. The union bound gives a line fixed by no nonidentity element.

4. **The nonabelian case.** Suppose $D/Z=S^e$ for a nonabelian simple group $S$. We first exhibit $e$ tensor factors. Either they realize the required simple groups directly, or their permutations account for the quotient.

   For each simple factor take the last derived subgroup of its preimage in $D$. These perfect groups commute since their mutual commutators are central. They generate $D$ together with $Z$. Over an algebraic closure of $E$, the module $U$ remains simple by the full image algebra. It is a tensor product of simple modules of these commuting groups.
   Indeed for the first group its isotypic spaces are preserved by all the others, so it has a single type. The others act on the multiplicity space, which must be simple for them. Indeed any proper nonzero submodule there would give a proper nonzero submodule of the tensor product under all groups and $Z$, hence under $D$. Iterate. Each group acts nontrivially because $U$ is faithful.
   Their image algebras over $E$ are permuted by $L$, possibly with field automorphisms, and after scalar extension are full matrix algebras on their tensor factors. For the last point, products of the image algebras must span the full matrix algebra on the tensor product because $D$ and the scalars do. If one factor algebra were a proper subspace, the product of their dimensions would fall short of $d^2$.
   Hence each has dimension $d_0^2$ over $E$ for a common $d_0\ge 2$, and $d=d_0^e$.

   **The quotient on the tensor factors.** If $\pi(J\cap D)\ne1$, it is full, and $(J\cap D)Z=D$ by minimality of $D/Z$. Thus $D'\le J_0$ and $\pi(D')$ is full. Also $D'\cap\ker\pi\le Z$, since otherwise multiplying that intersection by $Z$ would give $D$, forcing $\pi(D')=1$.
   The group $D'$ is perfect since it is the product of the commuting perfect covers. Indeed $D$ is generated by them and $Z$ and each cover belongs to $D'$. The kernel of $\pi$ in $J_0$ centralizes $D'$ modulo $Z$, hence exactly, since the commutator with a fixed kernel element gives a homomorphism $D'\to Z$. It fixes $Z$ and therefore lies in $\ker\sigma$.
   Conversely $\ker\sigma\cap J_0$ is killed by $\pi$. We obtain

   $$
      \sigma(J_0)=\sigma(D')\simeq D/Z\simeq\prod_i T_i.
   $$

   The pure factors correspond to the individual tensor actions. None fixes a line as a group, since its perfect cover would act trivially there and the tensor restricts to copies of a nontrivial simple module. Any line works.

   **The quotient on the factor names.** Suppose instead $\pi(J\cap D)=1$. Conjugation embeds $\sigma(L_0)$ in $\operatorname{Aut}(D/Z)$ because $\operatorname{Hom}(D/Z,Z)=1$. The subgroup of $J_0$ inducing inner automorphisms has abelian image under $\pi$. In fact for $a,b$ in this subgroup choose $c\in D$ inducing the same inner automorphism as $b$. Then $\sigma([a,b])=\sigma([a,c])$ and $[a,c]\in J_0\cap D$.
   The kernel on the $e$ factors modulo this inner subgroup is solvable by the outer automorphism input. Its entire image under $\pi$ is therefore solvable and normal in $\prod_i T_i$, hence trivial. The quotient on $J_0$ factors through a permutation group of degree $e$, so $e\ge\mu$ by [projection](#1_basics/9_triples::lem::projection).

   A projective element is determined by its conjugation on the $e$ matrix algebras since these generate the full algebra. Permuting them and choosing the linear maps between them gives

   $$
      \log_Q|\sigma(L_0)|\le ed_0^4+\log(e!)<d/12 .
   $$

   For the last inequality divide by $d_0^e$ and use $e/2^{e-4}+e^2/2^e<1/12$ for $e\ge16$. For a representative $g$ moving a tensor factor, take in that factor over the algebraic closure an idempotent $F$ of relative rank $a=\lfloor d_0/2\rfloor/d_0$. Its conjugate is an idempotent in another factor. They act independently on the two factors, so the dimensions where exactly one acts as identity add to $2a(1-a)d$. Hence

   $$
      d/3\le 2a(1-a)d=\operatorname{rk}(gFg^{-1}-F)
                            \le 2\operatorname{rk}(g-\lambda I).
   $$

   The last inequality follows by expanding the commutator with $g-\lambda I$. The line count of the elementary abelian case now excludes all factor movers simultaneously on some line, as $2Q^{1-d/6}Q^{d/12}<1$. Its stabilizer in $\sigma(J_0)$ maps trivially to the required quotient. The rank-one vector argument now applies. $\blacksquare$

---

<a id="1_basics/9_triples::thm::visibility"></a>`thm::visibility` << [def::factor](#1_basics/9_triples::def::factor)

**Theorem (Simultaneous triple test).**
In the factor test suppose $H$ is transitive on $X$ and $\mu>\mu_*$. Some $v\in X^3$ detects the product. Equivalently the stabilizer of the $K$-orbit of $v$ in $H/K$ contains no pure factor. For each $i$ let $B_i$ be the kernel of the map from $H$ to $T_i$.
Whenever the stabilizer image has proper projection in $T_i$, the $B_i$-orbit of $v$ is a nonfixed point for that factor. The existence of a simultaneous test does not require the proper-projection condition in every coordinate.

**Proof.**

We induct on $|X|$. Degrees zero and one are impossible since $P$ is faithful and the quotient is nontrivial. We first turn the induction hypothesis into a coloring on a smaller set. When the smaller set indexes simple factors, strips of such factors or vector space summands, the two bits of that coloring will be encoded by two points in the original action, together with a base point.

The identity of stabilizer images with stabilizers on quotient orbits follows because if $h$ takes $v$ into $Kv$, multiplying $h$ by an element of $K$ can make it fix $v$. The same observation applies to each $B_i$.

When passing to a different permutation action of $P$ with kernel $D$, if $D\cap H\le K$ then the quotient of $H$ still factors through that action. The new ambient image acts on the quotient as before since $[D,H]\le D\cap H\le K$. We use this observation at smaller degrees.

1. **A smaller-degree consequence.** At any smaller degree with $P$ transitive and $H$ possibly intransitive, there is a coloring by two bits whose stabilizer in $H$ detects every factor. Use the $H$-orbits as pieces in [pieces](#1_basics/9_triples::lem::pieces). The kernel on names is $H$. On each piece its induced group is transitive.
   Apply induction to the quotient selected on that piece and mark the distinct entries of its detecting triple with distinct nonzero colors. Use zero elsewhere. The stabilizer in $H$ fixes each marked point, so projecting onto the assigned coordinates shows it contains no pure factor in its image.
   There are at most three nonzero colors per orbit, and orbits receiving them have size at least $\mu$ by [projection](#1_basics/9_triples::lem::projection).

2. **An imprimitive action.** If $P$ has a nontrivial system of blocks, apply [pieces](#1_basics/9_triples::lem::pieces) to the blocks with the points as contents. If the kernel on names is killed by $\pi$, apply induction on the names and choose one point of each of the resulting three blocks. Otherwise one block suffices since $H$ is transitive.
   Its stabilizer in $H$ acts transitively inside, since an element taking one of its points to another preserves the block. Its stabilizer in $P$ is transitive on the selected factors, which now include all factors. Apply induction inside the block. Fixing one of these points already preserves the block, so the resulting triple works in the original action.

3. **A nonabelian minimal normal subgroup.** We may take $P$ primitive. Choose a minimal nontrivial normal subgroup $N$ of $P$ inside $H$. It is transitive by primitivity. First suppose $N=S^I$ is a product of nonabelian simple groups. If $\pi(N)\ne1$, this map identifies $N$ with the full target, by minimality and transitivity on factors. Then $H=NK$ and $[N,K]=1$.
   For $K=1$ the stabilizer of a single point cannot contain a normal factor of $H$ by faithfulness and transitivity. If $K\ne1$, both $N$ and $K$ are transitive. The centralizer of a transitive group acts freely, so these are opposite regular copies. Identify $X$ with $N$ by taking the base point to the identity. Its stabilizer in $H$ acts by conjugation, with the conjugating element its $N$ component.
   Also fix an element of $N$ nontrivial in every coordinate. The resulting image lies in a product of proper centralizers. Repeating a point completes a triple.

   **Passing to factor names.** Assume now $N\le K$. The subgroup $C_H(N)$ is normal in $P$. If nontrivial it is transitive and is the full opposite regular copy, since $N$ must then be regular. It too is minimal normal in $P$. Indeed $P=NP_o$ at a point $o$, and $P_o$ acts by the same automorphisms on the two regular copies under the usual identification by inversion. Thus it permutes the simple factors transitively on both sides.
   Apply the case just proved if $\pi(C_H(N))\ne1$. Otherwise $\pi$ factors through the $H$-action on the indices $I$. To see this, the kernel of that action modulo $NC_H(N)$ embeds in $\operatorname{Out}(S)^I$. It has solvable image by the outer automorphism input of [GI](../references.md#references::ref::GI), and this image is normal in the product of simple factors.

   **Point stabilizers with proper projections.** Write $D=N_o$. The projections of $D$ on the simple factors are all proper or all full, since $P_o$ acts transitively on $I$. In the proper case their product $D_0$ is normalized by $P_o$. Thus $P_o\le D_0P_o<P$, where the strict inclusion follows by intersecting with $N$. Maximality of the point stabilizer gives $D=D_0$. We have $X=N/D$ as a product of nontrivial coset spaces, so $|X|\ge2^{|I|}>|I|$.
   Apply the smaller-degree coloring to the action on $I$. For each bit choose a point of $X$ differing from $o$ in precisely the coordinates carrying that bit. The point $o$ and these two points impose the coloring because every element of $P_o$ transports the distinguished coordinate cosets.

   **Point stabilizers with full projections.** In the full case [projection](#1_basics/9_triples::lem::projection) writes $D$ as a product of diagonals on a partition $\mathcal J$ of $I$ into strips. No strip is a singleton, since a whole normal factor of $N$ in $D$ would fix $X$. This partition is invariant under $P_o$ and therefore on indices under $P=NP_o$. In particular $P$ is transitive on its strips. We have

   $$
      |X|=|S|^{|I|-|\mathcal J|}\ge |S|^{|I|/2}>|I|.
   $$

   If the kernel on strips is killed by $\pi$, apply the smaller-degree coloring on the strip names. Use the same encoding on the product of strip coset spaces, with the zero bit represented by the distinguished coset and the other bit by any different coset in that strip. Otherwise take the strips as pieces of $I$, using [pieces](#1_basics/9_triples::lem::pieces) with the action on $I$ through which $\pi$ factors.
   Select one strip per $H$-orbit of strips. On a selected strip $J$ its stabilizer in $P$ acts transitively on its axes.
   Apply the smaller-degree coloring to its selected quotient. It marks at most $3|J|/\mu<|J|/2$ axes, and at least one is marked since the whole group there maps onto a nonempty product. Color all other strips zero.

   **Recovering the marked coordinates.** Encode each bit by a coset in $N/D$. In every strip use coordinates identifying its diagonal, and put a fixed nonidentity element for bit one and the identity for bit zero. In a strip the partition into equal entries is intrinsic to this coset, since changing the representative multiplies by a common element on the right.
   It is transported under $P_o$ since preserving the diagonal uses a common automorphism in the identified coordinates. Thus the strict majority class recovers the zero entries for each bit. An element of $H$ fixing $o$ and these two cosets preserves all bits. Within each strip orbit it must preserve the one selected strip, hence its image excludes every pure factor assigned to that strip. The assignments cover all factors.

4. **An abelian minimal normal subgroup.** The remaining possibility is a regular elementary abelian normal subgroup $N=V$. Indeed an abelian transitive subgroup acts freely. Identify $X$ with $V$. Then $P=V\rtimes L$ and $H=V\rtimes J$, where $L$ is the linear action of $P_o$ on $V$, and $J\trianglelefteq L$. The translations are killed by $\pi$, and $L$ is irreducible by primitivity.
   If it permutes no nontrivial decomposition into summands, apply [affine](#1_basics/9_triples::lem::affine) and take the origin and that vector.

   Otherwise the action on the summands is transitive by irreducibility. Apply [pieces](#1_basics/9_triples::lem::pieces) to $J\trianglelefteq L$ on the summands with their vectors as contents. If the name kernel is killed, color the names by the smaller-degree result and encode each bit by the nonzero components of a vector. The number of summands is at most $\dim V<|V|$.
   If the name kernel maps onto the quotient, select one summand per $J$-orbit. On that summand take the induced linear stabilizers together with **all** its translations, sending the translations to identity in the selected quotient. These affine groups satisfy the original hypotheses and the degree is strictly smaller. Induction gives a triple which can be translated to start at zero.
   The remaining two vectors are not both zero, since the origin stabilizer still maps onto the selected product.

   Add the second vectors across selected summands and do the same with the third vectors. Together with the origin the two sums force each selected summand to be preserved under $J$, because they jointly have support precisely on the selected summands. Their restrictions now exclude all assigned pure factors. This completes the induction. $\blacksquare$

---

<a id="1_basics/9_triples::cor::single"></a>`cor::single` << [def::factor](#1_basics/9_triples::def::factor)

**Corollary (One simple quotient on any domain).**
Let $H\le\operatorname{Sym}(X)$ map onto a nonabelian simple group $T$ of least index greater than $\mu_*$, with kernel $K$. Some $K$-orbit on $X^3$ moves under $T$. The full list of nonfixed orbits can be found by traversing the $K$-orbits and testing the generators of $H$ on them. This uses polynomial time in the permutation presentation with generators of $K$.

**Proof.**

The quotient factors through a single $H$-orbit by [projection](#1_basics/9_triples::lem::projection). On that orbit apply [visibility](#1_basics/9_triples::thm::visibility) with the ambient group equal to the transitive image. The stabilizer of the triple has proper image in $T$. Hence the corresponding $K$-orbit moves. Testing all the orbits has the stated cost since there are only $|X|^3$ triples. $\blacksquare$

---

<a id="1_basics/9_triples::cor::centered"></a>`cor::centered` << [def::factor](#1_basics/9_triples::def::factor)

**Corollary (A simultaneous centered function).**
Under the transitive hypotheses of [visibility](#1_basics/9_triples::thm::visibility) with $\mu>\mu_*$, there is a nonzero real function on $X^3$, invariant under $K$, with average zero separately under each pure factor of $H/K$.

**Proof.**

For the triple $v$ of the theorem write $D=\pi(H_v)$. Its orbit of $K$-orbits is the coset space $(\prod_iT_i)/D$. On each proper projection $D_i<T_i$ take the function $\mathbf 1_{D_i}-|D_i|/|T_i|$ on $T_i$. This is invariant on the right under $D_i$, centered and positive at the identity.
The full projections split into diagonals by [projection](#1_basics/9_triples::lem::projection), all of length at least two because no pure factor is in $D$. For these projections the centered indicator of a single coordinate would be identically zero, so we use a common average on the strip.

On a strip of length $a\ge2$ identify its coordinates with the same group $T$ of order $m$ and take

$$
     F(g_1,\ldots,g_a)=\sum_{t\in T}\prod_{j=1}^a
                   \big(\mathbf 1_{g_jt=1}-1/m\big).
$$

Right multiplication of all $g_j$ by the same element permutes the summation variable $t$. With the other coordinates fixed, averaging in $g_j$ kills every summand. Its value at the identity is $m^{-a}((m-1)^a+(m-1)(-1)^a)>0$. Multiply the functions, descend to the coset space, pull back to the triple orbit and extend by zero. The complement is invariant, so all the separate averages vanish everywhere. This argument needs no enumeration of $T$. $\blacksquare$
